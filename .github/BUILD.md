# Инфраструктура сборки Serogram

Документ описывает требования и запуск автоматической сборки.
Основан на инструкциях exteraGram (см. `README.md`, раздел «Building»).

## Целевая сборка

`Lite Arm64 Debug APK` — задача Gradle:

```bash
./gradlew :TMessagesProj:assembleLiteArm64Debug
```

* Flavor `lite` — клиент без Python-плагинов и хуков (не требует Python 3.11 и Chaquo-тулчейна).
* ABI-флавор `arm64` — только `arm64-v8a`.
* Build type `debug` — с отладочными флагами, но **подписывается тем же keystore**, что и release
  (см. `TMessagesProj/build.gradle`, блок `buildTypes.debug`).

Результат: `TMessagesProj/build/outputs/apk/liteArm64/debug/exteraGram-lite-arm64-<дата>.apk`
(имя задаётся в `TMessagesProj/build.gradle`, `output.outputFileName`; переименование файла
артефакта в `serogram-*` будет выполнено на этапе ребрендинга, сейчас имя не меняем).

## Требования окружения (проверено по исходникам)

| Компонент            | Версия                     | Источник                                        |
|----------------------|----------------------------|-------------------------------------------------|
| JDK                  | 17                         | `compileOptions` / README                        |
| Android SDK platform | android-37 (`compileSdk`)  | `TMessagesProj/build.gradle` (`compileSdkVersion 37`) |
| Build Tools          | 36.0.0                     | `buildToolsVersion "36.0.0"`                     |
| NDK                  | 29.0.14206865              | `ndkVersion`                                     |
| CMake                | 4.0.0+                     | `externalNativeBuild.cmake.version`              |
| Gradle               | 9.4.1 (wrapper)            | `gradle/wrapper/gradle-wrapper.properties`       |
| AGP                  | 9.1.1                      | корневой `build.gradle`                          |
| Kotlin               | 2.3.20                     | корневой `build.gradle`                          |
| Утилиты для иконок   | `rsvg-convert`, `cwebp`, `dwebp` | `TMessagesProj/gradle/extera-appicons.gradle` |
| Submodules           | 21 (рекурсивно)            | `.gitmodules`                                    |

Файлы `google-services.json` и `TMessagesProj/src/main/res-appicons/*` уже есть в репозитории —
дополнительных действий не требуется. Файл `TMessagesProj/config/exteraGram.jks` в git **отсутствует**
(`*.jks` в `.gitignore`) — его обязательно передавать через Secrets.

## Необходимые данные для сборки (GitHub Secrets)

Значения ключей вымышленными не являются — их должен предоставить владелец проекта.
Никакие секреты не хранятся в репозитории.

### 1. Secret `API_KEYS_FILE`

Содержимое файла `API_KEYS` (формат Java properties), который Gradle читает из корня проекта
(`TMessagesProj/build.gradle`, строки 94–95):

```properties
APP_ID = <числовой api_id с https://core.telegram.org/api/obtaining_api_id>
APP_HASH = "<api_hash того же приложения>"
MAPS_V2_API = <ключ Google Maps (можно получить бесплатно или использовать заглушку, если карты не используются)>
SIGNING_KEY_ALIAS = <alias из keystore>
SIGNING_KEY_PASSWORD = <пароль ключа>
SIGNING_KEY_STORE_PASSWORD = <пароль keystore>
```

Примечания:
* `APP_ID`/`APP_HASH` обязательны — без них `buildConfigField` не соберётся.
* `MAPS_V2_API` обязателен как resValue (пустая строка допустима, отсутствие — ошибка сборки).
* Пароли подписи должны соответствовать keystore из пункта 2.

### 2. Secret `KEYSTORE_BASE64`

Base64-код signing keystore. Сгенерировать и закодировать локально:

```bash
keytool -genkeypair -v -keystore exteraGram.jks -alias <SIGNING_KEY_ALIAS> \
  -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass <SIGNING_KEY_STORE_PASSWORD> -keypass <SIGNING_KEY_PASSWORD>
base64 -w0 exteraGram.jks   # результат положить в secret KEYSTORE_BASE64
```

В workflow он раскодируется в `TMessagesProj/config/exteraGram.jks` (путь жёстко задан в
`signingConfigs.release.storeFile`).

## Как запустить сборку

### Через GitHub Actions

1. В настройках репозитория: **Settings → Secrets and variables → Actions**.
2. Создать secrets: `API_KEYS_FILE`, `KEYSTORE_BASE64` (содержимое см. выше).
3. Перейти во вкладку **Actions** → **Build Lite Arm64 Debug APK** → **Run workflow**
   → выбрать ветку `serogram-dev` → **Run workflow**.
   (Также сборка запускается автоматически при push/PR в `serogram-dev`.)
4. Дождаться завершения; скачать артефакт **`serogram-lite-arm64-debug`** со страницы run.

### Локально

```bash
git checkout serogram-dev
git submodule update --init --recursive --depth=1
# создать ./API_KEYS (см. формат выше)
# положить keystore в TMessagesProj/config/exteraGram.jks
./gradlew :TMessagesProj:assembleLiteArm64Debug
# APK: TMessagesProj/build/outputs/apk/liteArm64/debug/
```

## Что намеренно НЕ сделано

* Не изменены название приложения, package name (`com.exteragram.messenger`), интерфейс и логика.
* Секреты не записаны в исходники; `API_KEYS`, `*.jks`, `local.properties` уже покрыты `.gitignore`.
* Файл `Dockerfile` в репозитории устарел (Gradle 8.13, NDK 27.2, модули `TMessagesProj_App*`,
  которых нет в текущем проекте) — для CI **не используется**; при необходимости будет обновлён отдельно.

## Известные риски / проблемы

1. **Объём submodules**: FFmpeg, libvpx, td, boost-regex и др. велики; checkout с
   `submodules: recursive` может занимать 5–10 минут. При проблемах — увеличить
   `timeout-minutes` или разбить на кэшированный step.
2. **Память CI-раннера**: `org.gradle.jvmargs=-Xmx8192M` (gradle.properties). На стандартном
   ubuntu-latest (16 GB RAM) это приемлемо, но native-компиляция (NDK/CMake) — самая долгая часть
   (~40–70 мин первой сборки без кэша).
3. **Отсутствие значений секретов**: сборка намеренно завершится с понятной ошибкой, пока секреты
   не заполнены владельцем. Значения API-ключей придумываться не должны.
4. **debug build тоже подписывается release-keystore** — это особенность проекта (README это
   подтверждает); удалить keystore из CI нельзя без изменения `build.gradle`.
