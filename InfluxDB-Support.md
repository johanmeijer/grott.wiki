### Grott 2.3.0 supports direct output influxDB

If writing to influxdb is enable next to optional writing to MQTT and PVOUTPUT a record will be written to a influxdb (default: grottdb). 
For each inverter a separate measurement will be created with inverterid as name. 

##### be aware you have to install influxdb in python first:

    sudo pip3 install influxdb 

#### parameters to enable output to influxdb (.ini)

    [influx]
    influx = true
    dbname = grottdb
    ip = localhost
    port = 8086
    user = grott
    password = growatt2020

#### docker environmental variables: 

    ginflux = true
    gifdbname = grottdb
    gifip = localhost
    gifport = 8086
    gifuser = grott
    gigpassword = growatt2020

#### date-time 
influxdb is a time series database. Grott will set the record time to the GMT time of the record created. This means that in case athe grott server or 
invert (depends which time is used) is using a local time the time will be changed to the GMT (UTC) time. 

#### date-time advanced
By default the offset of the server from GMT is used to correct the influx time. In some cases this might not be accurate enough (e.g. having a lot of buffered data created bufore a Daylight Saving Change). 
<br>
If you think that is a problem you can specify in the [generic] part of .ini: 

      timezone = <your timezone> (eg timezone = europe/amsterdam)

or for docker:

      gtimezone = <your timezone> 

The timezone will then be used to calculate the GMT date-time. In this case DST changes are taken into account. 


