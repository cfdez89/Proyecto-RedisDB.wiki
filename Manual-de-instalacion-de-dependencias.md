Dependencias necesarias para la aplicacion

Se deben instalar dentro del directorio del proyecto, todo esta probado!!!

- Npm package

sudo apt-get install npm

- NodeJS

sudo add-apt-repository ppa:chris-lea/node.js

sudo apt-get update 

sudo apt-get install nodejs 

- Express(framework para nodejs en la parte de servidor)

npm install express --save

- Parser de Json

npm install body-parser

- Redis(cliente para nodejs)

npm install redis
(en algunos casos sudo npm install hiredis)

Instalacion de base de datos redis en el sistema

- Redis Database

wget http://download.redis.io/redis-stable.tar.gz

tar xvzf redis-stable.tar.gz

cd redis-stable 

make

make install

Verificar la instalacion

make test

- Socket.IO(Framework para usar sockets)

sudo npm install socket.io

- Nohm(modelo para darle estructura a lo q vamos a guardar en la bd)

sudo npm install nohm

- AngularJS(framework del lado del cliente)

sudo npm install angularjs(yo no lo instale pues no lo reconocia la app, entonces lo mando a llamar desde el html, x lo q hace necesario tener internet)




