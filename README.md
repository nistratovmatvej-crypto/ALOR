# ALOR

Офлайн семейная игра на скорость рисования: 9 слов, аудио-темп, классика и дуэль.

## Возможности
- Классика: рисование пальцем, ручная таблица очков 0/1 по игрокам и словам.
- Дуэль: два художника рисуют одновременно на разделённом экране; очко получает первый угаданный.
- Русская база существительных: животные, еда, дом, природа и общий набор.
- Стартовая скорость и ускорение до конца раунда, голосовое превью.
- Холст: 6 цветов, ластик, очистка, отмена последнего штриха.
- Локальная история, текстовый и графический шаринг результатов.
- Системный TTS, виброотклик, две темы, трёхэкранное обучение.

## Требования
Node.js 20+, npm, Android Studio и Android SDK. Для Debug нужен запущенный Android Emulator или подключённое Android-устройство с включённой USB-отладкой.

## Запуск на Android (Debug)
1. Установить зависимости: `npm install`.
2. Запустить Android Emulator из Android Studio **до** команды запуска либо подключить устройство по USB.
3. Выполнить:

```bash
npm run android
```

Команда `android` вызывает `android:dev`: автоматически настраивает `adb reverse tcp:8081 tcp:8081`, затем запускает Expo CLI и устанавливает Debug-приложение. Metro работает на localhost:8081. Если reverse нужно повторить отдельно: `npm run android:reverse`.

Альтернативно можно запустить Metro отдельно командой `npm start -- --localhost`, затем в другом терминале выполнить `npm run android:reverse`.

## Release APK (без Metro)
Release APK содержит встроенный Hermes/JavaScript bundle и запускается автономно, без Metro и USB-подключения. Сборка:

```bash
npm install
npx expo prebuild --platform android
cd android
./gradlew assembleRelease
```

Готовый файл: `android/app/build/outputs/apk/release/app-release.apk`. Expo Gradle-плагин автоматически формирует release bundle при `assembleRelease`; CI дополнительно проверяет наличие `assets/index.android.bundle` внутри APK и устанавливает/запускает Release на Android Emulator.

## Проверки
```bash
npm run typecheck
npm test
npx expo export --platform android
```

GitHub Actions проверяет Debug с работающим Metro и `adb reverse`, затем собирает Release APK, проверяет наличие встроенного JS bundle, устанавливает обе сборки на Android Emulator и проверяет запуск процесса. Оба APK публикуются как workflow artifacts.

## Офлайн
Слова, настройки и история хранятся на устройстве. Озвучка через expo-speech использует системный русский голос; для работы без сети установите русский голосовой пакет. Внешние API не используются.

## Структура
- App.js — приложение и игровые экраны.
- src/theme.cjs — единые токены двух тем.
- src/words.cjs — офлайн-словарь.
- src/gameLogic.cjs — выбор слов, темп и подсчёт очков.
- .github/workflows/android.yml — CI, Debug/Release сборка и запуск на эмуляторе.
