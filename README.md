# Rytm czasu

Metoda planowania, w której dzień wynika z kierunku, a nie z nastroju albo presji. Tutaj w postaci pluginu do Claude: sześciu skilli, które prowadzą rozmowę i zapisują ustalenia w zwykłych plikach.

Używam jej na co dzień w bardziej rozbudowanej, osobistej wersji. To jej wariant bez moich danych i narzędzi. Miejsca, w których u mnie jest coś osobistego, są oznaczone, żeby było widać, co wstawić po swojemu.

## Metoda

| Warstwa | Kiedy | Pytanie | Skill |
| --- | --- | --- | --- |
| **Kierunek** | rzadko | Dokąd i po co? | `kierunek` |
| **Rok** | raz w roku | Co ten rok zmienił? | `rok` |
| **12 tygodni** | co kwartał | Co wybieram, a z czego rezygnuję? | `iteracja` |
| **Tydzień** | co tydzień | Jaki ruch jest teraz najważniejszy? | `tydzien` |
| **Dzień** | gdy potrzebny | Co jedno dzisiaj? | `dzien` |

Szósty skill, `start`, pomaga wybrać pierwszą warstwę.

Każda warstwa korzysta z tego, co ustaliła wyższa. **Gdy któraś przestaje działać, wracam poziom wyżej**, zamiast dokręcać plan:

- dni są ciągle nierealne → problem jest w tygodniu,
- tygodnie mijają bez postępu → problem jest w wyborze projektów,
- projekty przestały mieć znaczenie → czas zajrzeć do kierunku.

### Zasady

- **Kierunek jest stały, wykonanie elastyczne.** Zły tydzień to za mało, żeby zmieniać wizję.
- **12 tygodni służy wybieraniu.** Zwykle mieszczą się dwa–trzy projekty. Jeśli coś wchodzi, coś innego wypada.
- **Każdy projekt ma w tygodniu ruch i minimum** na wypadek, gdyby tydzień się posypał.
- **Dzień ma jedną najważniejszą rzecz.**
- **Rezygnacja z projektu jest częścią systemu.** Odpoczynek też się planuje.
- **Niezrobiona lista mówi o planie, nie o człowieku.**
- **Claude proponuje, człowiek decyduje.** Claude zbiera fakty i pyta, ale nie wybiera projektów, nie wystawia ocen i nie pisze za nikogo wizji.

## Jak to wygląda

```
Ty:     zaplanujmy tydzień, krótko
Claude: Kurs stoi drugi tydzień, a ruchem było „nagrać pierwszą lekcję”.
        To duży krok, gdy nie wiadomo, czy ktoś tego chce. Proponuję temat
        tygodnia: sprawdzić, czy kurs jest potrzebny. Pasuje?
```

[Cały przykład](plugins/rytm-czasu/skills/tydzien/references/przyklad.md) (osoba wymyślona).

## Gdzie kończy się metoda, a zaczyna mój setup

W skillach są takie znaczniki:

> **U autora:** zadania leżą w aplikacji, podzielone według horyzontu.
> **U Ciebie:** dowolna lista albo odpowiedź z pamięci.

Wszystkie miejsca zebrałem w [moj-setup.md](moj-setup.md): co mam u siebie, do czego służy i czym można to zastąpić.

## Instalacja

**Claude Code:**

```
/plugin marketplace add kdudzik/rytm-czasu
/plugin install rytm-czasu@rytm-czasu
```

Potem wystarczy napisać „od czego zacząć planowanie?” albo „zaplanujmy tydzień”.

**Inne aplikacje:** skille to zwykłe pliki tekstowe z folderu [`skills`](plugins/rytm-czasu/skills). Każdy działa osobno, więc można dodać tylko wybrany, jeśli aplikacja obsługuje skille.

Kalendarz i aplikacja do zadań przyspieszają pracę, ale nie są potrzebne. Wystarczy rozmowa.

## Co się zapisuje

```
rytm-czasu/
  kierunek.md
  rok/2026.md
  iteracje/2027-01.md
  tygodnie/2027-W02.md
  dni/2027-01-12.md
```

To pliki Markdown na Twoim dysku. Można je czytać bez Claude, także w Obsidianie. Bez dostępu do dysku Claude pokaże notatkę do skopiowania.

Notatki bywają bardzo osobiste. Ich treść trafia do Claude podczas rozmowy, a folder lepiej trzymać poza publicznym repozytorium.

## Inspiracje

- [Dominik Juszczyk i Intencjonalnie](https://github.com/dominikjuszczyknpp/intencjonalnie-plugins). Jego publiczne pluginy zachęciły mnie do podzielenia się własnymi. Warto do nich zajrzeć, zwłaszcza jeśli szukasz samego przeglądu tygodnia albo planu 12 tygodni w Excelu.
- „12-tygodniowy rok” Briana P. Morana i Michaela Lenningtona: kwartał jako osobny cykl.

## Licencja

[MIT](LICENSE). Przerabiaj po swojemu. Autor: Krzysztof Dudzik-Górnicki.
