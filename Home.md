
***

## Dokumentacja zadania 1 - wprowadzenie do ROS2 (py_motion Lena Zubik)

W dokumentacji zanjduje się opis plików źródłowych wraz z instrukcją, jak uruchomić system opisany w pliku roslaunch, jak i schemat i opis struktury systemu wraz z użytymi mechanizmami komunikacji.

### OPIS PLIKÓW ŹRÓDŁOWYCH

Paczka odpowiadająca za sterowanie żółwiem 'turtlesim' klawiszami nazywa się py_motion.

### INSTRUKCJA - jak uruchomić system

Do uruchomienia systemu potrzebny jest moduł getch(), należy go zainstalować poprzez użycie komendy:

> pip3 install getch

W celu uruchomienia systemu należy pobrać package py_motion w wcześniej stworzonym środowisku workspace. Uruchomić terminal i przejść do katalogu, w którym stworzyliśmy własne workspace i wywołać komendę:

> colcon build lub colcon build --packages-select my_motion

następnie wywołać komendę:

> . install/setup.bash

uruchamiamy system poprzez komendę:

> ros2 launch py_motion py_motion_launch.py

Po zatwierdzeniu tej komendy powinny pojawić się dwa terminale. Jeden odpowiedzialny za węzeł turtlesim o nazwie turtle1, drugi za węzeł o nazwie /my_pub.

**Zmianę parametrów (klawiszy sterujących) można dokonać na dwa sposoby:**

1. Pierwszy z nich polega na zmianie paramterów w pliku py_motion_launch.py przed wykonaniem komędy colcon build.

2. Drugi polega na otworzeniu nowego terminala i przejściu do katalogu wrokspace i użyciu komendy:

   > ros2 param set /my_pub [np. my_parameter_up] j

Po zatwierdzeniu tej komendy program działający na defaultowych parametrach pobierze nowy wprowadzony parametr i umożliwi sterowananie żółwiem za jego pomocą. Tylko drugi sposób zmiany parametrów umożliwia ich zmianę podczas pracy reszty systemu, tzn. bez konieczności ponownego uruchamiania ros2 launch...

W celu zakończenia pracy programu należy wrócić do okienka termianala, z którego uruchamialiśmy system i użyć skrótu klawiszowego Ctrl+C.


***





