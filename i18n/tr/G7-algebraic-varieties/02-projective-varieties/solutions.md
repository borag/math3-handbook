---
title: "Çözümler"
source: content/G7-algebraic-varieties/02-projective-varieties/solutions.md
source_hash: "21765fb7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pvar-opening
1. $x = 0$ için $(0, -1)$'i, $x = 1$ için $(1, 0)$'ı verir.
2. Doğru, $2x + 3y = 5z$ düzlemini gerer. $z = 0$ ile $(3, -2, 0)$'dan geçen doğruyu elde ederiz.
3. $z = 1$ düzlemi. Koninin $z = 0$ olan doğrularını kaçırır. Orada $x^2 + y^2 = 0$'dır, dolayısıyla bunlar $(1, i, 0)$ ve $(1, -i, 0)$'dan geçen doğrulardır.
:::

::: answer chk:pvar-space
1. $y \ne 0$ ve $z \ne 0$ parçalarındadır. Birincisinde $(x, z) = (0, 2)$, ikincisinde $(x, y) = (0, \tfrac12)$'dir.
2. Denklemlerin farkı $z = 0$'dır ve o zaman $x = -y$'dir. Nokta $[1 : -1 : 0]$'dır.
3. $\mathbb{P}^4$'te boyutu en az $2 + 2 - 4 = 0$ olan bir doğrusal alt uzayda, dolayısıyla en az bir noktada kesişirler. $2 + 2 = 5 - 1$ olduğundan $\mathbb{P}^5$'te ayrık olabilirler. Ayrıksalar, dışlarındaki her noktadan ikisini de kesen yalnız bir doğru geçer.
:::

::: answer chk:pvar-varieties
1. Birincisi $(x, y^2)$'dir; formlar tarafından üretilir, dolayısıyla homojendir. İkincisi değildir. $x + y^2$'yi içerir, ama $x$'i içermez, çünkü $x + y^2$'nin sıfırdan farklı her katının derecesi en az $2$'dir.
2. $\mathbb{A}^2$'de $0$'dan geçen üç doğrunun birleşimidir.
3. $\binom{2 + 3}{2} = 10$.
:::

::: answer chk:pvar-nullstellensatz
1. Bir $x^ay^b$ tek terimlisi ancak ve ancak $a \le 2$ ve $b \le 1$ ise idealde değildir. Böyle bir tek terimlinin en büyük derecesi $3$'tür, dolayısıyla $d = 4$'tür.
2. Sıfırlar $[1 : 0]$ ve $[0 : 1]$'dir. İdeal $(xy)$'dir: radikaldir ve $(xy)^2 = x^2y \cdot y$ verilen idealdedir.
3. $y = 0$ ile $x^3 - xz^2 = x(x - z)(x + z) = 0$ elde ederiz. Noktalar $[0 : 0 : 1]$, $[1 : 0 : 1]$ ve $[-1 : 0 : 1]$'dir. Karakteristik $2$'de son ikisi aynıdır.
:::

::: answer chk:pvar-closure
1. $y^2z = x^3 + x^2z$. $z = 0$ için $x^3 = 0$ elde ederiz, dolayısıyla sonsuzdaki tek nokta $[0 : 1 : 0]$'dır.
2. Kapanış $yz^3 = x^4$'tür ve $y = 1$, $z^3 = x^4$ verir.
3. Örneğin $F = xz$. $V(F) \cap \mathbb{A}^2$ kümesi $x = 0$ doğrusudur ve kapanışı $V(x)$'tir; sonsuzdaki doğrunun geri kalanını içermez.
:::

::: answer chk:pvar-quadrics
1. Ranklar $4$ ve $2$'dir.
2. @lem:pvar-pgl gereğince, $\lambda \ne 0$ olmak üzere $\lambda I$ matrisleri.
3. Tepenin boyutu $n - r = 0$'dır. Tek bir noktadır.
:::

::: answer chk:pvar-twisted-cubic
1. Denklem $s^3 = t^3$'tür, dolayısıyla $t/s$ bir üçüncü birim köktür. $\omega = e^{2\pi i/3}$ ile noktalar $[1 : 1 : 1 : 1]$, $[1 : \omega : \omega^2 : 1]$ ve $[1 : \omega^2 : \omega : 1]$'dir.
2. Hayır. İlk üç nokta $z = 0$ doğrusunun üzerindedir.
3. $z = 0$ doğrusu noktaların üçünü içerir, dolayısıyla koniğin bir parçasıdır. Öteki parça, öteki iki noktadan geçen $x = y$ doğrusudur. Konik $z(x - y) = 0$'dır.
:::

::: answer chk:pvar-computing
1. $15$ nokta; bir düzlemin ise $7$ noktası vardır.
2. $7$ nokta, çünkü $x = 0$ olan tek nokta $[0 : 0 : 1]$'dir.
3. $\mathbb{F}_3$'te $-1$ elemanı bir kare değildir, dolayısıyla $x^2 + y^2 = 0$, $x = y = 0$'ı ve tek bir noktayı, $[0 : 0 : 1]$'i verir. $x^2 - y^2$ formu, $2 \cdot 3 + 1 = 7$ noktalı iki doğru verir.
:::

## Alıştırmalar

::: solution exr:pvar-hyperbola-infinity
@cor:pvar-hypersurface-closure gereğince kapanış $x^2 - y^2 = z^2$'dir. $z = 0$ için $(x - y)(x + y) = 0$ elde ederiz, dolayısıyla sonsuzdaki noktalar $[1 : 1 : 0]$ ve $[1 : -1 : 0]$, yani asimptotların yönleridir. Karakteristik $2$'de bunlar tek bir noktadır. Orada $x^2 - y^2 - 1 = (x + y + 1)^2$'dir ve “hiperbol” bir doğrudur.
:::

::: solution exr:pvar-parabola-tangent
Kapanış $x^2 = yz$'dir. $z = 0$ için $x^2 = 0$ elde ederiz, dolayısıyla tek ortak nokta, iki kez sayılan $[0 : 1 : 0]$'dır. $(x, z)$ koordinatlarıyla $y = 1$ parçasında eğri $z = x^2$, nokta orijin ve sonsuzdaki doğru $z = 0$'dır. Bu, $z = x^2$ parabolünün orijindeki teğetidir, çünkü $x^2$'nin türevi $x = 0$'da $0$'dır.
:::

::: solution exr:pvar-space-f3
@prop:pvar-count-space gereğince $\mathbb{P}^3(\mathbb{F}_3)$'ün $1 + 3 + 9 + 27 = 40$ noktası, bir düzlemin $1 + 3 + 9 = 13$ noktası vardır. Bir $p$ noktasını sabit tutun. Öteki $39$ noktanın her biri $p$'den geçen yalnız bir doğrunun üzerindedir ve böyle her doğrunun $4$ noktası, dolayısıyla $3$ başka noktası vardır. Bu, $39/3 = 13$ doğru verir.
:::

::: solution exr:pvar-rank-xyz
Simetrik matrisin köşegeninde $0$, bütün öteki yerlerinde $\tfrac12$ vardır. Determinantı $2 \cdot (\tfrac12)^3 = \tfrac14 \ne 0$'dır, dolayısıyla rank $3$'tür. @thm:pvar-quadrics teoreminin 3. maddesi gereğince form, iki doğrusal formun çarpımı değildir.
:::

::: solution exr:pvar-homogeneous-ideal
$J$ homojen olsun. $J$'nin elemanlarının homojen parçaları $J$'dedir ve her eleman, parçalarının toplamıdır. Demek ki bu formlar $J$'yi üretir. Tersine $J$, dereceleri $d_j$ olan $G_j$ formları tarafından üretilsin. Bir eleman, sonlu sayıda terimle $f = \sum_j h_jG_j$'dir. Derecesi $e$ olan parçası $\sum_j (h_j)_{e - d_j}G_j$'dir; burada $(h_j)_i$, $h_j$'nin derecesi $i$ olan parçasıdır. Bu, $J$'dedir.

$\operatorname{char} k \ne 2$ ise ideal $2x$ ve $2y^2$'yi içerir, dolayısıyla $(x, y^2)$'dir ve homojendir. $\operatorname{char} k = 2$ ise iki üreteç eşittir ve ideal $(x + y^2)$'dir. $x + y^2$'nin sıfırdan farklı her katının derecesi en az $2$'dir, dolayısıyla $x$ idealde değildir. İdeal homojen değildir.
:::

::: solution exr:pvar-ideal-homogeneous
1. $f = \sum_d f_d$, $I(X)$'te olsun ve $a$, $X$'in bir noktasının bir koordinat vektörü olsun. $K$'deki her $\lambda \ne 0$ için $\lambda a$ vektörü aynı noktanın bir koordinat vektörüdür. Demek ki $0 = f(\lambda a) = \sum_d f_d(a)\lambda^d$'dir. Bu, $\lambda$'nın sonsuz sayıda sıfırı olan bir polinomudur, dolayısıyla bütün $f_d(a)$ katsayıları $0$'dır. O hâlde her $d$ için $f_d \in I(X)$'tir.
2. $\mathbb{F}_2$'nin sıfırdan farklı tek elemanı $1$'dir, dolayısıyla noktanın tek koordinat vektörü $(1, 0)$'dır. $x^2 + x$ polinomu orada sıfır olur, homojen parçaları $x^2$ ve $x$ ise sıfır olmaz.
:::

::: solution exr:pvar-linear
$L = \mathbb{P}(V)$ ve $M = \mathbb{P}(W)$ olsun. Varsayımlar $V \cap W = 0$ ve $\dim V + \dim W = (\dim L + 1) + (\dim M + 1) = n + 1$ olduğunu söyler. Demek ki $k^{n + 1} = V \oplus W$'dir. $p = [a]$, $L \cup M$'nin dışında olsun ve $v \in V$ ve $w \in W$ olmak üzere $a = v + w$ yazın. $p$, $M$'de ve $L$'de olmadığından ikisi de sıfırdan farklıdır. $\mathbb{P}(\operatorname{span}(v, w))$ doğrusu $p$'yi, $L$'nin $[v]$ noktasını ve $M$'nin $[w]$ noktasını içerir.

Şimdi $N$, $p$'den geçen ve $L$'yi $[v']$'de, $M$'yi $[w']$'de kesen herhangi bir doğru olsun. Bu iki nokta farklıdır, dolayısıyla $N = \mathbb{P}(\operatorname{span}(v', w'))$ ve $a = \alpha v' + \beta w'$'dür. $a$'nın $V \oplus W$'deki ayrışımı biriciktir, dolayısıyla $v = \alpha v'$ ve $w = \beta w'$'dür. O hâlde $N$ yukarıdaki doğrudur. Bir $\alpha v + \beta w$ vektörü yalnızca $\beta = 0$ için $V$'dedir, dolayısıyla $[v]$, $L$'nin doğru üzerindeki tek noktasıdır, $[w]$ ise $M$'nin tek noktasıdır.
:::

::: solution exr:pvar-irreducible-cone
$X \ne \emptyset$ olduğundan $I(X) \ne S$'dir ve @prop:pvar-cone gereğince $I(X)$, $C(X)$'in idealidir.

*$C(X)$ ancak ve ancak $I(X)$ asal ise indirgenemezdir.* Bu, @thm:avar-dictionary teoreminin 2. maddesidir.

*$I(X)$ asal ise $X$ indirgenemezdir.* $X_i \ne X$ kapalı kümeleriyle $X = X_1 \cup X_2$ olsun. $X_i = V(I(X_i))$ olduğundan $I(X)$'te olmayan $F_i \in I(X_i)$ formları vardır. $F_1F_2$ çarpımı $X$ üzerinde sıfır olur, dolayısıyla $I(X)$'tedir ve $I(X)$ asal değildir.

*$X$ indirgenemez ise $I(X)$ asaldır.* $fg \in I(X)$ olduğunu, ama $f$ ile $g$'nin $I(X)$'te olmadığını varsayalım. $f$ ve $g$'den, $I(X)$'te olan bütün homojen parçaları çıkarın. Çarpım $I(X)$'te kalır ve artık en yüksek dereceli $f_d$ ve $g_e$ parçaları $I(X)$'te değildir. $fg$'nin en yüksek dereceli parçası $f_dg_e$'dir ve $I(X)$ homojen olduğundan $I(X)$'tedir. Demek ki $X$, $X \cap V(f_d)$ ve $X \cap V(g_e)$ kapalı alt kümelerinin birleşimidir ve hiçbiri $X$ değildir. Bu bir çelişkidir.
:::

::: solution exr:pvar-closure-irreducible
@prop:pvar-pieces gereğince $\mathbb{A}^n$'nin topolojisi, $\mathbb{P}^n$'nin bir alt kümesi olarak taşıdığı topolojidir.

1. $X$ indirgenemez olsun ve kapalı kümelerle $\overline{X} = Y_1 \cup Y_2$ olsun. O zaman $X = (X \cap Y_1) \cup (X \cap Y_2)$, dolayısıyla diyelim ki $X \subseteq Y_1$'dir. $Y_1$ kapalı olduğundan $\overline{X} \subseteq Y_1$'dir.
2. $\overline{X_1} \cup \dots \cup \overline{X_r}$ birleşimi kapalıdır, $X$'i içerir ve $\overline{X}$'in içindedir. Demek ki $\overline{X}$'tir. 1\. madde gereğince her $\overline{X_i}$ indirgenemezdir. $\overline{X_i} \subseteq \overline{X_j}$ ise $\mathbb{A}^n$ ile kesiştirir ve @thm:pvar-closure gereğince $X_i \subseteq X_j$ elde ederiz, dolayısıyla $i = j$'dir. Birleşimi $\overline{X}$ olan ve aralarında kapsama bulunmayan indirgenemez kapalı kümeler, indirgenemez bileşenlerdir (@sec:avar-components). Her $\overline{X_i}$, boş olmayan $X_i \subseteq \mathbb{A}^n$ kümesini içerir, dolayısıyla $H_\infty$'un içinde değildir.
:::

::: solution exr:pvar-cubic-ideal
1. Üç form modülünde $x_1^2 \equiv x_0x_2$, $x_1x_2 \equiv x_0x_3$ ve $x_2^2 \equiv x_1x_3$'tür. $x_1$ ve $x_2$'nin birlikte en az iki kez geçtiği bir tek terimli alın. $x_1^2$, $x_1x_2$ ya da $x_2^2$'yi içerir ve denkliği kullanırız. $x_1$ ve $x_2$ çarpanlarının sayısı $1$ ya da $2$ azalır. Sonlu sayıda adımdan sonra böyle en çok bir çarpan kalır.
2. Üç form $I(C)$'dedir. $F \in I(C)$, derecesi $d$ olan bir form olsun. 1\. madde gereğince $F \equiv G$'dir; burada $G$, listedeki tek terimlilerin bir bileşimidir ve $G \in I(C)$'dir. $x_i = s^{3 - i}t^i$ koyun. Listenin tek terimlileri şu hâli alır:
$$ x_0^ax_3^b \mapsto s^{3a}t^{3b} , \qquad x_0^ax_1x_3^b \mapsto s^{3a + 2}t^{3b + 1} , \qquad x_0^ax_2x_3^b \mapsto s^{3a + 1}t^{3b + 2} . $$
Bunlar $s$ ve $t$'nin farklı tek terimlileridir: $t$'nin üssü, $3$ modülünde, türü verir ve sonra üsler $a$ ile $b$'yi verir. Demek ki $G$'nin katsayıları, $G(s^3, s^2t, st^2, t^3)$ polinomunun katsayılarıdır. Bu polinom bütün $s, t \in k$ için sıfır olur, dolayısıyla $0$'dır. O hâlde $G = 0$ ve $F \in (Q_1, Q_2, Q_3)$'tür. $I(C)$ formlar tarafından üretildiğinden iki ideal eşittir.
3. $C$'nin bir noktasının her koordinat vektörü $(s^3, s^2t, st^2, t^3)$ biçimindedir: $\lambda = \mu^3$ ile $\lambda(s^3, s^2t, st^2, t^3)$, $(\mu s, \mu t)$'nin vektörüdür. Demek ki bir $f$ polinomu ancak ve ancak $k[s, t]$'de $f(s^3, s^2t, st^2, t^3) = 0$ ise $I(C)$'dedir. Demek ki $I(C)$, $S$'den $k[s, t]$'ye bir halka homomorfizmasının çekirdeğidir. $S/I(C)$ bölüm halkası bir tamlık bölgesinin bir alt halkasına izomorftur ve bir tamlık bölgesidir.
:::

::: solution exr:pvar-frames
1. Metin, $[e_0], \dots, [e_n], [u]$'yu $p_0, \dots, p_{n + 1}$'e taşıyan bir $T_0$ projektif dönüşümü verir. $T$ bütün $p_i$'leri sabit bırakıyorsa $T_0^{-1}TT_0$, $[e_0], \dots, [e_n], [u]$'yu sabit bırakır. $A$ onun matrisi olsun. O zaman $Ae_i = \lambda_ie_i$ ve $Au = \mu u$'dur. Ama $Au = \sum_i \lambda_ie_i$'dir, dolayısıyla bütün $\lambda_i = \mu$'dür ve dönüşüm birim dönüşümdür. Demek ki $T$ birim dönüşümdür. $T$ ve $T'$'nün ikisi de her $i$ için $p_i$'yi $q_i$'ye taşıyorsa $T^{-1}T'$ bütün $p_i$'leri sabit bırakır ve $T = T'$'dür.
2. Birinci nokta için $q^2 + q + 1$, ikincisi için $q^2 + q$ seçim vardır. Üçüncüsü, bunlardan geçen doğrunun üzerinde olmamalıdır; bu, $q^2$ seçim bırakır. Dördüncüsü, ikişer ikişer üç farklı noktada kesişen üç doğrunun üzerinde olmamalıdır. Bunların birlikte $3(q + 1) - 3 = 3q$ noktası vardır; bu, $q^2 + q + 1 - 3q = (q - 1)^2$ seçim bırakır. @prop:pvar-frames önermesinin ispatı ve 1. madde her cisim üzerinde geçerlidir. Demek ki $\mathrm{PGL}_3(\mathbb{F}_q)$'nun her liste için yalnız bir elemanı vardır: standart listeyi ona taşıyan dönüşüm. Dolayısıyla
$$ |\mathrm{PGL}_3(\mathbb{F}_q)| = (q^2 + q + 1)(q^2 + q)\,q^2(q - 1)^2 . $$
$q = 2$ için bu, $7 \cdot 6 \cdot 4 \cdot 1 = 168$'dir.
:::

::: solution exr:pvar-char-two
1. $1 \ne 0$ olduğundan $p$ noktası $X$'in üzerinde değildir. $p$ ve $[0 : b : c]$'den geçen doğrunun öteki noktaları, $t \in k$ olmak üzere $[t : b : c]$'dir. Böyle bir nokta $t^2 = bc$ olduğunda $X$'in üzerindedir. Karakteristik $2$'de $t^2 = e^2$ denklemi $(t - e)^2 = 0$ der, dolayısıyla $k$'nin her elemanının yalnız bir karekökü vardır. Demek ki yalnız bir nokta vardır.
2. $p$'nin bu özelliği olsun. $p = [1 : 0 : 0]$ olan koordinatlar seçin ve $Q = \alpha x^2 + x\,\ell(y, z) + g(y, z)$ yazın. $\alpha = 0$ ise $p$ koniğin üzerindedir ve $\ell \ne 0$'dır, çünkü aksi hâlde rank en çok $2$'dir. $\ell(b, c) \ne 0$ için $p$ ve $[0 : b : c]$'den geçen doğru, $t = -g(b, c)/\ell(b, c)$ ile, ikinci bir nokta içerir. Bu bir çelişkidir. $\alpha \ne 0$ ise her $(b, c) \ne 0$ için $\alpha t^2 + \ell(b, c)t + g(b, c)$'nin yalnız bir $t$ sıfırı vardır. Demek ki $\ell(b, c)^2 - 4\alpha g(b, c)$ diskriminantı $0$'dır. $k$ sonsuz olduğundan polinomlar olarak $\ell^2 = 4\alpha g$'dir. O zaman $Q = \alpha\bigl(x + \ell/(2\alpha)\bigr)^2$'dir ve bunun rankı $1$'dir.
:::

::: solution exr:pvar-transversals
*Her noktadan tek bir doğru.* $p \in L_1$ olsun. $L_2$ ve $L_3$ doğruları ayrıktır, $1 + 1 = 3 - 1$'dir ve $p$ hiçbirinin üzerinde değildir. @prop:pvar-linear önermesinin 2. maddesi gereğince $p$'den geçen ve $L_2$ ile $L_3$'ü kesen yalnız bir $T_p$ doğrusu vardır. Üçünü de kesen bir doğru $L_1$ değildir, çünkü $L_1$, $L_2$'yi kesmez. Demek ki $L_1$'i tek bir $p$ noktasında keser ve $T_p$'dir.

*Doğrular aykırıdır ve birleşim bir kuadriktir.* $L_i = \mathbb{P}(V_i)$ olsun. O zaman $k^4 = V_1 \oplus V_2$'dir. $k^4$'ün $V_3$ düzlemi $V_1$ ve $V_2$ ile yalnızca $0$'da kesişir. Demek ki her $v \in V_1$ için $v + g(v) \in V_3$ olan yalnız bir $g(v) \in V_2$ vardır ve $g : V_1 \to V_2$ bir izomorfizmadır. $T_{[v]}$ doğrusu $\mathbb{P}(\operatorname{span}(v, g(v)))$'dir, çünkü bu doğru $[v]$, $[g(v)]$ ve $[v + g(v)]$'yi içerir. Sıfırdan farklı $v, w \in V_1$ için $\alpha v + \beta g(v) = \alpha'w + \beta'g(w) \ne 0$ ise $\alpha v = \alpha'w$ ve $\beta v = \beta'w$, dolayısıyla $[v] = [w]$'dir. O hâlde farklı $T_{[v]}$ ve $T_{[w]}$ doğruları aykırıdır.

$V_1$'in bir $e_1, e_2$ tabanını alın ve bir vektörü $x_0e_1 + x_1e_2 + x_2g(e_1) + x_3g(e_2)$ olarak yazın. $v = v_1e_1 + v_2e_2$ için $T_{[v]}$'nin noktalarının koordinatları $(\alpha v_1, \alpha v_2, \beta v_1, \beta v_2)$'dir. Bunlar şunu sağlar:
$$ x_0x_3 - x_1x_2 = 0 . $$
Tersine, bir vektör bu denklemi sağlıyorsa $(x_0, x_1)$ ve $(x_2, x_3)$ doğrusal bağımlıdır, dolayısıyla tek bir $(v_1, v_2) \ne 0$ vektörünün katlarıdır. Demek ki doğruların birleşimi bu kuadriktir. Simetrik matrisinin determinantı $\tfrac1{16} \ne 0$'dır ve rank $4$'tür.
:::

::: solution exr:pvar-four-points
Bir projektif dönüşüm ideali, üreteçlerin sayısını ve derecelerini koruyan tersinir bir doğrusal yerine koymayla değiştirir. Demek ki @prop:pvar-frames gereğince $X = \{ [1 : 0 : 0], [0 : 1 : 0], [0 : 0 : 1], [1 : 1 : 1] \}$ alabiliriz. Şunlar alınsın:
$$ G_1 = xy - xz , \qquad G_2 = xy - yz . $$
İkisi de $X$ üzerinde sıfır olur. $J = (G_1, G_2)$ olsun; böylece $J$ modülünde $xy \equiv xz \equiv yz$'dir.

*Tek terimliler.* Değişkenlerin en az ikisini içeren bir tek terimliye karışık diyelim. $d \ge 2$ üzerinde tümevarımla, derecesi $d$ olan bütün karışık tek terimlilerin $J$ modülünde denk olduğunu gösteririz. $d = 2$ için bu, yukarıdaki satırdır. $d$ için geçerli olsun ve $m$, derecesi $d$ olan bir karışık tek terimli olsun. O zaman
$$ mx \equiv y^{d - 1}z \cdot x = y^{d - 1} \cdot xz \equiv y^{d - 1} \cdot yz \equiv my , \qquad mz \equiv x^{d - 1}y \cdot z = x^{d - 1} \cdot yz \equiv x^{d - 1} \cdot xy \equiv mx . $$
Derecesi $d + 1 \ge 3$ olan bir karışık tek terimli, derecesi $d$ olan bir karışık tek terimli ile bir değişkenin çarpımıdır. Demek ki bunların hepsi denktir.

*Formlar.* $F \in I(X)$, derecesi $d$ olan bir form olsun. $d = 0$ için $F = 0$'dır. $d = 1$ için ilk üç noktadaki sıfırlar $F = 0$ verir. $d \ge 2$ için
$$ F \equiv \alpha x^d + \beta y^d + \gamma z^d + \delta\, x^{d - 1}y \pmod J . $$
Sağ taraf $X$ üzerinde sıfır olur. İlk üç nokta $\alpha = \beta = \gamma = 0$, sonra $[1 : 1 : 1]$, $\delta = 0$ verir. Demek ki $F \in J$ ve $I(X) = J$'dir.
:::

::: solution exr:pvar-pappus
$P_{ij} = A_iB_j \cap A_jB_i$ yazın. $D(x, y, 1)$ noktalarının afin parçasını, sonsuzdaki doğrusu $D(x, y, 0)$ noktalarından oluşmak üzere, kullanırız. $D(x, y, 1)$ ve $D(x', y', 1)$'den geçen doğrunun sonsuzdaki noktası $D(x - x', y - y', 0)$'dır.

*Bir ölçüt.* $\ell$, $y = 0$ doğrusu ve $m$, $x = 0$ doğrusu olsun. $a_i, b_i \ne 0$ olmak üzere $A_i = (a_i, 0)$ ve $B_i = (0, b_i)$ olsun. $A_iB_j$'nin sonsuzdaki noktası $D(a_i, -b_j, 0)$, $A_jB_i$'ninki $D(a_j, -b_i, 0)$'dır. Bunlar ancak ve ancak bir $\lambda \in D$ için $\lambda a_i = a_j$ ve $\lambda b_j = b_i$ ise eşittir. Demek ki
$$ P_{ij} \text{ sonsuzdadır} \iff a_ja_i^{-1} = b_ib_j^{-1} . $$

*Pappus teoremi $pr = rp$ verir.* $p$ ve $r$, $D$'nin sıfırdan farklı elemanları olsun. $p = 1$, $r = 1$ ya da $rp = 1$ ise bunlar değişmelidir. Aksi hâlde şunları koyun:
$$ a_1 = 1 , \quad a_2 = p , \quad a_3 = rp , \qquad b_1 = pr , \quad b_2 = r , \quad b_3 = 1 . $$
$a_i$'ler farklıdır, $b_i$'ler de öyle. $a_2a_1^{-1} = p = b_1b_2^{-1}$ ve $a_3a_2^{-1} = r = b_2b_3^{-1}$'dir. Demek ki ölçüt gereğince $P_{12}$ ve $P_{23}$ noktaları sonsuzdadır. Bunlar $D(1, -r, 0)$ ve $D(p, -1, 0) = D(1, -p^{-1}, 0)$'dır ve $rp \ne 1$ olduğundan farklıdır. Pappus teoremi gereğince $P_{13}$, bunlardan geçen doğrunun, yani sonsuzdaki doğrunun üzerindedir. Demek ki $a_3a_1^{-1} = b_1b_3^{-1}$, yani $rp = pr$'dir. O hâlde $D$ değişmelidir.

*Bir cisim Pappus teoremini sağlar.* $D$ değişmeli olsun. $P_{12} = P_{23}$ ise ispatlanacak bir şey yoktur. Aksi hâlde $h$, $P_{12}$ ve $P_{23}$'ten geçen doğru olsun. $P_{13} \in h$ olduğunu göstermeliyiz.

Hiçbir $A_i$ ve hiçbir $B_i$, $h$'nin üzerinde değildir. Önce, $P_{ij}$; $A_i, A_j, B_i, B_j$'nin hiçbiri değildir: $A_jB_i$ doğrusu $\ell$'yi yalnızca $A_j$'de, $m$'yi yalnızca $B_i$'de keser, $A_iB_j$ için ise bu noktalar $A_i$ ve $B_j$'dir. $A_1 \in h$ ise $h = A_1P_{12} = A_1B_2$'dir. $P_{23}$ noktası $h$'nin ve $A_3B_2$'nin üzerindedir, dolayısıyla $B_2$'dir; bu bir çelişkidir. $A_3 \in h$ durumu, $1$ ile $3$'ün yerleri değiştirilince aynıdır. $A_2 \in h$ ise $h = A_2P_{12} = A_2B_1$ ve $h = A_2P_{23} = A_2B_3$'tür, ama bu doğrular farklıdır. $B_i$'ler için $A$ ve $B$ harflerinin yerlerini değiştirin.

$O = \ell \cap m$ olsun. $h$'nin sonsuzdaki $z = 0$ doğrusu olduğu koordinatlar seçeriz.

- $O \notin h$ ise $h$, $\ell$ ve $m$'nin denklemleri bağımsız doğrusal formlardır ve $\ell$ ile $m$'yi ölçütteki gibi alabiliriz. Değişmeli bir $D$'de ölçüt, $P_{ij}$'nin ancak ve ancak $a_ib_i = a_jb_j$ ise sonsuzda olduğunu söyler. Bu, $12$ ve $23$ çiftleri için geçerlidir, dolayısıyla $a_1b_1 = a_2b_2 = a_3b_3$'tür ve $P_{13}$ sonsuzdadır.
- $O \in h$ ise $\ell$ ile $m$ bu parçada paraleldir ve $y = 0$ ve $y = 1$ denklemlerini alabiliriz. $A_i = (a_i, 0)$ ve $B_i = (b_i, 1)$ olsun. $A_iB_j$ doğrusunun sonsuzdaki noktası $D(b_j - a_i, 1, 0)$'dır. Demek ki $P_{ij}$ ancak ve ancak $b_j - a_i = b_i - a_j$ ise, yani $a_i + b_i = a_j + b_j$ ise sonsuzdadır. Yine $12$ ve $23$ çiftleri $13$ çiftini verir.
:::

::: solution exr:pvar-rational-normal-curve
Tersinir bir matris bir $F_0, \dots, F_n$ tabanını bir tabana taşıdığından, bir projektif dönüşüm bir rasyonel normal eğriyi bir rasyonel normal eğriye taşır. $p_0, \dots, p_{n + 2}$ noktalar olsun. @prop:pvar-frames gereğince şunu varsayabiliriz:
$$ p_i = [e_i] \ (0 \le i \le n) , \qquad p_{n + 1} = [1 : \dots : 1] , \qquad p_{n + 2} = [a_0 : \dots : a_n] . $$
$a_i = 0$ ise $x_i = 0$ hiperdüzlemi $p_{n + 2}$'yi ve $j \le n$, $j \ne i$ olan $n$ tane $p_j$ noktasını içerir. $i \ne j$ olmak üzere $a_i = a_j$ ise $x_i = x_j$ hiperdüzlemi $p_{n + 1}$'i, $p_{n + 2}$'yi ve $p_0, \dots, p_n$ noktalarının $n - 1$ tanesini içerir. İkisi de olanaksızdır, dolayısıyla $a_i$'ler sıfırdan farklıdır ve birbirinden farklıdır. $b_i = 1/a_i$ olsun.

*Varlık.* $j$, $0$'dan $n$'ye kadar değişmek üzere $F_i = \prod_{j \ne i} (t - b_js)$ olsun. Bu, derecesi $n$ olan bir formdur. $l \ne i$ için $[1 : b_l]$'de $0$'dır ve $[1 : b_i]$'de $0$ değildir. Demek ki $F_0, \dots, F_n$ bağımsızdır ve $s, t$'nin derecesi $n$ olan formlarının boyutu $n + 1$ olduğundan bir tabandır. Eğri bütün noktalardan geçer:

- $[1 : b_i]$'de yalnızca $F_i$, $0$ değildir ve nokta $p_i$'dir;
- $[0 : 1]$'de bütün $F_i$'ler $1$'dir ve nokta $p_{n + 1}$'dir;
- $[1 : 0]$'da $F_i = \prod_{j \ne i}(-b_j)$'dir; bu, $1/b_i = a_i$'nin sabit bir katıdır ve nokta $p_{n + 2}$'dir.

*Biriciklik.* Tabanı $G_0, \dots, G_n$ olan bir rasyonel normal eğri noktalardan geçsin ve $\tau_i \in \mathbb{P}^1$, $p_i$'nin bir parametresi olsun. $\tau_i$'ler farklıdır. $\mathbb{P}^1$'in bir projektif dönüşümü parametreyi değiştirir ve eğriyi korur, dolayısıyla $\tau_{n + 1} = [0 : 1]$ ve $\tau_{n + 2} = [1 : 0]$ olduğunu varsayabiliriz. O zaman $i \le n$ için, $\beta_i \ne 0$ olmak üzere $\tau_i = [1 : \beta_i]$'dir. $G_i$ formunun derecesi $n$'dir ve $j \le n$, $j \ne i$ olan $n$ tane $\tau_j$ noktasında $0$'dır. Demek ki $G_i = c_i\prod_{j \ne i}(t - \beta_js)$'dir. $[0 : 1]$'de nokta $[c_0 : \dots : c_n] = p_{n + 1}$'dir, dolayısıyla bütün $c_i$'ler eşittir ve $c_i = 1$ alabiliriz. $[1 : 0]$'da nokta $[1/\beta_0 : \dots : 1/\beta_n] = p_{n + 2}$'dir. Demek ki $1/\beta_i = \lambda a_i$ olan, yani her $i$ için $\beta_i = b_i/\lambda$ olan bir $\lambda \ne 0$ vardır. Şimdi $G_i(\lambda s, t) = \prod_{j \ne i}(t - b_js) = F_i(s, t)$'dir. İki eğri yalnızca parametrenin bir değişikliğiyle farklıdır, dolayısıyla eşittir.
:::

::: solution exr:pvar-conics-f5
Bir programın çekirdeği, $\mathbb{P}^2(\mathbb{F}_5)$ üzerinde bir döngüyü saran, $\mathbb{P}^5(\mathbb{F}_5)$ üzerinde bir döngüdür. İkisi de @alg:pvar-count algoritmasını kullanır.

```go file=examples/G7/projective/projective.go region=by-rank
Count(5, p, func(a []int) int {
    q := Conic(a)
    points := Count(2, p, func(b []int) int { return q.At([3]int(b)) })
    classes[Class{q.Rank(p), points}]++
    return 0
})
```

Şu sayıları bulur.

| rank | nokta sayısı | konik sayısı |
|---|---|---|
| $1$ | $6$ | $31$ |
| $2$ | $11$ | $465$ |
| $2$ | $1$ | $310$ |
| $3$ | $6$ | $3100$ |

Toplam $(5^6 - 1)/4 = 3906$'dır. Elle, rankı $1$ olan bir konik, $31$ doğrudan biri için $\ell^2 = 0$'dır. Rankı $2$ olan ve bir çarpım olan bir konik iki farklı doğruyla verilir ve $\binom{31}{2} = 465$ çift vardır. Rankı $2$ olan öteki koniklerin tepesi $31$ noktadan biridir. Tepe $[1 : 0 : 0]$ ise form, bir çarpan farkıyla, $y$ ve $z$'nin derecesi $2$ olan indirgenemez bir formudur. Bunlar $\mathbb{F}_5$ üzerinde derecesi $2$ olan monik indirgenemez polinomlara karşılık gelir. Derecesi $2$ olan $25$ monik polinom vardır ve bunların $5 + \binom52 = 15$ tanesi çarpımdır, dolayısıyla $10$ tanesi indirgenemezdir. Bu, $31 \cdot 10 = 310$ verir. Geri kalan $3906 - 31 - 465 - 310 = 3100$ koniğin rankı $3$'tür.
:::

::: solution exr:pvar-homogenize-product
1. $d = \deg f$ ve $e = \deg g$ olsun. $fg$'nin derecesi $d + e$ olan parçası, $f$ ile $g$'nin en yüksek dereceli parçalarının çarpımıdır. $0$ değildir, çünkü bir cisim üzerindeki polinom halkası bir tamlık bölgesidir. Demek ki $\deg(fg) = d + e$'dir ve
$$ (fg)^{\mathrm{h}} = x_0^{d + e}\, f\!\left( \tfrac{x_1}{x_0}, \dots, \tfrac{x_n}{x_0} \right) g\!\left( \tfrac{x_1}{x_0}, \dots, \tfrac{x_n}{x_0} \right) = f^{\mathrm{h}} g^{\mathrm{h}} . $$
2. Lean'de iki adım `natDegree_mul` ve `Polynomial.homogenize_mul` lemmalarıdır; birincisi $f \ne 0$ ve $g \ne 0$ gerektirir.

```lean
import Mathlib

open Polynomial

example {k : Type*} [Field k] (f g : k[X]) :
    (f * g).homogenize (f * g).natDegree =
      f.homogenize f.natDegree * g.homogenize g.natDegree := by
  by_cases hf : f = 0
  · simp [hf]
  by_cases hg : g = 0
  · simp [hg]
  rw [natDegree_mul hf hg]
  exact homogenize_mul f g le_rfl le_rfl
```
:::
