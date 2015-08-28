Managing ads displayed in the Librelio apps is possible using [DoubleClick for Publishers](https://www.google.com/dfp)

### Using a specific account or Librelio's

You can use either your own account, or Librelio's account as a "trafficker" (request an invitation from Librelio if  you are using Librelio's [paid plans](http://www.librelio.com/#pricing))


### Creating ad units

Ad Units need to be created in the [DFP console](https://www.google.com/dfp). There are 3 different types of ad units inside the Librelio app:

#### Startup interstitial

This interstitial is displayed when the app is opened. Use `[client]_[app]_startup` to name the ad unit (for example `niveales_wind_startup`)


#### Kiosk view banner

This banner is displayed wherever it has been set up on the kiosk view with [advanced customization](https://github.com/libreliodev/iOS/wiki/Advanced-Customization).

Use `[client]_[app]_[plistname]` to name the ad unit (for example `niveales_wind_Magazines`)

#### Banner inside pdf

Banners can be added inside pdf files as explained in the [Acrobat wiki](https://github.com/libreliodev/acrobat/wiki/Ad-module). 

Use `[client]_[app]_[id of your choice]` to name the ad unit (for example `niveales_wind_Wind355page20`)

