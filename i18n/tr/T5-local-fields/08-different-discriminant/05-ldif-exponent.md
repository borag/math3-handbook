---
title: "Hangi üsler olabilir?"
source: content/T5-local-fields/08-different-discriminant/05-ldif-exponent.md
source_hash: "2bf6bee4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bundan sonra $\ell/k$ ayrılabilir olsun. $e$ verilmişse $d(L/K)$ üssü serbest değildir. Her şeyin bir polinomun katsayılarından okunabildiği tam dallanan durumla başlıyoruz.

::: proposition prop:ldif-eisenstein (Bir Eisenstein polinomundan üs) {lean="none: the proof is long and is left to a later pass"}
$L/K$, derecesi $n$ olan, tam dallanan ayrılabilir bir genişleme olsun ve $a_n = 1$ olmak üzere $g(x) = \sum_{i = 0}^n a_ix^i$, bir $\Pi$ yerel üretecinin minimal polinomu olsun. O zaman
$$ d(L/K) = \min_{1 \leq i \leq n} v_L(ia_i\Pi^{i - 1}) = \min_{1 \leq i \leq n} \bigl( n\,v_K(ia_i) + i - 1 \bigr) . $$ {#eq:ldif-eisenstein}
:::

::: proof
@thm:lunr-eisenstein gereğince $\mathcal{O}_L = \mathcal{O}_K[\Pi]$'dir. Demek ki @prop:ldif-derivative gereğince $d(L/K)$, $g'(\Pi) = \sum_i ia_i\Pi^{i - 1}$'in değerlemesidir. $ia_i$ sayısı $K$'dedir ve $v_L$ değerlemesi $n$'nin bir katıdır ya da $\infty$'dur. Demek ki $0$ olmayan terimlerin değerlemeleri $n$ modülünde farklı sınıflardadır ve en küçüğü toplamın değerlemesidir.
:::

Demek ki @lem:lunr-discriminant lemmasının, Serre kütle formülünde sayılan $d(L)$ sayısı diferentin üssüdür.

::: theorem thm:ldif-exponent (Üs için sınırlar) {lean="none: this library has only a lower bound for the exponent"}
$L/K$, kalan sınıfı cismi genişlemesi ayrılabilir olan sonlu ayrılabilir bir genişleme olsun.

1. $L/K$ uysal ise $d(L/K) = e - 1$'dir.
2. $L/K$ vahşi ise
$$ e \leq d(L/K) \leq e - 1 + v_L(e) . $$ {#eq:ldif-bounds}
:::

::: proof
$L_0$, $K$'nin $L$ içindeki en büyük dallanmamış genişlemesi olsun (@cor:lunr-inertia-field). @thm:ldif-unramified gereğince $d(L_0/K) = 0$'dır. Demek ki kule kuralı gereğince $d(L/K) = d(L/L_0)$'dır. Şimdi $L/L_0$ tam dallanır ve derecesi $e$'dir; onun için $n = e$ ile @prop:ldif-eisenstein önermesini kullanıyoruz.

$i = n$ olan terim $v_L(e) + e - 1$'dir. Demek ki bu her durumda bir üst sınırdır. $i < n$ için $a_i$ katsayısı $L_0$'ın yerel üretecine bölünür. Demek ki $i$ olan terim en az $n + i - 1 \geq e$'dir.

$L/K$ uysal ise $v_L(e) = 0$'dır ve $i = n$ olan terim $e - 1$'dir. En küçük olan odur. $L/K$ vahşi ise kalan sınıfı cisminin karakteristiği $e$'yi böler. Demek ki $v_L(e) \geq e$'dir ve bütün terimler en az $e$'dir.
:::

1\. madde, T2'nin $e - 1$ üssü üzerine teoremidir (@thm:ramk-different-exponent), ama daha kısa bir ispatla. Yeni olan üst sınırdır. $\mathbb{Q}_p$'nin sonlu bir $K$ genişlemesi için bu, yalnızca $K$ ve $e$'ye bağlı olan sonlu bir sayıdır. Vahşi bir asal için T2'de yalnızca $d \geq e$ sınırı vardı.

::: example ex:ldif-exponents ($\mathbb{Q}_2$ ve $\mathbb{Q}_3$ üzerinde küçük dereceler)
$L/\mathbb{Q}_p$ tam dallansın ve derecesi $n$ olsun. @eq:ldif-eisenstein ile bütün Eisenstein polinomlarından geçiyoruz.

*$p = 2$, $n = 2$.* Terimler $2v(a_1) \geq 2$ ve $2 + 1 = 3$'tür. Demek ki $d$, $2$ ya da $3$'tür.

*$p = 2$, $n = 4$.* Terimler $4v(a_1)$, sonra $2a_2$ göründüğünden $4v(a_2) + 5$, sonra $4v(a_3) + 2$ ve $8 + 3 = 11$'dir. Katsayıların değerlemesi $1$ ya da daha büyüktür. Demek ki terimler en az $4$, $9$ ve $6$'dır ve $4$'lük adımlarla artar. En küçük değer $4, 6, 8, 9, 10$ ya da $11$ olabilir. $5$ ve $7$ sayıları ortaya çıkmaz.

*$p = 3$, $n = 3$.* Terimler $3v(a_1)$, $3v(a_2) + 1$ ve $3 + 2 = 5$'tir. Demek ki $d$, $3$, $4$ ya da $5$'tir.

$n \leq 4$ olan öteki durumlar, $d = n - 1$ ile uysaldır. @fig:ldif-exponents hepsini içerir.
:::

::: figure fig:ldif-exponents {fig=t5-ldif-exponents width=0.95}
$\mathbb{Q}_2$ ve $\mathbb{Q}_3$'ün derecesi $2$, $3$ ve $4$ olan tam dallanan genişlemelerinin $d$ üsleri. İçi dolu bir nokta, ortaya çıkan bir üstür. Çubuk, vahşi durumlarda $e$'den $e - 1 + v_L(e)$'ye gider. İçi boş noktalar, çubuktaki, ortaya çıkmayan sayılardır.
:::

$K$'nin karakteristiği $n$'yi bölmüyorsa üst sınıra ulaşılır: $x^n - \pi$ polinomunda yalnızca $i = n$ olan terim vardır. $e$ alt sınırına ancak ve ancak bir Eisenstein polinomu için $v_K(a_1) = 1$ ise ulaşılır. Sınırlar arasındaki sayıları Ore belirledi [@ore1926]; bu bölümün notları onun koşulunu verir.

::: example ex:ldif-characteristic-p ($p$ karakteristiğinde sınır yoktur)
$K = \mathbb{F}_p((t))$ ve $m \geq 1$, $p$ ile aralarında asal olmak üzere $y^p - y = t^{-m}$ ile $L = K(y)$ olsun. @exr:lrmg-artin-schreier gereğince $L/K$ tam dallanır, derecesi $p$ ve biricik sıçraması $m$'dir. Demek ki Hilbert formülü şunu verir:
$$ d(L/K) = (p - 1)(m + 1) . $$
Bu sayı sınırlı değildir. Teoremin üst sınırı burada hiçbir şey söylemez: $p$ karakteristiğinde $v_L(p) = v_L(0) = \infty$'dur. Eksik olan sınır, $K$'nin derecesi $p$ olan sonsuz sayıda genişlemesinin, $\mathbb{Q}_p$'nin ise sonlu sayıda genişlemesinin olmasının bir nedenidir (@thm:lunr-finitely-many).
:::

::: algorithm alg:ldif-exponent (Diferentin üssü)
Girdi: bir $p$ asalı ve $\mathbb{Z}_p$ üzerinde, derecesi $n$ olan bir $g(x) = \sum_i a_ix^i$ Eisenstein polinomu. Çıktı: bir kökün $L$ cisminin $d(L/\mathbb{Q}_p)$ üssü.

1. $a_i \neq 0$ olan $i = 1, \dots, n$ için $n\,v_p(ia_i) + i - 1$'i hesaplayın.
2. Bu sayıların en küçüğünü döndürün.
:::

```go file=examples/T5/different/different.go region=exponent
// Exponent returns the exponent of the different for the field of a root of
// the Eisenstein polynomial a[0] + a[1]x + ... + a[n]x^n over Z_p.
func Exponent(p int64, a []int64) int {
    n := len(a) - 1
    d := n*val(int64(n), p) + n - 1 // the term with i = n
    for i := 1; i < n; i++ {
        if a[i] != 0 {
            d = min(d, n*val(int64(i)*a[i], p)+i-1)
        }
    }
    return d
}
```

Kesin katsayılar gerekli değildir. Bir $a_i$ katsayısı ancak $n\,v_p(ia_i) + i - 1$, @eq:ldif-bounds içindeki sınırın altındaysa önemlidir. Demek ki $a_i$'leri, yalnızca $n$ ve $p$'ye bağlı olan bir $r$ için $p^r$ modülünde bilmek yeter.

::: check chk:ldif-exponent
1. $x^4 + 2x + 2$'nin, $x^4 + 2x^3 + 2$'nin ve $x^4 - 2$'nin cisimleri için $d(L/\mathbb{Q}_2)$'yi bulun.
2. $\mathbb{Q}_3$'ün derecesi $6$ olan tam dallanan bir genişlemesi için hangi üsler olabilir?
3. $L/\mathbb{Q}_2$ için $e = 2$ ve $f = 3$ olsun. Diskriminant $2$'nin hangi kuvvetleri olabilir?
:::
