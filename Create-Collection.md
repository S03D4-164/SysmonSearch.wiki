To create elasticsearch index for Alert and Statistics, you need to execute python scripts.

# Using docker containers

## Collecting Alert data

You need to create rule files first.

In search page, create detection rule and save it as JSON file by "Save as Detection Rule" button.

Then, execute collection_alert_data.py in script directory.

```
docker exec -it docker-stixioc-import-server python ../script/collection_alert_data.py
```

## Collecting Statistic data

The script needs target date to collect data for statistics.

```
docker exec -it docker-stixioc-import-server python ../script/collection_statistical_data.py <yyyy.mm.dd>
```

## Cron

To automatically collect alert and statistic data, edit crontab as follows:

```
0,30 * * * * docker exec -it docker-stixioc-import-server python ../script/collection_alert_data.py
0 1 * * * DATE=`date -d "-1 day" "+%Y.%m.%d"` ; docker exec -it docker-stixioc-import-server python ../script/collection_statistical_data.py $DATE
```