---
title: "Nilradikal ve radikal"
source: content/A7-commutative-algebra/01-prime-spectrum/02-prsp-radical.md
source_hash: "0653b151"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A = \mathbb{Z}/12$ alalım. Karşılık teoremi gereğince (A4, @thm:rquo-correspondence) $A$'nın asal idealleri, $\mathbb{Z}$'nin $12$'yi içeren asallarının, yani $(2)$ ve $(3)$'ün görüntüleridir. Dolayısıyla $\operatorname{Spec}\mathbb{Z}/12$'nin iki noktası vardır. $a \in A$'nın $(2)$'deki değeri $a \bmod 2$, $(3)$'teki değeri ise $a \bmod 3$'tür. Her iki değeri de $0$ olan elemanlar $6$'nın katları, yani $0$ ve $6$'dır. Bunlar aynı zamanda $A$'nın nilpotent elemanlarıdır (A4, @def:rng-nilpotent): $A$ içinde $6^2 = 36 = 0$'dır ve $a^n = 0$ ise $12$, $a^n$'yi böler, dolayısıyla $2$ ve $3$, $a$'yı böler. @fig:prsp-z12 on iki elemanı iki değerlerine göre gösterir.

::: figure fig:prsp-z12 {fig=a7-prsp-z12 width=0.85}
$\mathbb{Z}/12$'nin on iki elemanı, $\operatorname{Spec}\mathbb{Z}/12$'nin iki noktasındaki değerlerine göre yerleştirilmiş: yatayda $a \bmod 2$, düşeyde $a \bmod 3$ değeri. Her konumda, farkları $6$ olan iki eleman bulunur. Değeri $(0, 0)$ olan konumda $0$ ve $6$ nilpotenti vardır.
:::

Yani değerler elemanı belirlemez: $a$ ile $a + 6$ her iki noktada da aynı değerleri alır.

::: definition def:prsp-nilradical (Nilradikal)
Bir $A$ halkasının nilpotent elemanlarının $\operatorname{nil}(A)$ kümesine $A$'nın **nilradikal**i (nilradical) denir.
:::

::: lean def:prsp-nilradical
:::

Nilradikal bir idealdir. $f^m = 0$ ve $g^n = 0$ ise $(f + g)^{m + n - 1}$'in her $\binom{m + n - 1}{i} f^i g^{m + n - 1 - i}$ teriminde $i \ge m$ ya da $m + n - 1 - i \ge n$'dir, dolayısıyla terim $0$'dır. Her $a \in A$ için de $(af)^m = a^m f^m = 0$'dır. $A/\operatorname{nil}(A)$ bölüm halkasının sıfırdan farklı nilpotenti yoktur: $f^n \in \operatorname{nil}(A)$ ise bir $m$ için $f^{nm} = 0$'dır, dolayısıyla $f \in \operatorname{nil}(A)$'dır.

::: theorem thm:prsp-nilradical (Nilradikal asalların kesişimidir)
Her $A$ halkası için
$$ \operatorname{nil}(A) = \bigcap_{\mathfrak{p} \in \operatorname{Spec} A} \mathfrak{p} . $$ {#eq:prsp-nilradical}
Dolayısıyla $f \in A$, ancak ve ancak $f$ nilpotent ise $\operatorname{Spec} A$'nın her noktasında sıfır olur.
:::

::: proof
$f$ nilpotent, $f^n = 0$ ve $\mathfrak{p}$ bir asal olsun. O zaman $f^n \in \mathfrak{p}$'dir ve $\mathfrak{p}$ asal olduğundan $n$ üzerinden tümevarım $f \in \mathfrak{p}$ verir.

Şimdi $f$ nilpotent olmayan bir eleman olsun. $f$'yi içermeyen bir asal buluruz. $S = \{1, f, f^2, \dots\}$ olsun; bu küme $0$'ı içermez. $\Sigma$, $A$'nın $I \cap S = \emptyset$ olan $I$ ideallerinin, kapsamayla sıralanmış kümesi olsun. $(0)$'ı içerir. $\Sigma$'da boş olmayan bir zincirin birleşimi bir idealdir ve $S$ ile kesişmez, dolayısıyla $\Sigma$ içinde bir üst sınırdır. Zorn lemması gereğince (A2, @thm:fld-zorn) $\Sigma$'nın bir maksimal elemanı $\mathfrak{p}$ vardır.

$\mathfrak{p}$'nin asal olduğunu gösterelim. $1 \in S$ olduğundan $\mathfrak{p}$, $A$ değildir. $a, b \notin \mathfrak{p}$ olsun. $\mathfrak{p} + (a)$ ve $\mathfrak{p} + (b)$ idealleri $\mathfrak{p}$'den büyüktür, dolayısıyla $\Sigma$ içinde değildir ve $S$ ile kesişir. Dolayısıyla bazı $x, y \in \mathfrak{p}$ ve $r, s \in A$ için $f^m = x + ra$ ve $f^n = y + sb$'dir. O zaman
$$ f^{m + n} = xy + xsb + ray + rs\,ab \in \mathfrak{p} + (ab) . $$
$ab \in \mathfrak{p}$ ise bu, $f^{m + n}$'yi $\mathfrak{p}$'nin içine koyar; bu ise $\mathfrak{p} \cap S = \emptyset$ ile çelişir. Dolayısıyla $ab \notin \mathfrak{p}$'dir ve $\mathfrak{p}$ asaldır. $f$'yi içermez.
:::

::: lean thm:prsp-nilradical
:::

Sıfır halkası için @eq:prsp-nilradical eşitliğinin her iki tarafı da bütün halkadır, çünkü $A$'nın ideallerinin boş kesişimi $A$'dır. İspat, maksimal ideallerin var olduğunun ispatını (A4, @prop:rquo-maximal-exists), $1$ elemanının yerine $S$ kümesini koyarak izler.

::: definition def:prsp-radical (Bir idealin radikali)
$I$, $A$'nın bir ideali olsun. $I$ için **idealin radikali** (radical of an ideal) şudur:
$$ \operatorname{rad}(I) = \{ f \in A : f^n \in I \text{, şu tam sayılardan biri için: } n \ge 1 \} . $$
:::

::: lean def:prsp-radical
:::

Yani $\operatorname{nil}(A) = \operatorname{rad}(0)$'dır. $\pi : A \to A/I$ bölüm dönüşümü olsun. O zaman $f \in \operatorname{rad}(I)$ olması ancak ve ancak $\pi(f)$ nilpotent ise doğrudur, dolayısıyla $\operatorname{rad}(I) = \pi^{-1}(\operatorname{nil}(A/I))$'dır. Bu, $\operatorname{rad}(I)$'nın $I$'yı içeren bir ideal olduğunu gösterir. A4 aynı ideal için $\sqrt{I}$ yazar.

::: corollary cor:prsp-radical-primes (Radikal, üstteki asalların kesişimidir)
$I$, $A$'nın bir ideali olsun. O zaman $\operatorname{rad}(I)$, $A$'nın $I$'yı içeren asal ideallerinin kesişimidir.
:::

::: proof
Karşılık teoremi gereğince $\mathfrak{p} \mapsto \pi(\mathfrak{p})$, $I$'yı içeren ideallerden $A/I$'nın ideallerine bir birebir eşlemedir. $(A/I)/\pi(\mathfrak{p}) \cong A/\mathfrak{p}$ olduğundan bu eşleme, $I$'yı içeren asalları $A/I$'nın asallarıyla eşler (A4, @thm:rquo-prime-maximal). Şimdi $f \in \operatorname{rad}(I)$ olması ancak ve ancak $\pi(f)$ nilpotent ise doğrudur. @thm:prsp-nilradical gereğince bu, ancak ve ancak her $\mathfrak{p} \supseteq I$ asalı için $\pi(f) \in \pi(\mathfrak{p})$ ise sağlanır. $\mathfrak{p} \supseteq I = \ker\pi$ olduğundan bu, $f \in \mathfrak{p}$ demektir.
:::

::: lean cor:prsp-radical-primes
:::

::: definition def:prsp-reduced (İndirgenmiş halka ve radikal ideal)
Bir $A$ halkası için $\operatorname{nil}(A) = 0$ ise $A$'ya **indirgenmiş halka** (reduced ring) denir. $A$'nın bir $I$ ideali için $\operatorname{rad}(I) = I$ ise $I$'ya **radikal ideal** (radical ideal) denir.
:::

::: lean def:prsp-reduced
:::

Bir $I$ ideali ancak ve ancak $A/I$ indirgenmiş ise radikaldir. Her asal ideal radikaldir ve radikal ideallerin her kesişimi de öyledir, çünkü $f^n \in \bigcap I_j$ olması her $j$ için $f \in I_j$ verir. @cor:prsp-radical-primes gereğince radikal idealler tam olarak asal ideallerin kesişimleridir. Bir tamlık bölgesi indirgenmiştir, tamlık bölgelerinin bir çarpımı da öyledir. Her $A$ halkası için $A/\operatorname{nil}(A)$ bölüm halkası indirgenmiştir.

::: example ex:prsp-radical-zn ($\mathbb{Z}$ ve $k[x]$ içinde radikaller)
$p_i$'ler farklı asallar ve bütün $e_i \ge 1$ olmak üzere $n = p_1^{e_1} \cdots p_r^{e_r}$ olsun. $\mathbb{Z}$'nin $(n)$'yi içeren asalları $(p_1), \dots, (p_r)$'dir, dolayısıyla $\operatorname{rad}(n) = (p_1) \cap \dots \cap (p_r) = (p_1 \cdots p_r)$'dir. Dolayısıyla $\mathbb{Z}/n$'nin nilradikali $p_1 \cdots p_r$ ile üretilen idealdir ve $\mathbb{Z}/n$ ancak ve ancak $n$ karesiz ise indirgenmiştir. $n = 12$ için bu $(6)$'yı verir, $n = 72 = 2^3 \cdot 3^2$ için yine $(6)$'yı verir. $k[x]$ içinde $(f)$'nin radikali, $f$'nin farklı monik indirgenemez çarpanlarının çarpımıyla üretilir. Yani $\operatorname{rad}(x^3 - x^2) = (x^2 - x)$'tir.
:::

::: example ex:prsp-embedded (Gömülü noktası olan bir doğru)
$k[x, y]$ içinde $I = (x^2, xy)$ olsun; bu, @sec:a7-rings kısmındaki halkalardan biridir. $x^2$'yi içeren bir asal $x$'i içerir. Dolayısıyla $I$'yı içeren asallar $x$'i içeren asallardır ve $(x)$ asal olduğundan $\operatorname{rad}(I) = (x)$'tir. $A = k[x, y]/I$ içinde nilradikal, $\bar{x}$ sınıfının idealidir. $x \notin I$ olduğundan $0$ değildir, ama $\bar{x}^2 = 0$'dır. Bölüm 4, $I$'nın orijinde $(x)$ doğrusunun ötesinde ne tuttuğunu açıklar: bir gömülü asal.
:::

## $\mathbb{Z}/n$'nin spektrumunu hesaplamak

@ex:prsp-radical-zn bir programa dönüşür. $n$'nin çarpanlara ayrılışı her şeyi verir.

::: algorithm alg:prsp-primes-zn ($\mathbb{Z}/n$'nin asalları ve nilradikali)
Girdi: bir $n \ge 2$ tam sayısı. Çıktı: $\mathbb{Z}/n$'nin asal idealleri, $\operatorname{nil}(\mathbb{Z}/n)$'nin bir üreteci ve $\mathbb{Z}/n$'nin indirgenmiş olup olmadığı.

1. $\sqrt{n}$'ye kadar deneme bölmesiyle $n$'nin farklı $p_1, \dots, p_r$ asal çarpanlarını bulun.
2. $\mathbb{Z}/n$'nin $(p_1), \dots, (p_r)$ ideallerini döndürün.
3. Nilradikalin üreteci olarak $p_1 \cdots p_r \bmod n$'yi döndürün.
4. $\mathbb{Z}/n$'nin ancak ve ancak $p_1 \cdots p_r = n$ ise indirgenmiş olduğunu döndürün.
:::

$n = 360 = 2^3 \cdot 3^2 \cdot 5$ için program $(2), (3), (5)$ asallarını ve $30$ üretecini döndürür. $n = 30$ için $30$ karesiz olduğundan $0$ döndürür. Deneme bölmesi yaklaşık $\sqrt{n}$ adım alır.

```go file=examples/A7/spec/spec.go region=primes-zn
ps := rings.PrimeFactors(n) // the primes (p) of Z that contain n
r := 1
for _, p := range ps {
    r *= p // r is the product of the distinct primes, so (r) is the intersection of the (p)
}
return ZnSpectrum{Primes: ps, Nil: r % n, Reduced: r == n}
```


::: pitfall
İki radikal idealin toplamı radikal olmak zorunda değildir. $k[x, y]$ içinde $(y)$ ve $(y - x^2)$ idealleri asaldır; bunlar doğru ve paraboldür. Toplamları $(y, x^2)$'dir ve $x^2$'yi içerir ama $y = 0$ koymanın gösterdiği gibi $x$'i içermez. Toplam, parabolün orijinde doğruya değdiğini hatırlar. Radikali $(x, y)$'dir.
:::

::: check chk:prsp-radical
1. $\mathbb{Z}/100$'ün nilradikalini ve onun içinde sıfırdan farklı bir nilpotent bulun.
2. $(x^2 + 1)$, $\mathbb{R}[x]$'in bir radikal ideali midir? Ya $(x^2 - 2x + 1)$?
3. Nilpotent bir eleman neden $\operatorname{Spec} A$'nın her noktasında sıfır olur? Bir satırla yanıtlayın.
:::
