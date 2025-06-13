Adding a 2nd (or more) Solar Analytics device with it's own integration to Home Assistant is totally possible.

First choose the configuration version required for the 2nd instance (or a copy with a different filename to your first instance - e.g. solar_analytics2.yaml), then:
 
* find: within the new file **sa_** and replace-all with **sa2_**
* find: **friendly_name: "** and replace-all with **friendly_name: "sa2**
* add: entries into your secrets file for **sa2_site_id**, **sa2_username **and **sa2_password **(where the username and password for the 2nd site may be the same as the 1st).
* add: into configuration.yaml, include another package file - e.g. **pack_2: !include solar_analytics2.yaml**
* goto: developer tools, **check configuration**, then **restart**.

If you find my work useful, please buy me a coffee ... thank you!

https://www.buymeacoffee.com/peter24x7
