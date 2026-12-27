---
title: Bir sayı cisminde büyüklükler
source: content/T8-diophantine-approximation/05-gelfond-schneider/02-dgsc-sizes.md
source_hash: "a988445c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sıfırdan farklı bir tam sayının mutlak değeri en az $1$'dir. Bu cildin bütün ispatları bu olguya dayanır. Bir [[number-field|sayı cismi]]nin sıfırdan farklı bir elemanı ne kadar küçük olabilir? $\sqrt2 - 1 = 0.4142\ldots$ sayısı bir cebirsel tam sayıdır ve kuvvetleri $0$'a yakınsar. Ama o zaman $-\sqrt2 - 1$ eşleniğinin kuvvetleri büyüktür. Demek ki bütün eşlenikleri ve ayrıca paydayı izlememiz gerekir.

$K \subset \mathbb{C}$ derecesi $d$ olan bir sayı cismi olsun ve $\sigma_1, \dots, \sigma_d$ onun $\mathbb{C}$ içine gömmeleri olsun. $x \in K$ için $\operatorname{house}(x)$ evi, $\lvert\sigma_i(x)\rvert$ sayılarının en büyüğüdür (@def:nfld-house ve @prop:nfld-embeddings). $x$'in $\operatorname{den}(x)$ paydası, $mx$'in bir cebirsel tam sayı olduğu en küçük $m \geq 1$ tam sayısıdır. Bu sayı @prop:nfld-fractions gereğince vardır.

::: lemma lem:dgsc-sizes (Ev ve payda için kurallar) {lean="none: elementary rules, used on paper only"}
$x, y \in K$ olsun.

1. $mx$'in bir cebirsel tam sayı olduğu $m$ tam sayıları, $\operatorname{den}(x)$'in katlarıdır.
2. $\operatorname{den}(x + y)$, $\operatorname{den}(x)$ ile $\operatorname{den}(y)$'nin en küçük ortak katını böler ve $\operatorname{den}(xy)$, $\operatorname{den}(x)\operatorname{den}(y)$'yi böler.
3. $\operatorname{house}(x + y) \leq \operatorname{house}(x) + \operatorname{house}(y)$ ve $\operatorname{house}(xy) \leq \operatorname{house}(x)\operatorname{house}(y)$.
:::

::: proof
(1) Bu tam sayıların kümesi toplama altında ve tam sayılarla çarpma altında kapalıdır. Demek ki $\mathbb{Z}$'nin bir idealidir ve en küçük pozitif elemanı onu üretir. (2) $m$ en küçük ortak kat ise $mx$ ve $my$ cebirsel tam sayılardır, dolayısıyla $m(x + y)$ de öyledir. $k = \operatorname{den}(x)$ ve $l = \operatorname{den}(y)$ ise $klxy = (kx)(ly)$ bir cebirsel tam sayıdır. Şimdi madde 1'i kullanın. (3) Bu, @prop:nfld-house ile verilen önermedir.
:::

Kurallar eşitsizliktir ve sadeleşme sol tarafları çok daha küçük yapabilir. $x = \sqrt2$ ve $y = 1 - \sqrt2$ için toplamın evi $1$'dir, sınır ise $\sqrt2 + 1 + \sqrt2$'dir.

## Sıfırdan farklı bir sayı çok küçük değildir

::: lemma lem:dgsc-liouville (Liouville eşitsizliği) {lean="none: Mathlib has the product formula for the norm but not this inequality"}
$K \subset \mathbb{C}$ derecesi $d$ olan bir sayı cismi olsun ve $x \in K$, $x \neq 0$ olsun. O zaman şu geçerlidir:
$$ \lvert x\rvert \geq \operatorname{den}(x)^{-d}\operatorname{house}(x)^{-(d-1)} . $$ {#eq:dgsc-liouville}
Burada $\lvert x\rvert$, $\mathbb{C}$'nin mutlak değeridir. Eşitsizlik, her $\sigma_i$ gömmesi ile $\lvert\sigma_i(x)\rvert$ için de doğrudur.
:::

::: proof
$m = \operatorname{den}(x)$ olsun. $mx$ cebirsel tam sayısının $N$ normu bir rasyonel tam sayıdır ve sıfır değildir. Bu norm, gömmeler üzerinden alınan çarpımdır (@prop:nrmd-embeddings). Demek ki şu geçerlidir:
$$ 1 \leq \lvert N\rvert = \prod_{i=1}^d\lvert\sigma_i(mx)\rvert = m^d\prod_{i=1}^d\lvert\sigma_i(x)\rvert . $$
Bir çarpan seçin. $K \subset \mathbb{C}$ kapsaması gömmelerden biridir ve $\lvert x\rvert$ çarpanını verir. Diğer $d - 1$ çarpanın her biri en çok $\operatorname{house}(x)$'tir. Bu, $1 \leq m^d\lvert x\rvert\operatorname{house}(x)^{d-1}$ verir.
:::

Buna **Liouville eşitsizliği** (Liouville's inequality) denir. $d = 1$ için bu eşitsizlik, paydası $m$ olan sıfırdan farklı bir kesrin mutlak değerce en az $1/m$ olduğunu söyler. Genel durumda $x$ hakkında iki olgu gerektirir: bir payda için bir sınır ve *bütün* eşlenikler için bir sınır.

Uygulamalarda, $Dx$'in bir cebirsel tam sayı olduğu bir $D \geq 1$ tam sayısını ve bir $H \geq \operatorname{house}(x)$ sayısını biliriz. O zaman $\lvert x\rvert \geq D^{-d}H^{-(d-1)}$ olur, çünkü $D \geq \operatorname{den}(x)$'tir. $H \geq 1$ ise $\lvert x\rvert \geq (DH)^{-d}$ de geçerlidir. Bu biçim daha kısa ve biraz daha zayıftır.

::: pitfall pit:dgsc-house (Ev birden küçük olabilir)
$\lvert x\rvert \geq (\operatorname{den}(x)\operatorname{house}(x))^{-d}$ eşitsizliği bazı $x$'ler için yanlıştır. $x = \frac13$ ve $d = 1$ için sağ taraf $1$'dir. $\operatorname{house}(x) \geq 1$ ise eşitsizlik doğrudur, örneğin sıfırdan farklı her cebirsel tam sayı için (@prop:nfld-house). Genel durumda evin yerine $\max(1, \operatorname{house}(x))$ koyun.
:::

::: example ex:dgsc-golden (İkinci dereceden bir sayı)
$x = \frac{1 + \sqrt5}{3}$ olsun. $x$ ile eşleniğinin toplamı $\frac23$, çarpımı $-\frac49$'tür. Demek ki minimal polinom $x^2 - \frac23x - \frac49$'tür ve $mx$'in polinomu $x^2 - \frac{2m}{3}x - \frac{4m^2}{9}$'dur. Bunun katsayıları ancak ve ancak $3$, $m$'yi bölüyorsa tam sayıdır. Demek ki $\operatorname{den}(x) = 3$.

Eşlenik $\frac{1 - \sqrt5}{3} = -0.41202\ldots$ sayısıdır, dolayısıyla $\operatorname{house}(x) = x = 1.07868\ldots$ olur. $d = 2$ için @eq:dgsc-liouville, her iki eşlenik için $1/(9 \cdot 1.07868\ldots) = 0.10300\ldots$ alt sınırını verir. Küçük olanın mutlak değeri $0.41202\ldots$ sayısıdır.
:::

Sınır bir fark için ne verir? $p/q$, derecesi $d$ olan bir $\beta$ gerçek sayısına yakın bir kesir ise $x = \beta - \frac pq$ sayısının paydası $q$ büyüklüğündedir ve evi sınırlıdır. Demek ki $\lvert x\rvert \geq cq^{-d}$ olur ve bu, A5'teki Liouville teoremidir (@thm:aclo-liouville). $d = 2$ için $\beta$'nın yakınsayanları, üssün iyileştirilemeyeceğini gösterir.

::: check chk:dgsc-sizes
1. $\frac{\sqrt2}{6}$ sayısının evini ve paydasını bulun.
2. $x = (\sqrt2 - 1)^{10}$ olsun. @eq:dgsc-liouville ne söyler ve $x$'in büyüklüğü nedir?
3. $\operatorname{den}(\sqrt2\cdot\sqrt2/2)$ neden $\operatorname{den}(\sqrt2)\operatorname{den}(\sqrt2/2)$'ye eşit değildir?
:::
