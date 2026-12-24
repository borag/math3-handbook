---
title: "Fredholm operatörleri"
source: content/N12-spectral-theory/08-essential-spectrum/07-essp-fredholm.md
source_hash: "24e543dc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$ öz-eşlenik olsun ve $D_A$, $\lVert x \rVert_A = (\lVert x \rVert^2 + \lVert A x \rVert^2)^{1/2}$ grafik normuyla $D(A)$ olsun. @prop:ubd-closed-graph-norm gereğince bu bir Hilbert uzayıdır ve $A - \lambda$, $D_A$'dan $\mathcal{H}$'ye sınırlı bir operatördür. O zaman Banach uzayları arasındaki Fredholm operatörleri (@def:fred-operator), esas spektrumu spektral teorem olmadan betimler.

::: proposition prop:essp-fredholm (Esas spektrum ve Fredholm operatörleri)
$A$ öz-eşlenik ve $\lambda \in \mathbb{R}$ olsun. O zaman $\lambda \notin \sigma_{ess}(A)$, ancak ve ancak $A - \lambda \colon D_A \to \mathcal{H}$ bir Fredholm operatörüyse geçerlidir. Bu durumda indeksi (@def:fred-index) $0$'dır.
:::

İspat @exr:essp-fredholm alıştırmasıdır. $\lambda \in \sigma_d(A)$ ise çekirdek $\operatorname{ran} E(\{\lambda\})$'dır ve görüntü onun ortogonal tümleyenidir. Tersine, kapalı bir görüntü, $D(A)$'nın sonlu boyutlu çekirdeğe ortogonal olan vektörleri üzerinde bir $\lVert (A - \lambda) x \rVert \ge \delta \lVert x \rVert$ sınırı verir ve bir tekil Weyl dizisi onu bozardı. İndeks $0$'dır, çünkü öz-eşlenik bir operatör ve gerçek $\lambda$ için $\operatorname{ran}(A - \lambda)^\perp = \ker(A - \lambda)$'dır.

Önerme, @thm:essp-weyl teoreminin 2. maddesinin ikinci bir ispatını verir. $B$, $A$'ya göre göreli kompakt olsun ve $C = A + B$, $D(A)$ üzerinde öz-eşlenik olsun.

1. $B \colon D_A \to \mathcal{H}$ kompakttır, çünkü $B = B (A - i)^{-1} \cdot (A - i)$'dir ve $A - i \colon D_A \to \mathcal{H}$ sınırlıdır.
2. $A$ ve $C$'nin grafik normları $D(A)$ üzerinde denktir. $\lVert C x \rVert \le \lVert A x \rVert + \lVert B x \rVert$ olduğundan, adım 1 gereğince $D_A$'dan $D_C$'ye birim dönüşüm sınırlıdır; bu, Hilbert uzaylarının birebir örten bir dönüşümüdür, dolayısıyla @thm:omap-bounded-inverse gereğince tersi sınırlıdır.
3. Gerçek $\lambda$ için, $D_A$'dan $\mathcal{H}$'ye operatörler olarak $C - \lambda = (A - \lambda) + B$'dir. $A - \lambda$ bir Fredholm operatörüyse @thm:fred-index-stable gereğince $C - \lambda$ da aynı indeksle öyledir. Adım 2 gereğince bu, $D_C$'den $\mathcal{H}$'ye $C - \lambda$'nın Fredholm özelliğidir.

Demek ki $\lambda \notin \sigma_{ess}(A)$, $\lambda \notin \sigma_{ess}(C)$'yi gerektirir. Karşıtı, $A = C + (-B)$ ile elde edilir, çünkü $-B$, $C$'ye göre göreli kompakttır: $-B (C - i)^{-1} = -B (A - i)^{-1} \cdot (A - i)(C - i)^{-1}$'dir ve $(A - i)(C - i)^{-1}$ adım 2 gereğince sınırlıdır.

Öz-eşlenik olmayan operatörler için $A - \lambda$, indeksi sıfırdan farklı olan bir Fredholm operatörü olabilir ve esas spektrumun birkaç tanımı birbiriyle yarışır. $\ell^2(\mathbb{N})$ üzerindeki sağa kaydırma $S$ bir izometridir, dolayısıyla $|\lambda| < 1$ için $S - \lambda$'nın çekirdeği $\{0\}$'dır; $\ker(S^* - \bar\lambda)$'yı ise $(1, \bar\lambda, \bar\lambda^2, \ldots)$ gerer. Demek ki $S - \lambda$'nın indeksi $-1$'dir. Öz-eşlenik operatörler için önerme, tanımların uyuştuğunu gösterir.

::: check chk:essp-fredholm
1. $P$, rankı ve korankı sonsuz olan ortogonal bir izdüşüm olsun. $P$ bir Fredholm operatörü müdür? $P - \frac12$ öyle midir?
2. Adım 2'de $D_C$ neden tamdır?
:::
