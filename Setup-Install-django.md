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