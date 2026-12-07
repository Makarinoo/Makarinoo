# Makarin0

Étudiant en Bachelor Cybersécurité à l'EPITA (2025-2028), orienté sécurité des
systèmes d'information.

Je m'intéresse surtout à ce qui se passe quand un système casse : pourquoi il
casse, comment on le remet debout, et comment on aurait pu le voir venir. D'où un
mélange de sécurité offensive web, d'administration Linux et de détection.

**Je recherche une alternance à partir de septembre 2027** (2 semaines en
entreprise / 1 semaine en cours), sur Paris.

---

### En ce moment

- **Lab SOC / Active Directory** — 10 VM sur un cluster Proxmox de deux nœuds : deux
  contrôleurs de domaine, une PKI AD CS, Wazuh, une sonde Suricata + Zeek et TheHive
  alimenté automatiquement. Prochaine étape : un modèle de certificat vulnérable (ESC1),
  son exploitation et sa détection
- **Detection-as-code** — des règles Sigma pour les attaques Active Directory (6 sur 10),
  mappées MITRE ATT&CK et rejouées avec Chainsaw sur de vrais journaux d'attaque Windows ;
  prochaine étape : les tester automatiquement en CI
- **Postes d'analyse isolés** — une sandbox de reverse et un poste forensic Windows, coupés
  du reste du homelab et vérifiés depuis l'hôte
- **Au programme cette année** — reverse engineering, analyse forensique, OSINT,
  réseaux avancés, sécurité des conteneurs

### Ce que j'utilise

**Systèmes** · Linux (Arch, Kali, Debian) · Hyprland · Proxmox VE (cluster, PBS) · KVM/libvirt · Active Directory · OPNsense · nftables · LVM · UEFI/GRUB\
**Détection** · Wazuh · Sysmon · Sigma · Chainsaw · Suricata · Zeek · TheHive/Cortex · MITRE ATT&CK\
**Forensique et reverse** · KAPE · Eric Zimmerman Tools · Volatility 3 · FTK Imager · Ghidra · IDA Free · GDB\
**Offensif** · Burp Suite · tests d'intrusion web (XSS, SQLi, CSRF, path traversal) · attaques Kerberos et AD CS\
**Code** · Python · Bash · PowerShell · C · Java · HTML/CSS/JS · Git · LaTeX

### Quelques dépôts

| Dépôt | Description |
|---|---|
| [soc-ad-lab](https://github.com/Makarinoo/soc-ad-lab) | Lab SOC / Active Directory : attaques Kerberos, détection Wazuh et Suricata/Zeek, TheHive, durcissement |
| [detection-lab](https://github.com/Makarinoo/detection-lab) | Règles Sigma sur des attaques AD, mappées MITRE ATT&CK et testées avec Chainsaw sur des journaux d'attaque réels |
| [dfir-win](https://github.com/Makarinoo/dfir-win) | Poste forensic Windows 11 sur Proxmox, installé sans clic, 66 outils DFIR, réseau isolé |
| [re-sandbox](https://github.com/Makarinoo/re-sandbox) | Sandbox d'analyse de malware sur Proxmox, coupée du réseau local, sortie par VPN avec coupe-circuit |
| [write-ups](https://github.com/Makarinoo/security-writeup) | Rapports d'incidents et notes techniques |
| [lsb-steganography](https://github.com/Makarinoo/lsb-steganography) | Dissimulation de données dans les bits de poids faible d'une image |
| [vigenere](https://github.com/Makarinoo/Chiffrement-Vigenere) | Outil de chiffrement de Vigenère en Python (exercice) |

### Me contacter

[Portfolio](https://makarin0.pages.dev) · [BerizCTF](https://beriz.pages.dev) · [CTFtime](https://ctftime.org/user/277370)
