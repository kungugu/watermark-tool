# BMP Watermarker

Консольная программа накладывает водяной знак на несжатое 24-битное BMP-изображение. Знак размещается в левом верхнем углу. В области пересечения цвет каждого пикселя складывается из 70 % цвета оригинала и 30 % цвета знака.

## Сборка и запуск

Нужны CMake 3.10+ и компилятор C++17. Из корня проекта в Linux или macOS выполните:

```bash
cmake -S . -B build
cmake --build build
./build/WaterMarkTool test_data/original.bmp test_data/watermark.bmp build/result.bmp
```

Аргументы по порядку — [оригинал](test_data/original.bmp), [водяной знак](test_data/watermark.bmp) и путь для сохранения результата.

## Проверка

Сравните полученный BMP с [эталоном](test_data/result.bmp):

```bash
cmp build/result.bmp test_data/result.bmp
```

При совпадении команда завершается без вывода. [GitHub Actions](https://github.com/kungugu/watermark-tool/actions/workflows/c-cpp.yml) выполняет сборку и эту проверку для pull request в `main` и после обновления `main`.

## Участники

1. Кунгуров Никита — чтение и запись BMP.
2. Мартышин Андрей — наложение водяного знака и тестовые изображения.
3. Куликов Артемий — интеграция, запуск из командной строки, CI и документация.
