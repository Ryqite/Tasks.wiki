# NewsApp документация
----
## Описание
NewsApp - новостное андроид приложение, отображающее данные на тематику "android".
Архитектура приложения включает в себя структуру Clean Architecture(UseCases, Repository и т.д.), принципы SOLID и реализует MVVM.
---
## **Архитектура**
----
Быстрый просмотр раздела:
1. [Domain](https://github.com/Ryqite/Tasks/wiki/Architecture-of-NewsApp#1-domain)
2. [Data](https://github.com/Ryqite/Tasks/wiki/Architecture-of-NewsApp#2-data)
3. [Presentation](https://github.com/Ryqite/Tasks/wiki/Architecture-of-NewsApp#3-presentation)
4. [Diagrams](https://github.com/Ryqite/Tasks/wiki/Architecture-of-NewsApp#диаграммы-приложения)
-------
## 1. _Domain_
Содержит:
* интерфейс `NewsRepository` репозитория, который будет получать данные из сети
* бизнес-операцию, которая представляется в виде `UseCase` и вынесена в отдельный класс (исп. operator fun invoke так что вызывается как функция),
принимает репозиторий как параметр и является делегатом его работы для viewmodel в _Presentation_ слое
* главную модель данных `News`, используемую для бизнес-логики
-----
### _ Файлы: _
* `NewsRepository`, `News`, `GetLatestNewsUseCase`

## 2. _Data_
Содержит:
* константы `Constants` для работы сетевого запроса
* маппер-расширение `Article.toNews` преобразующий список новостей в модель данных `News` _Domain_ слоя
* модели данных `Article`, `NewsResponse`, `Source` работают вложенно как DTO
* API интерфейс `NewsAPI`, интерсептор `RetryInterceptor` и сущность `RetrofitInstanse` для осуществления сетевых запросов на получение списка новостей
* Интерфейс `RemoteDataSource` и его имплементацию `RemoteDataSourceImpl` как способ делегирования вызова методов `NewsAPI`
* Реализацию `NewsRepository` из _Domain_ слоя в виде `NewsRepositoryImpl`, который использует `RemoteDataSourceImpl` для получение данных
из сетевого запроса, далее он преобразовывает их с помощью маппера-расширение `Article.toNews` и возвращает новый(преобразованный) список данных\
-----
### _ Файлы: _
* `Constants`, `Article.toNews`, `Article`, `NewsResponse`, `Source`, `NewsAPI`
* `RetryInterceptor`, `RetrofitInstanse`, `RemoteDataSource`, `RemoteDataSourceImpl`, `NewsRepositoryImpl`

## 3. _Presentation_
Содержит:
* composable-функции (`MainScreen`,`NewsItemCard`,`DetailScreen`), которые отображают UI и автомотически рекомпозируются под изменением данных
* модель данных `NewsItem` для использования в UI
* маппер-расширение `News.toNewsItem` преобразующий список новостей _Domain_ слоя в модель данных _Presentation_ слоя `NewsItem`
* `NewsViewModel` для хранения, управления состоянием UI в виде StateFlow, а также вызова `GetLatestNewsUseCase` и обрабатывания ошибки при попытке получить из него данные
* `NewsViewModelFactory` для создания своей версии viewmodel
* sealed class `NavigationScreens`, для хранения объектов навигации (точек навигации) таких как `MainScreen` и `DetailScreen`
* навигацию в активити `MainActivity`, реализованной через navController и navHost
------
### _ Файлы: _
* `MainScreen`,`NewsItemCard`,`DetailScreen`, `NavigationScreens`, `NewsItem`, `News.toNewsItem`,
* `MainActivity`, `NewsViewModel`, `NewsViewModelFactory`
---
## Диаграммы приложения:
### 1. Диаграмма архитектуры
<img width="816" height="1591" alt="MVVM Scheme drawio" src="https://github.com/user-attachments/assets/8bfa8271-e3e8-4f9b-a511-d9c09b611738" />

---
## Особенности архитектуры:
- реактивный подход к отображению состояния используя StateFlow 
- управление маршрутами через декларативную навигацию Compose Navigation
---
## Обработка ошибок:
Функция которая обеспечивает точное определение типа ошибки и информирует пользователя через логи:
```kotlin
    private fun handleError(e: Exception) {
        when (e) {
                is IOException -> Log.e("ErrorHandler","Ошибка сети: ${e.message}")
                is HttpException -> when (e.code()) {
                    401 -> Log.e("ErrorHandler","Требуется авторизация")
                    403 -> Log.e("ErrorHandler","Доступ запрещен")
                    404 -> Log.e("ErrorHandler","Новости не найдены")
                    in 500..599 -> Log.e("ErrorHandler","Ошибка сервера")
                    else -> Log.e("ErrorHandler","HTTP ошибка: ${e.code()}")
                }
                else -> Log.e("ErrorHandler","Неизвестная ошибка")
            }
        }
```
-----
Используется в данном участке кода, но сама по себе универсальна и может быть вставлена по всему проекту:
```kotlin
    private fun loadNewsItems(){
        viewModelScope.launch {
            try {
            _latestNews.value = getLatestNews().map { it.toNewsItem() }
            } catch (e: Exception) {
                handleError(e)
            }
        }
    }
```
