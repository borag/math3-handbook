---
title: "Veriler ve iyi konulmuş problemler"
source: content/N9-partial-differential-equations/01-examples-classification/05-pcl-well-posed.md
source_hash: "3f7af5a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç tür veri

$U$, $\mathbb{R}^n$'de sınırı $C^1$ sınıfından olan sınırlı bir açık küme, $\nu$ de dışa doğru birim normal olsun. Dirichlet verileri, $u$'nun $\partial U$ üzerindeki değerlerini verir. Neumann verileri, $\partial U$ üzerinde $\partial_\nu u$ normal türevini verir. Laplace denklemi için [[dirichlet-problem]], Dirichlet verileri verilmiş olan harmonik bir fonksiyon ister.

Cauchy verileri, $m$ mertebeli bir denklem için, bir $S$ yüzeyi üzerinde $u$'yu ve mertebesi $m$'den küçük olan bütün normal türevleri verir. $m = 2$ için $u$ ve $\partial_\nu u$'yu verirler. Cauchy verileri verildiğinde $S$ yakınında bir çözüm isteyen probleme **Cauchy problemi** (Cauchy problem) denir. Adi bir denklem için yüzey bir noktadır ve Cauchy problemi [[initial-value-problem]] olur. $S$, $t = 0$ kümesi olduğunda ve denklemin $t$'ye göre mertebesi $m$ olduğunda veriler, $0$ anındaki $u$, $u_t$, ..., $\partial_t^{m-1} u$'dur. Isı denkleminin $t$'ye göre mertebesi $1$'dir ve yalnızca $u(x, 0) = g(x)$ verildiği hâlde Cauchy probleminden söz edilir. @fig:pcl-data içindeki resim, Bölüm 3-6'nın ispatladığı gibi, her tipe uyan verileri gösteriyor.

::: figure fig:pcl-data {fig=n9-pcl-data width=0.95}
Her tip için verilerin nerede verildiği. (a) Laplace denklemi: bütün sınırda bir koşul. (b) Bir aralıkta ısı denklemi: $t = 0$'da $u$ ve her uçta bir koşul. (c) Bir aralıkta dalga denklemi: $t = 0$'da $u$ ve $u_t$ ve her uçta bir koşul.
:::

::: definition def:pcl-well-posed (İyi konulmuş problem)
Bir problem; bir denklemden, verilerin bir $X$ kümesinden ve içinde çözüm aranan fonksiyonların bir $Y$ kümesinden oluşur. $X$ ve $Y$ üzerinde bir uzaklık verilmiştir. Aşağıdakiler sağlanıyorsa probleme **iyi konulmuş problem** (well-posed problem) denir:

1. her $g \in X$ için bir $u \in Y$ çözümü vardır;
2. her $g \in X$ için $Y$'de en çok bir çözüm vardır;
3. çözüm verilere sürekli bağlıdır: $X$'te $g_n \to g$ ise çözümler $Y$'de $u_n \to u$'yu sağlar.
:::

::: lean def:pcl-well-posed
:::

Hadamard ilk iki özelliği 1902'de istedi [@hadamard1902]; dersleri üçüncüsünü tartışır [@hadamard1923]. Ölçülen verilerde hatalar vardır ve bir program sayıları yuvarlar. Üçüncü özellik olmadan, hesaplanan çözümün gerçek çözümle hiçbir ilgisi olmayabilir. Bir problemin iyi konulmuş olduğu iddiası $X$ ve $Y$'yi belirtmelidir.

::: example ex:pcl-neumann (Tekliği olmayan bir problem)
$U$'da $\Delta u = 0$ ve $\partial U$ üzerinde $\partial_\nu u = h$ problemini ele alın. $u$ bir çözümse her $C$ sabiti için $u + C$ de bir çözümdür ve ikinci özellik bozulur. Birincisi de bozulur. Diverjans teoremi gereğince, sınıra kadar $C^2$ sınıfından olan bir çözüm için $\int_{\partial U} h \, dS = \int_U \Delta u \, dx = 0$'dır. Demek ki $\int_{\partial U} h \, dS \ne 0$ olduğunda böyle bir çözüm yoktur.
:::

::: example ex:pcl-heat-circle (Çember üzerinde ısı denklemi)
$X$, çember üzerinde Fourier serisi mutlak yakınsayan gerçek sürekli fonksiyonların kümesi, uzaklığı da $\max |f - g|$ olsun. $Y$, $\mathbb{T} \times [0, \infty)$ üzerinde $t > 0$ için $u_t = u_{\theta\theta}$ denklemini çözen sınırlı sürekli fonksiyonların kümesi, uzaklığı da $\sup |u - v|$ olsun. @thm:fwrk-heat gereğince her $f \in X$ için tek bir çözüm vardır. Bu teoremin 3. maddesi gereğince çözüm $\max |f|$ ile sınırlıdır. Aynı madde, $f - g$'ye uygulandığında, $\sup |u - v| \le \max |f - g|$ verir. Demek ki problem iyi konulmuştur.
:::

## Hadamard'ın örneği

Düzlemde Laplace denklemini, $y = 0$ doğrusu üzerindeki Cauchy verileriyle alın:
$$ u_{xx} + u_{yy} = 0 , \qquad u(x, 0) = 0 , \qquad u_y(x, 0) = g(x) . $$ {#eq:pcl-hadamard-problem}
Doğru karakteristik değildir, dolayısıyla @prop:pcl-cauchy-data gereğince veriler denkleme uyar.

::: proposition prop:pcl-hadamard (Hadamard'ın örneği) {lean="none: this library has only that the functions solve the problem, not that the problem is not well posed"}
$n \ge 1$ için $g_n(x) = e^{-\sqrt n} \sin nx$ olsun ve $u_n$ şöyle tanımlansın:
$$ u_n(x, y) = \frac{e^{-\sqrt n}}{n} \sin nx \, \sinh ny . $$

1. $u_n$ fonksiyonu, $g = g_n$ ile @eq:pcl-hadamard-problem problemini bütün düzlemde çözer.
2. Her $k \ge 0$ için, $n \to \infty$ iken $\sup_x |g_n^{(k)}(x)| \to 0$ olur.
3. Her $y \ne 0$ için, $n \to \infty$ iken $\sup_x |u_n(x, y)| \to \infty$ olur.

$X$, $0$'ı ve bütün $g_n$'leri içersin ve uzaklığı, $g$'nin ve sonlu sayıda türevinin supremum normlarını kullansın. $Y$, $0$'ı ve bütün $u_n$'leri içersin ve $Y$'de yakınsaklık, $0 < |y_0| < \delta$ olan bir $y = y_0$ doğrusu üzerinde düzgün yakınsaklığı gerektirsin. O zaman $|y| < \delta$ şeridindeki @eq:pcl-hadamard-problem Cauchy problemi iyi konulmuş değildir.
:::

::: proof
Madde 1. $(u_n)_{xx} = -n^2 u_n$ ve $(u_n)_{yy} = n^2 u_n$'dir. Ayrıca $\sinh 0 = 0$'dır ve $(u_n)_y = e^{-\sqrt n} \sin nx \cosh ny$, $y = 0$'da $g_n$'dir.

Madde 2. $g_n^{(k)}$ türevi, $\pm n^k e^{-\sqrt n}$ ile $\sin nx$ ya da $\cos nx$'in çarpımıdır. Demek ki en büyük mutlak değeri $n^k e^{-\sqrt n}$'dir ve bu $0$'a yakınsar, çünkü $s = \sqrt n$ ile $s^{2k} e^{-s}$'dir.

Madde 3. $x$ üzerinden maksimum şudur:
$$ \sup_x |u_n(x, y)| = \frac{e^{-\sqrt n}}{n} \sinh n|y| = \frac{e^{n|y| - \sqrt n}}{2n} \big( 1 - e^{-2n|y|} \big) . $$ {#eq:pcl-hadamard-size}
Sabit $y \ne 0$ için, büyük $n$'lerde $n|y| - \sqrt n$ üssü en az $n|y|/2$'dir ve $e^{n|y|/2}/n \to \infty$ olur.

Son iddia için, problemin iyi konulmuş olduğunu varsayın. Teklik gereğince $u_n$, $g_n$'nin çözümüdür, $0$ da $g = 0$'ın çözümüdür. 2. madde gereğince $X$'te $g_n \to 0$'dır. Demek ki $y = y_0$ doğrusu üzerinde $u_n$, $0$'a düzgün yakınsar; bu, 3. maddeyle çelişir.
:::

::: example ex:pcl-hadamard-numbers ($n = 100$ ile Hadamard'ın verileri)
$n = 100$ için verilerin büyüklüğü $e^{-10} = 4.54 \cdot 10^{-5}$'tir. $y = 1$'de çözümün büyüklüğü şudur:
$$ \frac{e^{-10}}{100} \sinh 100 = \frac{e^{90}}{200} \big( 1 - e^{-200} \big) = 6.10 \cdot 10^{36} . $$
$e^{-10} \sinh 10$'un $\frac12$'ye yakın olduğu $y = 0.1$'de büyüklük hâlâ yalnızca $0.0050$'dir. @fig:pcl-hadamard içindeki resim, $n$ ile büyümeyi gösteriyor.
:::

::: figure fig:pcl-hadamard {fig=n9-pcl-hadamard width=0.75}
Verilerin $e^{-\sqrt n}$ büyüklüğü ve çözümün $y = 1$'deki @eq:pcl-hadamard-size büyüklüğü, logaritmik ölçekte. $n = 100$'de bunlar $4.5 \cdot 10^{-5}$ ve $6.1 \cdot 10^{36}$'dır.
:::

Varlık da bozulur. $g$ gerçek analitik değilse, @eq:pcl-hadamard-problem probleminin bir $0 \le y < \delta$ şeridinde $C^2$ sınıfından çözümü yoktur (@exr:pcl-hadamard-lectures).

## Zamanda geriye doğru ısı denklemi

Bir çubuğun sıcaklığı $T$ anında bilinsin. $0$ anında neydi? $s = T - t$ ile $u_t = u_{xx}$ ısı denklemi $u_s = -u_{xx}$ olur. $s = 0$'daki verileri $\sin nx$ olan çözümü $e^{n^2 s} \sin nx$'tir. Demek ki frekansı $n$ olan bir hata $e^{n^2 s}$ katına çıkar; bu, Hadamard'ın örneğindekinden de fazladır. @exr:pcl-backward-heat bunu kesin hâle getirir.

Bir kirliliğin kaynağını aramak böyle bir problemdir. O zaman çözüm için bir sınır gibi daha fazla bilgi gerekir [@isakov2017].

::: check chk:pcl-well-posed
1. Düzlemde $u(x, 0) = g(x)$ verileriyle $u_x = 0$ için üç özellikten hangileri bozulur?
2. @prop:pcl-hadamard önermesinde $e^{-\sqrt n}$ yerine $\frac1n$ koyun. 2. ve 3. maddeler doğru kalır mı?
3. Bir program @eq:pcl-hadamard-problem problemini, büyüklüğü $10^{-16}$ olan yuvarlama hatalarıyla çözüyor. Yaklaşık hangi $n$, $y = 1$'de hatanın büyüklüğünü $1$ yapar?
:::
