URL				HTTP-метод	Описание														Контроллер			Метод контроллера
							Сайты				
/site/{id}			GET	    Извлечение сайта по указанному идентификатору					
/site/	    		GET	    Извлечение всех сайтов											SiteController 		getAll(...)
/site/	    		POST	Создание нового сайта, указанного в json						SiteController		add(...)
/site/	    		PUT	    Обновление существующего сайта, указанного в json				SiteController		update(...)
/site/	    		DELETE	Удаление существующего сайта, указанного в json					SiteController		removel(...)
							Личности				
/person/{id}		GET		Извлечение личности по указанному идентификатору				PersonController	get(...)
/person/			GET		Извлечение всех личностей										PersonController	getAll(...)
/person/			POST	Создание новой личности, указанной в json						PersonController	add(...)
/person/			PUT		Обновление существующей личности, указанной в json				PersonController	update(...)
/person/			DELETE	Удаление существующей личности, указанной в json				PersonController	removel(...)
							Ключевые слова				
/keyword/{personId}	GET		Извлечение всех ключевых слов по идентификатору личности		KeywordController	getKeywords(...)
/keyword/			POST	Создание нового ключевого слова, указанного в json				KeywordController	add(...)
/keyword/			PUT		Обновление существующего ключевого слова, указанного в json		KeywordController	update(...)
/keyword/			DELETE	Удаление существующего ключевого слова, указанного в json		KeywordController	remove(...)

Сайты

Извлечение сайта по указанному идентификатору:

    /site/{id}
	
    Метод контроллера
	
	SiteController		get(...)
	
	Входные параметры
	
	id сайта
	
	Выходные параметры
	
	{id, name}