## Deploy with Heroku

Deploy são todas as atividades necessárias para tornar sua aplicação disponível para uso em um servidor de aplicações. Para realizar essa tarefa utilizaremos o Heroku (uma plataforma de automatização de deploy).

##### Add bower install and gulp --production to composer.json

```bash
nano composer.json
```

```js
...
    "scripts": {
        ...
        "compile": [
            "./node_modules/.bin/bower install",
            "./node_modules/.bin/gulp --production"
        ]
    },
    ...
```

Estamos adicionando o comando compile ao composer. Este comando é utilizado pelo Heroku para instalar e compilar as dependências front-end.

Você também pode rodar o comando "composer compile" no terminal em seu ambiente local.

```bash
composer update
```

##### Add options to configure Redis through env

```bash
nano config/database.php
```

```php
    ...
    'redis' => [

        'cluster' => false,

        'default' => [
            'host'      => env('REDIS_HOST', '127.0.0.1'),
            'port'      => env('REDIS_PORT', '6379'),
            'password'  => env('REDIS_PASSWORD', ''),
            'database'  => 0,
        ],

    ],
    ...
```

O servidor Redis que utilizaremos no Heroku não segue a configuração padrão do Redis, até porque não é executado no mesmo ambiente que a aplicação.

##### Add procfile

```bash
nano Procfile
```

Procfile é um arquivo de especificação do que precisa ser executado para sua aplicação. Cada comando roda em em um dyno (um servidor) diferente.

```bash
web: vendor/bin/heroku-php-apache2 public/
worker: php artisan queue:listen
```

##### Add deploy with Heroku to Git

```bash
git add .
git commit -m "Add deploy with Heroku"
```

##### Create Heroku App

```bash
heroku create
```

O Heroku possui uma toolbelt que facilita a manipulação do app no servidor.

##### Set buildpacks (Node must be the first)

```bash
heroku buildpacks:set https://github.com/heroku/heroku-buildpack-php
heroku buildpacks:add --index 1 https://github.com/heroku/heroku-buildpack-nodejs
```

Aqui definimos quais linguagens utilizaremos em nosso servidor. Configuramos o NodeJS para executar primeiro, para que o NPM instale as dependências antes de rodar composer compile.

##### Get host name

```bash
export HOST_NAME_HEROKU=`heroku info -s | grep domain_name | cut -d= -f2`
```

##### Add host name to Recaptcha domains

```bash
open https://www.google.com/recaptcha/admin#list
```

##### Create database and Redis

```bash
heroku addons:create heroku-postgresql:hobby-dev
heroku addons:create heroku-redis:hobby-dev
```

Heroku addons são serviços que possuem um integração com o servidor do Heroku.

Utilizaremos o heroku-postgresql como nosso banco de dados e heroku-redis como nosso servidor redis.

O Heroku não tem suporte ao banco de dados SQLite, pois ele não possui um sistema de dados persistente. A cada novo deploy para o Heroku, uma nova máquina é alocada para rodar a aplicação, e todos os dados são descartados. Por isso, utilizaremos o Postgres como banco de dados.

##### Get Postgres and Redis connection info

```bash
heroku config:get DATABASE_URL
```

```bash
heroku config:get REDIS_URL
```

##### Set ENV variables to Heroku

```bash
heroku config:set \
       APP_DEBUG=false \
       APP_ENV=production \
       APP_KEY= \
       APP_LOG=single \
       APP_URL=http://$HOST_NAME_HEROKU \
       CACHE_DRIVER=redis \
       HOST_NAME=$HOST_NAME_HEROKU \
       DB_CONNECTION=pgsql \
       DB_DATABASE= \
       DB_HOST= \
       DB_PASSWORD= \
       DB_USERNAME= \
       MAIL_DRIVER=smtp \
       MAIL_HOST=$MAIL_HOST \
       MAIL_PORT=$MAIL_PORT \
       MAIL_USERNAME=$MAIL_USER \
       MAIL_PASSWORD=$MAIL_PASS \
       MAIL_ADDRESS=youruser@yourmail.com \
       MAIL_NAME="Laravel Apz" \
       QUEUE_DRIVER=redis \
       RECAPTCHA_PUBLIC_KEY=$RECAPTCHA_PUBLIC_KEY \
       RECAPTCHA_PRIVATE_KEY=$RECAPTCHA_PRIVATE_KEY \
       REDIS_HOST= \
       REDIS_PASSWORD= \
       REDIS_PORT= \
       SESSION_DRIVER=file
```

##### Push to Heroku and migrate

```bash
git push heroku master
heroku run php artisan migrate
```

Cada push para o Heroku será o deploy de uma nova versão da aplicação.

Como o banco de dados está vazio precisamos rodar as migrações.

##### Start worker dyno

```bash
heroku ps:scale worker=1
```

O Web é iniciado por padrão, mas o worker temos que iniciar manualmente. Podemos iniciar varias instâncias tanto para o servidor web, quanto para o worker.

##### Add scheduler to run commands on every hour

```bash
heroku addons:create scheduler:standard
heroku addons:open scheduler
```

Precisamos que o comando que atualiza a temperatura seja executado de tempos em tempos para garantir que as informações estejam atualizadas.

```bash
php artisan schedule:run
```

![Set scheduler on Heroku](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/heroku-scheduler.png)

##### Open the app

```bash
heroku open
```

##### Add Papertrail

```bash
heroku addons:create papertrail
heroku addons:open papertrail
```

Papertrail é uma plataforma que facilita a visualização dos logs da aplicação.

##### Next step: [Deploy with Forge](https://github.com/jp7internet/laravel-apz/wiki/Deploy-with-Forge)
