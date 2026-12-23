---
title: "Özfonksiyonlardan oluşan bir tabanı olan sistemler"
source: content/N16-ergodic-theory/07-spectral-theory/06-kpm-discrete.md
source_hash: "663c9348"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İrrasyonel bir dönme için dalgalar, özfonksiyonlardan oluşan bir tabandır. Şimdi böyle bir tabanı olan bütün ergodik sistemleri buluyoruz.

::: definition def:kpm-discrete (Ayrık spektrum)
Bir sistemin özfonksiyonlarının doğrusal germesi $L^2(\mu)$ içinde yoğunsa sistemin **ayrık spektrum**u (discrete spectrum) vardır.
:::

Farklı özdeğerlerin özfonksiyonları ortogonaldir, dolayısıyla o zaman $L^2(\mu)$'nün özfonksiyonlardan oluşan bir ortonormal tabanı vardır. Sistem ergodik olsun. @prop:wmx-eigenvalue-group gereğince özdeğerler bir $\Lambda$ grubu oluşturur, her özuzayın boyutu $1$'dir ve her özfonksiyonun modülü sabittir. $L^2(\mu)$ ayrılabilirse $\Lambda$ sayılabilirdir.

::: theorem thm:kpm-halmos-von-neumann (Halmos ve von Neumann)
Standart uzaylar üzerindeki iki ergodik sistemin spektrumu ayrık olsun. Bunlar, ancak ve ancak özdeğerleri aynı ise sıfır ölçülü kümeler farkıyla izomorftur. Böyle her sistem, sıfır ölçülü kümeler farkıyla, kompakt değişmeli metrik bir grubun Haar ölçüsüyle bir $R_a$ dönmesine izomorftur.
:::

Sistemlerin tersinir olduğu varsayılmaz, ama teorem tersinir olduklarını söyler. İspat, grubu $\Lambda$'dan kurar. Önce özdeğerler gibi çarpılan özfonksiyonlar seçiyoruz.

::: lemma lem:kpm-choice (Çarpılan özfonksiyonlar)
Bir sistem ergodik olsun ve özdeğerlerinin grubu $\Lambda$ sayılabilir olsun. $\lambda \in \Lambda$ için, değerlerinin modülü $1$ olan ve şu eşitlikleri sağlayan $g_\lambda$ özfonksiyonları vardır:
$$ g_\lambda \circ T = \lambda g_\lambda , \qquad g_\lambda g_\kappa = g_{\lambda\kappa} \qquad \text{hemen her yerde, şunların hepsi için: } \lambda, \kappa \in \Lambda . $$ {#eq:kpm-choice}
:::

::: proof
Her $\lambda$ için bir $f_\lambda$ özfonksiyonu seçin. Sıfır ölçülü bir küme üzerindeki bir değişiklikten ve bir sabite bölmeden sonra her yerde $\lvert f_\lambda \rvert = 1$ olduğunu varsayabiliriz. $f_\lambda f_\kappa$ fonksiyonu $\lambda\kappa$ için bir özfonksiyondur. Bu özdeğer basittir, dolayısıyla bir $c(\lambda, \kappa)$ sabitiyle hemen her yerde $f_\lambda f_\kappa = c(\lambda, \kappa) f_{\lambda\kappa}$'dır. Sayılabilir sayıda çift vardır, dolayısıyla bir $x_0$ noktası bu eşitliklerin hepsini sağlar. $g_\lambda = f_\lambda / f_\lambda(x_0)$ olsun. Eşitliği $x_0$'daki değerine bölersek hemen her yerde $g_\lambda g_\kappa = g_{\lambda\kappa}$ elde ederiz.
:::

*Grup.* $\mathbb{S}^1 = \{ z \in \mathbb{C} : \lvert z \rvert = 1 \}$ olsun ve $G_\Lambda$, bütün $y : \Lambda \to \mathbb{S}^1$ homomorfizmalarının kümesi olsun. $G_\Lambda$, $(yz)(\lambda) = y(\lambda)z(\lambda)$ çarpımıyla bir gruptur. $y(\lambda\kappa) = y(\lambda)y(\kappa)$ eşitlikleri, sayılabilir sayıda çemberin $(\mathbb{S}^1)^\Lambda$ çarpımının kapalı bir alt kümesini tanımlar; bu çarpım kompakttır (@thm:tych-tychonoff) ve metriklenebilirdir (@thm:metz-countable-product). Demek ki $G_\Lambda$ kompakt değişmeli metrik bir gruptur. $\lambda \mapsto \lambda$ kapsaması onun bir elemanıdır; buna $a$ deriz.

::: lemma lem:kpm-map (Gruba giden dönüşüm)
@lem:kpm-choice lemmasındaki durumda $\theta(x) = (g_\lambda(x))_{\lambda \in \Lambda}$ dönüşümü, bir $\nu$ Haar ölçüsüyle $G_\Lambda$'nın $R_a$ dönmesine bir çarpan dönüşümüdür. $R_a$ dönmesi tek türlü ergodiktir.
:::

::: proof
$X'$, @eq:kpm-choice eşitliklerinin bütün $n \ge 0$, bütün $\lambda$ ve bütün $\kappa$ için $T^nx$'te geçerli olduğu $x$ noktalarının kümesi olsun. Ölçüsü $1$'dir ve $TX' \subseteq X'$'dür. $x \in X'$ için $\theta(x)$ listesi bir homomorfizmadır ve $\theta(Tx) = (\lambda g_\lambda(x))_\lambda = a \, \theta(x)$'tir. $\theta$ dönüşümü ölçülebilirdir, çünkü koordinatları ölçülebilirdir. $\nu = \theta_*\mu$ olsun. O zaman $\theta$, $T$'den $\nu$ ölçüsüyle $R_a$'ya bir çarpan dönüşümüdür.

$\lambda \in \Lambda$ için $\chi_\lambda(y) = y(\lambda)$, $G_\Lambda$ üzerinde sürekli bir fonksiyon olsun. $E$ bu fonksiyonların germesi olsun. $\chi_1 = 1$'i içerir; $\chi_\lambda \chi_\kappa = \chi_{\lambda\kappa}$ ve $\overline{\chi_\lambda} = \chi_{\lambda^{-1}}$ olduğundan çarpımlar ve eşlenikler altında kapalıdır. $G_\Lambda$'nın noktalarını ayırır. @thm:sw-complex gereğince $E$, $C(G_\Lambda)$ içinde yoğundur.

$\lambda \ne 1$ için $\int \chi_\lambda \, d\nu = \int g_\lambda \, d\mu = 0$'dır, çünkü $g_\lambda$ sabitlere ortogonaldir. $b \in G_\Lambda$ için $\int \chi_\lambda(by) \, d\nu(y) = b(\lambda) \int \chi_\lambda \, d\nu = 0$ da olur. Demek ki $b$ ile öteleme, $E$ içindeki hiçbir fonksiyonun integralini değiştirmez; yoğunluk ve @thm:rmk-riesz gereğince de $\nu$'yü korur. $R_a$ dönmesi, ergodik bir sistemin çarpanı olarak $\nu$ için ergodiktir. Demek ki @thm:uqe-group-rotation uygulanır: $R_a$ tek türlü ergodiktir ve $\nu$, Haar ölçüsüdür.
:::

::: proof (@thm:kpm-halmos-von-neumann teoreminin ispatı)
$L^2(\mu)$ uzayı ayrılabilirdir, dolayısıyla $\Lambda$ sayılabilirdir ve $\theta$ vardır.

*Birebirlik.* $F \mapsto F \circ \theta$ dönüşümü $L^2(\nu)$'den $L^2(\mu)$'ye bir izometridir. Görüntü kümesi kapalıdır ve her $g_\lambda = \chi_\lambda \circ \theta$'yı içerir, dolayısıyla $L^2(\mu)$'dür. $B_1, B_2, \dots$, $X$'in noktalarını ayıran Borel kümeleri olsun. Her $n$ için $G_\Lambda$ üzerinde, hemen her yerde $F_n \circ \theta = 1_{B_n}$ olan bir $F_n$ Borel fonksiyonu vardır. $X_0 \subseteq X'$, bu eşitliklerin hepsinin geçerli olduğu küme olsun. $x, x' \in X_0$ için $\theta(x) = \theta(x')$ ise $x$ ve $x'$ aynı $B_n$ kümelerindedir, dolayısıyla $x = x'$'dür.

*Ters dönüşüm.* @lem:mps-inverse gereğince, $\theta(X_1)$ bir Borel kümesi ve $\theta^{-1}$ onun üzerinde ölçülebilir olacak biçimde, ölçüsü $1$ olan bir $X_1 \subseteq X_0$ Borel kümesi vardır. $X_2 = \bigcap_{n \ge 0} T^{-n}X_1$ olsun. $Y_2 = \theta(X_2)$ kümesi, $\theta^{-1}$ altında bir ters görüntü olarak bir Borel kümesidir ve $\theta^{-1}(Y_2) \supseteq X_2$ olduğundan $\nu(Y_2) = 1$'dir. Ayrıca $aY_2 = \theta(TX_2) \subseteq Y_2$'dir. Demek ki $\theta : X_2 \to Y_2$, @eq:kpm-isomorphic anlamında sıfır ölçülü kümeler farkıyla bir izomorfizmadır.

*İki sistem.* İzomorf sistemlerin özdeğerleri @prop:kpm-spectral-properties gereğince aynıdır. Tersine, ikisinin de grubu $\Lambda$ olsun. $G_\Lambda$'nın $R_a$ dönmesi yalnızca $\Lambda$'ya bağlıdır ve @lem:kpm-map gereğince, dönmenin biricik değişmez olasılık ölçüsü olarak $\nu$ de öyledir. $\theta : X_2 \to Y_2$ ve $\theta' : X_2' \to Y_2'$ iki sistemin dönüşümleri olsun. $Y = Y_2 \cap Y_2'$ kümesinin ölçüsü $1$'dir ve $aY \subseteq Y$'dir. Demek ki $(\theta')^{-1} \circ \theta$, $\theta^{-1}(Y)$'den $(\theta')^{-1}(Y)$'ye bir izomorfizmadır.
:::

Demek ki ayrık spektrumlu ergodik standart sistemler için operatör her şeyi bilir. @pit:kpm-spectral uyarısındaki kaydırmalar için bilmez.

::: example ex:kpm-discrete (Hangi sistemlerin spektrumu ayrıktır)
1. İrrasyonel bir dönme için $\Lambda = \{ e^{2\pi i n\alpha} : n \in \mathbb{Z} \}$'dir. $\Lambda$'nın bir $y$ homomorfizması $y(e^{2\pi i\alpha}) \in \mathbb{S}^1$ ile verilir ve bu herhangi bir sayı olabilir. Demek ki $G_\Lambda$ çemberdir ve $\theta$, $e_1$ dalgasıdır.
2. $1, \alpha, \beta$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımsız olmak üzere, $\mathbb{T}^2$'nin $(\alpha, \beta)$ kadar dönmesi ergodiktir (@ex:uqe-torus). Özdeğerleri $k, l \in \mathbb{Z}$ için $e^{2\pi i(k\alpha + l\beta)}$ sayılarıdır. Bunlar çemberde yoğundur (@fig:kpm-group). Ayrık kelimesi, nokta kütlelerinin toplamları olan $\sigma_f$ ölçülerine ilişkindir.
3. $2$ tabanındaki odometrenin özdeğerleri, mertebeleri $2^k$ olan birim köklerdir (@exr:kpm-odometer).
4. İkiye katlama dönüşümü, Bernoulli kaydırmaları ve kedi dönüşümü zayıf karıştırıcıdır. Özfonksiyonları sabittir, dolayısıyla spektrumları ayrık değildir.
:::

::: figure fig:kpm-group {fig=n16-kpm-group width=0.95}
$\mathbb{T}^2$'nin $(\alpha, \beta) = (\sqrt2, \sqrt3)$ kadar dönmesinin $e^{2\pi i(k\alpha + l\beta)}$ özdeğerleri. Solda: $\lvert k \rvert, \lvert l \rvert \le 3$ olan $(k, l)$ çiftleri. Sağda: çember üzerindeki $49$ özdeğer. İşaretli noktalardan biri öbür ikisinin çarpımıdır: $(2, 1) + (-1, 1) = (1, 2)$.
:::

::: check chk:kpm-discrete
1. $T$, standart bir uzay üzerinde ergodik ve spektrumu ayrıksa $T$ ile $T^{-1}$'in sıfır ölçülü kümeler farkıyla izomorf olduğunu gösterin.
2. $q$ nokta üzerindeki eşit ağırlıklı devirli sisteme hangi grup karşılık gelir?
3. İspat, uzayın standart olmasını nerede kullanır?
:::
