---
title: "Analitik verilerin gizledikleri"
source: content/N9-partial-differential-equations/01-examples-classification/07-pcl-limits.md
source_hash: "14dc185f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cauchy-Kovalevskaya teoremi, karakteristik olmayan bir yüzey ile analitik veriler ve çözümler gerektirir. Bu kısım bunların her birine bakar.

## Karakteristik bir yüzey

$t = 0$ doğrusu ısı denklemi için karakteristiktir. $u_t = u_{xx}$ denklemi, $\partial_t^k u = \partial_x^{2k} u$ olduğundan, $u$'nun $t = 0$'da $t$'ye göre bütün türevlerini verir. Demek ki $t$'ye göre tek bir formal kuvvet serisi vardır. Kovalevskaya bu serinin ıraksayabildiğini gösterdi [@kovalevskaya1875].

::: proposition prop:pcl-heat-diverges (Isı denklemi için ıraksak bir seri) {lean="none: needs the radius of convergence of a power series in two variables built from the heat equation; Mathlib has no such formal solution"}
$u_0(x) = \frac{1}{1 + x^2}$ olsun. Aşağıdaki seri
$$ \sum_{k=0}^{\infty} \frac{t^k}{k!} u_0^{(2k)}(x) $$ {#eq:pcl-heat-series}
her gerçek $x$ ve her $t \ne 0$ için ıraksar. Demek ki bir $(x, 0)$ noktasının yakınında gerçek analitik olan ve orada $u(x, 0) = u_0(x)$ ile $u_t = u_{xx}$'i sağlayan hiçbir $u$ fonksiyonu yoktur.
:::

::: proof
Iraksamayı $x = 0$'da ispatlıyoruz; @exr:pcl-heat-diverges öteki noktaları ele alır. $|x| < 1$ için $u_0(x) = \sum_k (-1)^k x^{2k}$'dir, dolayısıyla $u_0^{(2k)}(0) = (-1)^k (2k)!$ olur. @eq:pcl-heat-series serisinin $x = 0$'daki terimleri $c_k = (-1)^k t^k \frac{(2k)!}{k!}$'dir. Ardışık iki terimin oranının mutlak değeri şudur:
$$ \Big| \frac{c_{k+1}}{c_k} \Big| = |t| \frac{(2k + 2)(2k + 1)}{k + 1} = |t| (4k + 2) , $$
ve bu $\infty$'a ıraksar. Demek ki $|c_k| \to \infty$ olur ve seri ıraksar.

Son iddia için, $u$'nun $(x, 0)$ yakınında gerçek analitik olduğunu ve problemi çözdüğünü varsayın. Denklemin $k$ kez türevini alın. O zaman $\partial_t^k u = \partial_x^{2k} u$ olur, dolayısıyla $t \mapsto u(x, t)$'nin $0$'daki Taylor serisi @eq:pcl-heat-series serisidir ve küçük $t$ için yakınsar. Bu bir çelişkidir.
:::

@thm:pcl-kovalevskaya ispatı neyin bozulduğunu gösterir. $L = \partial_x^2$ operatörü iki türev alır, dolayısıyla $k$ kez kullanılması $(2k)!$'e varan bir bedel gerektirir ve $k!$'e bölmek bunu geri ödemez. Bölüm 5, ısı denklemini bu verilerle bütün $t > 0$ için çözer.

## Analitik olmayan veriler

Weierstrass teoremi gereğince, kompakt bir aralık üzerindeki her sürekli $g$, $g_n$ polinomlarının düzgün limitidir ve Hadamard'ın probleminin her $g_n$ için bir çözümü vardır. Ama @prop:pcl-hadamard, bu çözümlerin yakınsamayabileceğini gösterir. Demek ki analitik veriler için olan teorem, pürüzsüz veriler için bir teorem vermez.

$u' + b(x) u = f(x)$ doğrusal adi denkleminin her sürekli $f$ için bir çözümü vardır. Hans Lewy 1957'de, polinom katsayılı doğrusal bir denklemin hiçbir çözümünün olmayabileceğini buldu.

::: remark rem:pcl-lewy (Lewy denklemi, ispatsız)
Öyle bir $f \in C^\infty(\mathbb{R}^3)$ fonksiyonu vardır ki şu denklemin
$$ -u_x - i u_y + 2i (x + iy) u_t = f(x, y, t) $$
$\mathbb{R}^3$'ün boş olmayan hiçbir açık alt kümesi üzerinde $C^2$ sınıfından bir çözümü yoktur [@lewy1957]. $f$ gerçek analitikse, Cauchy-Kovalevskaya teoremi gereğince her noktanın yakınında bir çözüm vardır: $u_x$'in katsayısı $-1$'dir, dolayısıyla $x = \text{sabit}$ yüzeyleri karakteristik değildir.
:::

## Analitik olmayan çözümler

Aynı verilerle, yalnızca pürüzsüz olan ikinci bir çözüm bulunabilir mi? Karakteristik olmayan bir yüzey için cevap hayırdır.

::: remark rem:pcl-holmgren (Holmgren'in teklik teoremi, ispatsız)
$L$, $U \subseteq \mathbb{R}^n$ açık kümesi üzerinde katsayıları gerçek analitik olan $m$ mertebeli bir doğrusal operatör olsun. $S \subset U$, bir $P$ noktasında karakteristik olmayan $C^\infty$ sınıfından bir yüzey olsun. $u$, $P$ yakınında $C^m$ sınıfından ve $Lu = 0$ olsun; $u$ ve mertebesi $m$'den küçük olan bütün türevleri $S$ üzerinde $0$ olsun. O zaman $P$ yakınında $u = 0$ olur. Bunu 1901'de Holmgren ispatladı [@holmgren1901]. İspatlar [@john1982, Bölüm 3] ve [@hormander1983, Bölüm VIII] içindedir.
:::

Demek ki Hadamard'ın probleminin $C^2$ sınıfından en çok bir çözümü vardır. Problem @def:pcl-well-posed tanımının ikinci özelliğini taşır, birincisini ve üçüncüsünü ise taşımaz. Isı denklemi için Holmgren teoremi, karakteristik olan $t = 0$ doğrusu hakkında hiçbir şey söylemez. Bölüm 5, ısı denkleminin $\mathbb{R} \times \mathbb{R}$ üzerinde, $t \le 0$ için $0$ olan ve $t > 0$ için özdeş olarak $0$ olmayan pürüzsüz bir çözümünü kurar.

| Problem | Varlık | Teklik | Sürekli bağımlılık |
| --- | --- | --- | --- |
| karakteristik olmayan, katsayılar ve veriler analitik | yüzeyin yakınında | evet | teorem vermez |
| Laplace, $C^\infty$'da Cauchy verileri | bozulabilir | evet, Holmgren gereğince | bozulur |
| ısı, $t = 0$'da sınırlı sürekli veriler | $t > 0$ için | sınırlı çözümler için | evet |

Son satır Bölüm 5'te ispatlanır. Ölçülen verilerin analitik olduğu bilinmez, dolayısıyla sonraki bölümler her tipi kendi yöntemiyle ele alır.

::: check chk:pcl-limits
1. $u_t = u_{xx}$ ve $u_0(x) = e^{-x}$ için @eq:pcl-heat-series serisi yakınsar mı? Toplamı nedir?
2. $t = 0$ doğrusu üzerinde $u_t = u_{xx}$ için Cauchy-Kovalevskaya teoreminin hangi varsayımı bozulur?
3. Lewy denkleminin çözümü olmadığında hangi varsayım bozulur?
:::
