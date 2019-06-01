1. git clone https://github.com/papyrussolution/OpenPapyrus.git
2. Из раздела https://github.com/papyrussolution/OpenPapyrus/releases скачать последний дистрибутив OpenPapyrus server (OPpyServer_xx.x.xx.xxxxx.exe) и client (OPpyClient_XX.X.XX.XXXXX.exe)
3. OpenPapyrus установить в папку OpenPapyrus/ppy (сначала server, затем client)
4. В папке "OpenPapyrus\Src\BuildVC2015" открыть файл решения papyrus.sln, используя VS2015.
Для более ранних версий VisualStudio можно использовать решение в папке OpenPapyrus\Src\BuildVC70.
5. Выбрать активным проектом papyrus (клик правой кнопкой мыши по проекту papyrus -> Set as StartUP Project).
  Указать solution configuration: debug, solution platform: x86.
6. Запустить сборку решения (Ctlr+Shift+B).
7. Start Debugging (F5). 

