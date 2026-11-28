# РТУ-5 — Android-приложение (APK)

Это обёртка вокруг готового тренажёра: сайт из папки `site` лежит внутри приложения
(`app/src/main/assets/index.html`), открывается в WebView и работает полностью офлайн.
Интернет приложению не нужен — разрешение `INTERNET` не запрашивается.

Прогресс (ответы, отметки «спорный вопрос», чек-лист, план, история экзаменов) хранится
в данных приложения и сохраняется между запусками. Удаление приложения стирает прогресс —
выгружайте его из раздела «Прогресс → Выгрузить прогресс» перед переустановкой.

---

## Вариант А. Сборка в облаке, без установки программ (рекомендую)

Нужен только аккаунт GitHub. Всё занимает 5–7 минут.

> **Важно:** в корне репозитория должны оказаться файлы `settings.gradle`, `build.gradle`,
> `gradle.properties` и папки `app`, `gradle`, `.github` — то есть **содержимое** папки
> `android-app`, а не она сама. GitHub читает workflow только из `.github/workflows`
> в корне репозитория.

1. Создайте репозиторий: <https://github.com/new> → имя `rtu5` → **Public** → Create.
2. Загрузите в него содержимое папки `android-app`: кнопка «Add file → Upload files»,
   перетащите `app`, `gradle`, `.github`, `settings.gradle`, `build.gradle`,
   `gradle.properties` → Commit.
3. Откройте вкладку **Actions**. Сборка `build-apk` запустится сама.
   Если нет — выберите её слева и нажмите **Run workflow**.
4. Через 3–5 минут откройте завершённый запуск → внизу блок **Artifacts** →
   скачайте **RTU-5-apk** (это zip, внутри `RTU-5.apk`).
5. Перекиньте APK на телефон (Telegram «Избранное», кабель, облако) и установите.

### Если что-то пошло не так

| Симптом | Причина и что делать |
|---|---|
| Вкладка Actions пуста, workflow не появился | Папка `.github` не загрузилась (Проводник скрывает её). Создайте файл вручную: **Add file → Create new file**, в поле имени введите `.github/workflows/build-apk.yml`, вставьте содержимое из `android-app/.github/workflows/build-apk.yml`, Commit |
| Сборка красная, ошибка `SDK location not found` | В репозитории нет `local.properties` — для GitHub Actions это норма, значит workflow запущен не из корня. Проверьте, что `settings.gradle` лежит в корне |
| Сборка упала с другой ошибкой | Откройте лог, скопируйте текст ошибки — по нему правка занимает минуту |
| Artifact не скачивается | Артефакты хранятся 90 дней и требуют входа в GitHub |

## Вариант Б. Android Studio на компьютере

1. Установите <https://developer.android.com/studio> (идёт со своим JDK и SDK).
2. `File → Open` → выберите папку `android-app`.
3. Дождитесь синхронизации Gradle (скачает Gradle 8.7 и Android SDK 34, ~1 ГБ).
4. `Build → Build Bundle(s)/APK(s) → Build APK(s)`.
5. APK появится в `app/build/outputs/apk/debug/app-debug.apk`.

## Вариант В. Командная строка (если уже есть JDK 17 и Android SDK)

```
cd android-app
gradle :app:assembleDebug
```

## Вариант Г. PWABuilder — APK из опубликованного сайта, без кода

Если сайт уже выложен (Netlify / GitHub Pages / Cloudflare Pages) и открывается по HTTPS:

1. Откройте <https://www.pwabuilder.com> и вставьте адрес сайта.
2. Нажмите **Package for stores → Android**.
3. Скачайте готовый пакет: внутри будет `.apk` (и `.aab` для Play). Подпись создаётся
   автоматически, файл `signing.keystore` прилагается — сохраните его, он нужен для обновлений.
4. Установите APK на телефон как обычно.

Это тот же тренажёр, но приложение открывает опубликованную страницу в системном
браузере (Trusted Web Activity). Плюс: обновление сайта сразу видно в приложении.
Минус: нужен интернет, офлайн-режим ограничен кэшем браузера.

---

## Установка на телефон

1. Скопируйте `RTU-5.apk` на телефон.
2. Откройте файл. Android спросит разрешение «Устанавливать из неизвестных источников» —
   разрешите для того приложения, из которого открываете (Файлы, Telegram, Chrome).
3. «Установить». На рабочем столе появится иконка **5**.
4. Play Protect может показать предупреждение — это обычная реакция на APK вне магазина.
   Нажмите «Подробнее → Всё равно установить».

---

## Обновление содержимого

Сайт — это один файл. Чтобы обновить вопросы:

1. Замените `app/src/main/assets/index.html` новой версией (и `icon-*.png`, если менялись).
2. Поднимите номер версии в `app/build.gradle`: `versionCode 2`, `versionName "1.1"`.
3. Пересоберите APK. При установке поверх старой версии прогресс сохранится.

---

## Состав проекта

```
settings.gradle                 подключение модуля app и репозиториев
build.gradle                    версия Android Gradle Plugin 8.5.2
gradle.properties               параметры JVM
gradle/wrapper/…                Gradle 8.7
app/build.gradle                compileSdk 34, minSdk 23, applicationId ru.rtu5.app
app/src/main/AndroidManifest.xml
app/src/main/java/ru/rtu5/app/MainActivity.java   WebView + обработка кнопки «Назад»
app/src/main/res/values/…       название приложения, тёмная тема без ActionBar
app/src/main/res/mipmap-*/…     иконки 48–192 px
app/src/main/assets/index.html  сам тренажёр (95 вопросов, 141 чек-лист, экзамены)
.github/workflows/build-apk.yml сборка APK в GitHub Actions
```

Требования: Android 6.0 (API 23) и новее.

---

## Почему APK не собран здесь

Сборка APK требует JDK с `javac`, Android SDK (`aapt2`, `d8`, `android.jar`) и Gradle.
На этом компьютере их нет, а исходящие HTTPS-соединения из командной строки заблокированы
(`schannel: SEC_E_NO_CREDENTIALS`), поэтому скачать toolchain (~500 МБ) невозможно.
Проект подготовлен полностью: осталось выполнить сборку там, где тулчейн доступен —
в GitHub Actions (вариант А, ничего устанавливать не нужно) или в Android Studio (вариант Б).
