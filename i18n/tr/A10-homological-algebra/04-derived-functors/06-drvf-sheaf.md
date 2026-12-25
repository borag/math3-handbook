---
title: "Bir demetin kohomolojisi"
source: content/A10-homological-algebra/04-derived-functors/06-drvf-sheaf.md
source_hash: "2fcd8088"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Global kesitler

$X$ bir topolojik uzay ve $\mathcal{F}$, $X$ üzerinde bir değişmeli grup demeti olsun. Global kesitlerin grubu için $\Gamma(X, \mathcal{F}) = \mathcal{F}(X)$ yazarız. Demetlerin bir $0 \to \mathcal{F} \to \mathcal{G} \to \mathcal{H} \to 0$ tam dizisi şu tam diziyi verir:
$$ 0 \to \Gamma(X, \mathcal{F}) \to \Gamma(X, \mathcal{G}) \to \Gamma(X, \mathcal{H}) , $$
çünkü bir demet morfizmasının çekirdeği kesitler üzerinde alınır (@thm:shv-abelian). Son dönüşümün örten olması gerekmez. $\mathcal{H}$'nin bir kesiti her noktanın yakınında kaldırılır, ama yerel kaldırmalar birbirine uymayabilir. Demek ki $\Gamma(X, -)$, $\mathsf{Sh}(X, \mathsf{Ab})$'den değişmeli gruplara giden soldan tam bir funktördür ve kaynağında yeterince injektif nesne vardır (@thm:resl-sheaves).

::: definition def:drvf-sheaf-cohomology (Demet kohomolojisi)
Bir $X$ uzayının, değerleri bir $\mathcal{F}$ değişmeli grup demetinde olan **demet kohomolojisi** (sheaf cohomology) şudur:
$$ H^i(X, \mathcal{F}) = R^i\Gamma(X, -)(\mathcal{F}) . $$
Bir $A$ değişmeli grubu için, $\underline{A}$ [[constant-sheaf|sabit demet]] olmak üzere, $H^i(X, \underline{A})$ yerine $H^i(X, A)$ yazarız.
:::

::: lean def:drvf-sheaf-cohomology
:::

Demek ki $H^0(X, \mathcal{F}) = \mathcal{F}(X)$'tir ve @thm:drvf-long-exact gereğince demetlerin bir kısa tam dizisi şu uzun tam diziyi verir:
$$ 0 \to \mathcal{F}(X) \to \mathcal{G}(X) \to \mathcal{H}(X) \xrightarrow{\ \delta\ } H^1(X, \mathcal{F}) \to H^1(X, \mathcal{G}) \to H^1(X, \mathcal{H}) \xrightarrow{\ \delta\ } H^2(X, \mathcal{F}) \to \cdots . $$ {#eq:drvf-sheaf-long}

::: example ex:drvf-one-point (Yapıştıracak bir şeyi olmayan uzaylar)
$X$'in, biricik açık komşuluğu $X$ olan bir $x$ noktası bulunduğunu varsayın. O zaman $\mathcal{F}(X) = \mathcal{F}_x$ bir saptır ve bu, $\mathcal{F}$'nin iki yandan tam bir funktörüdür. Demek ki her $i > 0$ ve bütün demetler için $H^i(X, \mathcal{F}) = 0$'dır. Tek noktalı uzay ve, $x = 0$ ile, Sierpiński uzayı bu türdendir.
:::

## Logaritma

$X = \mathbb{C} \setminus \{0\}$ olsun. @prop:shv-exponential gereğince, üstel fonksiyonlu $0 \to \underline{2\pi i\mathbb{Z}} \to C(-, \mathbb{C}) \to C(-, \mathbb{C}^\times) \to 0$ dizisi $X$ üzerinde tamdır. $g\colon X \to \mathbb{C}^\times$ sürekli olsun. @eq:drvf-sheaf-long gereğince
$$ \delta(g) \in H^1(X, 2\pi i\mathbb{Z}) \quad \text{ancak ve ancak şu koşulda } 0 \text{ olur: } g = \exp \circ f \text{, şu sürekli fonksiyonlardan biri için: } f\colon X \to \mathbb{C} . $$
Demek ki $\delta(g)$, $g$'nin sürekli bir logaritmasının önündeki engeldir ve $g$ hakkında hiçbir şey bilmeyen bir grubun elemanıdır. $g = z$ için logaritma yoktur. $X$ üzerinde $z^k = \exp(f(z))$ ise $f(e^{it}) - ikt$, $t \in [0, 2\pi]$'de süreklidir ve değerleri $2\pi i\mathbb{Z}$'dedir. Demek ki sabittir. $0$ ve $2\pi$'deki değerleri $f(1)$ ve $f(1) - 2\pi i k$'dir, dolayısıyla $k = 0$'dır. Şimdi $\delta$ bir homomorfizmadır ve $\delta(z^k) = k\,\delta(z)$'dir. Demek ki $\delta(z)$'nin mertebesi sonsuzdur ve $H^1(X, 2\pi i\mathbb{Z})$, $\mathbb{Z}$'nin bir kopyasını içerir. @fig:drvf-logarithm içindeki resim, yerel logaritmaların nerede uymadığını gösterir.

::: figure fig:drvf-logarithm {fig=a10-drvf-logarithm width=0.95}
Solda: dört yaya kesilmiş birim çember. Sağda: $z = e^{it}$'nin bir logaritmasının sanal kısmı. $z = 1$'de $0$ değeriyle başlarız ve çemberi bir kez dolaşırız. Her yayın sürekli bir logaritması vardır, ama sondaki değer $2\pi$'dir. $\delta(z)$ sınıfının kaydettiği şey $2\pi i$ sıçramasıdır.
:::

## Geri çekme

Sürekli bir $f\colon Y \to X$ dönüşümü kesitleri geri çeker: $s \in \mathcal{F}(X)$, $f^{-1}\mathcal{F}$'nin (@def:shv-images), $y$ noktasındaki filizi, @eq:shv-inverse-stalk gösterimiyle, $s_{f(y)}$ olan global kesitini verir. Evrensellik bunu bütün derecelere taşır.

::: proposition prop:drvf-pullback (Sınıfların geri çekilmesi) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
$f\colon Y \to X$ sürekli olsun. $\mathcal{F}$'de doğal olan, $\delta$ ile değişmeli olan ve $i = 0$ için kesitlerin geri çekilmesi olan tek bir $f^\ast\colon H^i(X, \mathcal{F}) \to H^i(Y, f^{-1}\mathcal{F})$ homomorfizma ailesi vardır. $g\colon W \to Y$ için $(fg)^\ast = g^\ast f^\ast$'dır.
:::

::: proof
@eq:shv-inverse-stalk gereğince $f^{-1}$ funktörü sapları korur. Demek ki iki yandan tamdır (@thm:shv-abelian) ve $\mathcal{F} \mapsto H^i(Y, f^{-1}\mathcal{F})$ funktörleri bir delta funktörü oluşturur. $H^i(X, -)$ funktörleri ise evrensel bir delta funktörü oluşturur (@cor:drvf-universal). Demek ki kesitlerin geri çekilmesi tek bir biçimde genişler. $(fg)^\ast$ da $g^\ast f^\ast$ da kesitlerin $fg$ boyunca geri çekilmesini genişletir, dolayısıyla eşittirler.
:::

Bir $Y \subseteq X$ alt uzayının içermesi için $f^{-1}\mathcal{F}$ yerine $\mathcal{F}|_Y$, $f^\ast\alpha$ yerine $\alpha|_Y$ ve $H^i(Y, \mathcal{F}|_Y)$ yerine $H^i(Y, \mathcal{F})$ yazarız. Bir $U$ açık kümesi için $\mathcal{F}|_U$ demeti, $U$'nun açık alt kümelerine kısıtlamadır. Bir sabit demetin ters görüntüsü sabittir, dolayısıyla bir $f^\ast\colon H^i(X, A) \to H^i(Y, A)$ da vardır.

::: proposition prop:drvf-locally-zero (Pozitif dereceli sınıflar yerel olarak sıfırdır) {lean="none: the statement uses sheaf cohomology of a topological space as derived functors of global sections, which Mathlib does not have"}
$i > 0$ ve $\alpha \in H^i(X, \mathcal{F})$ olsun. $X$'in her noktasının, $\alpha|_U = 0$ olan bir $U$ açık komşuluğu vardır.
:::

::: proof
$\mathcal{I}$ injektif olmak üzere bir $0 \to \mathcal{F} \to \mathcal{I} \to \mathcal{Q} \to 0$ tam dizisi seçin. $H^i(X, \mathcal{I}) = 0$ olduğundan bir $q \in H^{i-1}(X, \mathcal{Q})$ için $\alpha = \delta(q)$'dur. $x \in X$ olsun. $i = 1$ ise $q$, $\mathcal{Q}$'nun bir kesitidir ve $\mathcal{I} \to \mathcal{Q}$, $x$'teki sap üzerinde örtendir. Demek ki $x$'in bir $U$ açık komşuluğu üzerinde $q|_U$ kesiti, $\mathcal{I}$'nın bir kesitinin görüntüsüdür ve $\alpha|_U = \delta(q|_U) = 0$'dır. $i > 1$ ise tümevarımla bir $U$ için $q|_U = 0$'dır ve $\alpha|_U = \delta(q|_U) = 0$'dır.
:::

Demek ki pozitif dereceli bir kohomoloji sınıfı bir noktanın yakınında görülemez. Bu sınıf, yerel çözümlerin global bir çözüm oluşturmayı nasıl başaramadığını söyler.

::: check chk:drvf-sheaf
1. $H^1(X, \mathcal{F}) = 0$ olsun. Bu, bir $\mathcal{G}/\mathcal{F}$ bölüm demetinin kesitleri hakkında ne söyler?
2. $U \subseteq \mathbb{C} \setminus \{0\}$, $t \leq 0$ sayılarının ışını çıkarılmış düzlem olsun. $\delta(z)|_U$'yu hesaplayın.
3. @prop:drvf-locally-zero, $i = 0$ için neden geçersizdir?
:::
