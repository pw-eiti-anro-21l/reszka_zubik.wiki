### Cel zadania

Celem zadania nr 2 było zamodelowanie i wizualizacja robota o zadanych parametrach DH.

![](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/DH.png)

### Ogólna struktura pakietu
W ramach zadania laboratoryjnego nr 2 stworzyłyśmy pakiet urdf_lab2. W pakiecie znajdują się: 
* folder launch, w którym utorzyłyśmy trzy pliki roslaunch odpowiadające kolejno demo.launch.py za uruchomienie robota z nieruchomymi stawami, demomove.launch.py za uruchomienie robota z ruchomymi stawami i rviz.launch.py za uruchamianie programu RViz
* folder urdf, w którym znajduje się plik rviz (manip.rviz) oraz pliki xacro.xml tworzące robota ze stawami nieruchomymi (manip.xacro.xml) i robota ze stawami ruchomymi (manipmove.xacro.xml), 
* folder urdf_lab2, w którym znajdują się pliki pythonowe state_publisher odpowiadający za sterowanie robotem z ruchomymi stawami i dh_converter odpowiadający za konwersję parametrów z notacji Denavita-Hartenberga zapisanych w pliku json do pliku yaml.

### Instrukcja uruchomienia
W celu uruchomienia systemu należy pobrać paczkę urdf_tutorial do katalogu roboczego z repozytorium github.
Następnie  należy wykonać poniższą komendę w katalogu roboczym:

> colcon build --symlink-install --packages-select urdf_lab2
> source install/setup.bash

Uruchomić program RViz w celu wizualizacji zaprojektowanego robota przy pomocy komendy:

> ros2 launch urdf_tutorial rviz.launch.py

Po zatwierdzeniu tej komendy klawiszem Enter powinno otworzyć się nowe okno programu RViz

W zależności od tego, czy chcemy uruchomić robota z nieruchomymi stawami, czy ruchomymi kolejno otwieramy nowe okno terminala  i wykonujemy
komendy wywołujące robota z nieruchomymi stawami:

> source install/setup.bash <br>
> ros2 launch urdf_lab2 demo.launch.py

komendy wywołujące robota z ruchomymi stawami:

> source install/setup.bash <br>
> ros2 launch urdf_lab2 demomove.launch.py

Po zatwierdzeniu tych komend klaiwszem Enter robot powinien być widoczny w programie RViz, operacje te można wyłączać za pomocą skrótu klawiszowego ctrl+C i włączać kolejno po sobie

### Przebieg testów

Wykonane przez nas testy polegały na przykładaniu do skonstruowanego robota, w szczególności do jego poszczególnych członów, sił o różnych wartościach, także okresowo zmiennych. Kolejnym etapem testowania modelu stworzonego robota było zmienianie jego parametrów w macierzy jednorodnej znajdującej się w pliku dh.json. Polegało to na zmianie długości poszczególnych członów robota i sprawdzaniu, czy robot nadal będzie poruszał się zgodnie z oczekiwaniami. Ostatnim testem weryfikującym poprawność działania mechanizmu komunikacji było sprawdzenie grafu węzłów i tematów na jakich one publikują wiadomość przy użyciu programu rqt.

### Schemat struktury manipulatora

Manipulator składa się z podstawy _base_, jest ona cylindrem o wysokości 1.2, na którego szczycie znajduje się staw _arm1connect_. Staw _arm1connect_ jest typu _continous_ (może się obrać wokół osi z/pionowej o 360 stopni), staw ten łączy podstawę robota z jego pierwszym członem nazwanym _arm1_. Człon _arm1_ jest prostopadłościanem o długości zdefiniowanej w macierzy jednorodnej jako a1. Na końcu członu _arm1_ znajduje się staw _arm2connect_, jest to staw typu _revolute_, czyli w przeciwieństwie do stawu _amr1connect_ może się on obracać wokół osi z/pionowej w pewnym zakresie kątów przyjętych jako ok 10-350 stopni. Staw ten łączy człon _arm1_ z członem _arm2_, który jest prostopadłościanem o długości zdefiniowanej w macierzy jednorodnej jako a2. Na końcu członu _arm2_ znajduje się staw _wristconnect_, jest to staw typu _prismatic_, poruszający góra/dół wzdłuż osi z/pionowej. Staw łączy ze sobą człony _arm2_ i _wrist_ i ma ograniczenia związane z długością kolejnego członu _wrist_ - może poruszyć się dokładnie o połowę tego członu w górę jak i w dół. Długość członu _wrist_ jest zdefiniowana w macierzy jednorodnej jako d3. Na końcu człony _wrist_ znajduje się staw _end_, jest on stawem nieruchomym łączącym człon _wrist_ z członem _gripper_. Człon _gripper_ jest narzędziem bez wewnętrznych stopni swobody robota.


### Wygląd robota

Statyczny:

![demo](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/c075e216d51b5a9d002d1830f4fb1c884722ddff/wiki_images/demo.jpeg)

W ruchu:

![demomove](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/154ca9741aaefc1924e9db7608d9ecf6c64695e7/wiki_images/demomove.jpeg)

### Parametry robota

Budowa robota zdefiniowana jest poprzez macierz DH umieszczoną w pliku _dh.json_. Dane konwertowane są do opisu _rpy, xyz,_ tak jak wymaga tego format _urdf_, a następnie wczytywane do pliku _dh.yaml_. Zawartość pliku zostaje sprametryzowana oraz zinterpretowana przez xacro, które generuje końcową wersję pliku _urdf_.

### Opis struktury systemu wraz z użytymi mechanizmami komunikacji

![rqt_2](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/1fdd82c116ec386dd59c3bd1221c5286d6c2a3ad/wiki_images/rqt_lab2.png)

Węzeł _state_publisher_ publikuje na temacie _joint_state_ informacje o położeniu stawów. _robot_state_publisher_ subskrybuje temat _joint_state_ i nadaje również na tematy _tf_ i _robot_description_.
