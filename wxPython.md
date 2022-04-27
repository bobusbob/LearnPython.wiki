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



