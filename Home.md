# Hardware Requirements
* A Raspberry Pi, any version
* SD Card >= 8Gb
* Speakers
* Wifi USB Adapter (optional)

# System Requirements and Installation steps

## Raspbian with wireless internet

* [SO images](https://www.raspbian.org/RaspbianImages)
* [setup wireless manual](https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md)

## Ruby
 Install [rvm](https://rvm.io/rvm/install) and last ruby with
```bash
$> curl -sSL https://get.rvm.io | bash -s stable --ruby
``` 
 bundler
```bash
$> gem install bundler
```
 and configure rvm to work with cron
```bash
$> rvm cron setup
```


## MPD Music Server: Mopidy
* [Mopidy installation instructions](https://docs.mopidy.com/en/latest/installation/raspberrypi/) and [run as a service instruction](https://docs.mopidy.com/en/latest/service/)
* [Web client](https://docs.mopidy.com/en/latest/ext/web/#mopidy-musicbox-webclient)

For setting alarms based on Spotify playlists you must install the [mopidy-spotify](https://github.com/mopidy/mopidy-spotify) extension (spotify premium required).

## Google Calendar API Authentication

Get the authorization to access your Google Calendar through the API. Follow the [instructions](https://developers.google.com/api-client-library/ruby/auth/web-app) and finally get a file named `client_secret.json` that the application needs in order to query Google.

## System Timezone
It is very important that the system's timezone matched the calendar timezone. To change the system timezone use
```bash
$> timedatectl list-timezones
$> timedatectl set-timezone 'your timezone'
``` 





 
