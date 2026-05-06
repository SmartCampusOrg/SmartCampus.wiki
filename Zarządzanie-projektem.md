# Zarządzanie projektem Smart Campus

Do śledzenia prac używamy **GitHub Projects** w którym zapisujemy każde zadanie, bug lub pomysł który trafia jako Issue lub draft card.

## Zasada działania tablicy [To Do](https://github.com/orgs/SmartCampusOrg/projects/7) w repozytorium [zarzadzanie-projektem](https://github.com/SmartCampusOrg/zarzadzanie-projektem)

<img width="auto" height="auto" alt="github_kanban_polski" src="https://github.com/user-attachments/assets/5a204895-5e99-4ce3-bd26-6ca2ae67aef6" />

## Zasady pracy z tablicą

- **Skrzynka** to bufor bez zobowiązań — wrzucaj wszystko, co przyjdzie do głowy, i triaguj regularnie (np. raz w tygodniu).
- **W trakcie** ma limit WIP: maksymalnie 1–2 karty na osobę. Zanim weźmiesz nowe zadanie, domknij to, co masz otwarte.
- **Do przeglądu** nie blokuje autora — po wystawieniu PR-a możesz przejść do kolejnego zadania.
- Karta trafia do **Gotowe** gdy jest wdrożona na produkcję *lub* świadomie odrzucona (z komentarzem dlaczego).

## Automatyzacje

GitHub Projects pozwala skonfigurować automatyczne przejścia kart:

- PR otwarty → karta przechodzi do **Do przeglądu**
- PR zmergowany → karta przechodzi do **Gotowe**
- Issue zamknięte → karta przechodzi do **Gotowe**

Automatyzacje ustawiasz w ustawieniach projektu: **Project settings → Workflows**.

## Dobre praktyki

- Każda karta w **Do zrobienia** powinna mieć: tytuł opisujący rezultat, krótki opis zadania oraz kryteria akceptacji (Definition of Done).
- Karty w **W trakcie** bez aktywności przez 3+ dni oznaczaj jako zablokowane (label `blocked`) i opisuj przyczynę w komentarzu.
- Triage Skrzynki rób wspólnie podczas spotkania planowania sprintu.
