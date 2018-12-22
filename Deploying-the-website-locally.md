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