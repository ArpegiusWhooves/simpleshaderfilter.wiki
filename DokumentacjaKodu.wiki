#summary Dokumentacja implementacji.


= Funkcjonalne przedstawienie kodu =

== Opis klas ==

Implementacja filtru zawiera się w 5 klasach:

 # DistanceShader w pliku nagłówkowym `DistanceShader.hpp`
 # ScanLiner w pliku nagłówkowym `Scanliner.hpp`
 # ShaderEngine w pliku nagłówkowym `ShaderEngine.hpp`
 # ShaderProcesor w pliku nagłówkowym `ShaderProcesor.hpp`
 # XyDistanceShader w pliku nagłówkowym `XYDistanceShader.hpp`

===Przykład wykorzystania===


Potrzebujemy następujących nagłówków:
{{{
#include <allegro.h>
#include <boost/smart_ptr.hpp>
#include "ShaderEngine.hpp"
#include "DistanceShader.hpp"
 }}}
 
Deklarujemy zmienne i wczytujemy obrazek:
{{{
boost::shared_ptr<BITMAP> obraz = boost::shared_ptr<BITMAP>(load_bitmap("obrazek1.tga",NULL), &destroy_bitmap);
boost::shared_ptr<BITMAP> obraz_wynikowy;
}}}
Zmienna typu `boost::shared_ptr<BITMAP>` sama zaopiekuje się wskaźnikiem do BITMAP i wywoła funkcję destroy_bitmap gdy już nie będzie potrzebna.

Następnie deklarujemy obiekt trzymający filtry i przypisujemy mu filtr DistanceShader dla parametrów 0xFFFFFF (kolor biały) oraz 5.0f (moc filtru, 5 punktów spadku przezroczystości na 1 pixel odległości):
{{{
ShaderEngine filter = DistanceShader(0xFFFFFF,5.0f);
}}}

Uruchamiamy filtr dla obrazków:
{{{
filter(obraz , obraz_wynikowy);
}}}

Możemy teraz zapisać wynikowy obiekt:
{{{
save_bitmap("obrazek_wynik.tga",obraz_wynikowy.get(),NULL);
}}}

== Opis implementacji ==

Całość algorytmu podzielona jest na dwie części.
Drugą część stanowi algorytm obliczania wartości koloru i przezroczystości dla każdego piksla na podstawie argumentów zachowanych podczas przechodzenia przez poprzedni piksel w linijce oraz w kolumnie. 
Przykładowa implementacja znajduje się w klasie DistanceShader, która będzie opisana później. Obiekt tej klasy będzie nazywany dalej shaderem. 

Klasa obiektu shadera ma definiować:
 * funkcję eachpixel implementującą ów algorytm
 * informacje o typie przechowywanego argumentu TArgument
 * informacje o dostępie do poprzednich argumentów backbuf

Pierwszą część natomiast stanowi algorytm wywoływania funkcji z drugiej części dla każdego  piksla zapamiętując informacje o argumentach z poprzednich przejść, przechodząc przez każdy piksel w odpowiednim kierunku.

Implementacja algorytmu części pierwszej nazywana potem procesorem znajduje się w generycznej klasie [ScanLiner Scanliner]
posiadająca parametr `TShader` (dla typu generycznego) w postaci klasy implementującej drugą część algorytmu. Klasa ta deklaruje składową `shader` o typie `TShader`, czyli przechowuje obiekt implementacji drugiej części algorytmu.  Klasa [ScanLiner Scanliner] dziedziczy po klasie ShaderProcesor funkcję run wykonującą odpowiedni algorytm. Z braku czasu niepowstały inne implementacje tej części algorytmu.

Konstruktor klasy ScanLiner wymaga podania obiektu klasy parametru generycznego TShader.
{{{
ShaderProcesor procesor = Scanliner(DistanceShader(0xFFFFFF,5.0f));
procesor.run(obraz_przetwazany,obraz_wynikowy);
}}}

Algorytm zawarty w procedurze run funkcji Scanliner działa w następujący sposób:
 # odczytuje z obiektu shadera informacje o kierunku działania zawartej w składowej dir
 # wywołuje dla każdego kierunku (zawartej typie wyliczeniowym TDirection) [DokumentacjaAlgorytmu algorytm "rozprowadzania"]

Algorytm "rozprowadzania" dla każdego kierunku zawarty jest w metodach:
 * process_downright
 * process_topleft
 * process_leftdown
 * process_righttop

Każdy z nich ma podobną zasadę działania różniącą się tylko kolejnością linii i wierszy oraz kierunkiem ich przechodzenia:
 # pobierz typ argumentu dla funcji eachpixel z parametru generycznego, o identyfikatorze kwalifikowanym TShader::TArgument
 # pobierz ilość argumentów do jakiej shader prubuje się dostać wstecz, umieszczonej w nazwie shader.backbuf
 # utwórz tablicę argumentów o wielkości ilości pikseli w linijki, bądź kolumnie obrazka,  plus wartości zapisaną w shader.backbuf
 # dla każdej linijki/kolumny 
   * dla każdej kolumny/linijki
     * wywołuj metodę `eachpixel` z obiektu shader z parametrem wskaźnika argumentu odpowiadającego aktualnego miejsca w kolumnie/linijce, oraz koloru z aktualnego miejsca w obrazie źródłowym
     * zapisuje zwrócony kolor w aktualnym miejscu obrazu wynikowego
 # zwolnij tablicę argumentu

Aktualny wskaźnik argumentu przekazany do metody `eachpixel` wskazuje na piksel z przejścia przez piksel z poprzedniej linijki/kolumny. Aby dostać się do argumentu odpowiadającego pikselowi z poprzedniej kolumny należy odjąć od wskaźnika argumentu wartość 1. Należy nadpisać w aktualnej pozycji wskaźnika argument wartości odpowiadające aktualnemu pikselowi. Pokazuje to rysunek 6.

||[http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/linijka.png]||
||_Rys.6 Przesuwanie linijki skanowania. [http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/linijka.svg svg]_ ||

DistanceShader oraz XYDistanceShader jest przykładem implementacji drugiej część algorytmu.

DistanceShader definiuje strukturę TArgument o składowych:
  * maxa - ostatnia maksymalna wartości przezroczystości odczytana z przejść przez wcześniejsze piksele
  * dy - odległość y od ostatniej maksymalnej wartości przezroczystości
  * dx - odleglość x od ostatniej maksymalnej wartości przezroczystości

Oprócz tego DistanceShader definiuje konkretyzowany typ generyczny `Scanliner<DistanceShader>` jako TShaderProcesor, wykorzystywany przez kontener na filtry     o nazwie ShaderEngine.

Podczas przechodzenia przez kolejne, czyli kolejnych wywoływaniach metody `eachpixel`,  piksele wybierana jest wartość ostatniej maksymalnej wartości przezroczystości z piksli z poprzedniej kolumny oraz linijki, która jest zapisywana ze zmianą odległości w aktualnej pozycji piksla. 

Następnie wyliczany jest kolor na podstawie odległości oraz zwracany z metody tylko w tedy kiedy jest większy od znajdującej się w obrazie wynikowym aktualnej wartości przezroczystości, po czym zapisywany jest w obrazie wynikowym.
