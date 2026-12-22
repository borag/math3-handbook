---
title: Çözümler
source: content/G3-curves-and-surfaces/05-gauss-map/solutions.md
source_hash: "ca50aad4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gmap-gauss-map
1. Düzlem, gradyanı $(-2, 1, 1)$ olan $z - 2x + y$ ifadesinin sıfır kümesidir. Bu yüzden her noktada $\mathbf{N} = (-2, 1, 1)/\sqrt6$ olur ve Gauss dönüşümünün görüntüsü bu tek noktadır.
2. $x^2 + y^2 = 3$ olan noktalarda $(-x, -y, 1)/\sqrt{1 + x^2 + y^2}$ normalinin $z$ koordinatı $1/2$'dir. Bu yüzden görüntü, $S^2$ üzerinde kuzey kutbundan $60^\circ$ uzaktaki $z = 1/2$ çemberidir.
:::

::: answer chk:gmap-shape-operator
1. $h = 3x^2 - xy + y^2$ fonksiyonunun gradyanı orijinde $\mathbf{0}$'dır, bu yüzden @prop:gmap-height uygulanır ve $B$, Hesse matrisidir. Böylece $e = 6$, $f = -1$, $g = 2$.
2. $r\,\mathbf{x}$ haritasının birim normali $\mathbf{x}$ haritasınınkiyle aynıdır, türevleri de $r\,\mathbf{x}_\theta$, $r\,\mathbf{x}_\varphi$'dir. Bu yüzden $E = r^2\cos^2\varphi$, $F = 0$, $G = r^2$ olur ve @ex:gmap-forms ile $e = -r\cos^2\varphi$, $f = 0$, $g = -r$ bulunur. Bu, $B = -M/r$ demektir.
:::

::: answer chk:gmap-normal-curvature
1. Helis için $\boldsymbol{\alpha}'' = (-r\cos t, -r\sin t, 0)$ olur ve hızı $\sqrt{r^2 + c^2}$'dir, dışa doğru normal ise $(\cos t, \sin t, 0)$'dır. Bu yüzden $k_n = \langle \boldsymbol{\alpha}'', \mathbf{N} \rangle/(r^2 + c^2) = -r/(r^2 + c^2)$.
2. Birim kürede her doğrultuda $k_n = \pm 1$ olur, bu yüzden $2\lvert\cos\theta\rvert = 1$ ve $\theta = 60^\circ$ ya da $120^\circ$ bulunur. Oskülatör düzlem $\mathbf{n}$'yi içerir ve $\mathbf{n}$, normal doğruyla $60^\circ$ açı yapar.
:::

::: answer chk:gmap-principal
1. $k_n = 3\cos^2 60^\circ + \sin^2 60^\circ = 3/4 + 3/4 = 3/2$. $3\cos^2\theta + \sin^2\theta = 2$ denklemi $\cos^2\theta = 1/2$ verir, yani doğrultular $\mathbf{e}_1$ ile $\pm 45^\circ$ açı yapar.
2. Euler formülü gereğince, $a = (k_1 - k_2)/2 \ge 0$ olmak üzere $k_n(\theta) = m + a\cos 2\theta$ olur. $a > 0$ ise $\cos 2\theta$ fonksiyonu $[0, \pi)$ aralığında her değeri en çok iki $\theta$ değerinde alır, bu yüzden $k_n$ üç farklı doğrultuda eşit olamaz. Demek ki $a = 0$ ve $k_1 = k_2$.
:::

::: answer chk:gmap-lines
1. @prop:gmap-asymptotic ile $\tan^2\theta_0 = 3$ olur, yani asimptotik doğrultular $\mathbf{e}_1$ ile $\pm 60^\circ$ açı yapar.
2. @exr:gmap-graph ile $k_1k_2$'nin işareti, $h_{xx}h_{yy} - h_{xy}^2 = 2 \cdot 6y - 0 = 12y$ ifadesinin işaretidir. Bu yüzden $y > 0$ olan noktalar eliptik, $y < 0$ olan noktalar hiperboliktir. $y = 0$ doğrusu üzerinde $B$ matrisinin $e$ elemanı $2/w \ne 0$'dır, bu yüzden bu noktalar paraboliktir ve düzlemsel nokta yoktur.
:::

::: answer chk:gmap-coordinates
1. @ex:gmap-forms ile $E = r^2$, $F = 0$, $G = 1$ ve $e = -r$, $f = g = 0$ olur. Bu yüzden @eq:gmap-principal-equation denklemi $r^2k^2 + rk = 0$ olur ve kökleri $k = 0$ ile $k = -1/r$'dir.
2. @eq:gmap-torus ile paralelin eğriliği $-\cos v/(A + R\cos v)$, meridyenin eğriliği $-1/R$'dir. Bunlar $R\cos v = A + R\cos v$ olduğunda, yani $A = 0$ iken eşittir. $A > 0$ olduğundan hiçbir zaman eşit değildir ve simitte göbek noktası yoktur.
:::

## Alıştırmalar

::: solution exr:gmap-cylinder
1. $(x, y, z)$ noktasındaki normal, silindirin ana doğrularına ve çemberlere ortogonaldir, bu yüzden dışa bakan $(x, y, 0)/r$ birim vektörüdür. Görüntüsü $(\cos u, \sin u, 0)$ noktalarının kümesidir, yani ekvatordur.
2. Çember boyunca normal noktayla birlikte döner: $d\mathbf{N}_{\mathbf{p}}((-y, x, 0)/r) = (-y, x, 0)/r^2$. Ana doğru boyunca normal sabittir, bu yüzden $d\mathbf{N}_{\mathbf{p}}(0, 0, 1) = \mathbf{0}$. $d\mathbf{N}_{\mathbf{p}}$ dönüşümünün görüntüsü bir doğrudur, yani rankı $1$'dir.
3. $W = -d\mathbf{N}$ operatörünün paralel üzerinde özdeğeri $-1/r$, ana doğru üzerinde $0$'dır. Böylece ana doğru boyunca $k_1 = 0$, paralel boyunca $k_2 = -1/r$ olur ve Euler formülü gereğince paralelle $\theta$ açısı yapan doğrultuda $k_n = -\cos^2\theta/r$ bulunur.
:::

::: solution exr:gmap-graph
1. $\mathbf{x}_u = (1, 0, h_u)$ ve $\mathbf{x}_v = (0, 1, h_v)$ için $\mathbf{x}_u \times \mathbf{x}_v = (-h_u, -h_v, 1)$ olur ve uzunluğu $w$'dir. İkinci türevler $(0, 0, h_{uu})$, $(0, 0, h_{uv})$, $(0, 0, h_{vv})$ ile @eq:gmap-efg gereğince $e$, $f$, $g$ bulunur.
2. @eq:gmap-det-trace ile $k_1k_2 = (eg - f^2)/(EG - F^2)$. Burada $eg - f^2 = (h_{uu}h_{vv} - h_{uv}^2)/w^2$ ve @eq:ffm-gram ile $EG - F^2 = \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert^2 = w^2$.
3. $\nabla h = \mathbf{0}$ olan yerde $w = 1$'dir, bu yüzden $B$, $h$'nin ikinci türevlerinin matrisidir.
:::

::: solution exr:gmap-sphere-radius
1. $\mathbf{p} - \mathbf{c}$ vektörü $\mathbf{p}$ noktasında $S$'ye ortogonaldir ve uzunluğu $r$'dir, bu yüzden $\mathbf{N}(\mathbf{p}) = (\mathbf{p} - \mathbf{c})/r$. Bu, bir afin dönüşümün kısıtlamasıdır, dolayısıyla $d\mathbf{N}_{\mathbf{p}} = \frac{1}{r}\,\mathrm{id}$ ve $W_{\mathbf{p}} = -\frac{1}{r}\,\mathrm{id}$. Her vektör, $-1/r$ özdeğerine sahip bir özvektördür.
2. @eq:gmap-kn ile $\kappa\cos\theta = -1/r$, yani $\kappa = 1/(r\lvert\cos\theta\rvert) \ge 1/r$. $S$ üzerindeki bir çemberde $\lvert\cos\theta\rvert = 1$ olduğunda, yani çemberin düzlemi $\mathbf{c}$'den geçen normal doğruyu içerdiğinde $\kappa = 1/r$ olur. Bunlar büyük çemberlerdir.
:::

::: solution exr:gmap-torus-meridian
1. $u = u_0$ meridyeni, $z$ ekseni ile $A(\cos u_0, \sin u_0, 0)$ noktasının düzleminde, bu noktanın etrafında yarıçapı $R$ olan bir çemberdir. Asal normali merkeze bakar, bu yüzden $\mathbf{n} = -\mathbf{N}$ ve $\theta = \pi$. Böylece $k_n = \kappa\cos\theta = -1/R$.
2. $v = v_0$ paraleli, $(0, 0, R\sin v_0)$ noktası etrafında yarıçapı $A + R\cos v_0$ olan bir çemberdir ve $\mathbf{n} = -(\cos u, \sin u, 0)$. Bu yüzden $\cos\theta = \langle \mathbf{n}, \mathbf{N} \rangle = -\cos v_0$ ve $k_n = -\cos v_0/(A + R\cos v_0)$. Bu, @eq:gmap-torus içindeki $e/E$'dir.
3. Paralelin normal eğriliği ancak ve ancak $\cos v_0 = 0$ ise $0$'dır. Bu yüzden üst çember $v = \pi/2$ ve alt çember $v = -\pi/2$ asimptotik eğrilerdir.
:::

::: solution exr:gmap-hyperbolic-paraboloid
1. Orijinde $\nabla h = \mathbf{0}$ ve Hesse matrisi $\begin{pmatrix} 2 & 0 \\ 0 & -2 \end{pmatrix}$'dir. Böylece $x$ ekseni boyunca $k_1 = 2$, $y$ ekseni boyunca $k_2 = -2$ olur ve @prop:gmap-asymptotic ile asimptotik doğrultular $(1, \pm 1, 0)/\sqrt2$'dir.
2. @exr:gmap-graph ile $e = 2/w$, $f = 0$, $g = -2/w$. Bu yüzden @eq:gmap-asymptotic-equation denklemi $u'^2 - v'^2 = 0$ olur, yani $u' = v'$ ya da $u' = -v'$. Çözümler, $u - v$ ya da $u + v$ değeri sabit olan eğrilerdir.
3. $x - y = c$ eğrisi üzerinde $z = (x - y)(x + y) = c(x + y)$ olur. $y = t$ alınırsa $(t + c, \ t, \ c(2t + c))$ elde edilir, bu $t$'ye göre doğrusaldır, yani bir doğrudur. $x + y = c$ eğrileri de aynı biçimde doğrulardır. Her $(x_0, y_0, z_0)$ noktasından, $c = x_0 - y_0$ olan doğru ile $c = x_0 + y_0$ olan doğru geçer.
:::

::: solution exr:gmap-all-parabolic
1. @exr:gmap-graph ile $e = h''/w \ne 0$ ve $f = g = 0$. Bu yüzden $eg - f^2 = 0$ ve $B \ne 0$ olur, yani her nokta paraboliktir.
2. $\mathbf{x}_u = v(-\sin u, \cos u, 0)$ ve $\mathbf{x}_v = (\cos u, \sin u, 1)$ için $\mathbf{x}_u \times \mathbf{x}_v = v(\cos u, \sin u, -1)$ olur ve uzunluğu $v\sqrt2$'dir. İkinci türevler $\mathbf{x}_{uu} = -v(\cos u, \sin u, 0)$, $\mathbf{x}_{uv} = (-\sin u, \cos u, 0)$ ve $\mathbf{x}_{vv} = \mathbf{0}$'dır. Böylece $e = -v/\sqrt2$ ve $f = g = 0$ olur, yani her nokta paraboliktir.
3. Her iki durumda da @eq:gmap-asymptotic-equation denklemi $e\,u'^2 = 0$ ve $e \ne 0$ olur, bu yüzden $u$ sabittir. Asimptotik eğriler, $v \mapsto (u_0, v, h(u_0))$ doğruları ile koninin $v \mapsto v(\cos u_0, \sin u_0, 1)$ ana doğrularıdır.
:::

::: solution exr:gmap-meusnier-circle
1. Düzlem $S$'ye teğet değildir, bu yüzden $S$'yi, $\mathbf{p}$'den geçen ve teğeti $\mathbf{T}$ olan bir çember boyunca keser. Çemberin düzlemi $\mathbf{n}$'yi içerir, bu yüzden $\mathbf{n}$, $\mathbf{N}$ ile ya da $-\mathbf{N}$ ile $\theta$ açısı yapar. @thm:gmap-meusnier ve @exr:gmap-sphere-radius ile $\kappa\lvert\cos\theta\rvert = \lvert k_n \rvert = 1$ olur. Yani yarıçap $1/\kappa = \cos\theta$'dır.
2. $\boldsymbol{\nu}$ düzlemin bir birim normali olsun. Düzlem, $\mathbf{N}(\mathbf{p}) = \mathbf{p}$ ile $\theta$ açısı yapar, bu yüzden $\lvert\langle \mathbf{p}, \boldsymbol{\nu} \rangle\rvert = \sin\theta$. Bu, $\mathbf{0}$ merkezinin düzleme uzaklığıdır ve çemberin yarıçapı $\sqrt{1 - \sin^2\theta} = \cos\theta$'dır.
3. $t \mapsto (\cos\varphi\cos t, \cos\varphi\sin t, \sin\varphi)$ çemberinin yarıçapı $\cos\varphi$'dir, yani $\kappa = 1/\cos\varphi$ ve $\mathbf{n} = -(\cos t, \sin t, 0)$ vektörü $z$ eksenine bakar. Normal noktanın kendisidir, bu yüzden $\cos\theta = \langle \mathbf{n}, \mathbf{N} \rangle = -\cos\varphi$ ve $\kappa\cos\theta = -1$.
:::

::: solution exr:gmap-revolution-lines
1. @ex:gmap-revolution ile $F = f = 0$, bu yüzden @sec:gmap-coordinates kısmında gördüğümüz gibi koordinat eğrileri eğrilik çizgileridir. Bunlar paraleller ($v$ sabit) ve meridyenlerdir ($u$ sabit).
2. Bir paralel, asli eğriliği $e/E = -\psi'/\varphi$ sıfır olan yerde, yani $\psi' = 0$ olan yerde asimptotiktir.
3. Bir meridyen bir aralıkta, ancak ve ancak orada $g = \varphi''\psi' - \varphi'\psi'' = 0$ ise asimptotiktir. Bu, birim hızlı profilin işaretli eğriliğinin eksisidir ve bir aralıkta eğriliği $0$ olan düzlem eğrisi orada bir doğru parçasıdır.
:::

::: solution exr:gmap-umbilical-proof
1. Her noktada, bir $\lambda$ sayısı için $W = \lambda\,\mathrm{id}$ olur; $\lambda$ ortak asli eğriliktir. Bu yüzden $\mathbf{N}_u = -W(\mathbf{x}_u) = -\lambda\,\mathbf{x}_u$ ve $\mathbf{N}_v = -\lambda\,\mathbf{x}_v$. $\lambda = -\langle \mathbf{N}_u, \mathbf{x}_u \rangle/E$ olduğundan pürüzsüzdür.
2. $\mathbf{N}_{uv} = -\lambda_v\,\mathbf{x}_u - \lambda\,\mathbf{x}_{uv}$ ve $\mathbf{N}_{vu} = -\lambda_u\,\mathbf{x}_v - \lambda\,\mathbf{x}_{vu}$ elde ederiz. İki sol taraf eşittir, bu yüzden $\lambda_v\,\mathbf{x}_u = \lambda_u\,\mathbf{x}_v$. $\mathbf{x}_u$ ile $\mathbf{x}_v$ doğrusal bağımsız olduğundan $\lambda_u = \lambda_v = 0$ olur ve $\lambda$, bağlantılı $U$ kümesi üzerinde sabittir.
3. $\lambda = 0$ ise $\mathbf{N}$ bir $\mathbf{N}_0$ sabitidir ve $\langle \mathbf{x}, \mathbf{N}_0 \rangle$ ifadesinin türevleri $\langle \mathbf{x}_u, \mathbf{N}_0 \rangle = \langle \mathbf{x}_v, \mathbf{N}_0 \rangle = 0$'dır. Bu yüzden sabittir ve $\mathbf{x}(U)$ bir düzlemde yer alır. $\lambda \ne 0$ ise $(\mathbf{x} + \mathbf{N}/\lambda)_u = \mathbf{x}_u - \mathbf{x}_u = \mathbf{0}$ olur, $v$ için de aynısı geçerlidir. Bu yüzden $\mathbf{x} + \mathbf{N}/\lambda$ bir $\mathbf{c}$ noktasıdır ve $\lVert \mathbf{x} - \mathbf{c} \rVert = 1/\lvert\lambda\rvert$.
4. Normalin değişmesi $\lambda$'nın işaretini değiştirir ama $\lvert\lambda\rvert$'yı değiştirmez. Madde 2 gereğince $\lvert k_1 \rvert$, her noktanın bir komşuluğunda sabittir, bu yüzden bağlantılı $S$ yüzeyinde sabittir. Değeri $0$ ise, $\mathbf{p}$'den geçen ve $\mathbf{N}(\mathbf{p})$'ye ortogonal olan düzlem madde 3 gereğince yerel olarak sabittir, yani tüm $\mathbf{p}$ için aynı düzlemdir. Değilse, $\mathbf{p} + \mathbf{N}(\mathbf{p})/k_1(\mathbf{p})$ noktası $\mathbf{N}$'nin işaretiyle değişmez ve madde 3 gereğince yerel olarak sabittir. Bu yüzden tek bir $\mathbf{c}$ noktasıdır ve $S$, $\mathbf{c}$ merkezli, yarıçapı $1/\lvert k_1 \rvert$ olan küre üzerindedir.
:::

::: solution exr:gmap-rodrigues-proof
1. Zincir kuralı gereğince $(\mathbf{N} \circ \boldsymbol{\alpha})'(t) = d\mathbf{N}(\boldsymbol{\alpha}'(t)) = -W(\boldsymbol{\alpha}'(t))$. Bu yüzden $(\mathbf{N} \circ \boldsymbol{\alpha})' = \lambda\boldsymbol{\alpha}'$ denklemi $W(\boldsymbol{\alpha}') = -\lambda\boldsymbol{\alpha}'$ demektir. Bu, ancak ve ancak $\boldsymbol{\alpha}'(t)$, $W$'nin bir özvektörü, yani asli eğriliği $-\lambda(t)$ olan bir asli doğrultu ise geçerlidir.
2. Madde 1 gereğince $(\mathbf{N} \circ \boldsymbol{\alpha})' = -k\boldsymbol{\alpha}'$. Bu yüzden $(\boldsymbol{\alpha} + \mathbf{N}/k)' = \boldsymbol{\alpha}' - \boldsymbol{\alpha}' = \mathbf{0}$ ve $\boldsymbol{\alpha} + \mathbf{N}/k$ bir $\mathbf{c}$ noktasıdır. Bu durumda $\lVert \boldsymbol{\alpha} - \mathbf{c} \rVert = 1/\lvert k \rvert$.
3. $\boldsymbol{\alpha}' + s(\mathbf{N} \circ \boldsymbol{\alpha})' = \mathbf{0}$ ise $\boldsymbol{\alpha}' \ne \mathbf{0}$ olduğundan $s \ne 0$ ve $(\mathbf{N} \circ \boldsymbol{\alpha})' = -\boldsymbol{\alpha}'/s$ olur, yani madde 1 gereğince $\boldsymbol{\alpha}'$ asli doğrultudur. Tersine, $\boldsymbol{\alpha}'$ eğriliği $k$ olan bir asli doğrultu ise $(\mathbf{N} \circ \boldsymbol{\alpha})' = -k\boldsymbol{\alpha}' \ne \mathbf{0}$ olduğundan $k \ne 0$'dır ve $s = 1/k$ işe yarar. Taylor formülü gereğince iki noktanın farkı $h(\boldsymbol{\alpha}' + s(\mathbf{N} \circ \boldsymbol{\alpha})')(t) + O(h^2) = O(h^2)$ olur. Ortak nokta $\boldsymbol{\alpha}(t) + \mathbf{N}/k$, normal kesitin eğrilik merkezidir.
:::

::: solution exr:gmap-joachimsthal
1. $\boldsymbol{\alpha}$ boyunca $\langle \mathbf{N}_1, \mathbf{N}_2 \rangle' = \langle \mathbf{N}_1', \mathbf{N}_2 \rangle + \langle \mathbf{N}_1, \mathbf{N}_2' \rangle$. @thm:gmap-rodrigues ile $\mathbf{N}_1' = \lambda_1\boldsymbol{\alpha}'$ ve $\boldsymbol{\alpha}'$ vektörü $S_2$'ye teğettir, bu yüzden ilk terim $0$'dır. $\boldsymbol{\alpha}$, $S_2$'nin de bir eğrilik çizgisi ise $\mathbf{N}_2' = \lambda_2\boldsymbol{\alpha}'$ olur ve ikinci terim de $0$'dır. Tersine, iç çarpım sabitse $\langle \mathbf{N}_1, \mathbf{N}_2' \rangle = 0$. Ayrıca $\mathbf{N}_2$'nin uzunluğu $1$ olduğundan $\langle \mathbf{N}_2, \mathbf{N}_2' \rangle = 0$. Bu yüzden $\mathbf{N}_2'$ hem $\mathbf{N}_1$'e hem $\mathbf{N}_2$'ye ortogonaldir, $\boldsymbol{\alpha}'$ de öyledir. İki normal bağımsızdır, bu yüzden $\mathbf{N}_2'$, $\boldsymbol{\alpha}'$'nün bir katıdır ve @thm:gmap-rodrigues ispatı tamamlar.
2. Bir düzlem ya da kürenin üzerindeki her eğri, @ex:gmap-forms ile onun bir eğrilik çizgisidir. Bu yüzden madde 1, $S_1$ düzlem ya da küre alınarak uygulanır.
3. Yatay bir düzlem, bir dönel yüzeyi paraleller boyunca keser. Dönme simetrisinden, normaller arasındaki açı bir paralelin bütün noktalarında aynıdır. Düzlemin transversal olduğu yerde madde 2, paralelin bir eğrilik çizgisi olduğunu gösterir.
:::

::: solution exr:gmap-ellipsoid-umbilics
1. $F(\boldsymbol{\alpha}(t)) = 1$ eşitliğinin türevleri $\langle \nabla F, \boldsymbol{\alpha}' \rangle = 0$ ve $\boldsymbol{\alpha}'^{\mathsf T} D^2F\,\boldsymbol{\alpha}' + \langle \nabla F, \boldsymbol{\alpha}'' \rangle = 0$'dır, burada $D^2F = 2\,\mathrm{diag}(1/a^2, 1/b^2, 1/c^2)$. $\lVert \nabla F \rVert$'ye bölün. @thm:gmap-meusnier ile $\langle \boldsymbol{\alpha}''(0), \mathbf{N} \rangle = II_{\mathbf{p}}(\mathbf{w})$, yani $II_{\mathbf{p}}(\mathbf{w}) = -2Q(\mathbf{w})/\lVert \nabla F(\mathbf{p}) \rVert$.
2. Madde 1 gereğince $II_{\mathbf{p}}$, ancak ve ancak $Q$ da öyleyse $\lVert \mathbf{w} \rVert^2$'nin bir katıdır. $\mathbb{R}^3$ üzerinde $Q(\mathbf{w})/\lVert \mathbf{w} \rVert^2$ oranı $1/a^2$ ile $1/c^2$ arasında değerler alır. $\mathbf{0}$'dan geçen her düzlem, $w_3 = 0$ düzlemini ve $w_1 = 0$ düzlemini sıfırdan farklı vektörlerde keser. Birinci düzlemde oran en çok $1/b^2$, ikincide en az $1/b^2$'dir. Oran $T_{\mathbf{p}}S$ üzerinde sabitse bu, $\mu = 1/b^2$ olmasını zorunlu kılar.
3. $Q(\mathbf{w}) - \lVert \mathbf{w} \rVert^2/b^2 = \gamma w_3^2 - \beta w_1^2$ olur, burada $\beta = 1/b^2 - 1/a^2 > 0$ ve $\gamma = 1/c^2 - 1/b^2 > 0$. Bu, $(\sqrt\gamma\,w_3 - \sqrt\beta\,w_1)(\sqrt\gamma\,w_3 + \sqrt\beta\,w_1)$ çarpımıdır, bu yüzden $y$ ekseninden geçen iki düzlemin birleşimi üzerinde sıfır olur. Üzerinde sıfır olduğu bir teğet düzlem bunlardan biridir, yani $\nabla F(\mathbf{p})/2 = (x/a^2, y/b^2, z/c^2)$ vektörü $t(\pm\sqrt\beta, 0, \sqrt\gamma)$ vektörünün bir katıdır. Böylece $y = 0$, $x = \pm a^2 t\sqrt\beta$ ve $z = c^2 t\sqrt\gamma$. $S$'nin denklemi $t^2(a^2\beta + c^2\gamma) = 1$ verir, burada $a^2\beta + c^2\gamma = (a^2 - c^2)/b^2$. O zaman $x^2 = a^4\beta b^2/(a^2 - c^2) = a^2(a^2 - b^2)/(a^2 - c^2)$ olur ve aynı biçimde $z^2 = c^2(b^2 - c^2)/(a^2 - c^2)$. Tersine, bu dört noktada $T_{\mathbf{p}}S$ iki düzlemden biridir ve nokta bir göbek noktasıdır.
:::

::: solution exr:gmap-euler1767
1. $k_n = \ell\cos^2\phi + 2m\cos\phi\sin\phi + n\sin^2\phi$. İki kat açı formülleriyle bu, $L = (\ell + n)/2$, $M = (\ell - n)/2$, $N = m$ olmak üzere $L + M\cos 2\phi + N\sin 2\phi$ olur.
2. $\rho > 0$ için $(M, N) = \rho(\cos 2\phi_0, \sin 2\phi_0)$ yazın. O zaman $k_n = L + \rho\cos(2\phi - 2\phi_0)$ olur, en büyük değeri $\phi_0$'da, en küçük değeri $\phi_0 + \pi/2$'de alır. Euler formülü için $\phi$ açısını, eğriliği en büyük olan kesitten ölçün. O zaman $1/r = (f + g + (f - g)\cos 2\phi)/(2fg) = \cos^2\phi/g + \sin^2\phi/f$ olur. Bu, $k_1 = 1/g$ ve $k_2 = 1/f$ ile @eq:gmap-euler formülüdür.
3. $2\phi$ değerleri $0^\circ$, $120^\circ$, $240^\circ$'dir. Bunlar üzerinde $\cos 2\phi$, $\sin 2\phi$ ve $\cos 2\phi\sin 2\phi$ toplamları $0$, $\cos^2 2\phi$ ve $\sin^2 2\phi$ toplamları $3/2$'dir. Bu yüzden $L = (c_0 + c_1 + c_2)/3$, $M = (2c_0 - c_1 - c_2)/3$ ve $N = (c_1 - c_2)/\sqrt3$.
:::

::: solution exr:gmap-meusnier1785
1. Eğik düzlem $\mathbf{T}$ ve $\mathbf{n}$ vektörlerini içerir. Teğet düzlemle yaptığı açı, $\mathbf{n}$ ile $T_{\mathbf{p}}S$ içinde $\mathbf{T}$'ye ortogonal olan doğru arasındaki açıdır ve bu açı $\pi/2 - \theta$ ya da $\theta - \pi/2$'dir. Bu yüzden $\sin\omega = \lvert\cos\theta\rvert$. @thm:gmap-meusnier ile $\lvert k_n \rvert = \kappa\lvert\cos\theta\rvert$, yani $1/R' = \sin\omega/R$, bu da $R = R'\sin\omega$ demektir.
2. Paralel doğrultusundaki normal düzlem yataydır ve kesitin, eğik düzlemin yatay doğruları boyunca uzanan yarı küçük ekseni $r$'dir. Eğik düzlem yatay düzlemle $\pi/2 - \omega$ açısı yapar, bu yüzden yarı büyük eksen $r/\cos(\pi/2 - \omega) = r/\sin\omega$'dır. Orada teğet küçük eksene paralel olduğundan $\mathbf{p}$ noktası büyük eksenin bir ucudur. Yarı eksenleri $\alpha > \beta$ olan bir elipsin büyük ekseninin ucundaki eğriliği $\alpha/\beta^2$'dir, bu yüzden $R = \beta^2/\alpha = r\sin\omega$. Normal kesit yarıçapı $R' = r$ olan çemberdir ve $R = R'\sin\omega$.
3. Bu, @thm:gmap-umbilical teoremidir. İfade, iki yarıçapın da sonsuz olduğu düzlemi dışarıda bırakır.
:::

::: solution exr:gmap-dupin1813
1. @prop:gmap-dupin ile gösterge, $\mathbf{T}$ ışınını $1/\sqrt{\lvert k_n(\mathbf{T}) \rvert}$ uzaklığında keser. Bunun karesi, normal kesitin eğrilik yarıçapı $1/\lvert k_n(\mathbf{T}) \rvert$'dir.
2. $W$ öz-eşlenik olduğundan eşleniklik bağıntısı simetriktir. Asli doğrultular için $\langle W\mathbf{e}_1, \mathbf{e}_2 \rangle = k_1\langle \mathbf{e}_1, \mathbf{e}_2 \rangle = 0$. Bir asimptotik doğrultuda $\langle W\mathbf{T}, \mathbf{T} \rangle = II(\mathbf{T}) = 0$.
3. $\mathbf{p}$ noktasında $\langle \mathbf{a}, \mathbf{b} \rangle_{II} = \langle W\mathbf{a}, \mathbf{b} \rangle$ formu, $k_1, k_2 > 0$ olduğundan bir iç çarpımdır. $\mathbf{w}_i/\sqrt{k_n(\mathbf{w}_i)}$ vektörleri bu iç çarpıma göre ortonormaldir, $\mathbf{e}_i/\sqrt{k_i}$ vektörleri de öyledir. $W^{-1}$ dönüşümü bu iç çarpıma göre öz-eşleniktir ve $\langle W^{-1}\mathbf{a}, \mathbf{a} \rangle_{II} = \lVert \mathbf{a} \rVert^2$. $W^{-1}$'in izi, herhangi bir $\mathbf{a}_1, \mathbf{a}_2$ ortonormal tabanı üzerinde $\langle W^{-1}\mathbf{a}_i, \mathbf{a}_i \rangle_{II}$ toplamıdır. İki tabanla bu, $1/k_n(\mathbf{w}_1) + 1/k_n(\mathbf{w}_2) = 1/k_1 + 1/k_2$ verir.
:::

::: solution exr:gmap-ellipsoid-compute
1. Izgarada $k_1k_2$ ile $K$ arasındaki en büyük fark $1.7 \cdot 10^{-7}$'dir. Bu, @alg:gmap-principal algoritmasının öngördüğü gibi, $h = 10^{-4}$ ile ikinci farkların hatasıdır.
2. En küçük $k_1 - k_2 \approx 0.0070$ değeri $u \approx 6.2753$, $v \approx 0.6519$ noktasında, yani $(2.3848, -0.0125, 0.6067)$ noktasındadır. $(3\sqrt{5/8}, 0, \sqrt{3/8}) \approx (2.3717, 0, 0.6124)$ göbek noktasında $v \approx 0.6591$ ve $k_1 = k_2 = -0.375$'tir. Izgaranın $u$ ve $v$ adımları $0.0157$'dir, bu yüzden göbek noktasına tam isabet etmez ve $k_1 - k_2$ ondan uzaklıkla doğrusal olarak büyür.
3. En küçük $k_2$ değeri $-2.99767$, en büyük $k_1$ değeri $-0.111114$'tür. Haritanın normali dışa baktığından iki eğrilik de negatiftir. En uzun eksenin $(\pm 3, 0, 0)$ ucunda $xz$ düzlemindeki normal kesit, yarı eksenleri $3$ ve $1$ olan elipstir ve o uçtaki eğriliği $a/c^2 = 3$'tür. $(0, 0, \pm 1)$ noktalarında aynı elipsin eğriliği $c/a^2 = 1/9$'dur. Izgara bu noktalara yaklaşır ama onlara ulaşmaz.
:::

::: solution exr:gmap-lean
Simetrik bir matris için diskriminant $(a + c)^2 - 4(ac - b^2) = (a - c)^2 + 4b^2$'dir, bu yüzden `nlinarith` birinci hedefi bu kareler ile kapatır. İkincisi için $\cos(\theta + \pi/2) = -\sin\theta$ ve $\sin(\theta + \pi/2) = \cos\theta$'dır, geri kalanı $(k_1 + k_2)(\sin^2\theta + \cos^2\theta - 1) = 0$'dır.

```lean
example (a b c k₁ k₂ θ : ℝ) :
    0 ≤ (Matrix.trace !![a, b; b, c]) ^ 2 - 4 * Matrix.det !![a, b; b, c] ∧
      (k₁ * Real.cos θ ^ 2 + k₂ * Real.sin θ ^ 2)
        + (k₁ * Real.cos (θ + Real.pi / 2) ^ 2 + k₂ * Real.sin (θ + Real.pi / 2) ^ 2) = k₁ + k₂ := by
  constructor
  · simp only [Matrix.trace_fin_two_of, Matrix.det_fin_two_of]
    nlinarith [sq_nonneg (a - c), sq_nonneg b]
  · rw [Real.cos_add_pi_div_two, Real.sin_add_pi_div_two]
    linear_combination (k₁ + k₂) * Real.sin_sq_add_cos_sq θ
```
:::
