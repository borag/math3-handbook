---
title: Alıştırmalar
source: content/G1-topology/08-filters-nets/exercises.md
source_hash: "ed75f6e7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fil-directed-which {level=1}
Bunlardan hangileri yönlendirilmiş kümedir?

1. Sıralamasıyla birlikte $\mathbb{Z}$.
2. $\{ 1, 2, 3 \}$ kümesinin en çok iki elemanlı alt kümeleri, içermeye göre sıralanmış.
3. $\mathbb{R}$'nin boş olmayan açık kümeleri; $V \subseteq U$ olduğunda $U \le V$ ile.
4. $\mathbb{R} \setminus \{ 0 \}$; $|x| \le |y|$ olduğunda $x \le y$ ile.
:::

::: exercise exr:fil-tails {level=1}
$\mathbb{R}$ içindeki her dizinin kuyruk filtresini betimleyin ve yakınsayıp yakınsamadığını söyleyin.

1. $x_n = 1/n$.
2. Her $n$ için $x_n = 5$.
3. $0, 1, 0, 1, \dots$
:::

::: exercise exr:fil-finite-nbhd {level=1}
$X = \{ a, b, c \}$ kümesi $\{ \emptyset, \{ a \}, \{ a, b \}, X \}$ topolojisiyle verilsin. $\mathcal{N}(a)$, $\mathcal{N}(b)$ ve $\mathcal{N}(c)$ komşuluk filtrelerini esas filtreler olarak yazın (@def:club-principal). $a$ noktasındaki esas ultrafiltre hangi noktalara yakınsar?
:::

::: exercise exr:fil-open-nets {level=2}
Bir $X$ uzayının bir $U$ kümesinin ancak ve ancak $U$'nun bir noktasına yakınsayan her ağ sonunda $U$ içinde bulunuyorsa açık olduğunu gösterin. Bunu, bütün ağların limitlerini koruyan bir dönüşümün sürekli olduğunu yeniden ispatlamak için kullanın.
:::

::: exercise exr:fil-unique-limit {level=2}
Bir Hausdorff uzayında bir ağın en çok bir limiti olduğunu ispatlayın. Sonra $\mathbb{R}_c$ sayılabilir tümleyenler doğrusu olsun ve @thm:fil-hausdorff-nets teoreminin ispatındaki gibi $0$'a ve $1$'e yakınsayan bir ağ kurun.
:::

::: exercise exr:fil-image-ultra {level=2}
@prop:fil-image-ultrafilter önermesini ispatlayın. $a$ noktasındaki esas ultrafiltrenin görüntüsünün, $f(a)$ noktasındaki esas ultrafiltre olduğunu gösterin.
:::

::: exercise exr:fil-riemann {level=2}
$[0, 1]$ üzerinde $f(x) = x$ olsun ve $S(P) = \sum_i s_i (t_i - t_{i-1})$, etiketli bir $P$ bölüntüsünün Riemann toplamı olsun (@sec:fil-nets).

1. $|S(P) - \tfrac12| \le \tfrac12 \max_i (t_i - t_{i-1})$ olduğunu gösterin. (Her etiketi, kendi aralığının orta noktasıyla karşılaştırın.)
2. İncelmeye göre sıralanmış etiketli bölüntülerle indislenen $(S(P))$ ağının $\tfrac12$'ye yakınsadığını gösterin.
3. $g$, rasyonel sayılarda $1$, diğerlerinde $0$ olsun. $g$'nin Riemann toplamlarından oluşan ağın limiti olmadığını gösterin.
:::

::: exercise exr:fil-cocountable-net {level=2}
$D$, $\mathbb{R}$'nin sayılabilir alt kümelerinin ailesi olsun ve içermeye göre sıralansın. Her $C \in D$ için bir $x_C \in [0, 1] \setminus C$ noktası seçin. $D$'nin yönlendirilmiş bir küme olduğunu ve $(x_C)_{C \in D}$ ağının, sayılabilir tümleyenler doğrusu $\mathbb{R}_c$ içinde $\mathbb{R}$'nin her noktasına yakınsadığını gösterin.
:::

::: exercise exr:fil-universal-sequence {level=2}
Evrensel bir dizinin bir indisten itibaren sabit olduğunu ispatlayın. (Dizi hiçbir değeri sonsuz kez almıyorsa, değerleri farklı olan $n_1 < n_2 < \dots$ indislerini seçin ve $x_{n_1}, x_{n_3}, x_{n_5}, \dots$ değerlerinin kümesine bakın.)
:::

::: exercise exr:fil-lean {level=2 lean=true}
Bir Hausdorff uzayındaki bir dizinin en çok bir limiti olduğunu Lean'de `tendsto_nhds_unique` ile ispatlayın. Sonra, $s \in \mathcal{U}$ olan her $\mathcal{U}$ ultrafiltresi $s$'nin bir noktasına yakınsıyorsa $s$ kümesinin kompakt olduğunu `isCompact_iff_ultrafilter_le_nhds` ile ispatlayın.
:::

::: lean exr:fil-lean
:::

::: exercise exr:fil-nets-filters-proof {level=3}
1. @thm:fil-nets-filters teoreminin 4. maddesini ispatlayın.
2. $(x_d)_{d \in D}$ bir ağ olsun ve $\mathcal{G}$, bu ağın kuyruk filtresini içeren bir filtre olsun. $E$, $A \in \mathcal{G}$ ve $x_d \in A$ olan $(d, A)$ ikililerinin kümesi olsun; $d \le d'$ ve $A' \subseteq A$ olduğunda $(d, A) \le (d', A')$ olsun. $E$'nin yönlendirilmiş olduğunu ve $y_{(d, A)} = x_d$ ile verilen alt ağın kuyruk filtresinin $\mathcal{G}$ olduğunu gösterin.
:::

::: exercise exr:fil-compact-proof {level=3}
@thm:fil-compact-ultrafilters teoremindeki 3. önermenin 1. önermeyi gerektirdiğini ispatlayın. ($\mathcal{C}$, sonlu kesişim özelliğine sahip kapalı kümelerin bir ailesi olsun. Onun ürettiği filtreyi bir ultrafiltreye genişletin ve @thm:tcpt-fip teoremini kullanın.)
:::

::: exercise exr:fil-universal-subnet {level=3}
@exr:fil-nets-filters-proof alıştırmasını ve @thm:club-ultrafilter-exists teoremini kullanarak her ağın evrensel bir alt ağı olduğunu gösterin. Sonra bir uzayın ancak ve ancak içindeki her evrensel ağ yakınsıyorsa kompakt olduğunu ispatlayın.
:::

::: exercise exr:fil-arens {level=3 source=arens1950}
Arens uzayı $X$'in noktaları $\infty$ ve $n, m \ge 1$ için $a_n$ ve $a_{n, m}$ noktalarıdır. Bir $U \subseteq X$ kümesi şu iki koşul sağlandığında açıktır: $a_n \in U$ ise yeterince büyük her $m$ için $a_{n, m} \in U$; $\infty \in U$ ise yeterince büyük her $n$ için $a_n \in U$.

1. Bu kümelerin bir topoloji oluşturduğunu kontrol edin.
2. $A$, $a_{n, m}$ noktalarının kümesi olsun. $\infty \in \overline{A}$ olduğunu ve $A$'nın noktalarından oluşan hiçbir dizinin $\infty$'a yakınsamadığını gösterin.
3. $X$'in bir dizisel uzay olduğunu gösterin.
4. $X$'in birinci sayılabilir olmadığı sonucunu çıkarın.
:::

::: exercise exr:fil-product-convergence {level=3}
$X = \prod_i X_i$ olsun ve izdüşümler $p_i$ ile gösterilsin.

1. $X$ içindeki bir $(x_d)$ ağının ancak ve ancak her $i$ için $p_i(x_d) \to p_i(x)$ ise $x$'e yakınsadığını gösterin.
2. $X$ üzerindeki bir $\mathcal{F}$ filtresinin ancak ve ancak her $i$ için $p_i(\mathcal{F}) \to p_i(x)$ ise $x$'e yakınsadığını gösterin.
:::

::: exercise exr:fil-moore-smith {level=4 source=moore1922}
Moore ve Smith'in makalesinin [@moore1922] ilk kısımlarını okuyun. Onların yönlendirilmiş sistem tanımını yazın ve @def:fil-directed-set tanımıyla karşılaştırın. Sonra gerçek sayı ağları için Cauchy testini ispatlayın: $\mathbb{R}$ içindeki bir $(x_d)$ ağı ancak ve ancak her $\varepsilon > 0$ için, her $d, e \ge d_0$ olduğunda $|x_d - x_e| < \varepsilon$ olacak şekilde bir $d_0$ varsa yakınsar.
:::

::: exercise exr:fil-cartan {level=4 source=cartan1937}
Cartan'ın 1937 tarihli iki notunu [@cartan1937] okuyun. Onun filtre tanımını @def:club-filter tanımıyla, bir filtrenin yakınsamasını da @def:fil-filter-limit tanımıyla karşılaştırın. Sonra kompakt bir uzayın sürekli görüntüsünün kompakt olduğunu yalnızca ultrafiltrelerle ispatlayın.
:::
