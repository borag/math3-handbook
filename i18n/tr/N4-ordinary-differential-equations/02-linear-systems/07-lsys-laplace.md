---
title: Laplace dönüşümü
source: content/N4-ordinary-differential-equations/02-linear-systems/07-lsys-laplace.md
source_hash: "b1cac5ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Laplace dönüşümü, sabit katsayılı bir doğrusal denklemi ve başlangıç değerlerini tek bir cebirsel denkleme çevirir. Devrelerde ve kontrol teorisinde olduğu gibi, $0$ anında başlayan ve açılan ya da sıçrayan bir kuvvet içeren problemler için uygundur. $[0, \infty)$ üzerinde, çok hızlı büyümeyen fonksiyonları ele alıyoruz.

## Dönüşüm

Bir $f \colon [0, \infty) \to \mathbb{C}$ fonksiyonu için, $|f(t)| \le Me^{\alpha t}$ eşitsizliğini her $t \ge 0$ için sağlayan $M$ ve $\alpha$ sabitleri varsa, $f$ fonksiyonu $\alpha$ [üstel mertebe]{.idx}sindendir. Her sınırlı aralıkta $f$'nin yalnızca sonlu sayıda sıçraması varsa, her sıçrama noktasında tek yönlü limitler varsa ve $f$ başka yerlerde sürekliyse, $f$ parçalı süreklidir.

::: definition def:lsys-laplace (Laplace dönüşümü)
$f$, $[0, \infty)$ üzerinde parçalı sürekli ve $\alpha$ üstel mertebesinden olsun. $f$'nin **Laplace dönüşümü** (Laplace transform) şu fonksiyondur:
$$ F(s) = \mathcal{L}\{f\}(s) = \int_0^\infty e^{-st} f(t) \, dt \qquad (s > \alpha) . $$ {#eq:lsys-laplace}
:::

::: lean def:lsys-laplace
:::

Bu integral, bir [[improper-integral]] olarak $s > \alpha$ için mutlak yakınsar, çünkü $|e^{-st}f(t)| \le Me^{-(s - \alpha)t}$ ve $\int_0^\infty Me^{-(s - \alpha)t} \, dt = M/(s - \alpha)$. Aynı sınır $|F(s)| \le M/(s - \alpha)$ verir, dolayısıyla $s \to \infty$ iken $F(s) \to 0$ olur. Dönüşüm doğrusaldır: $\mathcal{L}\{af + bg\} = aF + bG$.

::: example ex:lsys-laplace-table (İlk dönüşümler)
1. Karmaşık bir $a$ için $f = e^{at}$ alındığında, $s > \operatorname{Re} a$ için $F(s) = \int_0^\infty e^{-(s - a)t} \, dt = \dfrac{1}{s - a}$ olur. $a = 0$ ile $\mathcal{L}\{1\} = 1/s$ bulunur.
2. $a = \pm ib$ ve doğrusallıkla, $s > 0$ için $\mathcal{L}\{\cos bt\} = \frac12\big(\frac{1}{s - ib} + \frac{1}{s + ib}\big) = \dfrac{s}{s^2 + b^2}$ ve $\mathcal{L}\{\sin bt\} = \dfrac{b}{s^2 + b^2}$ olur.
3. $f = t^n$ için kısmi integrasyon $\mathcal{L}\{t^n\} = \frac{n}{s}\mathcal{L}\{t^{n-1}\}$ verir, dolayısıyla $s > 0$ için $\mathcal{L}\{t^n\} = \dfrac{n!}{s^{n+1}}$ olur.
4. Kaydırma kuralı: $\mathcal{L}\{e^{at}f\}(s) = F(s - a)$, doğrudan tanımdan çıkar. Böylece $\mathcal{L}\{t^n e^{at}\} = n!/(s - a)^{n + 1}$ olur.
:::

## Türevler çarpıma dönüşür

::: theorem thm:lsys-laplace-derivative (Bir türevin dönüşümü)
$f$, $[0, \infty)$ üzerinde sürekli ve $\alpha$ üstel mertebesinden olsun; $f'$ de parçalı sürekli ve üstel mertebeden olsun. O zaman $s > \alpha$ için
$$ \mathcal{L}\{f'\}(s) = sF(s) - f(0) . $$ {#eq:lsys-laplace-derivative}
:::

::: proof
$T > 0$ olsun ve $t_1 < \dots < t_k$, $f'$'nin $(0, T)$ içindeki sıçrama noktaları olsun. Aralarındaki her aralıkta $f$ sürekli türevlenebilirdir ve her parçada kısmi integrasyon şunu verir:
$$ \int_0^T e^{-st}f'(t) \, dt = \Big[e^{-st}f(t)\Big]_0^T + s\int_0^T e^{-st}f(t) \, dt , $$
çünkü $f$ sürekli olduğundan sıçrama noktalarındaki sınır terimleri birbirini götürür. Şimdi $T \to \infty$ iken $|e^{-sT}f(T)| \le Me^{-(s - \alpha)T} \to 0$ olur. $T \to \infty$ alın: sol taraf $\mathcal{L}\{f'\}(s)$'e, sağ taraf $-f(0) + sF(s)$'e yakınsar.
:::

Teoremi iki kez uygulamak, $f$ ve $f'$ sürekli olduğunda $\mathcal{L}\{f''\} = s^2F - sf(0) - f'(0)$ verir. Genel olarak şu eşitlik elde edilir:
$$ \mathcal{L}\{f^{(n)}\} = s^n F(s) - s^{n-1}f(0) - s^{n-2}f'(0) - \dots - f^{(n-1)}(0) . $$
Böylece $p(D)y$'nin dönüşümü, $p(s)Y(s)$ eksi başlangıç değerlerinden oluşan $s$ cinsinden bir polinomdur.

$Y$'den $y$'ye geri dönmek için dönüşümün birebir olması gerekir. Bunu ispatsız veriyoruz: üstel mertebeden iki sürekli fonksiyonun dönüşümleri bütün büyük $s$ değerleri için aynıysa, bu fonksiyonlar eşittir. Bununla, dönüşüm tablosunu tersten okumak çözümü verir.

::: example ex:lsys-laplace-solve (Bir başlangıç değer problemi)
$y(0) = y'(0) = 0$ ile $y'' + 3y' + 2y = 1$ denklemini çözün. Çözüm, @thm:lsys-variation-constants ve @eq:lsys-exp-bound gereğince üstel mertebedendir, bu yüzden iki tarafın dönüşümünü alabiliriz:
$$ s^2Y + 3sY + 2Y = \frac{1}{s}, \qquad Y(s) = \frac{1}{s(s + 1)(s + 2)} = \frac{1/2}{s} - \frac{1}{s + 1} + \frac{1/2}{s + 2} , $$
burada son adımda basit kesirlere ayırdık. Tablo $y(t) = \frac12 - e^{-t} + \frac12 e^{-2t}$ verir. Bu çözümde $y(0) = 0$, $y'(0) = 0$ ve $y \to \frac12$ olur; bu limit, zorlanan denklemin denge noktasıdır.
:::

Yöntem, @sec:lsys-order-n kısmında üç adımda yapılanı tek adımda yapar: homojen çözümler, bir özel çözüm ve başlangıç değerlerine uydurma. İş, bir rasyonel fonksiyonun basit kesirlerine kayar. Paydasının kökleri, karakteristik polinomun ve $G$'nin paydasının kökleridir.

## Evrişim

::: proposition prop:lsys-convolution (Bir evrişimin dönüşümü)
$f$ ve $g$, $\alpha$ üstel mertebesinden ve parçalı sürekli olsun ve evrişimleri şöyle tanımlansın:
$$ (f * g)(t) = \int_0^t f(t - u)g(u) \, du . $$
O zaman $f * g$, her $\alpha' > \alpha$ için $\alpha'$ üstel mertebesindendir ve $s > \alpha$ için $\mathcal{L}\{f * g\}(s) = F(s)G(s)$ olur.
:::

::: proof
$|f|, |g| \le Me^{\alpha t}$ ile $|(f * g)(t)| \le M^2 te^{\alpha t}$ bulunur; bu, $\alpha' > \alpha$ için en çok bir sabit çarpı $e^{\alpha' t}$ kadardır. $s > \alpha$ için $F(s)G(s)$'i, $u, v \ge 0$ kadranı üzerinde $e^{-s(v + u)}f(v)g(u)$ fonksiyonunun çift integrali olarak yazın ve $t = u + v$ koyun. Yeni bölge $0 \le u \le t$ olur ve Fubini teoremi (@thm:fubini-region, $t \le T$ üçgenleri üzerinde, ardından $T \to \infty$) şunu verir:
$$ F(s)G(s) = \int_0^\infty e^{-st} \int_0^t f(t - u)g(u) \, du \, dt = \mathcal{L}\{f * g\}(s) . $$
İntegral sırasını değiştirmeye izin vardır, çünkü $|e^{-s(u+v)}f(v)g(u)|$ fonksiyonunun integrali en çok $M^2/(s - \alpha)^2$'dir.
:::

Sıfır başlangıç değerli $p(D)y = g$ denklemi için $p(s)Y(s) = G(s)$ olur, dolayısıyla şunu buluruz:
$$ Y(s) = H(s)G(s), \qquad H(s) = \frac{1}{p(s)} . $$ {#eq:lsys-transfer}
$H$ fonksiyonu denklemin [aktarım fonksiyonu]{.idx}dur ve ters dönüşümü $h$, [darbe yanıtı]{.idx}dır. @prop:lsys-convolution gereğince çözüm $y = h * g$ olur; bu, kuvvetin darbe yanıtıyla integralidir. Bu yine sabitlerin değişimidir: $\mathbf{x}' = A\mathbf{x} + \mathbf{b}$ sistemi için $e^{tA}$'nın dönüşümü büyük $s$ değerlerinde $(sI - A)^{-1}$'dir ve @eq:lsys-variation içindeki integral, $e^{tA}$ ile $\mathbf{b}$'nin evrişimidir. Sanal eksen üzerinde $H(i\omega)$, @ex:lsys-forced-spring içindeki karmaşık genlik $Y$'dir ve $|H(i\omega)|$ rezonans eğrisidir.

## Basamak girdisi

[Birim basamak]{.idx} $u(t)$, $t < 0$ için $0$, $t \ge 0$ için $1$'dir; $t = 0$ anında açılan bir pil $E\,u(t)$ gerilimini verir. @eq:lsys-rlc devresini $L = 1$, $R = 0.5$, $C = 1$ ve $E = 1$ ile, $t = 0$ anında durgun olarak alın. $q(0) = q'(0) = 0$ ile şunu buluruz:
$$ (s^2 + 0.5s + 1)Q(s) = \frac{1}{s}, \qquad Q(s) = \frac{1}{s} - \frac{s + 0.5}{s^2 + 0.5s + 1} . $$
Kareye tamamlayın: $\beta = \sqrt{15}/4 \approx 0.968$ ile $s^2 + 0.5s + 1 = (s + 0.25)^2 + \beta^2$ olur. Sonra kaydırma kuralını kullanın:
$$ q(t) = 1 - e^{-t/4}\Big(\cos \beta t + \frac{1}{4\beta}\sin \beta t\Big) . $$ {#eq:lsys-rlc-step}
@fig:lsys-laplace-step içinde görüldüğü gibi yük, son değeri olan $1$'i aşar, altına düşer ve yerleşir. İlk maksimum $\beta t = \pi$ noktasındadır ve orada $q = 1 + e^{-\pi/(4\beta)} \approx 1.44$ olur. $\%44$'lük aşma, küçük direncin bedelidir.

::: figure fig:lsys-laplace-step {fig=n4-lsys-laplace-step width=0.8}
$E = 1$ için $E\,u(t)$ basamak girdisi (kesikli) ve $L = 1$, $R = 0.5$, $C = 1$ olan RLC devresinin $q(t)$ yükü (sürekli). Yük $t = \pi/\beta \approx 3.24$ anında son değerini aşarak $1.44$'e çıkar ve $e^{-t/4}$ gibi sönen salınımlarla $1$'de yerleşir.
:::

::: pitfall pit:lsys-laplace-initial
Dönüşüm $t = 0$ anında başlar ve @eq:lsys-laplace-derivative, $f(0)$ değerini sağdan alır. Başlangıç değerleri başka bir $t_0$ anında verilen bir problem için önce $t \mapsto t - t_0$ kaydırması gerekir. Ayrıca dönüşüm, $t < 0$ için $f$'den hiçbir şey görmez: $[0, \infty)$ üzerinde aynı olan iki fonksiyonun dönüşümü aynıdır.
:::

::: check chk:lsys-laplace
1. $\mathcal{L}\{e^{-t}\cos 2t\}$ ifadesini bulun.
2. $y(0) = 0$ ile $y' + y = 1$ denklemini dönüşümle çözün.
3. $y'' + 4y = g$ denkleminin aktarım fonksiyonu nedir ve darbe yanıtı nedir?
:::
