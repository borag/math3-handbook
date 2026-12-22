---
title: "Alıştırmalar"
source: content/N9-partial-differential-equations/04-green-poisson/exercises.md
source_hash: "5a00631a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pgn-harmonic {level=1}
$x \ne 0$ için $\partial_j \partial_i \Phi(x)$'i @eq:pgn-gradient eşitliğinden hesaplayın ve orada $\Delta \Phi = 0$ olduğunu gösterin.
:::

::: exercise exr:pgn-cube-flux {level=1}
$\nabla\Phi$'nin $\partial B(0, r)$ küresinden dışarıya akısının $-1$ olduğunu gösterin. Sonra $\mathbb{R}^3$'teki $(-1, 1)^3$ küpünden dışarıya akısını ve küpün bir yüzünden dışarıya akısını bulun.
:::

::: exercise exr:pgn-quarter-plane {level=1}
1. @eq:pgn-quarter-plane içindeki $G$'nin iki eksen üzerinde de $0$ olduğunu gösterin.
2. Çeyrek düzlemin $x_2 = 0$ kenarının sıcaklığı $1$, $x_1 = 0$ kenarının sıcaklığı $0$'dır. Sınır değerleri bunlar olan sınırlı bir harmonik fonksiyon ve onun $(\sqrt3, 1)$'deki değerini bulun.
:::

::: exercise exr:pgn-center {level=1}
$B(0, r)$ yuvarının Poisson çekirdeğinin merkezdeki $K(0, y)$ değerini bulun. Poisson formülü $x = 0$'da harmonik fonksiyonların hangi özelliğini verir? Hangi $x$'ler için $K(x, y)$, küre üzerindeki bütün $y$'ler için aynıdır?
:::

::: exercise exr:pgn-shell {level=2}
$\mathbb{R}^3$'te bir $a < |x| < b$ kabuğunun yoğunluğu $1$'dir. Newton potansiyelini $|x| \le a$, $a \le |x| \le b$ ve $|x| \ge b$ bölgelerinin üçünde bulun. Alan nerede $0$'dır ve nerede en şiddetlidir?
:::

::: exercise exr:pgn-symmetry {level=2}
@prop:pgn-symmetry önermesini ispatlayın.

1. Madde 2 için, $x$ çevresinde, üzerinde $G(x, \cdot) > 0$ olan küçük bir yuvarı çıkarın ve maksimum ilkesini kullanın.
2. Madde 3 için, @eq:pgn-green-second özdeşliğini, $x$ ve $y$ çevresindeki küçük yuvarları çıkarılmış $U$ üzerinde $v = G(x, \cdot)$ ve $w = G(y, \cdot)$'ye uygulayın.
:::

::: exercise exr:pgn-harnack-three {level=2}
$u \ge 0$, $B(0, 1) \subset \mathbb{R}^3$ üzerinde harmonik olsun. Poisson formülünden, $|x| = \frac12$ için $\frac29 u(0) \le u(x) \le 6 u(0)$ olduğunu gösterin. İki sınıra da ulaşılan bir $u$ fonksiyonu verin ve onu iki noktada da hesaplayın.
:::

::: exercise exr:pgn-half-ball {level=2}
$B^+$, birim yuvarın $x_n > 0$ parçası olsun. $u$, $\bar B^+$ üzerinde sürekli, $B^+$ üzerinde harmonik ve $x_n = 0$ için $0$ olsun.

1. $u$'nun yuvarlak kısımdaki değerlerini küre üzerinde, tek fonksiyon olan bir $g$'ye genişletin. $g$'nin Poisson integraliyle, $u$'nun yuvar üzerinde harmonik bir fonksiyona genişlediğini gösterin.
2. Ayrıca $x_n = 0$ için $\partial_n u = 0$ olduğunu varsayın. $u = 0$ olduğunu gösterin.
:::

::: exercise exr:pgn-half-ball-green {level=2}
$\mathbb{R}^3$'teki $B^+$ yarım yuvarının Green fonksiyonunu görüntülerle bulun. Yükler nerededir ve büyüklükleri nedir?
:::

::: exercise exr:pgn-kelvin {level=3}
@prop:pgn-kelvin önermesini ispatlayın. $\sigma(x) = \frac{x}{|x|^2}$ olsun. $\sigma$'nın birinci türevlerinin $J$ matrisini, $J J^{\mathsf T}$'yi ve $\Delta \sigma$'yı hesaplayın. Sonra $\Delta(|x|^{2-n} \, u(\sigma(x)))$'i çarpım kuralıyla hesaplayın.
:::

::: exercise exr:pgn-half-space {level=3}
@prop:pgn-half-space önermesini ispatlayın. $P(x, y)$'nin $\partial_n \Phi(x - y)$'nin bir sabit katı olduğunu kullanın.
:::

::: exercise exr:pgn-exterior-ball {level=3}
$g$, $\mathbb{R}^3$'ün birim küresi üzerinde sürekli olsun.

1. $|x| > 1$ üzerinde, sınır değerleri $g$ olan ve $|x| \to \infty$ iken $u(x) \to 0$ olan en çok bir $u$ harmonik fonksiyonu olduğunu gösterin.
2. Onu Kelvin dönüşümüyle kurun ve @eq:pgn-exterior formülünü $n = 3$ ve $r = 1$ için türetin.
3. $|x| \to \infty$ iken $|x| \, u(x)$'in limitini bulun.
:::

::: exercise exr:pgn-punctured-disc {level=3}
1. Kapalı birim disk üzerinde sürekli, $0 < |x| < 1$ için harmonik, çember üzerinde $0$'a ve merkezde $1$'e eşit olan hiçbir fonksiyon olmadığını gösterin.
2. Merkezin yerine, $1$'de tutulan küçük $|x| \le \delta$ diskini koyun. $\delta < |x| < 1$ için çözümü bulun. $\delta = 10^{-6}$ için $|x| = \frac12$'deki değeri kaçtır?
:::

::: exercise exr:pgn-exterior-cone {level=3}
$U \subset \mathbb{R}^2$ sınırlı ve açık, $0 \in \partial U$ olsun. $-\pi < \theta \le \pi$ ile kutupsal koordinatlar kullanın.

1. Bazı $\rho, \alpha > 0$ için $U$ kümesinin, $r < \rho$ ve $|\theta| > \pi - \alpha$ olan hiçbir nokta içermediğini varsayın. Uygun bir $s$ için $r^s \cos(s\theta)$'nın $0$'ın yakınında bir engel olduğunu gösterin. Demek ki $0$ düzenlidir.
2. $U$'nun, $0$'da biten bir doğru parçasının hiçbir noktasını içermemesinin yeterli olduğunu gösterin.
:::

::: exercise exr:pgn-green-essay {level=4 source=green1828}
Green, uzayda bir birim yükün $\frac{1}{|x - y|}$ potansiyeliyle çalıştı. Onun fonksiyonu bizim yazımımızla $4\pi G$'dir. Varlığını fizikten aldı: bir yükün çevresindeki topraklanmış bir iletken, potansiyeli $0$ yapan bir yük alır.

1. $\partial U$ pürüzsüz olsun ve $h_x$, $\bar U$ çevresindeki bir açık küme üzerinde $C^2$ sınıfından olsun. Duvardaki yükün $y$'deki yoğunluğu $\partial_\nu G(x, y)$'dir. Bunun hiçbir yerde pozitif olmadığını ve toplam yükün $-1$ olduğunu gösterin.
2. Harmonik $u$ için @eq:pgn-green-solution formülünü Green'in fonksiyonuyla yazın. Bu, duvardaki yük hakkında ne söyler?
3. $0 < |y| < 1$ delinmiş yuvarının, @def:pgn-green anlamında bir Green fonksiyonu olmadığını gösterin. Demek ki fizikten gelen gerekçe, duvar üzerine bir koşul gerektirir.
:::

::: exercise exr:pgn-perron-1923 {level=4 source=perron1923}
Perron yöntemi yukarıdan da başlayabilir. Sınırlı açık $U$ ve $\partial U$ üzerinde sürekli $g$ için $\bar u_g$, $\bar U$ üzerinde sürekli ve $U$ üzerinde üst harmonik olan, $\partial U$ üzerinde $w \ge g$ koşulunu sağlayan bütün $w$ fonksiyonlarının infimumu olsun.

1. $\bar u_g = -u_{-g}$ olduğunu, $\bar u_g$'nin harmonik olduğunu ve $u_g \le \bar u_g$ olduğunu gösterin.
2. Bütün sınır noktaları düzenliyse $u_g = \bar u_g$ olduğunu gösterin.
3. @ex:pgn-punctured-ball örneğinde de $u_g = \bar u_g$ olduğunu gösterin.
:::

::: exercise exr:pgn-ellipsoid-square {level=2 compute=true}
$U$, merkezi $0$ ve yarı eksenleri $1$, $0.8$ ve $0.6$ olan elipsoit ve $g(x) = x_1^2$ olsun. @alg:pgn-charges algoritmasını, $s = 1.5, 2, 3, 4$ katına büyütülmüş elipsoit üzerindeki $k = 25, 50, 100, 200$ yükle kullanın. Sınırdaki en büyük hatayı kaydedin. Sonra kesin çözümü, $q$, $\partial U$ üzerinde $0$ olan bir polinom olmak üzere, $x_1^2 + c \, q(x)$ biçiminde bulun ve içerideki en büyük hatayı kaydedin.
:::

::: exercise exr:pgn-lean-radial {level=1 lean=true}
Lean'de Mathlib ile, $r > 0$ için $w(r) = \frac1r$'nin $w'' + \frac2r w' = 0$ denklemini sağladığını ispatlayın. Bu, $\mathbb{R}^3$'teki radyal harmonik fonksiyonların denklemidir.
:::

## Konuşalım

- Green fonksiyonu simetriktir: $x$'teki bir kaynak $y$'yi, $y$'deki bir kaynağın $x$'i ısıttığı kadar ısıtır. Dar bir koydaki bir nokta için bu akla yatkın mıdır? Buna inanmayan birine ne söylerdiniz?
- Bir bilgisayar Dirichlet problemini neredeyse her bölge için çözebilir. Poisson formülü hâlâ ne işe yarar?
- Görüntüler yöntemini, elinde bir ayna ve bir lamba olan birine öğretin. Ayna neyi doğru gösterir ve bu benzetme nerede bozulur?
- Proje: programı bir küpe genişletin ve köşelerinin ve ayrıtlarının dışına yükler yerleştirin. Sınırdaki hata nasıl değişir ve nerede en büyüktür?
