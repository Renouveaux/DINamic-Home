# Guide de contribution - DINamic Home

Merci de votre intérêt pour contribuer à **DINamic Home** ! Ce projet open-source vit grâce aux contributions de la communauté. 

## 🎯 Types de contributions

Nous accueillons tous types de contributions :

- 🐛 **Corrections de bugs** (hardware ou software)
- ✨ **Nouvelles fonctionnalités** 
- 🏗️ **Nouvelles cartes filles** ou variantes
- 📖 **Amélioration de la documentation**
- 🧪 **Tests et validation** sur différentes configurations
- 🎨 **Ressources visuelles** (schémas, photos, vidéos)
- 🌍 **Traductions** de la documentation

## 🚀 Comment commencer

### 1. Configuration de l'environnement

```bash
# Fork et clone du repository
git clone https://github.com/Renouveaux/DINamic-Home.git
cd DINamic-Home

# Créer une branche pour votre contribution
git checkout -b feature/ma-nouvelle-fonctionnalite
```

### 2. Outils requis

**Pour le hardware** :
- KiCad 7.0 ou supérieur, EasyEDA PRO
- Compte OSHWLab pour partage PCB

**Pour le software** :
- Visual Studio Code avec extension ESPHome
- Python 3.8+ pour les outils utilitaires
- Home Assistant pour tests (optionnel)

**Pour la documentation** :
- Éditeur Markdown
- Outil de capture d'écran pour guides

## 📋 Standards de contribution

### Hardware (PCB/Schémas)

#### Règles de conception
- **Format standard** : 85mm × 56mm pour toutes les cartes filles
- **Connecteur** : IDC 2×6 pins obligatoire pour compatibilité
- **Alimentations** : 24V/5V via bus, 3.3V local (TLV75733)
- **Adressage** : DIP-3 pour configuration I2C
- **Layer count** : Minimum 2 couches, 4 recommandées

#### Vérifications requises
- [ ] DRC (Design Rule Check) sans erreur
- [ ] ERC (Electrical Rule Check) sans erreur  
- [ ] Vérification des empreintes (3D render)
- [ ] Test de compatibilité mécanique avec boîtier
- [ ] BOM complète avec références LCSC

#### Process de soumission
1. Créer le PCB dans OSHWLab
2. Partager le projet en public
3. Exporter Gerbers + fichiers de production
4. Ajouter dans `/hardware/nom_carte/`

### Software (ESPHome/Firmware)

#### Standards de code
- **ESPHome** : YAML indenté à 2 espaces
- **C++** : Style Google avec clang-format
- **Python** : PEP8 avec black formatter
- **Commentaires** : Français ou anglais acceptés

#### Structure des configs ESPHome
```yaml
# En-tête obligatoire
# DINamic Home - [Nom du module]
# Version: X.X
# Description: [Description courte]

substitutions:
  device_name: "dinamic-module-xxx"
  friendly_name: "Module XXX"

packages:
  dinamic_common: !include packages/dinamic_common.yaml
  # Autres packages spécifiques

# Configuration spécifique...
```

#### Tests requis
- [ ] Compilation sans erreur
- [ ] Test sur hardware réel si possible
- [ ] Validation Home Assistant
- [ ] Documentation mise à jour

### Documentation

#### Standards de rédaction
- **Format** : Markdown avec images PNG/JPG
- **Langue** : Français (projet français à l'origine)
- **Images** : Max 1MB, résolution adaptée (web)
- **Captures d'écran** : Annotations claires en français

#### Structure des guides
```markdown
# Titre du guide

## Prérequis
- Liste des outils/composants nécessaires

## Étapes
### Étape 1 : [Titre descriptif]
Description détaillée avec images

### Étape 2 : [Titre descriptif] 
...

## Vérification
Comment valider que l'étape fonctionne

## Dépannage
Problèmes courants et solutions
```

## 🔍 Process de validation

### 1. Revue automatique
- **Hardware** : Vérification DRC/ERC automatique
- **Software** : Tests de compilation via GitHub Actions
- **Documentation** : Vérification des liens

### 2. Revue communautaire
- **Timeline** : 7 jours minimum pour permettre les commentaires
- **Approbation** : 2 reviewers minimum pour hardware critique
- **Tests** : Validation par au moins 1 utilisateur externe si possible

### 3. Critères d'acceptation
- ✅ Respecte les standards du projet
- ✅ Documenté correctement
- ✅ Testé sur configuration réelle
- ✅ Compatible avec architecture existante
- ✅ N'introduit pas de régression

## 🐛 Signalement de bugs

### Template de rapport de bug

```markdown
**Description du problème**
Description claire du bug rencontré

**Configuration**
- Version DINamic Home : 
- Type de carte mère : 
- Cartes filles installées :
- Version ESPHome/HA :

**Reproduction**
1. Étapes pour reproduire
2. ...
3. ...

**Comportement attendu**
Ce qui devrait se passer

**Comportement observé**
Ce qui se passe réellement

**Logs/Captures d'écran**
Joindre logs ESPHome, captures Home Assistant, photos...

**Informations supplémentaires**
Toute autre information pertinente
```

## 💡 Propositions d'amélioration

### Template de feature request

```markdown
**Problème résolu**
Quel problème cette fonctionnalité résoudrait-elle ?

**Solution proposée**
Description de la solution envisagée

**Alternatives considérées**
Autres solutions possibles

**Impact**
- Utilisateurs concernés :
- Compatibilité arrière :
- Complexité d'implémentation :

**Ressources**
Êtes-vous prêt(e) à contribuer au développement ?
```

## ⚖️ Licences et droits

### Contribution de code/hardware
En contribuant à ce projet, vous acceptez que :
- Votre contribution soit sous licence **CERN-OHL-S-2.0** (hardware) / **GPL-3.0** (software)
- Vous possédez les droits sur votre contribution
- Votre contribution respecte les licences des composants utilisés

### Attribution
- Tous les contributeurs sont crédités dans le README
- Les contributions majeures sont mentionnées dans le CHANGELOG
- Vous pouvez ajouter votre nom dans les en-têtes de fichiers que vous créez

## 🤝 Code de conduite

### Notre engagement
Nous nous engageons à faire de ce projet une expérience accueillante et enrichissante pour tous, indépendamment de :
- L'âge, origine, orientation, religion, expérience technique
- Le niveau de compétence (débutants bienvenus !)

### Comportement attendu
- **Bienveillance** dans les échanges
- **Respect** des opinions différentes  
- **Patience** avec les débutants
- **Constructivité** dans les critiques

### Comportement inacceptable
- Harcèlement, discrimination, trolling
- Contenu inapproprié ou offensant
- Publication d'informations privées
- Attitude destructive ou non-constructive

## 📞 Besoin d'aide ?

### Canaux de communication
- **Questions techniques** : [GitHub Issues](https://github.com/Renouveaux/DINamic-Home/issues)
- **Discussions générales** : [GitHub Discussions](https://github.com/Renouveaux/DINamic-Home/discussions)

### Mentorat pour nouveaux contributeurs
Si vous êtes nouveau dans l'open-source ou sur ce type de projet, n'hésitez pas !
- Étiquette `good-first-issue` pour débuter
- Contributeurs expérimentés disponibles pour mentoring
- Documentation débutant dans `/docs/contributing/`

---

**Merci de contribuer à DINamic Home ! 🏠✨**

*Ensemble, construisons l'avenir de la domotique open-source.*