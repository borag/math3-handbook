---
title: "Çözümler"
source: content/G6-riemann-surfaces/06-riemann-roch/solutions.md
source_hash: "a68992ee"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rroc-examples
1. Fazlalık $l(n [0]) - n$'dir; bu, $n = 0$ için $1$, $n \geq 1$ için $0$'dır. $l(-n [0])$ da $n = 0$ için $1$, $n \geq 1$ için $0$'dır. Bu, $K = 0$ ile teoreme uyar.
2. $f \in L(Q_0 + Q_1)$ ve $h = (x - x(Q_0))(x - x(Q_1))$ olsun. Çarpanların $Q_0$ ve $Q_1$'de mertebesi $2$ olan sıfırları vardır. Demek ki $f h$'nin biricik kutbu $\infty$'dadır ve mertebesi en çok $4$'tür; $Q_0$ ve $Q_1$'de sıfırları vardır. Tabloya göre $fh = a + b x + c x^2$'dir. Bu polinomun kökleri $x(Q_0)$ ve $x(Q_1)$'dir, dolayısıyla $f h = c h$ ve $f = c$'dir.
3. İkisi de. $1 + 1 + 1 = 3$ sabit vardır ve yalnızca sabit fonksiyonlar kalır, dolayısıyla denklemler $2$ sabiti eler.
:::

::: answer chk:rroc-inequality
1. @eq:rroc-inequality-rank gereğince $r = 4 - (l(n \infty) - n + 1)$'dir. Bu, $2, 3, 3, 4, 4$ verir.
2. @eq:rroc-inequality-rank gereğince $r(D) = \deg D + 1 + g - l(D)$'dir. Demek ki $r(0) = g$ ve $r(p) = 1 + 1 + g - 1 = g + 1$'dir.
3. $W(2 [0])$'ı $dz/z^2$ ve $dz/z^3$ gerer. $dz/z$ formu dışarıda kalır, çünkü $0$'daki rezidüsü $1$'dir. Boyut $2 = \deg D + g$'dir.
:::

::: answer chk:rroc-laurent-tails
1. @prop:divl-sphere-spaces ve @thm:divl-dimension-bound gereğince $\deg D \geq -1$ için $l(D) = \deg D + 1$'dir. $g = 0$ ile birinci biçim $h^1(D) = l(D) - \deg D - 1 = 0$ verir.
2. $dz$ ile eşleşme $\operatorname{Res}_0 (dz/z) = 1 \neq 0$'dır, dolayısıyla $H^1(0)$'daki sınıf $0$ değildir. Aile $\mathcal{R}([0])$'dadır, dolayısıyla $H^1([0])$'daki sınıfı $0$'dır.
3. $H^1(D) \to H^1(E)$ dönüşümü örtendir, dolayısıyla $h^1(E) = 0$'dır. Şimdi @eq:rroc-invariant eşitliğini kullanın.
:::

::: answer chk:rroc-serre-duality
1. $l(-p) = 0$'dır, dolayısıyla $h^1(-p) = -(-1 + 1 - g) = g$'dir. Dualite gereğince $l(K + p) = g$'dir. Demek ki $\Omega(-p)$'nin boyutu $g$'dir ve $\Omega(X)$'e eşittir: tek bir basit kutbu olan ve başka kutbu olmayan hiçbir diferansiyel yoktur. Bu, rezidü teoreminden de çıkar.
2. $\deg(K - D) = 0$'dır, dolayısıyla $K - D$ esas ise $l(K - D)$, $1$'dir, aksi hâlde $0$'dır. Teorem $l(D) = g - 1 + l(K - D)$ verir.
3. Burada $K = 0$'dır. $D$ ve $-D$ esas olmadığından, @prop:divl-torus-spaces gereğince $l(D) = 0$ ve $l(-D) = 0$'dır. Sağ taraf $0 + 1 - 1 = 0$'dır.
:::

::: answer chk:rroc-consequences
1. Dereceler $2g$ ve $2g - 1$'dir; ikisi de $2g - 2$'den büyüktür. Demek ki $l(K + p + q) = g + 1$ ve $l(K + p) = l(K + q) = g$'dir. Demek ki $\Omega(-p) = \Omega(-q) = \Omega(X)$'tir ve $\Omega(-p - q)$, $\Omega(X)$'te olmayan bir diferansiyel içerir. Bunun $p$'de ya da $q$'da bir kutbu vardır, rezidü teoremi gereğince de ikisinde birden kutbu vardır.
2. $d < 0$ için $0$'dır, $d \geq 3$ için $d - 1$'dir. $d = 0$ için $0$ ve $1$ değerleri ortaya çıkar, $d = 1$ için de öyledir, $d = 2$ için ise $1$ ve $2$ değerleri ortaya çıkar.
3. Riemann-Roch teoremi gereğince $l(K - D) = l(D) - 3 + g \geq 1$'dir. Demek ki Clifford teoremi uygulanır ve $l(D) \leq 2$ verir. O hâlde $l(D) = 2$'dir.
:::

::: answer chk:rroc-weierstrass
1. $0, 3, 4, 6, 7, 8, \dots$ sayılarına ulaşılır. Boşluklar $1, 2, 5$'tir, dolayısıyla $g = 3$ ve ağırlık $8 - 6 = 2$'dir.
2. @prop:rroc-gaps gereğince $2g - 1$, ancak ve ancak bir $\omega \in \Omega(X)$'in $p$'deki mertebesi $2g - 2$ ise bir boşluktur. $\deg \omega = 2g - 2$ olduğundan bu, $\operatorname{div} \omega = (2g - 2) p$ demektir.
3. $g = 3$'tür, dolayısıyla $8$ nokta vardır: $\infty$ ve $y = 0$ olan yedi nokta. Her birinin ağırlığı $3 \cdot 2/2 = 3$'tür. Toplam $24 = 3^3 - 3$'tür.
:::

## Alıştırmalar

::: solution exr:rroc-sphere-spaces
Burada $g = 0$ ve $\deg K = -2$'dir. $\deg D \geq -1$ için $\deg(K - D) \leq -1$'dir, dolayısıyla $l(K - D) = 0$ ve $l(D) = \deg D + 1 \geq 0$'dır. $\deg D \leq -1$ için $l(D) = 0$'dır. İki durumda da $l(D) = \max(0, \deg D + 1)$'dir.
:::

::: solution exr:rroc-torus-terms
$dz$ diferansiyelinin sıfırı ve kutbu yoktur, dolayısıyla $K = 0$ ve $l(K) = 1$'dir. @eq:rroc-serre-dimension gereğince $h^1(D) = l(-D)$'dir. Demek ki $h^1(0) = l(0) = 1$, $h^1([0]) = l(-[0]) = 0$ ve $h^1(-[0]) = l([0]) = 1$'dir.
:::

::: solution exr:rroc-sphere-gaps
$0 \leq k \leq n$ olan $(z - a)^{-k}$ fonksiyonları $L(n [a])$'dadır. $a$'daki mertebeleri farklıdır, dolayısıyla bağımsızdırlar. $l(n [a]) = n + 1$ olduğundan bir taban oluştururlar. Her $n \geq 1$ için $(z - a)^{-n}$ fonksiyonunun $a$'da mertebesi tam olarak $n$ olan bir kutbu vardır ve başka kutbu yoktur. Demek ki $n$ bir boşluk değildir.
:::

::: solution exr:rroc-h1-sphere
1. $K = -2 \infty$ ile $h^1(n \infty) = l((-2 - n) \infty) = \max(0, -1 - n)$'dir. Bu, $n \geq -1$ için $0$, $n = -2, -3, -4, \dots$ için $1, 2, 3, \dots$'tür.
2. $\Omega(-3 [0])$, mümkün olan biricik kutbu $0$'da olan ve bu kutbunun mertebesi en çok $3$ olan diferansiyellerden oluşur. $w = 1/z$ ile $dz/z^m = -w^{m - 2} \, dw$'dir ve bu, $\infty$'da ancak ve ancak $m \geq 2$ ise holomorftur. Demek ki bir taban $dz/z^2$, $dz/z^3$'tür ve bu, $h^1(-3 [0]) = 2$ ile uyuşur. $r$ ve $s$'nin $0$'daki filizleri $z$ ve $z^2$, başka yerlerdeki filizleri $0$ olsun. O zaman $\langle r, dz/z^2 \rangle = 1$, $\langle r, dz/z^3 \rangle = 0$, $\langle s, dz/z^2 \rangle = 0$ ve $\langle s, dz/z^3 \rangle = 1$'dir. Demek ki $r$ ve $s$ dual tabanı temsil eder.
:::

::: solution exr:rroc-base-points
1. $\deg D > 2g - 2$ ise $\deg(K - D) < 0$'dır, dolayısıyla $l(K - D) = 0$'dır.
2. 1\. madde gereğince $l(D) = g \geq 1$'dir. $p$ noktası ancak ve ancak $l(D - p) = g$ ise bir taban noktasıdır. $\deg(D - p) = 2g - 2$ olduğundan teorem $l(D - p) = g - 1 + l(K - D + p)$ verir; burada $K - D + p$'nin derecesi $0$'dır. Demek ki $l(D - p) = g$, ancak ve ancak $K - D + p$ esas ise, yani $D \sim K + p$ ise doğrudur.
3. $K + p$ böleninin derecesi $2g - 1$'dir ve $p$ onun taban noktasıdır.
:::

::: solution exr:rroc-genus-one-degree-two
1. @prop:rroc-large-degree gereğince $l(p + q) = 2$'dir, dolayısıyla $L(p + q)$ sabit olmayan bir $f$ fonksiyonu içerir. Kutupları $p + q$ ile sınırlıdır. Mertebesi $1$ olan yalnız bir kutbu olsaydı, @cor:brc-simple-pole gereğince $g = 0$ olurdu. Demek ki kutupların böleni $p + q$'dur ve $f$'nin derecesi $2$'dir.
2. Riemann-Hurwitz formülü gereğince $0 = 2 \cdot (-2) + b$'dir. Her dallanma noktasının katlılığı $2$'dir, dolayısıyla bunlardan $b = 4$ tane vardır. $p = q = 0$ olan bir simit üzerinde fonksiyon, $a \neq 0$ ile, $a \wp + c$'dir ve bunlar mertebesi en çok $2$ olan dört noktadır.
:::

::: solution exr:rroc-degree-one
$1, f, f^2, \dots, f^n$ fonksiyonları $L(np)$'dedir ve $p$'deki mertebeleri farklıdır. Demek ki $l(np) \geq n + 1$'dir. $n > 2g - 2$ için @prop:rroc-large-degree, $l(np) = n + 1 - g$ verir. Demek ki $g \leq 0$ ve $g = 0$'dır. @prop:rroc-large-degree önermesinin ispatı 1. madde için @cor:brc-simple-pole sonucunu kullanmaz.
:::

::: solution exr:rroc-gaps-seven
1. $x$ ve $y$'nin kutup mertebeleri $2$ ve $7$'dir. @prop:divl-hyperelliptic-basis gereğince kutup mertebeleri $0, 2, 4, 6, 7, 8, \dots$'dir, dolayısıyla boşluklar $1, 3, 5$'tir. Ağırlık $9 - 6 = 3$'tür.
2. $dx/y$ diferansiyelinin böleni $4 \infty$'dur, çünkü $\infty$'da $dx$'in mertebesi $-3$ ve $y$'nin mertebesi $-7$'dir. Demek ki $x^2 \, dx/y$, $x \, dx/y$ ve $dx/y$'nin $\infty$'daki mertebeleri $0$, $2$ ve $4$'tür.
3. $(1, 0)$ noktası $x$'in bir dallanma noktasıdır, dolayısıyla boşlukları $1, 3, 5$'tir. $(0, i)$ noktası dallanma noktası değildir, dolayısıyla bir Weierstrass noktası değildir ve boşlukları $1, 2, 3$'tür.
:::

::: solution exr:rroc-genus-two-pairs
1. $D = p + q$ için teorem, $\deg(K - D) = 0$ ile, $l(D) = 1 + l(K - D)$ verir. Demek ki $K - D$ esas ise, yani $D$ bir kanonik bölense $l(D) = 2$'dir, aksi hâlde $l(D) = 1$'dir.
2. Efektif kanonik bölenler $|2 \infty|$'un elemanlarıdır. @ex:divl-genus-two-map gereğince bunlar, $\sigma(x, y) = (x, -y)$ ile, $x$'in $P + \sigma(P)$ lifleridir. Demek ki $q = \sigma(p)$'dir ve $p = q$ yalnızca $\infty$'da ve $y = 0$ olan beş noktada ortaya çıkar.
:::

::: solution exr:rroc-torus-principal-parts
1. $\Omega(\mathbb{C}/\Lambda)$ uzayını $dz$ gerer. @cor:rroc-mittag-leffler gereğince koşul $\sum_i \operatorname{Res}_{a_i}(c_i \, dz/(z - a_i)) = \sum_i c_i = 0$'dır.
2. $0$'da $\wp' = -2 z^{-3} + O(z)$ ve $\wp = z^{-2} + O(z^2)$'dir, dolayısıyla oran $-2/z + O(z)$'dir. Esas kısım $-2/z$'dir. Paydanın öteki sıfırları $\pm a$'dadır. Paydanın derecesi $2$ olduğundan bunlar farklı ve basittir. $a$'da pay $2 \wp'(a) \neq 0$ ve payda $\wp'(a)(z - a) + \cdots$'dır, dolayısıyla esas kısım $2/(z - a)$'dır. $-a$'da pay $\wp'(-a) + \wp'(a) = 0$'dır, dolayısıyla kutup yoktur. Katsayıların toplamı $0$'dır.
:::

::: solution exr:rroc-exact-sequence
1. Birinci dönüşüm içermedir. İkincisi $f$'yi sınıfına gönderir. Üçüncüsü $r$'nin sınıfını $H^1(D)$'deki sınıfına gönderir ve $\mathcal{R}(D)$, $0$'a gittiği için iyi tanımlıdır. Sonuncusu doğal dönüşümdür. *$L(E)$'de:* $f \in L(E)$'nin sınıfı ancak ve ancak $f \in \mathcal{R}(D) \cap \mathcal{M}(X) = L(D)$ ise $0$'dır. *$\mathcal{R}(E)/\mathcal{R}(D)$'de:* $r \in \mathcal{R}(E)$, ancak ve ancak $s \in \mathcal{R}(D)$ ve $f \in \mathcal{M}(X)$ ile $r = s + f$ ise $0$'a gider. O zaman $f = r - s \in L(E)$'dir, dolayısıyla $r$ ile $f$'nin sınıfı aynıdır. Tersine, $f \in L(E)$'nin sınıfları $0$'a gider. *$H^1(D)$'de:* $r$'nin sınıfı, ancak ve ancak $s \in \mathcal{R}(E)$ ile $r = s + f$ ise, yani bu sınıf $\mathcal{R}(E)$'nin bir elemanının sınıfıysa, $H^1(E)$'de $0$'a gider. *$H^1(E)$'de:* her $r \in \mathcal{R}$'nin $H^1(D)$'de bir sınıfı vardır, dolayısıyla dönüşüm örtendir.
2. Üçüncü uzayın boyutu $\deg E - \deg D$'dir. $h^1(D)$, $h^1(E)$'den biri sonluysa bütün uzaylar sonlu boyutludur ve boyutların işaret değiştiren toplamı $0$'dır:
$$ l(D) - l(E) + (\deg E - \deg D) - h^1(D) + h^1(E) = 0 . $$
Demek ki $l - h^1 - \deg$ değeri $D$ ve $E$ için aynıdır. Bu değerin $1 - g$ olduğu $0$'da başlayın, $\max(D, 0)$'a çıkın ve sonra $D$'ye inin.
:::

::: solution exr:rroc-period-proof
1. $\sigma = \theta_2 \in \Omega(X) \subseteq W(D)$ alın. O zaman $\tilde\sigma$ ile $\theta_2$'nin farkı tam bir formdur. $\beta$ kapalı olduğundan $\int_X \tilde\sigma \wedge \beta = \int_X \theta_2 \wedge \beta$'dır. $\theta_2 \wedge \theta_1 = 0$ olduğundan bu, $0 = \int_X \theta_2 \wedge \bar\theta_2$ verir. $\theta_2 = h \, dz$ ile bu form $-2i |h|^2 \, dx \wedge dy$'dir, dolayısıyla $\theta_2 = 0$'dır.
2. $X_\varepsilon$, üzerlerinde $\tilde\sigma = 0$ olan küçük $|z_i| < \varepsilon$ diskleri çıkarılmış $X$ olsun. $X_\varepsilon$ üzerinde, ikisinin de tipi $(1, 0)$ olduğundan, $\sigma \wedge \theta = 0$'dır. Demek ki $\tilde\sigma \wedge \theta = - \sum_i d(\chi_i G_i \theta)$'dır. Çemberler $\partial X_\varepsilon$ içinde saat yönünde döner, dolayısıyla Stokes teoremi, saat yönünün tersine dönen çemberlerle, $\int_X \tilde\sigma \wedge \theta = + \sum_i \int_{|z_i| = \varepsilon} G_i \theta = 2 \pi i \sum_i \operatorname{Res}_{p_i}(G_i \theta)$ verir.
3. $H^1(X; \mathbb{C})$ üzerindeki $([\alpha], [\beta]) \mapsto \int_X \alpha \wedge \beta$ bilineer formu dejenere değildir: bir $\alpha \neq 0$ harmonik diferansiyeli için $\beta = \star \bar\alpha$ formu kapalıdır ve $\int_X \alpha \wedge \star \bar\alpha > 0$'dır. Demek ki $W(D)$'nin görüntüsünün koboyutu, bütün $\sigma \in W(D)$ için $\int_X \tilde\sigma \wedge \beta = 0$ olan $[\beta]$ sınıflarının uzayının boyutudur. @thm:hodg-dimension gereğince $\beta = \theta_1 + \bar\theta_2$ alabiliriz ve 1. madde gereğince $\beta = \theta$ holomorftur. $D = \sum n_i p_i$ olsun. $1 \leq m \leq n_i$ olan $\sigma = \sigma_{i, m}$ için ilkel, $p_i$ yakınında $G_i = - z_i^{-m}/m$ artı holomorf bir fonksiyondur ve öteki noktaların yakınında holomorftur. Demek ki 2. madde gereğince koşul, $1 \leq m \leq n_i$ için $\theta$'da $z_i^{m - 1}$'in katsayısının $0$ olduğunu söyler. Bütün $i$ ve $m$ için bu, $\theta \in \Omega(D)$ demektir. Demek ki $2g - r(D) = \dim \Omega(D) = l(K - D)$'dir ve @eq:rroc-inequality-rank teoreme dönüşür.
:::

::: solution exr:rroc-genus-two-equation
1. @prop:rroc-genus-two gereğince $p$'deki boşluklar $1$ ve $3$'tür. Demek ki $p$'deki kutuplarının mertebeleri $2$ ve $5$ olan ve başka kutbu olmayan $x$ ve $y$ fonksiyonları vardır. @prop:rroc-large-degree gereğince $l(10 p) = 9$'dur. $1, x, x^2, x^3, x^4, x^5, y, xy, x^2 y, y^2$ on fonksiyonu $L(10p)$'dedir. Kutup mertebeleri $0, 2, 4, 6, 8, 10, 5, 7, 9, 10$'dur. Demek ki aşikâr olmayan bir bağıntı vardır ve yalnızca $x^5$ ile $y^2$'nin mertebeleri aynı olduğundan bağıntıda ikisi de geçer. Böldükten sonra, $\deg q \leq 2$ ve $\deg k = 5$ ile, $y^2 + q(x) \, y = k(x)$ olur. $y$'nin yerine, yine mertebesi $5$ olan bir kutbu olan $y + \frac{1}{2} q(x)$'i koyun. O zaman, derecesi $5$ olan $h = k + \frac{1}{4} q^2$ ile, $y^2 = h(x)$ olur.
2. $h = (x - a)^2 k_1(x)$ olduğunu varsayın ve $w = y/(x - a)$ olsun. O zaman $\deg k_1 = 3$ ile $w^2 = k_1(x)$'tir, dolayısıyla $w$'nin biricik kutbu $p$'dedir ve mertebesi $3$'tür. Ama $3$ bir boşluktur.
3. $Y$, $y^2 = h(x)$'in kompakt yüzeyi olsun. $q \mapsto (x(q), y(q))$ dönüşümü, $x$ ya da $y$ bu eğrinin her noktasında bir harita olduğundan, $X \setminus \{ p \}$'den afin eğriye holomorftur. $q \to p$ için $x(q) \to \infty$'dur, dolayısıyla dönüşüm $p \mapsto \infty$ ile sürekli olarak genişler ve $\Phi \colon X \to Y$ genişlemesi, kaldırılabilir tekillikler üzerine Riemann teoremi gereğince holomorftur. $X$ üzerindeki $x$ fonksiyonu, $Y$ üzerindeki $x_Y$ fonksiyonuyla, $x_Y \circ \Phi$'dir. İkisinin de derecesi $2$'dir ve dereceler çarpılır. Demek ki $\Phi$'nin derecesi $1$'dir ve $\Phi$ biholomorftur.
:::

::: solution exr:rroc-clifford-cases
1. $l(D) = 0$ ise ispatlanacak bir şey yoktur. $l(D) > 0$ ve $l(K - D) > 0$ ise @prop:rroc-clifford önermesini kullanın. $l(K - D) = 0$ ise $l(D) = \deg D + 1 - g$'dir. $\deg D \leq 2g$ olduğundan bu, en çok $\frac{1}{2} \deg D + 1$'dir.
2. @prop:rroc-hyperelliptic-weierstrass gereğince, $0$'dan $2k \leq 2g - 2$'ye kadar boşluk olmayan sayılar $0, 2, \dots, 2k$'dir. Bunlar $k + 1$ tanedir.
3. $X$ hipereliptik ise $f$, $\mathbb{P}^1$'e giden, derecesi $2$ olan bir holomorf dönüşüm ve $D$, kutuplarının böleni olsun. O zaman $1, f \in L(D)$'dir, dolayısıyla $l(D) \geq 2$ ve 1. madde gereğince $l(D) = 2$'dir. Tersine, $\deg D = 2$ ve $l(D) = 2$ olsun. Sıfırdan farklı bir $h \in L(D)$ için $E = \operatorname{div} h + D$ böleni efektiftir, derecesi $2$'dir ve $l(E) = 2$'dir. Sabit olmayan bir $f \in L(E)$'nin, katlılıklarıyla sayıldığında, en çok iki kutbu vardır. $g \neq 0$ olduğundan kutup sayısı bir değildir. Demek ki derecesi $2$'dir.
4. Cinsi $3$ olan hipereliptik bir yüzey üzerinde, boşlukları $1, 3, 5$ ve ağırlığı $3$ olan Weierstrass noktaları vardır. Pürüzsüz bir düzlem kuartiği üzerinde ise @eq:rroc-quartic-weight gereğince her noktanın boşlukları $1, 2, m + 1$'dir.
:::

::: solution exr:rroc-weil
1. $\varphi_1$ ve $\varphi_2$, $\mathcal{R}(D_1)$ ve $\mathcal{R}(D_2)$ üzerinde $0$ ise ikisi de $\mathcal{R}(\min(D_1, D_2))$ üzerinde $0$'dır, toplamları da öyledir. $\mathcal{R}(D)$ üzerinde $\varphi = 0$ ve $f \in L(A)$ ise $\mathcal{R}(D - A)$ üzerinde $f \varphi = 0$ ve $\mathcal{M}(X)$ üzerinde $f \varphi = 0$'dır. Demek ki $\mathcal{W}$, $\mathcal{M}(X)$ üzerinde bir vektör uzayıdır. $0$ değildir: $\deg D < \min(0, g - 1)$ için birinci biçim $h^1(D) = - \deg D - 1 + g > 0$ verir. Sıfırdan farklı iki eleman için $D$'yi, ikisi de $\mathcal{R}(D)$ üzerinde $0$ olacak biçimde seçin. @lem:rroc-functionals gereğince bunlar bağımlıdır.
2. $f \in L(D)$ için $f \varphi$ fonksiyoneli $\mathcal{R}(D - D) = \mathcal{R}(0)$ üzerinde $0$'dır, dolayısıyla $H^1(0)$ üzerinde bir fonksiyoneldir. $f \neq 0$ ise $f \varphi \neq 0$'dır, çünkü her aile bir $r$ için $f r$'dir. Demek ki $f \mapsto f \varphi$ birebirdir ve $l(D) \leq h^1(0) = g$'dir. Birinci biçim gereğince $\deg D \leq l(D) - 1 + g \leq 2g - 1$'dir.
3. Her noktada görüldüğü gibi $\mathcal{R}(D) + \mathcal{R}(E) = \mathcal{R}(\max(D, E))$'dir. Demek ki $D$ ve $E$ ile birlikte $\max(D, E)$ de kümeye aittir. 2\. madde gereğince dereceler sınırlıdır. $W$, derecesi en büyük olan bir eleman olsun. Bütün öteki $E$ elemanları için $\max(W, E) \geq W$'nin derecesi daha büyük değildir, dolayısıyla $W$'dir ve $E \leq W$'dir. Tersine, her $E \leq W$ için $\mathcal{R}(E)$ üzerinde $\varphi = 0$'dır. Şimdi $\mathcal{R}(E)$ üzerinde $f \varphi = 0$, ancak ve ancak $f \mathcal{R}(E) = \mathcal{R}(E - \operatorname{div} f)$ üzerinde $\varphi = 0$ ise, yani $E - \operatorname{div} f \leq W$ ise doğrudur. Demek ki $\operatorname{div}(f \varphi) = \operatorname{div} f + W$'dir.
4. $H^1(D)$ üzerindeki fonksiyoneller, $\mathcal{W}$'nin $\mathcal{R}(D)$ üzerinde $0$ olan elemanlarıdır. 1\. madde gereğince bunlar $f \in \mathcal{M}(X)$ olan $f \varphi$'lerdir ve 3. madde gereğince koşul $f = 0$ ya da $\operatorname{div} f + W \geq D$'dir. Bu, $f \in L(W - D)$ demektir. Demek ki $h^1(D) = l(W - D)$'dir. $D = 0$ için $l(W) = h^1(0) = g$ buluruz. $D = W$ için $h^1(W) = l(0) = 1$ buluruz ve birinci biçim $g - 1 = \deg W + 1 - g$ verir.
:::

::: solution exr:rroc-brill-noether
1. $\sum_j c_j \omega_j$ diferansiyeli ancak ve ancak her $i$ için $\sum_j h_{ij}(p_i) c_j = 0$ ise $\Omega(D)$'dedir. Demek ki $l(K - D) = g - \operatorname{rank} B$'dir ve teorem $l(D) = d + 1 - g + g - \operatorname{rank} B$ verir.
2. $K - D \sim D'$ olduğundan $l(D) - l(D') = \deg D + 1 - g$'dir. $\deg D + \deg D' = 2g - 2$'den $\frac{1}{2} (\deg D - \deg D') = \deg D - (g - 1)$ buluruz.
3. Koordinatları, noktalar $Z \neq 0$'da olacak biçimde seçin. @prop:rroc-plane-differentials gereğince $\Omega(C)$'nin bir tabanı $dx/f_y$, $x \, dx/f_y$, $y \, dx/f_y$'dir ve $dx/f_y$'nin orada sıfırı yoktur. Demek ki $B$'nin $i$. satırı $(1, x(p_i), y(p_i))$'nin sıfırdan farklı bir katıdır. Rank, bir doğru üzerindeki noktalar için $2$, bir doğru üzerinde olmayan üç nokta için $3$'tür. $l(D)$'nin üç değeri $3 + 1 - 2 = 2$, $3 + 1 - 3 = 1$ ve $4 + 1 - 2 = 3$'tür.
:::

::: solution exr:rroc-compute
1. Program `Table(g, 4*g)`'yi çağırır. $l(n \infty)$ satırları $g = 1$ için $1, 1, 2, 3, 4$, sonra $g = 2$ için $1, 1, 2, 2, 3, 4, 5, 6, 7$, sonra $g = 3$ için $1, 1, 2, 2, 3, 3, 4, 5, 6, 7, 8, 9, 10$ ve $g = 4$ için $1, 1, 2, 2, 3, 3, 4, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13$'tür. `TestTable` testi teoremi her satırda kontrol eder.
2. Boşluk, satırın büyümediği bir $n$'dir. Bunlar $1, 3, \dots, 2g - 1$'dir.
3. Sayı $l(K - n \infty)$'dur, yani $n$'den büyük boşlukların sayısıdır. En büyük değerini $n = 0$'da alır ve orada $4$'tür; ilk kez $n = 7 = 2g - 1$'de $0$ olur.
:::

::: solution exr:rroc-lean-count
```lean
import Mathlib.Data.Finset.Prod

example : ((Finset.range 6 ×ˢ Finset.range 2).filter
    (fun p => 2 * p.1 + 5 * p.2 ≤ 10)).card = 9 := by
  decide
```

$1, x, \dots, x^5$ altı tek terimlisi ile $y, xy, x^2 y$ üç tek terimlisi sayılır.
:::
