This guide assumes you have already installed Git and Docker on your machine. If any of the two is missing (or both), you will not be able to clone and run the website. Please visit the links and download an up-to-date version of the two. If you are using Windows, it's especially important that you follow the guide for installing Git:
- [Git installation guide](https://github.com/RubikVN/RubikVNdotOrg/wiki/Installing-Git)
- [Docker official documentation](https://docs.docker.com/)

## Before cloning

```bash
git --version
docker --version
```

If any of the two commands outputs an error message. Please check your installation of the corresponding software. In addition, if you have a MySQL process running, it's a good idea to temporarily turn it off, so that your 3306 port will not be occupied.

## Clone the repository

In your terminal. Change directory to where you want to keep the repo using `cd`, and run the following commands:
```bash
mkdir rubikvn
cd rubikvn
git clone https://github.com/RubikVN/RubikVNdotOrg.git .
```

## Starting Docker containers

Once you are in rubikvn directory. Start docker build with:

```bash
docker-compose up -d --build
```

Go grab a coffee, and wait for about 5 minutes, depending on your internet connection.

## Initialize a database

If you're on Linux or Mac:
```bash
bash scripts/setup_db.sh
```

On Windows (since you have bash integrated with the command prompt):
```bash
bash scripts\setup_db.sh
```
## Restart the web server

```bash
docker-compose restart
```

## Visit the website

Open your favorite web browser and go to `localhost:8000/`, you will see the home page of RubikVN (psst: at the moment it's quite lame). Please note that some function may not be behaving as expected because you have not populated the database, such as login via OAuth. 

## Login

When the database is empty, Results page is accessible but it won't return any valuable information. Meanwhile login will not even work at all due to a foreign key constraint in the database. Check our Wiki on [Importing WCA database](https://github.com/RubikVN/RubikVNdotOrg/wiki/Importing-WCA-database) for a resolution.

After the database has been imported. Go to the home page and click Login at the top right corner. You will be redirected to WCA staging website. We are using the subdomain https://staging.worldcubeassociation.org instead of www for development. The models used for both domains are the same so we can safely use the former for testing.

When you're prompted to log in, read the hint above the submit button. **Your normal username and password will not work there**. After logging in to WCA website, simply authorize the application (which is our site) and you will be redirected back to RubikVN, with your status now changed to logged in.