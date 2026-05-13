# Правила стиля кода для Flutter

## Цель этого файла
Определить единый стиль написания кода, чтобы проект был понятным и поддерживаемым.

---

## 1. Имена (как называть)

### Файлы
Правило: все буквы маленькие, слова разделяются подчёркиванием _ (snake_case)

Примеры:
- login_screen.dart (экран)
- custom_button.dart (виджет)
- user_model.dart (модель данных)
- validators.dart (утилиты)

### Классы и виджеты
Правило: каждое слово с большой буквы (PascalCase)

Правильно:
class UserProfileScreen extends StatelessWidget { }
class LoginButton extends StatelessWidget { }
class _PrivateHelperClass { }  // приватный — с подчёркивания

Неправильно:
class userProfileScreen { }
class login_button { }

### Переменные, константы, параметры
Правило: первое слово с маленькой буквы, каждое следующее — с большой (camelCase)

Правильно:
final String userName = 'Анна';
const int maxRetryCount = 3;
void fetchUserData() { }

Неправильно:
final String user_name = 'Анна';
const int MaxRetryCount = 3;
void FetchUserData() { }

### Приватные члены (только внутри файла)
Правило: начинаются с нижнего подчёркивания _

Правильно:
int _counter = 0;
void _updateState() { }

Неправильно:
int __counter = 0;  // два подчёркивания не нужно
void updateState() { }  // нет подчёркивания — значит публичный

---

## 2. Форматирование

### Отступы
Используй 2 пробела (не табуляцию)
В Android Studio это настроено по умолчанию

### Длина строки
Максимум 80 символов
Если строка длиннее — переноси на новую

Правильно (длинная строка разбита):
ElevatedButton(
onPressed: () {
veryLongFunctionName(
parameterOne: value1,
parameterTwo: value2,
);
},
child: const Text('Кнопка'),
)

Неправильно (всё в одну строку):
ElevatedButton(onPressed: () { veryLongFunctionName(parameterOne: value1, parameterTwo: value2); }, child: const Text('Кнопка'))

### Пробелы после запятых
Правильно:
final list = [1, 2, 3, 4];
const map = {'key': 'value'};

Неправильно:
final list = [1,2,3,4];
const map = {'key':'value'};

---

## 3. Типы данных

### Всегда указывай тип явно
Правильно:
String name = 'Иван';
int count = 0;
List<String> items = [];

Неправильно:
var name = 'Иван';
var count = 0;
var items = [];

### final против const
final — значение вычисляется один раз ПРИ ЗАПУСКЕ программы
final timeNow = DateTime.now();  // сейчас 14:30, при запуске запомнится

const — значение известно ДО запуска программы (константа)
const pi = 3.14159;
const maxUsers = 100;

const Text('Привет')  // хорошо, экономит память
Text('Привет')  // плохо — каждый раз создаётся новый объект

### Не используй dynamic без причины
Правильно:
String getUserName() {
return 'Анна';
}

Неправильно:
dynamic getUserName() {
return 'Анна';
}

---

## 4. Порядок импортов

Всегда группируй импорты в таком порядке:

// 1. Встроенные библиотеки Dart
import 'dart:io';
import 'dart:async';

// 2. Пакеты Flutter
import 'package:flutter/material.dart';
import 'package:flutter/services.dart';

// 3. Сторонние пакеты (из pubspec.yaml)
import 'package:dio/dio.dart';
import 'package:shared_preferences/shared_preferences.dart';

// 4. Свои файлы (относительные импорты)
import '../widgets/custom_button.dart';
import 'auth_screen.dart';

Почему так: порядок помогает быстро находить нужные импорты и избегать конфликтов.

---

## 5. Виджеты — какой виджет когда использовать

### StatelessWidget (виджет без состояния)
Используй для виджетов, которые не меняются после создания.
Пример: статическая кнопка, иконка, текст, аватарка.

class MyButton extends StatelessWidget {
const MyButton({required this.onPressed, super.key});
final VoidCallback onPressed;

@override
Widget build(BuildContext context) {
return ElevatedButton(
onPressed: onPressed,
child: const Text('Нажми'),
);
}
}

Когда использовать: всегда, если виджет не меняется сам и не имеет внутреннего состояния.

### StatefulWidget (виджет с состоянием)
Используй, когда виджет может меняться (счётчик, текстовое поле, анимация).

class Counter extends StatefulWidget {
const Counter({super.key});

@override
State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
int _count = 0;

void _increment() {
setState(() {
_count++;
});
}

@override
Widget build(BuildContext context) {
return Column(
children: [
Text('Счёт: $_count'),
ElevatedButton(
onPressed: _increment,
child: const Text('+1'),
),
],
);
}
}

### setState() — перерисовка виджета
setState(() {
// Здесь меняем переменные состояния
_count++;
_userName = 'Новое имя';
});
// После этого Flutter перерисует экран (вызовет build())

---

## 6. Комментарии

### Однострочные комментарии (для объяснения внутри кода)
// Создаём контроллер, чтобы получить текст из поля ввода
final controller = TextEditingController();

// Показываем ошибку, если email не введён
if (email.isEmpty) {
ScaffoldMessenger.of(context).showSnackBar(
const SnackBar(content: Text('Введите email')),
);
}

### Документирующие комментарии (для публичных API)
Три косых черты (///) создают документацию, которая видна при наведении на функцию.

/// Проверяет, является ли email корректным.
///
/// Пример использования:
/// if (isValidEmail('user@example.com')) {
///   print('Email правильный');
/// }
///
/// [email] — строка, которую нужно проверить.
/// Возвращает true, если email корректный, иначе false.
bool isValidEmail(String email) {
return email.contains('@');
}

---

## 7. Константы — выноси в отдельные файлы по назначению

### Плохо (хардкод)
Text('Привет', style: TextStyle(color: Color(0xFF6200EE), fontSize: 16))
Container(color: Colors.blue)

### Хорошо (константы в отдельных файлах по назначению)

Создай структуру папок lib/core/constants/ со следующими файлами:

**Файл: lib/core/constants/app_colors.dart**

```dart
import 'package:flutter/material.dart';

class AppColors {
  static const Color primary = Color(0xFF6200EE);
  static const Color secondary = Color(0xFF03DAC6);
  static const Color error = Color(0xFFB00020);
  static const Color background = Colors.white;
  static const Color surface = Colors.white;
  static const Color textPrimary = Colors.black87;
  static const Color textSecondary = Colors.black54;
}
```

**Файл: lib/core/constants/app_text_styles.dart**

```dart
import 'package:flutter/material.dart';
import 'app_colors.dart';

class AppTextStyles {
  static const TextStyle headline = TextStyle(
    fontSize: 24,
    fontWeight: FontWeight.bold,
    color: AppColors.textPrimary,
  );
  
  static const TextStyle body = TextStyle(
    fontSize: 16,
    color: AppColors.textPrimary,
  );
  
  static const TextStyle caption = TextStyle(
    fontSize: 12,
    color: AppColors.textSecondary,
  );
}
```

**Файл: lib/core/constants/app_dimensions.dart**

```dart
class AppSpacing {
  static const double xs = 4.0;
  static const double sm = 8.0;
  static const double md = 12.0;
  static const double lg = 16.0;
  static const double xl = 24.0;
  static const double xxl = 32.0;
}

class AppBorderRadius {
  static const double sm = 4.0;
  static const double md = 8.0;
  static const double lg = 12.0;
  static const double xl = 16.0;
  static const double circle = 999.0;
}
```

**Файл: lib/core/constants/app_routes.dart**

```dart
class AppRoutes {
  static const String login = '/login';
  static const String register = '/register';
  static const String home = '/home';
  static const String profile = '/profile';
}
```

### Использование:
```dart
Text(
  'Привет',
  style: AppTextStyles.headline,
)
Container(
  color: AppColors.primary,
  padding: const EdgeInsets.all(AppSpacing.lg),
  child: const Text('Кнопка'),
)
```

### Почему раздельные файлы:
- app_colors.dart — все цвета в одном месте
- app_text_styles.dart — все стили текстов (импортирует цвета)
- app_dimensions.dart — отступы и радиусы (не смешиваются с цветами)
- app_routes.dart — маршруты навигации (отдельно, так как не связаны с дизайном)
- Легче находить нужную константу
- Меньше конфликтов при работе в команде
- Можно подключать только нужное (например, import 'app_dimensions.dart' без цветов)

## 8. Чего делать нельзя
Запрещено:

var x = 5; // не используй var
dynamic y = 'text'; // не используй dynamic без причины
String z; // не оставляй неинициализированными

// не используй ignore без комментария
// ignore: unused_local_variable
int unused;

Хорошо:

int x = 5;
String y = 'text';
String z = ''; // инициализируем пустой строкой

// ignore: unused_local_variable - временно, убрать после рефакторинга
int unused;

// Удаляем старый код, а не комментируем (Git помнит историю)

## 9. Проверка кода
- Перед тем как предложить код, убедись:
- Все ли имена в правильном регистре?
- Нет ли var и dynamic?
- Использован ли const где возможно?
- Не слишком ли длинные строки?
- Есть ли комментарии для сложных мест?

## Запомни главное
Что делать и как:

Называть файлы — snake_case
Называть классы — PascalCase
Называть переменные — camelCase
Приватные члены — начинаются с _
Отступы — 2 пробела
Типы — указывать явно
Константы — выносить в отдельные файлы по назначению (app_colors.dart, app_text_styles.dart, app_dimensions.dart, app_routes.dart)
Комментарии — только полезные, на русском

