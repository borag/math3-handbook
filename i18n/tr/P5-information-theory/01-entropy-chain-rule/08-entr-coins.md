---
title: Para atışlarından dağılım elde etmek
source: content/P5-information-theory/01-entropy-chain-rule/08-entr-coins.md
source_hash: "09cd4833"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Elinizde hilesiz bir madenî para var ve rastgele bir harfe ihtiyacınız var: $\frac13$ olasılıkla $a$ ve $\frac23$ olasılıkla $b$. Sabit sayıda atış bunu yapamaz, çünkü $n$ atış yalnızca $2^{-n}$'nin katı olan olasılıklar verir. Ama rastgele bir zamanda durabilirsiniz. Ortalama kaç atışa ihtiyacınız olur?

## Atış ağaçları

Bu türden bir yöntem bir ağaçtır. Her düğüm ya bir yapraktır ya da iki çocuğu vardır, atışın her sonucu için bir tane. Ağaç sonsuz olabilir. Bir yürüyüş kökten başlar ve bir yaprağa gelene kadar her düğümde parayı atar. Bir düğümün derinliği kökten başlayan adımların sayısıdır, dolayısıyla yürüyüş derinliği $d$ olan verilmiş bir düğüme $2^{-d}$ olasılıkla gelir. Her zaman yürüyüşün 1 olasılıkla bir yaprağa geldiğini varsayarız. Yürüyüş en çok bir yaprağa gelir, dolayısıyla bu şu demektir:
$$ \sum_{\ell} 2^{-d(\ell)} = 1 , $$
burada toplam bütün $\ell$ yaprakları üzerinden alınır ve $d(\ell)$ derinliktir. Her $d$ derinliğinde en çok $2^d$ yaprak vardır, dolayısıyla yapraklar sayılabilir bir küme oluşturur.

::: lemma lem:entr-tree (Yaprağın entropisi) {lean="none: planned"}
Bir ağaçtaki yürüyüş 1 olasılıkla bir yaprağa gelsin. $L$ bu yaprak, $N$ de atışların sayısı olsun. O zaman $H(L) = \mathbb{E}[N]$ olur. Bu, her ikisi sonsuz olduğunda da geçerlidir.
:::

::: proof
$\ell$ yaprağının olasılığı $2^{-d(\ell)}$'dir ve orada $N = d(\ell)$ olur. Dolayısıyla
$$ H(L) = \sum_\ell 2^{-d(\ell)} \log 2^{d(\ell)} = \sum_\ell 2^{-d(\ell)} d(\ell) = \mathbb{E}[N] . $$
Bunlar negatif olmayan terimlerden oluşan aynı serilerdir.
:::

Şimdi her yaprağa bir harf yazın. $x$ harfini taşıyan yaprakların toplam olasılığı her $x$ için $p(x)$ ise ağaç $p$ dağılımını üretir. @fig:entr-coins içinde $a$ ve $b$ harfleri sonsuz bir yol boyunca dönüşümlü olarak sıralanır. $b$ harfi $\frac12 + \frac18 + \frac1{32} + \cdots = \frac23$ olasılığını, $a$ ise $\frac14 + \frac1{16} + \cdots = \frac13$ olasılığını alır. Her $k \ge 1$ derinliğinde tek bir yaprak vardır, dolayısıyla ortalama atış sayısı $\sum k \, 2^{-k} = 2$ olur. Harfin entropisi $h(\frac13) = 0.918$, yaprağın entropisi ise 2'dir. Yaprak, harften daha çok şey bilir.

::: figure fig:entr-coins {fig=p5-entr-coins width=0.85}
$\frac13$ olasılıkla $a$ ve $\frac23$ olasılıkla $b$ üreten bir ağaç. Ağaç, her derinlikte bir yaprakla, sonu gelmeden sürer. $\frac13 = 0.010101\ldots$ ve $\frac23 = 0.101010\ldots$ sayılarının ikili basamakları hangi harfin hangi derinlikte durduğunu söyler.
:::

## Bir dağılımın maliyeti

::: theorem thm:entr-coins (Bir dağılım için para atışları) {lean="none: planned"}
$p$, sonlu ya da sayılabilir bir alfabe üzerinde bir dağılım olsun.

1. $p$'yi üreten her ağaç için ortalama atış sayısı en az $H(p)$'dir.
2. $H(p) < \infty$ ise, $p$'yi $H(p) + 2$'den küçük bir ortalama atış sayısıyla üreten bir ağaç vardır.
:::

Bu, Donald Knuth ile Andrew Yao'nun teoremidir [@knuthyao1976]. Madde 2 için gereken ağaç ikili basamaklardan gelir. Her olasılığı 0 ve 1 basamaklarıyla $p(x) = \sum_{k \ge 0} b_k(x) 2^{-k}$ biçiminde yazın. $p(x)$ bir $2^{-k}$ sayısının katı ise sonlu biçimi alın: örneğin $\frac12 = 0.1$ alın, $0.0111\ldots$ almayın. $b_0(x)$ basamağı yalnızca $p(x) = 1$ için 1'dir. Ağaç, her $b_k(x) = 1$ basamağı için $k$ derinliğinde $x$ harfini taşıyan bir yaprak alır.

::: proof
*Madde 1.* $\ell$, $x$ harfini taşıyan bir yaprak olsun. Olasılığı $x$'in olasılığının bir parçasıdır, dolayısıyla $2^{-d(\ell)} \le p(x)$ ve $d(\ell) \ge \log(1/p(x))$ olur. Bütün yapraklar üzerinden, önce $x$ harfini taşıyanlar üzerinden olmak üzere, ortalama alın:
$$ \mathbb{E}[N] = \sum_x \sum_{\ell \text{ harfi: } x} 2^{-d(\ell)} d(\ell) \ge \sum_{x : p(x) > 0} p(x) \log \frac1{p(x)} = H(p) . $$

*Madde 2: ağaç vardır.* $n_k = \sum_x b_k(x)$, $k$ derinliğinde istediğimiz yaprakların sayısı olsun. Bütün terimler negatif değildir, dolayısıyla
$$ \sum_{k \ge 0} n_k 2^{-k} = \sum_x p(x) = 1 , $$
ve her $n_k$ sonludur. $n_0 = 1$ ise bir harfin olasılığı 1'dir. Ağaç kökten ibarettir ve hiç atış gerekmez. $n_0 = 0$ olsun. Ağacı düzey düzey kurarız. $k$'den küçük bütün derinliklerin tamamlandığını ve $k - 1$ derinliğindeki $r$ düğümün yaprak olmadığını varsayalım. O zaman $k$ derinliğinde $2r$ düğüm vardır. $k$ derinliğine gelme olasılığı $2r \cdot 2^{-k}$'dir ve bu, yukarıdaki yaprakların geriye bıraktığıdır:
$$ 2 r \cdot 2^{-k} = 1 - \sum_{j < k} n_j 2^{-j} = \sum_{j \ge k} n_j 2^{-j} \ge n_k 2^{-k} . $$
Dolayısıyla $n_k \le 2r$ olur ve $n_k$ yaprak için yer vardır. $k$ derinliğindeki öbür düğümlerin her biri iki çocuk alır. Geriye hiç düğüm kalmazsa ağaç tamamlanmıştır. Yaprakların toplam olasılığı 1'dir, dolayısıyla yürüyüş 1 olasılıkla sona erer. $x$ harfi $\sum_k b_k(x) 2^{-k} = p(x)$ olasılığını alır.

*Madde 2: ortalama derinlik.* $x$ harfi ortalama derinliğe $\nu(p(x))$ ekler; burada $\nu(p) = \sum_k k \, b_k 2^{-k}$ ve $p = \sum_k b_k 2^{-k}$'dir. İddiamız şudur:
$$ \nu(p) < p \log \frac1p + 2p \qquad \text{şu değerler için: } 0 < p \le 1 . $$ {#eq:entr-digits}
$p = 1$ için bu, $0 < 2$ demektir. $0 < p < 1$ olsun ve ilk 1 basamağı $m \ge 1$ yerinde dursun. Sonlu biçim olduğunda onu aldık, dolayısıyla $p < 2^{-(m-1)}$ ve $p \log(1/p) > (m - 1) p$ olur. Buradan
$$ \nu(p) - p \log \frac1p - 2p < \nu(p) - (m + 1) p = \sum_{k \ge m} (k - m - 1) \, b_k 2^{-k} . $$
$k = m$ yeri $-2^{-m}$ verir, $k = m + 1$ yeri ise 0 verir. Daha sonraki, $i \ge 2$ olmak üzere $k = m + i$ yerleri en çok şunu verir:
$$ \sum_{i \ge 2} (i - 1) 2^{-m-i} = 2^{-m} \cdot \frac12 \sum_{j \ge 1} j \, 2^{-j} = 2^{-m} . $$
Dolayısıyla toplam en çok 0'dır ve @eq:entr-digits geçerlidir.

Şimdi @eq:entr-digits eşitsizliğini $p$'nin desteği üzerinden toplayın. Sağ tarafın toplamı sonludur ve $H(p) + 2$'dir. İki tarafın farkları her harf için pozitiftir, dolayısıyla toplamları da pozitiftir; bu, sonsuz sayıda harf için de böyledir. Buradan $\mathbb{E}[N] = \sum_x \nu(p(x)) < H(p) + 2$ olur.
:::

$H(p)$ sonlu olsun. O zaman madde 1'de eşitlik ancak ve ancak desteğin her harfinin tek bir yaprağı varsa geçerlidir, çünkü o zaman $2^{-d(\ell)} = p(x)$ olur. Böyle bir ağaç ancak ve ancak her pozitif olasılık, $d \ge 0$ bir doğal sayı olmak üzere, $2^{-d}$ biçimindeyse vardır. Sekiz at böyle bir durumdur. @exr:entr-optimal-tree alıştırmasında, basamakların ağacının her dağılım için en iyi ağaç olduğunu ispatlarsınız. Dolayısıyla en küçük ortalama atış sayısı $\sum_x \nu(p(x))$'tir.

::: example ex:entr-die-coins (Madenî paradan zar)
Bir yol, parayı üç kez atmak, sekiz sonucun altısını kullanmak ve öbür ikisinden sonra yeniden başlamaktır. Bir tur $\frac34$ olasılıkla başarılı olur, dolayısıyla ortalama $3 \cdot \frac43 = 4$ atıştır.

Basamakların ağacı daha iyidir. $\frac16 = 0.0010101\ldots$ olur ve 1 basamağı 3, 5, 7 ve benzeri yerlerde bulunur. Dolayısıyla bu derinliklerin her birinde altı yaprak vardır ve
$$ \mathbb{E}[N] = 6 \Big( \frac38 + \frac5{32} + \frac7{128} + \cdots \Big) = \frac{11}3 = 3.667 . $$
Entropi $\log 6 = 2.585$'tir. Tasarruf, ilk yolun çöpe attığı iki sonuçtan gelir: bunlar hâlâ hilesiz bir bittir.
:::

Teoremdeki 2 sayısı daha küçük olabilir mi? Hayır. $(2^{-n}, 1 - 2^{-n})$ dağılımı için $1 - 2^{-n}$ sayısının basamakları $n$ tane 1'dir ve en iyi ağacın ortalaması $2 - 2^{1-n}$'dir. $n = 10$ için bu 1.998'dir, ama entropi yalnızca $h(2^{-10}) = 0.011$'dir. Bir harf için maliyet entropiden uzak olabilir. Uzun bir kelime için olamaz. $H(X)$ sonlu olsun. $X$'in $n$ bağımsız kopyasını aynı ağaçta üretmek için ortalama olarak $n H(X) + 2$'den az atışa ihtiyacımız vardır (@ex:entr-copies). Dolayısıyla her harfin maliyeti $H(X) + \frac2n$'den küçüktür.

## Program

Program ağacı saklamaz. Bulunduğu derinliğin düğümleri arasındaki yerinin numarasını, yani `node` değerini tutar ve yaprakları öne alır. Bu numara $n_k$'den küçükse yürüyüş bir yaprağa gelmiştir.

```go file=examples/P5/entropy/entropy.go region=walk
// Walk makes a letter x with the chance w[x]/total, where total is the sum
// of the weights, and says how many fair flips it used.
func Walk(w []int, flip func() int) (letter, flips int) {
    total := 0
    rest := make([]int, len(w))
    for x := range w {
        total += w[x]
        rest[x] = w[x]
    }
    node := 0 // our place among the free nodes and leaves of this depth
    for depth := 0; ; depth++ {
        for x := range rest {
            if rest[x] >= total { // the digit of p(x) at this place is 1
                rest[x] -= total
                if node == 0 {
                    return x, depth
                }
                node--
            }
            rest[x] *= 2
        }
        node = 2*node + flip()
    }
}
```

::: check chk:entr-coins
1. $(\frac12, \frac14, \frac18, \frac18)$ dağılımı için en iyi ağacı çizin. Ortalama derinliği nedir?
2. $\frac38$ ve $\frac58$ sayılarının basamakları 0.011 ve 0.101'dir. $(\frac38, \frac58)$ dağılımı için en küçük ortalama atış sayısını hesaplayın ve onu $h(\frac38) = 0.954$ ile karşılaştırın.
3. İspat neden basamakların sonlu biçimine ihtiyaç duyar?
:::
