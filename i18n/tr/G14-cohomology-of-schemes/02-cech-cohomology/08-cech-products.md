---
title: "Çarpımlar"
source: content/G14-cohomology-of-schemes/02-cech-cohomology/08-cech-products.md
source_hash: "52e5bf71"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kup çarpımı

Derecesi $a$ olan bir form ile derecesi $m$ olan eksik bir formun çarpımı, derecesi $a + m$ olan bir eksik form ya da $0$ verir. Bu, bir kesit ile $1$ derecesindeki bir sınıfın çarpımıdır. Şimdi bütün derecelerdeki sınıfları çarpıyoruz.

::: definition def:cech-cup (Kup çarpımı) {lean="none: the definition is left to a later pass, with the results that use it"}
$\mathfrak{U} = (U_i)_{i \in I}$ bir $X$ şemasının bir açık örtüsü, $\mathcal{F}$ ve $\mathcal{G}$ birer $\mathcal{O}_X$-modülü olsun. $c \in \check{C}_{\mathrm{full}}^p(\mathfrak{U}, \mathcal{F})$ ve $c' \in \check{C}_{\mathrm{full}}^q(\mathfrak{U}, \mathcal{G})$ için $c \cup c' \in \check{C}_{\mathrm{full}}^{p+q}(\mathfrak{U}, \mathcal{F} \otimes \mathcal{G})$ şu kozincir olsun:
$$ (c \cup c')_{i_0 \dots i_{p+q}} = c_{i_0 \dots i_p} \otimes c'_{i_p \dots i_{p+q}} , $$ {#eq:cech-cup}
burada iki çarpan da $U_{i_0 \dots i_{p+q}}$'ya kısıtlanır. $X$ ayrılmış, $\mathcal{F}$ ve $\mathcal{G}$ kuazi koherent ve $\mathfrak{U}$ afin olsun. **Demet kohomolojisinde kup çarpımı** (cup product in sheaf cohomology)
$$ \cup : H^p(X, \mathcal{F}) \times H^q(X, \mathcal{G}) \to H^{p+q}(X, \mathcal{F} \otimes \mathcal{G}) $$ {#eq:cech-cup-classes}
sınıfların $\kappa$ karşılaştırma dönüşümleri altındaki çarpımıdır.
:::

$i_p$ indisi iki çarpanda da geçer. Tanım anlamlıdır, çünkü şu eşitlik geçerlidir:
$$ d(c \cup c') = dc \cup c' + (-1)^p \, c \cup dc' . $$ {#eq:cech-leibniz}
Gerçekten de $dc \cup c'$ ile $(-1)^p c \cup dc'$'nün terimleri, $d(c \cup c')$'nün terimleri ve iki terim daha verir. Biri, birinci çarpımın son terimi olan $(-1)^{p+1}c_{i_0 \dots i_p} \otimes c'_{i_{p+1} \dots i_{p+q+1}}$'dir. Öteki, ikinci çarpımın ilk terimidir ve bunun negatifidir. Demek ki koçevrimlerin çarpımı bir koçevrimdir; çarpanlardan biri kosınır ise çarpım bir kosınırdır.

Artan bir dizinin parçaları artandır. Demek ki @eq:cech-cup, sıralı kozincirler için de bir formüldür ve geniş kompleksten sıralı komplekse kısıtlama çarpımları korur. $\mathbb{P}^1$'in $U_0$ ve $U_1$'den oluşan açık örtüsü için bir $s = (s_0, s_1)$ kesiti ile bir $c_{01}$ kozincirinin çarpımları $(s \cup c)_{01} = s_0 \otimes c_{01}$ ve $(c \cup s)_{01} = c_{01} \otimes s_1$'dir.

::: proposition prop:cech-cup (Kup çarpımının kuralları) {lean="none: the statement uses the cup product of sheaf cohomology, which Mathlib does not have"}
$X$ bir ayrılmış şema, $\mathcal{F}, \mathcal{G}, \mathcal{H}$, $X$ üzerinde kuazi koherent demetler, $\alpha \in H^p(X, \mathcal{F})$ ve $\beta \in H^q(X, \mathcal{G})$ olsun.

1. Çarpım afin örtüye bağlı değildir. $\Gamma(X, \mathcal{O}_X)$ üzerinde çift doğrusal, $\mathcal{F}$'de ve $\mathcal{G}$'de doğal ve birleşmelidir. Ayrılmış şemaların bir $h : X' \to X$ morfizması için $h^\ast(\alpha \cup \beta) = h^\ast\alpha \cup h^\ast\beta$'dır.
2. $\tau : \mathcal{F} \otimes \mathcal{G} \to \mathcal{G} \otimes \mathcal{F}$ çarpanların yerini değiştirsin. O zaman $\tau(\alpha \cup \beta) = (-1)^{pq} \, \beta \cup \alpha$'dır.
3. $0 \to \mathcal{F}' \to \mathcal{F} \to \mathcal{F}'' \to 0$, kuazi koherent demetlerin, $\otimes \, \mathcal{G}$'den sonra tam kalan bir tam dizisi olsun. $\alpha \in H^p(X, \mathcal{F}'')$ için $\delta(\alpha \cup \beta) = \delta(\alpha) \cup \beta$ ve $\delta(\beta \cup \alpha) = (-1)^q \, \beta \cup \delta(\alpha)$'dır.
:::

::: proof
*Madde 1.* @eq:cech-cup formülü, @eq:cech-refine içindeki $\lambda^\ast$ dönüşümleriyle değişmelidir. $(U_i)$ ve $(V_j)$ gibi iki afin örtünün ortak bir $(U_i \cap V_j)$ inceltmesi vardır ve $X$ ayrılmış olduğundan bu afindir. @prop:cech-map gereğince $\kappa$ inceltmeyle değişmelidir ve $\kappa$ üç açık örtünün hepsi için bir izomorfizmadır. Demek ki çarpımlar uyuşur. Sonraki üç kural kozincirler için geçerlidir. $h$ için $X'$'nün, $h^{-1}(\mathfrak{U})$'nun bir inceltmesi olan bir afin örtüsünü alın ve $h^\ast$'ın $\kappa$ ile ve inceltmelerle değişmeli olduğunu kullanın.

*Madde 2.* $s_p = (-1)^{p(p+1)/2}$ olsun ve $\rho : L_p(I) \to L_p(I)$'yi $\rho(i_0, \dots, i_p) = s_p \, (i_p, \dots, i_0)$ ile tanımlayın. Bir diziyi ters çevirip bir girdiyi atarsak $(-1)^k$ işareti $(-1)^{p-k}$'ye dönüşür. $s_p(-1)^p = s_{p-1}$ olduğundan $\partial\rho = \rho\partial$ elde ederiz. $\rho$ dönüşümü $S(i) = \{i\}$ tarafından taşınır ve $\varepsilon\rho = \varepsilon$'dur. @lem:cech-carried gereğince $\rho^\ast$ birim dönüşüme homotoptur, dolayısıyla kohomoloji üzerinde birim dönüşümdür. Dereceleri $p$ ve $q$ olan $c$ ve $c'$ kozincirleri ve $n = p + q$ için şu eşitlik geçerlidir:
$$ \tau\big((\rho^\ast(c \cup c'))_{i_0 \dots i_n}\big) = s_n \, c'_{i_q \dots i_0} \otimes c_{i_n \dots i_q} = s_n s_p s_q \, (\rho^\ast c' \cup \rho^\ast c)_{i_0 \dots i_n} . $$ {#eq:cech-reverse}
Son olarak $\frac{n(n+1)}{2} = \frac{p(p+1)}{2} + \frac{q(q+1)}{2} + pq$'dur, dolayısıyla $s_ns_ps_q = (-1)^{pq}$'dur.

*Madde 3.* $c''$, $\alpha$ için ve $b$, $\beta$ için bir koçevrim olsun. Afin şemalar üzerinde kesit almak iki yandan tam olduğundan $c''$, $\mathcal{F}$'de değerli bir $c$ kozincirinin görüntüsüdür; $dc$ ise $\mathcal{F}'$'de değerlidir ve $\delta(\alpha)$'yı temsil eder. O zaman $c \cup b$, $c'' \cup b$'nin bir kaldırmasıdır ve $db = 0$ olduğundan $d(c \cup b) = dc \cup b$'dir. Aynı biçimde $d(b \cup c) = (-1)^q \, b \cup dc$'dir.
:::

::: example ex:cech-pairing (Formlar ve eksik formlar)
$\mathbb{P}^1_k$ üzerinde $a \geq 0$ olsun.
$$ H^0(\mathbb{P}^1_k, \mathcal{O}(a)) \times H^1(\mathbb{P}^1_k, \mathcal{O}(-2-a)) \to H^1(\mathbb{P}^1_k, \mathcal{O}(-2)) $$ {#eq:cech-pairing}
çarpımının değerleri, tabanı $\frac{1}{xy}$ olan bir uzaydadır. Birinci uzayın tabanı $i + j = a$ olan $x^iy^j$'ler, ikincininki $i + j = a$ olan $x^{-i-1}y^{-j-1}$'lerdir. $x^iy^j$ ile $x^{-i'-1}y^{-j'-1}$'in çarpımı $i = i'$ için $\frac{1}{xy}$'dir. $i \neq i'$ için çarpımın üslerinden biri en az $0$'dır, dolayısıyla çarpım $0$'dır. İki taban birbirinin dualidir. Demek ki iki uzayın her biri ötekinin dual uzayıdır. Bu, bütün projektif uzaylar üzerinde geçerli olan bir dualitenin ilk durumudur.
:::

## Şemaların çarpımları

$k$ bir cisim, $X$ ve $Y$, $k$ üzerinde şemalar, $\mathrm{pr}_1$ ve $\mathrm{pr}_2$ ise $X \times_k Y$'nin izdüşümleri olsun. $X$ üzerindeki $\mathcal{F}$ ve $Y$ üzerindeki $\mathcal{G}$ için $\mathcal{F} \boxtimes \mathcal{G} = \mathrm{pr}_1^\ast\mathcal{F} \otimes \mathrm{pr}_2^\ast\mathcal{G}$ yazarız. $U = \operatorname{Spec} R$ ve $V = \operatorname{Spec} S$ afin ise ve $\mathcal{F}$, $\mathcal{G}$ demetleri $M$, $N$ modüllerine ait ise $\mathcal{F} \boxtimes \mathcal{G}$ şu modüle aittir:
$$ (M \otimes_k S) \otimes_{R \otimes_k S} (R \otimes_k N) = M \otimes_k N . $$ {#eq:cech-box}

$X$ ve $Y$ ayrılmış ise $X \times_k Y$ de ayrılmıştır (@prop:vlc-separated-rules).

::: theorem thm:cech-kunneth (Künneth formülü) {lean="none: the statement uses the cup product of sheaf cohomology, which Mathlib does not have"}
$X$ ve $Y$ bir $k$ cismi üzerinde kuazi kompakt ve ayrılmış şemalar, $\mathcal{F}$ ve $\mathcal{G}$ ise $X$ ve $Y$ üzerinde kuazi koherent demetler olsun. Her $n \geq 0$ için
$$ \bigoplus_{a+b=n} H^a(X, \mathcal{F}) \otimes_k H^b(Y, \mathcal{G}) \to H^n(X \times_k Y, \mathcal{F} \boxtimes \mathcal{G}) , \qquad \alpha \otimes \beta \mapsto \mathrm{pr}_1^\ast\alpha \cup \mathrm{pr}_2^\ast\beta , $$ {#eq:cech-kunneth}
dönüşümü bir izomorfizmadır.
:::

Afin kümelerin $U_i \times V_j$ çarpımları $X \times_k Y$'nin bir afin örtüsüdür. Ama bu açık örtünün Čech kompleksi, iki Čech kompleksinin tensör çarpımı değildir: $1$ derecesinde, iki indisin de değiştiği $(i_0, j_0)$, $(i_1, j_1)$ ikilileri için bir terimi vardır. Plan, $I$ ve $J$'nin ayrı dizilerinin bulunduğu bir çift kompleks almaktır. Onu çarpım açık örtüsünün Čech kompleksiyle karşılaştırırız ve kompleksler için Künneth teoremini kullanırız.

::: proof
*Çift kompleks.* $\mathfrak{U} = (U_i)_{i \in I}$ ve $\mathfrak{V} = (V_j)_{j \in J}$, $X$ ve $Y$'nin sonlu afin örtüleri olsun. $Z = X \times_k Y$ koyun ve $\mathfrak{W}$, $Z$'nin $U_i \times V_j$ kümelerinden oluşan açık örtüsü olsun. $Z$ üzerindeki bir $\mathcal{H}$ değişmeli grup demeti için, $I^{a+1}$ ve $J^{b+1}$'deki bütün diziler üzerinden,
$$ L^{a,b}(\mathcal{H}) = \prod \mathcal{H}(U_{i_0 \dots i_a} \times V_{j_0 \dots j_b}) , $$ {#eq:cech-double-cover-complex}
olsun; Čech diferansiyelleri $d_I$ ve $d_J$'dir. Toplam kompleksin diferansiyeli $d_I + (-1)^a d_J$'dir. $l \in L^{a,b}(\mathcal{H})$ ve $n = a + b$ için $\Phi(l) \in \check{C}_{\mathrm{full}}^n(\mathfrak{W}, \mathcal{H})$'yi şöyle tanımlayın:
$$ \Phi(l)_{(i_0, j_0) \dots (i_n, j_n)} = l_{i_0 \dots i_a ; \, j_a \dots j_n} . $$ {#eq:cech-front-back}
@eq:cech-leibniz için yapılan hesap $d\Phi(l) = \Phi(d_Il) + (-1)^a\Phi(d_Jl)$ olduğunu gösterir. Demek ki $\Phi : \operatorname{Tot} L(\mathcal{H}) \to \check{C}_{\mathrm{full}}^\bullet(\mathfrak{W}, \mathcal{H})$ bir kompleks dönüşümüdür.

*Gevşek $\mathcal{H}$ için $\Phi$ bir kuazi izomorfizmadır.* Sabit $i_0, \dots, i_a$ için $L^{a,\bullet}$ kompleksi, $U_{i_0 \dots i_a} \times Y$'nin $U_{i_0 \dots i_a} \times V_j$ kümelerinden oluşan açık örtülerinin geniş Čech komplekslerinin bir çarpımıdır. @thm:grss-cech teoreminin 1. maddesi ve @prop:cech-alternating gereğince yalnızca $0$ derecesinde kohomolojisi vardır ve bu $\prod \mathcal{H}(U_{i_0 \dots i_a} \times Y)$'dir. Bu gruplar, $Z$'nin $U_i \times Y$ kümelerinden oluşan açık örtüsünün geniş Čech kompleksini oluşturur; bunun da yalnızca $0$ derecesinde kohomolojisi vardır ve bu $\mathcal{H}(Z)$'dir. Demek ki @cor:chcx-rows-qis gereğince $\mathcal{H}(Z) \to \operatorname{Tot} L(\mathcal{H})$ bir kuazi izomorfizmadır. $\mathcal{H}(Z) \to \check{C}_{\mathrm{full}}^\bullet(\mathfrak{W}, \mathcal{H})$ de öyledir ve $\Phi$ bu iki dönüşümle değişmelidir.

*Kuazi koherent $\mathcal{H}$ için $\Phi$ bir kuazi izomorfizmadır.* İki kompleksteki bütün kümeler afindir. Demek ki $\mathcal{H} \to \mathcal{C}^\bullet(\mathcal{H})$'nin bunların her biri üzerindeki kesitleri, @thm:cech-affine gereğince, bir tam dizi oluşturur. Buradan $L(\mathcal{H})$ ve $\check{C}_{\mathrm{full}}(\mathfrak{W}, \mathcal{H})$'nin, $\mathcal{C}^\bullet(\mathcal{H})$'de değerli toplam komplekslere kuazi izomorf olduğu çıkar. Bunların üzerinde $\Phi$, son adım ve @cor:chcx-rows-qis gereğince bir kuazi izomorfizmadır.

*Tensör çarpımı.* $\mathcal{H} = \mathcal{F} \boxtimes \mathcal{G}$ olsun. $I$ ve $J$ sonlu olduğundan @eq:cech-box gereğince $L^{a,b}(\mathcal{H}) = \check{C}_{\mathrm{full}}^a(\mathfrak{U}, \mathcal{F}) \otimes_k \check{C}_{\mathrm{full}}^b(\mathfrak{V}, \mathcal{G})$'dir. Yukarıdaki işaretlerle $\operatorname{Tot} L(\mathcal{H})$, iki kompleksin tensör çarpımıdır (@def:chcx-tensor-complex). $k$ üzerindeki bütün modüller düzdür ve $\operatorname{Tor}_1$ $0$'dır. Demek ki @thm:exto-kunneth gereğince kohomolojisi $\bigoplus_{a+b=n} H^a(X, \mathcal{F}) \otimes_k H^b(Y, \mathcal{G})$'dir. $c$ ve $c'$ koçevrimleri için $\Phi(c \otimes c')$ kozincirinin değerleri $c_{i_0 \dots i_a} \otimes c'_{j_a \dots j_n}$'dir. Bu, $\mathfrak{W}$ açık örtüsü üzerinde $\mathrm{pr}_1^\ast c \cup \mathrm{pr}_2^\ast c'$'dür. Demek ki izomorfizma, @eq:cech-kunneth dönüşümüdür.
:::

::: example ex:cech-quadric ($\mathbb{P}^1 \times \mathbb{P}^1$ kuadriği)
$\mathbb{P}^1_k \times \mathbb{P}^1_k$ üzerinde $\mathcal{O}(a, b) = \mathcal{O}(a) \boxtimes \mathcal{O}(b)$ olsun. @ex:cech-line örneğinin sayıları @fig:cech-kunneth içindeki tabloyu verir. Her $(a, b)$ için $h^0, h^1, h^2$ sayılarının en çok biri $0$'dan farklıdır ve $a = -1$ ya da $b = -1$ ise üçü de $0$'dır. Örneğin $h^1(\mathcal{O}(-2, 3)) = h^1(\mathcal{O}(-2)) \cdot h^0(\mathcal{O}(3)) = 1 \cdot 4 = 4$'tür. Bütün durumlarda $h^0 - h^1 + h^2 = (a + 1)(b + 1)$'dir.
:::

::: figure fig:cech-kunneth {fig=g14-cech-kunneth width=0.95}
$\mathbb{P}^1 \times \mathbb{P}^1$ üzerinde $h^n(\mathcal{O}(a, b))$ boyutları. $a = -1$ ve $b = -1$ doğrularında yalnızca sıfırlar vardır. Bunlar $(a, b)$ ikililerinin düzlemini dört parçaya böler. Sağ üst parçada yalnızca $h^0$, sol alt parçada yalnızca $h^2$, öteki iki parçada yalnızca $h^1$ sıfırdan farklıdır.
:::

$k$ üzerinde $h^0(\mathcal{O}) = 1$ ve $h^1(\mathcal{O}) = g_1$ ile $g_2$ olan $C_1$ ve $C_2$ eğrileri için $C_1 \times C_2$ yüzeyinde $h^1(\mathcal{O}) = g_1 + g_2$ ve $h^2(\mathcal{O}) = g_1g_2$'dir.

::: check chk:cech-products

1. $\mathcal{L}$, $2 \neq 0$ olan bir cisim üzerindeki ayrılmış bir $X$ şeması üzerinde bir doğru demeti ve $\alpha \in H^1(X, \mathcal{L})$ olsun. $H^2(X, \mathcal{L}^{\otimes 2})$'de $\alpha \cup \alpha = 0$ olduğunu gösterin. Burada $\tau$ hangi dönüşümdür?
2. $\mathbb{P}^1 \times \mathbb{P}^1$ üzerinde $\mathcal{O}(2, -4)$, $\mathcal{O}(-3, -3)$ ve $\mathcal{O}(-1, 7)$'nin $h^0, h^1, h^2$'sini hesaplayın.
3. $\mathbb{P}^1 \times \mathbb{P}^1 \times \mathbb{P}^1$ üzerinde $\mathcal{O}(-2) \boxtimes \mathcal{O}(-2) \boxtimes \mathcal{O}(1)$'i alın. Kohomoloji hangi derecede sıfırdan farklıdır ve boyutu nedir?
:::
