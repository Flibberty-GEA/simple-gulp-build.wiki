# Gulpfile.js

Вся магия будет заключена в этом файле. Когда вы выполняете команду gulp в директории проекта, Gulp будет искать Gulpfile.js, чтобы загрузить и выполнить задачи.

Для начала мы импортируем все наши плагины и сам gulp

gulpfile.js

>             'use strict';
>             
>             var gulp = require('gulp'),
>                 sourcemaps = require('gulp-sourcemaps'),
>                 sass = require('gulp-sass'),
>                 cssomin = require('gulp-csso'),
>                 uglify = require('gulp-uglify'),
>                 concatJs = require('gulp-concat'),
>                 browserSync = require("browser-sync"),
>                 watch = require('gulp-watch'),
>                 reload = browserSync.reload;

Конечно, не обязательно делать это именно так. Существует плагин [gulp-load-plugins](https://www.npmjs.com/package/gulp-load-plugins) который позволяет не писать всю эту лапшу из require. Но мне нравится когда я четко вижу что и где подключается, и при желании могу это отключить. По этому пишу по старинке.

Так же создадим js объект в который пропишем все нужные нам пути, чтобы при необходимости легко в одном месте их редактировать:
>             var path = {
>                 build: {
>                     html: 'build/',
>                     js: 'build/js/',
>                     css: 'build/css/'
>                 },
>                 src: {
>                     html: 'src/*.html',
>                     js: 'src/js/main.js',
>                     allJs: 'src/js/**/*.js',
>                     style: 'src/style/main.scss'
>                 },
>                 watch: {
>                     html: 'src/**/*.html',
>                     js: 'src/js/**/*.js',
>                     style: 'src/style/**/*.scss'
>                 }
>             };

Посмотрим что тут происходит:
* build: { - тут мы укажем куда складывать готовые после сборки файлы
* src: { - пути откуда брать исходники
* html: 'src/*.html', - синтаксис src/*.html говорит gulp что мы хотим взять все файлы с расширением .html
* js: 'src/style/main.js', - в стилях нам понадобятся только main файлы
* `img: 'src/js/**/*.js'`, - синтаксис `js/**/*.js` означает - взять все файлы с расширением .js из папки и из вложенных каталогов
* watch: { - тут мы укажем, за изменением каких файлов мы хотим наблюдать
