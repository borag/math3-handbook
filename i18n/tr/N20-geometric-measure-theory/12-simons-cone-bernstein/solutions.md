---
title: Cevaplar ve çözümler
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/solutions.md
source_hash: "835bc371"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:scon-opening
1. Bu küme $\{ \lvert x \rvert = 1, \, 0 < \lvert y \rvert < 1 \}$ kümesidir, yani bir çember ile merkezi çıkarılmış bir diskin çarpımıdır. Alan $2\pi \cdot \pi = 2\pi^2$ olur. Formül de aynısını verir: $(2\pi)^2 \int_0^1 v \, dv = 2 \pi^2$.
2. $(uv)^k$ ağırlığı $\lambda^{2k}$ ile, uzunluk ise $\lambda$ ile çarpılır. $M_\gamma$ yüzeyinin boyutu $2k + 1$'dir, bu yüzden alanı aynı biçimde ölçeklenir.
3. Maliyet $\int_0^1 v \, dv = \frac12$ olur. Bu, $0.4714$'ten büyüktür. Demek ki bu doğru parçası köşegeni geçemez.
:::

::: answer chk:scon-second-variation
1. Asli eğrilikler eksenin çevresinde $\frac1R$, eksen boyunca $0$'dır. Demek ki $H = \frac1R$ ve $\lvert A \rvert^2 = \frac{1}{R^2}$ olur.
2. Orada $A = 0$'dır, bu yüzden @eq:scon-stability eşitsizliğinin sol tarafı $0$'dır.
3. Burada $n = 6$'dır, bu yüzden koni ancak ve ancak $c \le \frac94$ ise kararlıdır.
:::

::: answer chk:scon-simons-identity
1. Küre üzerinde $\nu = x$ dış normaldir. $x_j$'nin küre boyunca gradyanı $e_j - x_j x$ olur, bu yüzden $\delta_i x_j = e_i \cdot e_j - x_i x_j$. Buradan $\Delta x_j = - \delta_i (x_i x_j) = -(\delta_i x_i) x_j = -(n-1) x_j$ ve $\lvert A \rvert^2 = n - 1$ elde edilir. Genel bir $H$ için ispat $\Delta \nu_j = \delta_j H - \lvert A \rvert^2 \nu_j$ verir. Küre üzerinde $H$ sabittir, bu yüzden yeni terim $0$'dır.
2. Radyal yöndeki türev $\delta_1 A_{1b} = - \frac1r A_{1b}$ olur ve $A_{1b} = 0$'dır, çünkü $\nu$ her ışın üzerinde sabittir.
3. Sol taraf $0$'dır, bu yüzden $\lvert \nabla A \rvert^2 = \lvert A \rvert^4$ olur ve bu da bir sabittir.
:::

::: answer chk:scon-stable-cones
1. Yalnızca @lem:scon-cone-gradient kullanılırken. @eq:scon-difference eşitsizliği her kararlı minimal hiperyüzey ve kompakt destekli her Lipschitz fonksiyonu $\rho$ için geçerlidir.
2. $\bigl( \frac{n-5}{2} \bigr)^2 = \frac94$ sayısından büyük olmalıdır. Elimizde yalnızca $2$ var.
3. Burada $\frac{5-n}{2} = -1$'dir. $-1 < a < \sqrt2$ ve $-\sqrt2 < b < -1$ olması gerekir. Örneğin $a = 0$ ve $b = -1.2$.
:::

::: answer chk:scon-regularity
1. O zaman boyut indirgemesi teoremi bu $k$ boyutunda $N = k$ ile uygulanır ve koninin tekil kümesinin ayrık olduğunu söyler. Demek ki koni tepe noktasının dışında pürüzsüzdür ve @thm:scon-stable-cones için gereken de budur.
2. $0$'dır, çünkü boyut en çok $n - 8 < n - 7$'dir.
3. Madde 2 gereğince $\operatorname{sing} E$ kümesinin yığılma noktası yoktur. Bu küme bir konidir. İçindeki bir $x \ne 0$ noktası, $x$'ten geçen ışının tamamını verirdi ve ışının her noktası bir yığılma noktasıdır.
:::

::: answer chk:scon-simons-cone
1. $\operatorname{div} \xi$'nin işareti. Koninin yakınında bu işaret $E$ içinde pozitif, dışında negatiftir. O zaman @eq:scon-flux bağıntısının sağ tarafı $C \varepsilon^{n-1}$ ile sınırlı değildir.
2. $\zeta_\varepsilon$ kesme fonksiyonu bir yuvarı çıkarır. Hata, $\lvert \nabla \zeta_\varepsilon \rvert$'nin integralidir, en çok $\frac{C}{\varepsilon} \cdot \varepsilon^n$'dir ve $0$'a yakınsar.
3. Burada $s = 1$, $p = 0$ ve $\lvert \nabla f \rvert = 1$'dir. Demek ki $\operatorname{div} \xi = 1 \cdot 1 \cdot 3 = 3$. Gerçekten de $y = 0$ üzerinde $\xi = \frac{x}{\lvert x \rvert}$'dir ve $\mathbb{R}^4$'te bu alanın oradaki diverjansı $3$'tür.
:::

::: answer chk:scon-bernstein
1. $x_n < u(x')$ ise $x_n - t < u(x')$ olur. Demek ki her $t > 0$ için $E - te \subset E$. Ölçekleme yalnızca $t$'yi değiştirir ve sıfır ölçülü kümeler farkıyla geçerli olan bir kapsama, $L^1_{\mathrm{loc}}$ içindeki bir limitte korunur.
2. Normal $\nu = e_1$'dir, bu yüzden $w = \nu \cdot e = 0$. Bu, Durum 2'dir.
3. O zaman $B$ matrisinin özdeğerleri için pozitif bir alt sınır yoktur ve $v$'nin sınırlı olması gerekmez. Liouville teoremi her ikisine de ihtiyaç duyar.
:::

::: answer chk:scon-recent
1. Tepe noktası olmadan tam değildir, çünkü bir ışın tepe noktasına sonlu zamanda ulaşır. Tepe noktasıyla birlikte ise pürüzsüz bir hiperyüzey değildir.
2. $M \times \mathbb{R}^2$ çarpımı. Tamdır, minimaldir ve bir hiperdüzlem değildir. $w > 0$ fonksiyonu $M$ üzerinde $\Delta w + \lvert A \rvert^2 w = 0$ denklemini çözüyorsa aynı fonksiyon çarpım üzerinde de işe yarar (@exr:scon-graphs-stable). @fig:scon-foliation içindeki yüzeyler için ikinci bir neden vardır: @lem:mnsr-product gereğince çarpım, çevreyi en küçükleyen bir kümenin sınırıdır.
3. Mazet'nin, Hong, Li ve Wang'ın, ve Chodosh, Mantoulidis, Schulze ve Wang'ın sonuçları.
:::

::: answer chk:scon-computing
1. Her yol, çeyrek düzlemde bir eksen üzerinde biten bir kırık çizgidir ve maliyeti yuvarlama farkıyla kesin olarak hesaplanır. Demek ki infimumdaki eğrilerden biridir.
2. Hayır. Yalnızca bu ızgara üzerindeki hiçbir yolun daha ucuz olmadığını gösterir. Adım 4, maliyeti $0.28281$ olan bir eğri bulur.
3. @eq:scon-eigenvalue gereğince $\lambda_1(R) = 4 - 5 + \bigl( \frac{\pi}{\log R} \bigr)^2$. Bu, $\log R > \pi$ için, yani $R > e^\pi = 23.14$ için negatiftir.
:::

## Alıştırmalar

::: solution exr:scon-torus-cone
Burada $k = 1$ ve $2 \omega_2 = 2\pi$'dir. Birim yuvarın içindeki parça, köşegenin $0 < t < \frac{1}{\sqrt2}$ olan kısmına karşılık gelir. @prop:scon-weight gereğince alan şudur:
$$ 4\pi^2 \int_0^{1/\sqrt2} t^2 \sqrt2 \, dt = 4 \pi^2 \cdot \frac{\sqrt2}{3 \cdot 2 \sqrt2} = \frac{2\pi^2}{3} = 6.5797 . $$
Üç boyutlu düz bir diskin alanı $\frac{4\pi}{3} = 4.1888$'dir ve oran $\frac\pi2$'dir.
:::

::: solution exr:scon-cylinder-sphere
Küre için $n - 1$ asli eğriliğin hepsi, dış normalle, $\frac1R$'dir. Demek ki $H = \frac{n-1}{R}$ ve $\lvert A \rvert^2 = \frac{n-1}{R^2}$.

Silindir üzerinde $(x, y)$ noktasındaki dış normal $\bigl( \frac{x}{R}, 0 \bigr)$'dir. Kürenin $p$ tane yönünde türevi, yönün $\frac1R$ katıdır; $\mathbb{R}^q$'nun $q$ tane yönünde ise $0$'dır. Demek ki $H = \frac pR$ ve $\lvert A \rvert^2 = \frac{p}{R^2}$.
:::

::: solution exr:scon-plane
$r = \lvert x \rvert$ olsun. Fonksiyon $C^1_c$ sınıfındandır ve $A = 0$'dır. Gradyanın uzunluğu $4 r (1 - r^2)$'dir. $\tau = r^2$ ile şunu buluruz:
$$ Q(\varphi) = 2\pi \int_0^1 16 r^2 (1 - r^2)^2 \, r \, dr = 16 \pi \int_0^1 \tau (1 - \tau)^2 \, d\tau = \frac{16 \pi}{12} = \frac{4\pi}{3} . $$
$t \varphi$'nin birim disk üzerindeki grafiğinin alanı $\int \sqrt{1 + t^2 \lvert \nabla \varphi \rvert^2}$'dir. Bunun $t = 0$'daki ikinci türevi $\int \lvert \nabla \varphi \rvert^2$'dir, yani aynı sayıdır.
:::

::: solution exr:scon-diagonal-cost
Köşegenin maliyeti $\int_0^1 t^{2k} \sqrt2 \, dt = \frac{\sqrt2}{2k+1}$'dir. Doğru parçası üzerinde $u = 1$'dir, bu yüzden maliyeti $\int_0^1 v^k \, dv = \frac{1}{k+1}$ olur. Köşegen ancak ve ancak $\sqrt2 (k+1) < 2k+1$ ise, yani $\sqrt2 - 1 < (2 - \sqrt2) k$ ya da $k > \frac{1}{\sqrt2}$ ise daha ucuzdur. Bu, her $k \ge 1$ için geçerlidir.
:::

::: solution exr:scon-catenoid-unstable
Profil, $t$ yüksekliğinde eksene uzaklığı $\cosh t$ olan eğridir. Eğriliği $\frac{\cosh t}{(1 + \sinh^2 t)^{3/2}} = \frac{1}{\cosh^2 t}$'dir. Yüzeyin normali yatay düzlemle, kosinüsü $\frac{1}{\cosh t}$ olan bir açı yapar. Demek ki çember yönündeki asli eğrilik $\frac{1}{\cosh t} \cdot \frac{1}{\cosh t}$'dir. Profil eksenden uzağa, çember eksene doğru bükülür, bu yüzden iki eğriliğin işaretleri terstir. Buradan $H = 0$ ve $\lvert A \rvert^2 = \frac{2}{\cosh^4 t}$ elde edilir.

Parametrelemenin $t$ ve $\alpha$'ya göre türevleri ortogonaldir ve her ikisinin uzunluğu $\cosh t$'dir. Demek ki alan elemanı $\cosh^2 t \, dt \, d\alpha$'dır. Yalnızca $t$'ye bağlı bir $\varphi$ fonksiyonu için $\lvert \nabla \varphi \rvert^2 = \frac{\varphi'^2}{\cosh^2 t}$ ve şu geçerlidir:
$$ Q(\varphi) = 2\pi \int_{\mathbb{R}} \varphi'^2 - \frac{2}{\cosh^2 t} \, \varphi^2 \, dt . $$
$\lvert t \rvert \le 1$ için $\varphi = 1$, $1 \le \lvert t \rvert \le 2$ için $\varphi = 2 - \lvert t \rvert$ ve başka yerlerde $\varphi = 0$ olsun. İlk terim $2$ verir. İkincisi en az $\int_{-1}^1 \frac{2}{\cosh^2 t} \, dt = 4 \tanh 1 = 3.046$'dır. Demek ki $Q(\varphi) < 0$. Fonksiyon kompakt destekli bir Lipschitz fonksiyonudur ve Kısım 12.2 testte böyle fonksiyonlara izin verir. Katenoit kararlı değildir.
:::

::: solution exr:scon-graphs-stable
$\varphi \in C_c^1(M)$ ve $\eta = \varphi / w$ olsun. O zaman $\nabla \varphi = \eta \nabla w + w \nabla \eta$ ve şu geçerlidir:
$$ \lvert \nabla \varphi \rvert^2 = w^2 \lvert \nabla \eta \rvert^2 + \eta^2 \lvert \nabla w \rvert^2 + 2 w \eta \, \nabla w \cdot \nabla \eta = w^2 \lvert \nabla \eta \rvert^2 + \nabla w \cdot \nabla (w \eta^2) . $$
Kısmi integrasyon $\int_M \nabla w \cdot \nabla (w \eta^2) = - \int_M w \eta^2 \Delta w = \int_M \lvert A \rvert^2 \varphi^2$ verir. Demek ki $Q(\varphi) = \int_M w^2 \lvert \nabla \eta \rvert^2 \ge 0$.

Bir $u$ çözümünün grafiği, @thm:mnsr-graph-minimizes ve @thm:mnsr-lipschitz-smooth gereğince $C^\infty$ sınıfından bir hiperyüzeydir ve minimaldir. Yukarı yönlü normalle $w = \nu \cdot e_n = \frac{1}{\sqrt{1 + \lvert \nabla u \rvert^2}}$ fonksiyonu pozitiftir. @eq:scon-translation gereğince denklemi sağlar.
:::

::: solution exr:scon-product-cone
Noktalar, $r > 0$, $\sigma \in S^p$ ve $\tau \in S^q$ olmak üzere $r (a \sigma, b \tau)$ biçimindedir. $\nu = (b \sigma, -a \tau)$ alanı bir birim alandır. Işına ortogonaldir, çünkü $ab - ab = 0$'dır; her iki kürenin yönlerine de ortogonaldir. İlk kürenin yönünde bir $\dot\sigma$ değişimi noktayı $r a \dot\sigma$ kadar, normali $b \dot\sigma$ kadar hareket ettirir. Demek ki $p$ tane $\frac{b}{ra}$ asli eğriliği vardır. Aynı biçimde $q$ tane $-\frac{a}{rb}$ asli eğriliği vardır ve bir tanesi $0$'dır. Demek ki
$$ H = \frac1r \Bigl( \frac{p b}{a} - \frac{q a}{b} \Bigr) , $$
ve ancak ve ancak $p b^2 = q a^2$ ise $H = 0$ olur. $a^2 + b^2 = 1$ ile birlikte bu, $a = \sqrt{\frac{p}{p+q}}$ ve $b = \sqrt{\frac{q}{p+q}}$ verir.
:::

::: solution exr:scon-product-curvature
Bir önceki çözüm gereğince $\lvert A \rvert^2 = \frac{1}{r^2} \bigl( p \frac{b^2}{a^2} + q \frac{a^2}{b^2} \bigr)$. Minimal koni için $\frac{b^2}{a^2} = \frac qp$'dir. Demek ki parantez $q + p$'dir.
:::

::: solution exr:scon-seven
Burada $n = p + q + 2 = 8$ ve $c = p + q = 6$'dır. $6 \le \frac{25}{4}$ olduğu için beş koninin hepsi @prop:scon-cone-stability gereğince kararlıdır: $(p, q) = (1, 5), (2, 4), (3, 3), (4, 2), (5, 1)$.

Cevap, bunlardan hangilerinin en küçük alana sahip olduğunu göstermez. Kararlılık, koniyi yalnızca tepe noktasından uzaktaki küçük değişikliklerle karşılaştırır. $p = q = 3$ için Kısım 12.6'daki vektör alanı en küçük alanı verir. Öbür koniler için bu vektör alanı bir kalibrasyon değildir ve kararlılık soruyu karara bağlamaz.
:::

::: solution exr:scon-hardy
Her ışın üzerinde $\varphi = r^{(3-n)/2} \psi(\log r)$ olsun. @eq:scon-radial öncesindeki hesap $\int \varphi_r^2 \, r^{n-2} dr = \int \psi'^2 + \frac{(n-3)^2}{4} \psi^2 \, ds$ ve $\int \frac{\varphi^2}{r^2} \, r^{n-2} dr = \int \psi^2 \, ds$ verir. $\lvert \nabla \varphi \rvert \ge \lvert \varphi_r \rvert$ olduğu için $\Sigma$ üzerinde integral almak eşitsizliği verir.

*En iyi sabit.* $\sigma$'ya bağlı olmayan bir $\psi(s/L)$ alın. İki integralin oranı $\frac{(n-3)^2}{4} + L^{-2} \frac{\int \psi'^2}{\int \psi^2}$ olur ve bu, $L \to \infty$ için $\frac{(n-3)^2}{4}$'e yakınsar.

*Eşitlik.* Hemen her ışın üzerinde $\psi' = 0$ olmasını gerektirir, bu yüzden $\psi$ orada sabittir. Destek kompakttır, bu yüzden $\psi = 0$.

Kuvvet, $\psi$'nin sabit olduğu $r^{(3-n)/2}$'dir. Test fonksiyonu olarak buna izin verilmez, çünkü $\int \frac{\varphi^2}{r^2}$ integrali $0$'da ve $\infty$'da $\int \frac{dr}{r}$ gibi ıraksar.
:::

::: solution exr:scon-catenoid-identity
Bir noktada eksenleri $\nu = e_3$ olacak ve $e_1$, $e_2$ asli doğrultular olacak şekilde seçin. O zaman $A_{11} = \kappa$, $A_{22} = -\kappa$ ve $A_{12} = 0$'dır. $\alpha = \delta_1 A_{11}$ ve $\beta = \delta_2 A_{22}$ olsun. $A_{ii} = 0$'ın türevi, @thm:scon-simons-identity ispatının 2. adımındaki $\delta_c A_{33} = 0$ ile birlikte, $\delta_1 A_{22} = - \alpha$ ve $\delta_2 A_{11} = -\beta$ verir. Codazzi denklemi gereğince indislerin sırası önemli değildir. Demek ki sekiz elemandan dördü $\pm \alpha$, dördü $\pm \beta$'dır ve $\lvert \nabla A \rvert^2 = 4 (\alpha^2 + \beta^2)$ olur.

$\frac12 \nabla \lvert A \rvert^2$'nin iki bileşeni $\kappa \delta_1 A_{11} - \kappa \delta_1 A_{22} = 2 \kappa \alpha$ ve $-2 \kappa \beta$'dır. $\lvert A \rvert = \sqrt2 \, \lvert \kappa \rvert$ ile böler ve $\bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2 = 2 (\alpha^2 + \beta^2)$ buluruz. İddia budur.

*Katenoit.* $S = \frac{1}{\cosh t}$ ve $T = \tanh t$ yazın. O zaman $S' = -ST$ ve $T' = S^2$'dir. $\lvert A \rvert = \sqrt2 S^2$ olur. @exr:scon-catenoid-unstable gereğince, $t$'nin bir $f$ fonksiyonu için $\lvert \nabla f \rvert^2 = S^2 f'^2$ ve $\Delta f = S^2 f''$ geçerlidir. Demek ki $\lvert \nabla A \rvert^2 = 2 S^2 \bigl( 2 \sqrt2 S^2 T \bigr)^2 = 16 S^6 T^2$. Ayrıca $(S^4)' = -4 S^4 T$ ve $(S^4)'' = 16 S^4 T^2 - 4 S^6$'dır. Demek ki
$$ \frac12 \Delta \lvert A \rvert^2 = S^2 (S^4)'' = 16 S^6 T^2 - 4 S^8 = \lvert \nabla A \rvert^2 - \lvert A \rvert^4 . $$
:::

::: solution exr:scon-log-cutoff
$u(0) = 0$ olacak şekilde bir sabit çıkarın. $M$ grafiği $\mathbb{R}^3$'te kapalıdır, @exr:scon-graphs-stable gereğince kararlıdır ve @thm:mnsr-graph-minimizes gereğince çevreyi en küçükleyen bir kümenin sınırıdır. Demek ki @prop:mnsr-density gereğince her $\rho$ için $\mathcal{H}^2(M \cap B(0, \rho)) \le C \rho^2$.

$\varphi$ fonksiyonu $M$ içinde kompakt destekli bir Lipschitz fonksiyonudur. $M$ üzerinde $\lvert \nabla r \rvert \le 1$ olduğu için, $R < r < R^2$ için $\lvert \nabla \varphi \rvert \le \frac{1}{r \log R}$ ve başka yerlerde $\nabla \varphi = 0$ olur. Halkayı, $0 \le i \le \frac{\log R}{\log 2}$ olmak üzere $2^i R \le r < 2^{i+1} R$ halkalarına bölün. Bunların her biri en çok şunu verir:
$$ \frac{1}{(2^i R)^2 \log^2 R} \cdot C (2^{i+1} R)^2 = \frac{4C}{\log^2 R} . $$
Demek ki kararlılık eşitsizliği şunu verir:
$$ \int_{M \cap B(0, R)} \lvert A \rvert^2 \le \int_M \lvert \nabla \varphi \rvert^2 \le \frac{4C}{\log^2 R} \Bigl( \frac{\log R}{\log 2} + 1 \Bigr) . $$
Sağ taraf $R \to \infty$ için $0$'a yakınsar. Buradan $A = 0$ elde edilir ve $\nu$, bağlantılı $M$ yüzeyi üzerinde sabittir. $u$'nun gradyanı $\nu$ ile belirlenir, bu yüzden sabittir.
:::

::: solution exr:scon-least-cost
`GridLeast` programı $6$ erişimiyle şu maliyetleri verir:

| $N$ | $k = 1$ | $k = 2$ | $k = 3$ |
|---|---|---|---|
| $20$ | $0.46298$ | $0.28284$ | $0.20203$ |
| $40$ | $0.46282$ | $0.28284$ | $0.20203$ |
| $80$ | $0.46279$ | $0.28284$ | $0.20203$ |

$k = 1$ için eğrinin denklemi $0.46268$ verir. Farklar $0.00030$, $0.00014$ ve $0.00011$'dir. Yalnızca $N$ büyürse bu farklar $0$'a gitmez, çünkü bir yol yalnızca sonlu sayıda yön kullanır. Erişim de büyümelidir. $k = 2$ için ızgara köşegeni döndürür ve eğri $0.00003$ kadar daha ucuzdur. $k = 3$ için en iyisi köşegendir.
:::

::: solution exr:scon-field-three
$k = 3$ için @eq:scon-divergence-field içindeki parantez $3 s^2 - 12 p = 3 (s^2 - 4p) = 3 (u^2 - v^2)^2$ olur. Bunu $(u^2 - v^2) s$ ile çarparız.

Koninin $0$'dan farklı bir noktasının yakınında $\lvert \nabla f \rvert$ fonksiyonu pozitif ve pürüzsüzdür. Demek ki $\operatorname{div} \xi$ orada koniye uzaklığın üçüncü kuvveti gibi sıfır olur ve koni üzerinde işaret değiştirir.
:::

::: solution exr:scon-exponents
$m = \frac{5-n}{2}$ olsun. $a < \sqrt2$ ve $b > -\sqrt2$ ile $a > m > b$ ise $-\sqrt2 < m < \sqrt2$ olur. Bu, $\lvert n - 5 \rvert < 2\sqrt2$ demektir. $-\sqrt2 < m < \sqrt2$ ise $a = \frac{m + \sqrt2}{2}$ ve $b = \frac{m - \sqrt2}{2}$ bu özellikleri taşır.

$n - 2 > \frac{(n-3)^2}{4}$ eşitsizliği $4n - 8 > n^2 - 6n + 9$, yani $n^2 - 10 n + 17 < 0$ ya da $(n-5)^2 < 8$ demektir. Bu aynı koşuldur.
:::

::: solution exr:scon-field-fails
$k = 2$ için @eq:scon-divergence-field içindeki parantez $2 s^2 - 9p$'dir. $\tau = \frac{u^2}{v^2}$ ile bu, $v^4 \bigl( 2 (\tau+1)^2 - 9 \tau \bigr) = v^4 (2\tau - 1)(\tau - 2)$ olur. Ancak ve ancak $\frac12 < \tau < 2$ ise negatiftir. Demek ki diverjansın $0$ olduğu koninin üzeri dışında, $\frac{1}{\sqrt2} < \frac{\lvert x \rvert}{\lvert y \rvert} < \sqrt2$ için işaret yanlıştır. Bu bölgenin dışında işaret doğrudur.

Başka hiçbir alan ispatı onaramaz. $\mathbb{R}^6 \setminus \{0\}$ üzerinde $C^1$ sınıfından bir birim alanın koni üzerinde dış normal olduğunu ve $E$ içinde $\operatorname{div} \le 0$, dışında $\ge 0$ sağladığını varsayalım. O zaman @thm:scon-simons ispatı, $E$'nin çevreyi en küçükleyen bir küme olduğunu gösterir. Ama bu, @cor:scon-sharp gereğince yanlıştır.
:::

::: solution exr:scon-lean
İki tarafın farkının $4$ katı $4n - 8 - (n-3)^2 = (n - 3)(7 - n) + 4$'tür. $3 \le n \le 7$ için çarpım en az $0$'dır, bu yüzden fark pozitiftir. $n = 8$ için iddia $6 > \frac{25}{4}$ olurdu ve bu yanlıştır.

```lean
import Mathlib.Tactic.Linarith
import Mathlib.Tactic.NormNum
import Mathlib.Basic.Real.Basic

/-- The cone over a product of spheres fails the stability test for `3 ≤ n ≤ 7`. -/
theorem scon_test (n : ℝ) (h3 : 3 ≤ n) (h7 : n ≤ 7) : (n - 3) ^ 2 / 4 < n - 2 := by
  nlinarith [mul_nonneg (sub_nonneg.mpr h3) (sub_nonneg.mpr h7)]

/-- For `n = 8` the test is passed. -/
theorem scon_test_eight : ¬ ((8 - 3 : ℝ) ^ 2 / 4 < 8 - 2) := by
  norm_num
```
:::

::: solution exr:scon-ssy
$m = n - 1$ olsun.

*Madde 1.* $A \ne 0$ olan bir noktada eksenleri, $\nu = e_n$ ve $A$'nın matrisi $\kappa_a$ elemanlarıyla köşegen olacak şekilde seçin. $n$'den küçük indisler için $D_{ca} = \delta_c A_{aa}$ olsun. O zaman $\lvert A \rvert \, \delta_c \lvert A \rvert = \sum_a \kappa_a D_{ca}$ olur, bu yüzden Cauchy-Schwarz eşitsizliği gereğince $\bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2 \le \sum_{c, a} D_{ca}^2$.

$A_{ii} = 0$'ın türevi $D_{cc} = - \sum_{a \ne c} D_{ca}$ verir, çünkü $\delta_c A_{nn} = 0$'dır. Demek ki $D_{cc}^2 \le (m-1) \sum_{a \ne c} D_{ca}^2$ ve
$$ \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2 \le m \, Z, \qquad Z = \sum_{c} \sum_{a \ne c} D_{ca}^2 . $$
$\lvert \nabla A \rvert^2$ içinde $a = b$ olan $\delta_c A_{ab}$ elemanları $\sum_{c,a} D_{ca}^2$ verir. $a \ne b$ için Codazzi denklemi $\delta_a A_{ab} = D_{ba}$ ve $\delta_b A_{ab} = D_{ab}$ verir. Demek ki $a \ne b$ ve $c \in \{a, b\}$ olan elemanlar $2Z$ verir. Buradan $\lvert \nabla A \rvert^2 \ge \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2 + 2Z \ge \bigl( 1 + \frac2m \bigr) \bigl\lvert \nabla \lvert A \rvert \bigr\rvert^2$ elde edilir.

*Madde 2.* @prop:scon-cone-inequality ispatındaki gibi $h = \sqrt{\lvert A \rvert^2 + \delta}$ olsun. @eq:scon-difference eşitsizliği $M$'nin bir koni olduğunu kullanmaz. $A \ne 0$ olan yerde $\lvert \nabla h \rvert \le \bigl\lvert \nabla \lvert A \rvert \bigr\rvert$, $A = 0$ olan yerde $\nabla h = 0$ olur. Demek ki madde 1 ve $\rho = \zeta^2$ ile @eq:scon-difference şunu verir:
$$ \frac2m \int_M \lvert \nabla h \rvert^2 \zeta^4 \le \int_M h^2 \lvert \nabla \zeta^2 \rvert^2 = 4 \int_M h^2 \zeta^2 \lvert \nabla \zeta \rvert^2 . $$
Şimdi kararlılığı $\varphi = h \zeta^2$ ile test ederiz:
$$ \int_M \lvert A \rvert^2 h^2 \zeta^4 \le 2 \int_M \lvert \nabla h \rvert^2 \zeta^4 + 8 \int_M h^2 \zeta^2 \lvert \nabla \zeta \rvert^2 \le (4m + 8) \int_M h^2 \zeta^2 \lvert \nabla \zeta \rvert^2 . $$
$\delta \to 0$ alın ve sağda Cauchy-Schwarz eşitsizliğini kullanın:
$$ \int_M \lvert A \rvert^4 \zeta^4 \le (4m + 8) \Bigl( \int_M \lvert A \rvert^4 \zeta^4 \Bigr)^{1/2} \Bigl( \int_M \lvert \nabla \zeta \rvert^4 \Bigr)^{1/2} . $$
Demek ki iddia $C = 16 (m+2)^2 = 16 (n+1)^2$ ile geçerlidir. Kısım 12.2'deki yaklaşım gereğince, $M$ içinde kompakt destekli $\zeta \ge 0$ Lipschitz fonksiyonları için de geçerlidir.

*Madde 3.* $r \le R$ için $\zeta = 1$, $R \le r \le 2R$ için $\zeta = 2 - \frac rR$ ve $r \ge 2R$ için $\zeta = 0$ olsun. $M$ kapalı olduğu için $\zeta$'nın $M$ içindeki desteği kompakttır. Ayrıca $\lvert \nabla \zeta \rvert \le \frac1R$'dir, bu yüzden
$$ \int_{M \cap B(0, R)} \lvert A \rvert^4 \le \frac{C'}{R^4} \, \mathcal{H}^{n-1}(M \cap B(0, 2R)) \le C'' R^{n-5} . $$
$n \le 4$ için bu, $R \to \infty$ iken $0$'a yakınsar, bu yüzden $A = 0$. Bir $M'$ bileşeni üzerinde normal sabittir, bu yüzden $M'$ bir $P$ hiperdüzleminin içinde yatar ve onun içinde açıktır. $M'$ kümesi aynı zamanda kapalıdır: $M'$'nün bir yığılma noktası $x$, $M$ içindedir ve $x$'in $M$ içindeki bağlantılı bir komşuluğu $M'$ ile kesişir. Demek ki $M' = P$.
:::
