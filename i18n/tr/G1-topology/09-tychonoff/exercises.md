---
title: Alıştırmalar
source: content/G1-topology/09-tychonoff/exercises.md
source_hash: "b692b7ff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tych-basic-open {level=1}
Çarpım topolojisiyle donatılmış $[0, 1]^{\mathbb{N}}$ içinde bu kümelerden hangileri açıktır?

1. $\{ x : x_0 < \tfrac12 \text{ ve } x_3 > \tfrac13 \}$.
2. $\{ x : x_n < \tfrac12 \text{ şu değerlerin her biri için: } n \}$.
3. $\{ x : x_n > 0 \text{ şu değerlerden biri için: } n \}$.
:::

::: exercise exr:tych-no-subcover {level=1}
$\mathbb{R}^{\mathbb{N}}$ için sonlu alt örtüsü olmayan bir açık örtü verin. Kompaktlığın bozulmasına hangi çarpan yol açar?
:::

::: exercise exr:tych-cantor-words {level=1}
$\{ 0, 1 \}^{\mathbb{N}}$ içinde $a_0, a_1, a_2, a_3$ koordinatlarını sabitleyen ve başka koordinat sabitlemeyen kaç tane temel açık küme vardır? Bunların her birinin aynı zamanda kapalı olduğunu gösterin. $a_0 = 0$, $a_1 = 1$, $a_2 = 1$ ve $a_3 = 0$ olan kümenin, @thm:tych-cantor-cube içindeki $h$ dönüşümü altındaki görüntüsünü bulun.
:::

::: exercise exr:tych-factors-compact {level=2}
$\prod_i X_i$, boş olmayan uzayların kompakt bir çarpımı olsun. Her $X_i$ uzayının kompakt olduğunu gösterin. İspatınız çarpımın boş olmadığını nerede kullanıyor?
:::

::: exercise exr:tych-cantor-set {level=2}
@thm:tych-cantor-cube teoreminin ispatını tamamlayın. $h$ dönüşümünün sürekli olduğunu ve Cantor kümesi $C$ üzerine birebir örten olduğunu gösterin.
:::

::: exercise exr:tych-decreasing {level=2}
Azalan dizilerin kümesinin, yani $\{ x \in [0, 1]^{\mathbb{N}} : x_n \ge x_{n + 1} \text{ şu değerlerin her biri için: } n \}$ kümesinin kompakt olduğunu gösterin.
:::

::: exercise exr:tych-pointwise {level=2}
Bir çarpımdaki bir ağ, ancak ve ancak her koordinat ağı yakınsıyorsa yakınsar. Bu, @thm:fil-nets-filters teoreminin 1. maddesinden ve @lem:tych-projection lemmasından çıkar. Yani $[0, 1]^{[0, 1]}$ içindeki yakınsama, fonksiyonların noktasal yakınsamasıdır. $f_n(x) = x^n$ olsun. $(f_n)$ dizisinin $[0, 1]^{[0, 1]}$ içindeki limitini bulun ve sürekli fonksiyonlar kümesinin orada kapalı olmadığını gösterin.
:::

::: exercise exr:tych-hausdorff-needed {level=2}
$[0, 1]$ aralığından, açık kümeleri $\varnothing$, $\{ 1 \}$ ve $\{ 0, 1 \}$ olan $\{ 0, 1 \}$ Sierpiński uzayına, yoğun bir kümede aynı değerleri alan ama birbirine eşit olmayan iki sürekli dönüşüm verin. @thm:tych-stone-cech ispatının hangi adımı Hausdorff özelliğine ihtiyaç duyar?
:::

::: exercise exr:tych-lean {level=2 lean=true}
Mathlib ile Lean'de, kompakt alt kümelerin çarpımı için Tychonoff teoremini ifade edin ve ispatlayın: her $i$ için $s_i \subseteq X_i$ kompaktsa $\prod_i s_i$ kümesi kompakttır. Sonra kompakt uzayların çarpımının kompakt bir uzay olduğunu gösterin ve ispatın kullandığı aksiyomları yazdırın.
:::

::: lean exr:tych-lean
:::

::: exercise exr:tych-alexander-proof {level=3}
@thm:tych-alexander teoremini ispatlayın. $X$ uzayının kompakt olmadığını varsayın.

1. Zorn lemması ile sonlu alt örtüsü olmayan bir maksimal açık örtü $\mathcal{C}$ bulun.
2. $\mathcal{C} \cap \mathcal{S}$ ailesinin $X$ uzayını örtmediğini gösterin. Örtseydi sonlu bir alt örtüsü olurdu.
3. $\mathcal{C} \cap \mathcal{S}$ ailesinin hiçbir üyesinde olmayan bir $x$ noktası ve $x \in U$ olan bir $U \in \mathcal{C}$ alın. $x \in S_1 \cap \dots \cap S_n \subseteq U$ olacak şekilde $S_1, \dots, S_n \in \mathcal{S}$ seçin. Maksimallikten yararlanarak bir çelişki bulun.
:::

::: exercise exr:tych-beta-n-extension {level=3}
@thm:tych-beta-n teoreminin 3. maddesindeki $\bar{f}$ dönüşümünün sürekli olduğunu ispatlayın. Verilen bir açık küme içinde, $\bar{f}(\mathcal{U})$ noktasının kapalı bir $W$ komşuluğunu (@prop:sax-regular-nbhd) ve $A = f^{-1}(W)$ olan $\hat{A}$ temel açık kümesini kullanın.
:::

::: exercise exr:tych-linear-extension {level=3}
@thm:cho-szpilrajn teoremini kompaktlıkla yeniden ispatlayın: bir $P$ kümesi üzerindeki her kısmi sıralama $\le$, bir tam sıralamaya genişletilebilir. $\{ 0, 1 \}^{P \times P}$ içinde çalışın ve sonlu bir küme üzerindeki her kısmi sıralamanın bir tam sıralamaya genişletilebildiğini kullanın.
:::

::: exercise exr:tych-not-sequential {level=3}
$X = \{ 0, 1 \}^{\mathcal{P}(\mathbb{N})}$ olsun ve $f_n \in X$, $n \in A$ olduğunda $f_n(A) = 1$, aksi hâlde $f_n(A) = 0$ olan fonksiyon olsun. $(f_n)$ dizisinin hiçbir alt dizisinin yakınsamadığını gösterin. Yani $X$ kompakttır ama dizisel kompakt değildir.
:::

::: exercise exr:tych-bounded-sequences {level=3}
$\beta \mathbb{N} \to \mathbb{R}$ biçimindeki her sürekli fonksiyonun sınırlı olduğunu ve $\mathbb{N}$ üzerindeki kısıtlamasının sınırlı bir dizi olduğunu gösterin. Bunun, $\beta \mathbb{N} \to \mathbb{R}$ sürekli fonksiyonları ile gerçek sayıların sınırlı dizileri arasında birebir örten bir dönüşüm verdiğini gösterin.
:::

::: exercise exr:tych-tychonoff-papers {level=4 source=tychonoff1935}
Tychonoff'un 1935 tarihli makalesini okuyun. Teoremi keyfî kompakt uzayların çarpımları için ifade ettiği yeri bulun ve teoremi bu bölümün sözcükleriyle ifade edin. Sonra makalenin hangi fonksiyon uzayını incelediğini ve bu uzayın neden kompakt olduğunu söyleyin.
:::

::: exercise exr:tych-kelley-note {level=4 source=kelley1950}
Kelley'nin notunu okuyun. $X_i \cup \{ \infty \}$ kümeleri üzerindeki topolojisini @thm:tych-kelley ispatındaki topolojiyle karşılaştırın ve ispatının bunların her biriyle işlediğini kontrol edin.
:::

::: exercise exr:tych-cech {level=4 source=cech1937}
Čech, @thm:tych-stone-cech ispatındaki gibi $\beta X$ uzayını bir küp içinde bir kapanış olarak kurar. Makalesinin ilk kısmını okuyun. Sonra $X$ yerel kompakt ve bir Hausdorff uzayı olduğunda, $X$ uzayının $\beta X$ içindeki görüntüsünün açık olduğunu ispatlayın.
:::
