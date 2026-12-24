---
title: "Çözümler"
source: content/G7-algebraic-varieties/04-dimension-of-varieties/solutions.md
source_hash: "ea5fcbd3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:vdim-opening
1. $z^2 = z$ denklemi $z = 0$ ya da $z = 1$ verir. $z = 0$ için öteki iki denklem sağlanır, $z = 1$ için ise $x = y = 0$ verirler. Demek ki bileşenler $z = 0$ düzlemi ve $(0, 0, 1)$ noktasıdır. Boyutlar $2$ ve $0$ olmalıdır.
2. $x$ ve $x - 1$ polinomlarının ortak sıfırı yoktur. $z$ ve $xy(x - y)$ polinomlarının ortak çarpanı yoktur ve ortak sıfırları $z = 0$ düzleminde üç doğru oluşturur.
3. $s^3 = 0$ olan bir $[s^3 : s^2t : st^2 : t^3]$ noktasında $s = 0$'dır. Demek ki yalnızca $[0 : 0 : 0 : 1]$ ikisinin de üzerindedir. $x = y = 0$ doğrusu üzerinde $xz - y^2$ ve $xw - yz$ formları sıfır olur, $yw - z^2$ ise $-z^2$'ye eşittir ve bu, doğru üzerinde özdeş olarak sıfır değildir.
:::

::: answer chk:vdim-definition
1. Orijin, $x = y = 0$ doğrusu ve koni, uzunluğu $2$ olan bir zincir oluşturur. İnceltilemez: koni indirgenemez bir yüzeydir, dolayısıyla @thm:vdim-trdeg gereğince, hiçbir küme eklenemeyen bütün zincirlerin uzunluğu $2$'dir.
2. $V(xy, xz)$'nin bileşenleri $x = 0$ düzlemi ve $y = z = 0$ doğrusudur. Demek ki boyut $2$'dir. $x \ne 0$ açık alt kümesi, orijini çıkarılmış doğrudur ve boyutu $1$'dir.
3. Görüntünün $Y$ kapanışı indirgenemezdir. $k[y_1, \dots, y_m] \to k[x_1, \dots, x_n]$, $y_i \mapsto f_i$'nin çekirdeği $I(Y)$'dir. Demek ki $k[Y] \cong k[f_1, \dots, f_m]$ ve $k(Y) \cong k(f_1, \dots, f_m)$ olur. Şimdi @thm:vdim-trdeg kullanın.
:::

::: answer chk:vdim-finite
1. Evet. $s$ hedefin koordinatı olsun. O zaman $t$, $k[s]$ üzerindeki monik $T^3 - T - s$ polinomunun bir köküdür, dolayısıyla $k[t]$ bir $k[s]$-modül olarak $1, t, t^2$ ile üretilir.
2. İzdüşüm $y$'yi unutur. Demek ki dönüşüm $[s : t] \mapsto [s^2 : t^2]$'dir. $\operatorname{char} k \ne 2$ ise $[1 : 0]$ ve $[0 : 1]$ üzerindeki liflerin tek bir noktası, ötekilerin hepsinin iki noktası vardır. $\operatorname{char} k = 2$ ise her lifin tek bir noktası vardır.
3. $p$'de bütün $L_0, \dots, L_{n - 1}$ formları $0$'dır, dolayısıyla formülün orada değeri yoktur. İspat, $p \notin X$'i $I(X)$ içinde $x_n^d$ terimi olan bir form bulmak için kullanır. Monik denklemi bu verir.
:::

::: answer chk:vdim-cutting
1. $V(x)$ kümesi, $X$'in bir bileşeni olan $x = 0$ doğrusudur. Boyutu $1$'dir, $0$ değildir. $X$ varyetesi indirgenemez değildir ve $x$ bileşenlerinden birinde sıfırdır.
2. Boş olamaz, çünkü @cor:vdim-many-equations içinde $m = 2 \le r = 2$'dir. Bir eğri olabilir, örneğin $F = G$ ise ve $F$, $X$ üzerinde özdeş olarak sıfır değilse.
3. $\mathbb{P}^4$ içinde evet: $x_0 = x_1 = 0$ ve $x_2 = x_3 = 0$ düzlemlerinin yalnızca $[0 : 0 : 0 : 0 : 1]$ noktası ortaktır. $\mathbb{P}^3$ içinde hayır: kesişim boş değildir ve her bileşenin boyutu en az $2 + 2 - 3 = 1$'dir.
:::

::: answer chk:vdim-fibres
1. $(a, b)$ üzerindeki lif, $z = b$ düzlemindeki $xy = a$ eğrisidir. Her nokta için saf boyutu $1$'dir. $a \ne 0$ için indirgenemez bir hiperboldür, $a = 0$ için ise iki doğrudan oluşur.
2. Boş olmayan bir lifin her bileşeninin boyutu en az $2 - 1 = 1$'dir. Demek ki hiçbir lif hem sonlu hem boş olmayan bir küme değildir. Bir lif boş olabilir, örneğin $V(xy - 1) \times \mathbb{A}^1$'in $x$ koordinatına izdüşümünde.
3. Hayır. $C$ görüntüsü $\mathbb{A}^2$ içinde yoğundur. $C$ kapalı bir küme içinde açık olsaydı bu kapalı küme $\mathbb{A}^2$ kapanışını içerirdi, dolayısıyla $C$, $\mathbb{A}^2$ içinde açık olurdu. Ama orijinin hiçbir komşuluğu $C$'nin içinde değildir.
:::

::: answer chk:vdim-irreducible
1. Determinant, sabit olmayan ve $0$ olmayan tek bir denklemdir. Demek ki boyut $n^2 - 1$'dir. $m = n$ ve $r = n - 1$ ile formül $(n - (n - 1))^2 = 1$ koboyutunu verir.
2. Evet. Birinci izdüşüm kapalı ve örtendir ve her lif tek bir noktadır. Demek ki @thm:vdim-irreducible uygulanır ve boyut $n$'dir. Varyete, $\mathbb{P}^n$'ye izomorf olan köşegendir.
3. Birinci izdüşümle birlikte $X = (\{ p \} \times \mathbb{P}^1) \cup (\mathbb{P}^1 \times \{ q \})$ olsun. $p$ üzerindeki lif bir doğrudur, başka herhangi bir nokta üzerindeki lif ise tek bir noktadır. Bütün lifler indirgenemezdir, ama $X$'in iki bileşeni vardır.
:::

::: answer chk:vdim-hypersurface-model
1. Denklemlerin farkı $y^2 - z^2 = 2$'dir. Demek ki görüntü $(y - z)(y + z) = 2$ hiperbolünün içindedir ve $x = y^2 - 1$ ters dönüşümü verir. Demek ki izdüşüm bu hiperbolün üzerine bir izomorfizmadır.
2. $T^p - a_1$'in türevi $0$'dır ve $k(t)$, $k(a_1)$ üzerinde ayrılabilir değildir. $a_2$ elemanı iyi bir seçimdir: $k(t)$'nin $k(a_2)$ üzerindeki derecesi $p + 1$'dir ve $T^{p + 1} - a_2$'nin türevi, onunla ortak kökü olmayan $T^p$'dir.
3. İlkel eleman teoreminde. İlkel bir eleman olmasaydı $t_1, \dots, t_r$'nin yanında birden çok yeni koordinat gerekirdi.
:::

::: answer chk:vdim-computing
1. Bir hiperyüzeyin ideali tek bir formla, denkleminin indirgenemez çarpanlarının çarpımıyla üretilir. Demek ki birinci yanıt evettir. Bir düzlem ile onun içinde olmayan bir doğrunun boyutları $2$ ve $1$'dir, dolayısıyla birleşimlerinin saf boyutu yoktur. Bu, küme olarak tam kesişim değildir.
2. İyi bir küme, üç çarpımdan hiçbirinin iki değişkenini birden içermez. $\{ x, z \}$, $\{ x, w \}$ ve $\{ y, w \}$ kümeleri iyidir. Üç değişkenden ikisi, $x, y, z, w$ listesinde her zaman komşudur. Demek ki boyut $2$'dir.
3. Nokta sayısı $q^{3m} + q^{2m}$'dir ve teorem gereğince, $q^{m(r - 1/2)}$'nin bir sabit katı farkıyla $q^{mr}$'dir. Büyük $m$ için bu yalnızca $r = 3$ ise olanaklıdır.
:::

## Alıştırmalar

::: solution exr:vdim-axes
Bir noktanın koordinatlarından ikisi $0$ değilse çarpımlardan biri $0$ değildir. Demek ki $X$ üç eksenin birleşimidir. Bunlar doğrudur, dolayısıyla indirgenemezdir ve hiçbiri bir başkasını içermez. Demek ki $X$'in saf boyutu $1$'dir.

$xyz$ ve $xy + yz + zx$ alın. İkisi de $X$ üzerinde sıfırdır. Tersine, ikisi bir noktada sıfır olsun. Bir koordinat $0$'dır, diyelim ki $x = 0$. O zaman ikinci polinom $yz$'dir, dolayısıyla bir koordinat daha $0$'dır ve nokta bir eksen üzerindedir. Öteki durumlar simetri gereğince aynıdır.
:::

::: solution exr:vdim-sl
Grup, $\mathbb{A}^{n^2}$ üzerindeki $\det - 1$ fonksiyonunun sıfır kümesidir. Sıfır matrisindeki değeri $-1$ olduğundan bu fonksiyon özdeş olarak $0$ değildir. Sıfır kümesi birim matrisi içerir, dolayısıyla boş değildir. @thm:vdim-hypersurface gereğince saf boyutu $n^2 - 1$'dir.
:::

::: solution exr:vdim-conics
$S_2$, $x, y, z$ değişkenli, derecesi $2$ olan formların uzayı olsun. Boyutu $6$'dır. $p \ne q$ noktalar olsun. $p$ ve $q$'nun koordinat vektörlerini sabit tutun. O zaman $F \mapsto F(p)$ ve $F \mapsto F(q)$, $S_2 \to k$ doğrusal dönüşümleridir. Demek ki $F(p) = F(q) = 0$ koşulu $S_2$'nin bir $W$ doğrusal alt uzayını tanımlar.

İki dönüşüm doğrusal bağımsızdır. $L(p) = 0$ ve $L(q) \ne 0$ olan bir $L$ doğrusal formu için $L^2$ formu $p$'de $0$'dır, $q$'da değildir. $p$ ile $q$ yer değiştirdiğinde de aynısı geçerlidir. Demek ki $\dim W = 6 - 2 = 4$'tür ve $p$ ile $q$'dan geçen konikler, boyutu $3$ olan bir doğrusal alt uzay oluşturur.
:::

::: solution exr:vdim-cusp
$y^2 = x^3$ olduğundan $k[C] = k[x, y]/(y^2 - x^3)$ halkası $k[x]$ üzerinde bir modül olarak $1$ ve $y$ ile üretilir. $x^3 = y^2$ olduğundan $k[y]$ üzerinde $1, x, x^2$ ile üretilir. $C$ kümesi ve doğru afindir, dolayısıyla iki dönüşüm de sonludur.

$x$ dönüşümü için $0$ üzerindeki lif $y^2 = 0$ ile verilir ve tek bir noktası vardır. $1$ üzerindeki lif $y^2 = 1$ ile verilir. $\operatorname{char} k \ne 2$ ise iki noktası, $\operatorname{char} k = 2$ ise tek bir noktası vardır. $y$ dönüşümü için $0$ üzerindeki lifin tek bir noktası vardır. $1$ üzerindeki lif $x^3 = 1$ ile verilir. $\operatorname{char} k \ne 3$ ise üç noktası, $\operatorname{char} k = 3$ ise, o zaman $x^3 - 1 = (x - 1)^3$ olduğundan, tek bir noktası vardır.
:::

::: solution exr:vdim-proper-subset
1. $Y = \emptyset$ ise $\dim Y = -1 < \dim X$'tir. Değilse $Z_0 \subsetneq \dots \subsetneq Z_s$, $s = \dim Y$ olmak üzere, $Y$'nin indirgenemez kapalı alt kümelerinin bir zinciri olsun. Böyle bir zincir vardır: @thm:vdim-trdeg gereğince $Y$'nin her bileşeninin boyutu sonlu bir sayıdır. $Y$ kapalı olduğundan $Z_i$'ler $X$ içinde kapalıdır. Ayrıca $Z_s \subseteq Y \subsetneq X$'tir ve $X$ indirgenemezdir. Demek ki $Z_0 \subsetneq \dots \subsetneq Z_s \subsetneq X$, $X$ içinde bir zincirdir ve $\dim X \ge s + 1$ olur.
2. $X = V(xz, yz) \subseteq \mathbb{A}^3$ ve $Y$, $z = 0$ düzlemi olsun. O zaman $Y \ne X$ ve $\dim Y = 2 = \dim X$ olur.
:::

::: solution exr:vdim-product
*İndirgeme.* $X_i$ ve $Y_j$, $X$ ve $Y$'nin bileşenleri olsun. $X_i \times Y_j$ kümeleri kapalı ve indirgenemezdir ve $X \times Y$'yi örter. Demek ki $\dim(X \times Y)$, $\dim(X_i \times Y_j)$ sayılarının en büyüğüdür ve $X$ ile $Y$'nin indirgenemez olduğunu varsayabiliriz. Boş olmayan açık alt kümelerin boyutu aynıdır, dolayısıyla $X$ ile $Y$'nin afin olduğunu da varsayabiliriz.

*Aşkınlık derecesi.* $r = \dim X$ ve $s = \dim Y$ olsun. A5, @thm:aclo-degree-invariant gereğince $k[X]$'in üreteçlerinden bazıları $k(X)$'in $k$ üzerinde bir $u_1, \dots, u_r$ aşkınlık tabanını oluşturur. Aynı biçimde $v_1, \dots, v_s \in k[Y]$ alın. Hepsini $X \times Y$ üzerindeki fonksiyonlar olarak görürüz. $k(X \times Y)$ cismi $k[X]$ ve $k[Y]$ ile üretilir. Bunların elemanları $k(u_1, \dots, u_r)$ ve $k(v_1, \dots, v_s)$ üzerinde cebirseldir. Demek ki $k(X \times Y)$, $k(u_1, \dots, u_r, v_1, \dots, v_s)$ üzerinde cebirseldir.

*Bağımsızlık.* $k$ üzerindeki bir $P = \sum_\alpha c_\alpha(v)u^\alpha$ polinomu için $X \times Y$ üzerinde $P(u, v) = 0$ olsun. $q \in Y$'yi sabit tutun. $\sum_\alpha c_\alpha(v(q))u^\alpha$ fonksiyonu $X$ üzerinde $0$'dır ve $u_i$'ler $k$ üzerinde cebirsel bağımsızdır. Demek ki bütün $\alpha$'lar için $c_\alpha(v(q)) = 0$ olur. Bu her $q$ için geçerlidir. Demek ki $k[Y]$ içinde $c_\alpha(v) = 0$'dır ve $v_j$'ler cebirsel bağımsız olduğundan $c_\alpha$ polinomu $0$'dır. Bu nedenle $P = 0$'dır. Demek ki $r + s$ fonksiyon bir aşkınlık tabanı oluşturur ve @thm:vdim-trdeg gereğince $\dim(X \times Y) = r + s$ olur.
:::

::: solution exr:vdim-curve-finite
$q \in Y$ olsun. $\varphi^{-1}(q)$ lifi $X$ içinde kapalıdır ve $\varphi$ sabit olmadığından $X$ değildir. Demek ki @exr:vdim-proper-subset gereğince boyutu $1$'den küçüktür ve sonlu bir kümedir. @prop:vdim-finite-fibres gereğince $\varphi$ morfizması sonludur. @prop:vdim-finite gereğince görüntüsü kapalıdır ve boyutu $1$'dir. İndirgenemez bir kümenin görüntüsü olarak indirgenemezdir.
:::

::: solution exr:vdim-plane-to-line
$\varphi : \mathbb{P}^n \to \mathbb{P}^1$ sabit olmayan bir morfizma olsun. Görüntüsü $\mathbb{P}^1$ içinde kapalıdır (@cor:mrat-image), indirgenemezdir ve tek bir nokta değildir. Demek ki $\mathbb{P}^1$'dir. $\mathbb{P}^1$'in iki farklı $q$ ve $q'$ noktasını, $\varphi^{-1}(q)$'nun bir $Z$ bileşenini ve $\varphi^{-1}(q')$'nün bir $Z'$ bileşenini seçin. @thm:vdim-fibres gereğince ikisinin de boyutu en az $n - 1$'dir. $n \ge 2$ için $2(n - 1) \ge n$ olduğundan @thm:vdim-intersection gereğince $Z$ ve $Z'$ kümelerinin bir ortak noktası vardır. Ama farklı lifler ayrıktır, bu bir çelişkidir.
:::

::: solution exr:vdim-two-surfaces
1. $\mathbb{A}^4$ içindeki $x = y = 0$ ve $z = w = 0$ düzlemlerinin yalnızca orijini ortaktır. Teorem, boyut için $2 + 2 - 4 = 0$ sınırını verir, dolayısıyla burada bir eşitliktir.
2. $x = y = 0$ ya da $z = w = 0$ ise $xw - yz = 0$ olur. Demek ki iki düzlem de $Q$'nun içindedir. Teoremin sınırı, $\mathbb{A}^4$'ün yerinde boyutu $3$ olan $Q$ varken doğru olsaydı kesişimin her bileşeninin boyutu en az $2 + 2 - 3 = 1$ olurdu. Ama kesişim tek bir noktadır. İspat bozulur, çünkü $Q$'nun köşegeni orijinin yakınında $Q \times Q$ içinde üç denklemle verilmez.
:::

::: solution exr:vdim-codimension-one
$X_1, \dots, X_l$, $X$'in bileşenleri olsun. $i$'yi sabit tutun. $X_i \ne \mathbb{P}^n$ olduğundan $I(X_i)$ içinde sıfırdan farklı bir form vardır. $I(X_i)$ ideali asaldır, dolayısıyla bu formun indirgenemez bir $F_i$ çarpanını içerir ve $F_i$, bir formun çarpanı olarak bir formdur. Tek türlü çarpanlama gereğince $(F_i)$ ideali asaldır. Demek ki $V(F_i)$ indirgenemezdir, ideali $(F_i)$'dir ve @thm:vdim-hypersurface gereğince boyutu $n - 1$'dir. $V(F_i)$'nin kapalı $X_i$ alt kümesinin boyutu aynıdır. Demek ki @exr:vdim-proper-subset gereğince $X_i = V(F_i)$ ve $I(X_i) = (F_i)$ olur.

Bileşenler farklıdır, dolayısıyla hiçbir $F_i$ bir başkasının sabit katı değildir. $F = F_1 \cdots F_l$ olsun. O zaman $X = V(F)$ bir hiperyüzeydir. Bir polinom, ancak ve ancak her $F_i$ onu bölüyorsa, yani $F$ onu bölüyorsa $I(X) = I(X_1) \cap \dots \cap I(X_l)$'nin içindedir. Demek ki $I(X) = (F)$ olur.
:::

::: solution exr:vdim-semicontinuous
*1\. madde, indirgeme.* Bütün $X$ varyeteleri ve bütün $\varphi$'ler için $\dim X$ üzerinde tümevarım kullanırız. $X = \emptyset$ için ispatlanacak bir şey yoktur. $X_1, \dots, X_l$, $X$'in bileşenleri ve $e_i(p)$, $\varphi$'nin $X_i$'ye $\varphi_i$ kısıtlaması için $e(p)$ sayısı olsun. $e(p)$ sayısı, lifin $p$'yi içeren indirgenemez kapalı alt kümelerinin boyutlarının en büyüğüdür. Böyle her alt küme bir $X_i$'nin içindedir. Demek ki $e(p)$, $p \in X_i$ olan $e_i(p)$'lerin en büyüğüdür ve şu geçerlidir:
$$ \{ p \in X : e(p) \ge m \} = \bigcup_{i = 1}^l \{ p \in X_i : e_i(p) \ge m \} . $$
Bu nedenle her $X_i$'yi ele almak yeter ve $X$'in indirgenemez olduğunu varsayabiliriz. $Y$'nin yerine $\varphi(X)$'in kapanışını koyarız. Bu, lifleri değiştirmez ve şimdi $\varphi$ baskın, $Y$ ise indirgenemezdir. $r = \dim X$ ve $s = \dim Y$ olsun.

*1\. madde, indirgenemez $X$.* $m \le r - s$ ise @thm:vdim-fibres teoreminin 1. maddesi gereğince küme $X$'tir. $m > r - s$ ve $V \subseteq Y$ o teoremin 2. maddesindeki açık küme olsun. $\varphi(p) \in V$ ise $e(p) = r - s < m$ olur. Demek ki küme $X' = \varphi^{-1}(Y \setminus V)$'nin içindedir. Bu, $X$'in kapalı bir alt kümesidir ve $X$'in tamamı değildir, dolayısıyla $\dim X' < r$ olur. $p \in X'$ için $p$'den geçen lifin tamamı $X'$'nün içindedir, dolayısıyla $e(p)$, $\varphi : X' \to Y$ için de aynı sayıdır. Tümevarımla küme $X'$ içinde, dolayısıyla $X$ içinde kapalıdır.

*2\. madde.* $m \ge 0$ için $\varphi^{-1}(q)$'nun boyutu, ancak ve ancak $e(p) \ge m$ olan bir $p$ noktası için $q = \varphi(p)$ ise en az $m$'dir. Demek ki 2. maddedeki küme, 1. maddedeki kapalı kümenin görüntüsüdür ve varsayım gereğince kapalıdır. $X$ projektif ise $X$'in her kapalı alt kümesi projektiftir ve görüntüsü kapalıdır (@cor:mrat-image).
:::

::: solution exr:vdim-nilpotent
*Denklemler.* Bir $A$ matrisi, ancak ve ancak karakteristik polinomu $T^n$ ise, yani bütün özdeğerleri $0$ ise nilpotenttir. Demek ki $N$, $\det(T - A)$ içinde $T^{n - 1}, \dots, 1$'in $n$ katsayısının ortak sıfır kümesidir. Bunlar $A$'nın elemanlarının polinomlarıdır. Demek ki $N$ kapalıdır, sıfır matrisini içerir ve @cor:vdim-many-equations gereğince her bileşeninin boyutu en az $n^2 - n$'dir.

*Parametreler.* $U$, kesin üst üçgensel matrislerin uzayı olsun. Boyutu $n(n - 1)/2$'dir. Nilpotent bir matrisin, köşegeninde $0$ özdeğerleri bulunan üçgensel bir biçimi vardır. Demek ki şu morfizma örtendir:
$$ \psi : \mathrm{GL}_n(k) \times U \to N , \qquad (g, u) \mapsto gug^{-1} $$
Kaynağı, bir afin uzayın açık bir alt kümesi olarak indirgenemezdir. Demek ki $N$ indirgenemezdir.

*Lifler.* $B$, tersinir üst üçgensel matrislerin grubu olsun. Bu grup, boyutu $n(n + 1)/2$ olan bir uzay içinde açıktır. $\psi(g, u) = A$ ise $b \in B$ için $\psi(gb, b^{-1}ub) = A$ da geçerlidir ve $b^{-1}ub \in U$'dur. $B \to \psi^{-1}(A)$, $b \mapsto (gb, b^{-1}ub)$ dönüşümü lifin kapalı bir alt kümesi üzerine bir izomorfizmadır: görüntü, $\mathrm{GL}_n(k) \times U$ içinde $g^{-1}h \in B$ ve $v = h^{-1}Ah$ olan bütün $(h, v)$'lerin kümesidir. Demek ki her lifin boyutu en az $n(n + 1)/2$'dir. @thm:vdim-fibres teoreminin 2. maddesi gereğince bir lifin boyutu $n^2 + n(n - 1)/2 - \dim N$'dir. Bu nedenle şu geçerlidir:
$$ \dim N \le n^2 + \frac{n(n - 1)}2 - \frac{n(n + 1)}2 = n^2 - n . $$
Birinci sınırla birlikte $\dim N = n^2 - n$ elde ederiz.
:::

::: solution exr:vdim-linear-subspace
Şu not gerekir: boş olmayan sonlu sayıda $Z_1, \dots, Z_l$ projektif varyetesi için, bunların hiçbirinin üzerinde özdeş olarak sıfır olmayan bir doğrusal form vardır. $Z_i$ üzerinde sıfır olan doğrusal formlar $S_1$'in bir has doğrusal alt uzayını oluşturur. $k$ sonsuz olduğundan $S_1$, sonlu sayıda has alt uzayın birleşimi değildir.

1. $L_0$, $X$'in hiçbir bileşeni üzerinde özdeş olarak sıfır olmayan bir doğrusal form olsun. @thm:vdim-hypersurface gereğince $X \cap V(L_0)$'ın her bileşeninin boyutu en çok $r - 1$'dir. Bunu, $X \cap V(L_0)$'ın hiçbir bileşeni üzerinde özdeş olarak sıfır olmayan bir $L_1$ formuyla yineleyin ve böyle sürdürün. $r + 1$ adımdan sonra geriye bir şey kalmaz, dolayısıyla $X \cap V(L_0, \dots, L_r) = \emptyset$ olur. $\Lambda = V(L_0, \dots, L_r)$ doğrusal alt uzayının boyutu en az $n - r - 1$'dir. $X$ ile kesişmediğinden 2. madde gereğince boyutu $n - r$'den küçüktür. Demek ki $n - r - 1$'dir.
2. $\Lambda$, boyutu $s \ge n - r$ olan bir doğrusal alt uzay ve $X_1$, $X$'in boyutu $r$ olan bir bileşeni olsun. O zaman $r + s \ge n$'dir, dolayısıyla @thm:vdim-intersection gereğince $X_1 \cap \Lambda \ne \emptyset$ olur.
3. $M = \mathbb{A}^{(r + 1)(n + 1)}$ olsun. $X \times M$ içinde $L_0(x) = \dots = L_r(x) = 0$ olan bütün $(x, (L_0, \dots, L_r))$'lerin $Z$ kümesi kapalıdır, çünkü bu denklemler $x$'e göre homojendir ve $L_i$'lerin katsayılarına göre polinomdur (@prop:mrat-product). @thm:mrat-complete gereğince $Z$'nin $M$ içindeki görüntüsü kapalıdır. Görüntü, $X$ içinde ortak sıfırı olan listelerden oluşur. Demek ki öteki listeler bir açık küme oluşturur ve 1. madde gereğince bu küme boş değildir.
:::

::: solution exr:vdim-two-quadrics
*$C$'den geçen kuadrikler.* $S_2$, $x, y, z, w$ değişkenli kuadratik formların, boyutu $10$ olan uzayı olsun. $x = s^3$, $y = s^2t$, $z = st^2$, $w = t^3$ koyun. Bu, $S_2$'den, derecesi $6$ olan ikili formların boyutu $7$ olan uzayına bir doğrusal dönüşüm verir. Her $s^{6 - i}t^i$ tek terimlisi dört tek terimliden ikisinin çarpımı olduğundan dönüşüm örtendir. Demek ki $C$ üzerinde sıfır olan kuadratik formlar, boyutu $3$ olan bir uzay oluşturur. @eq:vdim-three-quadrics içindeki üç form doğrusal bağımsızdır ve bu uzayın içindedir, dolayısıyla onun bir tabanıdır. İşaret farkıyla bunlar, satırları $\ell = (x, y, z)$ ve $\ell' = (y, z, w)$ olan matrisin $2 \times 2$ minörleridir. Bir determinantı birinci satırına göre açın. $C$'den geçen formların tam olarak, satırları $c \in k^3$, $\ell$ ve $\ell'$ olan $Q_c = \det(c, \ell, \ell')$ determinantları olduğunu ve $c \mapsto Q_c$'nin doğrusal ve birebir örten olduğunu görürüz.

*Bunlardan ikisi.* $C = V(Q_c, Q_{c'})$ olsun. $c$ ve $c'$ doğrusal bağımlı ise $Q_c$ ile $Q_{c'}$'nün sıfır kümesi bir kuadrik yüzey içerir ya da $\mathbb{P}^3$'tür. Boyutu en az $2$'dir, bu bir çelişkidir. Demek ki $c$ ve $c'$ bağımsızdır. $c \cdot v = c' \cdot v = 0$ olan bir $v \in k^3$, $v \ne 0$ vektörü vardır; burada nokta, koordinatların çarpımlarının toplamıdır. $\mathbb{P}^3$ içinde şu iki doğrusal denklemi ele alın:
$$ \ell \cdot v = v_1x + v_2y + v_3z = 0 , \qquad \ell' \cdot v = v_1y + v_2z + v_3w = 0 $$
Bunların ortak sıfırları bir $\Lambda$ doğrusu içerir. $\Lambda$'nın bir noktasında $c, \ell, \ell'$ vektörlerinin üçü de $a \cdot v = 0$ olan bütün $a \in k^3$'lerin düzlemindedir. Demek ki doğrusal bağımlıdırlar ve orada $Q_c = 0$'dır. Aynı biçimde $Q_{c'} = 0$'dır. Bu nedenle $\Lambda \subseteq V(Q_c, Q_{c'}) = C$ olur.

Ama $C$ hiçbir doğru içermez. Bir düzlem $C$ ile en çok üç noktada kesişir (@ex:pvar-planes-cubic). $\Lambda$'yı içeren bir düzlemin $C$ ile sonsuz sayıda ortak noktası olurdu. Bu çelişki, iki kuadratik formun sıfır kümesinin hiçbir zaman $C$ olmadığını gösterir.
:::

::: solution exr:vdim-lang-weil
2\. madde, @sec:vdim-computing kısmında aktarılan ve bu kitapta ispatlanmayan Lang ve Weil teoremini kullanır. 1\. ve 3. maddeler tam ispatlardır.

1. $X$, $f_1, \dots, f_h \in \mathbb{F}_q[x_1, \dots, x_n]$'nin sıfır kümesi ve $A = \mathbb{F}_q[x_1, \dots, x_n]/(f_1, \dots, f_h)$ olsun. $X \ne \emptyset$ olduğundan $A \ne 0$'dır. $\mathbb{F}_q$ cismi üzerinde Noether normalleştirmesi gereğince (A7, @prop:nlst-finite-field-normalization), $\mathbb{F}_q$ üzerinde cebirsel bağımsız olan ve $A$'nın $\mathbb{F}_q[y_1, \dots, y_d]$ üzerinde sonlu olmasını sağlayan $y_1, \dots, y_d \in A$ vardır. Şimdi $\mathbb{F}_q$'dan $k$'ye geçin. $A_k = k[x_1, \dots, x_n]/(f_1, \dots, f_h)$ halkası $k[y_1, \dots, y_d]$ üzerinde sonludur ve $y_i$'ler cebirsel bağımsız kalır: $A$'nın $\mathbb{F}_q$ üzerindeki bir tabanı, $A_k$'nin $k$ üzerinde bir tabanıdır. Demek ki $\dim A_k = d$'dir (A7, @cor:nlst-polynomial-dimension). $A_k$ ve $k[X]$ halkaları yalnızca nilpotent elemanlarla ayrılır, dolayısıyla asal idealleri aynıdır ve $d = r$ olur. Her $x_i$ koordinatı, katsayıları $\mathbb{F}_q[y_1, \dots, y_r]$ içinde olan, bir $d_i$ dereceli monik bir denklemi sağlar. $X(\mathbb{F}_{q^m})$'nin bir noktasında $y_1, \dots, y_r$'nin değerleri $\mathbb{F}_{q^m}$ içindedir, dolayısıyla en çok $q^{mr}$ değer listesi vardır. Her liste için en çok $c = d_1 \cdots d_n$ nokta vardır. Demek ki $\lvert X(\mathbb{F}_{q^m}) \rvert \le c\, q^{mr}$ olur.
2. $X_1, \dots, X_l$ boyutu $r$ olan bileşenler ve $X_{l + 1}, \dots, X_t$ ötekiler olsun. $X$'in, $\sum_{i \le l} \lvert X_i(\mathbb{F}_{q^m}) \rvert$ içinde tam olarak bir kez sayılmayan bir noktası, $i < j \le l$ olan bir $X_i \cap X_j$'nin ya da $j > l$ olan bir $X_j$'nin içindedir. Bütün bu kümeler $\mathbb{F}_q$ üzerindeki polinomların sıfır kümeleridir ve boyutları en çok $r - 1$'dir. 1\. madde gereğince bir $c_1$ sabiti için hepsinin birlikte en çok $c_1q^{m(r - 1)}$ noktası vardır. Bir nokta en çok $l$ kez sayılır, dolayısıyla şu geçerlidir:
$$ \Bigl\lvert \, \lvert X(\mathbb{F}_{q^m}) \rvert - \sum_{i \le l} \lvert X_i(\mathbb{F}_{q^m}) \rvert \, \Bigr\rvert \le l\,c_1q^{m(r - 1)} . $$
$i \le l$ olan her $X_i$, $k$ üzerinde indirgenemezdir. Lang ve Weil teoremi gereğince $\lvert X_i(\mathbb{F}_{q^m}) \rvert$ ile $q^{mr}$ arasındaki fark, en çok $q^{m(r - 1/2)}$'nin bir sabit katıdır. Bu $l$ eşitsizliği ve yukarıdakini toplayın.
3. $a^2 = -b^2$ olan bir $(a, b) \ne (0, 0)$ noktasında $b \ne 0$ ve $(a/b)^2 = -1$'dir. $\mathbb{F}_{3^m}^\times$ grubu, mertebesi $3^m - 1$ olan devirli bir gruptur, dolayısıyla ancak ve ancak $4$, $3^m - 1$'i bölüyorsa, yani $m$ çift sayı ise mertebesi $4$ olan bir eleman içerir. Tek sayı olan $m$ için tek bir nokta vardır. Çift sayı olan $m$ için küme, $i^2 = -1$ olmak üzere $x = iy$ ve $x = -iy$ doğrularından oluşur, dolayısıyla $2 \cdot 3^m - 1$ noktası vardır. Burada $r = 1$'dir ve nokta sayısının $3^m$'den farkı iki durumda da $3^m - 1$'dir. Büyük $m$ için bu, $c \cdot 3^{m/2}$'yi aşar. Varyete $\mathbb{F}_3$ üzerinde indirgenemezdir, ama $k$ üzerinde indirgenemez değildir. İki bileşen $\mathbb{F}_3$ üzerindeki polinomların sıfır kümeleri değildir, dolayısıyla 2. madde de uygulanmaz.
:::

::: solution exr:vdim-n-hypersurfaces
İspat tamdır. Eisenbud ve Evans'ın fikrini izler: her seferinde bir form kötü kümeyi küçültür.

1. $X \ne \emptyset$ olduğundan koordinatları $p = [0 : \dots : 0 : 1] \in X$ olacak biçimde seçebiliriz. $S' = k[x_0, \dots, x_{n - 1}]$ ve $S = S'[x_n]$ koyun. $C_B$ kümesi $p$'den ve ilk $n$ koordinatı $B$'nin bir noktasını veren bütün noktalardan oluşur. $B = \mathbb{P}^{n - 1}$ için $C_B = \mathbb{P}^n$ ve $\dim B + 1 = n$ olur. Demek ki bu $B$ için iddia, teoremin kendisidir.
2. $B$ indirgenemez ve $P \subseteq S'$ onun asal ideali olsun. Bir $h \in S$ formu, katsayıları $S'$ içinde olan, $x_n$ değişkenli bir polinomdur. Aynı polinomun, katsayıları $S'/P$ tamlık bölgesinde alınmış hâli için $\bar{h}$ yazarız. Bütün $h \in I(X)$ formları için $\bar{h} = 0$ ise $C_B \subseteq X$ olur ve $g = 0$ ile $B' = \emptyset$ iş görür. Değilse $\bar{g} \ne 0$ olan ve $\bar{g}$'nin $x_n$'ye göre $e$ derecesinin olabildiğince küçük olduğu bir $g \in I(X)$ formu seçin. $\rho \in S'$, sınıfı $\bar{g}$'nin başkatsayısı olan bir form olsun; demek ki $\rho \notin P$'dir. $h \in I(X)$ bir form olsun. Kalanlı bölme, bir $N$ için şunu verir:
$$ \bar\rho^N\bar{h} = u\,\bar{g} + v , \qquad u, v \in (S'/P)[x_n] , \quad \deg v < e . $$
$u$ ve $v$'yi homojen alabiliriz. $u$'yu $S$ içindeki bir forma kaldırın. O zaman $v$, $I(X)$ içinde olan $\rho^Nh - ug$ formunun sınıfıdır. $e$'nin seçimi gereğince $v = 0$ elde ederiz. $x \ne p$, $C_B$'nin $\rho(x) \ne 0$ ve $g(x) = 0$ olan bir noktası olsun. $P$'deki polinomlar $x$'te sıfırdır, dolayısıyla sınıflarla hesaplayabiliriz ve $\rho(x)^Nh(x) = u(x)g(x) = 0$ olur. Demek ki her $h \in I(X)$ formu için $h(x) = 0$ ve $x \in X$ olur. Demek ki $B' = B \cap V(\rho)$ için $g$, $C_{B'}$'nün dışında yeter.
3. İddiayı $d = \dim B$ üzerinde tümevarımla ispatlayalım. $d = -1$ için $C_B = \{ p \} \subseteq X$'tir ve hiçbir form gerekmez. $d \ge 0$ ve $B_1, \dots, B_l$, $B$'nin bileşenleri olsun. Adım 2 her $B_i$ için bir $g_i \in I(X)$ formu ve bir $\rho_i \in S'$ formu verir; $g_i = 0$ ise $\rho_i = 1$'dir. Her $i$ için, $j \ne i$ olan bütün $B_j$'ler üzerinde sıfır olan, ama $B_i$ üzerinde özdeş olarak sıfır olmayan bir $h_i \in S'$ formu seçin. $B_j \not\supseteq B_i$ olduğundan böyle bir form vardır. Her $j$ için bir form alıp bunları çarpın. Hiçbir $B_i$ üzerinde özdeş olarak sıfır olmayan bir $L \in S'$ doğrusal formu seçin. Şimdi şunu koyun:
$$ g = \sum_{i = 1}^l L^{m_i}h_ig_i , $$
burada $m_i \ge 0$ sayıları, sıfırdan farklı bütün terimleri aynı dereceden formlar yapar. O zaman $g \in I(X)$ olur. $C_{B_i}$ üzerinde yalnızca indisi $i$ olan terim kalır.

$B' = \bigcup_i B_i \cap V(\rho_ih_iL)$ olsun. Bu kapalı bir kümedir. $B_i$'nin ideali asaldır ve $\rho_i$, $h_i$, $L$'den hiçbirini içermez. Demek ki $B_i \cap V(\rho_ih_iL) \ne B_i$ ve $\dim B' \le d - 1$ olur. Tümevarımla $I(X)$ içinde, $C_{B'}$ içindeki ortak sıfırları $X \cap C_{B'}$'nün noktaları olan $d$ form vardır (daha azı yetiyorsa $0$ formunu ekleyin). $g$ ile birlikte bunlar $I(X)$ içinde $d + 1$ formdur. $x \in C_B$ bunların bir ortak sıfırı olsun. $x = p$ ya da $x \in C_{B'}$ ise $x \in X$'tir. Değilse $\pi(x)$ bir $B_i$'nin içindedir ve $V(\rho_ih_iL)$'nin içinde değildir. O zaman $0 = g(x) = L(x)^{m_i}h_i(x)g_i(x)$ eşitliği $g_i(x) = 0$ verir ve adım 2 gereğince $x \in X$ olur. Bu, iddiayı ispatlar.
:::

::: solution exr:vdim-monomials
1. @alg:vdim-monomial algoritmasının programı ve bütün noktaların bir listesi şu tabloyu verir.

| $n$ | $\dim P_n$ | $q = 2$ | $q = 3$ | $q = 5$ |
| --- | --- | --- | --- | --- |
| 2 | 1 | 3 | 5 | 9 |
| 3 | 2 | 5 | 11 | 29 |
| 4 | 2 | 8 | 21 | 65 |
| 5 | 3 | 13 | 43 | 181 |
| 6 | 3 | 21 | 85 | 441 |

2. Bir nokta, ancak ve ancak komşu iki koordinatın ikisinin birden $0$'dan farklı olduğu bir yer yoksa $P_n$'nin içindedir. $x_n = 0$ ise ilk $n - 1$ koordinat $P_{n - 1}$'in herhangi bir noktasını oluşturur. $x_n \ne 0$ ise $x_n$ için $q - 1$ değer vardır, o zaman $x_{n - 1} = 0$'dır ve ilk $n - 2$ koordinat $P_{n - 2}$'nin herhangi bir noktasını oluşturur. Demek ki şu geçerlidir:
$$ N_n(q) = N_{n - 1}(q) + (q - 1)N_{n - 2}(q) , \qquad N_0 = 1 , \quad N_1 = q , $$
burada $P_1 = \mathbb{A}^1$'dir ve $P_0$ bir noktadır. Bu şunu verir:
$$ \begin{aligned} N_2 &= 2q - 1 , & N_3 &= q^2 + q - 1 , & N_4 &= 3q^2 - 2q , \\ N_5 &= q^3 + 3q^2 - 4q + 1 , & N_6 &= 4q^3 - 2q^2 - 2q + 1 . \end{aligned} $$
$q = 2, 3, 5$ için değerler tabloyla uyuşur. $N_n$'nin derecesi $\dim P_n$'dir. Başkatsayı, en büyük boyutlu bileşenlerin, yani içinde komşu bulunmayan $\dim P_n$ elemanlı değişken kümelerinin sayısıdır. $n = 4$ için bunlar $\{ x_1, x_3 \}$, $\{ x_1, x_4 \}$ ve $\{ x_2, x_4 \}$'tür. Bu, @exr:vdim-lang-weil alıştırmasının 2. maddesiyle uyuşur.
:::

::: solution exr:vdim-lean
```lean
import Mathlib.Topology.KrullDimension

example {X : Type*} [TopologicalSpace X] (Y : Set X) :
    topologicalKrullDim Y ≤ topologicalKrullDim X :=
  Topology.IsInducing.topologicalKrullDim_le Topology.IsInducing.subtypeVal
```

`Subtype.val : Y → X` içerme dönüşümü `Y`'nin topolojisini indükler. Lemma, `Y`'nin indirgenemez kapalı bir alt kümesini `X` içindeki kapanışına gönderir. Bu dönüşüm, @thm:vdim-trdeg teoreminin ispatındaki gibi, kesin kapsamaları korur, dolayısıyla `Y` içindeki bir zincir `X` içinde aynı uzunlukta bir zincir verir.
:::
