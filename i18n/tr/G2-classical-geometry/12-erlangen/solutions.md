---
title: Çözümler
source: content/G2-classical-geometry/12-erlangen/solutions.md
source_hash: "b65b378c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:erl-program
1. Hayır: $u \mapsto 2u$ benzerliği her uzunluğu iki katına çıkarır. Evet: afin dönüşümler bir doğru üzerindeki oranları korur (@prop:afg-ratio-kept), bu yüzden $AB$ doğru parçasının orta noktasını görüntüsünün orta noktasına götürürler.
2. Afin geometride evet: $(x, y) \mapsto (a x, b y)$ dönüşümü birim çemberi yarı eksenleri $a$ ve $b$ olan bir elipse götürür, bir öteleme ve bir dönme de onu yerine yerleştirir. Öklid geometrisinde, elips aynı yarıçaplı bir çember değilse hayır, çünkü bir izometri bir çemberi aynı yarıçaplı bir çembere götürür.
3. Açı toplamı, burada $3\pi/2$. $S^2$'nin izometrileri açıları korur (@thm:sph-isometries), bu yüzden açı toplamını da korurlar.
:::

::: answer chk:erl-hierarchy
1. Hayır. $[x : y : z] \mapsto [x : y : x + z]$ dönüşümü, $0$ yakınındaki haritada $(u, v) \mapsto (u, v) / (u + 1)$ olur. Bu dönüşüm $0$, $(1, 0)$ ve $(2, 0)$ noktalarını $0$, $(\tfrac12, 0)$ ve $(\tfrac23, 0)$ noktalarına götürür. $(1, 0)$ noktası ilk ikilinin orta noktasıdır ama $(\tfrac12, 0)$ görüntülerin orta noktası değildir.
2. $\mathrm{AGL}_2(\mathbb{R})$. Afin dönüşümler paralel doğruları korur, ama bir projektif dönüşüm $z = 0$ doğrusunu oynatabilir ve o zaman iki paralel doğru, haritada kesişen doğrulara gider.
3. Afin dönüşümler açıortayları korumaz, bu yüzden özellik afin değildir. Benzerlikler onu korur, ama onların üçgenler üzerindeki yörüngeleri açıları verilmiş üçgenlerin sınıflarıdır ve eşkenar üçgen yalnızca bir yörüngeyi doldurur.
:::

::: answer chk:erl-homogeneous
1. $Q$, $\mathrm{O}(2)$ içinde ve $p = (1, 2)$ olmak üzere $u \mapsto Q(u - p) + p$ dönüşümleri. $g(u) = u + p$ ötelemesiyle bu, $g\,\mathrm{O}(2)\,g^{-1}$ olur.
2. Evet, @cor:ipl-triangles gereğince. Hayır, çünkü izometriler uzaklıkları korur.
3. İspat, $a$ ve $b$, $A$ ve $B$'nin vektörleri olmak üzere $C = [a + b]$ yazar. Bir $[\lambda a + \mu b]$ noktası $\mu = 0$ ise $A$'ya, $\lambda = 0$ ise $B$'ye eşittir; bu yüzden iki katsayı da ancak $C$, $A$'dan ve $B$'den farklıysa $1$ yapılabilir.
:::

::: answer chk:erl-cayley-klein
1. Kiriş birinci eksendir, $a = -1$ ve $b = 1$'dir. Çapraz oran $(1)(0.4) / ((1)(1.6)) = \tfrac14$'tür, yani $d_K = \tfrac12 \log 4 = \log 2 \approx 0.693$'tür ve bu $\operatorname{artanh} 0.6$'ya eşittir.
2. Evet. Bu dönüşüm $\operatorname{diag}(-1, -1, 1) = R_\pi$'den gelir, çünkü $[-x_1 : -x_2 : x_3]$'ün haritadaki noktası $-u$'dur.
3. $(1, 0, 0)$ ve $(1, 1, 0) / \sqrt{2}$ birim vektörlerinin standart iç çarpımı $1/\sqrt{2}$'dir, yani $\theta = \pi/4$'tür. Çapraz oran $e^{\mp i\pi/2} = \mp i$'dir.
:::

::: answer chk:erl-three-reflections
1. $|v|^2 = 2$, yani $r_v = I - v v^{\mathsf T}$'dir ve satırları $(0, -1, 0)$, $(-1, 0, 0)$ ve $(0, 0, 1)$'dir. İlk iki koordinatın yerini değiştirir.
2. Hayır. $\langle v, v \rangle = 1 - 1 = 0$, yani $v$ izotroptur ve formül $0$'a bölür.
3. $\mathrm{E}^2$ içinde doğru $u_1 - \tfrac12 = 0$'dır. $\mathbf{H}^2$ içinde $m_1 \cdot x = 0$ düzlemi $\sinh 1 \, x_1 = (\cosh 1 - 1) x_3$'tür ve haritayı $u_1 = (\cosh 1 - 1) / \sinh 1 = \tanh \tfrac12$ doğrusunda keser.
:::

::: answer chk:erl-beyond
1. Keskinlik akıl yürütmesi gereğince beş. Özdeşlik hiç yansıma gerektirmez: boş çarpımdır.
2. $B(v, v) = 1$, yani $r_v(x) = x - 2 x_1 (1, 0) = (-x_1, x_2)$'dir. O zaman $B(r_v x, r_v y) = (-x_1)(-y_1) - x_2 y_2 = B(x, y)$ olur.
3. $S^3$, $\mathrm{E}^3$ ve $\mathbf{H}^3$.
:::

::: answer chk:erl-compute
1. Matrisin satırları $(1, 0, 0)$, $(0, 1, 2)$ ve $(0, 0, 1)$'dir, yani $w = (0, 2, 1)$ ve $m_1 = (0, 2, -2)$, yani $u_2 = 1$ doğrusudur. O zaman $r_{m_1} A$, $u \mapsto (u_1, -u_2)$ yansımasıdır ve Adım 4, $(0, 1, 0)$'ı, yani $u_2 = 0$ doğrusunu ekler. Aralarındaki uzaklık $1$ olan paralel doğrulara göre iki yansıma.
2. İlk adım $f(e_n)$'yi $e_n$'ye geri götürür. $e_n$ zaman benzeriyse @thm:hyb-reverse-cauchy-schwarz teoremi $f(e_n) - e_n$'yi anizotrop yapar ve bundan sonra $e_n^{\perp}$ üzerindeki form belirli olur. Belirsiz bir uzayda önce uzay benzeri bir $e_n$ gelseydi, $f(e_n) - e_n$ sıfırdan farklı bir izotrop vektör olabilirdi ve böyle bir vektörün yansıması yoktur.
3. Burada $d = (\tfrac12, 0)$, yani $\tfrac14 s^2 - 1 = 0$ ve $a = -2$, $b = 2$'dir. Çapraz oran $(0 + 2)(1 - 2) / ((0 - 2)(1 + 2)) = \tfrac13$'tür ve uzaklık $\tfrac12 \log 3$'tür.
:::

## Alıştırmalar

::: solution exr:erl-stabilizer-euclidean
$u \mapsto Q u + t$ dönüşümü $t = p - Q p$ ise $p$'yi sabit tutar, yani sabitleyen, $Q$, $\mathrm{O}(2)$ içinde olmak üzere $u \mapsto Q(u - p) + p$ dönüşümlerinin kümesidir. $\{(1, 0), (-1, 0)\}$ kümesini kendi üzerine götüren bir izometri, iki noktanın $0$ orta noktasını görüntülerin orta noktasına, yani yine $0$'a götürür. Yani $t = 0$ ve $Q e_1 = \pm e_1$ olur. O zaman $Q e_2 = \pm e_2$ olur ve dört dönüşüm vardır: $I$, $-I$, $\operatorname{diag}(1, -1)$ ve $\operatorname{diag}(-1, 1)$.
:::

::: solution exr:erl-affine-triangles
Dönüşüm, $t = (1, 1)$ ve $M$'nin sütunları $(2, 1)$ ve $(1, 3)$ olmak üzere $u \mapsto M u + t$'dir. $(0, 0)$'daki $(1, 0)$ ile $(0, 1)$ arasındaki dik açı, $(1, 1)$'deki $(2, 1)$ ile $(1, 3)$ arasındaki açıya gider. Bunların standart iç çarpımı $5$'tir, yani kosinüs $5 / (\sqrt 5 \sqrt{10}) = 1/\sqrt 2$ ve açı $\pi/4$'tür.
:::

::: solution exr:erl-klein-half
$P = 0$ ve $Q = (\tfrac12, 0)$ için çapraz oran $(1)(\tfrac12) / ((1)(\tfrac32)) = \tfrac13$ ve $d_K = \tfrac12 \log 3 \approx 0.549$'dur. $(-\tfrac12, 0)$ ve $(\tfrac12, 0)$ için çapraz oran $(\tfrac12)(\tfrac12) / ((\tfrac32)(\tfrac32)) = \tfrac19$ ve $d_K = \log 3 \approx 1.099$'dur. İkinci değer birincinin iki katıdır: $0$ noktası iki noktanın arasında ve her birine $\tfrac12 \log 3$ uzaklıktadır, uzaklıklar da bir doğru boyunca toplanır.
:::

::: solution exr:erl-klein-to-poincare
$s = \sqrt{1 - |u|^2}$ olsun. O zaman $\kappa^{-1}(u) = (u_1, u_2, 1) / s$ olur ve şu eşitlik geçerlidir:
$$\sigma(\kappa^{-1}(u)) = \frac{u / s}{1 + 1/s} = \frac{u}{s + 1}.$$
$u = (\tfrac12, 0)$ için $s = \sqrt{3}/2$'dir ve görüntü $(1 / (2 + \sqrt 3), 0) = (2 - \sqrt 3, 0) \approx (0.268, 0)$'dır. $|u| < 1$ için $s + 1 > 1$ olduğundan, $u \ne 0$'ın görüntüsü aynı ışın üzerinde, $0$'a daha yakındır, $0$ da $0$'a gider. $|u| \to 1$ iken $s \to 0$ olur ve görüntü $u$'ya yakınsar, yani iki diskin uçları aynıdır.
:::

::: solution exr:erl-elliptic-distance
$(1, 0, 1) / \sqrt 2$ ve $(0, 1, 1) / \sqrt 2$ birim vektörlerinin standart iç çarpımı $\tfrac12$'dir, yani $\theta = \pi/3$'tür. $x = (1, 0, 1)$ ve $y = (0, 1, 1)$ ile doğrunun noktaları $[x + \mu y] = [1 : \mu : 1 + \mu]$ ve $\mu = \infty$ için $[y]$'dir. Böyle bir nokta ancak ve ancak $1 + \mu^2 + (1 + \mu)^2 = 2(\mu^2 + \mu + 1) = 0$, yani $\mu = \omega = e^{2\pi i/3}$ ya da $\mu = \bar\omega$ ise konik üzerindedir. Yani $A = [1 : \omega : 1 + \omega]$ ve $B = [1 : \bar\omega : 1 + \bar\omega]$'dır. $p = 0$ ve $q = \infty$ ile $q$'lu çarpanlar düşer ve $(A, B; P, Q) = (0 - \omega) / (0 - \bar\omega) = \omega^2 = e^{-2\pi i/3}$ olur. Argümanının mutlak değerinin yarısı $\pi/3 = \theta$'dır.
:::

::: solution exr:erl-affine-from-euclidean
Afin dönüşümler doğruları, paralelliği ve orta noktaları korur ve bütün alanları aynı $|\det M|$ çarpanıyla çarpar, bu yüzden alan oranları afin değişmezlerdir. Bir $ABCD$ paralelkenarında $C = B + D - A$'dır ve bir afin dönüşüm bu bağıntıyı korur. @thm:afg-maps-basis gereğince bir afin dönüşüm $A$, $B$, $D$'yi $(0, 0)$, $(1, 0)$, $(0, 1)$'e, dolayısıyla paralelkenarı birim kareye götürür. Birim karenin köşegenleri, ikisinin de orta noktası olan $(\tfrac12, \tfrac12)$'de kesişir, bu yüzden @prop:erl-transfer gereğince bu bütün paralelkenarlar için geçerlidir. İkinci olgu için alanı $\tfrac12$ olan $(0, 0)$, $(1, 0)$, $(0, 1)$ üçgenini alın. $(\tfrac12, 0)$, $(\tfrac12, \tfrac12)$ ve $(0, \tfrac12)$ orta noktaları alanı $\tfrac18$ olan bir üçgen belirler ve oran $\tfrac14$'tür.
:::

::: solution exr:erl-sphere-quotient
$w$, $S^2$ içinde olsun. $w$'ye dik bir $u$ birim vektörü seçin ve $v = w \times u$ olsun. Sütunları $u$, $v$, $w$ olan matris determinantı $1$ olan bir ortogonal matristir ve $e_3$'ü $w$'ye götürür. $\mathrm{SO}(3)$'ün $e_3$'ü sabit tutan bir matrisi, @ex:erl-three-quotients örneğindeki gibi $\operatorname{diag}(Q, 1)$'dir ve $\det Q = 1$'dir, yani $Q = R_\theta$'dır. @thm:erl-homogeneous gereğince $S^2 = \mathrm{SO}(3) / \mathrm{SO}(2)$ olur. Satırları $(0, 0, 1)$, $(0, 1, 0)$ ve $(-1, 0, 0)$ olan, $e_2$ etrafında $\pi/2$ kadar $g$ dönmesi $e_3$'ü $e_1$'e götürür. O zaman $g \operatorname{diag}(R_\theta, 1) g^{-1}$, $e_1$'i sabit tutar ve satırları $(1, 0, 0)$, $(0, \cos \theta, -\sin \theta)$ ve $(0, \sin \theta, \cos \theta)$'dır: birinci eksen etrafındaki dönmeler.
:::

::: solution exr:erl-form-reflection-example
Formun matrisi $G = \operatorname{diag}(1, -1)$'dir, yani $w = G v = (2, -1)$ ve $q = 3$'tür. O zaman $r_v = I - \tfrac23 v w^{\mathsf T}$'nin satırları $(-\tfrac53, \tfrac43)$ ve $(-\tfrac43, \tfrac53)$'tür. Bu matris $(1, 2)$'yi $(-\tfrac53 + \tfrac83, -\tfrac43 + \tfrac{10}{3}) = (1, 2)$'ye, $v$'yi $(-2, -1)$'e götürür. $B$'yi koruduğu için hiperbolü korur, ama $(1, 0)$'ı öteki kolun bir noktası olan $(-\tfrac53, -\tfrac43)$'e götürür. Yani $r_v$ iki kolun yerini değiştirir.
:::

::: solution exr:erl-compute-decompose
Kayan yansımanın matrisinin satırları $(1, 0, 2)$, $(0, -1, 0)$, $(0, 0, 1)$'dir. Decompose, $0$ ile $(2, 0)$'ın orta dikmesi olan $u_1 = 1$ doğrusunu, yani $m_1 = (2, 0, -2)$'yi verir. O zaman $r_{m_1} A$, $\pi$ kadar dönme olan $u \mapsto -u$'dur ve Adım 5, $(-1, 0, 0)$ ve $(0, 1, 0)$'ı, yani $u_1 = 0$ ve $u_2 = 0$ doğrularını ekler. Bir kayan yansıma hiçbir noktayı sabit tutmaz ve yönü ters çevirir, bu yüzden üç yansıma gerektirir. $B_1 R_{\pi/2}$ için $w = (\sinh 1, 0, \cosh 1)$ ve $m_1 = (1.1752, 0, -0.5431)$, yani $u_1 = \tanh \tfrac12$ kirişidir. O zaman $r_{m_1} B_1$, $x_1 = 0$ doğrusuna göre yansımadır, bu yüzden $r_{m_1} A$'nın bloğunun satırları $(0, 1)$ ve $(1, 0)$'dır; bu, $\pi/4$ açısındaki doğruya göre yansımadır. Adım 4, $(-0.7071, 0.7071, 0)$'ı ekler. İki yansıma: $A$, izi $\cosh 1 < 3$ olan, bir nokta etrafında bir dönmedir. İki durumda da yansımaların çarpımı $A$ ile $10^{-15}$ duyarlılıkla uyuşur.
:::

::: solution exr:erl-three-reflections-axis
$\delta = \det A = \pm 1$ olsun. $A A^{\mathsf T} = I$ ve $\delta^2 = 1$ olduğundan şu eşitlik geçerlidir:
$$A - \delta I = A (I - \delta A^{\mathsf T}) = -\delta A (A^{\mathsf T} - \delta I).$$
Determinantları alın: $\det(A - \delta I) = (-\delta)^3 \delta \det(A - \delta I) = -\det(A - \delta I)$, yani bu determinant $0$'dır. $A u = \delta u$ olan bir $u$ birim vektörü alın. $\delta = 1$ ise $A$, $u$'yu sabit tutar ve $u^{\perp}$ düzlemini korur; orada bir dönmedir. Bir düzlemin dönmesi, düzlemin doğrularına göre iki yansımanın çarpımıdır ve $x$, $u^{\perp}$ içinde olmak üzere $r_x$ yansımaları $u$'yu sabit tutar, bu yüzden $A$ iki yansımanın çarpımıdır. $\delta = -1$ ise $r_u A$, $u$'yu sabit tutar ve determinantı $1$'dir, bu yüzden iki yansımanın, $A$ da üç yansımanın çarpımıdır.
:::

::: solution exr:erl-cd-sharp
$\theta$, $2\pi$'nin katı değilse $\mathbb{R}^2$'nin $R_\theta$ dönmesi yalnızca $0$'ı sabit tutar, bu yüzden $\operatorname{diag}(R_\theta, R_\varphi)$ de yalnızca $0$'ı sabit tutar. $k$ yansımanın çarpımı $k$ hiperdüzlemin, boyutu en az $4 - k$ olan kesişimini sabit tutar. Yani $k \ge 4$'tür. Tersine, birinci düzlemde $R_\theta = S_{\theta/2} S_0$, ikinci düzlemde $R_\varphi = S_{\varphi/2} S_0$'dır ve $\mathbb{R}^4$'ün $(-\sin \tfrac{\theta}{2}, \cos \tfrac{\theta}{2}, 0, 0)$, $(0, 1, 0, 0)$, $(0, 0, -\sin \tfrac{\varphi}{2}, \cos \tfrac{\varphi}{2})$ ve $(0, 0, 0, 1)$ vektörlerine göre dört yansıması bu dönmeyi verir.
:::

::: solution exr:erl-klein-perpendicular
$m$ ve $n$ birim normaller olsun. Doğrular kesiştiği için $|\langle m, n \rangle| < 1$'dir ve @prop:hyb-two-reflections gereğince $\theta$ açısı için $\cos \theta = |\langle m, n \rangle|$ olur. Yani açı ancak ve ancak $\langle m, n \rangle = 0$ ise diktir. $\kappa(L_n)$'yi içeren $\mathbb{RP}^2$ doğrusu $\langle x, n \rangle = 0$ olan $[x]$'lerin kümesidir (@thm:erl-klein-isometric ispatı), bu yüzden ancak ve ancak $\langle m, n \rangle = 0$ ise $[m]$'den geçer. $C$ koniğinin matrisi $J$'dir ve $[m]$'nin kutup doğrusu $m^{\mathsf T} J x = \langle x, m \rangle = 0$ olan $[x]$'lerin kümesi, yani $\kappa(L_m)$'nin doğrusudur. Yani $[m]$ onun kutbudur. $u_1 = \tfrac12$ kirişi $x_1 - \tfrac12 x_3 = 0$ doğrusu üzerindedir, yani $m = (1, 0, \tfrac12)$ ve kutup haritanın $(2, 0)$ noktasıdır. $(\tfrac12, \tfrac{\sqrt 3}{2})$ ucundaki $\tfrac12 u_1 + \tfrac{\sqrt 3}{2} u_2 = 1$ teğeti $(2, 0)$'dan geçer, simetri gereği öteki teğet de geçer.
:::

::: solution exr:erl-degenerate
$v$ vektörü ancak ve ancak $v' = (v_1, v_2) \ne 0$ ise anizotroptur. $B(e_3, v) = 0$ olduğundan $r_v(e_3) = e_3$'tür. $x = (x', x_3)$ için şu eşitlik geçerlidir:
$$r_v(x) = x - \frac{2\, x' \cdot v'}{|v'|^2} v,$$
ve bunun ilk iki koordinatı, $H$, $\mathbb{R}^2$'nin $v'$'ye göre yansıması olmak üzere $H x'$, son koordinatı da $c = -2 v_3 v' / |v'|^2$ olmak üzere $x_3 + c \cdot x'$'dür. Yani yansımaların her çarpımı $e_3$'ü sabit tutar. $(x', x_3) \mapsto (x', 2 x_3)$ dönüşümü $B$'yi korur ve $e_3$'ü $2 e_3$'e götürür, bu yüzden yansımaların bir çarpımı değildir.
:::

::: solution exr:erl-principal-group
Bir hareketin ardından uygulanan bir $u \mapsto k u$ homotetisi bir benzerliktir ve her benzerlik bu biçimdedir (@prop:ipl-similarity-form). Yansımalar $\mathrm{E}(2)$ içindedir, bu yüzden üç tür dönüşümün ürettiği grup $\mathrm{Sim}(2)$'dir. Bir $u \mapsto k Q u + b$ benzerliği ancak ve ancak $b = 0$ ise $0$'ı sabit tutar. Benzerlikler açıları korur, bu yüzden “üçgenin bir dik açısı vardır” özelliği geometriktir. $u \mapsto 2u$ dönüşümü $AB$'nin uzunluğunu iki katına çıkarır, bu yüzden “uzunluk $1$'dir” özelliği geometrik değildir.
:::

::: solution exr:erl-laguerre
$z = 0$ doğrusu üzerinde $[1 : t : 0]$ noktasının $t$ koordinatını kullanın. O zaman $I$, $\bar I$, $L_\alpha$, $L_\beta$ için $t = i$, $-i$, $\tan \alpha$, $\tan \beta$ olur ($\cos \alpha = 0$ ise önce iki doğruyu da döndürün, bu hiçbir şeyi değiştirmez). $\tan \alpha - i = -i e^{i\alpha} / \cos \alpha$ ve $\tan \alpha + i = i e^{-i\alpha} / \cos \alpha$ olduğundan @lem:pmap-cross-ratio-coordinates şunu verir:
$$(I, \bar I; L_\alpha, L_\beta) = \frac{(\tan \alpha - i)(\tan \beta + i)}{(\tan \alpha + i)(\tan \beta - i)} = \frac{(-i e^{i\alpha})(i e^{-i\beta})}{(i e^{-i\alpha})(-i e^{i\beta})} = e^{2i(\alpha - \beta)}.$$
Yani, $\pi$'nin katları dışında, $\beta - \alpha = \pm \tfrac{1}{2i} \log (I, \bar I; L_\alpha, L_\beta)$ olur. Benzerlikler $\{I, \bar I\}$ ikilisini kendi üzerine götürür; açıları korumalarının nedeni budur.
:::

::: solution exr:erl-transfer-conic
Koniğin $x \ne 0$ olan bir $[x : y : z]$ noktası, $t = y / x$ ile $[1 : t : t^2]$'dir. $x = 0$ ise $y = 0$'dır ve nokta $[0 : 0 : 1]$'dir. Yani $\nu$ örtendir ve $t$ noktadan okunabildiği için bire birdir. $t \ne -d/c$ için şu eşitlik geçerlidir:
$$\nu(g(t)) = [(c t + d)^2 : (a t + b)(c t + d) : (a t + b)^2].$$
Açın: satırları $(d^2, 2cd, c^2)$, $(bd, ad + bc, ac)$ ve $(b^2, 2ab, a^2)$ olan $M$ matrisi $\nu(g(t)) = [M (1, t, t^2)^{\mathsf T}]$ verir ve formül $t = -d/c$ ve $t = \infty$ için de geçerlidir. Determinantı $(ad - bc)^3 \ne 0$'dır. Yani $f_M$ koniği kendi üzerine götürür ve onun üzerinde, $g$'nin $\mathbb{RP}^1$ üzerinde etki ettiği gibi etki eder; $\nu$ da $\mathbb{RP}^1$ üzerindeki çapraz oranları koniğin dört noktasının bir değişmezine taşır.
:::

::: solution exr:erl-product-geometry
$\mathrm{O}(3)$, $S^2$ üzerinde, ötelemeler de $\mathbb{R}$ üzerinde geçişli etki eder, bu yüzden $G$, $X$ üzerinde geçişli etki eder. $(A, h)$ ikilisi ancak ve ancak $A e_3 = e_3$ ve $h(0) = 0$ ise $(e_3, 0)$'ı sabit tutar. Yani $H = \mathrm{O}(2) \times \{s \mapsto \pm s\}$'dir ve @thm:erl-homogeneous gereğince $X = G / H$ olur. $(e_3, 0)$'da $H$'nin bir $(\operatorname{diag}(Q, 1), \pm 1)$ elemanı, $\xi$, $S^2$'ye teğet ve $\tau$, $\mathbb{R}$ boyunca olmak üzere bir $(\xi, \tau)$ doğrultusu üzerinde $(Q \xi, \pm \tau)$ olarak etki eder. Yani $(0, \tau)$, yine $\mathbb{R}$ boyunca olan $(0, \pm \tau)$'ya gider. $S^3$, $\mathrm{E}^3$ ve $\mathbf{H}^3$ içinde sabitleyen bir noktadaki doğrultular üzerinde geçişli etki eder, $S^2 \times \mathbb{R}$ içinde etmez.
:::
