---
title: "Serre ölçütü"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/05-cech-criterion.md
source_hash: "66b91425"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kohomolojiden fonksiyonlara

@thm:cech-affine gereğince bir afin şemanın, kuazi koherent demetlerde değerli yüksek kohomolojisi yoktur. Şimdi karşıtını ispatlıyoruz. $H^1$'in sıfır olması, önceden verilen değerleri alan fonksiyonlar sağlar ve yeterince çok fonksiyon bir şemayı afin yapar.

Önce $X = \operatorname{Spec} \mathbb{Z}$ üzerinde bir ideal demetinin nasıl bir fonksiyon verdiğini görelim. $U = D(6)$ açık kümesini ve $P = (5) \in U$ kapalı noktasını alın. $U$'nun dışında $0$ ve $P$'de $1$ olan bir fonksiyon istiyoruz. $X \setminus U = \{(2), (3)\}$'ün ideali $6\mathbb{Z}$, $\{(2), (3), (5)\}$'in ideali $30\mathbb{Z}$'dir. $0 \to 30\mathbb{Z} \to 6\mathbb{Z} \to \mathbb{F}_5 \to 0$ dizisi tamdır. Demek ki $6\mathbb{Z}$'nin bir elemanı, örneğin $f = 6$, $1 \in \mathbb{F}_5$'e gider. Genel bir şemada, ilk demetin $H^1$'i $0$ ise $P$'deki değere giden dönüşüm global kesitler üzerinde örtendir. O zaman $f$'nin tersinir olduğu $X_f$ kümesi $U$'nun içindedir ve $P$'yi içerir (@fig:cech-criterion).

::: figure fig:cech-criterion {fig=g14-cech-criterion width=0.95}
$U$ afin açık kümesindeki $P$ kapalı noktası. $f$ fonksiyonu $Y = X \setminus U$'nun bütün noktalarında $0$'dır ve $P$'deki değeri $1$'dir. Demek ki $P \in X_f \subseteq U$'dur ve $X_f$, $U$'nun bir temel açık kümesidir.
:::

::: theorem thm:cech-serre-criterion (Serre ölçütü) {lean="none: Mathlib does not have the cohomological criterion for affine schemes"}
$X$ bir kuazi kompakt şema olsun. Aşağıdakiler denktir:

1. $X$ afindir.
2. Her $i > 0$ ve $X$ üzerindeki her $\mathcal{F}$ kuazi koherent demeti için $H^i(X, \mathcal{F}) = 0$'dır.
3. Her $\mathcal{I} \subseteq \mathcal{O}_X$ kuazi koherent ideal demeti için $H^1(X, \mathcal{I}) = 0$'dır.
:::

Bu, **afin şemalar için Serre ölçütü**dür (Serre's criterion for affine schemes). Bir Noether şeması üzerinde her kuazi koherent ideal demeti koherenttir, dolayısıyla 3. koşulda koherent ideal demetleri yeter.

::: proof
@thm:cech-affine gereğince 1. koşul 2. koşulu gerektirir; 3. koşul ise 2. koşulun özel bir durumudur. Şimdi 3. koşulu varsayın ve $A = \Gamma(X, \mathcal{O}_X)$ olsun. Plan, $X_{f_i}$ kümeleri afin olan ve $X$'i örten sonlu sayıda $f_i \in A$ bulmak, sonra $f_i$'lerin $A$ idealini ürettiğini göstermek ve @thm:schm-affine-criterion teoremini kullanmaktır.

*Kapalı noktalar.* Boş olmayan her $Z \subseteq X$ kapalı kümesi, $X$'in bir kapalı noktasını içerir. $X$ kuazi kompakt olduğundan, boş olmayan kapalı alt kümelerin azalan bir zincirinin kesişimi boş değildir. Demek ki Zorn lemması gereğince $Z$, boş olmayan minimal bir $Z_0$ kapalı kümesini içerir. $Z_0$'ın her noktasının kapanışı $Z_0$'dır. @prop:schm-generic gereğince $Z_0$'ın böyle yalnızca bir noktası vardır.

*Fonksiyonlar.* $P$, $X$'in bir kapalı noktası, $U$, $P$'nin bir afin açık komşuluğu ve $Y = X \setminus U$ olsun. $\mathcal{I}_Y$ ve $\mathcal{I}_P$, $Y$ ve $P$ indirgenmiş kapalı alt şemalarının ideal demetleri olsun. $\mathcal{I}' = \mathcal{I}_Y \cap \mathcal{I}_P$ demeti kuazi koherenttir (@prop:qcoh-operations). $\mathcal{I}_Y \to \mathcal{O}_X \to \mathcal{O}_X/\mathcal{I}_P$ bileşkesinin çekirdeği $\mathcal{I}'$'dür. Son demet, $P$'deki $\kappa(P)$ gökdelen demetidir; burada $\kappa(P)$ bir karşılaştırma dönüşümü değil, kalan sınıfı cismidir. $\mathcal{I}_Y$'nin $P \notin Y$'deki sapı $\mathcal{O}_{X,P}$ olduğundan bileşke örtendir. Demek ki
$$ 0 \to \mathcal{I}' \to \mathcal{I}_Y \to \kappa(P) \to 0 $$ {#eq:cech-point-sequence}
dizisi tamdır. $H^1(X, \mathcal{I}') = 0$ olduğundan, $P$'deki değeri $1$ olan bir $f \in \Gamma(X, \mathcal{I}_Y) \subseteq A$ vardır. Her $x \in Y$ noktasında $f$'nin filizi maksimal idealdedir. Demek ki $P \in X_f \subseteq U$'dur ve $X_f = D(f|_U)$ afindir.

*Sonlu sayıda fonksiyon.* Bütün bu $X_f$ kümelerinin birleşimi $X$'in bütün kapalı noktalarını içerir. Tümleyeni kapalıdır ve hiçbir kapalı nokta içermez, dolayısıyla boştur. $X$ kuazi kompakt olduğundan bunların sonlu sayıda olanı için $X = X_{f_1} \cup \dots \cup X_{f_n}$'dir.

*Fonksiyonların ideali.* $\varphi : \mathcal{O}_X^n \to \mathcal{O}_X$, $(a_1, \dots, a_n) \mapsto \sum a_if_i$ morfizması örtendir, çünkü her noktada $f_i$'lerden en az biri tersinirdir. $\mathcal{K}$ onun çekirdeği ve $\mathcal{O}_X^s \subseteq \mathcal{O}_X^n$ ilk $s$ koordinata ait olmak üzere $\mathcal{K}_s = \mathcal{K} \cap \mathcal{O}_X^s$ olsun. Bu demetler kuazi koherenttir. $s$ numaralı koordinat birebir bir $\mathcal{K}_s/\mathcal{K}_{s-1} \to \mathcal{O}_X$ dönüşümü verir. Demek ki $\mathcal{K}_s/\mathcal{K}_{s-1}$, bir kuazi koherent ideal demetine izomorftur ve $H^1$'i $0$'dır. $0 \to \mathcal{K}_{s-1} \to \mathcal{K}_s \to \mathcal{K}_s/\mathcal{K}_{s-1} \to 0$ dizilerinden, $s$ üzerinde tümevarımla $H^1(X, \mathcal{K}_s) = 0$ elde ederiz. $s = n$ için bu, $A^n \to A$, $(a_i) \mapsto \sum a_if_i$'nin örten olduğu anlamına gelir. Demek ki $f_i$'ler $A$'yı üretir ve $X$, @thm:schm-affine-criterion gereğince afindir.
:::

## Ölçüt neyi kullanır

::: example ex:cech-criterion-punctured (Orijini çıkarılmış düzlemin sağlamadığı koşul)
$X = \mathbb{A}^2_k \setminus \{0\}$, $f_1 = x$ ve $f_2 = y$ olsun. $X_x$ ve $X_y$ kümeleri afindir ve $X$'i örter. Demek ki $X$ afin olmadığı hâlde, ispatın ilk üç adımının verdiği şeyler elimizdedir. $\varphi : \mathcal{O}_X^2 \to \mathcal{O}_X$, $(a_1, a_2) \mapsto a_1x + a_2y$'nin çekirdeği $(y, -x)$'in katlarından oluşur, dolayısıyla $\mathcal{O}_X$'e izomorftur. $1$ fonksiyonu, $a_1, a_2 \in \Gamma(X, \mathcal{O}_X) = k[x, y]$ ile $a_1x + a_2y$ biçiminde değildir. Yerel olarak $X_x$ üzerinde $1 = \frac{1}{x} \cdot x$ ve $X_y$ üzerinde $1 = \frac{1}{y} \cdot y$'dir. İki çözümün farkı şudur:
$$ (0, \tfrac{1}{y}) - (\tfrac{1}{x}, 0) = -\tfrac{1}{xy}(y, -x) . $$ {#eq:cech-koszul}
Demek ki engel, $-\frac{1}{xy}$'nin $H^1(X, \mathcal{O}_X)$'teki sınıfıdır; bu, işaret farkıyla, bu bölümün ilk sayfasında karşılaştığımız elemandır.
:::

::: pitfall pit:cech-one-ideal
$H^1(X, \mathcal{O}_X)$'in sıfır olması yetmez. $H^1(\mathbb{P}^1_k, \mathcal{O}) = 0$'dır, ama $\mathbb{P}^1_k$ afin değildir. Derecesi $1$ olan iki noktanın ideal demeti $\mathcal{O}(-2)$'ye izomorftur ve $H^1$'inin boyutu $1$'dir. Gerçekten de $\mathbb{P}^1_k$ üzerindeki hiçbir fonksiyonun değeri bu noktaların birinde $0$, ötekinde $1$ değildir.
:::

Ölçütün ilk kullanımı, bir şemanın afin olması için nilpotent fonksiyonların önemli olmadığıdır.

::: corollary cor:cech-reduced (Nilpotent fonksiyonlar ve afin şemalar) {lean="none: the proof uses the cohomological criterion for affine schemes, which Mathlib does not have"}
$X$ bir şema, $\mathcal{J}$, bir $r \geq 1$ için $\mathcal{J}^r = 0$ olan bir kuazi koherent ideal demeti ve $X_0$, $\mathcal{J}$'nin kapalı alt şeması olsun. O zaman $X$, ancak ve ancak $X_0$ afin ise afindir. Özel olarak bir $X$ Noether şeması, ancak ve ancak $X_{\mathrm{red}}$ afin ise afindir.
:::

::: proof
Bir afin şemanın her kapalı alt şeması afindir. Tersine $X_0$ afin olsun. $X$ ve $X_0$ şemalarının topolojik uzayı aynıdır, dolayısıyla $X$ kuazi kompakttır. @thm:cech-affine gereğince $X_0$ üzerindeki her $\mathcal{G}$ kuazi koherent demeti için $H^1(X_0, \mathcal{G}) = 0$'dır. $i = 1$ ile @prop:shfc-thickening gereğince $X$ üzerindeki her $\mathcal{F}$ kuazi koherent demeti için $H^1(X, \mathcal{F}) = 0$ elde ederiz. Demek ki $X$, @thm:cech-serre-criterion gereğince afindir. Bir Noether halkasının nilradikali nilpotenttir ve bir Noether şeması böyle halkaların spektrumlarının sonlu bir birleşimidir. Demek ki nilpotent fonksiyonlarının $\mathcal{J}$ demeti ve bir $r$ için $\mathcal{J}^r = 0$'dır.
:::

::: check chk:cech-criterion

1. $\operatorname{Spec} \mathbb{Z}$'de $U = D(15)$ ve $P = (7)$ olsun. $P$'deki değeri $1$ olan bir $f \in 15\mathbb{Z}$ bulun ve $X_f$'yi betimleyin. $U$'ya eşit midir?
2. İspat, $X$'in kuazi kompakt olduğunu nerede kullanır? İki yeri de bulun.
3. $X$, $k$ üzerinde iki orijinli doğru olsun. $H^1(X, \mathcal{I}) \neq 0$ olan bir $\mathcal{I}$ kuazi koherent ideal demeti bulun.
:::
