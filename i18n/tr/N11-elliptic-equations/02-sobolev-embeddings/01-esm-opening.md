---
title: "Ölçeklemenin izin verdikleri"
source: content/N11-elliptic-equations/02-sobolev-embeddings/01-esm-opening.md
source_hash: "efca8d90"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her eşitsizlik için tek bir test

Birinin şu eşitsizliği öne sürdüğünü varsayalım:
$$ \lVert u \rVert_{L^q(\mathbb{R}^n)} \le C \lVert \nabla u \rVert_{L^p(\mathbb{R}^n)} \qquad\text{şunların hepsi için: } u \in C_c^\infty(\mathbb{R}^n) , $$ {#eq:esm-claim}
üstelik tek bir $C$ sabitiyle. Onu ispatlamaya çalışmadan önce test ederiz. $u$, $0$ olmayan bir test fonksiyonu ve $r > 0$ için $u_r(x) = u(rx)$ olsun. $r > 1$ için grafik $0$'a doğru sıkıştırılır. $y = rx$ değişken değiştirmesi şunu verir:
$$ \lVert u_r \rVert_{L^q} = r^{-n/q} \lVert u \rVert_{L^q} , \qquad \lVert \nabla u_r \rVert_{L^p} = r^{1 - n/p} \lVert \nabla u \rVert_{L^p} , $$ {#eq:esm-scaling}
çünkü $\nabla u_r(x) = r (\nabla u)(rx)$'tir. İddia bütün $u_r$'ler için aynı $C$ ile geçerli olmalıdır.

::: proposition prop:esm-scaling (Ölçekleme üssü belirler)
$1 \le p, q < \infty$ olsun ve @eq:esm-claim bir $C$ sabitiyle geçerli olsun. O zaman $p < n$'dir ve şu geçerlidir:
$$ \frac1q = \frac1p - \frac1n . $$ {#eq:esm-exponent-relation}
:::

::: proof
Bir $u \ne 0$ test fonksiyonu alın. $u$ sabit olmadığından $\nabla u \ne 0$ da olur. $u_r$ için iddia ve @eq:esm-scaling, bütün $r > 0$'lar için $\lVert u \rVert_{L^q} \le C \, r^{1 - n/p + n/q} \, \lVert \nabla u \rVert_{L^p}$ verir. $r$'nin üssü pozitifse $r \to 0$ olsun. Negatifse $r \to \infty$ olsun. İki durumda da $\lVert u \rVert_{L^q} = 0$ olur; bu yanlıştır. Demek ki $1 - \frac np + \frac nq = 0$'dır. Bu, @eq:esm-exponent-relation bağıntısıdır ve $\frac1q > 0$, $p < n$ verir.
:::

::: definition def:esm-sobolev-exponent (Sobolev üssü)
$1 \le p < n$ olsun. $p$'nin $n$ boyutundaki **Sobolev üssü** (Sobolev exponent) şudur:
$$ p^* = \frac{np}{n - p} , \qquad\text{öyle ki}\qquad \frac{1}{p^*} = \frac1p - \frac1n . $$ {#eq:esm-pstar}
:::

$L^p$'deki bir türev, $\frac1q$ sayılarının ölçeğinde $\frac1n$ değerindedir. $p^* - p = \frac{p^2}{n - p}$ kazancı, $n$'ye yakın $p$ için büyük, yüksek boyutlarda küçüktür. @fig:esm-exponents $n = 2$, $3$ ve $4$ için $p^*$'ı gösteriyor.

::: figure fig:esm-exponents {fig=n11-esm-exponents width=0.8}
$n = 2, 3, 4$ için, $p$'nin bir fonksiyonu olarak $p^* = \frac{np}{n-p}$ üssü. Her eğri $(1, \frac{n}{n-1})$'de başlar ve $p = n$'de $\infty$'a gider. İşaretli noktalar $p = 2$'ye aittir: $n = 3$ için $2^* = 6$ ve $n = 4$ için $2^* = 4$. $n = 2$ ve $p = 2$ için $p^*$ yoktur. Kesikli doğru $q = p$'dir.
:::

::: example ex:esm-three (Uzayda sonlu enerji)
$n = 3$ ve $p = 2$ olsun. O zaman $2^* = \frac{3 \cdot 2}{3 - 2} = 6$'dır. Demek ki enerji için bu türden biricik eşitsizlik şudur:
$$ \Big( \int_{\mathbb{R}^3} u^6 \, dx \Big)^{1/6} \le C \Big( \int_{\mathbb{R}^3} |\nabla u|^2 \, dx \Big)^{1/2} , $$
ve gelecek kısım onu ispatlar. Uzayda $-\Delta u = u^5$ denkleminin özel olmasının nedeni altıncı kuvvettir: $u^5$, $\frac16 u^6$'nın türevidir.
:::

## Sobolev üssünün üstünde hiçbir üs yoktur

Ölçekleme, yanlış bir eşitsizliği bozan bir fonksiyonlar dizisi yapar. Aynısını tek bir fonksiyon da yapabilir.

::: example ex:esm-power-sharp ($|x|$'in kuvvetleri)
$1 \le p < n$ ve $q > p^*$ olsun. O zaman $\frac nq < \frac{n}{p^*} = \frac np - 1$'dir, dolayısıyla $\frac nq < a < \frac np - 1$ olan bir $a$ seçebiliriz. @prop:esb-powers gereğince $u(x) = |x|^{-a}$ fonksiyonu, $(a + 1) p < n$ olduğundan, $W^{1,p}(B_1)$'dedir. Ama $aq > n$'dir, dolayısıyla @prop:cvar-power-integrable gereğince $u \notin L^q(B_1)$'dir. $n = 3$, $p = 2$ ve $q = 7$ için, $\frac37 < 0.45 < \frac12$ olduğundan, $a = 0.45$ kuvveti işe yarar.
:::

Sağ tarafta $u$'nun normuna da izin verirsek daha çok üs ortaya çıkabilir. Bütün test fonksiyonları için $\lVert u \rVert_{L^q} \le C ( \lVert u \rVert_{L^p} + \lVert \nabla u \rVert_{L^p} )$ olsun. $u_r$ için bu şöyledir:
$$ r^{-n/q} \lVert u \rVert_{L^q} \le C \big( r^{-n/p} \lVert u \rVert_{L^p} + r^{1 - n/p} \lVert \nabla u \rVert_{L^p} \big) . $$
$r \to 0$ için sağ taraftaki birinci terim daha büyüktür ve $q \ge p$ gerekir. $r \to \infty$ için ikincisi daha büyüktür ve $\frac1q \ge \frac1p - \frac1n$ gerekir. Demek ki adaylar $p$'den $p^*$'a kadar olan $q$ sayılarıdır. $q \ge p$ koşulu, geniş bir bölgeye yayılmış fonksiyonlarla ilgilidir. Sınırlı bir küme üzerinde ortadan kalkar. $q \le p^*$ koşulu ince sivri uçlarla ilgilidir. Her küme üzerinde kalır.

::: check chk:esm-opening
$\lVert u \rVert_{L^q} \le C \lVert \nabla u \rVert_{L^1}$ hangi $q$ için $\mathbb{R}^2$ üzerindeki bütün test fonksiyonları için geçerli olabilir? @eq:esm-scaling, $\mathbb{R}^n$ üzerinde $\lVert u \rVert_{L^2} \le C \lVert \nabla u \rVert_{L^2}$ hakkında ne söyler?
:::
