# Rytm czasu

Planowanie w rozmowie z Claude, w którym dzień wynika z tego, dokąd zmierzasz, a nie z nastroju albo presji.

**Dla kogo:** dla osób, które zaczynają dużo rzeczy i mało kończą, albo robią dużo, ale nie zawsze to, co ważne. Nie trzeba programować ani mieć żadnej aplikacji poza Claude. Wszystko jest po polsku.

**Co dostajesz:** Claude, który pyta, pomaga wybrać i zapisuje ustalenia w krótkich notatkach. Pierwszy plan tygodnia zajmuje około 15 minut.

Używam tej metody na co dzień w bardziej rozbudowanej, osobistej wersji. To jej wariant bez moich danych i narzędzi.

## Instalacja

To plugin, czyli dodatek do Claude. Według [pomocy Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude) pluginy działają na wszystkich planach.

### W przeglądarce albo aplikacji Claude

1. Otwórz **Customize** w menu po lewej, potem zakładkę **Plugins**.
2. Kliknij **Add**, potem **Add marketplace**, i wybierz dodawanie z repozytorium.
3. Wpisz `kdudzik/rytm-czasu`. To adres tej strony na GitHubie.
4. W zakładce **Discover** wybierz **Rytm czasu** i kliknij **Add** (czasem **Install**).

Żeby sprawdzić, czy działa, wpisz `/` w nowej rozmowie. Na liście powinny być `tydzien`, `dzien` i pozostałe. Jeśli nie widzisz **Plugins**, zajrzyj do [pomocy Claude](https://support.claude.com/en/articles/13837440-use-plugins-in-claude): nazwy w menu czasem się zmieniają, a w koncie firmowym pluginy może ograniczać administrator.

### W Claude Code

Claude Code to wersja Claude dla programistów. Wpisz po kolei:

```
/plugin marketplace add kdudzik/rytm-czasu
/plugin install rytm-czasu@rytm-czasu
```

## Pierwsze 15 minut

Zacznij nową rozmowę i napisz:

> zaplanujmy tydzień, krótko

Claude zapyta, co się ostatnio wydarzyło, jak się masz i co ma się ruszyć. Na końcu dostaniesz taką notatkę:

> **Temat tygodnia:** sprawdzić, czy kurs jest potrzebny
>
> **Kurs dla maturzystów**
> - ruch: rozmowa z trzema maturzystami
> - minimum: jedna rozmowa
>
> **Ogródek przy szkole**
> - w tym tygodniu nic
>
> **Odpoczynek:** sobota rano, basen z synem

**Ruch** to jedna rzecz, która naprawdę posunie projekt. **Minimum** to tyle, ile wystarczy, gdy tydzień się posypie.

[Cała rozmowa, z której powstał podobny plan](plugins/rytm-czasu/skills/tydzien/references/przyklad.md) (osoba jest wymyślona).

Wolisz zacząć od czegoś innego? Napisz „od czego zacząć planowanie?”, a Claude pomoże wybrać.

## Metoda

Planowanie ma pięć warstw. Nie musisz wypełniać wszystkich, a zacząć możesz od dowolnej.

| Warstwa | Kiedy | Pytanie | Co napisać |
| --- | --- | --- | --- |
| **Kierunek** | rzadko | Dokąd i po co? | „spiszmy moją wizję” |
| **Rok** | raz w roku | Co ten rok zmienił? | „podsumujmy rok” |
| **12 tygodni** (iteracja) | co kwartał | Co wybieram, a z czego rezygnuję? | „zaplanujmy 12 tygodni” |
| **Tydzień** | co tydzień | Jaki ruch jest teraz najważniejszy? | „zaplanujmy tydzień” |
| **Dzień** | gdy potrzebny | Co jedno dzisiaj? | „co dziś najważniejsze?” |

Każda warstwa korzysta z tego, co ustaliła wyższa. **Gdy któraś przestaje działać, wracam poziom wyżej**, zamiast dokręcać plan:

- dni są ciągle nierealne → problem jest w tygodniu,
- tygodnie mijają bez postępu → problem jest w wyborze projektów,
- projekty przestały mieć znaczenie → czas zajrzeć do kierunku.

### Zasady

- **Kierunek jest stały, wykonanie elastyczne.** Zły tydzień to za mało, żeby go zmieniać.
- **12 tygodni służy wybieraniu.** Zwykle mieszczą się dwa–trzy projekty. Jeśli coś wchodzi, coś innego wypada.
- **Dzień ma jedną najważniejszą rzecz.**
- **Rezygnacja z projektu jest częścią systemu.** Odpoczynek też się planuje.
- **Niezrobiona lista mówi o planie, nie o człowieku.**
- **Claude proponuje, człowiek decyduje.** Claude zbiera fakty i pyta, ale nie wybiera projektów, nie wystawia ocen i nie pisze za nikogo wizji.

## Gdzie są notatki

- **Gdy Claude ma dostęp do folderu na Twoim komputerze**, zapisuje notatki w folderze `rytm-czasu`. To zwykłe pliki tekstowe, które otworzysz w dowolnym edytorze.
- **Gdy nie ma dostępu**, jak zwykle w przeglądarce, pokaże na końcu gotową notatkę. Skopiuj ją i zachowaj, a następnym razem wklej na początku rozmowy. Dzięki temu Claude będzie wiedzieć, na czym skończyliście.

Kalendarz i lista zadań przyspieszają pracę, ale nie są potrzebne. Możesz wkleić zrzut ekranu albo odpowiadać z pamięci.

**O prywatności:** takie rozmowy bywają bardzo osobiste. Wszystko, co napiszesz, trafia do Claude, tak jak w każdej innej rozmowie. Zapisanych notatek nie trzymaj w miejscu dostępnym publicznie. Ja nie mam do nich dostępu.

## Mój setup i Twoja wersja

Moja wersja jest połączona z narzędziami, których używam. Tam, gdzie musiałem coś wyciąć, zostawiłem w treści pluginu ślad:

> **U autora:** zadania leżą w aplikacji, podzielone według horyzontu.
> **U Ciebie:** dowolna lista albo odpowiedź z pamięci.

Na stronie [Mój setup](moj-setup.md) zebrałem wszystkie te miejsca: co mam u siebie, do czego służy i czym można to zastąpić.

Instrukcje dla Claude to zwykły tekst. Leżą w folderze [`skills`](plugins/rytm-czasu/skills), po jednej na warstwę plus `start`, i można je przerabiać.

## Pytania i uwagi

Coś nie działa albo jest niejasne? [Napisz tutaj](https://github.com/kdudzik/rytm-czasu/issues) (potrzebne jest konto na GitHubie).

## Inspiracje

- [Dominik Juszczyk i Intencjonalnie](https://github.com/dominikjuszczyknpp/intencjonalnie-plugins). Jego publiczne pluginy zachęciły mnie do podzielenia się własnymi. Warto do nich zajrzeć, zwłaszcza jeśli szukasz samego przeglądu tygodnia albo planu 12 tygodni w Excelu.
- „12-tygodniowy rok” Briana P. Morana i Michaela Lenningtona: książka o tym, żeby traktować kwartał jak osobny rok.

## Licencja

[MIT](LICENSE): możesz używać, zmieniać i udostępniać dalej. Autor: Krzysztof Dudzik-Górnicki.
