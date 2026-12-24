---
title: "Çözümler"
source: content/G12-lie-groups/08-maximal-tori/solutions.md
source_hash: "2d4f2d34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mtor-opening
1. Evet. $u$'ya dik bir eksen çevresinde $180^\circ$'lik dönme $u$'yu $-u$'ya götürür. $-u$ çevresinde $\theta$ kadar dönme, $u$ çevresinde $-\theta$ kadar dönmedir.
2. Her iki açı da $180^\circ$'dir.
3. İki açının yerleri değiştirilebilir ve her iki işaret aynı anda değiştirilebilir. Bunların çarpımı ve birim dönüşümle birlikte bunlar $4$ değişikliktir. @pit:mtor-even, bir açı çifti için, tek bir işaretin değişemeyeceğini gösterir.
:::

::: answer chk:mtor-tori
1. $(e^i, e^{2i})$ için $x_1 = \frac{1}{2\pi}$ ve $x_2 = \frac{2}{2\pi}$'dir. Demek ki $2x_1 - x_2 = 0$'dır ve bu bir üreteç değildir. $e^i$ için $x_1 = \frac{1}{2\pi}$ sayısı irrasyoneldir, dolayısıyla bu bir üreteçtir.
2. $i\mathfrak{t}$, $a$ gerçek olmak üzere $\operatorname{diag}(a, -a)$'lardan oluşur. $X_*(T)$ bunlardan $a \in \mathbb{Z}$ olanlardan oluşur. $X^*(T)$, $\theta_1$ $a$ fonksiyonu olmak üzere, $m \in \mathbb{Z}$ olan $m\theta_1$'lerden oluşur.
3. Sonlu bir grupta tek simit $\{e\}$'dir. Bir $T$ simidinde tek maksimal simit $T$'dir.
:::

::: answer chk:mtor-weyl-group
1. O zaman $T = G = N(T)$'dir, dolayısıyla $W$ aşikârdır.
2. Maksimal simit $T = SO(2)$'dir. Normaldir, dolayısıyla $N(T) = O(2)$'dir ve $W$'nin iki elemanı vardır. Bir yansıma $T$'ye $t \mapsto t^{-1}$ ile etki eder.
3. Örneğin determinantı $1$ olan $\begin{pmatrix} 0 & 1 & 0 \\ -1 & 0 & 0 \\ 0 & 0 & 1 \end{pmatrix}$.
:::

::: answer chk:mtor-conjugacy
1. $2 + 2 = 4$.
2. $s$ bu dönme olsun. $q(gT, t) = s$ ise $t = g^{-1}sg \in T$'nin mertebesi $2$'dir. Demek ki $t = s$'dir ve $g$, $s$ ile değişmelidir. @ex:mtor-weyl-su2 ve @ex:mtor-centralizer-so3 gereğince $g \in N(T)$'dir. Demek ki $(T, s)$ ve $(nT, s)$ olmak üzere iki ters görüntü vardır. $\operatorname{Ad}(s^{-1})$ dönüşümü, boyutu $2$ olan $\mathfrak{m}$ üzerinde $-1$'dir. Demek ki determinant $(-2)^2 = 4$'tür.
3. Skaler matrisler merkezdedir. Tersine, merkezdeki bir matris köşegen simittedir, dolayısıyla $\operatorname{diag}(a, b)$'dir. Ayrıca, özvektörleri $(1, 1)$ ve $(1, -1)$ olan üniter matrislerin simidindedir. O zaman $(a, b)$, $(1, 1)$'in bir katıdır, dolayısıyla $a = b$'dir.
:::

::: answer chk:mtor-centralizers
1. $S$ ile değişmeli olan bir matris, ilk iki koordinatın düzlemini ve üçüncü ekseni korur. Demek ki blok matrisler olarak $Z_G(S) = U(2) \times U(1)$'dir.
2. Mutlak değeri $1$ ve toplamı $0$ olan üç sayı $z, z\omega, z\omega^2$'dir. Çarpımları $z^3 = 1$'dir, dolayısıyla bunlar $1, \omega, \omega^2$'dir. Açılar $\frac{2\pi}3, 0, -\frac{2\pi}3$'tür. Bu, üçgenin ortasındaki noktadır.
3. Evet, iki taban vektörünün yerlerini değiştiren permütasyon matrisi, eşlemeyle birini ötekine götürür. Bir simitte eşleme hiçbir şey yapmaz, dolayısıyla iki eleman yalnızca eşitse eşleniktir.
:::

::: answer chk:mtor-roots
1. $\Phi$, ancak ve ancak $i\mathfrak{t}$'deki hiçbir $H \ne 0$ bütün $\alpha$'lar için $\alpha(H) = 0$ koşulunu sağlamıyorsa $i\mathfrak{t}^*$'ı gerer. @eq:mtor-root-spaces gereğince bu $H$'ler $i\mathfrak{z}$'yi oluşturur. @cor:gliea-center gereğince $\mathfrak{z}$, $Z(G)$'nin Lie cebiridir. Bu, ancak ve ancak kompakt $Z(G)$ grubu ayrık, yani sonlu ise $0$'dır.
2. $SU(2)$ için $\theta_1$ fonksiyonu $X^*(T)$'nin bir tabanıdır ve $\alpha = 2\theta_1$'dir. $SO(3)$ için $X_*(T)$'nin $H_1$ tabanında, @ex:mtor-coroots gereğince $\alpha(H_1) = 1$'dir. Demek ki $\alpha$, $X^*(T)$'nin bir tabanıdır.
3. $n_\alpha^2 = \varphi_\alpha(J^2) = \varphi_\alpha(-I)$'dır. Bu, $U(2)$ için $-I$, $SO(3)$ için $I$'dır.
:::

::: answer chk:mtor-weyl-roots
1. Aynalar $\theta_1 = \theta_2$ ve $\theta_1 = -\theta_2$'dir. Düzlemi $4$ odaya bölerler. $W$; $e$'den, açıların yer değiştirmesinden, her iki işaretin değişmesiyle birlikte yer değiştirmeden ve her iki işaretin değişmesinden oluşur.
2. Üç nokta. Sabitleyen, $e$'den ve ilk iki elemanın yer değiştirmesinden oluşur.
3. $SU(2) \times SU(2)$'nin iki çemberiyle, kökler $\pm2\theta_1$ ve $\pm2\theta_2$'dir. Demek ki $W$, $\theta_1$ ve $\theta_2$'nin $4$ işaret değişikliğinden oluşur. $i\mathfrak{t}$ uzayı $\mathbb{R}^3$'tür ve bir oda, açık bir çeyrek düzlem ile bir doğrunun çarpımıdır.
:::

::: answer chk:mtor-classical
1. Köklerin aldığı değerler $e^{i\theta_1}$, $e^{i\theta_2}$, $e^{i(\theta_1 \pm \theta_2)}$ ve bunların tersleridir. $R(\pi, 0)$ için ikincisi $1$'dir, dolayısıyla bu eleman tekildir. $R(\pi, \frac\pi2)$ için değerler $-1$, $i$, $-i$, $i$'dir, dolayısıyla düzenlidir.
2. Burada, Kısım 8.6'nın 2. kontrol sorusu gereğince $e^\alpha$, $T$ üzerinde birebirdir. Demek ki $U_\alpha = S_\alpha = \{I\}$ ve $K_\alpha = G$'dir. Tekil küme $\{I\}$'dır.
3. İkisinin de boyutu $10$'dur ve $|W| = 8$'dir. Merkez $SO(5)$ için $\{I\}$, $Sp(2)$ için $\{\pm I\}$'dır.
:::

::: answer chk:mtor-computing
1. $Q(v_1, v_2, v_3) = (v_3, v_1, v_2)$'dir, dolayısıyla $Qx = x$'tir ve $x$ bir doğru gerer. Ona dik bir özvektör $x' = \frac{1}{\sqrt2}(1, -1, 0)$'dır. O zaman $Qx' = \frac{1}{\sqrt2}(0, 1, -1)$ ve $c = -\frac12$'dir. Demek ki $Qx' + \frac12x' = \frac{1}{2\sqrt2}(1, 1, -2)$'dir. Uzunluğu $\frac{\sqrt3}2$'dir ve $y = \frac{1}{\sqrt6}(1, 1, -2)$'dir. Açı $120^\circ$'dir. $P$'nin $x', y, x$ sütunlarının determinantı $1$'dir.
2. $[0, 2\pi)$'deki açılar $\pi, \pi, 0$'dır ve toplamları $2\pi$'dir. Demek ki $k = 1$'dir ve nokta $(\pi, 0, -\pi)$'dir. Bu, $\theta_3 = \theta_1 - 2\pi$ olan bir kenarın orta noktasıdır.
3. $\operatorname{ad} X$'in sıfır uzayı, $\mathfrak{su}(3)$'te, büyüklüğü $2$ olan bir bloğu ve büyüklüğü $1$ olan bir bloğu bulunan matrislerden oluşur. Boyutu $4$'tür ve değişmeli değildir. 6\. adımdaki kontrol bunu bulur. $\theta_1 - \theta_2$ kökü $X$'te $0$'dır.
:::

## Alıştırmalar

::: solution exr:mtor-so4
$T$, $R(\theta_1, \theta_2)$'lerden oluşur. @prop:mtor-classical gereğince $W$'nin $4$ elemanı vardır. Bunlar için matrisler şunlardır: $I$; $\mathbf{e}_1$ ile $\mathbf{e}_3$'ün ve $\mathbf{e}_2$ ile $\mathbf{e}_4$'ün yerlerini değiştiren permütasyon matrisi; her iki işareti değiştiren $\operatorname{diag}(1, -1, 1, -1)$ matrisi; ve son ikisinin çarpımı. Hepsinin determinantı $1$'dir.
:::

::: solution exr:mtor-seven-cycle
Koordinatları devir boyunca numaralayın. @ex:mtor-shift örneğindeki gibi, $k = 1, 2, 3$ için koordinatları $\cos(2\pi jk/7)$ ve $\sin(2\pi jk/7)$ olan vektörler, $\frac{2\pi k}7$ kadar döndürülen bir düzlem gerer. $(1, \dots, 1)$ vektörü sabit kalır. Demek ki açılar $k = 1, 2, 3$ için $\frac{360^\circ}7k$'dir; bunlar yaklaşık $51.4^\circ$, $102.9^\circ$ ve $154.3^\circ$'dir.
:::

::: solution exr:mtor-diag-i
$A = d(\frac\pi2)$ ve $A^{-1} = d(-\frac\pi2)$'dir. @eq:mtor-j gereğince $g = J$ uygundur. Bütün çözümler $JT$'nin elemanlarıdır, çünkü $T$, $A$'nın $SU(2)$'deki merkezleyenidir.
:::

::: solution exr:mtor-product-rank
Ranklar $3$, $2$ ve $3$'tür, dolayısıyla rank $8$'dir. $T_1 \times T_2 \times T_3$'ün normalleyeni, normalleyenlerin çarpımıdır. Demek ki $|W| = 3! \cdot 2^2 2! \cdot 2^3 3! = 6 \cdot 8 \cdot 48 = 2304$'tür.
:::

::: solution exr:mtor-independent
$\lambda \in X^*(T)$ ve $c = e^\lambda(t)$ olsun; o zaman $e^\lambda(t^n) = c^n$'dir. $\lambda = 0$ için bütün ortalamalar $1$'dir ve $\int_T 1 = 1$'dir. $\lambda \ne 0$ için, sayılar bağımsız olduğundan $c \ne 1$'dir. O zaman
$$ \Big| \frac1N\sum_{n=1}^N c^n \Big| = \frac1N\Big| \frac{c(c^N - 1)}{c - 1} \Big| \le \frac{2}{N|c - 1|} \to 0 . $$
$e^\lambda$'nın integrali de $0$'dır: $e^\lambda(s) \ne 1$ olan bir $s \in T$ seçin. Ölçü değişmez olduğundan $\int e^\lambda = e^\lambda(s)\int e^\lambda$'dır. Demek ki iddia, $e^\lambda$'ların sonlu toplamları için ve bunların gerçek ve sanal kısımları için geçerlidir.

$e^\lambda$'ların sonlu toplamları arasındaki gerçek fonksiyonlar, $e^\lambda e^\mu = e^{\lambda + \mu}$ olduğundan bir cebir oluşturur. Bu cebir sabitleri içerir ve noktaları ayırır: $U(1)^r$'nin farklı iki noktası bir koordinatta farklıdır ve o koordinatın gerçek ya da sanal kısmı farklıdır. @thm:sw-stone-weierstrass gereğince cebir, gerçek sürekli fonksiyonlar içinde yoğundur. $g$ cebirde olmak üzere $|f - g| \le \varepsilon$ olsun. O zaman $f$ ve $g$'nin ortalamaları arasındaki fark en çok $\varepsilon$'dur, integralleri arasındaki fark da öyledir. Demek ki büyük $N$ için $f$'nin ortalamalarının $\int_T f$'ye uzaklığı en çok $3\varepsilon$'dur. Karmaşık $f$ için iki kısmı alın.

$t$'nin kuvvetleri boş olmayan açık bir $U$ kümesiyle kesişmiyorsa, $U$'nun dışında $0$ olan ve özdeş olarak $0$ olmayan sürekli bir $f \ge 0$ alın. Bütün ortalamalar $0$'dır, ama $\int_T f > 0$'dır. Demek ki kuvvetler yoğundur.
:::

::: solution exr:mtor-powers
@cor:mtor-exp-onto gereğince $X \in \mathfrak{g}$ ile $x = \exp X$'tir. $y = \exp(\frac1kX)$ koyun. O zaman $y^k = \exp X = x$'tir.

$y^2 = \operatorname{diag}(-2, -\frac12)$ olan bir $y \in SL(2, \mathbb{R})$ alın. O zaman $y$, farklı iki özdeğeri olan $y^2$ ile değişmelidir. Demek ki $y$, elemanları gerçek olan köşegen bir matristir ve $y^2$'nin elemanları negatif değildir. Bu bir çelişkidir.
:::

::: solution exr:mtor-abelian-so3
Yanıt şudur: bir $u$ ekseni çevresindeki bütün dönmelerin $T_u$ grupları ve $I$ ile birbirine dik üç eksen çevresinde $180^\circ$'lik dönmelerden oluşan gruplar.

$A$ maksimal değişmeli bir alt grup olsun. *Durum 1: bir $a \in A$'nın açısı $0$ ve $180^\circ$'den farklıdır.* $u$ bunun ekseni, $\theta$ açısı ve $g \in A$ olsun. $g$, $a$ ile değişmeli olduğundan $a$'nın sabit bıraktığı vektörlerin doğrusunu korur, dolayısıyla $gu = \pm u$'dur. $gu = -u$ ise $a = gag^{-1}$, $-u$ çevresinde $\theta$ kadar dönmedir. Bu $a^{-1}$'dir ve $a \ne a^{-1}$'dir. Demek ki $gu = u$ ve $g \in T_u$'dur. Buradan $A \subseteq T_u$'dur ve $A$ maksimal olduğundan $A = T_u$'dur.

*Durum 2: $A$'nın $I$ dışındaki bütün elemanları $180^\circ$'lik dönmelerdir.* $\{I\}$ grubu maksimal değildir. $a \in A$, $u$ çevresinde $180^\circ$'lik dönme olsun. $\{I, a\}$ grubu $T_u$'nun içindedir, dolayısıyla maksimal değildir. Demek ki $A$, bir $v$ ekseni çevresinde $180^\circ$'lik bir $b \ne a$ dönmesi içerir. $b$, $\mathbb{R}u$ doğrusunu koruduğundan ve $v \ne \pm u$ olduğundan $bu = -u$'dur, dolayısıyla $v$, $u$'ya diktir. $u, v, u \times v$ tabanında $a = \operatorname{diag}(1, -1, -1)$ ve $b = \operatorname{diag}(-1, 1, -1)$'dir. $a$ ve $b$ ile değişmeli olan bir dönme bütün ortak özuzayları, yani üç ekseni korur. Demek ki elemanları $\pm1$ olan köşegen bir matristir ve $A$, determinantı $1$ olan böyle dört matrisin grubunun içindedir. Bu grup değişmelidir, dolayısıyla $A$ ona eşittir.

Her iki türden grup da maksimaldir: $T_u$ için 1. durumdaki akıl yürütmeyle, dört elemanlı grup için 2. durumdaki son akıl yürütmeyle.
:::

::: solution exr:mtor-weyl-even
$G = SO(2n + 1)$, $H = SO(2n)$ ve $T$ ortak maksimal simit olsun. $T$'nin $G$'deki normalleyeninin bir elemanı, $T$'nin sabit bıraktığı vektörlerin doğrusunu, yani son ekseni korur. Demek ki $h \in O(2n)$ ve bir $\varepsilon = \det h = \pm1$ elemanından oluşan bir blok matristir. Ancak ve ancak $\varepsilon = 1$ ise $H$'dedir. $T$'nin elemanları için bu geçerlidir, dolayısıyla $\varepsilon$, $G$'nin Weyl grubundan $\{\pm1\}$'e bir homomorfizmadır. $H$'nin Weyl grubu bunun çekirdeğidir.

İki koordinat düzleminin yer değiştirmesi, taban vektörlerinin iki yer değiştirmesinin çarpımıdır, dolayısıyla $\varepsilon = 1$'dir. Bir açının işaretinin değişmesini, düzleminin bir yansıması yapar, dolayısıyla $\varepsilon = -1$'dir. Demek ki çekirdek, işaret değişikliklerinin sayısı çift sayı olan permütasyonlardan oluşur. Mertebesi $2^{n-1}n!$'dir.
:::

::: solution exr:mtor-trivial-weyl
$G_0$, $G$'nin birim bileşeni olsun. Kompakt bağlantılı bir Lie grubudur ve $T \subseteq G_0$ onun bir maksimal simididir. Weyl grubu $N(T)/T$'nin içindedir, dolayısıyla aşikârdır. @thm:mtor-weyl-roots teoreminin 3. maddesi gereğince $G_0 = T$'dir. Birim bileşen $G$'nin normal bir alt grubudur. Demek ki $G = N(G_0) = N(T) = T$'dir.
:::

::: solution exr:mtor-fixed-points
$gT$ noktası, ancak ve ancak bütün $s \in T$ için $sgT = gT$ ise sabittir. Bu, bütün $s$'ler için $g^{-1}sg \in T$ demektir, dolayısıyla $g^{-1}Tg \subseteq T$'dir. İkisi de aynı boyutlu simittir, dolayısıyla eşittirler ve $g \in N(T)$'dir. Demek ki sabit noktalar $|W|$ tane $nT$ noktasıdır. $SU(2)$ ve $S^2$ için, @ex:mtor-degree-two örneğindeki gibi, $T$ küreyi $\mathbf{i}$ ekseni çevresinde döndürür. Sabit noktalar $\mathbf{i}$ ve $-\mathbf{i}$'dir.
:::

::: solution exr:mtor-order-two
@cor:mtor-classes gereğince $T$'de mertebesi $2$ olan elemanları, $W$ farkıyla ararız. $SU(4)$'te bunlar, elemanları $\pm1$ olan ve $I$ olmayan köşegen matrislerdir. Determinant $1$'dir, dolayısıyla $-1$ elemanlarının sayısı $2$ ya da $4$'tür. $W$ elemanları permüte eder. Demek ki iki sınıf vardır: $\operatorname{diag}(-1, -1, 1, 1)$'inki ve $-I$'nınki.

$SO(5)$'te bunlar, $\theta_j \in \{0, \pi\}$ ve en az biri $0$'dan farklı olmak üzere $R(\theta_1, \theta_2)$'lerdir. Açıların yer değiştirmesi $W$'dedir. Demek ki iki sınıf vardır: $R(\pi, 0)$ ve $R(\pi, \pi)$'ninkiler. Bunların iki ve dört tane $-1$ özdeğeri vardır.
:::

::: solution exr:mtor-full-rank
$T'$, $H$'nin bir maksimal simidi olsun. $G$'de, boyutu $\operatorname{rank} G$ olan bir simittir. $G$'nin, boyutu aynı olan bir maksimal simidinin içindedir, dolayısıyla $G$'nin bir maksimal simididir. @cor:mtor-center gereğince $Z(G) \subseteq T' \subseteq H$'dir. $G = SU(2)$ ve $H = \{I\}$ için $\{\pm I\}$ merkezi $H$'nin içinde değildir.
:::

::: solution exr:mtor-hunt
*Madde 1.* $T = \exp\mathfrak{t}$ olsun (@prop:mtor-maximal) ve $H_0 \in \mathfrak{t}$, $\exp H_0$ $T$'nin bir topolojik üreteci olacak biçimde seçilsin. $[H_0, Y] = 0$ ise $\operatorname{Ad}(\exp H_0)Y = Y$'dir. Demek ki bütün $s \in T$ için $\operatorname{Ad}(s)Y = Y$'dir ve $Y$, $\mathfrak{t}$ ile değişmelidir. $\mathfrak{t}$ maksimal olduğundan $Y \in \mathfrak{t}$'dir.

*Madde 2.* $\operatorname{Ad}(G)$'nin koruduğu bir iç çarpım kullanın. Yörünge kompakttır, dolayısıyla en yakın bir $X'$ noktası vardır. Yörüngenin bütün noktalarının uzunluğu aynıdır, dolayısıyla $\langle X', H_0 \rangle$, $\langle \cdot, H_0 \rangle$'ın yörünge üzerindeki en büyük değeridir. $Y \in \mathfrak{g}$ için $s \mapsto \langle \operatorname{Ad}(\exp sY)X', H_0 \rangle$ fonksiyonunun $s = 0$'da bir maksimumu vardır. Demek ki oradaki türevi $0$'dır:
$$ 0 = \langle [Y, X'], H_0 \rangle = -\langle [X', Y], H_0 \rangle = \langle Y, [X', H_0] \rangle . $$
Bu, bütün $Y$'ler için geçerlidir, dolayısıyla $[X', H_0] = 0$'dır. 1\. madde gereğince $X' \in \mathfrak{t}$'dir.

*Madde 3.* $H'_0 \in \mathfrak{t}'$, $\mathfrak{t}'$ için 1. maddedeki gibi olsun. 2\. madde gereğince bir $g \in G$ için $\operatorname{Ad}(g)H'_0 \in \mathfrak{t}$'dir. Demek ki $\mathfrak{t}$'nin her elemanı $\operatorname{Ad}(g)H'_0$ ile değişmelidir. Onunla değişmeli olan elemanlar $\operatorname{Ad}(g)\mathfrak{t}'$'yü oluşturur. Buradan $\mathfrak{t} \subseteq \operatorname{Ad}(g)\mathfrak{t}'$'dür. Sağdaki uzay değişmelidir ve $\mathfrak{t}$ maksimaldir, dolayısıyla eşittirler. $\exp$ ile aynısını maksimal simitler için elde ederiz.

Bu ispat derece kullanmaz. $G$'nin her elemanının bir simidin içinde olduğunu göstermez. Bunun için ayrıca $\exp$'nin örten olması gerekir.
:::

::: solution exr:mtor-generator-fixed
*Madde 1.* $gT$ noktası, ancak ve ancak $g^{-1}tg \in T$ ise sabittir. O zaman $t$'nin bütün kuvvetleri ve böylece $T$ grubu $gTg^{-1}$'in içindedir. Demek ki $g \in N(T)$'dir ve sabit noktalar $|W|$ tane $nT$ noktasıdır. $X \in \mathfrak{m}$ olan $n\exp(sX)T$ eğrisi şuraya gider:
$$ tn\exp(sX)T = nt'\exp(sX)T = n\exp\big( s\operatorname{Ad}(t')X \big)T , \qquad t' = n^{-1}tn . $$
Demek ki bu özdeşleştirmede $df_t = \operatorname{Ad}(t')|_{\mathfrak{m}}$'dir. $t'$, $T$'nin bir topolojik üreteci olduğundan, @thm:mtor-conjugacy ispatındaki gibi, özdeğerlerin hiçbiri gerçek değildir ve özdeğerler $\mu, \bar\mu$ çiftleri hâlinde gelir. Demek ki $\det(1 - df_t) = \prod|1 - \mu|^2 > 0$'dır.

*Madde 2.* $x = hyh^{-1}$ ise $gT \mapsto hgT$, $f_y$'nin sabit noktalarını $f_x$'inkilere götürür. Demek ki $x \in T$ olduğunu varsayabiliriz. $gT$ noktası, ancak ve ancak $x \in gTg^{-1}$ ise sabittir. $x$ düzenli ise bu, $gTg^{-1} = T$ demektir ve $|W|$ sabit nokta vardır. $x$ tekil ise $Z_G(x)$'in $K$ birim bileşeni $T$'den büyüktür (@lem:mtor-regular). $k \in K$ için $xkT = kxT = kT$'dir. Demek ki $K/T$'nin bütün noktaları sabittir. Bu, pozitif boyutlu bir manifolddur, dolayısıyla sonsuz sayıda sabit nokta vardır.
:::

::: solution exr:mtor-commutator
*Sabit kalan vektör yoktur.* Merkez sonludur, dolayısıyla $\mathfrak{z} = 0$'dır ve kökler $i\mathfrak{t}^*$'ı gerer. Buradan $\alpha_1, \dots, \alpha_\ell$, $i\mathfrak{t}^*$'ın bir tabanıdır ve $\alpha_j^\vee$, $H_{\alpha_j}$'nin bir katı olduğundan $\alpha_1^\vee, \dots, \alpha_\ell^\vee$ eş kökleri $i\mathfrak{t}$'nin bir tabanıdır. $wH = H$ olsun. $s_{\alpha_1}$ kendisinin tersi olduğundan $s_{\alpha_2} \cdots s_{\alpha_\ell}H = s_{\alpha_1}H$'dir. İki taraftan da $H$'yi çıkarın. @eq:mtor-coroot gereğince sol taraf $\alpha_2^\vee, \dots, \alpha_\ell^\vee$'nin bir bileşimi, sağ taraf $-\alpha_1(H)\alpha_1^\vee$ olur. Eş kökler bağımsızdır, dolayısıyla $\alpha_1(H) = 0$ ve $s_{\alpha_2} \cdots s_{\alpha_\ell}H = H$'dir. Bunu yineleriz ve bütün $j$'ler için $\alpha_j(H) = 0$ elde ederiz. Demek ki $H = 0$'dır.

*Komütatörler.* Demek ki doğrusal $w - 1$ dönüşümü $i\mathfrak{t}$ üzerinde ve $\mathfrak{t}$ üzerinde de tersinirdir. $Z \in \mathfrak{t}$ ile $t = \exp Z$ olsun. $wY - Y = Z$ olan bir $Y \in \mathfrak{t}$ vardır. $w = nT$ olsun. O zaman
$$ t = \exp(wY)\exp(-Y) = n\exp(Y)n^{-1}\exp(Y)^{-1} . $$
Demek ki $T$'nin her elemanı bir komütatördür. Bir komütatörün eşleniği bir komütatördür ve @thm:mtor-conjugacy gereğince $T$'nin eşlenikleri $G$'yi doldurur.
:::

::: solution exr:mtor-maximal-rank
$H$ böyle bir alt grup olsun. $H$'nin bir maksimal simidi, @exr:mtor-full-rank alıştırmasındaki gibi, $G$'nin bir maksimal simididir. Bir eşlemeden sonra @ex:mtor-classical-tori örneğindeki $T$ simididir. $H$'nin karmaşıklaştırılmış Lie cebiri $\mathfrak{t}_{\mathbb{C}}$'yi içerir ve $\operatorname{Ad}(T)$ onu korur. Demek ki $\mathfrak{t}_{\mathbb{C}}$ ile, $\alpha$ bir $\Psi \subseteq \Phi$ kümesinde olmak üzere $\mathfrak{g}_\alpha$'ların toplamıdır. $\sigma$ altında değişmezdir, dolayısıyla $\Psi = -\Psi$'dir. $\alpha, \beta \in \Psi$ ve $\alpha + \beta \in \Phi$ ise $[\mathfrak{g}_\alpha, \mathfrak{g}_\beta] = \mathfrak{g}_{\alpha + \beta}$ olduğundan (@prop:rtsp-string, @prop:mtor-roots-a9) $\alpha + \beta \in \Psi$'dir. Bağlantılı $H$ grubunu Lie cebiri, dolayısıyla $\Psi$ belirler.

*$SU(n)$.* $j = k$ ya da $\theta_j - \theta_k \in \Psi$ ise $j \sim k$ yazın. $\Psi$'nin iki özelliği gereğince bu bir denklik bağıntısıdır. Koordinatların bir permütasyonundan sonra sınıflar, uzunlukları $n_1, \dots, n_m$ olan aralıklardır. Demek ki $H$'nin Lie cebiri, $\mathfrak{su}(n)$'deki, blokları bu büyüklüklerde olan matrislerden oluşur. Determinantı $1$ olan blok matrislerin $S(U(n_1) \times \dots \times U(n_m))$ grubunun Lie cebiri budur. Bu grup bağlantılıdır, çünkü elemanlarının her biri, grubun içinde $T$'nin bir elemanına eşleniktir. Demek ki $H$ bu gruptur. $m = 1$ için $SU(n)$, $m = n$ için $T$'dir.

*$Sp(2)$.* Kökler, kısa olan $\pm\theta_1 \pm \theta_2$ ve uzun olan $\pm2\theta_1$, $\pm2\theta_2$'dir. Önce $\Psi$'nin kısa kökü olmasın. O zaman $\Psi$ boştur ya da bir uzun kök çiftinden ya da her iki çiftten oluşur. Açıların yerlerini değiştirebiliriz, dolayısıyla ikinci durumda $\Psi$, $\pm2\theta_1$'dir. Şimdi $\Psi$'nin bir kısa kökü olsun. Gerekirse $\theta_2$'nin işaretini değiştirdikten sonra bu, $\pm(\theta_1 - \theta_2)$'dir. $\Psi$, $\theta_1 + \theta_2$'yi de içeriyorsa $2\theta_1$ ve $2\theta_2$ toplamları ve farkları $\Psi$'dedir, dolayısıyla $\Psi = \Phi$'dir. $2\theta_2$'yi ya da $2\theta_1$'i içeriyorsa $(\theta_1 - \theta_2) + 2\theta_2 = 2\theta_1 - (\theta_1 - \theta_2) = \theta_1 + \theta_2$'yi içerir ve yine $\Psi = \Phi$'dir. Demek ki eşleme farkıyla en çok beş grup vardır ve hepsi gerçekten vardır:

| $\Psi$ | $H$ | $\dim H$ |
| --- | --- | --- |
| boş | $T = U(1) \times U(1)$ | $2$ |
| $\pm2\theta_1$ | $Sp(1) \times U(1)$ | $4$ |
| $\pm2\theta_1, \pm2\theta_2$ | $Sp(1) \times Sp(1)$ | $6$ |
| $\pm(\theta_1 - \theta_2)$ | $U(2)$, elemanları karmaşık olan matrisler | $4$ |
| $\Phi$ | $Sp(2)$ | $10$ |

Boyutu $4$ olan iki grup izomorf değildir. $Sp(1) \times U(1)$'in merkezi bağlantılı olmayan $\{\pm1\} \times U(1)$'dir, $U(2)$'nin merkezi ise bir çemberdir.
:::

::: solution exr:mtor-random-angles
`examples/G12/tori` içindeki `TestRandomAngles` testi bunu `haar.RandomOrthogonal` ve `TorusForm` ile yapar. Sabit tutulan bir başlangıç değeri için ortalama açılar $151.76^\circ$ ve $68.89^\circ$'dir. Programın bir kontrolü olarak $1 + 2\cos\theta_1 + 2\cos\theta_2$ izini kullanırız. Ortalaması $-0.0013$, karesinin ortalaması $0.9982$'dir. Bölüm 7'nin teorisine göre kesin değerler $0$ ve $1$'dir, çünkü $\mathbb{C}^5$ indirgenemez bir temsildir.

$\theta_2 = 0$ ve $\theta_1 = \theta_2$ kenarlarının yakınında az nokta vardır. $10\,000$ noktanın yalnızca $33$'ünde $\theta_2 < 10^\circ$ ya da $\theta_1 - \theta_2 < 10^\circ$'dir. Bu şerit, üçgenin alanının $1 - (\frac89)^2 \approx 21.0\,\%$ kadarlık parçasıdır. Bu iki kenar üzerinde $e^{\theta_2}$ ya da $e^{\theta_1 - \theta_2}$, $1$'dir, dolayısıyla noktaları tekil sınıflardır. @prop:mtor-singular-codimension gereğince tekil kümenin $G$'deki koboyutu $3$'tür. Demek ki ona uzaklığı $\varepsilon$'dan küçük olan elemanların ölçüsünün $\varepsilon$ değil, $\varepsilon^3$ mertebesinde olmasını bekleriz.

Üçüncü kenar olan $\theta_1 = \pi$ bu türden değildir. Orada $e^{\theta_1} = -1$'dir ve kenarın iç noktaları düzenlidir. Noktalar ona yaklaşır. Bölüm 9 kesin yoğunluğu bulur. Bu, bir sabit çarpı $(\cos\theta_1 - \cos\theta_2)^2(1 - \cos\theta_1)(1 - \cos\theta_2)$'dir.
:::

::: solution exr:mtor-lean
$t = gsg^{-1}$ ve $C$, $s$'nin $G$'deki merkezleyeni olsun. $P$ değişmeli olduğundan ve $s$ ile $t$'yi içerdiğinden hem $P$ hem $g^{-1}Pg$, $C$'nin içindedir. Bunlar $G$'nin Sylow alt gruplarıdır, dolayısıyla $C$'nin de Sylow alt gruplarıdır. $C$'de Sylow teoremi gereğince $h(g^{-1}Pg)h^{-1} = P$ olan bir $h \in C$ vardır. $n = gh^{-1}$ koyun. O zaman $nPn^{-1} = P$ ve $nsn^{-1} = gsg^{-1} = t$'dir. @prop:mtor-conjugate-in-t önermesinde Sylow alt gruplarının yerini maksimal simitler, Sylow teoreminin yerini @thm:mtor-conjugacy alır.

Mathlib'de bu sonuç, $gsg^{-1}$'in yerinde $g^{-1}sg$ ile, bir lemma olarak vardır.

```lean
import Mathlib.GroupTheory.Transfer

example {G : Type*} [Group G] [Finite G] {p : ℕ} [Fact p.Prime] (P : Sylow p G)
    (hP : ∀ a ∈ P, ∀ b ∈ P, a * b = b * a) (s t g : G) (hs : s ∈ P) (ht : t ∈ P)
    (h : t = g * s * g⁻¹) :
    ∃ n ∈ Subgroup.normalizer (P : Set G), t = n * s * n⁻¹ := by
  have hC : IsMulCommutative (P : Subgroup G) :=
    ⟨⟨fun a b => Subtype.ext (hP a a.2 b b.2)⟩⟩
  obtain ⟨n, hn, e⟩ := P.conj_eq_normalizer_conj_of_mem s g⁻¹ hs (by simpa [← h] using ht)
  exact ⟨n⁻¹, inv_mem hn, by simpa [h] using e⟩
```
:::
