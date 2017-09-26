Start Larvel Project - php artisan serve   / php artisan serve --host=0.0.0.0 --port=8000   /  php artisan serve --host=192.168.50.8


Down Website for maintenance : php artisan down 

Up Website : php artisan up 

Clear Cache  : php artisan cache::clear

Create new Controller : php artisan make:controller ClientController

Create new model with database migrant : php artisan make:model Modelname -m

Artisian Tinker 
 - php artisan tinker 
 - namespace App;
 - $client = new Client();
 - $client->all();
 - $client->where('id',1)->get()

 - $client->insert([
      'name' => 'gayan gona',
       'email' => 'manika@email.com'
]}