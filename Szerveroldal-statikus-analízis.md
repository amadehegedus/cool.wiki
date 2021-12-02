# Statikus analízis SonarQube-al
## Javítások előtti állapot:
![Javítások előtti kép](https://github.com/amadehegedus/cool/blob/main/doc/img/sonarqube_before.png)

Ahogy a képen látszik, sok minden rendben volt a forráskóddal. A Sonar észrevett 13 db code smell-t, melyek többsége valós volt, például kikommentezett kód, illetve voltak nem használt változók, ugyanakkor maradt 5 db code smell, amiknek nem volt értelme (false positive). Például az exception osztályaink valósítsanak meg egy interfészt, vagy egy interfészből származó metódus aszinkron, de nem kellett benne await-et használnunk, ezért warningot jelzett.

## Javítások utáni állapot:
![Javítások utáni kép](https://github.com/amadehegedus/cool/blob/main/doc/img/SonarQube_After.png)

