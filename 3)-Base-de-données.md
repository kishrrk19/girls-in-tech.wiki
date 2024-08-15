# 1. Conception et modélisation de la base de données
### Dictionnaires des données

#### Entité : formation de l'école

| Attribut | Type | Longueur/ précision | Obligatoire | Exemple |
|---|---|---|---|---|
| **Nom de l'école / Université** | Texte | 200 | Oui | IMT Atlantique |
| **Nom de la formation** | Texte | 200 | Oui | Ingénieur généraliste |
| **Ville** | Texte | 50 | Oui | Brest | 
| List des alumnis | Texte | 100 | Non | Stéphanie, Delphine |

### Modèle Conceptuel des Données (MCD)
![image](https://github.com/user-attachments/assets/88f0f88e-b44e-4119-aa48-ae502d8aac9d)

### Modèle Logique des Données Relationnelle (MLD-R)
![image](https://github.com/user-attachments/assets/afbd9ac0-a309-4ceb-a52f-f4dd6520641c)

### Modèle Physique des Données (MPD)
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
