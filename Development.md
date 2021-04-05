<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400"></a></p>

# International Agents Portal
PHP Laravel project for HZ University of Applied Sciences international agents. Made by HBO-ICT students.

# Developing

This is a Laravel based app. Just follow the normal steps to setup your development environment.

## Commands to run

#### 1. Clone GitHub repo for this project locally 
```shell script
$ git clone https://github.com/404GNF/International-Agents-Portal.git
```

### 2. cd into your project
```shell script
$ cd International-Agent-Portal/
```

### 3. Install Composer Dependencies
```shell script
$ composer install
```

### 4. Install npm Dependencies
```shell script
$ composer install
```

### 4. Create a copy of your .env file
```shell script
$ cp .env.example .env
```

This will create a copy of the `.env.example` file in your project and name the copy simply `.env`.

### 5. Generate an app encryption key
Laravel requires you to have an app encryption key which is generally randomly generated and stored in your `.env` file. 
app will use this encryption key to encode various elements of your application from cookies to password hashes and 
more.

``` shell script
$ php artisan key:generate
```

If you check the `.env` file again, you will see that it now has a long random string of characters in the `APP_KEY` 
field. We now have a valid app encryption key.

### 6. In the .env file, add database information to allow Laravel to connect to the database
We will want to allow Laravel to connect to the database that you just created in the previous step. To do this, we must 
add the connection credentials in the `.env` file and Laravel will handle the connection from there.

In the `.env` file fill in the `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` options to match 
the credentials of the database you want to connect to. This will allow us to run migrations and seed the database in 
the next step.

### 7. Migrate the database
Once your credentials are in the `.env` file, now you can migrate your database.

``` shell script
$ php artisan migrate
```

It’s not a bad idea to check your database to make sure everything migrated the way you expected.

### 8. Seed the database
The repository has a seeding file setup, then now is the time to run the seed, which fills your database with starter 
or dummy data.

After the migrations are complete and you have the database structure required, then you can seed the database (which 
means add dummy data to it).

``` shell script
$ php artisan db:seed
```

## Authors

* **Aadya Gautam** - [gaut0003](https://github.com/gaut0003)
* **Melvin Scheele** - [TophatPigeonno](https://github.com/TophatPigeonno)
* **Andrew Rozs** - [RYe01](https://github.com/RYe01)
* **Bogomil Dochev** - [BogomilDochev](https://github.com/BogomilDochev)
* **Jonah Zwanenburg** - [JoanWithTehBone](https://github.com/JoanWithTehBone)
* **Axel Zublena** - [AxelZublena](https://github.com/AxelZublena)
