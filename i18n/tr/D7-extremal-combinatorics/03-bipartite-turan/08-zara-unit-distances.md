---
title: Birim uzaklıklar
source: content/D7-extremal-combinatorics/03-bipartite-turan/08-zara-unit-distances.md
source_hash: "f364bf98"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1946'da P. Erdős, düzlemin $n$ noktası arasında 1 uzaklığının ne kadar sık görülebileceğini sordu [@erdos1946]. Bu, bir çizge hakkında bir sorudur.

::: definition def:zara-unit-graph (Birim uzaklık çizgesi)
$P$, düzlemde noktalardan oluşan sonlu bir küme olsun. Köşe kümesi $P$ olan ve iki noktanın, uzaklıkları kesin olarak 1 ise komşu olduğu çizgeye $P$'nin **birim uzaklık çizgesi** (unit distance graph) denir. Bu çizgenin ayrıt sayısı için $u(P)$ yazarız; $n$ noktalı bir $P$ kümesi için $u(P)$'nin en büyük değerini de $u(n)$ ile gösteririz.
:::

1 sayısının özel bir rolü yoktur: düzlemi ölçekleyebiliriz, bu yüzden her sabit uzaklık aynı $u(n)$ fonksiyonunu verir.

::: example ex:zara-unit-grid (Bir ızgara ve bir altıgen)
$x, y \in \{0, 1, 2, 3, 4\}$ olmak üzere 25 $(x, y)$ noktasının 1 uzaklığında $2 \cdot 5 \cdot 4 = 40$ ikilisi vardır. $\sqrt 5$ uzaklığı daha iyidir. Bu uzaklık $(1, 2)$, $(2, 1)$, $(1, -2)$, $(2, -1)$ vektörlerine ve bunların ters vektörlerine aittir. Bu dört yönün her biri $4 \cdot 3 = 12$ ikili verir, hepsi birlikte $48$ eder. $1/\sqrt 5$ ile ölçekledikten sonra $u(25) \ge 48$ elde ederiz.

Kenarı 1 olan bir düzgün altıgenin köşeleri ve merkezi 7 noktadır. Altı kenarın ve merkeze giden altı doğru parçasının uzunluğu 1'dir, dolayısıyla $u(7) \ge 12$ olur.
:::

Yarıçapı 1 olan iki farklı çemberin en çok iki ortak noktası vardır. Çemberler hakkındaki bu olgu, yasak bir alt çizgeye dönüşür.

::: proposition prop:zara-unit (İlk sınır)
Bir birim uzaklık çizgesi $K_{2,3}$ içermez ve her $n \ge 1$ için $u(n) \le n^{3/2}$ olur.
:::

::: proof
$a \ne b$ noktalarının her ikisinin de $x$, $y$, $z$ gibi üç noktaya uzaklığının 1 olduğunu varsayalım. O zaman $x, y, z$ noktaları, $a$ ve $b$ merkezli, yarıçapı 1 olan çemberlerin her ikisinin de üzerindedir. Farklı çemberlerin en çok iki ortak noktası vardır, bu yüzden bu olanaksızdır. @thm:tur-kst gereğince, $s = 2$ ve $t = 3$ alınırsa şu elde edilir:
$$ u(n) \le \operatorname{ex}(n, K_{2,3}) \le \frac{\sqrt 2}{2} \, n^{3/2} + \frac{n}{2} . $$
$n \ge 3$ için $\frac{1}{2} \le \left(1 - \frac{\sqrt 2}{2}\right) \sqrt n$ olur, çünkü $0.29 \cdot 1.73 > 0.5$. Dolayısıyla sağ taraf en çok $n^{3/2}$'dir. $n = 1$ ve $n = 2$ için iddia $0 \le 1$ ve $1 \le 2^{3/2}$ demektir.
:::

Uzayda aynı fikir bir nokta fazlasıyla işler. $a, b, c$ gibi üç nokta ile $x, y, z$ gibi üç nokta arasındaki dokuz uzaklığın hepsi birden 1'e eşit olamaz. $a, b, c$ bir doğru üzerindeyse, $x$ merkezli, yarıçapı 1 olan bir küre bu doğruyu üç noktada keser, bu da olanaksızdır. Aksi hâlde $x$, $y$, $z$ noktaları, $abc$ çemberinin merkezinden geçen ve çemberin düzlemine dik olan doğru üzerindedir ve $a$ merkezli küre bu doğruyu en çok iki noktada keser. Dolayısıyla uzaydaki bir birim uzaklık çizgesi $K_{3,3}$ içermez ve en çok bir sabit çarpı $n^{5/3}$ ayrıtı vardır. 4 boyutta yöntem çöker ve 1 uzaklığında yaklaşık $n^2/4$ ikilisi olan nokta kümeleri vardır (@exr:zara-unit-four-thirds).

## Daha iyi bir üs

$K_{2,3}$ çizgesi tek engel değildir. Noktalar ve çemberler düzlemdedir ve çember yayları birçok kesişme olmadan çizilemez. J. Spencer, E. Szemerédi ve W. T. Trotter $u(n) \le c \, n^{4/3}$ olduğunu ispatladı [@spencerszemeredi1984]. L. A. Székely, [[crossing-number|kesişme sayısı]] kavramından yola çıkan kısa bir ispat buldu [@szekely1997]. Ana adım @exr:altr-unit-circles alıştırmasındadır, @exr:zara-unit-four-thirds alıştırması ise 5 sabitiyle bir ispat ister.

Yalnızca yasak $K_{2,3}$'ü kullanan bir ispat $\frac{3}{2}$'nin altında bir üs veremez. Kutupluluk çizgesi $C_4$ içermez, dolayısıyla $K_{2,3}$ de içermez ve yaklaşık $\frac{1}{2} n^{3/2}$ ayrıtı vardır. Bu yüzden büyük $n$ için bir birim uzaklık çizgesi değildir.

## Erdős'ün sanısı ve 2026'nın iddiaları

Alttan sınır için Erdős, @ex:zara-unit-grid örneğindeki gibi, bir kare ızgara ve birçok vektör için görülen bir uzaklık kullandı. Bir $c > 0$ sabiti ve bütün büyük $n$ için $u(n) \ge n^{1 + c/\log\log n}$ elde etti. Üs 1'e yakınsar ve Erdős $u(n) \le n^{1 + o(1)}$ olduğu sanısını ortaya attı. Seksen yıl boyunca daha iyi bir alt sınır bilinmiyordu.

2026'da birkaç ön baskı yeni sınırlar iddia etti. Bu bölüm yazıldığında bunların hiçbiri hakem değerlendirmesinden geçmemişti, bu yüzden onları iddia olarak kaydediyoruz ve buradaki hiçbir ispat onları kullanmaz.

- 20 Mayıs 2026'da OpenAI, sabit bir $\delta > 0$ ve sonsuz sayıda $n$ için 1 uzaklığında en az $n^{1 + \delta}$ ikilisi olan bir inşa duyurdu [@openai2026d]. Bu, sanının yanlış olduğunu gösterirdi. Dokuz matematikçinin aynı günkü ön baskısı bu inşayı açıklar ve sadeleştirir [@alonbloom2026].
- W. Sawin, yine 20 Mayıs 2026 tarihli bir ön baskıda, istenildiği kadar büyük $n$ için $n^{1.014}$'ten fazla ikili iddia eder [@sawin2026].
- 23 Eylül 2026'da OpenAI, hesaplamadığı sabit bir $\varepsilon > 0$ için $u(n) \le c \, n^{4/3 - \varepsilon}$ üst sınırını iddia eden bir ön baskı yayımladı [@openai2026c].

Demek ki ispatlanmış sınırlar $n^{1 + c/\log\log n}$ ve bir sabit çarpı $n^{4/3}$'tür, iddialar da bu aralığın içindedir.

::: check chk:zara-unit-distances
1. @ex:zara-unit-grid örneğindeki 25 noktalı ızgarada 5 uzaklığındaki ikililerin sayısını hesaplayın.
2. $K_{2,2}$ içeren bir birim uzaklık çizgesi bulun.
3. $K_4$ çizgesi neden bir birim uzaklık çizgesi değildir? @prop:zara-unit bunu gösterir mi?
:::
