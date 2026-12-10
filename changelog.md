# Changelog


## v1.1.2

_(most recent changes are listed on top):_  
* made the route URL for the notifications service worker specific to the TodoNotes plugin
* fixed serving the service worker through a public method to avoid URL redirection issues

## v1.1.1

_(most recent changes are listed on top):_  
* due to newer and tightened security restrictions within the `nginx.conf` of the KB docker image after **v1.2.54**, it was necessary to reimplement the way that the notes notifications' `service_worker` script is deployed and registered on the client

## v1.1.0

_(most recent changes are listed on top):_  
* implemented properly accessing the users' note lists through their dashboards when using ADMIN privileges
* multiple style fixes for visual consistency
* fixed properly hiding the KB filters toolbar
* adjustment for drag & drop sensitivity when reordering note lists or notes
* added "v n" keyboard shortcut in project header for switching to `Notes` tab
* fixed the reference links in the INSTALL instructions

## v1.0.2

_(most recent changes are listed on top):_  
* fixed issues in order to handle KB installed in a subfolder
* fixed email notifications to properly workaround the WysiwygMDEditor rendering

## v1.0.1

_(most recent changes are listed on top):_  
* changed the drag handle icon for mobile
* added a `move` cursor for reordering tabs by dragging in desktop browsers
* small fixes in README and INSTALL

## v1.0.0

_(most recent changes are listed on top):_  
* Initial release of the TodoNotes ! 🥳

---

Read the [**Plugin Installation**](INSTALL.md "View Installation instructions") or view the [**README**](README.md "View README")
