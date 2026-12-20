---
title: Faz portreleri
source: content/N4-ordinary-differential-equations/11-phase-plane/01-phpl-portraits.md
source_hash: "bafbbcdc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümde $W$, $\mathbb{R}^2$ içinde bir açık kümedir ve $\mathbf{f} = (f, g) \colon W \to \mathbb{R}^2$ fonksiyonu $C^1$ sınıfındadır. Şu otonom sistemi inceleriz:
$$ x' = f(x, y) , \qquad y' = g(x, y) . $$ {#eq:phpl-system}
$W$'nin her noktasından tek bir yörünge geçer (@def:exu-orbit) ve iki yörünge ya eşittir ya da ayrıktır (@prop:exu-orbits-disjoint). Sistemin faz portresi, $W$'nin yörüngelerine bölünmüş resmidir. Bu kısım portrenin elle nasıl çizileceğini ve bir programın onu nasıl çizdiğini gösterir.

## Üç tür yörünge

$\mathbf{x}$, @eq:phpl-system sisteminin maksimal bir çözümü olsun. $\mathbf{x}$ sabitse yörüngesi bir denge noktasıdır, yani $\mathbf{f}(\mathbf{p}) = \mathbf{0}$ olan bir $\mathbf{p}$ noktasıdır. Bir $t_1 < t_2$ için $\mathbf{x}(t_1) = \mathbf{x}(t_2)$ ise ve $\mathbf{x}$ sabit değilse, @exr:exu-periodic gereğince çözüm periyodiktir ve yörüngesi kapalı bir eğridir. Aksi hâlde $\mathbf{x}$ bire birdir ve yörüngesi, geçtiği bir noktaya bir daha dönmeyen bir eğridir. Demek ki üç tür yörünge vardır: noktalar, kapalı eğriler ve bire bir eğriler. Alan kapalı yörünge üzerinde sıfır olmadığından, kapalı bir yörünge bir noktaya büzülemez ve kendini kesemez.

Düzlemde kapalı bir yörünge güçlü bir kısıttır. Bu yörünge basit kapalı bir eğridir, bu yüzden Jordan eğri teoremine (@thm:jordan-curve) göre düzlemi bir iç ve bir dış bölgeye ayırır. İçeriden başlayan bir yörünge, kapalı yörüngeyi kesemeyeceği için içeride kalır. Düzlemsel sistemlerin $\mathbb{R}^3$ içindeki sistemlerden çok daha basit olmasının nedeni budur ve bu bölümün ve bir sonrakinin sonuçlarının çoğu buna dayanır.

## Portreyi elle çizmek

Portrenin bir taslağı beş adımda çizilir.

1. Denge noktalarını bulun: $f(x, y) = 0$ ve $g(x, y) = 0$ denklemlerinin çözümleri.
2. Her $\mathbf{p}$ denge noktasının türünü, @thm:lsys-classification ile $D\mathbf{f}(\mathbf{p})$ Jacobi matrisinden bulun. Bir eyerin, düğümün ya da odağın yakınında portre, Bölüm 9'un ispatladığı gibi, $\mathbf{u}' = D\mathbf{f}(\mathbf{p}) \mathbf{u}$ doğrusal sisteminin portresine benzer. Doğrusal sistemin bir merkezi spirale dönüşebilir, bu yüzden merkez için doğrusal tür hiçbir şeye karar vermez.
3. Sıfır eğimli eğrileri çizin: alanın düşey olduğu $f = 0$ eğrilerini ve alanın yatay olduğu $g = 0$ eğrilerini. @sec:phpl-nullclines bunları ele alır.
4. Sıfır eğimli eğriler arasındaki her bölgede $f$ ve $g$ işaretlerini bulun ve alanın yönünü işaretleyin.
5. Özel yörüngeleri bulun: değişmez doğrular, bir ilk integralden gelen kapalı yörüngeler ve her eyere giren ya da eyerden çıkan yörüngeler.

Son adımdaki yörüngelerin bir adı vardır. $t \to \infty$ ya da $t \to -\infty$ iken bir eyere yakınsayan ve eyerin kendisi olmayan bir yörüngeye **ayırıcı eğri** (separatrix) denir. Bir eyerin bunlardan dört tanesi vardır: ikisi negatif özdeğerin özvektörü boyunca girer, ikisi pozitif özdeğerin özvektörü boyunca çıkar. Bölüm 9 bunu kararlı manifold teoremiyle ispatlar. Ayırıcı eğriler, farklı biçimde davranan yörüngeleri birbirinden ayırır; @fig:phpl-opening içindeki resimde vurgu renkli eğrilerin salınımları dönmelerden ayırması gibi.

::: example ex:phpl-duffing (Sönümlü bir çift kuyu)
$x'' + \frac14 x' = x - x^3$ Duffing denklemini ele alın. Bu denklem, iki kuyulu ve sürtünmeli bir vadideki bir topun hareketidir. Sistem olarak şöyle yazılır:
$$ x' = y , \qquad y' = x - x^3 - \tfrac14 y . $$ {#eq:phpl-duffing}
Adım 1: $y = 0$ ve $x - x^3 = 0$ denklemleri $(0, 0)$ ve $(\pm 1, 0)$ denge noktalarını verir. Adım 2: Jacobi matrisi $\begin{pmatrix} 0 & 1 \\ 1 - 3x^2 & -\frac14 \end{pmatrix}$ matrisidir. $(0, 0)$ noktasında determinantı $-1$ olduğundan orijin bir eyerdir ve özdeğerleri $0.883$ ile $-1.133$'tür. $(\pm 1, 0)$ noktalarında iz $-\frac14$, determinant $2$ olduğundan ikisi de kararlı odaktır ve özdeğerleri $-0.125 \pm 1.409 i$'dir. Adım 3: $x'$ için sıfır eğimli eğri $y = 0$ eksenidir, $y'$ için olan ise $y = 4(x - x^3)$ kübik eğrisidir. Adım 4: eksenin üstünde $x$ artar, altında azalır; kübik eğrinin üstünde $y$ azalır, altında artar. Adım 5: $E = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$ enerjisi $\frac{d}{dt} E = -\frac14 y^2 \le 0$ eşitsizliğini sağlar, yani her yörünge boyunca azalır. Eyere giren iki ayırıcı eğri, düzlemi $(1, 0)$'da sona eren yörüngelere ve $(-1, 0)$'da sona eren yörüngelere böler.
:::

Sürtünme her yörüngenin enerji kaybetmesine yol açar ve eyere giren ayırıcı eğriler iki ailenin arasında kıvrılarak ilerler. Elle çizilen bir taslak bunu ancak kabaca gösterebilir. @fig:phpl-duffing, aşağıdaki programın çizdiği portreyi gösterir.

## Bir programın çizdiği portre

Bir program, portreyi birçok başlangıç noktasından yörünge izleyerek çizer. Her yörüngeyi bir zamanda durdurmalıdır. Pencereden çıkan bir yörünge artık önemli değildir ve bir denge noktasına yaklaşan yörünge giderek yavaşlar ve boşuna çok adım harcar.

::: algorithm alg:phpl-portrait (Bir ızgaradan faz portresi)
1. girdi: $\mathbf{f}$ alanı, bir $[x_0, x_1] \times [y_0, y_1]$ penceresi, $n_x$, $n_y$ ızgara boyutları, bir $h > 0$ adımı, $N$ adım sayısı ve bir $\varepsilon > 0$ hızı
2. pencerenin $n_x \times n_y$ ızgarasındaki her hücre merkezi $\mathbf{p}$ için:
3. $\quad$ çözümü $\mathbf{p}$ noktasından, @alg:foe-rk4 yönteminin $-h$ büyüklüğünde $N$ adımıyla izleyin; $\lVert \mathbf{f} \rVert < \varepsilon$ olan bir noktada adımdan önce, pencereden çıkan bir adımdan sonra durun
4. $\quad$ aynısını $h$ adımıyla yapın
5. $\quad$ iki parçayı, geriye doğru olanı ters çevirerek, tek bir kırık çizgide birleştirin
6. kırık çizgileri döndürün
:::

Bu cildin Go paketi `phase`, bu yöntemi `Portrait` olarak içerir. Adım 3, şu satırlara sahip `Orbit` fonksiyonudur.

```go file=examples/N4/phase/phase.go region=orbit
pts := [][2]float64{p}
y := []float64{p[0], p[1]}
for k := 0; k < n; k++ {
    v := f(0, y)
    if math.Hypot(v[0], v[1]) < eps {
        break // near an equilibrium
    }
    y = rk.RK4(f, 0, y, h)
    if !b.Contains(y) {
        break // left the frame
    }
    pts = append(pts, [2]float64{y[0], y[1]})
}
return pts
```

Hız testi, yörüngenin bir denge noktasına yakınsadığını ispatlamaz. Yalnızca yörüngenin yavaş olduğunu söyler ve sonucu resmi okuyana bırakır.

::: figure fig:phpl-duffing {fig=n4-phpl-duffing width=1.0}
$[-2, 2] \times [-1.6, 1.6]$ üzerinde sönümlü Duffing sisteminin @eq:phpl-duffing portresi. Bir ızgaradan başlayan yörüngeler (gri), $(\pm 1, 0)$ odaklarına (noktalar) spiral çizerek yakınsar. $(0, 0)$ eyerine giren iki ayırıcı eğri (vurgu renginde), $(1, 0)$'da sona eren yörüngelerle $(-1, 0)$'da sona eren yörüngelerin arasında kıvrılır. Eyerden çıkan iki eğri (kesikli) odaklarda sona erer.
:::

::: pitfall pit:phpl-grid-misses (Izgara ayırıcı eğrileri kaçırır)
Izgaradan başlayan yörüngeler neredeyse hiçbir zaman bir ayırıcı eğri üzerinde başlamaz, çünkü ayırıcı eğri bir eğridir ve ızgara noktaları onu ıskalar. Bu durumda resim, aralarında bir boşluk bulunan iki yörünge ailesi gösterir ve okuyucu sınırı tahmin etmek zorunda kalır. Ayırıcı eğrileri ayrıca hesaplayın: bir $\mathbf{p}$ eyeri, küçük bir $\delta$ ve $D\mathbf{f}(\mathbf{p})$ matrisinin bir $\mathbf{v}$ özvektörü için $\mathbf{p} \pm \delta \mathbf{v}$ noktasından başlayın. Pozitif özdeğerin özvektörü için yörüngeyi ileriye, negatif özdeğerin özvektörü için geriye doğru izleyin.
:::

::: check chk:phpl-portraits
1. $x' = y$, $y' = -x + x^2$ sisteminin denge noktalarını ve türlerini bulun.
2. Düzlemsel bir sistemin yörüngesi, $\mathbf{f} \ne \mathbf{0}$ olan bir noktadan iki kez geçen bir sekiz şekli olabilir mi?
3. @ex:phpl-duffing örneğinde, $(\frac12, 1)$ noktasında alan hangi yöne bakar?
:::
