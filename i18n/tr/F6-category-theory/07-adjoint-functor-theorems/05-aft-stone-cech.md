---
title: Stone-Čech kompaktlaştırması
source: content/F6-category-theory/07-adjoint-functor-theorems/05-aft-stone-cech.md
source_hash: "8d1c8988"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6, Stone-Čech kompaktlaştırması $\beta X$'i, $X$'in $[0, 1]^J$ küpündeki kapanışı olarak kurdu (@prop:adj-stone-cech). Bu kısım, onun varlığını küp kullanmadan @thm:aft-general ile ispatlar. Girdiler, Tychonoff teoremi ve belirli büyüklükte yoğun bir alt kümesi olan bir Hausdorff uzayının büyüklüğüne konan bir sınırdır.

## Kompakt Hausdorff uzayları tamdır

$\mathsf{CHaus}$, $\mathsf{Top}$'un kompakt [[hausdorff-space|Hausdorff uzaylarından]] oluşan tam alt kategorisi olsun; içerme funktörü de $I \colon \mathsf{CHaus} \to \mathsf{Top}$ olsun.

::: proposition prop:aft-compact-complete (Kompakt Hausdorff uzaylarının limitleri)
$\mathsf{CHaus}$ kategorisi tamdır ve $I$ limitleri korur.
:::

::: proof
$(K_i)_{i \in J}$, kompakt Hausdorff uzaylarından oluşan bir aile olsun. Çarpım uzayı $\prod_i K_i$, Tychonoff teoremi gereğince kompakttır (@thm:tych-tychonoff). Ayrıca Hausdorff'tur. $y \ne z$ olan iki nokta bir $i$ için farklıdır. $U$ ve $V$, $K_i$ içinde $y_i$ ile $z_i$'nin ayrık açık komşulukları ise $\pi_i^{-1}(U)$ ve $\pi_i^{-1}(V)$, $y$ ile $z$'nin ayrık açık komşuluklarıdır. Bu uzay $\mathsf{Top}$ içinde bir çarpımdır (@thm:lim-top), dolayısıyla tam alt kategori $\mathsf{CHaus}$ içinde de bir çarpımdır.

$f, g \colon K \to L$, kompakt Hausdorff uzayları arasında sürekli dönüşümler olsun. Bunların $\mathsf{Top}$ içindeki eşitleyicisi, alt uzay topolojisiyle $E = \{ x \in K : f(x) = g(x) \}$ kümesidir. Bu küme, $\{ (y, y) : y \in L \}$ köşegeninin, $x \mapsto (f(x), g(x))$ ile verilen ve $L \times L$ içine giden sürekli dönüşüm altındaki ters görüntüsüdür. $L$ Hausdorff olduğu için köşegen kapalıdır, dolayısıyla $E$, $K$ içinde kapalıdır. O zaman $E$, @thm:tcpt-closed-subset gereğince kompakttır ve $K$'nin bir alt uzayı olarak Hausdorff'tur. Yani $E$, $\mathsf{CHaus}$ içinde bir eşitleyicidir.

@thm:lim-products-equalizers gereğince $\mathsf{CHaus}$ tamdır ve her limit, $\mathsf{Top}$ içindekilerle aynı olan çarpımlardan ve eşitleyicilerden kurulur. Dolayısıyla $I$ limitleri korur.
:::

::: lean prop:aft-compact-complete
:::

Hausdorff koşulu iki yerde kullanılır: kapalı köşegen için ve daha sonra büyüklük sınırı için. Hausdorff olmayan kompakt uzayların da Tychonoff teoremi gereğince aynı çarpımları vardır, ama Hausdorff olmayan bir uzaya giden iki dönüşümün eşitleyicisi kapalı olmak zorunda değildir.

## Büyüklük sınırı

@fig:aft-stone-cech içindeki resim, çözüm kümesini veren iki olguyu gösterir. Kompakt bir Hausdorff uzayına giden bir dönüşüm, görüntüsünün kapanışından geçerek çarpanlarına ayrılır. Yoğun bir $D$ kümesi olan bir Hausdorff uzayı, $D$'den çok büyük değildir.

::: figure fig:aft-stone-cech {fig=f6-aft-stone-cech width=0.95}
Kompakt bir Hausdorff uzayında yoğun görüntüsü olan bir uzay ve büyüklüğüne konan sınır. Sol: kompakt bir Hausdorff uzayına giden sürekli bir $f \colon X \to K$ dönüşümü, $f(X)$'in kapanışı $K'$ üzerinden çarpanlarına ayrılır; $K'$ kompakt ve Hausdorff'tur ve $f(X)$ onda yoğundur. Sağ: $K'$ neden çok büyük değildir? Yoğun bir $D$ kümesi olan bir Hausdorff uzayının $y$ ve $z$ noktalarının ayrık açık $U$ ve $V$ komşulukları vardır ve $U \cap D$ ile $V \cap D$ izleri bu noktaları birbirinden ayırır. Bu yüzden $y \mapsto \{U \cap D : U \text{ şu noktayı içeren bir açık küme: } y\}$ fonksiyonu birebirdir ve uzayın en çok $2^{2^{|D|}}$ noktası vardır. Program, en çok $4$ noktalı her topolojiyi ve her yoğun $D$ kümesini alır. Uzay Hausdorff olduğunda fonksiyonun birebir olduğunu kontrol eder; birebir olmadığı uzaylar arasında Sierpiński uzayını ve $2$ noktalı aşikâr uzayı bulur.
:::

::: lemma lem:aft-dense-bound (Bir Hausdorff uzayının büyüklüğü)
$Y$, [[dense-subset|yoğun alt kümesi]] $D$ olan bir Hausdorff uzayı olsun. O zaman $|Y| \le 2^{2^{|D|}}$ olur.
:::

::: proof
$y \in Y$ için $\tau(y) = \{ U \cap D : U \text{ açık}, \ y \in U \}$ olsun; bu, $D$'nin alt kümelerinden oluşan bir kümedir. Yani $\tau$ bir $Y \to \mathcal{P}(\mathcal{P}(D))$ fonksiyonudur ve $\tau$'nun birebir olduğunu göstermek yeterlidir.

$y \ne z$ olsun ve $U \ni y$ ile $V \ni z$ ayrık açık kümeler olsun. O zaman $U \cap D \in \tau(y)$ olur. $U \cap D \in \tau(z)$ olduğunu varsayalım; yani $z$'yi içeren bir $W$ açık kümesi için $U \cap D = W \cap D$ olsun. $W \cap V$ açık kümesi $z$'yi içerir, bu yüzden yoğun $D$ kümesiyle bir $d$ noktasında kesişir. O zaman $d \in W \cap D = U \cap D$ olur, yani $d \in U \cap V$ olur ve bu küme boştur. Demek ki $U \cap D \notin \tau(z)$ ve $\tau(y) \ne \tau(z)$.
:::

::: lean lem:aft-dense-bound
:::

Hausdorff koşulu gereklidir. Herhangi büyüklükte aşikâr bir $Y$ uzayında her $y \in Y$ için $\{y\}$ yoğun bir alt kümedir ve $\tau$ sabittir. @fig:aft-stone-cech içindeki resmin arkasındaki program, bu türden en küçük başarısızlıkları bulur: $2$ noktalı aşikâr uzay ve açık kümeleri $\varnothing$, $\{1\}$, $\{0, 1\}$ olan, $D = \{1\}$ alınan Sierpiński uzayı $\{0, 1\}$.

## Kompaktlaştırma

::: proposition prop:aft-stone-cech (Genel teoremle Stone-Čech kompaktlaştırması)
$I \colon \mathsf{CHaus} \to \mathsf{Top}$ içermesinin bir sol eşleniği $\beta$ vardır.
:::

::: proof
@prop:aft-compact-complete gereğince $\mathsf{CHaus}$ tamdır ve $I$ limitleri korur. $X$ bir uzay olsun, $\kappa = 2^{2^{|X|}}$ olsun ve $M$, $|M| = \kappa$ olan bir küme olsun. $\Sigma$, alttaki kümesi $M$'nin bir alt kümesi olan bir $K$ kompakt Hausdorff uzayı ile sürekli bir $f \colon X \to K$ dönüşümünden oluşan $(K, f)$ ikililerinin kümesi olsun. $A \subseteq M$ üzerindeki bir topoloji $\mathcal{P}(A)$'nın bir alt kümesidir, dolayısıyla $\Sigma$ bir kümedir.

$g \colon X \to L$, kompakt bir Hausdorff uzayına giden sürekli bir dönüşüm olsun. $L'$, $g(X)$'in $L$ içindeki kapanışı olsun. $L'$, @thm:tcpt-closed-subset gereğince kompakttır ve alt uzay olarak Hausdorff'tur; $g(X)$ da $L'$ içinde yoğundur. @lem:aft-dense-bound gereğince $|L'| \le 2^{2^{|g(X)|}} \le \kappa$ olur. $L'$ uzayının topolojisini bir $\beta'$ birebir örten fonksiyonuyla $M$'nin bir alt kümesine taşıyın; sonuç $K$ olsun ve $f = \beta' \circ g$ olsun. O zaman $(K, f) \in \Sigma$ olur ve $g$, önce $f$'yi, sonra $K \to L'$ homeomorfizmasını, sonra da $L' \to L$ içermesini uygulamaktır. Yani $\Sigma$, $X$ noktasında bir çözüm kümesidir ve @thm:aft-general bir sol eşlenik verir.
:::

::: lean prop:aft-stone-cech
:::

@thm:adj-unique gereğince bu $\beta X$, $X$'ten gelen dönüşümleri koruyan tek bir homeomorfizma farkıyla @prop:adj-stone-cech içindeki uzaydır. İki ispat farklı araçlar kullanır. Bölüm 6'daki ispat $[0, 1]$ aralığına ve ona giden dönüşümlere ihtiyaç duyar ve somut bir model verir. Buradaki ispat yalnızca Tychonoff teoremine ve @lem:aft-dense-bound sonucuna ihtiyaç duyar; aralık hiç görünmez. @sec:aft-special kısmı, özel eşlenik funktör teoremiyle üçüncü bir ispat verir; orada aralık bir koayırıcı olarak geri döner.

Üç örnek, $\eta_X \colon X \to \beta X$ biriminin ne yaptığını gösterir.

1. $X$ kompakt Hausdorff ise $I$ tam olduğu için $X$'in birim morfizması, $X$'ten $I$'ya giden evrensel bir oktur. O zaman @thm:adj-unique gereğince $\eta_X$ bir homeomorfizmadır.
2. $X$ [[completely-regular-space|tam regüler]] ise, örneğin bir metrik uzay ise, $\eta_X$ yoğun bir alt uzaya gömmedir. Bu, G1, Bölüm 9'daki kompaktlaştırmadır.
3. $X$ iki noktalı aşikâr bir uzay ise, $X$'ten bir Hausdorff uzayına giden her sürekli dönüşüm sabittir. Yani $\beta X$ tek bir noktadır.

::: check chk:aft-stone-cech
1. Hausdorff olmayan bir kompakt uzay verin ve ona giden, eşitleyicisi kapalı olmayan iki sürekli dönüşüm bulun.
2. $X = \mathbb{N}$ ayrık topolojiyle verilsin. @lem:aft-dense-bound, $|\beta \mathbb{N}|$ için hangi sınırı verir?
3. $X$ Sierpiński uzayı olsun. $\beta X$'i açıklayın.
:::
