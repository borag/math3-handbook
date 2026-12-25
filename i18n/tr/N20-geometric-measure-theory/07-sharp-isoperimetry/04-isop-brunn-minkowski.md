---
title: Kümelerin toplamları
source: content/N20-geometric-measure-theory/07-sharp-isoperimetry/04-isop-brunn-minkowski.md
source_hash: "2fd7fdd5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içindeki $A$ ve $B$ kümeleri için $A + B = \{ a + b : a \in A, \ b \in B \}$ olsun. $E + B(0, r)$ kümesi, $E$'ye uzaklığı $r$'den küçük olan bütün noktaların kümesidir. Küçük $r$ için bu küme $E$'ye $r$ kalınlığında bir katman ekler, bu yüzden hacmi çevreyi bilir.

::: example ex:isop-sum (Bir kare ve bir disk)
$Q$ kapalı birim kare, $B$ de yarıçapı $r$ olan kapalı disk olsun. O zaman $Q + B$; $Q$'dan, kenarları $1$ ve $r$ olan dört dikdörtgenden ve diskin dört tane dörtte birinden oluşur, bkz. @fig:isop-sum. Böylece
$$ |Q + B| = 1 + 4r + \pi r^2 . $$ {#eq:isop-square-disc}
Birinci terim $Q$'nun alanı, $r$'nin katsayısı onun çevresi, son terim de $B$'nin alanıdır. Öte yandan $(|Q|^{1/2} + |B|^{1/2})^2 = 1 + 2 \sqrt\pi \, r + \pi r^2$ olur. $2 \sqrt\pi = 3.545 < 4$ olduğundan toplam bu sayıdan büyüktür. $4$ ve $3.545$ sayıları, alanı $1$ olan karenin ve diskin çevreleridir.
:::

::: figure fig:isop-sum {fig=n20-isop-sum width=0.95}
Birim kare ile yarıçapı $r = 0.4$ olan bir diskin toplamı. Dikdörtgenlerin toplam alanı $4r$'dir ve dört köşe, alanı $\pi r^2$ olan bir disk oluşturur.
:::

## Brunn ve Minkowski eşitsizliği

İki kompakt kümenin toplamı kompakttır, iki açık kümenin toplamı da açıktır. Ölçülebilir kümelerin toplamı ise ölçülebilir olmak zorunda değildir. Bu yüzden toplamı içeren ölçülebilir bir kümeden söz ederiz.

::: theorem thm:isop-brunn-minkowski (Brunn ve Minkowski)
$n \ge 1$ olsun, $A, B \subset \mathbb{R}^n$ ölçülebilir olsun ve boş olmasın, $C$ de $A + B \subset C$ olan ölçülebilir bir küme olsun. O zaman
$$ |C|^{1/n} \ge |A|^{1/n} + |B|^{1/n} . $$ {#eq:isop-brunn-minkowski}
:::

Buna **Brunn-Minkowski eşitsizliği** (Brunn-Minkowski inequality) denir. Boyut $1$ iken $|C| \ge |A| + |B|$ olduğunu söyler.

::: proof
*Adım 1: kutular.* $A$ ve $B$, eksenlere paralel kenarları $a_i$ ve $b_i$ olan açık kutular olsun. O zaman $A + B$, kenarları $a_i + b_i$ olan bir kutudur. @prop:lag-am-gm gereğince
$$ \frac{|A|^{1/n} + |B|^{1/n}}{|A + B|^{1/n}} = \prod_i \Big( \frac{a_i}{a_i + b_i} \Big)^{1/n} + \prod_i \Big( \frac{b_i}{a_i + b_i} \Big)^{1/n} \le \frac1n \sum_i \frac{a_i + b_i}{a_i + b_i} = 1 . $$

*Adım 2: ayrık açık kutuların sonlu birleşimleri.* $A$ ve $B$ içindeki kutuların toplam sayısı üzerinde tümevarım kullanırız. $A$'nın en az iki kutusu olduğunu varsayabiliriz. İki ayrık açık kutunun, bir $i$ koordinatında ayrık aralıkları vardır. Bu yüzden öyle bir $c$ sayısı vardır ki $A^+ = A \cap \{x_i > c\}$ ve $A^- = A \cap \{x_i < c\}$ boş değildir ve her birinin kutuları $A$'nınkilerden daha azdır. $\theta^\pm = \frac{|A^\pm|}{|A|}$ olsun, böylece $\theta^+ + \theta^- = 1$ olur. $B$'yi, aynı $\{x_i = c\}$ hiperdüzleminin iki yanındaki $B^+$ ve $B^-$ kümeleri $|B^\pm| = \theta^\pm |B|$ eşitliğini sağlayacak şekilde öteleriz. Bunların her birinin en çok $B$'ninki kadar kutusu vardır. $A^+ + B^+$ ve $A^- + B^-$ kümeleri $\{x_i = 2c\}$ hiperdüzleminin farklı yanlarında bulunur. Böylece tümevarımla
$$ |A + B| \ge \sum_\pm \big( |A^\pm|^{1/n} + |B^\pm|^{1/n} \big)^n = \sum_\pm \theta^\pm \big( |A|^{1/n} + |B|^{1/n} \big)^n = \big( |A|^{1/n} + |B|^{1/n} \big)^n . $$

*Adım 3: kompakt kümeler.* $A_j$, kenarı $2^{-j}$ olan ve kapanışları $A$ ile kesişen açık dyadik küplerin birleşimi olsun; $B_j$'yi de aynı şekilde tanımlayalım. O zaman $|A_j| \ge |A|$ ve $|B_j| \ge |B|$ olur. $A_j + B_j$'nin her noktasının $A + B$'nin bir noktasına uzaklığı her koordinatta en çok $2^{1-j}$'dir. $A + B$ kompakt kümesinin bu komşulukları azalarak ona iner, bu yüzden $\limsup_j |A_j + B_j| \le |A + B|$ olur. Şimdi Adım 2'yi kullanın.

*Adım 4: ölçülebilir kümeler.* Boş olmayan $A' \subset A$ ve $B' \subset B$ kompakt kümelerini alın. O zaman Adım 3 gereğince $|C|^{1/n} \ge |A'|^{1/n} + |B'|^{1/n}$ olur. $A'$ ve $B'$ üzerinden alınan supremum iddiayı verir.
:::

## Bir türev olarak izoperimetrik eşitsizlik

@thm:isop-inequality için ikinci bir ispat elde ederiz. $E$, sınırı $C^\infty$ sınıfından olan, boş olmayan, sınırlı bir açık küme olsun. @eq:isop-brunn-minkowski gereğince
$$ |E + B(0, r)| \ge \big( |E|^{1/n} + r \omega_n^{1/n} \big)^n \ge |E| + n r \, \omega_n^{1/n} |E|^{(n-1)/n} . $$ {#eq:isop-minkowski-lower}
Bir üst sınır için $F = \overline{E}$ ve $d(x) = d(x, F)$ olsun. Dış normal $\nu$, $\partial E$ kompakt kümesi üzerinde bir $C$ sabitiyle Lipschitz'dir. $d(x) = t > 0$ olan bir $x$ noktasının en yakın bir $y \in \partial E$ noktası vardır. $x - y$ vektörü $y$ noktasında $\partial E$'ye ortogonaldir ve $E$'nin dışını gösterir, bu yüzden $x = y + t \nu(y)$ olur. Dolayısıyla $\{d = t\}$, $\partial E$'nin Lipschitz sabiti $1 + Ct$ olan bir dönüşüm altındaki görüntüsünün içindedir. Böylece $\mathcal{H}^{n-1}(\{d = t\}) \le (1 + Ct)^{n-1} P(E)$ olur. @prop:arco-tubes gereğince
$$ |E + B(0, r)| \le |F| + \int_0^r \mathcal{H}^{n-1}(\{d = t\}) \, dt \le |E| + r (1 + Cr)^{n-1} P(E) . $$
Her iki sınırda $|E|$'yi çıkarın, $r$'ye bölün ve $r \to 0$ alın. Bu, $P(E) \ge n \omega_n^{1/n} |E|^{(n-1)/n}$ eşitsizliğini verir. $|E|$ ve $P(E)$ değerleri sonlu olan ölçülebilir bir $E$ kümesi için @cor:fper-smooth-sets içindeki kümeleri kullanın.

Bu ispat kısadır. Eşitliğin sağlandığı kümeler hakkında az şey söyler.

## Fonksiyonlar için bir biçim

$0 < \lambda < 1$ için $(1 - \lambda) A$ ve $\lambda B$ kümelerinin hacimleri $(1 - \lambda)^n |A|$ ve $\lambda^n |B|$'dir. Bu yüzden @eq:isop-brunn-minkowski, $|C|^{1/n} \ge (1 - \lambda) |A|^{1/n} + \lambda |B|^{1/n}$ eşitsizliğini, $(1 - \lambda) A + \lambda B$'yi içeren ölçülebilir bir $C$ kümesi için verir. Ortalamaların ağırlıklı eşitsizliği gereğince sağ taraf en az $|A|^{(1 - \lambda)/n} |B|^{\lambda/n}$'dir. Daha zayıf olan $|C| \ge |A|^{1 - \lambda} |B|^\lambda$ biçiminde boyut ortadan kalkmıştır. Bu biçimin fonksiyonlar için bir versiyonu vardır.

::: theorem thm:isop-prekopa-leindler (Prékopa ve Leindler)
$n \ge 1$ ve $0 < \lambda < 1$ olsun. $f, g, h \colon \mathbb{R}^n \to [0, \infty]$ ölçülebilir olsun ve şunu sağlasın:
$$ h \big( (1 - \lambda) x + \lambda y \big) \ge f(x)^{1 - \lambda} g(y)^\lambda \qquad \text{bütün noktalar için: } x, y \in \mathbb{R}^n , $$ {#eq:isop-pl-condition}
burada $0 \cdot \infty = 0$'dır. O zaman
$$ \int h \, dx \ge \Big( \int f \, dx \Big)^{1 - \lambda} \Big( \int g \, dx \Big)^\lambda . $$ {#eq:isop-prekopa-leindler}
:::

Buna **Prékopa-Leindler eşitsizliği** (Prékopa-Leindler inequality) denir. $1_A$, $1_B$ ve $1_C$ fonksiyonları $|C| \ge |A|^{1 - \lambda} |B|^\lambda$ eşitsizliğini geri verir.

::: proof
*Boyut 1.* Her yerde $f = 0$ ya da her yerde $g = 0$ ise sağ taraf $0$'dır. Aksi hâlde $f$ ve $g$ yerine $\min(f, m)$ ve $\min(g, m)$ koyun. Koşul yine sağlanır ve monoton yakınsaklık gereğince bu fonksiyonları ele almak yeterlidir. Şimdi $f$ ve $g$'yi supremumları olan $\alpha$ ve $\beta$'ya, $h$'yi de $\alpha^{1 - \lambda} \beta^\lambda$'ya bölün. Koşul ve iddia değişmez. Bu yüzden $\sup f = \sup g = 1$ olsun. $0 < t < 1$ için $\{f > t\}$ ve $\{g > t\}$ kümeleri boş değildir ve @eq:isop-pl-condition gereğince
$$ (1 - \lambda) \{f > t\} + \lambda \{g > t\} \subset \{h > t\} . $$
@thm:isop-brunn-minkowski teoremini boyut $1$ iken kullanır ve $t$ üzerinden integral alırız. Katmanlı pasta formülü şunu verir:
$$ \int h \ge \int_0^1 |\{h > t\}| \, dt \ge (1 - \lambda) \int f + \lambda \int g \ge \Big( \int f \Big)^{1 - \lambda} \Big( \int g \Big)^\lambda . $$

*Boyut $n \ge 2$.* $f$ ve $g$'yi sıfır ölçülü kümeler üzerinde değiştirerek daha küçük Borel fonksiyonlarına, $h$'yi de daha büyük bir Borel fonksiyonuna dönüştürürüz. Koşul yine sağlanır. $y \in \mathbb{R}^{n-1}$ ve $s \in \mathbb{R}$ olmak üzere $x = (y, s)$ yazalım. $f_1(y) = \int f(y, s) \, ds$ olsun; $g_1$ ve $h_1$'i de aynı şekilde tanımlayalım. Tonelli teoremi gereğince bunlar Borel fonksiyonlarıdır. $y = (1 - \lambda) y_0 + \lambda y_1$ olsun. $f(y_0, \cdot)$, $g(y_1, \cdot)$ ve $h(y, \cdot)$ fonksiyonları koşulu boyut $1$ iken sağlar, bu yüzden $h_1(y) \ge f_1(y_0)^{1 - \lambda} g_1(y_1)^\lambda$ olur. Bu, $f_1, g_1, h_1$ için $n - 1$ boyutundaki koşuldur ve tümevarım iddiayı verir.
:::

Bütün $\lambda$ değerleri için $f((1 - \lambda) x + \lambda y) \ge f(x)^{1 - \lambda} f(y)^\lambda$ olan bir $f \ge 0$ fonksiyonuna *log-içbükey* denir. Tümevarım adımı, log-içbükey bir fonksiyonun değişkenlerinin bazıları üzerinden integralinin, öbür değişkenlerin log-içbükey bir fonksiyonu olduğunu gösterir.

::: check chk:isop-brunn-minkowski
1. $A$ birim karesi ve aynı konumdaki, kenarı $b$ olan $B$ karesi için $|A + B|$'yi bulun. @eq:isop-brunn-minkowski ile karşılaştırın.
2. @thm:isop-brunn-minkowski içinde $A$ ve $B$ neden boş olmamalıdır?
3. İspatın Adım 2'si, $B \cap \{x_i > c\}$ kümesinin hacminin $B$'nin konumuna sürekli olarak bağlı olduğunu nerede kullanır?
:::
