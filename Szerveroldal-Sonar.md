# Statikus tesztelés SonarQube-al
Javítások előtti kép:
![Javítások előtti kép](https://github.com/amadehegedus/cool/blob/main/doc/img/sonarqube_before.png)

Ahogy a képen látszik, sok minden rendben volt a kóddal, bár a unit tesztjeinket nem látja, de volt 13 code smell, aminek többsége valós is volt, például kikommentezett kód benne maradt, illetve  voltak nem használt változók, ugyanakkor maradt 5, aminek nem volt értelme, például az exception osztályaink valósítsanak meg egy interfészt, vagy egy interfészből származó metódus aszinkron, de nem kellett benne await-et használnunk, ezért warningot dob.

Javítások utáni kép:
![Javítások utáni kép](https://github.com/amadehegedus/cool/blob/main/doc/img/SonarQube_After.png)

