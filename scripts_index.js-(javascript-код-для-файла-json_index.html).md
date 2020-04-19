### Открытие страниц/загрузка файлов
Код для открытия окна для загрузки уже существующего файла с рабочей станции пользователя и последующей его обработки на данной странице:

        function showFileInput() {
            var fileInput = document.getElementById("file-input");
            fileInput.click();
        }

Переход на [страницу загрузки](https://yadi.sk/d/VVA62Siwy2ziCg) тестового файла [test.json](https://github.com/EniLyks/SWOT_from_JSON/wiki/Описание-структуры-на-примере-файла-test.json):	

	function loadTestFile(){
	    var loadFile = document.getElementById("getTestFile");
		loadFile.click();
	}

Переход на [страницу создания](https://enilyks.github.io/SWOT_from_JSON/json_creator.html) собственного json-файла с нужной структурой:
		
	function goTo_json_creator() {
		var loadFile = document.getElementById("goTo_json_creator");
		loadFile.click();
	}