# DINamic Home
*Modular Smart Home System*

> 🏠 Un système domotique modulaire open-source pour remplacer vos modules propriétaires par une solution évolutive et maintenable.

## 🎯 Pourquoi DINamic Home ?

**Le problème** : Les modules domotiques actuels (Sonoff, etc.) sont fermés, non modulaires et difficiles à maintenir.

**Notre solution** : Un système modulaire inspiré de l'industrie (Siemens, Schneider) mais adapté au résidentiel, 100% open-source.

### ✨ Principales caractéristiques

- 🔧 **Modulaire** : Architecture carte mère + cartes filles
- 🌐 **Multi-protocoles** : Thread/Zigbee/Matter + Ethernet de secours
- 🏭 **Montage DIN** : Compatible armoires électriques standard
- 💰 **Économique** : Coût réduit vs solutions propriétaires
- 🔄 **Évolutif** : Ajout/retrait de modules sans refaire l'installation
- 📖 **Open Source** : Schémas, code et guides libres

## 🏗️ Architecture du système

### Carte mère
- **MCU** : ESP32-C6-WROOM-1U-N4 (Thread/Zigbee/WiFi)
- **Ethernet** : W5500
- **Multiplexeur** : TCA9548A (8 canaux I2C)
- **Bus I2C** : 4 bus dédiés distribués aux cartes filles

### Cartes filles disponibles
| Type | Description | I/O | Bus assigné |
|------|-------------|-----|-------------|
| **Éclairage** | 4 relais + 4 entrées interrupteurs | 8 | Bus 0 |
| **Volets** | 6 relais DPDT (3 volets) | 6 | Bus 1 |
| **Monitoring** | Capteurs de consommation | Variable | Bus 2 |
| **Extension** | Modules futurs | Variable | Bus 3 |

### Spécifications techniques
- **Alimentation** : 24V DC (30W max)
- **Format** : 85mm × 56mm (standard Raspberry Pi)
- **Encombrement** : ~11-13cm sur rail DIN pour 5 modules
- **Connectivité** : Connecteur IDC 2×6 pins entre modules

## 🚀 Démarrage rapide

### 1. Matériel requis

**Kit de base** :
- 1× Carte mère DINamic Home
- 1-3× Cartes filles selon vos besoins
- Alimentation 24V/2A
- Boîtiers imprimés 3D

### 2. Assemblage

TODO

### 3. Configuration ESPHome

```yaml
# Exemple de configuration de base
esphome:
  name: dinamic-mainboard
  platform: ESP32
  board: esp32-c6-devkitc-1

# Inclure les packages DINamic Home
packages:
  tca9548a: !include packages/tca9548a.yaml

# Configuration des cartes filles
i2c:
  - id: bus_lighting
    sda: 21
    scl: 22
    scan: true

pcf8574:
  - id: lighting_board_1
    address: 0x20
    pcf8574_id: bus_lighting
```

### 4. Intégration Home Assistant

Le système apparaît automatiquement dans Home Assistant via la découverte ESPHome.

## 📋 Cas d'usage

### Maison type (120m²)
- **12 circuits d'éclairage** → 3 cartes éclairage
- **6 volets roulants** → 2 cartes volets  
- **Monitoring électrique** → 1 carte monitoring
- **Total** : 6 modules sur 1 carte mère

### Appartement (60m²)
- **8 circuits d'éclairage** → 2 cartes éclairage
- **3 volets** → 1 carte volets
- **Total** : 3 modules sur 1 carte mère

> 💡 **Évolutivité** : Au-delà de 32 périphériques, ajoutez une seconde carte mère pour une architecture distribuée.

## 🛠️ Développement et contribution

### Structure du projet

```
├── hardware/          # Fichiers PCB (lien OSHWLab)
├── software/          # Code ESPHome et C++
├── docs/             # Documentation complète
├── examples/         # Configurations d'exemple
└── tools/           # Outils utilitaires
```

### Comment contribuer

1. **Fork** le repository
2. **Créez** votre branche feature (`git checkout -b feature/amazing-feature`)
3. **Committez** vos changements (`git commit -m 'Add amazing feature'`)
4. **Push** vers la branche (`git push origin feature/amazing-feature`)
5. **Ouvrez** une Pull Request

Consultez [CONTRIBUTING.md](CONTRIBUTING.md) pour les détails.

## 📈 Roadmap

### Version 1.0 (Q3 2025)
- [x] Carte mère ESP32-C6 
- [ ] Carte fille éclairage 4 relais
- [ ] Configuration ESPHome de base
- [ ] Carte fille volets 6 relais
- [ ] Boîtiers 3D finalisés
- [ ] Documentation complète

### Version 1.1 (Q4 2025)
- [ ] Carte monitoring consommation


## 🤝 Communauté et support

- **🐛 Issues** : [GitHub Issues](https://github.com/Renouveaux/DINamic-Home/issues)
- **💬 Discussions** : [GitHub Discussions](https://github.com/Renouveaux/DINamic-Home/discussions)

## 📄 Licence et crédits

Ce projet utilise plusieurs licences selon les composants :

- **Hardware** (PCB, schémas, boîtiers) : [CERN-OHL-S-2.0](licenses/CERN-OHL-S-2.0.txt)
- **Software** (firmware, ESPHome configs) : [GPL-3.0](licenses/GPL-3.0.txt)  
- **Documentation** : [CC-BY-SA-4.0](licenses/CC-BY-SA-4.0.txt)

### Résumé des droits
✅ Utilisation personnelle libre
✅ Modifications autorisées
✅ Usage commercial autorisé SI redistribution des sources
❌ Appropriation commerciale fermée interdite

### Contributeurs

- **[@Renouveaux]** - Créateur et mainteneur principal

## 🙏 Remerciements

- Communauté **ESPHome** pour l'excellent framework
- Projet **Home Assistant** pour l'écosystème
- Communauté **maker** pour l'inspiration

---

<div align="center">

**⭐ Si ce projet vous est utile, n'hésitez pas à lui donner une étoile !**

Made with ❤️ by the open-source community

</div>