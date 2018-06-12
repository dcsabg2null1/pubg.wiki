# Init
***

### AddAdminIterator(playerid)
	Описание:
	    Добавляет ID игрока в итератор Admin
	    (foreach(new i:Admin))
        
	Параметры:
	    <int:playerid> - ID игрока

### RemoveAdminIterator(playerid)
	Описание:
	    Удаляет игрока из итератора Admin
        
	Параметры:
	    <int:playerid> - ID игрока

### SetPlayerAdminLevel(playerid, level)
	Описание:
	    Устанавливает игроку уровень админ прав
        
	Параметры:
	    <int:playerid> - ID игрока
	    <int:level> - уровень админ прав

	Автовызываемая функция:
	    AddAdminIterator(playerid)

### GetPlayerAdminLevel(playerid)
	Описание:
	    Получает уровень админ прав у игрока
        
	Параметры:
	    <int:playerid> - ID игрока

	Возвращаемые значения:
	    0 - в случае отсутствия админ прав
	    во всех остальных случаях, возвращаемое значение будет равно уровню админ прав

### ResetPlayerAdminLevel(playerid) 
	Описание:
	    Cбрасывает у игрока админ-права
        
	Параметры:
	    <int:playerid> - ID игрока

	Автовызываемая функция:
	    RemoveAdminIterator(playerid)

	Автовызов:
	    OnPlayerConnect(playerid)
	    OnPlayerDisconnect(playerid)


# api >> users_admin
***

### IsPlayerAdminFromName(name[])
	Описание:
	    Проверяет является ли указанной игрок (по нику) администратором
        
	Параметры:
	    <string:name> - Ник игрока

	Возвращаемые значения:
	    -1 - подключение с базой данных не установленно
	    0 - игрок не администратор
	    во всех остальных случаях, возвращаемое значение будет равно уровню админ прав

### AddAdminAccount(playerid, level, appointedid)
	Описание:
	    Назначает игрока администратором

	Параметры:
	    <int:playerid> - ID игрока которого необходимо назначить администратором
	    <int:level> - Уровень админ прав
	    <int:appointedid> - ID игрока, который назначил администратором

	Возвращаемые значения:
	    -1 - подключение с базой данных не установлено
	    0 - произошла ошибка при выполнение запроса
	    1 - запрос успешно выполнен

	Автовызываемая функция:
	    SetPlayerAdminLevel(playerid, level)

### LoadPlayerAdminAccount(playerid)
	Описание:
	    Загружает админ-аккаунт игрока

	Параметры:
	    <int:playerid> - ID игрока, админ аккаунт которого необходимо загрузить

	Возвращаемые значения:
	    -1 - подключение с базой данных не установлено
	    1 - админ аккаунт загружен
	    0 - во всех остальных случаях

	Автовызываемая функция:
	    SetPlayerAdminLevel(playerid, level)