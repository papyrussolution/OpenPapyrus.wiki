### 1. Клонировать репозиторий в локальный каталог
git clone https://github.com/papyrussolution/OpenPapyrus.git

### 2. Скачать дистрибутив системы
Из раздела https://github.com/papyrussolution/OpenPapyrus/releases скачать последний дистрибутив OpenPapyrus server (OPpyServer_xx.x.xx.xxxxx.exe) и client (OPpyClient_XX.X.XX.XXXXX.exe)

### 3. Установить дистрибутив
OpenPapyrus установить в папку OpenPapyrus/ppy (сначала server, затем client)

### 4. Открыть solution для Visual Studio
В папке "OpenPapyrus\Src\BuildVC2015" открыть файл решения papyrus.sln, используя VS2015.
Если вы используете Visual Studio 2017, то соответствующий проект находится в папке "OpenPapyrus\Src\BuildVC2017".

Для более ранних версий Visual Studio можно использовать решение в папке OpenPapyrus\Src\BuildVC70.

### 5. Настройка solution
Выбрать активным проектом papyrus (клик правой кнопкой мыши по проекту papyrus -> Set as StartUP Project).
Указать solution configuration: debug, solution platform: x86.

### 6. Запуск сборки
Запустить сборку решения (Ctlr+Shift+B).

### 7. Запуск собранного приложения
Start Debugging (F5). 

