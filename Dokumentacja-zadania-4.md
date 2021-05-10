## JINT

## Cel zadania

Celem zadania laboratoryjnego nr 4 była interpolacja trajektorii przegubów robota na podstawie podanych parametrów.

![jint_rviz](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/anro_jint_rviz.png)

Widok interpolacji w programie RViz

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

> ros2 run urdf_lab4 jint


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

**type** - typ interpolacji ("linear" - liniowa, "polynomial" - wielomianowa)


Po kliknięciu przycisku _Enter_, robot zacznie się poruszać do celu po wybranym typie trajektorii.

## Interpolacja liniowa

![](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/interpolacja_lin.png)

L(x) - uzyskana trajektoria <br>
(x0,y0) - punkt początkowy <br>
(x1,y1) - punkt końcowy

## Interpolacja wielomianowa wielomianem 3-ego stopnia

![](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/interpolacja_poly1.png) <br>
![](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/interpolacja_poly2png.png)

Podane współczynniki uzyskuje się rozwiązując układ równań wynikający z warunków granicznych.
## Struktura mechanizmu komunikacji
![struct](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/anro_jint_struct.png)

W tym zadaniu komunikację oparłyśmy na mechanizmie serwis-klient. 


## Wykresy trajektorii interpolatorów
![jint_lin](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/anro_lin.png)
![jint_poly](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/anro_poly.png)

Jak widać interpolator liniowy liniowo interpoluje pozycje stawów, natomiast interpolacja wielomianem trzeciego stopnia daje łagodniejszą trajektorię.


# LAB4 - OINT

Należy użyć poniższej komendy, aby uruchomić węzły _**tf2_ros**_ i _**rviz2**_:

> ros2 launch urdf_lab4 oint.launch.py

Powinno otworzyć się okno programu RViz, a w nim układ współrzędnych.

### Interpolacja

W celu zadania ruchu poprzez interpolację liniową należy uruchomić service _**oint**_.

W nowym oknie terminala wpisujemy komendy:

> . install/setup.bash

> ros2 run urdf_lab4 oint

Otwieramy kolejne okno terminala w celu uruchomienia klienta **_oint_client_**.

Komendy:

> . install/setup.bash

> ros2 run urdf_lab4 oint_client 
"**_x_**" "**_y_**" "**_z_**" "**_r_**" "**_p_**" "**_ya_**" "**_time_**" "**_sample_time_**" "**_type_**"


## Struktura mechanizmu komunikacji


![](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/6992d5e11945d0ebd19bd02ea0fd5ff7eb9d28d4/wiki_images/oint_rqt.png)

## Działanie programu

Przesunięcie xyz:


![](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/485df28039cfa39b1838d718765ac37b14e57b7c/wiki_images/onit_mn.png)




## Wykresy trajektorii xyz oraz rpy

XYZ

![](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/6c5fbcd6094632144dcc4291215443acd42489de/wiki_images/onit_xyz_plot.png)

RPY

![](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/6c5fbcd6094632144dcc4291215443acd42489de/wiki_images/oint_rqt_plot.png)
