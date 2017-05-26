# Measuring Performance

Measuring is akin to monitoring - it is necessary to measure in order to monitor. Here though, "measure" refers to recording and reviewing metrics to elucidate patterns of behavior.

The measuring infrastructure is built using:

* [telegraf](https://github.com/influxdata/telegraf)
* [influxdb](https://www.influxdata.com/products/open-source/)
* [grafana](https://grafana.com/)

The system described here is `measure-unm-1.dataone.org`.

This server has a TICK stack installed (telegraf, influxdb, chronograf, kapacitor), though Grafana is used instead of chronograf (which is way too imature as of this writing for practical use), and Kapacitor is not configured (but is installed).

IP: 64.106.84.2
Ports::

```  
tcp        0      0 0.0.0.0:22    0.0.0.0:*        LISTEN      1072/sshd
tcp6       0      0 :::80         :::*             LISTEN      16595/apache2
tcp6       0      0 :::8086       :::*             LISTEN      1595/influxd
tcp6       0      0 :::22         :::*             LISTEN      1072/sshd
tcp6       0      0 :::8888       :::*             LISTEN      1839/chronograf
tcp6       0      0 :::8088       :::*             LISTEN      1595/influxd
tcp6       0      0 :::443        :::*             LISTEN      16595/apache2
```

Connect up:

```
ssh -L8888:localhost:8888 measure-unm-1.dataone.org
```

## Setup

### Install InfluxDB

```
wget https://dl.influxdata.com/influxdb/releases/influxdb_1.2.0_amd64.deb
sudo dpkg -i influxdb_1.2.0_amd64.deb
sudo service influxdb start
netstat -ln
```


### Install Telegraf

```
wget https://dl.influxdata.com/telegraf/releases/telegraf_1.2.1_amd64.deb
sudo dpkg -i telegraf_1.2.1_amd64.deb
```


### Install Grafana

```
wget "wget https://grafanarel.s3.amazonaws.com/builds/grafana_4.1.2-1486989747_amd64.deb"
wget https://grafanarel.s3.amazonaws.com/builds/grafana_4.1.2-1486989747_amd64.deb
apt-cache search grafana
apt-cache showpkg grafana
sudo apt-get install -y adduser libfontconfig
sudo dpkg -i grafana_4.1.2-1486989747_amd64.deb
sudo /bin/systemctl daemon-reload
sudo service chronograf stop
sudo /bin/systemctl enable grafana-server
sudo service grafana-server start
```


### Firewall Config


The telegraf service is configured to listen on UDP port 8092 and also accepts
statsd input on port 8125.

Enable the statsd port for the DataONE centers with:

```
sudo ufw allow from 64.106.40.0/24 proto udp to any port 8125
sudo ufw allow from 64.106.84.0/27 proto udp to any port 8125
sudo ufw allow from 128.111.54.0/24 proto udp to any port 8125
sudo ufw allow from 160.36.13.128/26 proto udp to any port 8125
```

and the influxdb port with:

```
sudo ufw allow from 64.106.40.0/24 proto udp to any port 8092
sudo ufw allow from 64.106.84.0/27 proto udp to any port 8092
sudo ufw allow from 128.111.54.0/24 proto udp to any port 8092
sudo ufw allow from 160.36.13.128/26 proto udp to any port 8092
```

or for a specific source:

```
sudo ufw allow from w.x.y.z proto udp to any port 8125
sudo ufw allow from w.x.y.z proto udp to any port 8092
```


## Apache Config

The chronograf service is run behind Apache2 which provides TLS connection using a letsencrypt certificate. The relevant apache config:

```
  ProxyRequests Off
  <Proxy *>
    Order deny,allow
    Allow from all
  </Proxy>
  ProxyPreserveHost on
  ProxyPass / http://localhost:8888/ nocanon
  ProxyPassReverse / http://localhost:8888/
  AllowEncodedSlashes NoDecode
  RequestHeader set X-Forwarded-Proto "https"
  RequestHeader set X-Forwarded-Port "443"
```
  

## Receiving Metrics

The `telegraf` service is configured to listen with `udp_listener` on port 8092 and `statsd_listener` on port 8125.

Sending metrics via UDP to the `statsd_listener` is straight forward using bash, python, or java. A benefit of sending metrics via UDP is the non-blocking nature of the protocol. Conversely however, there is no acknowledgement of receipt of UDP messages.

Example in `bash` for monitoring some basic `Solr` info on the CNs. This one looks at the memory free:

```
#!/bin/bash
#quickie to watch zookeeper percent heap free

APPNAME=$(basename "${0}")
TMPDIR="/tmp"
tmpfile="${TMPDIR}/${APPNAME}.$$.xml"
XML=/usr/bin/xml
CUT=/usr/bin/cut
NC=/bin/nc
CURL=/usr/bin/curl

LABEL="$(hostname | ${CUT} -d '.' -f1)_solr_heapfree"
S_URL="http://127.0.0.1:8983/solr/admin/info/system"

${CURL} -s "${S_URL}" > ${tmpfile}

PCT_FREE=$(${XML} sel -t -m "//lst[@name='memory']/lst[@name='raw']" -v "double[@name='used%']" -n ${tmpfile})
echo "${LABEL}:${PCT_FREE}"
echo "${LABEL}:${PCT_FREE}|g" | ${NC} -w 1 -u 64.106.84.2 8125
rm ${tmpfile}
```

This one reports the number of documents in a core:

```
#!/bin/bash
#quickie to watch solr docs total

APPNAME=$(basename "${0}")
TMPDIR="/tmp"
tmpfile="${TMPDIR}/${APPNAME}.$$.xml"
XML=/usr/bin/xml
CUT=/usr/bin/cut
NC=/bin/nc
CURL=/usr/bin/curl

S_URL="http://127.0.0.1:8983/solr/admin/cores"
${CURL} -s "${S_URL}" > ${tmpfile}

LABEL="$(hostname | ${CUT} -d '.' -f1)_event_core_docs"
NUMDOCS=$(${XML} sel -t -m "//lst[contains(@name,'event_core')]/lst[@name='index']" -v "int[@name='numDocs']" -n ${tmpfile})
echo "${LABEL}:${NUMDOCS}"
echo "${LABEL}:${NUMDOCS}|g" | ${NC} -w 1 -u 64.106.84.2 8125

LABEL="$(hostname | ${CUT} -d '.' -f1)_search_core_docs"
NUMDOCS=$(${XML} sel -t -m "//lst[contains(@name,'search_core')]/lst[@name='index']" -v "int[@name='numDocs']" -n ${tmpfile})
echo "${LABEL}:${NUMDOCS}"
echo "${LABEL}:${NUMDOCS}|g" | ${NC} -w 1 -u 64.106.84.2 8125

rm ${tmpfile}
```

For more sophisticated metrics reporting it would be best to install telegraf and configure it to use the influxdb running on `measure-unm-1`.

