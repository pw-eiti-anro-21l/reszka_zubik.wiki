
***

## Dokumentacja zadania 1 - wprowadzenie do ROS2 

### py_motion: Lena Zubik
### lab1_ereszka: Eva Reszka

**(Z)** - komendy dla pakietu py_motion

**(R)** - komendy dla pakietu lab1_ereszka

W dokumentacji znajduje się opis plików źródłowych wraz z instrukcją, jak uruchomić system opisany w pliku roslaunch, jak i schemat i opis struktury systemu wraz z użytymi mechanizmami komunikacji.

### OPIS PLIKÓW ŹRÓDŁOWYCH

**(Z)** Paczka odpowiadająca za sterowanie żółwiem 'turtlesim' klawiszami nazywa się py_motion.

**(R)** Analogiczny pakiet nazywa się lab1_ereszka.

### INSTRUKCJA - jak uruchomić system

**(Z)** Do uruchomienia systemu potrzebny jest moduł getch(), należy go zainstalować poprzez użycie komendy:

> pip3 install getch

**(Z)(R)** W celu uruchomienia systemu należy pobrać pakiet py_motion/lab1_ereszka we wcześniej stworzonym środowisku workspace. Uruchomić terminal i przejść do katalogu, w którym stworzyliśmy własne workspace i wywołać komendę:

**(Z)**

> colcon build lub colcon build --packages-select my_motion

**(E)**

> colcon build lub colcon build --packages-select lab1_ereszka

**(Z)(E)** następnie wywołać komendę:

> . install/setup.bash

uruchamiamy system poprzez komendę:

**(Z)**

> ros2 launch py_motion py_motion_launch.py

**(E)**

> ros2 launch lab1_ereszka lab1.launch.py

Po zatwierdzeniu tej komendy powinny pojawić się dwa terminale. Jeden odpowiedzialny za węzeł turtlesim o nazwie /turtle1, drugi za węzeł o nazwie /my_pub **(Z)** lub /publisher **(R)**

**Zmianę parametrów (klawiszy sterujących) można dokonać na dwa sposoby:**

1. Pierwszy z nich polega na zmianie paramterów w pliku py_motion_launch.py **(Z)** lub lab1.launch.py **(E)** przed wykonaniem komendy colcon build.

2. Drugi polega na otworzeniu nowego terminala i przejściu do katalogu workspace i użyciu komendy:

**(Z)**

> ros2 param set /my_pub {parametr} {wartość}

**(E)**

> ros2 param set publisher {parametr} {wartość}

**(E)** należy następnie przejść do terminala węzła _publisher_ oraz kliknąć 2 razy dowolny klawisz. (wynika to z działania biblioteki curses)

**(Z)(R)** Po zatwierdzeniu tej komendy program działający na defaultowych parametrach pobierze nowy wprowadzony parametr i umożliwi sterowananie żółwiem za jego pomocą. Tylko drugi sposób zmiany parametrów umożliwia ich zmianę podczas pracy reszty systemu, tzn. bez konieczności ponownego uruchamiania ros2 launch...

W celu zakończenia pracy programu należy wrócić do okienka terminala, z którego uruchamialiśmy system i użyć skrótu klawiszowego Ctrl+C.

### MECHANIZM KOMUNIKACJI

Mechanizm komunikacji zarówno dla paczki py_motion, jak i dla paczki lab1_ereszka jest identyczny. Stworzony Publisher (w paczce py_motion) o nazwie my_pub (w paczce lab1_ereszka) publisher wysyła widomości na temacie /cmd_vel do Subscriber'a, którym jest węzeł turtlesim. W ten sposób odbywa się komunikacja między tymi dwoma węzłami i prędkościowe sterowanie żółwiem.

Graf węzłów dla paczki py_motion wykonany przez program rqt

![](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/schemat_ROS_lab1.png)

Graf węzłów dla lab1_ereszka

![](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/rosgraph_lab1.png)
***





