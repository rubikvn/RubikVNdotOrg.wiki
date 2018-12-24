This Wiki will go through the steps to populate the MySQL database used for our website. There are two sources from which you can get your needed data: WCA database export or a prepared sample database. The second option give you possibly outdated data but is faster and much more lightweight: It's only a ~6MB SQL script while the WCA export may take about 400MB.

- [Importing from WCA website](importing-from-wca-website)
- [Importing a prepared database](importing-a-prepared-database)

## Importing from WCA website

Either way involves downloading an existing database. The first option is basically downloading the WCA database export to your computer, extract all the information you need to a database that will be used for our website with a SQL script. It is relatively slow, depending on your internet connection and your computer speed (about 2 minutes on our production server, 5 minutes on my local computer). 

I have written a script that can be used to automate this option (does not make it faster, just requires less labor). You will need to install a tool called wget in order to run the script. The command line tool is available to install on most platforms:
- Ubuntu: `sudo apt install wget`
- MacOS: `brew install wget`
- Windows: Download executables from http://gnuwin32.sourceforge.net/packages/wget.htm

After getting wget. Open your terminal inside RubikVNdotOrg directory and run:
```bash
bash scripts/db_import.sh        # For Linux or MacOS
```

or
```bash
bash scripts/db_import.win.sh    # For Windows
```

Hopefully it will work. Otherwise here are what the scripts try to achieve, so you can do it manually:
- Download the database export from https://www.worldcubeassociation.org/results/misc/WCA_export.sql.zip
- Extract the zip file in your local computer.
- Copy the SQL scripts to Docker container:
```bash
docker cp <path-to-rubikvn>/RubikVNdotOrg/db/vn_db_import.sql rbvn_mysql_database:/root
docker cp <path-to-wca-sql-script>/WCA_export.sql rbvn_mysql_database:/root
```
- Run the WCA SQL script on a newly created database:
```bash
cd <path-to-rubikvn>
docker-compose up -d db
docker-compose exec db /bin/bash -c "mysql -e 'DROP DATABASE IF EXISTS wca'"
docker-compose exec db /bin/bash -c "mysql -e 'CREATE DATABASE wca'"
docker-compose exec db /bin/bash -c "mysql -u root --default-character-set=utf8mb4 wca < /root/WCA-export.sql"
docker-compose exec db /bin/bash -c "mysql -u root < /root/vn_db_import.sql"
```
- Running migrations:
```bash
docker-compose up -d web
docker-compose exec web python manage.py migrate
docker-compose restart
```

## Importing a prepared database

If you just want some dummy records that can be used to test the behaviour of our website. Download the prepared database from [here](https://drive.google.com/file/d/1TEvUkO5cNS_JG6RkwNrN7XIZeGWWi85n/view?usp=sharing) and run these commands in your terminal:

```bash
cd <path-to-rubikvn>
docker-compose up -d db
docker cp <path-to-downloaded-file>/rubikvn_init.sql rbvn_mysql_database:/root
docker-compose exec db /bin/bash -c "mysql -e 'DROP DATABASE IF EXISTS rubikvn'"
dokcer-compose exec db /bin/bash -c "mysql -r 'CREATE DATABASE rubikvn'"
docker-compose exec db /bin/bash -c "mysql -u root --default-character-set=utf8mb4 rubikvn < /root/rubikvn_comp307.sql"
docker-compose run web python manage.py migrate
docker-compose up -d
```

Now from your browser, go to `localhost:8000/results` and see if there's any entry in the ranking table, or perform a login using OAuth authorization. If you can be redirected back to our website after giving permissions to the application, it means the database has been successfully populated.