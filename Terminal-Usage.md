# Get help

    covdata -h

# Options 

The following are the list that can be achieved directly from command line. For every command the any one of the following have to be mentioned.

* `show_data`

* `demography`

* `state_dataset`

* `data_by_date`

* `count_by_date`

* `rank`

* `cumulative_between_date`

* `count_between_date`

* `graph`

* `district_data`

* `tested_data`

# Flags

* `help` ----> `-h`

* `date` ----> `-d` ----> `str`

* `state` ----> `-s` ----> `str`

* `place` ----> `-p` ----> `str`

* `head` ----> `-H` ----> `int`

* `tail` ----> `-T` ----> `int`

* `daily` ----> `-D` ----> `str` ----> `Options: y/n`

* `rank` ----> `-r` ----> `str` ----> `Options: top, bottom`

* `number` ----> `-n` ----> `int`

* `save` ----> `--save`

* `graph` ----> `-g` ----> `str` ----> `Options:whole,head,tail,graph_by_date`

* `of` ----> `-f` ----> `str` ----> `Options: Total_Confirmed,Total_Death,Total_Recovered`

# Get dataset 

    covdata -f Total_Confirmed -D y --options show_data
    covdata -f Total_Death -D n --options show_data

# Get data by state

    covdata -s mp --options state_dataset     #for madhyapradesh

# Get daily count dataset

    covdata -s mp -D y --options state_dataset    #daily basis count for madhyapradesh

# Get Cumulative count for a date

    covdata -d 10/4/2020 --options data_by_date

# Get count by date

    covdata -d 11/4/2020 -f Total_Recovered --options count_by_date

# Get top Counts in India

    covdata -r top -n 10 -f Total_Confirmed --options rank    #top 10 values of total confirmed cases as cumulative

# Get top counts for a date 

    covdata -r top -n 10 -f Total_Recovered -D y --options rank -d 15/3/2020    # for daily cases
    covdata -r top -n 10 -f Total_Recovered -D n --options rank -d 15/3/2020    # for cumulative cases

 Note: `-d` is optional. If not specified then data for all dates will be shown.

# Get cumulative data between two given dates

    covdata -d 15/3/2020-30/3/2020 -f Total_Recovered --options cumulative_between_date

# Get daily count between two dates

    covdata -d 15/3/2020-30/3/2020 -f Total_Confirmed --options count_between_date

# Get District data for a particular district or a state 

    covdata -p wb --options district_data
    covdata -p mumbai --options district_data
    covdata -p wb -d 25/7/2020 --options district_data

# Get tested data for any state

    covdata -s wb --options tested_data

# Visualize whole data

    covdata -g whole -D y -f Total_Confirmed --options graph
    covdata -g whole -D y --options graph
    covdata -g whole -D n --options graph
    covdata -g whole -D n -s mp --options graph      # For a state

Note: If `-f` is not mentioned then multiple line chart will be generated.

# Visualize data at starting

    covdata -g head -n 15 -D y --options graph
    covdata -g head -n 15 -D y -s wb --options graph    # For a state
    covdata -g head -n 15 -D n -s wb -f Total_Confirmed --options graph

# Visualize daily or cumulative data between two dates

    covdata -g graph_by_date -d 25/3/2020-4/4/2020 -D n --options graph
    covdata -g graph_by_date -d 25/3/2020-4/4/2020 -D n -s mh --options graph
    covdata -g graph_by_date -d 25/3/2020-4/4/2020 -D y -s mh -f Total_Recovered --options graph

# Save the data in CSV format

    covdata -f Total_Confirmed -D y --options show_data --save /path/to/save/<filename>.csv

Note: `--save` argument is applicable for all commands excepts graphs. `-H` and `-T` flags are also applicable for all commands.

