---
title: "Uzaklık ve ağırlık"
source: content/D5-coding-theory/01-codes-channel/02-chan-distance.md
source_hash: "a8d8942b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $A$ alfabesi üzerinde aynı uzunluktaki iki $x = x_1 \cdots x_n$ ve $y = y_1 \cdots y_n$ kelimesinin $d(x, y)$ Hamming uzaklığı, $x$ ile $y$'nin farklı olduğu konumların sayısıdır:
$$ d(x, y) = \bigl\lvert \{ i : x_i \ne y_i \} \bigr\rvert . $$ {#eq:chan-distance}
Örneğin $d(10110, 00101) = 3$, çünkü kelimeler 1, 4 ve 5. konumlarda farklıdır. Uzaklık, bir kanalın $x$'i $y$'ye dönüştürmek için değiştirmesi gereken sembolleri sayar.

::: proposition prop:chan-metric (Hamming uzaklığı bir metriktir)
Bütün $x, y, z \in A^n$ kelimeleri için:

1. $d(x, y) \ge 0$'dır ve ancak ve ancak $x = y$ ise $d(x, y) = 0$ olur;
2. $d(x, y) = d(y, x)$;
3. $d(x, z) \le d(x, y) + d(y, z)$.
:::

::: proof
$D(x, y) = \{ i : x_i \ne y_i \}$ olsun; böylece $d(x, y) = |D(x, y)|$ olur. Bu sayım, ancak ve ancak her $i$ için $x_i = y_i$ ise 0'dır; bu, 1. maddedir. $D(x, y) = D(y, x)$ olduğu için 2. madde doğrudur.

3\. madde için $i \in D(x, z)$ olsun. $x_i = y_i$ ve $y_i = z_i$ olsaydı $x_i = z_i$ olurdu, bu ise yanlıştır. Demek ki $i$, $D(x, y) \cup D(y, z)$ kümesindedir. Böylece $D(x, z) \subseteq D(x, y) \cup D(y, z)$ ve
$$ d(x, z) \le |D(x, y) \cup D(y, z)| \le |D(x, y)| + |D(y, z)| = d(x, y) + d(y, z) . $$
:::

::: lean prop:chan-metric
:::

Bu üç özelliğe sahip bir uzaklığa metrik, bir metriği olan bir kümeye de metrik uzay denir. Demek ki $A^n$, Hamming uzaklığıyla birlikte, $q^n$ noktalı bir metrik uzaydır. 3. madde üçgen eşitsizliğidir. N3 (Gerçek Analiz) aynı metriği bir örnek olarak kullanır.

D1'in $Q_n$ [[hypercube-graph|hiperküpünün]] köşeleri uzunluğu $n$ olan ikili kelimelerdir ve yalnız bir yerde farklı olan iki kelime arasında bir ayrıt vardır.

::: example ex:chan-cube (Küpte uzaklık)
$Q_n$'nin iki $x$ ve $y$ köşesinin [[graph-distance|uzaklığı]] $d(x, y)$'dir. $D(x, y)$'nin konumlarını birer birer çevirmek, $x$'ten $y$'ye $d(x, y)$ ayrıtlı bir yoldur. Her ayrıt $d(\cdot, y)$'yi 1 değiştirir, bu yüzden $x$'ten $y$'ye giden her yolun en az $d(x, y)$ ayrıtı vardır. @fig:chan-cube içindeki resimde $000$ ve $111$, aralarındaki uzaklık 3 olan karşılıklı köşelerdir.
:::

::: figure fig:chan-cube {fig=d5-chan-cube width=0.62}
$Q_3$ küpü; aralarındaki uzaklık 1 olan kelimeler bir ayrıtla birleştirilmiştir. Tekrar kodunun $000$ ve $111$ kelimeleri karşılıklı köşelerdedir. Bunların 1 yarıçaplı yuvarları (koyu ve açık) ortak kelime içermez ve birlikte 8 kelimenin hepsini içerir.
:::

## Bir vektörün ağırlığı

Bir cisim üzerinde kelimeleri çıkarabiliriz ve uzaklık bir tek vektörün büyüklüğü olur.

::: definition def:chan-weight (Hamming ağırlığı)
$F$ bir cisim olsun. Bir $x \in F^n$ vektörünün **Hamming ağırlığı** (Hamming weight) $\operatorname{wt}(x)$, sıfırdan farklı koordinatlarının sayısıdır: $\operatorname{wt}(x) = |\{ i : x_i \ne 0 \}|$.
:::

::: lean def:chan-weight
:::

Demek ki $\operatorname{wt}(0110011) = 4$ ve $\operatorname{wt}(x) = d(x, 0)$.

::: proposition prop:chan-weight-distance (Uzaklık farkın ağırlığıdır)
$F$ bir cisim ve $x, y \in F^n$ olsun. O zaman $d(x, y) = \operatorname{wt}(x - y)$. Özel olarak her $z \in F^n$ için $d(x + z, y + z) = d(x, y)$ olur.
:::

::: proof
$x - y$'nin $x_i - y_i$ koordinatı ancak ve ancak $x_i = y_i$ ise 0'dır. İkinci iddia için $(x + z) - (y + z) = x - y$.
:::

::: lean prop:chan-weight-distance
:::

$\mathbb{F}_2$ üzerinde çıkarma toplamadır, bu yüzden $d(x, y) = \operatorname{wt}(x + y)$. Örneğin $10110 + 00101 = 10011$ kelimesinin ağırlığı 3'tür. İkinci iddia, @sec:chan-opening kısmındaki aramanın $000000$'ı koda koymasına izin veren adımdır.

## Hamming yuvarları

::: definition def:chan-ball (Hamming yuvarı)
$x \in A^n$ ve $r \ge 0$ bir tam sayı olsun. $x$ etrafındaki $r$ yarıçaplı **Hamming yuvarı** (Hamming ball) $B(x, r) = \{ y \in A^n : d(x, y) \le r \}$ kümesidir.
:::

::: lean def:chan-ball
:::

$\{0, 1\}^3$ içindeki $B(000, 1)$ yuvarı $\{000, 100, 010, 001\}$'dir; bu, @fig:chan-cube içindeki koyu köşe ve komşularıdır. Bir yuvarın büyüklüğü merkezine bağlı değildir.

::: theorem thm:chan-ball-volume (Bir Hamming yuvarının hacmi)
$A$, $q$ harfli bir alfabe, $x \in A^n$ ve $0 \le r \le n$ olsun. $x$'e uzaklığı tam olarak $i$ olan kelimelerin sayısı $\binom{n}{i} (q - 1)^i$'dir, dolayısıyla
$$ |B(x, r)| = V_q(n, r) = \sum_{i=0}^{r} \binom{n}{i} (q - 1)^i . $$ {#eq:chan-ball-volume}
:::

::: proof
$x$'e uzaklığı $i$ olan bir $y$ kelimesi seçmek için önce $i$ konumdan oluşan $D(x, y)$ kümesini $\binom{n}{i}$ yolla seçin ([[binomial-coefficient|binom katsayıları]]). Sonra bu kümenin her $j$ konumunda $x_j$'den farklı bir harf seçin; bu, toplam $(q - 1)^i$ yolla yapılır. $i = 0, \dots, r$ üzerinden toplayın.
:::

::: lean thm:chan-ball-volume
:::

Örneğin $V_2(7, 1) = 8$, $V_3(4, 1) = 9$ ve $V_2(23, 3) = 2^{11}$'dir; dolayısıyla 3 yarıçaplı $2^{12}$ yuvar $\{0, 1\}^{23}$ kümesini tam olarak doldurabilir. Bölüm 3, Golay kodunun bunu yaptığını gösterir.

Program $V_q(n, r)$'yi büyük tam sayılarla hesaplar ve her terimden sonrakine bir çarpma ve kalansız bir bölmeyle geçer.

::: algorithm alg:chan-ball (Bir Hamming yuvarının hacmi)
1. $v = 0$ ve $t = 1$ olsun
2. $i = 0, 1, \dots, r$ için
3. | $v \leftarrow v + t$ olsun
4. | $t \leftarrow t \, (n - i)(q - 1)/(i + 1)$ olsun
5. $v$'yi döndürün
:::

::: lean alg:chan-ball
:::

```go file=examples/D5/channel/channel.go region=ball
v := new(big.Int)
term := big.NewInt(1) // C(n, i) (q-1)^i, starting at i = 0
for i := 0; i <= min(r, n); i++ {
    v.Add(v, term)
    // C(n, i+1) (q-1)^(i+1) = C(n, i) (q-1)^i (n-i)(q-1)/(i+1), and the division is exact
    term.Mul(term, big.NewInt(int64((n-i)*(q-1))))
    term.Quo(term, big.NewInt(int64(i+1)))
}
return v
```

::: check chk:chan-distance
1. $\mathbb{F}_2^7$ içinde $d(1101001, 0101010)$ ve $\operatorname{wt}(1101001 + 0101010)$ değerlerini hesaplayın.
2. $\{0, 1, 2\}^2$ içinde $B(00, 1)$'in kelimelerini listeleyin ve sayımı @eq:chan-ball-volume ile kontrol edin.
3. @prop:chan-metric önermesinin ispatında, $D(x, z)$'nin $D(x, y) \cup D(y, z)$'den küçük olduğu bir örnek verin.
:::
