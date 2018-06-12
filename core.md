# Init
***

## Основные настройки  
**IP локального сервера**  
`LOCAL_SERVER_IP "127.0.0.1"`  

**IP основного сервера**  
`GLOBAL_SERVER_IP "51.254.148.220"`  

**Максимальное кол-во потоков MySQL**  
`MYSQL_POOL_SIZE 4`  

**Название для основного сервера**    
`SERVER_HOSTNAME_GLOBAL "San Andreas Battlegrounds | Open Beta Test"`  

**Название во всех остальных случаях**  
`SERVER_HOSTNAME_TEST "San Andreas Battlegrounds | Test Server"`  

**WEB ресурс сервера**  
`SERVER_WEBURL "sabattle.info"`  

**Язык сервера**  
`SERVER_LANGUAGE "ENG | RU"`  

**Название карты**  
`SERVER_MAPNAME "ENG | RU"`  

**Номер сборки сервера**  
`SERVER_NUMBER_BUIL "v0.5.3.5.0"`  

## Таблицы  
**Таблица с аккаунтами**  
`TABLE_ACCOUNTS "users"`  

**Таблица с админ аккаунтами**  
`TABLE_ADMIN "users_admin"`  

***
# >> database

	DataBaseState {
		DATABASE_NONE, // неизвестное состояния (по умолчанию)
		DATABASE_CONNECT, // подключение успешно установлено
		DATABASE_ERROR_CONNECT // подключение не установлено; произошла ошибка при подключение
	};

### SetDataBaseState()
	Описание:
	    Устанавливает статус подключения базы данных
        
	Параметры:
	    <int:playerid> - ID игрока
	    <int:DataBaseState:state> - Статус подключения

### GetDataBaseState()
	Описание:
	    Получает статус подключения базы данных
        
	Возвращаемые значения:
	    <int:DataBaseState>

