---
title: Büyük model
source: content/F8-model-theory/07-types-saturation/07-mtyp-big-model.md
source_hash: "7742a5ea"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birçok akıl yürütme, bir teorinin bütün küçük modellerini içeren ve çok sayıda otomorfizması olan bir model gerektirir. Bu kısım böyle bir model kurar ve kullanımı için bir sözleşme belirler. O zaman tanımlanabilir kapanış ve cebirsel kapanış, otomorfizmalar hakkında sorulara dönüşür.

## Çok sayıda otomorfizması olan bir model

::: theorem thm:mtyp-big-model (Büyük model)
$\mathfrak{M}$ bir $\mathcal{L}$-yapısı ve $\kappa \geq \lvert \mathcal{L} \rvert$ bir kardinal olsun. $\mathfrak{M}$'nin üç özelliği olan bir $\mathfrak{U}$ elemanter genişlemesi vardır.

1. $\mathfrak{U}$ $\kappa^+$-doygundur.
2. $\mathfrak{U}$'dan $\mathfrak{U}$'ya, $\lvert A \rvert \leq \kappa$ olan her $f \colon A \to U$ kısmi elemanter dönüşümü $\mathfrak{U}$'nun bir otomorfizmasına genişler.
3. $\lvert N \rvert \leq \kappa$ olan her $\mathfrak{N} \equiv \mathfrak{M}$'nin $\mathfrak{U}$ içine bir elemanter gömmesi vardır.
:::

::: proof
*Zincir.* $M$ sonluysa $\mathfrak{U} = \mathfrak{M}$ alın. $M$ sonsuz olsun. Özyinelemeyle, $\alpha < \kappa^+$ için $\mathfrak{M}_0 = \mathfrak{M}$ olsun, $\mathfrak{M}_{\alpha + 1}$, $\mathfrak{M}_\alpha$'nın $\lvert M_\alpha \rvert^+$-doygun bir elemanter genişlemesi olsun ve limitlerde birleşim alın. Ardıl adımı, $\lvert M_\alpha \rvert + \lvert \mathcal{L} \rvert$ kardinaliyle @thm:mtyp-saturated-exists gereğince vardır. $\mathfrak{U}$ birleşim olsun. Her $\mathfrak{M}_\alpha$'nın bir elemanter genişlemesidir (@thm:mstr-elementary-chain). $\kappa^+$ düzenli olduğundan (@thm:cof-successor-regular) $U$'nun büyüklüğü en çok $\kappa$ olan bir alt kümesi bir $M_\alpha$'nın içindedir.

*Özellik 1.* $A \subseteq U$, $\lvert A \rvert \leq \kappa$ ve $p \in S_1(A)$ olsun. O zaman bir $\alpha$ için $A \subseteq M_\alpha$ ve $\lvert A \rvert < \lvert M_\alpha \rvert^+$ olur. @rem:mtyp-extension-types gereğince $p$, $\mathfrak{M}_\alpha$ içinde bir tiptir, dolayısıyla $\mathfrak{M}_{\alpha + 1}$ onu gerçekler.

*Özellik 2.* $A \cup f(A) \subseteq M_{\beta_0}$ olan bir $\beta_0 < \kappa^+$ seçin. $\eta < \kappa^+$ için $\beta_{\eta + 1} = \beta_\eta + 2$ olsun, bir $\eta$ limiti için de $\beta_\eta$ öncekilerin en küçük üst sınırı olsun; düzenlilik gereğince bu $\kappa^+$'nın altındadır. $\mathfrak{U}$'dan $\mathfrak{U}$'ya, her biri öncekileri genişleten, tanım kümesi ve görüntüsü $M_{\beta_\eta}$ içinde olan $f_\eta$ kısmi elemanter dönüşümlerini kurarız. $f_0 = f$ olsun ve limitlerde birleşim alın. Her $\beta$ için $\mathfrak{M}_\beta \preccurlyeq \mathfrak{U}$ olduğundan, $M_\beta$'ların alt kümeleri arasındaki bir dönüşüm, ancak ve ancak $\mathfrak{M}_\beta$'lar arasında kısmi elemanterse $\mathfrak{U}$ içinde kısmi elemanterdir.

$f_\eta$ verilmiş ve $\beta = \beta_\eta$ olsun. Tanım kümesinin büyüklüğü en çok $\lvert M_\beta \rvert$'dir ve $\mathfrak{M}_{\beta + 1}$, $\lvert M_\beta \rvert^+$-doygundur. @lem:mtyp-extend-many gereğince $f_\eta$, bir $g \colon M_\beta \to M_{\beta + 1}$ kısmi elemanter dönüşümüne genişler. Aynı biçimde $g^{-1}$, bir $h \colon M_{\beta + 1} \to M_{\beta + 2}$ kısmi elemanter dönüşümüne genişler. $f_{\eta + 1} = h^{-1}$ olsun. Tanım kümesi $M_\beta$'yı içerir, görüntüsü $M_{\beta + 1} \supseteq M_\beta$'dır ve ikisi de $M_{\beta_{\eta + 1}}$ içindedir. $\beta_\eta \geq \eta$ olduğundan her $M_\alpha$ bir $M_{\beta_\eta}$'nın içindedir. Demek ki bütün $f_\eta$'ların birleşimi $U$'dan $U$ üzerine kısmi elemanterdir, yani bir otomorfizmadır.

*Özellik 3.* $\mathfrak{N} \equiv \mathfrak{M} \equiv \mathfrak{U}$ olduğundan $\mathfrak{N}$'den $\mathfrak{U}$'ya boş dönüşüm kısmi elemanterdir. $\kappa^+$ kardinaliyle @lem:mtyp-extend-many lemmasını uygulayın.
:::

::: definition def:mtyp-big-model (Büyük model sözleşmesi)
Sonsuz modelleri olan tam bir $T$ teorisini ve akıl yürütmenin gerektirdiği her kümenin büyüklüğüne eşit ya da ondan büyük olan bir $\kappa \geq \lvert \mathcal{L} \rvert$ kardinalini sabit tutun. $T$'nin, $\kappa$ için @thm:mtyp-big-model teoremindeki özellikleri taşıyan bir $\mathbb{U}$ modeline $T$'nin bir **büyük model**i (big model) denir. Büyüklüğü en çok $\kappa$ olan bir küme *küçüktür*. Bir *model*, $\mathbb{U}$'nun küçük bir elemanter alt yapısıdır ve parametre kümeleri $U$'nun küçük alt kümeleridir.
:::

Özellik 3 gereğince $T$'nin büyüklüğü en çok $\kappa$ olan her modeli, bu anlamda bir modele izomorftur. $\mathbb{U}$ içinde küçük bir küme üzerindeki her tip gerçeklenir ve küçük bir $A$ kümesi üzerindeki tipleri aynı olan iki sıralıdan birini öbürüne $A$ üzerinde bir otomorfizma götürür. Sözleşme bazı adımları yasaklar. $U$ kümesi küçük değildir, bu yüzden $U$ üzerinde tip almayız ve $\mathbb{U}$'nun bunları gerçeklemesini istemeyiz. $p$ küçük bir küme üzerinde bir tip olsun ve $p$'nin her formülünün sonsuz sayıda çözümü olsun. $p$'yi gerçekleyen bütün elemanların $R$ kümesi de küçük değildir: aksi hâlde $p \cup \{x \neq r : r \in R\}$ gerçeklenirdi. Bir akıl yürütme daha büyük bir küme gerektiriyorsa, baştan seçilen daha büyük bir $\kappa$ gerektirir. Bölüm 12 bu sözleşmeyi Kısım 12.5'ten başlayarak kullanır; planlanan F19 cildi de kullanır.

## Kapanış ve otomorfizmalar

$\operatorname{Aut}(\mathbb{U}/A)$, $\mathbb{U}$'nun $A$'nın her elemanını sabit bırakan otomorfizmalarının grubu olsun. Bir $b$ sıralısının $A$ üzerindeki *yörüngesi*, $\sigma \in \operatorname{Aut}(\mathbb{U}/A)$ olan $\sigma(b)$ görüntülerinin kümesidir.

::: theorem thm:mtyp-automorphisms (Otomorfizmalarla kapanış)
$A \subseteq U$ küçük ve $b$, $\mathbb{U}$ içinde bir sıralı olsun.

1. $b$'nin $A$ üzerindeki yörüngesi, $\mathbb{U}$ içinde $\operatorname{tp}(b/A)$'yı gerçekleyen sıralıların kümesidir.
2. Bir $b$ elemanı, ancak ve ancak her $\sigma \in \operatorname{Aut}(\mathbb{U}/A)$ onu sabit bırakıyorsa $\operatorname{dcl}(A)$ içindedir.
3. Bir $b$ elemanı, ancak ve ancak $A$ üzerindeki yörüngesi sonluysa $\operatorname{acl}(A)$ içindedir.
4. $X \subseteq U^n$ parametrelerle tanımlanabilir olsun ve her $\sigma \in \operatorname{Aut}(\mathbb{U}/A)$ için $\sigma(X) = X$ olsun. O zaman $X$, $A$ üzerinde tanımlanabilirdir. Tersine, böyle her $\sigma$, $A$ üzerinde tanımlanabilir bir kümeyi kendisi üzerine götürür.
:::

::: proof
1. $A$ üzerinde bir otomorfizma $A$ üzerindeki formülleri korur, dolayısıyla $\sigma(b)$, $\operatorname{tp}(b/A)$'yı gerçekler. Tersine, $c$ onu gerçekliyorsa, $A$ üzerindeki birim dönüşüm $b \mapsto c$ ile birlikte @prop:mtyp-same-type gereğince kısmi elemanterdir. Tanım kümesi küçüktür, dolayısıyla özellik 2 gereğince bir otomorfizmaya genişler.

2. $b$, $a$ $A$ içinde olmak üzere $\varphi(x, a)$'nın tek çözümüyse $\sigma(b)$ de bir çözümdür, dolayısıyla $\sigma(b) = b$ olur. Tersine, $b \notin \operatorname{dcl}(A)$ ve $\Sigma(x) = \operatorname{tp}(b/A) \cup \{x \neq b\}$ olsun. Sonlu bir parça, bir $\varphi \in \operatorname{tp}(b/A)$ için $\{\varphi, x \neq b\}$'den çıkar. $\varphi$, $\{b\}$'yi tanımlamadığından başka bir çözümü vardır. Demek ki $\Sigma$, küçük $A \cup \{b\}$ kümesi üzerinde bir kısmi tiptir ve bir $c$ onu gerçekler (@lem:mtyp-one-variable). Madde 1 gereğince en az bir $\sigma$, $b$'yi $c \neq b$'ye götürür.

3. $b$, $A$ üzerinde $\varphi(x, a)$ ile tanımlanan sonlu bir kümenin içindeyse yörüngesi o kümenin içindedir. Tersine, $b \notin \operatorname{acl}(A)$ ve $m \geq 1$ olsun. $\Sigma_m(x_1, \dots, x_m)$, her $x_i$'nin $\operatorname{tp}(b/A)$'yı gerçeklediğini ve $x_i$'lerin farklı olduğunu söylesin. Sonlu bir parça bir $\varphi \in \operatorname{tp}(b/A)$ içerir ve $b \notin \operatorname{acl}(A)$ olduğundan $\varphi$'nin sonsuz sayıda çözümü vardır. Demek ki $\Sigma_m$, $A$ üzerinde bir kısmi tiptir ve gerçeklenir. Böylece her $m$ için $\operatorname{tp}(b/A)$'yı gerçekleyen en az $m$ eleman vardır ve madde 1 gereğince yörünge sonsuzdur.

4. Karşıt yön geçerlidir, çünkü $\sigma$ ve $\sigma^{-1}$, $A$ üzerindeki formülleri korur. $X$, $\varphi(x, e)$ ile tanımlansın. $a \in X$ ise ve $a'$, $\operatorname{tp}(a/A)$'yı gerçekliyorsa, madde 1 gereğince bir $\sigma \in \operatorname{Aut}(\mathbb{U}/A)$ için $a' = \sigma(a)$ olur, dolayısıyla $a' \in X$ olur. Dolayısıyla $a \in X$ için $\operatorname{tp}(a/A) \cup \{\neg \varphi(x, e)\}$ kümesi gerçeklenmez. Parametreleri küçük bir küme oluşturur, dolayısıyla @lem:mtyp-one-variable gereğince bir kısmi tip değildir. Demek ki bir $\theta_a \in \operatorname{tp}(a/A)$, $\mathbb{U}$ içinde $\varphi(x, e)$'yi gerektirir. Şimdi $\{\varphi(x, e)\} \cup \{\neg \theta_a : a \in X\}$ kümesi gerçeklenmez: onu gerçekleyen bir $c$, $X$ içinde olur ve $\neg \theta_c$'yi sağlardı, oysa $\theta_c \in \operatorname{tp}(c/A)$'dır. Bu da bir kısmi tip değildir. Demek ki $\varphi(x, e)$'nin $\theta_{a_1} \vee \dots \vee \theta_{a_k}$'yı gerektirdiği $a_1, \dots, a_k \in X$ vardır. $A$ üzerindeki bu formül $X$'i tanımlar.
:::

Madde 4'ün ispatı, @thm:mtyp-separation ispatının $\mathbb{U}$ içindeki hâlidir. @fig:mtyp-orbits madde 1'in yörüngelerini gösterir.

::: figure fig:mtyp-orbits {fig=f8-mtyp-orbits width=0.8}
Küçük bir $A$ kümesi ve $\operatorname{Aut}(\mathbb{U}/A)$'nın bazı yörüngeleri. $\operatorname{dcl}(A)$'nın bir noktası tek elemanlı bir yörüngedir, $\operatorname{acl}(A)$'nın bir noktası sonlu bir yörüngenin içindedir, öbür yörüngeler sonsuzdur. $A$ üzerinde tanımlanabilir bir küme yörüngelerin bir birleşimidir. Resim her sonsuz yörüngenin sonlu sayıda noktasını çizer.
:::

::: example ex:mtyp-root-two-closure (İki cisimde ikinin karekökü)
*$\mathbb{R}$ sıralı cismi.* $\sqrt{2}$ sayısı $x \cdot x = 1 + 1 \wedge 0 < x$'in tek çözümüdür, dolayısıyla $\sqrt{2} \in \operatorname{dcl}(\emptyset)$ olur. $\operatorname{RCF}$'nin bir modelinin her otomorfizması onu sabit bırakır.

*$\mathbb{C}$ cismi.* @ex:mtyp-square-root gereğince $\operatorname{tp}(\sqrt{2}) = \operatorname{tp}(-\sqrt{2})$ olur. $\sqrt{2}$'nin sağladığı, $\emptyset$ üzerindeki bir formülü $-\sqrt{2}$ de sağlar, dolayısıyla hiçbir formül $\{\sqrt{2}\}$'yi tanımlamaz ve $\sqrt{2} \notin \operatorname{dcl}(\emptyset)$ olur. $\sqrt{2}$, $x \cdot x = 1 + 1$'in bir çözümü olarak $\operatorname{acl}(\emptyset)$ içindedir. $\operatorname{ACF}_0$'ın büyük bir modelinde $\sqrt{2}$'nin $\emptyset$ üzerindeki yörüngesi $\{\sqrt{2}, -\sqrt{2}\}$'dir.
:::

Bölüm 12 sanal elemanları, yani tanımlanabilir denklik bağıntılarının sınıflarını da kullanır. $\mathbb{U}$'nun otomorfizmaları bunlar üzerinde etki eder. Madde 2 ve 3, $b$'nin $E$ altındaki sınıfı için de geçerlidir: ispatlarda $x \neq b$ yerine $\neg E(x, b)$, $x_i \neq x_j$ yerine de $\neg E(x_i, x_j)$ koyun.

::: check chk:mtyp-big-model

1. $U$ kümesinin kendisi, sözleşmede neden bir parametre kümesi değildir?
2. $T_\infty$'un büyük bir modelinde, bir $b \notin A$ elemanının küçük bir $A$ kümesi üzerindeki yörüngesi nedir?
3. Özellik 2'nin ispatında $\beta_\eta$'ların zinciri neden her adımda $2$ artar?
:::
