---
title: Cevaplar ve çözümler
source: content/N20-geometric-measure-theory/06-finite-perimeter/solutions.md
source_hash: "70124f57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fper-opening
1. Piksellere paralel kenarlar için limit, karenin çevre uzunluğudur. Dönmeden sonra her kenarın ızgaranın iki yönündeki payları eşittir. Uzunluğu $\ell$ olan bir kenar, toplam uzunluğu $\sqrt2 \, \ell$ olan basamaklar verir. Bu yüzden limit, uzunluğun $\sqrt2$ katıdır.
2. Sınır, uzunlukların alt limitinin en az $2\pi r$ olduğunu söyler. $8r$ sayısı $2\pi r$ sayısından büyüktür, bu yüzden buna izin vardır.
3. $|X| \le 1$ sınırı, küme sınırı üzerinde $X \cdot \nu \le 1$ verir. Sabit tutulan bir $X$'in diverjansı sınırlıdır ve $h$'ye bağlı değildir. Bu yüzden $\int_{E_h} \operatorname{div} X \to \int_D \operatorname{div} X$ olur.
:::

::: answer chk:fper-definition
1. Bir sıfır kümesi farkıyla $E$, $(0, 2)$ aralığıdır. Bu yüzden $D1_E = \delta_0 - \delta_2$ olur; burada $\delta_a$, $a$ noktasındaki nokta kütledir. Ayrıca $P(E) = 2$ olur. $1$ noktası sayılmaz.
2. $\int u \operatorname{div} X = -\int X \cdot \nabla u$ eşitliği vardır. Bu yüzden $X$, $\nabla u \ne 0$ olan yerde yaklaşık olarak $-\frac{\nabla u}{|\nabla u|}$ olmalıdır. Bu alan $u$'nun daha küçük değerlerine doğru yönelir.
3. Düzlemdeki $E$ birim diskine, $E$'den uzakta, yarıçapı $\frac{1}{h^2}$ olan $h^3$ ayrık disk ekleyin. Bunların alanı $\frac{\pi}{h} \to 0$, toplam uzunluğu ise $2\pi h \to \infty$ olur.
:::

::: answer chk:fper-compactness
1. $\sum_{j \ge 2} |Du|(V_j) \le 2 |Du|(U \setminus \overline{U_1})$ eşitsizliği.
2. Bu sayı $P(E; B(0, 1))$, yani $\partial E$ düzleminin birim yuvar içindeki parçasının alanıdır. Düzlem $0$'ı içeriyorsa bu sayı $\omega_{n-1}$ olur.
3. Fonksiyonlar $1_{E_h}$ fonksiyonlarıdır ve her $V \Subset U$ için $\int_V 1_{E_h} \le |V| < \infty$ olur.
:::

::: answer chk:fper-coarea
1. $u = 1_E$ için $\{u > t\}$ kümesi $0 \le t < 1$ iken $E$, $t < 0$ iken $U$'nun tamamı, $t \ge 1$ iken boştur. Bu yüzden integral $P(E; U)$ olur. $3 \cdot 1_E$ için aralık $[0, 3)$ ve integral $3 P(E; U)$ olur.
2. $E_h \Delta E$ kümesinin noktalarında $|w_h - 1_E|$ için bir alt sınıra ihtiyacımız vardır. Bu alt sınır $\min(t_h, 1 - t_h)$ sayısıdır. Bu sayı $0$'a çok hızlı yaklaşırsa $|E_h \Delta E|$ için olan sınır kaybolur.
3. Eşitsizlik $1 \le \frac12 P(E)$, yani $P(E) \ge 2$ olduğunu söyler. Bu doğrudur. @prop:fper-line gereğince $P(E) < \infty$ ise $E$ aralıkların bir birleşimidir ve uzunluğu sonlu ve pozitif olan bir aralığın iki uç noktası vardır.
:::

::: answer chk:fper-poincare
1. $E \cap B$ ve $B \setminus E$ kümelerinden biri sıfır kümesidir.
2. Hayır. $E$ olarak iki yuvardan birini alın. O zaman $P(E; B) = 0$ olur, ama her iki parçanın da ölçüsü pozitiftir.
3. $B$ içinde yarıçapı $\rho$ olan bir disk için bu sayı, $\pi\rho^2 \le \frac12 |B|$ koşulunu sağlayan her $\rho$ için $\frac{\sqrt\pi \rho}{2\pi\rho} = \frac{1}{2\sqrt\pi} = 0.2821$ olur.
:::

::: answer chk:fper-reduced
1. İki kenarın disk içindeki uzunlukları aynıdır. Dış normaller arasındaki açı $180° - \beta$ olur. Bu yüzden ortalamanın uzunluğu $\cos \frac{180° - \beta}{2} = \sin \frac\beta2$ olur. $\beta = 90°$ için bu $\frac{\sqrt2}{2}$ eder.
2. Hayır. O zaman $B(x, 1)$ içinde $D1_E = 0$ olur, bu yüzden küçük yuvarların ölçüsü $0$'dır; tanım ise pozitif sayılar ister.
3. @eq:fper-half içinde. Sivri noktada ortalama normal $0$'a yakınsar ve orada yoğunluk sınırları yanlıştır.
:::

::: answer chk:fper-degiorgi
1. Adım 2. @eq:fper-normal-limit içindeki bölüm, uzunluğu $\frac{\sqrt2}{2}$ olan bir vektöre yakınsar, bu yüzden $\lambda$, $-\nu \cdot D1_F$ değildir. $E_{x,r}$ kümelerinin yine de bir limiti vardır. Bu limit düzlemin dörtte biridir.
2. Bu sayı $\frac12$ olur, çünkü limit, sınırında $0$ bulunan bir yarı uzaydır.
3. Bu sayı $\mathcal{H}^1(\partial^*E \cap B(0, 1))$ olur. Bu, parabolün disk içindeki uzunluğu ile bütün $\partial D_j$ çemberlerinin uzunlukları toplamının toplamıdır; ikinci toplam $\sum_{j \ge 1} \pi 4^{-j} = \frac\pi3$ olur.
:::

::: answer chk:fper-gauss-green
1. Yalnızca esas sınır. Köşedeki yoğunluk, $\beta < \pi$ iç açısı için $\frac{\beta}{2\pi}$ olur; bu sayı ne $0$, ne $\frac12$, ne de $1$'dir.
2. Bir sıfır kümesi farkıyla birleşim $\mathbb{R}^n$, kesişim ise boştur, bu yüzden sol taraf $0$ olur. Sağ taraf $2P(E)$ olur.
3. @thm:ldiff-density gereğince $E$'nin dışındaki hemen her noktanın yoğunluğu $0$'dır ve $E$'nin dışındaki her nokta topolojik sınırdadır. Bu yüzden bunlar $E$'nin dışındaki noktaların neredeyse hepsidir ve alanı sonsuz olan bir küme oluşturur.
:::

::: answer chk:fper-existence
1. $E$'nin $\partial A$ üzerindeki bir sıçraması bedelsiz olurdu. $E_0 \setminus A$ kümesi $0$ değeriyle her zaman kazanırdı.
2. $E_0$ kümesinin kendisi. Sabit $X = \nu$ alanını, yani yarı düzlemin dış normalini alın. @eq:fper-calibration içindeki gibi, her $E \in \mathcal{A}$ için $P(E; \overline{A}) \ge \int X \cdot \nu_{E_0} \, d|D1_{E_0}| = P(E_0; \overline{A})$ olur.
3. $\sqrt2$ çarpanıyla. Bir eksenin yönündeki kenar için $\varphi_4 = 1$, $45°$ açısında ise bu değer $\sqrt2$ olur.
:::

## Alıştırmalar

::: solution exr:fper-polygon
Her kenarın uzunluğu $2 \sin \frac\pi k$ olur. @prop:fper-lipschitz gereğince $P(E_k) = 2k \sin \frac\pi k$ olur ve limit $2\pi$'dir. Çokgenin normalleri çemberin normallerine düzgün yakınsar. $X$, çemberin yakınında $\frac{x}{|x|}$'e eşit olan bir alansa sınır üzerinde $X \cdot \nu_{E_k} \to 1$ yakınsaması düzgündür ve @eq:fper-field-bound içinde hiçbir şey kaybolmaz. Piksel kümelerinde normallerin yalnızca dört yönü vardır ve $X \cdot \nu$, kenarların çoğunda $1$'den küçüktür.
:::

::: solution exr:fper-null-set
Koordinatları rasyonel olan noktaların kümesi sayılabilirdir. Bu yüzden $E$, bir sıfır kümesi farkıyla $D$ diskidir ve $P(E) = P(D) = 2\pi$ olur. $E$ kümesinin hiçbir iç noktası yoktur ve kapanışı kapalı disktir. Bu yüzden topolojik sınırı kapalı disktir, yani alanı $\pi$ olan bir kümedir. İndirgenmiş sınır yalnızca $D1_E = D1_D$ ölçüsüne bağlıdır. Çemberin her noktasında ortalama normal, çemberin normaline yakınsar. Bu yüzden $\partial^*E$ birim çemberdir.
:::

::: solution exr:fper-annulus
@prop:fper-lipschitz gereğince çevre, iki çemberin uzunluğudur: $2\pi + 4\pi = 6\pi$. Dış normal, $\nu_E(x) = \frac{x}{|x|}$ ($|x| = 2$ için) ve $\nu_E(x) = -\frac{x}{|x|}$ ($|x| = 1$ için) olur. İkincisi deliğe doğru yönelir. $\mathbb{R}^n$ içinde $n \omega_n (1 + 2^{n-1})$ buluruz. Bu, $n = 1$ için de doğrudur: değeri $4$'tür, yani iki aralığın uç noktalarının sayısıdır.
:::

::: solution exr:fper-corner-density
Küçük bir disk içinde çokgen, açısı $\beta$ olan bir daire dilimidir. Bu yüzden yoğunluk, $\beta$ radyan cinsinden olmak üzere $\frac{\beta}{2\pi}$ olur. Bu sayı $0$ ile $1$ arasındadır, bu yüzden $x \in \partial^eE$ olur. $\frac12$ değildir, bu yüzden @thm:fper-federer içindeki ilk kapsama gereğince $x \notin \partial^*E$ olur.
:::

::: solution exr:fper-complement
$X \in C_c^\infty(\mathbb{R}^n; \mathbb{R}^n)$ için $\int_{\mathbb{R}^n} \operatorname{div} X = 0$ olur. Bu yüzden $\int_{\mathbb{R}^n \setminus E} \operatorname{div} X = \int_E \operatorname{div}(-X)$ olur. $X$ ve $-X$ alanlarına aynı anda izin vardır, bu yüzden supremumlar eşittir. Bu, supremumlar $\infty$ ise de geçerlidir.

$n \ge 2$ ve $P(E) < \infty$ olsun. @cor:fper-one-finite gereğince iki sayıdan en az biri sonludur. Her ikisi birden sonlu olamaz, çünkü toplamları $|\mathbb{R}^n| = \infty$ olur.
:::

::: solution exr:fper-scaling
$X \in C_c^\infty(\mathbb{R}^n; \mathbb{R}^n)$ için $Y(x) = X(\lambda x)$ olsun. O zaman $\operatorname{div} Y(x) = \lambda (\operatorname{div} X)(\lambda x)$ olur ve $y = \lambda x$ ile şunu buluruz:
$$ \int_{\lambda E} \operatorname{div} X \, dy = \lambda^n \int_E (\operatorname{div} X)(\lambda x) \, dx = \lambda^{n-1} \int_E \operatorname{div} Y \, dx . $$
$X \mapsto Y$ dönüşümü, uzunluğu en çok $1$ olan alanların birebir örten bir dönüşümüdür. Supremum alın. $|\lambda E| = \lambda^n |E|$ olduğu için bölüm, $q = \frac{n-1}{n}$ iken değişmez. Düzlemde $q = \frac12$ olur. Kenarı $s$ olan bir karenin bölümü $\frac{4s}{s} = 4$ olur. Bir diskin bölümü $\frac{2\pi r}{\sqrt\pi r} = 2\sqrt\pi = 3.545$ olur.
:::

::: solution exr:fper-infinite
$D_j$, merkezi $(4j, 0)$ ve yarıçapı $\frac1j$ olan açık disk, $E = \bigcup_{j \ge 1} D_j$ olsun. Disklerin kapanışları ayrıktır ve $|E| = \pi \sum_j \frac{1}{j^2} = \frac{\pi^3}{6}$ olur. Sınırlı bir açık küme bunların sonlu sayıda olanıyla kesişir, bu yüzden çevre yerel sonludur. $U_m = \{ x_1 < 4m + 2 \}$ açık kümesi için $P(E) \ge P(E; U_m) = 2\pi \sum_{j \le m} \frac1j \to \infty$ olur.

İkinci küme için $0$'a yaklaşan çemberler alın. $k \ge 1$ için $R_k = \{ 2^{-k-1} < |x| < 2^{-k} \}$ açık halkası, yarıçapları aynı $\rho_k$ olan $m_k$ ayrık kapalı disk içersin ve $m_k \rho_k \ge 1$ olsun. Bunlar için yer vardır. $R_k$ içinde kenarı $s$ olan bir kare, yarıçapı $\frac{s}{4M}$ olan böyle $M^2$ disk içerir ve büyük $M$ için $M^2 \cdot \frac{s}{4M} \ge 1$ olur. $E$, bütün bu disklerin içlerinin birleşimi olsun. O zaman her $k$ için $P(E; R_k) \ge 2\pi$ olur. Bu yüzden her $r > 0$ için $P(E; B(0, r)) = \infty$ olur.
:::

::: solution exr:fper-half-space
$P(E) < \infty$ olsun. @cor:fper-smooth-sets ifadesinin ispatı gereğince öyle $w_h \in C_c^\infty(\mathbb{R}^n)$ fonksiyonları vardır ki $0 \le w_h \le 1$, $\int |w_h - 1_E| \to 0$ ve $\limsup_h \int |\nabla w_h| \le P(E)$ olur. $v = w_h 1_H$ ve $X \in C_c^\infty(\mathbb{R}^n; \mathbb{R}^n)$, $|X| \le 1$ olsun. Dış normali $\nu$ olan $H$ içinde diverjans teoremi şunu verir:
$$ \int v \operatorname{div} X \, dx = \int_{\partial H} w_h X \cdot \nu \, d\mathcal{H}^{n-1} - \int_H \nabla w_h \cdot X \, dx \le \int_{\partial H} w_h \, d\mathcal{H}^{n-1} + \int_H |\nabla w_h| \, dx . $$
$w_h$ fonksiyonunun desteği kompakttır. Bu yüzden $\nu$ yönündeki doğrular üzerinde temel teorem şunu verir:
$$ \int_{\partial H} w_h \, d\mathcal{H}^{n-1} = - \int_{\mathbb{R}^n \setminus H} \nabla w_h \cdot \nu \, dx \le \int_{\mathbb{R}^n \setminus H} |\nabla w_h| \, dx . $$
İkisi birlikte $|D(w_h 1_H)|(\mathbb{R}^n) \le \int |\nabla w_h|$ verir. Ayrıca $L^1(\mathbb{R}^n)$ içinde $w_h 1_H \to 1_{E \cap H}$ olur. @prop:fper-semicontinuous gereğince $P(E \cap H) \le P(E)$ olur.

$E = \mathbb{R}^n$ ve $n \ge 2$ için $P(E) = 0$ ve $P(E \cap H) = P(H) = \infty$ olur. $n = 1$ için bu sayılar $0$ ve $1$'dir.
:::

::: solution exr:fper-rof
$F(u)$ söz konusu toplam olsun, $u \in BV(\mathbb{R})$ için $F(u) < \infty$ olsun ve $m = \frac1L \int_0^L u$ olsun. Ortalama, bir sabite olan karesel uzaklığı en küçük yapar, bu yüzden $\int_0^L (u - c)^2 \ge L(m - c)^2$ olur. İddiamız $|Du|(\mathbb{R}) \ge 2|m|$ olduğudur. $m > 0$ olsun; $m < 0$ durumu $-u$ ile aynıdır. $(0, L)$ içinde $u \ge m$ değerleri, ölçüsü pozitif olan bir küme üzerinde alınır. $u \in L^1(\mathbb{R})$ olduğu için her $\varepsilon > 0$ için $0$'ın solunda ve $L$'nin sağında, üzerlerinde $|u| < \varepsilon$ olan pozitif ölçülü kümeler vardır. @prop:fper-line ifadesinin ispatındaki gibi, hemen her $x < y$ için $u(y) - u(x) = Du((x, y])$ olur. Bu yüzden bu üç kümenin hemen her $x < y < z$ noktaları için $|Du|(\mathbb{R}) \ge |u(y) - u(x)| + |u(z) - u(y)| \ge 2(m - \varepsilon)$ olur. Bu, iddiayı gösterir. Böylece şunu buluruz:
$$ F(u) \ge L(m - c)^2 + 2|m| . $$
Sağ taraf $m$'nin bir fonksiyonu olarak dışbükeydir. $m > 0$ için türevi $2L(m - c) + 2$ olur. Bu yüzden minimum, $cL > 1$ ise $m = c - \frac1L$ noktasında, $cL \le 1$ ise $m = 0$ noktasındadır. Bu $m \ge 0$ ile $u = m \, 1_{(0, L)}$ fonksiyonu için $|Du|(\mathbb{R}) = 2m$ olur ve her yerde eşitlik vardır. Bu yüzden en küçük değeri alan fonksiyon şudur:
$$ u = \max \big( c - \tfrac1L , 0 \big) \, 1_{(0, L)} $$
Böyle başka bir fonksiyon yoktur, çünkü $F$ kesin dışbükeydir. Sıçramalar yerlerinde kalır ve yükseklik $\frac1L$ kadar azalır. $cL \le 1$ için, yani alçak ya da dar basamaklar için $u = 0$ buluruz.
:::

::: solution exr:fper-unbounded
Kutupsal koordinatlarda $\int u \le \int_{|x| < 1} |x|^{-a} \, dx = 2\pi \int_0^1 r^{1-a} \, dr < \infty$ olur. $0 < |x| < 1$ için $|\nabla u| = a |x|^{-a-1}$ olur ve integrali şudur:
$$ \int_{|x| < 1} |\nabla u| \, dx = 2\pi a \int_0^1 r^{-a} \, dr = \frac{2\pi a}{1 - a} . $$
Bu, $\mathbb{R}^2$ üzerinde bir zayıf gradyandır. $u$ fonksiyonu her $B(0, \varepsilon)$ diskinin dışında Lipschitz'dir. Orada $u \operatorname{div} X$ için kısmi integrasyon yaparsak çember üzerindeki sınır terimi en çok $2\pi \varepsilon \cdot \varepsilon^{-a} \sup |X| \to 0$ olur. Bu yüzden @eq:fper-gradient, $|Du|(\mathbb{R}^2) = \frac{2\pi a}{1 - a}$ verir.

$t \ge 0$ için $\{u > t\}$ kümesi, $0$ noktası farkıyla, yarıçapı $(1 + t)^{-1/a}$ olan disktir. Bu yüzden @thm:fper-coarea şunu verir:
$$ |Du|(\mathbb{R}^2) = \int_0^\infty 2\pi (1 + t)^{-1/a} \, dt = \frac{2\pi}{\frac1a - 1} = \frac{2\pi a}{1 - a} . $$
Doğru üzerinde her $u \in BV(\mathbb{R})$, bir sıfır kümesi farkıyla sınırlıdır. @exr:fper-rof çözümündeki gibi, hemen her $x$ ve $y$ için $|u(y) - u(x)| \le |Du|(\mathbb{R})$ olur ve $|u(x)|$ bu $x$'lerin bazıları için küçüktür. Bu yüzden hemen her yerde $|u| \le |Du|(\mathbb{R})$ olur.
:::

::: solution exr:fper-max
Her $t$ için $\{ \max(u, v) > t \} = \{u > t\} \cup \{v > t\}$ ve $\{ \min(u, v) > t \} = \{u > t\} \cap \{v > t\}$ olur. @prop:fper-union gereğince şu geçerlidir:
$$ P(\{ \max(u, v) > t \}; U) + P(\{ \min(u, v) > t \}; U) \le P(\{u > t\}; U) + P(\{v > t\}; U) . $$
$t$ üzerinden integral alın ve @thm:fper-coarea ifadesini dört kez kullanın. Fonksiyonlar $L^1_{\mathrm{loc}}(U)$ içindedir, bu yüzden teorem uygulanabilir ve $\infty$ değerlerine izin vardır.

Doğru üzerinde $u = 1_{(0, 1)}$ ve $v = 1_{(1, 2)}$ olsun. Maksimum, bir sıfır kümesi farkıyla $1_{(0, 2)}$ olur ve değişimi $2$'dir; minimum ise $0$'dır. Sağ taraf $4$ olur.
:::

::: solution exr:fper-graph
$E$ kümesi $D \times \mathbb{R}$ içinde açıktır, çünkü $\psi$ süreklidir. $D \times \mathbb{R}$ içindeki sınırı, $\psi$'nin $G$ grafiğidir. $y$ eksenini tersine çevirin ve $x'$'nün bir koordinatının işaretini değiştirin. Bu bir dönmedir ve ondan sonra $E$, bir Lipschitz grafiğinin üstünde kalır. Bu yüzden @prop:fper-lipschitz, $U = D \times \mathbb{R}$ ile uygulanabilir. Bu, $P(E; U) = \mathcal{H}^{n-1}(G)$ verir ve @eq:arco-graph gereğince bu sayı $\int_D \sqrt{1 + |\nabla \psi|^2} \, dx'$ olur. Dış normal şudur:
$$ \nu_E(x', \psi(x')) = \frac{(-\nabla \psi(x'), 1)}{\sqrt{1 + |\nabla \psi(x')|^2}} \qquad \text{hemen her nokta için: } x' \in D . $$
$(-1, 1)$ üzerinde $\psi(x) = |x|$ için hemen her yerde $|\psi'| = 1$ olur, bu yüzden sayı $2\sqrt2$'dir.
:::

::: solution exr:fper-grid-directions
$m$ eğimi için $\cos \theta = \frac{1}{\sqrt{1 + m^2}}$ ve $\sin \theta = \frac{m}{\sqrt{1 + m^2}}$ olur ve programın verisi $y < mx$'tir. Maliyetler tablodadır. Son satırda $2 \varphi_4$ ve $2 \varphi_8$ vardır.

| $h$ | $\frac12$, dört | $\frac12$, sekiz | $\frac13$, dört | $\frac13$, sekiz |
| --- | --- | --- | --- | --- |
| $1/8$ | $2.7500$ | $2.2374$ | $2.7500$ | $2.3106$ |
| $1/16$ | $2.7500$ | $2.2008$ | $2.5000$ | $2.1705$ |
| $1/32$ | $2.7500$ | $2.2008$ | $2.5625$ | $2.1872$ |
| $2 \varphi$ | $2.6833$ | $2.1593$ | $2.5298$ | $2.1593$ |

$2 \varphi_4$ sayıları $\frac{6}{\sqrt5}$ ve $\frac{8}{\sqrt{10}}$'dur. $2 \varphi_8$'in iki değeri eşittir. İki eğimin açılarının toplamı $45°$'dir ve $\varphi_8 = \frac{\cos(\theta - 22.5°)}{\cos 22.5°}$ eşitliği $0 \le \theta \le 45°$ için geçerlidir. $h = \frac1{32}$ için maliyetler $2 \varphi$'den en çok $\%3$, ama kirişin $2$ uzunluğundan en az $\%9$ farklıdır.

Minimum kesim biricik değildir. On iki durumun hepsinde en küçük ve en büyük minimum kesim birbirinden farklıdır.
:::

::: solution exr:fper-support
1. Bütün $X$ alanları için $\operatorname{div} X$'in $E$ ve $E'$ üzerindeki integralleri eşittir. Bu yüzden $D1_E = D1_{E'}$ olur ve @def:fper-reduced-boundary yalnızca bu ölçüyü kullanır. Topolojik sınır değişebilir. @exr:fper-null-set alıştırmasında bir çemberden kapalı bir diske büyür.

2. $S$, $B(x, r) \subset U$ koşulunu sağlayan bütün $r > 0$ sayıları için $|D1_E|(B(x, r)) > 0$ olan bütün $x \in U$ noktalarının kümesi olsun. İlk olarak $S$'nin, $\partial^*E$'nin $U$ içindeki kapanışı olduğunu gösterelim. $S$ kümesi $U$ içinde kapalıdır ve $\partial^*E$'yi içerir. $x \in U$ kapanışta değilse bir $B(x, r) \subset U$ yuvarında $\partial^*E$'nin hiçbir noktası yoktur. @prop:fper-reduced-full gereğince $|D1_E|(B(x, r)) = 0$ olur, bu yüzden $x \notin S$ olur.

Şimdi $B = B(x, r) \subset U$ olsun. $|D1_E|(B) = 0$ ise $1_E$'nin $B$ içindeki zayıf türevi $0$'dır. @prop:esb-constant gereğince $1_E$, $B$ içinde hemen her yerde sabittir, bu yüzden $|E \cap B|$ ya $0$ ya da $|B|$ olur. Tersine, $|E \cap B|$ ya $0$ ya da $|B|$ ise bütün $X \in C_c^\infty(B; \mathbb{R}^n)$ için $\int_B 1_E \operatorname{div} X = 0$ olur, bu yüzden $|D1_E|(B) = 0$ olur. Demek ki $x \in S$ ancak ve ancak bütün bu $r$ sayıları için $0 < |E \cap B(x, r)| < |B(x, r)|$ ise geçerlidir. Bu, bütün küçük $r$ sayıları için geçerliyse bütün daha büyük $r$ sayıları için de geçerlidir.
:::

::: solution exr:fper-convex
$P(E) < \infty$ olduğunu varsayabiliriz. $K = \emptyset$ ve $K = \mathbb{R}^n$ için gösterilecek bir şey yoktur. Diğer durumda $x \notin K$ olsun ve $p$, $K$'nin $x$'e en yakın noktası olsun. $\{ y : (y - p) \cdot (x - p) > 0 \}$ açık yarı uzayı $x$'i içerir ve $K$ ile kesişmez. Bu yüzden $\mathbb{R}^n \setminus K$ açık kümesi, açık yarı uzayların bir birleşimidir. Bunların sayılabilir sayıda olanının birleşimi de aynıdır, çünkü $\mathbb{R}^n$'nin topolojisinin sayılabilir bir tabanı vardır.

Bu yüzden $K$, $H_1, H_2, \dots$ kapalı yarı uzaylarının kesişimidir. Kapalı bir yarı uzay, bir sıfır kümesi farkıyla açık bir yarı uzaydır. $E_k = E \cap H_1 \cap \dots \cap H_k$ olsun. @exr:fper-half-space alıştırmasını $k$ kez kullanınca $P(E_k) \le P(E)$ buluruz. $E_k$ kümeleri azalarak $E \cap K$'ye iner. $|E| < \infty$ olduğu için $|E_k \setminus (E \cap K)| \to 0$ buluruz. @prop:fper-semicontinuous gereğince $P(E \cap K) \le P(E)$ olur.

$K \subset E$ ise $E \cap K = K$ olur. $K = \emptyset$ için iddia açıktır. Açık dışbükey bir $K \ne \emptyset$ için $0 \in K$ olduğunu varsayabiliriz. O zaman her $\varepsilon > 0$ için $\overline{K} \subset (1 + \varepsilon) K$ olur. Bu yüzden her $R$ için $|(\overline{K} \setminus K) \cap B(0, R)| \le \big( (1 + \varepsilon)^n - 1 \big) |B(0, R)|$ olur ve $\overline{K} \setminus K$ bir sıfır kümesidir. Demek ki $P(E \cap K) = P(E \cap \overline{K}) \le P(E)$ olur.
:::

::: solution exr:fper-half-density
$E_m$ ilk $m$ diskin birleşimi, $T_m$ de diğerlerinin birleşimi olsun. @ex:fper-dense içindeki gibi $P(T_m) \le \sum_{j > m} 2\pi 2^{-j} = 2\pi 2^{-m}$ olur. Her açık $V$ için @prop:fper-union gereğince $P(E; V) \le P(E_m; V) + P(T_m; V)$ olur. Bütün bu ölçüler sonlu Radon ölçüleridir ve bir $B$ Borel kümesi, $V \supset B$ açık kümelerinin ölçü anlamında limitidir. Bu yüzden eşitsizlik, $V$'nin yerine konan her $B$ Borel kümesi için geçerlidir.

$B = \mathbb{R}^2 \setminus Z$ alın. Bu bir Borel kümesidir, çünkü $Z$ çemberlerin sayılabilir bir birleşimidir. $E_m$'nin topolojik sınırı $Z$ içindedir. Bu sınırın dışındaki her noktanın, üzerinde $1_{E_m}$'nin sabit olduğu bir komşuluğu vardır. Bu yüzden $P(E_m; \mathbb{R}^2 \setminus Z) = 0$ olur ve şunu buluruz:
$$ P(E; \mathbb{R}^2 \setminus Z) \le P(T_m) \le 2\pi 2^{-m} \to 0 . $$
@thm:fper-degiorgi gereğince $\mathcal{H}^1(\partial^*E \setminus Z) = 0$ olur. @thm:fper-federer gereğince $E^{(1/2)}$ ve $\partial^*E$ kümeleri bir sıfır kümesi kadar farklıdır. Bu yüzden $\mathcal{H}^1(E^{(1/2)} \setminus Z) = 0$ ve $\mathcal{H}^1(E^{(1/2)}) = P(E) \le 2\pi$ olur. $0 < |E| < \infty$ olduğu için @eq:fper-isoperimetric, $P(E) > 0$ verir.
:::

::: solution exr:fper-lean
$\int_{a_i}^{b_i} \varphi' = \varphi(b_i) - \varphi(a_i)$ olur ve bu sayının mutlak değeri en çok $2$'dir. Böyle $k$ sayının toplamı en çok $2k$ olur. Bu, $P(E) = 2k$ eşitliğindeki üst sınırdır.

$a_1 < b_1 < a_2 < b_2 < \dots < b_k$ aralıkları için $\varphi(a_i) = -1$ ve $\varphi(b_i) = 1$ olsun. Bu $2k$ noktanın komşu olan her ikisi arasında değerleri, türevi iki uçta da $0$ olan monoton bir $C^1$ fonksiyonuyla birleştirin. $a_1$'in solunda ve $b_k$'nin sağında $\varphi$ sabit olsun. O zaman $|\varphi| \le 1$ ve $\int_E \varphi' = 2k$ olur.

Lean önermesi üst sınırdır. Aralıklar yarı açıktır, bu yüzden ortak uç noktaları olabilir ve bir aralık boş olabilir.

```lean
import Mathlib.Analysis.Calculus.ContDiff.Deriv
import Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus

open MeasureTheory Set

theorem flux_le_two_card {ι : Type*} (s : Finset ι) (a b : ι → ℝ)
    (hab : ∀ i ∈ s, a i ≤ b i)
    (hd : (s : Set ι).PairwiseDisjoint fun i => Ioc (a i) (b i))
    {φ : ℝ → ℝ} (hφ : ContDiff ℝ 1 φ) (h1 : ∀ x, |φ x| ≤ 1) :
    |∫ x in ⋃ i ∈ s, Ioc (a i) (b i), deriv φ x| ≤ 2 * s.card := by
  have hc : Continuous (deriv φ) := hφ.continuous_deriv le_rfl
  have hi : ∀ i ∈ s, IntegrableOn (deriv φ) (Ioc (a i) (b i)) :=
    fun i _ => hc.integrableOn_Icc.mono_set Ioc_subset_Icc_self
  rw [integral_biUnion_finset s (fun i _ => measurableSet_Ioc) hd hi]
  calc |∑ i ∈ s, ∫ x in Ioc (a i) (b i), deriv φ x|
      ≤ ∑ i ∈ s, |∫ x in Ioc (a i) (b i), deriv φ x| :=
        Finset.abs_sum_le_sum_abs _ _
    _ ≤ ∑ _i ∈ s, (2 : ℝ) := by
        refine Finset.sum_le_sum fun i hs => ?_
        rw [← intervalIntegral.integral_of_le (hab i hs),
          intervalIntegral.integral_deriv_eq_sub
            (fun x _ => hφ.differentiable one_ne_zero x)
            (hc.intervalIntegrable _ _)]
        have h2 := abs_le.1 (h1 (a i))
        have h3 := abs_le.1 (h1 (b i))
        exact abs_le.2 ⟨by linarith [h2.2, h3.1], by linarith [h2.1, h3.2]⟩
    _ = 2 * s.card := by rw [Finset.sum_const, nsmul_eq_mul, mul_comm]
```
:::

::: solution exr:fper-discs
1. $E_m = D_1 \cup \dots \cup D_m$ olsun. Kapanışlar ayrıktır, bu yüzden @prop:fper-lipschitz gereğince $D1_{E_m} = -\sum_{j \le m} \nu_j \, \mathcal{H}^1 \llcorner \partial D_j$ olur; burada $\nu_j$, $D_j$'nin dış normalidir. $\mu = \mathcal{H}^1 \llcorner Z$ olsun. Çemberler ayrıktır, bu yüzden $\mu(\mathbb{R}^2) = 2\pi \sum_j r_j < \infty$ olur. $\nu = \nu_j$ eşitliği $\partial D_j$ üzerinde geçerli olsun. $X \in C_c^1(\mathbb{R}^2; \mathbb{R}^2)$ için şu geçerlidir:
$$ \int_E \operatorname{div} X \, dx = \lim_{m \to \infty} \int_{E_m} \operatorname{div} X \, dx = \lim_{m \to \infty} \sum_{j \le m} \int_{\partial D_j} X \cdot \nu_j \, d\mathcal{H}^1 = \int X \cdot \nu \, d\mu . $$
İlk eşitlik $|E \setminus E_m| \le \pi \sum_{j > m} r_j^2 \to 0$ olduğu için, son eşitlik de $\mu$ sonlu olduğu için geçerlidir. Bu yüzden $D1_E = -\nu \mu$ ve $|D1_E| = \mu$ olur. Özel olarak $P(E) = 2\pi \sum_j r_j$ olur.

@thm:fper-degiorgi gereğince $|D1_E| = \mathcal{H}^1 \llcorner \partial^*E$ de geçerlidir. Bu yüzden $\mathcal{H}^1(Z \setminus \partial^*E) = |D1_E|(Z \setminus \partial^*E) = 0$ ve $\mathcal{H}^1(\partial^*E \setminus Z) = |D1_E|(\partial^*E \setminus Z) = \mu(\partial^*E \setminus Z) = 0$ olur.

2. $q_1, q_2, \dots$, $Q$ açık birim karesinin koordinatları rasyonel olan noktaları olsun. $D_1, \dots, D_{j-1}$ disklerinin, kapanışları ayrık ve $Q$ içinde olacak şekilde seçildiğini varsayalım. Bunların kapanışları bütün $q_i$ noktalarını örtmez. Bu kapanışların hiçbirinde olmayan ilk $q_i$ noktasını alın. $D_j$, merkezi $q_i$ ve yarıçapı $r_j \le 2^{-j-1}$ olan bir disk olsun. $r_j$'yi, kapanış $Q$ içinde kalacak ve diğer kapanışlarla kesişmeyecek kadar küçük seçin. Her $q_i$, en çok $i$ adımdan sonra $\overline{D_j}$ kümelerinden birindedir. Bu yüzden $E = \bigcup_j D_j$ kümesinin kapanışı $\overline{Q}$'yu içerir ve $\overline{Q}$'ya eşittir. $E$ açık olduğu için topolojik sınırı $\overline{Q} \setminus E$ olur. $|E| \le \sum_j \pi 4^{-j-1} = \frac{\pi}{12} < 1$ olur. Bu yüzden sınırın alanı en az $1 - \frac{\pi}{12} = 0.738$'dir ve $P(E) \le 2\pi \sum_j 2^{-j-1} = \pi$ olur.

Burada $\partial^*E$ kümesi, bir sıfır kümesi farkıyla, kapalı eğrilerin sayılabilir bir birleşimidir. Kaynak, sonlu çevreli kümelerin bağlantılı bileşenlerini genel olarak inceler.
:::
