# Собираем javascript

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