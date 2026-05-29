# Zadanie 4. Spójność UC ↔ ERD

# a) & b) Identyfikacja 4 niespójności i plan naprawy

## 1. Brak danych uwierzytelniających do logowania

**Opis problemu:** Na diagramie UC istnieje przypadek `UC6["Zaloguj sie"]`, jednak w modelu ERD encja `UZYTKOWNIK` nie posiada atrybutu przechowującego hasło (np. `haslo`), co w praktyce uniemożliwia realizację logowania.

**Przyczyna:** ERD.

**Rozwiązanie:** Dodać atrybut `string haslo` w encji `UZYTKOWNIK`.

## 2. Sieroca encja usterki bez powiązań

**Opis problemu:** Aktor Pracownik posiada przypadek `UC8["Zglos usterke"]`, ale w encji `USTERKA` brakuje kluczy obcych (`id_sali`, `id_uzytkownika`) i zdefiniowanych relacji, przez co nie da się zapisać w bazie, jakiej sali usterka dotyczy ani kto ją zgłosił.

**Przyczyna:** ERD.

**Rozwiązanie:** Dodać klucze obce `id_sali FK` oraz `id_uzytkownika FK` do encji `USTERKA` i dopisać odpowiednie relacje u dołu diagramu.

## 3. "Czarna dziura" procesu zgłaszania usterek

**Opis problemu:** Pracownik może wygenerować w systemie usterkę za pomocą `UC8`, ale na diagramie przypadków użycia żaden aktor (np. Administrator) nie ma przypisanego zadania pozwalającego na ich przeglądanie lub zamykanie.

**Przyczyna:** UC.

**Rozwiązanie:** Dodać przypadek użycia `UC12["Zarzadzaj usterkami"]` i powiązać go z Administratorem.

## 4. Nadmiarowa encja (lub brakujący proces) dotycząca frekwencji

**Opis problemu:** W bazie danych ERD zaprojektowano encję `FREKWENCJA` ze zdefiniowaną relacją do rezerwacji. Na diagramie UC brakuje jednak jakiegokolwiek mechanizmu wprowadzania tych danych przez użytkowników.

**Przyczyna:** Niespójność obu modeli.

**Rozwiązanie:** Zgodnie z wytycznymi, aby nie rozbudowywać niepotrzebnie systemu, należy usunąć encję `FREKWENCJA` oraz powiązaną z nią relację z modelu ERD.

# c) Minimalne poprawki — zaktualizowany kod Mermaid

Poniżej masz gotowy do wklejenia kod, uwzględniający wyłącznie niezbędne poprawki.

## Skorygowany Diagram UC

```mermaid
graph LR
subgraph SYS["System rezerwacji sal"]
UC1["Przejrzyj dostepnosc sal"]
UC2["Zarezerwuj sale"]
UC3["Anuluj rezerwacje"]
UC4["Zatwierdz rezerwacje"]
UC5["Odrzuc rezerwacje"]
UC6["Zaloguj sie"]
UC7["Generuj raport"]
UC8["Zglos usterke"]
UC9["Zarzadzaj salami"]
UC10["Zarzadzaj kontami"]
UC11["Zarzadzaj usterkami"]
end

P["Pracownik"]      --> UC1 & UC2 & UC3 & UC8
M["Menedzer"]       --> UC4 & UC5 & UC7
A["Administrator"]  --> UC9 & UC10 & UC11
M -->|generalizacja| P

UC2 -->|include| UC6
UC3 -->|include| UC6
UC4 -->|include| UC6
UC5 -->|include| UC6
```

## Skorygowany Diagram ERD

```mermaid
erDiagram
UZYTKOWNIK {
    int    id_uzytkownika  PK
    string imie
    string nazwisko
    string email
    string haslo
    string rola
    string status
}
SALA {
    int    id_sali      PK
    string nazwa
    int    pojemnosc
    string typ
}
WYPOSAZENIE {
    int    id_wyposazenia  PK
    int    id_sali         FK
    string nazwa_elementu
    string stan
}
REZERWACJA {
    int      id_rezerwacji        PK
    int      id_uzytkownika       FK
    int      id_sali              FK
    datetime data_od
    datetime data_do
    string   status
    datetime data_zatwierdzenia
    int      id_zatwierdzajacego  FK
}
USTERKA {
    int    id_usterki      PK
    int    id_sali         FK
    int    id_uzytkownika  FK
    string opis
    date   data_zgloszenia
    string priorytet
}

UZYTKOWNIK ||--o{ REZERWACJA  : "sklada"
SALA       ||--o{ REZERWACJA  : "dotyczy"
SALA       ||--o{ WYPOSAZENIE : "posiada"
UZYTKOWNIK ||--o{ REZERWACJA  : "zatwierdza"
SALA       ||--o{ USTERKA     : "ma zgloszona"
UZYTKOWNIK ||--o{ USTERKA     : "zglasza"
```

# d) Dlaczego weryfikacja spójności między modelami jest tak ważna? (Krótkie uzasadnienie)

Weryfikacja spójności modeli jest kluczowa, ponieważ nawet bezbłędny składniowo model izolowany nie gwarantuje poprawnego działania systemu jako całości. Brak spójności między diagramem wymagań (UC) a modelem danych (ERD) prowadzi na etapie implementacji do powstawania tzw. martwego kodu (funkcji, które nie mają dostępu do niezbędnych tabel) lub bezużytecznych struktur w bazie (tabel, których aplikacja nigdy nie odpytuje). Wykrycie tych błędów dopiero podczas programowania zmusza zespół do kosztownych refaktoryzacji, pisania i uruchamiania dodatkowych migracji bazodanowych oraz wymusza zmiany w już zaakceptowanej przez biznes logice działania aplikacji.
