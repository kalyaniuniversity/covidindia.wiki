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

        