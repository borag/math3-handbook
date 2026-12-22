---
title: Çözümler
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/solutions.md
source_hash: "c3bbb768"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pbt-cycles
1. $r = 1$ ve $r = 2$ çemberleri; bunlar üzerinde $r' = 0$ olur. $0 < r < 1$ için $r' < 0$, $1 < r < 2$ için $r' > 0$ ve $r > 2$ için yine $r' < 0$. Yani çözümler $r = 1$ çemberinden iki yandan da uzaklaşır, bu çember iter. Çözümler $r = 2$ çemberine iki yandan da yaklaşır, bu çember çeker.
2. $\mathbf{x}(t)$ periyodik bir çözümse her $c > 0$ için $c \, \mathbf{x}(t)$ de periyodik bir çözümdür. Bu yüzden periyodik bir yörüngenin her komşuluğunda başka periyodik yörüngeler vardır ve bunların hiçbiri limit çevrim değildir.
3. $E = \frac12 (x^2 + y^2)$ için $E' = \mu (1 - x^2) y^2$ olur ve bu değer $(2, 1)$ noktasında $1 \cdot (1 - 4) \cdot 1 = -3$ eder. Enerji azalır.
:::

::: answer chk:pbt-limit-sets
1. Çözüm $(\cos t, \sin t)$ olduğundan $\omega(\boldsymbol{\xi})$ birim çemberdir.
2. Her $(x_0 e^{-t}, y_0 e^{t})$ çözümü her $t \ge 0$ için vardır. $y_0 \ne 0$ ise çözüm her sınırlı kümeyi terk eder ve $\omega(\boldsymbol{\xi})$ boştur. $y_0 = 0$ ise çözüm $\mathbf{0}$'a yakınsar ve $\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$ olur.
3. Hayır. O zaman çözüm kompakt bir kümede yer alır ve @thm:pbt-limit-set gereğince limit kümesi bağlantılıdır. İki noktalı bir küme bağlantılı değildir.
:::

::: answer chk:pbt-theorem
1. Limit kümesi denge noktaları içerir: karenin dört köşesi bu kümededir.
2. Bir periyodik yörünge. Yörüngenin kapanışı düzlemde kompakt bir kümedir, dolayısıyla @thm:pbt-poincare-bendixson uygulanır ve limit kümesinde hiçbir denge noktası bulunamaz.
3. $(1 + t, 0)$ çözümü hiçbir kompakt kümede yer almaz ve $\omega$-limit kümesi boştur.
:::

::: answer chk:pbt-transversals
1. İlk sistem için $\mathbf{f}(s, 0) = (0, -s)$ olur. Bu, kapalı doğru parçasının $s = 0$ ucunda $\mathbf{0}$'dır, dolayısıyla transversal değildir. $a > 0$ olmak üzere $\{ (s, 0) : a < s < 2 \}$ doğru parçası bir transversaldır. $x' = x$, $y' = y$ için $(s, 0)$ alanı doğru parçasına paraleldir, dolayısıyla transversal değildir.
2. Denge noktalarından geçen yoktur. Orada $\mathbf{f} = \mathbf{0}$ ve her $\mathbf{n}$ için $\mathbf{n} \cdot \mathbf{f} = 0$ olur. Diğer her noktadan bir tane geçer; bu, @def:pbt-transversal tanımından sonra gösterilmiştir.
3. $\mathbf{x}(t^*) = \mathbf{x}(\sigma)$ ve $\sigma \in [t_1, t_2]$ ise teklik gereğince $\mathbf{x}(t^* - r) = \mathbf{x}(\sigma - r)$ olur. Küçük $r > 0$ için bu nokta, $\sigma = t_1$ değilse yay üzerindedir. Ama $t^*$'ın seçimi gereğince $C$ üzerinde değildir. Bu yüzden çözümün yayda yeniden ulaşabileceği tek nokta $\mathbf{q}_1$'dir ve bu nokta doğru parçası üzerindedir.
:::

::: answer chk:pbt-trapping
1. $r = 2$ çemberinde $r' = 2(1 - 4) < 0$ olur. Alan diskin içine doğru kesin biçimde bakar ve @lem:pbt-boundary gereğince disk bir tuzak bölgesidir. Tek denge noktası $\mathbf{0}$'dır. Jacobi matrisi $\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$, izi $2$ ve determinantı $2$ olduğundan nokta iter. Varsayımlar sağlanır ve teorem birim çemberi bulur.
2. Halka hiçbir denge noktası içermez, dolayısıyla içindeki hiçbir çözümün limit kümesi denge noktası içeremez.
3. $dE/dt = -x F(x) = -2 \cdot \big( \frac83 - 2 \big) = -\frac43$. Enerji azalır.
:::

::: answer chk:pbt-poincare-map
1. Bir tur uzaklığı yaklaşık $0.2$ ile çarpar. $0.2^k = 10^{-6}$ eşitliği $k = 6 / \log_{10} 5 \approx 8.6$ için sağlandığından yaklaşık $9$ tur gerekir.
2. $J \nabla H = (H_y, -H_x)$ alanının diverjansı $H_{yx} - H_{xy} = 0$ olur, dolayısıyla integral $0$ ve $P'(0) = 1$ çıkar. Bu, bu tür sistemlerdeki kapalı yörünge ailelerine uyar.
3. $(3 - 2\ln 2) \cdot 5 = 8.07$ olur ve bu, $11.61$'in $3.54$ altındadır. $7.014 \cdot 5^{-1/3} = 4.10$ düzeltmesi değeri $12.17$'ye getirir.
:::

::: answer chk:pbt-next
1. $a = 2/3$ ise çözüm, hem $t$ hem $\frac23 t$ tam sayı olduğunda, yani ilk kez $t = 3$ anında başlangıcına döner. Böylece her yörünge $3$ periyotlu periyodiktir ve $\omega(\boldsymbol{\xi})$, $\boldsymbol{\xi}$ noktasının yörüngesidir.
2. @thm:pbt-monotone teoreminde Jordan eğri teoremini kullanan adım. Simit üzerindeki kapalı bir eğri simidi ayırmak zorunda değildir, dolayısıyla çözüm transversala, önceki kesişimlerinin her iki yanından da dönebilir.
3. Zorlanmış sarkaç otonom değildir. Otonom bir sistem olarak zamanı üçüncü değişken olarak taşır ve üç boyutta teorem geçerli değildir.
:::

## Alıştırmalar

::: solution exr:pbt-polar-cycle
Yarıçap $r' = 0$ olan yerde sabittir, dolayısıyla periyodik yörüngeler $r = 1$, $r = 2$ ve $r = 3$ çemberleridir. $r'$ işareti $(0, 1)$ üzerinde pozitif, $(1, 2)$ üzerinde negatif, $(2, 3)$ üzerinde pozitif ve $(3, \infty)$ üzerinde negatiftir. Çözümler $r = 1$ ve $r = 3$ çemberlerine iki yandan yaklaşır, yani bu iki çevrim çeker. $r = 2$ çemberinden ise iki yandan uzaklaşır, yani bu çevrim iter. $|\boldsymbol{\xi}| = \frac52$ için yarıçap $3$'e doğru artar, dolayısıyla $\omega(\boldsymbol{\xi})$, $r = 3$ çemberidir. Zamanda geriye giderken yarıçap $2$'ye doğru azalır, dolayısıyla $\alpha(\boldsymbol{\xi})$, $r = 2$ çemberidir.
:::

::: solution exr:pbt-linear-omega
Bütün çözümler her $t$ için vardır. $\mathbf{0}$'ın her limit kümesi $\{ \mathbf{0} \}$'dır. $\boldsymbol{\xi} = (x_0, y_0) \ne \mathbf{0}$ alalım.

1. $(x_0 e^{-t}, y_0 e^{-2t})$ çözümü $\mathbf{0}$'a yakınsar, dolayısıyla $\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$ olur. $t \to -\infty$ iken çözüm her sınırlı kümeyi terk eder, dolayısıyla $\alpha(\boldsymbol{\xi})$ boştur.
2. Yörünge, yarıçapı $|\boldsymbol{\xi}|$ olan, $2\pi$ periyotla dolaşılan çemberdir ve $\omega(\boldsymbol{\xi}) = \alpha(\boldsymbol{\xi})$ bu çemberdir.
3. Çözüm $(x_0 e^{t}, y_0 e^{-t})$ olur. $x_0 = 0$ ise $\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$, değilse boştur. $y_0 = 0$ ise $\alpha(\boldsymbol{\xi}) = \{ \mathbf{0} \}$, değilse boştur.
4. Kutupsal koordinatlarda $r' = -r$ ve $\theta' = 1$ olur, dolayısıyla $r = r_0 e^{-t}$ çıkar. Böylece $\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$ olur ve $\alpha(\boldsymbol{\xi})$ boştur.
:::

::: solution exr:pbt-is-transversal
1. $\mathbf{v} = (1, 0)$ ve $\mathbf{n} = (0, 1)$ ile $\mathbf{n} \cdot \mathbf{f}(s, 1) = -s - 1$ elde ederiz. Bunun $[-c, c]$ üzerinde sıfırı, ancak ve ancak $c < 1$ ise yoktur. Yani doğru parçası $0 < c < 1$ için bir transversaldır.
2. Burada $\mathbf{n} \cdot \mathbf{f}(s, 0) = -\sin s$ olur. İlk doğru parçasının kapanışı $(0, 0)$ denge noktasını içerir, dolayısıyla transversal değildir. $[\frac12, 1]$ üzerinde $\sin s > 0$ olduğundan ikincisi transversaldır.
3. $\mathbf{f}(s, 0) = (0, -s)$ olur. $0 < a$ olmak üzere $[a, b]$ kapalı doğru parçası üzerinde alan hiçbir yerde $(1, 0)$'a paralel değildir ve $\mathbf{n} = (0, -1)$ ile $\mathbf{n} \cdot \mathbf{f} = s > 0$ olur. Yani yörüngeler $y > 0$ tarafından $y < 0$ tarafına, aşağı doğru geçer ve $\mathbf{0}$ çevresinde saat yönünde dolanır.
:::

::: solution exr:pbt-annulus
1. $r r' = x x' + y y' = x^2 + y^2 - (x^2 + y^2)(x^2 + 2y^2) = r^2 - r^4 (1 + \sin^2 \theta)$ ve $r^2 \theta' = x y' - y x' = x^2 + y^2$ olur, çünkü kübik terimler birbirini götürür: $-x y (x^2 + 2y^2) + y x (x^2 + 2y^2) = 0$.
2. $1 \le 1 + \sin^2 \theta \le 2$ olduğundan $r = \frac12$ çemberinde $r' \ge \frac12 (1 - \frac12) > 0$, $r = 2$ çemberinde ise $r' \le 2 (1 - 4) < 0$ olur. Yani alan $K = \{ \frac12 \le r \le 2 \}$ kümesinin içine doğru kesin biçimde bakar ve @lem:pbt-boundary gereğince $K$ bir tuzak bölgesidir. $\theta' = 1$ olduğundan $K$ denge noktası içermez. @thm:pbt-poincare-bendixson gereğince her $\boldsymbol{\xi} \in K$ için $\omega(\boldsymbol{\xi})$ bir periyodik yörüngedir.
3. Periyodik bir yörüngenin $r$'nin en küçük olduğu noktasında $r' = 0$ olur, dolayısıyla $r^2 (1 + \sin^2 \theta) = 1$ ve $r = (1 + \sin^2 \theta)^{-1/2} \ge 1/\sqrt2$ çıkar. $r$'nin en büyük olduğu noktada da $r' = 0$ olur ve $r \le 1$ çıkar. Yani yörünge $1/\sqrt2 \le r \le 1$ aralığında yer alır.
:::

::: solution exr:pbt-polar-map
1. Radyal denklem lojistiktir ve çözümü $r(t) = \big( 1 + (r_0^{-1} - 1) e^{-t} \big)^{-1}$ olur. $\theta' = 1$ olduğundan dönüş süresi $2\pi$'dir ve
$$ P(r_0) = \big( 1 + (r_0^{-1} - 1) e^{-2\pi} \big)^{-1} . $$
2. Payda $r_0$'a göre azalır, dolayısıyla $P$ artar. $P(r_0) = r_0$ eşitliği $(r_0^{-1} - 1)(1 - e^{-2\pi}) = 0$ demektir, yani $r_0 = 1$. Türev $P'(r_0) = e^{-2\pi} r_0^{-2} \big( 1 + (r_0^{-1} - 1) e^{-2\pi} \big)^{-2}$ olur ve $r_0 = 1$ için $e^{-2\pi}$ eder.
3. $\partial r / \partial x = x/r$ ile diverjans $2(1 - r) - x^2/r - y^2/r = 2 - 3r$ olur ve birim çember üzerinde $-1$ eder. @eq:pbt-multiplier ile $P'(1) = e^{-2\pi}$ elde edilir.
:::

::: solution exr:pbt-multiplier
1. $r' = r h(r)$ akışının $r_0$'a göre türevi, çözüm boyunca $u' = \big( h(r) + r h'(r) \big) u$, $u(0) = 1$ doğrusal denklemini sağlar. $r = \rho$ için katsayı $\rho h'(\rho)$'dur ve dönüş süresi $2\pi$'dir, dolayısıyla $P'(\rho) = e^{2\pi \rho h'(\rho)}$ olur.
2. Alan $x' = x h(r) - y$, $y' = y h(r) + x$ biçimindedir. Diverjans $2h(r) + x h'(r) \frac{x}{r} + y h'(r) \frac{y}{r} = 2h(r) + r h'(r)$ olur. $r = \rho$ üzerinde bu değer $\rho h'(\rho)$'ya eşittir ve $2\pi$ periyodu üzerindeki integrali 1. maddeyi verir.
3. $h(r) = (1 - r^2)(r^2 - 4)$ için $h'(r) = -2r(r^2 - 4) + 2r(1 - r^2)$ olur, dolayısıyla $h'(1) = 6$ ve $h'(2) = -12$ çıkar. Çarpanlar $r = 1$ için $e^{12\pi}$ (iter) ve $r = 2$ için $e^{-48\pi}$'dir (çeker).
:::

::: solution exr:pbt-connected
$\mathbf{f} = J \nabla H - \varepsilon H \nabla H$ yazalım. Burada $\nabla H = \big( -\frac{2x}{1 + y^2}, -\frac{2y (1 - x^2)}{(1 + y^2)^2} \big)$.

1. $x = 1$ doğrusu üzerinde $H = 0$ ve $H_y = 0$ olur, dolayısıyla $\mathbf{f} = (H_y, -H_x) = (0, \frac{2}{1 + y^2})$ çıkar. $y + y^3/3 = 2t + c$ olacak biçimdeki $(1, y(t))$ fonksiyonu bir çözümdür ve $y$ bütün $\mathbb{R}$'yi dolaşır, dolayısıyla doğru tek bir yörüngedir. $x = -1$ doğrusu aşağı doğru dolaşılan tek bir yörüngedir. $S$ içinde başlayan bir çözüm bu doğrulara ulaşamaz, çünkü ulaşsaydı bu yörüngelerden biri olurdu. Bu yüzden $S$ değişmezdir.
2. $\frac{d}{dt} H = \nabla H \cdot J \nabla H - \varepsilon H \lVert \nabla H \rVert^2 = -\varepsilon H \lVert \nabla H \rVert^2$. $J \nabla H$ ve $\nabla H$ vektörleri ortogonaldir ve uzunlukları aynıdır, dolayısıyla $\mathbf{f} = \mathbf{0}$ yalnızca $\nabla H = \mathbf{0}$ olan yerde olur. $S$ içinde bu, $x = 0$ ve $y = 0$ demektir.
3. $S$ içinde $H(\mathbf{0}) = 1$ dışında $0 < H < 1$ olur. Çözüm boyunca $H$ azalır, dolayısıyla $h \le H(\boldsymbol{\xi}) < 1$ olan bir limiti vardır. $\mathbf{q} \in \omega(\boldsymbol{\xi}) \cap S$ ise $\mathbf{q}$'nun bütün yörüngesinde $H = h$ olur ve değişmezlik gereğince bu yörünge $\omega(\boldsymbol{\xi})$ içindedir. Böylece orada $\frac{d}{dt} H = 0$, $\nabla H(\mathbf{q}) = \mathbf{0}$ ve $\mathbf{q} = \mathbf{0}$ olur. Bu, $H(\mathbf{0}) = 1 > h$ ile çelişir.
4. Madde 3 gereğince $\omega(\boldsymbol{\xi})$, $\bar S \setminus S$ içinde, yani iki doğrunun birleşiminde yer alır. Çözüm giderek daha geç zamanlarda $(1, y_0)$ noktasına giderek daha çok yaklaşıyorsa bu nokta limit kümesindedir. Döngüler $x = 1$ doğrusuna, $|y|$'nin giderek büyüdüğü kesimler boyunca her uzaklıktan daha fazla yaklaşır. Bu yüzden her $y_0$ için bu geçerlidir ve $x = -1$ üzerinde de aynı biçimde geçerlidir. Limit kümesi bağlantılı değildir, ama çözüm sınırlı olmadığından @thm:pbt-limit-set uygulanmaz.
:::

::: solution exr:pbt-torus
1. $j < k$ olmak üzere $\{ j a \} = \{ k a \}$ ise $(k - j) a$ bir tam sayıdır ve $a$ rasyoneldir.
2. $\{ k a \}$, $0 \le k \le N$, biçimindeki $N + 1$ sayı $[\frac{i}{N}, \frac{i + 1}{N})$ biçimindeki $N$ aralıkta yer alır. Dolayısıyla bunlardan ikisi, $j < k$ olmak üzere $\{ j a \}$ ve $\{ k a \}$, aynı aralıktadır. $m = k - j \ge 1$ olsun. O zaman $\{ m a \}$, $\{ k a \} - \{ j a \}$ ya da $1 + \{ k a \} - \{ j a \}$ değerine eşittir, dolayısıyla $[0, \frac1N)$ ya da $(1 - \frac1N, 1)$ aralığındadır. Madde 1 gereğince $0$ değildir.
3. $\delta = \{ m a \} \in (0, \frac1N)$ olsun. $\{ i m a \} = i \delta$, $0 \le i < 1/\delta$, sayıları $[0, 1)$ aralığını $\delta$ boyutlu adımlarla dolaşır, dolayısıyla uzunluğu $\frac1N$ olan her aralık bunlardan birini içerir. $\{ m a \} = 1 - \delta$ ise $\{ i m a \} = 1 - i \delta$ sayıları aynı işi yapar. $N$ keyfî olduğundan küme yoğundur. $k \ge K$ için $\{ k a \}$ sayıları, 1 modülünde $\{ K a \} + \{ k a \}$ sayılarıdır, yani aynı kümenin bir dönmesidir ve bunlar da yoğundur. Şimdi $(u, v)$ simidin bir noktası ve $\boldsymbol{\xi} = (\theta_1, \theta_2)$ olsun. $\theta_1 + \tau \equiv u$ olacak biçimde $\tau \in [0, 1)$ alalım. $t = \tau + k$ anlarında çözüm $(u, \theta_2 + \tau a + k a)$ noktasındadır ve sonsuz sayıda $k$ için ikinci koordinat, 1 modülünde $v$'ye istenen kadar yaklaşır. Bu yüzden $(u, v) \in \omega(\boldsymbol{\xi})$.
:::

::: solution exr:pbt-glycolysis-corners
1. Sol kenarda $x' = a y$ yalnızca $(0, 0)$'da sıfır olur. Üst kenarda $y' = -x^2 b/a$ yalnızca $(0, b/a)$'da sıfır olur. Eğik kenarda $(x + y)' = b - x$ yalnızca $(b, b/a)$'da sıfır olur. $x = x_c$ dikey kenarında $x' = -x_c + y (a + x_c^2)$ türevi yalnızca $y_c = x_c / (a + x_c^2)$ olan $(x_c, y_c)$ üst noktasında sıfır olur. Alt kenarda $y' = b > 0$.
2. $(0, 0)$ noktasında alan $(0, b)$'dir ve orada $x'' = -x' + a y' + 2 x x' y + x^2 y' = a b > 0$ olur. Yani $K$ içinde $y \approx b t$ ve $x \approx \frac12 a b t^2$ olur. $(0, b/a)$ noktasında $x' = b > 0$ ve $y' = 0$. $y' = b - a y - x^2 y$ ifadesinin türevi $y'' = -a y' - 2 x x' y - x^2 y' = 0$ ve $y''' = -a y'' - 2 x'^2 y - 4 x x' y' - 2 x x'' y - x^2 y'' = -2 b^2 \cdot \frac{b}{a} < 0$ verir. Yani $y(t) = \frac{b}{a} - \frac{b^3}{3a} t^3 + O(t^4)$ üst kenarın altına düşer, $x$ ise artar ve çözüm $K$ içinde kalır. $(b, b/a)$ noktasında alan $\frac{b^3}{a} (1, -1)$'dir, yani eğik kenar boyuncadır ve $(x + y)'' = -x' < 0$ olur. Böylece $x + y$, $b + b/a$ değerinin altına düşer, $x$ ise $b$'yi aşar ve $y$, $b/a$'nın altına düşer. $(x_c, y_c)$ noktasında $x' = 0$ ve $y' = b - y_c (a + x_c^2) = b - x_c < 0$ olur. Sonra $x'' = -x' + y' (a + x^2) + 2 x x' y = (b - x_c)(a + x_c^2) < 0$ olur, dolayısıyla $x$, $x_c$'nin altına düşer ve $y$, $(x + y)' < 0$ ile $y_c$'nin altına düşer. Her durumda çözüm küçük $t > 0$ için $K$ içinde kalır ve @lem:pbt-boundary uygulanır.
3. Nokta $x + x / (a + x^2) = b + b/a = 8.1$ denklemini çözer. $x = 7.9$ için sol taraf $8.0264 < 8.1$, $x = 8$ için $8.1248 > 8.1$ olur. İkiye bölme yöntemi $x_c = 7.9748$ ve $y_c = 0.1252$ verir.
:::

::: solution exr:pbt-compute
Pozitif $x$ ekseni üzerinde @alg:pbt-poincare-map ile, $\mu \le 1$ için $0.004$'ten $\mu = 10$ için $0.0005$'e kadar inen $h$ adımlarıyla ve $P(s) - s$ üzerinde kiriş yöntemiyle:

| $\mu$ | $s^*$ | $T$ | $(3 - 2\ln 2)\mu$ | $\int_0^T \operatorname{div} \mathbf{f}$ |
|---|---|---|---|---|
| $0.1$ | $2.0001$ | $6.2871$ | $0.161$ | $-0.629$ |
| $0.5$ | $2.0025$ | $6.3807$ | $0.807$ | $-3.240$ |
| $1$ | $2.0086$ | $6.6633$ | $1.614$ | $-7.059$ |
| $2$ | $2.0199$ | $7.6299$ | $3.227$ | $-18.18$ |
| $5$ | $2.0215$ | $11.612$ | $8.069$ | $-85.45$ |
| $10$ | $2.0143$ | $19.078$ | $16.137$ | $-311.8$ |

1. Küçük $\mu$ için periyot $2\pi = 6.2832$'ye yakındır. Büyük $\mu$ için ise $(3 - 2\ln 2)\mu$ değerine yavaş yaklaşır: $\mu = 10$ için baş terim $2.94$, yani $\%15$ sapar.
2. $x$'in en büyük değeri $x' = y = 0$ olan yerde alınır, dolayısıyla $s^*$'tır ve simetri gereğince en büyük $|x|$ de $s^*$'tır. Bu $\mu$ değerlerinin hepsi için $2$'ye $0.022$ yakınlığında kalır.
3. $\mu \le 2$ için $\delta = 10^{-3}$ ile $P$'nin merkezî farkı, integralle aynı sayıları üç basamağa kadar verir. $\mu = 5$ ve $\mu = 10$ için $e^{-85}$ ya da $e^{-312}$ çarpanı $P$'nin yuvarlama hatasının çok altındadır ve fark bölümü yuvarlama gürültüsü verir. Çarpanı yalnızca integral verir.
:::

::: solution exr:pbt-lean
Radyal alan $r = 1$ noktasında sıfır olur ve bunu `norm_num` kontrol eder. Bir sabitin türevi $0$'dır, `hasDerivAt_const`, ve hedefi birinci teoremle yeniden yazmak ikincisini bitirir. Limit kümesi için `mem_omegaLimit_iff_frequently`, $\mathbf{p}$'nin her $n$ komşuluğu istenildiği kadar büyük $t$ için $\varphi_t(\{ \mathbf{p} \})$ kümesiyle kesişiyorsa $\mathbf{p}$'nin `omegaLimit atTop ϕ {p}` içinde olduğunu söyler. Burada her $t$ için $\varphi_t(\mathbf{p}) = \mathbf{p} \in n$ olur. Dosya Mathlib ile kontrol edildi.

```lean
import Mathlib

open Filter Topology

theorem radial_field_one : (1 : ℝ) * (1 - 1 ^ 2) = 0 := by norm_num

theorem radius_one_solves (t : ℝ) :
    HasDerivAt (fun _ : ℝ => (1 : ℝ)) ((1 : ℝ) * (1 - 1 ^ 2)) t := by
  rw [radial_field_one]
  exact hasDerivAt_const t 1

theorem fixed_mem_omegaLimit {α : Type*} [TopologicalSpace α]
    (ϕ : ℝ → α → α) (p : α) (h : ∀ t, ϕ t p = p) :
    p ∈ omegaLimit atTop ϕ {p} := by
  rw [mem_omegaLimit_iff_frequently]
  intro n hn
  refine Frequently.of_forall fun t => ⟨p, rfl, ?_⟩
  show ϕ t p ∈ n
  rw [h t]
  exact mem_of_mem_nhds hn
```
:::

::: solution exr:pbt-semistable
1. $r = 1$ için $r' = 0$ olur, dolayısıyla birim çember bir periyodik yörüngedir. $0 < r < 1$ için $r' > 0$ olur ve $r$ artarak $\le 1$ olan bir limite yakınsar. Bu limit $r(1 - r)^2$ ifadesinin bir sıfırı olmalıdır, yani $1$'dir. $r_0 > 1$ için $r \ge r_0$ olduğu sürece $r' \ge r_0 (r_0 - 1)^2 > 0$ olur, dolayısıyla $r$ sınırsız artar.
2. Burada $h(r) = (1 - r)^2$ ve $h'(1) = 0$ olur, dolayısıyla @exr:pbt-multiplier gereğince $P'(1) = e^0 = 1$ çıkar. $2h + r h' = 2(1 - r)^2 - 2r(1 - r)$ diverjansı $r = 1$ üzerinde sıfır olur ve @eq:pbt-multiplier de $1$ verir.
3. Bu bir limit çevrimdir, çünkü $\frac12 < r < 2$ halkası başka periyodik yörünge içermez. Çekici değildir, çünkü dışından başlayan çözümler her sınırlı kümeyi terk eder. İtici de değildir, çünkü içinden başlayan çözümler ona yaklaşır.
:::

::: solution exr:pbt-omega-intersection
$T_s = \{ \varphi_t(\boldsymbol{\xi}) : t \ge s \}$ yazalım.

1. $t_k \to \infty$ olmak üzere $\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$ ise her $s$ için bu noktaların sonlu tanesi dışındakilerin hepsi $T_s$ içindedir, dolayısıyla $\mathbf{q} \in \overline{T_s}$ olur. Tersine, her $k$ tam sayısı için $\mathbf{q} \in \overline{T_k}$ ise $|\varphi_{t_k}(\boldsymbol{\xi}) - \mathbf{q}| < 1/k$ olan bir $t_k \ge k$ vardır, dolayısıyla $\mathbf{q} \in \omega(\boldsymbol{\xi})$ olur.
2. Kapalı kümelerin kesişimi kapalıdır.
3. $\varphi_s(\boldsymbol{\xi})$ çözümünün kuyrukları $T_{s + s'}$, $s' \ge 0$, kümeleridir. Kuyruklar azaldığından $u \ge s$ üzerinden $T_u$ kapanışlarının kesişimi, $u \ge 0$ üzerinden alınan kesişime eşittir.
4. $\boldsymbol{\xi}$ çözümü her $t \le 0$ için $K$ içinde kalıyorsa $\alpha(\boldsymbol{\xi})$, $K$'nin boş olmayan, kompakt, bağlantılı ve değişmez bir alt kümesidir ve $t \to -\infty$ iken $\operatorname{dist}(\varphi_t(\boldsymbol{\xi}), \alpha(\boldsymbol{\xi})) \to 0$ olur. $\mathbf{y}' = -\mathbf{f}(\mathbf{y})$ denkleminin $\boldsymbol{\xi}$'den başlayan çözümü $\mathbf{y}(t) = \varphi_{-t}(\boldsymbol{\xi})$ olur ve bu çözüm $t \ge 0$ için $K$ içinde kalır. Onun $\omega$-limit kümesi $\alpha(\boldsymbol{\xi})$'dir ve iki alanın yörüngeleri aynı kümelerdir, dolayısıyla $-\mathbf{f}$ için @thm:pbt-limit-set ifadeyi verir.
:::

::: solution exr:pbt-encloses
1. Herhangi bir $\boldsymbol{\xi} \in K$ alın. Çözümü $K$ içinde kalır ve $\omega(\boldsymbol{\xi}) \subseteq K$ denge noktası içermez, dolayısıyla @thm:pbt-poincare-bendixson gereğince bir $\Gamma$ periyodik yörüngesidir.
2. @thm:phpl-orbit-encloses gereğince $\Gamma$'nın içi, $K$ dışında kalan bir denge noktası içerir. $\{ r > b \}$ kümesi bağlantılı, sınırsız ve $\Gamma$ ile ayrıktır, dolayısıyla $\Gamma$'nın dışında yer alır. Yani denge noktası $r < a$ diskindedir. Bu disk bağlantılıdır, $\Gamma$ ile ayrıktır ve $\Gamma$'nın içiyle kesişir, dolayısıyla $\Gamma$'nın içinde yer alır.
3. $a'$ sayısını $a$'nın biraz altında, $b'$ sayısını $b$'nin biraz üstünde, diverjans $D = \{ a' < r < b' \}$ halkasında hâlâ negatif olacak biçimde seçin. $B = 1$ ile @exr:phpl-dulac-annulus gereğince $D$ en çok bir kapalı yörünge içerir. Madde 1 bir tane verir.
:::

::: solution exr:pbt-saddle-square
$H = \sin x \sin y$ olmak üzere $\mathbf{f} = J \nabla H - \varepsilon H \nabla H$ olsun. Türevi $D\mathbf{f} = J D^2 H - \varepsilon (H D^2 H + \nabla H \nabla H^{\mathsf{T}})$ olur.

1. $Q$'nun her kenarı yörüngelerin birleşimidir: köşeler denge noktalarıdır ve açık kenarlar, @eq:pbt-saddle-cycle sisteminden sonra gösterildiği gibi yörüngelerdir. Sınırda başlayan bir çözüm sınırda kalır ve @lem:pbt-boundary, kompakt $Q$ kümesinin bir tuzak bölgesi olduğunu gösterir.
2. $\mathbf{c}$ noktasında $\nabla H = \mathbf{0}$, $H = 1$ ve $D^2 H = -I$ olur, dolayısıyla $D\mathbf{f} = -J + \varepsilon I = \begin{pmatrix} \varepsilon & -1 \\ 1 & \varepsilon \end{pmatrix}$ ve özdeğerler $\varepsilon \pm i$ olur: iten bir odak. $(0, 0)$ noktasında $H = 0$, $\nabla H = \mathbf{0}$ ve $D^2 H = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ olur, dolayısıyla $D\mathbf{f} = J D^2 H = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ ve bu bir eyerdir. Diğer köşelerde $D^2 H = \pm \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ olur, dolayısıyla onlar da eyerdir.
3. $Q$ içinde $\mathbf{c}$ dışında $\frac{d}{dt} H = -\varepsilon H \lVert \nabla H \rVert^2 < 0$ olur. Periyodik bir yörüngede $H$ kendi değerine dönmek zorunda kalırdı. Bu, kesin azalan bir fonksiyon için imkânsızdır. Sınır, denge noktalarından ve kapalı olmayan yörüngelerden oluşur.
4. Köşeler $Q$ içinde itmeyen denge noktalarıdır, dolayısıyla @thm:pbt-trapping uygulanmaz.
:::

::: solution exr:pbt-lienard-apply
1. $g(x) = \mu (x^4 - 1)$ çift fonksiyondur ve $h(x) = x$ tek fonksiyondur, $x > 0$ için pozitiftir. $G(x) = \mu (x^5/5 - x) = \mu x (x^4/5 - 1)$, $a = 5^{1/4}$ olmak üzere $(0, a)$ üzerinde negatiftir. $(a, \infty)$ üzerinde pozitiftir, $x > 1$ için $G' = g > 0$ olduğundan artandır ve sonsuza ıraksar. @prop:pbt-lienard gereğince tek bir periyodik yörünge vardır.
2. Rayleigh sistemi $x' = y$, $y' = -x + (1 - y^2) y$ biçimindedir. @exr:phpl-lienard gereğince çözümleri boyunca $u = \sqrt3 \, y$ ve $w = u'$, $\mu = 1$ için van der Pol sistemini çözer. $(x, y) \mapsto (u, w) = \big( \sqrt3 \, y, \sqrt3 (-x + (1 - y^2) y) \big)$ dönüşümü düzlemin bir difeomorfizmasıdır, tersi $y = u/\sqrt3$ ve $x = (1 - y^2) y - w/\sqrt3$ olur ve $\mathbf{0}$'ı sabit tutar. Yörüngeleri yörüngelere taşır. Böylece van der Pol çevriminin tekliği ve çekiciliği Rayleigh denklemine geçer.
3. $z = x^2$ ile $G(x) = x^5/5 - \frac53 x^3 + 4x = x \big( \frac15 z^2 - \frac53 z + 4 \big)$ olur. İkinci dereceden ifadenin diskriminantı $\frac{25}{9} - \frac{16}{5} = -\frac{19}{45} < 0$ olduğundan ifade pozitiftir ve $(0, \infty)$ üzerinde $G > 0$ olur, işaret değiştirmez. Pozitif bir $a$ sıfırı yoktur ve varsayımlar sağlanmaz. Bu durumda hiç periyodik yörünge yoktur: Liénard düzleminde $E = \frac12 (x^2 + y^2)$ için $E' = -x G(x) \le 0$ olur ve eşitlik yalnızca $y$ ekseninde sağlanır, dolayısıyla $E$ kapalı bir yörünge boyunca kendi değerine dönemez.
:::

::: solution exr:pbt-bendixson-paper
1. Bendixson, sınırlı bir bölgede kalan bir yarım integral eğrisini ele alır. Limit noktaları arasında tekil nokta yoksa bu noktaların kapalı bir integral eğrisi oluşturduğunu gösterir. Sonlu sayıda tekil nokta olduğunda limit kümesi, integral eğrileriyle birleştirilmiş tekil noktalardan da oluşabilir. Bunlar @thm:pbt-poincare-bendixson ve @cor:pbt-general sonuçlarıdır. Onun $X$ ve $Y$ fonksiyonları, sürekli birinci kısmi türevleri olan sürekli fonksiyonlardır ve bu, Poincaré'nin analitik fonksiyonlarından daha zayıf bir koşuldur.
2. Eğrilerin tek yönde geçtiği bir doğru parçası alır, tıpkı @def:pbt-transversal tanımındaki gibi. Eğrinin iki geçişi arasındaki bir yayı doğru parçasının bir kısmıyla kapatır ve eğrinin sınırlı kısma geri giremeyeceğini savunur. Düzlemin bu kapalı eğriyle ayrılmasını, o dönemde olağan olduğu gibi bilinen kabul eder. Jordan eğri teoreminin ilk titiz ispatı, Veblen tarafından, 1905'te yayımlanmıştır.
3. Onun ölçütü şunu söyler: $\frac{\partial X}{\partial x} + \frac{\partial Y}{\partial y}$ basit bağlantılı bir bölgede tek bir işaret taşıyorsa ve özdeş olarak $0$ değilse, bölgede kapalı bir integral eğrisi yoktur. İspat, eğrinin içindeki bölgeye uygulanan Green teoremidir. @thm:phpl-dulac, bu ölçütün $B \mathbf{f}$ alanı için biçimidir ve Bendixson'un durumu $B = 1$'dir.
:::

::: solution exr:pbt-vanderpol-paper
1. Van der Pol, gerilimi ve zamanı ölçekledikten sonra, bir triyot devresi için $\ddot v - \varepsilon (1 - v^2) \dot v + v = 0$ yazar. Bu, $x = v$ ve $\mu = \varepsilon$ ile @eq:pbt-van-der-pol denklemidir. Parametre, doğrusal olmayan sönümün gücünü ölçer. Bu sönüm küçük genlikte enerji verir, büyük genlikte enerji alır ve bunu salınan devrenin geri çağırıcı kuvvetine karşı yapar.
2. $k$ eğimli izoklin $-x + (1 - x^2) y = k y$ eğrisidir, yani $y = x / (1 - x^2 - k)$. $k = 0$ için $y = x / (1 - x^2)$ olur ve asimptotları $x = \pm 1$'dedir. Sonsuz eğimli izoklin $x$ eksenidir. $k = 0, \pm 1, \pm 2$ için bu eğriler üzerine $k$ eğimli kısa çizgiler çizip bunları $(0.5, 0)$ ve $(3, 0)$ noktalarından izlemek, $(\pm 2.01, 0)$ noktalarından geçen ve @fig:pbt-opening içindeki resimdeki eğriye yakın kapalı bir eğri verir.
3. Büyük $\varepsilon$ için periyodun, gevşeme zamanı $\varepsilon$ ile orantılı büyüdüğünü bulur ve @fig:pbt-relaxation içindeki resimde görülen yavaş birikmeleri ve hızlı sıçramaları çizer. $(3 - 2\ln 2)\mu$ baş terimi $\mu = 5$ için $8.07$ ve $\mu = 10$ için $16.14$ verir. Hesaplanan değerler ise $11.61$ ve $19.08$'dir. @sec:pbt-poincare-map kısmındaki $7.014 \, \mu^{-1/3}$ düzeltmesiyle tahminler $12.17$ ve $19.39$ olur ve bunlar $\%5$ ve $\%1.6$ sapar.
:::
