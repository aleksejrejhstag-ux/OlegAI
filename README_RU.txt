OLEG AI — проект Android-приложения
===================================

Это офлайн-бот с заранее заданными ответами. Интернет и API-ключ не нужны.
В архиве лежат исходники сайта и настройки Capacitor для упаковки в Android APK.

КАК ПОЛУЧИТЬ APK НА КОМПЬЮТЕРЕ
1. Установи Node.js LTS и Android Studio.
2. Распакуй архив.
3. Открой терминал в папке проекта и выполни:
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
4. В Android Studio дождись окончания Gradle Sync.
5. Выбери Build → Build Bundle(s) / APK(s) → Build APK(s).
6. APK появится в android/app/build/outputs/apk/debug/app-debug.apk

ЕСЛИ НЕТ КОМПЬЮТЕРА
Самый простой вариант прямо сейчас — открыть www/index.html на телефоне
в браузере. Для установки именно APK потребуется Android-сборщик, например
Android Studio на компьютере или облачная среда, поддерживающая Android SDK.

ПРИМЕЧАНИЕ
Проект не содержит готового APK: APK должен быть скомпилирован Android SDK.
