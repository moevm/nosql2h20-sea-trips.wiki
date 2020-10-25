# Схема БД

### SQL :
<img src="https://i.postimg.cc/XN9G7Xp5/sea-trips-sql-model-3.png" alt="drawing" width="400"/>

### NOSQL:
<img src="https://i.postimg.cc/P51frdqc/2020-10-22-21-46-14.png" alt="drawing" width="400"/>

# Список сущностей

### SQL:
1. Sea Trip – Cущность морского путешествия, включает в себя следующие атрибуты:  
`Id`: Int – уникальный идентификатор  
`ShipName`: String – Название судна  
`Commander`: String – Имя командира  
`DepartureId`: Int – уникальный идентификатор начальной точки путешествия  
`DestanationId`: Int – уникальный идентификатор конечной точки путешествия  
`StartDate`: Date – дата начала путешествия  
`EndDate`: Date – дата окончания путешествия  
`Distance`: Double – расстояние пройденное судном за время путешествия  

2. Point – точка на земном шаре (мб. город, порт, остров и тп.):  
`Id`: Int – уникальный идентификатор  
`Name`: String – название точки  
`Lat`: Double – широта  
`Lon`: Double – долгота  

### NOSQL(MongoDB):

Каждое путешествие представляет собой отдельный документ. Идентификатором документа является идентификатор путешествия. В документе есть поля “shipName”, “commander”, “startDate”, “endDate”, “distance”, “departure”, “destination”. Поля “departure”, “destination” являются вложенными документами, у которых есть поля “name”, “lat”, “lon”.

# Оценка объема информации:

### MongoDB ("чистый" объем):
1. SeaTrip:  
`shipName` - 50B  
`commander` - 50B  
`startDate` - 4B  
`endDate` - 4B  
`distance` - 8B  

2. Point:  
`name` - 32B  
`lat` - 8B  
`lon` - 8B  

Тогда чистый объем информации будет равен  `N * (size(SeaTrips) + P(=2) * size(Point))` = 212N байт, Где N - количество путешествий, P - количество точек для каждого путешествия, равное 2.

### MongoDB (фактический объем):
1. SeaTrip:  
`_id` - 12B  
`shipName` - 50B  
`commander` - 50B  
`startDate` - 4B  
`endDate` - 4B  
`distance` - 8B  
`departure` - 12B  
`destination` - 12B  

2. Point:  
`_id` - 12B  
`name` - 32B  
`lat` - 8B  
`lon` - 8B  

Тогда фактический объем информации будет равен  `N * (size(SeaTrips) + P(=2) * size(Point))` = N(152 + 120) = 272N байт, Где N - количество путешествий, P - количество точек для каждого путешествия, равное 2. 

**Избыточность модели данных MongoDB: 272N/212N**

### SQL ("чистый" объем):
1. SeaTrip:  
`ShipName` – 50B  
`Commander` – 50B  
`StartDate` – 3B  
`EndDate` – 3B  
`Distance` – 8B  

2. Point:  
`Name` – 32B  
`Lat` – 8B  
`Lon` – 8B  

Тогда чистый объем информации будет равен  `N * (size(SeaTrips) + P(=2) * size(Point))` = 210N байт, Где N - количество путешествий, P - количество точек для каждого путешествия, равное 2.

### SQL (фактический объем):
1. SeaTrip:  
`Id` – 4B  
`ShipName` – 50B  
`Commander` – 50B  
`DepartureId` – 4B  
`DestanationId` – 4B  
`StartDate` – 3B  
`EndDate` – 3B  
`Distance` – 8B  

2. Point:  
`Id` – 4B  
`Name` – 32B  
`Lat` – 8B  
`Lon` – 8B  

Тогда чистый объем информации будет равен  `N * (size(SeaTrips) + P(=2) * size(Point))` = 230N байт, Где N - количество путешествий, P - количество точек для каждого путешествия, равное 2.

**Избыточность модели данных SQL: 230N/210N**

### Запрос на поиск путешествия по id по всей коллекции путешествий (без учета индексов):

В MongoDb – `O(M)`  
В SQL БД – `O(2 * (M * P))` = `O(2MP)`, т.к. необходимо сделать 2 раза операцию join на таблицу Point; размер таблицы Point - P, таблицы SeaTrips - M

# Запросы:

**Добавление путешествия**:  
MongoDB:  
```python
db.seaTrips.insertOne(
{
_id:1,
	shipName: "St. Elena",
	commander: "David Porter Jr.",
	startDate: new Date(41242142),
endDate: new Date(41242142),
distance: 9356.54,
departure: {
    "_id": 21,
    "name": "New York",
    "lat": 134.2144,
    "lon": 95.313
  },
destination: {
    "_id": 22,
    "name": " Los Angeles",
    "lat": 184.2144,
    "lon": 75.313
  },
})
```  
SQL
```sql
INSERT INTO Point VALUES(...)
INSERT INTO SeaTrip VALUES(...)
```

**Поиск записи по id:**
MongoDB:  
```python
db.seaTrips.find({_id:1})
```  
SQL
```sql
SELECT SeaTrip.ShipName, SeaTrip.Commander, Point.name as `Departure`, 
Point.name as `Destination`, SeaTrip.StartDate, SeaTrip.EndDate, SeaTrip.Distance FROM SeaTrip
LEFT JOIN Point
ON Point.Id = SeaTrip.DestinationId
LEFT JOIN Point
ON Point.Id = SeaTrip.DepartureId
WHERE SeaTrip.Id = [id]
```

**Поиск путешествий в определенный временной интервал:**  
MongoDB:  
```python
db.seaTrips.find(
startDate: {
   $gte: "Sun May 30 20:40:36 +0000 2010"
},
endDate: {
   $lt:"Mon May 30 18:47:00 +0000 2015",
})
```

SQL:  
```sql
SELECT SeaTrip.ShipName, SeaTrip.Commander, Point.name as `Departure`, 
Point.name as `Destination`, SeaTrip.StartDate, SeaTrip.EndDate, SeaTrip.Distance FROM SeaTrip
LEFT JOIN Point
ON Point.Id = SeaTrip.DestinationId
LEFT JOIN Point
ON Point.Id = SeaTrip.DepartureId
WHERE SeaTrip.startDate > "Sun May 30 20:40:36 +0000 2010"
AND SeaTrip.startDate < "Mon May 30 18:47:00 +0000 2015"
```

# Сравнение MongoDB и SQL модели данных:  
SQL требует меньше памяти: 230N против 272N. Написание SQL запросов занимает больше времени.
Время доступа к данным является преимуществом MongoDB, потому что в SQL данные хранятся в 2 таблицах, а в MongoDB 1 коллекция (вложенные документы, данные не в нормальной форме).