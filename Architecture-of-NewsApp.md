# NewsApp документация
----
## Описание
---
NewsApp - новостное андроид приложение, отображающее данные на тематику "android".
Архитектура приложения включает в себя структуру Clean Architecture(UseCases, Repository и т.д.), принципы SOLID и реализует MVVM.
---
## **Архитектура**
----
Быстрый просмотр раздела:
1. Domain
2. Data
3. Presentation
-------
Приложение реализует паттерн MVVM, вот диаграмма его архитектуры:

## 1. _Domain_
Содержит:
* интерфейс NewsRepository репозитория, который будет получать данные из сети
* бизнес-операцию, которая представляется в виде UseCase и вынесена в отдельный класс (исп. operator fun invoke так что вызывается как функция),
принимает репозиторий как параметр и является делегатом его работы для viewmodel в _Presentation_ слое
* главную модель данных News, используемую для бизнес-логики
Файлы: 


## 2. _Data_
Содержит:
* константы Constants для работы сетевого запроса
* маппер-расширение Article.toNews преобразующий список новостей в модель данных News _Domain_ слоя
* модели данных Article, NewsResponse, Source работают вложенно как DTO
* API интерфейс NewsAPI, интерсептор RetryInterceptor и сущность RetrofitInstanse для осуществления сетевых запросов на получение списка новостей
* Интерфейс RemoteDataSource и его имплементацию RemoteDataSourceImpl как способ делегирования вызова методов NewsAPI
* Реализацию NewsRepository из _Domain_ слоя в виде NewsRepositoryImpl, который использует RemoteDataSourceImpl для получение данных
из сетевого запроса, далее он преобразовывает их с помощью маппера-расширение Article.toNews и возвращает новый(преобразованный) список данных
Файлы: 


## 3. _Presentation_
Содержит:
* composable-функции (MainScreen,NewsItemCard,DetailScreen), которые отображают UI и автомотически рекомпозируются под изменением данных
* модель данных NewsItem для использования в UI
* маппер-расширение News.toNewsItem преобразующий список новостей _Domain_ слоя в модель данных _Presentation_ слоя NewsItem
* NewsViewModel для хранения, управления состоянием UI в виде StateFlow, а также вызова UseCase и обрабатывания ошибки при попытке получить из него данные
* NewsViewModelFactory для создания своей версии viewmodel
* sealed class NavigationScreens, для хранения объектов навигации (точек навигации) таких как MainScreen и DetailScreen
* навигацию в активити MainActivity, реализованной через navController и navHost
Файлы:
