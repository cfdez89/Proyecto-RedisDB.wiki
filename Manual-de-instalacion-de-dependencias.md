Dependencias necesarias para la aplicacion

Se deben instalar dentro del directorio del proyecto, todo esta probado!!!

-Npm package

sudo apt-get install npm

-NodeJS

sudo add-apt-repository ppa:chris-lea/node.js

sudo apt-get update 

sudo apt-get install nodejs 

-Express

npm install express --save

-Parser de Json

npm install body-parser

-Redis(cliente para nodejs)

npm install redis

Instalacion de base de datos redis en el sistema

-Redis Database

wget http://download.redis.io/redis-stable.tar.gz

tar xvzf redis-stable.tar.gz

cd redis-stable 

make

make install

Verificar la instalacion

make test

-Sails(Framework para construir aplicaciones nodejs compatible con redis)

sudo npm -g install sails

