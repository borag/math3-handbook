---
title: "Direkt ve ters görüntüler"
source: content/F6-category-theory/12-sheaves/07-shv-images.md
source_hash: "8b7758ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım demetleri sürekli bir $f \colon X \to Y$ dönüşümü boyunca taşır. $X$ üzerindeki demetler açık kümelerin ters görüntüleriyle ileri itilir, $Y$ üzerindeki demetler filizlerle geri çekilir ve bu iki funktör eşleniktir.

## İki funktör

::: definition def:shv-images (Direkt ve ters görüntü)
$f \colon X \to Y$ sürekli olsun. $X$ üzerindeki bir $F$ demeti için, $Y$ üzerindeki, $f_\ast F(V) = F(f^{-1}(V))$ olan ve kısıtlama dönüşümleri $F$'ninkiler olan $f_\ast F$ demetine **demetin direkt görüntüsü** (direct image of a sheaf) denir. $Y$ üzerindeki bir $G$ demeti için, şu ön demetin demetleştirmesi olan $f^{-1} G$'ye **demetin ters görüntüsü** (inverse image of a sheaf) denir:
$$ P(U) = \operatorname{colim}_{V \supseteq f(U)} G(V) , $$ {#eq:shv-inverse-image}
burada kolimit, $Y$'nin $f(U)$'yu içeren ve ters kapsamayla sıralanan $V$ açık kümeleri üzerinden alınır.
:::

::: lean def:shv-images
:::

$f$ sürekli olduğundan $f^{-1}(V)$ kümeleri açıktır (@def:tmap-continuous) ve $V$'nin bir örtüsünün ters görüntüleri $f^{-1}(V)$'yi örter, bu yüzden $f_\ast F$ bir demettir. @eq:shv-inverse-image içindeki kolimit, bir sapta olduğu gibi filtrelidir. Her $V \ni f(x)$ açık kümesi için $f^{-1}(V)$ açık kümesi $x$'i içerir ve $f(f^{-1}(V)) \subseteq V$ olur. Bu yüzden $P$'nin $x$'teki sapı için çift kolimit, $V \ni f(x)$ kümeleri üzerinden kolimittir. $P$'nin sapları ve @thm:shv-sheafification gereğince $f^{-1} G$'nin sapları şudur:
$$ (f^{-1} G)_x \cong G_{f(x)} . $$ {#eq:shv-inverse-stalk}
Étalé uzayları diliyle $f^{-1} G$, $\{ (x, g) : g \in G_{f(x)} \} \subseteq X \times \operatorname{Et}(G)$ kümesinden $X$'e giden dönüşümün sürekli kesitlerinin demetidir.

::: theorem thm:shv-image-adjunction (Ters görüntü direkt görüntünün sol eşleniğidir)
Sürekli bir $f \colon X \to Y$ dönüşümü için $f^{-1} \colon \mathsf{Sh}(Y) \to \mathsf{Sh}(X)$ ters görüntüsü, $f_\ast \colon \mathsf{Sh}(X) \to \mathsf{Sh}(Y)$ direkt görüntüsünün sol eşleniğidir (@def:adj-adjunction).
:::

::: proof
$G$, $Y$ üzerinde bir demet, $F$ de $X$ üzerinde bir demet olsun. @def:shv-sheafification gereğince $f^{-1} G \to F$ morfizmaları, ön demetlerin $P \to F$ morfizmalarıyla eşlenir. Kolimitin evrensel özelliği gereğince böyle bir morfizma, $f(U) \subseteq V$ için, $U$ ve $V$'deki kısıtlamalarla uyumlu bir $\alpha_{U, V} \colon G(V) \to F(U)$ fonksiyon ailesidir. Bir $G \to f_\ast F$ morfizması ise $V$'de doğal olan bir $\beta_V \colon G(V) \to F(f^{-1}(V))$ fonksiyon ailesidir. Şimdi $f(U) \subseteq V$, ancak ve ancak $U \subseteq f^{-1}(V)$ ise sağlanır. Bu yüzden $\beta$, $\alpha_{U, V}(t) = \beta_V(t)|_U$ ailesini, $\alpha$ ise $\beta_V = \alpha_{f^{-1}(V), V}$ ailesini verir. İki karşılık getirme birbirinin tersidir ve $F$ ile $G$'de doğaldır.
:::

::: lean thm:shv-image-adjunction
:::

@fig:shv-images içindeki resim iki funktörü çizer ve eşlenikliği küçük bir durumda kontrol eder.

::: figure fig:shv-images {fig=f6-shv-images width=0.95}
Sürekli bir dönüşüm boyunca direkt ve ters görüntü. Solda: sürekli bir $f \colon X \to Y$ dönüşümü, $f^{-1} \dashv f_\ast$ olmak üzere $f_\ast \colon \mathsf{Sh}(X) \to \mathsf{Sh}(Y)$ direkt görüntüsünü ve $f^{-1} \colon \mathsf{Sh}(Y) \to \mathsf{Sh}(X)$ ters görüntüsünü verir. Sağda: $\{p, q\}$ ayrık uzayından bir noktaya giden $f$ dönüşümü için $\{p, q\}$ üzerindeki bir $F$ demeti bir küme çiftidir ve $f_\ast F = F(p) \times F(q)$ olur. $|A| = 2$, $|F(p)| = 2$ ve $|F(q)| = 3$ için program $2^2 \cdot 3^2 = 36$ tane $f^{-1} A \to F$ morfizması ve $6^2 = 36$ tane $A \to f_\ast F$ fonksiyonu sayar ve eşlenikliğin birebir örten fonksiyonunun bunları eşlediğini kontrol eder.
:::

::: example ex:shv-images (Üç görüntü çifti)
1. *Bir açık alt küme.* Bir açık kümenin $j \colon U \to X$ içermesi için $j_\ast F(V) = F(V \cap U)$'dur. $W \subseteq U$ açıksa $W$, $X$'in $W$'yi içeren en küçük açık kümesidir. Bu yüzden $j^{-1} G(W) = G(W)$ olur; yani $j^{-1} G$, $G$'nin $U$'nun açık alt kümelerine kısıtlamasıdır.
2. *Bir noktaya giden bir dönüşüm.* $f \colon X \to \{\ast\}$ için $f_\ast F$, global kesitlerin $F(X)$ kümesidir. @eq:shv-inverse-image içindeki ön demet $P_A$ sabit ön demetidir, bu yüzden @prop:shv-constant gereğince $f^{-1} A = \underline{A}$ olur. Eşleniklik, @fig:shv-images içindeki gibi, bir $\underline{A} \to F$ morfizmasının bir $A \to F(X)$ fonksiyonu olduğunu söyler.
3. *Bir nokta.* $i \colon \{x\} \to X$ içermesi için $i_\ast A$, @def:shv-skyscraper tanımındaki $x_\ast A$ gökdelen demetidir ve bu, onun gösterimini açıklar. @eq:shv-inverse-stalk gereğince $i^{-1} G = G_x$ olur. Eşleniklik $\operatorname{Hom}(G_x, A) \cong \operatorname{Hom}(G, x_\ast A)$ verir.
:::

$g \colon Y \to Z$ için $(g \circ f)^{-1}(W) = f^{-1}(g^{-1}(W))$ eşitliği $(g \circ f)_\ast = g_\ast \circ f_\ast$ verir. O zaman sol eşlenikler izomorfizma farkıyla aynıdır, yani $(g \circ f)^{-1} \cong f^{-1} \circ g^{-1}$ olur, çünkü eşlenikler izomorfizma farkıyla tektir.

## Holomorf fonksiyonlar {#sec:shv-link-n5 link=N5}

Bu kısım bölümü N5'e bağlar ve kitabın geri kalanı ona dayanmaz. $\mathbb{C}$'nin açık kümeleri üzerindeki holomorf fonksiyonlar bir $\mathcal{O}$ demeti oluşturur, çünkü holomorf olmak, @prop:shv-continuous önermesindeki gibi yerel bir koşuldur. $z_0$'daki bir filiz, $z - z_0$'ın yakınsaklık yarıçapı pozitif olan bir kuvvet serisidir. Özdeşlik teoremi gereğince bağlantılı bir açık küme üzerindeki bir kesiti, tek bir noktadaki filizi belirler. Bu yüzden $\mathcal{O}$'nun étalé uzayı, $C$'ninkinden farklı olarak, Hausdorff'tur. Bir filizin yollar boyunca analitik devamı, $\operatorname{Et}(\mathcal{O})$'nun bir bağlantılı bileşenini çizer. Bir logaritmanın $1$'deki filizi için bu bileşen logaritmanın Riemann yüzeyidir; bu yüzey, @fig:shv-covering içindeki helis gibi, $\mathbb{C} \setminus \{0\}$ üzerinde bir uzaydır. @prop:shv-exponential önermesindeki karmaşık üstel fonksiyon ve dolanım sayısı N5'te geri döner.

G13 şemaları halka demetlerinden kurar, G7 ise varyeteler üzerindeki, bir demet oluşturan düzenli fonksiyonları inceler. G4, manifoldlar üzerindeki, yine bir demet oluşturan pürüzsüz fonksiyonlarla çalışır; G5 ise örtü uzaylarını ve yerel sabit demetleri inceler.

::: check chk:shv-images
1. $f \colon \{p, q\} \to \{\ast\}$ ve resimdeki $F$ demeti için $f^{-1} f_\ast F$ nedir?
2. $(0, 1)$'in $\mathbb{R}$'ye $j$ içermesi için $j_\ast \underline{\mathbb{Z}}$, $(-1, 2)$ üzerinde nedir?
3. $f$, değeri $y$ olan sabit bir dönüşüm olduğunda $f^{-1} G$'nin $x$'teki sapı nedir?
:::
