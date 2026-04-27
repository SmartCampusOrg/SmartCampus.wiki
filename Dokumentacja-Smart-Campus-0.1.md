# Dokumentacja projektu Smart Campus - wprowadzenie
Na tej stronie znajduje się dokumentacja do projektu Smart Campus.

Ostatnia aktualizacja: 27.04.2026

# Redaktorzy dokumentacji
* @Bartlas05

# Technologie
## React

<img width="64" height="64" alt="React logo" src="https://github.com/user-attachments/assets/2849785d-f089-4f36-94d9-f37c442cb827" />

[Strona React](https://react.dev/)

### Zastosowanie w projekcie

W projekcie wykorzystano bibliotekę React do budowy nowoczesnego i dynamicznego interfejsu użytkownika.

React umożliwia tworzenie aplikacji w oparciu o komponenty, co pozwala na podział interfejsu na mniejsze, niezależne części. Dzięki temu kod jest bardziej czytelny, łatwiejszy w utrzymaniu oraz prostszy do rozwijania w przyszłości.

### W projekcie React odpowiada za:

* renderowanie widoków aplikacji (np. podstrony, komponenty UI),
* zarządzanie stanem aplikacji (np. dane użytkownika, interakcje),
* obsługę dynamicznych zmian bez przeładowania strony (SPA),
* integrację z innymi modułami aplikacji (np. API, logika biznesowa).

Dzięki zastosowaniu Reacta aplikacja działa płynnie, a interakcje użytkownika są szybkie i responsywne.

## Vite

<img width="64" height="64" alt="Vite logo" src="https://github.com/user-attachments/assets/07f20746-d79b-4ac3-a6f2-df9f55d0370a" />

[Strona Vite](https://vite.dev/)

### Zastosowanie w projekcie
W projekcie Smart Campus wykorzystano narzędzie Vite jako główne środowisko do budowania i uruchamiania aplikacji frontendowej.

Vite to nowoczesny bundler i dev server, który znacząco przyspiesza pracę nad aplikacją dzięki natychmiastowemu uruchamianiu projektu oraz bardzo szybkiemu odświeżaniu zmian w kodzie (Hot Module Replacement).

### Dlaczego Vite?

**Wybór Vite wynika z kilku kluczowych zalet:**

* Błyskawiczne uruchamianie projektu – brak długiego buildowania na start
* Hot Reload (HMR) – zmiany w kodzie widoczne od razu bez przeładowania strony
* Lekka i szybka konfiguracja – mniej „kombinowania” niż przy starszych narzędziach
* Nowoczesne podejście – wykorzystuje natywne moduły ES (ESM)

**W Smart Campus Vite odpowiada za:**

* uruchamianie lokalnego środowiska developerskiego
* bundlowanie plików aplikacji (JS, CSS, assets)
* optymalizację kodu do wersji produkcyjnej
* obsługę frameworka React

# Templatka Release

Przy wepełnianiu [Release](https://github.com/SmartCampusOrg/SmartCampus/releases) korzystamy z następującej templatki:
>---
># Smart Campus vX.Y.Z 
>![Version](https://img.shields.io/badge/Wersja-vX.Y.Z-blue) ![Channel](https://img.shields.io/badge/Kanał-stable/beta-green) ![Release Date](https://img.shields.io/badge/Data_wydania------lightgrey)
>---
>
>## Co nowego
>
>- Pierwsza zamiana
>
>---

## Kod templatki
```md
# Smart Campus vX.Y.Z 
![Version](https://img.shields.io/badge/Wersja-vX.Y.Z-blue) ![Channel](https://img.shields.io/badge/Kanał-stable/beta-green) ![Release Date](https://img.shields.io/badge/Data_wydania------lightgrey)
---

## Co nowego

- pierwsza zmiana
```

# 🚩 Font Awesome

W projekcie Smart Campus korzystamy z [Font Awesome](https://fontawesome.com/)

## Instalowanie pakietów w projekcie przez NPM

1. Otwórz w terminalu folder, w którym znajduje się projekt.
2. Wpisz następujące polecenie, aby zainstalować wszystkie wymagane zależności Font Awesome:

```bash
npm install @fortawesome/fontawesome-svg-core @fortawesome/free-solid-svg-icons @fortawesome/free-regular-svg-icons @fortawesome/free-brands-svg-icons @fortawesome/react-fontawesome
```
* **fontawesome-svg-core** → silnik
* **free-*-svg-icons** → paczki ikon
* **react-fontawesome** → komponent React

3. Import ikon

```jsx
import { faUser } from '@fortawesome/free-solid-svg-icons'
```

4. Użycie w komponencie React

```jsx
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome'
import { faUser } from '@fortawesome/free-solid-svg-icons'

function App() {
  return (
    <div>
      <FontAwesomeIcon icon={faUser} />
    </div>
  )
}
```

## Dodawanie ikonek do projektu

W pliku __src/global/icons/index.js__ znajduje się logika odpowiedzialna za re-importowanie ikonek z innych plików z folderu icons i eksportowanie ich do projektu. 

Zawartość pliku:

```js
import { faUser, faDog } from '@fortawesome/free-solid-svg-icons'
import { faTwitter } from '@fortawesome/free-brands-svg-icons'

export {
  faUser,
  faDog,
  faTwitter
}
```
## Używanie pojedyńczo eksportowanych ikonek

Importowanie ikon w komponencie

```js
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome'
import { faUser, faDog, faTwitter } from '../global/icons'
```

Użycie ich na stronie:

```jsx
function Panel() {
  return (
    <div>
      <FontAwesomeIcon icon={faUser} className="icon" spin />

      <FontAwesomeIcon
        icon={faDog}
        style={{ color: "rgb(177, 151, 252)" }}
        shake
      />

      <FontAwesomeIcon
        icon={faTwitter}
        style={{ color: "rgb(10, 183, 246)" }}
      />
    </div>
  )
}
```

## Importowanie wszystkich ikonek jako obiekt

Import:

```js
import * as Icons from '../global/icons'
```

Użycie:

```js
<FontAwesomeIcon icon={Icons.faUser} />
<FontAwesomeIcon icon={Icons.faDog} />
<FontAwesomeIcon icon={Icons.faTwitter} />
```

---

### Znaczenie pliku index.js w __src/global/icons__

Vite automatycznie załaduje index.js z katalogu icons i re-exportuje wszystko z _fontsAwesomeExport.js_ lub innych plików które będą znajdować się w index.js w folderze _icons_.
