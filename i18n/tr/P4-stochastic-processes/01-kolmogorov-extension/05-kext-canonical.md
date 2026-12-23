---
title: "Kanonik süreç"
source: content/P4-stochastic-processes/01-kolmogorov-extension/05-kext-canonical.md
source_hash: "d77dba09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Genişleme teoremi yollar üzerinde bir olasılık verir. O zaman yolların kendileri bir süreç oluşturur.

::: definition def:kext-canonical-process (Kanonik süreç)
$S$ bir Polonya uzayı, $T$ boş olmayan bir küme, $(\mu_J)$, $S^J$ uzayları üzerindeki dağılımlardan oluşan bir projektif aile ve $\mu$, @thm:kext-extension teoremindeki olasılık olsun. $(S^T, \mathcal{B}(S)^{\otimes T}, \mu)$ olasılık uzayı üzerinde $X_t(\omega) = \omega(t)$ olsun. $(X_t)_{t \in T}$ sürecine ailenin **kanonik süreç**i (canonical process) denir.
:::

::: lean def:kext-canonical-process
:::

Demek ki $\omega$ örnek noktası yoldur ve $X_t = \pi_t$ koordinatı onun $t$ anındaki değerini okur. @fig:kext-canonical içindeki resim koordinat dönüşümlerini gösterir.

::: figure fig:kext-canonical {fig=p4-kext-canonical width=1.0 panels=2}
Kovaryansı $\min(s, t)$ olan Gauss ailesinin kanonik süreci, numpy tohumu $4$ ile. (a) $\mathbb{R}^{[0, 4]}$'ün yol olarak çizilmiş üç $\omega$ noktası ve $t = 2$ düşey doğrusu üzerindeki $X_2(\omega) = \omega(2)$ değerleri. (b) $X_2$'nin $2000$ yol üzerinden bir histogramı ve $\mathcal{N}(0, 2)$'nin yoğunluğu.
:::

::: corollary cor:kext-existence (Sonlu boyutlu dağılımları verilmiş süreçler)
$S$ bir Polonya uzayı, $T$ boş olmayan bir küme ve $(\mu_J)$, $S^J$ uzayları üzerindeki dağılımlardan oluşan bir projektif aile olsun. O zaman indis kümesi $T$, durum uzayı $S$ ve sonlu boyutlu dağılımları $\mu_J$ olan bir süreç vardır. Özel olarak:

1. $t \in T$ olmak üzere $S$ üzerindeki $\nu_t$ dağılımları için, dağılımları $\nu_t$ olan bağımsız $X_t$ rastgele elemanları vardır;
2. her $m \colon T \to \mathbb{R}$ ve $T \times T$ üzerinde pozitif yarı tanımlı her $K$ için, ortalaması $m$ ve kovaryansı $K$ olan bir Gauss süreci vardır;
3. $S$ üzerindeki bir $P$ Markov çekirdeği ve bir $\mu$ dağılımı için, dağılımları @eq:kext-markov-fdd ile verilen bir $(X_n)_{n \ge 0}$ dizisi vardır.
:::

::: proof
Kanonik süreç için $(X_t)_{t \in J} = \pi_J$'dir, dolayısıyla dağılımı @eq:kext-extension gereğince $\mu \circ \pi_J^{-1} = \mu_J$'dir. Üç durum, @ex:kext-products, @prop:kext-gaussian-consistent ve @ex:kext-markov-family içindeki ailelerdir.
:::

::: lean cor:kext-existence
:::

Madde 1 her indis kümesi için geçerlidir, örneğin $[0, 1]$'in her noktasına konmuş bir madenî para için (@exr:kext-uncountable-coins). Madde 2, $[0, \infty)$ üzerinde $m = 0$ ve $K(s, t) = \min(s, t)$ ile, sonlu boyutlu dağılımları Brown hareketininkiler olan bir süreç verir (@def:brown-brownian). @sec:kext-countable kısmı, bunun yolların sürekliliği hakkında hiçbir şey söylemediğini gösterir. Madde 3 doğru dağılımlara sahip bir dizi verir ve @sec:kext-ionescu kısmı bu dizinin $P$ çekirdekli bir Markov zinciri olduğunu gösterir.

## Her dağılım için bir model

::: proposition prop:kext-unique (Kanonik süreç her sürecin bir modelidir)
$Y$, $(\Omega, \mathcal{F}, \mathbb{P})$ üzerinde, durum uzayı $S$ ve sonlu boyutlu dağılımları $(\mu_J)$ olan bir süreç ve $\mu$, @thm:kext-extension teoremindeki olasılık olsun. O zaman:

1. $\mu_Y = \mu$'dür, dolayısıyla her $A \in \mathcal{B}(S)^{\otimes T}$ için $\mathbb{P}(Y \in A) = \mu(A)$'dır;
2. ölçülebilir her $\Phi \colon S^T \to [0, \infty]$ için ve sınırlı ölçülebilir her $\Phi$ için $\mathbb{E}\, \Phi(Y) = \int_{S^T} \Phi \, d\mu$'dür.
:::

::: proof
$Y$ ve $X$ süreçlerinin sonlu boyutlu dağılımları aynıdır, dolayısıyla @prop:kext-fdd-determine gereğince $\mu_Y = \mu_X = \mu$'dür. Madde 2, $S^T$'nin $Y$ rastgele elemanı için @thm:pexp-change-variables ile verilen değişken değiştirme formülüdür.
:::

::: lean prop:kext-unique
:::

@thm:kext-extension teoremindeki teklik, aynı ispatla, $S$ yerine her $E$ ölçülebilir uzayı için geçerlidir. Mathlib'de bu biçim, ölçülebilir uzayların bir çarpımı üzerindeki sonlu ölçüler için, `MeasureTheory.IsProjectiveLimit.unique` olarak vardır. @exr:kext-lean-unique onu kullanır.

@def:mkv-canonical tanımındaki kanonik zincir, Markov ailesinin $T = \mathbb{N}$ için kanonik sürecidir ve onun $\mathbb{P}_\mu$ dağılımı, bu aile için @thm:kext-extension teoremindeki olasılıktır. Bir zincirin dağılımı hakkındaki bir ifade, örneğin bir kümeye ulaşma olasılığı, $\mathbb{P}_\mu$ hakkında bir ifadedir. Dolayısıyla çekirdeği ve başlangıç dağılımı aynı olan her zincir için, hangi olasılık uzayı üzerinde olursa olsun, geçerlidir.

::: check chk:kext-canonical
1. $\mathbb{N}$ üzerindeki bağımsız hilesiz madenî paraların kanonik süreci için $\{X_1 = X_2\}$ olayını bir yol kümesi olarak yazın ve olasılığını bulun.
2. $Y$ Gauss yürüyüşü ve $\Phi(\omega) = \max(\omega(1), \omega(2), \omega(3))$ olsun. $\mathbb{E}\, \Phi(Y)$ neden yalnızca $\mu_{\{1, 2, 3\}}$'e bağlıdır?
3. Kanonik sürecin tanımı neden bir projektif aileye ihtiyaç duyar?
:::
