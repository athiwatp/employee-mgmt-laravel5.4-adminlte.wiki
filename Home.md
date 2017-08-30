Welcome to the employee-mgmt-laravel5.4-adminlte wiki!


get source code at  https://github.com/hoadv/employee-mgm...
composer update

rename .env.example with .env

configure database on .env file

create a new database with name employees_db

create new tables with: php artisan migrate

create default user for system with: php artisan db:seed

php artisan key:generate

Execute: php artisan config:clear

Execute: php artisan serve