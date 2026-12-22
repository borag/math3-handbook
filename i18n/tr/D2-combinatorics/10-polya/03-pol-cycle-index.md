---
title: Devir indeksi
source: content/D2-combinatorics/10-polya/03-pol-cycle-index.md
source_hash: "b1aeccbf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:pol-colour-count gereğince, $G$ farkıyla boyamaların sayısı yalnızca $G$'nin her elemanının devir sayısına bağlıdır. Bir sonraki kısımdaki Pólya teoremi biraz daha fazlasını ister: her uzunluktaki devirlerin sayısını. Bu kısım bu sayıları tek bir polinomda toplar ve bölümdeki gruplar için hesaplar.

## Devir tipleri

$g$, $n$ elemanlı bir $X$ kümesinin permütasyonu olsun. D1'den bildiğimiz gibi $X$ kümesi $g$'nin devirlerine tek bir biçimde ayrılır. $m_j(g)$, uzunluğu $j$ olan devirlerin sayısı olsun. $m(g) = (m_1, \dots, m_n)$ vektörü $g$'nin [devir tipi]{.idx}dir ve $\sum_j j \, m_j = n$ geçerlidir. Yani devir tipi, $j$'ye eşit $m_j$ parçası olan, $n$'nin bir tam sayı bölüntüsüdür. Devir sayısı $c(g) = \sum_j m_j$ olur.

::: definition def:pol-cycle-index (Devir indeksi)
$G$, $n$ elemanlı bir küme üzerinde bir permütasyon grubu olsun ve $p_1, p_2, \dots, p_n$ değişkenler olsun. $G$'nin **devir indeksi** (cycle index) şu polinomdur:
$$ Z(G) = \frac{1}{\lvert G \rvert} \sum_{g \in G} p_1^{m_1(g)} p_2^{m_2(g)} \cdots p_n^{m_n(g)} . $$
:::

::: lean def:pol-cycle-index
:::

Her eleman, $c(g)$ dereceli bir tek terim verir. $p_j$ değişkenine $j$ ağırlığı verilirse bu terimin ağırlığı $n$'dir. Birim permütasyon $p_1^n$ verir. Katsayılar pozitif rasyonel sayılardır ve toplamları 1'dir. Bütün $p_j = k$ alınırsa her tek terim $k^{c(g)}$ olur. Böylece @eq:pol-colour-count şunu söyler: $X$ kümesinin $k$ renkle, $G$ farkıyla boyamalarının sayısı, $Z(G)$'nin $p_1 = p_2 = \dots = k$ noktasındaki değeridir.

$D_4$ altında bir karenin köşeleri için birim permütasyon $p_1^4$ verir. Bir ve üç yer çeviren çevirmeler 4-devirdir, iki yer çeviren çevirme ise iki 2-devirden oluşur. İki yansımanın ekseni karşılıklı köşelerden geçer. Bunlar iki köşeyi sabit bırakır ve diğer ikisinin yerini değiştirir. Diğer iki yansımanın ekseni karşılıklı kenarların orta noktalarından geçer. Bunlar köşelerin yerlerini iki çift hâlinde değiştirir. Böylece devir indeksi şudur:
$$ Z(D_4) = \tfrac{1}{8} \bigl( p_1^4 + 2 p_4 + 3 p_2^2 + 2 p_1^2 p_2 \bigr) , $$ {#eq:pol-square}
ve köşelerin iki renkle, $D_4$ farkıyla boyamalarının sayısı $(16 + 4 + 12 + 16)/8 = 6$'dır.

## Devirli ve dihedral gruplar

::: proposition prop:pol-cyclic-cycle-index (Devirli grup) {lean="none: needs the cycle type of a rotation of `ZMod n`"}
$$ Z(C_n) = \frac{1}{n} \sum_{d \mid n} \varphi(d) \, p_d^{n/d} . $$
:::

::: proof
@thm:pol-necklaces ispatı gereğince $\rho^r$ elemanının uzunluğu $n/\gcd(r, n)$ olan $\gcd(r, n)$ devri vardır ve $\varphi(d)$ tane çevirme için $\gcd(r, n) = n/d$ olur.
:::

::: proposition prop:pol-dihedral-cycle-index (Dihedral grup) {lean="none: rests on the cyclic case and the reflections"}
$n \ge 3$ için,
$$ Z(D_n) = \frac{1}{2} Z(C_n) + \begin{cases} \tfrac{1}{2} \, p_1 \, p_2^{(n-1)/2} & n \text{ tek} , \\ \tfrac{1}{4} \bigl( p_2^{n/2} + p_1^2 \, p_2^{(n-2)/2} \bigr) & n \text{ çift} . \end{cases} $$
:::

::: proof
Çevirmeler $\frac{n}{2n} Z(C_n)$ verir. Yansımaların devirleri @thm:pol-bracelets ispatındadır.
:::

Bütün $p_j = k$ alındığında bu iki önermeden @eq:pol-necklaces ve @eq:pol-bracelets eşitlikleri yeniden çıkar. $n = 4$ için dihedral formül @eq:pol-square eşitliğidir.

## Simetrik grup

$S_n$'nin devir indeksi için her devir tipindeki permütasyonların sayısı gerekir. $\sum_j j \, m_j = n$ olan bir $m = (m_1, \dots, m_n)$ devir tipi için $z_m$ şöyle tanımlansın:
$$ z_m = 1^{m_1} m_1! \; 2^{m_2} m_2! \cdots n^{m_n} m_n! . $$

::: lemma lem:pol-cycle-type-count (Verilen devir tipindeki permütasyonlar)
Devir tipi $m$ olan $[n]$ permütasyonlarının sayısı $n!/z_m$'dir. Dolayısıyla şu eşitlik geçerlidir:
$$ Z(S_n) = \sum_{m} \frac{p_1^{m_1} p_2^{m_2} \cdots p_n^{m_n}}{z_m} , $$ {#eq:pol-symmetric}
burada toplam, $\sum_j j \, m_j = n$ olan devir tipleri $m$ üzerinden alınır.
:::

::: proof
Boş parantezlerden bir örüntü yazın: bir yeri olan $m_1$ parantez, sonra iki yeri olan $m_2$ parantez ve böyle devam eder. $n$ yeri $1, \dots, n$ sayılarıyla $n!$ sıradan biriyle doldurun ve her parantezi bir devir olarak okuyun. Devir tipi $m$ olan her permütasyon bu yolla elde edilir. Her biri $z_m$ kez elde edilir: uzunluğu $j$ olan her devir $j$ yerinden herhangi birinden başlayabilir ve uzunluğu $j$ olan $m_j$ devir $m_j!$ sıradan herhangi biriyle gelebilir.
:::

::: lean lem:pol-cycle-type-count
:::

$n = 3$ için devir tipleri $(3, 0, 0)$, $(1, 1, 0)$ ve $(0, 0, 1)$'dir ve $z_m$ değerleri $6$, $2$ ve $3$'tür. Böylece şunlar elde edilir:
$$ Z(S_3) = \tfrac{1}{6} \bigl( p_1^3 + 3 p_1 p_2 + 2 p_3 \bigr) , \qquad Z(S_4) = \tfrac{1}{24} \bigl( p_1^4 + 6 p_1^2 p_2 + 3 p_2^2 + 8 p_1 p_3 + 6 p_4 \bigr) . $$ {#eq:pol-s3-s4}
Bütün $p_j = k$ alındığında $Z(S_n)$, $n$ yerin $k$ renkle, yerlerin permütasyonları farkıyla boyamalarını sayar. Böyle bir boyama, her renkteki yer sayısıyla belirlenir, yani $k$ renkten alınmış $n$ büyüklüğünde bir çoklu kümedir. Böylece $Z(S_n)$'nin $p_j = k$ değeri $\binom{n + k - 1}{n}$ olur ve bu D1'deki bir sayımdır. @sec:pol-trees kısmında $Z(S_n)$ bir üreteç fonksiyon olarak yeniden ele alınır.

## Bir küpün dönmeleri

Bir küpün 24 dönmesi, eksenlerine göre beş türdendir. @fig:pol-cube-rotations içindeki resim her türden bir dönmeyi gösterir.

::: figure fig:pol-cube-rotations {fig=d2-pol-cube-rotations width=1.0}
Bir küpün beş tür dönmesi. Her türün bir ekseni kesik çizgiyle çizilmiştir. Soldan sağa: birim dönme ve karşılıklı iki yüzün merkezlerinden geçen eksen etrafındaki çeyrek dönmeler. Sonra aynı eksen etrafındaki yarım dönmeler ve bir uzun köşegen etrafındaki üçte bir dönmeler gelir. En sonda karşılıklı iki ayrıtın orta noktalarından geçen eksen etrafındaki yarım dönmeler vardır. Her küpün altındaki sayı o türdeki dönme sayısıdır ve renkli yüzler dönmenin sabit tuttuğu yüzlerdir.
:::

1. Birim dönme: 1 dönme.
2. Karşılıklı iki yüzün merkezlerinden geçen bir eksen etrafında $90$ ya da $270$ derece dönme: 3 eksen ve 2 açı, yani 6 dönme.
3. Aynı eksenler etrafında $180$ derece dönme: 3 dönme.
4. Karşılıklı iki köşeden geçen bir uzun köşegen etrafında $120$ ya da $240$ derece dönme: 4 eksen ve 2 açı, yani 8 dönme.
5. Karşılıklı iki ayrıtın orta noktalarından geçen bir eksen etrafında $180$ derece dönme: 6 eksen, yani 6 dönme.

Türler $1 + 6 + 3 + 8 + 6 = 24$ dönme içerir. Bu, @sec:pol-groups kısmında bulunan mertebedir. Demek ki liste tamdır.

::: proposition prop:pol-cube (Bir küpün dönmeleri) {lean="none: needs the rotation group of the cube as a permutation group"}
Bir küpün dönme grubunun yüzler, köşeler ve ayrıtlar üzerindeki devir indeksleri şunlardır:
$$ \begin{aligned} Z_{\text{yüzler}} &= \tfrac{1}{24} \bigl( p_1^6 + 6 p_1^2 p_4 + 3 p_1^2 p_2^2 + 8 p_3^2 + 6 p_2^3 \bigr) , \\ Z_{\text{köşeler}} &= \tfrac{1}{24} \bigl( p_1^8 + 6 p_4^2 + 3 p_2^4 + 8 p_1^2 p_3^2 + 6 p_2^4 \bigr) , \\ Z_{\text{ayrıtlar}} &= \tfrac{1}{24} \bigl( p_1^{12} + 6 p_4^3 + 3 p_2^6 + 8 p_3^4 + 6 p_1^2 p_2^5 \bigr) . \end{aligned} $$ {#eq:pol-cube}
:::

::: proof
Beş türü sırayla ele alın. Bir yüz ekseni etrafındaki çeyrek dönme, eksen üzerindeki iki yüzü sabit tutar ve dört yan yüzü bir 4-devir içinde taşır. Üst yüzün 4 köşesini bir 4-devir içinde, alt yüzün 4 köşesini başka bir 4-devir içinde taşır. Ayrıtları üç 4-devir içinde taşır: üstteki 4, alttaki 4 ve 4 düşey ayrıt. Bir yüz ekseni etrafındaki yarım dönme bu devirlerin karesini alır: her 4-devir iki 2-devir olur.

Bir uzun köşegen etrafındaki üçte bir dönme, eksen üzerindeki iki köşeyi sabit tutar. Bu köşelerden birindeki üç yüz bir 3-devir oluşturur, diğerindeki üç yüz de öyle. Diğer 6 köşe iki 3-devir, 12 ayrıt dört 3-devir oluşturur. Bir ayrıt ekseni etrafındaki yarım dönme, eksen üzerindeki iki ayrıtı sabit tutar ve diğer 10 ayrıtın yerlerini çiftler hâlinde değiştirir. Hiçbir yüzü ve hiçbir köşeyi kendisine taşımaz, bu yüzden yüzler üç 2-devir, köşeler dört 2-devir oluşturur.
:::

Bütün $p_j = 2$ alındığında üç devir indeksi, iki renkle yüzler için 10, köşeler için 23 ve ayrıtlar için 218 boyama verir. $p_j = 3$ için yüzlerin sayısı şudur:
$$ \tfrac{1}{24} \bigl( 729 + 6 \cdot 27 + 3 \cdot 81 + 8 \cdot 9 + 6 \cdot 27 \bigr) = \tfrac{1368}{24} = 57 . $$
`examples/D2/polya` içindeki `CubeRotations`, 24 dönmeyi iki çeyrek dönmeden, yüzlerin, köşelerin ve ayrıtların permütasyonları olarak kurar ve testleri @eq:pol-cube eşitliklerini ve bu sayıları kontrol eder.

::: check chk:pol-cycle-index
1. $Z(C_6)$ ve $Z(D_6)$ ifadelerini yazın.
2. $[5]$'in $(1\,2)(3\,4\,5)$ permütasyonunun devir tipini ve aynı devir tipine sahip $[5]$ permütasyonlarının sayısını bulun.
3. Bir küpün köşelerinin üç renkle boyamalarını sayın.
:::
