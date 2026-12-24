---
title: Kesişim sayısı
source: content/G9-differential-topology/03-intersection-mod-2/02-mint-number.md
source_hash: "1ca588c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Transversal bir dönüşümün noktalarını sayarız ve paritenin yalnızca dönüşümün homotopi sınıfına bağlı olduğunu ispatlarız. Bu bölümdeki bütün manifoldlar pürüzsüzdür. “Sınırı olan” sözü geçmeyen bir manifoldun sınırı yoktur. Boş küme her boyuttan bir manifolddur.

## Tanım

::: definition def:mint-intersection-number (Mod 2 kesişim sayısı) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$X$ ve $N$ sınırı olmayan manifoldlar, $X$ de kompakt olsun. $Z \subseteq N$, sınırı olmayan ve $N$'nin kapalı bir alt kümesi olan bir altmanifold olsun ve $\dim X + \dim Z = \dim N$ olsun. $f \colon X \to N$ sürekli olsun. $f$'ye homotop ve $Z$'ye transversal olan pürüzsüz bir $g$ dönüşümü seçin. $f$ ile $Z$'nin **mod 2 kesişim sayısı** (intersection number modulo 2), şu koşulu sağlayan $I_2(f, Z) \in \{0, 1\}$ sayısıdır:
$$ I_2(f, Z) \equiv \# g^{-1}(Z) \pmod 2 . $$ {#eq:mint-number}
$\dim S + \dim Z = \dim N$ koşulunu sağlayan kompakt bir $S \subseteq N$ altmanifoldu ve onun $i$ içerme dönüşümü için $S \cdot Z = I_2(i, Z)$ yazarız.
:::

*Böyle bir $g$ vardır ve sayı sonludur.* @thm:trnv-whitney-approximation gereğince $f$ pürüzsüz bir dönüşüme homotoptur, @thm:trnv-homotopy gereğince de bu dönüşüm transversal bir $g$ dönüşümüne homotoptur. @thm:trnv-preimage-boundary gereğince $g^{-1}(Z)$ kümesi $\dim X - \operatorname{codim} Z = 0$ boyutlu bir manifolddur ve kompakttır. $0$ boyutlu kompakt bir manifold sonlu bir kümedir. Paritenin $g$'ye bağlı olmadığını aşağıdaki @thm:mint-homotopy söyler.

*$f$'nin kendisiyle saymak.* $f$, $f^{-1}(Z)$ yakınında pürüzsüz ve orada $Z$'ye transversal olsun. O zaman $I_2(f, Z) \equiv \# f^{-1}(Z)$ olur. Bunu görmek için $f^{-1}(Z)$'nin öyle bir kapalı $A$ komşuluğunu seçin ki $f$, $A$ yakınında pürüzsüz olsun. Kompakt $f(X \setminus \operatorname{int} A)$ kümesi kapalı $Z$ kümesiyle kesişmez, bu yüzden $Z$'ye uzaklığı pozitiftir. @thm:trnv-whitney-approximation gereğince $f$, $A$ üzerinde $f$'ye eşit olan ve $f$'den farkı bu uzaklıktan küçük olan pürüzsüz bir dönüşüme homotoptur. Bu dönüşümün $Z$ üzerindeki noktaları $f$'ninkilerle aynıdır. Özel olarak, $f(X)$ ile $Z$ kesişmiyorsa sayı $0$'dır.

*Küçük durumlar.* $X$ ya da $Z$ boşsa sayı $0$'dır. $\dim X = 0$ ise $X$ sonlu bir kümedir ve $Z$'nin boyutu $N$'nin boyutuna eşittir. Bu yüzden $Z$ hem açık hem kapalıdır, yani $N$'nin bileşenlerinin bir birleşimidir. Her dönüşüm ona transversaldir ve $I_2(f, Z)$, $X$'in bu bileşenlerdeki noktalarının sayısının paritesidir. $\dim Z = 0$ ise $Z$ yalıtılmış noktalardan oluşan kapalı bir kümedir ve @sec:mint-degree bir nokta durumunu ele alır.

## Homotop dönüşümler

::: theorem thm:mint-homotopy (Sayı bir homotopi değişmezidir) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$X$, $N$ ve $Z$, @def:mint-intersection-number içindeki gibi olsun.

1. $g_0, g_1 \colon X \to N$ pürüzsüz, homotop ve $Z$'ye transversal ise $\# g_0^{-1}(Z) \equiv \# g_1^{-1}(Z) \pmod 2$ olur.
2. Bu yüzden $I_2(f, Z)$ iyi tanımlıdır ve homotop sürekli dönüşümlerin sayısı aynıdır.
:::

::: proof
1. @cor:trnv-smooth-homotopy gereğince öyle bir pürüzsüz $G \colon X \times \mathbb{R} \to N$ dönüşümü vardır ki $t \leq 0$ için $G(x, t) = g_0(x)$ ve $t \geq 1$ için $G(x, t) = g_1(x)$ olur. $W = X \times [0, 1]$ olsun. $X$'in sınırı olmadığı için $W$'nin köşesi yoktur. $W$, sınırı $X \times \{0\}$ ve $X \times \{1\}$ kopyalarından oluşan kompakt bir manifolddur. Bu kopyalar üzerinde $G$, $g_0$ ve $g_1$'dir, bu yüzden $\partial (G|_W) \pitchfork Z$ olur. @cor:trnv-fixed-boundary gereğince $H \pitchfork Z$ ve $\partial W$ yakınında $H = G$ olan pürüzsüz bir $H \colon W \to N$ vardır.

@thm:trnv-preimage-boundary gereğince $L = H^{-1}(Z)$ kümesi sınırı olan kompakt bir manifolddur. Boyutu $\dim X + 1 - \operatorname{codim} Z = 1$'dir. Sınırı $L \cap \partial W$'dir ve $g_0^{-1}(Z) \times \{0\}$ ile $g_1^{-1}(Z) \times \{1\}$ kümelerinden oluşur. @prop:pou-one-manifolds gereğince $1$ boyutlu kompakt bir manifoldun sınır noktalarının sayısı çifttir. Bu yüzden $\# g_0^{-1}(Z) + \# g_1^{-1}(Z)$ çifttir.

2. Tanımın $f$ için izin verdiği iki $g_0$ ve $g_1$ dönüşümünün her ikisi de $f$'ye homotoptur, bu yüzden birbirlerine homotopturlar. Madde 1 gereğince aynı pariteyi verirler. $f$ ve $f'$ homotop ise $f$ için olan bir $g$ dönüşümü $f'$ için de böyle bir dönüşümdür.
:::

@fig:mint-homotopy ispattaki eğrileri gösteriyor. Bir yay aynı dönüşümün iki noktasını birleştirebilir. O zaman bu iki kesişme homotopi sırasında birbirini götürebilir.

::: figure fig:mint-homotopy {fig=g9-mint-homotopy width=0.9}
Bir $X$ çemberi için $X \times [0, 1]$ içindeki $L = H^{-1}(Z)$ kümesi. Çember, uçları yapıştırılmış bir doğru parçası olarak çizilmiştir. $g_0$ dönüşümünün $Z$ üzerinde beş, $g_1$'in ise üç noktası vardır. Üç yay bir yandan öbür yana gider, bir yay kendi yanına döner ve bir bileşen bir çemberdir. Yaylar sekiz uç noktayı ikişer ikişer eşleştirir.
:::

::: pitfall pit:mint-hypotheses (Noktalar kaçabilir)
Her iki tür kompaktlık da gereklidir.

*$X$ kompakt değil.* $X = N = \mathbb{R}$ ve $Z = \{0\}$ olsun. $x \mapsto x$ ve $x \mapsto e^x$ dönüşümleri $Z$'ye transversaldir ve $(1 - t)x + te^x$ ile homotopturlar. Birincisinin $Z$ üzerinde bir noktası vardır, ikincisinin ise hiç yoktur. $0 < t < 1$ için $(1 - t)x + te^x = 0$ denkleminin bir çözümü vardır ve $t \to 1$ iken bu çözüm $-\infty$'a gider.

*$Z$ kapalı değil.* $N = \mathbb{R}^2$ içinde $Z = (0, \infty) \times \{0\}$ olsun ve $X$, $(c, 0)$ merkezli $1$ yarıçaplı çember olsun. $c = 0$ için $X$, $Z$ ile yalnızca $(1, 0)$ noktasında kesişir. $c = -2$ için $Z$ ile kesişmez. $-1$ yakınındaki $c$ için kesişme, $Z$'de olmayan $(0, 0)$ noktasına gider.
:::

::: lemma lem:mint-constant (Bir noktaya giden dönüşümler) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$X$, $N$ ve $Z$, @def:mint-intersection-number içindeki gibi olsun, $\dim X \geq 1$ olsun ve $f$ sabit bir dönüşüme homotop olsun. O zaman $I_2(f, Z) = 0$ olur.
:::

::: proof
$f$, değeri $p$ olan sabit dönüşüme homotop olsun. $Z$'nin koboyutu $\dim X \geq 1$'dir, bu yüzden $Z$, $N$'nin boş olmayan hiçbir açık kümesini içermez. Dolayısıyla $p$'nin her bağlantılı komşuluğu bir $q \notin Z$ noktası içerir. $p$'den $q$'ya giden bir yol, bir sabit dönüşümden öbürüne bir homotopidir. Değeri $q$ olan sabit dönüşüm $Z$'ye transversaldir ve $Z$ üzerinde hiç noktası yoktur.
:::

## Simit üzerinde düz eğriler

::: example ex:mint-torus (Altı sayı)
$1$'den büyük ortak böleni olmayan $c$ ve $d$ tam sayıları için $Z_{(c,d)}$, $\mathbf{0}$ ve $(c, d)$'den geçen doğrunun $T^2 = \mathbb{R}^2/\mathbb{Z}^2$ içindeki görüntüsü olsun. Bu bir çemberdir ve $s \mapsto s(c, d)$, $0 \leq s < 1$ için onu bir kez dolaşır. $f \colon S^1 \to T^2$, $(a, b)$ sınıfından bir ilmek olsun. $f$, düzlemdeki doğru parçalarından oluşan bir homotopiyle $t \mapsto t(a, b)$ ilmeğine homotoptur.

$\det \begin{pmatrix} a & c \\ b & d \end{pmatrix} = ad - bc \neq 0$ ise düz ilmek $Z_{(c,d)}$'ye transversaldir. $Z_{(c, d)}$ üzerindeki noktalar, $s$ ve $t$ sayıları $[0, 1)$ içinde olmak üzere $t(a, b) - s(c, d) \in \mathbb{Z}^2$ koşulunun çözümleridir. $A$, sütunları $(a, b)$ ve $-(c, d)$ olan matris olsun. Çözümler $A^{-1}\mathbb{Z}^2/\mathbb{Z}^2$ grubunun elemanlarıdır ve bu grup $\mathbb{Z}^2 / A\mathbb{Z}^2$ grubuna izomorftur. Bu grubun $|\det A|$ elemanı vardır. $ad - bc = 0$ ise düz ilmeğin bir ötelemesi $Z_{(c, d)}$ ile kesişmez. Bu yüzden bütün durumlarda şu geçerlidir:
$$ I_2(f, Z_{(c, d)}) \equiv ad - bc \pmod 2 . $$ {#eq:mint-torus}
$(1, 0)$, $(0, 1)$, $(1, 1)$ ve $(2, 1)$ sınıfları için bu, altı sayı verir.

| sınıflar | $\lvert ad - bc \rvert$ | $I_2$ |
| --- | --- | --- |
| $(1, 0)$ ve $(0, 1)$ | 1 | 1 |
| $(1, 0)$ ve $(1, 1)$ | 1 | 1 |
| $(1, 0)$ ve $(2, 1)$ | 1 | 1 |
| $(0, 1)$ ve $(1, 1)$ | 1 | 1 |
| $(0, 1)$ ve $(2, 1)$ | 2 | 0 |
| $(1, 1)$ ve $(2, 1)$ | 1 | 1 |

Bir sınıf ikilisinin sayısı yalnızca sınıfların mod $2$ değerlerine bağlıdır ve $(2, 1) \equiv (0, 1)$ olur. @sec:mint-computing kısmındaki program düz ilmeklerin kesişmelerini sayar ve aynı altı sayıyı bulur. Bükülmüş ilmekler için de aynı pariteleri bulur.
:::

Örnekte iki eğrinin rolleri değiş tokuş edilebilir. Bu genel bir olgudur ve ispatı iki dönüşüm için de bir sayı verir.

::: proposition prop:mint-symmetry (İki dönüşüm) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$X$ ve $Y$ kompakt, $N$ bir manifold, hiçbirinin sınırı olmasın ve $\dim X + \dim Y = \dim N$ olsun. $\Delta \subset N \times N$ köşegen olsun. Sürekli $f \colon X \to N$ ve $g \colon Y \to N$ dönüşümleri için şöyle tanımlayalım:
$$ I_2(f, g) = I_2(f \times g, \Delta) , \qquad (f \times g)(x, y) = (f(x), g(y)) . $$ {#eq:mint-two-maps}

1. $I_2(f, g) = I_2(g, f)$ olur ve sayı yalnızca $f$ ile $g$'nin homotopi sınıflarına bağlıdır.
2. $g$, kompakt bir $Z$ altmanifoldunun içerme dönüşümü ise $I_2(f, g) = I_2(f, Z)$ olur. Bu yüzden kompakt $S$ ve $Z$ altmanifoldları için $S \cdot Z = Z \cdot S$ olur.
:::

::: proof
Boyutlar uyar, çünkü $\Delta$'nın boyutu $\dim N$'dir ve $\Delta$ kapalıdır. Madde 1 için çarpanları değiş tokuş edin: $N \times N$'nin $(p, q) \mapsto (q, p)$ dönüşümü $\Delta$'yı kendisine gönderir. $f$ ve $g$'nin homotopileri $f \times g$'nin bir homotopisini verir.

Madde 2 için, bir homotopi yardımıyla, $f$ pürüzsüz ve $Z$'ye transversal olsun. $f(x) = z$ koşulunu sağlayan $(x, z)$ noktaları $x \in f^{-1}(Z)$ noktalarına karşılık gelir. Böyle bir noktada $V = T_zN$, $A = df_x(T_xX)$ ve $B = T_zZ$ olsun. Bir $(u, w) \in V \times V$ ikilisi, ancak ve ancak $u - w = a - b$ ise bir $(a, b) \in A \times B$ ikilisi ile bir $(v, v)$ ikilisinin toplamıdır. Bu yüzden $f \times g$, $(x, z)$ noktasında ancak ve ancak $A + B = V$ ise $\Delta$'ya transversaldir ve bu eşitlik geçerlidir. Demek ki her iki sayı da aynı noktaları sayar.
:::

::: proposition prop:mint-torus-loops (Simit üzerinde iki ilmek) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$f$ ve $g$, $T^2$ üzerinde $(a, b)$ ve $(c, d)$ sınıflarından ilmekler olsun; burada $a, b, c, d$ herhangi tam sayılardır. O zaman $I_2(f, g) \equiv ad - bc \pmod 2$ olur.
:::

::: proof
Homotopiler yardımıyla $f(t) = t(a, b)$ ve $g(s) = s(c, d)$ olsun. $ad - bc \neq 0$ ise $f(t) = g(s)$ koşulunu sağlayan $(t, s)$ ikilileri @ex:mint-torus içindeki grubu oluşturur ve bu grubun, böyle bütün tam sayılar için, $|ad - bc|$ elemanı vardır. $(a, b)$ ve $(c, d)$ vektörleri düzlemi gerer, bu yüzden $f \times g$, son ispattaki gibi, her ikilide $\Delta$'ya transversaldir.

$ad - bc = 0$ ise her iki vektör de bir $\mathbf{e} \neq \mathbf{0}$ tam sayı vektörünün katlarıdır. $\det(\mathbf{e}, \mathbf{p}) = \frac12$ olacak şekilde bir $\mathbf{p} \in \mathbb{R}^2$ seçin. $\mathbb{Z}^2 + \mathbb{R}\mathbf{e}$ üzerinde $\det(\mathbf{e}, \cdot)$ fonksiyonu yalnızca tam sayı değerler alır, bu yüzden bu küme $\mathbf{p}$'yi içermez. Dolayısıyla $f$'ye homotop olan $f + \mathbf{p}$ ötelemesi $g$ ile kesişmez ve sayı $0$'dır.
:::

## Genişleyen dönüşümler

::: theorem thm:mint-boundary (Genişleyen dönüşümler) {lean="none: Mathlib has no transversality of maps to a submanifold"}
$W$, sınırı $X = \partial W$ olan kompakt bir manifold, $N$ sınırı olmayan bir manifold ve $Z \subseteq N$, sınırı olmayan ve kapalı bir alt küme olan bir altmanifold olsun; $\dim X + \dim Z = \dim N$ olsun. $f \colon X \to N$ sürekli bir $F \colon W \to N$ dönüşümüne genişliyorsa $I_2(f, Z) = 0$ olur.
:::

::: proof
@thm:trnv-whitney-approximation gereğince $F$ pürüzsüz bir dönüşüme homotoptur, @thm:trnv-homotopy gereğince de bu dönüşüm, $H \pitchfork Z$ ve $\partial H \pitchfork Z$ koşullarını sağlayan pürüzsüz bir $H \colon W \to N$ dönüşümüne homotoptur. $\partial H$ kısıtlaması $f$'ye homotoptur, bu yüzden $I_2(f, Z) \equiv \# (\partial H)^{-1}(Z)$ olur. @thm:trnv-preimage-boundary gereğince $H^{-1}(Z)$, sınırı $(\partial H)^{-1}(Z)$ olan $1$ boyutlu kompakt bir manifolddur. Bu yüzden @prop:pou-one-manifolds gereğince sayı çifttir.
:::

@fig:mint-boundary, teoremi sınırı üç çemberden oluşan bir $W$ yüzeyi için gösteriyor. Bir çemberin sayısı tek olabilir. Üç sayının toplamı çifttir.

::: figure fig:mint-boundary {fig=g9-mint-boundary width=0.75}
İki delikli bir disk, $W$, ve içindeki $H^{-1}(Z)$ yayları. Dış çemberin üç, sol deliğin bir, sağ deliğin iki uç noktası vardır. Yaylar altısını da ikişer ikişer eşleştirir.
:::

::: example ex:mint-plane-curves (Düzlemde eğriler)
$f \colon S^1 \to \mathbb{R}^2$, kendisiyle kesişen ya da kesişmeyen kapalı bir eğri olsun ve $Z \subset \mathbb{R}^2$, kapalı bir alt küme ve $1$ boyutlu bir altmanifold olsun, örneğin bir çember ya da bir doğru. $F(r\mathbf{u}) = r f(\mathbf{u})$ formülü $f$'yi $D^2$ diskine genişletir, bu yüzden $I_2(f, Z) = 0$ olur. $r f(\mathbf{u})$ doğru parçaları, $\mathbf{o} = \mathbf{0}$ için @sec:mint-opening kısmındaki üçgenlerdir. Kendileriyle kesişen iki kapalı $f$ ve $g$ eğrisi için de $I_2(f, g) = 0$ olur. Çünkü $f$, değeri kompakt $g(S^1)$ kümesinin dışında olan sabit bir dönüşüme homotoptur. Bu dönüşüm için $f \times g$, $\Delta$ ile kesişmez ve @prop:mint-symmetry içindeki madde 1 iddiayı verir. Aynı şekilde $\mathbb{R}^3$ içindeki kapalı bir eğri, transversal iseler, kapalı bir yüzeyle çift sayıda noktada kesişir.
:::

::: check chk:mint-number
1. Simit üzerinde $(3, 5)$ sınıfından bir ilmeğin $Z_{(1, 2)}$ ile mod 2 sayısını hesaplayın. Düz ilmeklerin kaç kesişmesi vardır?
2. $f \colon S^1 \to S^1 \times \mathbb{R}$, $f(\mathbf{u}) = (\mathbf{u}, 0)$ olsun ve $Z = \{\mathbf{p}\} \times \mathbb{R}$ olsun. $I_2(f, Z)$'yi bulun. $f$ diske genişler mi?
3. @thm:mint-homotopy teoreminin ispatında neden yalnızca uzaklık anlamında $G$'ye yakın bir $H$ yetmez de $\partial W$ üzerinde $H = G$ olması gerekir?
:::
