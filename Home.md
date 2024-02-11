Welcome to the ToDoListPythonProject wiki!

In the following text, we are going to consider and evaluate a [street simulation](https://github.com/QuantumVortex1/Street-Simulation) project.

Zu Beginn fällt bereits auf, dass die Ordnerstruktur gut gwählt ist. Nicht alles ist in einer Datei, sondern bestimmte "Sinnabschnitte" sind ausgelagert und werden importiert. In den Dateien wird zu Beginn mit einem Kommentar erklärt, wozu die Datei dient und welche Daten / Methoden sie beinhaltet.

Am Beispiel der Car Klasse erkennt man, dass der Code strukturiert und gut lesbar sowie wiederverwendbar geschrieben wurde:
    
    # function to generate n cars
    def generate(amount):
        for _ in range(amount): vehicles.append(car())
        
    # function to update and blit all vehicles
    def update_all(target):
        if time() > car.next_tick:
            for i in vehicles:
                i.drive()
            car.next_tick = time() + 0.02
        for i in vehicles:
            i.show(target)

Außerdem zeigen die Entwickler, dass sie auch komplexere Methoden mit Winkel/Zahlenkontext durch geschickte Bedingungen und Abfragen lösen und verarbeiten können, auch wenn diese Methode evtl etwas lange ist und man sie vielleicht hätte auslagern können:
 # find the steps on the current tile
    def find_steps_on_tile(self):
        n1 = self.current_tile
        if len(self.path) > 1:
            n2 = self.path[0]
            if self.dir == 0: #N
                if n1[0] == n2[0]: self.steps_on_tile = [(0,-1)]*8
                elif n1[0] > n2[0]: self.steps_on_tile = [(0,-1)]*6 + [(-1,0)]*6
                else: self.steps_on_tile = [(0,-1)]*2+[(1,0)]*2
            elif self.dir == 90: #E
                if n1[1] == n2[1]: self.steps_on_tile = [(1,0)]*8
                elif n1[1] > n2[1]: self.steps_on_tile = [(1,0)]*6+[(0,-1)]*6
                else: self.steps_on_tile = [(1,0)]*2+[(0,1)]*2
            elif self.dir == 180: #S
                if n1[0] == n2[0]: self.steps_on_tile = [(0,1)]*8
                elif n1[0] < n2[0]: self.steps_on_tile = [(0,1)]*6 + [(1,0)]*6
                else: self.steps_on_tile = [(0,1)]*2+[(-1,0)]*2
            else: #W
                if n1[1] == n2[1]: self.steps_on_tile = [(-1,0)]*8
                elif n1[1] < n2[1]: self.steps_on_tile = [(-1,0)]*6+[(0,1)]*6
                else: self.steps_on_tile = [(-1,0)]*2+[(0,-1)]*2
        else:
            if self.dir == 0: self.steps_on_tile = [(0,-1)]*8 #N
            elif self.dir == 90: self.steps_on_tile = [(1,0)]*8 #E
            elif self.dir == 180: self.steps_on_tile = [(0,1)]*8 #S
            else: self.steps_on_tile = [(-1,0)]*8 #W

Sehr überzeugend ist auch ein Blick in die [main.py](https://github.com/QuantumVortex1/Street-Simulation/blob/main/main.py) Datei, in der man auf einem Blick den main game loop findet und dieser sehr schlicht und selbsterklärend gestaltet ist:
# main loop
while True:
    # handle events
    event_handler.main()
    
    # empty the surfaces
    surf.clear()
    
    # set the background of the window
    screen.fill((234,227,204))
    
    # update and blit stuff of the main map and the minimap
    surf.main.update_map()
    car.update_all(screen)
    surf.minimap.update()
    # blith the other surfaces
    for s in range(4): screen.blit(surf.all[s].s, surf.all[s].pos)
    
    # update window
    pygame.display.flip()


