
### Cahier des Charges : Migration vers une Solution Alternative à VMware  

**Contexte :**  
Ce projet s’inscrit dans le cadre d’un travail de fin d’études (TFE) et répond à la demande de l’ entreprise BTv, confrontée à des coûts jugés trop élevé pour maintenir l’utilisation des licences VMware. L’objectif est de concevoir, tester, et déployer une solution alternative qui soit plus économique, stable, et offrant si possible un support technique pour garantir la pérennité et l’exploitation future de l’infrastructure.

En complément, le projet inclut la conceptualisation des serveurs physiques nécessaires, leur installation dans les racks de la salle des serveurs de l’entreprise, et leur configuration pour accueillir la nouvelle infrastructure de virtualisation.

---

### 1. **Objectifs du Projet**  
- **Réduction des coûts :** Identifier une technologie de virtualisation moins coûteuse que VMware, tout en répondant aux besoins de l’entreprise.  
- **Stabilité et performances :** Choisir une solution fiable et performante pour un environnement de production critique. 
- **Dimensionnement matériel :** Conceptualiser et installer des serveurs adaptés aux besoins identifiés lors de l’analyse. 
- **Documentation et transfert de connaissances :** Rédiger un **wiki complet** incluant toutes les configurations, procédures, et bonnes pratiques pour que les équipes internes puissent administrer et maintenir l’infrastructure.  

---

### 2. **Périmètre et Contraintes**  

#### 2.1. **Périmètre inclus :**  
1. **Analyse de l’existant :**  
   - Inventaire de l’infrastructure matérielle et logicielle actuelle.  
   - Cartographie des machines virtuelles, services critiques, dépendances et flux réseau.  

2. **Étude des solutions alternatives :**  
   - Analyse comparative des technologies open source et propriétaires (Proxmox, KVM, OpenStack, Hyper-V, Citrix XenServer, etc.).  
   - Prise en compte des coûts de licences, de maintenance.  
   - Évaluation de la disponibilité d’un support technique ou communautaire.  

3. **Test des solutions présélectionnées :**  
   - Mise en place d’une plateforme pilote pour tester la compatibilité et les performances.  
   - Scénarios de test pour valider la stabilité, la gestion des charges, la simplicité d’administration et la résilience.

4. **Dimensionnement et installation matérielle :**
   - Analyse des besoins en termes de puissance de calcul, de stockage et de connectivité réseau.
   - Sélection des composants matériels (processeurs, mémoire, stockage, cartes réseau).
   - Installation et câblage des serveurs dans les racks de la salle des serveurs de l’entreprise.
   - Configuration initiale des serveurs et intégration dans l’environnement réseau.
  

5. **Mise en production de la solution retenue :**  
   - Déploiement sur l’infrastructure physique existante et/ou nouvellement mise en place.  
   - Configuration réseau et intégration avec les systèmes actuels.  

6. **Migration des machines virtuelles :**  
   - Migration des services critiques et des VM vers la nouvelle solution.  
   - Test des services post-migration pour garantir leur bon fonctionnement.  

7. **Documentation (Wiki) :**  
   - Création d’un **guide complet** pour l’administration et la maintenance :  
     - Installation et configuration de la solution.  
     - Gestion des VM.  
     - Sauvegardes et restaurations.  
     - Procédures de diagnostic et résolution des problèmes.  

#### 2.2. **Contraintes :**  
- **Aucun recours au cloud public.** L’intégralité de l’infrastructure reste hébergée sur site.  
- **Disponibilité continue :** Réduire au minimum les interruptions des services critiques pendant la migration.   
- **Espace et gestion des racks :** Respecter les contraintes physiques (taille, alimentation, refroidissement) de la salle des serveurs.
---

### 3. **Livrables**  

1. **Rapport d’analyse de l’existant et des besoins.**  
2. **Comparatif des solutions alternatives,** avec recommandations basées sur les critères de coût, stabilité, performances, et support.  
3. **Rapport de tests de validation** sur la plateforme pilote.
4. **Plan détaillé du dimensionnement matériel et du choix des serveurs.**  
5. **Environnement de production configuré** avec la nouvelle solution de virtualisation.  
6. **Machines virtuelles migrées** et validées dans la nouvelle infrastructure.  
7. **Wiki technique complet** :  
   - Guide d’installation et configuration.  
   - Documentation des bonnes pratiques d’administration.  
   - Procédures de dépannage.  
   - Processus de mises à jour et de maintenance.  
8. **Synthèse du projet (rapport final)** dans le cadre du TFE.  

---

### 4. **Méthodologie et Étapes du Projet**  

#### **Phase 1 : Analyse et Planification**  
1. Audit de l’infrastructure existante.  
2. Identification des besoins techniques, économiques et organisationnels.  
3. Élaboration d’un calendrier et d’un plan d’action détaillé.  

#### **Phase 2 : Étude et Comparaison des Alternatives**  
1. Établir des critères d’évaluation : coûts, performances, compatibilité, support technique.  
2. Sélectionner les solutions les plus adaptées.  

#### **Phase 3 : Dimensionnement et Installation Matérielle**
1. Dimensionner les serveurs en fonction des charges actuelles et futures :
   - Besoins en CPU, RAM et stockage.
   - Évaluations des configurations RAID pour le stockage.
2.Choisir le matériel compatible avec les solutions retenues.
3. Installer physiquement les serveurs dans les racks.
4. Configurer l’intégration réseau et les alimentations électriques.

#### **Phase 4 : Mise en Place d’une Plateforme Pilote**  
1. Déployer un environnement de test pour chaque solution retenue.  
2. Simuler des charges de travail typiques et évaluer les résultats.  

#### **Phase 5 : Mise en Production et Migration**  
1. Installer et configurer l’environnement définitif.  
2. Migrer progressivement les VM et services, en suivant un plan de migration validé.  

#### **Phase 6 : Documentation et Formation**  
1. Rédiger un wiki technique couvrant l’ensemble des configurations et procédures.  
2. Organiser une session d’introduction pour les équipes internes.  

---

### 5. **Critères de Réussite**  
- **Réduction des coûts :** La solution retenue doit permettre une économie significative par rapport à VMware.  
- **Stabilité et fiabilité :** Les performances doivent être comparables ou supérieures à celles de VMware, sans interruption des services.  
- **Serveurs installés et configurés :** Les nouveaux serveurs doivent répondre aux besoins techniques et être intégrés dans l’infrastructure existante.
- **Documentation claire et complète :** Le wiki doit être accessible et utile pour les équipes internes.  
- **Transfert de compétences :** Les employés doivent être en mesure d’opérer et maintenir la nouvelle infrastructure.  

---

### 6. **Ressources Nécessaires**  

#### **Ressources Techniques :**  
- Serveurs physiques existants et, si requis, matériel complémentaire (processeurs, disques durs, etc.).  
- Accès aux licences d’essai ou gratuites pour les solutions en cours d’évaluation.
- Matériel de montage et outils nécessaires pour l’installation en rack.  

#### **Ressources Humaines :**  
- Mon implication à temps plein.  
- Collaboration avec les équipes internes (administrateurs système/réseau).  

---

### 7. **Conclusion**  
Ce projet constitue une opportunité pour l’entreprise de réduire ses coûts devenu trop exorbitant et est également une opportunité unique pour moi, sachant que je n'aurais potentiellement plus l'occasion de travailler seul sur un projet d'une tel importance et envergure. Ce challenge me permettra d'obtenir de nouvelles compétences techniques, méthodologiques et organisationnelles.  