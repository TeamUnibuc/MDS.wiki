## User Stories - 2p

Avem multe user story-uri, impartite in urmatoarele back-loguri:

* [Backlog-ul de research](https://github.com/TeamUnibuc/MDS/projects/1).
* [Backlog-ul pentru engine](https://github.com/TeamUnibuc/MDS/projects/2).
* [Backlog-ul pentru aplicatia Web](https://github.com/TeamUnibuc/MDS/projects/3).

User-story-urile pot fi vazute si [aici](https://github.com/TeamUnibuc/MDS/wiki/User-Stories).

## Design / Arhitectura / Diagrama UML - 2p

Design-ul se afla la urmatoare pagina de wiki: [Design](https://github.com/TeamUnibuc/MDS/wiki/Design-and-UML-Diagrams).

## Source Control - 2p

PR-urile noastre pot fi vazute [aici](https://github.com/TeamUnibuc/MDS/pulls?q=is%3Apr+).

## Teste automate - 3p

Avem teste unitare [aici](https://github.com/TeamUnibuc/MDS/blob/main/engine/engine_test.py) si [aici](https://github.com/TeamUnibuc/MDS/tree/main/backend/tests).
Workflow-urile de CI se afla [aici](https://github.com/TeamUnibuc/MDS/tree/main/.github/workflows).

## Bug Reporting - 1p

Pe parcursul dezvoltarii aplicatiei, am intampinat mai multe bug-uri.
Doua dintre ele sunt [aici](https://github.com/TeamUnibuc/MDS/issues/89) si [aici](https://github.com/TeamUnibuc/MDS/issues/14).

## Build tool - 1p

Proiectul se bazeaza pe doua build-tooluri:
 * [Yarn + ReactTS](https://github.com/TeamUnibuc/MDS/blob/main/frontend/package.json).
 * [Yarn + NodeJS + TS](https://github.com/TeamUnibuc/MDS/blob/main/backend/package.json).

## Refactoring - 1p

Un PR de refactoring este cel asociat [acestui issue](https://github.com/TeamUnibuc/MDS/issues/72).

## Desing Patterns - 1p

Folosim design-patternul de Proxy si Singleton:
Engine-ul se afla [aici](https://github.com/TeamUnibuc/MDS/blob/main/engine/engine.py), si asteapta comenzi pe un socket.
Din Backend, avem o clasa singleton care ofera un proxy pentru comunicarea cu engine-ul: [aici](https://github.com/TeamUnibuc/MDS/blob/main/backend/src/EngineConnection.ts).