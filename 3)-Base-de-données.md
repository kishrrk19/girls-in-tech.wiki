# 1. Conception et modélisation de la base de données
## Dictionnaires des données

### Entité : Formations

| Attribut | Type | Longueur/ précision | Obligatoire | Exemple |
|---|---|---|---|---|
| **Nom de la formation** | Texte | 200 | Oui | Ingénieur généraliste |

### Entité : Écoles

| Attribut | Type | Longueur/ précision | Obligatoire | Exemple |
|---|---|---|---|---|
| **Nom de l'école / Université** | Texte | 200 | Oui | IMT Atlantique |

### Entité : Villes

| Attribut | Type | Longueur/ précision | Obligatoire | Exemple |
|---|---|---|---|---|
| **Ville** | Texte | 50 | Oui | Brest | 

### Entité : Alumnis

| Attribut | Type | Longueur/ précision | Obligatoire | Exemple |
|---|---|---|---|---|
| **Nom de l'alumni** | Texte | 50 | Oui | Stéphanie |

## Modèle Conceptuel des Données (MCD)
![image](https://github.com/user-attachments/assets/88f0f88e-b44e-4119-aa48-ae502d8aac9d)

## Modèle Logique des Données Relationnelle (MLD-R)
![image](https://github.com/user-attachments/assets/afbd9ac0-a309-4ceb-a52f-f4dd6520641c)

## Modèle Physique des Données (MPD)
```sql
CREATE TABLE t_formation_school(
   school_name VARCHAR(200),
   formation_name VARCHAR(200),
   city VARCHAR(50),
   list_alumni VARCHAR(100),
   CONSTRAINT t_formation_school_pkey PRIMARY KEY(school_name, formation_name),
   CONSTRAINT t_formation_school_fkey FOREIGN KEY(list_alumni) REFERENCES t_list_alumni(list_alumni)
);
```

# 2. Implémentation de la base de données
## Script DDL de la mise en place de la base de données
```sql
DROP TABLE IF EXISTS t_formation_school;
DROP TABLE IF EXISTS t_list_alumni;

CREATE TABLE t_formation_school(
   id_formation_school INT GENERATED ALWAYS AS IDENTITY,
   school_name VARCHAR(200) NOT NULL,
   formation_name VARCHAR(200) NOT NULL,
   city VARCHAR(50) NOT NULL,
   list_alumni VARCHAR(100),
   CONSTRAINT t_formation_school_pkey PRIMARY KEY(id_formation_school),
   CONSTRAINT t_formation_school_ukey UNIQUE (school_name, formation_name)
   --CONSTRAINT t_formation_school_fkey FOREIGN KEY (list_alumni) REFERENCES t_list_alumni(list_alumni)
);
```
## Script DML d'initialisation des données
```sql
DELETE FROM t_formation_school;

INSERT INTO t_formation_school(school_name, formation_name, city) VALUES ('IMT Atlantique', 'Ingénieur généraliste', 'Brest'),('Simplon.co', 'CDA', 'Montreuil');
```