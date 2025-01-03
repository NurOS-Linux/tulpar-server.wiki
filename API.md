Документация по API <br>
# Версия v1.0, старая, но рабочая
- `https://server.com/package/example` - скачивание пакета
- `https://server.com/package/example/manifest.json` - просмотр любого файла в пакете, за исключением папок.
# Версия v2.0, начиная с tulpar-server 1.2
- `https://server.com/api/v2.0/get?package=example` - скачивание пакета
- `https://server.com/api/v2.0/get?package=example&path=manifest.json` - просмотр любого файла в пакете.
- `https://server.com/api/v2.0/get?package=example&path=/scripts/postinstall` - просмотр любого файла в папке! **ДОБАВЛЕНА ПОДДЕРЖКА ПАПОК**, относительный путь.
### Другая информация в API v2.0:
- `https://server.com/api/v2.0/info?property=os.name` - получение любой системной переменной