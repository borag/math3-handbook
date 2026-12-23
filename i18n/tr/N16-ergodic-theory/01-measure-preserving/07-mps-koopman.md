---
title: "Bir sistemin operatörü"
source: content/N16-ergodic-theory/01-measure-preserving/07-mps-koopman.md
source_hash: "009b986b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T$ ne olursa olsun, $f \mapsto f \circ T$ dönüşümü doğrusaldır. Bu kısımda $L^2 = L^2(X, \mu)$'nün fonksiyonları karmaşık, iç çarpımı $\langle f, g \rangle = \int f \overline{g} \, d\mu$'dür.

::: definition def:mps-koopman (Koopman operatörü)
$(X, \mathcal{B}, \mu, T)$ sisteminin **Koopman operatörü** (Koopman operator) $U_T : L^2 \to L^2$, $U_T f = f \circ T$'dir.
:::

@prop:mps-integral gereğince bu, fonksiyon sınıfları üzerinde iyi tanımlıdır ve $\langle U_T f, U_T g \rangle = \langle f, g \rangle$'dir. Demek ki $U_T$ bir izometridir. Dönmeler ve simit dönüşümleri için onu tümüyle biliyoruz, çünkü dalgaları dalgalara gönderir:

- $\alpha$ kadar dönme için $U_T e_n = e^{2 \pi i n \alpha} e_n$'dir, dolayısıyla her dalga bir özfonksiyondur;
- ikiye katlama dönüşümü için $U_T e_n = e_{2n}$'dir;
- matrisi $A$ olan kedi dönüşümü için $U_T e_k = e_{A^{\mathsf T} k}$'dir.

Birinci ve üçüncü operatör, modülü $1$ olan çarpanlar farkıyla, dalgaların tabanını permüte eder, dolayısıyla üniterdirler. İkincisi örten değildir, çünkü $e_1$ onun görüntüsüne ortogonaldir. Bir aralık dönüşümü $m$'yi koruyorsa @prop:mps-transfer, $\langle U_T f, g \rangle = \langle f, \mathcal{L} g \rangle$ olduğunu söyler, dolayısıyla $\mathcal{L}$, $U_T$'nin eşleniğidir. İkiye katlama dönüşümü için $\mathcal{L} g(y) = \frac12 \left( g(\frac y2) + g(\frac{y+1}{2}) \right)$'dir.

::: proposition prop:mps-koopman (Üniter ve tersinir)
1. $T$ sıfır ölçülü kümeler farkıyla tersinirse $U_T$ üniterdir.
2. $(X, \mathcal{B}, \mu)$ standartsa ve $U_T$ üniterse $T$ sıfır ölçülü kümeler farkıyla tersinirdir.
:::

Madde 2 için ters dönüşümler üzerine bir lemmaya ihtiyacımız var.

::: lemma lem:mps-inverse (Ölçülebilir ters dönüşüm)
$X_0$, kompakt bir $K$ metrik uzayının bir Borel alt kümesi olsun ve $\mu$, onun Borel kümeleri üzerinde sonlu bir ölçü olsun. $\theta : X_0 \to L$, kompakt bir $L$ metrik uzayına Borel ölçülebilir birebir bir dönüşüm olsun. O zaman $\mu(X_0 \setminus X_1) = 0$ olan öyle bir $X_1 \subseteq X_0$ Borel kümesi vardır ki $\theta(X_1)$ bir Borel kümesidir ve $\theta^{-1} : \theta(X_1) \to X_1$ Borel ölçülebilirdir.
:::

::: proof
$y_1, y_2, \dots$, $L$'de yoğun olsun ve $d$, $L$'nin metriği olsun. Bütün $h_j(x) = d(\theta(x), y_j)$ fonksiyonları bir $C$ kümesi üzerinde sürekliyse $\theta$ dönüşümü $C$ üzerinde süreklidir. Gerçekten, $C$'de $x_n \to x$ olsun ve $h_j(x) < \varepsilon$ olan bir $j$ seçin. O zaman büyük $n$ için $h_j(x_n) < \varepsilon$ ve $d(\theta(x_n), \theta(x)) < 2 \varepsilon$'dur.

$n$'yi sabit tutun. @prop:rmk-lusin gereğince, $X_0$'ın dışında $0$ değeriyle alınan her $h_j$, ölçüsü $2^{-n-j}$'den küçük bir kümenin dışında $K$ üzerindeki sürekli bir fonksiyona eşittir. Demek ki bütün $h_j$'ler, $X_0$ içindeki tümleyeninin ölçüsü $2^{-n}$'den küçük olan bir Borel kümesi üzerinde süreklidir. @thm:rmk-regular gereğince bu küme, $\mu(X_0 \setminus C_n) < 2^{-n}$ olan kompakt bir $C_n$ kümesi içerir. $K_n = C_1 \cup \dots \cup C_n$ koyun. $\theta$ dönüşümü $K_n$ üzerinde süreklidir, çünkü birleşimi bu olan sonlu sayıda kapalı küme üzerinde süreklidir. $X_1 = \bigcup_n K_n$ kümesi $X_0$ içinde tam ölçülüdür.

$F \subseteq K$ kapalı olsun. O zaman $\theta(F \cap X_1) = \bigcup_n \theta(F \cap K_n)$, kompakt kümelerin sayılabilir bir birleşimidir, dolayısıyla bir Borel kümesidir. $F = K$ için bu, birinci iddiadır. $\theta(F \cap X_1)$ kümesi, $F \cap X_1$'in $\theta^{-1}$ altındaki ters görüntüsüdür ve $F \cap X_1$ kümeleri $X_1$'in Borel kümelerini üretir. Demek ki $\theta^{-1}$ ölçülebilirdir.
:::

Lusin ve Souslin'in bir teoremi gereğince, her Borel kümesinin birebir bir Borel dönüşümü altındaki görüntüsü bir Borel kümesidir [@kechris1995]. Bu daha güçlü sonuca ihtiyacımız yok.

::: proof (@prop:mps-koopman önermesinin ispatı)
1. $T$'nin $X'$ üzerindeki $S$ tersi $\mu$'yü korur, dolayısıyla $U_S$ tanımlıdır ve $U_T U_S = U_S U_T = 1$'dir. Tersi olan bir izometri üniterdir.
2. $B_1, B_2, \dots$, $\mathcal{B}$'deki kümelerin, $X$'in noktalarını ayıran bir dizisi olsun. $U_T$ operatörü örtendir, dolayısıyla her $n$ için, hemen her yerde $f_n \circ T = 1_{B_n}$ olan bir $f_n$ fonksiyonu vardır. $X_0$, bütün bu eşitliklerin geçerli olduğu, ölçüsü $1$ olan küme olsun. $x, x' \in X_0$ ve $Tx = Tx'$ ise $x$ ve $x'$ aynı $B_n$ kümelerindedir, dolayısıyla $x = x'$'dür. Böylece $T$, $X_0$ üzerinde birebirdir. @lem:mps-inverse gereğince ölçüsü $1$ olan öyle bir $X_1 \subseteq X_0$ kümesi vardır ki $TX_1$ ölçülebilirdir ve $T : X_1 \to TX_1$'in ölçülebilir bir $S$ tersi vardır.

   Ölçülebilir $E \subseteq X_1$ için $TE = S^{-1}E$ kümesi ölçülebilirdir ve $\mu(TE) = \mu(T^{-1}(TE)) = \mu(E)$'dir, çünkü $T^{-1}(TE) \cap X_1 = E$'dir. Demek ki $TX_1$'in ölçüsü $1$'dir ve $S$, $\mu$'yü korur. $Z_0 = X_1 \cap TX_1$ ve $Z_{k+1} = Z_k \cap T^{-1}Z_k \cap S^{-1}Z_k$ koyun. Bütün bu kümelerin ölçüsü $1$'dir, $X' = \bigcap_k Z_k$'nin ölçüsü de öyledir. $x \in X'$ ise $Tx$ ve $Sx$ her $Z_k$'dedir, dolayısıyla $X'$'dedir. $X'$ üzerinde $S(Tx) = x$ ve $T(Sx) = x$'tir. Demek ki $T$, $X'$'nün, tersi ölçülebilir $S$ dönüşümü olan birebir örten bir dönüşümüdür.
:::

Standart kelimesi olmadan madde 2 yanlıştır. $\mathcal{B} = \{ \emptyset, X \}$ ve $\mu(X) = 1$ ile $X = \{0, 1\}$ olsun ve $T$, $0$'a giden sabit dönüşüm olsun. $T$ ölçülebilirdir ve $\mu$'yü korur. $L^2$ uzayında yalnızca sabitler vardır, dolayısıyla $U_T = 1$ üniterdir. Ama ölçüsü $1$ olan biricik küme $X$'tir ve $T$ onun üzerinde birebir değildir.

::: check chk:mps-koopman
1. $T$ ikiye katlama dönüşümü olsun. $\mathcal{L} e_n$'yi, $n$ çift sayı iken ve $n$ tek sayı iken hesaplayın.
2. Sınırlı $f$ ve $g$ için $U_T(fg) = U_T f \cdot U_T g$ olduğunu gösterin. $-U_T$ operatörü bir Koopman operatörü müdür?
3. $U_T$, tek yönlü Bernoulli kaydırması için üniter midir, iki yönlü Bernoulli kaydırması için üniter midir?
:::
