---
title: Koalan formülü
source: content/N20-geometric-measure-theory/03-area-coarea/06-arco-coarea.md
source_hash: "24a3e578"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$, $\mathbb{R}^n$'yi daha küçük $k$ boyutlu bir uzaya götürsün. $f^{-1}(y)$ *dilimleri* $\mathbb{R}^n$'yi doldurur ve genel olarak boyutları $n - k$'dir. $f(x) = (x_1, \dots, x_k)$ izdüşümü için Fubini teoremi, $A$'nın hacminin, dilimlerinin ölçülerinin integrali olduğunu söyler. $f$ herhangi bir Lipschitz dönüşümü ise dilimler eğridir ve $f$'nin hızlı değiştiği yerde birbirine yakın durur. Jacobi determinantı dilimlerin bu yoğunluğunu ölçer.

## Ölçülebilir bir kümenin dilimleri

::: lemma lem:arco-slices (Hemen hemen bütün dilimler ölçülebilirdir)
$1 \le k \le n$ olsun, $f \colon \mathbb{R}^n \to \mathbb{R}^k$ Lipschitz olsun ve $A \subset \mathbb{R}^n$ Lebesgue ölçülebilir olsun.

1. $|A| = 0$ ise hemen her $y \in \mathbb{R}^k$ için $\mathcal{H}^{n-k}(A \cap f^{-1}(y)) = 0$ olur.
2. Hemen her $y$ için $A \cap f^{-1}(y)$ kümesi $\mathcal{H}^{n-k}$-ölçülebilirdir.
3. $y \mapsto \mathcal{H}^{n-k}(A \cap f^{-1}(y))$ fonksiyonu $\mathbb{R}^k$ üzerinde Lebesgue ölçülebilirdir.
:::

::: proof
@thm:arco-eilenberg, $s = n$ alındığında Madde 1'i verir, çünkü $\mathcal{H}^n(A) = |A|$.

*Kompakt kümeler.* $A = K$ kompakt olsun. Bütün dilimler kompakttır, bu da Madde 2'dir. $\delta > 0$ için $h_\delta(y)$, $\omega_{n-k} 2^{-(n-k)} \sum_i (\operatorname{diam} W_i)^{n-k}$ toplamının, $K \cap f^{-1}(y)$'nin çapları en çok $\delta$ olan boş olmayan *açık* $W_i$ kümeleriyle yapılan sayılabilir örtüleri üzerinden infimumu olsun. Her $U$ kümesi, çapı $\operatorname{diam} U$'ya istediğimiz kadar yakın olan açık kümelerin içinde kalır. Buna göre dilimler üzerinde $\mathcal{H}^{n-k}_\delta \le h_\delta$ ve $h_{2\delta} \le \mathcal{H}^{n-k}_\delta$ olur ve $h_\delta(y)$, $\delta \to 0$ için artarak $\mathcal{H}^{n-k}(K \cap f^{-1}(y))$'ye yakınsar.

$\{h_\delta < t\}$ kümesi açıktır. Gerçekten, $h_\delta(y) < t$ olsun ve $W$, $K \cap f^{-1}(y)$'nin toplamı $t$'den küçük olan bir örtüsündeki kümelerin birleşimi olsun. $y$'ye yakın bütün $y'$ için $K \cap f^{-1}(y') \subset W$ olduğunu iddia ediyoruz. Böyle değilse $f(x_j) = y_j$ olacak şekilde $y_j \to y$ ve $x_j \in K \setminus W$ vardır. $x_j$'lerin bir $x$ yığılma noktası kompakt $K \setminus W$ kümesinde bulunur ve $f(x) = y$ olur, bu bir çelişkidir. Demek ki $h_\delta$ bir Borel fonksiyonudur, limit de öyledir.

*Ölçülebilir kümeler.* $K_1 \subset K_2 \subset \dots$ kompakt kümeler ve $|Z| = 0$ olmak üzere $A = K_1 \cup K_2 \cup \dots \cup Z$ yazalım. Madde 1 gereğince hemen her $y$ için $Z$'nin diliminin ölçüsü $0$'dır. Bu $y$'ler için $A$'nın dilimi ölçülebilirdir ve ölçüsü, $K_j$'lerin dilimlerinin ölçülerinin limitidir.
:::

## Determinantlar için bir formül

::: lemma lem:arco-split (Çekirdeği ayırma)
$1 \le k < n$ olsun ve $L \colon \mathbb{R}^n \to \mathbb{R}^k$ ile $P \colon \mathbb{R}^n \to \mathbb{R}^{n-k}$ doğrusal olsun. $M = (L, P) \colon \mathbb{R}^n \to \mathbb{R}^k \times \mathbb{R}^{n-k}$ dönüşümünün tersinir olduğunu varsayalım. $w \in \mathbb{R}^{n-k}$ için $G_0(w) = M^{-1}(0, w)$ olsun. O zaman şu eşitlik geçerlidir:
$$ J_L = J_{G_0} \, |\det M| . $$ {#eq:arco-split}
:::

::: proof
$Q = (Q_1, Q_2)$, $Q_2$'nin $n - k$ sütunu $\ker L$'nin bir tabanı olacak şekilde bir ortogonal matris olsun. O zaman $L Q_2 = 0$ olur ve şunlar geçerlidir:
$$ M Q = \begin{pmatrix} L Q_1 & 0 \\ P Q_1 & P Q_2 \end{pmatrix} , \qquad |\det M| = |\det L Q_1| \, |\det P Q_2| . $$
$L L^{\mathsf T} = (LQ)(LQ)^{\mathsf T} = (L Q_1)(L Q_1)^{\mathsf T}$ olduğundan $J_L = |\det L Q_1|$ olur. $x = G_0(w)$ vektörü, $\ker L$'nin $Px = w$ koşulunu sağlayan elemanıdır. Buna göre $G_0 = Q_2 (P Q_2)^{-1}$ olur. $Q_2$'nin sütunları ortonormaldir, dolayısıyla $J_{G_0} = |\det P Q_2|^{-1}$ olur.
:::

İspat, $m \ge N$ için $J_L$'nin ne anlama geldiğini gösterir. $L Q_1$ matrisi, $L$ dönüşümünün çekirdeğinin ortogonal tümleyeni üzerindeki hâlidir ve $J_L$ onun hacim çarpanıdır.

## Teorem

::: theorem thm:arco-coarea (Koalan formülü)
$1 \le k \le n$ olsun, $f \colon \mathbb{R}^n \to \mathbb{R}^k$ Lipschitz olsun ve $A \subset \mathbb{R}^n$ Lebesgue ölçülebilir olsun. O zaman şu eşitlik geçerlidir:
$$ \int_A Jf(x) \, dx = \int_{\mathbb{R}^k} \mathcal{H}^{n-k} \big( A \cap f^{-1}(y) \big) \, dy . $$ {#eq:arco-coarea}
:::

Buna **koalan formülü** (coarea formula) denir. $k = n$ için her iki taraf da $m = N = n$ alındığında alan formülünün taraflarıdır, çünkü $\mathcal{H}^n$, $\mathbb{R}^n$ üzerinde Lebesgue ölçüsüdür. Bu yüzden $k < n$ olduğunu varsayıyoruz.

::: proof
Sağ tarafa $\mu(A)$ diyelim. @lem:arco-slices gereğince her iki taraf da ayrık ölçülebilir kümeler üzerinde sayılabilir toplamsaldır ve $|A| = 0$ ise her ikisi de $0$'dır. Bu yüzden $f$'nin $A$'nın her noktasında türevlenebilir olduğunu varsayabiliriz. Ayrıca $\{Jf > 0\}$ ve $\{Jf = 0\}$ kümelerini birbiri ardına ele alabilir ve her birini sayılabilir sayıda parçaya bölebiliriz.

*Adım 1: $A$ üzerinde $Jf > 0$.* $x \in A$ için $Df(x)$'in $k$ satırı doğrusal bağımsızdır. Bunları $n - k$ birim vektörle bir tabana tamamlayabiliriz. Demek ki $\mathbb{R}^n$'nin, koordinatlarından $n - k$ tanesi üzerine öyle bir $P$ izdüşümü vardır ki $(Df(x), P)$ tersinirdir. Böyle $P$'ler sonlu sayıdadır ve bunlardan birinin bütün $x \in A$ için işe yaradığını varsayabiliriz. Şu dönüşüm
$$ h \colon \mathbb{R}^n \to \mathbb{R}^k \times \mathbb{R}^{n-k} , \qquad h(x) = (f(x), Px) , $$ {#eq:arco-straighten}
Lipschitz'dir ve $x \in A$ için $Dh(x)$ tersinirdir. @lem:lipf-linearization gereğince $A$'yı daha da bölebiliriz, öyle ki $h$, $A$ üzerinde birebir ve $h(A) \to A$ ters dönüşümü Lipschitz olur. @thm:lipf-kirszbraun gereğince ters dönüşümün bir $G \colon \mathbb{R}^n \to \mathbb{R}^n$ Lipschitz genişlemesi vardır. $C = h(A)$ olsun; bu, ölçülebilir bir kümedir.

$h$ dönüşümü dilimleri düzleştirir (@fig:arco-coarea eğri olanları gösterir). Bir $x \in A$ noktası için $f(x) = y$ olması, ancak ve ancak en az bir $w$ için $h(x) = (y, w)$ ise doğrudur. $C_y = \{ w : (y, w) \in C \}$ ve $G_y(w) = G(y, w)$ ile bu şöyle yazılır:
$$ A \cap f^{-1}(y) = G_y(C_y) , \qquad G_y \text{ şu küme üzerinde birebirdir: } C_y . $$
Tonelli teoremi gereğince $C_y$ hemen her $y$ için ölçülebilirdir (@thm:fub-complete). $G_y \colon \mathbb{R}^{n-k} \to \mathbb{R}^n$ için alan formülü şunu verir:
$$ \mathcal{H}^{n-k}(A \cap f^{-1}(y)) = \int_{C_y} JG_y(w) \, dw . $$ {#eq:arco-slice-area}

$JG_y$'yi hesaplayalım. $G \circ h$ ve $x \mapsto x$ Lipschitz dönüşümleri $A$ üzerinde eşittir, bu yüzden $A$'nın hemen her noktasında aynı türeve sahiptirler (@exr:lipf-level). $G$'nin türevlenebilir olmadığı $z \in C$ noktalarının kümesinin ölçüsü $0$'dır, bu kümenin $G$ altındaki görüntüsünün ölçüsü de öyledir. Zincir kuralı gereğince hemen her $x \in A$ için $DG(h(x)) \, Dh(x) = I$ olur. $h$ sıfır ölçülü kümeleri sıfır ölçülü kümelere götürdüğünden, hemen her $z = (y, w) \in C$ için ve $x = G(z)$ ile şunlar geçerlidir:
$$ DG(z) = Dh(x)^{-1} = (Df(x), P)^{-1} , \qquad JG_y(w) = \frac{Jf(x)}{Jh(x)} , $$
burada ikinci formül @lem:arco-split ile elde edilir. Tonelli teoremi gereğince bu, hemen her $y$ için, hemen her $w \in C_y$ noktasında geçerlidir. @eq:arco-slice-area eşitliğinin $y$ üzerinden integralini alır, sonra $A$ üzerinde birebir olan $h$ dönüşümü için @cor:arco-change sonucunu kullanırız:
$$ \mu(A) = \int_C \frac{Jf(G(z))}{Jh(G(z))} \, dz = \int_A \frac{Jf(x)}{Jh(x)} \, Jh(x) \, dx = \int_A Jf \, dx . $$

*Adım 2: $A$ üzerinde $Jf = 0$.* $\mu(A) = 0$ olduğunu göstermeliyiz ve $|A| < \infty$ olduğunu varsayabiliriz. $L$, $f$'nin bir sabiti, $B$, $\mathbb{R}^k$'nin kapalı birim yuvarı ve $0 < \varepsilon \le 1$ olsun. $k$ tane yeni $w$ değişkeni ekleyelim ve şöyle tanımlayalım:
$$ F \colon \mathbb{R}^n \times \mathbb{R}^k \to \mathbb{R}^k , \qquad F(x, w) = f(x) + \varepsilon w . $$ {#eq:arco-new-variables}
O zaman $DF \, DF^{\mathsf T} = Df \, Df^{\mathsf T} + \varepsilon^2 I$ olur. En küçük özdeğer $\varepsilon^2$'dir, diğerleri ise en çok $L^2 + 1$'dir. Buna göre $A \times B$ üzerinde $0 < JF \le \varepsilon \, (L^2 + 1)^{(k-1)/2}$ olur. Adım 1, bu küme üzerinde $F$'ye uygulanır. $S_y = (A \times B) \cap F^{-1}(y)$ ve $c = (L^2 + 1)^{(k-1)/2}$ ile şunu elde ederiz:
$$ \int_{\mathbb{R}^k} \mathcal{H}^n(S_y) \, dy = \int_{A \times B} JF \le \varepsilon \, c \, \omega_k \, |A| . $$ {#eq:arco-small-slices}
Şimdi $y$'yi sabit tutalım ve Eilenberg eşitsizliğini $S_y$, $n$ boyutu ve sabiti $1$ olan $(x, w) \mapsto w$ izdüşümü için kullanalım. $S_y$'nin $w \in B$ üzerindeki dilimi $\{ x \in A : f(x) = y - \varepsilon w \} \times \{w\}$ kümesidir. $\varphi(y) = \mathcal{H}^{n-k}(A \cap f^{-1}(y))$ ve $c_1 = \frac{\omega_{n-k} \omega_k}{\omega_n}$ ile şunu elde ederiz:
$$ \int_B \varphi(y - \varepsilon w) \, dw \le c_1 \, \mathcal{H}^n(S_y) $$
ve bu her $y$ için geçerlidir. Sol taraf sıradan bir integraldir, çünkü $\varphi$ Lebesgue ölçülebilirdir. $y$ üzerinden integral alalım. Her $w$ için $\varphi(y - \varepsilon w)$'nin $y$ üzerinden integrali $\mu(A)$'dır. Buna göre Tonelli teoremi ve @eq:arco-small-slices birlikte $\omega_k \, \mu(A) \le c_1 \, \varepsilon \, c \, \omega_k \, |A|$ eşitsizliğini verir. $\varepsilon \to 0$ için $\mu(A) = 0$ elde ederiz.
:::

::: figure fig:arco-coarea {fig=n20-arco-coarea width=0.95}
$u(x, y) = (x^2 - 1)^2 + y^2$ fonksiyonunun düzey çizgileri. (a) $\frac14$, $1$ ve $4$ düzeyleri. (b) Aynı $t$'ler için $t$ ile $t + \frac1{10}$ düzeyleri arasındaki şeritler. Şerit, $|Du|$'nun küçük olduğu yerde geniş, $|Du|$'nun büyük olduğu yerde incedir. Bir noktadaki genişliği yaklaşık $\frac{1}{10 |Du|}$'dur, bu yüzden $|Du|$'nun şerit üzerindeki integrali yaklaşık olarak $\frac{1}{10}$ çarpı çizginin uzunluğudur.
:::

## Değişken değiştirme

::: corollary cor:arco-coarea-change (Dilimler üzerinden integral)
$1 \le k \le n$ olsun ve $f \colon \mathbb{R}^n \to \mathbb{R}^k$ Lipschitz olsun. $g \colon \mathbb{R}^n \to [0, \infty]$ Lebesgue ölçülebilir olsun. O zaman hemen her $y$ için $g$'nin $f^{-1}(y)$'ye kısıtlaması $\mathcal{H}^{n-k}$-ölçülebilirdir, integrali $y$'nin ölçülebilir bir fonksiyonudur ve şu eşitlik geçerlidir:
$$ \int_{\mathbb{R}^n} g \, Jf \, dx = \int_{\mathbb{R}^k} \Big( \int_{f^{-1}(y)} g \, d\mathcal{H}^{n-k} \Big) dy . $$ {#eq:arco-coarea-change}
$g$ gerçek değerli ve ölçülebilir ise ve $g \, Jf$ integrallenebilir ise, hemen her $y$ için $g$'nin $f^{-1}(y)$'ye kısıtlaması $\mathcal{H}^{n-k}$-integrallenebilirdir ve formül geçerlidir.
:::

::: proof
$c_j > 0$ ve ölçülebilir $A_j$ kümeleriyle $g = \sum_j c_j 1_{A_j}$ yazalım. @lem:arco-slices gereğince öyle bir sıfır ölçülü küme vardır ki bunun dışındaki bütün $y$'ler ve bütün $j$'ler için $A_j$'nin dilimleri ölçülebilirdir. $A_j$ için yazılan @eq:arco-coarea eşitliğini $c_j$ ile çarpın, toplayın ve monoton yakınsaklığı kullanın. $g \, Jf$ integrallenebilir ise birinci kısmı $g^+$ ve $g^-$'ye uygulayın. Hemen her $y$ için içteki integrallerin her ikisi de sonludur ve çıkarma yapabiliriz.
:::

İstisna olan $y$ noktalarında hiçbir şey söylenmez. Dilim üzerindeki integral var olmayabilir ve sürekli bir $g$ için bile bir dilimin ölçüsü sonsuz olabilir. İkinci kısım integrallenebilir her $g$'yi kapsar, çünkü $Jf$, @eq:arco-jacobian-bound gereğince sınırlıdır.

::: example ex:arco-line-distance (Bir doğruya uzaklık)
$\mathbb{R}^3$'te $f(x) = \sqrt{x_1^2 + x_2^2}$, yani $x_3$ eksenine uzaklık olsun. Bu fonksiyonun sabiti $1$'dir ve eksenin dışında $|Df| = 1$ olur. $f^{-1}(r)$, $r > 0$, düzey kümesi $r$ yarıçaplı bir silindirdir. Bir $g \ge 0$ fonksiyonu için koalan formülü şunu verir:
$$ \int_{\mathbb{R}^3} g \, dx = \int_0^\infty \Big( \int_{f = r} g \, d\mathcal{H}^2 \Big) dr . $$
$\{ f \le a , \ 0 \le x_3 \le h \}$ parçası için içteki alanlar $2 \pi r h$'dir ve hacim $\int_0^a 2\pi r h \, dr = \pi a^2 h$ olur.
:::

::: check chk:arco-coarea
1. $f(x) = (x_1, \dots, x_k)$ için hangi teoremi elde edersiniz?
2. Hangi $f \colon \mathbb{R}^n \to \mathbb{R}$ için @eq:arco-coarea eşitliğinin sağ tarafı her $A$ için $0$'a eşittir?
3. Adım 2, Eilenberg eşitsizliğini $\mathbb{R}^{n+k}$ içinde kullanır. On kat büyük bir sabit de yeterli olur muydu?
:::
