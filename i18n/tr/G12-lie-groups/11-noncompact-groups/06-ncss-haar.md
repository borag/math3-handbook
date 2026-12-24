---
title: "Haar ölçüsü"
source: content/G12-lie-groups/11-noncompact-groups/06-ncss-haar.md
source_hash: "6e7ac846"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$ grubu unimodülerdir (@prop:lhaa-unimodular), dolayısıyla pozitif bir çarpan farkıyla bir tek Haar ölçüsü vardır ve bu ölçü soldan ve sağdan değişmezdir. $K$, $A$ ve $N$ gruplarının üçünün de kendi Haar ölçüleri vardır. Bunları $\mu_G$'ye bağlayan yoğunluğa ihtiyacımız vardır.

$dk$, $K$'nin bir sol Haar ölçüsü olsun. $da$ ve $dH$, $\mathfrak{a}$'nın $\exp$ ile $A$'ya taşınan Lebesgue ölçüsü olsun. $dn$, kendisi de unimodüler olan nilpotent $N$ grubunun bir Haar ölçüsü olsun.

::: theorem thm:ncss-haar (Çarpanlar cinsinden Haar ölçüsü) {lean="none: the proof needs the Iwasawa decomposition, which this library has not stated yet"}
1. $G$'nin bir Haar ölçüsü şununla verilir:
$$ \int_G f \, d\mu_G = \int_K \int_A \int_N f(kan) \, e^{2\rho(\log a)} \, dn \, da \, dk $$ {#eq:ncss-haar-kan}
Eşitlik, bütün $f \ge 0$ Borel fonksiyonları ve bütün integrallenebilir $f$'ler için geçerlidir.
2. $Z(G)$ sonlu olsun. Şunu sağlayan bir $c > 0$ sabiti vardır:
$$ \int_G f \, d\mu_G = c\int_K \int_{\mathfrak{a}^+} \int_K f(k_1\exp(H)k_2) \prod_{\alpha \in \Phi^+} \sinh(\alpha(H))^{m_\alpha} \, dk_1 \, dH \, dk_2 . $$ {#eq:ncss-haar-kak}
:::

$SL(n, \mathbb{R})$ için $e^{2\rho(\log a)}$ fonksiyonu, $i < j$ olan $a_i/a_j$ sayılarının çarpımıdır. Bu, @eq:mahl-kan içindeki yoğunluktur; orada $\rho(a)$ diye adlandırılır.

::: proof
*Madde 1.* $\omega$, $G$ üzerinde en yüksek dereceli sol değişmez bir form olsun. @eq:lhaa-velocities gereğince $|\omega|$'nın bir koordinat sistemindeki yoğunluğu, sol hızların determinantıdır. @eq:ncss-moved gereğince $kan$'deki sol hızlar $\operatorname{Ad}(an)^{-1}(U + H + \operatorname{Ad}(a)X)$'tir; burada $U$ ve $H$, $K$ ve $A$'daki sol hızlardır ve $X$, $N$'deki bir sağ hızdır. $G$ unimodüler olduğundan $|\det\operatorname{Ad}(an)^{-1}| = 1$'dir (@prop:lhaa-modular). $(U, H, X) \mapsto U + H + \operatorname{Ad}(a)X$ dönüşümünün determinantı, sabit bir sayı ile $\operatorname{Ad}(a) = e^{\operatorname{ad}\log a}$'nın $\mathfrak{n}$ üzerindeki determinantının çarpımıdır. Bu determinant $e^{2\rho(\log a)}$'dır. $(k, a, n) \mapsto kan$ dönüşümü bir difeomorfizmadır, dolayısıyla hiçbir küme kaybolmaz.

*Madde 2, dönüşüm.* Şimdi $K$ kompakttır. $M = Z_K(\mathfrak{a})$ olsun; bu, Lie cebiri $\mathfrak{m}$ olan kapalı bir alt gruptur. $F(k_1M, H, k) = k_1\exp(H)k_1^{-1}k$ olan $F \colon K/M \times \mathfrak{a}^+ \times K \to G$ dönüşümünü ele alın. $g = F(k_1M, H, k)$ olsun. Cartan ayrışımı gereğince $g$, $\operatorname{Ad}(k_1)H$ ve $k$'yi belirler ve @cor:ncss-kak gereğince $H$'yi belirler. $\operatorname{Ad}(k_1')H = \operatorname{Ad}(k_1)H$ ise $l = k_1^{-1}k_1'$, $H$'yi sabit bırakır. $H$ düzenli olduğundan $\operatorname{Ad}(l)$, $\mathfrak{p}$'nin $H$ ile değişmeli olan elemanlarının $\mathfrak{a}$ kümesini korur. Demek ki $\mathfrak{a}$ üzerinde, $W$'nin bir odanın bir noktasını sabit bırakan bir elemanıyla etki eder. Bu eleman $1$'dir ve $l \in M$'dir. Dolayısıyla $F$ birebirdir.

*Diferansiyel.* $\mathfrak{k}$ uzayı, $\mathfrak{m}$'nin ve $E \in \mathfrak{n}$ ile $U = E + \theta E$ vektörlerinin toplamıdır. Demek ki $K/M$'nin boyutu $\mathfrak{n}$'nin boyutudur ve $F$, boyutları aynı olan manifoldlar arasında gider. Çarpanları $k_1\exp(sU)$, $H + sH'$ ve $V \in \mathfrak{k}$ ile $\exp(sV)k$ boyunca hareket ettirin. @eq:ncss-moved içindeki gibi, $F$'nin türevi, ötelemeler farkıyla, $\operatorname{Ad}(\exp(-H))U - U + H' + \operatorname{Ad}(k_1^{-1})V$'dir. $E \in \mathfrak{g}_\alpha$ için $\operatorname{Ad}(\exp(-H))E = e^{-\alpha(H)}E$ ve $\operatorname{Ad}(\exp(-H))\theta E = e^{\alpha(H)}\theta E$'dir. Demek ki
$$ \operatorname{Ad}(\exp(-H))(E + \theta E) = \cosh\alpha(H)\,(E + \theta E) - \sinh\alpha(H)\,(E - \theta E) . $$ {#eq:ncss-hyperbolic}
$\mathfrak{p}$'deki kısım $-\sinh\alpha(H)(E - \theta E) + H'$'dür ve $V$ yalnızca $\mathfrak{k}$'de bir kısım verir. Demek ki determinant, işaret farkıyla, bir sabit çarpı $\prod_{\alpha \in \Phi^+}\sinh(\alpha(H))^{m_\alpha}$'dır. $\mathfrak{a}^+$ üzerinde $0$ değildir ve $F$, açık bir küme üzerine bir difeomorfizmadır.

*Geri kalanın ölçüsü $0$'dır.* @cor:ncss-kak gereğince görüntünün dışındaki bir nokta, bir $\alpha \in \Phi^+$ için $\alpha(H) = 0$ olmak üzere $k_1\exp(H)k_1^{-1}k$'dir. Bu noktalar, boyutu $\dim G - 1$ olan sonlu sayıda $K/M \times \ker\alpha \times K$ manifoldunun görüntülerindedir. Ölçüleri $0$'dır (@prop:pou-mini-sard).

*Formül.* Demek ki $\int_G f \, d\mu_G$, $f \circ F$'nin bu yoğunlukla $K/M \times \mathfrak{a}^+ \times K$ üzerindeki integralidir. İntegrali alınan fonksiyon $k_1M$'nin bir fonksiyonudur ve $M$ kompakttır, dolayısıyla @eq:lhaa-weil gereğince, bir çarpan farkıyla, $k_1 \in K$ üzerinden integral alabiliriz. Sabit tutulan bir $k_1$ için $k = k_1k_2$ koyun. Bu, @eq:ncss-haar-kak formülünü verir.
:::

::: remark rem:ncss-other-orders (Başka sıralar)
$n' = ana^{-1}$ ile $dn' = e^{2\rho(\log a)} \, dn$'dir, dolayısıyla $g = kna$ için yoğunluk $1$'dir. $\operatorname{Ad}(K)$ kompakt olduğundan $K$ grubu unimodülerdir. Demek ki $g \mapsto g^{-1}$, $\mu_G$'yi ve $dk$, $da$ ve $dn$ ölçülerini korur. $kan$'yi $n^{-1}a^{-1}k^{-1}$'e götürür, dolayısıyla $g = nak$ için yoğunluk $e^{-2\rho(\log a)}$'dır.
:::

::: example ex:ncss-ball ($SL(2, \mathbb{R})$'de yuvarlar)
Burada $\log a = \operatorname{diag}(t, -t)$'dir, biricik pozitif kök $\alpha(\log a) = 2t$'dir ve $2\rho = \alpha$'dır. Demek ki bir çarpan farkıyla $d\mu_G = e^{2t} \, dk \, dt \, dx$'tir. Çarpanı @eq:mahl-hyperbolic içindeki gibi alıyoruz: $K$'nin kütlesi $1$'dir ve $y = e^{-2t}$ ile $d\mu_G = dk\,\frac{dx\,dy}{y^2}$'dir.

$\lVert g \rVert$, $|v| = 1$ için $|gv|$'nin en büyük değeri ve $B_r = \{g : \log\lVert g \rVert \le r\}$ olsun. $H = \operatorname{diag}(t, -t)$ ve $t \ge 0$ ile $g = k_1\exp(H)k_2$ ise $\lVert g \rVert = e^t$'dir. Madde 2 gereğince $B_r$'nin hacmi, bir sabit çarpı $\int_0^r\sinh(2t) \, dt = \sinh^2r$'dir. $B_r$ kümesi, $i$'yi en çok $2r$ uzaklığa taşıyan $g$'lerden oluşur. $g^{-1}(i) = -x + iy$ olduğundan hacmi, yarıçapı $2r$ olan hiperbolik diskin alanıdır. Demek ki
$$ \mu_G(B_r) = 2\pi(\cosh 2r - 1) = 4\pi\sinh^2r . $$ {#eq:ncss-ball}
$r = 1, 2, 3$ için bu $17.36$, $165.30$ ve $1261.13$'tür. Büyük $r$ için $\pi e^{2r}$ gibi büyür (@fig:ncss-volume).
:::

::: figure fig:ncss-volume {fig=g12-ncss-volume width=0.72}
$SL(2, \mathbb{R})$'de $B_r$ yuvarının hacmi, logaritmik ölçekle. Kesikli doğru $\pi e^{2r}$'dir. Noktalı eğri, $\mathbb{R}^3$'te bir yuvarın $\frac43\pi r^3$ hacmidir.
:::

Merkezi sonlu olan genel bir grup için yoğunluk, odanın duvarlarından uzakta $e^{2\rho(H)}$ gibi davranır. Demek ki büyümenin hızını $\rho$ formu verir.

::: check chk:ncss-haar
1. $SL(2, \mathbb{C})$ için $2\rho$'yu ve iki yoğunluğu bulun.
2. @eq:ncss-haar-kak, kompakt bir $G$ grubu için ne söyler?
3. Madde 2 neden sonlu bir merkez gerektirir?
:::
