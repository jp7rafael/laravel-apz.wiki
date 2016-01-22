## Jobs Queue

##### Change mailer send to queue usage

```bash
nano app/Mailers/ArticleMailer.php
```

```php
...
Mail::queue('emails.article', ['article' => $article], function ($message) use ($email) {
...
```

Enviar e-mails diretamente na aplicação é uma tarefa que pode consumir um grande tempo, visto que depende de uma requisição externa para envio da mensagem. Por isso, uma boa prática é fazer com que está tarefa seja processada mais tarde em segundo plano. 

Para isso salvamos nossa tarefa em uma fila de Jobs a serem realizados. Quando o job é completado ele é removido da fila. Caso ele falhe ele será reinserido na fila para uma nova tentativa, quando atinge o número máximo de tentativas ele é removido da fila.

##### Install Redis server

```bash
brew install redis
```

Redis é um tipo de servidor para armazenamento de dados, que utiliza o modelo chave-valor para armazenamento dos dados. Aqui o utilizaremos para guardar a fila de jobs.

##### Add Redis to Laravel

```bash
composer require predis/predis
```

Predis é um cliente Redis para PHP.

##### Set Redis as queue driver

```bash
nano .env
```

```bash
...
QUEUE_DRIVER=redis
```

##### Change default database for failed jobs to sqlite

```bash
nano config/queue.php
```

```php
...
'failed' => [
        'database' => 'sqlite', 'table' => 'failed_jobs',
    ],
...
```

Laravel necessita de uma tabela no banco de dados para armazenar os Jobs que já ultrapassaram o número máximo de tentativas sem sucesso.

##### Create failed jobs table

```bash
php artisan queue:table
php artisan queue:failed-table
php artisan migrate
```

##### Run the server

```bash
php artisan serve
```

##### Run the Redis server

```bash
redis-server
```

##### Run queue listen

```bash
php artisan queue:listen
```

Comando responsável por processar o jobs que estão na fila.

##### Before running verify if you have this article

```bash
open http://localhost:8000/articles/1/recommendations/create
```

##### Check your e-mail or if you configure to pretend send mail you can check the log

```bash
tail storage/logs/laravel.log
```

##### Add dump.rdb to .gitignore

```bash
echo 'dump.rdb' >> .gitignore
```

Não colocaremos no controle de versão os dados, porque eles são dinâmicos.

##### Add queue with Redis to Git

```bash
git add .
git commit -m "Use queue with Redis to send e-mails"
```

##### Next step: [Captcha](https://github.com/jp7internet/laravel-apz/wiki/Captcha)
