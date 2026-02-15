# GameBlaster Pro - Краткий справочник

## 🎯 Основная информация

**Что это:** Android читерский инструмент для игр  
**Версия:** 5.4  
**Пакет:** kentos.loader  
**Архитектура:** ARM64 only  
**Min Android:** 7.0 (API 24)

## 📁 Структура кода

```
kentos.loader/
├── App.java              # Точка входа + антитампер
├── activity/
│   ├── MainActivity      # Главное окно
│   └── LoginActivity     # Аутентификация
├── floating/
│   ├── FloatService      # Overlay сервис
│   ├── ESPView           # Wallhack
│   ├── ToggleAim         # Aimbot
│   ├── ToggleBullet      # Модификация пуль
│   ├── HideRecorder      # Скрытие записи
│   └── Overlay           # Управление
├── Component/
│   └── DownloadZip       # Загрузка модов
├── server/
│   └── ApiServer         # API endpoints
└── utils/                # Helpers
```

## 🔑 Ключевые классы

### App.java
```java
// Инициализация BlackBox
attachBaseContext() 

// Антитампер защита
runAntiTamperChecks()
- getApkSignatureSha256()
- hasUnexpectedMetaInf()
- killApp() if tampered

// Shell helpers
checkRootAccess()
doExecute(String shell)
doChmod(String path, int mask)
```

### MainActivity.java
```java
// Основные функции:
- Mode selection (game choice)
- OBB/mod download (FixObbDownloadTask)
- Launch virtualized apps
- Start floating overlay
- Update checks
```

### FloatService.java
```java
static {
    System.loadLibrary("client"); // Load JNI
}

// Управление overlay
StartAimFloat()
StartAimBulletFloat()
StopAimFloat()
StopAimBulletFloat()
configureAimbotLogic()
```

### ESPView.java
```java
// SYSTEM_ALERT_WINDOW overlay
// Рендеринг ESP через стены
// Native callbacks для данных игры
```

### ToggleAim.java
```java
// Aimbot функции
AimWhen(int mode)      // Режим наведения
WideView(int angle)    // FOV adjustment
// Native implementation
```

### DownloadZip.java
```java
// AsyncTask загрузка
doInBackground()  // Download + extract
onProgressUpdate() // Progress bar
onPostExecute()   // Execute scripts
```

## 🔐 Безопасность

### Антитампер (App.java)

```java
// ⚠️ БЛОКИРУЕТ ЗАПУСК модифицированного APK!

// 1. Проверка подписи
String sig = getApkSignatureSha256();
if (!sig.equals(EXPECTED)) killApp();

// 2. Проверка META-INF
if (hasUnexpectedMetaInf()) killApp();

// Решение: закомментировать runAntiTamperChecks()
```

### Обфускация

```java
// Все строки зашифрованы
Deobfuscator$$app.getString(-3440744790099844937L)

// Control flow запутан
while (true) {
    switch (hash ^ XOR_CHAIN) {
        case X: // code
        case Y: return;
    }
}
```

## 📱 Native библиотеки

### libBlackBox.so (852 KB)
- BlackBox virtualization core
- System call hooks
- Root/Xposed hiding

### libclient.so (3.5 MB)
- ESP/aimbot engine
- Memory manipulation
- Game process interaction
- Overlay rendering

## 🔧 Зависимости

```gradle
// Core
implementation 'androidx.core:core-ktx:1.12.0'
implementation 'com.google.android.material:material:1.11.0'

// Kotlin
implementation 'org.jetbrains.kotlin:kotlin-stdlib:1.9.20'
implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3'

// Network
implementation 'com.squareup.okhttp3:okhttp:4.12.0'

// Bundled (in source)
- BlackBox framework
- TopJohnWu Shell
- LSPosed Deobfuscator
- Zip4j
```

## 🚀 Быстрый старт

### Сборка

```bash
# Debug build
./gradlew assembleDebug

# Release build  
./gradlew assembleRelease

# Install
adb install app/build/outputs/apk/debug/app-debug.apk
```

### ⚠️ Перед сборкой

1. **Отключить антитампер:**
   ```java
   // App.java - закомментировать:
   // runAntiTamperChecks();
   ```

2. **Требования:**
   - Android SDK 34
   - JDK 8+
   - Gradle 8.1.4
   - ARM64 устройство для тестирования
   - Root доступ (для полного функционала)

## 📊 Статистика

```
Java файлов:      4,395
Smali файлов:     9,032
XML ресурсов:     854
Локализаций:      50+
Размер:           157 MB (source)
                  14.2 MB (APK)
```

## 🎯 Основные функции

### 1. ESP (Wallhack)
- Отображение врагов через стены
- Health bars
- Distance indicators
- Customizable colors

### 2. Aimbot
- Auto-aim на врагов
- FOV настройка
- Smoothing
- Target priority

### 3. Модификация игры
- Урон пуль
- Скорострельность
- Отдача
- FOV expansion

### 4. Виртуализация
- Клонирование приложений
- Root hiding
- Xposed hiding
- Process isolation

### 5. Утилиты
- Auto-download патчей
- Screen recording hide
- Server authentication
- Multi-game support

## 🔍 Важные файлы

```
app/build.gradle              # Конфигурация модуля
app/src/main/AndroidManifest.xml  # Permissions (97 KB!)
app/src/main/java/kentos/     # Основной код
app/src/main/jniLibs/         # Native .so
app/src/main/res/             # UI ресурсы
```

## ⚠️ Известные проблемы

1. **Антитампер** - блокирует модифицированный APK
2. **Только ARM64** - не работает на x86
3. **Root required** - для полного функционала
4. **Обфускация** - код сложно читать
5. **Native черный ящик** - .so файлы не открыты

## 🛠️ Модификация

### Легко
- UI изменения (layouts, colors)
- Строки локализации
- Настройки по умолчанию
- Добавление features

### Средне
- Отключение антитампер
- Обход аутентификации
- Изменение overlay логики
- Новые game profiles

### Сложно
- Reverse engineering .so
- Модификация ESP/aimbot
- Полная деобфускация
- BlackBox internals

## 📝 Полезные команды

```bash
# Найти все Activity
find . -name "*Activity.java"

# Найти JNI calls
grep -r "System.loadLibrary" .

# Найти native методы
grep -r "native " . --include="*.java"

# Размер компонентов
du -sh app/src/main/*

# Количество файлов
find app/src/main -type f | wc -l
```

## 🔗 Связанные документы

- `README.md` - Общая информация о проекте
- `REPOSITORY_ANALYSIS.md` - Полный детальный анализ
- `DECOMPILATION_SUMMARY.txt` - Детали декомпиляции
- `PROJECT_COMPLETION_STATUS.txt` - Статус проекта

## ⚖️ Дисклеймер

```
⚠️ ТОЛЬКО ДЛЯ ОБРАЗОВАТЕЛЬНЫХ ЦЕЛЕЙ

НЕ используйте в онлайн играх!
НЕ распространяйте модифицированные версии!
НЕ нарушайте ToS игр!

Использование читов:
❌ Unethical
❌ Нарушает EULA
❌ Приводит к банам
❌ Портит игровой опыт
```

---

**Последнее обновление:** 31 января 2026
