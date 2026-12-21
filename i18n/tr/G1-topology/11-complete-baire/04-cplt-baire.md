---
title: Baire teoremi metrik uzayların ötesinde
source: content/G1-topology/11-complete-baire/04-cplt-baire.md
source_hash: "fc34a69d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:baire-space koşulu yalnızca açık kümeleri ve yoğun kümeleri kullanır. Bu yüzden her topolojik uzayda anlamlıdır. Bundan sonra, yoğun açık kümelerin her sayılabilir kesişimi yoğun olan topolojik uzaya [[baire-space|Baire uzayı]] diyeceğiz. @cor:cplt-baire gereğince her tam metriklenebilir uzay bir Baire uzayıdır. İkinci büyük sınıfın bir metriği yoktur.

::: lemma lem:cplt-lch-closures (Küçük kompakt kapanışlar)
$X$ yerel kompakt bir Hausdorff uzayı olsun, $W$ kümesi $X$ içinde açık olsun ve $x \in W$ olsun. O zaman $x \in V$, $\overline{V}$ kompakt ve $\overline{V} \subseteq W$ olacak şekilde açık bir $V$ kümesi vardır.
:::

::: proof
$X^*$ tek nokta kompaktlaştırması kompakt bir Hausdorff uzayıdır (@thm:tcpt-one-point). Bu yüzden @thm:sax-compact-normal gereğince normaldir ve noktaları kapalıdır. $W$ kümesi $X^*$ içinde açıktır. Öyleyse $X^*$ içinde, $x \in V$ olan ve $X^*$ içindeki kapanışı $W$ içinde kalan açık bir $V$ kümesi vardır. $V \subseteq W$ alabiliriz, böylece $V$ kümesi $X$ içinde açıktır. $V$'nin $X^*$ içindeki kapanışı kompakt bir uzayın kapalı alt kümesidir, bu yüzden kompakttır ve $X$ içinde yer alır. Dolayısıyla bu kapanış aynı zamanda $V$'nin $X$ içindeki kapanışıdır.
:::

::: lean lem:cplt-lch-closures
:::

::: theorem thm:cplt-baire-lch (Yerel kompakt uzaylar için Baire teoremi)
Her yerel kompakt Hausdorff uzayı bir Baire uzayıdır.
:::

::: proof
$U_1, U_2, \dots$, $X$'in yoğun açık kümeleri olsun ve $W$ boş olmayan açık bir küme olsun. $W$ içinde $\bigcap_n U_n$ kümesine ait bir nokta bulacağız. $U_1$ yoğun olduğundan $W \cap U_1$ kümesi açıktır ve boş değildir. @lem:cplt-lch-closures gereğince $\overline{V_1}$ kompakt ve $\overline{V_1} \subseteq W \cap U_1$ olacak şekilde boş olmayan açık bir $V_1$ kümesi vardır. $V_n$ verildiğinde $V_n \cap U_{n + 1}$ kümesi açıktır ve boş değildir. $\overline{V_{n + 1}} \subseteq V_n \cap U_{n + 1}$ olacak şekilde boş olmayan açık bir $V_{n + 1}$ seçeriz (@fig:cplt-baire-lch). $\overline{V_n}$ kapalı kümeleri boş değildir, iç içedir ve kompakt $\overline{V_1}$ kümesinde yer alır. Bunlardan oluşan sonlu bir ailenin kesişimi en küçük olandır ve boş değildir. Bu yüzden @thm:tcpt-fip gereğince ortak bir $p$ noktaları vardır. O zaman $p \in \overline{V_1} \subseteq W$ olur, her $n$ için $p \in \overline{V_{n + 1}} \subseteq U_{n + 1}$ olur ve $p \in U_1$ olur.
:::

::: lean thm:cplt-baire-lch
:::

::: figure fig:cplt-baire-lch {fig=g1-cplt-baire-lch width=0.75}
@thm:cplt-baire-lch teoreminin ispatı. Her $V_{n + 1}$ açık kümesinin kompakt kapanışı $V_n \cap U_{n + 1}$ içindedir. Burada yoğun açık $U_{n + 1}$ kümesi resimde çizilen eğrileri içermez. Kompaktlık tamlığın yerini alır: iç içe kapanışların ortak bir $p$ noktası vardır.
:::

İspat, tamlığın yerine kompaktlığı koyan @thm:baire-category ispatıdır. İki sınıf birbirinden farklıdır. $[0, \omega_1]$ ve $[0, 1]^{\mathbb{R}}$ kompakt Hausdorff uzayları Baire uzayıdır ve metriklenebilir değildir. $\mathcal{N}$ Polonya uzayı ise yerel kompakt değildir (@chk:cplt-polish). Teoremin metriği olmayan uzaylardaki bir kullanımı şudur.

::: proposition prop:cplt-countable-lch (Sayılabilir yerel kompakt uzaylar)
Boş olmayan, sayılabilir, yerel kompakt bir Hausdorff uzayının bir yalıtılmış noktası vardır. Sayılabilir, yerel kompakt bir Hausdorff topolojik grubu ayrıktır.
:::

::: proof
$X = \{ x_1, x_2, \dots \}$ olsun. $X$ bir Hausdorff uzayı olduğundan her nokta kapalıdır. Hiçbir nokta yalıtılmış değilse her $X \setminus \{ x_n \}$ kümesi açık ve yoğundur ve bunların kesişimi boştur. Bu, @thm:cplt-baire-lch ile çelişir. Bir $G$ grubu için bir $\{ g \}$ kümesi açıktır. Her $h \in G$ için $x \mapsto h g^{-1} x$ dönüşümü $G$'nin $g$'yi $h$'ye götüren bir homeomorfizmasıdır, dolayısıyla $\{ h \}$ açıktır.
:::

::: lean prop:cplt-countable-lch
:::

Demek ki hiç yalıtılmış noktası olmayan $\mathbb{Q}$ yerel kompakt değildir ve çemberin alt uzayı olarak aldığı topolojiyle $\mathbb{Q}/\mathbb{Z}$ grubu da yerel kompakt değildir. $\mathbb{Q}$ uzayı ayrıca bir Baire uzayı da değildir: yukarıdaki ispat ona olduğu gibi uygulanır.

::: check chk:cplt-baire
1. $[0, \omega_1)$ uzayı bir Baire uzayı mıdır? ($\alpha < \omega_1$ olmak üzere her $[0, \alpha]$ aralığı kompakt ve açıktır.)
2. @thm:cplt-baire-lch teoreminin ispatı $U_n$ kümelerinin açık olduğunu nerede kullanır?
3. Yalıtılmış olmayan tek bir noktası bulunan sayılabilir bir kompakt Hausdorff uzayı verin.
:::
