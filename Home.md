# Perus Workflow:

1. Ilmoita daily scrum-kanavalla minkä taskin otat työn alle
2. Mene projektiin ja merkkaa itsesi tekijäksi
3. Arvioi jäljellä oleva työaika taskille (päivitä päivän päätteeksi myös!)
4. Siirrä taskia boardilla oikeaan slottiin homman edetessä

Uusi task workflow:

```
git checkout main
git pull origin main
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

Mergetessä: 

```
git checkout main
git pull origin main
git checkout selkeabranchnimi
git merge main
```

Eli ajatus on että mergeä development branch omaan task/feature branchiin, selvitä konfliktit, tee regressiotestaus ja sitten githubiin tekemään pull request mainiin.
