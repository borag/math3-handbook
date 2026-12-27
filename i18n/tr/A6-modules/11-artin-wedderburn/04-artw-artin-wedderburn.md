---
title: Artin-Wedderburn teoremi
source: content/A6-modules/11-artin-wedderburn/04-artw-artin-wedderburn.md
source_hash: "a9b76889"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Yarı basit halkalar matris halkalarının çarpımıdır

Bir yarı basit halkanın sonlu sayıda basit modülü vardır (@cor:ssm-ring-finite). Bunların her biri bir matris halkası verir ve halka bu halkaların çarpımıdır.

::: theorem thm:artw-artin-wedderburn (Artin-Wedderburn teoremi)
$R$ bir yarı basit halka olsun. O zaman
$$ R \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r) $$ {#eq:artw-product}
eşitliği, $D_1, \dots, D_r$ bölme halkaları ve $n_i \geq 1$ tam sayıları için sağlanır. Burada $r$, izomorfizma farkıyla basit sol $R$-modüllerin sayısıdır ve $(n_i, D_i)$ ikilileri sıralama ve $D_i$'lerin izomorfizması farkıyla tektir. Tersine, böyle her çarpım bir yarı basit halkadır.
:::

::: lean thm:artw-artin-wedderburn
:::

Buna **Artin-Wedderburn teoremi** (Artin-Wedderburn theorem) denir. @fig:artw-blocks içindeki resimde $R$'nin bir elemanı blok köşegen bir matristir ve $i$. bloğun elemanları $D_i$'dedir.

::: figure fig:artw-blocks {fig=a6-artw-blocks width=0.75}
$M_2(D_1) \times D_2 \times M_3(D_3)$ halkası, blok köşegen $6 \times 6$ matrisler olarak. Blokların dışındaki hücreler $0$'dır. $i$ bloğunun birimi merkezî idempotent $e_i$'dir ve $e_1 + e_2 + e_3 = 1$.
:::

::: proof
$S_1, \dots, S_r$, izomorfizma farkıyla basit sol $R$-modülleri olsun. @cor:ssm-ring-finite gereğince ${}_R R$, basit sol ideallerin sonlu bir direkt toplamıdır ve her $S_i$ bu toplamda görünür. Toplam terimlerini tipe göre gruplayın: bütün $n_i \geq 1$ olmak üzere ${}_R R \cong S_1^{n_1} \oplus \dots \oplus S_r^{n_r}$. $E_i = \operatorname{End}_R(S_i)$ olsun. @thm:ssm-schur gereğince bu bir bölme halkasıdır. @thm:lmod-end-of-r ve @thm:ssm-end-isotypic gereğince
$$ R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R) \cong M_{n_1}(E_1) \times \dots \times M_{n_r}(E_r) . $$
Karşıt halkaları alın ve @thm:artw-wedderburn ispatındaki gibi her çarpanda devrik alın. Bu, $D_i = E_i^{\mathrm{op}}$ ile @eq:artw-product eşitliğini verir. Karşıtı @prop:ssm-matrix-ring ile gelir.

Teklik. $R = R_1 \times \dots \times R_s$ ve $R_j = M_{m_j}(D'_j)$ olsun, $e_j$ de $R_j$'nin birimi olsun. $e_j$'ler, $e_1 + \dots + e_s = 1$ olan merkezî idempotentlerdir. $S$ basit bir $R$-modülü olsun. O zaman $S = e_1 S \oplus \dots \oplus e_s S$ ve $e_j$ merkezî olduğundan her $e_j S$ bir alt modüldür. Dolayısıyla $e_j S$'lerden tek biri sıfırdan farklıdır ve $R$, $S$ üzerinde $R_j$ aracılığıyla etki eder. @thm:artw-matrix-simple gereğince $S \cong D_j'^{m_j}$ olur ve $R_j$ sütunlara etki eder. Farklı $j$'lere ait modüller izomorf değildir, çünkü $e_j$ bunlara biri üzerinde $1$, öbürü üzerinde $0$ olarak etki eder. Yani $s = r$ olur ve sıra değiştirildikten sonra $S_j \cong D_j'^{m_j}$ olur. O zaman $\operatorname{End}_R(S_j) \cong D_j'^{\mathrm{op}}$ olduğundan $D'_j \cong D_j$ bulunur. $R_j$ çarpanı, her biri $S_j$'ye izomorf olan $m_j$ sütunun toplamıdır ve öbür çarpanlar $S_j$'nin hiçbir kopyasını içermez. Dolayısıyla $m_j$, $S_j$'nin ${}_R R$ içindeki $n_j$ katlılığıdır ve bu sayı @prop:ssm-multiplicity gereğince tek türlü belirlidir.
:::

İspat, çarpımın nasıl okunacağını gösterir. Çarpan sayısı $r$, basit modüllerin sayısıdır. $n_i$ boyutu, $S_i$'nin ${}_R R$ içindeki kopya sayısıdır ve $D_i$, $\operatorname{End}_R(S_i)$'nin karşıt halkasıdır. Karşıt yönde, $M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r)$ halkasının basit modülleri $D_i^{n_i}$ sütun uzaylarıdır. Bunlarda $i$ çarpanı etki eder, öbür çarpanlar $0$ olarak etki eder.

Örneğin $\mathbb{Q} \times M_2(\mathbb{Q})$ halkasının iki basit modülü vardır: $\mathbb{Q}$ ve $\mathbb{Q}^2$. $\mathbb{Q}(i) \times \mathbb{Q}(i)$ halkasının da iki basit modülü vardır. İkisi de değişmeli grup olarak $\mathbb{Q}(i)$'dir ve modül olarak izomorf değildir, çünkü $(1, 0)$ birinde $1$, ötekinde $0$ olarak etki eder.

Sonlu halkalar, teoremin neyi ne kadar belirlediğini gösterir. $R$ sonlu bir yarı basit halka olsun. Her $D_i$ sonlu bir bölme halkasıdır, dolayısıyla 1905 tarihli Wedderburn teoremi gereğince bir $\mathbb{F}_{q_i}$ cismidir (@exr:rng-wedderburn). O zaman $R \cong \prod M_{n_i}(\mathbb{F}_{q_i})$ ve $|R| = \prod q_i^{n_i^2}$ olur. $|R| = 16$ için $q_i = 2^{f_i}$ yazın, böylece $\sum f_i n_i^2 = 4$ olur. $n_i = 2$ olan bir çarpan $f_i = 1$ ister ve toplamı tüketir. Dolayısıyla $16$ elemanlı yarı basit halkalar tam olarak altı tanedir:
$$ M_2(\mathbb{F}_2) , \quad \mathbb{F}_{16} , \quad \mathbb{F}_8 \times \mathbb{F}_2 , \quad \mathbb{F}_4 \times \mathbb{F}_4 , \quad \mathbb{F}_4 \times \mathbb{F}_2^2 , \quad \mathbb{F}_2^4 . $$
Yalnızca birincisi değişmeli değildir. $\mathbb{Z}/16$ ya da $\mathbb{F}_2[C_4]$ gibi halkaların da $16$ elemanı vardır ama listede değildirler. Bunlar değişmelidir ve sıfırdan farklı nilpotent elemanları vardır ($4$ ve $1 + x$). Listedeki her değişmeli halka ise cisimlerin çarpımıdır.

Bir yarı basit halka hem sol Artin hem sağ Artin halkasıdır, çünkü her $M_{n_i}(D_i)$ çarpanı öyledir. Bir basit halka ancak ve ancak sol Artin ise yarı basittir: bir yön @lem:artw-minimal-semisimple ile, öbür yön bu paragrafın ilk cümlesiyle gelir. O zaman $r = 1$ olur ve @thm:artw-artin-wedderburn, @thm:artw-wedderburn teoremine dönüşür.

## Yarı basit cebirler

$k$ bir cisim olsun. $k$ üzerinde sonlu boyutlu olan ve yarı basit halka olan bir $k$-cebiri $R$'ye **yarı basit cebir** (semisimple algebra) denir. @thm:artw-artin-wedderburn içinde $E_i = \operatorname{End}_R(S_i)$ halkası, $k \subseteq R$'nin etkisi aracılığıyla $k$'yi içerir. Ayrıca $E_i \subseteq \operatorname{End}_k(S_i)$ ve $S_i$, $k$ üzerinde sonlu boyutludur, dolayısıyla her $D_i$, $k$ üzerinde sonlu boyutlu bir bölme cebiridir. @eq:artw-product izomorfizması $k$-doğrusaldır ve boyutları saymak şunu verir:
$$ \dim_k R = \sum_{i=1}^{r} n_i^2 \dim_k D_i . $$ {#eq:artw-dimension}

::: corollary cor:artw-closed (Cebirsel kapalı bir cisim üzerinde yarı basit cebirler)
$k$ cebirsel kapalı bir cisim ve $R$ bir yarı basit $k$-cebiri olsun. O zaman $R \cong M_{n_1}(k) \times \dots \times M_{n_r}(k)$ ve $\dim_k R = n_1^2 + \dots + n_r^2$ olur.
:::

::: proof
$D$, $k$ üzerinde sonlu boyutlu bir bölme cebiri olsun ve $k$, $D$'nin merkezinde olsun. $d \in D$ için $k[d]$ halkası değişmelidir, sıfır böleni yoktur ve $k$ üzerinde sonlu boyutludur. Dolayısıyla $k$ üzerinde sonlu dereceli bir cisimdir ve $k$'ye eşittir. Böylece $d \in k$ ve $D = k$ olur. Bunu her $D_i$'ye uygulayın ve @eq:artw-dimension eşitliğini kullanın.
:::

::: lean cor:artw-closed
:::

$\mathbb{R}$ üzerinde daha çok olanak vardır. Frobenius'un bir teoremine göre [@frobenius1878], $\mathbb{R}$ üzerinde sonlu boyutlu bölme cebirleri $\mathbb{R}$, $\mathbb{C}$ ve $\mathbb{H}$'dir. Dolayısıyla yarı basit bir $\mathbb{R}$-cebiri, $M_n(\mathbb{R})$, $M_n(\mathbb{C})$ ve $M_n(\mathbb{H})$ halkalarının çarpımıdır. @sec:artw-group-algebras kısmında üç türün de grup cebirlerinde ortaya çıktığı gösterilir.

::: check chk:artw-artin-wedderburn
1. $\mathbb{C} \times M_3(\mathbb{C}) \times M_3(\mathbb{C})$ halkasının basit modüllerini, $\mathbb{C}$ üzerindeki boyutlarıyla birlikte listeleyin.
2. Yarı basit bir $\mathbb{C}$-cebirinin boyutu $5$'tir. Bu cebir ne olabilir?
3. İzomorfizma farkıyla tek bir basit modülü olan yarı basit halkalar hangileridir?
:::
