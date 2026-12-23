---
title: "Normalleştirme"
source: content/G7-algebraic-varieties/12-spaces-with-functions/06-vspc-normal.md
source_hash: "847dc543"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Normal varyeteler

$y^2 = x^3$ sivri noktalı eğrisinin, orijinde regüler olmayan bir $t = y/x$ fonksiyonu vardır. Ama $t^2 = x$'tir, dolayısıyla $t$, eğrinin halkası üzerinde başkatsayısı $1$ olan bir denklemi sağlar. Bu türden her rasyonel fonksiyonun regüler olduğu varyetelere normal denir.

::: definition def:vspc-normal (Normal varyete) {lean="none: Mathlib has no local rings of a variety as a space with functions, so normal varieties have no statement there"}
İndirgenemez bir $X$ varyetesi, her $p \in X$ için $\mathcal{O}_{X,p}$ yerel halkası $k(X)$ kesirler cismi içinde [[integrally-closed-domain|tam kapalı]] ise bir **normal varyete**dir (normal variety).
:::

@prop:intx-normal-local gereğince indirgenemez bir $X$ afin varyetesi ancak ve ancak $k[X]$, $k(X)$ içinde tam kapalı ise normaldir. Demek ki $\mathbb{A}^n$ ve $\mathbb{P}^n$ normaldir, çünkü polinom halkaları tek türlü çarpanlama bölgeleridir (@prop:intx-ufd-normal).

::: example ex:vspc-cone-normal (Koni normaldir)
$x \mapsto s^2$, $y \mapsto st$, $z \mapsto t^2$ olan $k[x, y, z] \to k[s, t]$ dönüşümünün görüntüsü $A = k[s^2, st, t^2]$'dir ve boyutu $2$'dir, çünkü $k[s, t]$, $A$ üzerinde sonludur. Demek ki çekirdeği, yüksekliği $1$ olan bir asal idealdir. İndirgenemez $xz - y^2$ polinomunu içerir, dolayısıyla onun tarafından üretilir. Bu nedenle $X = V(xz - y^2)$ konisinin halkası $A$'dır ve elemanları, $s$ ve $t$'de dereceleri çift sayı olan formların toplamlarıdır. $a, b \in A$ olmak üzere $f = a/b$, $A$ üzerinde tam olsun. O zaman $f$, $k[s, t]$ üzerinde tamdır, dolayısıyla $f \in k[s, t]$'dir. $f_0$ derecesi çift sayı olan, $f_1$ derecesi tek sayı olan kısım olmak üzere $f = f_0 + f_1$ yazalım. $a = bf_0 + bf_1$'den $bf_1 = 0$ elde ederiz, dolayısıyla $f_1 = 0$ ve $f \in A$ olur. Demek ki koni, tepe noktasında tekil olduğu hâlde, her karakteristikte normaldir.
:::

## Tam kapanış sonludur

$A$, kesirler cismi $K$ olan bir afin bölge olsun. Bir fonksiyonlar halkası olabilmesi için $A$'nın $K$ içindeki tam kapanışının sonlu üreteçli olması gerekir. A7 bunu ayrılabilir genişlemeler için ispatlar (@thm:intx-finite-closure) ve sonraki lemma ayrılabilirliği sağlar.

::: lemma lem:vspc-separable (Ayrılabilir bir Noether normalleştirmesi) {lean="none: Mathlib has Noether normalization, but not one with a separable extension of fields of fractions"}
$A = k[a_1, \dots, a_n]$, kesirler cismi $K$ olan bir afin bölge olsun. Öyle cebirsel bağımsız $y_1, \dots, y_d \in A$ elemanları vardır ki $A$, $k[y_1, \dots, y_d]$ üzerinde sonlu bir cebirdir ve $K$, $k(y_1, \dots, y_d)$'nin sonlu ayrılabilir bir genişlemesidir.
:::

::: proof
$n$ üzerinde tümevarım. $a_1, \dots, a_n$ cebirsel bağımsız ise onları alalım. Bu, $n = 0$ durumunu da içerir. Değilse $G \in k[T_1, \dots, T_n]$, $G(a_1, \dots, a_n) = 0$ olan, toplam derecesi en küçük, sıfırdan farklı bir polinom olsun. @lem:vdim-separating lemmasının ispatı, $G$'nin bir kısmi türevinin sıfır olmadığını gösterir. Yeniden numaralandırdıktan sonra bu $\partial_nG = \partial G/\partial T_n$'dir. Derecesi $G$'ninkinden küçüktür, dolayısıyla $(\partial_nG)(a_1, \dots, a_n) \ne 0$'dır.

$c = (c_1, \dots, c_{n - 1}) \in k^{n - 1}$ için $i < n$ olmak üzere $a_i' = a_i - c_ia_n$ koyalım ve $A' = k[a_1', \dots, a_{n - 1}']$ olsun. O zaman $A = A'[a_n]$'dir ve $a_n$ şu polinomun bir sıfırıdır:
$$ g(T) = G(a_1' + c_1T, \dots, a_{n - 1}' + c_{n - 1}T, T) \in A'[T] . $$ {#eq:vspc-noether}
$e$, $G$'nin derecesi ve $G_e$ onun $e$ dereceli kısmı olsun. $g$'de $T^e$'nin katsayısı $G_e(c_1, \dots, c_{n - 1}, 1) \in k$'dir. $g$'nin $a_n$'deki türevi $\sum_{i < n} c_i \, (\partial_iG)(a_1, \dots, a_n) + (\partial_nG)(a_1, \dots, a_n)$'dir. $c$'nin bir polinomu olarak, $0$ olmayan bir sabit terimi vardır. Demek ki iki ifade de $c$'nin, katsayıları $K$ içinde olan, sıfırdan farklı polinomlarıdır. $k$ sonsuz olduğundan ikisinin de sıfır olmadığı bir $c \in k^{n - 1}$ vardır.

Bu $c$ için $a_n$ elemanı $A'$ üzerinde tamdır ve $g$'nin basit bir sıfırıdır. Demek ki $A$, $A'$ üzerinde sonludur ve $K$, $A'$'nün kesirler cismi üzerinde sonlu ve ayrılabilirdir. Tümevarım gereğince lemma $A'$ için geçerlidir ve $A'$ için olan $y_j$'ler $A$ için de iş görür. Sonlu cebirlerin bileşkesi alınabilir (@prop:intx-tower), ayrılabilir genişlemelerinki de öyle (A5, @cor:sepn-separable-tower).
:::

::: proposition prop:vspc-finite (Bir afin bölgenin tam kapanışı) {lean="none: Mathlib has the finiteness of integral closures for separable extensions of Dedekind domains, but not for affine domains over a field in general"}
$A$, $k$ üzerinde kesirler cismi $K$ olan bir afin bölge olsun. $A$'nın $K$ içindeki $\overline{A}$ tam kapanışı sonlu üreteçli bir $A$-modülüdür. Demek ki $\overline{A}$ bir afin bölgedir.
:::

::: proof
@lem:vspc-separable lemmasındaki gibi $P = k[y_1, \dots, y_d]$ seçelim. $P$ halkası Noether halkasıdır ve tam kapalıdır, $K$ ise onun kesirler cismi üzerinde sonlu ve ayrılabilirdir. @thm:intx-finite-closure gereğince $P$'nin $K$ içindeki tam kapanışı sonlu üreteçli bir $P$-modülüdür. $A$'yı içerir ve $A$ üzerinde tamdır, $K$ içinde $A$ üzerinde tam olan her şeyi de içerir. Demek ki $\overline{A}$'dır. $P$ üzerindeki sonlu bir üreteç kümesi $\overline{A}$'yı $A$ üzerinde de üretir ve $A$'nın üreteçleriyle birlikte $\overline{A}$ $k$-cebirini üretir.
:::

## Normalleştirme

$X$'in her noktasının, $\nu^{-1}(V)$ afin ve halkası $k[V]$ üzerinde sonlu bir cebir olan bir $V$ afin açık komşuluğu varsa, varyetelerin bir $\nu : X' \to X$ morfizması, Bölüm 4'teki gibi, *sonludur*. Görüntüsü yoğun olan bir morfizma *baskındır*.

::: theorem thm:vspc-normalization (Normalleştirme) {lean="none: Mathlib has no normal varieties as spaces with functions and no finite morphisms of them, so the normalization has no statement there"}
$X$ indirgenemez bir varyete olsun. Bir $\tilde{X}$ normal varyetesi ve $X$'in boş olmayan açık bir alt kümesi üzerinde bir izomorfizma olan, şu özellikte sonlu bir $\nu : \tilde{X} \to X$ morfizması vardır. Bir $Z$ normal varyetesinden her baskın $\varphi : Z \to X$ morfizması için $\varphi = \nu \circ \psi$ olan tam olarak bir $\psi : Z \to \tilde{X}$ morfizması vardır. $(\tilde{X}, \nu)$ ikilisi, $X$ üzerinde tam olarak bir izomorfizma farkıyla biriciktir.
:::

$\nu$ dönüşümüyle birlikte $\tilde{X}$ varyetesi, $X$ için **varyetenin normalleştirmesi**dir (normalization of a variety).

::: proof
Biriciklik özellikten çıkar. $\nu'$ de bu özelliği taşıyorsa $\nu' = \nu \circ \psi$ ve $\nu = \nu' \circ \psi'$'dür ve $\psi \circ \psi'$ ile $\psi' \circ \psi$, “tam olarak bir” sözü gereğince birim dönüşümlerdir.

*Afin $X$.* $A = k[X]$ olsun ve $\tilde{X}$, halkası @prop:vspc-finite önermesindeki $\overline{A}$ olan afin varyete olsun. $A \subseteq \overline{A}$ kapsaması sonlu bir $\nu$ morfizması verir ve $\tilde{X}$ normaldir. $\overline{A}$ modülünün, $A$'nın elemanlarının kesirleri olan sonlu sayıda üreteci vardır. Ortak bir $h$ paydası için $\overline{A}_h = A_h$ elde ederiz, dolayısıyla $\nu$, $D(h)$ üzerinde bir izomorfizmadır.

$\varphi : Z \to X$, $Z$ normal olmak üzere baskın olsun. O zaman $\varphi^* : A \to \mathcal{O}_Z(Z)$ birebirdir ve $\varphi^* : k(X) \to k(Z)$'ye genişler. $b \in \overline{A}$ olsun. Her $z \in Z$ için $\varphi^*(b)$ elemanı $\mathcal{O}_{Z,z}$ üzerinde tamdır, dolayısıyla bu halkanın içindedir. Bu nedenle $\varphi^*(b)$ her noktada regülerdir ve $\varphi^*(b) \in \mathcal{O}_Z(Z)$'dir. Demek ki $\varphi^*$ bir $\overline{A} \to \mathcal{O}_Z(Z)$ homomorfizması verir ve @prop:vspc-to-affine gereğince bu, bir $\psi : Z \to \tilde{X}$ morfizmasına aittir. $\nu \circ \psi = \varphi$'dir, çünkü iki taraf da $A$ üzerinde aynı homomorfizmayı verir. $\psi'$ başka bir çözüm ve $a, h \in A$ olmak üzere $b = a/h$ ise, $\varphi^*(h) \ne 0$ olmak üzere $k(Z)$ içinde $\psi'^*(b) \, \varphi^*(h) = \varphi^*(a)$'dır. Demek ki $\psi'^*(b) = \varphi^*(b)$ ve $\psi' = \psi$'dir.

*Kısıtlama.* $\nu : \tilde{X} \to X$'in bu özelliği taşıdığını varsayalım ve $V \subseteq X$ açık ve boş olmayan bir küme olsun. O zaman $\nu^{-1}(V) \to V$ de bu özelliği taşır. Gerçekten baskın bir $Z \to V$ morfizması $X$'e de baskın bir morfizmadır ve $\psi$'nin görüntüsü $\nu^{-1}(V)$ içindedir.

*Yapıştırma.* $X$, boş olmayan $X_1, \dots, X_r$ afin açık kümelerinin birleşimi ve $\nu_i : \tilde{X}_i \to X_i$ bunların normalleştirmeleri olsun. $U_{ij} = \nu_i^{-1}(X_i \cap X_j)$ olsun. $U_{ij}$ de $U_{ji}$ de $X_i \cap X_j$ üzerinde bu özelliği taşır. Demek ki $X_i \cap X_j$ üzerinde tam olarak bir $\varphi_{ij} : U_{ij} \to U_{ji}$ izomorfizması vardır. @eq:vspc-inverse ve @eq:vspc-triple koşulları sağlanır, çünkü iki tarafta da aynı açık küme üzerinde izomorfizmalar vardır ve bunlardan yalnız bir tane vardır. @thm:vspc-gluing gereğince bir $\tilde{X}$ ön varyetesi ve $\nu^{-1}(X_i) = \tilde{X}_i$ olan bir $\nu : \tilde{X} \to X$ morfizması elde ederiz. Sonludur ve boş olmayan bir açık küme üzerinde bir izomorfizmadır. $\tilde{X}$ indirgenemezdir, çünkü $\tilde{X}_i$'ler indirgenemezdir ve birbirleriyle kesişir; yerel halkaları da tam kapalıdır.

*Ayrılmışlık.* $E = \{ (z, z') : \nu(z) = \nu(z') \}$ kümesi $\tilde{X} \times \tilde{X}$ içinde kapalıdır, çünkü $X$ ayrılmıştır. $\tilde{X}_i \times \tilde{X}_i$ açık kümeleriyle örtülür ve bunların her birinde köşegen kapalıdır, çünkü $\tilde{X}_i$ afindir. Demek ki $\tilde{X}$'in köşegeni $E$ içinde kapalıdır ve $\tilde{X}$ bir varyetedir.

*Özellik.* $\varphi : Z \to X$, $Z$ normal olmak üzere baskın olsun. Her $X_i$ üzerinde tam olarak bir $\varphi^{-1}(X_i) \to \tilde{X}_i$ kaldırılışı vardır. Ortak kısımlarda kaldırılışlar biriciklik gereğince çakışır, dolayısıyla tek bir $\psi$ morfizmasının parçalarıdır.
:::

::: example ex:vspc-normalize (Sivri noktalı eğri, düğümlü eğri ve şemsiye)
1. $y^2 = x^3$ sivri noktalı eğrisinin halkası $A = k[t^2, t^3]$'tür (@ex:avar-cusp). Cismi $k(t)$'dir ve $t$, $A$ üzerinde tamdır. $k[t]$ tam kapalı olduğundan $\overline{A} = k[t]$ ve $\nu(t) = (t^2, t^3)$'tür. Bu dönüşüm birebir ve örtendir, ama bir izomorfizma değildir.
2. $\operatorname{char} k \ne 2$ olsun. $y^2 = x^2(x + 1)$ düğümlü eğrisinin halkası, $g(1) = g(-1)$ olan $g \in k[t]$ polinomlarının halkasıdır (@prop:avar-node-ring). $t^2 = x + 1$ olduğundan $t = y/x$ yine tamdır. Normalleştirme $\nu(t) = (t^2 - 1, t^3 - t)$'dir ve çift katlı noktanın üzerinde iki nokta vardır (@fig:vspc-normalize).
3. *Whitney şemsiyesi* $X = V(x^2 - y^2z)$ yüzeyidir. $\nu(u, v) = (uv, u, v^2)$ dönüşümü $\mathbb{A}^2$'yi $X$'in içine gönderir. $x^2 - y^2z$ polinomunun $z$'ye göre derecesi $1$'dir ve katsayılarının ortak çarpanı yoktur, dolayısıyla indirgenemezdir. $\nu^* : k[x, y, z] \to k[u, v]$'nin çekirdeği, onu içeren bir asal idealdir. $k[uv, u, v^2]$ görüntüsünün boyutu $2$'dir, çünkü $k[u, v]$ onun üzerinde sonludur. Demek ki çekirdeğin yüksekliği $1$'dir ve $x^2 - y^2z$ tarafından üretilir. $x/y$ kesri $v$'ye gider ve $v^2 = z$'dir. Demek ki $k[u, v]$, $k[X]$'in tam kapanışıdır ve $\nu$, her karakteristikte, normalleştirmedir. $(0, 0, c)$ noktasının ters görüntüleri $v^2 = c$ olan $(0, v)$'lerdir. $c \ne 0$ için bunlar $\operatorname{char} k \ne 2$ ise iki nokta, $\operatorname{char} k = 2$ ise yalnız bir noktadır (@fig:vspc-umbrella).
:::

::: figure fig:vspc-normalize {fig=g7-vspc-normalize width=0.9}
Düğümlü eğrinin normalleştirmesi, çift katlı noktadaki iki dalı ayırır. Sivri noktalı eğrinin normalleştirmesi birebir ve örtendir. İki durumda da yukarıdaki doğrunun koordinatı $t$'dir.
:::

::: figure fig:vspc-umbrella {fig=g7-vspc-umbrella width=0.95}
Gerçek noktalarla $x^2 = y^2z$ Whitney şemsiyesi ve onun üzerindeki düzlem. İşaretlenmiş iki $(0, v)$ ve $(0, -v)$ noktası, çift katlı doğrunun aynı noktasına gider. Bu doğrunun $z < 0$ olan kesikli kısmı da $X$'e aittir ve noktaları sanal $v$'den gelir.
:::

Bir normal varyetenin tekil noktaları olabilir, ama çok fazla değil.

::: proposition prop:vspc-codimension-two (Bir normal varyetenin tekil noktaları) {lean="none: Mathlib has Serre's criterion only in parts, and no singular locus of a normal variety with its dimension"}
$X$, boyutu $n$ olan bir normal varyete olsun. O zaman $\dim \operatorname{Sing} X \le n - 2$ ya da $\operatorname{Sing} X = \emptyset$'dir. Özel olarak normal bir eğri pürüzsüzdür.
:::

::: proof
İfade bir afin açık örtü üzerinde test edilebilir, dolayısıyla $X$ afin ve halkası $A$ olsun. $\dim \operatorname{Sing} X \ge n - 1$ olduğunu varsayalım. @thm:tspc-smooth-dense gereğince $\operatorname{Sing} X$ kümesi kapalıdır ve $X$ değildir. Demek ki boyutu $n - 1$ olan bir $Z$ indirgenemez bileşeni vardır ve $n \ge 1$'dir. $\mathfrak{p} \subseteq A$, $Z$'nin asal ideali olsun. @prop:nlst-catenary gereğince yüksekliği $1$'dir. $A_{\mathfrak{p}}$ halkası, boyutu $1$ olan, tam kapalı, yerel bir Noether bölgesidir. @thm:dede-dvr gereğince maksimal ideali tek bir $t$ elemanı tarafından üretilir ve $t \in \mathfrak{p}$ alabiliriz. $g_1, \dots, g_m$, $\mathfrak{p}$'yi üretsin. Öyle bir $h \in A \setminus \mathfrak{p}$ vardır ki bütün $i$'ler için $hg_i \in tA$ olur. Demek ki $t$, $A_h$ halkasında $Z$'nin idealini üretir.

@thm:tspc-smooth-dense gereğince, boş olmayan $Z \cap D(h)$ açık alt kümesinde $Z$'nin pürüzsüz bir $z$ noktası vardır. $Z$'nin $z$'deki yerel halkası $\mathcal{O}_{X,z}/(t)$'dir. @thm:tspc-cotangent gereğince maksimal ideali, karesi modülünde, $n - 1$ eleman tarafından üretilir ve Nakayama lemması (A6, @thm:jrad-nakayama) gereğince bunlar onu üretir. $t$ ile birlikte $\mathcal{O}_{X,z}$'nin maksimal idealinin $n$ üretecini elde ederiz. Demek ki $\dim T_zX \le n$'dir ve $z$, $X$'in pürüzsüz bir noktasıdır. Bu, $z \in \operatorname{Sing} X$ ile çelişir.
:::

Şemsiye $x = y = 0$ doğrusu boyunca tekildir, dolayısıyla önerme onun normal olmadığını bir kez daha gösterir.

::: check chk:vspc-normal
1. $xy = 0$ eğrisi bir normal varyete midir? $y = x^2$ eğrisi öyle midir?
2. $y^2 = x^5$'in normalleştirmesini bulun.
3. $\nu : \tilde{C} \to C$, indirgenemez bir projektif eğrinin normalleştirmesi olsun. $\tilde{C}$ neden pürüzsüzdür? Ayrıca tamdır. O zaman @prop:vspc-curves ne söyler?
:::
