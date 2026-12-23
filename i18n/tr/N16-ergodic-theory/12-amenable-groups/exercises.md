---
title: Alıştırmalar
source: content/N16-ergodic-theory/12-amenable-groups/exercises.md
source_hash: "e95be4cc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:flr-intervals {level=1}
$n \ge 1$ için $[0, n)$ aralıklarının ve $[n^2, n^2 + n]$ aralıklarının $\mathbb{Z}$'nin iki Følner dizisi olduğunu ispatlayın.
:::

::: exercise exr:flr-finite {level=1}
$\Gamma$ sonlu bir grup olsun. $\Gamma$ üzerindeki bütün değişmez ortalamaları bulun.
:::

::: exercise exr:flr-sphere {level=1}
$a$ ve $b$ üzerindeki serbest grubun kaç elemanı tam olarak $n$ harflidir? $B_n$ yuvarının büyüklüğünü bundan hesaplayın.
:::

::: exercise exr:flr-diagonal {level=1}
$(1, 1)$ adımı $[0, n)^2$ karesinin hangi oranını değiştirir?
:::

::: exercise exr:flr-not-tempered {level=2}
$F_n = [n^2, n^2 + n]$ aralıklarının ılımlı bir dizi olmadığını ispatlayın.
:::

::: exercise exr:flr-tempered-subsequence {level=2}
Her Følner dizisinin ılımlı bir alt dizisi olduğunu ispatlayın.
:::

::: exercise exr:flr-subexponential {level=2}
$S$, $\Gamma$'yı üreten ve elemanlarının her birinin tersini de içeren sonlu bir küme, $B_n$ de onun yuvarları olsun. Her $c > 1$ için, bütün büyük $n$'lerde $\lvert B_n \rvert \le c^n$ olduğunu varsayın. Yuvarların bir alt dizisinin bir Følner dizisi olduğunu ispatlayın.
:::

::: exercise exr:flr-translates {level=2}
$(F_n)$ bir Følner dizisi, $g_1, g_2, \dots$ de $\Gamma$'nın herhangi elemanları olsun. $(F_ng_n)$'nin bir Følner dizisi olduğunu ispatlayın.
:::

::: exercise exr:flr-two-rotations {level=2}
Lebesgue ölçüsüyle $\mathbb{T}$ çemberi üzerinde $T_{(i,j)}x = x + i\alpha + j\beta$ olsun. $\mathbb{Z}^2$'nin bu etkisinin ancak ve ancak $\alpha$ ya da $\beta$ irrasyonelse ergodik olduğunu ispatlayın.
:::

::: exercise exr:flr-lamplighter {level=3}
$B_n$, $t, t^{-1}, a$ listesi için lambacı grubunun yuvarları olsun. $\lvert B_{2n} \rvert \ge 2^n$ olduğunu ve yuvarların bir Følner dizisi olmadığını ispatlayın.
:::

::: exercise exr:flr-sl2 {level=3}
$\mathrm{SL}_2(\mathbb{Z})$'nin amenabl olmadığını ispatlayın. İpucu: $A = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ ve $B = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$ olsun. $A$'nın kuvvetleri $\lvert x \rvert < \lvert y \rvert$ olan vektörlere ne yapar?
:::

::: exercise exr:flr-heisenberg {level=3}
$\Gamma$, köşegeninde $1$ olan, $3 \times 3$ üst üçgensel tam sayı matrislerinin grubu olsun. Birinci satırı $1, x, z$ ve ikinci satırı $0, 1, y$ olan matris için $(x, y, z)$ yazın. Bir Følner dizisi olan $0 \le x, y < n$, $0 \le z < h_n$ kutularını bulun ve üç üreteç için oranları hesaplayın.
:::

::: exercise exr:flr-ledrappier-patterns {level=3}
Ledrappier sisteminin noktalarının $[0, n)^2$ karesi üzerinde, her biri aynı olasılıkla, tam olarak $2^{2n-1}$ örüntüsü olduğunu ispatlayın. $\zeta$, $X$'in sonlu bir bölüntüsü ve $\zeta^F$, $u \in F$ olan $T_u^{-1}\zeta$'ların ortak incelmesi olsun. $\frac{1}{n^2} H(\zeta^{[0, n)^2}) \to 0$ olduğunu ispatlayın.
:::

::: exercise exr:flr-uniform {level=3}
Amenabl $\Gamma$ grubu, kompakt $X$ metrik uzayı üzerinde homeomorfizmalarla etki etsin ve yalnız bir değişmez $\mu$ olasılık ölçüsü bulunduğunu varsayın. Her Følner dizisi ve her $f \in C(X)$ için $A_{F_n}f \to \int f \, d\mu$ yakınsamasının $X$ üzerinde düzgün olduğunu ispatlayın.
:::

::: exercise exr:flr-lindenstrauss {level=4 source=lindenstrauss2001}
$(F_n)$, $\Gamma$'nın bir Følner dizisi olsun. Aynı bir $C$ ile, $\Gamma$'nın bir $\mu$ olasılık ölçüsünü koruyan her etkisi, her $f \in L^1(\mu)$ ve her $\lambda > 0$ için $\mu\{ \sup_n A_{F_n}\lvert f \rvert > \lambda \} \le \frac C\lambda \lVert f \rVert_1$ sağlanıyorsa, zayıf sınırın geçerli olduğunu söyleriz.

1. $F_1 \subseteq F_2 \subseteq \cdots$ ve bütün $n$'ler için $\lvert F_n^{-1}F_n \rvert \le C \lvert F_n \rvert$ ise zayıf sınırı ispatlayın.
2. Zayıf sınırın geçerli olduğu her dizi için @thm:flr-lindenstrauss teoremini ispatlayın.
:::

::: exercise exr:flr-intermediate {level=4 source=grigorchuk1985}
$a$, $0$ ve $1$'den oluşan her sonlu kelimenin ilk harfini değiştirsin. $b, c, d$'yi $b(0w) = c(0w) = 0a(w)$, $d(0w) = 0w$, $b(1w) = 1c(w)$, $c(1w) = 1d(w)$ ve $d(1w) = 1b(w)$ ile tanımlayın. Dördü de boş kelimeyi korur. $G$ bunların ürettiği grup, $B_n$ de onun yuvarları olsun. $H$, her kelimenin ilk harfini koruyan elemanların alt grubu olsun. $g \in H$ için $g(0w) = 0g_0(w)$ ve $g(1w) = 1g_1(w)$ yazarız.

1. $a^2 = b^2 = c^2 = d^2 = 1$ ve $bc = d$, $cd = b$, $db = c$ olduğunu ispatlayın. $g \mapsto (g_0, g_1)$'in $H$'den $G \times G$'ye birebir bir homomorfizma olduğunu ispatlayın ve onu $b, c, d, aba, aca, ada$ için hesaplayın.
2. $0 < \eta < 1$ ve $\eta^3 + \eta^2 + \eta = 2$ olsun. $a, b, c, d$ harflerine $1 - \eta^3, \eta^3, 1 - \eta^2, 1 - \eta$ ağırlıklarını verin ve $\lVert g \rVert$, $g$'yi veren kelimelerin ağırlıklarının en küçüğü olsun. $g \in H$ için $\lVert g_0 \rVert + \lVert g_1 \rVert \le \eta (\lVert g \rVert + 1 - \eta^3)$ olduğunu ispatlayın. $\lvert B_n \rvert$'nin her üstel fonksiyondan daha yavaş büyüdüğü sonucunu çıkarın.
3. $\lvert B_n \rvert$'nin $n$'nin her kuvvetinden daha hızlı büyüdüğünü ispatlayın. İpucu: $N$, $b$'yi içeren en küçük normal alt grup olsun. İndeksi en çok $8$'dir ve $H$'nin görüntüsü $N \times N$'yi içerir.
:::

::: exercise exr:flr-shares {level=2 compute=true}
$t, t^{-1}, a$ listesi ve $12$'ye kadar olan yarıçaplar için lambacı grubunun yuvarlarının büyüklüklerini ve oranlarını hesaplayın.
:::

::: exercise exr:flr-lean {level=2 lean=true}
$n \ge 1$ ve $F = [0, n) \subset \mathbb{Z}$ olsun. $\lvert (F + 1) \triangle F \rvert / \lvert F \rvert = \frac2n$ olduğunu Lean'de ifade edin ve ispatlayın.
:::

## Konuşalım

Lambacı grubunun yuvarları bir Følner dizisi değildir. Bundan grubun amenabl olmadığı çıkar mı? Başka bir grupta $1000$ yarıçaplı yuvar için oran $0.01$'dir. Bundan bu grubun amenabl olduğu çıkar mı?
