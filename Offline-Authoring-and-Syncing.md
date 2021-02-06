The following article describes offline authoring and sync support for CIMS Mobile and CIMS Forms.

## Overview

Because the CIMS is intended to function in environments that may not have constant power or networking, both the Mobile and Forms apps support loading campaign definitions, data, and forms directly onto the mobile computing device. It is also worth noting that the way this works has recently changed due to the apps migrating to using scoped storage, now required for apps in recent versions of Android.

### Installing a campaign offline

To load a campaign offline, you need to do the following:

  * connect a cable to your phone/tablet
  * browse to the device's media folder on your computer once connected
  * navigate to Android/data/org.cimsbioko/files
  * drag or copy/paste your campaign file into the directory
  * rename it to 'campaign.zip'

After you do this, you will want to stop and start the app. Next time the Mobile app loads the campaign, it will be the one installed locally in this directory. You can use this to quickly make changes during the authoring process, rather than having to upload a campaign file to the server and download it.

### Installing data offline

To load data to a tablet offline, you need to do the following:

  * connect a cable to your phone/tablet
  * browse to the device's media folder on your computer once connected
  * navigate to Android/data/org.cimsbioko/files
  * drag or copy/paste your database into the directory
  * rename it to 'cims.db'
  * navigate to the fieldworker login page
  * open the menu and select "Download Data"
  * wait a moment and you should be prompted to install the data
  * say yes to install the data

You can use this to manually sync data updates to mobile devices when networking is not available or bandwidth is too expensive for syncing all tablets automatically.

### Installing forms offline

To install forms to a tablet offline, you need to do the following:

  * connect a cable to your phone/tablet
  * browse to the device's media folder on your computer once connected
  * navigate to Android/data/org.cimsbioko.forms/files/forms
  * drag or copy/paste the XForms xml definition into the directory 
  * open the CIMS Forms app
  * tap the "Fill Blank Forms" button
  * wait a moment and you should see the form added to the list

That is all you need to do. You can then include the form in your campaign file without having to manually download them from the server. This can be helpful when developing a new campaign, but you need to convert the forms to XML if you are using XLSForm. To do that, you can use the online service https://convert.cims-bioko.org.