# Analyse de la mortalité par cancer dans le monde (1950-2024)

Tableau de bord Power BI sur l'évolution des taux de mortalité par cancer, par pays et par type de cancer.

## Contexte

Le cancer est l'une des premières causes de mortalité dans le monde, mais son poids varie selon les pays et les types de cancer. Ce projet analyse l'évolution des taux de mortalité par cancer entre 1950 et 2024, afin de repérer quels types de cancer pèsent le plus et quels pays enregistrent les plus fortes baisses.

### Questions posées

1. Quels types de cancer ont le taux de mortalité moyen le plus élevé ?
2. Comment ce taux a-t-il évolué dans le temps ?
3. Quels pays ont connu les plus fortes baisses ?

## Données

- **Source** : Our World in Data (ourworldindata.org/cancer)
- **Période** : 1950-2024
- **Contenu** : taux de mortalité par pays, par année et par type de cancer
- **Volume** : 117 pays, 20 types de cancer

## Préparation des données (Power Query)

- Types des colonnes
- Suppression des doublons
- les valeurs manquantes ont ete remplacees par 0, ce qui peut abaisser les moyennes
- Duplication de la colonne des types de cancer
- Renommage de colonnes

## Modèle de données

Modèle en étoile :

- **Table de faits** : cancer(entity,code,year,type de cancer)
- **Tables de dimensions** : pays (entity code),année (year)

## Mesures DAX

- **Taux moyen** : AVERAGE(cancer[Valeur])
- **Variation en %** : VAR AnneeDebut= MIN(cancer[Year])
                VAR AnneeFin= MAX(cancer[Year])
                VAR Debut= CALCULATE([Taux moyen],cancer[Year]= AnneeDebut)
                VAR Fin= CALCULATE([Taux moyen],cancer[Year]= AnneeFin)
                RETURN 
                IF(
                    ISBLANK(Debut) || ISBLANK(Fin),
                    BLANK(),
                    DIVIDE(Fin-Debut,Debut))

## Tableau de bord

### Page 1 : vue d'ensemble

- Top 10 des plus fortes baisses par pays
- Cartes KPI : taux moyen et variation en %
- Carte du monde
- Évolution du taux moyen par année
- Segments : année et type de cancer

![Page 1](IMAGES/page%201.png)

### Page 2 : détail par pays et par type de cancer

- Tableau du taux moyen et de la variation par pays
- Taux moyen de mortalité par type de cancer
- Segments : année et Pays

![Page 2](IMAGES/Page%202.png)


## Principaux constats

- Les cancers du poumon (trachée et bronche), de l'estomac, puis du colon et du rectum ont le taux moyen de mortalité les plus élévés sur la période 1950-2024.
- Toutes données confondues, le taux moyen par type de cancer a varié de -9,55% entre la premiere et la derniere année disponibles.
- Parmi les plus fortes baisses figurent le Quatar, Sao tome et Principe et le Kazakhstan.

## Limites

- La variation en % dépend de la période sélectionnée.
- Le taux moyen sans filtre mélange tous les types de cancer.
- Les pays n'ont pas de données pour toutes les années: les périodes comparées peuvent differer.

## Outils

Power BI, Power Query, DAX
