---
title: Parametre değişimi
source: content/G3-curves-and-surfaces/03-regular-surfaces/03-rsf-change-of-parameters.md
source_hash: "742e7951"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüzeyin bir noktası pek çok koordinat komşuluğunda yer alır. Yüzey üzerindeki bir fonksiyonun pürüzsüz olup olmaması, ona hangi haritayla baktığımıza bağlı olmamalıdır. Bunun için bir haritadan ötekine geçişin pürüzsüz olması gerekir. Bir haritanın tersi $\mathbf{x}^{-1}$ yalnızca $S$'nin bir parçası üzerinde tanımlıdır, bu yüzden N2'deki zincir kuralı ona doğrudan uygulanamaz. Hile, $\mathbf{x}^{-1}$'i $\mathbb{R}^3$'ün bir açık kümesi üzerinde pürüzsüz bir dönüşüme genişletmektir.

## Tersin pürüzsüz bir genişlemesi

::: lemma lem:rsf-smooth-inverse (Bir haritanın tersi genişler)
$\mathbf{x} \colon U \to S$, $S$ regüler yüzeyinin bir parametrizasyonu olsun, $\mathbf{q} \in U$ ve $\mathbf{p} = \mathbf{x}(\mathbf{q})$ olsun. O zaman $\mathbf{p} \in W$ ve $W \cap S \subseteq \mathbf{x}(U)$ olacak biçimde $\mathbb{R}^3$'ün bir $W$ açık kümesi ile, $W \cap S$ üzerinde $\mathbf{G} = \mathbf{x}^{-1}$ olacak biçimde pürüzsüz bir $\mathbf{G} \colon W \to \mathbb{R}^2$ dönüşümü vardır.
:::

::: proof
$\mathbf{n} = \mathbf{x}_u(\mathbf{q}) \times \mathbf{x}_v(\mathbf{q})$ sabit vektörü olsun ve şunu tanımlayalım:
$$ \mathbf{F}(u, v, t) = \mathbf{x}(u, v) + t\,\mathbf{n} , \qquad (u, v) \in U , \ t \in \mathbb{R} . $$
$\mathbf{F}$ dönüşümü pürüzsüzdür ve $(\mathbf{q}, 0)$ noktasında Jacobi matrisinin sütunları $\mathbf{x}_u(\mathbf{q})$, $\mathbf{x}_v(\mathbf{q})$ ve $\mathbf{n}$'dir. İlk ikisi doğrusal bağımsızdır, üçüncüsü ikisine de ortogonaldir ve $\mathbf{0}$ değildir. Bu yüzden matris tersinirdir. Ters fonksiyon teoremine göre, $\mathbf{q} \in U_1$ olan bir $U_1 \subseteq U$ açık kümesi, bir $\varepsilon > 0$ ve bir $W_1 \ni \mathbf{p}$ açık kümesi vardır öyle ki $\mathbf{F}$, $U_1 \times (-\varepsilon, \varepsilon)$ kümesini $W_1$ üzerine bir difeomorfizma olarak taşır.

Koşul 2 gereğince $\mathbf{x}(U_1)$, $S$'de açıktır. Dolayısıyla bir $W_2$ açık kümesi için $\mathbf{x}(U_1) = W_2 \cap S$ olur. $W = W_1 \cap W_2$ olsun ve $\mathbf{G}$, $W$ üzerinde $\mathbf{F}^{-1}$'in ilk iki koordinatı olsun. $\mathbf{G}$ pürüzsüzdür. $\mathbf{p}' \in W \cap S$ noktası $\mathbf{x}(U_1)$ içinde yer alır, yani $U_1$ içindeki bir $\mathbf{q}'$ için $\mathbf{p}' = \mathbf{x}(\mathbf{q}')$ olur. O zaman $(\mathbf{q}', 0)$ difeomorfizmanın tanım kümesindeyken $\mathbf{F}(\mathbf{q}', 0) = \mathbf{p}'$ olur. Bu yüzden $\mathbf{F}^{-1}(\mathbf{p}') = (\mathbf{q}', 0)$ ve $\mathbf{G}(\mathbf{p}') = \mathbf{q}' = \mathbf{x}^{-1}(\mathbf{p}')$ bulunur.
:::

İspat koşul 2'yi tek bir yerde kullandı: $S$'nin $\mathbf{p}$ yakınındaki noktalarının, $\mathbf{q}$ yakınındaki parametrelerden geldiğini bilmek için. @sec:rsf-definition kısmındaki, sekiz rakamı biçimindeki eğri üzerine kurulan silindir için bu bozulur ve lemma da geçersizdir.

## Parametre değişimi pürüzsüzdür

::: theorem thm:rsf-change-of-parameters (Parametre değişimi)
$\mathbf{x} \colon U \to S$ ve $\mathbf{y} \colon V \to S$, $S$ regüler yüzeyinin iki parametrizasyonu olsun ve $O = \mathbf{x}(U) \cap \mathbf{y}(V)$ boş olmasın. O zaman
$$ \mathbf{h} = \mathbf{x}^{-1} \circ \mathbf{y} \colon \mathbf{y}^{-1}(O) \to \mathbf{x}^{-1}(O) $$
[parametre değişimi]{.idx}, $\mathbb{R}^2$'nin açık kümeleri arasında bir [[diffeomorphism|difeomorfizma]]dır.
:::

::: proof
$O$ kümesi $S$'de açıktır, $\mathbf{y}$ ve $\mathbf{x}$ sürekli olduğundan $\mathbf{y}^{-1}(O)$ ve $\mathbf{x}^{-1}(O)$ kümeleri $\mathbb{R}^2$'de açıktır. $\mathbf{h}$ birebir örtendir ve tersi $\mathbf{y}^{-1} \circ \mathbf{x}$'tir. $\mathbf{r} \in \mathbf{y}^{-1}(O)$ ve $\mathbf{p} = \mathbf{y}(\mathbf{r})$ olsun. @lem:rsf-smooth-inverse içindeki $W$ ve $\mathbf{G}$'yi, $\mathbf{x}$ için $\mathbf{x}^{-1}(\mathbf{p})$ noktasında alalım. $\mathbf{y}$ sürekli olduğundan, $\mathbf{r}$ yakınındaki $\mathbf{r}'$ için $\mathbf{y}(\mathbf{r}') \in W$ olur ve o zaman $\mathbf{h}(\mathbf{r}') = \mathbf{G}(\mathbf{y}(\mathbf{r}'))$ bulunur. Bu, pürüzsüz dönüşümlerin bileşkesidir, dolayısıyla $\mathbf{h}$, $\mathbf{r}$ yakınında pürüzsüzdür. Aynı argüman $\mathbf{x}$ ile $\mathbf{y}$ yer değiştirilerek uygulanırsa $\mathbf{h}^{-1}$'in pürüzsüz olduğu görülür.
:::

@fig:rsf-change içindeki resim, kürenin iki haritasını ve bunların tanım kümeleri arasındaki parametre değişimini gösterir. $\mathbf{y} = \mathbf{x} \circ \mathbf{h}$ olduğundan zincir kuralı şunu verir:
$$ \mathbf{y}_{\bar u} = \frac{\partial u}{\partial \bar u}\,\mathbf{x}_u + \frac{\partial v}{\partial \bar u}\,\mathbf{x}_v , \qquad \mathbf{y}_{\bar v} = \frac{\partial u}{\partial \bar v}\,\mathbf{x}_u + \frac{\partial v}{\partial \bar v}\,\mathbf{x}_v , \qquad \mathbf{y}_{\bar u} \times \mathbf{y}_{\bar v} = \det(D\mathbf{h})\,\mathbf{x}_u \times \mathbf{x}_v , $$ {#eq:rsf-change-normal}
burada $(u, v) = \mathbf{h}(\bar u, \bar v)$'dir, tıpkı N2'deki @lem:surf-normal-reparametrization içindeki gibi.

::: figure fig:rsf-change {fig=g3-rsf-change width=1.0}
Kürenin kuzey kutbundan (sol tanım kümesi) ve güney kutbundan (sağ tanım kümesi) alınan iki stereografik harita ve aralarındaki küre. Aynı renkteki eğrilerin görüntüsü aynıdır: solda yarıçapı $\rho$ olan çember, sağda yarıçapı $1/\rho$ olan çember. Haritaların görüntülerinin ortak kısmı, iki kutbu çıkarılmış küredir. Parametre değişimi, orijini çıkarılmış düzlemi kendi üzerine $\mathbf{h}(\bar u, \bar v) = (\bar u, \bar v)/(\bar u^2 + \bar v^2)$ ile taşır.
:::

Aynı lemma, zaten bildiğimiz bir yüzeye giden bir dönüşüm için koşul 2'nin kendiliğinden sağlandığını gösterir.

::: proposition prop:rsf-injective-regular (Yüzeye giden birebir regüler dönüşüm bir haritadır)
$S$ regüler bir yüzey, $U \subseteq \mathbb{R}^2$ açık ve $\mathbf{x} \colon U \to \mathbb{R}^3$ pürüzsüz, birebir ve her yerde $d\mathbf{x}$ birebir olsun. $\mathbf{x}(U) \subseteq S$ ise $\mathbf{x}(U)$, $S$'de açıktır ve $\mathbf{x}$, $S$'nin bir parametrizasyonudur.
:::

::: proof
$\mathbf{q} \in U$ ve $\mathbf{p} = \mathbf{x}(\mathbf{q})$ olsun. $\mathbf{p}$ noktasında bir $\mathbf{y} \colon V \to S$ haritası ve onun için @lem:rsf-smooth-inverse içindeki $W$, $\mathbf{G}$'yi alalım. $\mathbf{q}$ yakınında $\mathbf{k} = \mathbf{G} \circ \mathbf{x}$ pürüzsüzdür ve $\mathbf{y} \circ \mathbf{k} = \mathbf{x}$ olur. Zincir kuralına göre $d\mathbf{x} = d\mathbf{y} \circ d\mathbf{k}$ ve $d\mathbf{x}$ birebir olduğundan $2 \times 2$ boyutlu $D\mathbf{k}(\mathbf{q})$ matrisi tersinirdir. Ters fonksiyon teoremine göre $\mathbf{k}$, $\mathbf{q}$'yu içeren bir $U_1$ açık kümesini bir $V_1$ açık kümesi üzerine difeomorf olarak taşır.

O zaman $\mathbf{x}(U_1) = \mathbf{y}(V_1)$ olur ve bu küme $S$'de açıktır, çünkü $\mathbf{y}$, $S$'nin bir açık kümesi üzerine homeomorfizmadır. Böylece $\mathbf{x}(U)$, $S$'nin açık kümelerinin birleşimidir ve açıktır. $\mathbf{x}(U_1)$ üzerinde $\mathbf{x}$'in tersi $\mathbf{k}^{-1} \circ \mathbf{y}^{-1}$'dir, çünkü $\mathbf{x}$ birebirdir. Bu sürekli olduğundan $\mathbf{x}^{-1}$ her noktanın yakınında süreklidir.
:::

## Pürüzsüz fonksiyonlar ve dönüşümler

::: definition def:rsf-smooth-function (Yüzey üzerinde pürüzsüz fonksiyon)
$A$, $S$ regüler yüzeyinin bir açık kümesi olsun. Her $\mathbf{x} \colon U \to S$ haritası için $f \circ \mathbf{x}$ fonksiyonu $\mathbf{x}^{-1}(A)$ açık kümesi üzerinde pürüzsüzse, $f \colon A \to \mathbb{R}$ fonksiyonuna **yüzey üzerinde pürüzsüz fonksiyon** (smooth function on the surface) denir.
:::

::: lean def:rsf-smooth-function
:::

@thm:rsf-change-of-parameters gereğince her noktanın çevresinde tek bir haritayı kontrol etmek yeter: $\mathbf{y}$ başka bir harita ise noktanın yakınında $f \circ \mathbf{y} = (f \circ \mathbf{x}) \circ \mathbf{h}$ olur ve bu, pürüzsüz dönüşümlerin bileşkesidir. $f$, $\mathbb{R}^3$'ün bir açık kümesi üzerindeki pürüzsüz bir $\tilde f$ fonksiyonunun $A$'ya kısıtlaması ise $f \circ \mathbf{x} = \tilde f \circ \mathbf{x}$ pürüzsüzdür. Yani $x$, $y$, $z$ koordinat fonksiyonları, yükseklik ve $S$ dışındaki bir noktaya uzaklık, $S$ üzerinde pürüzsüz fonksiyonlardır. Tersine, @lem:rsf-smooth-inverse, pürüzsüz bir $f$ fonksiyonunun her noktanın yakınında $(f \circ \mathbf{x}) \circ \mathbf{G}$ pürüzsüz fonksiyonunun kısıtlaması olduğunu gösterir.

::: definition def:rsf-smooth-map (Yüzeyler arası pürüzsüz dönüşüm)
$S_1$ ve $S_2$ regüler yüzeyler, $A$ da $S_1$'de açık olsun. $S_1$'in her $\mathbf{x}$ haritası ve $S_2$'nin her $\mathbf{y}$ haritası için $\mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$ dönüşümü tanımlı olduğu yerde pürüzsüzse, sürekli bir $\boldsymbol{\varphi} \colon A \to S_2$ dönüşümüne **yüzeyler arası pürüzsüz dönüşüm** (smooth map of surfaces) denir. $\boldsymbol{\varphi}$, $A$'dan $S_2$'nin bir açık kümesi üzerine birebir örten bir dönüşümse ve tersi de pürüzsüzse, buna **yüzey difeomorfizması** (surface diffeomorphism) denir.
:::

::: lean def:rsf-smooth-map
:::

$\mathbf{y}^{-1} \circ \boldsymbol{\varphi} \circ \mathbf{x}$ dönüşümü, $\boldsymbol{\varphi}$'nin [yerel gösterim]{.idx}idir. $\boldsymbol{\varphi}$ sürekli olduğundan bu dönüşüm $\mathbb{R}^2$'nin bir açık kümesi üzerinde tanımlıdır. Yine her noktanın çevresinde bir harita çifti yeter. Fonksiyonlarda olduğu gibi, $\boldsymbol{\Phi}$, $\mathbb{R}^3$'ün bir açık kümesinden $\mathbb{R}^3$'e giden ve $S_1$'i $S_2$'ye taşıyan pürüzsüz bir dönüşüm olsun. Bunun $S_1$'e kısıtlaması pürüzsüzdür, çünkü her noktanın yakınında $\mathbf{y}^{-1} \circ \boldsymbol{\Phi} \circ \mathbf{x} = \mathbf{G} \circ \boldsymbol{\Phi} \circ \mathbf{x}$ olur.

::: example ex:rsf-diffeomorphisms (Yüzeylerin difeomorfizmaları)
$\mathbb{R}^3$'ün bir $R$ dönmesi $S^2$'yi kendi üzerine taşır. Antipodal dönüşüm $\mathbf{p} \mapsto -\mathbf{p}$ ve her yansıma da öyledir. Hepsi, tersleri doğrusal olan doğrusal dönüşümlerin kısıtlamalarıdır, bu yüzden $S^2$'nin difeomorfizmalarıdır. $(x, y, z) \mapsto (x/a, y/b, z/c)$ doğrusal dönüşümü, @ex:rsf-quadrics içindeki elipsoidi $S^2$ üzerine taşır ve tersi $(x, y, z) \mapsto (ax, by, cz)$'dir. Demek ki elipsoit ile küre difeomorftur. Bir $\mathbf{x} \colon U \to S$ haritasının kendisi de, @thm:rsf-change-of-parameters gereğince, $U \times \{0\}$ düzlem yüzeyinin $\mathbf{x}(U)$ üzerine bir difeomorfizmasıdır.
:::

::: check chk:rsf-change-of-parameters
1. @fig:rsf-change içindeki parametre değişimini hesaplayın: $\pi_{-\mathbf{n}} \circ \pi_{\mathbf{n}}^{-1}(u, v) = (u, v)/(u^2 + v^2)$ olduğunu gösterin.
2. $S^2$ üzerinde $f(x, y, z) = z$ olsun. $f$'yi stereografik haritada yazın ve pürüzsüz olduğunu kontrol edin.
3. Pürüzsüz dönüşüm tanımı neden $\boldsymbol{\varphi}$'nin sürekli olmasını ister?
:::
