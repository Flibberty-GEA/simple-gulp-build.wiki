# Собираем html

Напишем таск для сборки html:
>             gulp.task('html:build', function () {
>                 gulp.src(path.src.html)
>                     .pipe(gulp.dest(path.build.html))
>                     .pipe(reload({stream: true}));
>             });

Посмотрим что тут происходит:
* **gulp.src(path.src.html)** - выберем файлы по нужному пути.
* **.pipe(gulp.dest(path.build.html))** - выплюнем их в папку build
* **.pipe(reload({stream: true}))** - и перезагрузим наш сервер для обновлений

В папке src/ — создадим файлы index.html следующего содержания
>             <!DOCTYPE html>
>             <html>
>             <head lang="ru">
>                 <meta charset="UTF-8">
>                 <link rel="stylesheet" href="css/main.css">
>                 <script src="js/all.js"></script>
>                 <title>Я собираю проекты как рок звезда</title>
>             </head>
>             <body>
>             <section class="header">
>                 Header
>             </section>
>             
>             <section class="content">
>                 Content
>             </section>
>             
>             <section class="header">
>                 Footer
>             </section>
>             </body>
>             </html>

Осталось перейти в консоль и запустить наш таск командой:
> gulp html:build