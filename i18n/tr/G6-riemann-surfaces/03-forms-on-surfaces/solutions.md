---
title: "Çözümler"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/solutions.md
source_hash: "2cc412f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sdf-examples
1. $z \, dz = -dw/w^3$'tür; $0$'da basit bir sıfırı ve $\infty$'da üç katlı bir kutbu vardır. $dz/z = -dw/w$'dir; $0$ ve $\infty$'da basit kutupları vardır, sıfırı yoktur.
2. @eq:sdf-genus-two-infinity gereğince $x^2 \, dx/y = -du/(u v) = -2 \, dv/(u (1 - 6u^5))$'tir. $u$'nun $\infty$'da çift katlı bir sıfırı olduğundan bu, çift katlı bir kutuptur. Sıfırlar $(0, i)$ ve $(0, -i)$'dir; ikisi de çift katlıdır, çünkü $x$ orada bir haritadır.
3. $dz' = 2 \, dz$; @prop:sdf-torus-dz önermesinin dediği gibi, $dz$'nin sabit bir katı.
:::

::: answer chk:sdf-forms
1. $dx = \frac{1}{2} \, dz + \frac{1}{2} \, d\bar{z}$. $P = x$ ve $Q = y$ ile @eq:sdf-type-split gereğince $x \, dx + y \, dy = \frac{1}{2} \bar{z} \, dz + \frac{1}{2} z \, d\bar{z}$'dir.
2. $f = z \bar{z}$'dir, dolayısıyla $\bar{\partial} f = z \, d\bar{z}$ ve $\partial \bar{\partial} f = dz \wedge d\bar{z} = -2i \, dx \wedge dy$ olur. Bu, @eq:sdf-laplace ile uyuşur, çünkü $\Delta f = 4$'tür.
3. $d\bar{f} = \overline{df}$'dir ve eşlenik almak tiplerin yerlerini değiştirir, dolayısıyla $\bar{\partial} \bar{f} = \overline{\partial f} = 0$ olur. O zaman @prop:sdf-holomorphic-dbar gereğince $\bar{f}$ holomorftur.
:::

::: answer chk:sdf-holomorphic
1. Mertebe $0$'da $2$, $1$'de $-1$'dir. $\infty$'da form, mertebesi $-3$ olan $-dw/(w^3 (1 - w))$'dir. Öteki bütün mertebeler $0$'dır ve toplam $-2$'dir.
2. Burada $g = 3$'tür ve taban $dx/y$, $x \, dx/y$, $x^2 \, dx/y$'dir. @eq:sdf-hyperelliptic-infinity gereğince $dx/y = -u^2 \, du/v$'dir, dolayısıyla $\infty$'un üzerindeki iki noktanın her birinde çift katlı bir sıfırı vardır ve başka sıfırı yoktur.
3. $f_y = 4y^3$'ten gelen $1/4$ çarpanı farkıyla bunlar $dx/y^3$, $x \, dx/y^3$ ve $y \, dx/y^3 = dx/y^2$'dir.
:::

::: answer chk:sdf-degree
1. $d\wp = \wp' \, dz$. $[0]$'da üç katlı bir kutbu ve üç yarım periyotta basit sıfırları vardır (@exr:rsurf-torus-orders). Derece $3 - 3 = 0 = 2 \cdot 1 - 2$'dir.
2. $2g - 2 = 1 + 5 = 6$, dolayısıyla $g = 4$'tür.
3. Sıfırlar, eğrinin $X = 0$ doğrusu üzerindeki noktalarıdır; orada $Y^3 Z = 0$'dır. $(0 : 0 : 1)$'de $y$ fonksiyonu bir haritadır ve $x = -y^3 + \cdots$'dır, dolayısıyla mertebe $3$'tür. $(0 : 1 : 0)$'da @ex:sdf-klein-zeros örneğindeki $r = X/Y$ haritasını kullanın. Orada $t = Z/Y$'nin mertebesi $3$'tür, dolayısıyla $x = r/t$'nin mertebesi $-2$'dir ve $\omega_1$'in mertebesi $3$'tür. Demek ki mertebe $1$'dir ve toplam $4$'tür.
:::

::: answer chk:sdf-integration
1. $d(d\bar{z}) = 0$'dır. Yükseltmesi $0$'dan $\lambda$'ya giden bir yol boyunca integral $\bar{\lambda}$'dır. Demek ki periyotlar, $\lambda \in \Lambda$ olmak üzere $\bar{\lambda}$ sayılarıdır.
2. Her noktanın yakınında, $\log f$'nin holomorf bir dalı için $df/f = d \log f$'dir. Dalı kapalı bir yol boyunca devam ettirin. Sonunda $e^{\log f}$ yine $f$'dir, dolayısıyla $\log f$, $n \in \mathbb{Z}$ olmak üzere $2 \pi i n$ kadar değişmiştir ve integral budur.
3. Kökler $2, 1, -2$'dir ve integral $\pi/M(\sqrt{4}, \sqrt{1}) = \pi/M(2, 1)$'dir. Ortalamalar $(1.5, \; 1.414214)$ ve $(1.457107, \; 1.456475)$'tir, dolayısıyla $M(2, 1) \approx 1.45679$'dur ve integral yaklaşık $2.15652$'dir.
:::

::: answer chk:sdf-residues
1. $z^3/(z^2 - 1) = z + \frac{1}{2} \big( \frac{1}{z - 1} + \frac{1}{z + 1} \big)$'dir, dolayısıyla $1$ ve $-1$'deki rezidüler $\frac{1}{2}$'dir. Büyük $|z|$ için $1/z$'nin katsayısı $1$'dir, dolayısıyla $\infty$'daki rezidü $-1$'dir. Toplam $0$'dır.
2. Birincisi mümkün değildir, çünkü basit bir kutuptaki rezidü $0$ değildir ve toplamın tamamı o olurdu. İkincisi mümkündür: $\mathbb{P}^1$ üzerindeki $dz$'nin yalnız bir kutbu, $\infty$'da çift katlı bir kutbu vardır.
3. Biricik kutup $\infty$'dur, dolayısıyla @thm:sdf-residue-theorem gereğince oradaki rezidü $0$'dır. Öteki bütün noktalarda diferansiyel holomorftur ve rezidüsü $0$'dır.
:::

::: answer chk:sdf-star
1. $\star (dz/z) = -i \, dz/z = -i \, dr/r + d\theta$'dır. $dz/z = dr/r + i \, d\theta$ olduğundan ve $\star$ gerçek formları gerçek formlara gönderdiğinden $\star (dr/r) = d\theta$ ve $\star d\theta = -dr/r$ olur.
2. @prop:sdf-star-conformal gereğince $i \star \omega = \omega^{1,0} - \omega^{0,1}$'dir. Demek ki $\omega + i \star \omega = 2 \omega^{1,0} = (P - iQ) \, dz$'dir.
3. Simidin alanı $1$'dir. @eq:sdf-pointwise gereğince $\| dx \|^2 = 1$ ve $\langle dx, dz \rangle = \langle dx, dx + i \, dy \rangle = 1$'dir.
:::

## Alıştırmalar

::: solution exr:sdf-dz-infinity
1. $dz = -dw/w^2$'nin $\infty$'daki mertebesi $-2$'dir. $z^n \, dz$ formunun $0$'daki mertebesi $n$'dir ve form $-w^{-n - 2} \, dw$'dir, dolayısıyla $\infty$'daki mertebesi $-n - 2$'dir.
2. $a$ ve $b$, $p$ ve $q$'nun başkatsayıları olsun. $w \to 0$ için $R(1/w) = w^{\deg q - \deg p} (a/b + O(w))$'dur. Bunu $-dw/w^2$ ile çarpın.
3. $p$ ve $q$'nun $\mathbb{C}$'deki sıfırları sonlu noktalardaki mertebeleri verir ve bunların toplamı $\deg p - \deg q$'dur. $\operatorname{ord}_\infty (R \, dz) = \deg q - \deg p - 2$'yi eklemek $-2$ verir.
:::

::: solution exr:sdf-rational-residues
1. $\frac{1}{z^2 + 1} = \frac{1}{2i} \big( \frac{1}{z - i} - \frac{1}{z + i} \big)$'dir, dolayısıyla rezidüler $i$'de $\frac{1}{2i}$ ve $-i$'de $-\frac{1}{2i}$'dir. $w$ haritasında $\omega = -dw/(1 + w^2)$'dir. Demek ki $\infty$'da mertebe $0$ ve rezidü $0$'dır.
2. $\frac{z}{z^2 + 1} = \frac{1}{2} \big( \frac{1}{z - i} + \frac{1}{z + i} \big)$'dir ve iki noktada da rezidü $\frac{1}{2}$'dir. $\infty$'da $z \, \omega = -dw/(w (1 + w^2))$'nin, rezidüsü $-1$ olan basit bir kutbu vardır. Toplamlar $\frac{1}{2i} - \frac{1}{2i} + 0 = 0$ ve $\frac{1}{2} + \frac{1}{2} - 1 = 0$'dır.
:::

::: solution exr:sdf-rotation-form
1. Burada $P = -y$ ve $Q = x$'tir, dolayısıyla $\frac{1}{2} (P - iQ) = -\frac{i}{2} (x - iy) = -\frac{i}{2} \bar{z}$'dir. @eq:sdf-type-split gereğince $\omega^{1,0} = -\frac{i}{2} \bar{z} \, dz$ ve $\omega^{0,1} = \frac{i}{2} z \, d\bar{z}$'dir. İkisi de $0$ değildir, dolayısıyla $\omega$'nın tipi bu ikisinden hiçbiri değildir.
2. @eq:sdf-area gereğince $\partial \omega = d(\omega^{0,1}) = \frac{i}{2} \, dz \wedge d\bar{z} = dx \wedge dy$'dir. $\bar{\partial} \omega = d(\omega^{1,0}) = -\frac{i}{2} \, d\bar{z} \wedge dz = dx \wedge dy$'dir. Toplam $2 \, dx \wedge dy = d\omega$'dır.
3. $\star \omega = -Q \, dx + P \, dy = -x \, dx - y \, dy$.
:::

::: solution exr:sdf-cubic
1. Üç noktada $y$ bir haritadır, çünkü $h'(x) = 3x^2 - 1$'in oradaki değerleri $-1$, $2$ ve $2$'dir. $2y \, dy = (3x^2 - 1) \, dx$'ten, sıfırı ve kutbu olmayan $dx/y = 2 \, dy/(3x^2 - 1)$'i elde ederiz. Öteki afin noktalarda $x$ bir haritadır ve $y \neq 0$'dır. $\infty$ için @eq:sdf-hyperelliptic-infinity eşitliğini alın. $g = 1$ ve $j = 0$ ile, $v^2 = u^4 h(1/u) = u - u^3$ üzerinde $dx/y = -du/v$'dir. $\infty$'da $u = v = 0$'dır, $v$ bir haritadır ve $du/v = 2 \, dv/(1 - 3u^2)$'nin ne sıfırı ne kutbu vardır.
2. Madde 1 gereğince $dx = y \cdot dx/y$'nin mertebeleri $y$ fonksiyonunun mertebeleridir. Demek ki $y = 0$ olan üç noktada basit sıfırları vardır. $\infty$'da $y = v/u^2$'nin mertebesi $1 - 4 = -3$'tür, dolayısıyla $dx$'in $3$ mertebeli bir kutbu vardır ve derece $0$'dır. $dy = \frac{1}{2} (3x^2 - 1) \, dx/y$ için sıfırlar $x = \pm 1/\sqrt{3}$ olan noktalardır. Orada $y^2 = x(x^2 - 1) \neq 0$'dır, dolayısıyla bunlar dört basit sıfırdır. $\infty$'da $x = 1/u$'nun mertebesi $-2$'dir, dolayısıyla $dy$'nin $4$ mertebeli bir kutbu vardır. Derece $4 - 4 = 0$'dır.
:::

::: solution exr:sdf-dbar-rules
1. $df_p = (\partial f)_p + (\bar{\partial} f)_p$, $\mathbb{C}$-doğrusal bir $T_p X \to \mathbb{C}$ dönüşümü ile eşlenik doğrusal bir $T_p X \to \mathbb{C}$ dönüşümünün toplamıdır. $\bar{\partial} f = 0$ ise $df_p$, $\mathbb{C}$-doğrusaldır. $df_p$, $\mathbb{C}$-doğrusal ise $(\bar{\partial} f)_p = df_p - (\partial f)_p$ hem eşlenik doğrusal hem $\mathbb{C}$-doğrusaldır. Böyle bir $\ell$ dönüşümü için $i \, \ell(v) = \ell(Jv) = -i \, \ell(v)$ olur, dolayısıyla $\ell$, $0$'dır.
2. $d(fg) = f \, dg + g \, df$'de $(0, 1)$ tipindeki parçaları alın. Bir fonksiyonla çarpmak tipleri korur.
:::

::: solution exr:sdf-orders-infinity
1. $x$'in $\infty$'da $2$ mertebeli bir kutbu vardır, dolayısıyla $\operatorname{ord}_\infty (dx) = -2 - 1 = -3$ ve $\operatorname{ord}_\infty (dx/y) = -3 + 5 = 2$'dir.
2. $\operatorname{ord}_\infty (x^i y^j \, dx) = -2i - 5j - 3$.
3. $a^5 = 1$ olan bir $(a, 0)$ noktasında $y$ bir haritadır, $x \neq 0$'dır ve $dx = 2y \, dy/(5x^4)$'ün mertebesi $1$'dir. Demek ki $x^i y^j \, dx$'in mertebesi $j + 1$'dir ve $j \geq -1$ gerekir. Öteki afin noktalarda $i \geq 0$ için kutup yoktur. $\infty$'da $2i + 5j + 3 \leq 0$ gerekir. $j \geq 0$ için bu sağlanmaz, $j = -1$ için ise $i \leq 1$ der. Demek ki formlar $dx/y$ ve $x \, dx/y$'dir.
:::

::: solution exr:sdf-residue-algebra
1. $F = \sum a_n z^n$ ise $F' = \sum n a_n z^{n - 1}$'dir ve $z^{-1}$'in katsayısı $0 \cdot a_0 = 0$'dır. $n \neq -1$ için, $0$'da $z$'nin meromorf bir fonksiyonu olan $F = w^{n + 1}/(n + 1)$ ile $w^n \, dw = dF$'dir. Demek ki $z$ haritasında bu, rezidüsü $0$ olan $F'(z) \, dz$'dir.
2. $dw = (h + z h') \, dz$'dir, dolayısıyla $dw/w = dz/z + (h'/h) \, dz$ olur. İkinci terim $0$'da holomorftur, çünkü $h(0) \neq 0$'dır.
3. $\omega_0$, $p$'de holomorf olmak üzere $\omega = \sum_{n = -m}^{-1} c_n w^n \, dw + \omega_0$'dır. $z$ haritasında rezidü, sonlu sayıda rezidünün toplamıdır. Madde 1 ve 2 gereğince bu, $w$ haritasındaki rezidü olan $c_{-1} \cdot 1$'dir.
:::

::: solution exr:sdf-zeros-pencil
1. @ex:sdf-genus-two gereğince $dx/y$'nin hiçbir afin noktada sıfırı yoktur ve $x \, dx/y$'nin $\infty$'da sıfırı yoktur. Demek ki $x \, dx/y$'nin sıfırları $x$ fonksiyonunun sıfırlarıdır: $(0, i)$ ve $(0, -i)$'de basit sıfırlar.
2. $\infty$'da $x - a$ fonksiyonunun $2$ mertebeli bir kutbu, $dx/y$'nin çift katlı bir sıfırı vardır, dolayısıyla $\omega_a$'nın mertebesi $0$'dır. Afin noktalarda sıfırlar $x - a$'nın sıfırlarıdır. $a^5 \neq 1$ için bunlar $(a, \pm \sqrt{a^5 - 1})$'deki iki basit sıfırdır. $a^5 = 1$ için $y$, $(a, 0)$'da bir haritadır ve $x - a = y^2/(5a^4) + \cdots$'dır, dolayısıyla $(a, 0)$'da çift katlı tek bir sıfır vardır.
3. $\omega = (c_0 + c_1 x) \, dx/y$ olsun. Afin bir $p = (x_0, y_0)$ noktasında bu, ancak ve ancak $c_0 + c_1 x_0 = 0$ ise sıfır olur, dolayısıyla $\omega_{x_0}$'ın bir katıdır. $\infty$'da $dx/y$ sıfır olur, $x \, dx/y$ olmaz; dolayısıyla $\omega$ ancak ve ancak $c_1 = 0$ ise sıfır olur ve $dx/y$'nin bir katıdır.
:::

::: solution exr:sdf-pullback
$e = e_p$ olsun. $p$'de $z$ ve $F(p)$'de $w$ haritalarını $w = z^e$ olacak biçimde alın ve $c_k \neq 0$ olmak üzere $\omega = \sum_{n \geq k} c_n w^n \, dw$ olsun. O zaman
$$ F^* \omega = \sum_{n \geq k} e \, c_n \, z^{e(n + 1) - 1} \, dz . $$

1. İlk üs $e(k + 1) - 1$'dir. Yalnızca $\omega$'nın kutuplarının üzerindeki noktalar kutup olabilir. Bunların bir $q$ yığılma noktası olsaydı süreklilik gereğince $F(q)$, $\omega$'nın bir kutbu olurdu ve $q$, $F(q)$'nun üzerindeki lifin bir yığılma noktası olurdu. Oysa o lif ayrıktır. Demek ki $F^* \omega$ meromorf bir diferansiyeldir.
2. $e(n + 1) - 1$ üssü yalnızca $n = -1$ için $-1$'dir ve katsayı $e \, c_{-1}$'dir.
3. $F^* dz = n z^{n - 1} \, dz$'nin mertebesi $0$'da $n - 1$, $\infty$'da $-(n - 1) - 2 = -n - 1$'dir. İki noktada da $e = n$'dir. Formül $n(0 + 1) - 1 = n - 1$ ve $n(-2 + 1) - 1 = -n - 1$ verir.
:::

::: solution exr:sdf-imaginary-period
1. $x = -t$ ile $-h(-t) = (t + e_1)(t + e_2)(t + e_3)$ olur; bu, kökleri $-e_3 > -e_2 > -e_1$ olan bir kübiktir ve $t$, $[-e_3, \infty)$'u tarar. @eq:sdf-agm-period gereğince integral $\pi/M(\sqrt{-e_3 + e_1}, \sqrt{-e_3 + e_2})$'dir.
2. $T'(x) = c/(x - e_2)^2 > 0$'dır. $x \to -\infty$ için $T(x) \to e_2$'dir ve $T(e_3) = e_1$'dir. Sonra
$$ T - e_1 = \frac{(e_1 - e_2)(e_3 - x)}{x - e_2} , \quad T - e_2 = \frac{(e_1 - e_2)(e_3 - e_2)}{x - e_2} , \quad T - e_3 = \frac{(e_2 - e_3)(x - e_1)}{x - e_2} . $$
Çarpım $c^2 (x - e_1)(x - e_3)/(x - e_2)^3 = c^2 h(x)/(x - e_2)^4$'tür. Demek ki $T'(x) \, dx/\sqrt{-h(T(x))} = dx/\sqrt{-h(x)}$'tir ve iki integral eşittir.
3. $(e_2, e_1)$ üzerinde $h < 0$ ve $y = \pm i \sqrt{-h}$'dir. Doğru parçasının iki yükseltmesi $(e_2, 0)$ ve $(e_1, 0)$'da buluşur, dolayısıyla birlikte kapalı bir ilmek oluştururlar. Gidişte $dx/y = \mp i \, dx/\sqrt{-h}$'dir. Dönüşte hem $dx$ hem $y$ işaret değiştirir, dolayısıyla integral aynıdır. Periyot, madde 2'deki integralin $\mp 2i$ katıdır.
:::

::: solution exr:sdf-hurwitz-from-degree
1. @exr:sdf-pullback alıştırmasındaki formülü $X$'in noktaları üzerinden toplayın. $q \in Y$'nin lifi üzerinden toplam $\operatorname{ord}_q \omega \sum_{F(p) = q} e_p + \sum_{F(p) = q} (e_p - 1)$'dir ve @thm:brc-degree gereğince $\sum_{F(p) = q} e_p = n$'dir. Yalnızca sonlu sayıda terim $0$'dan farklıdır.
2. $f$, $Y$ üzerinde sabit olmayan bir meromorf fonksiyon ise $f \circ F$ de $X$ üzerinde öyledir, çünkü $F$ örtendir. $Y$ ve $X$ üzerinde @thm:sdf-degree gereğince $\deg \omega = 2h - 2$ ve $\deg (F^* \omega) = 2g - 2$'dir. Bunu madde 1'de yerine koyun.
:::

::: solution exr:sdf-fermat-forms
1. Burada $f = x^d + y^d - 1$'dir ve $dx/y^{d - 1} = d \, dx/f_y$'nin afin kısım üzerinde sıfırı yoktur. Demek ki $\omega_{a,b}$'nin oradaki sıfırları $x^a y^b$'nin sıfırlarıdır. $x = 0$ olduğu yerde $y^d = 1$'dir, dolayısıyla $f_y \neq 0$'dır, $x$ bir haritadır ve bu $d$ noktada mertebe $a$'dır. Aynı biçimde $y = 0$ olan $d$ noktada mertebe $b$'dir. Sonsuzdaki noktalar, $\eta^d = -1$ olmak üzere $(1 : \eta : 0)$'dır. @eq:sdf-plane-infinity eşitliğindeki haritada $G = 1 + s^d - t^d$ ve $G_s = d s^{d - 1} \neq 0$'dır, dolayısıyla $t$ bir haritadır. $P = x^a y^b$ için, noktada $s = \eta \neq 0$ olmak üzere, $Q = t^{d - 3 - a - b} s^b$'dir. Demek ki mertebe $d - 3 - a - b$'dir.
2. Toplam $d \, (a + b + d - 3 - a - b) = d(d - 3)$'tür ve $2g - 2 = (d - 1)(d - 2) - 2 = d^2 - 3d$'dir.
3. İki dönüşüm de $\mathbb{P}^2$'nin doğrusal dönüşümlerinden gelir, dolayısıyla $C$'nin otomorfizmalarıdır. Birincisi $\omega_{a,b}$'yi $\zeta^{a + 1} \omega_{a,b}$'ye, ikincisi $\zeta^{b - (d - 1)} \omega_{a,b} = \zeta^{b + 1} \omega_{a,b}$'ye geri çeker. @prop:sdf-star-conformal gereğince bir otomorfizma iç çarpımı korur. Demek ki $\langle \omega_{a,b}, \omega_{a',b'} \rangle$, kendisinin $\zeta^{a - a'}$ katına ve kendisinin $\zeta^{b - b'}$ katına eşittir. Üsler $-(d - 3)$ ile $d - 3$ arasındadır, dolayısıyla çarpanlar yalnızca $a = a'$ ve $b = b'$ için $1$'dir. Aksi hâlde iç çarpım $0$'dır.
:::

::: solution exr:sdf-single-pole
1. $f$ böyle bir fonksiyon olsun. O zaman $f \omega$'nın yalnız bir kutbu, $p$'de basit bir kutbu vardır ve $\operatorname{Res}_p (f \omega) \neq 0$'dır. Bu, @thm:sdf-residue-theorem ile çelişir.
2. @prop:sdf-hyperelliptic-differentials önermesinin ispatı gereğince afin bir noktada $dx/y$'nin mertebesi $0$'dır. $\infty$'un üzerindeki bir noktada, orada mertebesi $0$ olan $x^{g - 1} \, dx/y = -du/v$'yi alın.
3. @cor:brc-simple-pole gereğince böyle bir fonksiyon biholomorf bir $X \to \mathbb{P}^1$ dönüşümüdür. O zaman $X$'in cinsi $0$'dır; bu bir çelişkidir.
:::

::: solution exr:sdf-upper-bound
1. $\bar{\omega}$ kapalıdır, dolayısıyla $d(F \bar{\omega}) = dF \wedge \bar{\omega} = \omega \wedge \bar{\omega} + \bar{\eta} \wedge \bar{\omega}$'dır. Son terim $0$'dır, çünkü iki çarpanın da tipi $(0, 1)$'dir. Sınırı olmayan $X$ üzerinde Stokes teoremi gereğince $i \int_X \omega \wedge \bar{\omega} = 0$'dır, dolayısıyla $\omega = 0$'dır. Eşlenik eşitlik $\eta + \bar{\omega} = d\bar{F}$'dir ve aynı akıl yürütme $\eta = 0$ verir.
2. $\Omega(X)$ ve $\overline{\Omega(X)}$ içindeki formlar kapalıdır ve @prop:sdf-orthogonal gereğince toplam direkttir. Dönüşüm doğrusaldır. $\omega + \bar{\eta}$'nın bütün periyotları $0$ ise @thm:sdf-period-map gereğince bu form $dF$'dir ve madde 1 gereğince $0$'dır. $\operatorname{Hom}(\mathbb{Z}^{2g}, \mathbb{C})$ uzayının boyutu $2g$'dir. Eşlenik almak $\Omega(X)$'in bir tabanını $\overline{\Omega(X)}$'in bir tabanına gönderir, dolayısıyla $2 \dim \Omega(X) \leq 2g$'dir.
:::

::: solution exr:sdf-three-kinds
1. $\gamma_1$ ve $\gamma_2$, $X \setminus P$ içinde $p_0$'dan $p$'ye giden yollar olsun. İki integralin farkı, kapalı $\gamma_1 \gamma_2^{-1}$ yolu boyunca integral, yani kapalı $\omega$ formunun $X \setminus P$ üzerindeki bir periyodudur. $q$'nun çevresindeki küçük bir çember, @prop:sdf-residue-chart gereğince $2 \pi i \operatorname{Res}_q \omega$ verir.
2. $dx/y$ birinci türdendir (@exr:sdf-cubic). $x \, dx/y$ afin kısım üzerinde holomorftur. $\infty$'da, $\operatorname{ord} u = 2$ olmak üzere $-u^{-1} \, du/v$'dir, dolayısıyla çift katlı bir kutbu vardır. Bu biricik kutuptur, dolayısıyla rezidüsü $0$'dır ve diferansiyel ikinci türdendir. $dx/((x - 2) y)$'nin $(2, \sqrt{6})$ ve $(2, -\sqrt{6})$'da, rezidüleri $1/\sqrt{6}$ ve $-1/\sqrt{6}$ olan basit kutupları vardır. $\infty$'da $1/(x - 2)$ çarpanının çift katlı bir sıfırı vardır, dolayısıyla kutup yoktur. Bu, üçüncü türden bir diferansiyeldir.
3. Kutup merkezli bir haritada, $c_{-1} = 0$ olmak üzere, $\omega = \sum_{n \geq -m} c_n z^n \, dz$'dir. O zaman $\sum_{n \neq -1} c_n z^{n + 1}/(n + 1)$, disk üzerinde meromorf bir ilkeldir. Delinmiş diskte $\int \omega$'nın her dalının ondan farkı bir sabittir.
4. Riemann, noktaları ve, katsayılarının toplamı $0$ olan logaritmik terimlerle, sonsuzlukların biçimini, bir de $2g$ periyodun gerçek kısımlarını verilmiş kabul eder. İntegralin var olduğu ve bir sabit farkıyla belirlendiği sonucuna varır. Demek ki bir integral üzerindeki tek koşul rezidülerin toplamıdır. Bir fonksiyon, periyotlarının hepsi $0$ olan ikinci türden bir integraldir. Bu daha güçlü bir istektir ve @eq:sdf-pole-constraint bunun kutuplar için ne anlama geldiğini söyler. Bölüm 4, Riemann'ın Dirichlet ilkesinden aldığı varlığı ispatlar.
:::

::: solution exr:sdf-fermat-periods
1. $\gamma$ üzerinde $y = (1 - x^d)^{1/d}$'dir. $t = x^d$ ile $x^{r - 1} \, dx = \frac{1}{d} t^{r/d - 1} \, dt$ ve $y^{s - d} = (1 - t)^{s/d - 1}$ olur. Demek ki integral $\frac{1}{d} \int_0^1 t^{r/d - 1} (1 - t)^{s/d - 1} \, dt$'dir.
2. $\gamma$ yolu $(0, 1)$'den $(1, 0)$'a, $A \gamma$ yolu $(0, 1)$'den $(\zeta, 0)$'a, $B \gamma$ yolu $(0, \zeta)$'dan $(1, 0)$'a ve $A B \gamma$ yolu $(0, \zeta)$'dan $(\zeta, 0)$'a gider. $\partial \kappa$'da $(0, 1)$ noktasının katsayısı $-1 + 1$, $(1, 0)$'ınki $1 - 1$, $(\zeta, 0)$'ınki $-1 + 1$ ve $(0, \zeta)$'nınki $1 - 1$'dir.
3. $A^* \omega_{r,s} = \zeta^r \omega_{r,s}$ ve $B^* \omega_{r,s} = \zeta^{s - d} \omega_{r,s} = \zeta^s \omega_{r,s}$'dir. Demek ki $\kappa$ boyunca integral, $\gamma$ boyunca integralin $1 - \zeta^r - \zeta^s + \zeta^{r + s} = (1 - \zeta^r)(1 - \zeta^s)$ katıdır. $A^j B^k \kappa$ boyunca ayrıca $\zeta^{jr + ks}$ çarpanı gelir.
4. $d = 3$ için tek form $\omega_{1,1} = dx/y^2$'dir. $\zeta^{j + k}$ çarpanları $1, \zeta, \zeta^2$'dir ve bunlar $\mathbb{Z}[\zeta] = \mathbb{Z} + \mathbb{Z} \zeta$ grubunu üretir. $(1 - \zeta)^2 = - 3 \zeta$ olduğundan kafes $\frac{1}{3} (1 - \zeta)^2 B(\frac{1}{3}, \frac{1}{3}) \cdot \mathbb{Z}[\zeta] = B(\frac{1}{3}, \frac{1}{3}) \cdot \mathbb{Z}[\zeta]$'dır.
:::

::: solution exr:sdf-compute
1. $I = 2.62205755429212$. $\pi/a_n$'nin hataları $n = 1, 2, 3$ için yaklaşık $-1.9 \cdot 10^{-2}$, $-3.7 \cdot 10^{-5}$ ve $-1.3 \cdot 10^{-10}$'dur; $n = 4$ için değer çift duyarlıkta kesindir. Demek ki dört adım yeter, üç adım ise onuncu ondalığı bir birimle kaçırır.
2. $x = 1/\cos^2 s$ ile $dx = 2 x \tan s \, ds$ ve $x^3 - x = x (x - 1)(x + 1) = x \tan^2 s \, (x + 1)$ olur. Demek ki $dx/\sqrt{x^3 - x} = 2 \sqrt{x/(x + 1)} \, ds = 2 \, ds/\sqrt{1 + \cos^2 s}$'dir. Yamuk kuralının hatası $4$ adımla $7.8 \cdot 10^{-7}$, $8$ adımla $4.2 \cdot 10^{-13}$'tür; $16$ adımla geriye yalnızca yuvarlama hataları kalır. İntegrand çift fonksiyondur ve periyodu $\pi$'dir. Demek ki $[0, \pi/2]$ üzerindeki kural, adım sayısı iki katı olan, tam bir periyot üzerindeki kuralın yarısıdır. İntegrand gerçek eksenin çevresindeki bir şeritte holomorftur ve böyle periyodik fonksiyonlar için hata, adım sayısına göre geometrik olarak azalır.
3. Program $\pm 5.24411510858424$, yani $\pm 2I$ döndürür ve $y$ ilk değerine geri gelir. İlmeği $[-1, 0]$ doğru parçasına büzmek $2 \int_{-1}^0 dx/\sqrt{x^3 - x}$ verir ve $x \mapsto -1/x$ dönüşümü bunu $2I$'ya çevirir.
:::

::: solution exr:sdf-lean
Lemma, $0$'ın yarıçapı $1$ olan açık yuvarda bulunmasını gerektirir. $(z - 0)^{-1}$'in integrali `simp` ile $z^{-1}$'in integraline dönüşür.

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral

open Complex

example : (∮ z in C(0, 1), z⁻¹) = 2 * Real.pi * I := by
  have h : (0 : ℂ) ∈ Metric.ball (0 : ℂ) 1 := by simp
  simpa using circleIntegral.integral_sub_inv_of_mem_ball h
```
:::
