Welcome to the OffroadTrails wiki!

****WARNING****
This was running as of 2/2/2017 but its not very stable and was really made just for me to play around with python for the first time.

Just created this because I didn't like how hard it was to find offroad trails from this website. Script just gets some of the basic data from their site and inserts it into a mysql db. This also downloads the pictures and puts the in an images folder.

To get it running you'll need a python sdk and mysql installed.

Once those are running if you're using linux run this command to get mysql_config setup:

`sudo apt-get install libmysqlclient-dev`

After that run:

'pip install -r requirements.txt' 

in the root directory. This will install all the needed packages to run the script. Now go into the sql package and run the query to create the table in your mysql server.

Now all you have left to do is supply dataScraper.py with your mysql userName and password. There at the top of the file.
