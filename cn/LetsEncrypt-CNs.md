# LetsEncrypt Certificates on the CNs

See also [[Connectivity and Certificates|CN_connectivity]]

## Requirements

Install the `cerbot` tool to generate LetsEncrypt certificates.

See [[LetsEncrypt]] for installation details.

## Certificate Generation

The server certificate must have a primary subject of `cn.dataone.org` and include the names of all participating CNs as subject alternative names of `cn-ucsb-1.dataone.org`, `cn-orc-1.dataone.org`, `cn-unm-1.dataone.org`, and `cn.dataone.org`.

Certificate generation is performed by `certbot` with the following command run on the primary host only (remove the `--dry-run` parameter to do an actual request):

```bash
sudo certbot certonly --dry-run --manual \
  --preferred-challenges=http \
  --manual-auth-hook=/etc/letsencrypt/renewal/manual-auth-hook.sh \
  --manual-cleanup-hook=/etc/letsencrypt/renewal/manual-cleanup-hook.sh \
  --cert-name cn-stage.test.dataone.org \
  -d cn-stage.test.dataone.org \
  -d cn-stage-ucsb-1.test.dataone.org \
  -d cn-stage-unm-1.test.dataone.org \
  -d cn-stage-orc-1.test.dataone.org
```

The command relies on the following authentication and cleanup hooks to copy verification information to other nodes participating in the group.

Somehere in `/etc/dataone/node.properties`:

```
environment.hosts=cn-stage-ucsb-1.test.dataone.org cn-stage-unm-1.test.dataone.org cn-stage-orc-1.test.dataone.org
cn.rsyncuser=rsync_user
```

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
RSUSER=$(cat /etc/letsencrypt/sync-user.txt)
sudo mkdir -p /var/www/.well-known/acme-challenge
sudo chown -R ${RSUSER}:${RSUSER} /var/www/.well-known/acme-challenge
sudo setfacl -Rdm g:${RSUSER}:rw /var/www/.well-known/acme-challenge/
sudo chmod g+s /var/www/.well-known/acme-challenge/
```


## Certificate Renewal

LetsEncrypt certificates are relatively short lived (three months), so an automated mechanism to check and update the certificates is needed. Since restarting services on the DataONE Coordinating Nodes requires some coordination across the servers, this process is not yet entirely automated, though all that should be necessary if for an administrator to execute a script to distribute the certificate and then manually restart services on each CN. Basically:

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

```bash
#!/bin/bash
PROPERTIES="/etc/dataone/node.properties"
RSUSER=$(grep "^cn.rsyncuser=" ${PROPERTIES} | cut -d'=' -f2)
HOSTS=$(grep "^environment.hosts=" ${PROPERTIES} | cut -d'=' -f2)
THIS_HOST=$(hostname -f)
THIS_ENVIRONMENT=$(grep "^cn.router.hostname=" ${PROPERTIES} | cut -d'=' -f2)
chgrp -R ssl-cert /etc/letsencrypt/archive
chmod g+rx /etc/letsencrypt/archive
chgrp -R ssl-cert /etc/letsencrypt/live
chmod g+rx /etc/letsencrypt/live
#This is needed for Postgres to start:
chmod 0640 /etc/letsencrypt/

```

Place the following `notify-administrators.sh` in the `renew-hook.d` folder:

```bash
#!/bin/bash
APPNAME=$(basename "${0}")
TMPDIR="/tmp"
MSGF="${TMPDIR}/${APPNAME}.$$.txt"
NEWCERT="/etc/letsencrypt/live/cn.dataone.org/fullchain.pem"
cat << EOF1 > ${MSGF}
Certbot running on $(hostname -f) has generated a new certificate that
requires manual steps to complete installation.

1. Synchronize certificate to other CNs. Adjust the target hostname 
appropriately and execute the following to rsync the certificates to each of 
the other CNs:

ssh $(hostname -f) 

RSUSER=$(cat /etc/letsencrypt/sync-user.txt)
sudo rsync -avu \
  --rsync-path="/home/${RSUSER}/bin/rsync-wrapper.sh" \
  -e "ssh -i /home/${RSUSER}/.ssh/id_rsa -l ${RSUSER}" \
  /etc/letsencrypt/*  \
  ${RSUSER}@cn-unm-1.dataone.org:/etc/letsencrypt/

2. On each CN, update the certificate being used by `postgres`:

sudo mv /var/lib/postgresql/9.3/main/server.crt "/var/lib/postgresql/9.3/main/server.crt.$(date +%Y%m%d)"
sudo mv /var/lib/postgresql/9.3/main/server.key "/var/lib/postgresql/9.3/main/server.key.$(date +%Y%m%d)"
sudo cp /etc/letsencrypt/live/cn.dataone.org/fullchain.pem /var/lib/postgresql/9.3/main/server.crt
sudo cp /etc/letsencrypt/live/cn.dataone.org/privkey.pem /var/lib/postgresql/9.3/main/server.key
sudo chown postgres:postgres /var/lib/postgresql/9.3/main/server.crt
sudo chown postgres:postgres /var/lib/postgresql/9.3/main/server.key
sudo chmod 0600 /var/lib/postgresql/9.3/main/server.key

3. Restart services

Restart `apache` and `postgres` for the new certificate to take effect. 
Typically this should be done in conjunction with a DNS switch to ensure 
uninterrupted operation of DataONE services.

New Certifcate Details:

EOF1

$(openssl x509 -text -noout -in ${NEWCERT}) >> ${MSGF}

echo " " >> ${MSGF}

for ADDRS in $(cat /etc/letsencrypt/notify-users.txt); do
  cat ${MSGF} | mailx -s "ACTION NEEDED: Certbot update on $(hostname)"\
    -S smtp="mail-unm-1.dataone.org" ${ADDRS}
done
rm ${MSGF}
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


## Certificate Distribution

After the new certificate is generated on the primary host, it is necessary to distribute the certificate to the other servers. Accounts have been setup for this operation to be run over rsync:

```bash
# Assumes that the primary server is cn-ucsb-1.dataone.org
# set name of user to use
RSUSER=$(cat /etc/letsencrypt/sync-user.txt)

# Copy certs and config to cn-unm-1
sudo rsync -avu \
  --rsync-path="/home/rsync_user/bin/rsync-wrapper.sh" \
  -e "ssh -i /home/rsync_user/.ssh/id_rsa -l rsync_user" \
  /etc/letsencrypt/*  \
  rsync_user@cn-stage-unm-1.test.dataone.org:/etc/letsencrypt/

# Copy certs and config to cn-orc-1  
sudo rsync -avu \
  --rsync-path="/home/${RSUSER}/bin/rsync-wrapper.sh" \
  -e "ssh -i /home/${RSUSER}/.ssh/id_rsa -l ${RSUSER}" \
  /etc/letsencrypt/*  \
  ${RSUSER}@cn-stage-orc-1.test.dataone.org:/etc/letsencrypt/

```

### Postgres

`Postgres` is configured to use the server certificate and expects the certificate and key to be located in `/var/lib/postgresql/9.3/main/` (Note that "9.3" is the current version og postgres installed. The actual location may change in the future).

After the certificates have been synchronized from the primary host, the cert needs to be copied to the location expected by `postgres`:

```bash
CERTNAME="cn.dataone.org"
sudo mv /var/lib/postgresql/9.3/main/server.crt "/var/lib/postgresql/9.3/main/server.crt.$(date +%Y%m%d)"
sudo mv /var/lib/postgresql/9.3/main/server.key "/var/lib/postgresql/9.3/main/server.key.$(date +%Y%m%d)"
sudo cp /etc/letsencrypt/live/${CERTNAME}/fullchain.pem /var/lib/postgresql/9.3/main/server.crt
sudo cp /etc/letsencrypt/live/${CERTNAME}/privkey.pem /var/lib/postgresql/9.3/main/server.key
sudo chown postgres:postgres /var/lib/postgresql/9.3/main/server.crt
sudo chown postgres:postgres /var/lib/postgresql/9.3/main/server.key
sudo chmod 0600 /var/lib/postgresql/9.3/main/server.key
```

### DataONE Portal Configuration

portal.properties
set permissions
restart tomcat

### Service Restarts

After the new certificate has been distributed it is necessary to restart `apache` and `postgres` to pick up the new certificate:

```bash
# Verify apache configuration is OK
sudo apache2ctl -t
sudo service apache2 restart
sudo service postgres restart
```

## Verification

Verification that the new certificate basically comes down to three checks: 

1. Check service is running

  * Is the service running?
  
    ```bash
    sudo service apache2 status
    sudo service postgres status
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
