# Задачи

A clean gulp build should be set up. This build should be able to support the following tasks:
* minification/uglification
* file concatenation
* fingerprintig
* watching for changes and rebuilding

These tasks should correctly process both css and js assets. The build should result in a single fingerprinted artifact for each type of assets.

# Введение

Gulp -это таск-раннер. Таск-менеджер — небольшое приложение, которое используется для автоматизации скучных и рутинных, но, от того, не менее важных, задач, которые приходится постоянно выполнять в процессе разработки проекта. Такие задачи включают в себя, к примеру, запуск модульных тестов, конкатенацию файлов, минификацию, препроцессинг CSS. Просто создав таск-файл, вы можете проинструктировать таск-менеджер, каким образом следует выполнить ту или иную задачу. И после этого вы можете заниматься своими делами. Довольно простая идея, которая позволяет сэкономить очень много времени, и помогает сохранять фокус на задачах, связанных непосредственно с разработкой проекта.

# Содержание

* [Создание структуры приложения](https://github.com/Flibberty-GEA/simple-gulp-build/wiki/01.-%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D1%8B-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F)
* [Package.json](https://github.com/Flibberty-GEA/simple-gulp-build/wiki/02-Package.json)
* [Gulpfile.js](https://github.com/Flibberty-GEA/simple-gulp-build/wiki/03-Gulpfile.js)
* [Собираем html](https://github.com/Flibberty-GEA/simple-gulp-build/wiki/04-%D0%A1%D0%BE%D0%B1%D0%B8%D1%80%D0%B0%D0%B5%D0%BC-html)
* [Собираем javascript](https://github.com/Flibberty-GEA/simple-gulp-build/wiki/05-%D0%A1%D0%BE%D0%B1%D0%B8%D1%80%D0%B0%D0%B5%D0%BC-javascript)
* [Собираем стили](https://github.com/Flibberty-GEA/simple-gulp-build/wiki/06-%D0%A1%D0%BE%D0%B1%D0%B8%D1%80%D0%B0%D0%B5%D0%BC-%D1%81%D1%82%D0%B8%D0%BB%D0%B8)
* [Изменения файлов, Веб сервер](https://github.com/Flibberty-GEA/simple-gulp-build/wiki/07-%D0%98%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D1%8F-%D1%84%D0%B0%D0%B9%D0%BB%D0%BE%D0%B2,-%D0%92%D0%B5%D0%B1-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80)
* [Финальный аккорд](https://github.com/Flibberty-GEA/simple-gulp-build/wiki/08-%D0%A4%D0%B8%D0%BD%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B9-%D0%B0%D0%BA%D0%BA%D0%BE%D1%80%D0%B4)

***

# Источники

про Gulp
* [Самые нужные плагины для Gulp: Хаб](https://habrahabr.ru/post/252745/)
* [Приятная сборка frontend проекта: Хаб](https://habrahabr.ru/post/250569/)
* [Простое и удобное gulp‑окружение для разработки html5‑игры меньше, чем за 5 минут](http://frontender.info/getting-started-with-gulp-2/)

про NPM
* [10 привычек довольного node.js разработчика: Хаб](https://habrahabr.ru/company/Voximplant/blog/277707/)
* [npm для простых смертных: Хаб](https://habrahabr.ru/post/243335/)
* [Шпаргалка по пакетному менеджеру NPM: Хаб](https://habrahabr.ru/post/133363/)
* [Несколько полезностей по работе с NPM: Хаб](https://habrahabr.ru/post/206678/)
* [Создание npm-пакета: Хаб](https://habrahabr.ru/post/177465/)

разное
* [Сравнение эффективности минимизаторов CSS- и JavaScript-кода (Сентябрь 2013): Хаб](https://habrahabr.ru/post/193556/)
* [Самые нужные плагины для Grunt: Хаб](https://habrahabr.ru/post/251157/)
* [Introduction to JavaScript Source Maps](https://www.html5rocks.com/en/tutorials/developertools/sourcemaps/)
* [Введение в Javascript Source Maps: Хаб](https://habrahabr.ru/post/148098/)