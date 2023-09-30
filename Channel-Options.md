# SEP Station in Mt. St Helens

```
net=CC&sta=SEP&loc=--&cha=BHE
```

# Channel Options

```
channel-options		:: 	(net=<network>) (sta=<station>) (loc=<location>) (cha=<channel>)
```
where:

  * `network` Seismic network name
  * `station` Seismic station name
  * `location` Location code. Use `loc=--` for empty location codes
  * `channel` Channel Code

# Network

[FDSN Network Codes](https://www.fdsn.org/networks/)

  * `IU` IRIS USGS Network
  * `UW` [University of Washington](https://www.fdsn.org/networks/detail/UW/)
  * `CC` [Cascade Chain Volcano Monitoring](https://www.fdsn.org/networks/detail/CC/)
  * `UO` [University of Oregon](https://www.fdsn.org/networks/detail/UO/)
  * `TA` [USArray Transportable Array](https://www.fdsn.org/networks/detail/TA/)
  * `PB` [Plate Boundary Observatory Borehole Seismic Network](https://www.fdsn.org/networks/detail/TA/)

# Station

 * [PNSN Stations](https://pnsn.org/network/stations/pnsn)
 * [PNSN Station List](https://pnsn.org/seismograms)
 * [PNSN Station Map](https://pnsn.org/seismograms/map)

Station [SEP](https://ds.iris.edu/mda/UW/SEP/) (September lobe, Mt. St. Helens) is located in Mt. St Helens crater.

# Location

Use `--` for empty location codes.

# Channel

  * Short Period (1Hz)
    * `EHZ` typically single vertical component
  * Strong Motion
    * `ENZ`, `HNZ` Vertical
    * `ENE`, `HNE` East-West horizontal
    * `ENN`, `HNN` North-South horizontal
  * Boardband (50Hz)
    * `BHZ`, `HHZ` Vertical
    * `BHE`, `HHE` East-West horizontal
    * `BHN`, `HHN` North-South horizontal




