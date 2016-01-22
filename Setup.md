# Setup

Abra o terminal para começarmos.

##### Create new Laravel project using composer

```bash
composer create-project laravel/laravel laravel-apz --prefer-dist
```
Composer é ferramenta de gerenciamento de dependências para o PHP. O comando é utilizado para criar um projeto a partir do pacote do Laravel. 

Laravel-apz é o nome dado ao projeto de nosso tutorial. Utilizamos o parâmetro "prefer-dist" porque queremos a versão mais estável do pacote.

##### Enter in the app directory

```bash
cd laravel-apz
```

##### Change .gitignore to ignore any .env except .env.example

```bash
nano .gitignore
```

```bash
.env*
!.env.example
```
.env é um arquivo que contém as variáveis de ambientes necessárias para nossa aplicação. Não é uma boa prática colocá-lo no controle de versão, visto que o arquivo pode conter senhas.

##### Change default database to sqlite

```bash
nano config/database.php
```

```php
'default' => env('DB_CONNECTION', 'sqlite'),
```

A fim de facilitar o processo utilizaremos o banco de dados SQLite. É um banco de dados que grava as informações em um arquivo, então não será preciso configurá-lo.

##### Create database

```bash
touch storage/database.sqlite
```
Crie o arquivo que conterá os registros do banco de dados.

##### Add database to .gitignore

```bash
echo '/storage/*.sqlite' >> .gitignore
```

Não colocaremos no controle de versão os dados, porque eles são dinâmicos.

##### Require PHP 5.5.x and HTML/Forms helpers via composer

```bash
composer require php:~5.5.0
composer require laravelcollective/html
```
Aqui definimos a versão do PHP que utilizaremos e instalamos o pacote para lidar com o HTML. Não existe um pacote com a mesma função dentro do Framework.

##### Add HTML and Forms helpers services providers and facades

```bash
nano config/app.php
```

```php
    'providers' => [
        ...
        Collective\Html\HtmlServiceProvider::class,
    ]
    ...
    'aliases' => [
        ...
        'Form'      => Collective\Html\FormFacade::class,
        'Html'      => Collective\Html\HtmlFacade::class,
    ]
```

Service provider é uma maneira de registrar os serviços que precisam ser iniciados. Aqui declaramos o pacote de HTML para podermos utilizá-lo.

##### Override tokensMatch to not use token when request wants JSON

```bash
nano app/Http/Middleware/VerifyCsrfToken.php
```

```php
    protected function tokensMatch($request)
    {
        if ($request->wantsJson()) {
            return true;
        }
        return parent::tokensMatch($request);
    }
```

CSRF Token é uma técnica utilizada para garantir que autenticidade da requisição, e assim evitar ataques [CSRF] (https://en.wikipedia.org/wiki/Cross-site_request_forgery). Para facilitar o processo não utilizaremos o token em requisições JSON.

##### Add options to configure log and url through env

```bash
nano config/app.php
```

```php
    ...
    'url' => env('APP_URL', 'http://localhost'),
    ...
    'log' => env('APP_LOG', 'single'),
    ...
```

Definimos os nomes das variáveis de ambiente para essas configurações.

##### Start Laravel server

```bash
php artisan serve
```

##### Open app in the browser

```bash
open http://localhost:8000
```

##### Create Git Repo, add all files and commit

```bash
git init
git add .
git commit -m "Basic Laravel app files"
```
Adicionamos uma versão inicial para nossa aplicação.

##### Next step: [Basic CRUD](https://github.com/jp7internet/laravel-apz/wiki/Basic-CRUD)
