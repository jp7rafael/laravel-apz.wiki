## Continuous Integration

Code coverage é uma medida para especificar quantas (e também quais) linhas do código foram utilizadas durante o teste. O objetivo é mensurar quanto da implementação foi testado.

##### Install xdebug for code coverage

```bash
brew install php55-xdebug
```

Xdebug é uma extensão do PHP que permite a depuração de código. 

##### Configure xdebug

```bash
echo "remote_enable=on" >> /usr/local/etc/php/5.5/conf.d/ext-xdebug.ini
echo "remote_handler=dbgp" >> /usr/local/etc/php/5.5/conf.d/ext-xdebug.ini
echo "remote_host=localhost" >> /usr/local/etc/php/5.5/conf.d/ext-xdebug.ini
echo "remote_port=8000" >> /usr/local/etc/php/5.5/conf.d/ext-xdebug.ini
```

Estamos configurando o endereço do nosso servidor para que o Xdebug possa se conectar a ele.

##### Require the Codeception c3 package with its commands using composer (Coverage with Selenium)

```bash
nano composer.json
```

```js
...
"require-dev": {
    ...
    "codeception/c3": "2.*"
},
"scripts": {
    "post-install-cmd": [
        ...
        "Codeception\\c3\\Installer::copyC3ToRoot"
    ],
    "post-update-cmd": [
        ...
        "Codeception\\c3\\Installer::copyC3ToRoot"
    ]
}
...
```

C3 é uma extensão para o Codeception que permite fazer a cobertura do código em um servidor remoto. Ele fará uso do xdebug para verificar quais linhas do código foram executadas, mesmo o código rodando de forma separada da suíte de testes.

post-install-cmd é o lugar aonde definimos os commandos que serão executados após o composer install. Estamos copiando o script C3 para raiz do projeto, pois é aonde ele foi pensado para funcionar.

##### Install c3

```bash
composer update
```

##### Add c3.php to .gitignore

```bash
echo 'c3.php' >> .gitignore
```

Não versionaremos código já controlado pelo composer.

##### Load c3 in your application

```bash
nano public/index.php
```

```php
...
$app = require_once __DIR__.'/../bootstrap/app.php';

if (env('APP_ENV') == 'testing') {
    require __DIR__.'/../c3.php';
}
...
```

É necessário carregar o C3 no bootstrap da aplicação, visto que o mesmo não possui um service provider.

##### Configure test coverage

```bash
nano codeception.yml
```

```yml
...
coverage:
    enabled: true
    c3_url: 'http://localhost:8000'
    include:
        - app/*
```

##### Run Redis server

```bash
redis-server
```

##### Run the server

```bash
php artisan serve --env=testing
```

##### Run Selenium server

```bash
selenium-server
```

##### Run test coverage

```bash
vendor/bin/codecept run --coverage --coverage-xml --env=testing
```

Executamos os testes com os parâmentros para gerar a cobertura do código e especificamos o formato desejado. Os testes demoraram um pouco mais que o comum para finalizarem.

```bash
...
OK (10 tests, 10 assertions)

Code Coverage Report:
  2015-07-17 17:14:26

 Summary:
  Classes: 48.39% (15/31)
  Methods: 30.77% (16/52)
  Lines:   32.02% (65/203)
...
XML report generated in coverage.xml
```

##### Configure Code Climate

Aqui vamos automatizar o code coverage utilizando o Code climate.

The follow steps require that you pushed your repository to GitHub.

```bash
open https://codeclimate.com/github/signup
```

![Add repository in codeclimate](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/codeclimate-add-github-repository.png)

##### Get CODECLIMATE_REPO_TOKEN and export it in the shell

![Get key for code coverage](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/codeclimate-code-coverage-key.png)

```bash
export CODECLIMATE_REPO_TOKEN=XXXXXXXXXXXXXXXX
```

Identificação necessária para o projeto no code climate.

##### Move code coverage report XML to Code Climate path

```bash
mkdir build
mkdir build/logs/
cp tests/_output/coverage.xml build/logs/clover.xml
echo "build" >> .gitignore
```
Code climate espera que o relatório esteja nesse caminho (padrão do PHPUnit).

##### Add Code Climate configuration file

```bash
nano .codeclimate.yml
```

```yml
languages:
  PHP: true
  JavaScript: true
exclude_paths:
 - ".bowerrc_files/*"
 - ".bootstrap/cache/*"
 - "node_modules/*"
 - "public/*"
 - "storage/*"
 - "tests/_data/*"
 - "tests/_output/*"
 - "tests/_support/*"
 - "vendor/*"
```

Apenas queremos que ele teste nosso código, então eliminamos dependêcias e códigos gerados.

##### Add Code Climate test reporter with composer

```bash
composer require codeclimate/php-test-reporter
```

##### Send the coverage report to Code Climate

```bash
./vendor/bin/test-reporter
```

```bash
Test coverage data sent.
```

##### Check result

![Codeclimate status](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/codeclimate-feed.png)


Vamos automatizar a execução dos testes através do codeship.

##### Get Selenium script for Codeship

```bash
wget https://raw.githubusercontent.com/codeship/scripts/master/packages/selenium_server.sh
```

##### Open Codeship

```bash
open https://codeship.com/projects
```

##### Create a new project from GitHub

![Codeship new project](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/codeship-add-github-repository.png)

##### Choose test settings

![Codeship test settings](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/codeship-settings.png)

##### Change the configuration as follow (Setup Commands)

Do not forget to replace YOUR_APP_KEY.

```bash
## Set env variables
export APP_ENV=testing
export APP_DEBUG=true
export APP_KEY=YOUR_APP_KEY
export SQLITE_FILE=testing.sqlite

## Set php version through phpenv. 5.3, 5.4 and 5.5 available
phpenv local 5.5

## Install dependencies through composer
composer install --prefer-source --no-interaction

## Install app node packages, bower and gulp
npm install

## Install app bower packages
bower install --config.interactive=false

## Compile assets
gulp --production

Quando executamos o gulp com o parâmetro production estamos permitindo a minificação dos arquivos. Minificação é uma técnica que remove todos os carecteres não necessários, como espaços em branco, novas linas, comentários, etc. Ele faz com que os arquivos possuam um tamanho menor, porém deixa mais difícil a depuração do código.

## Database
touch storage/testing.sqlite
php artisan migrate --env=testing
```

Deixamos pré configurado tudo que precisa ser feito antes de executar nossa aplicação e a execução dos testes.

##### Configure test pipelines

```bash
## Start server
php artisan serve >/dev/null 2>&1 &
sh selenium_server.sh

## Run tests
vendor/bin/codecept run --no-interaction --fail-fast
```

##### Add continuous integration to Git and push it to GitHub

```bash
git add .
git commit -m "Add code coverage, Codeship and Code Climate"
git push -u origin master
```

Cada push para o Github será um gatilho para execução dos testes.

##### Open Codeship and check the result

```bash
open https://codeship.com/projects
```

![Codeship Result](https://raw.githubusercontent.com/wiki/jp7internet/laravel-apz/images/codeship-result.png)

Tip: If you changed some configuration and got any problem, try to click on "Reset Dependency Cache"

##### Next step: [Deploy with Heroku](https://github.com/jp7internet/laravel-apz/wiki/Deploy-with-Heroku)
