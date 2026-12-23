---
title: "Karesel kalan kodları"
source: content/D5-coding-theory/06-cyclic-codes/06-cycc-qr.md
source_hash: "ae944ce5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluğu 23 olan Golay kodunun tanımlayıcı kümesi $K_1$'dir ve bu, tam olarak 23 modülünde sıfırdan farklı karelerin kümesidir. Kareler başka asallar için ne verir?

## Bir asal modülünde kareler

$p$, tek sayı olan bir asal olsun. $Q$, $p$ modülünde sıfırdan farklı karelerin kümesi, $N$ de sıfırdan farklı öteki kalanların kümesi olsun. $\mathbb{F}_p^\times$ grubu devirlidir ve mertebesi olan $p - 1$ bir çift sayıdır (@prop:ffld-generators). Kareler, bir üretecin çift sayı kuvvetleridir. Demek ki

- $Q$ ve $N$'nin her birinin $(p - 1)/2$ elemanı vardır;
- $Q$'nun iki elemanının ya da $N$'nin iki elemanının çarpımı $Q$'dadır; birer elemanı $Q$'dan ve $N$'den olan bir çarpım $N$'dedir;
- üretecin $(p - 1)/2$. kuvveti olan $-1$, ancak ve ancak $p \equiv 1 \pmod 4$ ise $Q$'dadır.

İkili bir kod için $2 \in Q$ olması gerekir. Bu ne zaman geçerlidir? $\beta$, $\mathbb{F}_{p^2}$'de mertebesi 8 olan bir eleman olsun. Böyle bir eleman vardır, çünkü 8, $p^2 - 1$'i böler. $\gamma = \beta + \beta^{-1}$ olsun. $\beta^4 = -1$ olduğu için $\beta^2 + \beta^{-2} = \beta^{-2}(\beta^4 + 1) = 0$'dır. Demek ki $\gamma^2 = 2$'dir ve 2, ancak ve ancak $\gamma \in \mathbb{F}_p$, yani $\gamma^p = \gamma$ ise $p$ modülünde bir karedir. Şimdi $\gamma^p = \beta^p + \beta^{-p}$'dir. $p \equiv \pm 1 \pmod 8$ için bu $\gamma$'dır. $p \equiv \pm 3 \pmod 8$ için $\beta^3 + \beta^{-3} = \beta^4 (\beta^{-1} + \beta) = -\gamma \ne \gamma$'dır. Demek ki ancak ve ancak $p \equiv \pm 1 \pmod 8$ ise $2 \in Q$'dur.

## Kodlar

::: definition def:cycc-qr (Karesel kalan kodu)
$p \equiv \pm 1 \pmod 8$ bir asal olsun ve $\alpha$'nın $\mathbb{F}_2$'nin bir genişlemesindeki mertebesi $p$ olsun. Uzunluğu $p$ olan bir ikili **karesel kalan kodu** (quadratic residue code), uzunluğu $p$ olan ve $\alpha$'ya göre tanımlayıcı kümesi $Q$ ya da $N$ olan bir ikili devirli koddur.
:::

::: lean def:cycc-qr
:::

::: proposition prop:cycc-qr-dimension (Boyut ve denklik) {lean="none: rests on thm:cycc-zeros"}
$p \equiv \pm 1 \pmod 8$ bir asal olsun. $Q$ ve $N$ kümeleri, 2'nin $p$ modülündeki siklotomik yan kümelerinin birleşimleridir. Uzunluğu $p$ olan iki karesel kalan kodunun boyutu $(p + 1)/2$'dir; bunlar denktir ve $11 \dots 1$ kelimesini içerir. $\alpha$'nın başka bir seçimi aynı iki kodu verir.
:::

::: proof
$2 \in Q$ olduğu için $2Q$ ve $2N$ çarpımları $Q$ ve $N$'dir. Demek ki ikisi de yan kümelerin birleşimidir ve @thm:cycc-zeros gereğince boyut $p - (p - 1)/2$'dir. $11 \dots 1$ kelimesinin dönüşümü her $j \ne 0$ için 0'dır. $0 \notin Q \cup N$ olduğu için bu kelime iki kodda da bulunur.

$C$'nin tanımlayıcı kümesi $Q$ olsun ve $u \in N$ olsun. Her $i$ konumundaki harfi $ui$ konumuna taşıyın. $c$ kelimesi $c'(x) = \sum_i c_i x^{ui}$'ye dönüşür ve bunun dönüşümü şudur:
$$ C'_j = \sum_i c_i \alpha^{uij} = C_{uj} . $$ {#eq:cycc-multiplier}
$j \in N$ için $uj \in Q$'dur, dolayısıyla $C'_j = 0$'dır. Demek ki $c'$, tanımlayıcı kümesi $N$ olan koddadır. İki kodun boyutu aynıdır, dolayısıyla permütasyon birini ötekinin üzerine gönderir.

$\alpha' = \alpha^u$ ise $\alpha$'ya göre $Q$ olan tanımlayıcı küme, $\alpha'$'ya göre $u^{-1} Q$ olur. Bu da $Q$ ya da $N$'dir.
:::

$p = 7$ için $Q = \{1, 2, 4\} = K_1$'dir ve kodlar iki $[7, 4]$ Hamming kodudur. $p = 23$ için $Q$ kümesi $K_1$'dir (@fig:cycc-qr) ve kodlar, @eq:cycc-golay-g içindeki devirli Golay kodu ile üreteç polinomu bunun katsayıları ters sırada yazılmış hâli olan koddur. $p = 31$ için 2'nin mertebesi 5'tir, dolayısıyla $Q$ üç yan kümenin birleşimidir.

::: figure fig:cycc-qr {fig=d5-cycc-qr width=0.6}
Bir çember üzerinde 23 modülündeki kalanlar. Dolu noktalar sıfırdan farklı 11 karedir ve yol 2 ile çarpar. Yol her kareye uğrar.
:::

## Karekök sınırı

İki kodda da ağırlığı tek sayı olan kelimeler vardır, çünkü $11 \dots 1$'in ağırlığı $p$'dir.

::: theorem thm:cycc-square-root (Karekök sınırı) {lean="none: rests on prop:cycc-qr-dimension"}
$C$, uzunluğu bir $p$ asalı olan ikili bir karesel kalan kodu olsun ve $d$, kod kelimelerinin tek sayı olan ağırlıklarının en küçüğü olsun. O zaman $d^2 \ge p$'dir. $p \equiv 3 \pmod 4$ ise ayrıca $d^2 - d + 1 \ge p$'dir.
:::

::: proof
$C$'nin tanımlayıcı kümesi $Q$ olsun; $N$ için aşağıda iki kümenin yerlerini değiştirin. $c \in C$'nin ağırlığı tek sayı olan $d$ olsun, $u \in N$ olsun ve $c'$, $R_p$'de $c'(x) = \sum_i c_i x^{ui}$ olan kelime olsun. @eq:cycc-multiplier gereğince bunun dönüşümü $N$ üzerinde 0'dır. Demek ki $R_p$'deki $w = c c'$ çarpımının dönüşümü her $j \ne 0$ için $W_j = C_j C'_j = 0$'dır (@prop:ffc-convolution). $j = 0$'da, $\mathbb{F}_2$'de $W_0 = c(1) c'(1) = d^2 = 1$'dir. $p$ tek sayı olduğu için $11 \dots 1$ kelimesinin dönüşümü de aynıdır. Demek ki @thm:ffc-fourier-inverse gereğince
$$ c(x) \, c'(x) = 1 + x + \dots + x^{p-1} \quad \text{şu halkada: } R_p . $$
Sol taraf, $x$'in $d^2$ tane kuvvetinin toplamıdır. $p$ üssün hepsi geçer, dolayısıyla $d^2 \ge p$'dir.

$p \equiv 3 \pmod 4$ ise $-1 \in N$'dir ve $u = -1$ alabiliriz. $d^2$ üs, $c_i = c_{i'} = 1$ olan konumların $i - i'$ farklarıdır. $i = i'$ olan $d$ ikilinin hepsi 0 üssünü verir. Demek ki en çok $1 + d^2 - d$ farklı üs geçer.
:::

Teorem, tek sayı olan en küçük ağırlıktan söz eder. Kısım 6.7 bunun en küçük uzaklık olduğunu gösterir.

$p = 23$ için $d = 5$ değeri $5^2 - 5 + 1 = 21 < 23$ verir. Demek ki $d \ge 6$'dır ve $d$ tek sayı olduğu için $d \ge 7$'dir. Bu, Golay kodunun en küçük uzaklığıdır.

## Programlar

`examples/D5/cyclic` içindeki `Residue` fonksiyonu kodları cisim genişlemesi kullanmadan bulur.

::: algorithm alg:cycc-qr (İki karesel kalan kodu)
1. girdi: bir $p \equiv \pm 1 \pmod 8$ asalı
2. $1 \le i < p$ için $i^2 \bmod p$ karelerinin $Q$ kümesini ve sıfırdan farklı öteki kalanların $N$ kümesini hesaplayın
3. $p \equiv 1 \pmod 8$ ise $\varepsilon \leftarrow 1$, $p \equiv 7 \pmod 8$ ise $\varepsilon \leftarrow 0$
4. $B = Q$ ve $B = N$ için: $\gcd \bigl( \varepsilon + \sum_{i \in B} x^i, \ x^p - 1 \bigr)$ değerini yazdırın
:::

Bu neden işler? $a(x) = \sum_{i \in Q} x^i$ ve $b(x) = \sum_{i \in N} x^i$ olsun. $2Q = Q$ olduğu için $a(\alpha^j)^2 = a(\alpha^{2j}) = a(\alpha^j)$'dir, dolayısıyla bütün değerler $\mathbb{F}_2$'dedir. Değer yalnızca $Q$, $N$ ve $\{0\}$ kümelerinden $j$'yi içerene bağlıdır. $j \ne 0$ için $a(\alpha^j) + b(\alpha^j) = \sum_{i \ne 0} \alpha^{ij} = 1$'dir ve $u \in N$ ile çarpma $a$ ile $b$'nin yerlerini değiştirir. Demek ki $a$, $Q$ ve $N$ kümelerinden birinde 0, ötekinde 1'dir. $j = 0$'da $\varepsilon + (p - 1)/2$ değeri $\mathbb{F}_2$'de 1'dir. Demek ki $\varepsilon + a$ kodlardan birinin, $\varepsilon + b$ de ötekinin üreten idempotentidir ve @eq:cycc-gcd üreteç polinomlarını verir.

En küçük ağırlıkları bulmak için `MinWeights`, $2^k$ kod kelimesinin hepsini bir Gray kodunun sırasıyla dolaşır. $p = 47$ için bunlar $2^{24}$ kelimedir. `TestResidue` şu tabloyu elde eder.

| $p$ | $k$ | sınırın verdiği en küçük tek sayı $d$ | tek sayı olan en küçük ağırlık | 0'dan büyük çift sayı olan en küçük ağırlık |
| --- | --- | --- | --- | --- |
| 7 | 4 | 3 | 3 | 4 |
| 17 | 9 | 5 | 5 | 6 |
| 23 | 12 | 7 | 7 | 8 |
| 31 | 16 | 7 | 7 | 8 |
| 41 | 21 | 7 | 9 | 10 |
| 47 | 24 | 9 | 11 | 12 |

Sınır ilk dört asal için tam değeri verir, 41 ve 47 için vermez (@fig:cycc-sqrt).

::: figure fig:cycc-sqrt {fig=d5-cycc-sqrt width=0.85}
$p \le 47$ olan ikili karesel kalan kodları için, bir tek sayıya yukarı yuvarlanmış karekök sınırı ve gerçek en küçük uzaklık. Eğri $\sqrt{p}$'dir.
:::

Aynı kuruluş, $p$ modülünde bir kare olan her $q \ne p$ asalı için $\mathbb{F}_q$ üzerinde de işler. $q = 3$ ve $p = 11$ için $3 \equiv 5^2$'dir ve $Q = \{1, 3, 4, 5, 9\}$ tanımlayıcı kümesi bir $[11, 6]_3$ kodu verir. `TestTernaryGolay` en küçük uzaklığı 5 bulur. Pless'in teoremi [@pless1968] gereğince bu kod $\mathcal{G}_{11}$ üçlü Golay koduna denktir.

::: check chk:cycc-qr
1. $p > 47$ olan hangi $p < 100$ asalları için ikili karesel kalan kodları vardır?
2. $p = 103$ asalı 8 modülünde 7'dir. Karekök sınırı, tek sayı olan en küçük ağırlık hakkında ne söyler?
3. $d^2 \ge p$ ispatı $d$'nin tek sayı olduğunu nerede kullanır?
:::
