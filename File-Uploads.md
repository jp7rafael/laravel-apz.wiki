## File uploads


##### Add image path to articles

```bash
php artisan make:migration add_image_to_articles_table --table=articles
nano database/migrations/*_add_image_to_articles_table.php
```

```php
...
class AddImageToArticlesTable extends Migration
{

    public function up()
    {
        Schema::table('articles', function (Blueprint $table) {
            $table->string('image_name')->nullable();
        });
    }

    public function down()
    {
        Schema::table('articles', function (Blueprint $table) {
            $tables->dropColumn('image_name');
        });
    }
}
```

```bash
php artisan migrate
```

##### 

```bash
nano app/Article.php
```

```php
protected $fillable = ['title', 'content', 'image_name', 'author_id'];
```


##### Add upload field to the article forms

```bash
nano resources/views/articles/form.blade.php
```

```php
...
<div class="form-group">
    {!! Form::label('image', 'Image:') !!}
    {!! Form::file('image') !!}
</div>
...
```

```bash
nano resources/views/articles/create.blade.php
```

```php
...
{!! Form::open(['route' => 'articles.store', 'data-remote' => $remote, 'files' => true]) !!}
...
```

```bash
nano resources/views/articles/edit.blade.php
```

```php
...
{!! Form::model($article, ['method' => 'PATCH', 'route' => ['articles.update', $article->id], 'files' => true]) !!}
...
```

##### Change to public the default location to store images

```bash
nano config/filesystems.php
```

```php
        ...
        'local' => [
            'driver' => 'local',
            'root'   => public_path('uploads'),
        ],
        ...
```

##### Save image on your app storage folder

```bash
nano app/Http/Controllers/ArticlesController.php
```

```php
...
use File;
use Storage;

    ...
    public function update(ArticleRequest $request, Article $article)
    {
        $request['image_name'] = $this->saveImage($request);
        ...
    }
    ...
    public function store(ArticleRequest $request)
    {
        $request['image_name'] = $this->saveImage($request);
        ...
    }
    ...
    private function saveImage(ArticleRequest $request)
    {
        if ($request->hasFile('image')) {
            $image = $request->file('image');
            $image_name = $image->getFilename() . '.' . $image->getClientOriginalExtension();
            Storage::put('uploads/' . $image_name, File::get($image), 'public');
            return $image_name;
        }
    }
    ...
```

##### Change Storage configuration to allow env variables

```bash
nano config/filesystems.php 
```

```php
    ...
    'default' => env('STORAGE_CONNECTION', 'local'),
    ...
    's3' => [
            'driver' => env('S3_DRIVER', 's3'),
            'key'    => env('S3_KEY', 'your-key'),
            'secret' => env('S3_SECRET', 'your-secret'),
            'region' => env('S3_REGION', 'your-region'),
            'bucket' => env('S3_BUCKET', 'your-bucket'),
        ],
```

##### Add S3 flysystem adapter

```bash
composer require league/flysystem-aws-s3-v3 ~1.0
```


##### Create a bucket on S3

```bash
aws s3 mb s3://laravel-apz
```

##### Create an helper to give s3 URL

```bash
nano app/helpers.php
```

```php
<?php


function s3Url($file_name)
{
    return env('S3_URL') . 'uploads/' . $file_name;
}
```

##### Load helper with composer

```bash
nano
```

```javascript
"autoload": {
        ...
        "files" : [
            "app/helpers.php"
        ]
    },
```


##### Show image on Article

```bash
nano resources/views/articles/show.blade.php 
```

```php
...
<h1>{{ $article->title }}</h1>
      <div><img class="pull-left" src={{ asset('uploads/' . $article->image_name) }} ></div>
...
```

##### Commit files upload

```bash
git add .
git commit -m "Add file upload with s3" 
```


