W ramach repozytorium na serwerze GitHub z własnym pakietem dodajemy wiki z opisem plików źródłowych, instrukcją jak uruchomić system opisany w pliku roslaunch oraz przebiegiem testów.
Dodatkowo tradycyjnie schemat i opis struktury systemu wraz z użytymi mechanizmami komunikacji oraz schemat struktury manipulatora zawartej w plikach URDF.
Dokumentację uzupełniamy opisem testów. Właściwe jest użycie m.in. narzędzi takich jak rqt_plot do utworzenia wykresów przebiegów zmiennych na kanałach komunikacyjnych np. JointState, czy też tf. 

### Cel zadania

Celem zadania nr2 było zamodelowanie i wizualizacja robota o zadanych parametrach DH.

### Ogólna struktura pakietu
W ramach zadania laboratoryjnego nr 2 stworzyłyśmy pakiet urdf_tutorial. W pakiecie znajdują się: 
* folder launch, w którym utorzyłyśmy dwa pliki roslaunch odpowiadające za uruchamianie kolejno demo.launch.py za uruchomienie robota z nieruchomymi stawami i demomove.launch.py za uruchomienie robota z ruchomymi stawami, 
* folder urdf, w którym znajduje się plik rviz (r2d2.rviz) oraz pliki xacro.xml tworzące robota ze stawami nieruchomymi (urdf.xacro.xml) i robota ze stawami ruchomymi (urdfmove.xacro.xml), 
* folder urdf_tutorial, w którym znajdują się pliki pythonowe state_publisher odpowiadający za sterowanie robotem z ruchomymi stawami i dh_converter odpowiadający za konwersję parametrów z notacji Denavita-Hartenberga zapisanych w pliku json do pliku yaml.

### Instrukcja uruchomienia (UPDATE)
W celu uruchomienia systemu należy pobrać paczkę urdf_tutorial do katalogu roboczego z repozytorium gitlab
Następnie  należy wykonać poniższą komendę w katalogu roboczym:
> colcon build --symlink-install --packages-select urdf_tutorial
> source install/setup.bash

W zależności od tego, czy chcemy uruchomić robota z nieruchomymi stawami, czy ruchomymi kolejno wykonujemy
komenda wywołująca robota z nieruchomymi stawami:

> ros2 launch urdf_tutorial demo.launch.py

komenda wywołująca robota z ruchomymi stawami:

> ros2 launch urdf_tutorial demomove.launch.py

operacje te można wyłączać za pomocą skrótu klawiszowego ctrl+C i włączać kolejno po sobie
Następnie w celu wizualizacji zaprojektowanego robota w programie RViz należy otworzyć nowe okno terminala i wpisać komendę:

> rviz2 -d ~/{katalog roboczy}/install/urdf_tutorial/share/urdf_tutorial/r2d2.rviz

Po zatwierdzeniu tej komendy klawiszem Enter powinno otworzyć się nowe okno programu RViz z robotem wywołanym za pomocą odpowiedniej komendy ros2 launch ...

### Przebieg testów

Wykonane przez nas testy polegały na przykładaniu do skonstruowanego robota w szczególności do jego poszczególnych członów sił o różnych wartościach, także okresowo zmiennych. Kolejnym etap testowania modelu stworzonego robota było zmienianie jego parametrów w macierzy jednorodnej znajdującej się w pliku dh.json. Polegało to na zmianie długości poszczególnych członów robota i sprawdzanie, czy robot nadal będzie poruszał się zgodnie z oczekiwaniami. Ostatnim testem weryfikującym poprawność działania mechanizmu komunikacji było sprawdzenie grafu węzłów i tematów na jakich one publikują wiadomość przy użyciu programu rqt.

### Opis struktury systemu wraz z użytymi mechanizmami komunikacji (UPDATE)


### Schemat struktury manipulatora

Manipulator składa się z podstawy _base_, jest ona cylindrem o wysokości 1.2, na którego szczycie znajduje się staw _arm1connect_. Staw _arm1connect_ jest typu _continous_ (może się obrać wokół osi z/pionowej o 360 stopni), staw ten łączy podstawę robota z jego pierwszym członem nazwanym _arm1_. Człon _arm1_ jest prostopadłościanem o długości zdefiniowanej w macierzy jednorodnej jako a1. Na końcu członu _arm1_ znajduje się staw _arm2connect_, jest to staw typu _revolute_, czyli w przeciwieństwie do stawu _amr1connect_ może się on obracać wokół osi z/pionowej w pewnym zakresie kątów przyjętych jako ok 10-350 stopni. Staw ten łączy człon _arm1_ z członem _arm2_, który jest prostopadłościanem o długości zdefiniowanej w macierzy jednorodnej jako a2. Na końcu członu _arm2_ znajduje się staw _wristconnect_, jest to staw typu _prismatic_, poruszający góra/dół wzdłuż osi z/pionowej. Staw łączy ze sobą człony _arm2_ i _wrist_ i ma ograniczenia związane z długością kolejnego członu _wrist_ - może poruszyć się dokładnie o połowę tego członu w górę jak i w dół. Długość członu _wrist_ jest zdefiniowana w macierzy jednorodnej jako d3. Na końcu człony _wrist_ znajduje się staw _end_, jest on stawem nieruchomym łączącym człon _wrist_ z członem _gripper_. Człon _gripper_ jest narzędziem bez wewnętrznych stopni swobody robota.