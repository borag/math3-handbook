---
title: Tam regüler uzaylar
source: content/G1-topology/07-urysohn-tietze/05-ury-completely-regular.md
source_hash: "04841942"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Urysohn lemması, normal bir uzayda iki kapalı kümeyi bir fonksiyonla ayırır. Normallik güçlü bir koşuldur ve Bölüm 6'nın gösterdiği gibi alt uzaylarda ve çarpımlarda bozulur. Daha zayıf bir koşul, fonksiyonu yalnızca bir nokta ile bir kapalı küme arasında ister. Bu koşul alt uzaylara ve çarpımlara geçer ve sonraki bölümlerin kullandığı koşuldur.

::: definition def:ury-completely-regular (Tam regüler uzay)
Bir $X$ $T_1$ uzayında her kapalı $F$ kümesi ve her $x \notin F$ noktası için $f(x) = 0$ olan ve $F$ üzerinde $f = 1$ olan sürekli bir $f \colon X \to [0, 1]$ varsa $X$ uzayına **tam regüler** (completely regular) denir.
:::

::: lean def:ury-completely-regular
:::

Tam regüler uzaylara, onları 1930'da inceleyen Tychonoff'un adıyla Tychonoff uzayları da denir [@tychonoff1930]. Regüler ve normal uzaylar arasında yer aldıkları için bunlara $T_{3\frac12}$ uzayları da denir.

::: proposition prop:ury-hierarchy (Tam regüler uzaylar)
1. Normal bir uzay tam regülerdir.
2. Tam regüler bir uzay regülerdir.
3. Tam regüler bir uzayın alt uzayı tam regülerdir ve tam regüler uzayların çarpımı tam regülerdir.
:::

::: proof
1. Bir $T_1$ uzayında $\{ x \}$ tek nokta kümesi kapalıdır, bu yüzden @thm:ury-urysohn teoremi $\{ x \}$ ve $F$ kümelerine uygulanır.

2. Bu, @exr:ury-cr-regular alıştırmasıdır.

3. $T_1$ özelliği, @prop:sax-products gereğince alt uzaylara ve çarpımlara geçer. $A$, $X$'in bir alt uzayı olsun, $F$ de $A$ içinde kapalı olsun ve $x \in A \setminus F$ olsun. O zaman $X$'te kapalı bir $C$ için $F = C \cap A$ olur ve $x \notin C$ olur. $X$ üzerinde $x$ ve $C$ için bulunan bir fonksiyonun $A$'ya kısıtlaması, $x$ ve $F$ için bir fonksiyondur.

Bir $X = \prod_i X_i$ çarpımı için $F$ kapalı olsun ve $x \notin F$ olsun. $X \setminus F$ açık kümesi, $x$'i içeren bir $\prod_i U_i$ temel açık kümesini kapsar. Burada sonlu bir $K$ kümesinin dışındaki $i$ için $U_i = X_i$ olur. $K$ boşsa $F$ boştur ve $f = 0$ işi görür. Değilse her $k \in K$ için $f_k(x_k) = 0$ olan ve $X_k \setminus U_k$ üzerinde $f_k = 1$ olan sürekli bir $f_k \colon X_k \to [0, 1]$ seçin ve $f(y) = \max_{k \in K} f_k(y_k)$ alın. Bu fonksiyon @exr:tmap-subbasis-order gereğince süreklidir ve $f(x) = 0$ olur. $y \in F$ noktası $\prod_i U_i$ içinde değildir, bu yüzden bir $k \in K$ için $y_k \notin U_k$ olur ve $f(y) = 1$ olur.
:::

::: lean prop:ury-hierarchy
:::

Demek ki normal bir uzayın alt uzayı, normal olmasa bile tam regülerdir. @fig:ury-hierarchy içindeki resimdeki dört içermenin hiçbirinde eşitlik yoktur.

- Sorgenfrey doğrusu $\mathbb{R}_{\ell}$ normaldir, bu yüzden karesi $\mathbb{R}_{\ell}^2$, madde 3 gereğince tam regülerdir. @prop:sax-sorgenfrey-plane gereğince normal değildir. @exr:ury-sorgenfrey-cr alıştırması, $\mathbb{R}_{\ell}$'nin tam regüler olduğunun doğrudan bir ispatını verir.
- Moore düzlemi, @exr:ury-moore-cr gereğince tam regülerdir ve @prop:sax-moore-plane gereğince normal değildir.
- Tam regüler olmayan regüler uzaylar vardır. Hewitt 1946'da, birden fazla noktası olan ve üzerinde $\mathbb{R}$'ye giden her sürekli fonksiyonun sabit olduğu regüler bir uzay verdi [@hewitt1946]. Böyle bir uzayın, noktalarını kapalı kümelerinden ayırmaya yetecek kadar fonksiyonu yoktur. Yapı uzundur ve burada vermiyoruz.

::: figure fig:ury-hierarchy {fig=g1-ury-hierarchy width=0.85}
Uzay sınıfları iç içe kutular olarak gösteriliyor: dışta Hausdorff uzayları, içte metriklenebilir uzaylar var. Her bant, dış sınıfta olup iç sınıfta olmayan uzayları içerir. Dıştan içe doğru bunlar: @ex:sax-k-line örneğindeki $K$-topolojisiyle $\mathbb{R}$, Hewitt'in uzayı, Sorgenfrey düzlemi ve Moore düzlemi, $[0, \omega_1)$ uzayı ve Sorgenfrey doğrusu, ve $\mathbb{R}$ doğrusu.
:::

Tam regüler uzayların hiç fonksiyon kullanmayan bir betimlemesi vardır. $J$ kümesiyle indislenen $[0, 1]$ kopyalarının çarpımı olan $[0, 1]^J$ küpü, @prop:ury-hierarchy gereğince tam regülerdir ve her alt uzayı da öyledir. Bunun karşıtı da doğrudur.

::: theorem thm:ury-cube-embedding (Küpe gömme)
Bir $X$ uzayı, ancak ve ancak bir $J$ kümesi için bir $[0, 1]^J$ küpünün bir alt uzayına homeomorfsa tam regülerdir.
:::

Zor yön için $J$, bütün sürekli $f \colon X \to [0, 1]$ fonksiyonlarının kümesi olsun ve $X$'i $[0, 1]^J$'ye $e(x) = (f(x))_{f \in J}$ ile gönderin. Her koordinat sürekli olduğu için $e$ dönüşümü @thm:spq-product-universal gereğince süreklidir. Tam regülerlik, $e$'yi birebir ve bir gömme yapar. Ayrıntıları @exr:ury-cube-proof alıştırması istiyor.

Bölüm 9, $[0, 1]^J$'nin kompakt olduğunu ispatlar. O zaman teorem, tam regüler uzayların kompakt Hausdorff uzaylarının alt uzayları olduğunu söyler. Bölüm 10, aynı dönüşümü sayılabilir bir fonksiyon ailesiyle ve bir metrik uzay olan Hilbert küpü $[0, 1]^{\mathbb{N}}$ ile kullanır. Urysohn metriklenebilirlik teoreminin fikri budur.

::: check chk:ury-completely-regular
1. @prop:ury-hierarchy önermesinin 1. maddesi neden $T_1$ özelliğini gerektirir?
2. @ex:sax-k-line örneğindeki $K$-topolojisiyle $\mathbb{R}$ tam regüler midir?
3. @thm:ury-cube-embedding teoremindeki $e$ dönüşümünde, $x \ne y$ olduğunda $e(x)$'in hangi koordinatı $e(y)$'ninkinden farklıdır?
:::
