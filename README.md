# Projekt: Aplikacja webowa w technologii ASP.NET Core MVC

| Termin oddania (bez przedłużania) | Waga projektu | Technologia | 
| ----- | ----- | ----- | 
| 22.01.2027  23:00 | 50% | ASP.NET Core MVC (.NET 8 / .NET 9 / .NET 10) | 

## Wprowadzenie i struktura zadania

Celem projektu jest praktyczne opanowanie wzorca architektonicznego **Model-View-Controller (MVC)** w ekosystemie .NET oraz stworzenie kompletnej aplikacji webowej z dostępem do relacyjnej bazy danych (Entity Framework Core).

Zadanie składa się z **dwóch obowiązkowych części**:

1. **Część 1 (Wdrożenie – Tutorial):** Samodzielne przerobienie oficjalnego samouczka Microsoftu w celu poznania struktury projektu, routingu, pracy z EF Core oraz widokami Razor.

2. **Część 2 (Projekt autorski):** Zaprojektowanie i zaimplementowanie własnej aplikacji webowej na dowolnie wybrany temat, spełniającej szczegółowe wymagania techniczne opisane poniżej.

> **Uwaga dotycząca technologii:** Projekt należy realizować w aktualnej wersji **ASP.NET Core MVC** (zalecane .NET 8 LTS lub nowsze). Starsze rozwiązania (ASP.NET MVC 5 / .NET Framework) nie są zalecane ze względu na przestarzałe narzędzia i brak wsparcia wieloplatformowego.

## Część 1: Przerobienie oficjalnego tutorialu (Warunek dopuszczenia)

Przed przystąpieniem do pisania własnej aplikacji należy wykonać oficjalny samouczek Microsoftu dotyczący tworzenia aplikacji *MvcMovie*:

* **Tutorial:** [Get started with ASP.NET Core MVC (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/start-mvc)

### Zakres do zrealizowania w ramach Części 1:

* Utworzenie projektu typu *ASP.NET Core Web App (Model-View-Controller)*.

* Zrozumienie mechanizmu działania kontrolerów, akcji oraz routingu.

* Praca z silnikami widoków Razor (`Views`) oraz przekazywanie danych (`ViewData`, silnie typowane modele).

* Wygenerowanie bazy danych przy użyciu **Entity Framework Core** (podejście *Code First*, migracje `Add-Migration`, `Update-Database`).

* Dodanie walidacji danych oraz wyszukiwania/filtrowania rekordów.

*Kod z Części 1 stanowi bazę wiedzy do Części 2. W repozytorium lub podczas obrony projektu prowadzący może zweryfikować znajomość mechanizmów zaprezentowanych w samouczku.*

## Część 2: Projekt autorski – Aplikacja realizująca CRUD

Na podstawie wiedzy zdobytej w Części 1 należy zaprojektować i wykonać własną aplikację webową na **dowolny temat** (np. system rezerwacji wizyt, biblioteka, wypożyczalnia sprzętu, dziennik treningowy, katalog gier/filmów, system zgłoszeń serwisowych).

Aplikacja musi wykorzystywać bazę danych SQL (np. SQLite lub SQL Server LocalDB) zarządzaną przez **Entity Framework Core** oraz spełniać poniższe wymagania punktowane w skali 100%.

### 1. Modele i Baza Danych (35%)

* **Relacja jeden-do-wielu (10%):**

  * Projekt musi zawierać **minimum dwie tabele (encje)** połączone relacją **jeden-do-wielu (`1:N`)** (np. *Kategoria* $\rightarrow$ *Produkty*, *Autor* $\rightarrow$ *Książki*, *Dział* $\rightarrow$ *Pracownicy*).

  * Wymagana jest poprawna implementacja kluczy obcych, właściwości nawigacyjnych (`virtual` / kolekcje) oraz konfiguracja więzów integralności danych (np. zachowanie przy usuwaniu kaskadowym lub jego blokada za pomocą Fluent API / atrybutów).

* **Walidacja danych po stronie serwera i klienta (15%):**

  * **Standardowe atrybuty ograniczeń (5%):** Wykorzystanie wbudowanych atrybutów z przestrzeni nazw `System.ComponentModel.DataAnnotations` (np. `[Required]`, `[StringLength]`, `[Range]`, `[RegularExpression]`, `[EmailAddress]`).

  * **Własny walidator (10%):** Definicja oraz praktyczne zastosowanie **co najmniej jednego własnego atrybutu walidacji** (klasa dziedzicząca po `ValidationAttribute`, implementująca logikę w metodzie `IsValid`, np. sprawdzająca poprawność numeru PESEL, zakazująca daty z przeszłości lub weryfikująca unikalność/format specyficzny dla domeny aplikacji).

* **Atrybuty wspomagające wyświetlanie w widokach (10%):**

  * Zastosowanie atrybutów sterujących generowaniem formularzy i etykiet w widokach, takich jak `[Display(Name = "...")]`, `[DataType(...)]`, `[DisplayFormat(...)]`, `[ScaffoldColumn(false)]` czy `[HiddenInput]`.

### 2. Kontrolery, Logika i Bezpieczeństwo (30%)

* **Autentykacja i Autoryzacja / Role (15%):**

  * Wdrożenie mechanizmu rejestracji i logowania użytkowników (np. za pomocą **ASP.NET Core Identity**).

  * Zdefiniowanie w systemie **co najmniej dwóch ról** (np. `Admin` oraz `User`).

  * Powiązanie uprawnień zalogowanych użytkowników z akcjami kontrolerów za pomocą atrybutów `[Authorize]` oraz `[Authorize(Roles = "...")]` (np. zwykły użytkownik może przeglądać dane i dodawać własne wpisy, natomiast edycja kategorii lub usuwanie rekordów jest zarezerwowane wyłącznie dla roli `Admin`).

  * Automatyczne utworzenie konta administratora oraz ról przy starcie aplikacji (*Data Seeding*).

* **Własne zapytania LINQ (15%):**

  * Wykorzystanie w akcjach kontrolerów **własnych, nietrywialnych zapytań LINQ** (wykraczających poza standardowy kod wygenerowany przez *Scaffolding*).

  * Przykłady wymaganych operacji: zaawansowane filtrowanie po wielu kryteriach, sortowanie dynamiczne, grupowanie (`GroupBy`), agregacje (`Count`, `Sum`, `Average`), łączenie danych z tabel powiązanych (`Include` / `ThenInclude`) lub projekcja do dedykowanych klas `ViewModel`.

### 3. Widoki i Warstwa Prezentacji (35%)

Warstwę prezentacji należy przygotować z wykorzystaniem silnika **Razor** (`.cshtml`) – dopuszczalne jest również osadzenie komponentów Blazor.

* **Dwa widoki napisane całkowicie ręcznie – inne niż standardowy CRUD (10%):**

  * Aplikacja musi zawierać minimum dwa widoki stworzone od zera (bez użycia automatycznego generatora CRUD), prezentujące zagregowane informacje, statystyki, dashboard użytkownika, raport lub widok master-detail łączący dane z obu tabel.

* **Helpery HTML / Tag Helpery (15%):**

  * Poprawne wykorzystanie wbudowanych Tag Helperów (np. `asp-for`, `asp-action`, `asp-controller`, `asp-validation-for`) lub HTML Helperów.

  * **Definicja i użycie dwóch własnych Helperów (Tag Helperów lub HTML Helperów) o nietrywialnej funkcjonalności** – np. helper generujący kolorową odznakę statusu w zależności od wartości modelu, komponent paginacji, pasek postępu lub własny element karty produktu (proste opakowanie pojedynczego tagu HTML nie będzie uznawane za nietrywialne).

* **Dwa własne layouty stron (10%):**

  * Przygotowanie i zastosowanie w aplikacji **co najmniej dwóch różnych szablonów układu strony** (plików `_Layout.cshtml`), np. osobny układ dla części publicznej/użytkownika oraz osobny układ (z innym menu nawigacyjnym i kolorystyką) dla panelu administracyjnego.

## Wymagania organizacyjne i sposób oddania

1. **Prezentacja i obrona na zajęciach (Warunek uzyskania punktów):**

   * Projekt należy **osobiście zaprezentować podczas zajęć** w wyznaczonym terminie oraz **odpowiedzieć na pytania prowadzącego** dotyczące działania aplikacji i napisanego kodu.

   * Punkty za poszczególne elementy projektu (modele, kontrolery, widoki) są przyznawane **wyłącznie po pozytywnej weryfikacji** danego fragmentu podczas obrony – brak umiejętności wyjaśnienia sposobu działania przedstawionego kodu skutkuje nieuznaniem danej części.

2. **Repozytorium kodu:** Projekt należy umieścić w repozytorium Git (np. GitHub / GitLab). Historia commitów powinna odzwierciedlać stopniowy postęp prac nad aplikacją.

3. **Dane testowe (Seeding):** Baza danych powinna być automatycznie inicjalizowana przykładowymi danymi przy pierwszym uruchomieniu aplikacji (w tym kontami testowymi z różnymi rolami, np. `admin@test.pl` / `user@test.pl`, wraz z podaniem haseł w pliku `README.md`).

4. **Dokumentacja (`README.md`):** W głównym katalogu projektu musi znajdować się plik `README.md` zawierający:

   * Krótki opis tematyki aplikacji i diagram/opis relacji między tabelami.

   * Dane logowania do kont testowych (rola Administratora i Użytkownika).

   * Wskazanie plików, w których zaimplementowano: własny walidator, własne helpery, dwa layouty oraz zaawansowane zapytania LINQ.

## Aktualne materiały pomocnicze (ASP.NET Core MVC)

* **Podstawy i tutorial startowy:** [Get started with ASP.NET Core MVC (Microsoft Learn)](https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/start-mvc)

* **Przegląd architektury MVC w .NET Core:** [Overview of ASP.NET Core MVC](https://learn.microsoft.com/en-us/aspnet/core/mvc/overview)

* **Relacje i Entity Framework Core:** [EF Core Relationships](https://learn.microsoft.com/en-us/ef/core/modeling/relationships)

* **Walidacja modeli i własne walidatory:** [Model validation in ASP.NET Core MVC](https://learn.microsoft.com/en-us/aspnet/core/mvc/models/validation)

* **Tworzenie własnych Tag Helperów:** [Author Tag Helpers in ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/mvc/views/tag-helpers/authoring)

* **Autentykacja i role (ASP.NET Core Identity):** [Introduction to Identity on ASP.NET Core](https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity)
