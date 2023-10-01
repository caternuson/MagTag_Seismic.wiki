# Data Sources

  * https://pnsn.org/pnsn-data-products
  * https://pnsn.org/pnsn-data-products/waveform-data
  * https://pnsn.org/spectrograms
  * https://service.iris.edu/

# Time Series

  * https://service.iris.edu/irisws/timeseries/1/
  * URL Builder: https://service.iris.edu/irisws/timeseries/docs/1/builder/

## SEP station on Mt St Helens

This ends up being a ~150MB txt file:
https://service.iris.edu/irisws/timeseries/1/query?net=CC&sta=SEP&loc=--&cha=BHZ&start=2023-09-28T00:00:00&end=2023-09-29T00:00:00&demean=true&format=ascii1
NOTE: `ascii1` does not include time values, use `ascii2` if needed