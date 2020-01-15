# OSM2VectorTiles Belarus #

Это форк проекта [osm2vectortiles](https://github.com/osm2vectortiles/osm2vectortiles)

Основные отличия:

* Добавлены языки "be" и "be-tarask". К сожалению, архитектурно в osm2vectortiles не продумано добавление языков, поэтому пришлось править кучу файлов.

* В настройках изменены BBOX экспорта и источник OSM-диффов для республики Беларусь.

* Добавлена простая инструкция на русском языке для поднятия/обновления тайлов.

## Необходимые условия ##

* Устанавливаем [docker](https://docs.docker.com/engine/installation/)
    
* Устанавливаем docker-compose
    
```
curl -L https://github.com/docker/compose/releases/download/1.9.0/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```
    
* Устанавливаем sqlite
```
sudo apt install sqlite3
```

* Устанавливаем postgres
```
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
```

## [Генерация векторных тайлов](https://github.com/vitalcrazz/osm2vectortiles/wiki/Генерация-тайлов) ##

## [Обновление векторных тайлов](https://github.com/vitalcrazz/osm2vectortiles/wiki/Обновление-тайлов) ##

## [Настройка и запуск тайлсервера](https://github.com/vitalcrazz/osm2vectortiles/wiki/Тайлсервер) ##

## [Распаковка тайлов из tiles.mbtiles (sqlite) в файлы для отдачи их nginx](https://github.com/vitalcrazz/osm2vectortiles/wiki/Распаковка-тайлов) ##
