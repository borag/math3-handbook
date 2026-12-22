---
title: Çözümler
source: content/N4-ordinary-differential-equations/02-linear-systems/solutions.md
source_hash: "744d3f6f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lsys-systems
1. $x_1 = y$ ve $x_2 = y'$ için: $x_1' = x_2$ ve $x_2' = x_1 - tx_2 + \sin t$. Sistem doğrusaldır; matrisi $\begin{bmatrix} 0 & 1 \\ 1 & -t \end{bmatrix}$, zorlama terimi $(0, \sin t)$'dir. Matris $t$'ye bağlıdır, bu yüzden katsayılar sabit değildir.
2. Denklem $y''' = 2y'' - y$ biçimindedir, yani $a_2 = -2$, $a_1 = 0$, $a_0 = 1$ ve $C = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ -1 & 0 & 2 \end{bmatrix}$.
3. Kütleler, her $t$ için $u = x_1 + x_2 = 0$ olduğunda, yani $x_2(0) = -x_1(0)$ ve $x_2'(0) = -x_1'(0)$ olduğunda birbirine ters yönde hareket eder.
:::

::: answer chk:lsys-exponential
1. Burada $A^2 = 0$, dolayısıyla $e^{tA} = I + tA = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$. Türevi $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix} = A$'dır ve $Ae^{tA} = A + tA^2 = A$.
2. @eq:lsys-group ve @eq:lsys-exp-bound ile $\lVert \mathbf{x}_0 \rVert = \lVert e^{-tA}e^{tA}\mathbf{x}_0 \rVert \le e^{|t|\lVert A \rVert}\lVert e^{tA}\mathbf{x}_0 \rVert$. Bu yüzden $\mathbf{x}_0 \ne \mathbf{0}$ olan bir çözüm hiçbir zaman $\mathbf{0}$ olmaz. Bu, $\mathbf{0}$ bir çözüm olduğu için teklikten de çıkar.
3. $\det e^{tA} = e^{t \operatorname{tr} A} = 1$.
:::

::: answer chk:lsys-computing
1. Burada $\tau = 0$ ve $q = -1$, dolayısıyla $w = 1$, $c = \cos t$, $s = \sin t$ ve $e^{tA} = (\cos t)I + (\sin t)A = \begin{bmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{bmatrix}$.
2. $P_1 = A - \lambda_1 I = 0$ eşitliği ancak ve ancak $A = \lambda_1 I$ ise sağlanır. O zaman $k \ge 1$ olan bütün $P_k$ matrisleri $0$ olur ve formül $e^{tA} = r_1(t)I = e^{\lambda_1 t}I$ verir.
3. Jordan biçimi $\lambda = -1$ için $3$ boyutlu tek bir bloktur, bu yüzden @eq:lsys-jordan-exp eşitliğinden elemanlar $e^{-t}$, $te^{-t}$ ve $t^2e^{-t}$ fonksiyonlarının bileşimleridir.
:::

::: answer chk:lsys-planar
1. İlk matriste $T = 5$ ve $D = -2 < 0$: bir eyerdir. İkincisinde $T = -2$ ve $D = 5 > T^2/4 = 1$: özdeğerleri $-1 \pm 2i$ olan kararlı bir odaktır; $a_{21} = -2 < 0$ olduğu için saat yönünde döner.
2. $\begin{bmatrix} 0 & 1 \\ -1 & -c \end{bmatrix}$ matrisinde $T = -c$ ve $D = 1$. $c = 0$ için merkez, $0 < c < 2$ için kararlı odak, $c = 2$ için dejenere düğüm, $c > 2$ için kararlı düğümdür.
3. $2$ özdeğerinin özdoğrusu boyunca, yani kararsız yön boyunca.
:::

::: answer chk:lsys-forced
1. $A = -1$, $b = 1$, $t_0 = 0$ ve $x_0 = 0$ için: $x(t) = \int_0^t e^{-(t - s)} \, ds = 1 - e^{-t}$. Bu, Bölüm 1'deki doğrusal denklemler formülünün verdiği çözümdür.
2. @eq:lsys-step ile $-A^{-1}\mathbf{b}$ denge noktası.
3. $i\omega$ bir özdeğerse $i\omega I - A$ tersinir değildir ve $\mathbf{p}$ için yazılan denklemin bazı $\mathbf{c}$ değerleri için çözümü yoktur. Örnek: $y'' + y = \cos t$, yani $A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$ ve $\omega = 1$ olan sistem. @ex:lsys-undetermined örneğine göre çözümleri $\frac12 t\sin t$ artı periyodik fonksiyonlardır ve hiçbiri periyodik değildir.
:::

::: answer chk:lsys-order-n
1. $\lambda^3 = 1$ denkleminin kökleri $1$ ve $-\frac12 \pm \frac{\sqrt 3}{2}i$'dir, dolayısıyla bir taban $e^t$, $e^{-t/2}\cos\frac{\sqrt 3}{2}t$ ve $e^{-t/2}\sin\frac{\sqrt 3}{2}t$'dir.
2. $1$ sayısı $(x - 1)^2$ için çift katlı köktür, bu yüzden $y = t^2(a + bt)e^t$. O zaman $D^2(at^2 + bt^3) = 2a + 6bt = t$ denkleminden $y = \frac16 t^3 e^t$ bulunur.
3. Burada $\omega_0 = 2$ ve @prop:lsys-resonance, ancak ve ancak $0 < c < 2\sqrt 2$ ise bir tepe olduğunu söyler.
:::

::: answer chk:lsys-laplace
1. Kaydırma kuralıyla $\dfrac{s + 1}{(s + 1)^2 + 4}$.
2. $sY + Y = 1/s$, dolayısıyla $Y = \dfrac{1}{s(s + 1)} = \dfrac1s - \dfrac{1}{s + 1}$ ve $y = 1 - e^{-t}$.
3. $H(s) = \dfrac{1}{s^2 + 4}$ ve $h(t) = \frac12 \sin 2t$.
:::

## Alıştırmalar

::: solution exr:lsys-third-order
$\mathbf{x} = (y, y', y'')$ için $C = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ -1 & 0 & 0 \end{bmatrix}$ olur ve karakteristik polinom $\lambda^3 + 1$'dir. Özdeğerler $-1$ ve $\frac12 \pm \frac{\sqrt 3}{2}i$'dir. @thm:lsys-order-n-basis gereğince gerçek bir taban $e^{-t}$, $e^{t/2}\cos\frac{\sqrt 3}{2}t$ ve $e^{t/2}\sin\frac{\sqrt 3}{2}t$'dir.
:::

::: solution exr:lsys-exp-simple
Köşegen matris için $e^{tA} = \operatorname{diag}(e^{2t}, e^{-t}, 1)$ ve $\mathbf{x}(t) = (e^{2t}, e^{-t}, 1)$.

İkinci matris $N$ için $N^2$'nin $(1, 3)$ köşesinde tek bir $1$ vardır ve $N^3 = 0$. Dolayısıyla
$$ e^{tN} = I + tN + \frac{t^2}{2}N^2 = \begin{bmatrix} 1 & t & t^2/2 \\ 0 & 1 & t \\ 0 & 0 & 1 \end{bmatrix}, \qquad \mathbf{x}(t) = \Big(1 + t + \frac{t^2}{2}, \ 1 + t, \ 1\Big) . $$
:::

::: solution exr:lsys-classify-five
1. $T = 4$, $D = 3 < T^2/4 = 4$: özdeğerleri $1$ ve $3$ olan kararsız bir düğüm. Kararlı değildir.
2. $T = 0$, $D = 9$: merkez, özdeğerler $\pm 3i$, $a_{21} = 3 > 0$ olduğu için saat yönünün tersine döner. Kararlıdır ama çözümler $\mathbf{0}$'a yakınsamaz: elipsler üzerinde dolanırlar.
3. $T = -2$, $D = 2 > 1$: kararlı odak, özdeğerler $-1 \pm i$, $a_{21} = 1$ olduğu için saat yönünün tersine döner. Bütün çözümler $\mathbf{0}$'a yakınsar.
4. $T = 2$, $D = -3$: eyer, özdeğerler $3$ ve $-1$. Kararlı değildir.
5. $T = -4$, $D = 4 = T^2/4$: çift katlı özdeğer $-2$ ve $A \ne -2I$, dolayısıyla kararlı dejenere düğüm. Bütün çözümler $\mathbf{0}$'a yakınsar.
:::

::: solution exr:lsys-order-n-solve
$\lambda^2 - 3\lambda + 2$ polinomunun kökleri $1$ ve $2$'dir, dolayısıyla $y = c_1 e^t + c_2 e^{2t}$. $c_1 + c_2 = 1$ ve $c_1 + 2c_2 = 0$ koşulları $y = 2e^t - e^{2t}$ verir.

$\lambda^2 + 4$ polinomunun kökleri $\pm 2i$'dir, dolayısıyla $y = c_1 \cos 2t + c_2 \sin 2t$. O zaman $c_1 = 0$ ve $2c_2 = 2$, yani $y = \sin 2t$.
:::

::: solution exr:lsys-putzer-compute
Burada $P_0 = I$, $P_1 = A - I = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ ve $P_2 = (A - I)P_1 = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$. Fonksiyonlar şöyledir: $r_1 = e^t$; $r_2' = r_2 + e^t$ ve $r_2(0) = 0$, dolayısıyla $r_2 = te^t$; $r_3' = 2r_3 + te^t$ ve $r_3(0) = 0$. $r_3 = (a + bt)e^t + ce^{2t}$ deneyin: $te^t$ ve $e^t$ katsayıları $b = 2b + 1$ ve $a + b = 2a$ verir, yani $a = b = -1$; $r_3(0) = 0$ ise $c = 1$ verir. Böylece $r_3 = e^{2t} - (1 + t)e^t$ ve
$$ e^{tA} = e^t I + te^t P_1 + \big(e^{2t} - (1 + t)e^t\big)P_2 = \begin{bmatrix} e^t & te^t & 0 \\ 0 & e^t & 0 \\ 0 & 0 & e^{2t} \end{bmatrix} . $$
Matris, $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ Jordan bloğu ve $[2]$ bloğuyla blok köşegendir; bunların üstelleri $e^t\begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$ ve $e^{2t}$'dir, sonuçlar uyuşur.
:::

::: solution exr:lsys-real-form
$T = 2$ ve $D = -3 + 8 = 5$, dolayısıyla $\lambda = 1 \pm \sqrt{1 - 5} = 1 \pm 2i$. $\lambda = 1 + 2i$ için $A - \lambda I$ matrisinin ilk satırı $(2 - 2i, -2)$'dir, dolayısıyla $\mathbf{v} = (1, 1 - i)$, $\mathbf{u} = (1, 1)$ ve $\mathbf{w} = (0, -1)$. Kontrol: $A\mathbf{u} = (1, 3) = \mathbf{u} - 2\mathbf{w}$ ve $A\mathbf{w} = (2, 1) = 2\mathbf{u} + \mathbf{w}$; @prop:lsys-real-pair, $a = 1$, $b = 2$ için bunu söyler. $P = \begin{bmatrix} 1 & 0 \\ 1 & -1 \end{bmatrix} = P^{-1}$, $c = \cos 2t$ ve $s = \sin 2t$ ile
$$ e^{tA} = Pe^{tM}P^{-1} = e^t\begin{bmatrix} c + s & -s \\ 2s & c - s \end{bmatrix} . $$
@alg:lsys-expm2 ile $\tau = 1$, $q = -4$, $w = 2$ ve $A - I = \begin{bmatrix} 2 & -2 \\ 4 & -2 \end{bmatrix}$ için $e^{tA} = e^t\big(cI + \frac{s}{2}(A - I)\big)$: aynı matris.
:::

::: solution exr:lsys-steady
$\omega_0 = 1$ ve $c = 1$ için @ex:lsys-forced-spring örneğine göre durağan durum $a(\omega)\cos(\omega t - \varphi(\omega))$'dur; burada
$$ a(\omega) = \frac{1}{\sqrt{(1 - \omega^2)^2 + \omega^2}}, \qquad \varphi(\omega) = \arg(1 - \omega^2 + i\omega) \in (0, \pi) . $$
@prop:lsys-resonance gereğince, $c^2 = 1 < 2$ olduğu için genlik $\omega_r = 1/\sqrt 2 \approx 0.707$ noktasında en büyüktür ve orada $a = 1/\sqrt{3/4} = 2/\sqrt 3 \approx 1.155$. $\omega = 1$ için $1 - \omega^2 + i\omega = i$, dolayısıyla $\varphi = \pi/2$, $a = 1$ ve durağan durum $\cos(t - \pi/2) = \sin t$'dir: kuvvetin çeyrek periyot gerisinde kalır.
:::

::: solution exr:lsys-laplace-tsin
$|f(t)| \le Me^{\alpha t}$ ve $s > \alpha$ olsun. $|h| < (s - \alpha)/2$ için
$$ \frac{F(s + h) - F(s)}{h} + \int_0^\infty te^{-st}f(t) \, dt = \int_0^\infty e^{-st}f(t)\Big(\frac{e^{-ht} - 1}{h} + t\Big) dt . $$
Taylor formülüyle $|e^{-ht} - 1 + ht| \le \frac12 h^2t^2e^{|h|t}$, dolayısıyla sağ taraf en çok $\frac{|h|}{2}\int_0^\infty Mt^2e^{-(s - \alpha - |h|)t} \, dt = \frac{|h|M}{(s - \alpha - |h|)^3}$'tür ve bu $0$'a yakınsar. Böylece $F'(s) = -\mathcal{L}\{tf\}(s)$. O zaman
$$ \mathcal{L}\{t\sin t\} = -\frac{d}{ds}\frac{1}{s^2 + 1} = \frac{2s}{(s^2 + 1)^2}, \qquad \mathcal{L}\{t\cos t\} = -\frac{d}{ds}\frac{s}{s^2 + 1} = \frac{s^2 - 1}{(s^2 + 1)^2} . $$
:::

::: solution exr:lsys-undetermined-solve
$y'' + 2y' + y = e^{-t}$ için $-1$ sayısı $(x + 1)^2$'nin çift katlı köküdür. $y = at^2e^{-t}$ deneyin: $p(x - 1) = x^2$ ve $D^2(at^2) = 2a = 1$. Genel çözüm $y = \big(\frac12 t^2 + c_1 + c_2 t\big)e^{-t}$'dir.

$y'' + y = t^2$ için $0$ sayısı bir kök değildir. $y = at^2 + bt + c$ deneyin: $2a + at^2 + bt + c = t^2$ denkleminden $a = 1$, $b = 0$, $c = -2$ bulunur. Genel çözüm $y = t^2 - 2 + c_1 \cos t + c_2 \sin t$'dir.
:::

::: solution exr:lsys-laplace-resonance
Dönüşüm $(s^2 + 1)Y = \frac{1}{s^2 + 1}$ verir, dolayısıyla $Y = \frac{1}{(s^2 + 1)^2}$. @exr:lsys-laplace-tsin ve tabloyla,
$$ \mathcal{L}\{\sin t\} - \mathcal{L}\{t\cos t\} = \frac{s^2 + 1}{(s^2 + 1)^2} - \frac{s^2 - 1}{(s^2 + 1)^2} = \frac{2}{(s^2 + 1)^2} . $$
Böylece $y = \frac12(\sin t - t\cos t)$. Kontrol: $y' = \frac12 t\sin t$, $y'' = \frac12(\sin t + t\cos t)$ ve $y'' + y = \sin t$, $y(0) = y'(0) = 0$. $-\frac12 t\cos t$ terimi büyür: kuvvet doğal frekansta etki eder.
:::

::: solution exr:lsys-picard-series
$k$ üzerinden tümevarımla: $\mathbf{x}_k(t) = \sum_{j=0}^{k}\frac{t^jA^j}{j!}\mathbf{x}_0$ ise
$$ \mathbf{x}_{k+1}(t) = \mathbf{x}_0 + \int_0^t \sum_{j=0}^{k}\frac{s^jA^{j+1}}{j!}\mathbf{x}_0 \, ds = \mathbf{x}_0 + \sum_{j=0}^{k}\frac{t^{j+1}A^{j+1}}{(j+1)!}\mathbf{x}_0 , $$
bu da bir sonraki kısmi toplamdır. $|t| \le T$ için terimler $\frac{(T\lVert A \rVert)^j}{j!}\lVert \mathbf{x}_0 \rVert$ ile sınırlıdır ve bunların toplamı yakınsar; dolayısıyla Weierstrass testiyle kısmi toplamlar $[-T, T]$ üzerinde $e^{tA}\mathbf{x}_0$'a düzgün yakınsar. Düzgün bir limit integralin içine alınabilir, bu yüzden $\mathbf{x}$ limiti $\mathbf{x}(t) = \mathbf{x}_0 + \int_0^t A\mathbf{x}(s) \, ds$ denklemini sağlar. İntegrand süreklidir, bu yüzden analizin temel teoremiyle $\mathbf{x}' = A\mathbf{x}$ ve $\mathbf{x}(0) = \mathbf{x}_0$. Bu, @prop:lsys-exp-derivative kullanmadan varlığı ispatlar.
:::

::: solution exr:lsys-node-proof
$\mathbf{x} = y_1\mathbf{v}_1 + y_2\mathbf{v}_2$ koordinatlarında çözüm $c_1e^{\lambda_1 t}\mathbf{v}_1 + c_2e^{\lambda_2 t}\mathbf{v}_2$'dir. $c_2 = 0$ ise yörünge $\mathbf{v}_1$ doğrusunun bir yarısı ya da $\mathbf{0}$ noktasıdır. $c_2 \ne 0$ olsun. $t \to \infty$ iken $e^{-\lambda_2 t}\mathbf{x}(t) = c_1e^{(\lambda_1 - \lambda_2)t}\mathbf{v}_1 + c_2\mathbf{v}_2 \to c_2\mathbf{v}_2$, çünkü $\lambda_1 - \lambda_2 < 0$. Böylece $\mathbf{x}(t) \to \mathbf{0}$ ve $\mathbf{x}(t)/\lVert \mathbf{x}(t) \rVert$ birim vektörü $c_2\mathbf{v}_2/\lVert c_2\mathbf{v}_2 \rVert$'ye yakınsar: yörünge $\mathbf{v}_2$ doğrusuna teğet olarak girer. $c_1 \ne 0$ ile $t \to -\infty$ iken $e^{-\lambda_1 t}\mathbf{x}(t) = c_1\mathbf{v}_1 + c_2e^{(\lambda_2 - \lambda_1)t}\mathbf{v}_2 \to c_1\mathbf{v}_1$, çünkü artık $(\lambda_2 - \lambda_1)t \to -\infty$. Böylece $\lVert \mathbf{x}(t) \rVert \to \infty$ ve yön $c_1\mathbf{v}_1$ yönüne yakınsar. $c_1 = 0$ ise yörünge $\mathbf{v}_2$ doğrusunun bir yarısıdır ve bu her zaman $\mathbf{v}_2$'ye paraleldir. $\mathbf{x}'(t) = c_1\lambda_1e^{\lambda_1 t}\mathbf{v}_1 + c_2\lambda_2e^{\lambda_2 t}\mathbf{v}_2$ için aynı hesap, yörüngenin teğetinin de $t \to \infty$ iken $\mathbf{v}_2$ yönüne, $t \to -\infty$ iken $\mathbf{v}_1$ yönüne yakınsadığını gösterir.
:::

::: solution exr:lsys-companion
$n$ üzerinden tümevarımla. $n = 1$ için $C = [-a_0]$ ve $\det(x + a_0) = x + a_0$. $n > 1$ için $\det(xI - C)$'yi, üstünde $x$, altında $a_0$ ve arada sıfırlar bulunan ilk sütun boyunca açın. $x$'in minörü, $x^{n-1} + a_{n-1}x^{n-2} + \dots + a_1$ polinomunun $C'$ eşlik matrisi için $xI - C'$'dir, dolayısıyla $x(x^{n-1} + \dots + a_1)$ katkısını verir. $a_0$'ın minörü köşegeninde $-1$ bulunan alt üçgen bir matristir ve determinantı $(-1)^{n-1}$'dir; açılımdaki işareti $(-1)^{n+1}$'dir. Böylece katkısı $a_0$'dır ve toplam $p(x)$ olur.

$C\mathbf{v} = \lambda\mathbf{v}$ ise ilk $n - 1$ satır $v_{k+1} = \lambda v_k$ der, dolayısıyla $\mathbf{v} = v_1(1, \lambda, \dots, \lambda^{n-1})$. Her özuzay $1$ boyutludur. Bir matris, ancak ve ancak özuzaylarının boyutları toplamı $n$ ise köşegenleştirilebilirdir; burada bu, $n$ farklı özdeğer, yani $p$'nin $n$ farklı kökü demektir.
:::

::: solution exr:lsys-bounded
$A = PJP^{-1}$ olsun, $J$ karmaşık Jordan biçimi. Gerçek çözümler $[0, \infty)$ üzerinde ancak ve ancak $e^{tA}$ sınırlıysa sınırlıdır, çünkü sütunları çözümdür ve her çözüm $e^{tA}\mathbf{x}_0$'dır. $P$ ve $P^{-1}$ sabittir, dolayısıyla bu, ancak ve ancak $e^{tJ}$ sınırlıysa, yani her bloğun üsteli sınırlıysa geçerlidir. $\lambda$ özdeğerli, $m$ boyutlu bir blok için @eq:lsys-jordan-exp eşitliğindeki matrisin elemanları $0 \le k < m$ için $e^{\lambda t}t^k/k!$'dir; mutlak değerleri $e^{t\operatorname{Re}\lambda}t^k/k!$'dir. $\operatorname{Re}\lambda < 0$ ise $0$'a yakınsarlar. $\operatorname{Re}\lambda > 0$ ise sınırsızdırlar. $\operatorname{Re}\lambda = 0$ ise $t^k/k!$ olurlar ve ancak ve ancak $m = 1$ ise sınırlıdırlar.
:::

::: solution exr:lsys-putzer-general
$g_k$ sağ taraftaki toplam olsun. O zaman $g_1 = e^{\lambda_1 t}$. $k \ge 2$ için $g_k(0) = \sum_j 1/\prod_{i \ne j}(\lambda_j - \lambda_i) = 0$: bu toplam, sabit $1$'i $\lambda_1, \dots, \lambda_k$ noktalarında Lagrange biçiminde interpole eden, derecesi $k$'dan küçük polinomun baş katsayısıdır ve bu polinom sabit $1$'dir. Sonra,
$$ g_k' - \lambda_k g_k = \sum_{j=1}^{k}\frac{(\lambda_j - \lambda_k)e^{\lambda_j t}}{\prod_{i \le k, i \ne j}(\lambda_j - \lambda_i)} = \sum_{j=1}^{k-1}\frac{e^{\lambda_j t}}{\prod_{i \le k-1, i \ne j}(\lambda_j - \lambda_i)} = g_{k-1} , $$
çünkü $j = k$ terimi sıfırdır ve $\lambda_j - \lambda_k$ çarpanı sadeleşir. Böylece $g_k$, $r_k$ ile aynı birinci mertebeden doğrusal denklemi ve aynı başlangıç değerini sağlar; teklikten $g_k = r_k$. Noktalar çakıştığında bölünmüş fark, farklar yerine türevlerle yazılan çakışık biçime dönüşür: örneğin $\lambda = \lambda_1 = \lambda_2$ noktasında $r_2 = te^{\lambda_1 t} = \frac{\partial}{\partial\lambda}e^{\lambda t}$. $r_k$ fonksiyonları, @eq:lsys-putzer-system sisteminin açık çözümlerinin gösterdiği gibi $\lambda_j$'lere sürekli bağlıdır, bu yüzden çakışık durum, farklı durumun limitidir.
:::

::: solution exr:lsys-dubious
$T = -18$ ve $D = -1519 + 1536 = 17$, dolayısıyla özdeğerler $-1$ ve $-17$, özvektörler $(1, 2)$ ve $(3, 4)$'tür. $P = \begin{bmatrix} 1 & 3 \\ 2 & 4 \end{bmatrix}$ ve $P^{-1} = \begin{bmatrix} -2 & 3/2 \\ 1 & -1/2 \end{bmatrix}$ ile
$$ e^A = \begin{bmatrix} -2e^{-1} + 3e^{-17} & \frac32(e^{-1} - e^{-17}) \\ -4e^{-1} + 4e^{-17} & 3e^{-1} - 2e^{-17} \end{bmatrix} \approx \begin{bmatrix} -0.7358 & 0.5518 \\ -1.4715 & 1.1036 \end{bmatrix} . $$
Terimler $A^k/k! = P\operatorname{diag}((-1)^k, (-17)^k)P^{-1}/k!$'dir ve $17^k/k!$ içeren kısım $k = 16$ civarında en büyüktür; orada $17^{16}/16! \approx 2.3 \cdot 10^6$. Bu, $(3, 4)^T(1, -\frac12)$ matrisinin elemanlarıyla çarpılınca yaklaşık $9 \cdot 10^6$ büyüklüğünde terimler verir. Terimlerin işareti dönüşümlü olarak değişir ve yaklaşık $1$ büyüklüğündeki elemanlara kadar birbirini götürür. Her terim, kendi büyüklüğünün yaklaşık $10^{-16}$ katı bir yuvarlama hatası taşır, dolayısıyla toplamın hatası yaklaşık $10^{-9}$'dur ve $16$ basamaktan yalnızca yaklaşık $9$'u doğrudur. Bir program, $2.7 \cdot 10^{-9}$ göreli hatayı doğrular. Ölçekleme ve kare alma, normu $\frac12$'nin altına indirmek için $A$'yı $2^8$'e böler. O zaman serinin terimleri baştan itibaren azalır ve terimler birbirini götürmez; sekiz kare alma ise yalnızca birkaç basamak kaybettirir: aynı program $1.8 \cdot 10^{-13}$ göreli hata verir.
:::

::: solution exr:lsys-atlas
Bir program dört elemanı rastgele seçer, $T$ ve $D$'yi hesaplar ve $10^{-12}$ gibi küçük bir toleransla `Classify` çağırır. Çok sayıda matrisle yapılan denemelerde yaklaşık yarısı eyer, yaklaşık $\%32$'si odak ve yaklaşık $\%18$'i düğümdür. Eyerler için yarı oranı simetriden çıkar: bir matrisin iki satırının yerini değiştirmek dağılımı korur ve $D$'nin işaretini değiştirir. Merkezler, yıldız ve dejenere düğümler ve $D = 0$ olan matrisler hiç görülmez, çünkü $T = 0$ ekseni, $D = T^2/4$ parabolü ya da $D = 0$ doğrusu üzerindedirler. Bunlar olasılığı sıfır olan kümelerdir ve rastgele bir matris onları ıskalar. Bu, @thm:lsys-classification teoreminden sonraki açıklamanın sayımla ilgili yüzüdür: sınır türleri küçük değişikliklerde kırılgandır.
:::

::: solution exr:lsys-lean
`NormedSpace.exp_zero`, $0$'ın üstelinin $1$ olduğunu, `Matrix.exp_diagonal` ise köşegen bir matrisin üstelinin, üstellerin köşegeni olduğunu söyler. Son ifade için `Pi.exp_def` bir vektörün üstelini eleman eleman hesaplar, `Real.exp_eq_exp_ℝ` `Real.exp` ile `NormedSpace.exp`'i özdeşleştirir ve `fin_cases` iki elemanı kontrol eder.

```lean
open NormedSpace

example : NormedSpace.exp (0 : Matrix (Fin 2) (Fin 2) ℝ) = 1 :=
  NormedSpace.exp_zero

example (v : Fin 2 → ℝ) :
    NormedSpace.exp (Matrix.diagonal v) = Matrix.diagonal (NormedSpace.exp v) :=
  Matrix.exp_diagonal v

example (a b : ℝ) :
    NormedSpace.exp (Matrix.diagonal ![a, b]) =
      Matrix.diagonal ![Real.exp a, Real.exp b] := by
  rw [Matrix.exp_diagonal, Pi.exp_def, Real.exp_eq_exp_ℝ]
  congr 1
  funext i
  fin_cases i <;> rfl
```
:::
