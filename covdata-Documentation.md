## Usage

# Import the package

  `from covdata import covidindia`

# Print the Covid-19 India Dashboard

    from covdata.covidindia import initializer    
    init = initializer()

# See the gathered data

    * To get confirmed dataset as cumulative
    data = init.show_data(of='confirmed', daily=True)

        