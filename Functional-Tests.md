## Functional Tests

##### Create a json file to simulate weather api

```bash
nano tests/_data/weather_test.json
```

```json
{"coord":{"lon":-46.65,"lat":-23.56},"sys":{"type":1,"id":4575,"message":0.0033,"country":"Brazil","sunrise":1435830559,"sunset":1435869130},"weather":[{"id":803,"main":"Clouds","description":"broken clouds","icon":"04d"}],"base":"cmc stations","main":{"temp":18,"pressure":1023,"humidity":77,"temp_min":18,"temp_max":18},"wind":{"speed":3.6,"deg":90},"clouds":{"all":75},"dt":1435842000,"id":7521912,"name":"","cod":200}
```

As condições que o teste é executado influenciam em sua resposta. Neste momento iremos simular o caso em que o servidor retorne uma resposta correta dos dados de temperatura. Para garantir tal condição estamos utilizando um arquivo JSON que simula o servidor.

Não devemos confiar no servidor original, ele pode demorar muito para responder. Isso aumentaria o tempo de espera de execução dos testes e/ou ocasionaria a falha no teste.

##### Generate test for WeatherApi

```bash
vendor/bin/codecept generate:test functional WeatherApi
```

##### Test WeatherApi update and cache

```bash
nano tests/functional/WeatherApiTest.php
```

```php
<?php

use App\WeatherApi;

class WeatherApiTest extends \Codeception\TestCase\Test
{
    /**
     * @var \FunctionalTester
     */
    protected $tester;

    protected function _before()
    {
    }

    protected function _after()
    {
    }

    // tests
    public function testUpdateFromApiWeather()
    {
        $json_test = basename(dirname(__DIR__)).'/_data/weather_test.json';
        $api = new WeatherApi;
        $data = $api->update($json_test);

        $this->assertEquals($data->temp, 18);
    }

    public function testCache()
    {
        $json_test = basename(dirname(__DIR__)).'/_data/weather_test.json';

        $api = new WeatherApi;
        $api->update($json_test);
        $update_date1 = $api->data()->updated_at;

        $api2 = new WeatherApi;
        $update_date2 = $api2->data()->updated_at;

        $this->assertEquals($update_date1, $update_date2);
    }
}
```

* testUpdateFromApiWeather: verifica se nossa API está recuperando as informações corretamente. Para isso, utilizamos nossa API com o JSON do teste.
* testCache: confere se as informações no cache estão de acordo com a ultima atualização. Apenas verificamos se a data da nova instância coincide com a data de atualização.

##### Run Redis server

```bash
redis-server
```

##### Run Codeception

```bash
vendor/bin/codecept run functional
```

```bash
Codeception PHP Testing Framework v2.1.1
Powered by PHPUnit 4.7.7 by Sebastian Bergmann and contributors.

Functional Tests (2) ------------------------------------------------------------------------------------------------------
Test update from api weather (WeatherApiTest::testUpdateFromApiWeather)                                              Ok
Test cache (WeatherApiTest::testCache)                                                                               Ok
---------------------------------------------------------------------------------------------------------------------------

Time: 239 ms, Memory: 22.50Mb

OK (2 tests, 2 assertions)
```

##### Add factory for authors and articles

```bash
nano database/factories/ModelFactory.php
```

```php
...

$factory->define(App\Author::class, function ($faker) {
    return [
        'name' => $faker->name,
        'email' => $faker->email
    ];
});

$factory->define(App\Article::class, function ($faker) {
    return [
        'title' => $faker->sentence($nbWords = 4),
        'content' => $faker->paragraph($nbSentences = 3)
    ];
});
```

A fim de garantir que existam Artigos e Autores para serem utilizados nos testes, criamos model factories que irão construir objetos conforme as especificações atribuídas. Assim, conseguimos eliminar a necessidade de criar um novo objeto em cada teste em que é preciso determinado Artigo ou Autor. 

Aqui fazemos o uso de um de um objeto faker que nos proverá dados da maneira que precisamos. Assim, podemos garantir que os dados respeitem certas condições (necessárias para o teste), sem que seja preciso deixá-los de forma fixa na Factory.

##### Add helper for create an author

```bash
nano tests/_support/FunctionalTester.php
```

```php
class FunctionalTester extends \Codeception\Actor
{
    use _generated\FunctionalTesterActions;

    public function haveAuthor()
    {
        return factory(App\Author::class)->create();
    }
}
```

##### Generate test for AuthorController

```bash
vendor/bin/codecept generate:cest functional AuthorController
```

##### Tests for create and edit with author controller

```bash
nano tests/functional/AuthorControllerCest.php
```

```php
<?php
use Carbon\Carbon;

class AuthorControllerCest
{
    public function _before(FunctionalTester $I)
    {
        Artisan::call('db:truncate');
        $I->haveHttpHeader('Accept', 'application/json');
    }

    public function _after(FunctionalTester $I)
    {
    }

    // tests
    public function createAnValidAuthor(FunctionalTester $I)
    {
        $attributes = ['name' => 'Author1', 'email' => 'debug@jp7.com.br'];
        $I->sendPOST('/authors', $attributes);
        $I->sendGET('/authors');
        $I->seeResponseContainsJson($attributes);
    }

    public function createAnInvalidAuthor(FunctionalTester $I)
    {
        $attributes = ['name' => 'Author2', 'email' => 'debug'];
        $I->sendPOST('/authors', $attributes);
        $I->sendGET('/authors');
        $I->dontSeeResponseContainsJson($attributes);
    }

    public function editAnAuthorWithValidAttributes(FunctionalTester $I)
    {
        $author = $I->haveAuthor();
        $attributes = ['name' => 'Updated Author1', 'email' => 'debug+updated@jp7.com.br'];
        $I->sendPUT('/authors/' . $author->id, $attributes);
        $I->sendGET('/authors');
        $I->seeResponseContainsJson($attributes);
    }

    public function editAnAuthorWithInvalidAttributes(FunctionalTester $I)
    {
        $author = $I->haveAuthor();
        $attributes = ['id' => $author->id, 'name' => 'Updated Author2', 'email' => 'debug'];
        $I->sendPUT('/authors/' . $author->id, $attributes);
        $I->sendGET('/authors');
        $I->dontSeeResponseContainsJson($attributes);
    }
}
```

_before é um método especial executado antes de cada teste. Utilizamos ele para garantir que o banco de dados esteja vazio e nossa requisição peça um JSON. 

Os testes consistem em criar e editar um autor, um respeitando os requisitos da validação e outro não. Verificamos se os JSONs das respostas contém o autor inserido/alterado (quando válidas) e se não tem (quando inválidas). 

##### Run the server

```bash
php artisan serve --env=testing
```

##### Run Codeception

```bash
vendor/bin/codecept run functional
```

```bash
Codeception PHP Testing Framework v2.1.1
Powered by PHPUnit 4.7.7 by Sebastian Bergmann and contributors.

Functional Tests (6) ----------------------------------------------------------------------------------------------------------------------
Create an valid author (AuthorControllerCest::createAnValidAuthor)                                                                   Ok
Create an invalid author (AuthorControllerCest::createAnInvalidAuthor)                                                               Ok
Edit an author with valid attributes (AuthorControllerCest::editAnAuthorWithValidAttributes)                                         Ok
Edit an author with invalid attributes (AuthorControllerCest::editAnAuthorWithInvalidAttributes)                                     Ok
Test update from api weather (WeatherApiTest::testUpdateFromApiWeather)                                                              Ok
Test cache (WeatherApiTest::testCache)                                                                                               Ok
-------------------------------------------------------------------------------------------------------------------------------------------

Time: 1.6 seconds, Memory: 33.75Mb

OK (6 tests, 6 assertions)
```

##### Add functional tests to Git

```bash
git add .
git commit -m "Add functional tests"
```

Para não deixar o tutorial demasiadamente longo, não faremos testes para todo o sistema. Porém, é recomendável que se tenha cobertura para grande parte do código.

##### Next step: [Acceptance Tests](https://github.com/jp7internet/laravel-apz/wiki/Acceptance-Tests)
