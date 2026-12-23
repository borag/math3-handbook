---
title: Etkiler
source: content/N16-ergodic-theory/12-amenable-groups/02-flr-actions.md
source_hash: "854a8e68"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde $\Gamma$, birim elemanı $1$ olan sonlu ya da sonsuz, sayılabilir bir gruptur. $\mathbb{Z}^d$ için $+$ ve $0$ yazarız. $(X, \mathcal{B}, \mu)$ bir olasılık uzayıdır.

::: definition def:flr-action (Bir grubun etkisi)
$\Gamma$'nın $(X, \mathcal{B}, \mu)$ üzerindeki bir **ölçü koruyan etki**si (measure-preserving action), $g \in \Gamma$ için, $T_1 = \mathrm{id}$, $T_g T_h = T_{gh}$ ve bütün $A \in \mathcal{B}$ için $\mu(T_g^{-1}A) = \mu(A)$ olan ölçülebilir $T_g : X \to X$ dönüşümlerinin bir ailesidir.

Değişmez kümelerin σ-cebiri $\mathcal{I}_\Gamma = \{ A \in \mathcal{B} : T_g^{-1}A = A \text{ şu elemanların her biri için: } g \in \Gamma \}$'dır. Her $A \in \mathcal{I}_\Gamma$'nın ölçüsü $0$ ya da $1$ ise etki ergodiktir. Sonsuz bir grubun etkisi, bütün $A, B \in \mathcal{B}$ ve $\varepsilon > 0$ için aşağıdakini yalnızca sonlu sayıda $g$ sağlıyorsa karıştırıcıdır:
$$ \lvert \mu(A \cap T_g^{-1}B) - \mu(A)\mu(B) \rvert > \varepsilon . $$ {#eq:flr-mixing}
:::

Her $T_g$ tersinirdir ve tersi $T_{g^{-1}}$'dir. $\mathbb{Z}$'nin bir etkisi, tek bir tersinir $T$ dönüşümünün $T_n = T^n$ kuvvetlerinden oluşur.

::: lemma lem:flr-invariant (Değişmezlik ve sıfır ölçülü kümeler)
$f$ integrallenebilir olsun.

1. Her $g \in \Gamma$ için hemen her yerde $f \circ T_g = f$ ise, $\mathcal{I}_\Gamma$-ölçülebilir bir $f^*$ için hemen her yerde $f = f^*$'dır.
2. Her $g$ için hemen her yerde $\mathbb{E}[f \circ T_g \mid \mathcal{I}_\Gamma] = \mathbb{E}[f \mid \mathcal{I}_\Gamma]$'dır.
:::

::: proof
*Madde 1.* Bir $g$ için $f(T_gx) \ne f(x)$ olan $x$'lerin $N$ kümesi, sıfır ölçülü kümelerin sayılabilir bir birleşimidir. Demek ki $X' = \bigcap_h T_h^{-1}(X \setminus N)$ kümesinin ölçüsü $1$'dir ve bu küme değişmezdir. $f^* = f \cdot 1_{X'}$ fonksiyonu her noktada değişmezdir, dolayısıyla $\mathcal{I}_\Gamma$-ölçülebilirdir.

*Madde 2.* $A \in \mathcal{I}_\Gamma$ için $1_A = 1_A \circ T_g$'dir. Demek ki $\int_A f \circ T_g \, d\mu = \int (1_A f) \circ T_g \, d\mu = \int_A f \, d\mu$'dür.
:::

## Örnekler

*Değişmeli dönüşümler.* $T_1, \dots, T_d$, $\mu$'yü koruyan ve birbiriyle değişmeli olan tersinir dönüşümler olsun. O zaman $u \in \mathbb{Z}^d$ için $T_u = T_1^{u_1} \cdots T_d^{u_d}$, $\mathbb{Z}^d$'nin bir etkisidir. Bu etki, tek başına hiçbir $T_u$ ergodik olmasa da ergodik olabilir. Ağırlıkları $\frac14$ olan dört noktalı $X = \{0, 1\}^2$'yi alın; $T_1$ birinci koordinatı, $T_2$ ikincisini değiştirsin. Etki dört noktanın hepsini birbirine bağlar, ama tek bir $T_u$ dönüşümünün bir yörüngesinde en çok iki nokta vardır.

*Boyamalar.* $X = \{0, \dots, k-1\}^{\Gamma}$, $\Gamma$'nın $x = (x_h)_{h \in \Gamma}$ boyamalarının kümesi olsun. $\mu$ ölçüsü renkleri bağımsız yapar ve her birinin dağılımı $p$'dir. Kaydırma şudur:
$$ (T_gx)_h = x_{hg} . $$ {#eq:flr-shift}
Bu bir etkidir, çünkü $(T_g(T_hx))_k = (T_hx)_{kg} = x_{kgh}$'dir. $\mu$'yü korur, çünkü yalnızca bağımsız koordinatların adlarını değiştirir. $\Gamma = \mathbb{Z}$ için bu, iki yönlü Bernoulli kaydırmasıdır (@def:mps-bernoulli). $\Gamma = \mathbb{Z}^d$ için $(T_ux)_v = x_{u+v}$'dir.

::: proposition prop:flr-bernoulli (Boyamalar)
$\Gamma$ sonsuz olsun. O zaman $\Gamma$'nın bağımsız boyamaları üzerindeki kaydırma karıştırıcı ve ergodiktir.
:::

::: proof
$A$ ve $B$ yalnızca sonlu $K$ ve $L$ kümelerinin renklerine bağlı olsun. O zaman $T_g^{-1}B$, $Lg$'nin renklerine bağlıdır. Sonlu $L^{-1}K$ kümesinin dışındaki bütün $g$'ler için $K$ ve $Lg$ kümeleri ayrıktır, dolayısıyla $A$ ve $T_g^{-1}B$ bağımsızdır. Böylece $u$ ve $v$ böyle kümelerin gösterge fonksiyonlarının doğrusal bileşimleriyse, sonlu sayıda $g$ dışında bütün $g$'ler için $\int u \cdot v \circ T_g \, d\mu = \int u \, d\mu \int v \, d\mu$'dür. Bu $u$'lar $L^2$'de yoğundur (@lem:wmx-pi-dense). Cauchy-Schwarz eşitsizliği gereğince, $u$ ve $v$ $L^2$'de az değişirse iki taraf da az değişir. Demek ki etki karıştırıcıdır.

Karıştırıcı bir etki ergodiktir: $B = A \in \mathcal{I}_\Gamma$ için @eq:flr-mixing, her $\varepsilon > 0$ için $\mu(A) - \mu(A)^2 \le \varepsilon$ verir.
:::

*Simidin otomorfizmaları.* $\lvert \det M \rvert = 1$ olan tam sayı elemanlı $M$ matrislerinden oluşan bir grup, $\mathbb{T}^d$ üzerinde $x \mapsto Mx$ ile etki eder ve Lebesgue ölçüsünü korur (@thm:mps-toral). Matrislerden biri ergodikse grup ergodik olarak etki eder (@thm:wmx-toral). Bir örnek, determinantı $1$ olan $2 \times 2$ tam sayı matrislerinin grubu $\mathrm{SL}_2(\mathbb{Z})$'dir.

## İki yan

Çarpanların sırası önemlidir. $X$ üzerindeki bir $f$ fonksiyonu için $V_gf = f \circ T_g$ olsun. O zaman $V_gV_hf = f \circ T_h \circ T_g = V_{hg}f$'dir. Sonlu, boş olmayan bir $F \subseteq \Gamma$ kümesi için şöyle tanımlayalım:
$$ A_F f(x) = \frac{1}{\lvert F \rvert} \sum_{g \in F} f(T_gx) , \qquad \text{dolayısıyla} \qquad A_F(V_hf)(x) = \frac{1}{\lvert F \rvert} \sum_{g \in hF} f(T_gx) . $$ {#eq:flr-average}
Fonksiyondaki bir $h$ adımı $F$'yi, soldan, $hF$'ye taşır. Demek ki bu ortalamalar, $hF \triangle F$'si küçük olan sonlu kümeler gerektirir. $f \circ T_g^{-1}$'in $g \in F$ üzerinden ortalamaları ise küçük $Fh \triangle F$ gerektirir. Bütün bölümde sol yanı kullanırız.

::: check chk:flr-actions
1. $T$, $\mu$'yü koruyan tersinir bir dönüşüm olsun. $\mathbb{Z}^2$'nin $T_{(i, j)} = T^{i-j}$ etkisi ne zaman ergodiktir? $\mathcal{B}$'de $0 < \mu(A) < 1$ olan bir küme varsa bu etki karıştırıcı olabilir mi?
2. $(S_gx)_h = x_{gh}$ genel olarak neden @def:flr-action anlamında bir etki değildir? Formülü düzeltin.
:::
