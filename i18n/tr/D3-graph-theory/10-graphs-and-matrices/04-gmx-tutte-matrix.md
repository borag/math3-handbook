---
title: Tutte matrisi
source: content/D3-graph-theory/10-graphs-and-matrices/04-gmx-tutte-matrix.md
source_hash: "1fd812ee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, en büyük eşlemeleri çiçek algoritmasıyla buldu. Bir determinant, mükemmel eşleme için daha kısa bir test verir: bir matrisin içine rastgele sayılar koyun ve rankını hesaplayın. Test yanılabilir, ama yanılma olasılığı istediğimiz kadar küçük olur.

## Mükemmel eşlemeleri yakalayan bir determinant

::: definition def:gmx-tutte-matrix (Tutte matrisi)
$G$, köşeleri $1, \dots, n$ olan bir çizge olsun ve $i < j$ olan her $ij$ ayrıtı için bir $x_{ij}$ değişkeni alın. $i < j$ olan her $ij$ ayrıtı için $(i, j)$ konumunda $x_{ij}$, $(j, i)$ konumunda $-x_{ij}$, diğer her konumda $0$ bulunan $n \times n$ $T(G)$ matrisine **Tutte matrisi** (Tutte matrix) denir.
:::

::: lean def:gmx-tutte-matrix
:::

Matris çarpık simetriktir: $T^{\mathsf T} = -T$. Determinantı, $x_{ij}$ değişkenlerinde tam sayı katsayılı bir polinomdur. @exr:gmat-tutte-matrix, Tutte'un aşağıdaki teoremini istemişti [@tutte1947]. Onu burada ispatlıyoruz.

::: theorem thm:gmx-tutte-matrix (Tutte'un determinant teoremi) {lean="none: the Tutte matrix is not in Mathlib; the expansion of its determinant is long"}
$\det T(G)$ polinomu ancak ve ancak $G$'nin bir mükemmel eşlemesi varsa sıfır değildir. Her $M$ mükemmel eşlemesi için $\prod_{e \in M} x_e^2$ tek terimlisinin $\det T(G)$ içindeki katsayısı 1'dir.
:::

::: proof
@thm:det-formula ile $\det T = \sum_\sigma \operatorname{sgn}\sigma \prod_i T_{i\sigma(i)}$. Bir terim sıfırdan farklıysa her $i$ için $i\sigma(i)$ bir ayrıttır. O zaman $\sigma$'nın sabit noktası yoktur ve devirlerinin her biri $G$'nin ayrıtlarını izler. Uzunluğu 2 olan bir $(i\,j)$ devri $ij$ ayrıtını iki kez kullanır ve $T_{ij}T_{ji} = -x_{ij}^2$ verir.

Önce uzunluğu tek sayı olan bir devri olan $\sigma$ permütasyonlarının terimlerini götürelim. $\sigma$'nın, uzunluğu tek sayı olan devirleri üzerindeki köşeler arasından en küçüğünü alın. $\sigma'$, bu köşeden geçen uzunluğu tek sayı olan devrin ters çevrildiği $\sigma$ olsun. O zaman $\sigma'$'nın, uzunluğu tek sayı olan devirleri küme olarak $\sigma$'nınkilerle aynıdır, bu yüzden aynı seçim onu geri çevirir ve $\sigma'' = \sigma$ olur. Devrin uzunluğu en az 3'tür, dolayısıyla $\sigma' \ne \sigma$. İki permütasyonun devir uzunlukları aynıdır, bu yüzden $\operatorname{sgn}\sigma' = \operatorname{sgn}\sigma$. Ters çevirme, devir üzerindeki her $T_{i\sigma(i)}$ çarpanını $T_{\sigma(i)i} = -T_{i\sigma(i)}$ ile değiştirir. Devrin uzunluğu tek sayı olduğundan çarpım işaret değiştirir. Böylece $\sigma$ ve $\sigma'$'nın terimleri birbirini götürür.

Geriye kalan terimler, bütün devirleri çift uzunlukta olan permütasyonlardan gelir. Çift uzunluktaki bir devrin birer atlayarak alınan ayrıtları, köşelerinin bir mükemmel eşlemesini verir ve uzunluğu 2 olan bir devir tek bir ayrıttır. Yani $G$'nin mükemmel eşlemesi yoksa hiçbir terim kalmaz ve $\det T = 0$ olur.

$M$ bir mükemmel eşleme olsun ve $\sigma_M$, $M$'nin her ayrıtının iki ucunun yerini değiştirsin. Bu permütasyonun uzunluğu 2 olan $n/2$ devri vardır, dolayısıyla $\operatorname{sgn}\sigma_M = (-1)^{n/2}$ ve terimi $(-1)^{n/2}\prod_{e \in M}(-x_e^2) = \prod_{e \in M} x_e^2$ olur. Yalnızca çift uzunlukta devirleri olan başka bir permütasyon bu tek terimliyi veriyorsa her değişkeni ikinci kuvvetten içerir. Uzunluğu en az 4 olan bir devir, birbirinden farklı ayrıtları birer kez kullanır. Bu yüzden permütasyonun yalnızca $M$'nin ayrıtları üzerinde uzunluğu 2 olan devirleri vardır. O, $\sigma_M$'dir ve katsayı 1'dir.
:::

@fig:gmx-tutte-matrix teoremi $K_4$ için gösteriyor. Orada $\det T$, bir polinomun karesidir. Bu, mertebesi çift sayı olan her çarpık simetrik matris için geçerlidir: bu polinom Pfaffian'dır ve A2 onu alterne formlarla ele alır.

::: figure fig:gmx-tutte-matrix {fig=d3-gmx-tutte-matrix width=0.85}
Solda: $K_4$'ün Tutte matrisi. Sağda: $K_4$'ün üç mükemmel eşlemesi. Determinant $(x_{12}x_{34} - x_{13}x_{24} + x_{14}x_{23})^2$'dir ve her eşleme, parantez içindeki polinomun bir terimini verir.
:::

## Schwartz-Zippel lemması

Çok değişkenli bir polinomu açmak zordur ama bir noktada değerini hesaplamak kolaydır. Sıfır olmayan bir polinom, rastgele bir noktada nadiren sıfır olur. J. T. Schwartz ve R. Zippel'in **Schwartz-Zippel lemması** (Schwartz-Zippel lemma) bu olasılığı sınırlar [@schwartz1980; @zippel1979].

::: theorem thm:gmx-schwartz-zippel (Schwartz-Zippel lemması)
$p$, bir $F$ cismi üzerinde $x_1, \dots, x_m$ değişkenlerinde, sıfır olmayan ve toplam derecesi $d$ olan bir polinom olsun. $S \subseteq F$ sonlu bir küme olsun ve $s_1, \dots, s_m$ elemanlarını $S$'den bağımsız ve düzgün olarak seçin. O zaman
$$ \Pr\big[p(s_1, \dots, s_m) = 0\big] \le \frac{d}{\lvert S \rvert} . $$
:::

::: proof
$m$ üzerinden tümevarım. $m = 1$ için, sıfır olmayan $d$ dereceli bir polinomun $F$ içinde en çok $d$ kökü vardır. $m \ge 2$ için $p = \sum_{i=0}^{t} x_1^i q_i(x_2, \dots, x_m)$ yazın, burada $q_t \ne 0$. O zaman $q_t$'nin toplam derecesi en çok $d - t$'dir. $A$ olayı $q_t(s_2, \dots, s_m) = 0$ olsun. Tümevarımla $\Pr[A] \le (d - t)/|S|$. $A$ gerçekleşmezse $p(x_1, s_2, \dots, s_m)$, $x_1$'de $t$ dereceli, sıfır olmayan bir polinomdur ve $s_1$ en çok $t/|S|$ olasılıkla onun bir köküdür. Böylece
$$ \Pr[p = 0] \le \Pr[A] + \Pr[p = 0 \text{ ve değil } A] \le \frac{d - t}{\lvert S \rvert} + \frac{t}{\lvert S \rvert} . $$
:::

::: lean thm:gmx-schwartz-zippel
:::

::: corollary cor:gmx-random-matching-test (Mükemmel eşleme için rastgele bir test) {lean="none: rests on Tutte's determinant theorem"}
$G$'nin $n$ köşesi olsun ve $q$ bir asal sayı olsun. $T(G)$'nin her değişkenine $\{0, 1, \dots, q - 1\}$ kümesinden bağımsız ve düzgün olarak bir değer verin ve determinantı $q$ modülünde hesaplayın. $G$'nin mükemmel eşlemesi yoksa sonuç her zaman 0'dır. Varsa sonuç en çok $n/q$ olasılıkla 0'dır.
:::

::: proof
@thm:gmx-tutte-matrix ile $\det T$ ya sıfırdır ya da katsayılarından biri 1 olan, tam sayı katsayılı bir polinomdur. $\mathbb{F}_q$ cisminde de sıfır değildir, çünkü 1 katsayısı 1 olarak kalır. Her terimin derecesi $n$'dir. @thm:gmx-schwartz-zippel teoremini $F = \mathbb{F}_q$ ve $S = F$ ile uygulayın.
:::

::: algorithm alg:gmx-tutte-test (Mükemmel eşleme için rastgele bir test)
Girdi: $n$ köşeli bir $G$ çizgesi ve bir $q$ asal sayısı.

1. $n$ tek sayıysa, hayır çıktısını verin
2. $i < j$ olan her $ij$ ayrıtı için $s_{ij}$ değerini $\{0, \dots, q - 1\}$ kümesinden düzgün seçin; $s_{ij}$ değerini $(i, j)$ konumuna, $q - s_{ij}$ değerini $(j, i)$ konumuna koyun
3. Bu matrisin rankını $q$ modülünde Gauss yok etmesiyle hesaplayın
4. Rank $n$ ise evet, değilse hayır çıktısını verin
:::

Evet yanıtı her zaman doğrudur, hayır yanıtı ise en çok $n/q$ olasılıkla yanlıştır. `examples/D3/spectral` içindeki `HasPerfectMatching` fonksiyonu $q = 2^{31} - 1$ ile çalışır. Matrisi şöyle doldurur:

```go file=examples/D3/spectral/spectral.go region=tutte
for _, e := range g.Edges() {
    i, j := e[0], e[1]
    x := rng.Uint64N(P) // a random value of the variable x_ij, from 0 to P - 1
    t[i][j] = x
    t[j][i] = (P - x) % P // the entry -x_ij modulo P
}
```

ve sonra rankı test eder:

```go file=examples/D3/spectral/spectral.go region=tutte-test
t := TutteMatrix(g, rng)
return RankModP(t) == n // the determinant is nonzero modulo P
```

Gauss yok etmesi yaklaşık $n^3$ işlem alır. Rank, L. Lovász'ın bir teoremiyle en büyük eşlemenin boyutunu da verir [@lovasz1979].

::: theorem thm:gmx-lovasz-rank (Tutte matrisinin rankı) {lean="none: rests on the Tutte matrix and the Tutte-Berge formula"}
$T(G)$'nin, $x_{ij}$ değişkenlerindeki rasyonel fonksiyonlar cismi üzerindeki rankı $2\nu(G)$'dir.
:::

Yalnızca alt sınırı ispatlıyoruz. $M$ bir en büyük eşleme olsun ve $U$, onun $2\nu(G)$ köşesinden oluşan küme olsun. $U$'nun satırları ve sütunları, mükemmel eşlemesi $M$ olan $G[U]$'nun Tutte matrisini oluşturur. @thm:gmx-tutte-matrix ile onun determinantı sıfır değildir, dolayısıyla rank en az $2\nu(G)$'dir. Rastgele değerlerle rank, en az $1 - n/q$ olasılıkla $2\nu(G)$'dir. Testler, `MatchingNumber` fonksiyonunu Bölüm 2'deki çiçek algoritmasıyla 400 rastgele çizge üzerinde karşılaştırır.

## Domino döşemeleri

Bir domino, bir tahtanın iki komşu karesini örter. Bir $m \times n$ tahtanın dominolarla döşemesi, $P_m \square P_n$ ızgara çizgesinin bir mükemmel eşlemesidir: her domino, iki kare arasındaki bir ayrıttır. $m = 2$ için sol sütunda bir düşey domino ya da iki yatay domino bulunur. Bu yüzden $f(n)$ döşeme sayısı $f(n) = f(n - 1) + f(n - 2)$ bağıntısını sağlar, burada $f(1) = 1$ ve $f(2) = 2$. Bunlar Fibonacci sayılarıdır ve $f(5) = 8$'dir. @fig:gmx-dominoes sekiz döşemeyi gösteriyor.

Her sabit $m$ için bu sayılar $n$'ye göre doğrusal bir yineleme sağlar, örneğin $m = 3$ için $f(n) = 4f(n - 2) - f(n - 4)$, ama $m$ büyüdükçe yinelemeler uzar. P. W. Kasteleyn ile ondan bağımsız olarak H. N. V. Temperley ve M. E. Fisher bütün $m$ ve $n$ için geçerli bir çarpım formülü buldu [@kasteleyn1961; @temperley1961].

::: theorem thm:gmx-kasteleyn (Kasteleyn formülü) {lean="none: needs Pfaffians and plane graphs, which Mathlib does not have"}
Bir $m \times n$ tahtanın domino döşemesi sayısı
$$ \prod_{j=1}^{\lceil m/2 \rceil} \prod_{k=1}^{\lceil n/2 \rceil} \left( 4\cos^2\frac{\pi j}{m+1} + 4\cos^2\frac{\pi k}{n+1} \right) . $$
:::

Bunu ispatlamıyoruz. Fikir, ızgaranın Tutte matrisinde işaretleri öyle seçmektir ki Pfaffian'ının bütün terimleri aynı işareti taşısın. O zaman sayı, özdeğerleri yolların özdeğerlerinden gelen bir matrisin determinantının mutlak değerinin karekökü olur. $m = 2$ ve $n = 5$ için çarpanlar $1 + 3$, $1 + 1$ ve $1 + 0$'dır ve çarpım 8'dir. $4 \times 4$ tahta için çarpım 36'dır. $m$ ve $n$ ikisi de tek sayıysa, $j = (m+1)/2$ ve $k = (n+1)/2$ için çarpan 0'dır ve olması gereken de budur.

::: figure fig:gmx-dominoes {fig=d3-gmx-dominoes width=0.85}
Solda: $2 \times 5$ tahtanın sekiz domino döşemesi. Sağda: $4 \times 4$ tahtanın 36 döşemesinden biri ve ızgara çizgesinin, bu döşemenin verdiği mükemmel eşlemesi.
:::

::: check chk:gmx-tutte-matrix
1. $n$ tek sayı olduğunda $\det T(G) = 0$ olduğunu, yalnızca $T^{\mathsf T} = -T$ bilgisinden gösterin.
2. $1, 2, 3, 4$ yolu için $\det T(P_4)$ değerini bulun.
3. $2 \times 3$ tahtanın domino döşemesi sayısını iki yolla bulun: yinelemeyle ve @thm:gmx-kasteleyn ile.
:::
