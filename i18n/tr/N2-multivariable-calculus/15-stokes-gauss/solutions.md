---
title: Çözümler
source: content/N2-multivariable-calculus/15-stokes-gauss/solutions.md
source_hash: "dde7a1a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sg-curl-div
1. $\operatorname{curl} \mathbf{F} = (x - x, \ y - y, \ z - z) = \mathbf{0}$ ve $\operatorname{div} \mathbf{F} = 0$. Aslında $\mathbf{F} = \nabla(xyz)$ olur. $\mathbf{G}$ için $\operatorname{curl} \mathbf{G} = (0 - 0, \ 0 - 0, \ -2y - 0) = (0, 0, -2y)$ ve $\operatorname{div} \mathbf{G} = 2x - 2x + 1 = 1$ bulunur.
2. $F_1 = F_2 = 0$ ve $F_3 = f$ ile @eq:sg-curl bize $(f_y - 0, \ 0 - f_x, \ 0 - 0) = (f_y, -f_x, 0)$ verir. Bunun $\nabla f = (f_x, f_y, 0)$ ile iç çarpımı $f_y f_x - f_x f_y = 0$ olur.
:::

::: answer chk:sg-stokes-patch
1. $\operatorname{curl} \mathbf{F} = (0, 0, 2)$ ve $\mathbf{r}_\varphi \times \mathbf{r}_\theta = \sin\varphi \, \mathbf{r}$ olduğundan akı $\int_0^{2\pi} \int_0^{\pi/2} 2 \cos\varphi \sin\varphi \, d\varphi \, d\theta = 2\pi$ olur. $\varphi = 0$ kenarı kuzey kutbuna gider ve orada $\mathbf{r}_\theta = \mathbf{0}$ olduğundan 0 verir. $\theta = 0$ ve $\theta = 2\pi$ kenarları aynı yarım meridyene gider ve zıt yönlerde dolaşılır, bu yüzden birbirini götürür. $\varphi = \pi/2$ kenarı ekvatordur, $\theta$ artarak dolaşılır ve orada $\oint -y \, dx + x \, dy = 2\pi$ olur.
2. $\mathbf{r}_u = (0, 1, 0)$ ve $\mathbf{r}_v = (1, 0, 0)$ olduğundan $\mathbf{r}_u \times \mathbf{r}_v = (0, 0, -1)$ olur. Karenin sınırı $(0, 0, 0)$, $(0, 1, 0)$, $(1, 1, 0)$ ve $(1, 0, 0)$ noktalarından bu sırayla geçer. Bu, yukarıdan bakınca saat yönündedir. Aşağıdan, yani normalin ucundan bakınca saat yönünün tersinedir ve sağ el kuralının istediği budur.
:::

::: answer chk:sg-stokes-surface
1. Teneke kutu kapalı bir yüzeydir, bu yüzden @eq:sg-closed-curl $C^1$ sınıfından her vektör alanı için 0 verir. Vektör alanını hesaplamak gerekmez.
2. $(1, 0, 0)$ noktasında normal $\mathbf{e}_1$'dir. Alt çemberde yüzey yukarıdadır, bu yüzden $\mathbf{e}_1 \times \mathbf{v}$ yukarı bakmalıdır ve $\mathbf{v} = \mathbf{e}_2$ olur: alt çember yukarıdan bakınca saat yönünün tersine dolaşılır. Üst çemberde $\mathbf{e}_1 \times \mathbf{v}$ aşağı bakmalıdır, bu yüzden $\mathbf{v} = -\mathbf{e}_2$ olur ve üst çember yukarıdan bakınca saat yönünde dolaşılır.
:::

::: answer chk:sg-gauss
1. $\operatorname{div} \mathbf{F} = y + z + x$ olur ve üç terimin her birinin küp üzerindeki integrali $1/2$'dir, bu yüzden akı $3/2$'dir.
2. $x = 0$ düzlemindeki yüzün noktalarında $x = 0$'dır ve normal $-\mathbf{e}_1$'dir, bu yüzden $\mathbf{x} \cdot \mathbf{n} = -x = 0$ olur. Aynısı $y = 0$ ve $z = 0$ düzlemlerindeki yüzler için de geçerlidir: yer vektörü yüzün içindedir. $x + y + z = 1$ yüzünde $\mathbf{n} = (1, 1, 1)/\sqrt{3}$ ve $\mathbf{x} \cdot \mathbf{n} = 1/\sqrt{3}$ olur. Bu yüz kenarı $\sqrt{2}$ ve alanı $\sqrt{3}/2$ olan bir eşkenar üçgendir. Böylece hacim $\frac{1}{3} \cdot \frac{1}{\sqrt{3}} \cdot \frac{\sqrt{3}}{2} = \frac{1}{6}$ olur.
:::

::: answer chk:sg-general
1. Gauss teoremiyle: $\operatorname{div} \mathbf{F} = 3$ olduğundan akı $3 \cdot \frac{4\pi}{3}(27 - 1) = 104\pi$ olur. Doğrudan: dış kürede $\mathbf{F} \cdot \mathbf{n} = 3$ ve kürenin alanı $36\pi$'dir, bu $108\pi$ verir. İç kürede $E$'nin dış normali orijine bakar, bu yüzden $\mathbf{F} \cdot \mathbf{n} = -1$ ve kürenin alanı $4\pi$'dir, bu $-4\pi$ verir. Toplam $104\pi$ olur.
2. Evet. Orijin kutunun içinde değildir, bu yüzden $\mathbf{E}$, kutuyu içeren bir açık küme üzerinde $C^1$ sınıfındandır ve orada $\operatorname{div} \mathbf{E} = 0$ olur. @thm:gauss-box gereğince akı 0'dır.
:::

::: answer chk:sg-applications
1. Küpten çıkan toplam akı, @prop:sg-gauss-law gereğince $4\pi q$'dur. Altı yüz eştir ve yük merkezdedir, bu yüzden her yüze aynı akı düşer: $4\pi q/6 = 2\pi q/3$.
2. $\operatorname{div} \mathbf{u} = 1 + 1 - 2 = 0$ olur. Sabit bir $\rho$ ile süreklilik denklemi @eq:sg-continuity, $\rho \operatorname{div} \mathbf{u} = 0$ biçimine gelir ve bu sağlanır. Yani evet.
:::

::: answer chk:sg-identities
1. $\operatorname{curl} \mathbf{F} = (0 - 2yz, \ 0 - z, \ 0 - x^2) = (-2yz, \ -z, \ -x^2)$ olur. Bunun diverjansı $0 + 0 + 0 = 0$'dır.
2. $\operatorname{div} \mathbf{G} = 0 + 0 + 0 = 0$ olur. Formül $A_1 = \int_0^z t \, dt - \int_0^y x \, ds = z^2/2 - xy$ ve $A_2 = -\int_0^z y \, dt = -yz$ verir. Sonra $\operatorname{curl}(A_1, A_2, 0) = (0 + y, \ z - 0, \ 0 + x) = (y, z, x)$ olur.
:::

## Alıştırmalar

::: solution exr:sg-compute
1. $\operatorname{curl} \mathbf{F} = (0 - y, \ 0 - z, \ 0 - x) = (-y, -z, -x)$ ve $\operatorname{div} \mathbf{F} = y + z + x$.
2. $\operatorname{curl} \mathbf{F} = (0, \ 0, \ e^x \cos y - e^x \cos y) = \mathbf{0}$ ve $\operatorname{div} \mathbf{F} = e^x \sin y - e^x \sin y + 1 = 1$.
3. $\boldsymbol{\omega} \times \mathbf{x} = (\omega_2 z - \omega_3 y, \ \omega_3 x - \omega_1 z, \ \omega_1 y - \omega_2 x)$ olur. Rotasyonelin ilk bileşeni $\partial_y(\omega_1 y - \omega_2 x) - \partial_z(\omega_3 x - \omega_1 z) = 2\omega_1$'dir ve diğer ikisi de aynı biçimde bulunur, bu yüzden $\operatorname{curl} \mathbf{F} = 2\boldsymbol{\omega}$ olur. $i$'nci bileşen $x_i$ içermediğinden diverjans 0'dır. Bu, her eksen için @ex:sg-rotation örneğindeki durumdur.
4. $\partial \rho / \partial x = x/\rho$ olduğundan $\partial_x (f(\rho) x) = f'(\rho) x^2/\rho + f(\rho)$ olur. Üç koordinat üzerindeki toplam $\operatorname{div} \mathbf{F} = \rho f'(\rho) + 3 f(\rho)$'dur. Rotasyonelin ilk bileşeni $\partial_y(f z) - \partial_z(f y) = f' (yz - zy)/\rho = 0$ olur ve böylece $\operatorname{curl} \mathbf{F} = \mathbf{0}$ çıkar. Diverjans, $\rho f' + 3f = 0$ olduğunda 0'dır. $\rho^2$ ile çarpın: bu $(\rho^3 f)' = 0$ olur, yani $f = c/\rho^3$ bulunur. Bu, ters kare alanı ve katlarıdır.
:::

::: solution exr:sg-gauss-flux
1. $\operatorname{div} \mathbf{F} = 3(x^2 + y^2 + z^2)$ olur. Küresel koordinatlarda yuvar üzerindeki integral $\int_0^1 3\rho^2 \cdot 4\pi \rho^2 \, d\rho = 12\pi/5$'tir.
2. $\operatorname{div} \mathbf{F} = 3$ ve hacim 6'dır, bu yüzden akı 18'dir.
3. $\operatorname{div} \mathbf{F} = 0 + 0 + 0 = 0$ olduğundan akı 0'dır.
4. $\operatorname{div} \mathbf{F} = 3$ ve hacim $2\pi$'dir, bu yüzden akı $6\pi$'dir.
:::

::: solution exr:sg-stokes-plane
1. $(\mathbf{e}_2 - \mathbf{e}_1) \times (\mathbf{e}_3 - \mathbf{e}_2) = (-1, 1, 0) \times (0, -1, 1) = (1, 1, 1)$. Kenar bu vektörün çevresinde saat yönünün tersine döner, bu yüzden $\mathbf{n} = (1, 1, 1)/\sqrt{3}$ olur.
2. $\operatorname{curl} \mathbf{F} = (1, 1, 1)$ olduğundan $\operatorname{curl} \mathbf{F} \cdot \mathbf{n} = \sqrt{3}$ olur. Üçgenin alanı $\sqrt{3}/2$'dir ve dolaşım $\sqrt{3} \cdot \sqrt{3}/2 = 3/2$ olur.
3. $\mathbf{r}(t) = (1 - t, \ t, \ 0)$ ile $\mathbf{F} = (0, \ 1 - t, \ t)$ ve $\mathbf{r}' = (-1, 1, 0)$ bulunur, bu yüzden integral $\int_0^1 (1 - t) \, dt = 1/2$ olur. $(x, y, z) \mapsto (z, x, y)$ dönüşümü $\mathbf{e}_1$'i $\mathbf{e}_2$'ye, $\mathbf{e}_2$'yi $\mathbf{e}_3$'e ve $\mathbf{e}_3$'ü $\mathbf{e}_1$'e götürür ve $\mathbf{F}$ bu dönüşümle değişmez. Yani üç kenar aynı integrali verir ve toplam $3/2$ olur.
:::

::: solution exr:sg-orientation
1. $(1, 0, 0)$ noktasında dış normal $\mathbf{e}_1$'dir ve yüzey aşağıdadır, bu yüzden $\mathbf{e}_1 \times \mathbf{v} = -\mathbf{e}_3$ ve $\mathbf{v} = -\mathbf{e}_2$ olur. Çember saat yönünde dolaşılır.
2. $(1, 0, 0)$ noktasında $-\mathbf{e}_3 \times \mathbf{v}$ vektörü merkeze, yani $-\mathbf{e}_1$'e bakmalıdır. Bu $\mathbf{v} = -\mathbf{e}_2$ verir ve çember saat yönünde dolaşılır.
3. Dış çember saat yönünün tersine, iç çember saat yönünde dolaşılır; Bölüm 13'teki delikli bölgelerde olduğu gibi.
4. Normal yukarı bakar ve kenar, 1 yüksekliğindeki $x^2 + y^2 = 1$ çemberidir. Saat yönünün tersine dolaşılır.
:::

::: solution exr:sg-inverse-square
1. Orijin yuvarın içinde değildir, bu yüzden $\mathbf{E}$ yuvarın yakınında $C^1$ sınıfındandır ve orada diverjansı 0'dır. @thm:gauss-general gereğince akı 0'dır.
2. Küp orijini içerir. Tek bir $q = 1$ yüküyle @prop:sg-gauss-law gereğince akı $4\pi$'dir. Altı yüz simetri nedeniyle eşit pay alır, bu yüzden her yüze $2\pi/3$ düşer.
3. $z = 1$ yüzünde normal $\mathbf{e}_3$'tür ve $\mathbf{E} \cdot \mathbf{n} = (x^2 + y^2 + 1)^{-3/2}$ olur. Böylece madde 2 gereğince $\int_{-1}^{1} \int_{-1}^{1} (x^2 + y^2 + 1)^{-3/2} \, dx \, dy = 2\pi/3$ olur.
4. Elipsoit orijini içerir, bu yüzden madde 2'deki gibi akı $4\pi$'dir.
:::

::: solution exr:sg-hemisphere
1. $(0, 0, 1) \cdot \sin\varphi \, \mathbf{r} = \sin\varphi \cos\varphi$ olur ve $\int_0^{2\pi} \int_0^{\pi/2} \sin\varphi \cos\varphi \, d\varphi \, d\theta = 2\pi \cdot \frac{1}{2} = \pi$ bulunur.
2. Çember üzerinde $\mathbf{r}(t) = (\cos t, \sin t, 0)$ olduğundan $\mathbf{F} = (0, \cos t, \cos t \sin t)$ ve $\mathbf{r}' = (-\sin t, \cos t, 0)$ olur. İntegral $\int_0^{2\pi} \cos^2 t \, dt = \pi$'dir.
3. Alt yarıda $\varphi$, $\pi/2$'den $\pi$'ye gider ve $\int_{\pi/2}^{\pi} \sin\varphi \cos\varphi \, d\varphi = -1/2$ olur. Akı $-\pi$'dir. İki yarı birim küreyi, yani kapalı bir yüzeyi oluşturur, bu yüzden @eq:sg-closed-curl gereğince toplam 0'dır. Başka bir bakış: iki yarının ekvatora indüklediği yönlendirmeler zıttır, bu yüzden iki eğrisel integral birbirini götürür.
:::

::: solution exr:sg-product-rules
1. Çarpım kuralı gereğince $\partial_i(f F_i) = (\partial_i f) F_i + f \partial_i F_i$ olur. İlk kuralı elde etmek için $i$ üzerinden toplayın. $\operatorname{curl}(f\mathbf{F})$ vektörünün ilk bileşeni şudur:
$$ \partial_y(f F_3) - \partial_z(f F_2) = (f_y F_3 - f_z F_2) + f(\partial_y F_3 - \partial_z F_2) , $$
bu da $\nabla f \times \mathbf{F} + f \operatorname{curl} \mathbf{F}$ vektörünün ilk bileşenidir. Diğer bileşenler de aynı biçimde bulunur.
2. $f = \rho^{-3}$ ile $\nabla f = -3\rho^{-4} \, \mathbf{x}/\rho = -3\rho^{-5} \mathbf{x}$ ve $\operatorname{div} \mathbf{x} = 3$ olur. Böylece $\operatorname{div}(\rho^{-3} \mathbf{x}) = -3\rho^{-5} \rho^2 + 3\rho^{-3} = 0$ çıkar.
3. İlk kuralı $\mathbf{F} = \nabla g$ için uygulayın ve $\operatorname{div} \nabla g = \Delta g$ eşitliğini kullanın.
:::

::: solution exr:sg-volume-flux
1. $\mathbf{r}_\varphi = (a \cos\varphi \cos\theta, \ b \cos\varphi \sin\theta, \ -c \sin\varphi)$ ve $\mathbf{r}_\theta = (-a \sin\varphi \sin\theta, \ b \sin\varphi \cos\theta, \ 0)$ olur. Vektörel çarpımları $(bc \sin^2\varphi \cos\theta, \ ac \sin^2\varphi \sin\theta, \ ab \sin\varphi \cos\varphi)$'dir ve $E$'nin dışına bakar. $\mathbf{r}$ ile iç çarpımı $abc \sin^3\varphi + abc \sin\varphi \cos^2\varphi = abc \sin\varphi$ olur. Böylece $\operatorname{vol}(E) = \frac{1}{3} \int_0^{2\pi} \int_0^\pi abc \sin\varphi \, d\varphi \, d\theta = \frac{4}{3} \pi abc$ bulunur.
2. Eğri yan yüz $\mathbf{r}(s, \theta) = (s \cos\theta, \ s \sin\theta, \ s)$ dönüşümünün görüntüsüdür ve $\mathbf{x} = s \, \mathbf{r}_s$ ona teğettir. Bu yüzden orada $\mathbf{x} \cdot \mathbf{n} = 0$ olur. Üstteki diskte $\mathbf{n} = \mathbf{e}_3$ ve $\mathbf{x} \cdot \mathbf{n} = h$ olur, diskin alanı da $\pi h^2$'dir. Hacim $\frac{1}{3} h \cdot \pi h^2 = \pi h^3/3$ olur.
:::

::: solution exr:sg-box-compute
1. Akı tarafı her $m$ için 48 verir. $x$'in sabit olduğu yüzlerde integrand $F_1 = x^3$ bir sabittir ve diğer yüzler için de aynısı geçerlidir, bu yüzden yüzlerde orta nokta kuralının hatası yoktur. $3x^2 + 3y^2 + 2z$ diverjansı sabit değildir ve orta nokta kuralı, $h$ genişliğindeki bir hücre üzerinde $x^2$'nin integralini $h^3/12$ hatasıyla hesaplar. Kutu üzerinde toplanınca bu $48 - 7.5/m^2$ değerini verir: 47.7, 47.925, 47.98125 ve 47.9953125. $m$ iki katına çıkınca hata dörtte birine iner.
2. İki taraf da $3(1 - \cos 1.5) - (e - e^{-1})(2 \sin 2 - \sin 3.5 - \sin 0.5) \approx -1.18428$ değerine yakınsar. Diverjansın integrali yaklaşık $-1.15778$, $-1.17763$, $-1.18262$ ve $-1.18386$ verir ve akı tarafının hataları aynı büyüklüktedir. İki hata da $1/m^2$ gibi azalır.
3. Akı tarafı $4\pi \approx 12.566$ değerine yakınsar ama diverjansın integrali 0'a yakındır, çünkü diverjans her orta noktada 0'dır. Vektör alanı orijinde $C^1$ sınıfından değildir, bu yüzden @thm:gauss-box uygulanmaz. Bütün akı orijindeki nokta yükten gelir ve hiçbir orta nokta onu görmez.
:::

## İpuçları

::: hint exr:sg-stokes-graph
1. $\mathbf{r}(t) = (x(t), y(t), f(x(t), y(t)))$ ifadesini eğrisel integralde yerine koyun; o zaman $z' = f_x x' + f_y y'$ olur.
2. $p(x, y) = P + R_3 f_x$ ve $q(x, y) = Q + R_3 f_y$ olsun. O zaman $q_x = Q_x + Q_z f_x + (R_{3,x} + R_{3,z} f_x) f_y + R_3 f_{yx}$ olur ve $p_y$ aynısıdır, yalnız $x$ ile $y$ yer değiştirir. Schwarz teoremi (@thm:schwarz) $R_3 f_{xy}$ terimini ortadan kaldırır.
3. $q_x - p_y = -(R_{3,y} - Q_z) f_x - (P_z - R_{3,x}) f_y + (Q_x - P_y)$ bulmalısınız ve bu, $\operatorname{curl} \mathbf{F} \cdot (-f_x, -f_y, 1)$'dir.
:::

::: hint exr:sg-gauss-graphs
1. Yan duvarın normali $(\gamma_2', -\gamma_1', 0)$ ya da onun negatifidir, bu yüzden üçüncü bileşeni 0'dır.
2. Üçüncü bileşen için @thm:gauss-elementary ispatı yalnızca $z$ yönündeki betimlemeyi kullanır. Bu ispatı madde 1'deki yan duvarla ayrıntılı yazın.
3. $D$ birim disktir. İki taraf da $\pi$'ye eşittir: hacim $\iint_D (2 - 2r^2) \, dA = \pi$'dir, üst yüz $\iint_D (2 - r^2) \, dA = 3\pi/2$ verir ve alt yüz $-\iint_D r^2 \, dA = -\pi/2$ verir.
:::

::: hint exr:sg-green-identities
1. $f \nabla g$ vektör alanına @thm:gauss-general uygulayın ve @exr:sg-product-rules alıştırmasının 3. maddesini kullanın.
2. Madde 1'de $f$ ile $g$'nin yerini değiştirin ve taraf tarafa çıkarın.
3. Madde 1'i $g = f$ ile kullanın. O zaman $\iiint_E \lVert \nabla f \rVert^2 \, dV = 0$ olur, yani $E$ üzerinde $\nabla f = \mathbf{0}$'dır ve $f$, bağlantılı $E$ kümesi üzerinde sabittir. İki harmonik fonksiyon için bunu farklarına uygulayın.
:::

::: hint exr:sg-wire
1. Bu, Bölüm 13'teki açı alanının (@eq:green-angle-field) üçüncü bileşeni 0 olan biçimidir.
2. $\mathbf{r}(s, t) = \big( (1 + s(1 + \cos 3t)) \cos t, \ (1 + s(1 + \cos 3t)) \sin t, \ s \sin 3t \big)$ alın. Bunun $z$ eksenine uzaklığı en az 1'dir.
3. Rotasyonel görüntünün yakınında $\mathbf{0}$'dır, bu yüzden akı 0'dır. Dikdörtgenin $t = 0$ ve $t = 2\pi$ kenarları aynı eğriye gider ve zıt yönlerde dolaşılır. $s = 1$ kenarı $C$ etrafındaki dolaşımı, $s = 0$ kenarı ise çember etrafındaki dolaşımın eksisini verir.
:::

::: hint exr:sg-gauss-lean
`f x = ![F₁ x, F₂ x, F₃ x]` ve `f' x = fderiv ℝ f x` alın, kötü küme de `s = ∅` olsun. O zaman `∑ i, f' x (e i) i` diverjanstır. Süreklilik varsayımı `ContDiff.continuous` ile, türev varsayımı `ContDiff.differentiable` ve `DifferentiableAt.hasFDerivAt` ile, integrallenebilirlik ise `ContinuousOn.integrableOn_Icc` ile sağlanır.
:::

::: hint exr:sg-gauss-charge
1. Sabit bir $\mathbf{y} \in B$ için $(\mathbf{x} - \mathbf{y})/\lVert \mathbf{x} - \mathbf{y} \rVert^3$ alanının $\partial W$'den dışarı akısı (içteki integral), @prop:sg-gauss-law gereğince $4\pi$'dir. İntegrand kompakt $\partial W \times B$ kümesi üzerinde süreklidir, bu yüzden integrallerin sırası değiştirilebilir.
2. $\mathbf{E}(T\mathbf{x})$ integralinde $\mathbf{y} = T\mathbf{z}$ yerine koyun; burada $\lvert \det T \rvert = 1$ ve $\rho(T\mathbf{z}) = \rho(\mathbf{z})$'dir. Sonra $\mathbf{x}$'i sabit bırakan dönmeleri kullanın: $\mathbf{E}(\mathbf{x})$ vektörünü hepsi sabit tutar, bu yüzden vektör $\mathbf{x}$'ten geçen doğrunun üzerindedir.
3. $r$ yarıçaplı küreden dışarı akı $4\pi r^2 g(r)$'dir. Madde 1 $4\pi q$ verir, bu yüzden $g(r) = q/r^2$ olur.
:::
