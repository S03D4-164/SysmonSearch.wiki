You need to install Sysmon and Winlogbeat on the Windows client to submit sysmon log to the Elastic Stack.

# Sysmon

Download Sysmon from Windows Sysinternals and install it.

We recommend to generate the config file using **sysmon-modular**, and install sysmon with the generated config.

https://github.com/olafhartong/sysmon-modular

# Winlogbeat

Download Winlogbeat from Elastic.

You can install Winlogbeat as a service, but you can also execute it from command prompt without installing.

## Process evtx file

If you would like to process archived evtx files, create winlogbeat config file as follows:

```
winlogbeat.event_logs:
  - name: ${EVTX_FILE} 
    no_more_events: stop 

winlogbeat.shutdown_timeout: 30s 

output.elasticsearch.hosts: ['http://localhost:9200'] # please change hostname for your environment.
```

And execute winlogbeat with the option indicates the config file and the evtx file.
`.\winlogbeat.exe -e -c .\winlogbeat-evtx.yml -E EVTX_FILE=c:\your_sysmon_log.evtx`

## Run Winlogbeat for realtime process

Edit the Winlogbeat config file to monitor sysmon log. 

```
winlogbeat.event_logs:
  - name: Microsoft-Windows-Sysmon/Operational
# If the config has following lines, please comment out it! We faced parse error when JavaScript processors enabled.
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

