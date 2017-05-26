# Monitoring Systems With OMD

## Installation

Given a clean Ubuntu 16.04:

```
echo "deb http://labs.consol.de/repo/stable/ubuntu $(lsb_release -cs) main" > /etc/apt/sources.list.d/labs-consol-stable.list
sudo apt-get install omd-labs-edition
sudo omd create unm
sudo omd sites
sudo omd start unm
sudo apt-get install check-mk-agent
```


## Config It

