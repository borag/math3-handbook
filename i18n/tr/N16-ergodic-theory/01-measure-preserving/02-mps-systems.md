---
title: "Bir ölçüyü koruyan dönüşümler"
source: content/N16-ergodic-theory/01-measure-preserving/02-mps-systems.md
source_hash: "d2dc70c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:mps-system (Ölçü koruyan dönüşümler ve sistemler)
$(X, \mathcal{B}, \mu)$ ve $(Y, \mathcal{C}, \nu)$ ölçü uzayları olsun. Ölçülebilir bir $T : X \to Y$ dönüşümü
$$ \mu(T^{-1}C) = \nu(C) \qquad \text{şu kümelerin her biri için: } C \in \mathcal{C} , $$ {#eq:mps-keep}
yani $T_*\mu = \nu$ ise bir **ölçü koruyan dönüşüm**dür (measure-preserving map). $\mu(X) = 1$ ve $T : X \to X$ ölçü koruyan bir dönüşüm olmak üzere $(X, \mathcal{B}, \mu, T)$'ye bir **ölçü koruyan sistem** (measure-preserving system), kısaca bir sistem denir.
:::

$T$'nin $\mu$'yü *koruduğunu* ve $\mu$'nün $T$ altında *değişmez* olduğunu da söyleriz. N10'un $f$ ve $\varphi$ yazdığı yerde, bir dönüşüm için $T$, $X$ üzerindeki fonksiyonlar için $f, g$ yazarız. Dönüşümün örten ya da birebir olması gerekmez. Tümevarımla $T^n$ her $n \ge 0$ için $\mu$'yü korur ve $T^{-n}A$, $T^n x \in A$ olan $x$'lerin kümesidir. Simetrik farkları $A \mathbin{\triangle} B$ sıfır ölçülü bir küme olan iki küme, sıfır ölçülü kümeler farkıyla eşittir.

Hiç kimse @eq:mps-keep eşitliğini bütün ölçülebilir kümeler için test edemez. Bir [[pi-system|π-sistemi]] yeter.

::: proposition prop:mps-pi-system (Birkaç kümeyi test etmek)
$\mu(X) = \nu(Y) < \infty$ olsun ve $\mathcal{P}$, $Y$ üzerinde $\mathcal{C}$'yi üreten bir π-sistemi olsun. $T : X \to Y$, her $C \in \mathcal{P}$ için $T^{-1}C \in \mathcal{B}$ ve $\mu(T^{-1}C) = \nu(C)$ olan bir dönüşüm olsun. O zaman $T$ ölçü koruyan bir dönüşümdür.
:::

::: proof
$T^{-1}C \in \mathcal{B}$ olan $C$ kümeleri, $\mathcal{P}$'yi içeren bir σ-cebir oluşturur, dolayısıyla $T$ ölçülebilirdir. $T_*\mu$ ve $\nu$ sonlu ölçüleri $\mathcal{P}$ üzerinde ve $Y$ üzerinde uyuşur. @thm:salg-uniqueness gereğince eşittirler.
:::

$[a, b) \subseteq [0, 1)$ aralıkları boş kümeyle birlikte, Borel kümelerini üreten bir π-sistemi oluşturur. Demek ki @eq:mps-preimage, ikiye katlama dönüşümünün $m$'yi koruduğunu ispatlar.

::: proposition prop:mps-integral (Fonksiyonları test etmek)
$T : X \to X$ ölçülebilir olsun. $T$, ancak ve ancak
$$ \int f \circ T \, d\mu = \int f \, d\mu $$ {#eq:mps-integral}
her ölçülebilir $f : X \to [0, \infty]$ için geçerliyse $\mu$'yü korur ve o zaman @eq:mps-integral, integrallenebilir her $f$ için geçerlidir. $X$, Borel kümeleriyle birlikte kompakt bir metrik uzaysa ve $\mu$ sonluysa sürekli $f : X \to \mathbb{R}$ fonksiyonlarını test etmek yeter.
:::

::: proof
@prop:lint-translation gereğince sol taraf $\int f \, d(T_*\mu)$'dür. $T_*\mu = \mu$ ise bu, @eq:mps-integral eşitliğini verir. Tersine, $f = 1_A$ fonksiyonu $\mu(T^{-1}A) = \mu(A)$ verir. Şimdi $X$ kompakt ve metrik olsun. Her açık küme kompakt kümelerin sayılabilir bir birleşimidir, dolayısıyla $\mu$ ve $T_*\mu$ sonlu ölçüleri Radon ölçüleridir (@thm:rmk-regular). Sürekli fonksiyonlar için aynı integralleri verirlerse @thm:rmk-riesz gereğince eşittirler.
:::

Demek ki $1 \le p \le \infty$ için $\lVert f \circ T \rVert_p = \lVert f \rVert_p$'dir. Hemen her yerde $f = g$ ise hemen her yerde $f \circ T = g \circ T$'dir, çünkü sıfır ölçülü bir kümenin $T^{-1}$'i sıfır ölçülü bir kümedir.

## Standart uzaylar

Bu kitabın teoremlerinin çoğu her olasılık uzayı için geçerlidir. Bazıları daha fazla yapı gerektirir.

::: definition def:mps-standard (Standart uzay)
$X$ kompakt bir $K$ metrik uzayının bir Borel alt kümesi, $\mathcal{B}$, $X$'in Borel kümelerinin ailesi ve $\mu$, $\mathcal{B}$ üzerinde bir olasılık olmak üzere $(X, \mathcal{B}, \mu)$'ye bir **standart olasılık uzayı** (standard probability space) denir. İki yönde de ölçülebilir olan birebir örten bir dönüşümün böyle bir uzaya çevirdiği bir uzay da standarttır. Standart bir olasılık uzayı üzerindeki bir sistem, standart bir sistemdir.
:::

$[0, 1)$ aralığı ve simit standarttır. Borel kümeleri üzerinde bir olasılıkla birlikte $\mathbb{R}$ de standarttır, çünkü $(0, 1)$'e homeomorftur. Standart uzayların sayılabilir bir çarpımı standarttır, çünkü kompakt metrik uzayların sayılabilir bir çarpımı kompakt ve metriktir (@thm:metz-countable-product, @thm:tych-tychonoff). İki özelliği kullanırız.

- Sayılabilir bir açık yuvarlar ailesi $\mathcal{B}$'yi üretir ve noktaları ayırır: $x \ne y$ için ailenin bir yuvarı, bunlardan tam olarak bir tanesini içerir. Rasyonel yarıçapları ve sayılabilir yoğun bir kümedeki merkezleri alın.
- $K$ üzerindeki $E \mapsto \mu(E \cap X)$ ölçüsü bir Radon ölçüsüdür. Demek ki her $B \in \mathcal{B}$, ölçüleri $\mu(B)$'ye istediğimiz kadar yaklaşan kompakt kümeler içerir (@thm:rmk-regular).

σ-cebirimiz tamamlanmış değildir. Sıfır ölçülü bir kümenin bir alt kümesi $\mathcal{B}$'de olmayabilir.

## Tersinir sistemler

::: definition def:mps-invertible (Tersinir sistem)
Bir $(X, \mathcal{B}, \mu, T)$ sistemi şu koşulu sağlarsa sıfır ölçülü kümeler farkıyla tersinirdir, kısaca *tersinir*dir: $\mu(X') = 1$ olan öyle bir $X' \in \mathcal{B}$ vardır ki $T$, $X'$ kümesini birebir olarak $X'$ üzerine götürür ve $X' \to X'$ ters dönüşümü ölçülebilirdir.
:::

O zaman $X \setminus X'$ sıfır ölçülü kümesini dışarıda bırakıp $T$'yi birebir örten bir dönüşüm olarak alabiliriz. Ters dönüşüm de $\mu$'yü korur: ölçülebilir $A \subseteq X'$ için $TA$ kümesi ölçülebilirdir ve $\mu(TA) = \mu(T^{-1}(TA) \cap X') = \mu(A)$'dır.

İkiye katlama dönüşümü tersinir değildir. $\mu(X') = 1$ olsun. O zaman hemen hemen her $x \in [0, \frac12)$ için hem $x$ hem $x + \frac12$, $X'$'dedir ve bu iki noktanın görüntüsü aynıdır.

::: check chk:mps-systems
1. Her noktanın ölçüsü $\frac1n$ olmak üzere $X = \{1, \dots, n\}$ olsun. Hangi $T : X \to X$ dönüşümleri bu ölçüyü korur?
2. @prop:mps-pi-system neden $\mu(X) = \nu(Y)$ koşulunu gerektirir? $\mathcal{P} = \{\emptyset\}$ ile bir örnek verin.
3. $T$, $\mu$'yü korusun ve $\mu(A) = 0$ olsun. Hemen hemen hiçbir yörüngenin $A$'ya uğramadığını gösterin.
:::
