## Cel zadania

Celem zadania laboratoryjnego 3. było stworzenie dwóch węzłów NON_KDL i KDL, które będą rozwiązywały zadanie prostej kinematyki dla skonstruowanego manipulatora.

## Zdjęcie z programu RViz

![non_kdl_manip](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/nonkdl_manip.png)


## Przygotowanie środowiska

Wymagana jest biblioteka PyKDL. Można ją zainstalować poniższą komendą:

>sudo apt-get install python3-pykdl

## Uruchamianie węzła nonkdl_dkin

Żeby uruchomić węzeł odpowiadający za analityczne rozwiązywanie zadania prostej kinematyki dla manipulatora należy pobrać pakiet urdf_lab3 z repozytorium. W katalogu roboczym należy zbudować ten pakiet przy użyciu komendy:

> colcon build --symlink-install --packages-select urdf_lab3

Następnie wpisać komedę:

> source install/setup.bash

Następnie użyć poniższej komendy, żeby włączyć węzeł odpowiadający za poruszanie manipulatorem:

> ros2 launch urdf_lab3 demomove.launch.py

Aby włączyć węzeł nonkdl_dkin należy wpisać komendy w nowym oknie terminala:

> source install/setup.bash <br>
> ros2 launch urdf_lab3 non_kdl.launch.py

Aby włączyć węzeł kdl_dkin postępowanie jest analogiczne.

W nowym oknie terminala należy użyć komend:

> source install/setup.bash <br>
> ros2 launch urdf_lab3 kdl.launch.py


Aby włączyć program RViz należy otworzyć nowe okno terminala i wpisać komendy:

> source install/setup.bash <br>
> ros2 launch urdf_lab3 rviz.launch.py

W programie należy nacisnąć znajdujący się w lewym dolnym rogu klawisz Add i wybrać z listy Pose, a następnie wybrać topic /pose_stamped_nonkdl (dla węzła NON_KDL) lub /pose_stamped_kdl (dla węzła KDL)

Po wykonaniu opisanych kroków w programie RViz będzie wyświetlała się strzałka symbolizująca rozwiązanie prostej kinematyki robota.

## Struktura mechanizmu komunikacji

Dla węzła non_kdl:

![non_kdl](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/nonkdl.png)


Dla węzła kdl:

![kdl_lab3](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/kdl_lab3.png)


Dla obu węzłów jednocześnie:


![nonkdl_kdl](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/kdl_nonkdl_lab3.png)


## Opis struktury komunikacji

Jak widać na wyżej załączonych grafach stworzony w tym zadaniu węzeł non_kdl i kdl nasłuchują widomości wysyłane przez węzeł state_publisher na kanale joint_states i na podstawie pozyskanych informacji rozwiązują zadanie prostej kinematyki. Następnie wysyłają na temacie pose_stamped_nonkdl do RViza widomości o końcowym wyniku, które wyświetlają się w postaci strzałki.


## Wyniki

### NON_KDL:

![non_kdl_manip](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/nonkdl_manip.png)

### KDL:

![non_kdl_manip](https://github.com/pw-eiti-anro-21l/reszka_zubik/blob/main/wiki_images/Zrzut%20ekranu%202021-04-26%20o%2009.07.11.png)

W przypadku wyników obliczanych metodą PyKDL występuje przesunięcie między pozycją strzałki, a końcówką. Kąt jest zgodny.
