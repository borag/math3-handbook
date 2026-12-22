---
title: Alıştırmalar
source: content/N4-ordinary-differential-equations/11-phase-plane/exercises.md
source_hash: "4202ad2a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:phpl-nullclines-three {level=1}
Her sistem için sıfır eğimli eğrileri ve denge noktalarını bulun. Sıfır eğimli eğrilerin düzlemi ya da kadranı kestiği her bölgede $x'$ ve $y'$ işaretlerini verin.

1. $x' = x - y$, $y' = 1 - x^2$.
2. $x' = y$, $y' = -x - y$.
3. Kapalı $x, y \ge 0$ kadranı üzerinde $x' = x (1 - x - y)$, $y' = y (x - \frac12)$.
:::

::: exercise exr:phpl-pendulum-energy {level=1}
$x'' + \sin x = 0$ sarkacını ele alın.

1. $y = x'$ olmak üzere $E = \frac12 y^2 - \cos x$ niceliğinin her çözüm boyunca sabit olduğunu gösterin.
2. Sarkaç en alt noktadan, $x(0) = 0$ ve $y(0) = 1$ hızıyla başlıyor. Hangi genliğe kadar salınır?
3. En alt noktadaki hangi $y(0)$ hızları için sarkaç tepeden aşar? $E$'nin hangi düzeyi ayırıcı eğrileri içerir?
:::

::: exercise exr:phpl-saddle-index {level=1}
$\gamma(s) = (\cos 2\pi s, \sin 2\pi s)$ birim çember olsun.

1. $\mathbf{f}(x, y) = (x, -y)$ için $\mathbf{f} \circ \gamma$ eğrisinin sürekli bir açısını yazarak @def:phpl-index-curve ile $I_{\mathbf{f}}(\gamma)$ değerini hesaplayın.
2. Aynısını, ayırıcı eğrileri köşegenler olan bir eyer olan $\mathbf{f}(x, y) = (y, x)$ için yapın.
3. Her iki sonucu @prop:phpl-index-types ile karşılaştırın.
:::

::: exercise exr:phpl-duffing-hand {level=2}
Sönümsüz Duffing denklemini, yani $x'' = x - x^3$ denklemini, $x' = y$, $y' = x - x^3$ sistemi olarak ele alın.

1. $V$ potansiyelini, denge noktalarını ve türlerini bulun, $V$'nin grafiğini çizin.
2. @fig:phpl-potential içindeki gibi, enerji düzeylerinden yararlanarak faz portresini elle çizin. Hangi yörüngeler sekiz şeklini oluşturur ve $x$ eksenini nerede keser?
3. $E < 0$ ve $E > 0$ olan yörüngeleri ve topun bu yörüngeler üzerindeki hareketini anlatın.
4. Portreyi bir programla çizin, örneğin Go paketi `phase` içindeki `Portrait` ile, ve karşılaştırın. Sonra @eq:phpl-duffing içindeki sönümü ekleyin ve @fig:phpl-duffing ile karşılaştırın.
:::

::: exercise exr:phpl-lv-averages {level=2}
$x' = x(4 - 2y)$, $y' = y(-3 + x)$ sistemini ele alın.

1. Açık kadrandaki $\mathbf{p}$ denge noktasını ve @eq:phpl-lv-integral içindeki $H$ ilk integralini bulun.
2. Her çevrim boyunca $x$ ve $y$ değerlerinin ortalamalarını bulun ve bunların neden çevrime bağlı olmadığını açıklayın.
3. $\mathbf{p}$ noktasındaki Jacobi matrisini ve özdeğerlerini bulun, küçük çevrimlerin periyodunu tahmin edin.
4. Bir periyot boyunca $x'/x$ ortalamasının $0$ olduğunu gösterin ve bunu $y$ ortalaması için ikinci bir ispat vermekte kullanın.
:::

::: exercise exr:phpl-dulac-find {level=2}
$x' = y$, $y' = -x - y + x^2 + y^2$ sistemini ele alın.

1. Alanın diverjansını hesaplayın. $B = 1$ ile @thm:phpl-dulac neden kapalı yörüngeleri dışlamaz?
2. $B = e^{kx}$ deneyin ve $\operatorname{div}(B \mathbf{f})$ ifadesinin bütün düzlemde tek işaretli olması için $k$ değerini bulun.
3. Sistemin kapalı yörüngesi olmadığı sonucuna varın ve denge noktalarının kararlı bir odak ile bir eyer olduğunu kontrol edin.
:::

::: exercise exr:phpl-small-period {level=2}
$V$, $0$ noktasında minimumu olan bir potansiyel olsun. $T$, $x'' = -V'(x)$ denkleminin $(a, 0)$ noktasından geçen yörüngesinin @eq:phpl-period ile verilen periyodu olsun.

1. $V(x) = \frac12 \omega^2 x^2$ için her $a > 0$ genliğinde $T = 2\pi / \omega$ olduğunu gösterin.
2. $V(x) = \frac14 x^4$ için $x = a u$ yerine koymasıyla $T = \frac{4\sqrt2}{a} \int_0^1 \frac{du}{\sqrt{1 - u^4}}$ olduğunu gösterin. Küçük salınımların periyoduna ne olur?
3. $V'(0) = 0$ ve $V''(0) = \omega^2 > 0$ olan $C^3$ sınıfından bir $V$ için $a \to 0$ iken $T \to 2\pi/\omega$ olduğunu gösterin. Bu neden 2. maddeyle çelişmez?
:::

::: exercise exr:phpl-index-higher {level=2}
$z = x + iy$ ile yazılan her alan için $\mathbf{0}$ denge noktasının indisini hesaplayın.

1. $\mathbf{f}(z) = \bar z^2$, yani $(x^2 - y^2, -2xy)$.
2. $n \ge 1$ tam sayısı için $\mathbf{f}(z) = z^n$ ve $\mathbf{f}(z) = \bar z^n$.
3. $\mathbf{f}(x, y) = (x^2, -y)$. Alanı $\mathbf{0}$ yakınında çizin.
4. Bunlardan hiçbiri @prop:phpl-index-types ile neden çelişmez?
:::

::: exercise exr:phpl-lienard {level=2}
$g$, $C^1$ sınıfından olmak üzere $x'' + g(x) x' + x = 0$ denklemini $x' = y$, $y' = -x - g(x) y$ sistemi olarak ele alın.

1. Her yerde $g > 0$ ise kapalı yörünge olmadığını gösterin.
2. Rayleigh denklemi $x'' - (1 - x'^2) x' + x = 0$, $x' = y$, $y' = -x + y - y^3$ sistemine karşılık gelir. Bir kapalı yörüngenin $\mathbf{0}$ noktasını çevrelemesi gerektiğini ve $|y| < 1/\sqrt3$ şeridinde bulunamayacağını gösterin.
3. van der Pol denklemi ile Rayleigh denkleminin ilişkili olduğunu gösterin: $x$, Rayleigh denkleminin çözümüyse $u = \sqrt3 \, x'$ fonksiyonu $u'' - (1 - u^2) u' + u = 0$ denkleminin çözümüdür.
:::

::: exercise exr:phpl-compute {level=2 compute=true}
Seçtiğiniz bir düzlemsel sistemin portresini, sıfır eğimli eğrileri ve ayırıcı eğrileriyle birlikte bir programla çizin: @alg:phpl-portrait ile kendi Runge-Kutta çözücünüzü ya da Go paketi `phase` kullanın. İyi bir ilk seçim, $[-2\pi, 2\pi] \times [-3.5, 3.5]$ üzerinde sönümlü sarkaç $x' = y$, $y' = -\sin x - \frac12 y$ sistemidir.

1. Denge noktalarını, Jacobi matrislerini ve türlerini bulun.
2. Sıfır eğimli eğrileri, bir ızgaradan başlayan yörüngeleri ve her eyerin dört ayırıcı eğrisini çizin. Ayırıcı eğrileri eyerden başlayarak özvektörler boyunca zamanda ileri ve geri izleyin.
3. Her denge noktasının çevresindeki küçük bir çemberin indisini `Index` ve `Circle` ile kontrol edin.
4. Sönümlü sarkaç için, $(0, y_0)$ noktasından başlayan sarkacın tepeden aşması için gereken en küçük $y_0$ hızını bulun.
:::

::: exercise exr:phpl-lean {level=2 lean=true}
Sarkacın $H(x, y) = \frac12 y^2 - \cos x$ enerjisinin, $x' = y$, $y' = -\sin x$ sisteminin her çözümü boyunca $0$ türevine sahip olduğunu Lean'de `HasDerivAt` ve `ring` ile ispatlayın. Bunun $\mathbb{R}$ üzerinde tanımlı her çözüm boyunca sabit olduğunu çıkarın.
:::

::: lean exr:phpl-lean
:::

::: exercise exr:phpl-lv-logistic {level=3}
Av için lojistik bir terim içeren $x' = x(a - e x - b y)$, $y' = y(-c + d x)$ sistemini ele alın. Burada $a, b, c, d, e > 0$ ve $a d > c e$ olsun.

1. Sistemin açık $Q$ kadranında tek bir $\mathbf{p} = (x^*, y^*)$ denge noktası olduğunu gösterin.
2. $H(x, y) = d(x - x^* \log x) + b(y - y^* \log y)$ olsun. $Q$ içindeki her çözüm boyunca $\frac{d}{dt} H(x(t), y(t)) = -d e (x - x^*)^2$ olduğunu gösterin.
3. $Q$ içinde başlayan her çözümün $Q$'nun kompakt bir alt kümesinde kaldığını ve her $t \ge 0$ için var olduğunu gösterin.
4. Madde 2'den yararlanarak, @thm:phpl-dulac kullanmadan, $Q$ içinde kapalı yörünge olmadığını gösterin.
:::

::: exercise exr:phpl-fta {level=3}
$p(z) = z^n + a_{n-1} z^{n-1} + \dots + a_0$, $n \ge 1$ olan karmaşık katsayılı bir polinom olsun ve $\mathbb{R}^2 = \mathbb{C}$ üzerinde bir alan olarak okunsun.

1. $R > 1 + |a_0| + \dots + |a_{n-1}|$ olduğunda $|z| = R$ çemberi üzerinde $|p(z) - z^n| < |z^n|$ olduğunu gösterin.
2. @thm:phpl-index-homotopy ile, $R$ yarıçaplı çemberin $p$ alanına göre indisinin $n$ olduğunu gösterin.
3. @cor:phpl-index-disc sonucundan $p$ polinomunun bir sıfırı olduğunu çıkarın.
4. $p(z) = z^2 + 1$ için her sıfırın indisini @prop:phpl-index-types ile bulun ve @thm:phpl-index-sum sonucunu kontrol edin.
:::

::: exercise exr:phpl-orbit-count {level=3}
$\mathbf{f}$, $\mathbb{R}^2$ üzerinde $C^2$ sınıfından olsun ve sonlu sayıda denge noktası bulunsun, hepsinde $\det D\mathbf{f} \ne 0$ olsun.

1. Bir $\Gamma$ kapalı yörüngesi saat yönünde dolanılıyor. $\gamma$, onun ters yönde parametrizasyonu olsun. $I_{\mathbf{f}}(\gamma) = 1$ olduğunu gösterin.
2. Bir kapalı yörüngenin tek sayıda denge noktasını çevrelediğini, bunlardan indisi $+1$ olanların sayısının indisi $-1$ olanların sayısından tam $1$ fazla olduğunu gösterin.
3. @exr:phpl-duffing-hand içindeki $x' = y$, $y' = x - x^3$ sistemi için bir kapalı yörünge hangi denge noktası kümelerini çevreleyebilir? Orada bulduğunuz kapalı yörüngelerle karşılaştırın.
4. $x' = x^2 - 1$, $y' = -y(x^2 + 1)$ sisteminin denge noktalarını ve indislerini bulun. @thm:phpl-orbit-encloses hangi kapalı yörüngelere hâlâ izin verir? Bunları dışlayın.
:::

::: exercise exr:phpl-dulac-annulus {level=3}
$D = \{ \mathbf{x} : r_1 < \lVert \mathbf{x} - \mathbf{c} \rVert < r_2 \}$, $W$ içinde bir halka olsun ve $B$, $\mathbf{f}$ için $D$ üzerinde bir Dulac fonksiyonu olsun. $D$ içinde deliği çevreleyen iki ayrık basit kapalı eğrinin aralarında bir $A \subset D$ halkası sınırladığını ve Green teoreminin $A$ üzerinde iki sınır eğrisiyle birlikte geçerli olduğunu kullanabilirsiniz.

1. $D$ içindeki bir kapalı yörüngenin $\lVert \mathbf{x} - \mathbf{c} \rVert \le r_1$ deliğini çevrelediğini gösterin.
2. $D$ içinde en çok bir kapalı yörünge bulunduğunu gösterin.
3. $r > 1/\sqrt2$ bölgesinde birim çemberin @eq:phpl-ring sisteminin tek kapalı yörüngesi olduğunu gösterin.
:::

::: exercise exr:phpl-hopf {level=3}
Bu alıştırma @lem:phpl-hopf lemmasını Hopf yöntemiyle [@hopf1935] ispatlar. $\gamma \colon [0, 1] \to \mathbb{R}^2$ lemmadaki gibi olsun ve $1$ periyoduyla $\mathbb{R}$ üzerine genişletilsin. Parametreyi, $\gamma(0)$ noktası eğri üzerinde en küçük $y$ koordinatına sahip olacak biçimde seçin. O zaman $\gamma'(0)$ yataydır. $\gamma'(0)$'ın sağa baktığı, saat yönünün tersi durumunu alın. $T = \{ (s, t) : 0 \le s \le t \le 1 \}$ olsun ve $F$ şöyle tanımlansın:
$$ F(s, t) = \frac{\gamma(t) - \gamma(s)}{\lVert \gamma(t) - \gamma(s) \rVert} \ \text{şu değerler için:} \ s < t , \ (s, t) \ne (0, 1) , \qquad F(s, s) = \frac{\gamma'(s)}{\lVert \gamma'(s) \rVert} , \qquad F(0, 1) = -\frac{\gamma'(0)}{\lVert \gamma'(0) \rVert} . $$

1. $F \colon T \to S^1$ fonksiyonunun sürekli olduğunu gösterin.
2. $\gamma'$ eğrisinin dolanım sayısının, $F$'nin sürekli bir açısının $(0, 0)$ noktasından $(1, 1)$ noktasına köşegen boyunca değişiminin $2\pi$'ye bölümü olduğunu gösterin. Bunun $(0, 0)$'dan $(0, 1)$'e ve $(0, 1)$'den $(1, 1)$'e giden iki kenar boyunca değişimle eşit olduğunu gösterin.
3. İlk kenarda $F$'nin kapalı üst yarı düzlemde kalıp $(1, 0)$ noktasından $(-1, 0)$ noktasına gittiğini, ikinci kenarda ise kapalı alt yarı düzlemde $(-1, 0)$ noktasından $(1, 0)$ noktasına gittiğini gösterin. Dolanım sayısının $1$ olduğu sonucuna varın.
4. Saat yönündeki durum nasıl çıkar?
:::

::: exercise exr:phpl-volterra-paper {level=4 source=volterra1926}
Volterra'nın Nature'daki notu [@volterra1926], Birinci Dünya Savaşı sırasında Adriyatik'teki balık avlarını açıklar.

1. Notu okuyun ve av ile avcılar için yazdığı iki denklemi @def:phpl-lotka-volterra içindeki gösterimle yazın.
2. Üç yasasını belirtin ve @thm:phpl-lotka-volterra teoreminin hangi kısımlarının ilk ikisini ispatladığını söyleyin.
3. Balık avı her iki türü de sayılarıyla orantılı olarak, $0 < \varepsilon < a$ olmak üzere $\varepsilon$ hızıyla azaltır. Yeni sistemi yazın ve avın ortalamasının $c/d$ değerinden $(c + \varepsilon)/d$ değerine yükseldiğini, avcıların ortalamasının ise $a/b$ değerinden $(a - \varepsilon)/b$ değerine düştüğünü gösterin. Bu onun üçüncü yasasıdır.
4. Madde 3'ten yararlanarak, balık avı azaldığında avcıların tutulan balıklar içindeki payının neden arttığını açıklayın.
:::

::: exercise exr:phpl-lotka-paper {level=4 source=lotka1925}
Lotka, kitabının sekizinci bölümünde [@lotka1925] bir konak ile bir asalağı ele alır.

1. Bölümü okuyun ve iki denklemini @def:phpl-lotka-volterra içindeki gösterimle yazın. Dört sabit konak ve asalak için ne anlama gelir?
2. Lotka integral eğrilerini değişkenlerine ayırarak bulur. $\frac{dy}{dx} = \frac{y(-c + d x)}{x(a - b y)}$ denkleminden başlayarak @eq:phpl-lv-integral ifadesini bu yolla türetin.
3. Küçük salınımların periyodunu $\mathbf{p}$ yakınındaki doğrusal denklemlerden bulur. Bunun $2\pi / \sqrt{a c}$ olduğunu gösterin.
4. Bu periyodu @ex:phpl-lv-numbers içindeki periyotlarla karşılaştırın. Bir çevrimin periyodu büyüklüğüne bağlı mıdır?
:::
