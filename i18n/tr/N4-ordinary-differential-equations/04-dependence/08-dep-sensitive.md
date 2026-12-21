---
title: Hassas bağımlılık
source: content/N4-ordinary-differential-equations/04-dependence/08-dep-sensitive.md
source_hash: "94d2a221"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün teoremleri, zamanın her sınırlı aralığında geçerlidir. Başlangıç noktasındaki küçük bir değişiklik, verilen bir $T$ anına kadar çözümde küçük bir değişiklik verir. Küçük adımlı bir yöntem, $T$ anına kadar küçük bir hata yapar. İki sınır da $e^{LT}$ çarpanını içerir. Bu kısım, bu çarpanın gerçek olduğu bir denkleme bakar: çözümler üstel bir hızla birbirinden ayrılır, ama yine de sınırlı bir kümede kalır. Bölümün açılış resmi bu denklemin iki çözümünü göstermişti.

## Lorenz denklemleri

1963'te Lorenz, alttan ısıtılan bir akışkan tabakasındaki konveksiyonun bir modelini inceledi ve onu üç denkleme indirdi [@lorenz1963]:
$$ x' = \sigma (y - x) , \qquad y' = x (\rho - z) - y , \qquad z' = xy - \beta z , $$ {#eq:dep-lorenz}
burada $\sigma = 10$, $\rho = 28$ ve $\beta = 8/3$ alınır. Kabaca, $x$ dönme hareketinin hızını, $y$ ve $z$ ise sıcaklık farklarını ölçer. Sağ taraf bir polinomdur, bu yüzden akış tanım kümesinde $C^\infty$ sınıfındandır (@cor:dep-ck).

Denge noktaları $y = x$, $x(\rho - 1 - z) = 0$ ve $x^2 = \beta z$ denklemlerini çözer. Dolayısıyla bunlar orijin ile şu iki noktadır:
$$ C_\pm = \big( \pm\sqrt{\beta(\rho - 1)}, \, \pm\sqrt{\beta(\rho - 1)}, \, \rho - 1 \big) = \big( \pm\sqrt{72}, \, \pm\sqrt{72}, \, 27 \big) . $$
Orijinde Jacobi matrisinin $(x, y)$ içindeki bloğu $\begin{bmatrix} -10 & 10 \\ 28 & -1 \end{bmatrix}$ olur; izi $-11$, determinantı $-270$'tir. Bu yüzden yaklaşık $11.8$ olan bir pozitif özdeğeri vardır ve orijin çözümleri bir yönde iter. Alanın diverjansı her yerde şudur:
$$ \operatorname{div} \mathbf{f} = -\sigma - 1 - \beta = -\tfrac{41}{3} $$
@prop:dep-volume gereğince, başlangıç durumlarından oluşan her bölgenin hacmi $e^{-41t/3}$ çarpanıyla küçülür.

Hacim küçülür ama bütün çözümler bir denge noktasına gitmez. Bir çözüm $C_+$ çevresinde birkaç kez döner, sonra karşıya geçip $C_-$ çevresinde birkaç kez döner ve bu böyle, hiç tekrarlanmayan bir örüntüyle sürer. @fig:dep-lorenz içindeki resim bir çözümü $(x, z)$ düzleminde gösterir. Çözüm, bir sonraki önermenin ispatladığı gibi, uzayın sınırlı bir kısmında kalır.

::: proposition prop:dep-lorenz-bounded (Lorenz çözümleri sınırlıdır)
$V(x, y, z) = x^2 + y^2 + (z - \sigma - \rho)^2$ olsun. @eq:dep-lorenz denkleminin her çözümü boyunca şu eşitlik sağlanır:
$$ \frac{d}{dt} V = -2 \big( \sigma x^2 + y^2 + \beta z^2 - \beta(\sigma + \rho) z \big) . $$
Öyle bir $M$ sayısı vardır ki her $t \ge 0$ için $V(\mathbf{x}(t)) \le \max\big(V(\mathbf{x}(0)), M\big)$ olur. Özel olarak, her çözüm bütün $t \ge 0$ için vardır ve sınırlı kalır.
:::

::: proof
$V$'nin bir çözüm boyunca türevi şudur:
$$ 2x \sigma(y - x) + 2y \big( x(\rho - z) - y \big) + 2(z - \sigma - \rho)(xy - \beta z) . $$
$xy$ içeren terimler $2\sigma xy + 2\rho xy - 2(\sigma + \rho) xy = 0$ eder ve $-2xyz$ ile $2xyz$ terimleri birbirini götürür. Geriye $-2\sigma x^2 - 2y^2 - 2\beta z^2 + 2\beta(\sigma + \rho)z$ kalır; bu da formüldür.

$\sigma x^2 + y^2 + \beta z^2 \le \beta(\sigma + \rho) z$ koşulunu sağlayan $E$ kümesi bir elipsoittir, dolayısıyla kompakttır ve $V$ bu kümede bir $M$ maksimum değeri alır. $E$'nin dışında $\frac{d}{dt}V < 0$ olur. $c = \max(V(\mathbf{x}(0)), M)$ olsun ve maksimal aralıkta bir $t > 0$ için $V(\mathbf{x}(t)) > c$ olduğunu varsayalım. $s$, $t$'den önce $V(\mathbf{x}(s)) = c$ olan son an olsun. $(s, t]$ üzerinde $V(\mathbf{x}) > c \ge M$ olur, yani $\mathbf{x}$, $E$'nin dışında kalır ve $V$ orada azalır. O zaman $V(\mathbf{x}(t)) < V(\mathbf{x}(s)) = c$ olur ki bu yanlıştır. Demek ki çözüm $\{V \le c\}$ kompakt kümesinde kalır ve @thm:exu-blowup gereğince her $t \ge 0$ için vardır.
:::

::: lean prop:dep-lorenz-bounded
:::

::: figure fig:dep-lorenz {fig=n4-dep-lorenz width=0.55}
Lorenz denklemlerinin $0 \le t \le 40$ için, çekicinin yakınındaki bir başlangıçtan çıkan ve $(x, z)$ düzleminde çizilen bir çözümü. Noktalar, çözümün sırayla çevresinde döndüğü, $z = 27$ olan $C_\pm$ denge noktalarını gösterir. Orijin üçüncü denge noktasıdır.
:::

Önerme, her çözümün $\{V \le M\}$ bölgesine girdiğini ve sınırlı kaldığını söyler. Hacim kaybıyla birlikte bu, çözümlerin hacmi $0$ olan sınırlı bir kümeye yığıldığı anlamına gelir. Bu kümeye Lorenz çekicisi denir ve resim onun bir kısmını gösterir. Biçimi N10 cildinin konusudur.

## İki başlangıç noktası

Açılış resmi $\boldsymbol{\xi} \approx (13.79, 12.95, 34.90)$ başlangıç noktasını, yani $(1, 1, 1)$ noktasından çıkan çözümün $20$ anında ulaştığı noktayı, ve ikinci başlangıç noktası olarak $\boldsymbol{\xi} + 10^{-8} \mathbf{e}_1$ noktasını kullandı. İki çözüm de $h = 0.001$ ile Runge-Kutta yöntemiyle hesaplandı. @fig:dep-error-growth içindeki resim, aralarındaki $d(t)$ uzaklığını logaritmik ölçekte gösterir. $d \approx 10^{-2}$ değerine kadar $d$'nin logaritması, birçok küçük dalgayla birlikte, bir doğru boyunca büyür ve bu kısma uydurulan doğrunun eğimi $0.88$'dir. Yani uzaklık ortalama olarak $e^{0.88 t}$ gibi büyür. Uzaklık $1$'e ilk kez $t \approx 18.2$ anında ulaşır; bu hem $0.001$ adımıyla hem de $0.0005$ adımıyla böyledir. Ondan sonra büyümeyi bırakır, çünkü iki çözüm de sınırlı çekicide kalır ve uzaklık yaklaşık $1$ ile çekicinin büyüklüğü arasında inip çıkar.

::: figure fig:dep-error-growth {fig=n4-dep-error-growth width=0.8}
Açılış resmindeki, aralarında $10^{-8}$ uzaklık olan iki Lorenz çözümünün $\mathbb{R}^3$ içindeki $d(t)$ uzaklığı, logaritmik ölçekte. Kesikli çizgi, $d < 10^{-2}$ olan kısma uydurulan $0.88$ eğimli doğrudur. $18$ anından sonra uzaklık çekicinin büyüklüğündedir ve büyümeyi bırakır.
:::

@eq:dep-two-starts gereğince uzaklık en fazla $e^{Lt}$ gibi büyüyebilir; burada $L$, çekiciyi içeren bir bölgedeki Lipschitz sabitidir. Hesaplanan çözüm boyunca $\lVert D\mathbf{f} \rVert$ operatör normu yaklaşık $30$'a ulaşır, yani sınır görülen büyümeden çok daha fazlasına izin verir. Gerçek hız varyasyonel denklemden gelir. Çözüm boyunca $X(t)$ bir yönü ortalama olarak yaklaşık $e^{0.88t}$ kadar uzatırken, Liouville formülü gereğince $\det X(t) = e^{-41t/3}$ olur.

Resimdeki davranışın bir adı vardır.

::: definition def:dep-sensitive (Başlangıç koşullarına hassas bağımlılık)
$A$, bir $\varphi$ akışının, üzerinde bütün çözümlerin $t \ge 0$ için var olduğu bir değişmez kümesi olsun. Şu özellikte bir $\delta > 0$ varsa akış $A$ üzerinde **başlangıç koşullarına hassas bağımlılık** (sensitive dependence on initial conditions) gösterir. Her $\boldsymbol{\xi} \in A$ ve her $\varepsilon > 0$ için, $\lVert \boldsymbol{\eta} - \boldsymbol{\xi} \rVert < \varepsilon$ olan bir $\boldsymbol{\eta} \in A$ noktası ile $\lVert \varphi_t(\boldsymbol{\eta}) - \varphi_t(\boldsymbol{\xi}) \rVert \ge \delta$ olan bir $t \ge 0$ anı vardır.
:::

::: lean def:dep-sensitive
:::

Tanım @prop:dep-flow-continuous ile çelişmez. Süreklilik önce $T$ anını sabitler, sonra küçük bir $\varepsilon$ ister. Hassas bağımlılık önce $\varepsilon$'u sabitler, sonra zamanın büyümesine izin verir. @eq:dep-two-starts gereğince tanımdaki $t$ anı en az $\tfrac1L \log(\delta/\varepsilon)$ kadardır, yani yalnızca duyarlığın logaritması gibi büyür.

Tanım sınırlı bir küme üzerinde ilgi çekicidir. $\mathbb{R}$ üzerinde $x' = x$ denkleminin $\varphi_t(\xi) = \xi e^t$ akışı hassas bağımlılık gösterir, ama çözümleri her sınırlı kümeyi terk eder. Lorenz akışında çözümler sınırlı kalır ve birbirine yakın çözümler ayrılır. Lorenz hesaplarından, birbirinden az farklı başlangıç durumlarının epey farklı durumlara dönüşebileceği sonucunu çıkardı [@lorenz1963]. Akışının hassas bağımlılık gösterdiğinin ispatı çok daha zordur ve bu kitabın kapsamı dışındadır.

## Bir hesap neyi verebilir

Sayısal bir yöntem her adımda küçük bir hata yapar ve Lorenz çekicisinde denklem bu hataları başlangıç noktasındaki bir değişiklik gibi büyütür. Bu yüzden hesaplanan bir çözüm, gerçek çözüme yalnızca sınırlı bir süre yakındır. $\boldsymbol{\xi}$'den $0.001$ ve $0.0005$ adımlarıyla yapılan iki hesap $10$ anında $5.4 \cdot 10^{-6}$ kadar farklıdır ve aralarındaki uzaklık $t \approx 21.8$ anında $1$'e ulaşır. $10^{-16}$ büyüklüğündeki yuvarlama hataları bile $0.88$ hızıyla yaklaşık $40$ zamanda $1$ büyüklüğüne çıkar. Kayan noktalı aritmetikteki hiçbir yöntem, $\boldsymbol{\xi}$'den çıkan çözümü $100$ anında hesaplayamaz.

Geriye kalan, hareketin istatistiğidir. $[20, 220]$ üzerinde $z(t)$'nin zaman ortalaması, her biri iki adım uzunluğuyla üç başlangıç noktasından hesaplandığında, altı çözüm tamamen farklı olduğu hâlde altı hesabın hepsinde $23.49$ ile $23.71$ arasındadır.

@sec:dep-step-control kısmındaki gibi bir çözücünün toleransı bunu değiştirmez. Tolerans her adımın hatasını denetler ve global hata yaklaşık $\mathrm{tol}$ ile $e^{0.88t}$ büyüme çarpanının çarpımı kadar olur. Önceki kısımdaki yay için çarpan yaklaşık $1$'di. Çekicide çarpan $t = 20$ için yaklaşık $4 \cdot 10^{7}$, $t = 100$ için $10^{38}$'dir.

::: check chk:dep-sensitive
1. $C_+ = (\sqrt{72}, \sqrt{72}, 27)$ noktasının @eq:dep-lorenz denkleminin bir denge noktası olduğunu kontrol edin.
2. Bir sistemin iki çözümü $e^{0.9t}$ hızıyla ayrılıyor. Başlangıç noktası $10^{-6}$ duyarlıkla biliniyor ve çözüm, hata $0.1$'in altında olduğu sürece işe yarıyor. Çözüm ne kadar süre işe yarar? Başlangıç noktası $10^{-12}$ duyarlıkla bilinirse ne kadar süre?
3. $x' = -y$, $y' = x$ dönmesi birim çember üzerinde başlangıç koşullarına hassas bağımlılık gösterir mi? Neden?
:::
