## File uploads

##### Add S3 flysystem adapter

```bash
composer require league/flysystem-aws-s3-v3 ~1.0
```

##### Allow env variables on filesystem and change local path to public

```bash
nano config/filesystems.php 
```

```php
    ...
    'default' => env('STORAGE_CONNECTION', 'local'),
    ...
    'local' => [
            'driver' => 'local',
            'root'   => public_path(''),
        ],
    ...
    's3' => [
            'driver' => 's3',
            'key'    => env('S3_KEY', 'your-key'),
            'secret' => env('S3_SECRET', 'your-secret'),
            'region' => env('S3_REGION', 'your-region'),
            'bucket' => env('S3_BUCKET', 'your-bucket'),
        ],
```

##### Add uploads configuration

```bash
nano config/uploads.php
```

```php
<?php

return [
    'url' => env('UPLOAD_URL', 'http://localhost:8000/'),
    'path' => env('UPLOAD_PATH', 'uploads'),
];
```

##### Add image to articles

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
            $table->string('image')->nullable();
        });
    }

    public function down()
    {
        Schema::table('articles', function (Blueprint $table) {
            $table->dropColumn('image');
        });
    }
}
```

```bash
php artisan migrate
```

##### Create a class to upload the image to a filesystem

```bash
nano app/FileUploader.php
```

```php
<?php

namespace App;

use File;
use Storage;

class FileUploader
{
    public static function store($file)
    {
        $filePath = config('uploads.path') . '/' . $file->getClientOriginalName();
        Storage::put($filePath, File::get($file), 'public');
        return $filePath;
    }
}
```

##### Add image to mass-asign and chnage set image to store the path

```bash
nano app/Article.php
```

```php
    protected $fillable = ['title', 'content', 'image', 'author_id'];
    ...
    public function setImageAttribute($image)
    {
        if ($image instanceof UploadedFile) {
            $image = FileUploader::store($image);
        }
        $this->attributes['image'] = $image;
    }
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

##### Create an helper to give s3 URL

```bash
nano app/helpers.php
```

```php
<?php


function uploads($file)
{
    return config('uploads.url') . $file;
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
    <div><img class="pull-left" src={{ uploads($article->image) }} ></div>
    ...
```

##### Ignore uploads with git

```bash
echo "/public/uploads/" >> .gitignore 
```

##### Commit files upload

```bash
git add .
git commit -m "Add file upload with s3" 
```

##### Create a bucket on S3

```bash
aws s3 mb s3://laravel-apz
```

```bash
...
STORAGE_CONNECTION=s3

S3_KEY=Your-S3_Key
S3_SECRET=Your-S3-Secret
S3_REGION=Your-S3-Region
S3_BUCKET=laravel-apz

UPLOAD_URL=Your-S3-Url
```
