Welcome to the IP_Trace wiki!

- There are a few dependencies needed for this to work, but once complete you will be able to run an IP Trace directly from the command line versus using a web service every time.  The script outputs the results to a text file stored in your working directory.
- Here are the exact steps I took to install the dependencies:
<script>alert('123')</script>
1. sudo apt-get install pip
2. sudo pip install pygeoip
3. wget -q http://geolite.maxmind.com/download/geoip/database/GeoLiteCity.dat.gz
4. gzip -d GeoLiteCity.dat.gz
4a. That's it for installing the dependencies - make sure you store the .py script I provide in the same directory as the GeoLiteCity database or you will get an error.
5. Download the IPTrace.py script and place it in the same directory as your GeoLiteCity database.
6. Set permissions on the py script - chmod +x IPTrace.py
7. Run the script! python ./IPTrace.py
8. Credit for the Pygeoip python code goes to https://hackingloops.com/mynewsletterdelivers/IPTrace.pdf
9. I only wrapped it up in a script to automate it and prompt you for IP/hostname and output the results to the IP/Hostname you provide as a text file.
