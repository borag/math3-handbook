---
title: Genişleme
source: content/N20-geometric-measure-theory/02-lipschitz-functions/02-lipf-extension.md
source_hash: "063afc3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir fonksiyonu yalnızca bazı noktalarda biliyorsunuz ve eğimi için bir sınır biliyorsunuz. Öbür noktalardaki değerleri neler olabilir? Gerçek fonksiyonlar için bir en büyük ve bir en küçük cevap vardır ve her ikisinin de bir formülü vardır.

## Gerçek fonksiyonlar

::: theorem thm:lipf-mcshane (Gerçek Lipschitz fonksiyonlarının genişlemesi)
$X$, uzaklığı $d$ olan bir metrik uzay olsun, $A \subseteq X$ boş olmayan bir küme olsun ve $f \colon A \to \mathbb{R}$ fonksiyonunun sabiti $L \ge 0$ olsun. O zaman
$$ F^+(x) = \inf_{a \in A} \big( f(a) + L \, d(x, a) \big) , \qquad F^-(x) = \sup_{a \in A} \big( f(a) - L \, d(x, a) \big) $$ {#eq:lipf-mcshane}
fonksiyonları $X$ üzerinde $L$ sabitli gerçek fonksiyonlardır ve her ikisi de $A$ üzerinde $f$'ye eşittir. $X$ üzerinde $L$ sabitli olan ve $A$ üzerinde $F = f$ koşulunu sağlayan her $F$ fonksiyonu $F^- \le F \le F^+$ eşitsizliklerini sağlar.
:::

::: proof
Bir $a_0 \in A$ noktasını sabit tutalım. $a \in A$ ve $x \in X$ için $f(a) \ge f(a_0) - L \, d(a, a_0)$ ve $d(x, a) \ge d(a, a_0) - d(x, a_0)$ olur. Öyleyse $f(a) + L \, d(x, a) \ge f(a_0) - L \, d(x, a_0)$ olur. Sağ taraf $a$'ya bağlı değildir, bu yüzden $F^+(x)$ infimumu bir gerçek sayıdır.

Her $a$ için $x \mapsto f(a) + L \, d(x, a)$ fonksiyonunun sabiti, üçgen eşitsizliği gereğince $L$'dir. Öyleyse bütün $a$'lar için $F^+(x) \le f(a) + L \, d(x, a) \le f(a) + L \, d(y, a) + L \, d(x, y)$ olur. Sağda $a$ üzerinden infimum almak $F^+(x) \le F^+(y) + L \, d(x, y)$ verir. Aynısı $x$ ile $y$ yer değiştirdiğinde de geçerlidir.

$x \in A$ olsun. $a = x$ seçimi $F^+(x) \le f(x)$ verir. Bütün $a \in A$ için $f(a) + L \, d(x, a) \ge f(x)$ olması da öbür eşitsizliği verir. $F$, $L$ sabitli bir genişleme ise bütün $a$'lar için $F(x) \le F(a) + L \, d(x, a) = f(a) + L \, d(x, a)$ olur, bu yüzden $F \le F^+$ olur.

$F^-$ hakkındaki önermeler, $-f$ fonksiyonu için $F^+$ hakkındaki önermelerden çıkar.
:::

Aynı sabite sahip bir genişlemeye $f$'nin **McShane genişlemesi** (McShane extension) denir. $F^-(x) \le s \le F^+(x)$ koşulunu sağlayan her $s$ sayısı, böyle bir genişlemenin $x$'teki değeridir: teoremi, $x$'teki $s$ değeri eklenmiş verilere uygulayın.

::: example ex:lipf-three-points (Doğrunun üç noktası)
$A = \{0, 1, 3\}$ olsun ve değerler $0$, $1$, $0$ olsun. Noktalar arasındaki eğimler $1$, $-\frac12$ ve $0$'dır, bu yüzden $\operatorname{Lip}(f) = 1$ olur. $L = 1$ ile $F^+(x) = \min \big( |x|, \; 1 + |x - 1|, \; |x - 3| \big)$ elde ederiz. $[0, 1]$ üzerinde iki genişleme eşittir, çünkü verilerin eğimi orada $1$'dir. $[1, 3]$ üzerinde en büyük genişleme $1$ eğimiyle, $x = \frac32$ noktasındaki $\frac32$ değerine kadar çıkmayı sürdürür, sonra iner. En küçük genişleme $x = \frac52$ noktasında $-\frac12$ değerine iner. $x = 2$ noktasında $0$ ile $1$ arasındaki, uçlar dahil, her sayı mümkündür. @fig:lipf-mcshane her ikisini gösterir.
:::

::: figure fig:lipf-mcshane {fig=n20-lipf-mcshane width=0.8}
@ex:lipf-three-points içindeki veriler (noktalar), $1$ sabitli en büyük genişleme $F^+$ (üst çizgi) ve en küçük genişleme $F^-$ (alt çizgi). $1$ sabitli her genişlemenin grafiği boyalı bölgede yatar.
:::

## Bir Öklid uzayına dönüşümler

Şimdi $f \colon A \to \mathbb{R}^N$ olsun. Her koordinatı genişletebilirsiniz. $f$'nin sabiti $L$ ise her koordinatınki de $L$'dir ve genişletilmiş $F$ dönüşümü $|F(x) - F(y)| \le \Big( \sum_{i=1}^{N} L^2 d(x, y)^2 \Big)^{1/2} = \sqrt N \, L \, d(x, y)$ koşulunu sağlar. Sabit büyümüştür ve bu, kestirimin değil yöntemin kusurudur.

::: example ex:lipf-coordinates (Koordinatlar bir çarpan kaybettirir)
$e_1$ ve $e_2$ birim vektörleriyle $A = \{0, e_1, e_2\} \subset \mathbb{R}^2$ olsun ve $f(a) = a$ olsun. $f_1$ ve $f_2$ koordinatlarının sabiti $1$'dir. En büyük genişlemeleri şunlardır:
$$ F_1^+(x) = \min \big( |x|, \, 1 + |x - e_1|, \, |x - e_2| \big) , \qquad F_2^+(x) = \min \big( |x|, \, |x - e_1|, \, 1 + |x - e_2| \big) . $$
$|x| \le \frac12$ için $|x - e_i| \ge \frac12 \ge |x|$ olur, bu yüzden her ikisi de $|x|$'e eşittir. $(F_1^+, F_2^+)$ dönüşümü orada $x$'i $(|x|, |x|)$ noktasına gönderir ve sabiti $\sqrt2$'dir. Düzlemin özdeşlik dönüşümü ise $1$ sabitli bir genişlemedir.
:::

Sabiti korumak için koordinatları birlikte seçmeliyiz. Yeni bir $x$ noktası için, bütün $a \in A$ için $|y - f(a)| \le L|x - a|$ olan bir $y \in \mathbb{R}^N$, yani kapalı yuvarların ortak bir noktasını ararız. $a$ noktaları etrafındaki, $L$ çarpanı farkıyla aynı yarıçaplı yuvarların ortak noktası $x$ vardır.

::: lemma lem:lipf-balls (Birlikte hareket eden yuvarlar)
Sonlu ya da sonsuz, boş olmayan bir $I$ kümesinin $i$ indisleri için $x_i \in \mathbb{R}^n$, $y_i \in \mathbb{R}^N$ ve $r_i \ge 0$ olsun. Şunu varsayalım:
$$ |y_i - y_j| \le |x_i - x_j| \qquad \text{her indis için: } i, j \in I . $$ {#eq:lipf-balls}
$\overline{B}(x_i, r_i)$ kapalı yuvarlarının ortak bir noktası varsa $\overline{B}(y_i, r_i)$ kapalı yuvarlarının da ortak bir noktası vardır.
:::

::: proof
*Sonlu $I$.* $x_i$ noktalarını, $0$ ilk yuvarların ortak bir noktası olacak şekilde kaydıralım. O zaman bütün $i$'ler için $|x_i| \le r_i$ olur.

En az bir $i$ için $x_i = 0$ ise $y = y_i$ alalım. O zaman bütün $j$'ler için $|y - y_j| \le |x_i - x_j| = |x_j| \le r_j$ olur.

Bütün $x_i \ne 0$ ise şu fonksiyonu ele alalım:
$$ M(y) = \max_{i \in I} \frac{|y - y_i|}{|x_i|} , \qquad y \in \mathbb{R}^N . $$ {#eq:lipf-ball-function}
Bu fonksiyon süreklidir ve $|y| \to \infty$ için sonsuza ıraksar, bu yüzden bir en küçük $\lambda$ değeri vardır. $y_i$ noktalarını, minimum $y = 0$ noktasında olacak şekilde kaydıralım. $\lambda \le 1$ olduğunu gösterelim. O zaman bütün $i$'ler için $|0 - y_i| \le \lambda |x_i| \le r_i$ olur ve $0$, ikinci yuvarların ortak bir noktasıdır.

$J$, $|y_i| = \lambda |x_i|$ olan indislerin kümesi olsun. $y_i$, $i \in J$, noktalarının dışbükey örtüsü $H$, $0$'ı içerir. Bunu görmek için tersini varsayalım ve $v$, kompakt dışbükey $H$ kümesinin $0$'a en yakın noktası olsun. O zaman $i \in J$ için $\langle v, y_i \rangle \ge |v|^2 > 0$ olur. Küçük $t > 0$ için, $i \in J$ olduğunda $|tv - y_i|^2 = |y_i|^2 - 2t \langle v, y_i \rangle + t^2 |v|^2 < |y_i|^2$ olur. Öbür indisler için $|tv - y_i| < \lambda |x_i|$ hâlâ geçerlidir. Öyleyse $M(tv) < \lambda$ olur ve bu olanaksızdır.

Buna göre $t_i \ge 0$ ve $\sum_{i \in J} t_i = 1$ olmak üzere $0 = \sum_{i \in J} t_i y_i$ olur. $i, j \in J$ için varsayım şunu verir:
$$ 2 \langle y_i, y_j \rangle = |y_i|^2 + |y_j|^2 - |y_i - y_j|^2 \ge \lambda^2 |x_i|^2 + \lambda^2 |x_j|^2 - |x_i - x_j|^2 = (\lambda^2 - 1) \big( |x_i|^2 + |x_j|^2 \big) + 2 \langle x_i, x_j \rangle . $$
$t_i t_j$ ile çarpalım ve $i, j \in J$ üzerinden toplayalım:
$$ 0 = 2 \Big| \sum_{i \in J} t_i y_i \Big|^2 \ge 2 (\lambda^2 - 1) \sum_{i \in J} t_i |x_i|^2 + 2 \Big| \sum_{i \in J} t_i x_i \Big|^2 \ge 2 (\lambda^2 - 1) \sum_{i \in J} t_i |x_i|^2 . $$ {#eq:lipf-balls-sum}
Son toplam pozitiftir, bu yüzden $\lambda^2 \le 1$ olur.

*Sonsuz $I$.* $\overline{B}(y_i, r_i)$ yuvarları kompakttır ve ilk kısım gereğince bunların sonlu sayıdaki her seçiminin ortak bir noktası vardır. Öyleyse hepsinin ortak bir noktası vardır.
:::

İspat, uzaklıkları $\langle y_i, y_j \rangle$ sayılarına dönüştürmek için iç çarpımı kullanır. Başka normlar için lemma geçerli olmayabilir. @exr:lipf-maxnorm alıştırmasında, $x_i$ noktalarının düzleminde maksimum normu ile bir karşı örnek vardır.

::: theorem thm:lipf-kirszbraun (Aynı sabitle genişleme)
$A \subseteq \mathbb{R}^n$ herhangi bir küme olsun ve $f \colon A \to \mathbb{R}^N$ dönüşümünün sabiti, $\mathbb{R}^n$ ve $\mathbb{R}^N$ uzaylarının Öklid normlarına göre $L \ge 0$ olsun. O zaman öyle bir $F \colon \mathbb{R}^n \to \mathbb{R}^N$ dönüşümü vardır ki sabiti $L$'dir ve $A$ üzerinde $F = f$ olur.
:::

::: proof
$A$ boşsa $F = 0$ alalım. $L = 0$ ise $f$ sabittir, $F$ de öyle alınır. Diğer durumlarda $f$ yerine $\frac1L f$ koyalım ve $L = 1$ varsayalım.

*Bir nokta.* $x \notin A$ olsun. $\overline{B}(a, |x - a|)$, $a \in A$, yuvarlarının ortak noktası $x$ vardır. @lem:lipf-balls gereğince öyle bir $y$ noktası vardır ki bütün $a \in A$ için $|y - f(a)| \le |x - a|$ olur. $x$'teki $y$ değeriyle $f$ dönüşümünün $A \cup \{x\}$ üzerindeki sabiti $1$'dir.

*Yoğun bir küme.* $x_1, x_2, \dots$, $\mathbb{R}^n$ uzayının rasyonel koordinatlı noktaları olsun. Bunları birbiri ardınca ekleriz ve $A$'da olanları atlarız. Bu, $A' = A \cup \{x_1, x_2, \dots\}$ üzerinde $1$ sabitli bir dönüşüm verir, çünkü her nokta çifti sonlu sayıda adımdan sonra tanım kümesindedir.

*Bütün noktalar.* $x \in \mathbb{R}^n$ olsun ve $z_k \in A'$ noktaları $x$'e yakınsasın. O zaman $|F(z_k) - F(z_l)| \le |z_k - z_l|$ olur, bu yüzden $F(z_k)$ dizisinin bir limiti vardır. Limit böyle her dizi için aynıdır, çünkü iki dizi karıştırılabilir. Bu limite $F(x)$ diyelim. $x \in A'$ için bu, eski değerdir. $|F(x) - F(y)| \le |x - y|$ eşitsizliği, $A'$ üzerindeki aynı eşitsizliğin limiti olarak geçerlidir.
:::

Bu teoreme **Kirszbraun teoremi** (Kirszbraun's theorem) denir.

::: example ex:lipf-triangle (Merkezin görüntüsü)
$x_1, x_2, x_3$, merkezi $0$'ın her birine uzaklığı $1$ olan bir eşkenar üçgenin köşeleri olsun. Kenarlarının uzunluğu $\sqrt3 = 1.732\ldots$ olur. $y_1 = (0, 0)$, $y_2 = (1.5, \, 0)$ ve $y_3 = (0, \, 0.8)$ olsun; uzaklıklar $1.5$, $0.8$ ve $1.7$'dir. $x_i \mapsto y_i$ dönüşümünün $1$'den küçük bir sabiti vardır, bu yüzden $1$ sabitiyle genişler.

$0$ nereye gidebilir? $y_i$ noktaları etrafındaki birim disklerin her ortak noktasına izin vardır. İspat, en uzun kenarın orta noktası olan $(0.75, \, 0.4)$ noktasını seçer. Bu noktanın üç noktanın hepsine uzaklığı $\lambda = 0.85$'tir. @fig:lipf-balls diskleri gösterir.
:::

::: figure fig:lipf-balls {fig=n20-lipf-balls width=0.95}
(a) Bir eşkenar üçgenin köşeleri etrafında, ortak bir noktası, yani üçgenin merkezi olan üç birim disk. (b) Merkezler birbirine yaklaşmıştır. Disklerin hâlâ ortak bir noktası vardır: ispattaki $(0.75, \, 0.4)$ noktasıyla birlikte boyalı bölge.
:::

::: check chk:lipf-extension
1. @thm:lipf-mcshane ispatı, $A$'nın boş olmadığını nerede kullanır?
2. $f$, $\mathbb{R}$ üzerinde $1$ sabitli bir fonksiyonun $A = \{0, 1\}$ kümesine kısıtlaması olsun ve $f(0) = 0$, $f(1) = 1$ olsun. Hangi $x$'ler için $1$ sabitli genişleme biriciktir?
3. @lem:lipf-balls içinde bütün $i$ ve $j$'ler için $y_i = y_j$ olsun. Hangi ortak noktayı hemen görürsünüz?
:::
