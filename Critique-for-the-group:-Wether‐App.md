
# Grading Criteria Programmieren T3INF1004

## FACHKOMPETENZ (40 Punkte)

### Die Studierenden kennen die Grundelemente der prozeduralen Programmierung. (10)
die `get_current_weather` Funktion in `views.py`. Diese Funktion demonstriert die Fähigkeit, API-Anfragen zu senden, Daten zu empfangen und zu verarbeiten, was ein zentrales Konzept der prozeduralen Programmierung darstellt.

**Beispiel:**
```python
def get_current_weather(lat, lon, Key):
    response  = requests.get(f"https://api.openweathermap.org/data/2.5/weather?lat={lat}&lon={lon}&appid={Key}&units=metric").json()
    current_weather = {
        "weather": response.get("weather"),
        "main": response.get("main")
    }
    return current_weather
```

### Sie können die Syntax und Semantik von Python nutzen. (10)
die Verwendung von Dictionary Comprehensions in `get_location_info` Funktion, die eine elegante und effiziente Methode zur Datenmanipulation in Python demonstriert.

**Beispiel:**
```python
def get_location_info(location):
    geolocator = Nominatim(user_agent="myapp")
    location_data = geolocator.geocode(location)
    if location_data:
        return {
            'latitude': location_data.latitude,
            'longitude': location_data.longitude,
            'city': location_data.address
        }
```

### Sie können ein größeres Programm selbständig entwerfen, programmieren und auf Funktionsfähigkeit testen (Das Projekt im Team) (10)
 Projektmanagement und die kollaborative Entwicklung wurden durch die Verwendung von Git und GitHub ermöglicht. Jedes Teammitglied hat durch Commits beigetragen, wie im Repository-Verlauf ersichtlich ist.

**Beispiel aus Commit-Verlauf:**
![alt text](image.png) <- image aus dem repo

### Sie kennen verschiedene Datenstrukturen und können diese exemplarisch anwenden. (10)
Ein weiterer Abschnitt ist die Verwendung von Listen und Dictionaries zur Speicherung und Verarbeitung von Wettervorhersagedaten in der `get_weather_forecast` Funktion. Dies zeigt das Verständnis und Anwendung komplexer Datenstrukturen.

**Beispiel:**
```python
def get_weather_forecast(lat, lon, Key):
    response = requests.get(f"https://api.openweathermap.org/data/2.5/forecast?lat={lat}&lon={lon}&appid={Key}&units=metric").json()
    forecast_data = [
        {
            "date_time": item["dt_txt"],
            "temperature": item["main"]["temp"],
            "weather": item["weather"][0]["main"],
            "precipitation": item["rain"]["3h"] if "rain" in item else 0
        }
        for item in response["list"]
    ]
    return forecast_data
```

## METHODENKOMPETENZ (10 Punkte)

### Die Studierenden können eine Entwicklungsumgebung verwenden um Programme zu erstellen (10)

- Git
- VS Code
- pycharm

## PERSONALE UND SOZIALE KOMPETENZ (20 Punkte)

### Die Studierenden können ihre Software erläutern und begründen. (5)
Es wurde Wert drauf gelegt dem code zu dokumentieren wie man z.b. in den Zeilen 12 und 15 sieht :

```
#Diese Funktion wird vom Routing der Website aufgerufen, wenn eine Anfrage eingeht. Das Formular wird geladen und das HTML-Template wird mit den Wetterdaten gerendert.

...

#Formular aus forms.py in Variable abspeichern

```
Desweiteren wurden die namen der funktion sinnvoll erstell

```python
def get_location():
    response = requests.get('https://api64.ipify.org?format=json').json()   
    ip = response["ip"]
    loc = geocoder.ip(ip)
    location_data = loc.latlng
    location_data.append(loc.city)
    return location_data

```
# Sie können existierenden Code analysieren und beurteilen. (5)
[hier](https://github.com/brudermaggi/weathersite/wiki/Critique-for-group:-Discord%E2%80%90Reminder%E2%80%90Bot) link zu der kritik

# Sie können sich selbstständig in Entwicklungsumgebungen und Technologien einarbeiten und diese zur Programmierung und Fehlerbehebung einsetzen. (10)

- Django
- API
- html
- dotenv

## ÜBERGREIFENDE HANDLUNGSKOMPETENZ (30 Punkte)

# Die Studierenden können eigenständig Problemstellungen der Praxis analysieren und zu deren Lösung Programme entwerfen (30)

Die Gruppe fande es schwer ein Thema zu finden welches den Anspruch (nicht zu leicht und auch nicht zu schwer ist ) zu finden

Sie habern mittels eines Kanban Boards ihre struktur und ihre verschiedene Arbeitschritte gegliedert



## Kenntnisse in prozeduraler Programmierung:

# - Algorithmenbeschreibung
```python
from functools import lru_cache

@lru_cache
def fibonacci(n):
    if n < 2:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

print(fibonacci(10))  # Ruft die fibonacci-Funktion für n=10 auf
print(fibonacci(10))  # Verwendet das zwischengespeicherte Ergebnis für n=10
```

# - Datentypen

Ein Beispiel für die Anwendung verschiedener Datentypen in Ihrem Code ist die Funktion `get_weather_forecast`, die Listen, Strings, Floats und bedingte Ausdrücke verwendet, um eine strukturierte Liste von Wettervorhersagedaten zu erstellen:
```python
def get_weather_forecast(lat, lon, Key):
    response = requests.get(f"https://api.openweathermap.org/data/2.5/forecast?lat={lat}&lon={lon}&appid={Key}&units=metric").json()
    forecast_data = [
        {
            "date_time": item["dt_txt"],
            "temperature": item["main"]["temp"],
            "weather": item["weather"][0]["main"],
            "precipitation": item["rain"]["3h"] if "rain" in item else 0
        }
        for item in response["list"]
    ]
    return forecast_data

```
# - E/A-Operationen und Dateiverarbeitung

Ein Beispiel für E/A-Operationen und Dateiverarbeitung in Ihrem Code ist die Verwendung der requests Bibliothek zum Senden von HTTP-Anfragen und Empfangen von Antworten. Insbesondere in der Funktion get_current_weather:
```py
def get_current_weather(lat, lon, Key):
    response  = requests.get(f"https://api.openweathermap.org/data/2.5/weather?lat={lat}&lon={lon}&appid={Key}&units=metric").json()
    current_weather = {
        "weather": response.get("weather"),
        "main": response.get("main")
    }
    return current_weather
```

In diesem Codeausschnitt wird eine HTTP GET-Anfrage an die OpenWeatherMap API gesendet, um das aktuelle Wetter basierend auf geografischen Koordinaten zu erhalten. Die Antwort der API wird als JSON empfangen, was eine Eingabe-/Ausgabe-Operation darstellt. Anschließend wird diese Antwort verarbeitet, um ein Dictionary (current_weather) mit den gewünschten Wetterinformationen zu erstellen

# - Operatoren

```py
        if response["list"][i]["weather"][0]["main"] == "Rain":
            sorted_forecast_list_in_list.append(response["list"][i]["rain"]["3h"])
        else:
            sorted_forecast_list_in_list.append(0)
```

# - Kontrollstrukturen
```py
if form.is_valid():
    location = form.cleaned_data['location']
    location_info = get_location_info(location)
```
# - Funktionen
Beispiel:
```py
def get_location_info(location):
    geolocator = Nominatim(user_agent="myapp")
    location_data = geolocator.geocode(location)
    if location_data:
        return {
            'latitude': location_data.latitude,
            'longitude': location_data.longitude,
            'city': location_data.address
        }
    else:
        return None

```


# - Stringverarbeitung

```py
response = requests.get(f"https://api.openweathermap.org/data/2.5/forecast?lat={lat}&lon={lon}&appid={Key}&units=metric").json()
```

# - Strukturierte Datentypen

```py
context = {
                'weather': weatheractual.get('weather', {}),
                'main': weatheractual.get('main', {}),
                'city': location,
                'forecast': context_forecast,
                'form': form
            }
return render(request, 'weatherapp/weather_content.html', context)
```