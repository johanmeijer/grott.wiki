(Contributed by @jeltel)

    -Sensors:
        platform: mqtt
        state_topic: energy/growatt
        value_template: "{{ value_json['values']['pvenergytoday'] | int / 10 }}" 
        name: Elektra Opgewekt Vandaag
        unit_of_measurement: "kWh"
        icon: mdi:solar-power

This is the general format.
* The state_topic is your MQTT topic on which the json is published by Grott
* Value_template converts the specific attribute to the right number.
    * value_json['values']['pvenergytoday']` will take the pvenergytoday. Replace it with every other attribute in the values attribute to get that one. If you want time for example, you can just do `value_json.time`
    * `| int` converts it into an integer so we can do calculations on it
    * `/10` divides by 10 to get the correct value
* Name: Speaks for itself
* Unit_of_measurement kan be anything you like, as long as its a string
* Icon: taken from https://materialdesignicons.com/ Any icon prefixed with mdi: will work

IMPORTANT! get the right string characters around the value_template. Its a double quote `" "` around the whole template. And a single quote `' '` around the attribute names.

I was messing around with that before I got it right.