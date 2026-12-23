---
title: "Hilbert formülü"
source: content/T5-local-fields/08-different-discriminant/04-ldif-hilbert.md
source_hash: "36d959ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $L/K$, grubu $G$ olan bir Galois genişlemesidir ve $\ell/k$ ayrılabilirdir. O zaman $\mathcal{O}_L$'nin bir $x$ üretecinin eşlenikleri $\sigma(x)$ elemanlarıdır ve Bölüm 7'de $\sigma(x) - x$'in değerlemesinin bir adı vardır: bu, $i_G(\sigma)$ sayısıdır.

::: theorem thm:ldif-hilbert (Hilbert formülü) {lean="none: the proof needs one generator for the ring of integers, which this library has not stated yet"}
$L/K$, kalan sınıfı cismi genişlemesi ayrılabilir olan sonlu bir Galois genişlemesi olsun. O zaman
$$ d(L/K) = \sum_{\sigma \neq 1} i_G(\sigma) = \sum_{i = 0}^\infty \bigl( \lvert G_i \rvert - 1 \bigr) . $$ {#eq:ldif-hilbert}
:::

::: proof
@thm:lrmg-monogenic gereğince $\mathcal{O}_L = \mathcal{O}_K[x]$ olan bir $x$ vardır. Minimal polinomunun kökleri, $\sigma \in G$ olmak üzere $\sigma(x)$ elemanlarıdır. Demek ki @prop:lrmg-lower önermesinin 1. maddesi gereğince @eq:ldif-distances birinci formüldür.

İkinci formül için, $\sigma \neq 1$, $i \geq 0$ ve $\sigma \in G_i$ olan $(\sigma, i)$ ikililerini iki yoldan sayıyoruz. Sabit tutulan bir $\sigma$ için koşul $i_G(\sigma) \geq i + 1$'dir ve $i \geq 0$ sayılarının $i_G(\sigma)$ tanesi için sağlanır. Sabit tutulan bir $i$ için $\lvert G_i \rvert - 1$ tane $\sigma$ elemanı vardır.
:::

@eq:ldif-hilbert eşitliğine **diferent için Hilbert formülü** (Hilbert's formula for the different) denir. Toplam sonludur, çünkü büyük $i$'ler için $G_i = 1$'dir. Diferentin üssünün, $G_i$'lerin mertebelerinin grafiği ile $1$ yüksekliğindeki doğru arasındaki alan olduğunu söyler.

::: example ex:ldif-hilbert (Dört toplam)
Mertebeler Bölüm 7'nin sonundaki tablodadır.

- $\mathbb{Q}_3(\zeta_9)$ için $6, 3, 3, 1$'dir, dolayısıyla @ex:ldif-zeta-nine örneğindeki gibi $d = 5 + 2 + 2 = 9$'dur. Bu, @fig:ldif-hilbert içindeki alandır.
- $\mathbb{Q}_2(\zeta_8)$ için $4, 4, 2, 2, 1$'dir, dolayısıyla $d = 3 + 3 + 1 + 1 = 8$'dir.
- Sıçraması $t$ olan, dallanan bir kuadratik genişleme için $d = t + 1$ elde ederiz. Bu, @ex:lrmg-quadratic-two örneğinin sonundaki gözlemdir.
- $x^3 - 2$'nin $\mathbb{Q}_3$ üzerindeki parçalanma cismi için $6, 3, 1$'dir, dolayısıyla $d = 5 + 2 = 7$'dir. $x^3 - 3$ için $6, 3, 3, 3, 1$'dir, dolayısıyla $d = 5 + 2 + 2 + 2 = 11$'dir.
:::

::: figure fig:ldif-hilbert {fig=t5-ldif-hilbert width=0.95}
$\mathbb{Q}_3(\zeta_9)$ için ve $x^3 - 3$'ün $\mathbb{Q}_3$ üzerindeki parçalanma cismi için Hilbert formülü. Her sütunun yüksekliği $\lvert G_i \rvert$'dir. $1$ doğrusunun yukarısındaki parça diferent için sayılır. Alanlar $9$ ve $11$'dir.
:::

Galois olmayan bir cismin dallanma grupları yoktur. Ama bir Galois genişlemesinin içindeyse formül yine de yardımcı olur.

::: corollary cor:ldif-subfield (Alt cisimler) {lean="none: the proof needs Hilbert's formula, which this library has not stated yet"}
$H$, $G$'nin sabit cismi $M$ olan bir alt grubu olsun. O zaman
$$ d(L/M) = \sum_{\sigma \in H,\, \sigma \neq 1} i_G(\sigma) , \qquad e(L/M)\,d(M/K) = \sum_{\sigma \notin H} i_G(\sigma) . $$ {#eq:ldif-subfield}
:::

::: proof
Birinci formül, $L/M$ için teoremdir, çünkü @prop:lrmg-lower önermesinin 5. maddesi gereğince $H$ üzerinde $i_H = i_G$'dir. Kule kuralı gereğince $e(L/M)d(M/K) = d(L/K) - d(L/M)$'dir ve bu, ikinci toplamdır.
:::

::: example ex:ldif-cubic-from-six (İki saf kübik cisim)
$L$, $x^3 - 2$'nin $\mathbb{Q}_3$ üzerindeki parçalanma cismi ve $M = \mathbb{Q}_3(\sqrt[3]2)$ olsun. $H$ grubunun mertebesi $2$'dir ve $L/M$ uysaldır. Demek ki $d(L/M) = 1$ ve $e(L/M) = 2$'dir. O hâlde $d(M/\mathbb{Q}_3) = \frac{7 - 1}2 = 3$'tür. $M = \mathbb{Q}_3(\sqrt[3]3)$ için $\frac{11 - 1}2 = 5$ elde ederiz. İkisi de polinomlarla uyuşur: $(x + 2)^3 - 2$ ve $x^3 - 3$, diskriminantları $-108 = -2^2 \cdot 3^3$ ve $-243 = -3^5$ olan Eisenstein polinomlarıdır.
:::

## Üst numaralamada formül

$L$'yi büyütürsek $d(L/K)$ sayısı büyür; $v_L$'nin değişmesi bile buna yeter. $e$'ye bölüyoruz: $v_K$, $L$ üzerinde $K$'ninkini genişleten değerleme olsun. $\mathfrak{D}_{L/K}$'nin üreteçlerinin değerlemesi $v_K(\mathfrak{D}_{L/K}) = \frac{d(L/K)}e$'dir.

::: corollary cor:ldif-upper (Üst numaralamada Hilbert formülü) {lean="none: the proof needs Hilbert's formula and Herbrand's theorem, which this library has not stated yet"}
Şu geçerlidir:
$$ v_K(\mathfrak{D}_{L/K}) = \int_{-1}^\infty \Bigl( 1 - \frac1{\lvert G^v \rvert} \Bigr) dv . $$ {#eq:ldif-upper}
:::

::: proof
Bir $i \geq 0$ tam sayısı ve $i - 1 < u \leq i$ için $G_u = G_i$'dir. Demek ki Hilbert formülü $d(L/K) = \int_{-1}^\infty (\lvert G_u \rvert - 1)du$'dur. $v = \varphi_{L/K}(u)$ yerine koymasını yapıyoruz. Bu fonksiyonun eğimi, sıçramalar dışında bütün $u > -1$'ler için $\frac{\lvert G_u \rvert}e$'dir. Bu, $-1 < u < 0$ için de doğrudur, çünkü orada $\lvert G_u \rvert = \lvert G_0 \rvert = e$'dir. Demek ki $du = \frac e{\lvert G^v \rvert}dv$'dir ve
$$ d(L/K) = \int_{-1}^\infty \bigl( \lvert G^v \rvert - 1 \bigr) \frac e{\lvert G^v \rvert}\,dv . $$
$e$'ye bölün.
:::

::: example ex:ldif-upper (Başka ölçeklerle aynı alan)
$\mathbb{Q}_3(\zeta_9)$ için, $-1 < v \leq 0$ ise $\lvert G^v \rvert = 6$ ve $0 < v \leq 1$ ise $3$'tür. Demek ki $v_K(\mathfrak{D}) = \frac56 + \frac23 = \frac32 = \frac96$'dır. $\mathbb{Q}_2(\zeta_8)$ için mertebeler $-1 < v \leq 1$ için $4$ ve $1 < v \leq 2$ için $2$'dir. İntegral $2 \cdot \frac34 + \frac12 = 2 = \frac84$'tür. @fig:ldif-upper ikisini de gösterir.
:::

::: figure fig:ldif-upper {fig=t5-ldif-upper width=0.95}
$\mathbb{Q}_3(\zeta_9)$ ve $\mathbb{Q}_2(\zeta_8)$ için integral. Bir basamağın yüksekliği $1 - \frac1{\lvert G^v \rvert}$'dir. Her zaman $1$'den küçüktür. Demek ki alan en çok, en büyük üst sıçrama artı $1$'dir.
:::

İntegrandın değerleri $1$'den küçüktür. $v_{\max}$ en büyük üst sıçrama ise dallanan bir genişleme için $v_K(\mathfrak{D}_{L/K}) < v_{\max} + 1$'dir. Öteki yönde integrand $v_{\max}$'a kadar en az $\frac12$'dir, dolayısıyla $v_K(\mathfrak{D}_{L/K}) \geq \frac{v_{\max} + 1}2$'dir. O hâlde üst sıçrama ve diferent hemen hemen aynı şeyi ölçer ve ikisi de $L/K$'nin derecesine fazla bağlı değildir.

::: check chk:ldif-hilbert
1. $L = \mathbb{Q}_2(\sqrt5, \sqrt3)$ için $d(L/K)$'yi, $G_{-1}, G_0, G_1, G_2$'nin $4, 2, 2, 1$ mertebelerinden hesaplayın. Kuleyle kontrol edin.
2. $L/K$ devirli, derecesi $p$ ve sıçraması $t$ olmak üzere tam dallanan bir genişleme olsun. $d(L/K)$'yi bulun.
3. $M \subset \mathbb{Q}_3(\zeta_9)$ kübik cismi için $d(M/\mathbb{Q}_3)$'ü bulmak üzere @eq:ldif-subfield eşitliğini kullanın.
:::
