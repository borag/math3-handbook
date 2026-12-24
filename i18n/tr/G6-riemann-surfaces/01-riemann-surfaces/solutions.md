---
title: "Çözümler"
source: content/G6-riemann-surfaces/01-riemann-surfaces/solutions.md
source_hash: "11913856"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rsurf-many-valued
1. İlmek boyunca $\log z$'ye $2 \pi i$ eklenir, bu yüzden $z^{1/3} = e^{(\log z)/3}$, $e^{2 \pi i/3}$ çarpanını kazanır. Üç turdan sonra çarpan $e^{2 \pi i} = 1$'dir.
2. $w$-düzlemi üzerinde $z = w^3$ grafiğidir: $z \neq 0$'ın üzerinde, $0$'ın üzerinde buluşan üç yaprak. $(z, w) \mapsto w$ dönüşümü süreklidir ve sürekli tersi $w \mapsto (w^3, w)$'dir.
3. İlmek $\gamma^2$'ye homotoptur. Demek ki $(-1)^2 = 1$ olduğundan $\sqrt{z}$ kendisine döner ve $\log z$'ye $4 \pi i$ eklenir.
:::

::: answer chk:rsurf-charts
1. $z \mapsto 2z + 1$ geçiş dönüşümü holomorftur ve holomorf tersi $(w - 1)/2$'dir. $f(z) = z |z|$ dönüşümü için $z \neq 0$ iken $\partial f/\partial \bar{z} = z^2/(2|z|) \neq 0$'dır, bu yüzden holomorf değildir.
2. Burada $u = x^2 - y^2$ ve $v = 2xy$'dir; Jacobi determinantı $4x^2 + 4y^2 = 4|z|^2$'dir. $1 + i$'de bu $8$'dir ve $|f'(z)|^2 = |2 + 2i|^2 = 8$'dir.
3. $\psi$ böyle bir harita, $\varphi'$ de maksimal atlasın bir haritası olsun. Bir noktanın yakınında $\mathcal{A}$'nın bir $\varphi$ haritasını alın. O zaman orada $\psi \circ \varphi'^{-1} = (\psi \circ \varphi^{-1}) \circ (\varphi \circ \varphi'^{-1})$ olur; bu, holomorf dönüşümlerin bir bileşkesidir.
:::

::: answer chk:rsurf-first-examples
1. Tanım kümesi $\varphi_1(\mathbb{P}^1 \setminus \{ 0, 1 \}) = \mathbb{C} \setminus \{ 1 \}$'dir ve $\psi(\varphi_1^{-1}(w)) = 1/(1/w - 1) = w/(1 - w)$ olur. Bu, $\infty$ noktası olan $w = 0$'da da geçerlidir. Bir Möbius dönüşümüdür; holomorftur ve tersi $u/(1 + u)$'dur.
2. En kısa vektörlerin uzunluğu $1$'dir, dolayısıyla $\varepsilon = 1/2$'dir. $0.45$ yakınında iki disk de noktayı içerir ve geçiş dönüşümü $z \mapsto z$'dir. $-0.45 + 0.2 i$ noktası $D(0, 1/2)$ içindedir, $0.55 + 0.2 i$ ise $D(0.9, 1/2)$ içindedir, bu yüzden orada dönüşüm $z \mapsto z + 1$'dir.
3. $[z] \mapsto \operatorname{Im} z$ fonksiyonu $\mathbb{C}/\mathbb{Z}$ üzerinde iyi tanımlı, sürekli ve sınırsızdır.
:::

::: answer chk:rsurf-functions
1. $\pm i$ sıfırlarının mertebesi $1$, $0$ kutbunun mertebesi $-1$'dir ve $\operatorname{ord}_\infty f = 1 - 2 = -1$'dir. Toplam $1 + 1 - 1 - 1 = 0$'dır.
2. $f \circ \pi$ fonksiyonu meromorftur ve $\Lambda$-periyodiktir, bu yüzden karşılıklı kenarlar üzerindeki integraller birbirini götürür ve integral $0$'dır. Rezidü teoremi gereğince integral, içerideki tek basit kutuptaki rezidünün $2 \pi i$ katıdır ve bu $0$ değildir. Bu, @cor:ell-no-order-one sonucudur.
3. $\mathbb{D}$ üzerindeki $z$ fonksiyonu holomorftur ve sabit değildir. Disk kompakt değildir.
:::

::: answer chk:rsurf-maps
1. $F(z) = (z + \frac{1}{2})^2 - \frac{1}{4}$'tür. $p$'deki $u = z + \frac{1}{2}$ haritası ve $F(p) = -\frac{1}{4}$'teki $w = F + \frac{1}{4}$ haritasıyla dönüşüm $w = u^2$ olarak okunur. $F'(z) = 2z + 1$ olduğundan $-\frac{1}{2}$'de $k = 2$, öteki yerlerde $k = 1$'dir.
2. $T(z) = 1/(1 - z)$. O zaman $T^2(z) = (z - 1)/z$ ve $T^3(z) = z$ olur; $T \neq \mathrm{id}$ ve $T^2(0) = \infty$'dur.
3. $e^z$ türevi hiçbir yerde sıfır olmaz, bu yüzden her noktada $k = 1$'dir ve $e^{z + 2 \pi i} = e^z$ olur.
:::

::: answer chk:rsurf-affine-curves
1. $F = xy - 1$ için $F_x = y$ ve $F_y = x$'tir; bunlar yalnızca $(0, 0)$'da birlikte sıfır olur ve orada $F = -1$'dir. Eğri üzerinde $x \neq 0$ ve $y = 1/x$'tir, bu yüzden $(x, y) \mapsto x$, $\mathbb{C} \setminus \{ 0 \}$ üzerine bir homeomorfizmadır. Eğri $\mathbb{C} \setminus \{ 0 \}$'a biholomorftur.
2. $F_y = 2y$ ve $F_x = -3x^2 + 3$, $(\pm 1, 0)$'da sıfır olur. $x^3 - 3x + 2 = (x - 1)^2 (x + 2)$ olduğundan bunlardan yalnızca $(1, 0)$ eğrinin üzerindedir ve tek bir tekil nokta vardır, o da budur.
3. $dy/dx = 5x^4/(2y) = 40/\sqrt{31}$. $x = 1 + t$ ile $(1 + t)^5 - 1 = 5t + 10 t^2 + \cdots = y^2$ eşitliği $x = 1 + y^2/5 - 2y^4/25 + O(y^6)$ verir.
:::

::: answer chk:rsurf-projective-curves
1. Fermat eğrisi için $z = 0$, $x^d + y^d = 0$ verir; demek ki bunlar $\eta^d = -1$ olan $d$ tane $(1 : \eta : 0)$ noktasıdır. Klein kuartiği için $z = 0$, $x^3 y = 0$ verir; demek ki bunlar $(1 : 0 : 0)$ ve $(0 : 1 : 0)$ noktalarıdır.
2. $y$, $x$ ve $-2z$ kısmi türevleri yalnızca $0$'da birlikte sıfır olur. $(t^2 : 1 : t)$ noktası koniğin üzerindedir ve $z/y$, $t$'yi geri verir. $y \neq 0$ olan bir nokta, $y = 1$ olacak biçimde ölçeklenince $(z^2 : 1 : z)$'dir; $y = 0$ olan bir noktada ise $z = 0$'dır, bu yüzden o nokta $(1 : 0 : 0)$'dır.
3. $\mathbb{F}_2$ üzerinde $a^3 = a$ ve $-1 = 1$'dir, bu yüzden denklem $x + y + z = 0$ olarak okunur. Noktaları $(1 : 1 : 0)$, $(1 : 0 : 1)$ ve $(0 : 1 : 1)$'dir, toplam üç tanedir.
:::

::: answer chk:rsurf-genus
1. $H_1 = 0$ ile $g(\mathbb{P}^1) = 0$'dır; simidin cinsi ise $H_1 \cong \mathbb{Z}^2$ ile $1$'dir.
2. $V - E + F = 6 - 12 + 8 = 2 = 2 - 2 \cdot 0$.
3. Dal noktaları üç kök ile $\infty$'dur, dolayısıyla $\chi = 2 \cdot 2 - 4 = 0$'dır ve cins $1$'dir.
:::

::: solution exr:rsurf-sphere-transition
1. İki görüntü de $\mathbb{C} \setminus \{ 0 \}$'dır ve geçiş dönüşümü $z \mapsto 1/z$'dir.
2. $\mathbb{C} \setminus \{ 0 \}$ üzerinde holomorftur ve kendi tersidir.
3. $\bar{z}$'den $1/z$'ye geçiş dönüşümü $w \mapsto 1/\bar{w}$'dir ve bunun için $\partial/\partial \bar{w} = -1/\bar{w}^2 \neq 0$'dır. Demek ki holomorf değildir.
:::

::: solution exr:rsurf-liouville
1. $|f|$, kompakt $\mathbb{P}^1$ uzayı üzerinde süreklidir, bu yüzden sınırlıdır.
2. $\mathbb{C}$'ye kısıtlaması sınırlı bir tam fonksiyondur, bu yüzden @thm:cif-liouville gereğince bir $c$ sabitidir. Süreklilik gereğince $f(\infty) = c$ de olur.
:::

::: solution exr:rsurf-order-rational
1. $f = (z - 1)(z + 1)/z^3$'tür, dolayısıyla $\operatorname{ord}_1 f = \operatorname{ord}_{-1} f = 1$ ve $\operatorname{ord}_0 f = -3$'tür. $\mathbb{C}$'nin öteki bütün noktalarında mertebe $0$'dır.
2. $f(1/w) = (w^{-2} - 1) w^3 = w (1 - w^2)$'dir, dolayısıyla $\operatorname{ord}_\infty f = 1$ olur; bu $3 - 2$, yani paydanın derecesi eksi payın derecesidir.
3. $1 + 1 - 3 + 1 = 0$.
:::

::: solution exr:rsurf-torus-orders
1. @prop:ell-wp-laurent gereğince $\wp(z) = z^{-2} + O(z^2)$'dir, dolayısıyla $\operatorname{ord}_{[0]} \wp = -2$ ve $\operatorname{ord}_{[0]} \wp' = -3$'tür.
2. $\wp$ çift fonksiyondur, bu yüzden $\wp'$ tek fonksiyondur. Bir $\omega/2$ yarım periyodu için $\wp'(\omega/2) = -\wp'(-\omega/2) = -\wp'(\omega/2 - \omega) = -\wp'(\omega/2)$'dir, dolayısıyla $\wp'(\omega/2) = 0$'dır. @thm:ell-zeros-poles gereğince $\wp'$'nün bir periyot paralelkenarında, mertebeleriyle sayıldığında, kutuplarının sayısı kadar, yani üç sıfırı vardır. Üç yarım periyot $\mathbb{C}/\Lambda$'nın birbirinden farklı noktalarıdır, bu yüzden her biri basit bir sıfırdır.
3. $1 + 1 + 1 - 3 = 0$.
:::

::: solution exr:rsurf-circle
1. $F_x = 2x$ ve $F_y = 2y$ yalnızca $(0, 0)$'da birlikte sıfır olur ve orada $F = -1$'dir.
2. $t = x + iy$ alın. O zaman $t (x - iy) = x^2 + y^2 = 1$'dir, dolayısıyla $t \neq 0$ ve $x - iy = 1/t$ olur. Çözünce $x$ ve $y$ için formül çıkar. Tersine, bu $x, y$ değerleri $x^2 + y^2 = ((t + t^{-1})^2 - (t - t^{-1})^2)/4 = 1$ eşitliğini sağlar.
3. $x$ ve $y$'nin bir polinomu $C$ üzerinde holomorftur, çünkü $x$ haritasında $y$ koordinatı $x$'in holomorf bir fonksiyonudur ve aynısı $y$ haritasında da geçerlidir. Demek ki $x + iy$ holomorftur ve birebir örtendir, bu yüzden Kısım 1.5 gereğince biholomorftur. Burada $C$ bağlantılıdır: madde 2'deki ters dönüşüm süreklidir, bu yüzden $C$, $\mathbb{C} \setminus \{ 0 \}$'ın sürekli görüntüsüdür.
:::

::: solution exr:rsurf-fermat
1. $d x^{d-1}$, $d y^{d-1}$ ve $-d z^{d-1}$ kısmi türevleri yalnızca $0$'da birlikte sıfır olur. Sonsuzda $x^d + y^d = 0$, $\eta^d = -1$ olan $d$ tane $(1 : \eta : 0)$ noktasını verir.
2. $y^d = 1 - x^d$, $0$ değildir, bu yüzden birbirinden farklı $d$ kökü, $\zeta^k y$ vardır.
3. $x = 1$ yakınında $u(1) = d \neq 0$ olmak üzere $1 - x^d = (1 - x) u(x)$'tir. Demek ki $y = (1 - x)^{1/d} u(x)^{1/d}$ olur; burada $u^{1/d}$'nin küçük bir disk üzerinde holomorf bir dalı vardır. İlmek boyunca birinci çarpan $e^{2 \pi i/d}$ kazanır, bu yüzden $y$, $\zeta y$ olarak geri döner. $x^d \neq 1$ olan afin noktalar, @thm:rsurf-affine-curve gereğince, $\mathbb{C}$'den $d$'inci dereceden birim köklerin çıkarılmasıyla elde edilen kümenin $d$ yapraklı bir örtüsünü oluşturur. İlmek yaprakları devirli olarak permüte eder, bu yüzden bu $C^\circ$ açık kümesi bağlantılıdır. $C$'nin sonlu sayıdaki öteki noktalarının her biri, $C^\circ$'nin sonlu bir kümenin tümleyeni olduğu bir haritanın içindedir, bu yüzden $C^\circ$'nin kapanışındadır. Demek ki $C$, bağlantılı bir kümenin kapanışıdır ve bağlantılıdır.
:::

::: solution exr:rsurf-infinity
1. $a$, $h$'nin başkatsayısı olsun. O zaman $v^2 = h(x)/x^{2m} = u^{2m} h(1/u) = k(u)$ olur; bu bir polinomdur. $n = 2m$ için $k(0) = a$'dır. $n = 2m - 1$ için $k(u) = u (a + O(u))$'dur. $k$'nin sıfırdan farklı kökleri, $h$'nin sıfırdan farklı köklerinin tersleridir ve tek $n$ sayıları için $0$ basit bir köktür. Demek ki $k$'nin kökleri birbirinden farklıdır ve $v^2 = k(u)$, @prop:rsurf-hyperelliptic-chart gereğince pürüzsüz bir $C'$ eğrisidir.
2. $u = 0$'ın üzerinde $v^2 = k(0)$ gerekir. Tek $n$ sayıları için bu $v = 0$'dır, yani yalnız bir nokta. Çift $n$ sayıları için $v = \pm \sqrt{a}$'dır, yani iki nokta.
3. $C$ ve $C'$'nin ikisi de Hausdorff'tur, bu yüzden eklenen bir $P$ noktasını, $C$'nin $x(Q) = x_0$ olan bir $Q$ noktasından ayırmak kalır. $r < 1/(|x_0| + 1)$ olmak üzere, $Q$'nun çevresinde $\{ |x - x_0| < 1 \}$ ve $P$'nin çevresinde $\{ |u| < r \}$ kümelerini alın. İkinci küme üzerinde $|x| > |x_0| + 1$'dir, bu yüzden iki küme ayrıktır. Eklenen iki noktanın ikisi de $C'$ içindedir.
:::

::: solution exr:rsurf-compact-onto
1. $F$ hiçbir noktanın yakınında sabit değildir, çünkü bağlantılı $X$ üzerinde yerel sabit bir dönüşüm sabittir (Kısım 1.5). Demek ki her $p$ yakınında, $k \ge 1$ olmak üzere, haritalarda $z \mapsto z^k$ olarak okunur ve $p$'nin çevresindeki her küçük diski $F(p)$'nin çevresindeki bir disk üzerine gönderir. Demek ki $F(X)$ açıktır.
2. $F(X)$ kompakttır, bu yüzden $Y$ Hausdorff uzayında kapalıdır. Açıktır ve boş değildir, $Y$ de bağlantılıdır, dolayısıyla $F(X) = Y$ olur ve $Y$ kompakttır.
3. @prop:rsurf-meromorphic-maps gereğince fonksiyon, $\mathbb{P}^1$'e giden, sabit olmayan bir holomorf dönüşümdür. Madde 2 gereğince $0$ ve $\infty$ değerlerini alır.
:::

::: solution exr:rsurf-klein-points
1. $z = 0$ doğrusu $C$ ile $x^3 y = 0$'da, yani $(1 : 0 : 0)$ ve $(0 : 1 : 0)$ noktalarında kesişir. $x = 0$ doğrusu $(0 : 1 : 0)$ ve $(0 : 0 : 1)$'i, $y = 0$ doğrusu $(1 : 0 : 0)$ ve $(0 : 0 : 1)$'i verir.
2. $\mathbb{F}_2$ ve $\mathbb{F}_3$ üzerinde $a^3 = a$'dır, bu yüzden rasyonel noktalarda $F$, $xy + yz + zx$'in değerlerini alır. $\mathbb{F}_2$ üzerinde üç koordinat noktası $0$ verir; $(1 : 1 : 0)$, $(1 : 0 : 1)$, $(0 : 1 : 1)$ ve $(1 : 1 : 1)$ ise $1$ verir. Demek ki $3$ nokta vardır. $\mathbb{F}_3$ üzerinde sıfırlar, $3 = 0$ olduğundan, üç koordinat noktası ile $(1 : 1 : 1)$'dir. Yalnız bir koordinatı sıfır olan bir nokta, iki tersinir elemanın çarpımını verir ve bu $0$ değildir. $bc \neq 0$ olan bir $(1 : b : c)$ noktası için $b + bc + c = 0$ gerekir ve yalnızca $b = c = 1$ işe yarar. Demek ki, programın bulduğu gibi, $4$ nokta vardır.
3. $F(y, z, x) = y^3 z + z^3 x + x^3 y = F(x, y, z)$.
:::

::: solution exr:rsurf-pole-orders
1. $y$ haritasında $x - 1 = y^2/5 + O(y^4)$'tür, dolayısıyla $\operatorname{ord}_{(1, 0)} (x - 1) = 2$ ve $\operatorname{ord}_{(1, 0)} y = 1$'dir.
2. $(u, v) = (0, 0)$'da harita $v$'dir ve $u = v^2 + O(v^{12})$'dir, dolayısıyla $\operatorname{ord}_\infty u = 2$'dir. O zaman $x = 1/u$'nun mertebesi $-2$, $y = v/u^3$'ün mertebesi $1 - 6 = -5$'tir.
3. $x^i$'nin $2i$ mertebeli bir kutbu, $x^i y$'nin $2i + 5$ mertebeli bir kutbu vardır. Bunlar $1$ ve $3$ dışında her mertebeyi verir.
:::

::: solution exr:rsurf-irreducible
1. $C \cap U_z \cap U_x$ üzerinde $x/z = t$ oranı $0$ değildir ve $z/x = 1/t$'dir; bu, orada $t$'nin holomorf bir fonksiyonudur.
2. $F_x = G_x H + G H_x$'tir; $y$ ve $z$ için de aynı biçimdedir. $G = H = 0$ olan yerde bütün terimler sıfır olur.
3. $(0 : 0 : 1)$'in iki eğrinin hiçbirinin üzerinde olmadığı koordinatlar seçin. O zaman $c, c' \neq 0$ olmak üzere $G$ ve $H$'de $c z^{\deg G}$ ve $c' z^{\deg H}$ terimleri vardır. $z$'ye göre resültantları, $x, y$'de, derecesi $\deg G \deg H \ge 1$ olan homojen bir polinomdur ya da $0$'dır. İki durumda da bir $(a, b) \neq (0, 0)$ sıfırı vardır. O zaman $G(a, b, z)$ ve $H(a, b, z)$'nin ortak bir $c$ kökü vardır, çünkü başkatsayıları $0$ değildir. Demek ki $(a : b : c)$ ortak bir sıfırdır ve madde 2 gereğince $C$'nin tekil bir noktasıdır. Pürüzsüz bir $F$ bu yüzden indirgenemezdir.
:::

::: solution exr:rsurf-klein-mod-p
1. $x = 0$ ise $F_x = z^3$, $z = 0$ verir ve $F_z = y^3$, $y = 0$ verir; devirli kaydırma $y = 0$ ve $z = 0$ durumlarını halleder. $xyz \neq 0$ ise $z^3 = -3x^2 y$, $x^3 = -3y^2 z$ ve $y^3 = -3z^2 x$'i çarpmak $28 (xyz)^3 = 0$ verir. $p$, $28$'i bölmedikçe bu olanaksızdır.
2. $F = 2 + 32 + 64 = 98$, $F_x = 6 + 64 = 70$, $F_y = 1 + 48 = 49$ ve $F_z = 8 + 48 = 56$'dır; hepsi $7$'ye bölünür.
3. $7$ modülünde $(2 : 4 : 1) = (2 : 4 : 8) = 2 \cdot (1 : 2 : 4)$'tür.
:::

::: solution exr:rsurf-aut-c
1. $F^{-1}$ süreklidir, bu yüzden $F^{-1}(\{ |w| \le R \})$ kompakttır ve bir $|z| \le R'$ diskinin içindedir. $|z| > R'$ için $|F(z)| > R$ olur.
2. Küçük $w \neq 0$ için madde 1 gereğince $F(1/w) \neq 0$'dır, bu yüzden $g(w) = 1/F(1/w)$ holomorftur ve $w \to 0$ iken $g(w) \to 0$ olur. @thm:laur-riemann-removable gereğince $g$, $g(0) = 0$ ile genişler. Demek ki $F(\infty) = \infty$ ile genişletilen $F$, $1/z$ haritasında holomorftur.
3. @prop:rsurf-meromorphic-maps gereğince $F$, $\mathbb{P}^1$ üzerinde meromorf bir fonksiyondur, bu yüzden @prop:rsurf-sphere-functions gereğince rasyoneldir. $\mathbb{C}$ içinde kutbu yoktur, bu yüzden bir polinomdur ve sabit değildir. Derecesi en az $2$ olsaydı $F'$'nin bir $z_0$ sıfırı olurdu ve $F$'nin $z_0$'daki katlılığı en az $2$ olurdu. @thm:rsurf-local-normal-form gereğince $F$ birebir olmazdı. Demek ki $a \neq 0$ olmak üzere $F(z) = a z + b$'dir.
:::

::: solution exr:rsurf-triangulable
1. Holomorf bir dönüşüm $\mathbb{R}^2$'nin bir dönüşümü olarak pürüzsüzdür, bu yüzden atlas pürüzsüzdür. Bir haritanın tersinin türevi, sıfırdan farklı bir karmaşık sayıyla çarpmadır ve bu birebirdir.
2. @thm:pou-triangulation gereğince $X$'in pürüzsüz bir üçgenlemesi vardır. Bu üçgenleme yerel sonludur ve $X$ kompakttır, bu yüzden sonlu sayıda üçgeni vardır.
3. Her üçgeni pozitif bir haritayla yönlendirin. Ortak bir ayrıtı olan iki üçgen onun üzerinde zıt yönler indükler, çünkü $X$'in yönlendirmesi iki tarafta aynıdır. Demek ki üçgenlerin kelimesinde her harf bir kez $1$ üssüyle, bir kez de $-1$ üssüyle geçer ve yapıştırma bunu korur. Kelime yönlendirilebilirdir, bu yüzden @thm:cw-classification gereğince $X$, $S^2$ ya da $M_g$'dir.
:::

::: solution exr:rsurf-rado
1. $\mathcal{U}$, $V$ rasyonel diskleri için $f^{-1}(V)$ kümelerinin bağlantılı bileşenlerinden, sayılabilir bir tabanı olanların ailesi olsun. İlk olarak, $\mathcal{U}$ bir tabandır. $y$ ve bir $W$ komşuluğu verilsin; $y$'nin çevresinde, sınırı ayrık topolojili $f^{-1}(f(y))$ lifiyle kesişmeyen, göreli kompakt bir $W' \subseteq W$ koordinat diski alın. Kompakt $f(\partial W')$ kümesiyle kesişmeyen bir $V \ni f(y)$ rasyonel diski alın. $f^{-1}(V)$'nin $y$'den geçen bileşeni bağlantılıdır ve $\partial W'$ ile kesişmez, bu yüzden $W'$ içindedir ve sayılabilir bir tabanı vardır. İkinci olarak, bir $U_0 \in \mathcal{U}$ kümesi $\mathcal{U}$'nun yalnızca sayılabilir sayıda üyesiyle kesişir. Her $V$ için $U_0$'ın $U_0 \cap f^{-1}(V)$ açık kümesinin sayılabilir sayıda bileşeni vardır. $Y$ bağlantılı olduğundan, $\mathcal{U}$'nun her üyesi, sabit tutulan bir $U_0$'a, sırayla kesişen üyelerden oluşan sonlu bir zincirle bağlanır. Demek ki $\mathcal{U}$ sayılabilirdir.
2. Bu kabul edilmiştir.
3. $X$ bağlantılı olduğundan $X \setminus D$ de bağlantılıdır. Yerel olarak $h$ holomorf olmak üzere $u = \operatorname{Re} h$'dir ve $\partial u = \frac{1}{2} h' \, dz$'dir, bu yüzden $\partial u$ holomorftur. $u$ sabit olmadığından $0$ değildir. $X \setminus D$'nin $\tilde{Y}$ evrensel örtüsü üzerinde, bir taban noktasından başlayan integrali, sabit olmayan bir holomorf fonksiyondur. Özdeşlik teoremi gereğince lifleri ayrık topolojilidir. Madde 1 gereğince $\tilde{Y}$'nin sayılabilir bir tabanı vardır; açık örtü dönüşümü altındaki görüntüsü $X \setminus D$'nin de sayılabilir bir tabanı vardır. $D$'nin çevresindeki bir koordinat diskini eklemek $X$'in sayılabilir bir tabanını verir.
:::

::: solution exr:rsurf-polynomial-inverse
1. $F = P(w) - z$ için $F_z = -1 \neq 0$'dır, bu yüzden $X$ pürüzsüzdür. $(z, w) \mapsto w$ dönüşümünün holomorf tersi $w \mapsto (P(w), w)$'dir ve $X$ üzerinde $P(w) = z$'dir.
2. $P(w) - z$'nin katlı bir $w$ kökü için $P'(w) = 0$'dır, bu yüzden $z$ bir kritik değerdir. Öteki durumda birbirinden farklı $n$ kök vardır.
3. $g(w_0) \neq 0$ olmak üzere $P(w) - P(w_0) = (w - w_0)^k g(w)$'dir. O zaman $s = (w - w_0) g(w)^{1/k}$, $w$'de bir yerel koordinattır ve $z - P(w_0) = s^k$ olur. Tersi alınınca $w - w_0$, ilk katsayısı $g(w_0)^{-1/k}$ olan, $s$'nin bir kuvvet serisidir ve $s$, $z - P(w_0)$'ın bir $k$'inci köküdür.
4. $P'(w) = 3w^2 - 3$, $\pm 1$'de sıfır olur; kritik değerler $P(1) = -2$ ve $P(-1) = 2$'dir. $z = 2$'nin üzerindeki kökler çift katlı $-1$ ile $2$'dir. $-1$ yakınında $w + 1$, $(z - 2)^{1/2}$'nin bir serisidir, bu yüzden $2$'nin çevresindeki küçük bir ilmek $-1$ yakınındaki iki değerin yerini değiştirir ve $2$ yakınındaki değeri sabit bırakır. Aynısı $-2$'de de geçerlidir.
:::

::: solution exr:rsurf-compute
1. $|x - 1| = 1/2$ ilmeği yalnızca $1$ kökünü içine alır, çünkü beşinci dereceden öteki birim köklerin ona uzaklığı en az $2 \sin(\pi/5) > 1/2$'dir. Program, tolerans farkıyla, $-y_0 = -i \sqrt{31/32}$ döndürür.
2. $|x| \ge 2$ üzerinde $y = x^{5/2} (1 - x^{-5})^{1/2}$'dir; burada $|x^{-5}| < 1$ olduğundan ikinci çarpanın tek değerli bir dalı vardır. Bir turda $x^{5/2}$, $e^{5 \pi i} = -1$ çarpanını kazanır. Program $-\sqrt{31}$ döndürür.
3. Her kök $x^5 - 1$'in basit bir köküdür, bu yüzden her küçük ilmek iki değerin yerini değiştirir. Büyük ilmek beş küçük ilmeğin çarpımıdır: beş yer değiştirme, tek bir yer değiştirme eder. Aynı zamanda $\infty$'un çevresinde küçük bir ilmektir, bu yüzden $\infty$ da bir dal noktasıdır; bu, Kısım 1.7'nin $x = \infty$'un üzerindeki tek noktasıdır.
:::

::: solution exr:rsurf-lean
Lemma, $c$'yi ve $f$ ile değeri $c$ olan sabit fonksiyon arasında bir eşitlik verir. Sonra `congrFun` bu eşitliği her noktada değerlendirir.

```lean
import Mathlib.Geometry.Manifold.Complex

open scoped Manifold

example {M : Type*} [TopologicalSpace M] [ChartedSpace ℂ M] [IsManifold 𝓘(ℂ) 1 M]
    [CompactSpace M] [ConnectedSpace M] (f : M → ℂ) (hf : MDifferentiable 𝓘(ℂ) 𝓘(ℂ) f) :
    ∃ c : ℂ, ∀ x, f x = c := by
  obtain ⟨c, hc⟩ := hf.exists_eq_const_of_compactSpace
  exact ⟨c, fun x => congrFun hc x⟩
```
:::
