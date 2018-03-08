#summary Opis działania filtru.

Filtr ma na celu przekształcenie obrazka w taki sposób aby jego przezroczyste miejsca zostały wypełnione poświatą pojawiającą sie na krawędziach nieprzezroczystych miejsc obrazka. W implementacji poświata jest rysowana na osobnym obrazku dzięki czemu można ją przekształcać w innych programach. Żeby uzyskać efekt poświaty należy najpierw narysować obraz zawierający poświatę a następnie obrazek pierwotny.

Poświata jest jednolitego koloru, jednak jej przezroczystość jest zależna od odległości od najbliższego nieprzezroczystego piksla. W zależności od sposobu obliczania odległości można uzyskać różne efekty. W programie są wykorzystywane dwa wzory: na odległość euklidesową [http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/distance.png] wykorzystywany przez DistanceShader oraz na odległość miejską `max(dx,dy)` wykorzystywany przez XYDistanceShader.

||[http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/odleglosc.png]||
||_Rys.1 Pomiar odległości. [http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/odleglosc.svg svg]_ ||

Ponieważ obliczanie dla każdego piksla odległości od każdego innego piksla miało by niesamowicie dużą złożoność obliczeniową (rzędu x^2^`*`y^2^), dla programu został wymyślony specjalny algorytm.

== Opis zastosowanego algorytmu ==

Algorytm bazuje na przechodzeniu każdej po każdej linii pionowej i poziomej w dwóch różnych kierunkach. Daje to możliwość "rozprowadzenia" informacji o odległości. Rozprowadzanie wykonujemy w 4 kierunkach: z lewa w górę, z góry w prawo, z prawa na dół oraz z dołu w lewo. Rozprowadzanie polega na przechodzeniu informacji o mniemanym najbliższym punkcie w ustalonym kierunku tak jak pokazano na _Rys.2_.

||[http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/upleft.png]||
||_Rys.2 Skanowanie jednoprzebiegowe w górę w lewo. [http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/upleft.svg svg]_ ||

Podczas przechodzenia wybierana i zapisywana jest odległość `dx` i `dy` od bliższego punktu przy jej zwiększeniu odpowiedniej współrzędnej. I tak np jeżeli pobieramy wartość z dolnego pikla zwiększamy wartość `dy` o 1, a jeżeli w prawego piksla to zwiększamy wartość `dx` o 1. W praktyce stosujemy wartość zmiennoprzecinkową. Przykład dla wielu pokolorowanych piksli pokazuje _Rys.3_ i _Rys.4_.

||[http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/lewodul.png]||[http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/dulprawo.png]||
||_Rys.3 Pierwsze przejście w lewo w dół. [http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/lewodul.svg svg]_ || _Rys.4 Drugie przejście w dół w prawo. [http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/dulprawo.svg svg]_ ||

Podczas następnego przechodzenia po obrazku do obrazka wynikowego zapisywane są tylko wartości dla odległości mniejszych niż podczas pierwszego przechodzenia, dlatego wybierana jest mniejsza odległość, co pokazuje _Rys.5_.

||[http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/twopass.png]||
||_Rys.5 Nałożenie dwóch przejść. [http://simpleshaderfilter.googlecode.com/svn/wiki/grafika/twopass.svg svg]_ ||

Kolejne dwa przejścia utworzą pełny obraz, wybierając najmniejsze odległości.
== Złożoność obliczeniowa algorytmu ==
Algorytm działa ze złożonością liniową w zależności od ilości piksli w obrazku, czyli `O(x*y)`, gdzie x i y to szerokość i wysokość obrazka.