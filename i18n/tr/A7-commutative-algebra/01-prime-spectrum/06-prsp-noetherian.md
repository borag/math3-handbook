---
title: "Noether uzayları"
source: content/A7-commutative-algebra/01-prime-spectrum/06-prsp-noetherian.md
source_hash: "8863f6d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Noether halkasında ideallerin sonsuz, kesin artan bir zinciri yoktur (A4, @def:noeth-noetherian-ring). Kapalı kümeler kapsamaları ters çevirir, dolayısıyla spektrum üzerinde bu, kapalı kümelerin azalan zincirleri üzerine bir koşul olur.

::: definition def:prsp-noetherian-space (Noether topolojik uzayı)
Bir $X$ topolojik uzayının kapalı alt kümelerinin her azalan $F_1 \supseteq F_2 \supseteq \dots$ zinciri duruyorsa, yani bir $n$ için $F_n = F_{n + 1} = \dots$ oluyorsa $X$'e **Noether topolojik uzayı** (Noetherian topological space) denir.
:::

::: lean def:prsp-noetherian-space
:::

Halkalardaki gibi $X$, ancak ve ancak kapalı alt kümelerinin boş olmayan her kümesinin bir minimal elemanı varsa bir Noether uzayıdır. Bir Noether uzayının her alt kümesi bir Noether uzayıdır, çünkü $Y$'nin $Y \cap F_n$ kapalı kümelerinin azalan bir zinciri $X$ içinde azalan $\overline{Y \cap F_n}$ zincirini verir ve $Y \cap \overline{Y \cap F_n} = Y \cap F_n$'dir.

::: proposition prop:prsp-noetherian-space (Bir Noether halkasının spektrumu)
$A$ bir Noether halkası ise $\operatorname{Spec} A$ bir Noether topolojik uzayıdır.
:::

::: proof
$Z_1 \supseteq Z_2 \supseteq \dots$, $\operatorname{Spec} A$'nın kapalı alt kümeleri olsun. @thm:prsp-correspondence gereğince $I(Z_1) \subseteq I(Z_2) \subseteq \dots$ ideallerin artan bir zinciridir. $A$ Noether halkası olduğundan bu zincir durur ve $Z_n$ kapalı olduğundan $Z_n = V(I(Z_n))$'dir. Dolayısıyla $Z_n$'lerin zinciri de durur.
:::

::: lean prop:prsp-noetherian-space
:::

İspat yalnızca radikal ideallerin artan zincirlerini kullanır, dolayısıyla karşıtı doğru değildir. $A = k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ olsun. $x_i^2 = 0$ olduğundan her asal her $x_i$'yi içerir, dolayısıyla $\operatorname{Spec} A$ tek bir noktadan, $(x_1, x_2, \dots)$'dan oluşur ve bir Noether uzayıdır. Ama $(x_1) \subsetneq (x_1, x_2) \subsetneq \dots$ zinciri hiç durmaz, çünkü $x_1 = \dots = x_n = 0$ koymak $x_{n + 1} \notin (x_1, \dots, x_n)$ olduğunu gösterir.

::: theorem thm:prsp-components (Bir Noether uzayının sonlu sayıda bileşeni vardır)
$X$ bir Noether topolojik uzayı olsun. O zaman $X$, sonlu sayıda indirgenemez kapalı alt kümenin bir $Z_1 \cup \dots \cup Z_r$ birleşimidir. Hiçbir $Z_i$ başka bir $Z_j$'nin içinde değilse $Z_1, \dots, Z_r$ tam olarak $X$'in indirgenemez bileşenleridir.
:::

::: proof
Varlık, A4, @prop:noeth-components önermesindeki Noether tümevarımı akıl yürütmesidir. $\mathcal{S}$, $X$'in, indirgenemez kapalı kümelerin sonlu birleşimi olmayan kapalı alt kümelerinin kümesi olsun. $\mathcal{S}$'nin boş olmadığını varsayalım ve $F$ bir minimal eleman olsun. $\emptyset$ boş birleşim olduğundan $F \neq \emptyset$'dir. $F$ indirgenemez de değildir, dolayısıyla $F_1, F_2$, $F$'den küçük kapalı kümeler olmak üzere $F = F_1 \cup F_2$'dir. Minimallik gereği bunlar $\mathcal{S}$ içinde değildir, dolayısıyla indirgenemez kapalı kümelerin sonlu birleşimleridir ve $F$ de öyledir. Bu, $F \in \mathcal{S}$ ile çelişir.

Yinelenen kümeleri, sonra da başka birinin içinde kesin olarak yer alan her $Z_i$'yi atın. $Z$ bir bileşen olsun. O zaman $Z = (Z \cap Z_1) \cup \dots \cup (Z \cap Z_r)$'dir; bu, $Z$'nin kapalı alt kümelerinin bir birleşimidir. $Z$ indirgenemez olduğundan bir $i$ için $Z \subseteq Z_i$'dir ve $Z$ bir bileşen olduğundan $Z = Z_i$'dir. Tersine, $Z_i$ bir bileşenin içindedir ve ispatladığımıza göre bu bileşen bir $Z_j$'dir. O zaman $Z_i \subseteq Z_j$ olması $i = j$ verir, dolayısıyla $Z_i$ bir bileşendir.
:::

::: lean thm:prsp-components
:::

@cor:prsp-minimal-components ve @prop:prsp-noetherian-space ile birlikte bu, halkalar hakkında bir önerme verir. $A$ bir Noether halkası ve $I$ bir ideal olsun. $V(I)$'nın bileşenleri $I$ üzerinde minimal olan asallarla eşleşir ve $V(I)$, $\operatorname{Spec} A$'nın bir alt kümesi olarak bir Noether uzayıdır. Dolayısıyla $I$ üzerinde sonlu sayıda minimal asal $\mathfrak{p}_1, \dots, \mathfrak{p}_r$ vardır. Özel olarak $A$'nın sonlu sayıda minimal asalı vardır. @prop:prsp-minimal-exist gereğince $I$'yı içeren her asal $\mathfrak{p}_i$'lerden birini içerir, dolayısıyla @cor:prsp-radical-primes şunu verir:
$$ \operatorname{rad}(I) = \mathfrak{p}_1 \cap \dots \cap \mathfrak{p}_r . $$ {#eq:prsp-radical-minimal}

$\mathbb{Z}$ içinde $I = (12)$ için bu, $\operatorname{rad}(12) = (2) \cap (3)$'tür. $k[x, y, z]$ içinde $I = (xy, xz)$ için $(x) \cap (y, z)$'dir. Noether koşulu olmadan sonsuz sayıda minimal asal olabilir. $\mathbb{F}_2$'nin sayılabilir sonsuz sayıda kopyasının çarpımı olan $\mathbb{F}_2^{\mathbb{N}}$ içinde her eleman idempotenttir. Dolayısıyla bir $\mathfrak{p}$ asalı, her elemanı idempotent olan bir tamlık bölgesi verir; bu $\mathbb{F}_2$'dir. Demek ki her asal maksimaldir, aynı zamanda minimaldir. İzdüşümlerin çekirdekleri, bu asalların sonsuz sayıda örneğidir.

## Varyetelerle bağlantı

A4, $F^n$ içindeki her afin varyetenin indirgenemez varyetelerin sonlu bir birleşimi olduğunu ispatladı (A4, @prop:noeth-components). $a \in F^n$ noktası $(x_1 - a_1, \dots, x_n - a_n)$ maksimal idealini verir ve bu ideal, ancak ve ancak her $f \in I$ için $f(a) = 0$ ise $V(I)$'nın içindedir. Bölüm 6 Nullstellensatz'ı ispatlar. Cebirsel kapalı $F$ için bu teorem, bu ideallerin bütün maksimal idealler olduğunu söyler. O zaman varyete, $V(I)$'nın kapalı noktalarının kümesidir ve iki ayrışım eşleşir.

Noether koşulu, kuazi kompaktlığı yalnızca bütün uzaya değil, her alt kümeye verir.

::: example ex:prsp-noetherian-compact (Noether spektrumlarının açık kümeleri)
$X$ bir Noether uzayı, $Y \subseteq X$ ve $U_j$'ler açık olmak üzere $Y \subseteq \bigcup_j U_j$ olsun. $U_j$'lerin sonlu birleşimlerinin tümleyenleri, kapalı kümelerin boş olmayan bir kümesini oluşturur, dolayısıyla bir $U$ sonlu birleşimi bunlar arasında maksimaldir. O zaman her $j$ için $U_j \subseteq U$'dur, yoksa $U \cup U_j$ daha büyük olurdu; dolayısıyla $Y \subseteq U$'dur. Demek ki $X$'in her alt kümesi kuazi kompakttır. Noether halkası olmayan bir halka için bu geçersizdir. $\operatorname{Spec} k[x_1, x_2, \dots]$ içinde $U = D(x_1) \cup D(x_2) \cup \dots$ açık kümesi kuazi kompakt değildir. $(x_1, \dots, x_n)$ noktası $D(x_{n + 1}) \subseteq U$'nun içindedir, ama $D(x_1) \cup \dots \cup D(x_n)$'nin içinde değildir.
:::

::: check chk:prsp-noetherian
1. $\operatorname{Spec} k[x, y]/(x^2 y - y)$'nin indirgenemez bileşenlerini bulun.
2. $\mathbb{Z}/360$'ın minimal asallarını bulun ve kesişimlerinin nilradikal olduğunu kontrol edin.
3. Her sonlu topolojik uzay bir Noether uzayı mıdır?
:::
