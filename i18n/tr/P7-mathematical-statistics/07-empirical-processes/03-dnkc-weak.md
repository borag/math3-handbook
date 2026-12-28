---
title: Bir fonksiyon uzayında yakınsama
source: content/P7-mathematical-statistics/07-empirical-processes/03-dnkc-weak.md
source_hash: "8090d4f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \mapsto G_n f = \sqrt n \, (P_n f - P f)$ fonksiyonunun bütününün dağılımda yakınsamasını istiyoruz.

## Ölçülebilir olmayan bir dönüşüm

Boş olmayan bir $T$ kümesi için $\ell^\infty(T)$, sınırlı $z : T \to \mathbb{R}$ fonksiyonlarının uzayı olsun; normu $\lVert z \rVert_T = \sup_t \lvert z(t) \rvert$'dir. $P F < \infty$ ise $G_n$'nin her yolu $\ell^\infty(\mathcal{F})$'dedir.

::: example ex:dnkc-not-measurable (Tek bir gözlem)
$\Omega = [0, 1]$, Borel kümeleriyle ve düzgün dağılımla alınsın ve $X(\omega) = \omega$ olsun. $n = 1$ ve yarı doğrular için $G_1$'in yolu, $s = X$ ile $z_s(t) = \mathbf{1}\{s \le t\} - t$'dir. $s \ne s'$ olan iki yolun uzaklığı $1$'dir. $A \subset [0, 1]$ Borel olmayan bir küme olsun ve $U$, $s \in A$ olan bütün $z_s$'lerin çevresindeki $\frac12$ yarıçaplı açık yuvarların birleşimi olsun. O zaman $U$, $\ell^\infty([0, 1])$'de açıktır, ama $\{z_X \in U\}$ olayı $A$'dır. Demek ki $\omega \mapsto z_{X(\omega)}$ dönüşümü, $\ell^\infty([0, 1])$'in Borel kümeleri için ölçülebilir değildir.
:::

Bir olasılık uzayı üzerindeki gerçek değerli bir $Y$ dönüşümü için $E^* Y$ *dış beklenen değeri*, ortalaması var olan ölçülebilir $Z \ge Y$'ler üzerinden $E Z$'nin infimumu olsun. $P^*(A) = E^* \mathbf{1}_A$ olsun. Sınırlı olan ya da negatif olmayan dönüşümler için dört kural kullanırız: $Y$ ölçülebilirse $E^* Y = E Y$'dir; $Y \le Y'$ ise $E^* Y \le E^* Y'$'dür; $E^*(Y + Y') \le E^* Y + E^* Y'$'dür; ve $Y \ge 0$ ve $a > 0$ için $P^*(Y \ge a) \le E^* Y / a$'dır. Her $\varepsilon > 0$ için $P^*(\lvert Y_n \rvert > \varepsilon) \to 0$ ise *dış olasılıkta* $Y_n \to 0$ olur deriz.

::: definition def:dnkc-weak (Dış beklenen değerlerle zayıf yakınsama) {lean="none: only for Borel laws"}
$\mathbb{D}$, uzaklığı $d$ olan bir metrik uzay olsun. $\mathbb{D}$'nin bir *rastgele elemanı* $X$, bütün değerleri ayrılabilir bir alt kümede bulunan, Borel ölçülebilir bir dönüşümdür. Olasılık uzaylarından $\mathbb{D}$'ye herhangi $X_n$ dönüşümleri için, aşağıdaki koşul sağlanıyorsa, $X_n \Rightarrow X$ yazarız ve buna **sınırlı fonksiyonlar uzayında zayıf yakınsama** (weak convergence with outer expectations) deriz:
$$ E^* h(X_n) \to E h(X) \qquad \text{şunların her biri için: sınırlı sürekli } h : \mathbb{D} \to \mathbb{R} . $$
:::

Rastgele vektörler için bu, olağan [[weak-convergence-of-measures|zayıf yakınsamadır]] (@def:wconv-weak).

$\rho$, $T$ üzerinde bir uzaklık olsun; burada $s \ne t$ için $\rho(s, t) = 0$ olmasına izin verilir. $T$ *tümüyle sınırlı* olsun: her $\delta > 0$ için $\delta$ yarıçaplı sonlu sayıda yuvar onu örter. $UC_\rho(T)$, $T$ üzerindeki düzgün sürekli fonksiyonların kümesi olsun; bunların hepsi sınırlıdır.

Bu küme ayrılabilirdir: sonlu sayıda küçük hücre üzerinde rasyonel değerler alan basamak fonksiyonları her elemana yaklaşır. $X$'in bütün yolları $UC_\rho(T)$'de olsun ve her $X(t)$ bir rastgele değişken olsun. O zaman her $z \in UC_\rho(T)$ için $\lVert X - z \rVert_T$ normu sayılabilir yoğun bir küme üzerinde bir supremumdur, dolayısıyla ölçülebilirdir. $UC_\rho(T)$'nin her açık alt kümesi sayılabilir çoklukta yuvarın birleşimi olduğundan $X$ bir rastgele elemandır.

::: lemma lem:dnkc-portmanteau (Lipschitz fonksiyonları ve kapalı kümeler) {lean="none: only for Borel laws"}
$X$, $\mathbb{D}$'nin bir rastgele elemanı olsun. Şunlar denktir:

1. $X_n \Rightarrow X$;
2. her sınırlı Lipschitz fonksiyonu $h$ için $E^* h(X_n) \to E h(X)$;
3. her kapalı $C \subseteq \mathbb{D}$ için $\limsup_n P^*(X_n \in C) \le P(X \in C)$.
:::

::: proof
Madde 1, 2. maddeyi içerir. Madde 2 sağlansın ve $C \ne \emptyset$ kapalı olsun. $h_k(z) = \max(0, 1 - k \, d(z, C))$ Lipschitz fonksiyonları azalarak $\mathbf{1}_C$'ye gider. Demek ki her $k$ için $\limsup_n P^*(X_n \in C) \le E h_k(X)$'tir ve bu $P(X \in C)$'ye gider.

Madde 3 sağlansın ve $h$ sınırlı ve sürekli olsun. Bir öteleme ve bir ölçeklemeden sonra $0 \le h \le 1$'dir. $m \ge 1$ doğal sayıları için $C_i = \{h \ge \frac im\}$ olsun; bu kapalı bir kümedir. O zaman şu sağlanır:
$$ \frac1m \sum_{i=1}^m \mathbf{1}_{C_i} \le h \le \frac1m + \frac1m \sum_{i=1}^m \mathbf{1}_{C_i} . $$
Demek ki her $m$ için $\limsup_n E^* h(X_n) \le \frac1m + E h(X)$ olur. $1 - h$ için aynı sonuç, $1 \le E^* h(X_n) + E^* (1 - h(X_n))$ ile birlikte, $\liminf_n E^* h(X_n) \ge E h(X)$ verir.
:::

## Ölçüt

$z \in \ell^\infty(T)$ ve $\delta > 0$ için $w_\delta(z) = \sup \{ \lvert z(s) - z(t) \rvert : \rho(s, t) < \delta \}$ olsun. $\ell^\infty(T)$'ye giden bir $X_n$ dönüşümleri dizisine, her $\varepsilon > 0$ için aşağıdaki koşul sağlanıyorsa, $\rho$ için **asimptotik eş sürekli süreç** (asymptotically equicontinuous) denir:
$$ \lim_{\delta \to 0} \, \limsup_{n \to \infty} \, P^* \big( w_\delta(X_n) > \varepsilon \big) = 0 . $$ {#eq:dnkc-equicontinuity}
Yolların sıçramaları olabilir, ama bunlar küçülmelidir (@fig:dnkc-equicontinuity).

::: figure fig:dnkc-equicontinuity {fig=p7-dnkc-equicontinuity width=1.0 panels=2}
Düzgün dağılımlı veri için $\sqrt n \, (F_n(t) - t)$'nin yolları. Boyalı şeridin genişliği $\delta = 0.05$'tir ve şerit, yolun $\delta$'dan küçük bir uzaklıkta en çok değiştiği yerdedir. (a) $n = 10$, büyük bir değişimle. (b) $n = 1000$, daha küçük bir değişimle.
:::

::: theorem thm:dnkc-criterion (Zayıf yakınsama ölçütü) {lean="none: no such weak convergence"}
$X_n$, her $X_n(t)$ bir rastgele değişken olacak biçimde $\ell^\infty(T)$'ye giden dönüşümler olsun. Şunları varsayın:

1. bütün $t_1, \ldots, t_k \in T$ için $(X_n(t_1), \ldots, X_n(t_k))$ vektörleri dağılımda yakınsar;
2. $T$ üzerinde, $T$'nin tümüyle sınırlı ve $(X_n)$'nin asimptotik eş sürekli olduğu bir $\rho$ uzaklığı vardır.

O zaman bütün yolları $UC_\rho(T)$'de olan ve $X_n \Rightarrow X$ olan bir $X$ rastgele elemanı vardır ve $X$'in vektörlerinin dağılımları 1. maddedeki limit dağılımlardır.
:::

::: proof
*Limit.* $T_0 \subseteq T$ sayılabilir ve yoğun olsun. Madde 1'deki limit dağılımlar tutarlıdır, dolayısıyla Kolmogorov teoremi (@thm:indep-kolmogorov-extension) gereğince vektörlerinin dağılımları bunlar olan $X(t)$, $t \in T_0$, değişkenleri vardır. $T_1 \subseteq T_0$ sonlu olsun. $\rho(s, t) < \delta$ olan bazı $s, t \in T_1$ için $\lvert X(s) - X(t) \rvert > \varepsilon$ olması olayı, $\mathbb{R}^{T_1}$'in açık bir kümesiyle verilir. Demek ki @thm:wconv-portmanteau gereğince olasılığı en çok $p(\delta, \varepsilon) = \limsup_n P^*(w_\delta(X_n) > \varepsilon)$'dur. $T_1$ büyüyerek $T_0$'a gitsin. Böyle bütün $s, t \in T_0$'lar üzerinden supremum için aynı sınırı elde ederiz. Madde 2 gereğince $p(\delta_m, 2^{-m}) \le 2^{-m}$ olan $\delta_m \to 0$ vardır. Borel ile Cantelli'nin birinci lemması gereğince, hemen hemen kesin olarak, bütün büyük $m$'ler için $X$'in $T_0$'ın, uzaklığı $\delta_m$'den küçük olan noktalarındaki değerleri en çok $2^{-m}$ kadar farklıdır. Demek ki $X$, $T_0$ üzerinde düzgün süreklidir ve $UC_\rho(T)$'nin bir elemanına genişler; sıfır kümesi üzerinde $X = 0$ olsun. Her $X(t)$, değişkenlerin bir limitidir, dolayısıyla $X$ bir rastgele elemandır.

*Karşılaştırma.* @lem:dnkc-portmanteau gereğince yalnızca $\lvert h \rvert \le 1$ ve $\lvert h(y) - h(z) \rvert \le \lVert y - z \rVert_T$ olan $h$'ler gerekir. Verilen bir $\delta > 0$ için, $\delta$ yarıçaplı yuvarları $T$'yi örten $t_1, \ldots, t_k \in T_0$ noktalarını ve her $t$ için $\rho(t, t_{j(t)}) < \delta$ olan bir $j(t)$ indisi seçin. $(\pi z)(t) = z(t_{j(t)})$ olsun. O zaman $\lVert z - \pi z \rVert_T \le w_\delta(z)$'dir ve $h(\pi z)$, $(z(t_1), \ldots, z(t_k))$ vektörünün sınırlı ve sürekli bir fonksiyonudur. Demek ki her $\varepsilon > 0$ için şu sağlanır:
$$ \begin{aligned} \lvert E^* h(X_n) - E h(X) \rvert \le {} & \lvert E h(\pi X_n) - E h(\pi X) \rvert + 2 \varepsilon \\ & + 2 P^*( w_\delta(X_n) > \varepsilon ) + 2 P( w_\delta(X) > \varepsilon ) . \end{aligned} $$
Madde 1 gereğince ilk terim $n \to \infty$ iken $0$'a gider. $\delta \to 0$ iken son iki terim, 2. madde gereğince ve $X$'in bütün yolları düzgün sürekli olduğu için, $0$'a gider. Sonra $\varepsilon \to 0$ alın. Demek ki $X_n \Rightarrow X$ olur. $z$'den $(z(t_1), \ldots, z(t_k))$'ye giden dönüşüm bütün $t_j \in T$'ler için süreklidir, dolayısıyla $X$'in vektörlerinin dağılımları limit dağılımlardır.
:::

Karşıtı da doğrudur. $X$'in yolları $UC_\rho(T)$'de olmak üzere $X_n \Rightarrow X$ olsun. $\lvert w_\delta(y) - w_\delta(z) \rvert \le 2 \lVert y - z \rVert_T$ olduğundan $\{w_\delta \ge \varepsilon\}$ kümesi kapalıdır. Demek ki @lem:dnkc-portmanteau gereğince $\limsup_n P^*(w_\delta(X_n) \ge \varepsilon) \le P(w_\delta(X) \ge \varepsilon)$ olur ve sağ taraf $\delta$ ile birlikte $0$'a gider.

## Süreçlerin dönüşümleri

::: proposition prop:dnkc-mapping (Dönüşüm teoremi) {lean="none: only for Borel laws"}
$\mathbb{D}$'de $X_n \Rightarrow X$ olsun, $X$'in bütün değerleri $\mathbb{D}_0 \subseteq \mathbb{D}$'de olsun ve $g : \mathbb{D} \to \mathbb{E}$, bir metrik uzaya giden ve $\mathbb{D}_0$'ın her noktasında sürekli olan bir dönüşüm olsun. O zaman $g(X_n) \Rightarrow g(X)$ olur.
:::

::: proof
$\mathbb{D}_0$ üzerinde $g$ dönüşümü süreklidir, dolayısıyla $g(X)$ bir rastgele elemandır. $C \subseteq \mathbb{E}$ kapalı olsun ve $B$, $g^{-1}(C)$'nin kapanışı olsun. $z \in B \cap \mathbb{D}_0$ ise $g(z_k) \in C$ olan $z_k \to z$ vardır, dolayısıyla $g(z) = \lim_k g(z_k) \in C$ olur. @lem:dnkc-portmanteau şunu verir:
$$ \limsup_n P^*(g(X_n) \in C) \le \limsup_n P^*(X_n \in B) \le P(X \in B) \le P(g(X) \in C) , $$
ve lemma $g(X_n) \Rightarrow g(X)$ sonucunu verir.
:::

Örneğin $\ell^\infty(T)$'de $X_n \Rightarrow X$ ise $\lVert X_n \rVert_T \Rightarrow \lVert X \rVert_T$ olur.

::: corollary cor:dnkc-slutsky (Küçük hatalar ve bağımsız çiftler) {lean="none: no such weak convergence"}
1. $X_n \Rightarrow X$ ve dış olasılıkta $d(X_n, Y_n) \to 0$ olsun. O zaman $Y_n \Rightarrow X$ olur.
2. @thm:dnkc-criterion teoremindeki gibi $\ell^\infty(T)$'de $X_n \Rightarrow X$ ve $\ell^\infty(S)$'de $Y_n \Rightarrow Y$ olsun ve her $n$ için $X_n$ ile $Y_n$'nin vektörleri bağımsız olsun. O zaman bağımsız $X$ ve $Y$ ile $(X_n, Y_n) \Rightarrow (X, Y)$ olur.
:::

::: proof
1. $\lvert h \rvert \le 1$ olan, Lipschitz sabiti $1$ olan $h$ için $\lvert E^* h(Y_n) - E^* h(X_n) \rvert \le \varepsilon + 2 P^*(d(X_n, Y_n) > \varepsilon)$ elde ederiz.
2. Çift, $T$ ile $S$'nin ayrık birleşimi üzerinde bir fonksiyondur. Farklı parçalardaki iki noktanın uzaklığı $1$ olsun ve verilen iki uzaklığın her birinin yerine onun $1$ ile minimumunu koyun. Birleşim tümüyle sınırlıdır. Bağımsızlık gereğince ortak vektörler, parçaları bağımsız olan vektörlere yakınsar ve @eq:dnkc-equicontinuity her parçada sağlandığı için birleşimde de sağlanır. Demek ki @thm:dnkc-criterion uygulanır.
:::

::: pitfall pit:dnkc-pointwise (Her noktadaki limitler yeterli değildir)
$U$, $[0, 1]$ üzerinde düzgün dağılımlı ve $T = [0, 1]$ üzerinde $X_n(t) = \max(0, 1 - n \lvert t - U \rvert)$ olsun. Sonlu sayıda noktada vektör olasılıkta $0$'a gider. Ama her $n$ için $\sup_t X_n(t) = 1$'dir. Tepe daralır ama alçalmaz, dolayısıyla @eq:dnkc-equicontinuity sağlanmaz.
:::

::: check chk:dnkc-weak
1. Her sınırlı sürekli $h$ için $E^* h(X_n) = E h(X_n)$ eşitliği hangi $X_n$ dönüşümlerinde sağlanır?
2. @thm:dnkc-criterion teoreminin ispatı, $T$'nin tümüyle sınırlı olduğunu nerede kullanır?
3. $U$, $[0, 2\pi]$ üzerinde düzgün dağılımlı olmak üzere $[0, 1]$ üzerindeki $X_n(t) = \sin(nt + U)$, olağan uzaklık için @eq:dnkc-equicontinuity koşulunu sağlar mı?
:::
