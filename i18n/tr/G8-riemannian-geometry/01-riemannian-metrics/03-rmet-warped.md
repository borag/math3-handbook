---
title: "Çarpımlar ve bükülmüş çarpımlar"
source: content/G8-riemannian-geometry/01-riemannian-metrics/03-rmet-warped.md
source_hash: "a3627438"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(B, g_B)$ ve $(F, g_F)$ Riemann manifoldları olsun. $B \times F$'nin $(b, x)$'teki teğet uzayı $T_bB \oplus T_xF$'dir ve $g_B \oplus g_F$ çarpım metriği için $|(v, w)|^2 = |v|^2 + |w|^2$'dir. @sec:rmet-opening kısmındaki simit $S^1 \times S^1$, silindir ise $S^1 \times \mathbb{R}$'dir. Şimdi $F$'nin büyüklüğünün $B$'nin noktasına bağlı olmasına izin veriyoruz.

::: definition def:rmet-warped-product (Bükülmüş çarpım)
$f \colon B \to (0, \infty)$ pürüzsüz olsun. $B \times_f F$ ile gösterilen **bükülmüş çarpım** (warped product), $g = g_B + f^2 g_F$ metriğiyle $B \times F$ manifoldudur; yani $(b, x)$'te $|(v, w)|^2 = |v|^2 + f(b)^2 |w|^2$'dir. $f$ fonksiyonu bükme fonksiyonudur.
:::

$\{ b \} \times F$ alt kümesi, $F$'nin, bütün uzunlukları $f(b)$ ile çarpılmış bir kopyasıdır. $B$'nin bir kopyası olan $B \times \{ x \}$'e diktir.

Eksenden uzakta her dönel yüzey bir bükülmüş çarpımdır. $r$ profil eğrisi boyunca uzunluk, $f(r)$ de eksene uzaklık ise metriği $dr^2 + f(r)^2 d\theta^2$'dir; burada $B$ bir aralık ya da bir çember ve $F = S^1$'dir. Gauss eğriliği $K = -\frac{f''}{f}$'dir (@prop:gcv-revolution). @fig:rmet-warped içindeki resim üç durumu gösterir.

::: figure fig:rmet-warped {fig=g8-rmet-warped width=1.0}
Üç $dr^2 + f(r)^2 d\theta^2$ metriği. (a)-(c): $\sin r$, $\sqrt{1 + r^2}$ ve $e^{-r}$ bükme fonksiyonları. (d)-(f): bu metrikleri taşıyan dönel yüzeyler. Küre için $K = 1$, katenoit için $K = -\frac{1}{(1 + r^2)^2}$ ve psödoküre için $K = -1$'dir.
:::

$g$'yi pozitif bir fonksiyonla da çarpabiliriz. $u \in C^\infty(M)$ olan $e^{2u} g$ metrikleri $g$'nin konform sınıfını oluşturur. Bunlar $g$ ile aynı açıları ölçer. Stereografik haritada yuvarlak metrik, $\frac{4}{(1 + u^2 + v^2)^2}$ çarpanıyla, düz metriğe konformdur (@prop:tlie-round-metric).

## Dönel metrikler

$x \in \mathbb{R}^n \setminus \{ 0 \}$'ı, $r = |x|$ ve $\omega \in S^{n-1}$ ile $x = r\omega$ biçiminde yazın ve $ds^2$, $S^{n-1}$'in yuvarlak metriği olsun. $x$'in $dr \, \omega + r \, d\omega$ diferansiyelinin parçaları birbirine diktir, dolayısıyla düz metrik $dr^2 + r^2 ds^2$'dir.

::: definition def:rmet-rotational (Dönel metrik)
$n \ge 2$, $0 < b \le \infty$ ve $f \colon (0, b) \to (0, \infty)$ pürüzsüz olsun. Profili $f$ olan **dönel metrik** (rotational metric) şudur:
$$ g = dr^2 + f(r)^2 \, ds^2 $$ {#eq:rmet-rotational}
Bu, kutupsal koordinatlarda, $\{ x \in \mathbb{R}^n : 0 < |x| < b \}$ delinmiş yuvarı üzerinde bir metriktir.
:::

Bu metrik hangi $f$'ler için bütün yuvar üzerinde pürüzsüz bir metriğe genişler? Cevap, çift fonksiyonlar üzerine bir olgu gerektirir.

::: lemma lem:rmet-even (Uzaklığın çift fonksiyonları)
$\varphi \colon (-b, b) \to \mathbb{R}$ pürüzsüz olsun ve çift fonksiyon olsun. O zaman $x \mapsto \varphi(|x|)$, $\mathbb{R}^n$'nin $|x| < b$ yuvarı üzerinde pürüzsüzdür ve pürüzsüz ve çift fonksiyon olan bir $\chi$ ile $\varphi(r) = \varphi(0) + r^2 \chi(r)$'dir.
:::

::: proof
$\varphi'$ tek fonksiyon olduğundan $\varphi'(0) = 0$'dır ve $\varphi_1(r) = \int_0^1 \varphi''(rs) \, ds$ pürüzsüzdür, çift fonksiyondur ve $\varphi'(r) = r\varphi_1(r)$'yi sağlar. $\Phi(x) = \varphi(|x|)$ olsun. $k$ üzerinde tümevarımla, çift fonksiyon olan her $\varphi$ için $\Phi$'nin $C^k$ sınıfından olduğunu gösteririz. $\Phi$ süreklidir. $x \ne 0$ için
$$ \frac{\partial \Phi}{\partial x_i} = \varphi'(|x|) \frac{x_i}{|x|} = x_i \, \varphi_1(|x|) . $$ {#eq:rmet-even-derivative}
$x = 0$'da kısmi türevler $0$'dır, çünkü $\varphi'(0) = 0$'dır; dolayısıyla @eq:rmet-even-derivative orada da geçerlidir. İddia $k$ için doğruysa $\varphi_1(|x|)$, $C^k$ sınıfındandır, dolayısıyla $\Phi$'nin bütün kısmi türevleri de öyledir ve $\Phi$, $C^{k+1}$ sınıfındandır. Son olarak Taylor formülü $\chi(r) = \int_0^1 (1 - s) \varphi''(rs) \, ds$ verir; bu, pürüzsüzdür ve çift fonksiyondur.
:::

::: proposition prop:rmet-rotational (Merkezde pürüzsüzlük)
@eq:rmet-rotational dönel metriği, ancak ve ancak $f$, $(-b, b)$ üzerinde $f'(0) = 1$ olan, pürüzsüz ve tek fonksiyon olan bir fonksiyona genişliyorsa $\{ |x| < b \}$ yuvarı üzerinde pürüzsüz bir metriğe genişler.
:::

::: proof
$x = r\omega \ne 0$ ve $v \in \mathbb{R}^n$ olsun. $v$'nin radyal bileşeni $\frac{x \cdot v}{r}$'dir ve küre boyunca olan bileşeninin düz metrikteki karesi $r^2 ds^2(v, v) = |v|^2 - \frac{(x \cdot v)^2}{r^2}$'dir. Demek ki $\varphi(r) = \frac{f(r)^2}{r^2}$ ile
$$ g_x(v, v) = \frac{(x \cdot v)^2}{r^2} + \varphi(r) \Big( |v|^2 - \frac{(x \cdot v)^2}{r^2} \Big) = \varphi(r) \, |v|^2 + \frac{1 - \varphi(r)}{r^2} (x \cdot v)^2 . $$ {#eq:rmet-cartesian}

$f$ tek fonksiyon olsun ve $f'(0) = 1$ olsun. O zaman $\frac{f(r)}{r} = \int_0^1 f'(rs) \, ds$ pürüzsüzdür, çift fonksiyondur ve $0$'da $1$'e eşittir. Demek ki $\varphi$, $\varphi(0) = 1$ olan, pürüzsüz ve çift fonksiyon olan bir fonksiyona genişler. @lem:rmet-even gereğince $\varphi(r) = 1 + r^2\chi(r)$'dir ve $\varphi(|x|)$ ile $\chi(|x|)$ yuvar üzerinde pürüzsüzdür. @eq:rmet-cartesian gereğince $g_x(v, v) = \varphi(|x|)|v|^2 - \chi(|x|)(x \cdot v)^2$'dir, dolayısıyla $g$'nin bileşenleri pürüzsüzdür. $x = 0$'da bu $|v|^2$'dir ve pozitif tanımlıdır.

Tersine, $g$ pürüzsüz bir metriğe genişlesin ve $e_1, e_2$ standart tabanın ilk iki vektörü olsun. $|t| < b$ için $\psi(t) = g_{te_1}(e_2, e_2)$ fonksiyonu pürüzsüz ve pozitiftir. $t \ne 0$ için @eq:rmet-cartesian, $\psi(t) = \varphi(|t|)$ verir, dolayısıyla $\psi$ çift fonksiyondur. Öteki eksen üzerinde $t \ne 0$ için $g_{te_2}(e_2, e_2) = 1$'dir, çünkü $e_2$ orada radyaldir. İki fonksiyon da $t = 0$'da süreklidir ve oradaki değerleri $g_0(e_2, e_2)$'dir, dolayısıyla $\psi(0) = 1$'dir. Bu nedenle $\tilde{f}(t) = t \sqrt{\psi(t)}$ pürüzsüzdür ve tek fonksiyondur, $\tilde{f}'(0) = 1$'dir ve $t > 0$ için $\tilde{f}(t) = t \cdot \frac{f(t)}{t} = f(t)$'dir.
:::

::: example ex:rmet-cone (Koniler)
$a > 0$ ve $n = 2$ ile $f(r) = ar$ olsun. $dr^2 + a^2 r^2 d\theta^2$ metriği düzdür, çünkü $\alpha = a\theta$ ile $dr^2 + r^2 d\alpha^2$ olur. Ama merkezden $r$ uzaklığındaki çemberin uzunluğu $2\pi a r$'dir. $a < 1$ için bu, $\mathbb{R}^3$ içinde, doğruları eksenle $\arcsin a$ açısı yapan konidir. @prop:rmet-rotational gereğince $0$'da yalnızca $a = 1$ için pürüzsüzdür ve o zaman düzlemdir. @fig:rmet-cone içindeki resim ayrıca tepeyi yuvarlatan bir profil gösterir.
:::

::: figure fig:rmet-cone {fig=g8-rmet-cone width=1.0}
$0 \le r \le 2$ için $dr^2 + f(r)^2 d\theta^2$ metriğini taşıyan yüzeyler. (a) $f(r) = \frac{r}{2}$: doğruları eksenle $30$ derece yapan bir koni. (b) $f(r) = r$: düz disk. (c) $f'(0) = 1$ olan ve koninin $f' = \frac12$ eğimiyle biten pürüzsüz bir kalot.
:::

## Üç model metrik

$k \in \mathbb{R}$ için $\mathrm{sn}_k$, $f'' + kf = 0$'ın $f(0) = 0$ ve $f'(0) = 1$ olan çözümü olsun. Demek ki
$$ \mathrm{sn}_k(r) = \frac{\sin \sqrt{k} \, r}{\sqrt{k}} \ (k > 0) , \qquad \mathrm{sn}_0(r) = r , \qquad \mathrm{sn}_k(r) = \frac{\sinh \sqrt{-k} \, r}{\sqrt{-k}} \ (k < 0) . $$ {#eq:rmet-sn}
Her biri tek fonksiyondur ve $0$'daki türevi $1$'dir. Demek ki $dr^2 + \mathrm{sn}_k(r)^2 ds^2$, $\mathbb{R}^n$ içinde $0$ merkezli bir yuvar üzerinde pürüzsüz bir metriktir; $k > 0$ için $b = \frac{\pi}{\sqrt{k}}$, öbür durumlarda $b = \infty$'dur. $n = 2$ için eğriliği $-\frac{\mathrm{sn}_k''}{\mathrm{sn}_k} = k$'dir (@thm:egr-orthogonal).

$k = 0$ için bu, $\mathbb{R}^n$'nin metriğidir. $k = 1$ için $S^n$'nin bir nokta dışındaki metriğidir: $(r, \omega) \mapsto (\sin r \, \omega, \cos r)$ dönüşümünün $r$'ye göre türevi, uzunluğu $1$ olan $(\cos r \, \omega, -\sin r)$'dir ve dönüşüm, $S^{n-1}$'e teğet vektörleri $\sin r$ katına uzatır. $k = -1$ için hiperbolik uzaydır (@sec:rmet-hyperbolic).

Bir dönel metrikte $|v| \ge |dr(v)|$'dir; radyal $v$ için eşitlik vardır. $0$'dan $x$'e giden bir eğrinin, $r = |x|$ küresine ulaştığı bir ilk an vardır. Bu ana kadarki uzunluğu en az $|x|$'tir. Demek ki radyal doğru parçası bir en kısa eğridir ve $d(0, x) = |x|$'tir. $S^n$'nin her noktası, bir dönmeyle, merkez olabilir. Demek ki $S^n$ üzerinde uzaklık $\arccos(x \cdot y)$'dir ve $y = -x$ için bu, süreklilikten dolayı geçerlidir. G4 bunu $n = 2$ için buldu.

Kürenin iki merkezi vardır: $r = 0$ ve $r = \pi$. Genel olarak, $0 < r < L$ üzerindeki bir $dr^2 + f(r)^2 ds^2$ metriği, ancak ve ancak $f(r)$ ile $f(L - r)$'nin ikisi de @prop:rmet-rotational koşulunu sağlıyorsa bir küre üzerinde pürüzsüz bir metriğe kapanır.

::: check chk:rmet-warped
1. $dr^2 + \tanh^2 r \, ds^2$ metriği $r = 0$'da pürüzsüz müdür?
2. $dr^2 + (r + r^2)^2 \, ds^2$ metriği $r = 0$'da pürüzsüz müdür?
3. Birim kürede, bir noktaya uzaklığı $\frac{\pi}{6}$ olan noktaların çemberinin uzunluğu nedir?
:::
