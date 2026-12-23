---
title: "Bir noktadan geçen doğrular"
source: content/G7-algebraic-varieties/11-cubic-surfaces/02-cubs-points.md
source_hash: "8a0c3d2d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Düzlem kesitleri

::: definition def:cubs-surface (Kübik yüzey)
Dört değişkenli, $3$ dereceli bir $F \ne 0$ formu ile verilen bir $S = V(F) \subset \mathbb{P}^3$ varyetesine **kübik yüzey** (cubic surface) denir. $F$ pürüzsüz bir form ise, yani $F$'nin ve dört kısmi türevinin $\mathbb{P}^3$ içinde ortak sıfırı yoksa, ona *pürüzsüz kübik yüzey* denir.
:::

::: lean def:cubs-surface
:::

@prop:tspc-smooth-form gereğince o zaman $S$ varyetesi pürüzsüzdür, boyutu $2$'dir ve $I(S) = (F)$ olur. Demek ki $S$'nin bir $p = [a]$ noktasındaki $\mathbb{T}_pS$ teğet düzleminin denklemi $\sum_j \frac{\partial F}{\partial x_j}(a) \, x_j = 0$'dır. $x^3 = 0$ düzlemi, yalnızca pürüzsüz bir varyete değil, pürüzsüz bir form istemenin daha iyi olduğunu gösterir.

$S$ üzerinde doğrular bulmak için $S$'yi düzlemlerle keseriz. $H$ bir düzlem olsun. $x, y, z, w$ koordinatlarını, $H$, $w = 0$ olacak biçimde seçelim. O zaman $F_H(x, y, z) = F(x, y, z, 0)$, $0$'dır ya da $H = \mathbb{P}^2$ üzerinde $3$ dereceli bir formdur ve $S \cap H$ onun sıfır kümesidir. $F_H$'ye $S$'nin $H$ ile *kesiti* deriz.

::: proposition prop:cubs-plane-sections (Düzlem kesitleri) {lean="none: Mathlib has no smooth cubic surfaces with their tangent planes and no factorization of plane cubics, so the plane sections have no statement there"}
$S = V(F)$ pürüzsüz bir kübik yüzey ve $H$ bir düzlem olsun.

1. $F_H \ne 0$'dır ve $F_H$'nin katlı çarpanı yoktur.
2. $S \cap H$, indirgenemez bir kübik eğridir ya da indirgenemez bir konik ile bir doğrudur ya da üç farklı doğrunun birleşimidir.
3. Bir $p \in S \cap H$ noktası ancak ve ancak $H = \mathbb{T}_pS$ ise $F_H$'nin bir tekil noktasıdır.
4. $S$ indirgenemezdir.
:::

::: proof
*Madde 1.* $x, y, z, w$'de $2$ dereceli bir $Q$ formuyla $F = wQ + F_H(x, y, z)$'dir. $x, y, z$'de $g \ne 0$ ve $h$ doğrusal formlarıyla $F_H = g^2h$ olduğunu varsayalım. Bu, iddiaya aykırı bütün durumları kapsar; $h = 0$ ile $F_H = 0$'ı da. $w = g = 0$ kümesi bir doğrudur. Demek ki $Q(p) = 0$ olan bir $p$ noktası vardır (@prop:pvar-line-hypersurface). $wQ$ ve $g^2h$ çarpımlarının bütün türevleri, bir $w$, $g$ ya da $Q$ çarpanı olan terimlerin toplamlarıdır. Demek ki $F$ ve türevleri $p$'de $0$'dır. Bu bir çelişkidir.

*Madde 2* buradan çıkar. $F_H$'nin çarpanlarının dereceleri $3$ ya da $2$ ve $1$ ya da $1$, $1$ ve $1$'dir ve çarpanlar birbirleriyle orantılı değildir.

*Madde 3.* $p$ noktası ancak ve ancak $F$'nin $x$, $y$, $z$'ye göre türevleri $p$'de $0$ ise $F_H$ üzerinde tekildir. Bu, $\mathbb{T}_pS$'nin denkleminin $w$'nin bir katı olduğu anlamına gelir.

*Madde 4.* $S$ indirgenebilir ise $F$'nin bir öz çarpanı vardır ve bir çarpan doğrusaldır. Bu çarpanın düzlemiyle kesit $0$'dır; bu, 1. maddeyle çelişir.
:::

## En çok üç doğru

::: proposition prop:cubs-three-lines (Bir noktadan geçen doğrular) {lean="none: Mathlib has no tangent planes of a cubic surface with the lines through a point, so this statement is not there"}
$p$, pürüzsüz bir $S = V(F)$ kübik yüzeyinin bir noktası olsun.

1. $p$'den geçen ve $S$ içinde bulunan bütün doğrular $H = \mathbb{T}_pS$ teğet düzlemindedir.
2. Bunlardan en çok üç tane vardır.
3. Ancak ve ancak $p$, $F_H$ üzerinde katlılığı $3$ olan bir nokta ise bunlardan tam üç tane vardır. O zaman $S \cap H$ bu üç doğrunun birleşimidir.
:::

::: proof
$p = [a]$ olsun. $p$ ve $[v]$'den geçen doğru $S$ içindeyse her $t$ için $F(a + tv) = 0$'dır. Bu polinomda $t$'nin katsayısı $\sum_j \frac{\partial F}{\partial x_j}(a) \, v_j$'dir. Demek ki $[v] \in \mathbb{T}_pS$'dir ve bu, 1. maddedir. O zaman doğrular $S \cap H$ içindedir ve her biri $F_H \ne 0$'ın bir doğrusal çarpanını verir. Demek ki en çok üç tanedirler. @exr:cubs-three-lines 3. maddeyi ister.
:::

Bütün durumlar ortaya çıkar (@fig:cubs-point). $S$'nin noktalarının çoğu $S$'nin hiçbir doğrusu üzerinde değildir, çünkü $S$'nin yalnızca sonlu sayıda doğrusu olduğunu göreceğiz.

::: figure fig:cubs-point {fig=g7-cubs-point width=0.95}
Pürüzsüz bir kübik yüzeyin, üzerindeki doğruların birinin, ikisinin ya da üçünün üzerinde bulunan bir $p$ noktasındaki teğet düzlemle kesiti. Yalnız bir doğru varsa $p$'den geçen bir konik de vardır. İki doğru varsa düzlemin üçüncü doğrusu $p$'yi içermez.
:::

Aynı noktadan geçen üç doğru bir istisnadır ve bunun olduğu noktaların bir adı vardır.

::: definition def:cubs-eckardt (Eckardt noktası)
Pürüzsüz bir $S$ kübik yüzeyinin bir $p$ noktasından $S$'nin üç doğrusu geçiyorsa $p$'ye $S$'nin bir **Eckardt noktası** (Eckardt point) denir.
:::

::: lean def:cubs-eckardt
:::

::: example ex:cubs-eckardt-fermat (Fermat yüzeyinin Eckardt noktaları)
$\operatorname{char} k \ne 3$ ve $S$, @eq:cubs-fermat Fermat yüzeyi olsun. $\omega^3 = 1$ olmak üzere $p = [1 : -\omega : 0 : 0]$'da türevler $3$, $3\omega^2$, $0$, $0$'dır. Demek ki teğet düzlem $x + \omega^2y = 0$'dır. Bu düzlemde $x^3 = -y^3$'tür ve kesit $z^3 + w^3$'tür. Bu, $p$'de $0$ olan üç doğrusal formun çarpımıdır. Demek ki $p$ bir Eckardt noktasıdır ve doğrular $x + \omega^2y = z + \omega'w = 0$'dır. $6$ değişken çifti ve $3$ küpkök vardır. Demek ki yüzeyin en az $18$ Eckardt noktası vardır. @sec:cubs-real, karakteristik $2$ değilse başkası olmadığını ve karakteristik $2$'nin farklı olduğunu gösterir.
:::

::: check chk:cubs-points
1. $xyz = w^3$ yüzeyi $p = [0 : 0 : 1 : 0]$ noktasını içerir. $p$ pürüzsüz bir nokta mıdır? Yüzeyin hangi doğruları $p$'den geçer?
2. Pürüzsüz bir kübik yüzeyin bir $H$ düzlemiyle kesiti, aynı noktadan geçmeyen üç doğrudan oluşuyor. $H$, $S$'nin hangi noktalarında teğet düzlemdir?
3. Pürüzsüz bir kübik yüzeyin sonsuz çoklukta noktasının teğet düzlemi neden aynı olamaz?
:::
