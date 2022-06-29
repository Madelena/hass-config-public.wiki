## Hardware ("Unison")

- [Raspberry Pi 4 Model B 640bit - 4G RAM - with Aluminum Alloy Case](https://www.amazon.com/gp/product/B083XH138X)
- Corsair 128GB SSD
  - [StarTech.com SATA to USB Cable](https://www.amazon.com/gp/product/B00HJZJI84/)
- ConBee II - ZigBee Dongle
- Gateways
  - Insteon hub
  - Philips Hue hub

## Ecosystem

* Viewscreens (["Showxatings"](https://www.reddit.com/r/TheExpanse/comments/94oofn/what_does_showxating_mean/))
  * Windows 10 PCs with touch screens showing HA on Edge browser
  * [ESP32 with Waveshare ePaper display using ESPHome](https://github.com/Madelena/esphome-weatherman-dashboard)
  * Android phones using HA Companion
  * Raspberry Pi and stretched bar display using HA REST API
  * Amazon Echo Show 8 showing HA on Silk browser
  * Android tablets using HomeHabit app
* Lights
  * Philips Hue bulbs and light strips
  * Insteon bulbs
* Switches
  * Insteon switches
  * Ikea Tradfri ZigBee switches and remotes
  * Tuya switches
* Energy Monitoring
  * Sengled ZigBee energy monitoring plugs
  * TP-Link power strip
* Environmental Sensors
  * Netatmo weather stations
  * Philips Hue motion sensors
  * Aqara ZigBee thermometers
* Climate Control
  * Dyson fans and air purifiers
  * Kenmore air conditioner
* Entertainment
  * Logitech Harmony Hub (["Terpsichora"](https://hunterxhunter.fandom.com/wiki/Neferpitou#Nen))
  * nVidia Shield TV
  * Google Chromecast TV
  * Yamaha MusicCast receiver
  * Amazon Echo Link
* Maintenance
  * iRobot Roomba
  * Aqara leak sensors
* Machines
  * Plex server
  * Prusa 3D printer (["Genesis"](https://memory-alpha.fandom.com/wiki/Genesis_Device))
  * Brother printers
* Misc
  * Ikea Tradfri ZigBee signal repeaters

## Native Integrations

Only notable ones are listed.

* CityBikes - for NYC Citibike station data
* FAA Delays
* Glances
* OpenSky Network - for tracking airplanes flying above me
* MQTT
* Network UPS Tools
* OctoPrint
* SQL
* Tomorrow.io
* Waze Travel Time - for tracking local traffic intensity
* ZHA - not Zaha Hadid Architects, but ZigBee for Home Assistant

### Custom integrations
- [Adaptive Lighting](https://github.com/basnijholt/adaptive-lighting) by @basnijholt, @RubenKelevra
- [Alexa Media Player](https://github.com/custom-components/alexa_media_player) by @alandtse, @keatontaylor
- [Anniversaries](https://github.com/pinkywafer/Anniversaries) by @pinkywafer
- [Browser Mod](https://github.com/thomasloven/hass-browser_mod) by 
- [Car Wash](https://github.com/Limych/ha-car_wash) by @Limych
- [Feedparser](https://github.com/custom-components/feedparser) by @iantrich
- [Generate Readme](https://github.com/custom-components/readme) by @ludeeus
- [Gtfs Realtime](https://github.com/zacs/ha-gtfs-rt) by @zacs
- [HACS](https://github.com/hacs/integration) by @ludeeus
- [Hass Favicon](https://github.com/thomasloven/hass-favicon) by 
- [Hass.Agent Mediaplayer](https://github.com/LAB02-Research/HASS.Agent-MediaPlayer) by @LAB02-Admin
- [Hass.Agent Notifier](https://github.com/LAB02-Research/HASS.Agent-Notifier) by @LAB02-Admin
- [Ics Calendar (Icalendar)](https://github.com/franc6/ics_calendar) by @franc6
- [Multiscrape](https://github.com/danieldotnl/ha-multiscrape) by @danieldotnl
- [Nws Alerts](https://github.com/finity69x2/nws_alerts) by @finity69x2
- [Nyc 311 Public Services Calendar](https://github.com/elahd/ha-nyc311) by @elahd
- [Power Calculation](https://github.com/bramstroker/homeassistant-powercalc) by @bramstroker
- [Skyfield Panel With Sun, Moon, And Planets](https://github.com/partofthething/ha_skyfield) by 
- [Thermal Comfort](https://github.com/dolezsa/thermal_comfort) by @dolezsa
- [Toogoodtogo](https://github.com/Chouffy/home_assistant_tgtg) by @chouffy
- [World'S Air Quality Index](https://github.com/pawkakol1/worlds-air-quality-index) by @pawkakol1

## REST APIs
* Bing Maps for local traffic map
* Goodservice.io / The Weekendest for NYC Subway stats
* Last.fm
* NOAA Space Weather
* National Weather Service (NWS)
* NYC Open Data
  * NotifyNYC
  * NYC 311 for parking suspensions
* PANYNJ for bridges and tunnels traffic
* Reddit
* [RocketLaunch.live](https://fdo.rocketlaunch.live/json/launches/next/5)
* Twitter
* WeatherUnderground.com Radar Map

### Lovelace Modules
- [Apexcharts Card](https://github.com/RomRider/apexcharts-card)
- [Auto Entities](https://github.com/thomasloven/lovelace-auto-entities)
- [Bar Card](https://github.com/custom-cards/bar-card)
- [Button Card](https://github.com/custom-cards/button-card)
- [Canary](https://github.com/jcwillox/lovelace-canary)
- [Card Mod](https://github.com/thomasloven/lovelace-card-mod)
- [Card Tools](https://github.com/thomasloven/lovelace-card-tools)
- [Circle Sensor Card](https://github.com/custom-cards/circle-sensor-card)
- [Decluttering Card](https://github.com/custom-cards/decluttering-card)
- [Fold Entity Row](https://github.com/thomasloven/lovelace-fold-entity-row)
- [Ha Floorplan](https://github.com/ExperienceLovelace/ha-floorplan)
- [Harmony Card](https://github.com/sbryfcz/harmony-card)
- [History Explorer Card](https://github.com/alexarch21/history-explorer-card)
- [Kiosk Mode](https://github.com/maykar/kiosk-mode)
- [Layout Card](https://github.com/thomasloven/lovelace-layout-card)
- [List Card](https://github.com/iantrich/list-card)
- [Logbook Card](https://github.com/royto/logbook-card)
- [Lovelace Animated Background](https://github.com/Villhellm/lovelace-animated-background)
- [Lovelace Card Templater](https://github.com/gadgetchnnel/lovelace-card-templater)
- [Lovelace Home Feed Card](https://github.com/gadgetchnnel/lovelace-home-feed-card)
- [Lovelace Media Art Background](https://github.com/TheLastProject/lovelace-media-art-background)
- [Lovelace Swipe Navigation](https://github.com/maykar/lovelace-swipe-navigation)
- [Mini Climate Card](https://github.com/artem-sedykh/mini-climate-card)
- [Mini Graph Card](https://github.com/kalkih/mini-graph-card)
- [Mini Media Player](https://github.com/kalkih/mini-media-player)
- [More Info Card](https://github.com/thomasloven/lovelace-more-info-card)
- [Multiple Entity Row](https://github.com/benct/lovelace-multiple-entity-row)
- [Mushroom](https://github.com/piitaya/lovelace-mushroom)
- [Sankey Chart Card](https://github.com/MindFreeze/ha-sankey-chart)
- [Slider Button Card](https://github.com/mattieha/slider-button-card)
- [State Switch](https://github.com/thomasloven/lovelace-state-switch)
- [Sun Card](https://github.com/AitorDB/home-assistant-sun-card)
- [Swipe Card](https://github.com/bramkragten/swipe-card)
- [Template Entity Row](https://github.com/thomasloven/lovelace-template-entity-row)
- [Uptime Card](https://github.com/dylandoamaral/uptime-card)
- [Vacuum Card](https://github.com/denysdovhan/vacuum-card)
- [Weather Chart Card](https://github.com/Yevgenium/weather-chart-card)

## Add-Ons

Only notable ones are listed.

- AdGuard Home
- AirCast
- ESPHome
- Glances
- Home Assistant Google Drive Backup
- InfluxDB
- MariaDB
- Mosquitto broker
- Network UPS Tools
- Node-RED
- Studio Code Server
- Terminal & SSH

## Add-On Repositories

* https://github.com/Poeschl/Hassio-Addons
* https://github.com/esphome/hassio
* https://github.com/bvlaicu/home-assistant-addons
* https://esphome.io
* https://github.com/zigbee2mqtt/hassio-zigbee2mqtt
* https://github.com/sabeechen/hassio-google-drive-backup

