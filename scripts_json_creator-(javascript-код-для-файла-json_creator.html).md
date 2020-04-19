## Открытие страниц
### function mainMenu()
Переход обратно на [главную страницу](https://enilyks.github.io/SWOT_from_JSON/).

    function mainMenu(){
		href_goMainMenu.click();
	}

## Алгоритмы
### function getJson()
Проверка заполнения полей на ошибки. Создание json-файла по введённым данным. Загрузка файла на рабочую станцию пользователя.

        function getJson(){
			if(document.getElementById('input_factorName').value == ''){
				alert('Введите имя фактора!');
				return;
			}
			var name = document.getElementById('input_factorName').value;
			var SO = document.getElementById('area_S-O').value == "" ? null : '"' + 
                                 document.getElementById('area_S-O').value + '"';
			var WO = document.getElementById('area_W-O').value == "" ? null : '"' + 
                                 document.getElementById('area_W-O').value + '"';
			var ST = document.getElementById('area_S-T').value == "" ? null : '"' + 
                                 document.getElementById('area_S-T').value + '"';
			var WT = document.getElementById('area_W-T').value == "" ? null : '"' + 
                                 document.getElementById('area_W-T').value + '"';
			var data = '[{' +
				'"id": 1,' +
				'"name": "' + name + '",' +
				'"S-O": ' + SO + ',' +
				'"W-O": ' + WO + ',' +
				'"S-T": ' + ST + ',' +
				'"W-T": ' + WT + '' +		  
			'}]';
			data = JSON.parse(data);
			downloadJson(JSON.stringify(data,"",4),'data.json','text/plain');
		}

### function downloadJson(content, fileName, contentType)
Создание ссылки для загрузки и её программное нажатие. 
* _content - файл, который нужно сохранить._
* _fileName - имя файла по умолчанию._
* _contentType - тип файла._

        function downloadJson(content, fileName, contentType) {
	        var a = document.createElement("a");
	        var file = new Blob([content], {type: contentType});
	        a.href = URL.createObjectURL(file);
	        a.download = fileName;
	        a.click();
	    }

***

[Ссылка на код](https://github.com/EniLyks/SWOT_from_JSON/blob/master/scripts_json_creator.js)