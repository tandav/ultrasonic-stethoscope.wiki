# Some help notes
## General Tips
- `Form1()` - called when Form1 Created
- `Form1_Load()` - called when Loaded (don't use this?)

Use `array.Average()` method.

## Rudshel ADC Stuff
---
Младший значащий разряд (МЗР)
Least significant bit (LSB)
Минимальное входное напряжение разрешаемое АЦП. Для АЦП с числом N значащих разрядов в выходном регистре значение МЗР равно отношению максимального размаха входного напряжения АЦП к 2N. Измеряется в [В]

---

12 разрядов: `2^12 = 4096` значений по вертикали.

---
When work with Rudshell API, make sure to put dll in bin/Debug folder. Как бы колхоз, но пока пока нет времени разбираться, как нормально ссылку на dll сделать. (ну я пытался часа 2, но ain succes)

---
Когда юзаешь `short` - данные придут в мзр, когда `double` - в вольтах. ([отсюда](http://www.rudshel.ru/soft/SDK2/Doc/CPP_USER_RU/html/struct_i_rsh_device.html#a5fe82265d052163e34a1ffab4fec1c6d))
```cs
//Буфер с данными в мзр.
short[] userBuffer = new short[p.bufferSize * activeChanNumber]; 
//Буфер с данными в вольтах.
double[] userBufferD = new double[p.bufferSize * activeChanNumber]; 

//Получаем буфер с данными.
st = device.GetData(userBuffer);	
if (st != RSH_API.SUCCESS) return SayGoodBye(st);
//Получаем буфер с данными. В этом буфере будут те же самые данные, но преобразованные в вольты.
st = device.GetData(userBufferD);	
if (st != RSH_API.SUCCESS) return SayGoodBye(st);
```

---

MIND = BLOWN, Enlightenment

This ADC is not capable of persistent data acquisition mode. Теперь понятно, почему все так стремно работало. По сути нужно каждый раз делать start / stop. So there will be artifacts in signal waveform.

![is-capable-of-persistent-mode](https://cloud.githubusercontent.com/assets/5549677/23857660/08bfad8a-080f-11e7-85a7-018390d1c680.PNG)

---

Когда делаешь такие запросы инфы - смотри чтобы переменная куда пишешь была нужного типа (`string, int, uint` - смотри в документации)

```cs
string libname;
st = device.Get(RSH_GET.LIBRARY_FILENAME, out libname);
Console.WriteLine("Library Name: {0:d}", libname);
```

Плюс там такие варики иногда бывают `uint caps = (uint)RSH_CAPS.SOFT_GATHERING_IS_AVAILABLE;`
---
### Links
- [Rsh API: Документация по программированию устройств ЗАО "Руднев-Шиляев"](http://www.rudshel.ru/soft/SDK2/Doc/CPP_USER_RU/html/index.html)
- [ADC ЛА-н10-12USB(-У)](http://www.rudshel.ru/show.php?dev=14)
- [Rudshel ADC Docs [PDF]](https://www.dropbox.com/s/a6uxxe81noef8vm/LA-n10-12USB%28y%29.pdf?dl=0)