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
![MCD](https://github.com/user-attachments/assets/66f8072d-0b48-4cdf-aed3-e027dced1cca)

## Modèle Logique des Données Relationnelle (MLD-R)
![MLD-R](https://github.com/user-attachments/assets/e1811ba9-a1eb-4ebb-bae2-a65b711157b3)

## Modèle Physique des Données (MPD)
```sql
CREATE TABLE t_cities(
   name VARCHAR(50),
   CONSTRAINT t_cities_pkey PRIMARY KEY(name)
);

CREATE TABLE t_schools(
   name VARCHAR(200),
   city_name VARCHAR(50),
   CONSTRAINT t_schools_pkey PRIMARY KEY(name),
   CONSTRAINT t_schools_city_fkey FOREIGN KEY(city_name) REFERENCES t_cities(name)
);

CREATE TABLE t_diplomas(
	name VARCHAR(200),
	CONSTRAINT t_diplomas_pkey PRIMARY KEY(name)
	);

CREATE TABLE t_formations(
   name VARCHAR(200),
   school_name VARCHAR(50),
   diploma_name VARCHAR(50),
   CONSTRAINT t_formations_schools_fkey FOREIGN KEY(school_name) REFERENCES t_schools(name),
   CONSTRAINT t_formations_diplomas_fkey FOREIGN KEY(diploma_name) REFERENCES t_diplomas(name),
   CONSTRAINT t_formations_pkey PRIMARY KEY(name, school_name),
   CONSTRAINT t_formation_ukey UNIQUE (name, school_name, diploma_name)
);
```

# 2. Implémentation de la base de données
## Script DDL de la mise en place de la base de données
```sql
DROP TABLE IF EXISTS t_formations;
DROP TABLE IF EXISTS t_schools;
DROP TABLE IF EXISTS t_cities;
DROP TABLE IF EXISTS t_alumnis;
DROP TABLE IF EXISTS t_have;
DROP TABLE IF EXISTS t_graduate;

CREATE TABLE t_formations(
   id_formation INT GENERATED ALWAYS AS IDENTITY,
   formation_name VARCHAR(200) NOT NULL,
   CONSTRAINT t_formations_pkey PRIMARY KEY(id_formation),
   CONSTRAINT t_formations_ukey UNIQUE (formation_name)
);

CREATE TABLE t_schools(
   id_school INT GENERATED ALWAYS AS IDENTITY,
   school_name VARCHAR(200) NOT NULL,
   CONSTRAINT t_schools_pkey PRIMARY KEY(id_school),
   CONSTRAINT t_schools_ukey UNIQUE (school_name)
);

CREATE TABLE t_cities(
   id_city INT GENERATED ALWAYS AS IDENTITY,
   city VARCHAR(50) NOT NULL,
   CONSTRAINT t_cities_pkey PRIMARY KEY(id_city),
   CONSTRAINT t_cities_ukey UNIQUE (city)
);

CREATE TABLE t_alumnis(
   id_alumni INT GENERATED ALWAYS AS IDENTITY,
   alumni_name VARCHAR(50) NOT NULL,
   CONSTRAINT t_alumnis_pkey PRIMARY KEY(id_alumni),
   CONSTRAINT t_alumnis_ukey UNIQUE (alumni_name)
);

CREATE TABLE t_have(
   id_have INT GENERATED ALWAYS AS IDENTITY,
   have_school_id INT,
   have_formation_id INT,
   CONSTRAINT t_have_pkey PRIMARY KEY(id_have),
   CONSTRAINT t_have_ukey UNIQUE(have_school_id, have_formation_id),
   CONSTRAINT t_have_schools_fkey FOREIGN KEY(have_school_id) REFERENCES t_schools(school_id),
   CONSTRAINT t_have_formations_fkey FOREIGN KEY(have_formation_id) REFERENCES t_formations(formation_id)
);

CREATE TABLE t_graduate(
   graduate_formation_school_id INT,
   graduate_alumni_id INT,
   CONSTRAINT t_graduate_pkey PRIMARY KEY(graduate_formation_school_id, graduate_alumni_id),
   CONSTRAINT t_graduate_alumnis_fkey FOREIGN KEY(graduate_alumni_id) REFERENCES t_alumnis(alumni_id),
   CONSTRAINT t_graduate_have_fkey FOREIGN KEY(graduate_formation_school_id) REFERENCES t_have(id_have)
);

```
## Script DML d'initialisation des données
```sql
DELETE FROM t_formation_school;

INSERT INTO t_formation_school(school_name, formation_name, city) VALUES ('IMT Atlantique', 'Ingénieur généraliste', 'Brest'),('Simplon.co', 'CDA', 'Montreuil');
```