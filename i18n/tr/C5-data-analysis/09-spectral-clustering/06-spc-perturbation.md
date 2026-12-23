---
title: "İdeal durumun yakınında"
source: content/C5-data-analysis/09-spectral-clustering/06-spc-perturbation.md
source_hash: "550e72c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek çizgeler, Gauss çizgesinin her zaman olduğu gibi, bağlantılıdır. @thm:spc-ideal bileşenler gerektirir, dolayısıyla uygulanmaz. Ama az sayıda hafif ayrıt grupları birleştirdiğinde çizge, bileşenleri olan bir çizgenin küçük bir değişikliğidir. Bu kısım özvektörlerin değişimini C3'ün sin teta teoremiyle sınırlar. Değişikliğin bir Laplasyen olduğu $L$ ile çalışırız.

## Bir pertürbasyon olarak aradaki ayrıtlar

$V$'nin $A_1, \dots, A_k$ gruplarına bir bölüntüsünü sabitleyin. Ağırlıkları $W = W_0 + W_1$ olarak ayırın; $W_0$ grupların içindeki ayrıtları, $W_1$ aralarındaki ayrıtları tutar. Laplasyen ağırlıklara göre doğrusaldır, dolayısıyla $L_0$, $W_0$'ın Laplasyeni ve $E$, $W_1$'in Laplasyeni olmak üzere $L = L_0 + E$'dir. İkisi de pozitif yarı tanımlıdır.
$$ d_{\mathrm{out}} = \max_i \sum_{j \text{ başka bir grupta}} w_{ij} $$
bir köşenin başka gruplara gönderdiği en büyük ağırlık olsun.

::: theorem thm:spc-perturbation (İdeal durumun yakınında özvektörler) {lean="none: Mathlib has the Laplacian matrix of a simple graph, but not the canonical angles between two subspaces or the Davis-Kahan theorem"}
Bu koşullarda her grup $W_0$'da bağlantılı olsun ve $Z$'nin sütunları $\mathbf{1}_{A_j} / \sqrt{\lvert A_j \rvert}$ olsun. $\hat U$, ortonormal sütunları $L$'nin $\lambda_1(L), \dots, \lambda_k(L)$ için özvektörleri olan $n \times k$ boyutlu bir matris olsun. O zaman $\lVert E \rVert \le 2 d_{\mathrm{out}}$ ve $\lambda_k(L) \le \lVert E \rVert$'dir. Eğer
$$ \delta = \lambda_{k + 1}(L_0) - \lambda_k(L) > 0, $$
ise $Z$'nin ve $\hat U$'nun sütun uzayları arasındaki kanonik açılar şunu sağlar:
$$ \lVert \sin \Theta(Z, \hat U) \rVert \le \frac{\lVert E \rVert}{\delta} \le \frac{2 d_{\mathrm{out}}}{\delta} . $$
:::

::: proof
$E$, en büyük derecesi $d_{\mathrm{out}}$ olan $W_1$ çizgesinin Laplasyenidir. @prop:spc-spectrum-range gereğince özdeğerleri $[0, 2 d_{\mathrm{out}}]$ içindedir, dolayısıyla $\lVert E \rVert \le 2 d_{\mathrm{out}}$ olur.

Her grup $W_0$'ın bağlantılı bir bileşenidir. @thm:spc-laplacians gereğince $L_0$'ın sıfır uzayının boyutu $k$'dir, ortonormal tabanı $Z$'nin sütunlarıdır ve $\lambda_k(L_0) = 0$'dır. Weyl eşitsizliği (@cor:man-weyl) gereğince $\lambda_k(L) \le \lambda_k(L_0) + \lVert E \rVert = \lVert E \rVert$ olur.

Şimdi @thm:ept-davis-kahan teoremini $A = L_0$, $A + E = L$, $\hat X = \hat U$ ve $X_1 = Z$ ile uygulayın. $L$'nin $\hat U$'ya karşılık gelen özdeğerleri $[a, b] = [0, \lambda_k(L)]$ içindedir. $L_0$'ın öteki özdeğerleri en az $\lambda_{k + 1}(L_0) = b + \delta$'dır, dolayısıyla $(a - \delta, b + \delta)$ aralığının dışındadır. Teorem $\lVert \sin \Theta(Z, \hat U) \rVert \le \lVert E \rVert / \delta$ verir.
:::

$\delta$ boşluğu iki şeyi karşılaştırır. $\lambda_{k + 1}(L_0)$, @sec:spc-cheeger kısmı gereğince, her grubun kendi içinde ne kadar iyi bir arada durduğunu ölçer. $\lambda_k(L) \le \lVert E \rVert$ ise grupların birbirine ne kadar güçlü bağlandığını ölçer. Yine Weyl gereğince $\delta \ge \lambda_{k + 1}(L_0) - \lVert E \rVert$'dir. Demek ki sınır, aradaki ağırlıklar grupların içindeki bağlantılılığa göre küçük olduğunda işe yarar.

Küçük bir açı, $\hat U$'nun, Frobenius normunda, bir ortogonal $Q$ için $Z Q$'ya yakın olduğu anlamına gelir (@exr:spc-perturbation-rows). $Z Q$'nun satırları, @thm:spc-ideal teoremindeki $q_j / \sqrt{\lvert A_j \rvert}$ ideal satırlarıdır, dolayısıyla $\hat U$'nun ancak az sayıda satırı kendi ideal satırından uzakta olabilir. O zaman satırlar üzerinde k-ortalamalar, birkaç nokta dışında, grupları bulur. Ng, Jordan ve Weiss, $L_{\mathrm{sym}}$ ve ölçeklenmiş satırları için bu türden bir sınır ispatlar [@ngjordanweiss2002]. $L_{\mathrm{sym}}$ için akıl yürütme daha az temizdir, çünkü aradaki ayrıtlar $D^{-1/2}$ içindeki dereceleri de değiştirir.

## İdeal durumdan başlayan bir yol

@fig:spc-perturbation, aradaki ayrıtlar büyürken @fig:spc-spectrum içindeki üç simüle grubu izler. $\sigma = 0.7$ olan Gauss çizgesini alır, gerçek gruplara göre ayırır ve aradaki ağırlıkları $t$ ile ölçekleriz: $W(t) = W_0 + t W_1$. $t = 0$'da çizgenin bileşenleri üç gruptur ve $\lambda_4(L_0) = 1.7174$'tür. $t = 1$'de çizge Gauss çizgesidir.

::: figure fig:spc-perturbation {fig=c5-spc-perturbation width=0.95}
$W_0 + t W_1$ ağırlıkları için, @fig:spc-spectrum içindeki üç simüle grubun gösterge vektörleri ile $L$'nin en küçük üç özdeğerinin özvektörleri arasındaki en büyük kanonik açının sinüsü ve @thm:spc-perturbation teoreminin $\lVert E \rVert / \delta$ sınırı. $t = 0.05$'te sinüs $0.0181$, sınır $0.1399$'dur. Sınır $t = 0.3$ ile $t = 0.35$ arasında 1'i geçer. $t = 1$'de sinüs $0.1572$'dir; $\lVert E \rVert = 4.7626$ ve $\delta = 1.5488$'dir.
:::

Sınır 20 tane $t = 0.05, 0.1, \dots, 1$ değerinin her birinde geçerlidir ve gerçek sinüsün 7.7 ile 19.6 katı arasındadır. $t = 1$'de aradaki en büyük derece $d_{\mathrm{out}} = 4.3203$'tür, dolayısıyla $2 d_{\mathrm{out}} = 8.6406$, $\lVert E \rVert = 4.7626$ için gevşek bir sınırdır. Boşluk $t = 0$'daki $1.7174$'ten $t = 1$'deki $1.5488$'e küçülür. Sınır, $E$'nin bütün uzay üzerindeki en kötü yönünü kullanır; oysa @eq:ept-davis-kahan eşitsizliğinin orta teriminin gösterdiği gibi, yalnızca $\hat U$ üzerindeki etkisi önemlidir.

Sınır keskin değildir, ama doğru biçimi gösterir. Açı aradaki ağırlıkla büyür ve ölçeği $L_0$'ın boşluğu belirler. $t = 1$'de açı hâlâ küçüktür ve @alg:spc-njw 150 noktanın birini yanlış yerleştirir; bu, k-ortalamaların yanlış yerleştirdiği noktanın aynısıdır.

::: check chk:spc-perturbation
1. $E$, $W_1$'in Laplasyeni olmak üzere neden $L = L_0 + E$'dir?
2. $\lambda_{k + 1}(L_0)$ neyi ölçer ve sınırın yararlı olması için neden büyük olmalıdır?
3. $t = 1$'deki sınır 1'i aşar. O zaman açı hakkında ne söyler?
:::
