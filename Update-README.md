## Update README

O readme é a primeira imagem de seu projeto. É importante mante-lo atualizado pois ele ajudará as pessoas a entenderem e utilizarem seu projeto.

##### Insert continuous integration badges and some links

```bash
nano README.md
```

Readme.md é o arquivo que o Github mostrará na página inicial do projeto. Ele utiliza a linguagem markdown para sua construção.

```md
# Laravel Apz

#### The guide to build a Laravel app from a to z.

[![Build Status](https://codeship.com/projects/7d4edbc0-0ef3-0133-9bce-226e55fae8ac/status?branch=master)](https://codeship.com/projects/91866)
[![Code Climate](https://codeclimate.com/github/jp7internet/laravel-apz/badges/gpa.svg)](https://codeclimate.com/github/jp7internet/laravel-apz)
[![Test Coverage](https://codeclimate.com/github/jp7internet/laravel-apz/badges/coverage.svg)](https://codeclimate.com/github/jp7internet/laravel-apz/coverage)

####  Live Demo

* Heroku: https://laravel-apz.herokuapp.com
* Forge/Digital Ocean: http://laravel-apz.jp7.com.br

#### Step-by-Step Guide

https://github.com/jp7internet/laravel-apz/wiki

#### Screenshots

https://github.com/jp7internet/laravel-apz/wiki/Screenshots

#### Includes

* Restful CRUD and associations
* API first approach
* Asset management with Bower, Elixir and Gulp
* CSS with Bootstrap
* Ajax CRUD with UJS
* Mailer
* Queues with Redis
* Functional and acceptance tests with Codeception and Selenium
* Continuous integration with Code Climate and Codeship
* Deploy with Heroku and Laravel Forge
* Monitoring with Papertrail
```

##### Add README to Git

```bash
git add .
git commit -m "Update readme"
git push
```
