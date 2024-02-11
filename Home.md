Welcome to the ToDoListPythonProject wiki!

In the following text, we are going to consider and evaluate a [street simulation](https://github.com/QuantumVortex1/Street-Simulation) project.

Zu Beginn fällt bereits auf, dass die Ordnerstruktur gut gwählt ist. Nicht alles ist in einer Datei, sondern bestimmte "Sinnabschnitte" sind ausgelagert und werden importiert. In den Dateien wird zu Beginn mit einem Kommentar erklärt, wozu die Datei dient und welche Daten / Methoden sie beinhaltet.

Am Beispiel der Car Klasse erkennt man, dass der Code strukturiert und gut lesbar sowie wiederverwendbar geschrieben wurde:

`class car:`
    `# update timer for the movement`
    `next_tick = 0`
    
    `# function to generate n cars`
    `def generate(amount):`
        `for _ in range(amount): vehicles.append(car())`
        
    `# function to update and blit all vehicles`
    `def update_all(target):`
        `if time() > car.next_tick:`
            `for i in vehicles:`
                `i.drive()`
            `car.next_tick = time() + 0.02`
        `for i in vehicles:`
            `i.show(target)`


