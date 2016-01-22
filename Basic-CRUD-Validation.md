## Basic CRUD Validation

##### Generate article request for validation

```bash
php artisan make:request ArticleRequest
```

Uma form request é uma classe que contém a lógica das validações. 

Validações são úteis para garantir que os dados salvos são válidos para sua aplicação.

##### Add validations rules and change authorize to return true

```bash
nano app/Http/Requests/ArticleRequest.php
```

```php
    ...
    public function authorize()
    {
        return true;
    }

    public function rules()
    {
        return [
            'title' => 'required|min:3',
            'content' => 'required',
        ];
    }
    ...
```

As lógicas de validação são separadas por "|". Existem várias regras de validação [disponíveis] (https://laravel.com/docs/5.1/validation#available-validation-rules).

##### Change articles controller to use article request

```bash
nano app/Http/Controllers/ArticlesController.php
```

```php
namespace App\Http\Controllers;

use App\Http\Requests\ArticleRequest;
use App\Http\Controllers\Controller;
use App\Article;

class ArticlesController extends Controller
{
    ...
    public function store(ArticleRequest $request)
    ...
    public function update(ArticleRequest $request, Article $article)
    ...
}
```

No lugar da request genérica estamos utilizando a que acabamos de criar. Ela contém a validação dos campos para o nosso modelo.

##### Try to create invalid article using cURL

```bash
php artisan serve
```

```bash
curl -H "Accept: application/json" \
     http://localhost:8000/articles \
     --data "title=A" \
     --data "content=Article Content"
```

```bash
{"title":["The title must be at least 3 characters."]}
```

##### Create valid article using cURL

```bash
curl -H "Accept: application/json" \
     http://localhost:8000/articles \
     --data "title=Article Title" \
     --data "content=Article Content"
```

```bash
{"title":"Article Title","content":"Article Content"...}
```

##### Add articles validations to Git

```bash
git add .
git commit -m "Add articles validations"
```

##### Next step: [Views](https://github.com/jp7internet/laravel-apz/wiki/Basic-CRUD-Views)
