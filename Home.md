# Perus Workflow:

1. Ilmoita daily scrum-kanavalla minkä taskin otat työn alle
2. Mene projektiin ja merkkaa itsesi tekijäksi
3. Arvioi jäljellä oleva työaika taskille (päivitä päivän päätteeksi myös!)
4. Siirrä taskia boardilla oikeaan slottiin homman edetessä

Uusi task workflow:

```
git checkout development
git pull origin development
git checkout -b selkeabranchnimi
```

Työskennellessä: 
```
git add .
git commit -m "hyvä kuvaus muutoksista"
git push -u origin selkeabranchnimi
```
**HOX** vain _**ekalla**_ kerralla -u, sen jälkeen pitäisi riittää
`
git push
`

Kerro myös daily scrum-kanavalla mitä olet tehnyt, niin muut pysyvät kärryillä.
Ja muista siirtää taskia boardilla eteenpäin.

Ja TÄRKEÄ, mergetessä: 

```
git checkout development
git pull origin development
git checkout selkeabranchnimi
git merge development
```

Eli ajatus on että mergeä development branch omaan task/feature branchiin, selvitä konfliktit, tee regressiotestaus ja sitten vasta mergeä toisinpäin. Näin development branch pitäisi toimia aina.
