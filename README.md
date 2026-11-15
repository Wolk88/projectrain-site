# ProjecTrain - сайт

Сайт ProjecTrain, бесплатного планировщика проектов для macOS: https://wolk88.github.io/projectrain-site/

English: the site of ProjecTrain, a free project planner for macOS.

- `index.html`, `changelog.html`, `help.html` - русская версия, `en/` - английская.
- `shots/ru/01.png` ... `06.png` и `shots/en/...` - скриншоты; пока PNG нет, показываются SVG-заглушки.
- Приложение будет распространяться через Mac App Store; ссылка появится на главной, когда в `tools/build-site.sh` заполнят `APP_STORE_URL`.
- Вопросы и ошибки - в [Issues](https://github.com/Wolk88/projectrain-site/issues) или на почту projectrainapp@mail.ru.

Файлы страниц собираются генератором из исходников приложения, руками их не правят. Публикация - `.github/workflows/pages.yml` по пушу в `main`.
