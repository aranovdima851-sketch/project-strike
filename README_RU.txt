PROJECT STRIKE — Android оболочка для HTML-прототипа

ЧТО ВНУТРИ
- Android Studio проект (Kotlin + WebView)
- Полноэкранный запуск в альбомной ориентации
- JavaScript и DOM storage включены
- Экран не гаснет во время игры
- HTML игры находится в app/src/main/assets/

КАК СОБРАТЬ APK
1. Распакуй архив.
2. Открой папку PROJECT_STRIKE_Android в Android Studio.
3. Дождись окончания Gradle Sync.
4. Выбери Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK будет в app/build/outputs/apk/debug/app-debug.apk.

ТРЕБОВАНИЯ
- Android Studio с Android SDK 35.
- JDK 17 (обычно поставляется вместе с Android Studio).
- Интернет при первой синхронизации Gradle для загрузки зависимостей.

ПРИМЕЧАНИЕ
Это Android-оболочка для текущего HTML-прототипа PROJECT STRIKE 0.1.
Она не превращает 2.5D-прототип в полноценную 3D-игру и не добавляет сетевой мультиплеер.
