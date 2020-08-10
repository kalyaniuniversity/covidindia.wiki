## Usage

# Import the package

  `from covdata import covidindia`

# Print the Covid-19 India Dashboard

    from covdata.covidindia import initializer    
    init = initializer()

# See the gathered data

  * To get confirmed dataset as cumulative

    `data = init.show_data(of='confirmed', daily=False)`

  * To get the confirmed dataset as daily count basis

    `data = init.show_data(of='confirmed', daily=True)`

  The parameter `of` takes three options as `confirmed`, `recovered`,`death`

# Filter the gathered data

  * Get the data for a particular state in India

        from covdata.covidindia import Data
        filter_data = Data(init)
        filter_data.get_dataset_state(state='wb', daily=False)   #get the data of West Bengal on cumulative basis
        filter_data.get_dataset_state(state='wb', daily=True)   #get the data of West Bengal on daily basis
  
  The `daily` parameter is by default `False`. The `state` parameter take either state code or state name. If `state` is not passed then a dictionary will be returned having all the state data.

  * Get cumulative count for a particular date in India for every state

        filter_data.get_dataset_by_date('10/3/2020')

  `date` format should be `dd/mm/yyyy`

  * Get count for for a particular date in India for every state

        filter_data.get_count_by_date('10/3/2020', by='confirmed')   #Get confirmed count for every state on 10/3/2020

  The `by` parameter options are `confirmed`, `recovered`, `death`

  * Get cumulative count between two dates

         filter_data.get_cum_dataset_between_date('30/1/2020', '5/4/2020', by='total recovered') 

 The `by`parameter options are `total recovered`,`total confirmed`,`total death`

  * Get daily count between two dates

        filter_data.get_count_between_date('9/03/2020', '30/03/2020', by='confirmed')

  The `by`parameter options are `recovered`,`confirmed`,`death`

  * Get top/bottom ranked states

        filter_data.rank(10, 'Total Confirmed', kind='top',cumulative=True, date='4/3/2020')  # top 10 cumulative cumulative count for date 4/3/2020
        filter_data.rank(10, 'Total Confirmed', kind='top',cumulative=False, date='4/3/2020')  # top 10 daily counts for date 4/3/2020 for confirmed 
        cases
        filter_data.rank(10, 'Total Recovered', kind='bottom',cumulative=False, date='4/3/2020')  # bottom 10 daily counts for date 4/3/2020 for 
        recovered cases
        filter_data.rank(10, 'Total Recovered', kind='top',cumulative=True)  #Get top 10 recovered states in India


# Visualization

  * Visualize first/latest `n` days as daily or cumulative basis

    * Visualize first/latest `n` days of recovered, confirmed and death altogether

            from covdata.covidindia import visualizer 
            viz= visualizer(init)
            viz.head(num=15, daily=False, title='1st 15 cumulative plot')  
            viz.head(num=15, daily=True, title='1st 15 daily count plot')
            viz.tail(num=15, daily=True, title='latest 15 daily count plot')

    * Visualize first/latest `n` days separately

            viz.head(num=15, daily=False, title='1st 15 cumulative plot of recovered',typeof='recovered')  
            viz.head(num=15, daily=True, title='1st 15 daily count plot of confirmed',typeof='confirmed')
            viz.head(num=15, daily=True, title='1st 15 daily count plot of death',typeof='death')
            viz.tail(num=15, daily=True, title='latest 15 daily count plot of death',typeof='death')

    * Visualize first/latest `n` days for a particular state

            viz.head(num=15, daily=True, title='1st 15 daily count plot of Maharashtra',state='mh')
            viz.tail(num=15, daily=True, title='latest 15 daily count plot of deaths in West Bengal',typeof='death',state='wb')

    * Visualize the whole scenario as daily or cumulative basis

            viz.whole(daily=True, title='daily count plot for all states of recovery', typeof='recovered')
            viz.whole(daily=False, title='Cumulative count plot for all states of recovery', typeof='recovered')
            viz.whole(daily=True, title='daily count plot of Maharashtra',state='mh') 

    * Visualize the scenario between two dates 

            viz.graph_by_date('30/01/2020', '7/04/2020',state='tg', daily=True, title='daily count plot between 30/1/2020 and 7/4/2020 of 
            telengana')
            viz.graph_by_date('30/01/2020', '7/04/2020',state='tg', daily=True, title='daily count plot of confirmed cases between 30/1/2020 and 7/4/2020 
            of telengana',typeof='confirmed')

    * Visualize extra data with above plots

      * Sometime it may becomes important to visualize some data along with the above plots to have an idea or a clear view. That can also be done by 
        following

               viz.whole(state='wb', typeof='confirmed', extdata={'<keyname>': < your_data_points_list >})

       Just add an extra parameter named `extdata` which is a dictionary containing a list of values against a key value, which will be the name of the legend. More than one data can be passed with list of dictionaries. This parameter works with all of the above mentioned methods. Beside that, there are two more extra parameter `xlabel` and `ylabel` to set the x-axis and y-axis labels.


# Demography

In this section confirmed count cases can be seen for every state , every district or every city (if data available) with gender 

 * Get the data for a place and for a date

        from covdata.covidindia import Demographic_overview 
        obj = Demographic_overview(init)
        obj.demography(place='Delhi', date='all')
        obj.demography(place='Mumbai', date='06/08/2020')

The parameter `place` can take any district name or state name or city name.


            

        