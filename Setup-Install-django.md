Kui python3 pole veel installitud, siis installeerimise juhend siin **[@ Django Girls.org](https://tutorial.djangogirls.org/en/installation/)**

1. Installeerime arvutisse django tarkvara moodulid

`pip install django`

2. Teeme valmis rakenduse, mille nimeks on 'kogumik'

`django-admin startproject kogumik`

3. Genereerime sqlite andmebaasi failid projekti

`cd kogumik
python manage.py migrate`