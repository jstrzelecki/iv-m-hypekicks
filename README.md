# 👟 HypeKicks - Katalog Limitowanych Sneakerów

Witajcie w projekcie **HypeKicks**! Waszym zadaniem jest stworzenie profesjonalnej aplikacji mobilnej w systemie Android (Kotlin), pełniącej rolę katalogu z najbardziej pożądanymi, limitowanymi butami (streetwear). 

Klient oczekuje płynnego interfejsu, wyszukiwarki na żywo oraz pełnych detali dla każdej pary butów pobieranych bezpośrednio z chmury.

---

## 🛠️ Technologie i Narzędzia
* **Język:** Kotlin
* **Interfejs:** XML + ViewBinding 
* **Baza danych:** Firebase Firestore (chmura NoSQL)
* **Pobieranie zdjęć:** Biblioteka Glide
* **Hosting zdjęć:** [Postimages.org](https://postimages.org/) (darmowy CDN dla Waszych grafik)

---

## 🎯 Wymagania Projektowe (Kryteria Akceptacji MVP)
Aby projekt został zaliczony, aplikacja musi spełniać poniższe warunki:

1. **Baza Firestore:** Minimum 12 par butów w bazie. Każdy dokument musi posiadać pola:
   * `brand` (String) - np. Nike, Yeezy
   * `modelName` (String) - np. Air Jordan 1 Retro
   * `releaseYear` (Number) - np. 2023
   * `resellPrice` (Number) - cena w PLN, np. 4500
   * `imageUrl` (String) - bezpośredni link do obrazka `.jpg`/`.png` (użyjcie Postimages.org)
2. **Ekran Główny (Lista):** Wyświetla siatkę aut (`GridView`). Na kafelku widać okładkę (załadowaną przez Glide), markę i model.
3. **Wyszukiwarka (`SearchView`):** Filtrowanie butów po nazwie modelu "w locie" (bez przeładowywania bazy).
4. **Ekran Szczegółów (`Activity`):** Po kliknięciu w but, otwiera się nowy ekran z przekazanymi danymi (przez `Intent` i `Serializable`). Ekran zawiera wielkie zdjęcie, ładnie sformatowaną cenę, resztę detali i duży przycisk "Wróć".
5. **Czysty powrót:** Po powrocie na listę główną wyszukiwarka ma być wyczyszczona (użyjcie cyklu życia: `onResume()`).

---

## ⚠️ Workflow i Praca w Zespole (Git & GitHub)
Programowanie to gra zespołowa! Pamiętajcie o zasadach panujących w naszym środowisku:
* **Gałąź `main` jest święta!** Znajduje się tam tylko działający kod.
* Nowe funkcje piszecie na osobnych gałęziach (np. `feature/ui-setup`, `feature/firebase-connection`).
* Nie kasujecie gałęzi!
* Łączenie kodu odbywa się **WYŁĄCZNIE** przez Pull Requesty zatwierdzane przez partnera z zespołu.
* Pilnujcie tablicy **Kanban** – nikt nie chce robić dwa razy tego samego zadania!

---

## 🚀 Jak zacząć pracę? (Krok po kroku)

1. **Sklonujcie Repozytorium:** Jeden z Was używa przycisku "Use this template", tworzy repozytorium zespołu i zaprasza partnera. Następnie oboje klonujecie projekt do Android Studio.
2. **Podepnijcie Firebase:** * Zalogujcie się do Google Firebase i stwórzcie nowy projekt.
   * Dodajcie do niego aplikację Android (pamiętajcie o prawidłowym wpisaniu *Package Name* z Waszego kodu!).
   * **UWAGA!** Pobierzcie plik `google-services.json` i wrzućcie go do folderu `app` w Waszym projekcie w Android Studio. Bez tego aplikacja "nie zobaczy" chmury!
3. **Zbudujcie Bazę:** Utwórzcie w Firestore kolekcję `sneakers` i dodajcie swoje dane oraz linki ze zdjęciami.
4. **Zacznijcie Kodować:** Podzielcie się zadaniami (jeden robi UI, drugi logikę lub jeden ekran główny, drugi detale) i ruszajcie do boju!


---
## 🚀 Zaczynamy krok po kroku (zgodnie z SDLC)

1. **Faza 1 & 2 (Planowanie):** Załóżcie repozytorium z szablonu. Rozpiszcie zadania na Kanbanie. Zróbcie szkice ekranów. Zalogujcie się do chmury Firebase, utwórzcie nowy projekt, podepnijcie aplikację Android (pamiętajcie o pobraniu i wklejeniu pliku `google-services.json` do folderu `app`!).
2. **Faza 3 (Implementacja):** Podzielcie się rolami. Zespół A tworzy model `Sneaker.kt` i wrzuca testowe dane do bazy. Zespół B projektuje widoki XML i podpina ViewBinding.
3. **Faza 4 & 5 (Finał):** Połączcie Waszą pracę Pull Requestem, przetestujcie wspólnie działanie wyszukiwarki i ekranu detali. Zgłoście Liderowi (Nauczycielowi) gotowość do odbioru!

Powodzenia! Planujcie mądrze, kodujcie czysto i niech kompilator będzie z Wami! 💻✨
