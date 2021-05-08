## Cel zadania

Celem zadania laboratoryjnego 4. była interpolacja trajektorii przegubów robota na podstawie podanych parametrów.

## Uruchomienie

Pierwszym krokiem jest pobranie z repozytorium folderów **_interpolation_** oraz **_urdf_lab4_**.

W katalogu roboczym należy zbudować paczki przy użyciu komendy:

> colcon build --symlink-install

Następnie wpisać komedę:

> . install/setup.bash

Następnie użyć poniższej komendy, aby uruchomić węzły _**robot_state_publisher**_ i _**rviz2**_:

> ros2 launch urdf_lab4 lab4.launch.py

Powinno otworzyć się okno programu RViz, a w nim reprezentacja robota.

### Interpolacja

W celu zadania ruchu poprzez interpolację liniową należy uruchomić service _**jint**_.

W nowym oknie terminala wpisujemy komendy:

> . install/setup.bash

> ros2 run urdf_lab4 jint_service
**??**

Otwieramy kolejne okno terminala w celu uruchomienia klienta **_jint_client_**.

Komendy:

> . install/setup.bash

> ros2 run urdf_lab4 jint_client 
"**_arm1_**" "**_arm2_**" "**_wrist_**" "**_time_**" "**_sample_time_**" "**_type_**"

Gdzie:

**arm1** - pozycja docelowa członu arm1

**arm2** - pozycja docelowa członu arm2

**wrist** - pozycja docelowa członu wrist

**time** - czas Interpolacji

**sample_time** - czas próbkowania

**type** - typ interpolacji ("linear" - liniowa, [...])


Po kliknięciu przycisku _Enter_, robot zacznie się poruszać do celu po wybranym typie trajektorii.


## Struktura mechanizmu komunikacji












