### Procédure pour Déconnecter Automatiquement l'Utilisateur `logviewer` après 10 Minutes d'Inactivité sur les Serveurs Configurés sur Guacamole

Cette procédure, à mettre en place par Yesser et Ghaith, vise à assurer la déconnexion automatique de l'utilisateur `logviewer` après 10 minutes d'inactivité sur les serveurs configurés sur Guacamole. Cette mesure a été prise en raison des vidéos de surveillance VAR (Video Replay Activity) inutiles et longues générées par l'inactivité, ce qui encombre le disque dur du serveur de Stain.

#### Étape 1 : Configuration de `TMOUT` pour l'Utilisateur `logviewer`

1. **Connexion en tant qu'Administrateur :**
   - Se connecter en SSH au serveur en utilisant un compte ayant les privilèges administratifs.

2. **Modification du fichier `.bashrc` de `logviewer` :**
   - Éditer le fichier `.bashrc` de l'utilisateur `logviewer` :

     ```sh
     sudo nano /home/logviewer/.bashrc
     ```

   - Ajouter la ligne suivante à la fin du fichier pour configurer un délai d'inactivité de 10 minutes (600 secondes) :

     ```sh
     TMOUT=600
     ```

3. **Application des Modifications :**
   - Forcer l'utilisateur `logviewer` à se déconnecter et à se reconnecter, ou exécuter la commande suivante pour appliquer les changements :

     ```sh
     sudo -u logviewer source /home/logviewer/.bashrc
     ```

#### Étape 2 : Création d'un Script pour Tuer les Sessions Inactives

1. **Création du Script Bash :**
   - Créer un nouveau script bash pour vérifier et tuer les sessions TTY inactives :

     ```sh
     sudo nano /usr/local/bin/kill_inactive_sessions.sh
     ```

   - Ajouter le contenu suivant au script :

     ```sh
     #!/bin/bash

     IDLE_TIME=600  # 10 minutes en secondes
     USERNAME="logviewer"

     # Trouver toutes les sessions TTY de l'utilisateur spécifié
     for session in $(ps -eo user,pid,etime,tty | grep "^${USERNAME} " | awk '{print $2, $3, $4}')
     do
       pid=$(echo $session | awk '{print $1}')
       etime=$(echo $session | awk '{print $2}')

       # Convertir le temps écoulé en secondes
       if [[ $etime =~ ^[0-9]+:[0-9]+$ ]]; then
         minutes=$(echo $etime | awk -F: '{print $1}')
         seconds=$(echo $etime | awk -F: '{print $2}')
         idle_seconds=$((minutes * 60 + seconds))
       elif [[ $etime =~ ^[0-9]+:[0-9]+:[0-9]+$ ]]; then
         hours=$(echo $etime | awk -F: '{print $1}')
         minutes=$(echo $etime | awk -F: '{print $2}')
         seconds=$(echo $etime | awk -F: '{print $3}')
         idle_seconds=$((hours * 3600 + minutes * 60 + seconds))
       else
         idle_seconds=0
       fi

       # Si le temps écoulé est supérieur à IDLE_TIME, tuer la session
       if [ $idle_seconds -ge $IDLE_TIME ]; then
         kill -9 $pid
       fi
     done
     ```

2. **Rendre le Script Exécutable :**
   - Rendre le script exécutable :

     ```sh
     sudo chmod +x /usr/local/bin/kill_inactive_sessions.sh
     ```

#### Étape 3 : Configuration d'une Tâche Cron pour Exécuter le Script Régulièrement

1. **Édition de la Crontab de Root :**
   - Éditer la crontab de root pour ajouter une tâche cron qui exécutera le script toutes les minutes :

     ```sh
     sudo crontab -e
     ```

2. **Ajout de la Tâche Cron :**
   - Ajouter la ligne suivante à la crontab pour exécuter le script toutes les minutes :

     ```sh
     * * * * * /usr/local/bin/kill_inactive_sessions.sh
     ```

3. **Sauvegarde et Quitter l'Éditeur :**
   - Sauvegarder et quitter l'éditeur (`Ctrl+X`, puis `Y` et `Enter`).

### Conclusion

Cette procédure permet de déconnecter automatiquement l'utilisateur `logviewer` après 10 minutes d'inactivité, réduisant ainsi les vidéos VAR inutiles et allégeant le disque dur du serveur. En suivant ces étapes, Yesser et Ghaith peuvent s'assurer que les serveurs Guacamole fonctionnent de manière plus efficace et sans encombrement inutile.
