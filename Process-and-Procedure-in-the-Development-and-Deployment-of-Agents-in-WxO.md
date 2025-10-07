# _This document talks about macOS only _
## Process and Procedure in the Development and Deployment of Agents in WxO
### Development tool : 
#### Visrual Studio Code, 
#### WxO-ADK

The Agent development kit (ADK) is set of CLI utilities and python modules helps creation of agents and tools for WxO. ADK’s CLI can streamline the process of building, testing and importing agents and tools

## Installing ADK

### Required software 

Python 3.11 or later installed on your system. To check the 

``` 
`python --version

```


create virtual environment if you like

```
python -m venv .venv
```
```
source venv/bin/activate
```

1. Installing the ADK
pip install --upgrade Ibm-watsonx-orchestrate
 
2. Configure ADK
a) login to your wxo
b) click your user icon on the to right and click settings
c) go to the API details tab
d) Copy the service instance URL
e) click the Generated Key button and copy key
f) add and activate your environment with the ADK CLI
```
orchestrate env add -n <environment-name> -u <service-instance-url> --type mcsp --activate
```


