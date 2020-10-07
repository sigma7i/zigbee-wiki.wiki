### Собираем прошивку zigbee из исходников.
В этой статье я постараюсь описать процесс сборки прошивки под zigbee c использованием среды IAR Embedded Workbench® for 8051.
## Предисловие:
Сразу надо ответить на вопрос: а почему бы сразу не дать прошивку? На это есть множество причин: 
1.	Это противоречит философии опенсорс: если Вы захотите что-то подправить то у вас это не получится.
2.	Если вы найдете ошибку/доработку/оптимизацию но автор уже давно закинул проект, то не имея исходного кода проект просто напросто “умрет”.
3.	Если Вам понадобится поменять, что то очень простое, под себя, даже не умея программировать всегда можно разобраться, какие цифры за что отвечают.
4.	Когда есть открытый код, и информация как все собрать вместе, написанная доступным языком, есть всегда возможность поэкспериментировать с настройками, разобраться что и как работает.

И много других плюсов.

Для демонстрации установки установил чистую систему, чтобы показать как это делается с чистого листа.

## Установка среды разработки
В качестве среды разработки будет использоваться IAR Embedded Workbench, где цифра 8051 это архитектура чипа, а не версия системы, как можно подумать. Для начала необходимо ее [скачать по ссылке](https://www.iar.com/iar-embedded-workbench#!?architecture=8051)

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/1.png?raw=true)

Запускаем, необходимо выбрать пункт "Install IAR Embedded Workbench® for 8051"

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/2.png?raw=true)

При установке iar надо выбрать режим custom:

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/custom.png?raw=true)

и убрать галочку с установки Dongle drivers

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/dongle%20drivers.png?raw=true)

При попытки запуска проекта может быть такая ошибка:

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/7python.png?raw=true)

Поэтому перед запуском проекта необходимо убедиться что python установлен.
Проверить это можно в командной строке:

`python –-version`

Если все хорошо, то покажет текущую установленную версию python, как на примере: 
![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/10python.png?raw=true)

Если же нет, то [идем устанавливать python](https://www.python.org/)
![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/8python%20install.png)
Устанавливаем его. Обязательно необходимо проставить галочку "add python **** to path"

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/9install.png?raw=true)

##Устанавливаем git и простой клиент для него.

заходим и [скачиваем git](https://git-scm.com/)
Устанавливаем, все галочки можно оставить по умолчанию.

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/downloadGit.png?raw=true)

заходим на сайт https://tortoisegit.org/
Скачиваем программу в зависимости от разрядности системы(ну или просто выбирайте 32  bit,  никакой существенной роли не играет)
По необходимости можно скачать русификацию. В этой инструкции делать это не буду.

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/getTortoise.png?raw=true)

Устанавливаем tortoisegit, после установки ставим галочку "Run first start wizard"(обычно она по умолчанию стоит)
По умолчанию пропишется путь к git.exe, либо нужно самому указать путь.

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/TortoiseSetup.png?raw=true)

Сразу можно сгенерировать ssh ключи "Generate PuTTy key pair":

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/generate.png?raw=true)

Нажимаем generate, активно двигаем мышкой/нажимаем на клавиши(человек выступает в роли ГСЧ)
После генерации сохраняем приватный ключ  "Save private key", 
публичный ключ(на рисунке он начинается "ssh-rsa AA..."), копируем в буфер обмена (можно так же сохранить его сохранить по необходимости "Save public key")
 
![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/putty.png?raw=true)

[Заходим в свой аккаунт git в раздел SSH keys](https://github.com/settings/keys)

Нажимаем "Add new" вставляем скопированный ранее публичный ключ.
![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/gitPuttyKey.png?raw=true)

Устанавливаем прошивку [Z-Stack 3.0.2](https://www.ti.com/tool/Z-STACK) — это SDK для разработки прошивок.

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/zstack.png?raw=true)

Отвечаем на каверзные вопросы, скачиваем.

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/zstack2.png?raw=true)

Устанавливаем, можно немного уменьшить путь до zstack: C:\Z-Stack 3.0.2\. Здесь вопросов быть не должно.

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/zstackPath.png?raw=true)

##Скачиваем исходный код из репозитория
 Примером будет служить [Датчик CO2 Zigbee](https://github.com/diyruz/AirSense)

и выбираем Code, SSH и нажимаем на значок копировать в буфер обмена:

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/5.png)

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/gitHubCopy.png?raw=true)

Заходим на компьютере в zstack: C:\Z-Stack 3.0.2\Projects\zstack\HomeAutomation (если вы не меняли путь то вначеле будет папка "Texas Instruments")

правая кнопка мыши, "Git clone..."

Адрес URL проставиться из буфера обмена, директория текущая, 
обязательно галочка recursive эта поможет стянуть зависимости BME280_driver и zstack-lib

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/gitClone.png?raw=true)

Экран успеха:

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/susesfuly.png?raw=true)

Теперь можно запускать IAR Embedded Workbench.
Открываем проект пунктом меню Open workspace
![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/openWorkspace.png?raw=true)

Находим нашу папку со скаченным проектом, далее в папке CC2530DB находим файл проекта

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/projectFile.png?raw=true)

Выбираем конфигурацию RouterEB и выполняем Rebuild All.

![](https://github.com/sigma7i/zigbee-wiki/blob/master/images/buildAll.png?raw=true)




**ииии у меня опять ошибки компиляции :)**

Вот сообщения:

 
0  file(s) deleted. 
Updating build tree... 
chipcon_cstartup.s51 
Error[4]: Unexpected end of file encountered 
Error while running Assembler 
ds18b20.c  
[Su007]: Unable to open the command file "C:\diyruz_rt-master\DIYRuZRT\CC2530DB\..\..\..\Tools\CC2530DB\f8wRouter.cfg" C:\Users\maxim\AppData\Local\Temp\EW98F4.tmp 1 
Error while running C/C++ Compiler 
OSAL_DIYRuZRT.c  
[Su007]: Unable to open the command file "C:\diyruz_rt-master\DIYRuZRT\CC2530DB\..\..\..\Tools\CC2530DB\f8wRouter.cfg" C:\Users\maxim\AppData\Local\Temp\EW98F5.tmp 1 
Error while running C/C++ Compiler 
zcl_DIYRuZRT.c  
[Su007]: Unable to open the command file "C:\diyruz_rt-master\DIYRuZRT\CC2530DB\..\..\..\Tools\CC2530DB\f8wRouter.cfg" C:\Users\maxim\AppData\Local\Temp\EW9905.tmp 1 
Error while running C/C++ Compiler 
OnBoard.c  
[Su007]: Unable to open the command file "C:\diyruz_rt-master\DIYRuZRT\CC2530DB\..\..\..\Tools\CC2530DB\f8wRouter.cfg" C:\Users\maxim\AppData\Local\Temp\EW98F3.tmp 1 
Error while running C/C++ Compiler 
zcl_ha.c  
[Su007]: Unable to open the command file "C:\diyruz_rt-master\DIYRuZRT\CC2530DB\..\..\..\Tools\CC2530DB\f8wRouter.cfg" C:\Users\maxim\AppData\Local\Temp\EW9917.tmp 1 
Error while running C/C++ Compiler 
zcl_DIYRuZRT_data.c  
[Su007]: Unable to open the command file "C:\diyruz_rt-master\DIYRuZRT\CC2530DB\..\..\..\Tools\CC2530DB\f8wRouter.cfg" C:\Users\maxim\AppData\Local\Temp\EW9916.tmp 1 
Error while running C/C++ Compiler 
ZMain.c  
[Su007]: Unable to open the command file "C:\diyruz_rt-master\DIYRuZRT\CC2530DB\..\..\..\Tools\CC2530DB\f8wRouter.cfg" C:\Users\maxim\AppData\Local\Temp\EW9918.tmp 1 
Error while running C/C++ Compiler 
 
Total number of errors: 8 
Total number of warnings: 0 








