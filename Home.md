Wybrałem opcję **c) OBS Studio – konfiguracja sceny o nazwie Prezentacja-Ext z 3 źródłami obrazu**. Poniżej znajduje się instrukcja w formacie Markdown, gotowa do publikacji w repozytorium GitHub.

---

# Instrukcja konfiguracji sceny "Prezentacja-Ext" w OBS Studio

Niniejsza instrukcja opisuje proces konfiguracji sceny o nazwie **Prezentacja-Ext** w programie OBS Studio, zawierającej trzy źródła obrazu: okno programu Geany, lewy fragment ekranu (Ekran-1/2-L) oraz prawy fragment ekranu (Ekran-1/2-P).

## Wymagania
- Zainstalowany program **OBS Studio** (najnowsza wersja zalecana).
- System operacyjny: Windows, macOS lub Linux.
- Program **Geany** uruchomiony na komputerze.
- Monitor o rozdzielczości umożliwiającej podział ekranu na dwie części.

## Krok 1: Uruchomienie OBS Studio
1. Otwórz OBS Studio.
2. Upewnij się, że masz włączony tryb Studio (domyślny widok z podglądem sceny).

## Krok 2: Tworzenie nowej sceny
1. W panelu **Sceny** (zazwyczaj w lewym dolnym rogu) kliknij przycisk **+**.
2. Nazwij scenę **Prezentacja-Ext** i kliknij **OK**.

## Krok 3: Dodanie źródła – Okno programu Geany
1. W panelu **Źródła** kliknij **+** i wybierz **Przechwytywanie okna**.
2. Nazwij źródło **Geany1** i kliknij **OK**.
3. W oknie ustawień:
   - W polu **Okno** wybierz okno programu Geany (np. `[geany.exe]: Bez tytułu`).
   - Upewnij się, że opcja **Pokaż kursor** jest wyłączona, jeśli nie chcesz przechwytywać kursora.
4. Kliknij **OK**.
5. Dostosuj rozmiar i pozycję okna Geany na podglądzie sceny, przeciągając krawędzie lub przesuwając źródło.

## Krok 4: Dodanie źródła – Lewy fragment ekranu (Ekran-1/2-L)
1. W panelu **Źródła** kliknij **+** i wybierz **Przechwytywanie ekranu** (lub **Przechwytywanie wyświetlacza**, w zależności od systemu).
2. Nazwij źródło **Ekran-1/2-L** i kliknij **OK**.
3. W oknie ustawień wybierz główny monitor (jeśli masz więcej niż jeden).
4. Kliknij **OK**.
5. Kliknij prawym przyciskiem myszy na źródło **Ekran-1/2-L** w panelu Źródła, wybierz **Filtry**.
6. W oknie Filtry kliknij **+**, wybierz **Przycinanie/Wypełnienie**.
7. Nazwij filtr, np. **Przycinanie-Left**, i ustaw:
   - **Prawy**: połowę szerokości ekranu (np. dla rozdzielczości 1920x1080 ustaw 960 pikseli).
8. Kliknij **OK** i zamknij okno Filtry.
9. Dostosuj pozycję źródła na podglądzie sceny.

## Krok 5: Dodanie źródła – Prawy fragment ekranu (Ekran-1/2-P)
1. Powtórz kroki z Krok 4, ale nazwij źródło **Ekran-1/2-P**.
2. W filtrach Przycinanie/Wypełnienie ustaw:
   - **Lewy**: połowę szerokości ekranu (np. 960 pikseli dla 1920x1080).
3. Kliknij **OK** i zamknij okno Filtry.
4. Ustaw źródło na podglądzie sceny obok **Ekran-1/2-L**, aby oba fragmenty tworzyły spójny obraz.

## Krok 6: Testowanie i zapis konfiguracji
1. W podglądzie sceny upewnij się, że:
   - Okno Geany jest widoczne i poprawnie skalowane.
   - Fragmenty ekranu (lewy i prawy) są prawidłowo przycięte i ułożone.
2. Przetestuj scenę, klikając **Rozpocznij nagrywanie** lub **Rozpocznij transmisję** (jeśli skonfigurowano).
3. Zapisz projekt, klikając **Plik > Zapisz**.

## Uwagi
- Jeśli ekran migocze lub źródła nie wyświetlają się poprawnie, sprawdź ustawienia zgodności w OBS Studio (np. tryb przechwytywania).
- W przypadku zmiany rozdzielczości ekranu konieczne może być ponowne dostosowanie filtrów przycinania.
- Upewnij się, że Geany jest otwarty podczas korzystania ze sceny.

## Rozwiązywanie problemów
- **Źródło Geany nie wyświetla się**: Sprawdź, czy Geany jest uruchomiony i czy wybrane okno jest poprawne.
- **Fragmenty ekranu są źle przycięte**: Dostosuj wartości w filtrach Przycinanie/Wypełnienie.
- **OBS Studio działa wolno**: Zmniejsz rozdzielczość wyjściową w ustawieniach wideo.

---

## Publikacja na GitHub
1. Utwórz nowe repozytorium na GitHub, np. `OBS-Presentation-Setup`.
2. Stwórz plik `README.md` i wklej powyższą instrukcję.
3. (Opcjonalnie) Dodaj zrzuty ekranu konfiguracji:
   - Zapisz zrzuty ekranu z OBS Studio (np. podgląd sceny, ustawienia filtrów).
   - Umieść je w folderze `images/` w repozytorium.
   - Dodaj linki w Markdown, np. `![Podgląd sceny](images/scene-preview.png)`.
4. Zatwierdź zmiany (`commit`) i opublikuj repozytorium.

Gotowe! Instrukcja jest czytelna i gotowa do użycia w repozytorium GitHub. Jeśli potrzebujesz dodatkowych modyfikacji lub pomocy z publikacją, daj znać!