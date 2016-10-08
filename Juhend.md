## Django paigaldus
> Kui python3 pole veel installitud, siis installeerimise juhend siin **[@ Django Girls.org](https://tutorial.djangogirls.org/en/installation/)**

Installeerime arvutisse django tarkvara moodulid

```
pip install django
```

Teeme valmis rakenduse, mille nimeks on 'kogumik'

```
django-admin startproject kogumik
```

Genereerime sqlite andmebaasi failid projekti

```
cd kogumik
python manage.py migrate
```

Serveri käivitus
```
python manage.py runserver
```

> Nüüd peaks server töötama lokaalselt pordil 8000: [ http://127.0.0.1:8000/]( http://127.0.0.1:8000/) või [http://localhost:8000/](http://localhost:8000/)

Kui kõik läks edukalt, siis konsooli aknas peaks kuvama midagi sarnast:
```
Performing system checks...

System check identified no issues (0 silenced).
October 08, 2016 - 17:41:40
Django version 1.10.2, using settings 'kogumik.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
[08/Oct/2016 17:42:11] "GET / HTTP/1.1" 200 1767
Not Found: /favicon.ico
[08/Oct/2016 17:42:12] "GET /favicon.ico HTTP/1.1" 404 1937
```
![django startup page after succesful installation](http://s019.radikal.ru/i613/1610/38/2e300081bc31.png)

## Alamprogrammi paigaldus
```
ctrl + c
django-admin startapp books
```

Iga arenduse käigus on lahutamatu osaks vigade leidmise tarkvara, seega paigaldame ka selle
```
pip install django-debug-toolbar
```
