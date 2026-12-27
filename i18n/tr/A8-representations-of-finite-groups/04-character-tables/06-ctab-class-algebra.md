---
title: "Sınıf cebiri"
source: content/A8-representations-of-finite-groups/04-character-tables/06-ctab-class-algebra.md
source_hash: "9e5a87ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sınıf sabitleri

Bir $C$ sınıfı için $z_C = \sum_{x \in C} x$, onun $\mathbb{C}[G]$'deki sınıf toplamı olsun. @prop:chor-class-sums gereğince sınıf toplamları $\mathbb{C}[G]$'nin merkezinin bir tabanıdır ve çarpımları, sınıf toplamlarının tam sayı katsayılı bileşimleridir. Sınıfları, $g_k \in C_k$ olmak üzere $C_1, \dots, C_r$ diye numaralıyoruz ve $z_{C_i}$ yerine $z_i$ yazıyoruz.

::: definition def:ctab-class-constants (Sınıf cebiri sabitleri)
$xy = g_k$ olan $(x, y) \in C_i \times C_j$ ikililerinin $a_{ijk}$ sayısına **sınıf cebiri sabiti** (class algebra constant) denir.
:::

::: lean def:ctab-class-constants
:::

Bu sayı, $C_k$'de $g_k$'nin seçimine bağlı değildir. $g_k' = hg_kh^{-1}$ ise $(x, y) \mapsto (hxh^{-1}, hyh^{-1})$, iki ikili kümesi arasında birebir örten bir dönüşümdür. $z_iz_j$'de $g_k$'nin katsayısı $a_{ijk}$'dir, dolayısıyla
$$ z_iz_j = \sum_{k=1}^{r} a_{ijk}z_k . $$
Bunlar @prop:chor-class-sums önermesindeki $a_{CDE}$ sabitleridir. Frobenius 1896'da teorisine bunlardan başladı. Tablo bunları verir.

::: theorem thm:ctab-class-constants (Tablodan sınıf sabitleri) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
Bütün $C_i, C_j, C_k$ sınıfları için
$$ a_{ijk} = \frac{|C_i|\,|C_j|}{|G|}\sum_{\chi \in \operatorname{Irr}(G)}\frac{\chi(g_i)\chi(g_j)\overline{\chi(g_k)}}{\chi(1)} . $$
:::

::: proof
$\omega_\chi$, $\chi$'nin merkezî karakteri olsun (@def:chor-central-character). Bu, $\omega_\chi(z_i) = |C_i|\chi(g_i)/\chi(1)$ olan bir cebir homomorfizmasıdır. Onu $z_iz_j = \sum_l a_{ijl}z_l$ eşitliğine uygulayalım:
$$ \frac{|C_i||C_j|\chi(g_i)\chi(g_j)}{\chi(1)^2} = \sum_{l} a_{ijl}\frac{|C_l|\chi(g_l)}{\chi(1)} . $$
$\chi(1)\overline{\chi(g_k)}$ ile çarpalım ve $\chi \in \operatorname{Irr}(G)$ üzerinden toplayalım. Sağda @thm:ctab-column-orthogonality, $\sum_\chi \chi(g_l)\overline{\chi(g_k)} = \delta_{lk}|G|/|C_k|$ verir. Demek ki sağ taraf $a_{ijk}|G|$ olur ve $|G|$'ye bölmek formülü verir.
:::

@fig:ctab-class-algebra, $S_3$ için sınıf toplamlarının çarpımlarını gösterir; sınıflar $1$, üç transpozisyonun $t$ sınıfı ve iki $3$-devrin $c$ sınıfıdır.

::: figure fig:ctab-class-algebra {fig=a8-ctab-class-algebra width=0.95}
Solda: $S_3$'ün sınıf toplamlarının çarpımları. $z_tz_t = 3z_1 + 3z_c$ çarpımı işaretlidir. Sağda: iki transpozisyonun dokuz $xy$ çarpımı. Köşegendeki üç çarpım $1$'dir ve her $3$-devir üç kez görülür.
:::

Formül bunu kontrol eder. $S_3$'ün tablosunun satırları sırasıyla $1, 1, 1$; $1, -1, 1$ ve $2, 0, -1$'dir. $a_{ttc}$ için toplam $1 + 1 + 0 = 2$'dir ve $\frac{3 \cdot 3}{6} \cdot 2 = 3$ olur. $a_{ccc}$ için toplam $1 + 1 + \frac{(-1)^3}{2} = \frac{3}{2}$'dir ve $\frac{2 \cdot 2}{6} \cdot \frac{3}{2} = 1$ olur. Demek ki $z_cz_c = 2z_1 + z_c$'dir; gerçekten $(1\ 2\ 3)^2 = (1\ 3\ 2)$ ve $(1\ 2\ 3)(1\ 3\ 2) = 1$'dir.

$A_5$'te $C_i = C_j$, $15$ involüsyonun sınıfı, $C_k$ ise $(1\ 2\ 3\ 4\ 5)$'in $K$ sınıfı olsun. Beş satır üzerinden toplam $1 + \frac{\varphi}{3} + \frac{1 - \varphi}{3} + 0 + 0 = \frac{4}{3}$'tür, dolayısıyla
$$ a_{ijk} = \frac{15 \cdot 15}{60} \cdot \frac{4}{3} = 5 . $$
Demek ki bir $5$-devir, $A_5$'in iki involüsyonunun çarpımı olarak tam olarak beş yolla yazılır. Beş ikiliyi görebiliriz. $s$, $sgs^{-1} = g^{-1}$ olan bir involüsyon ise $(sg)^2 = 1$ ve $g = s \cdot (sg)$ olur. $g = (1\ 2\ 3\ 4\ 5)$ için, köşeleri sırayla $1, \dots, 5$ olan bir beşgenin beş yansıması böyle $s$'lerdir ve bunlar çift permütasyonlardır.

## Birbiriyle değişmeli ikililer

Sabitler, $G$'deki denklemlerin çözümlerini sayar. En basit sayım, birbiriyle değişmeli ikililerin sayımıdır.

::: proposition prop:ctab-commuting-pairs (Birbiriyle değişmeli ikililer)
$G$'nin $k$ sınıfı olsun. $xy = yx$ olan $(x, y) \in G \times G$ ikililerinin sayısı $k|G|$'dir.
:::

::: proof
Sabit bir $x$ için $y$'lerin sayısı $|C_G(x)|$'tir. @prop:act-class-size gereğince $x$'in $C$ sınıfının $|G|/|C_G(x)|$ elemanı vardır, dolayısıyla her sınıf $|C| \cdot |G|/|C| = |G|$ katkı yapar. $k$ sınıf vardır.
:::

::: lean prop:ctab-commuting-pairs
:::

Tablo ikinci bir ispat verir. @thm:ctab-column-orthogonality gereğince $|C_G(x)| = \sum_\chi |\chi(x)|^2$'dir. $x$ üzerinden toplamak $\sum_\chi |G|\langle \chi, \chi \rangle = k|G|$ verir. @exr:ctab-commuting-proof, Burnside lemması yoluyla üçüncü bir ispat verir. Demek ki birbiriyle değişmeli ikililerin sayısı $S_3$'te $18$, $D_4$ ve $Q_8$'in her birinde $40$, $S_4$'te $120$ ve $A_5$'te $300$'dür.

$k/|G|$ oranı, rastgele seçilen iki elemanın birbiriyle değişmeli olma olasılığıdır. $A_5$ için bu $5/60 = 1/12$'dir. Değişmeli olmayan bir grup için en çok $5/8$'dir ve $D_4$ bu sınıra ulaşır.

::: check chk:ctab-class-algebra
1. Formülü kullanarak $S_3$'te $a_{tt1}$'i hesaplayın ve sayarak kontrol edin.
2. $S_4$'te $(1\ 2\ 3\ 4)$ neden iki transpozisyonun çarpımı değildir?
3. $A_4$'ün birbiriyle değişmeli kaç ikilisi vardır?
:::
