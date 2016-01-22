## Basic CRUD

##### Generate model and migration for articles

```bash
php artisan make:model Article --migration
```

Comando que gera:
* Modelo: entidade que representa os dados e as regras de negócio.
* Migração do modelo: arquivo que ajuda no controle de versão da estrutura do banco de dados.

##### Add custom fields to migration up

```bash
nano database/migrations/*create_articles_table.php
```

```php
    ...
    public function up()
    {
        Schema::create('articles', function (Blueprint $table) {
            $table->increments('id');
            $table->string('title');
            $table->text('content');
            $table->timestamps();
        });
    }
    ...
```

Adicionamos os campos que precisamos para guardar os dados do artigo.

Timestamps cria os campos que armazenam as datas de criação e atualização de um registro.

##### Migrate database

```bash
php artisan migrate
```

Efetiva as mudanças estruturais do banco de dados.

##### Add list of fields that can be mass assign

```bash
nano app/Article.php
```

```php
class Article extends Model
{
    protected $fillable = ['title', 'content'];
}
```

Definimos os campos que podem ser alterados fora do modelo.

##### Create article using console

```bash
php artisan tinker
```

Comando que inicia o terminal com o ambiente de sua aplicação.

```bash
App\Article::create(['title' => 'Article Title', 'content' => 'Article Content']);
```

##### Generate articles controller

```bash
php artisan make:controller ArticlesController
```

O comando cria:
* Controller: responsável pela comunicação com o model e a view.

##### Add articles model bind

```bash
nano app/Providers/RouteServiceProvider.php
```

```php
...
    public function boot(Router $router)
    {
         parent::boot($router);
         $router->model('articles', 'App\Article');
    }
...
```
Model bind é uma forma automatizada de criar objetos dado um ID. Aqui definimos qual modelo queremos a injeção de objetos. 

##### Add basic RESTfull methods for articles controller

```bash
nano app/Http/Controllers/ArticlesController.php
```

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Http\Requests;
use App\Http\Controllers\Controller;
use App\Article;

class ArticlesController extends Controller
{

    public function index()
    {
        return Article::all();
    }

    public function store(Request $request)
    {
        return Article::create($request->all());
    }

    public function show(Article $article)
    {
        return $article;
    }

    public function update(Request $request, Article $article)
    {
        $article->update($request->all());
        return $article;
    }

    public function destroy(Article $article)
    {
        return (string) $article->delete();
    }

}
```
Aqui estamos utilizando o model bind definido no passo anterior. Então, quando ocorrer uma requisição a articles/1, o framework irá criar um objeto ($article) do tipo artigo cujo ID seja 1.

Aqui definimos os métodos REST para manipulação dos dados de um artigo: 
* Index - Exibe todos artigos.
* Store - Cria uma artigo.
* Show - Exibe um artigo.
* Update - Atualiza um artigo.
* Destroy - Remove um artigo.

Por padrão o retorno de um model é exibido com JSON.

##### Add routes for articles

```bash
nano app/Http/routes.php
```

```php
Route::resource('articles', 'ArticlesController');
```
Rotas são um mapeamento entre a URL e o método do controller. Utilizando resource definimos todas as rotas REST.

##### Start the server

```bash
php artisan serve
```

##### Create article using cURL

```bash
curl -H "Accept: application/json" \
     http://localhost:8000/articles \
     --data "title=Article Title" \
     --data "content=Article Content"
```

```bash
{"title":"Article Title","content":"Article Content"...}
```

cURL é uma ferramenta que permite fazer requisições a partir do console.

##### List articles and check if the new record was created

```bash
curl -H "Accept: application/json" http://localhost:8000/articles
```

##### Remove article using cURL

```bash
curl -X DELETE \
     -H "Accept: application/json" \
     http://localhost:8000/articles/1
```


##### Add basic CRUD to Git

```bash
git add .
git commit -m "Add articles basic CRUD"
```

Adicione uma nova versão para a aplicação.

##### Next step: [Validation](https://github.com/jp7internet/laravel-apz/wiki/Basic-CRUD-Validation)
