## It is possible to change the processing of grott (only recommended if output is not processed well) 
### Change the data processing 
* If the output does not contain the expected values
* Look in the grott log for the  record layout message (record layout :  T060104) 
* You can create a Txxxxxx.json (in this case T060104) file that contains information where the values should be in the grott data record.
* Information on the data record is explained in Growatt plain data log message
* Examples of the Txxxxxx.JSON files can be found in the example directory
* Default processing values of the Txxxxxx records are shown at startup and overridden by the Txxxxxx.JSON file in the grott home directory
### Change command blocking (blockcmd=True)
* In basis all records are blocked. A whitelist is created to allow the normal data and communication records (Data, Ping, Announce, Identify etc). 
* The shine and inverter configure records are blocked
* You can create your own whitelist (recwl.txt) to override the default behaviour
* An example of the recwl.txt file can be found in the example directory
* Default processing whitelist values are shown at startup and overridden by the recwl.txt file in the grott home directory
### How record definition is determined
* The layout of the record is defined by information in the header of data record.
* I use "T" + header[6:8] + header[12:14] + header[14:16] to determine the type of record used. 
* This information differs per inverter and interface type
* an X is added if the record is longer then the standard record (eg used by the tl-x inverters with shine-x interfaces)

### !!!!! Be aware the record definitions I made are result on reversed engineering and does not need to be correct or complete!!!!!!!!

 
 