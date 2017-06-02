# LetsEncrypt Certificates on the CNs

See also [[Connectivity and Certificates|CN_connectivity]]

## Requirements

Install the `cerbot` tool to generate LetsEncrypt certificates.

See [[LetsEncrypt]] for installation details.

## Certificate Generation

The server certificate must have a primary subject of `cn.dataone.org` and include the names of all participating CNs as subject alternative names of `cn-ucsb-1.dataone.org`, `cn-orc-1.dataone.org`, `cn-unm-1.dataone.org`, and `cn.dataone.org`.

Certificate generation is performed by `certbot` with the following command run on the primary host only (remove the `--dry-run` parameter to do an actual request):

```bash
PROPERTIES="/etc/dataone/node.properties"
HOSTS=$(grep "^environment.hosts=" ${PROPERTIES} | cut -d'=' -f2)
THIS_ENVIRONMENT=$(grep "^cn.router.hostname=" ${PROPERTIES} | cut -d'=' -f2)
DOMAINS="-d ${THIS_ENVIRONMENT}"
for DHOST in ${HOSTS}; do DOMAINS="${DOMAINS} -d ${DHOST}"; done

sudo certbot certonly --dry-run --manual \
  --preferred-challenges=http \
  --manual-auth-hook=/etc/letsencrypt/renewal/manual-auth-hook.sh \
  --manual-cleanup-hook=/etc/letsencrypt/renewal/manual-cleanup-hook.sh \
  --cert-name ${THIS_ENVIRONMENT} ${DOMAINS}
```

The command relies on the following authentication and cleanup hooks to copy verification information to other nodes participating in the group.

Somehere in `/etc/dataone/node.properties`:

```
environment.hosts=cn-stage-ucsb-1.test.dataone.org cn-stage-unm-1.test.dataone.org cn-stage-orc-1.test.dataone.org
cn.rsyncuser=rsync_user
```

That is, `environment.hosts` is a space delimited list of host names for CNs participating in the environment.


`/etc/letsencrypt/renewal/manual-auth-hook.sh`:

```bash
#!/bin/bash
PROPERTIES="/etc/dataone/node.properties"
RSUSER=$(grep "^cn.rsyncuser=" ${PROPERTIES} | cut -d'=' -f2)
HOSTS=$(grep "^environment.hosts=" ${PROPERTIES} | cut -d'=' -f2)
THIS_HOST=$(hostname -f)
FNVALID="/var/www/.well-known/acme-challenge/$CERTBOT_TOKEN"
CREDS="/home/${RSUSER}/.ssh/id_rsa"
echo $CERTBOT_VALIDATION > ${FNVALID}
for TARGET_HOST in ${HOSTS}; do
  if [ "${TARGET_HOST}" != "${THIS_HOST}" ]; then
    echo "Copying verification to ${TARGET_HOST}"
    scp -i ${CREDS} ${FNVALID} ${RSUSER}@${TARGET_HOST}:${FNVALID}
  fi
done
```

`/etc/letsencrypt/renewal/manual-cleanup-hook.sh`:

```bash
#!/bin/bash
PROPERTIES="/etc/dataone/node.properties"
RSUSER=$(grep "^cn.rsyncuser=" ${PROPERTIES} | cut -d'=' -f2)
HOSTS=$(grep "^environment.hosts=" ${PROPERTIES} | cut -d'=' -f2)
THIS_HOST=$(hostname -f)
FNVALID="/var/www/.well-known/acme-challenge/$CERTBOT_TOKEN"
CREDS="/home/${RSUSER}/.ssh/id_rsa"
rm ${FNVALID}
for TARGET_HOST in ${HOSTS}; do
  if [ "${TARGET_HOST}" != "${THIS_HOST}" ]; then
    echo "Removing verification from ${TARGET_HOST}"
    ssh -i ${CREDS} ${RSUSER}@${TARGET_HOST} "rm ${FNVALID}"
  fi
done
```

Before running the certificate generation command it is necessary to create the working folder that will be used for the verifications. Do the following on each CN:

```bash
PROPERTIES="/etc/dataone/node.properties"
RSUSER=$(grep "^cn.rsyncuser=" ${PROPERTIES} | cut -d'=' -f2)
sudo mkdir -p /var/www/.well-known/acme-challenge
sudo chown -R ${RSUSER}:${RSUSER} /var/www/.well-known/acme-challenge
sudo setfacl -Rdm g:${RSUSER}:rw /var/www/.well-known/acme-challenge/
sudo chmod g+s /var/www/.well-known/acme-challenge/
```


## Certificate Renewal

LetsEncrypt certificates are relatively short lived (three months), so an automated mechanism to check and update the certificates is needed. Since restarting services on the DataONE Coordinating Nodes requires some coordination across the servers, this process is not yet entirely automated, though all that should be necessary is for an administrator to execute a script to distribute the certificate and then manually restart services on each CN. Basically:

1. `certbot` generates a new certificate from a `cron` job
2. DataONE administrators are notified of the need for action
3. An administrator distributes the certificate to each CN
4. An administrator restarts services as necessary

The certificate renewal process is performed by `cron` using the task `/etc/cron.weekly/certbot-renew` listed below:

```bash
#!/bin/bash
set -e
logger "Checking for LetsEncrypt certificate renewal"
/usr/bin/certbot renew -n --quiet \
  --renew-hook "/bin/run-parts /etc/letsencrypt/renew-hook.d/"
```

The tasks in `/etc/letsencrypt/renew-hook.d/` are executed when certificates are successfully renewed. For the CNs, a successful renewal results in a notification being sent to administrators requesting that the next steps of the
certificate renewal are followed.

The following script will ensure the certificates have the correct permissions and synchronize the certificates to other servers using rsync.

`/etc/letsencrypt/renewal/post-cn-cert-renew.sh`:

```bash
#!/bin/bash
PROPERTIES="/etc/dataone/node.properties"
RSUSER=$(grep "^cn.rsyncuser=" ${PROPERTIES} | cut -d'=' -f2)
HOSTS=$(grep "^environment.hosts=" ${PROPERTIES} | cut -d'=' -f2)
THIS_HOST=$(hostname -f)
THIS_ENVIRONMENT=$(grep "^cn.router.hostname=" ${PROPERTIES} | cut -d'=' -f2)

#Set permissions for ssl-cert group access
chgrp -R ssl-cert /etc/letsencrypt/archive
chmod g+rx /etc/letsencrypt/archive
chgrp -R ssl-cert /etc/letsencrypt/live
chmod g+rx /etc/letsencrypt/live
#This is needed for Postgres to start:
chmod 0640 /etc/letsencrypt/archive/${THIS_ENVIRONMENT}/privkey*

#Synchronize with other servers
for TARGET_HOST in ${HOSTS}; do
  if [ "${TARGET_HOST}" != "${THIS_HOST}" ]; then
    echo "Syncing certificate info to ${TARGET_HOST}"
    rsync -avu --rsync-path="/home/${RSUSER}/bin/rsync-wrapper.sh" \
      -e "ssh -i /home/${RSUSER}/.ssh/id_rsa -l ${RSUSER}" \
      /etc/letsencrypt/*  \
      ${RSUSER}@${TARGET_HOST}:/etc/letsencrypt/
  fi
done

```

Place the following `notify-administrators.sh` in the `renew-hook.d` folder:

```
TODO: Write this script to send a notification email out
```


## Apache Configuration

Apache HTTPS configuration is straight forward:

```
<VirtualHost *:443>
  ServerName cn.dataone.org
  # Change the following for the respective host
  ServerAlias cn-ucsb-1.dataone.org  
...

  SSLCACertificateFile /etc/ssl/certs/DataONECAChain.crt

  SSLCertificateKeyFile  /etc/letsencrypt/live/cn.dataone.org/privkey.pem
  SSLCertificateFile  /etc/letsencrypt/live/cn.dataone.org/fullchain.pem
  SSLCertificateChainFile /etc/letsencrypt/lets-encrypt-x3-cross-signed.pem
</VirtualHost>
```

Apache configuration for HTTP is a little more convoluted as special provision must be made to properly handle the `.well-known` verification folder.

```
<VirtualHost *:80>
  ###
  # This config only comes into play when DNS for cn.dataone.org
  # is pointing to this server
  ###
  ServerName cn.dataone.org
  ServerAlias cn-ucsb-1.dataone.org
  ServerAdmin administrator@dataone.org
  DocumentRoot /var/www/
  ErrorLog ${APACHE_LOG_DIR}/error.log
  CustomLog ${APACHE_LOG_DIR}/access.log combined

  # Redirect all traffic except certbot to HTTPS
  RedirectMatch ^/(?!.well-known)(.*) https://cn.dataone.org/$1
</VirtualHost>
```


## Postgres

`Postgres` is configured to use the server certificate and expects the certificate and key to be located in `/var/lib/postgresql/9.3/main/` (Note that "9.3" is the current version og postgres installed. The actual location may change in the future).

Symbolic links may be used to refer to the actual certificate location. Replace the existing `server.crt` and `server.key` for postgress with:

```bash
PROPERTIES="/etc/dataone/node.properties"
THIS_ENVIRONMENT=$(grep "^cn.router.hostname=" ${PROPERTIES} | cut -d'=' -f2)
CERTS="/etc/letsencrypt/live/${THIS_ENVIRONMENT}"
sudo mv /var/lib/postgresql/9.3/main/server.crt "/var/lib/postgresql/9.3/main/server.crt.$(date +%Y%m%d)"
sudo mv /var/lib/postgresql/9.3/main/server.key "/var/lib/postgresql/9.3/main/server.key.$(date +%Y%m%d)"
sudo ln -s "${CERTS}/cert.pem" /var/lib/postgresql/9.3/main/server.crt
sudo ln -s "${CERTS}/privkey.pem" /var/lib/postgresql/9.3/main/server.key
```

The linked files will survive a refresh of the certificates, so this only needs to be done once.


### DataONE Portal Configuration

portal.properties
set permissions
restart tomcat

### Service Restarts

After the new certificate has been distributed it is necessary to restart `apache2`, `postgresql`, and `tomcat7` to pick up the new certificate:

```bash
# Verify apache configuration is OK
sudo apache2ctl -t
sudo service apache2 restart
sudo service postgres restart
```

TODO: refer to procedure for tomcat restart on CNs


## Verification

Verification that the new certificate basically comes down to three checks: 

1. Check service is running

  * Is the service running?
  
    ```bash
    sudo service apache2 status
    sudo service postgres status
    sudo service tomcat7 status
    ```

  * Is a listener on the expected port?
  
    ```bash
    sudo netstat -tulpn
    ```

2. Verify the new certificate is being used

   The following command run from the command line will show the certificate being used by the server in its plain text form:
   
   ```bash
   TARGET="cn-ucsb-1.dataone.org:443"
   echo "Q" | openssl s_client -connect ${TARGET} | openssl x509 -text -noout
   ```

3. Verify that a client can connect as expected

   Use a web browser to check the server responds as expected. Use a DataONE client to interact with the server.

