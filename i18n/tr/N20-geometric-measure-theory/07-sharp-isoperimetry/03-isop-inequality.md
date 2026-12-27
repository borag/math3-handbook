---
title: Teorem
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/03-isop-inequality.md
source_hash: "98b2eb59"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gromov, kümeden yuvara giden bir dönüşüme ve diverjans teoremine ihtiyaç duyan bir ispat buldu. Bu dönüşüm, Knothe'nin 1957'de dışbükey cisimler için kullandığı dönüşümdür [@knothe1957]. [@fusco2015] kaynağındaki Kısım 5.1, başka bir dönüşüm kullanan bir varyant verir.

Fikir şudur. $T$, $E$'yi birim yuvara bütün hacimler aynı sayıyla çarpılacak şekilde götürsün: $\det DT = \frac{\omega_n}{|E|}$. $DT$'nin üçgensel olduğunu ve köşegen elemanlarının pozitif olduğunu varsayalım. Diverjans bu elemanların toplamı, determinant ise çarpımıdır. Bu yüzden ortalamalar eşitsizliği $\operatorname{div} T \ge n (\det DT)^{1/n}$ verir. $|T| \le 1$ olduğundan diverjans teoremi şunu verir:
$$ P(E) \ge \int_{\partial^*E} T \cdot \nu_E \, d\mathcal{H}^{n-1} = \int_E \operatorname{div} T \, dx \ge n \Big( \frac{\omega_n}{|E|} \Big)^{1/n} |E| = n \omega_n^{1/n} |E|^{(n-1)/n} . $$ {#eq:isop-formal}
Ortadaki adım bir boşluktur: bir kümenin üçgensel dönüşümü sürekli olmak zorunda değildir. Kümelerin yerine $C^1$ sınıfından fonksiyonlar kullanacağız ve sonda kümelere geri döneceğiz.

## Üçgensel dönüşüm

::: definition def:isop-knothe (Knothe dönüşümü)
$f$, $\mathbb{R}^n$ üzerinde bir olasılık yoğunluğu olsun ve $f_k(x_1, \dots, x_k)$ onun $x_{k+1}, \dots, x_n$ değişkenleri üzerinden integrali olsun. Böylece $f_n = f$ olur ve $f_0 = 1$ alırız. $f_{k-1} > 0$ olan yerde şöyle tanımlayalım:
$$ S_k(x) = \frac{1}{f_{k-1}(x_1, \dots, x_{k-1})} \int_{-\infty}^{x_k} f_k(x_1, \dots, x_{k-1}, s) \, ds , \qquad S_f = (S_1, \dots, S_n) . $$ {#eq:isop-knothe}
$g$ ikinci bir yoğunluk ise, $\{f > 0\}$ üzerinde $S_g \circ T = S_f$ koşulunu sağlayan $T$ dönüşümüne, böyle tek bir dönüşüm varsa, $f$'den $g$'ye **Knothe dönüşümü** (Knothe map) denir.
:::

$S_k$ sayısı yalnızca $x_1, \dots, x_k$'ye bağlıdır. Bu sayı, $x_1, \dots, x_{k-1}$'in sabit olduğu doğru üzerindeki kütlenin $x_k$'nin solunda kalan kısmının oranıdır.

::: lemma lem:isop-knothe (Küpe giden dönüşüm)
$f \in C_c^1(\mathbb{R}^n)$, $f \ge 0$ ve $\int f = 1$ olsun; $\Omega = \{f > 0\}$ olsun. O zaman $S_f \colon \Omega \to (0, 1)^n$ dönüşümü $C^1$ sınıfındandır. Türevi, köşegen elemanları pozitif olan bir alt üçgensel matristir ve $\det DS_f = f$ olur. $\Omega$ dışbükey ise $S_f$, $(0, 1)^n$ üzerine birebir örten bir dönüşümdür ve tersi $C^1$ sınıfındandır.
:::

::: proof
İntegral işareti altında türev alabiliriz, bu yüzden $f_k \in C_c^1(\mathbb{R}^k)$ olur. $x \in \Omega$ için $f$ fonksiyonu $x$'in yakınında pozitiftir, bu yüzden $f_k(x_1, \dots, x_k) > 0$ olur. Dolayısıyla $S_k$, $\Omega$ üzerinde $C^1$ sınıfındandır. $s \mapsto f_k(x_1, \dots, x_{k-1}, s)$ fonksiyonunun integrali $f_{k-1}(x_1, \dots, x_{k-1})$'dir ve bu fonksiyon $x_k$'nin yakınında pozitiftir. Bu yüzden $0 < S_k < 1$ olur. $\partial_k S_k = \frac{f_k}{f_{k-1}} > 0$ ve $j > k$ için $\partial_j S_k = 0$ elde ederiz. Köşegen elemanlarının çarpımı $\frac{f_n}{f_0} = f$'dir.

$\Omega$ dışbükey olsun. $\{f_k > 0\}$ kümesi, $\Omega$'nın ilk $k$ koordinata izdüşümüdür, bu yüzden açık ve dışbükeydir. $q \in (0, 1)^n$ noktasını sabit tutalım ve $f_{k-1}(x_1, \dots, x_{k-1}) > 0$ olacak şekilde $x_1, \dots, x_{k-1}$'in bulunduğunu varsayalım. $f_k(x_1, \dots, x_{k-1}, s) > 0$ olan $s$ sayıları bir açık aralık oluşturur ve $S_k$ bu aralıkta $0$'dan $1$'e kesin olarak artar. Bu yüzden aralıktaki tek bir $x_k$, $q_k$ değerini verir. $n$ adım sonra $S_f(x) = q$ olan biricik $x \in \Omega$ noktasını elde ederiz. Ters dönüşüm, @thm:bder-inverse-function gereğince $C^1$ sınıfındandır.
:::

::: example ex:isop-knothe (Bir üçgenden bir kareye)
$\Omega = \{0 < y < x < 1\}$ üçgeni üzerinde $f = 2$ ve başka yerlerde $f = 0$ olsun. O zaman $(0, 1)$ üzerinde $f_1(x) = 2x$ olur. Bu yüzden $S_1 = \int_0^x 2s \, ds = x^2$ ve $S_2 = \frac{1}{2x} \int_0^y 2 \, ds = \frac yx$ olur. Birim karenin düzgün yoğunluğuna giden Knothe dönüşümü şudur:
$$ T(x, y) = \Big( x^2, \ \frac yx \Big) , \qquad DT = \begin{pmatrix} 2x & 0 \\ -y/x^2 & 1/x \end{pmatrix} , \qquad \det DT = 2 . $$ {#eq:isop-triangle-map}
Tersi $(p, q) \mapsto (\sqrt p, q \sqrt p)$ dönüşümüdür. $2x + \frac1x$ diverjansı en az $2\sqrt2 = 2 (\det DT)^{1/2}$'dir ve eşitlik yalnızca $x = \frac{1}{\sqrt2}$ için vardır. $0$ köşesinde dönüşümün limiti yoktur: $0 < c < 1$ olmak üzere $(x, cx)$ noktaları $(x^2, c)$'ye gider, bu yüzden $(0, c)$'ye yaklaşırlar. @fig:isop-knothe ile gösterildiği gibi, karenin sol kenarının tamamı bu köşeye aittir. Dönüşüm sınırlıdır, türevi ise sınırlı değildir.
:::

::: figure fig:isop-knothe {fig=n20-isop-knothe width=0.95}
@ex:isop-knothe içindeki Knothe dönüşümü. (a) Üçgendeki eğriler: düşey doğru parçaları ve köşeden çıkan ışınlar. (b) Bunların görüntüleri, karedeki bir ızgaranın doğrularıdır. (a) içindeki bütün hücrelerin alanı aynıdır.
:::

Sıçramaları olan kümeler için dönüşümün kendisi de sıçrar. $E = ((0, 1] \times (0, 1)) \cup ((1, 2) \times (0, 2))$ olsun ve yoğunluk sabit olsun. $x$ üzerindeki kesitin uzunluğu $x \le 1$ için $1$, $x > 1$ için $2$'dir. Bu yüzden solda $S_2 = y$, sağda $S_2 = \frac y2$ olur ve $S_f$, iki parçanın arasındaki doğru parçası üzerinde sürekli değildir.

## Fonksiyonlar için eşitsizlik

Sıradaki önermede yuvarın yerinde açık dışbükey bir $K$ kümesi vardır. Kısım 7.8 onu yuvarlardan başka kümeler için kullanır. $h_K(y) = \sup_{x \in K} x \cdot y$, $K$'nin *destek fonksiyonu* olsun. Birim yuvar için bu fonksiyon $|y|$'dir.

::: proposition prop:isop-functions (Fonksiyonlar için bir eşitsizlik)
$K \subset \mathbb{R}^n$ açık, sınırlı ve dışbükey olsun ve $0 \in K$ olsun. $u \in C_c^1(\mathbb{R}^n)$, $u \ge 0$ olsun ve $p = \frac{n}{n-1}$ olsun. O zaman
$$ n |K|^{1/n} \, \lVert u \rVert_p \le \int_{\mathbb{R}^n} h_K(-\nabla u) \, dx . $$ {#eq:isop-functions}
:::

::: proof
$c > 0$ olmak üzere $cu$ alırsak her iki taraf $c$ ile çarpılır; $u = 0$ için de iddia doğrudur. Bu yüzden $\int u^p = 1$ olsun.

*Adım 1: yoğunluklar.* $p > 1$ olduğundan $f = u^p$ fonksiyonu $C_c^1(\mathbb{R}^n)$ içindedir ve $\int f = 1$ olur. $\Omega = \{u > 0\}$ olsun. $0 < \delta < 1$ olsun. $\{g > 0\} = K$ ve $g \le \frac{1 + \delta}{|K|}$ olan bir $g \in C_c^1(\mathbb{R}^n)$ yoğunluğu kurarız. $K_1 \subset K_2 \subset \cdots$, birleşimi $K$ olan kompakt kümeler olsun; $\zeta_j \in C_c^\infty(K)$ fonksiyonları $0 \le \zeta_j \le 1$ koşulunu ve $K_j$ üzerinde $\zeta_j = 1$ koşulunu sağlasın. $\sum_j c_j = 1$ ve $\sum_j c_j \sup |\nabla \zeta_j| < \infty$ olacak şekilde $c_j > 0$ alalım. O zaman $G = \sum_j c_j \zeta_j$ fonksiyonu $C^1$ sınıfındandır, $0 \le G \le 1$ olur ve $G > 0$ ancak ve ancak $K$ üzerinde geçerlidir. $c_1$'i $1$'e yakın ve $|K_1|$'i $|K|$'ye yakın seçeriz, öyle ki $\int G \ge c_1 |K_1| \ge \frac{|K|}{1 + \delta}$ olsun. $g = G / \int G$ olsun.

*Adım 2: dönüşüm.* @lem:isop-knothe gereğince $T = S_g^{-1} \circ S_f \colon \Omega \to K$ Knothe dönüşümü $C^1$ sınıfındandır. Türevi, köşegenleri pozitif olan alt üçgensel matrislerin çarpımıdır, bu yüzden o da bu biçimdedir. $S_g \circ T = S_f$ eşitliğinden $g(T) \det DT = f$ elde ederiz. Dolayısıyla
$$ \det DT \ge \frac{|K|}{1 + \delta} \, u^p , \qquad \operatorname{div} T \ge n (\det DT)^{1/n} \ge n \Big( \frac{|K|}{1 + \delta} \Big)^{1/n} u^{p/n} . $$ {#eq:isop-divergence-bound}
Burada @prop:lag-am-gm, $n$ köşegen elemanı için kullanılır.

*Adım 3: integral.* $\varepsilon > 0$ olsun. $0$ ile genişletilen $(u - \varepsilon)^+ \, T$ vektör alanı Lipschitz'dir. Desteği $\{u \ge \varepsilon\} \subset \Omega$ kompakt kümesinin içindedir. Bu yüzden diverjansının integrali $0$'dır ve
$$ \int (u - \varepsilon)^+ \operatorname{div} T \, dx = \int_{\{u > \varepsilon\}} T \cdot (-\nabla u) \, dx \le \int h_K(-\nabla u) \, dx , $$
çünkü $T(x) \in K$ ve $h_K \ge 0$ olur. @eq:isop-divergence-bound kestirimini yerine koyar ve $\varepsilon \to 0$ alırız. $1 + \frac pn = p$ olduğundan monoton yakınsaklık şunu verir:
$$ n \Big( \frac{|K|}{1 + \delta} \Big)^{1/n} \int u^p \, dx \le \int h_K(-\nabla u) \, dx . $$
$\delta \to 0$ alalım.
:::

::: theorem thm:isop-inequality (İzoperimetrik eşitsizlik)
$E \subset \mathbb{R}^n$ ölçülebilir olsun ve $|E| < \infty$ olsun. O zaman
$$ P(E) \ge n \omega_n^{1/n} \, |E|^{(n-1)/n} . $$ {#eq:isop-inequality}
Bir yuvar için eşitlik vardır.
:::

::: proof
$P(E) < \infty$ olduğunu varsayabiliriz. @cor:fper-smooth-sets için verilen ispat, değerleri $[0, 1]$ içinde olan ve $\int |w_j - 1_E| \to 0$ ile $\limsup_j \int |\nabla w_j| \le P(E)$ koşullarını sağlayan $w_j \in C_c^\infty(\mathbb{R}^n)$ fonksiyonlarını verir. $K$ birim yuvarı için @eq:isop-functions eşitsizliği $n \omega_n^{1/n} \lVert w_j \rVert_p \le \int |\nabla w_j|$ der. Bir alt dizi için hemen her yerde $w_j \to 1_E$ olur. Bu yüzden Fatou lemması gereğince $n \omega_n^{1/n} |E|^{1/p} \le P(E)$ olur. Yarıçapı $r$ olan bir yuvar için her iki taraf $n \omega_n r^{n-1}$'dir.
:::

Buna **keskin izoperimetrik eşitsizlik** (sharp isoperimetric inequality) denir. *Keskin*, daha büyük bir sabitin mümkün olmadığı anlamına gelir.

## Eşitliği sağlayan kümeler

::: theorem thm:isop-equality (Yalnızca yuvarlar)
$E \subset \mathbb{R}^n$ ölçülebilir olsun, $0 < |E| < \infty$ olsun ve @eq:isop-inequality içinde eşitlik bulunsun. O zaman $|E \Delta B| = 0$ olan bir $B$ yuvarı vardır.
:::

Fikir De Giorgi'ye aittir: simetrizasyon $E$'yi daha iyi yapamaz, bu yüzden @thm:isop-steiner içindeki eşitlik durumu her yönde geçerlidir. @fig:isop-equality, kesitleri bir yönde doğru olan ama yine de en iyi olmayan bir kümeyi gösterir.

::: figure fig:isop-equality {fig=n20-isop-equality width=0.95}
(a) Düşey kirişleri ve bunların orta noktalarıyla birim disk. (b) Kirişleri aynı uzunlukta olan, ama orta noktaları $y = 0.35 \sin 2x$ eğrisi üzerinde bulunan bir küme. Alanlar eşittir ve ikinci kümenin çevresi daha büyüktür.
:::

::: proof
*Adım 1: aralıklar.* $E^s$, $E$'nin bir yöndeki simetrizasyonu olsun. @thm:isop-steiner ve $E^s$ için @eq:isop-inequality gereğince $P(E^s) \le P(E) \le P(E^s)$ olur. Bu yüzden her yönde $E$'nin hemen hemen her kesiti, bir sıfır kümesi farkıyla, bir aralıktır.

*Adım 2: dışbükeylik.* $E$ bir Borel kümesi olsun ve $0 < s < 1$ sayısını sabit tutalım. Şunu iddia ediyoruz:
$$ (1 - s) x + s y \in E \qquad \text{hemen hemen her çift için: } (x, y) \in E \times E . $$ {#eq:isop-almost-convex}
$M$, $E \times E$ içindeki çiftlerden bunun yanlış olduğu çiftlerin kümesi olsun. Kutupsal koordinatlarda (@thm:cvar-polar) $y = x + \rho \theta$ yazar ve Tonelli teoremini kullanırız. Her $\theta$ yönü için şunu göstermek yeter: bu yöndeki hemen hemen her doğru üzerinde, $M$'ye ait olan $(a, b) \in \mathbb{R}^2$ çiftlerinin kümesi bir sıfır kümesidir. Doğru üzerindeki kesit, bir sıfır kümesi farkıyla, bir $J$ aralığı olsun. O zaman kesitin noktalarından oluşan hemen hemen her çift $J \times J$ içindedir, bu yüzden $(1 - s) a + s b \in J$ olur. Bu noktanın $J \setminus E$ sıfır kümesinde olduğu çiftler bir sıfır kümesi oluşturur. Bu, @eq:isop-almost-convex iddiasını ispatlar.

Şimdi $x_0, y_0$, $E$'nin yoğunluğu $1$ olan noktaları olsun ve $c = (1 - s) x_0 + s y_0$ olsun. $h, k \in B(0, r)$ için şöyle alalım:
$$ x = x_0 + h - s k , \qquad y = y_0 + h + (1 - s) k , \qquad \text{yani} \quad (1 - s) x + s y = c + h . $$
$(h, k) \mapsto (x - x_0, y - y_0)$ doğrusal dönüşümünün determinantı $1$'dir. Bu yüzden $c + h \notin E$ olan hemen hemen her $(h, k)$ çifti için $x \notin E$ veya $y \notin E$ olur. Sabit $k$ için $x \notin E$ olan $h$'lerin ölçüsü en çok $|B(x_0, 2r) \setminus E| = o(r^n)$'dir ve aynısı $y$ için de geçerlidir. Bu yüzden
$$ |B(c, r) \setminus E| \cdot |B(0, r)| \le o(r^n) \cdot |B(0, r)| , $$
ve $c$, yoğunluğu $1$ olan bir noktadır. Dolayısıyla $E^{(1)}$ dışbükeydir ve @thm:ldiff-density gereğince $|E \Delta E^{(1)}| = 0$ olur.

Ölçüsü pozitif olan bir dışbükey küme bir hiperdüzlemin içinde kalmaz, bu yüzden iç noktaları vardır. $K$, $E^{(1)}$'in içi olsun. $B(q, r) \subset K$ ise, $\lambda > 1$ için $K$'nin kapanışı $q + \lambda (K - q)$ içindedir. Bu yüzden $|\partial K| = 0$ ve $|E \Delta K| = 0$ olur. $K$ kümesi sınırlıdır: $B(q, r)$ ile ve bir $x$ noktasıyla birlikte bunların dışbükey örtüsünü de içerir ve bu örtünün hacmi en az $\frac{\omega_{n-1}}{n} r^{n-1} |x - q|$'dur.

*Adım 3: her yönde bir simetri.* $e_n$ yönünü alalım. Sınırlı, açık ve dışbükey bir $D \subset \mathbb{R}^{n-1}$ kümesi ve $D$ üzerinde $a < b$ fonksiyonları vardır, öyle ki
$$ K = \{ (z, t) : z \in D, \ a(z) < t < b(z) \} , $$ {#eq:isop-two-functions}
burada $a$ dışbükey, $b$ içbükeydir. Bu fonksiyonlar sınırlıdır. $|a| \le m$ olan dışbükey bir fonksiyonun eğimi, $\partial D$'ye uzaklığı $r$'den büyük olan noktalarda en çok $\frac{2m}{r}$'dir, çünkü bir kirişi $r$ uzunluğu kadar uzatabiliriz. Bu yüzden $a$ ve $b$ yerel Lipschitz'dir. $D$ üzerinde $v = b - a$ ve başka yerlerde $v = 0$ olsun.

$D'$, kapanışı kompakt ve $D$'nin içinde olan açık dışbükey bir küme olsun. Orada $a$ ve $b$ Lipschitz'dir ve iki grafiğin her birinin yakınında @exr:fper-graph sonucunu kullanabiliriz. Şimdi $D'$ artarak $D$'ye gitsin. $P(K; D \times \mathbb{R}) = \int_D \big( \sqrt{1 + |\nabla a|^2} + \sqrt{1 + |\nabla b|^2} \big) \, dz$ elde ederiz. @lem:isop-sections gereğince her açık $W \supset \partial D$ için $P(K; W \times \mathbb{R}) \ge |Dv|(\partial D)$ olur. Bu $W$ kümeleri azalarak $\partial D$'ye giderse $P(K; \partial D \times \mathbb{R}) \ge |Dv|(\partial D)$ elde ederiz. Lemmanın 2. maddesi $K^s$ için bir sınır verir. $\partial D$ sınırı bir sıfır kümesidir ve $D$ üzerinde $Dv$ ölçüsünün yoğunluğu $\nabla v$'dir. Bu yüzden
$$ P(K^s) \le \int_D \sqrt{4 + |\nabla v|^2} \, dz + |Dv|(\partial D) . $$
$P(K^s) = P(K)$ olduğundan şunu buluruz:
$$ \int_D \Big( \sqrt{1 + |\nabla a|^2} + \sqrt{1 + |\nabla b|^2} - \sqrt{4 + |\nabla b - \nabla a|^2} \Big) \, dz \le 0 . $$ {#eq:isop-strict}
$(1, -\nabla a)$ ve $(1, \nabla b)$ vektörlerinin toplamı $(2, \nabla b - \nabla a)$'dır. Bu yüzden üçgen eşitsizliği gereğince integrali alınan fonksiyon en az $0$'dır. Bu fonksiyon yalnızca vektörler paralelse, yani $-\nabla a = \nabla b$ ise $0$ olur. Dolayısıyla $D$ üzerinde hemen her yerde $\nabla(a + b) = 0$ olur. @prop:esb-constant gereğince $a + b$ bir $2c$ sabitidir ve $K$, $\{t = c\}$ hiperdüzlemine göre simetriktir.

*Adım 4: bir yuvar.* Her $\theta$ yönü için $K$ kümesi, $\theta$'ya ortogonal bir hiperdüzleme göre simetriktir. Bu hiperdüzlem $K$'nin kütle merkezini içerir. Kütle merkezini $0$'a koyarız. Böylece $0$'dan geçen bir hiperdüzleme göre her yansıma $K$'yi kendisine götürür. $|x| = |y|$ ve $x \ne y$ ise, normali $x - y$ olan yansıma $x$'i $y$'ye götürür (@prop:orth-householder-target). Bu yüzden $K$ kümesi $x$ ile birlikte yarıçapı $|x|$ olan kürenin tamamını ve dışbükeylik gereğince bu kürenin sınırladığı yuvarı içerir. Bu özelliği taşıyan açık ve sınırlı bir küme, bir $B(0, r)$ açık yuvarıdır.
:::

::: check chk:isop-inequality
1. Yarıçapı $r$ olan bir $E$ yuvarı ve $T(x) = \frac xr$ dönüşümü için @eq:isop-formal içindeki hangi eşitsizlik bir eşitliktir?
2. Birim karenin düzgün yoğunluğu için ve bu kare üzerindeki $f(x, y) = 4xy$ yoğunluğu için $S_f$'yi hesaplayın.
3. @thm:isop-equality için verilen ispat neden çevresi en küçük olan bir küme kullanmaz?
:::
