## Asynchronous External Content

##### Create placeholder to show weather information in the navbar

```bash
nano resources/views/shared/nav.blade.php
```

```php
...
    <div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
        ...
        <ul class="nav navbar-nav navbar-right">
            <li id="weather" class="navbar-text">Loading weather...</li>
        </ul>
    </div>
...
```

##### Add ajax to load weather from openweathermap api

```bash
nano resources/assets/js/weatherApi.js
```

```javascript
function loadWeather() {
  var url = 'http://api.openweathermap.org/data/2.5/weather?q=Sao_Paulo,br&units=metric'
  $.getJSON(url, function(data) {
    $('#weather').html('Sao Paulo: ' + data.main.temp + ' Celsius');
  });
}
```

Utilizamos AJAX (getJSON) devido sua capacidade de carregar o conteúdo de forma assíncrona. Assim, a página não fica esperando uma requisição externa para ser carregada. Afinal, não podemos garantir que o servidor externo responderá, nem o tempo que irá demorar para completar essa ação.

##### Call the api function when load the page

```bash
nano resources/assets/js/loadRemoteContent.js
```

```javascript
...
$(function() {
    loadWeather();
});
```

##### Compile the assets

```bash
gulp
```

##### Run the server

```bash
php artisan serve
```

##### Check weather in navbar

```bash
open http://localhost:8000
```

##### Add asynchronous external content to Git

```bash
git add .
git commit -m "Add asynchronous external content"
```

##### Next step: [Cached External Content](https://github.com/jp7internet/laravel-apz/wiki/Cached-External-Content)
