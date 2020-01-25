# Sysmon

Download Sysmon from windows Sysinternals and install it.

We recommend to generate config file using sysmon-modular and install sysmon with it.

https://github.com/olafhartong/sysmon-modular

# Winlogbeat

Download Winlogbeat from Elastic.

You can install Winlogbeat as a service, but you can also execute it from command prompt without installing.

## Process evtx file

If you would like to process evtx files, create winlogbeat config file as follows.

```
winlogbeat.event_logs:
  - name: ${EVTX_FILE} 
    no_more_events: stop 

winlogbeat.shutdown_timeout: 30s 

output.elasticsearch.hosts: ['http://localhost:9200'] # please change hostname for your environment.
```

And execute winlogbeat with the option for the config file and the evtx file.
`.\winlogbeat.exe -e -c .\winlogbeat-evtx.yml -E EVTX_FILE=c:\your_sysmon_log.evtx`

## Run winlogbeat as a service

Edit event_logs settings to monitor sysmon log. 

```
winlogbeat.event_logs:
  - name: Microsoft-Windows-Sysmon/Operational
# If the config file has following lines, please comment out it.
#    processors:
#      - script:
#          lang: javascript
#          id: sysmon
#          file: ${path.home}/module/sysmon/config/winlogbeat-sysmon.js
```

And set the IP address of your Elasticsearch.

```
output.elasticsearch:
  hosts: ["<Your Elasticsearch IP address>:9200"]
```

Then, execute winlogbeat from command prompt

> winlogbeat.exe -e -c winlogbeat.yml

