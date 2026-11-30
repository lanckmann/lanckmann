# Nassim Boughedaoui

Je travaille sur les plateformes : pipelines de livraison, déploiement sur Linux, observabilité et orchestration d'agents IA pour les opérations TI.

## Contributions à QGIS

QGIS est un système d'information géographique libre, écrit en C++ et en Python. Trois de mes modifications ont été fusionnées dans le projet :

- [Zoom sur une entité par double-clic dans la table d'attributs](https://github.com/qgis/QGIS/pull/62902) (septembre 2025, 8 fichiers)
- [Option pour inclure les attributs « layer » et « path » dans l'outil de fusion de couches vectorielles](https://github.com/qgis/QGIS/pull/59704) (décembre 2024)
- [Police à chasse fixe pour les champs d'expression de la table d'attributs](https://github.com/qgis/QGIS/pull/59139) (novembre 2024)

D'autres propositions ont été discutées en revue sans être fusionnées, entre autres une correction de reprojection entre EPSG:32198 et EPSG:6622 et une file d'attente pour les algorithmes de traitement. Elles sont [toutes visibles ici](https://github.com/qgis/QGIS/pulls?q=is%3Apr+author%3Alanckmann).

## Projets

**[fx-hedging-coverage-monitor](https://github.com/lanckmann/fx-hedging-coverage-monitor)** : suivi de la couverture de change d'une trésorerie. Chaque opération est inscrite dans un journal chaîné par empreintes, et l'état se reconstruit en rejouant ce journal. FastAPI, React, 68 tests, image Docker, Terraform pour Azure. Se lance en local avec `make`.

**[drone-detection-simulator](https://github.com/lanckmann/drone-detection-simulator)** : banc d'essai d'une chaîne de détection de drones, de six capteurs simulés jusqu'au suivi et à la classification. Une version web (React, TypeScript) et une version console (C++17). Simulation rejouable à graine fixe, 49 tests, et un README qui dit ce que le modèle ne fait pas.

**[agentic-commerce](https://github.com/lanckmann/agentic-commerce)** : serveur MCP qui permet à un agent IA d'acheter dans une boutique Shopify. À regarder surtout pour ce qui entoure le code : neuf workflows GitHub Actions (CI, déploiement en staging avec retour arrière automatique, promotion en production avec approbation, sauvegardes, tests de charge), instrumentation OpenTelemetry, tableaux de bord et alertes Grafana versionnés, procédures de restauration écrites.

## Outils

Python, TypeScript, C++ · Linux, Podman, Docker, systemd · GitLab CI/CD, GitHub Actions, Azure DevOps · Terraform, AWS · PostgreSQL · LangGraph, FastAPI · OpenTelemetry
