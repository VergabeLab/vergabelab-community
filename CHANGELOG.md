---
title: "Changelog"
version: "0.2.0"
last_reviewed: "2026-06-18"
status: "initial"
language: "de-DE"
type: "changelog"
license: "CC-BY-4.0"
repository_area: "."
spdx_file_copyright_text: "2026 Okan Doğan"
spdx_license_identifier: "CC-BY-4.0"
---

<!--
SPDX-FileCopyrightText: 2026 Okan Doğan
SPDX-License-Identifier: CC-BY-4.0
-->

# Changelog

Dieses Changelog dokumentiert die veröffentlichten Repository-Stände der VergabeLab Community.

Die Versionsnummern dieses Changelogs beziehen sich auf das gesamte Repository. Die `version`-Felder im YAML-Frontmatter einzelner Dateien bezeichnen dagegen die jeweilige Dateiversion.

## [Unreleased]

Noch keine Einträge.

## [0.1.0] - 2026-06-18

### Added

- Erster formal versionierter Basisstand der VergabeLab Community mit offenen KI-Bausteinen, Wissensmaterialien, Templates und Evaluationsmaterialien für das öffentliche Beschaffungswesen.
- Governance-, Beitrags- und Lizenzierungsgrundlagen mit `CONTRIBUTING.md`, DCO-Regeln und technischer DCO-Prüfung, CC BY 4.0 für Textartefakte, vorgesehener EUPL 1.2 für späteres Tooling sowie SPDX- und Metadaten-Policy.
- Versionierungs- und Release-Policy zur Trennung von Repository-, Datei- und möglichen späteren Modulversionen.
- Modul `markterkundung-it-beschaffung` mit Systemprompt, zwei Wissensbausteinen sowie einem Template für Anschreiben und Fragenkatalog.
- Fiktive Testakte `M-IT-01` mit Input-Aktenstücken, Testprompts, Erwartungshorizont, Goldstandard-Outputschema, Scoring Rubric, Auswertungshinweisen und Ergebnisvorlage.
- Dokumentierter explorativer Testlauf zu `M-IT-01`; der Lauf ist wegen aktivierter Websuche ausdrücklich als methodisch begrenzt gekennzeichnet.
- Modul `leistungsbeschreibung-it-beschaffung` mit Systemprompt und strukturierter Vorlage für IT-Leistungsbeschreibungen.
- Fiktive Fortsetzungs-Testakte `LB-IT-01` mit Input-Dateien, Testprompts, Erwartungshorizont, Scoring Rubric, Auswertungshinweisen und Ergebnisvorlage. Für diese Testakte liegt im Release noch kein dokumentierter Ergebnislauf vor.
- Guides zu GitHub-Grundlagen, Lizenzfragen und der VergabeLab-Modulstruktur.
- Experimentelle statische Leseschnittstelle unter `api.vergabelab.de`; sie ist keine versionierte Produkt-API und enthält keine Zusage dauerhafter Verfügbarkeit oder Abwärtskompatibilität.
