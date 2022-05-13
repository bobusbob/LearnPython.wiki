# wxPithon
## documentation
Документация по wxPython: https://docs.wxpython.org/
## check 
Проверка правильной установки пакетов.\
Создаем пустое окно с главным циклом.
```
import wx

app = wx.App()  _# происходит инициализация всего приложения, вызываем экземпляр класса APP()

frame = wx.Frame(None, title='Hello World!', size=(300, 200))
        _# до запуска главного цикла, создаем объект – окно с параметрами: None – главное окно, без родителей, title= заголовок
frame.Centre()  _# метод размещает окно по центру экрана
frame.Show()   _# метод, который показывает описанное окно
app.MainLoop()  _# запускаем главный цикл программы

app.MainLoop()  _# главный цикл программы, объяснение в схеме
```
## app.MainLoop()
app.MainLoop() - главный цикл программы, объяснение в схеме\
\
![изображение](https://user-images.githubusercontent.com/77441119/165240899-5f89248f-2895-4b3b-baf2-0da25b10eba9.png)

## main_class
Главные классы.\
В программе как минимум должны быть реализованы два класса:
* App - класс общего функционала приложения
* Frame - класс отдельного окна (может быть несколько)
### wxFrame()
Класс wxFrame() имеет следующие параметры:
* parent – родительское окно, если None, то это первое главное окно
* id=-1 этого фрейма
* title-‘’ - заголовок
* pos=wx.DefaultPosition – позиция окна
* size=wx.DefaultSize – размер окна
* style=wx.DEFAULT_FRAME_STYLE – стиль окна
#### style=
```
    style=wx.DEFAULT_FRAME_STYLE|wx.MINIMIZE_BOX|wx.MAXIMIZE_BOX|wx.RESIZE_BORDER|wx.SYSTEM_MENU|wx.CAPTION|wx.CLOSE_BOX)
```
Стили окна состоят из следующих констант:
* wx.MINIMIZE_BOX – активирует кнопку для свертывания окна
* wx.MAXIMIZE_BOX – кнопка для распахивания окна
* wx.RESIZE_BORDER – делаем окно с измеряемым размером
* wx.SYSTEM_MENU – разрешаем системное меню
* wx.CAPTION – разрешаем заголовок у окна
* wx.CLOSE_BOX - кнопка закрытия окна
* wx.CLIP_CHILDREN
#### Methods wxFrame()
* Close() – закрывает окно
* Centre() – располагает окно по центру экрана
* Maximize() - распахивает окно на весь экран
* SetPosition(pt: wx.Point ) – помещает окно со смещением x, y пикселей от верхнего левого угла экрана
* SetSize(x,y, width, height) – устанавливает положение и размер окна
# Main structure interface
## Общая структура интерфейсов
![изображение](https://user-images.githubusercontent.com/77441119/165472330-a34dfd8c-9ec7-45ee-b00b-c230defb0fcf.png)
* Меню определяется классами:
> MenuBar – создает только панель меню\
> Menu – создает выпадающую вкладку в меню\
> MenuItem – располагает элементы на вкладке Menu 
* Панель инструментов:
> ToolBar – панель инструментов
> Create ToolBar() – специальный метод, который создает панель ToolBar
* Панель инструментов:
Сначала используют Sizers (для позиционирования на фрейме), а потом в них располагают виджеты, внутри Sizers может располагаться другие Sizers\
Для правильного расположения виджетов на форме используется:\
> Layout – схема расположения\
![изображение](https://user-images.githubusercontent.com/77441119/165473376-e96cd4a0-b82f-4fca-9afa-f8c683bf6e07.png)
* Строка статуса – определяется StatusBar

***
Для удобства использует создаваемы класс на основе wx.Frame\
На его основе можно сделать шаблон окна:
```
import wx
# Создаем класс на основе wx.Frame с конструктором
class MyFrame(wx.Frame):
    def __init__(self, parent, title):
        super().__init__(parent, title=title)

app = wx.App()

frame = MyFrame(None, 'Hello World!')
frame.Centre()
frame.Show()

app.MainLoop()
```
## windows class
## оконные классы
![изображение](https://user-images.githubusercontent.com/77441119/165474683-03e522ed-5e02-4cc3-8f31-dedeb998fb04.png)\
Вместо Panel, можно использовать:\
![изображение](https://user-images.githubusercontent.com/77441119/165474754-593df7b0-5aa1-4fbb-8fe8-17a3e93f0d00.png)
#### Dynamic widgets (basic):
#### Виджеты динамические (основные):
![изображение](https://user-images.githubusercontent.com/77441119/165475255-1d64b805-0b5f-493f-9b49-8387100f17e0.png)
#### Static widgets
![изображение](https://user-images.githubusercontent.com/77441119/165475353-f8a6583b-8035-43c0-84b2-aad19aeb869d.png)
## Create Menu
## Создание меню
* MenuBar – для создания панели меню
* Menu – для создания вкладки меню
* MunuItem – для создания отдельного пункта
![изображение](https://user-images.githubusercontent.com/77441119/165491342-652a3b07-67f9-4e43-adfc-8bd3143ed309.png)
---
- Создание меню:
    - Сначала надо создать панель для меню - MenuBar()
```
menubar = wx.MenuBar()  # содаем панель меню для форму
self.SetMenuBar(menubar)  # добавляем созданную панель на главную форму
```
- Далее создаем вкладки меню

```
fileMenu = wx.Menu()  # создаем вкладку меню на menubar  панели
item = wx.MenuItem(fileMenu, wx.ID_EXIT, 'Выход', 'Выход из приложения') # создаем пункт меню item (название 'Выход') на вкладке fileMenu
```
- Атрибуты:

    - fileMenu – название вкладки, где будет размещаться пункт меню
    - wx.ID_EXIT – ID этого пункта, можно присваивать свой ID, предварительно объявив его как константу с присвоенным занчением
    - 'Выход' – название пункта
    - 'Выход из приложения' – описание пункта
```
fileMenu.Append(item)  # добавляем пункт меню на вкладку
```
- Аналогично добавляем вкладку с пунктом меню на панель:
```
menubar.Append(fileMenu, &File)
```
- &File – название вкладки, символ & в названии вкладки позволяет быстроКлавишей вызывать этот пункт меню (Alt и по первом символу названия F)
### Укороченная версия добавления пункта меню на вкладку:
```
fileMenu.Append(wx.MenuItem(fileMenu, wx.ID_FILE, 'Приложение 1', 'Запуск прил. 1'))
```
- Создаем обработчик события на пункт меню:
```
    def onQuit(self, event):
        self.Close()
```
В методе главный атрибут – event.\ 
В теле нашей фукции вызываем встроенный метод Close()\ 
- Связываем обработчик и пункт меню:
```
Bind(event, handker, sourse=None)
```
- Параметры метода:
    - event – тип события, связанный с определенным интерфейсным объектом
    - handker -  ссылка на функцию - обработчик
    - sourse=None – источник, генерирующий событие
```
self.Bind(wx.EVT_MENU, self.onQuit, item)  
```
Метод Bind()создает событие для объекта,
```
wx.EVT_MENU – событие, связанное с меню
self.onQuit - ссылка на функцию (без скобок), которая создает событие, item - сам пункт меню
```
### Назначение горячих клавиш на пункт меню:
```
item = wx.MenuItem(fileMenu, wx.ID_EXIT, 'Выход\tCtrl+Q', 'Выход из приложения')

\tCtrl+Q' – указывая через слеш в названии пункта, прописываем горячие клавиши для выполнения этого пункта.
```
### Добавление иконки в пункт меню:
```
item.SetBitmap(wx.Bitmap('exit.png')) # добавляем картинку (иконку) в пункт меню, картинка 'exit.png' должна лежать в корне этой папки, рекомендуют 16 пикселей
```
- Добавление своих ID на пункты меню:
```
item = wx.MenuItem(fileMenu, APP_EXIT, 'Выход', 'Выход из приложения')
```
Вместо wx.ID_EXIT можно добавить свой APP_EXIT, но нужно предварительно создать константу: APP_EXIT = 1\
Введенный ID можно использовать в методе вызова обработчика событий:\
```
self.Bind(wx.EVT_MENU, self.onQuit, ID= APP_EXIT)
```
- Добавление разделителя (Separator) на вкладку:
```
fileMenu.AppendSeparator() – горизонтальная линия, которая будет отделять пункты меню
```
- Добавление Подменю:
```
fileMenu.AppendSubMenu(expMenu1, '&Экспорт')  # добавляет Подменю
```
### Типы подменю
![изображение](https://user-images.githubusercontent.com/77441119/168261005-526d6745-2845-43fd-a592-2f8737063ff1.png)

## Create menu - CODE:
```
import wx
# Создаем класс на основе wx.Frame с конструктором
APP_EXIT = 1  # константа id пункта меню
VIEW_STATUS = 2
VIEW_RGB = 3
VIEW_sRGB = 4

class MyFrame(wx.Frame):
    def __init__(self, parent, title):
        super().__init__(parent, title=title)

        menubar = wx.MenuBar()  # содаем панель меню для форму
        fileMenu = wx.Menu()  # создаем меню для панели
        item = wx.MenuItem(fileMenu, APP_EXIT, 'Выход\tCtrl+q', 'Выход из приложения')  # создаем
        # пункт меню, \tCtrl+q - означает добавление команды на горячие клавиши
        # item.SetBitmap(wx.Bitmap('exit.png'))  # добавляем картинку (иконку) в пункт меню
        # Раздел добавления пунктов меню, добавляем через предопределенные события

        # Добапвляем вторую вкладку в существующее меню
        expMenu1 = wx.Menu()
        expMenu1.Append(wx.ID_ANY, 'Экспорт изображения')
        expMenu1.Append(wx.ID_ANY, 'Экспорт видео')
        expMenu1.Append(wx.ID_ANY, 'Экспорт данных')
        # ------------------------------------------
        # Добапвляем третью вкладку в существующее меню
        expMenu2 = wx.Menu()
        self.VStatus = expMenu2.Append(VIEW_STATUS, 'Статус', kind=wx.ITEM_CHECK)  # добавляем
        # пункт меню с видом wx.ITEM_CHECK? для удобства работы создаем переменную с добавленным
        # пунктом
        self.RGB = expMenu2.Append(VIEW_RGB, 'RGB', kind=wx.ITEM_RADIO)  # добавляем пункт типа
        # RADIO
        self.sRGB = expMenu2.Append(VIEW_sRGB, 'sRGB', kind=wx.ITEM_RADIO)  # добавляем пункт типа
        # RADIO
        # ------------------------------------------

        fileMenu.Append(wx.ID_NEW, '&Новый\tCtrl+N')
        fileMenu.Append(wx.ID_OPEN, '&Открыть\tCtrl+O')
        fileMenu.Append(wx.ID_SAVE, '&Сохранить\tCtrl+S')
        fileMenu.AppendSeparator()  # добавляет разделитель
        fileMenu.AppendSubMenu(expMenu1, '&Экспорт')  # добавляет Подменю
        fileMenu.Append(wx.MenuItem(fileMenu, wx.ID_FILE, 'Приложение 1', 'Запуск приложения 1'))
        # второй способ создание и добавление пункта
        fileMenu.AppendSeparator()
        fileMenu.Append(item)  # добавляем пункт меню на вкладку
        # Добапвляем вторую вкладку в меню
        expMenu = wx.Menu()
        expMenu.Append(wx.ID_ANY, 'Экспорт изображения')
        expMenu.Append(wx.ID_ANY, 'Экспорт видео')
        expMenu.Append(wx.ID_ANY, 'Экспорт данных')
        # ------------------------------------------


        menubar.Append(fileMenu, '&File')  # добавляем вкладку на панель, '&File' - можно
        # использовать сокращение ALT-F для быстрого доступа к команде на форме
        menubar.Append(expMenu1, '&Exp')  # обавлена вторая вкладка
        menubar.Append(expMenu2, '&Exp2')  # обавлена вторая вкладка
        self.SetMenuBar(menubar)  # добаляем панель на форму
        self.Bind(wx.EVT_MENU, self.onQuit,id=APP_EXIT)  # Метод Bind()создает событие для объекта,
        # wx.EVT_MENU - событие связанное с меню, self.onQuit - ссылка на функцию (без скобок),
        # которая создает событие, item - сам пункт меню
        self.Bind(wx.EVT_MENU, self.onStatus, id=VIEW_STATUS)
        self.Bind(wx.EVT_MENU, self.onImageType, id=VIEW_RGB)
        self.Bind(wx.EVT_MENU, self.onImageType, id=VIEW_sRGB)

    def onQuit(self, event):
        self.Close()

    def onStatus(self, event):
        if self.VStatus.IsChecked():
            print('Показать статусную строку')
        else:
            print('Скрыть статусную строку')

    def onImageType(self, event):
        if self.RGB.IsChecked():
            print('Режим RGB')
        else:
            print('Режим sRGB')


app = wx.App()

frame = MyFrame(None, 'Hello World!')
frame.Centre()
frame.Show()

app.MainLoop()
```
---
# Context menu
## Создание контекстного меню

![изображение](https://user-images.githubusercontent.com/77441119/168284133-86cc5a57-4c70-4e22-b7fd-98482597c03e.png)
```
# Создание контекстного меню
# ---------------------------------------------------------------
# Создаем событие для содания контекстного меню по правой клавише
        self.Bind(wx.EVT_RIGHT_DOWN, self.OnRightDown)
# Создаем контекстное меню
        self.ctx = wx.Menu()
        it_min = self.ctx.Append(wx.ID_ANY, 'Минимизировать')
        it_max = self.ctx.Append(wx.ID_ANY, 'Распахнуть')
# свяжем пункты меню с обработчиками
        self.Bind(wx.EVT_MENU, self.onMinimize, it_min)
        self.Bind(wx.EVT_MENU, self.onMaximize, it_max)
# Обработчики событий пунктов меню
    def onMinimize(self, event):
        self.Iconize()  # метод сворачивает окно

    def onMaximize(self, event):
        self.Maximize()  # метод разворачивает окно
# ---------------------------------------------------------

# метод для события создания контекстного меню
# Для создания контекстного меню вызываем метод PopupMenu(), event.GetPosition() - указываем в
# какой позиции будем отображать контекстное меню, которое равно MouseEvent -текущим координатам
# щелчка мыши
# Информация о методе подробно https://docs.wxpython.org/wx.Event.html?highlight=event#wx.Event
    def OnRightDown(self, event):
        self.PopupMenu(self.ctx, event.GetPosition())
# ------------------------------------------------------------------
```
![изображение](https://user-images.githubusercontent.com/77441119/168284209-4b956ac5-4721-4c97-b4ed-865299f718bf.png)
 

