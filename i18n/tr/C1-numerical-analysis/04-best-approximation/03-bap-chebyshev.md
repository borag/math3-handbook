---
title: Chebyshev polinomları
source: content/C1-numerical-analysis/04-best-approximation/03-bap-chebyshev.md
source_hash: "25777257"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3'ün hata formülü (@thm:itp-error), $\ell(x) = (x - x_0) \cdots (x - x_n)$ düğüm polinomunu içerir. Bu, derecesi $n + 1$ olan bir monik polinomdur. Sınırın her pürüzsüz $f$ için küçük olması amacıyla düğümleri, $\lVert \ell \rVert_\infty$ olabildiğince küçük olacak biçimde seçmeliyiz. O hâlde şunu soruyoruz: derecesi $n$ olan hangi monik polinomun $[-1, 1]$ üzerinde maksimum normu en küçüktür? @fig:bap-monic içindeki resim, derecesi 5 olan iki adayı karşılaştırır.

::: figure fig:bap-monic {fig=c1-bap-monic width=0.75}
$[-1, 1]$ üzerinde derecesi 5 olan iki monik polinom. Sıfırları eşit aralıklı olan $x(x^2 - 1)(x^2 - \frac{1}{4})$ polinomu (siyah) uçlara yakın $0.1135$ değerine ulaşır. $2^{-4} T_5$ polinomu (vurgulu) kesikli $\pm \frac{1}{16}$ doğruları arasında kalır ve onlara altı noktada (noktalar), sırayla dokunur.
:::

Cevap ikincisidir: ölçeklenmiş bir Chebyshev polinomu. N3 bu polinomlarla Weierstrass teoreminin ispatında karşılaşır (@def:sw-chebyshev-polynomial). Burada onların cebirine ihtiyacımız var.

## Tanım ve indirgeme bağıntısı

::: definition def:bap-chebyshev-t (Chebyshev polinomları)
$n \ge 0$ için $T_n$ Chebyshev polinomu, $[-1, 1]$ üzerinde şu eşitlikle tanımlanan fonksiyondur:
$$ T_n(\cos \theta) = \cos n\theta \qquad (0 \le \theta \le \pi) . $$ {#eq:bap-chebyshev-t}
:::

::: lean def:bap-chebyshev-t
:::

Buna göre $T_0 = 1$ ve $T_1 = x$. $\cos (n + 1)\theta + \cos (n - 1)\theta = 2 \cos \theta \cos n\theta$ özdeşliği şu indirgeme bağıntısını verir:
$$ T_{n + 1}(x) = 2x \, T_n(x) - T_{n - 1}(x) \qquad (n \ge 1) . $$ {#eq:bap-chebyshev-rec}
Tümevarımla, $T_n$ derecesi $n$ olan bir polinomdur. $n \ge 1$ için baş katsayısı $2^{n - 1}$'dir ve $T_n$, $n$'ye göre çift ya da tektir. İlk polinomlar şunlardır:
$$ T_2 = 2x^2 - 1 , \qquad T_3 = 4x^3 - 3x , \qquad T_4 = 8x^4 - 8x^2 + 1 . $$
İndirgeme bağıntısı, $T_0(x), \dots, T_n(x)$ değerlerini tek bir noktada hesaplamanın da yoludur:

```go file=examples/C1/approx/approx.go region=chebyshev-recurrence
t := make([]float64, n+1)
t[0] = 1
if n > 0 {
    t[1] = x
}
for k := 1; k < n; k++ {
    t[k+1] = 2*x*t[k] - t[k-1]
}
return t
```

Paketin testi, $n \le 20$ için beş açıda $T_n(\cos \theta) = \cos n\theta$ eşitliğini $10^{-13}$ duyarlıkla kontrol eder.

## Sıfırlar, ekstremumlar ve ortogonallik

@eq:bap-chebyshev-t gereğince $T_n$ polinomunun $n$ tane sıfırı şunlardır:
$$ \xi_j = \cos \frac{(2j - 1)\pi}{2n} \qquad (j = 1, \dots, n) , $$ {#eq:bap-chebyshev-zeros}
ve $T_n$, $[-1, 1]$ üzerinde $\pm 1$ ekstrem değerlerini $\eta_j = \cos(j\pi/n)$, $j = 0, \dots, n$ olan $n + 1$ noktada alır ve $T_n(\eta_j) = (-1)^{j}$ olur. $\eta_j$ noktaları Bölüm 3'ün Chebyshev noktalarıdır (@def:itp-chebyshev-points). @fig:bap-chebyshev-t içindeki resim, $T_5$ polinomunun sıfırlarıyla ve ekstremumlarıyla birlikte $T_1, \dots, T_5$ polinomlarını gösterir.

::: figure fig:bap-chebyshev-t {fig=c1-bap-chebyshev-t width=0.75}
$[-1, 1]$ üzerinde $T_1, \dots, T_4$ (gri) ve $T_5$ (vurgulu) Chebyshev polinomları. İçi boş daireler $T_5$ polinomunun beş sıfırı, noktalar ise $\pm 1$ değerlerini dönüşümlü işaretlerle aldığı altı ekstrem noktadır.
:::

$x = \cos \theta$, $dx = -\sin \theta \, d\theta$ dönüşümü $(1 - x^2)^{-1/2}$ ağırlığını $d\theta$'ya çevirir:
$$ \int_{-1}^{1} \frac{T_j(x) T_k(x)}{\sqrt{1 - x^2}} \, dx = \int_0^{\pi} \cos j\theta \cos k\theta \, d\theta = \begin{cases} 0 , & j \ne k , \\ \pi/2 , & j = k \ge 1 , \\ \pi , & j = k = 0 . \end{cases} $$ {#eq:bap-chebyshev-orth}
Demek ki $T_k$ polinomları, $(-1, 1)$ üzerinde $(1 - x^2)^{-1/2}$ ağırlığına göre ortogonal polinomlardır ve @eq:bap-chebyshev-rec, ölçek farkıyla onların üç terimli indirgeme bağıntısıdır (@thm:bap-three-term). @eq:bap-chebyshev-zeros ile verilen sıfırlar, @prop:bap-zeros-real önermesinin öngördüğü gibi gerçek, basit ve $(-1, 1)$ içindedir.

$[-1, 1]$ dışında kosinüslerle tanım geçerli olmaz ama polinom yine de tanımlıdır. $\lvert x \rvert \ge 1$ için
$$ T_n(x) = \frac{1}{2} \Bigl( \bigl( x + \sqrt{x^2 - 1} \bigr)^{n} + \bigl( x - \sqrt{x^2 - 1} \bigr)^{n} \Bigr) , $$ {#eq:bap-chebyshev-outside}
çünkü iki taraf da aynı $T_0$ ve $T_1$ ile indirgeme bağıntısını sağlar. Böylece $T_n(1.1) \approx \frac{1}{2} (1.558)^{n}$ olur: aralığın dışında polinom üstel olarak büyür. Bölüm 8 bu büyümeyi, eşlenik gradyan yönteminin hatasını sınırlamak için kullanır.

## En küçüklük özelliği

::: theorem thm:bap-chebyshev-minimal (Chebyshev polinomlarının en küçüklük özelliği) {lean="none: Mathlib has the Chebyshev polynomials, but not their minimal property in the maximum norm"}
$n \ge 1$ olsun. Derecesi $n$ olan her monik $p$ polinomu şu eşitsizliği sağlar:
$$ \max_{-1 \le x \le 1} \lvert p(x) \rvert \ge 2^{1 - n} , $$
ve eşitlik $p = 2^{1 - n} T_n$ için sağlanır.
:::

::: proof
$t = 2^{1 - n} T_n$ polinomu monik ve $\lVert t \rVert_\infty = 2^{1 - n}$'dir. Monik bir $p$ polinomunun $\lVert p \rVert_\infty < 2^{1 - n}$ sağladığını varsayalım ve $q = t - p$ alalım. İkisi de monik olduğundan $\deg q \le n - 1$ olur. Ekstrem noktalarda $t(\eta_j) = (-1)^{j} 2^{1 - n}$ ve $\lvert p(\eta_j) \rvert < 2^{1 - n}$ olduğundan $q(\eta_j)$ sıfırdan farklıdır ve işareti $(-1)^{j}$'dir. İşaretler $\eta_0 > \eta_1 > \dots > \eta_n$ olan $n + 1$ noktada dönüşümlü olduğundan, ara değer teoremiyle $q$ polinomunun $n$ aralığın her birinde bir sıfırı vardır. Derecesi en çok $n - 1$ olan ve $n$ sıfırı bulunan bir polinom $0$'dır. O hâlde $t = p$ olur ve bu, $\lVert p \rVert_\infty < \lVert t \rVert_\infty$ ile çelişir.
:::

Teorem, $2^{1 - n} T_n$ polinomunun normu en küçük olan bir monik polinom olduğunu söyler. Böyle başka polinom yoktur: @sec:bap-minimax, maksimum normunda en iyi yaklaşımın tek olduğunu gösterir ve $x^{n} - 2^{1 - n} T_n$, $x^{n}$ için $\mathcal{P}_{n - 1}$ içinden en iyi yaklaşımdır. Bir $[a, b]$ aralığında $x = \frac{a + b}{2} + \frac{b - a}{2} s$ dönüşümü, en küçük norm olarak $2 \bigl( \frac{b - a}{4} \bigr)^{n}$ değerini verir.

Düğüm polinomu için teorem, $[-1, 1]$ içindeki herhangi $n + 1$ düğüm için $\lVert \ell \rVert_\infty \ge 2^{-n}$ verir. Eşitlik $T_{n + 1}$ polinomunun sıfırları için sağlanır, bu durumda $\ell = 2^{-n} T_{n + 1}$ olur. Bu düğümlerle @thm:itp-error şunu verir:
$$ \lVert f - p_n \rVert_\infty \le \frac{\lVert f^{(n + 1)} \rVert_\infty}{2^{n} (n + 1)!} , $$ {#eq:bap-chebyshev-nodes}
bu biçimdeki en iyi sınır budur. Bölüm 3'ün ekstrem noktaları $\eta_j$, $\lVert \ell \rVert_\infty \le 2^{1 - n}$ verir. Bu, en küçük değerin en çok 2 katıdır ve en çok bir bite mal olur. Eşit aralıklı düğümlerde $\lVert \ell \rVert_\infty$, en küçük değerin, $n$ ile üstel olarak büyüyen bir katıdır. $n = 4$ için bu oran şimdiden $0.1135/0.0625 = 1.8$'dir. Bir karşı örnek: teorem yalnızca maksimum normu hakkındadır. $w = 1$ ile $[-1, 1]$ üzerinde 2-normunda normu en küçük olan monik polinom, @prop:bap-unique-2-norm gereğince Legendre polinomu $P_n$'nin bir katıdır.

::: pitfall pit:bap-chebyshev-leading
$T_n$ polinomunun kendisi monik değildir: baş katsayısı $2^{n - 1}$'dir. “$T_n$, $[-1, 1]$ üzerindeki en küçük polinomdur” iddiası bu hâliyle yanlıştır, çünkü $\lVert T_n \rVert_\infty = 1$ ve sıfır polinomu daha küçüktür. En küçüklük özelliği monik polinomları, ya da aynı anlama gelmek üzere baş katsayısı aynı olan polinomları karşılaştırır.
:::

::: check chk:bap-chebyshev
1. @eq:bap-chebyshev-rec ile $T_5$ polinomunu hesaplayın ve $T_5(\cos \frac{\pi}{5}) = -1$ olduğunu kontrol edin.
2. Derecesi 3 olan monik $p$ polinomları için $[0, 2]$ üzerinde $\lVert p \rVert_\infty$ değerinin alabileceği en küçük değer nedir?
3. $[-1, 1]$ üzerinde $\sin$ fonksiyonunu $T_6$ polinomunun 6 sıfırında interpole ederken hatayı sınırlamak için @eq:bap-chebyshev-nodes kullanın.
:::
