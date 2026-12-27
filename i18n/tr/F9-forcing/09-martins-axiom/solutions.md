---
title: Çözümler
source: content/F9-forcing/09-martins-axiom/solutions.md
source_hash: "a543fd1b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:itma-opening
1. Üç noktanın çevresine uzunluğu $\frac{1}{16}$ olan üç aralık ekleyin, örneğin $(2 - \frac{1}{32}, 2 + \frac{1}{32})$ aralığını $2$'nin çevresine. Toplam uzunluk $\frac{3}{4} + \frac{3}{16} = \frac{15}{16} < 1$ olur.
2. $n \ge 1$ için $p_n = (0, 1 - 2^{-n})$ ve $p_0 = \emptyset$ olsun. Bir alt sınır bütün $(0, 1)$ aralığını içerirdi ve o zaman toplam uzunluğu en az $1$ olurdu.
3. Verilen bir $g$ için $g + 1$ fonksiyonu her yerde $g$'den büyüktür.
4. Üç kez hayır. CH altında $\aleph_1$, sürekliliğin büyüklüğüdür. Bu yüzden bütün gerçek sayıların kümesini, tek noktalı bütün kümeleri ve bütün fonksiyonları alabiliriz.
:::

::: answer chk:itma-axiom
1. $g = \bigcup G$'nin bir fonksiyon olduğunu söylediğimizde kullanılır. $G$'nin iki koşulunun ortak bir genişlemesi vardır, bu yüzden aynı yerde iki değer vermezler.
2. @prop:itma-bounds içindeki madde 3 gereğince en az $\aleph_6$'dır.
3. $\mathbb{Q}$, $\mathbb{P}$'nin bir alt kümesidir, bu yüzden ne kadar yoğun küme olursa olsun sayılabilirdir. Sayılabilir bir $\mathbb{P}$ için lemma yeni bir şey söylemez, çünkü $\mathbb{Q} = \mathbb{P}$ alabiliriz.
4. Evet. $a$, bağdaşmayan koşullardan biri olsun. Kendisinden başka genişlemesi yoktur, bu yüzden her yoğun küme $a$'yı içerir. $\{a, \mathbb{1}\}$ filtresi hepsiyle kesişir. Kısmi sıralı küme ccc'yi sağlamaz, bu yüzden böyle bir filtre için ccc gerekli değildir.
:::

::: answer chk:itma-category-measure
1. Uç noktaları rasyonel olan aralıkların sayılamaz sayıda sonsuz listesi vardır. Bu yüzden $\aleph_1$ koşuldan hiçbir ikisinin örtüsünün aynı olmaması mümkündür.
2. $N_\xi$ kümelerinin birleşimi yoğun olabilir, örneğin bunlar $q \in \mathbb{Q}$ olmak üzere $\{q\}$ kümeleriyse. O zaman boş olmayan hiçbir açık küme hepsinden ayrık değildir. İspatta, bir $U$ içeren ve $B_m \subseteq U$ sağlayan bir koşul, $B_m$ ile kesişen bir $N_\xi$'den ayrık kalmayı vadedemezdi.
3. Birinci, üçüncü ve dördüncü doğrudur. Dördüncü için: her açık aralığın $2^{\aleph_0} > \kappa$ noktası vardır. İkincisi yanlış olabilir: $X$, $\mathbb{Q}$'yu içerebilir.
4. O zaman yalnızca iki artığın birlikte $2 (\varepsilon - \ell)$'den kısa olduğunu biliriz. $\ell + 2 (\varepsilon - \ell)$ toplamı $\varepsilon$'dan büyüktür.
:::

::: answer chk:itma-consequences
1. Birinci çift bağdaşmaz. Ortak bir $(s, F)$ genişlemesi için $4 \in s$ olurdu ve $4 \in B_0$, $\{1\}$'de değildir. İkinci çift bağdaşır ve $(\{1, 3\}, \{B_0\})$ ortak bir genişlemedir.
2. İlk fark $k = 3$ yerindedir. Bu yüzden $k + 1 = 4$ ortak eleman vardır: $\emptyset$, $0$, $00$ ve $001$.
3. $D_\alpha$'nın yoğun olduğunun ispatında. Normal olmayan bir ağaçta bir düğümün üstünde, daha yüksek düzeylerde hiç düğüm bulunmayabilir.
4. Hayır. $\alpha < \omega_1$ olmak üzere $\{(0, \alpha)\}$ koşulları ikişer ikişer bağdaşmaz. Bu kısmi sıralı küme ccc'yi sağlamaz.
:::

::: answer chk:itma-two-step
1. Yalnızca $(p, \check{a}_0)$. $p$ koşulu $a_1$'in ikinci kısmi sıralı kümede olup olmadığına karar vermez ve $a_2$'nin onda olmadığını zorlar.
2. Hayır. Ortak bir $(r, \dot{q})$ genişlemesi, $\dot{q}$'nun $a_0$'ın altında ve $a_1$'in altında olduğunu zorlardı. Bu ikisi farklı bileşenlerdedir ve hiçbir eleman her ikisinin altında değildir.
3. $\beta$'yı veren @lem:itma-often içinde ve “$K$, $M[G]$'de sayılamazdır” adımında, çünkü ccc $\omega_1$'i korur.
4. Aksi hâlde ikililer bir öz sınıf oluştururdu. $M[G]$'deki bir kısmi sıralı kümenin bir elemanının adları bir öz sınıf oluşturur.
:::

::: answer chk:itma-iteration
1. $\operatorname{supp}(p) = \{0, 5\}$. $p \restriction 5$ kısıtlamasının $0$'daki değeri, $s = \{(3, 1)\}$ olmak üzere $\check{s}$'dir; $1, 2, 3, 4$'teki değeri ise en büyük elemandır.
2. $R \subseteq \beta$ olacak biçimde $\beta < \alpha$ seçiminde. $\alpha = \beta' + 1$ ise $\beta'$, $R$'de olabilir.
3. $\kappa = \omega$ için, sayılabilir sayıda sonlu desteğin $S$ birleşimi $\omega$'nın tamamı olabilir. Bu yüzden sınırlı olması gerekmez. @ex:itma-cohen-iteration içinde uzunluğu $\omega$ alın ve $n$'inci terimi $n$'inci Cohen gerçek sayısının ilk terimi olan gerçek sayıyı düşünün. Bu sayı hiçbir $M[G_n]$ modelinde değildir.
4. Her iki fonksiyon $\beta$ üzerinde aynıdır. $\beta \le \gamma < \alpha$ için $\gamma \notin \operatorname{supp}(p)$ olur, bu yüzden $p(\gamma) = \dot{\mathbb{1}}_\gamma$. Bu, $i_{\beta\alpha}(p \restriction \beta)$'nın $\gamma$'daki değeridir.
:::

::: answer chk:itma-model
1. $M[G]$'deki MA, $M[G]$'nin bütün ccc kısmi sıralı kümelerinden söz eder ve bunların büyük bölümü $M$'de değildir. Ayrıca $M$'nin bir ccc kısmi sıralı kümesi, bir Suslin ağacının kısmi sıralı kümesi gibi, yolda ccc'yi yitirebilir.
2. $\alpha$ sırasında ccc'ye $M[G_\alpha]$'da ihtiyacımız vardır. Ancak o zaman $\dot{\le}_\alpha$'nın değeri $R$'dir. Bunu $M[G]$'deki ccc'den elde ederiz.
3. $2^{<\omega_1} = \omega_1$ varsayımı, CH'nin $M$'de doğru olduğunu söyler. O zaman teorem CH ve MA'yı sağlayan bir genişleme verir. Bu yeni bir şey değildir, çünkü CH, MA'yı gerektirir.
4. Hayır, $\omega_\omega$ düzenli değildir. @cor:itma-regular gereğince başka hiçbir yöntem de MA altında bu değeri veremez. Evet: $\kappa = \omega_{\omega + 1}^M$ düzenlidir ve GCH gereğince $M$'de $2^{<\kappa} = 2^{\aleph_\omega} = \kappa$ olur.
:::

::: answer chk:itma-characteristics
1. $\{2^j : j \in \omega\}$ kümesi. Verilen $m$ için yalnızca $j < m$ olan $2^j$ elemanları $B_m$'nin dışındadır.
2. Ardışık iki $a < a'$ elemanı hakkında bir şey biliyoruz: aradaki boşluk büyüktür. $n$ ile $n$'nin üstündeki ilk $a$ elemanı arasında $1$ uzunluğunda bir boşluk olabilir. Bu yüzden $a$, $f_\alpha(n)$ hakkında bir şey söylemez, ama sonraki eleman $f_\alpha(a) \ge f_\alpha(n)$'den büyüktür.
3. Hayır, çünkü $\mathfrak{b} \le 2^{\aleph_0}$. Cohen modelinde $\mathfrak{b} = \aleph_1$'dir, bu yüzden @eq:itma-inequalities gereğince $\mathfrak{p} = \mathfrak{t} = \aleph_1$ olur.
4. Yalnızca $\mathrm{MA}$. PFA ve MM, $\mathrm{MA}(\aleph_1)$'i ve dolayısıyla $2^{\aleph_0} > \aleph_1$'i gerektirir.
:::

::: answer chk:itma-computing
1. $t = 30$ için $m = 5$ ve $j = 5$'tir, bu yüzden görev $(5, 5)$'tir. $(5, 2)$ görevi $25 + 10 - 2 = 33$ sırasında ele alınır.
2. Evet. $d = \beta + \gamma$ ile $(\beta, \gamma)$'nın sırası $d (d + 1) / 2 + \beta \ge \beta$'dır.
3. $11 = 2 \cdot 5 + 1$, $5 = 2 \cdot 2 + 1$ ve $2 = 2 \cdot 0 + 2$. Bu yüzden $11$, $100$ düğümüdür. $1, 0, 0$ ile başlayan her dalın üzerindedir. Dal sıfırlarla devam ederse sonraki düğümü $23$'tür.
:::

## Alıştırmalar

::: solution exr:itma-smaller
1. En çok $\lambda$ yoğun kümeden oluşan bir kümenin en çok $\kappa$ elemanı vardır. Bu yüzden $\mathrm{MA}(\kappa)$'nın verdiği filtre $\mathrm{MA}(\lambda)$ için de uygundur.
2. $\mathbb{Q} = \{q : q \le p\}$ olsun, en büyük koşulu $p$'dir. $\mathbb{Q}$'nun, verilen kısmi sıralı kümede bağdaşan iki elemanının orada ortak bir genişlemesi vardır ve bu genişleme $\mathbb{Q}$'dadır. Bu yüzden $\mathbb{Q}$, ccc'yi sağlar. $D \in \mathcal{D}$ için $D \cap \mathbb{Q}$ kümesi $\mathbb{Q}$'da yoğundur. $H$, $\mathbb{Q}$ üzerinde bütün bu kümelerle kesişen bir filtre olsun. $H$'nin en az bir elemanının üstünde olan bütün koşulların kümesi bir filtredir. $p$'yi içerir ve her $D$ ile kesişir.
:::

::: solution exr:itma-collapse
$n \in \omega$ için $E_n$, $n$'de tanımlı olan koşulların kümesi olsun. $\alpha < \omega_1$ için $D_\alpha$, bir yerde $\alpha$ değerini alan koşulların kümesi olsun. Bu kümeler yoğundur, çünkü sonlu bir fonksiyon boş bir yerde herhangi bir değerle genişletilebilir. Bunların sayısı $\aleph_0 + \aleph_1 = \aleph_1$'dir.

Bir $G$ filtresi hepsiyle kesişseydi $\bigcup G$, $\omega$'dan $\omega_1$'e örten bir fonksiyon olurdu. Ama $\omega_1$ sayılabilir değildir. Eksik olan varsayım ccc'dir: $\alpha < \omega_1$ olmak üzere $\{(0, \alpha)\}$ koşulları sayılamaz bir antizincir oluşturur.
:::

::: solution exr:itma-four
$\{1, 2, 3, 4\}$ kümesinin elemanlarının altı çifti vardır. $0, 1, \dots, 5$ sayıları $12, 13, 14, 23, 24, 34$ çiftlerinin yerine geçsin. $i = 1, 2, 3, 4$ için $P_i$, $4$ ile bölündüğünde $i - 1$ kalanını veren bütün $k \ge 6$ sayılarının kümesi olsun. $A_i$, $P_i$'den ve çifti $i$'yi içeren üç sayıdan oluşsun. Böylece
$$ A_1 \supseteq \{0, 1, 2\}, \quad A_2 \supseteq \{0, 3, 4\}, \quad A_3 \supseteq \{1, 3, 5\}, \quad A_4 \supseteq \{2, 4, 5\} . $$
$P_i$ kümeleri ikişer ikişer ayrıktır, bu yüzden $A_i \cap A_j$, $ij$ çiftinin sayısından oluşur. $6$'dan küçük bir sayı kümelerin yalnızca ikisindedir, bu yüzden hiçbir üçünün ortak elemanı yoktur.

$X = P_3 \cup P_4$ olsun. $A_3$ ve $A_4$ ile kesişimleri sonsuz kümelerdir, $A_1$ ve $A_2$ ile kesişimleri ise boş kümedir.
:::

::: solution exr:itma-aleph-one
$f[X]$ kümesinin en çok $\aleph_1$ elemanı vardır. Tek noktalı bir küme sıfır ölçülüdür ve hiçbir yerde yoğun değildir. $\aleph_1 < \mathfrak{c}$ olduğundan $\mathrm{MA}(\aleph_1)$ geçerlidir. Bu yüzden @thm:itma-null ve @thm:itma-meager gereğince, $y \in f[X]$ olmak üzere en çok $\aleph_1$ tane $\{y\}$ kümesinin birleşimi sıfır ölçülüdür ve birinci kategoridendir. $f$ fonksiyonu istediğimiz kadar vahşi olabilir.
:::

::: solution exr:itma-closed
1. $\mathcal{D} = \{D_\alpha : \alpha < \omega_1\}$ olsun. $\alpha < \omega_1$ için $p_\alpha$'yı özyinelemeyle, $\alpha < \beta$ için $p_\beta \le p_\alpha$ olacak biçimde seçeriz. $p_0 = \mathbb{1}$ olsun. $p_{\alpha + 1} \le p_\alpha$, $D_\alpha$'nın bir elemanı olsun. $\alpha$ bir limit ise sayılabilirdir, bu yüzden supremumu $\alpha$ olan $\alpha_0 < \alpha_1 < \dots$ vardır. $p_\alpha$, $p_{\alpha_0} \ge p_{\alpha_1} \ge \dots$ dizisinin bir alt sınırı olsun. O zaman $p_\alpha$, $\beta < \alpha$ olan her $p_\beta$'nın altındadır. $G = \{q : p_\alpha \le q \text{ en az bir ordinal için: } \alpha < \omega_1\}$ kümesi bir filtredir ve her $\alpha$ için $p_{\alpha + 1} \in D_\alpha$'yı içerir.
2. $\mathbb{P}$, $\omega_1$'den $\omega_2$'ye bütün sayılabilir kısmi fonksiyonların $\supseteq$ ile sıralanmış kümesi olsun. Koşullardan oluşan bir $p_0 \subseteq p_1 \subseteq \dots$ dizisinin birleşimi bir koşuldur, bu yüzden $\mathbb{P}$ bu özelliği taşır. $\xi < \omega_1$ için $\xi$'de tanımlı olan koşullar yoğundur. $\alpha < \omega_2$ için $\alpha$ değerini alan koşullar yoğundur, çünkü sayılabilir bir fonksiyonun $\omega_1$'de boş bir yeri vardır. Bütün bu $\aleph_2$ kümeyle kesişen bir filtre, $\omega_1$'den $\omega_2$'ye örten bir fonksiyon verir. Böyle bir fonksiyon yoktur.

Demek ki bu özellik için $\aleph_1$ yoğun küme durumu ZFC'nin bir teoremidir ve $\aleph_2$ yoğun küme durumu yanlıştır. Bu biçimde yeni bir aksiyoma yer yoktur.
:::

::: solution exr:itma-boolean
@lem:itma-small gereğince $|\mathbb{P}| \le \kappa$ olan bir ccc kısmi sıralı kümesi $\mathbb{P}$ ve en çok $\kappa$ yoğun alt kümeden oluşan bir $\mathcal{D}$ kümesi alabiliriz. $\mathbb{B}$ tam Boole cebiri ve $e: \mathbb{P} \to \mathbb{B} \setminus \{0\}$ yoğun gömmesi @thm:fpos-completion ile verilenler olsun.

*ccc.* $(b_\xi)$, $\mathbb{B} \setminus \{0\}$'da bir antizincir olsun. $e(p_\xi) \le b_\xi$ olacak biçimde $p_\xi$ seçin. $p_\xi$ ve $p_\eta$'nın ortak bir $r$ genişlemesi $e(r) \le b_\xi, b_\eta$ verirdi. Bu yüzden $p_\xi$'ler ikişer ikişer bağdaşmaz ve yalnızca sayılabilir sayıdadır.

*Yoğun kümeler.* $D \in \mathcal{D}$ için $D^*$, en az bir $p \in D$ için $b \le e(p)$ olan bütün $b \ne 0$ elemanlarının kümesi olsun. $b$ verildiğinde $e(q) \le b$ olan bir $q$, sonra $D$'de $p \le q$ alın. O zaman $e(p) \in D^*$, $b$'nin altındadır. $p, p' \in \mathbb{P}$ için $E_{p, p'}$, aşağıdakini sağlayan bütün $b \ne 0$ elemanlarının kümesi olsun:

- $b \wedge e(p) = 0$ veya $b \wedge e(p') = 0$ veya $p$ ve $p'$'nün en az bir ortak $r$ genişlemesi için $b \le e(r)$.

Bu küme yoğundur. $b$ verilsin ve hiçbir $b' \le b$'nin ilk iki türden olmadığını varsayalım. $e(q) \le b$ olan bir $q$ alın. O zaman $e(q) \wedge e(p) \ne 0$'dır, bu yüzden $q$ ve $p$'nin ortak bir $q_1$ genişlemesi vardır. Aynı biçimde $q_1$ ve $p'$'nün ortak bir $r$ genişlemesi vardır. O zaman $e(r) \le e(q) \le b$ üçüncü türdendir.

*Filtre.* Bunlar en çok $\kappa$ kümedir. $H$, $\mathbb{B} \setminus \{0\}$ üzerinde hepsiyle kesişen bir filtre ve $G = \{p : e(p) \in H\}$ olsun. $G$ yukarı doğru kapalıdır. $b \in H \cap D^*$ ise en az bir $p \in D$ için $b \le e(p)$'dir, bu yüzden $p \in G \cap D$ olur. $p, p' \in G$ ve $b \in H \cap E_{p, p'}$ olsun. $H$ bir filtre olduğundan $b$, $e(p)$ ile ve $e(p')$ ile bağdaşır. Bu yüzden $p$ ve $p'$'nün ortak bir $r$ genişlemesi için $b \le e(r)$'dir ve $r \in G$ olur. Dolayısıyla $G$, her $D \in \mathcal{D}$ ile kesişen bir filtredir.
:::

::: solution exr:itma-centered
1. $\alpha < \omega_1$ için ikişer ikişer farklı $p_\alpha \in Y$ seçin. @lem:itma-knaster gereğince öyle bir $G$ filtresi ve öyle bir sayılamaz $K \subseteq \omega_1$ vardır ki bütün $\alpha \in K$ için $p_\alpha \in G$ olur. $Z = \{p_\alpha : \alpha \in K\}$ olsun. Bir filtrenin sonlu sayıda elemanının ortak bir genişlemesi vardır.
2. @thm:itma-product ve tümevarım gereğince sonlu sayıda ccc kısmi sıralı kümesinin çarpımı ccc'yi sağlar. $(p_\xi)_{\xi < \omega_1}$, sonlu destekli çarpımın koşullarından oluşan bir aile olsun. @lem:cnch-delta-system gereğince öyle bir sayılamaz $J \subseteq \omega_1$ ve öyle bir sonlu $R$ vardır ki $J$'deki bütün $\xi \ne \eta$ için $\operatorname{dom}(p_\xi) \cap \operatorname{dom}(p_\eta) = R$ olur. $p_\xi \restriction R$ fonksiyonları, $i \in R$ olan $\mathbb{P}_i$'lerin sonlu çarpımının elemanlarıdır. Bu yüzden $J$'de öyle $\xi \ne \eta$ vardır ki $p_\xi \restriction R$ ve $p_\eta \restriction R$'nin ortak bir $r$ genişlemesi vardır. $q$, $R$ üzerinde $r$, $\operatorname{dom}(p_\xi) \setminus R$ üzerinde $p_\xi$ ve $\operatorname{dom}(p_\eta) \setminus R$ üzerinde $p_\eta$ olan fonksiyon olsun. $q$, $p_\xi$ ve $p_\eta$'nın ortak bir genişlemesidir.
:::

::: solution exr:itma-dominate
$s \subseteq s'$, $E \subseteq E'$ ve bütün $f \in E$ ile bütün $n \in \operatorname{dom}(s') \setminus \operatorname{dom}(s)$ için $s'(n) \ge f(n)$ ise $(s', E') \le (s, E)$ olsun. $E$ kümesi bir vaattir: bundan sonra dizi $E$'deki fonksiyonların üstünde kalır.

*ccc.* $(s, E \cup E')$, $(s, E)$'yi ve $(s, E')$'yü genişletir ve yalnızca sayılabilir sayıda sonlu $s$ dizisi vardır.

*Yoğun kümeler.* $f \in F$ için $f \in E$ olan koşulların kümesi yoğundur. $n \in \omega$ için $n \in \operatorname{dom}(s)$ olan koşulların kümesi yoğundur: yerleri birbiri ardına ekleyin ve yeni bir $k$ yerine, $f \in E$ olan en büyük $f(k)$'yi veya $E = \emptyset$ ise $0$ yazın.

$G$, en çok $\kappa$ tane olan bu kümelerle kesişen bir filtre olsun. $G$'deki koşulların $s$ dizileri birbirine uyar ve birleşimleri bir $g: \omega \to \omega$ fonksiyonudur. $f \in F$ olsun ve $f \in E$ olmak üzere $(s, E) \in G$ olsun. $n \notin \operatorname{dom}(s)$ olsun. $n \in \operatorname{dom}(s')$ olan bir $(s', E') \in G$ ve ikisinin ortak bir $(s'', E'')$ genişlemesini alın. O zaman $g(n) = s''(n) \ge f(n)$ olur. Bu yüzden $f \le^* g$.
:::

::: solution exr:itma-check-product
1. Kanonik ad $\check{\mathbb{Q}} = \{(\check{q}, \mathbb{1}) : q \in \mathbb{Q}\}$'dur, bu yüzden tanım kümesi $\{\check{q} : q \in \mathbb{Q}\}$'dur ve her $p$, $\check{q} \in \check{\mathbb{Q}}$'yu zorlar. Bu yüzden dönüşüm örtendir. Birebirdir, çünkü $\check{q}$'nun değeri $q$'dur. Sıralamanın adı, $\mathbb{Q}$'nun sıralamasının kanonik adıdır. Bu yüzden $p' \Vdash \check{q}' \le \check{q}$ ancak ve ancak $q' \le q$ ise doğrudur. Dolayısıyla $(p', \check{q}') \le (p, \check{q})$ ancak ve ancak $p' \le p$ ve $q' \le q$ ise doğrudur.
2. Madde 1'deki gibi dönüşüm sıralamayı her iki yönde korur. $(r, \dot{q})$, $\mathbb{P} * \dot{\mathbb{Q}}$'nun herhangi bir koşulu olsun. O zaman $r \Vdash \dot{q} \in \check{\mathbb{Q}}$ olur. @lem:fnam-decide gereğince $r' \Vdash \dot{q} = \check{q}$ olan bir $r' \le r$ ve bir $q \in \mathbb{Q}$ vardır. Bu yüzden $(r', \check{q}) \le (r, \dot{q})$ olur. Bu, görüntünün yoğun olduğunu gösterir. Dönüşümün bağdaşmazlığı koruduğunu da gösterir: $(r, \dot{q})$, $(p_1, q_1)$ ve $(p_2, q_2)$'nin görüntülerini genişletiyorsa $(r', q)$, $(p_1, q_1)$ ve $(p_2, q_2)$'yi genişletir.

   $\dot{\mathbb{Q}}$'nun tanım kümesi, değerine karar verilmemiş bir ad içeriyorsa dönüşüm örten değildir. Örneğin $\mathbb{P} = \operatorname{Fn}(\omega, 2)$ olsun ve $\dot{q}$, jenerik gerçek sayı $0$ ile başlıyorsa değeri $q_0$, $1$ ile başlıyorsa değeri $q_1$ olan bir ad olsun. O zaman $(\mathbb{1}, \dot{q})$ görüntüde değildir.
:::

::: solution exr:itma-limit-cohen
İki $p, p' \subseteq c$ fonksiyonunun ortak genişlemesi $p \cup p'$'dür, bu yüzden küme bir filtredir. $D \in M$, $\operatorname{Fn}(\omega, 2)$'de yoğun olsun. $c$'nin $D$'nin bir elemanını genişlettiğini gösterelim.

$p \in \mathbb{P}_\omega$ olsun. Bunu zorlayan bir $q \le p$ arıyoruz. $n$, $\operatorname{supp}(p) \subseteq n$ olacak kadar büyük olsun. $c \restriction n$ sonlu dizisi $M[G_n]$'dedir, çünkü $c(j)$, $G_{j + 1}$'e bağlıdır. Bu yüzden $\mathbb{P}_n$'de öyle bir $r \le p \restriction n$ ve öyle bir $s \in 2^n$ vardır ki $r$, $s$'nin $c$'nin başlangıcı olduğunu zorlar. $t_0 \supseteq s$ olan bir $t_0 \in D$ alın ve onu $m \ge n$ olmak üzere sonlu bir $t \in 2^m$ dizisine genişletin.

Şimdi $r_n = r$'den devam ederiz. $n \le j < m$ olsun ve $r_j \in \mathbb{P}_j$'nin verildiğini varsayalım. @lem:itma-names gereğince öyle bir $r_j' \le r_j$ ve öyle bir $\dot{q}_j \in \operatorname{dom}(\dot{\mathbb{Q}}_j)$ vardır ki $r_j'$, $t(j) = 1$ ise $\dot{q}_j = \dot{a}_j$'yi, $t(j) = 0$ ise $\dot{q}_j = \dot{b}_j$'yi zorlar. $r_{j + 1}$, $j$'deki ek değeri $\dot{q}_j$ olan $r_j'$ olsun. Son adımdan sonra $q = i_{m\omega}(r_m)$ olsun. $\operatorname{supp}(p) \subseteq n$ ve $q \restriction n \le p \restriction n$ olduğundan $q \le p$ olur.

$q \in G$ olsun. O zaman $c \restriction n = s$ olur. $n \le j < m$ olsun. $t(j) = 1$ ise $\dot{a}_j$'nin değeri $H_j$'dedir, bu yüzden $c(j) = 1$ olur. $t(j) = 0$ ise $\dot{b}_j$'nin değeri $H_j$'dedir. $\dot{a}_j$'nin değeri onunla bağdaşmaz, bu yüzden $H_j$'de değildir ve $c(j) = 0$ olur. Bu yüzden $c \supseteq t \supseteq t_0 \in D$.

Dolayısıyla “$c$, $D$'nin bir elemanını genişletir” önermesini zorlayan $q$ koşulları yoğundur ve $G$ bunlardan birini içerir.
:::

::: solution exr:itma-not-maximal
1. $A_0, A_1, \dots$, üyelerin tekrarsız bir listesi olsun. $A_n \setminus (A_0 \cup \dots \cup A_{n - 1})$ kümesi sonsuzdur, çünkü $i < n$ için $A_n \cap A_i$ sonludur. Bu yüzden $k_n$ bu kümede olacak biçimde $k_0 < k_1 < \dots$ seçebiliriz. $X = \{k_n : n \in \omega\}$ olsun. $n > i$ ise $k_n \notin A_i$ olur. Bu yüzden her $i$ için $X \cap A_i$ sonludur. Dolayısıyla $X$ yeni bir üyedir.
2. $\mathcal{A}$, $|\mathcal{A}| < \mathfrak{c}$ olan sonsuz bir hemen hemen ayrık aile olsun. $\mathcal{F}$, $A \in \mathcal{A}$ olmak üzere $\omega \setminus A$ kümelerinin ailesi olsun. Güçlü sonlu kesişim özelliğini taşır. Bunu görmek için $A_1, \dots, A_n \in \mathcal{A}$ olsun. Başka bir $A$ üyesi vardır ve $A \setminus (A_1 \cup \dots \cup A_n)$ sonsuzdur. @prop:itma-ma-characteristics gereğince $|\mathcal{F}| < \mathfrak{p}$'dir, bu yüzden $\mathcal{F}$'nin bir $X$ sözde kesişimi vardır. $X$ sonsuzdur ve her $A \in \mathcal{A}$ için $X \cap A$ sonludur. Bu yüzden $\mathcal{A}$ maksimal değildir. $\omega$ üzerinde hemen hemen ayrık bir ailenin en çok $\mathfrak{c}$ üyesi vardır, bu yüzden maksimal olanın üye sayısı tam olarak $\mathfrak{c}$'dir.
:::

::: solution exr:itma-weak-power
1. $2^{<\mathfrak{c}}$, $\lambda < \mathfrak{c}$ olan $2^\lambda$'ların supremumudur. Sonsuz $\lambda$ için bu kuvvet @cor:itma-regular gereğince $\mathfrak{c}$'dir, sonlu $\lambda$ için ise sonludur.
2. $M[G]$ genişleme olsun. $M$ ile aynı kardinallere sahiptir. @cor:itma-regular gereğince $\kappa = 2^{\aleph_0}$, $M[G]$'de düzenlidir. $M$'de daha küçük bir ordinalden $\kappa$'ya, görüntü kümesi sınırsız olan bir fonksiyon olsaydı, bu fonksiyon $M[G]$'de olurdu. Bu yüzden $\kappa$, $M$'de düzenlidir.

   $\lambda < \kappa$ sonsuz bir kardinal olsun. $M$'de $2^\lambda > \kappa$ olduğunu varsayalım ve $\nu$, $\kappa$'dan sonraki kardinal olsun. O zaman $M$'de $\nu$'den $\mathcal{P}(\lambda)$'ya birebir bir fonksiyon vardır ve bu fonksiyon $M[G]$'dedir. Madde 1 gereğince $\mathcal{P}(\lambda)$'nın $M[G]$'deki büyüklüğü $\kappa$'dır. Bu yüzden $\nu$, $M[G]$'de bir kardinal değildir, bu bir çelişkidir. Dolayısıyla $M$'de her $\lambda < \kappa$ için $2^\lambda \le \kappa$ ve $2^{<\kappa} \le \kappa$ olur. Öbür yön Cantor teoremi gereğince geçerlidir, çünkü her $\lambda < \kappa$ için $2^\lambda > \lambda$ olur.
:::

::: hint exr:itma-luzin
Özel biçimdeki birinci kategoriden kümeleri $\xi < \mathfrak{c}$ olmak üzere $N_\xi$ olarak listeleyin. $x_\xi$'yi, $\eta \le \xi$ olan bütün $N_\eta$ kümelerinin dışında seçin. Neden hâlâ bir nokta kalır?
:::

::: solution exr:itma-luzin
Hiçbir yerde yoğun olmayan bir kümenin kapanışı da hiçbir yerde yoğun değildir. Bu yüzden birinci kategoriden her küme, sayılabilir sayıda kapalı kümenin birleşimi olan birinci kategoriden bir kümenin içindedir. $(N_\xi)_{\xi < \mathfrak{c}}$, bu biçimdeki birinci kategoriden bütün kümelerin bir listesi olsun. Özyinelemeyle şunu seçin:
$$ x_\xi \notin \bigcup_{\eta \le \xi} N_\eta \cup \{x_\eta : \eta < \xi\} . $$
Bu mümkündür. Sağdaki küme, $\mathfrak{c}$'den az sayıda birinci kategoriden kümenin birleşimidir, bu yüzden @thm:itma-meager gereğince birinci kategoridendir. @thm:baire-category gereğince $\mathbb{R}$'nin tamamı değildir.

$X = \{x_\xi : \xi < \mathfrak{c}\}$ olsun. $x_\xi$'ler ikişer ikişer farklıdır, bu yüzden $|X| = \mathfrak{c}$ olur. $N$ birinci kategoriden olsun. O zaman en az bir $\eta$ için $N \subseteq N_\eta$'dır ve $\xi \ge \eta$ için $x_\xi \notin N_\eta$ olur. Bu yüzden $X \cap N \subseteq \{x_\xi : \xi < \eta\}$ olur ve bu kümenin $\mathfrak{c}$'den az elemanı vardır.
:::

::: hint exr:itma-special
Madde 2 için tanım kümelerine Δ-sistemi lemmasını uygulayın ve koşullar kök üzerinde aynı olana ve kökün dışında aynı görünene kadar aileyi seyreltin. Madde 3 için, aynı düğümün altındaki iki düğümün karşılaştırılabilir olduğuna dikkat edin.
:::

::: solution exr:itma-special
1. $t \in T$ için $D_t$, $t \in \operatorname{dom}(p)$ olan $p \in \mathbb{S}$'lerin kümesi olsun. Yoğundur, çünkü $t$'ye $p$'nin kullanmadığı bir değer verebiliriz. $\aleph_1$ düğüm vardır. Bu yüzden $\mathbb{S}$ ccc'yi sağlıyorsa $\mathrm{MA}(\aleph_1)$, her $D_t$ ile kesişen bir $G$ filtresi verir. O zaman $f = \bigcup G$, $T$'den $\omega$'ya bir fonksiyondur. $s <_T t$ ise $G$'deki iki koşulun ortak bir genişlemesi $s$ ve $t$'de tanımlıdır, bu yüzden $f(s) \ne f(t)$ olur. Dolayısıyla her $\{t : f(t) = n\}$ kümesi bir antizincirdir ve $T$ bu kümelerin birleşimidir.
2. $(p_\alpha)_{\alpha < \omega_1}$ ikişer ikişer bağdaşmayan koşullar olsun. @lem:cnch-delta-system gereğince aileyi, tanım kümeleri kökü $R$ olan bir Δ-sistemi oluşturacak biçimde seyreltebiliriz. $R$'den $\omega$'ya sayılabilir sayıda fonksiyon vardır, bu yüzden bütün $p_\alpha$'ların $R$ üzerinde aynı olduğunu da varsayabiliriz. Bütün $\operatorname{dom}(p_\alpha) \setminus R$ kümelerinin aynı $n$ büyüklüğünde olduğunu varsayabiliriz. Bunları $\{x^\alpha_1, \dots, x^\alpha_n\}$ olarak yazın. İkişer ikişer ayrıktırlar. $n \ge 1$'dir, çünkü $p_\alpha$'lar farklıdır.

   $T$'nin her düzeyi sayılabilirdir. Bu yüzden her $\gamma < \omega_1$ için bu kümelerin yalnızca sayılabilir sayıda olanında yüksekliği en çok $\gamma$ olan bir düğüm vardır. Böylece aileyi bir kez daha, $\alpha < \beta$ için bütün $x^\beta_j$ düğümleri bütün $x^\alpha_i$ düğümlerinden daha yüksekte olacak biçimde seyreltebiliriz. Kalan koşulları yeniden $\omega_1$ ile numaralayın.

   $\alpha < \beta$ olsun. $p_\alpha \cup p_\beta$ fonksiyonu bir koşul değildir. Bu yüzden iki $s <_T t$ düğümünde aynı değeri alır. Bu düğümlerin en az biri $\operatorname{dom}(p_\alpha)$'nın dışındadır ve en az biri $\operatorname{dom}(p_\beta)$'nın dışındadır. Bu yüzden biri bir $x^\alpha_i$, öbürü bir $x^\beta_j$'dir. Yükseklikler nedeniyle $x^\alpha_i <_T x^\beta_j$ olur.
3. $\alpha < \omega_1$ olsun. $\{\beta : \beta > \alpha\}$ kümesi $U$'dadır. Madde 2 gereğince bu küme, $n^2$ tane $\{\beta > \alpha : x^\alpha_i <_T x^\beta_j\}$ kümesinin birleşimidir. Bu yüzden $\alpha$'ya bağlı bir $(i, j)$ ikilisi için bunlardan biri $U$'dadır. Yalnızca sonlu sayıda ikili vardır. Bu yüzden öyle sabit $i, j$ ve öyle bir sayılamaz $K \subseteq \omega_1$ vardır ki bütün $\alpha \in K$ için $\{\beta : x^\alpha_i <_T x^\beta_j\} \in U$ olur.

   $\alpha, \alpha' \in K$ olsun. $\alpha$ ve $\alpha'$ için olan iki küme $U$'dadır, bu yüzden ortak bir $\beta$ elemanları vardır. O zaman $x^\alpha_i$ ve $x^{\alpha'}_i$'nin her ikisi $x^\beta_j$'nin altındadır, bu yüzden karşılaştırılabilirdirler. Dolayısıyla $\{x^\alpha_i : \alpha \in K\}$ bir zincirdir. Sayılamazdır, çünkü bu düğümler ikişer ikişer farklıdır. Ama $T$ bir Aronszajn ağacıdır ve sayılamaz zinciri yoktur. Bu yüzden $\mathbb{S}$ ccc'yi sağlar ve madde 1 gereğince $T$ özeldir.
:::

::: hint exr:itma-random
İki koşul ancak ve ancak kesişimleri sıfır ölçülü ise bağdaşmaz. Madde 2 için, $p$'nin altında olan ve $\dot{f}(n)$'ye karar veren koşullardan oluşan maksimal bir antizincir alın. Sayılabilirdir ve sonlu sayıda üyesi $p$'nin ölçüsünün neredeyse tamamını taşır.
:::

::: solution exr:itma-random
1. İki koşul ancak ve ancak kesişimleri sıfır ölçülü ise bağdaşmaz. Sayılamaz bir antizincir olsaydı, en az bir $n$ için üyelerinin $n$'den fazlasının ölçüsü $\frac{1}{n}$'den büyük olurdu. İkişerli kesişimleri sıfır ölçülüdür, bu yüzden birleşimlerinin ölçüsü $1$'den büyük olurdu. Bu yanlıştır.

   $\aleph_2$ üreteci olan bir σ-cebirin en çok $\aleph_2^{\aleph_0}$ elemanı vardır ve bu, GCH gereğince $\aleph_2$'dir. $i \in I$ için $\aleph_2$ tane $\{x : x(i) = 1\}$ kümesi farklı koşullardır. Bu yüzden $|\mathbb{B}| = \aleph_2$ olur.
2. $M$'de çalışıyoruz. $n \in \omega$ olsun. $\dot{f}(n)$'ye karar veren $q \le p$ koşulları $p$'nin altında yoğundur. $A_n$, böyle koşullardan oluşan maksimal bir antizincir olsun. Sayılabilirdir. Sıfır ölçülü bir küme farkıyla birleşimi $p$'dir. Aksi hâlde geriye kalan küme bir koşul olurdu ve onun altındaki karar veren bir koşul $A_n$'ye eklenebilirdi. Bu yüzden öyle bir sonlu $A_n' \subseteq A_n$ kümesi vardır ki $u_n \subseteq p$ birleşimi $\mu(p \setminus u_n) \le 2^{-n - 2} \mu(p)$'yi sağlar. $g(n)$, $A_n'$'nün üyelerinin $\dot{f}(n)$ için zorladığı değerlerin en büyüğü olsun. $q = \bigcap_n u_n$ olsun. O zaman
   $$ \mu(p \setminus q) \le \sum_n 2^{-n - 2} \mu(p) = \tfrac{1}{2} \mu(p) , $$
   bu yüzden $q$ bir koşuldur. $r \le q$ ve $n \in \omega$ olsun. $r \subseteq u_n$ olduğundan en az bir $a \in A_n'$ için $r \cap a$ kümesinin ölçüsü pozitiftir. Bu küme $r$'nin altında bir koşuldur ve $\dot{f}(n) \le g(n)$'yi zorlar. Bu yüzden $\dot{f}(n) \le \check{g}(n)$'yi zorlayan koşullar $q$'nun altında yoğundur ve $q$ bunu zorlar.
3. Madde 1 gereğince $M[G]$ genişlemesi $M$ ile aynı kardinallere sahiptir. Madde 2 her $p$ koşulu için geçerlidir, bu yüzden bu türden $q$ koşulları yoğundur. Bu yüzden $M[G]$'nin her $f \in \omega^\omega$ elemanı için öyle bir $g \in M$ vardır ki bütün $n$ için $f(n) \le g(n)$ olur. $M$'deki CH gereğince $M$'de $\aleph_1$ fonksiyon vardır, bu yüzden bunlar büyüklüğü $\aleph_1$ olan bir baskın küme oluşturur. @thm:itma-inequalities ile birlikte $\mathfrak{d} = \aleph_1$ olur.

   $\alpha < \omega_2$ için, ancak ve ancak $\{x : x(\alpha, n) = 1\}$ koşulu $G$'de ise $x_\alpha(n) = 1$ olsun. $\alpha \ne \beta$ olsun. Bütün $n$ için $x(\alpha, n) = x(\beta, n)$ olan bütün $x \in 2^I$'ların kümesi sıfır ölçülüdür. Bu yüzden her $p$ koşulu için öyle bir $n$ vardır ki $p$'nin $x(\alpha, n) \ne x(\beta, n)$ olan parçasının ölçüsü pozitiftir. Bu parça $x_\alpha \ne x_\beta$'yı zorlar. Dolayısıyla $M[G]$'de $\mathfrak{c} \ge \aleph_2$ olur. ccc gereğince $\omega$'nın alt kümeleri için en çok $\aleph_2^{\aleph_0} = \aleph_2$ güzel ad vardır. Bu yüzden $\mathfrak{c} = \aleph_2$.
:::

::: hint exr:itma-tower
Madde 2 için $f_B(n)$, $C_n \cap B$'nin en az $n$ olan en küçük elemanı olsun ve bütün $f_B$'leri sınırlayan bir $g$ alın. Madde 3 için, her $B \in \mathcal{F}$ için $A_\alpha \cap B$'nin sonsuz olduğu tümevarım hipotezini koruyun.
:::

::: solution exr:itma-tower
1. Sonlu sayıda üyenin bütün kesişimlerini ekleyin. Yeni ailenin büyüklüğü yine $\aleph_1$'dir ve güçlü sonlu kesişim özelliğini taşır. Onun bir sözde kesişimi, $\mathcal{F}$'nin de bir sözde kesişimi olurdu.
2. $B \in \mathcal{F}$ ve $n \in \omega$ için $f_B(n)$, $C_n \cap B$'deki en küçük $k \ge n$ olsun. @thm:itma-inequalities gereğince $|\mathcal{F}| = \aleph_1 < \mathfrak{t} \le \mathfrak{b}$ olur. Bu yüzden öyle bir $g$ vardır ki bütün $B \in \mathcal{F}$ için $f_B \le^* g$ olur. Şu küme verilsin:
   $$ C = \bigcup_{n \in \omega} \{k \in C_n : n \le k \le g(n)\} . $$
   $m \in \omega$ olsun. $k \in C \setminus C_m$ ise $k$, $n < m$ olan bir kümeden gelir, çünkü $n \ge m$ için $C_n \subseteq C_m$ olur. Bunlar sonlu sayıda sonlu kümedir, bu yüzden $C \subseteq^* C_m$ olur. $B \in \mathcal{F}$ olsun. Hemen hemen bütün $n$ için $n \le f_B(n) \le g(n)$'dir, bu yüzden $f_B(n) \in C \cap B$ olur. $f_B(n) \ge n$ olduğundan $C \cap B$ kümesi sonsuzdur.
3. Diziyi özyinelemeyle kurarız ve her $B \in \mathcal{F}$ için $A_\alpha \cap B$'nin sonsuz olduğu hipotezini koruruz. $A_0 = \omega$ ve $A_{\alpha + 1} = A_\alpha \cap B_\alpha$ olsun. O zaman $A_{\alpha + 1} \cap B = A_\alpha \cap (B_\alpha \cap B)$ sonsuzdur, çünkü $B_\alpha \cap B \in \mathcal{F}$. $\alpha < \omega_1$ bir limit olsun ve $\alpha_0 < \alpha_1 < \dots$ dizisinin supremumu $\alpha$ olsun. $C_n = A_{\alpha_0} \cap \dots \cap A_{\alpha_n}$ olsun. Bu küme $A_{\alpha_n}$'den yalnızca sonlu bir kümeyle ayrılır, bu yüzden her $B \in \mathcal{F}$ için $C_n \cap B$ sonsuzdur. $A_\alpha$, madde 2'deki $C$ kümesi olsun. $\beta < \alpha$ için $\beta < \alpha_n$ olan bir $n$ vardır, bu yüzden $A_\alpha \subseteq^* C_n \subseteq A_{\alpha_n} \subseteq^* A_\beta$ olur.

   $\omega_1 < \mathfrak{t}$ olduğundan $(A_\alpha)_{\alpha < \omega_1}$ dizisi bir kule değildir. Bu yüzden bir $A$ sözde kesişimi vardır. Her $\alpha$ için $A \subseteq^* A_{\alpha + 1} \subseteq B_\alpha$ olur. Bu yüzden $A$, $\mathcal{F}$'nin bir sözde kesişimidir, bu bir çelişkidir. Dolayısıyla $\mathfrak{t} \le \aleph_1$ ve @thm:itma-inequalities gereğince $\mathfrak{t} = \aleph_1$ olur.
4. $\mathfrak{p} = \aleph_2$ için dizinin uzunluğu $\omega_2$ olmalıdır. O zaman kofinalitesi $\omega_1$ olan $\alpha$ limitleri vardır. Onlar için madde 2'ye, uzunluğu $\omega_1$ olan azalan bir dizi için ihtiyacımız vardır. Madde 2'nin ispatı $C$'yi, her $C_n$ için bir tane olmak üzere sayılabilir sayıda sonlu parçadan birleştirir ve bu, sayılamaz sayıda küme için işlemez. Malliaris ve Shelah'ın teoremi başka yöntemler gerektirir.
:::

::: solution exr:itma-wait
1. @eq:itma-turn gereğince $(\beta, \gamma)$ görevi, $\beta \le \gamma$ ise $\gamma^2$ adım, $\beta > \gamma$ ise $\beta^2 + \beta - \gamma$ adım bekler. $n$ kenarı için birinci sayı en çok $(n - 1)^2$'dir. İkincisi $\beta = n - 1$ ve $\gamma = 0$ için en büyüktür. Bu yüzden en uzun bekleme, $(n - 1, 0)$ görevi için $(n - 1)^2 + (n - 1) = n (n - 1)$'dir.

   İlk $n^2$ sırada tam olarak $\beta, \gamma < n$ olan görevler ele alınır. Ortalama sıra $\frac{1}{2} (n^2 - 1)$, $\beta$'nın ortalaması $\frac{1}{2} (n - 1)$'dir. Bu yüzden ortalama bekleme şudur:
   $$ \tfrac{1}{2} (n^2 - 1) - \tfrac{1}{2} (n - 1) = \tfrac{1}{2} n (n - 1) , $$
   yani en uzun beklemenin yarısı. $n = 100$ için iki sayı $9900$ ve $4950$'dir. `examples/F9/martin` içindeki `LongestWait` fonksiyonu $(99, 0)$ görevi için $9900$ verir.
2. $d = \beta + \gamma$ olsun. $d$'nin köşegeninden önce $1 + 2 + \dots + d$ görev vardır. Bu yüzden sıra $\frac{1}{2} d (d + 1) + \beta$, bekleme ise $\frac{1}{2} d (d + 1)$'dir. Bekleme, $d = 198$ olan $(99, 99)$ için en büyüktür. Bu, $99 \cdot 199 = 19\,701$ adım verir.
:::

::: solution exr:itma-lean
```lean
import Mathlib.Data.Set.Finite.Range
import Mathlib.Data.Set.Finite.Lattice
import Mathlib.Data.List.Basic
import Mathlib.Order.Interval.Finset.Nat

/-- The branch of `x` in the binary tree: the set of its finite beginnings. -/
def branch (x : ℕ → Bool) : Set (List Bool) :=
  Set.range fun n => (List.range n).map x

theorem branch_infinite (x : ℕ → Bool) : (branch x).Infinite := by
  refine Set.infinite_range_of_injective fun m n h => ?_
  simpa using congrArg List.length h

theorem branch_inter_finite {x y : ℕ → Bool} (h : x ≠ y) :
    (branch x ∩ branch y).Finite := by
  obtain ⟨k, hk⟩ := Function.ne_iff.mp h
  refine ((Set.finite_Iic k).image fun n => (List.range n).map x).subset ?_
  rintro _ ⟨⟨n, rfl⟩, ⟨m, hm⟩⟩
  have hmn : m = n := by simpa using congrArg List.length hm
  subst hmn
  refine ⟨m, ?_, rfl⟩
  by_contra hn
  have hkm : k < m := not_le.mp hn
  exact hk ((List.map_inj_left.mp hm k (List.mem_range.mpr hkm)).symm)
```

`branch x` kümesi, @lem:itma-branches içindeki $A_x$ kümesidir. Birinci teorem onun sonsuz olduğunu söyler: uzunlukları farklı olan listeler farklıdır. İkincisi için $k$, $x$ ve $y$'nin farklı olduğu bir yer olsun. Her iki daldaki bir listenin bir $m$ uzunluğu vardır. $k < m$ ise iki liste $k$ yerinde farklıdır. Bu yüzden $m \le k$ olur ve böyle yalnızca sonlu sayıda liste vardır.
:::
