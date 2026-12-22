---
title: Çizgeler, izomorfizma farkıyla
source: content/D2-combinatorics/10-polya/05-pol-graphs.md
source_hash: "f31a122a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, $[n]$ köşe kümesi üzerindeki çizgeleri saydı: bunların sayısı $2^{\binom{n}{2}}$'dir, her ikili kümesi için bir tane. Yalnızca köşelerinin adlarıyla birbirinden ayrılan iki çizge [[graph-isomorphism|izomorftur]] ve çizgeleri izomorfizma farkıyla saymak daha zor bir problemdir. Pólya teoremi bunu doğru grupla çözer.

## Boyamalar olarak çizgeler

$X_n$, $[n]$ içindeki köşelerin $\binom{n}{2}$ tane $\{u, v\}$ ikilisinin kümesi olsun. $[n]$ üzerindeki bir çizge, $X_n$'nin iki renkle bir boyamasıdır: bir ikili ya ayrıttır ya da değildir. $[n]$'nin bir $\sigma$ permütasyonu ikilileri $\{u, v\} \mapsto \{\sigma(u), \sigma(v)\}$ ile hareket ettirir ve $X_n$'nin bu permütasyonları bir $S_n^{(2)}$ permütasyon grubu oluşturur; buna [ikili grup]{.idx} denir. İki çizge, ancak ve ancak bir $\sigma$ yeniden adlandırması birinin ayrıtlarını ötekinin ayrıtlarına götürüyorsa izomorftur. Demek ki izomorfizma farkıyla çizgeler, $X_n$'nin boyamalarının $S_n^{(2)}$ altındaki yörüngeleridir.

$n \ge 3$ için $[n]$'nin farklı iki permütasyonu ikilileri farklı biçimde hareket ettirir. Bu yüzden ikili grubun $n!$ elemanı vardır ve devir indeksi $S_n$ üzerinden alınan bir ortalamadır. $\sigma$'nın ikililer üzerindeki devirleri, yalnızca $\sigma$'nın köşeler üzerindeki devirlerine bağlıdır.

::: proposition prop:pol-pairs-cycle-index (İkili grubun devir indeksi) {lean="none: the cycles on pairs, long"}
$\sigma \in S_n$ elemanının devir tipi $m$ olsun. O zaman $\sigma$ ikilileri şöyle hareket ettirir.

1. $\sigma$'nın uzunluğu $j$ olan bir devri, $j$ tek sayı ise, kendi içindeki ikililer üzerinde uzunluğu $j$ olan $(j - 1)/2$ devir verir.
2. Uzunluğu $j$ olan bir devir, $j$ çift ise, kendi içindeki ikililer üzerinde uzunluğu $j$ olan $j/2 - 1$ devir ve uzunluğu $j/2$ olan bir devir verir.
3. Uzunlukları $j$ ve $l$ olan iki devir, her birinden birer köşe içeren ikililer üzerinde uzunluğu $\operatorname{lcm}(j, l)$ olan $\gcd(j, l)$ devir verir.

Özel olarak $\sigma$'nın ikililer üzerinde
$$ c(m) = \sum_{j} m_j \Bigl\lfloor \frac{j}{2} \Bigr\rfloor + \sum_{j} j \binom{m_j}{2} + \sum_{j < l} m_j m_l \gcd(j, l) $$ {#eq:pol-pair-cycles}
devri vardır.
:::

::: proof
$A = (a_0 \, a_1 \cdots a_{j-1})$, $\sigma$'nın bir devri olsun ve indisler $j$ modülüne göre alınsın. $A$ içindeki bir ikili, $1 \le t \le j - 1$ için $\{a_i, a_{i+t}\}$ biçimindedir ve $\sigma$ onu $\{a_{i+1}, a_{i+1+t}\}$ ikilisine gönderir. Yani $\sigma$, devir boyunca $\min(t, j - t)$ uzaklığını korur. $t < j/2$ uzaklığındaki $j$ ikili, uzunluğu $j$ olan bir devir oluşturur ve böyle $\lfloor (j - 1)/2 \rfloor$ uzaklık vardır. $j$ çift ise $j/2$ uzaklığındaki $j/2$ ikili, uzunluğu $j/2$ olan bir devir oluşturur, çünkü $\sigma^{j/2}$ her birinin iki ucunun yerini değiştirir.

$B$, uzunluğu $l$ olan ikinci bir devir olsun. $a \in A$ ve $b \in B$ için bir $\{a, b\}$ ikilisi, $\sigma^s$ altında ancak ve ancak $\sigma^s(a) = a$ ve $\sigma^s(b) = b$ ise kendisine döner, çünkü $\sigma^s(a)$ $A$ içinde kalır. Bu da $j \mid s$ ve $l \mid s$ demektir. Dolayısıyla ikilinin devrinin uzunluğu $\operatorname{lcm}(j, l)$'dir. Bu türden $j l$ ikili, $j l / \operatorname{lcm}(j, l) = \gcd(j, l)$ devir oluşturur. Devir çiftlerini sayın: uzunluğu $j$ olan iki devirden oluşan $\binom{m_j}{2}$ çift vardır ve her biri $j$ devir verir; uzunlukları $j < l$ olan çiftler ise $m_j m_l$ tanedir. Tek ve çift $j$ birlikte, her devrin içinde $\lfloor j/2 \rfloor$ devir verir.
:::

$n = 4$ için @eq:pol-s3-s4 içindeki $S_4$'ün beş devir tipi 6 ikiliyi şöyle hareket ettirir. Birim permütasyon $p_1^6$ verir. $(1\,2)$ transpozisyonu $\{1, 2\}$ ve $\{3, 4\}$ ikililerini sabit bırakır, öteki dört ikilinin yerlerini iki 2-devir hâlinde değiştirir. Ayrık iki transpozisyon da aynısını yapar. Bir 3-devir iki 3-devir verir, bir 4-devir ise bir 4-devir ve bir 2-devir verir. Böylece devir indeksi şudur:
$$ Z(S_4^{(2)}) = \tfrac{1}{24} \bigl( p_1^6 + 9 p_1^2 p_2^2 + 8 p_3^2 + 6 p_2 p_4 \bigr) . $$ {#eq:pol-pairs-4}

## Sayım

::: theorem thm:pol-graph-count (Çizgeler, izomorfizma farkıyla) {lean="none: rests on Pólya and the pair group"}
$n$ köşeli çizgelerin izomorfizma farkıyla sayısı şudur:
$$ g_n = \sum_m \frac{2^{c(m)}}{z_m} , $$ {#eq:pol-graph-count}
burada toplam $S_n$'nin $m$ devir tipleri üzerinden alınır, $c(m)$ @eq:pol-pair-cycles eşitliğinden, $z_m$ de @lem:pol-cycle-type-count lemmasından gelir. $j$ ayrıtlı çizgelerin izomorfizma farkıyla sayısını, $S_n^{(2)}$'nin devir indeksinde $p_k = 1 + y^k$ alındığında $y^j$'nin katsayısı verir.
:::

::: proof
@lem:pol-cycle-type-count gereğince $n!/z_m$ permütasyonun devir tipi $m$'dir ve @prop:pol-pairs-cycle-index gereğince her birinin ikililer üzerinde $c(m)$ devri vardır. İkili gruba @eq:pol-colour-count eşitliğini $k = 2$ ile uygulayın. Sonra @thm:pol-polya teoremini, ağırlıkları $1$ ve $y$ olan “ayrıt yok” ve “ayrıt var” renkleriyle uygulayın.
:::

$n = 4$ için @eq:pol-pairs-4 eşitliğinde $p_k = 2$ alınırsa $(64 + 144 + 32 + 24)/24 = 11$ bulunur. $p_k = 1 + y^k$ alınırsa şu polinom bulunur:
$$ 1 + y + 2 y^2 + 3 y^3 + 2 y^4 + y^5 + y^6 . $$
@fig:pol-graphs-4 içindeki resim 11 çizgeyi gösterir. Sayıların sırası simetriktir, çünkü $j$ ayrıtlı bir çizgenin tümleyeni $6 - j$ ayrıtlıdır.

::: figure fig:pol-graphs-4 {fig=d2-pol-graphs-4 width=1.0}
İzomorfizma farkıyla 4 köşeli 11 çizge, ayrıt sayısına göre 0'dan 6'ya kadar sütunlar hâlinde. $1, 1, 2, 3, 2, 1, 1$ sütun büyüklükleri envanterin katsayılarıdır. 3 ayrıtlı çizgeler, yalıtılmış bir köşesi olan üçgen, yol ve yıldızdır; bunlar renklidir.
:::

@eq:pol-graph-count içindeki toplam, $n$ sayısının tam sayı bölüntüleri üzerinden alınır; bunların sayısı, permütasyonların sayısı olan $n!$'den çok daha azdır. @alg:pol-graph-count algoritması hesabın tamamıdır.

::: algorithm alg:pol-graph-count (Çizgeler, izomorfizma farkıyla)
1. girdi: bir $n \ge 1$ sayısı
2. $s \gets 0$
3. $\sum_j j \, m_j = n$ olan her $m$ devir tipi için:
4. | $c \gets$ @eq:pol-pair-cycles içindeki devir sayısı
5. | $s \gets s + 2^{c} / z_m$
6. $s$ değerini döndürün
:::

`examples/D2/polya` içindeki `GraphCount` fonksiyonu döngüyü tam rasyonel sayılarla çalıştırır. Devir tipleri `Partitions` ile gelir ve `PairType`, ikililer üzerindeki devirleri @prop:pol-pairs-cycle-index gereğince bulur:

```go file=examples/D2/polya/count.go region=graphcount
sum := new(big.Rat)
for _, m := range Partitions(n) {
    c := 0
    for _, x := range PairType(m) {
        c += x
    }
    pow := new(big.Int).Lsh(big.NewInt(1), uint(c))
    sum.Add(sum, new(big.Rat).SetFrac(pow, Z(m)))
}
```

Test, $n \le 10$ için değerleri OEIS'in A000088 dizisiyle karşılaştırır ve $n \le 6$ için kaba kuvvetle yapılan bir sayımla karşılaştırır. Kaba kuvvet yöntemi, $2^{\binom{n}{2}}$ çizgenin her birini tüm yeniden adlandırmalar arasındaki en küçük bit örüntüsüne indirger ve zaten en küçük olan çizgeleri sayar.

## Büyüme ve bağlantılı çizgeler

$g_n$'nin ilk değerleri şunlardır:
$$ 1, 2, 4, 11, 34, 156, 1044, 12346, 274668, 12005168 \qquad (n = 1, \dots, 10) . $$
@eq:pol-graph-count içindeki birim permütasyon terimi $2^{\binom{n}{2}}/n!$'dir ve toplamın büyük kısmını oluşturur. $n = 10$ için bu terim yaklaşık $9\,695\,870$, toplam ise $12\,005\,168$'dir ve $n$ büyüdükçe oran 1'e yakınsar [@harary1973]. Yani $n$ köşeli çizgelerin çoğunun birim permütasyondan başka simetrisi yoktur ve $n!$ adlandırmasının hepsi birbirinden farklıdır.

Bir çizge, bağlantılı bileşenlerinin çoklu kümesidir ve iki çizge, ancak ve ancak bileşenlerinin çoklu kümeleri izomorfizma farkıyla aynıysa izomorftur. Dolayısıyla çizgeler, büyüklüğü köşe sayısı olan bağlantılı çizgelerin $\operatorname{MSET}$'idir ve @thm:smb-multiset gereğince şu eşitlik elde edilir:
$$ 1 + \sum_{n \ge 1} g_n x^n = \prod_{n \ge 1} \frac{1}{(1 - x^n)^{c_n}} , $$
burada $c_n$, bağlantılı çizgelerin izomorfizma farkıyla sayısıdır. Bölüm 7'deki köklü ağaçlarda olduğu gibi bu, her $c_n$ değerini $g_1, \dots, g_n$ ve önceki $c_j$ değerlerinden bulur. Değerler $1, 1, 2, 6, 21, 112, 853, 11\,117, 261\,080, 11\,716\,571$'dir. @fig:pol-graph-counts içindeki resim iki sayımı D1'deki etiketli sayımla karşılaştırır.

::: figure fig:pol-graph-counts {fig=d2-pol-graph-counts width=0.85}
$n = 1, \dots, 10$ için $n$ köşeli çizgelerin izomorfizma farkıyla sayısı $g_n$ ve bağlantılı çizgelerin sayısı $c_n$, logaritmik ölçekte. Kesikli eğri, birim permütasyon terimi olan $2^{\binom{n}{2}}/n!$'dir. $n$ büyüdükçe üç eğri birbirine yaklaşır.
:::

::: check chk:pol-graphs
1. $[5]$'in $(1\,2\,3)(4\,5)$ permütasyonunun ikililer üzerindeki devirlerini bulun.
2. @eq:pol-pairs-4 eşitliğini kullanarak 4 köşeli ve 3 ayrıtlı çizgelerin sayısını bulun.
3. $c_4$ değerini $g_1, \dots, g_4$ değerlerinden bulun ve 4 köşeli 6 bağlantılı çizgeyi listeleyin.
:::
