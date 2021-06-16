<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400"></a></p>

# International Agents Portal
PHP Laravel project for HZ University of Applied Sciences international agents. Made by HBO-ICT students.

# Set up the application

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
$ npm install
```

### 5. Create a copy of your .env file
```shell script
$ cp .env.example .env
```

Edit `.env` so that the laravel framework can connect to your mysql database.

### 6. Generate an app encryption key
``` shell script
$ php artisan key:generate
```

### 7. Migrate & seed the database
``` shell script
$ php artisan migrate:fresh --seed
```

### 8. Create the storage symbolic link
``` shell script
$ php artisan storage:link
```

## Increase the maximum size of files uploaded
 * You will need to update `php.ini`. To locate the file on your computer/server, execute `php --ini` in your CLI.
 * Edit the following properties:
```shell
upload_max_filesize (we recommend 500M)
post_max_size (we recommend 500M)
```
 * If you use NGINX, add/edit `client_max_body_size` to your sever configuration.

## Adminstrator dashboard
 * Route: `{APP_URL}/admin`
 * Default email: `admin@admin.com`
 * Default password: `admin`