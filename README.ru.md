<h1 align="center">FLAtlas Savegame Editor</h1>

<p align="center">
  <strong>Более безопасный редактор сохранений Freelancer для одиночной игры, модов и тестирования.</strong>
</p>

<p align="center">
  <a href="README.md">English</a>
  |
  <a href="README.de.md">Deutsch</a>
  |
  <strong>Русский</strong>
</p>

<p align="center">
  <a href="https://github.com/flathack/FLAtlas---Save-Game-Editor/releases/tag/v1.0.0">
    <img alt="Актуальный релиз" src="https://img.shields.io/badge/Latest%20Release-v1.0.0-00d5ff?style=for-the-badge">
  </a>
  <a href="https://github.com/flathack/FLAtlas---Save-Game-Editor/releases/download/v1.0.0/FLAtlas-Savegame-Editor-v1.0.0-windows-x64.zip">
    <img alt="Скачать Windows x64" src="https://img.shields.io/badge/Download-Windows%20x64-1f8cff?style=for-the-badge">
  </a>
  <a href="https://www.moddb.com/games/freelancer/downloads/flatlas-savegame-editor">
    <img alt="Скачать на ModDB" src="https://img.shields.io/badge/ModDB-Freelancer%20Download-f4a300?style=for-the-badge">
  </a>
</p>

<p align="center">
  <img alt="Вид вселенной в FLAtlas Savegame Editor v0.9.3" src="assets/screenshots/flatlas-savegame-editor-v0.9.3.png">
</p>

## Скачать

| Сборка | Для кого | Скачать |
| --- | --- | --- |
| **Windows x64** | Большинство ПК с Windows | [FLAtlas-Savegame-Editor-v1.0.0-windows-x64.zip](https://github.com/flathack/FLAtlas---Save-Game-Editor/releases/download/v1.0.0/FLAtlas-Savegame-Editor-v1.0.0-windows-x64.zip) |
| **Windows ARM64** | Устройства Windows на ARM | [FLAtlas-Savegame-Editor-v1.0.0-windows-arm64.zip](https://github.com/flathack/FLAtlas---Save-Game-Editor/releases/download/v1.0.0/FLAtlas-Savegame-Editor-v1.0.0-windows-arm64.zip) |
| **Linux x64** | 64-битные Linux-системы | [FLAtlas-Savegame-Editor-v1.0.0-linux-x64.tar.gz](https://github.com/flathack/FLAtlas---Save-Game-Editor/releases/download/v1.0.0/FLAtlas-Savegame-Editor-v1.0.0-linux-x64.tar.gz) |
| **Страница релиза** | Изменения, контрольные суммы, старые сборки | [GitHub Releases](https://github.com/flathack/FLAtlas---Save-Game-Editor/releases/tag/v1.0.0) |
| **Зеркало ModDB** | Страница загрузки для сообщества Freelancer | [FL Atlas Savegame Editor на ModDB](https://www.moddb.com/games/freelancer/downloads/flatlas-savegame-editor) |

Скачайте архив, распакуйте его в отдельную папку и запустите редактор из распакованной папки (`FLAtlas.SGE.Avalonia.exe` в Windows, `FLAtlas.SGE.Avalonia` в Linux). Уже установленные версии обновляются встроенным средством обновления.

## Назначение

FLAtlas Savegame Editor — самостоятельный редактор файлов сохранений Microsoft Freelancer (`.fl`) для одиночной игры. Он помогает чинить сохранения, менять прогресс, тестировать комплектацию кораблей, проверять сохранения из модов и безопасно просматривать исходные данные сохранения.

Редактор читает игровые данные из выбранной установки Freelancer или мода, поэтому системы, базы, фракции, корабли, оборудование, товары, jump gates и jump holes отображаются в соответствии с вашей реальной установкой.

## Возможности

- Изменение кредитов, ранга, описания, текущей системы, текущей базы и фракции игрока.
- Редактор персонажа для Трента: тело, голова и руки с живым 3D-предпросмотром, собранным как в игре, а также поиск, фильтр по полу и шаблоны костюмов.
- Просмотр и настройка корабля, основных компонентов, оборудования, hardpoints, оружия, щитов, thrusters, груза и товаров.
- Работа с репутацией, открытыми объектами, посещенными системами, заблокированными воротами и данными вселенной Freelancer.
- Распознавание названий из vanilla Freelancer, Freelancer HD Edition и модифицированных установок.
- Проверка сохранений с сохранением неизвестных или нераспознанных строк вместо их скрытого удаления.
- Вкладка Expert: редактирование расшифрованного сохранения как текста через тот же путь с предпросмотром, резервной копией и шифрованием, а также поиск всех никнеймов игровых данных с их хешами Freelancer для ручного редактирования файлов.

## Безопасность

- Создает резервные копии перед записью изменений в сохранение.
- Сохраняет шифрованные `FLS1`-сохранения при записи.
- По возможности сохраняет неизвестные строки сохранения для обратимой записи.
- Блокирует рискованные действия, пока запущен Freelancer.
- Предупреждает о проблемах совместимости перед сохранением.

Рекомендуется дополнительно хранить личные резервные копии важных сохранений, особенно перед крупными экспериментальными изменениями.

## Примечание о публичном репозитории

Этот репозиторий GitHub является публичной страницей загрузки и информации для FLAtlas Savegame Editor. Файлы релизов публикуются через GitHub Releases. Разработка ведется приватно; полный исходный код намеренно не находится в этом публичном репозитории.

## Поддержка

Сообщения об ошибках, предложения функций и вопросы по релизам можно отправлять через [GitHub Issues](https://github.com/flathack/FLAtlas---Save-Game-Editor/issues).
