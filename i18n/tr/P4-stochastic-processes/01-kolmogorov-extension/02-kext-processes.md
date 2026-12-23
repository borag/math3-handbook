---
title: "Süreçler ve dağılımları"
source: content/P4-stochastic-processes/01-kolmogorov-extension/02-kext-processes.md
source_hash: "3e403687"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir süreç, zamanla indislenmiş bir rastgele değişkenler ailesidir. Zaman kümesi $\mathbb{N}$, $[0, \infty)$ ya da başka herhangi bir küme olabilir, değerler de herhangi bir ölçülebilir uzayda bulunabilir. Bu bölümde $\mathbb{N} = \{1, 2, \ldots\}$'dir; $0$ anında başlayan Markov zincirleri bunun dışındadır, onlarda $\mathbb{N} = \{0, 1, 2, \ldots\}$ alınır.

::: definition def:kext-process (Stokastik süreç)
$(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayı, $(E, \mathcal{E})$ bir ölçülebilir uzay ve $T$ boş olmayan bir küme olsun. $E$'nin $\Omega$ üzerindeki rastgele elemanlarının bir $X = (X_t)_{t \in T}$ ailesine, indis kümesi $T$ ve durum uzayı $E$ olan bir **stokastik süreç** (stochastic process) denir. Her $\omega \in \Omega$ için $T$'den $E$'ye giden $t \mapsto X_t(\omega)$ fonksiyonuna $\omega$'nın **örnek yol**u (sample path) denir.
:::

::: lean def:kext-process
:::

Demek ki bir süreç rastgele bir fonksiyondur. Bunu kesinleştirmek için $E^T$, bütün $\omega \colon T \to E$ fonksiyonlarının kümesi olsun. $J \subseteq T$ için $\pi_J \colon E^T \to E^J$, $\omega \mapsto \omega|_J$ kısıtlaması olsun ve $\omega \mapsto \omega(t)$ koordinatı için $\pi_t$ yazalım. $I \subseteq J$ için $\pi_{JI} \colon E^J \to E^I$, $J$'den $I$'ya kısıtlama olsun. O zaman
$$ \pi_I = \pi_{JI} \circ \pi_J , \qquad \pi_{IH} \circ \pi_{JI} = \pi_{JH} \qquad \text{şu kümeler için: } H \subseteq I \subseteq J . $$ {#eq:kext-proj-compose}
$E^T$ üzerindeki $\mathcal{E}^{\otimes T}$ çarpım σ-cebiri, koordinatların ürettiği σ-cebirdir, yani her $\pi_t$'yi ölçülebilir yapan en küçük σ-cebirdir. İki çarpan için bu, @def:fub-product-sigma tanımındaki σ-cebirdir, $T = \mathbb{N}$ ve $E = \mathbb{R}$ için ise P3'ün σ-cebiridir. $\Omega$'dan $E^T$'ye giden $\omega \mapsto (X_t(\omega))_{t \in T}$ dönüşümü, @prop:pspace-measurable-generator gereğince $(E^T, \mathcal{E}^{\otimes T})$'nin bir rastgele elemanıdır, çünkü $\pi_t^{-1}(B)$'nin ters görüntüsü $\{X_t \in B\}$ olayıdır. Bu elemanın $\mu_X$ dağılımı (@def:pspace-law), sürecin dağılımıdır.

## Silindirler

::: definition def:kext-cylinder-sigma (Silindir σ-cebiri)
$E^T$'nin bir **ölçülebilir silindir**i (measurable cylinder), şu biçimdeki bir kümedir:
$$ \pi_J^{-1}(B) = \{ \omega \in E^T : \omega|_J \in B \} $$
Burada $J \subseteq T$ sonlu ve boş olmayan bir küme, $B \in \mathcal{E}^{\otimes J}$ ise bir tabandır. $E^T$ üzerinde ölçülebilir silindirlerin ürettiği σ-cebire **silindir σ-cebiri** (cylinder σ-algebra) denir.
:::

::: lean def:kext-cylinder-sigma
:::

Bir silindir, yolun sonlu sayıda değerine bir koşul koyar, geri kalanına hiçbir koşul koymaz. $J = \{t_1, \ldots, t_k\}$ ve bir $B = B_1 \times \cdots \times B_k$ kutusu için silindir, $t_i$ anlarında $B_i$ pencerelerinden geçen yolların kümesidir. @fig:kext-cylinder içindeki resim böyle bir kümeyi gösterir.

::: figure fig:kext-cylinder {fig=p4-kext-cylinder width=1.0 panels=2}
Kovaryansı $\min(s, t)$ olan simüle edilmiş Gauss yolları için $A = \{\omega : \omega(1) \in [0, 1], \, \omega(3) \in [1, 2]\}$ silindiri, numpy tohumu $2$ ile. (a) Otuz yol; $A$'daki yollar vurgu renginde, iki pencere çubuk olarak. (b) $400$ yolun $(\omega(1), \omega(3))$ ikilileri ve $A$'nın $[0, 1] \times [1, 2]$ tabanı.
:::

::: example ex:kext-walk-cylinder (Gauss yürüyüşünün bir silindiri)
$(S_t)$, @eq:kext-min-cov eşitliğindeki gibi $\operatorname{Cov}(S_s, S_t) = \min(s, t)$ olan merkezlenmiş bir Gauss süreci olsun. $S_3 - S_1$ değişkeni $S_1$'den bağımsızdır ve dağılımı $\mathcal{N}(0, 2)$'dir. $\varphi$ standart normal yoğunluğu ve $\Phi$ dağılım fonksiyonu ile
$$ \mathbb{P}(S_1 \in [0, 1], \, S_3 \in [1, 2]) = \int_0^1 \varphi(x) \Big( \Phi\Big(\frac{2 - x}{\sqrt{2}}\Big) - \Phi\Big(\frac{1 - x}{\sqrt{2}}\Big) \Big) \, dx = 0.0721 . $$
Go fonksiyonu `WalkCylinder` bu integrali hesaplar. $1$ tohumuyla simüle edilen $10^5$ tane $(S_1, S_2, S_3)$ vektöründe, silindirde bulunanların oranı $0.0728$'dir.
:::

::: proposition prop:kext-cylinder-product (Silindirler çarpım σ-cebirini üretir)
$(E, \mathcal{E})$ bir ölçülebilir uzay ve $T$ boş olmayan bir küme olsun.

1. Her sonlu $J \subseteq T$ için $\pi_J$ dönüşümü $(E^T, \mathcal{E}^{\otimes T})$'den $(E^J, \mathcal{E}^{\otimes J})$'ye ölçülebilirdir.
2. Ölçülebilir silindirler, $E^T$'nin alt kümelerinden oluşan bir cebir oluşturur.
3. Silindir σ-cebiri $\mathcal{E}^{\otimes T}$'ye eşittir.
:::

::: proof
1. $\mathcal{E}^{\otimes J}$ σ-cebirini, $t \in J$ ve $B \in \mathcal{E}$ olmak üzere $\{ y \in E^J : y(t) \in B \}$ kümeleri üretir. Böyle bir kümenin $\pi_J$ altındaki ters görüntüsü $\pi_t^{-1}(B)$'dir ve bu, $\mathcal{E}^{\otimes T}$'dedir. Dolayısıyla @prop:pspace-measurable-generator uygulanır.
2. Tabanları $B \subseteq E^J$ ve $C \subseteq E^K$ olan iki silindir, @eq:kext-proj-compose gereğince, $L = J \cup K$ üzerinde, tabanları $\pi_{LJ}^{-1}(B)$ ve $\pi_{LK}^{-1}(C)$ olan silindirlerdir. Aynı $L$ üzerinde, silindirlerin birleşimleri ve tümleyenleri de silindirdir. Ayrıntılar @exr:kext-cylinder-product alıştırmasındadır.
3. Madde 1 gereğince her ölçülebilir silindir $\mathcal{E}^{\otimes T}$'dedir, dolayısıyla silindir σ-cebiri $\mathcal{E}^{\otimes T}$'nin içindedir. Tersine, $\pi_t^{-1}(B)$, $J = \{t\}$ ve $B$ tabanıyla ölçülebilir silindirdir. Dolayısıyla $\mathcal{E}^{\otimes T}$'nin üreteçleri silindir σ-cebirindedir.
:::

::: lean prop:kext-cylinder-product
:::

Bir $S$ Polonya uzayı için $\mathcal{B}(S)$ Borel σ-cebirini alırız. Sonlu bir $J$ için $S^J$ çarpımının Borel σ-cebiri $\mathcal{B}(S)^{\otimes J}$'dir. Gerçekten de koordinatlar süreklidir, bu yüzden $\mathcal{B}(S)^{\otimes J}$'nin her kümesi Borel kümesidir. Tersine, $S$'nin açık yuvarlardan oluşan sayılabilir bir tabanı vardır, bu yüzden $S^J$'nin her açık kümesi, yuvar çarpımlarının sayılabilir bir birleşimidir. Demek ki silindirlerin tabanları $S^J$'nin Borel kümeleridir.

## Sonlu boyutlu dağılımlar

::: definition def:kext-fdd (Sonlu boyutlu dağılımlar)
$X = (X_t)_{t \in T}$, durum uzayı $(E, \mathcal{E})$ olan bir süreç olsun. Sonlu ve boş olmayan bir $J \subseteq T$ kümesi için $(X_t)_{t \in J}$'nin $(E^J, \mathcal{E}^{\otimes J})$ üzerindeki $\mu_J$ dağılımına $X$'in bir **sonlu boyutlu dağılım**ı (finite-dimensional distribution) denir. Sürecin dağılımı cinsinden $\mu_J = \mu_X \circ \pi_J^{-1}$'dir.
:::

::: lean def:kext-fdd
:::

Sıradaki sonuç, bunların bütün sürecin dağılımını belirlediğini söyler.

::: proposition prop:kext-fdd-determine (Sonlu boyutlu dağılımlar dağılımı belirler)
$X$ ve $Y$, indis kümeleri aynı $T$ ve durum uzayları aynı $E$ olan, belki farklı olasılık uzayları üzerinde tanımlı süreçler olsun. Sonlu boyutlu dağılımları aynıysa $\mathcal{E}^{\otimes T}$ üzerinde $\mu_X = \mu_Y$'dir.
:::

::: proof
Bir $\pi_J^{-1}(B)$ ölçülebilir silindiri için $\mu_X(\pi_J^{-1}(B)) = \mu_J(B) = \mu_Y(\pi_J^{-1}(B))$. Ölçülebilir silindirler, @prop:kext-cylinder-product gereğince, bir cebir, dolayısıyla bir π-sistemi oluşturur ve $\mathcal{E}^{\otimes T}$'yi üretir. Dolayısıyla @thm:pspace-law-unique gereğince $\mu_X = \mu_Y$'dir.
:::

::: lean prop:kext-fdd-determine
:::

Tek tek $X_t$ değerlerinin dağılımları yetmez. $Z$ standart normal olsun, her $t \in [0, 1]$ için $X_t = Z$ olsun ve $(Y_t)$'ler, her birinin dağılımı $\mathcal{N}(0, 1)$ olmak üzere, bağımsız olsun. Her $X_t$'nin ve her $Y_t$'nin dağılımı $\mathcal{N}(0, 1)$'dir. Ama $\mu_{\{0, 1\}}$, $X$ için $(Z, Z)$'nin düzlemin köşegeni üzerindeki dağılımı, $Y$ için ise $\mathcal{N}(0, I)$'dır.

::: check chk:kext-processes
1. $\{S_1 > 0, \, S_2 > 0\}$ olayını, $J$ kümesi ve tabanıyla birlikte, $\mathbb{R}^{\mathbb{N}}$'nin bir ölçülebilir silindiri olarak yazın.
2. Sonlu bir $T$ için $\mathcal{E}^{\otimes T}$'nin her kümesinin bir ölçülebilir silindir olduğunu gösterin.
3. $\{S_n > 0 \text{, her } n \text{ için}\}$ olayı $\mathcal{B}(\mathbb{R})^{\otimes \mathbb{N}}$'dedir. Bu olay bir ölçülebilir silindir midir?
:::
