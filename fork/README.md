# 🩹 SmartTube avec un serveur personnel

Ce fork suit [SmartTube](https://github.com/yuliskov/SmartTube) : la dernière version officielle, plus les patchs de ce dossier.

| Patch | Ajout |
| --- | --- |
| `0001` | Synchro avec [libretube-server](https://github.com/thomasdelorge/libretube-server) : abonnements, vidéos vues et masquées, positions |
| `0002` | App à part (`org.smarttube.custom`), mise à jour depuis ce dépôt, sans Crashlytics |
| `0003` | Connexion au serveur par un code validé sur le site |
| `0004` | Abonnements lus sur le serveur (depuis le cache, puis à jour), « Masquer » en tête du menu |

## 📺 Installer sur la TV

1. Installer `SmartTube-fork_armeabi-v7a.apk` (Fire TV) de la [dernière publication](https://github.com/thomasdelorge/SmartTube/releases/latest). L'app officielle reste en place.
2. Reprendre ses réglages : « Sauvegarde/Restauration » dans l'officielle, puis restaurer dans le fork.
3. « Paramètres » → « Serveur personnel » : adresse `https://…`, puis « Se connecter avec un code » et saisir ce code sur le site (« Mon compte » → « Connecter la TV »).

Ensuite l'app se met à jour seule.

## 🔁 Ce qui est synchronisé

- Envoi et réception au lancement, à la lecture (une fois par minute au plus) et après un choix.
- La position du serveur ne gagne que si elle est plus récente que la dernière lecture sur la TV.
- « Masquer » (appui long sur une vidéo) retire la vidéo de l'Accueil, des Abonnements et des suggestions.
- Abonnements : la liste vient du serveur (300 vidéos au plus, libretube-server 1.10.0-rc.11 ou plus). Les réglages « masquer » de la TV (shorts, lives, vues) la filtrent.
- Abonnements **sans compte Google** seulement. Connecté, la liste de Google n'est ni lue ni modifiée.

## 🚀 Publier

`fork-release.yml` tourne chaque jour : dernier tag officiel, patchs, publication `X.Y-fork.N` (`N` = `REVISION`). La clé de signature n'est que dans le second job, qui n'exécute aucun code officiel.

- **Nouvelle version de SmartTube** : rien à faire si les patchs s'appliquent. Sinon le workflow échoue et GitHub envoie un mail.
- **Patch modifié** : augmenter `REVISION`, pousser, lancer le workflow.
- GitHub coupe les tâches planifiées d'un dépôt sans activité depuis 60 jours : les réactiver dans « Actions ».

## 🔧 Reprendre un patch en conflit

```sh
git worktree add ../SmartTube-src X.Y   # le nouveau tag officiel
cd ../SmartTube-src && git submodule update --init
git am --keep-cr -3 ../SmartTube/fork/*.patch   # corriger, git add, git am --continue
git format-patch --zero-commit -N X.Y -o /tmp/patches
```

Les fichiers officiels sont en CRLF : les éditer sans convertir leurs fins de ligne. Remplacer ensuite les fichiers de `fork/` en gardant leurs noms.

## 🧪 Essayer

- `JAVA_HOME` sur un JDK 17, `sdk.dir` dans `local.properties`.
- Supprimer `smarttubetv/google-services.json` avant de compiler (sans le commiter), comme le workflow.
- `./gradlew :common:testStstableDebugUnitTest --tests '*SyncMergeTest'` (les autres tests de `common` échouent aussi sans les patchs).
- Émulateur Android TV `x86` (API 28) : l'APK n'a pas de `x86_64`. Contre un serveur local, `adb reverse tcp:8765 tcp:8765` et l'adresse `http://127.0.0.1:8765` (seul HTTP accepté).
