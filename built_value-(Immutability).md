1. Добавить пакеты в pubspec.yaml:
```
dependencies:
  ...
  built_value: ^6.4.0
  built_collection: ^4.2.0

```

2. Добавляем dev-зависимости для генерации кода 
```
dev_dependencies:
  ...
  build_runner:
  built_value_generator: ^6.4.0
  # build_runner без указания версии - так и нужно
```


3. Открываем терминал в папке проекта, либо используем встроенный в Android Studio. Запускаем демона-генератора:
`flutter packages pub run build_runner watch`

4. Для удобства создания built_value-моделей, можете использовать Live Template для Android Studio:
```
abstract class $CLASS_NAME$ implements Built<$CLASS_NAME$, $CLASS_NAME$Builder> {
  $CLASS_NAME$._();
  factory $CLASS_NAME$([void Function($CLASS_NAME$Builder) updates]) = _$$$CLASS_NAME$;
}
```