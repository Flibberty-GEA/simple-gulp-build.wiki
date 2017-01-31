A clean gulp build should be set up. This build should be able to support the following tasks:
* minification/uglification
* file concatenation
* fingerprintig
* watching for changes and rebuilding
These tasks should correctly process both css and js assets. The build should result in a single fingerprinted artifact for each type of assets.



Создадим папку под наш проект, например «simple-gulp-build». Откроем ее в консоли и выполним команду:

> npm init

Можно просто нажать Enter на все вопросы установщика, т.к. сейчас это не принципиально. 
В итоге в папке с проектом у нас сгенерируется файл package.json, примерно такого содержания:

>       {
>         "name": "simple-gulp-build",
>         "version": "1.0.0",
>         "description": "",
>         "main": "index.js",
>         "scripts": {
>           "test": "echo \"Error: no test specified\" && exit 1"
>         },
>         "author": "",
>         "license": "ISC"
>       }

Немного видоизменим его под наши нужды:

>       {
>         "name": "simple-gulp-build",
>         "version": "1.0.0",
>         "description": "Set up clean gulp build with basic tasks",
>         "author": "Me",
>         "license": "ISC",
>         "dependencies": {
>             "gulp": "^3.9.1"
>          }
>       }

В блоке dependencies мы указали что нам нужен [gulp](https://www.npmjs.com/package/gulp) и тут же будем прописывать все наши плагины. 

[gulp-csso](https://www.npmjs.com/package/gulp-csso) — нужен для сжатия CSS кода. [CSS minifier](https://www.npmjs.com/package/csso) выполняет три рода преобразований: очистка (удаление лишнего), сжатие (замена более сокращенной формой) и реструктуризации (слияние деклараций, наборов правил и так далее). В результате ваш CSS становится намного меньше.

***

Теперь все готово к настройке нашего сборщика, так что let's rock!

## Gulpfile.js

Вся магия будет заключена в этом файле. Для начала мы импортируем все наши плагины и сам gulp

gulpfile.js

>         'use strict';
>         
>         var gulp = require('gulp'),
>             cssomin = require('gulp-csso')

Конечно, не обязательно делать это именно так. Существует плагин [gulp-load-plugins](https://www.npmjs.com/package/gulp-load-plugins) который позволяет не писать всю эту лапшу из require. Но мне нравится когда я четко вижу что и где подключается, и при желании могу это отключить. По этому пишу по старинке.

Так же создадим js объект в который пропишем все нужные нам пути, чтобы при необходимости легко в одном месте их редактировать:

//TODO

Создадим переменную с настройками нашего dev сервера:

//TODO

## Собираем стили

Напишем задачу для сборки нашего SCSS:

***

Источники:
[Приятная сборка frontend проекта: Хаб](https://habrahabr.ru/post/250569/)
[Сравнение эффективности минимизаторов CSS- и JavaScript-кода (Сентябрь 2013): Хаб](https://habrahabr.ru/post/193556/)