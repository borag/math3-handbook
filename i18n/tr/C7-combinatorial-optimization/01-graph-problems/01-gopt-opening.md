---
title: Sekiz kasaba, beş soru
source: content/C7-combinatorial-optimization/01-graph-problems/01-gopt-opening.md
source_hash: "8a01fa29"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sorular

@fig:gopt-opening içindeki haritayı alın. On iki yolunun kilometre olarak uzunlukları şunlardır.

| yol | km | yol | km | yol | km |
| --- | --- | --- | --- | --- | --- |
| BE | 4 | EH | 4 | CF | 5 |
| BH | 4 | AB | 5 | AH | 5 |
| DE | 4 | BC | 5 | AC | 6 |
| DG | 4 | CD | 5 | FG | 6 |

Bir planlamacının beş sorusu şunlardır. Okumayı sürdürmeden önce ilk üçünü kâğıt kalemle deneyin.

1. *Rota.* A'dan G'ye en kısa rota nedir?
2. *Ağ.* Yolların yeni bir kaplamaya ihtiyacı vardır ve bir kilometrenin maliyeti bir birimdir. Hangi yol kümesi bütün kasabaları en küçük maliyetle bağlar?
3. *Çiftler.* Kasabalar dört çift oluşturur ve bir çiftteki iki kasabanın okulları birbirini ziyaret eder. Hangi eşleştirmenin toplam uzaklığı en küçüktür?
4. *Tur.* Bir minibüs bir kasabadan yola çıkar, öbür kasabaların her birini bir kez ziyaret eder ve eve döner. Hangi tur en kısadır?
5. *Bölme.* Kasabalar iki grup oluşturur ve grupların arasındaki yollarla ikinci bir şirket ilgilenir. Bu yolların toplam uzunluğu en çok kaç olabilir?

Soru 3 ve 4, aralarında yol olmayanlar dâhil, herhangi iki kasabanın uzaklığını kullanır. Uzaklık, yollar üzerindeki en kısa rotanın uzunluğudur (@def:gra-shortest-weight). Örneğin B ile C arasında 5 km'lik bir yol vardır; B ile G'nin uzaklığı ise B, E, D ve G üzerinden 12'dir.

| | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | 5 | 6 | 11 | 9 | 11 | 15 | 5 |
| B | | 5 | 8 | 4 | 10 | 12 | 4 |
| C | | | 5 | 9 | 5 | 9 | 9 |
| D | | | | 4 | 10 | 4 | 8 |
| E | | | | | 14 | 8 | 4 |
| F | | | | | | 6 | 14 |
| G | | | | | | | 12 |

## Cevaplar

@fig:gopt-five-answers her soru için bir en iyi cevap gösterir. Bunları Kısım 1.9'un programı eksiksiz aramayla bulur. İlk üçünün birkaç satıra sığan bir ispatı vardır.

::: figure fig:gopt-five-answers {fig=c7-gopt-five-answers width=0.95}
Harita üzerinde beş cevap. A'dan G'ye en kısa bir rota 15 km'dir. En ucuz bir ağ 31 km'dir. En iyi bir eşleştirme 18 km'dir. En kısa bir tur 38 km'dir. En iyi bölmede kare olarak çizilen C, E, G ve H kasabaları bir taraftadır ve taraflar arasındaki yolların toplamı 48 km'dir.
:::

*Rota.* A, C, D, G rotası $6 + 5 + 4 = 15$ km'dir. Bir rota G'ye girmek için DG yolunu ya da FG yolunu kullanır. Birinci durumda A'dan D'ye, ikinci durumda A'dan F'ye giden bir rotası da vardır. Tabloya göre ikisi de en az 11 km'dir, dolayısıyla toplam en az $\min(11 + 4, 11 + 6) = 15$'tir.

*Ağ.* En ucuz bir ağda döngü yoktur, çünkü bir döngünün bir yolunu dışarıda bırakabilirsiniz ve bütün kasabalar bağlı kalır. Sekiz kasaba üzerindeki bağlantılı bir ağın en az 7 yolu vardır. 4 km'lik beş yol BEH üçgenini içerir, dolayısıyla ağda bunların en çok dördü bulunur. Öbür yollar en az 5 km'dir. Demek ki maliyet en az $4 \cdot 4 + 3 \cdot 5 = 31$'dir. BE, BH, DE, DG, AB, BC ve CF yollarının maliyeti budur.

*Çiftler.* Hiçbir uzaklık 4'ten küçük değildir ve A'dan ve F'den bütün uzaklıklar en az 5'tir. A ile F iki ayrı çiftteyse toplam en az $5 + 5 + 4 + 4 = 18$'dir. Birbirinin eşiyseler toplam en az $11 + 3 \cdot 4 = 23$'tür. AB, CF, DG ve EH çiftlerinin toplamı 18'dir; AH, BE, CF ve DG çiftlerininki de öyledir.

Tur ve bölme için burada böyle kısa bir ispatımız yoktur. A, B, C, F, G, D, E, H turu 38 km'dir. Program, bunun 2520 turun tamamı arasındaki en kısa üç turdan biri olduğunu söyler. Bir tarafta C, E, G ve H'nin bulunduğu bölmede, bütün yolların toplam 57 km'sinin 48 km'si taraflar arasındadır; öbür bölmelerin her birinde bu en çok 47 km'dir.

## Çok sayıda aday

Her sorunun kaç adayı vardır? Program, A'dan G'ye hiçbir kasabayı iki kez ziyaret etmeyen 18 rota ve bütün kasabaları bağlayan 814 yol kümesi sayar. Çiftler için A'nın 7 olası eşi vardır. Kalan ilk kasabanın 5, sonrakinin 3 olası eşi vardır ve son iki kasaba bir çift oluşturur. Demek ki $7 \cdot 5 \cdot 3 = 105$ eşleştirme vardır. Bölmeler için A birinci grupta kalır ve öbür kasabaların her birinin iki seçeneği vardır, dolayısıyla $2^7 = 128$ bölme vardır.

A'dan başlayan bir tur öbür yedi kasabayı $7! = 5040$ sıradan biriyle ziyaret eder. Bir sıra ile tersi aynı turu verir, dolayısıyla $5040 / 2 = 2520$ tur vardır. $n \ge 3$ kasaba için $(n-1)!/2$ tur vardır. Otuz kasaba için bu sayı şudur:
$$
\frac{29!}{2} > 4.4 \cdot 10^{30} .
$$
Her saniye $10^9$ tur deneyen bir bilgisayarın bunlar için $10^{14}$ yıldan fazla zamana ihtiyacı vardır.

Demek ki aday sayısının sonlu olması henüz bir yöntem değildir. Beş sorunun üçünün hızlı bir algoritması vardır. Rota için Dijkstra algoritması (@alg:dijkstra), ağ için Kruskal algoritması (@alg:kruskal) vardır. Çiftler için Edmonds'un bir algoritması vardır; bu, Bölüm 5'in konusudur. Tur ve bölme için hızlı bir algoritma bilinmiyor. İki problem de [[np-hard|NP-zor]]dur. Tur için bu, @cor:ckl-tsp sonucudur. Bölme için Karp'ın sonuçlarından biridir [@karp1972; @garey1979] ve bu bölümdeki hiçbir ispat onu kullanmaz.

::: pitfall pit:gopt-finite (Benzer sorular, farklı zorluk)
En büyük bölme zor bir problemdir. Negatif olmayan uzunluklar için, boş olmayan iki gruba ayıran *en küçük* bölmenin hızlı bir algoritması vardır ve Bölüm 4 bir tane verir. A'dan G'ye en kısa yol kolaydır, iki kasaba arasındaki en uzun yol ise NP-zordur.
:::

::: check chk:gopt-opening
1. DG yolu kapatılıyor. Şimdi en ucuz bir ağın maliyeti nedir?
2. Yedi kasaba için neden hiç eşleştirme yoktur?
3. Beş kasaba için kaç tur vardır? Dört kasaba A, B, C ve D için turları listeleyin.
:::
