<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/logo-light.svg">
    <img alt="Spatium 3D" src="docs/logo-light.svg" width="112">
  </picture>

  <h1>SPATIUM 3D</h1>

  VST3-плагин для FL Studio и других 64-битных хостов.<br>
  Пространство, обработка звука, работа с миксом и MIDI в пяти режимах.

  <a href="https://github.com/fxxnxx/Spatium-3D/releases/latest/download/Spatium3D-1.4.0-Windows-x64-Setup.exe">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/download-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="docs/download-light.svg">
      <img alt="Скачать Spatium 3D для Windows" src="docs/download-light.svg" width="268">
    </picture>
  </a>

  <p><a href="https://github.com/fxxnxx/Spatium-3D/releases">Все версии</a></p>

  <img src="docs/3d.png" alt="Режим 3D в Spatium 3D" width="1060">
</div>

## Установка

Требуется 64-битная Windows и VST3-хост.

1. Закройте FL Studio и другие аудиопрограммы.
2. Скачайте установщик кнопкой выше и запустите его.
3. Откройте FL Studio и выберите `Options > Manage plugins > Find installed plugins`.

Плагин устанавливается в общую папку VST3. Если найдена пользовательская папка FL Studio, установщик также добавляет скрипт пианоролла. Visual C++ Runtime отдельно устанавливать не нужно.

Установщик не имеет цифровой подписи, поэтому Windows SmartScreen может показать предупреждение. Контрольная сумма для проверки файла находится ниже.

## Режимы

### 3D

Положение источника, расстояние, движение по орбите и параметры комнаты. Отдельные настройки вывода для наушников и колонок.

### MOOD

Детонация, гранулы, шумовые слои, резонанс в выбранной тональности и реверберация. Готовые пресеты помогают быстро задать основу и затем настроить каждый слой.

![Режим MOOD](docs/mood.png)

### MIX

Анализ спектра, громкости, резонансов и стерео. Обработку можно применить только по выбранным рекомендациям.

![Режим MIX](docs/master.png)

### ДОРОЖКИ

Связанные экземпляры плагина показывают громкость, маскировку и глубину дорожек. Карта помогает согласовать их место в миксе.

![Режим ДОРОЖКИ](docs/tracks.png)

### MIDI

Продолжение и концовка нот из пианоролла. Четыре варианта результата, экспорт в `.fsc` и `.mid`, обмен с пианороллом FL Studio через скрипт.

![Режим MIDI](docs/midi.png)

## Скрипт FL Studio

Выделите ноты в пианоролле и откройте `Tools > Spatium > Send to Spatium`. Если ничего не выделено, скрипт отправит все ноты паттерна.

В появившемся окне выберите вариант и нажмите `OK`. Он встанет после исходных нот. Для повторного запуска используйте `Ctrl+Alt+Y`.

## Контрольная сумма

SHA-256 установщика версии 1.4.0:

```text
f91ed43d73c185f23b5c90681e67d4b9249709a5ef32d2eb08becb5ec73b14fc
```

[Скачать SHA256SUMS.txt](https://github.com/fxxnxx/Spatium-3D/releases/latest/download/SHA256SUMS.txt)
