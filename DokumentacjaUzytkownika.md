#summary Podręcznik użytkownika

= Instalacja i uruchomienie =

[http://simpleshaderfilter.googlecode.com/files/projeket.zip Spakowane archiwum] z projektem z sekcji [http://code.google.com/p/simpleshaderfilter/downloads/list download] należy rozpakować do dowolnego folderu.

W archiwum znajdują się pliki wymagane do poprawnego działania projektu:
 * plik wykonywany programu exe
 * plik `run.cfg` zawierający linie poleceń dla programu
 * pliki bibliotek `alleg42.dll` `libpng13.dll` `zlib1.dll`
 * dodatkowe obrazki wykorzystywane przez program

Alternatywną wersję programu można można także pobrać z [http://simpleshaderfilter.googlecode.com/svn/trunk/filter0.0/bin/ repozytorium SVN].

Pliki powinny znajdować w jednym folderze, uruchamiamy program wykonywany.

Program otworzy dwa okna, konsolę informującą o wykonywanych poleceniach oraz podgląd obrazków.
Po wybraniu okna podglądu należy nacisnąć spację aby program wczytał oraz wykonał plik poleceń `run.cfg`.

Program należy zakończyć naciskając ESC albo zamykając okno podglądu.

= Wymagania systemowe =

 * system Windows (możliwość kompilacji na inne systemy np Linux)
 * co najmniej 10MB wolnej pamięci systemowej (w zależności od wielkości obrazków)
 * procesor minimum 500Mhz z obsługą MMX
 * rozdzielczość minimum 800x600 z 16/24bit głębią kolorów


= Konfiguracja pliku poleceń =

Plik run.cfg został podzielony na linie. Pojedyncza linia w pliku oznacza polecenie dla programu. Linia zaczynają się od znaku # jest ignorowana chyba że poprzednie polecenie nie zostało dokończone. 

== Lista dostępnych poleń ==
Duże i małe litery mają znaczenie.
Meta nazwy w `<nawiasach skośnych>` oznaczają konkretny ciąg znaków bez spacji i innych odstępów.
W programie istnieje nazwa zmiennej `screen` reprezentujący aktualnie wyświetlany podgląd.

=== load ===
Wczytywanie pliku graficznego do programu.
{{{
  load <nazwa_pliku> <nazwa_zmiennej>
}}}
 * `<nazwa_pliku>` ścieżka oraz nazwa pliku do wczytania
 * `<nazwa_zmiennej>` w programie zostanie utworzona zmienna do której zostanie przyporządkowany dany obraz
przykład:
{{{
  load literki.png literki
}}}

=== save ===
Zapisywanie pliku graficznego do programu.
{{{
  save <nazwa_zmiennej> <nazwa_pliku> 
}}}
 * `<nazwa_pliku>` ścieżka oraz nazwa pliku do wczytania
 * `<nazwa_zmiennej>` w programie zostanie utworzona zmienna do której zostanie przyporządkowany dany obraz 
przykład:
{{{
  save literki literki.png
}}}

=== !DistanceShader ===
Polecenie to uruchamia filtr podświetlania, tworzy on efekt w postaci poświaty wokół nieprzezroczystych miejsc obrazka wejściowego. Kolor obrazka wynikowego zawsze pozostaje ten sam. Aby uzyskać efekt należy dany obrazek wyrysować funcją blit na innym obrazku lub zapisać do formatu obsługującego 32bitowy plik z kanałem alpha (png,tga).
{{{
  DistanceShader <nazwa_zmiennej_źródło> <nazwa_zmiennej_docelowej> <moc> <kolor>
}}}
 * `<nazwa_zmiennej_źródło>` obraz używany do przekształcenia, powinien posiadać kanał alpha
 * `<nazwa_zmiennej_docelowej>` obraz na którym zostanie wyrysowany efekt, w przypadku podania nie istniejacej nazwy zostanie utworzona nowa o takim samym rozmiarze co wejściowa
 * `<moc>`  liczba z przecinkiem(kropką) z przedziału od 0.1 do 256.0, oznacza jak szybko kolor będzie zanikać
 * `<kolor>` kolor RGB zapisany w systemie szesnastkowym (0-F), po 2 liczby na każdy kolor (czerwony, zielony, niebieski) 
przykład:
{{{
  DistanceShader literki literki literki_glow 80CCF0
}}}

=== XYDistanceShader ===
Polecenie to uruchamia filtr podświetlania, tworzy on efekt w postaci poświaty wokół nieprzezroczystych miejsc obrazka wejściowego. Kolor obrazka wynikowego zawsze pozostaje ten sam. Aby uzyskać efekt należy dany obrazek wyrysować funcją blit na innym obrazku lub zapisać do formatu obsługującego 32bitowy plik z kanałem alpha (png,tga).
{{{
  XYDistanceShader <nazwa_zmiennej_źródło> <nazwa_zmiennej_docelowej> <kolor>
}}}
 * `<nazwa_zmiennej_źródło>` obraz używany do przekształcenia, powinien posiadać kanał alpha
 * `<nazwa_zmiennej_docelowej>` obraz na którym zostanie wyrysowany efekt, w przypadku podania nie istniejacej nazwy zostanie utworzona nowa o takim samym rozmiarze co wejściowa
 * `<moc>`  liczba z przecinkiem(kropką) z przedziału od 0.1 do 256.0, oznacza jak szybko kolor będzie zanikać
 * `<kolor>` kolor RGB zapisany w systemie szesnastkowym (0-F), po 2 liczby na każdy kolor (czerwony, zielony, niebieski) 
przykład:
{{{
  XYDistanceShader literki literki literki_glow 80FFC0
}}}

=== blit ===
Rysowanie z przezroczystością.
{{{
  blit <nazwa_zmiennej_źródło> <nazwa_zmiennej_docelowej> 
}}}
 * `<nazwa_zmiennej_źródło>` obraz rysowany
 * `<nazwa_zmiennej_docelowej>` obraz po którym rysujemy
przykład:
{{{
  blit literki screen
}}}

=== draw ===
Rysowanie bez przezroczystości.
{{{
  draw <nazwa_zmiennej_źródło> <nazwa_zmiennej_docelowej> 
}}}
 * `<nazwa_zmiennej_źródło>` obraz rysowany
 * `<nazwa_zmiennej_docelowej>` obraz po którym rysujemy
przykład:
{{{
  draw literki screen
}}}

=== clear ===
Rysowanie bez przezroczystości.
{{{
  draw <nazwa_zmiennej> <kolor>
}}}
 * `<nazwa_zmiennej>` czyszczony obraz 
 * `<kolor>` kolor RGB zapisany w systemie szesnastkowym (0-F), po 2 liczby na każdy kolor (czerwony, zielony, niebieski) 
przykład:
{{{
  draw literki screen
}}}

=== pause ===
Powoduje oczekiwanie programu na wciśnięcie spacji.
{{{
  pause 
}}}

=== solid,writealpha,add,alpha ===
Ustawia jak biblioteka allegro ma rysować funcją blit.
{{{
  solid
  draw literki screen
  writealpha
  draw literki_alpha literki
  add
  draw literki screen
  alpha
  draw literki screen
}}}

= przykład =
Jeżeli nie posiadamy obrazków 32bit z kanałem alpha możemy utworzyć taki posiadając 2 bitmapy z których jedna jako skala szarości określać będzie przezroczystość.
{{{
#wczytywanie 2 bitmap
load literki_alpha.bmp kanalalpha
load literki.bmp literki
#naryswanie pierwszej na kanał alpha drógiej
writealpha
blit kanalalpha literki
#zapis do pliku
solid
save literki literki.png
#uruchom filtr
DistanceShader literki literki_glow 10. FFFFFF
#wyczyśc ekran i wyrysuj
clear screen FFFFFF
alpha
blit literki screen

}}}