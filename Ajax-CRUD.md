## Ajax CRUD

##### Add jQuery and Rails UJS

```bash
bower install jquery --save
bower install jquery-ujs --save
```
JQuery é uma biblioteca JavaScript que simplifica as operações client side.

JQuery UJS é um biblioteca de suporte a JavaScript não intrusivo. Tem como objetivo separar o JavaScript da estrutura front end.

##### Add template for ajax requests

```bash
nano resources/views/layouts/ajax.blade.php
```

```php
@yield('content')
```

##### Create basic modal partial

```bash
nano resources/views/shared/modal.blade.php
```

```php
<div class="modal" id="modal">
    <div class="modal-dialog">
        <div class="modal-content">
            <div class="modal-body"></div>
        </div>
    </div>
</div>
```

Modal é um modelo HTML de um dialogo popup.

##### Add modal and app scripts to HTML layout

```bash
nano resources/views/layouts/html.blade.php
```

```php
        ...
        @include('shared.modal')
        <script type="text/javascript" src='/js/3rd-party.js'></script>
        <script type="text/javascript" src='/js/app.js'></script>
    </body>
</html>
```

##### Service provider / Add remote variable in ajax views / Change the boot method

```bash
nano app/Providers/AppServiceProvider.php
```

```php
...
use Illuminate\Support\ServiceProvider;
use Request;

class AppServiceProvider extends ServiceProvider
{

    public function boot()
    {
        view()->composer('*', function ($view) {
            $remote = Request::ajax() ? true : null;
            $template = $remote ? 'layouts.ajax' : 'layouts.html';
            $view->with(compact('remote', 'template'));
        });
    }
    ...
```

Aqui manteremos o template HTML como padrão, mas adicionaremos a possibilidade de utilizar outro template se a requisição for AJAX.

AJAX é uma maneira de enviar requisições assincronas utilizando o JavaScript. Removendo, assim, a necessidade de recarregar a página para completar a operação. 

##### Set data-remote true in the New Article button

```bash
nano resources/views/articles/index.blade.php
```

```php
    ...
    <h1>Articles</h1>
    {!! link_to_route('articles.create', 'New Article', null, [
        'class' => 'btn btn-primary btn-lg',
        'data-remote' => 'true' ]) !!}
    ...
```

data-remote é a estrutura que ativa o funcionamento JavaScript não intrusivo. Com está variável marcada com "true", o JQuery UJS irá automáticamente enviar as requisições utilizando AJAX. 

##### Set data-remote dynamically for create article form

```bash
nano resources/views/articles/create.blade.php
```

```php
{!! Form::open(['route' => 'articles.store', 'data-remote' => $remote]) !!}
```

##### Create a directory for JavaScript files

```bash
mkdir resources/assets/js
```

##### Create script to load the remote content

```bash
nano resources/assets/js/loadRemoteContent.js
```

```javascript
$(document).on('ajax:success', '.btn[data-remote]', function(e, data, status, xhr) {

  var target = $('#modal');
  target.find('.modal-body').html(xhr.responseText);
  target.modal('show');

  target.on('ajax:success', 'form[data-remote]', function(e, data, status, xhr) {
    $('#content').html(xhr.responseText);
    target.modal('hide');
  });

  target.on('ajax:error', 'form[data-remote]', function(e, data, status, xhr) {
    target.find('#alert-box')
      .show()
      .find('ul')
      .html(toList(data.responseJSON));
  });

});

function toList(messages) {
  var converted = '';
  $.each(messages, function(key, value)
  {
    converted += '<li>' + value + '</li>';
  });
  return converted;
}
```

Aqui estamos fazendo com que as respostas às requisições utilizando "data-remote" sejam inseridas dentro da modal.

Também escondemos a modal quando a requisição de um formulário obteve código de sucesso, ou exibimos os erros quando há erros.

##### Add scripts in the gulpfile

```bash
nano gulpfile.js
```

```javascript
...
elixir(function(mix) {
    ...
    mix.scriptsIn('', 'public/js/app.js');
});
```

Adicionamos nosso JavaScript na compilação dos assets.

##### Compile assets

```bash
gulp
```

##### Run the server

```bash
php artisan serve
```

##### Open forms in the browser to check the results

```bash
open http://localhost:8000/articles
```

##### Add Ajax CRUD to Git

```bash
git add .
git commit -m "Add ajax CRUD"
```

##### Next step: [Send Email](https://github.com/jp7internet/laravel-apz/wiki/Send-Email)
