# LetsEncrypt Certificates on the CNs

See also [[Connectivity and Certificates|CN_connectivity]]

## Requirements

Install the `cerbot` tool to generate LetsEncrypt certificates.

See [[LetsEncrypt]]

## Certificate Generation

Certificate generation is performed by `certbot` with the following command run on the primary host only (remove the `--dry-run` parameter to do an actual request):

```bash
sudo certbot certonly --dry-run --manual \
  --preferred-challenges=http \
  --manual-auth-hook=/etc/letsencrypt/renewal/manual-auth-hook.sh \
  --manual-cleanup-hook=/etc/letsencrypt/renewal/manual-cleanup-hook.sh \
  --cert-name cn.dataone.org \
  -d cn.dataone.org \
  -d cn-ucsb-1.dataone.org \
  -d cn-unm-1.dataone.org \
  -d cn-orc-1.dataone.org
```

`manual-auth-hook` (set `RSUSER` appropriately):

```bash
#!/bin/bash
RSUSER="set the username"
FNVALID="/var/www/.well-known/acme-challenge/$CERTBOT_TOKEN"
CREDS="/home/${RSUSER}/.ssh/id_rsa"
echo $CERTBOT_VALIDATION > ${FNVALID}
scp -i ${CREDS} ${FNVALID} ${RSUSER}@cn-unm-1.dataone.org:${FNVALID}
scp -i ${CREDS} ${FNVALID} ${RSUSER}@cn-orc-1.dataone.org:${FNVALID}
```

`manual-cleanup-hook`:

```bash
#!/bin/bash
RSUSER="set the username"
FNVALID="/var/www/.well-known/acme-challenge/$CERTBOT_TOKEN"
CREDS="/home/${RSUSER}/.ssh/id_rsa"
rm ${FNVALID}
ssh -i ${CREDS} ${RSUSER}@cn-unm-1.dataone.org 'rm ${FNVALID}'
ssh -i ${CREDS} ${RSUSER}@cn-orc-1.dataone.org 'rm ${FNVALID}'
```

Create the working folder for the verifications:

```bash
sudo mkdir -p /var/www/.well-known/acme-challenge
sudo chown -R ${RSUSER}:${RSUSER} /var/www/.well-known/acme-challenge
sudo setfacl -Rdm g:${RSUSER}:rw /var/www/.well-known/acme-challenge/
sudo chmod g+s /var/www/.well-known/acme-challenge/
```


## Certificate Renewal

Letsencrypt certificates are relatively short lived (three months), and so an automated mechanism to check and update the certificates is needed. Since restarting services on the DataONE Coordinating Nodes requires some coordination across the servers, this part of the operation is automated with manual verification required. Basically:

1. `certbot` generates a new certificate from a `cron` job
2. DataONE administrators are notified of the need for action
3. An administrator distributes and installs the new certificate and coordinates service restarts.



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
RSUSER="account name of user for rsync"

# Copy certs and config to cn-unm-1
sudo rsync -avu \
  --rsync-path="/home/${RSUSER}/bin/rsync-wrapper.sh" \
  -e "ssh -i /home/${RSUSER}/.ssh/id_rsa -l ${RSUSER}" \
  /etc/letsencrypt/*  \
  ${RSUSER}@cn-unm-1.dataone.org:/etc/letsencrypt/

# Copy certs and config to cn-orc-1  
sudo rsync -avu \
  --rsync-path="/home/${RSUSER}/bin/rsync-wrapper.sh" \
  -e "ssh -i /home/${RSUSER}/.ssh/id_rsa -l ${RSUSER}" \
  /etc/letsencrypt/*  \
  ${RSUSER}@cn-orc-1.dataone.org:/etc/letsencrypt/

```

### Postgres

`Postgres` is configured to use the server certificate and expects the certificate and key to be located in `/var/lib/postgresql/9.3/main/` (Note that "9.3" is the current version og postgres installed. The actual location may change in the future).

After the certificates have been synchronized from the primary host, the cert needs to be copied to the location expected by `postgres`:

```bash
sudo mv /var/lib/postgresql/9.3/main/server.crt "/var/lib/postgresql/9.3/main/server.crt.$(date +%Y%m%d)"
sudo mv /var/lib/postgresql/9.3/main/server.key "/var/lib/postgresql/9.3/main/server.key.$(date +%Y%m%d)"
sudo cp /etc/letsencrypt/live/cn.dataone.org/fullchain.pem /var/lib/postgresql/9.3/main/server.crt
sudo cp /etc/letsencrypt/live/cn.dataone.org/privkey.pem /var/lib/postgresql/9.3/main/server.key
sudo chown postgres:postgres /var/lib/postgresql/9.3/main/server.crt
sudo chown postgres:postgres /var/lib/postgresql/9.3/main/server.key
sudo chmod 0600 /var/lib/postgresql/9.3/main/server.key
```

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
