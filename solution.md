---
title: "Bash : Mes premiers scripts - Solution"
description: "Solution du challenge de la ressource Bash : Mes premiers scripts"
show_toc: true
parent: "Bash : Mes premiers scripts"
---

## Solution du challenge

Voici une solution possible pour le script de sauvegarde. Ce n'est pas la seule : si ton script respecte les contraintes du challenge, il est tout aussi valable.

```bash
#!/bin/bash

# Tant que cette variable vaut "o", le script propose une nouvelle sauvegarde
continuer="o"

while [ "$continuer" = "o" ]
do
    # 1. Quel dossier sauvegarder ?
    read -p "Quel dossier souhaites-tu sauvegarder ? " source_dir

    if [ ! -d "$source_dir" ]
    then
        # 2. Le dossier n'existe pas : message d'erreur
        echo "Erreur : le dossier $source_dir n'existe pas."
    else
        # 3. Où sauvegarder ?
        read -p "Dans quel dossier veux-tu enregistrer la sauvegarde ? " backup_dir

        # 4. Demande de confirmation
        read -p "Sauvegarder $source_dir dans $backup_dir ? (o/n) " confirmation

        if [ "$confirmation" = "o" ]
        then
            # 5. Le dossier de destination est créé s'il n'existe pas encore
            if [ ! -d "$backup_dir" ]
            then
                echo "Création du dossier $backup_dir"
                mkdir -p "$backup_dir"
            fi

            # 6. Copie du dossier, puis message si la copie a réussi
            if cp -r "$source_dir" "$backup_dir"
            then
                echo "Sauvegarde de $source_dir effectuée dans $backup_dir"
            else
                echo "Erreur : la sauvegarde de $source_dir a échoué."
            fi
        else
            echo "Sauvegarde annulée."
        fi
    fi

    # 7. Une autre sauvegarde ?
    read -p "Veux-tu sauvegarder un autre dossier ? (o/n) " continuer
done

echo "À bientôt !"
```

### Quelques explications

- **La boucle `while`** entoure tout le script : elle recommence tant que la variable `continuer` vaut `o`. La variable est initialisée à `o` pour que le premier tour ait lieu, puis elle prend la réponse à la dernière question.
- **`read -p`** affiche une question et range la réponse de l'utilisateur dans une variable.
- **Le test `[ -d ... ]`** vérifie qu'un dossier existe. Le `!` placé devant inverse le test : `[ ! -d "$source_dir" ]` est vrai quand le dossier n'existe pas.
- **Les `if` imbriqués** suivent l'ordre des contraintes : on ne demande la destination que si le dossier à sauvegarder existe, et on ne copie que si l'utilisateur confirme.
- **`mkdir -p`** crée le dossier de destination, ainsi que ses dossiers parents s'ils manquent.
- **`cp -r`** copie le dossier et tout son contenu. Comme `if` teste le code de retour d'une commande, `if cp -r ...` permet d'afficher le message de réussite uniquement quand la copie s'est bien passée.
- **Les guillemets doubles** autour des variables évitent les erreurs quand un chemin contient des espaces ou quand l'utilisateur ne saisit rien.

### Pour tester le script

Donne-lui le droit d'exécution, puis lance-le :

```bash
chmod +x backup.sh
./backup.sh
```

Exemple d'exécution :

```text
Quel dossier souhaites-tu sauvegarder ? Documents
Dans quel dossier veux-tu enregistrer la sauvegarde ? Sauvegardes/lundi
Sauvegarder Documents dans Sauvegardes/lundi ? (o/n) o
Création du dossier Sauvegardes/lundi
Sauvegarde de Documents effectuée dans Sauvegardes/lundi
Veux-tu sauvegarder un autre dossier ? (o/n) n
À bientôt !
```

Tu peux ensuite vérifier le résultat :

```bash
ls -R Sauvegardes/lundi
```

### Pour aller plus loin

- Ajouter la date au nom de la sauvegarde, par exemple avec `$(date +%F)`, pour conserver plusieurs versions.
- Créer une archive compressée avec `tar -czf` au lieu d'une simple copie.
- Redemander le dossier tant que celui saisi n'existe pas.
