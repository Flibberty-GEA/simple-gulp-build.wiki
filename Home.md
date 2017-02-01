A clean gulp build should be set up. This build should be able to support the following tasks:
* minification/uglification
* file concatenation
* fingerprintig
* watching for changes and rebuilding

These tasks should correctly process both css and js assets. The build should result in a single fingerprinted artifact for each type of assets.

Gulp -это таск-раннер, позволяющий автоматизировать многие повседневные задачи вроде сжатия изображений и минификации css-файлов.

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

Как правильно заполнить package.json подробно написано в [документации к npm](https://docs.npmjs.com/json).

**Небольшое отступление**. Файл package.json содержит в себе информацию о вашем приложении: название, версия, зависимости и тому подобное. Любая директория, в которой есть этот файл, интерпретируется как Node.js-пакет. Способ использования файла package.json зависит от того, собираетесь ли вы скачивать пакет или публиковать его. Если вы хотите скачать пакет вручную, вам необязательно использовать для этого package.json. Вы можете выполнить в терминале команду npm с названием нужного пакета в качестве аргумента команды, и пакет будет автоматически скачан в текущую директорию. Например:
> $ npm install gulp-sourcemaps

Также для скачивания пакетов вы можете использовать package.json. Создайте в директории вашего проекта файл package.json, и добавьте в него следующий код (мы не указываем название нашего пакета и версию, если мы не собираемся его публиковать; мы указываем название и версию пакетов для загрузки):
>     {
>       "devDependencies": {
>         "gulp-sourcemaps": "^2.4.0"
>       }
>     }

**Вернёмся к нашему проекту**. Немного видоизменим наш package.json под наши нужды:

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

Затем сохраните файл и выполните в терминале команду,которая загрузит нужные пакеты. 
> npm install.

Если вы хотите использовать в своём проекте множество пакетов, то лучше указать их package.json вместо того, чтобы каждый раз скачивать их через терминал.
Если вы используете package.json для скачивания пакетов, то получается, что вы создаёте пакет для скачивания пакетов. Я знаю, что это странно, но это работает.
Если какой-либо пакет имеет зависимости, то npm найдёт их через package.json загружаемого пакета и скачает их. В нашем случае у пакета gulp-sourcemaps тоже есть файл package.json с прописанными в нём зависимостями.

Также для скачивания пакетов вы можете использовать package.json. Создайте в директории вашего проекта файл package.json, и добавьте в него следующий код (мы не указываем название нашего пакета и версию, т. к. мы не собираемся его публиковать; мы указываем название и версию пакетов для загрузки):

{
  "devDependencies": {
    "canvas-chart": "~1.3.0"
  }
}

В блоке dependencies мы указали что нам нужен [gulp](https://www.npmjs.com/package/gulp) и тут же будем прописывать все наши плагины. 

* [gulp-sourcemaps](https://www.npmjs.com/package/gulp-sourcemaps) — возьмем для генерации css sourscemaps, которые будут помогать нам при отладке кода. Все плагины между sourcemaps.init() и sourcemaps.write() должны иметь поддержку gulp-sourcemaps. Вы можете найти список таких плагинов на [wiki](https://github.com/floridoo/gulp-sourcemaps/wiki/Plugins-with-gulp-sourcemaps-support). 
* [gulp-sass](https://www.npmjs.com/package/gulp-sass) — для компиляции нашего SCSS кода. Такая штука как [LibSass](http://sass-lang.com/libsass) - это С/C++ порт компилятора для SASS. Плагин gulp-sass использует именно его. Теперь для компиляции SASS/SCSS кода — не нужно тащить в проект руби, с нужными бандлами. Теперь мы можем использовать SASS в нативном node окружении. [Wiki](https://uk.wikipedia.org/wiki/Sass) и офф. [гайд](https://sass-scss.ru/guide/) на русском языке.
* [gulp-csso](https://www.npmjs.com/package/gulp-csso) — нужен для сжатия CSS кода. [CSS minifier](https://www.npmjs.com/package/csso) выполняет три рода преобразований: очистка (удаление лишнего), сжатие (замена более сокращенной формой) и реструктуризации (слияние деклараций, наборов правил и так далее). В результате ваш CSS становится намного меньше. 
* [gulp-uglify](https://www.npmjs.com/package/gulp-uglify) — будет сжимать наш JS.
* [browser-sync](https://www.npmjs.com/package/browser-sync) — с помощью этого плагина мы можем легко развернуть локальный dev сервер с блэкджеком и livereload, а так же с его помощью мы сможем сделать тунель на наш localhost, что бы легко демонстрировать верстку заказчику
* [gulp-watch](https://www.npmjs.com/package/gulp-watch) — ,удет нужен для наблюдения за изменениями файлов. Краеугольный камень в плагинной системе Gulp. Следит за всеми указанными файлами или целыми директориями и в случае каких-либо изменений выполняет описанные в конфигурациях таски. В Gulp есть встроенный watch, но с ним могут возникнуть некоторые проблемы, в частности он не увидит вновь созданные файлы, и прийдется его перезапускать (Проверить, возможно в новых версиях gulp это поправили). Этот gulp-watch решил проблему.
* [gulp-concat](https://www.npmjs.com/package/gulp-concat) — конкатенация файлов. Если нам понадобится не просто найти все *.js и "склеить" их, а контролировать порядок включения отдельных .js в некий main.js, то нам понадобится [gulp-rigger](https://www.npmjs.com/package/gulp-rigger). Плагин gulp-rigger позволяет импортировать один файл в другой простой конструкцией 
> //= footer.html

Вся идея тут состоит в том, чтобы с помощью rigger'a инклюдить в него все нужные нам js файлы в нужном нам порядке. Именно ради контроля над порядком подключения — я и делаю это именно так, вместо того что бы попросить gulp найти все *.js файлы и склеить их.


***

Теперь все готово к настройке нашего сборщика, так что let's rock!

## Gulpfile.js

Вся магия будет заключена в этом файле. Когда вы выполняете команду gulp в директории проекта, Gulp будет искать Gulpfile.js, чтобы загрузить и выполнить задачи.

Для начала мы импортируем все наши плагины и сам gulp

gulpfile.js

>         'use strict';
>         
>         var gulp = require('gulp'),
>             cssomin = require('gulp-csso')

Конечно, не обязательно делать это именно так. Существует плагин [gulp-load-plugins](https://www.npmjs.com/package/gulp-load-plugins) который позволяет не писать всю эту лапшу из require. Но мне нравится когда я четко вижу что и где подключается, и при желании могу это отключить. По этому пишу по старинке.

Так же создадим js объект в который пропишем все нужные нам пути, чтобы при необходимости легко в одном месте их редактировать:

>         var path = {
>             build: {
>                 html: 'build/',
>                 js: 'build/js/',
>                 css: 'build/css/'
>             },
>             src: {
>                 html: 'src/*.html',
>                 js: 'src/js/main.js',
>                 style: 'src/style/main.scss'
>             },
>             clean: './build'
>         };

Создадим переменную с настройками нашего dev сервера:

>         var config = {
>             server: {
>                 baseDir: "./build"
>             },
>             tunnel: true,
>             host: 'localhost',
>             port: 9000,
>             logPrefix: "APP_LOGGER"
>         };

## Собираем javascript

Таск по сборке скриптов будет выглядеть так:

>             gulp.task('js:build', function () {
>                 gulp.src(path.src.allJs)
>                     .pipe(concatJs('all.js'))
>                     .pipe(sourcemaps.init())
>                     .pipe(uglify())
>                     .pipe(sourcemaps.write())
>                     .pipe(gulp.dest(path.build.js))
>                     .pipe(reload({stream: true}));
>             });

Посмотрим что тут происходит:
* **gulp.src(path.src.allJs)** - вспоминаем, в переменной **path.src.allJs** мы храним путь `'src/js/**/*.js'`. Синтаксис `js/**/*.js` означает - взять все файлы с расширением .js из папки и из вложенных каталогов
* **.pipe(concatJs('all.js'))** - воспользуемся gulp-concat для конкатинации всех файлов js в один большой all.js
* **.pipe(sourcemaps.init())** - инициализируем sourcemap
* **.pipe(uglify())** - используем gulp-uglify для компрессии нашего js
* **.pipe(sourcemaps.write())** - пропишем карты
* **.pipe(gulp.dest(path.build.js))** - выплюнем готовый файл в build
* **.pipe(reload({stream: true}))** - и перезагрузим сервер

Осталось только запустить наш таск из консоли командой:
> gulp js:build  

И в папке **build/js** — мы увидим наш скомпилированный и сжатый файл **all.js**.

## Собираем стили

Напишем задачу для сборки нашего SCSS:
>             gulp.task('scss:build', function () {
>                 gulp.src(path.src.style)
>                     .pipe(sourcemaps.init())
>                     .pipe(sass())
>                     .pipe(cssomin())
>                     .pipe(sourcemaps.write())
>                     .pipe(gulp.dest(path.build.css))
>                     .pipe(reload({stream: true}));
>             });

Посмотрим что тут происходит:
* gulp.src(path.src.style) - выберем наш main.scss
* .pipe(sourcemaps.init()) - инициализируем sourcemap
* .pipe(sass()) - скомпилируем
* .pipe(cssomin()) - минимизируем
* .pipe(sourcemaps.write()) - пропишем карты
* .pipe(gulp.dest(path.build.css)) - и в build
* .pipe(reload({stream: true})) - и перезагрузим сервер

Со стилями я поступаю так же как и с js, но только вместо конкатенатора — использую встроенный в SCSS импорт. 
п.с. может возникнуль проблема с импортом css файлов инлайн. Как оказалось, gulp-sass не умеет этого делать, и на выходе дает простой CSS импорт. Было решение с помощью плагина [gulp-minify-css](https://www.npmjs.com/package/gulp-minify-css), который заменяет CSS импорт на содержимое файла. Но на сегодняшний день gulp-minify-css - deprecated. Следует поискать решение.

Наш main.scss будет выглядеть так:
>             /*
>              * Third Party
>              */
>             @import "../../bower_components/normalize.css/normalize.css";
>             
>             /*
>              * Custom
>              */
>             @import "partials/app";

Таким способом получается легко управлять порядком подключения стилей. 

Проверим наш таск, запустив
> gulp scss:build

## Изменения файлов

Чтобы не лазить все время в консоль давайте попросим gulp каждый раз при изменении какого то файла запускать нужную задачу. Для этого напишет такой таск:
>             gulp.task('watch', function(){
>                 watch([path.watch.html], function(event, cb) {
>                     gulp.start('html:build');
>                 });
>                 watch([path.watch.style], function(event, cb) {
>                     gulp.start('scss:build');
>                 });
>                 watch([path.watch.js], function(event, cb) {
>                     gulp.start('js:build');
>                 });
>             });

С понимаем не должно возникнуть проблем. Мы просто идем по нашим путям определенным в переменной path, и в функции вызывающейся при изменении файла — просим запустить нужный нам таск.

Попробуйте запустить в консоли:
> gulp watch

И поменяйте разные файлы. Ну не круто ли?

## Веб сервер

Что бы насладиться чудом livereload — нам необходимо создать себе локальный веб-сервер. Для этого напишем следующий простой таск:
>             gulp.task('webserver', function () {
>                 browserSync(config);
>             });

Тут мы просто запустим livereload сервер с настройками, которые мы определили в объекте **config**. К тому же gulp вежливо откроет наш проект в браузере, а в консоль напишет ссылки на локальный сервер, и на тунель, который мы можем скинуть заказчику для демонстрации.

## Финальный аккорд

Последним делом — мы определим дефолтный таск, который будет запускать всю нашу сборку. 
> gulp.task('default', ['build', 'webserver', 'watch']);

Теперь выполним в консоли
> gulp

И вуаля. Заготовка для вашего проекта готова и ждет вас.

***

Источники:

про Gulp
* [Самые нужные плагины для Gulp: Хаб](https://habrahabr.ru/post/252745/)
* [Приятная сборка frontend проекта: Хаб](https://habrahabr.ru/post/250569/)

про NPM
* [10 привычек довольного node.js разработчика: Хаб](https://habrahabr.ru/company/Voximplant/blog/277707/)
* [npm для простых смертных: Хаб](https://habrahabr.ru/post/243335/)
* [Шпаргалка по пакетному менеджеру NPM: Хаб](https://habrahabr.ru/post/133363/)
* [Несколько полезностей по работе с NPM: Хаб](https://habrahabr.ru/post/206678/)
* [Создание npm-пакета: Хаб](https://habrahabr.ru/post/177465/)

разное
* [Сравнение эффективности минимизаторов CSS- и JavaScript-кода (Сентябрь 2013): Хаб](https://habrahabr.ru/post/193556/)
* [Самые нужные плагины для Grunt: Хаб](https://habrahabr.ru/post/251157/)