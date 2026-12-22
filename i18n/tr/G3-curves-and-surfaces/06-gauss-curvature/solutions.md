---
title: Çözümler
source: content/G3-curves-and-surfaces/06-gauss-curvature/solutions.md
source_hash: "4878a902"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gcv-definitions
1. $K = 3 \cdot (-1) = -3$ ve $H = (3 - 1)/2 = 1$. Ters normal iki asli eğriliğin de işaretini değiştirir, bu yüzden yine $K = -3$ olur ve $H = -1$ olur.
2. @eq:gcv-principal-from-kh ile $k_{1,2} = -2 \pm \sqrt{4 - 4} = -2$. Yani $k_1 = k_2$, nokta bir göbek noktasıdır ve $W_{\mathbf{p}} = -2I$.
:::

::: answer chk:gcv-graphs
1. $h$'nin gradyanı orijinde $\mathbf{0}$'dır ve Hesse matrisinin satırları $(2, 1)$ ve $(1, 4)$'tür. @prop:gcv-graph ile $K = 8 - 1 = 7$ ve $H = (2 + 4)/2 = 3$. $K > 0$ ve $H > 0$ olduğundan, @thm:gcv-local-shape ile grafik orijin yakınında teğet düzlemi $z = 0$'ın üstünde, yukarı doğru normalin tarafında kalır.
2. $(\cos x\sin y, \ \sin x\cos y)$ gradyanı iki noktada da $\mathbf{0}$'dır. $(\pi/2, \pi/2)$ noktasında Hesse matrisi $-I$'dır, yani $K = 1$ ve grafiğin orada bir tepesi vardır. $(0, 0)$ noktasında satırlar $(0, 1)$ ve $(1, 0)$'dır, yani $K = -1$ ve grafiğin orada bir eyeri vardır.
:::

::: answer chk:gcv-revolution
1. Kalotta $v_0 \le v \le \pi/2$ için $\varphi(v) = \cos v$ olur. @eq:gcv-revolution-total ile toplam eğriliği $-2\pi\big(-\sin(\pi/2) + \sin v_0\big) = 2\pi(1 - \sin v_0)$ olur. $K = 1$ olduğundan bu, @ex:ffm-cap içindeki alanıdır.
2. $x \mapsto 0.5x/(1.2 + 0.5x)$ fonksiyonu artandır, bu yüzden $K$ en büyük değerini $\sin s = 1$ olduğu yerde, yani $s = \pi/2$ için şişkinliğin en geniş çemberinde alır. Orada $K = 0.5/1.7 \approx 0.294$.
:::

::: answer chk:gcv-area-ratio
1. Yarıçapı $2$ olan kürenin $K = 1/4$'tür. @thm:gcv-area-ratio ve @lem:gcv-normal-cross ile Gauss görüntüsünün alanı $\iint K\,dA = 0.1/4 = 0.025$ olur.
2. @prop:gcv-torus-total ispatına göre toplam eğrilik $\int_0^{2\pi}\!\int_0^{\pi/2}\cos v\,dv\,du = 2\pi$'dir. $\mathbf{x}(u, v)$ noktasındaki dış normal $(\cos v\cos u, \ \cos v\sin u, \ \sin v)$'dir. $0 \le v \le \pi/2$ için bu noktalar $S^2$'nin üst yarısını bir kez doldurur ve alanı $2\pi$'dir.
:::

::: answer chk:gcv-compact
1. En uzak noktalar $(\pm a, 0, 0)$'dır ve $r = a$'dır. @thm:gcv-compact-elliptic ile $K \ge 1/a^2$ bulunur. Formül $K = a^2/(b^2c^2)$ verir ve $a^4 > b^2c^2$ olduğundan $a^2/(b^2c^2) \ge 1/a^2$'dir.
2. En uzak noktalar dış ekvatorun, yani $v = 0$ çemberinin noktalarıdır ve $r = A + R$'dir. Orada @eq:gcv-torus $K = 1/(R(A + R))$ verir ve $R < A + R$ olduğundan bu değer $1/(A + R)^2$'den büyüktür.
:::

::: answer chk:gcv-parallel
1. Silindirde $k_1 = -1/r$ ve $k_2 = 0$'dır, yani $K = 0$ ve $H = -1/(2r)$. @eq:gcv-parallel ile $K^t = 0$ ve $t > -r$ için $H^t = H/(1 - 2Ht) = -1/(2(r + t))$ olur. Paralel yüzey, aynı eksen üzerinde yarıçapı $r + t$ olan silindirdir.
2. $\iint H\,dA = -4\pi r$ ve $\iint K\,dA = 4\pi$ ile @eq:gcv-steiner-volume $V(t) = 4\pi r^2t + 4\pi rt^2 + \frac{4\pi}{3}t^3 = \frac{4\pi}{3}\big((r + t)^3 - r^3\big)$ verir. Kürenin normal doğruları kürenin dışında kesişmediğinden bu, her $t > 0$ için kabuğun hacmidir.
:::

::: answer chk:gcv-discrete
1. Her köşede dört eşkenar üçgen buluşur, bu yüzden $D_i = 2\pi - 4\pi/3 = 2\pi/3$. Altı köşe üzerinden toplam $4\pi$ olur.
2. Merkezdeki altı açının her biri $\pi/3$'tür, bu yüzden $D_i = 0$. Üçgenlerin bütün açıları $\pi/3$'tür, dolayısıyla her ayrıtın ağırlığı $\frac12(\cot\frac\pi3 + \cot\frac\pi3) = 1/\sqrt3$'tür. Sonra $\mathbf{L}_i = \frac{1}{\sqrt3}\sum_j(\mathbf{x}_j - \mathbf{x}_i)$ olur ve düzgün altıgenin altı dış köşesinin ortalaması merkez $\mathbf{x}_i$ olduğundan bu $\mathbf{0}$'dır.
:::

## Alıştırmalar

::: solution exr:gcv-ellipsoid-vertices
1. $h = c\sqrt{1 - s}$ yazın, burada $s = x^2/a^2 + y^2/b^2$. Orijinde $h_x = h_y = 0$, $h_{xx} = -c/a^2$, $h_{yy} = -c/b^2$ ve $h_{xy} = 0$.
2. Yukarı doğru normal, $(0, 0, c)$ noktasında dış normaldir. @prop:gcv-graph ile $K = c^2/(a^2b^2)$ ve $H = -\frac{c}{2}\big(\frac{1}{a^2} + \frac{1}{b^2}\big)$. $z \mapsto -z$ yansıması elipsoidi kendisine ve dış normalleri dış normallere götürür, bu yüzden $(0, 0, -c)$ noktası aynı değerlere sahiptir. Eksenler değiştirilerek aynı argüman uygulanınca $(\pm a, 0, 0)$ için $K = a^2/(b^2c^2)$ ve $H = -\frac{a}{2}\big(\frac{1}{b^2} + \frac{1}{c^2}\big)$, $(0, \pm b, 0)$ için $K = b^2/(a^2c^2)$ ve $H = -\frac{b}{2}\big(\frac{1}{a^2} + \frac{1}{c^2}\big)$ bulunur.
:::

::: solution exr:gcv-hyperbolic-paraboloid
1. Burada $h_x = y$, $h_y = x$, $h_{xx} = h_{yy} = 0$ ve $h_{xy} = 1$, ayrıca $w^2 = 1 + x^2 + y^2$. @eq:gcv-graph ile $K = -1/w^4$ ve $H = -2xy/(2w^3) = -xy/w^3$.
2. $\lvert K \rvert = 1/(1 + x^2 + y^2)^2$ orijinde en büyüktür ve orada $1$'dir, $x^2 + y^2 \to \infty$ iken $0$'a yakınsar. Orijinden uzakta yüzey asimptotik doğrularına yakındır.
:::

::: solution exr:gcv-cylinder-mean
1. $\mathbf{x}_u = (-r\sin u, r\cos u, 0)$ ve $\mathbf{x}_v = (0, 0, 1)$, yani $E = r^2$, $F = 0$, $G = 1$ ve harita normali $(\cos u, \sin u, 0)$ dışa bakar. $\mathbf{x}_{uu} = (-r\cos u, -r\sin u, 0)$ ve $\mathbf{x}_{uv} = \mathbf{x}_{vv} = \mathbf{0}$ ile $e = -r$, $f = g = 0$ bulunur. @eq:gcv-formulas ile $K = 0$ ve $H = -r/(2r^2) = -1/(2r)$.
2. $D = \sqrt{a^2\sin^2 u + b^2\cos^2 u}$ olsun. O zaman $\mathbf{x}_u \times \mathbf{x}_v = (b\cos u, a\sin u, 0)$ vektörünün uzunluğu $D$'dir, $E = D^2$, $F = 0$, $G = 1$ ve $e = \langle (-a\cos u, -b\sin u, 0), \mathbf{N} \rangle = -ab/D$, $f = g = 0$. Yani $K = 0$ ve $H = e/(2E) = -ab/(2D^3)$. $(a\cos u, b\sin u)$ elipsinin eğriliği $ab/D^3$'tür, bu yüzden $H$, çemberde olduğu gibi kesitin eğriliğinin yarısının eksisidir.
:::

::: solution exr:gcv-catenoid-helicoid
1. $\mathbf{x}_u \times \mathbf{x}_v = \cosh v\,(\cos u, \sin u, -\sinh v)$, yani $\mathbf{N} = (\cos u, \sin u, -\sinh v)/\cosh v$. $\mathbf{x}_{uu} = (-\cosh v\cos u, -\cosh v\sin u, 0)$, $\mathbf{x}_{uv} = (-\sinh v\sin u, \sinh v\cos u, 0)$ ve $\mathbf{x}_{vv} = (\cosh v\cos u, \cosh v\sin u, 0)$ ile $e = -1$, $f = 0$, $g = 1$ elde ederiz. $E = G = \cosh^2 v$ ve $F = 0$ ile @eq:gcv-formulas $K = -1/\cosh^4 v$ ve $H = (-\cosh^2 v + \cosh^2 v)/(2\cosh^4 v) = 0$ verir.
2. $\mathbf{y}_u = (-w\sin u, w\cos u, 1)$ ve $\mathbf{y}_w = (\cos u, \sin u, 0)$ ile $E = 1 + w^2$, $F = 0$, $G = 1$ ve $\mathbf{y}_u \times \mathbf{y}_w = (-\sin u, \cos u, -w)$ bulunur. Sonra $e = 0$, $f = 1/\sqrt{1 + w^2}$ ve $g = 0$. Yani $K = -f^2/(EG) = -1/(1 + w^2)^2$ ve $H = (eG - 2fF + gE)/(2EG) = 0$.
3. $w = \sinh v$ için $1 + w^2 = \cosh^2 v$, bu yüzden helikoidin $\mathbf{y}(u, \sinh v)$ noktasındaki $K = -1/\cosh^4 v$ değeri, katenoidin $\mathbf{x}(u, v)$ noktasındaki değeridir. İki yüzey @prop:ffm-helicoid-catenoid ile yerel olarak izometriktir, ama katenoit bir dönel yüzeydir ve helikoit regle bir yüzeydir. Bölüm 7, yerel bir izometrinin $K$'yi koruduğunu ispatlar.
:::

::: solution exr:gcv-level-set
1. $S$ üzerinde $\mathbf{p}$ yakınında $F(x, y, h(x, y)) = c$. $x$'e göre türev $F_x + F_zh_x = 0$'dır ve $\mathbf{p}$'de $F_x = 0$ olduğundan $h_x = 0$; aynı biçimde $h_y = 0$. $x$'e göre ikinci türev $F_{xx} + 2F_{xz}h_x + F_{zz}h_x^2 + F_zh_{xx} = 0$'dır, bu yüzden $\mathbf{p}$'de $h_{xx} = -F_{xx}/F_z$. Karışık türev ve $y$'ye göre türev de aynı biçimdedir.
2. Kritik noktada @prop:gcv-graph ile $K = h_{xx}h_{yy} - h_{xy}^2 = (F_{xx}F_{yy} - F_{xy}^2)/F_z^2$. Formülün sağ tarafı, ek matrisin $(3, 3)$ elemanı olan $F_{xx}F_{yy} - F_{xy}^2$'nin $F_z^2$ katının $F_z^4$'e bölümüdür. Yani ikisi eşittir. Bir $Q$ dönmesi için $G(\mathbf{y}) = F(Q\mathbf{y})$ olsun. O zaman $\nabla G = Q^{\mathsf T}\nabla F$ ve $D^2G = Q^{\mathsf T}(D^2F)Q$'dir, ayrıca $\operatorname{adj}Q = Q^{-1} = Q^{\mathsf T}$ olduğundan $\operatorname{adj}(Q^{\mathsf T}D^2F\,Q) = Q^{\mathsf T}(\operatorname{adj}D^2F)\,Q$. Böylece pay ve $\lVert \nabla F \rVert$ değişmez, $K$ da $S$'nin bir özelliğidir. Yani formül bütün eksenlerde geçerlidir.
3. $\nabla F = 2(x/a^2, y/b^2, z/c^2)$ ve $D^2F = \operatorname{diag}(2/a^2, 2/b^2, 2/c^2)$ olup ek matrisi $4\operatorname{diag}(1/(b^2c^2), 1/(a^2c^2), 1/(a^2b^2))$'dir. Pay $S$ üzerinde $\frac{16}{a^2b^2c^2}\big(\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c^2}\big) = \frac{16}{a^2b^2c^2}$'dir ve payda $16\big(x^2/a^4 + y^2/b^4 + z^2/c^4\big)^2$'dir.
:::

::: solution exr:gcv-torus-regions
1. $c = \cos v$ ile $K = c/(R(A + Rc))$ ve $\frac{d}{dc}\frac{c}{A + Rc} = \frac{A}{(A + Rc)^2} > 0$. Yani $K$ en büyük değerini dış ekvatorda, $v = 0$ için alır ve $K = 1/(R(A + R))$ olur. En küçük değerini iç ekvatorda, $v = \pi$ için alır ve $K = -1/(R(A - R))$ olur.
2. @eq:gcv-torus ile $H = 0$ olması $\cos v = -A/(2R)$ demektir. Bu denklemin ancak ve ancak $A/(2R) \le 1$ ise çözümü vardır. O zaman noktalar iç yarıdaki $v = \pm\arccos(-A/(2R))$ iki çemberidir; $A = 2R$ iken bunlar tek çember, yani iç ekvator olur.
3. @prop:gcv-torus-total ispatına göre $\int_0^{2\pi}\!\int_0^{\pi/2}\cos v\,dv\,du = 2\pi$.
:::

::: solution exr:gcv-revolution-flat
1. $K = 0$ demek $\varphi'' = 0$ demektir, yani $\lvert\alpha\rvert \le 1$ olmak üzere $\varphi(v) = \alpha v + \beta$ ve $\psi' = \pm\sqrt{1 - \alpha^2}$ sabittir. $\alpha = 0$ ise $\varphi$ sabittir ve yüzey bir silindirdir. $\lvert\alpha\rvert = 1$ ise $\psi$ sabittir ve yüzey $z = \psi$ düzleminin bir parçasıdır. Aksi hâlde profil, eksenle $(0, \pi/2)$ aralığında bir açıyla kesişen bir doğrunun parçasıdır ve yüzey bir koninin parçasıdır.
2. $\varphi'' = \psi'' = 0$ iken @eq:gcv-revolution $H = -\psi'/(2\varphi)$ verir ve bir konide $\psi' \ne 0$'dır.
3. İki uçta da $\varphi' = \alpha$'dır, yani $-2\pi(\alpha - \alpha) = 0$.
:::

::: solution exr:gcv-polyhedron-corners
1. Bir küpün köşesinde üç kare buluşur, bu yüzden $D = 2\pi - 3\pi/2 = \pi/2$. Bir dörtyüzlünün köşesinde üç eşkenar üçgen buluşur, bu yüzden $D = 2\pi - \pi = \pi$.
2. Prizmanın her köşesinde bir üçgen ve iki kare vardır, bu yüzden $D = 2\pi - \pi/3 - \pi = 2\pi/3$.
3. $8 \cdot \pi/2 = 4 \cdot \pi = 6 \cdot 2\pi/3 = 4\pi$. Bölüm 10, her dışbükey çokyüzlü için toplamın $4\pi$ olduğunu ispatlar.
:::

::: solution exr:gcv-area-ratio-proof
1. @eq:gmap-matrix içindeki $M^{-1}B$ matrisinin sütunları $(a, c)$ ve $(b, d)$ olsun, yani $W\mathbf{x}_u = a\mathbf{x}_u + c\mathbf{x}_v$ ve $W\mathbf{x}_v = b\mathbf{x}_u + d\mathbf{x}_v$. O zaman $\mathbf{N}_u \times \mathbf{N}_v = (a\mathbf{x}_u + c\mathbf{x}_v) \times (b\mathbf{x}_u + d\mathbf{x}_v) = (ad - bc)\,\mathbf{x}_u \times \mathbf{x}_v$ ve $ad - bc = \det W = K$.
2. $S^2$'nin $\mathbf{N}$ noktasındaki birim normali $\mathbf{N}$'dir. Bu yüzden madde 1'den, $\mathbf{N}$, $R_n$ üzerinde birebir iken $\mathbf{N}(R_n)$'nin işaretli alanı $\iint_{Q_n} \langle \mathbf{N}_u \times \mathbf{N}_v, \mathbf{N} \rangle\,du\,dv = \iint_{Q_n} K\sqrt{EG - F^2}\,du\,dv$ olur. $\iint_{Q_n}\sqrt{EG - F^2}\,du\,dv$ ile oranı, $K$'nin $R_n$ üzerindeki en küçük ve en büyük değeri arasındadır ve süreklilik gereğince ikisi de $K(\mathbf{p})$'ye yakınsar.
3. $\lVert \mathbf{N}_u \times \mathbf{N}_v \rVert = \lvert K \rvert\sqrt{EG - F^2}$, bu yüzden oran $0$ ile $\lvert K \rvert$'nin $R_n$ üzerindeki en büyük değeri arasındadır ve bu değer $\lvert K(\mathbf{p}) \rvert = 0$'a yakınsar. İntegral $\mathbf{N}(R_n)$'nin alanından küçük değildir, bu yüzden bu alanın $A(R_n)$'ye oranı $0$'a yakınsar.
:::

::: solution exr:gcv-local-shape-proof
1. $f_u = \langle \mathbf{x}_u, \mathbf{N}(\mathbf{p}) \rangle$ ve $f_v = \langle \mathbf{x}_v, \mathbf{N}(\mathbf{p}) \rangle$ değerleri $(u_0, v_0)$ noktasında $0$'dır. İkinci türevler $\langle \mathbf{x}_{uu}, \mathbf{N}(\mathbf{p}) \rangle$ ve benzerleridir; bunlar $(u_0, v_0)$ noktasında $e$, $f$ ve $g$'dir.
2. $\det B = \det M \det(M^{-1}B) = (EG - F^2)\,K(\mathbf{p})$. $K(\mathbf{p}) > 0$ ise $eg > f^2 \ge 0$, bu yüzden $B$ tanımlıdır; $e > 0$ iken pozitif, $e < 0$ iken negatiftir. $M^{-1}B$'nin özdeğerleri, $B$ ile aynı işaretli tanımlı olan $M^{-1/2}BM^{-1/2}$'nin özdeğerleridir. Yani $2H = k_1 + k_2$, $e$'nin işaretini taşır.
3. $K(\mathbf{p}) > 0$ ve $H(\mathbf{p}) > 0$ ise @thm:second-derivative-test-rn ile $f$'nin kesin bir yerel minimumu vardır. Yani $(u_0, v_0)$ yakınında, $(u_0, v_0)$ dışında $f > 0$'dır ve bu noktalar $P$'nin $\mathbf{N}(\mathbf{p})$'nin gösterdiği tarafında kalır. Harita, $(u_0, v_0)$'ın bir komşuluğunu $\mathbf{p}$'nin $S$ içindeki bir komşuluğu üzerine taşır. $H(\mathbf{p}) < 0$ durumu bir maksimumla aynıdır. $K(\mathbf{p}) < 0$ ise $\det B < 0$'dır, yani $(u_0, v_0)$, $f$'nin bir eyer noktasıdır ve $f$ onun yakınında iki işareti de alır.
:::

::: solution exr:gcv-total-at-least
1. $\mathbf{N}$'nin $\mathbf{p}$'deki diferansiyeli $-W_{\mathbf{p}}$'dir ve determinantı $K(\mathbf{p}) \ne 0$'dır. Haritalardaki ters fonksiyon teoremi @thm:rsf-inverse-function gereğince $\mathbf{N}$, $\mathbf{p}$ yakınında bir difeomorfizmadır.
2. Madde 1 gereğince $\mathbf{N}(S)$'nin her noktasının $\mathbf{N}(S)$ içinde bir komşuluğu vardır, yani $\mathbf{N}(S)$ açıktır. Kompakt bir kümenin sürekli görüntüsü olduğundan kompakttır ve kapalıdır. $S^2$ bağlantılı ve $\mathbf{N}(S)$ boş olmadığından $\mathbf{N}(S) = S^2$.
3. Her noktanın, $\mathbf{N}$'nin birebir olduğu bir komşuluğu vardır ve kompaktlıktan dolayı bunlardan sonlu sayıda komşuluk $S$'yi örter. $S$'yi eğriler boyunca, her biri bu komşuluklardan birinin içinde kalan $R_1, \ldots, R_m$ parçalarına kesin. @thm:change-of-variables ve @exr:gcv-area-ratio-proof alıştırmasının 1. maddesi ile $\iint_{R_k} K\,dA$, $\mathbf{N}(R_k)$'nin alanıdır. $\mathbf{N}(R_k)$ kümeleri $S^2$'yi örter, bu yüzden alanlarının toplamı en az $4\pi$'dir.
4. @prop:gcv-graph ile $K = 4/(1 + 4x^2 + 4y^2)^2 > 0$. $(-2x, -2y, 1)/w$ normali $(x, y)$'yi belirler, yani $\mathbf{N}$ birebirdir ve görüntüsü $S^2$'nin açık üst yarısıdır. Böylece toplam eğrilik $2\pi$'dir. Burada madde 2 bozulur: paraboloit kompakt değildir ve Gauss görüntüsü kapalı değildir.
:::

::: solution exr:gcv-steiner-polyhedron
1. $P$ dışbükey olduğundan, $P_t$ içinde $P$'nin dışındaki her $\mathbf{q}$ noktasının $P$ içinde tek bir en yakın $\mathbf{q}'$ noktası vardır. $\mathbf{q}'$ bir yüzün içindeyse $\mathbf{q}$ bu yüzün üzerindeki prizmadadır. $\mathbf{q}'$ bir ayrıtın içindeyse $\mathbf{q} - \mathbf{q}'$ ayrıta ortogonaldir ve iki yüzün normalleri arasında kalır, yani $\mathbf{q}$ kamadadır. $\mathbf{q}'$ bir köşeyse $\mathbf{q}$, köşeden çıkan bütün ayrıtlarla geniş ya da dik açı yapan yönler konisinin içinde, köşe merkezli yarıçapı $t$ olan yuvardadır.
2. $e$ ayrıtındaki iki yüzün normalleri $\pi - \beta_e$ açısı yapar. Kama, yarıçapı $t$ ve uzunluğu $\ell_e$ olan silindirin bunlar arasındaki parçasıdır ve hacmi $\frac{\pi - \beta_e}{2\pi}\,\pi t^2\ell_e$'dir.
3. Hacmi $0$ olan bir küme dışında, her $\mathbf{d}$ yönü tek bir köşenin, madde 1'deki konisinde yer alır. Bu köşe, $P$ üzerinde $\langle \mathbf{x}, \mathbf{d} \rangle$ fonksiyonunun en büyük değerini aldığı köşedir. Böylece köşe parçaları tek bir merkeze taşınınca yarıçapı $t$, hacmi $\frac{4\pi}{3}t^3$ olan bir yuvarı doldurur. $P$'nin, prizmaların, kamaların ve köşe parçalarının hacimlerinin toplamı formülü verir.
4. Birim küpte $V = 1$, $A = 6$ ve $\beta_e = \pi/2$ olan, uzunluğu $1$ olan on iki ayrıt vardır. Yani $\operatorname{vol}(P_t) = 1 + 6t + 3\pi t^2 + \frac{4\pi}{3}t^3$. @eq:gcv-steiner-volume içinde $t^2$'nin katsayısı $-\iint H\,dA$, $\frac12\sum_e\ell_e(\pi - \beta_e)$ olur: bir çokyüzlünün ortalama eğriliği ayrıtlarının üzerindedir. $4\pi$ toplam eğriliği köşelerinin üzerindedir ve her köşeye, birim küredeki parçasının alanı olan $D_i$ düşer.
:::

::: solution exr:gcv-gauss1827
1. $t = h_x$, $u = h_y$, $T = h_{xx}$, $U = h_{xy}$, $V = h_{yy}$ ile @eq:gcv-graph $K = (TV - U^2)/(1 + t^2 + u^2)^2$ verir ve bu Gauss'un $k$'sidir.
2. Benzer konum, $\mathbf{N}$'nin küçük bir şeklin yönlendirmesini koruması, ters konum ise onu tersine çevirmesi demektir. @lem:gcv-normal-cross ile $\mathbf{N}_u \times \mathbf{N}_v = K\,\mathbf{x}_u \times \mathbf{x}_v$, bu yüzden yönlendirme $K > 0$ iken korunur, $K < 0$ iken tersine döner. $\mathbf{N}$ yerine $-\mathbf{N}$ alınırsa görüntü şekli antipodal şekline gider ve $(-\mathbf{N})_u \times (-\mathbf{N})_v = \mathbf{N}_u \times \mathbf{N}_v$. Görüntünün ve yüzeyin yönlendirmesi birlikte değişir, bu yüzden işaret aynıdır.
3. Orijinde $t = u = U = 0$. $xz$ düzlemiyle kesit, $x = 0$'da eğriliği $T$ ve yarıçapı $1/T$ olan $z = \frac12 Tx^2 + \cdots$ eğrisidir; $yz$ düzlemi $V$ ve $1/V$ verir. Orada $U = 0$ ve $M = I$ olduğundan $W$'nin matrisi $B = \operatorname{diag}(T, V)$'dir, yani $T$ ve $V$ asli eğriliklerdir ve $k = TV$.
:::

::: solution exr:gcv-steiner1840
1. $k_i = -1/r_i$ ile $(1 + h/r)(1 + h/r_1) = (1 - hk_1)(1 - hk_2) = 1 - 2Hh + Kh^2$, bu da @eq:gcv-parallel-area içindeki $h$ uzaklığındaki çarpandır.
2. Küpün, dış açısı $\pi/2$ olan, uzunluğu $1$ olan on iki ayrıtı vardır, bu yüzden $k = 6\pi$. Sekiz köşesinin kutupsal katı açıları $4\pi/8 = \pi/2$'dir, bu yüzden $e = 4\pi$ ve $B = 6 + 6\pi h + 4\pi h^2$. Bu, @exr:gcv-steiner-polyhedron içindeki hacim olan $1 + 6h + 3\pi h^2 + \frac{4\pi}{3}h^3$'ün türevidir.
3. $H = 0$ iken @eq:gcv-steiner-area ile $A(S^h) = A(S) + h^2\iint K\,dA$ olur; bu, paralel yüzeyler regüler olduğu sürece geçerlidir. $K = -k_1^2 \le 0$ olduğundan $A(S^h) \le A(S)$, yani $S$ paralel yüzeyleri arasında en büyük alana sahiptir. Formül $h$'ye göre çifttir, bu yüzden $h$ ve $-h$ için alanlar eşittir.
:::

::: solution exr:gcv-meyer2003
1. $O$, çevrel çemberin merkezi olsun; hiçbir açı geniş olmadığından üçgenin içindedir. $P$'nin Voronoi hücresi, köşeleri $P$, $PQ$'nun orta noktası, $O$ ve $PR$'nin orta noktası olan dörtgendir. $POQ$ açısı $2\angle R$'dir, bu yüzden $O$, $PQ$'ya $\frac12\lVert PQ \rVert\cot\angle R$ uzaklıktadır ve $P$, orta nokta, $O$ üçgeninin alanı $\frac18\lVert PQ \rVert^2\cot\angle R$'dir. Üç köşenin hücreleri üçgeni doldurur ve alanlarının toplamı $\frac14(a^2\cot\alpha + b^2\cot\beta + c^2\cot\gamma)$'dır. Kosinüs teoremi ile $\cot\alpha = (b^2 + c^2 - a^2)/(4\,\mathrm{alan})$ ve Heron formülü $16\,\mathrm{alan}^2 = 2(a^2b^2 + b^2c^2 + c^2a^2) - a^4 - b^4 - c^4$ özdeşliği verir.
2. Kenar $s$ ve $\cot\frac\pi3 = 1/\sqrt3$ ile hücrenin alanı $\frac18 \cdot 2s^2/\sqrt3 = s^2/(4\sqrt3)$'tür. Üçgenin alanı $\sqrt3 s^2/4 = 3s^2/(4\sqrt3)$'tür.
3. Bir köşede beş üçgen buluşur, bu yüzden $D_i = 2\pi - 5\pi/3 = \pi/3 \approx 1.0472$. Ayrıt $4/\sqrt{10 + 2\sqrt5} \approx 1.05146$'dır, bu yüzden bir yüzün alanı $0.47873$'tür ve $A_i = 5 \cdot 0.47873/3 \approx 0.79788$. Sonra $D_i/A_i \approx 1.3125$, yani $K = 1$'den yaklaşık $\%31$ fazladır, çünkü $20$ düz yüzün alanı küreninkinden azdır. Toplam $12 \cdot \pi/3 = 4\pi$'dir, tıpkı küredeki gibi.
:::

::: solution exr:gcv-torus-mesh-compute
1. @sec:gcv-discrete içindeki tablo yeniden çıkar; hatalar $n$ iki katına çıkınca yaklaşık dörtte birine iner. Her ağda $K$'deki en büyük hata, $\lvert K \rvert$'nin en büyük olduğu iç ekvatorda, $v = \pi$'dedir.
2. Dört üçgenli köşelerin en büyük hatası $n = 32$, $64$ ve $128$ için $0.521$'dir. Sekiz üçgenli köşelerde $0.28$, $0.265$ ve $0.262$'dir. İkisi de $0$'a yakınsamaz.
3. En büyük hatalar $0.0171$, $0.00441$ ve $0.00111$'dir, düzenli ağdakilerle aynıdır. $D_i + D_j$ ve $A_i + A_j$ toplamları, küçük bir bölgenin toplam eğriliğinin ve alanının parçalarıdır. Köşegenlerinin yönü değişen ağ, bölgenin eğriliğinden bir tür köşeye gereğinden fazla, öbür türe gereğinden az pay verir ama hiçbirini kaybetmez. Yani ayrık eğrilik ortalamada doğru, tek tek köşelerde yanlıştır ve simit üzerindeki toplam bütün ağlarda $0$ kalır.
:::

::: solution exr:gcv-lean
Elemanları $1 - ta$, $-tb$, $-tc$, $1 - td$ olan $2 \times 2$ matrisin determinantını açın ve $1 - t(a + d) + t^2(ad - bc)$ ile karşılaştırın. İkinci kısım için $(H + s)(H - s) = H^2 - s^2$ ve $H^2 - K \ge 0$ olduğundan `Real.sq_sqrt` ile $s^2 = H^2 - K$.

```lean
example (a b c d t H K : ℝ) (hK : K ≤ H ^ 2) :
    Matrix.det (1 - t • !![a, b; c, d])
        = 1 - t * Matrix.trace !![a, b; c, d] + t ^ 2 * Matrix.det !![a, b; c, d] ∧
      (H + Real.sqrt (H ^ 2 - K)) * (H - Real.sqrt (H ^ 2 - K)) = K := by
  constructor
  · rw [Matrix.det_fin_two, Matrix.trace_fin_two, Matrix.det_fin_two_of]
    simp
    ring
  · have h := Real.sq_sqrt (sub_nonneg.mpr hK)
    linear_combination (-1 : ℝ) * h
```
:::
