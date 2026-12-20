---
title: Notlar
source: content/S15-polynomials-and-quadratic-equations/03-polynomial-arithmetic/notes.md
source_hash: "5efd174e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Uzun süre cebir sözcüklerle yazıldı. Bağdat'ta dokuzuncu yüzyılın ilk yarısında yaşayan Harezmî, $x^2 + 10x = 39$ için “bir kare ve on kök otuz dokuza eşittir” yazdı [@oconnor1999a]. Sözcüklerle yazıldığında 4. ya da 5. dereceden bir polinomu okumak zordur, çarpmak ise daha da zordur. Fransız hukukçu François Viète 1591'de, harflerin sayıların yerine geçtiği bir kitap yazdı: bilinmeyen sayılar için ünlü harfleri, bilinen sayılar için ünsüz harfleri kullandı [@oconnor2000a]. Katsayılar için harfler kullanılınca, $ax^2 + bx + c$ örneğindeki gibi, aynı türden bütün polinomlar için tek seferde bir kural söylenebilir.

Yukarıya yazılan üs daha sonra geldi. René Descartes 1637 tarihli Géométrie adlı kitabında $x^3$ ve $x^4$ yazdı, ama $x^2$ yerine çoğu zaman $xx$ yazdı ve ondan sonra gelen pek çok yazar da aynısını yaptı [@cajori1928]. Descartes ayrıca bilinmeyenler için son harfleri $x$, $y$, $z$, bilinen sayılar için ilk harfleri $a$, $b$, $c$ kullanma alışkanlığını başlattı [@cajori1928].

Kısım 2'deki hızlı değer hesaplama yolu, Horner şeması, adını 1819'dan başlayarak İngiltere'de bu konuda makaleler yayımlayan William Horner'dan alır. İtalya'da Paolo Ruffini yöntemi ondan önce bulmuştu ve Çin'de Zhu Shijie onu on üçüncü yüzyılda ele almıştı [@oconnor2005h].

“Polinom” sözcüğü “binom” (iki terimli) sözcüğü örnek alınarak yapıldı: bi (“iki”) yerine Yunanca poly (“çok”) kondu. Viète sözcüğü zaten kullanıyordu ve İngilizcede bilinen ilk kullanımı 1674'tendir [@miller2026p]. Yani binomun iki terimi olduğu gibi, polinom da çok terimli bir ifadedir.

## Buradan nereye

Bölüm 4, $(a + b)^2$ gibi çarpımlar için kısa formüller verir. Bölüm 5 ise çarpmayı geri alır: bir polinomu çarpım olarak yazar. Bölüm 6'da, bir çarpımın ancak bir çarpan 0 olduğunda 0 olması (polinomlar için @cor:poly-product-nonzero ve sayılar için aynı olgu) denklemleri çözmenin ana aracı olur. Bölüm 7'den başlayarak ana konu ikinci dereceden $ax^2 + bx + c$ polinomudur: kökleri, grafiği ve en büyük ya da en küçük değeri.

S17'de polinomlar, doğal sayılar gibi kalanlı olarak bölünür ve kalan teoremi $p(r)$ değerini $x - r$ ile bölmeye bağlar. Sonraki kitaplarda yüksek dereceli polinomlar $\sin x$ ve $e^x$ gibi başka fonksiyonların yerine yaklaşık olarak kullanılır ve Kısım 5'teki basamak değeriyle bağ yeniden karşımıza çıkar: hızlı bilgisayar yöntemleri büyük sayıları polinom olarak çarpar.

## Başka kitaplar

Gelfand ve Shen [@gelfand1993], polinomları @exr:poly-coefficient gibi katsayılar üzerine pek çok problemle işler ve bir çarpımın ızgarasını aynı biçimde açıklar. Rusczyk [@rusczyk2007], polinomlara uzun bir bölüm ayırır ve @exr:poly-even-coefficients yöntemini kullanır. Jacobs [@jacobs1979], polinomları Kısım 4'teki gibi alan modeli ve ızgarayla çarpar. Japonya'daki 9. sınıf kitabı [@kodaira1992b], yılına Bölüm 4'teki özel çarpımlardan önce polinom çarpımlarının açılımıyla başlar.
