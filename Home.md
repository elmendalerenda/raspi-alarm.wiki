
# Requirements and installation steps

## Raspbian with wireless internet

* [SO images](https://www.raspbian.org/RaspbianImages)
* [setup wireless manual](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)

## Ruby
 Install [rvm](https://rvm.io/rvm/install) and last ruby with
```bash
curl -sSL https://get.rvm.io | bash -s stable --ruby
``` 

## Music Server: Mopidy
* [Mopidy installation instructions](https://docs.mopidy.com/en/latest/installation/raspberrypi/) and [run as a service instruction)[https://docs.mopidy.com/en/latest/service/]
* [Web client](https://docs.mopidy.com/en/latest/ext/web/#mopidy-musicbox-webclient)

For setting alarms based on Spotify playlists you must install the [mopidy-spotify](https://github.com/mopidy/mopidy-spotify) extension (spotify premium required). Consider installing this package with pip, that will require the python-dev package.




 
