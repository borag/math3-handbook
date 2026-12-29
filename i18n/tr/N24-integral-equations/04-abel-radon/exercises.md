---
title: "Alıştırmalar"
source: content/N24-integral-equations/04-abel-radon/exercises.md
source_hash: "eae1a7e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:abeq-constant {level=1}
$0 < \alpha < 1$ olsun. @eq:abeq-abel Abel denklemini $f(t) = 1$ için ve $f(t) = t$ için çözün. Birinci çözümü denklemde yerine koyarak kontrol edin.
:::

::: exercise exr:abeq-half-twice {level=1}
Önce $J^{1/2} 1$'i, sonra $J^{1/2} J^{1/2} 1$'i @eq:abeq-order tanımından, @eq:abeq-semigroup olmadan hesaplayın.
:::

::: exercise exr:abeq-ring {level=1}
$1 \le r \le 2$ için $f(r) = 1$ ve başka yerde 0 olsun. $F(p)$ doğru integrali dönüşümünü bütün $p \ge 0$ için hesaplayın. $F$ hangi $p$'de en büyüktür?
:::

::: exercise exr:abeq-line-time {level=1}
Bir tel, yerle $\vartheta$ açısı yapan bir doğrudur. $S'$'yü ve $T(h)$'yi hesaplayın. Hangi açı için boncuk, aynı yükseklikten serbest düşüşün iki katı süreye gerek duyar?
:::

::: exercise exr:abeq-beta-integral {level=2}
$0 < \alpha < 1$ olsun. Ters çevirme, $I = \int_0^1 \tau^{-\alpha} (1 - \tau)^{\alpha - 1} \, d\tau$ integraline dayanır. Bu alıştırmada onu $\Gamma$ fonksiyonu olmadan hesaplayacaksınız.

1. $I = \int_0^\infty \frac{w^{\alpha - 1}}{1 + w} \, dw$ olduğunu gösterin.
2. $\frac{z^{\alpha - 1}}{1 + z}$'nin pozitif eksenin çevresinde integralini alın ve $-1$'deki rezidüyü kullanın (@thm:res-residue-theorem). $I = \frac{\pi}{\sin \pi\alpha}$ olduğunu gösterin.
:::

::: exercise exr:abeq-unbounded {level=2}
$f$, $[0, T]$ üzerinde sürekli olsun ve $u \in L^1(0, T)$, @eq:abeq-abel denklemini çözsün.

1. $u$ sınırlıysa $f(0) = 0$ olduğunu gösterin. Demek ki $f(0) \ne 0$ için çözüm sınırlı değildir.
2. Her $\alpha$ için, $f(0) = 0$ olan ve çözümü yine de sınırlı olmayan bir $f$ fonksiyonu bulun.
:::

::: exercise exr:abeq-other-side {level=2}
$0 < \alpha < 1$ ve $f \in C^1[0, 1]$ olsun.
$$ \int_t^1 \frac{u(s)}{(s - t)^\alpha} \, ds = f(t) , \qquad 0 < t < 1 , $$
denklemini $u \in L^1(0, 1)$ için çözün. Cevabı, integralin altında $f'$ ile yazın. $f(t) = 1 - t$ için $u$ nedir?
:::

::: exercise exr:abeq-disc-center {level=2}
$0 < \varepsilon < b$ olsun.

1. $|x| < b$ için $f = c$ ve $|x| > b$ için $f = 0$ olsun. $F_0(q)$'yu ve @eq:abeq-radon formülünün sağ yanını $x = 0$ merkezinde hesaplayın. $f$ fonksiyonu sürekli değildir. Formül yine de $f(0)$'ı verir mi?
2. Değerin ne kadarı $q < \frac b2$ olan doğrulardan gelir?
3. 1'dekinin aynısını, $\varepsilon < |x| < b$ için $c$ ve başka yerde 0 olan fonksiyon için yapın.
:::

::: exercise exr:abeq-moment-test {level=2}
1. $f$, merkezi $a$ ve yarıçapı $\rho$ olan daire üzerinde 1, dışarıda 0 olsun. @eq:abeq-moments formülünü $m = 0$ ve $m = 1$ için doğrudan $Rf$'den kontrol edin.
2. Bir tarayıcı bir cisim için $Rf(0, p)$ ve $Rf(\frac\pi2, p)$'yi veriyor. Cismin kütlesini ve kütle merkezini nasıl bulursunuz?
3. $e^{-\pi p^2} (1 + p \cos \varphi)$ ve $e^{-\pi p^2} (1 + p \cos 3\varphi)$ fonksiyonlarının hangisi bir $f$ Schwartz fonksiyonu için $Rf$ olamaz? İkisi de @eq:abeq-even eşitliğini sağlar.
:::

::: exercise exr:abeq-parabola {level=2}
Tel, $a > 0$ ile $y = \frac{x^2}{4a}$ parabolüdür.

1. $T(h) = \sqrt{\frac2g} \int_0^{\pi/2} \sqrt{a + h \sin^2 \psi} \, d\psi$ olduğunu gösterin.
2. $T(h)$'nin $h$ ile birlikte arttığını ve $h \to 0$ iken $T(h) \to \pi \sqrt{\frac{a}{2g}}$ olduğunu gösterin. Hangi sikloidin süresi budur?
3. $h$'ye göre birinci mertebeye kadar açın ve $h = 0.25$ için @sec:abeq-opening kısmındaki tabloyla karşılaştırın.
:::

::: exercise exr:abeq-cauchy-function {level=2}
$f(r) = \frac{1}{1 + r^2}$ olsun.

1. $F(p)$ doğru integrali dönüşümünü hesaplayın.
2. Bu fonksiyon için @eq:abeq-radial-inversion formülünü $p^2 = r^2 + q^2$ değişken değiştirmesiyle kontrol edin.
:::

::: exercise exr:abeq-residues {level=2}
$k \ge 1$ bir tam sayı ve $p \ne 0$ olsun.

1. $k \ge 2$ için $\int_{-\infty}^\infty \frac{dt}{(p + it)^k}$'yi rezidü teoremiyle hesaplayın. Hangi yarı düzlem kolay seçimdir?
2. $k = 1$ için integral mutlak yakınsamaz. $\lim_{L \to \infty} \int_{-L}^L \frac{dt}{p + it}$'yi hesaplayın.
3. $c$ karmaşık bir sayı ve $k \ge 2$ olsun. $\frac{1}{(z - c)^k}$'nin hangi doğrular üzerinden integrali 0'a eşittir? 0 ve 1 çıkarılmış düzlemde, bu iki noktadan geçmeyen her doğru üzerinden integrali 0 olan bir fonksiyon verin.
:::

::: exercise exr:abeq-decay {level=3}
$f \in C^1[0, \infty)$, $\int_0^\infty |f'(r)| \, dr < \infty$ ve $c, \varepsilon > 0$ ile $r \ge 1$ için $|f(r)| \le \frac{c}{r^{1 + \varepsilon}}$ olsun.

1. @eq:abeq-radial-transform ifadesindeki $F(p)$'nin her $p \ge 0$ için mutlak yakınsadığını gösterin. $H(p) = 2p \int_p^\infty \frac{f'(r)}{\sqrt{r^2 - p^2}} \, dr$ olsun. $H$'nin, $0 \le p_1 < p_2$ olan her $(p_1, p_2)$ aralığında integrallenebilir ve $F(p_2) - F(p_1) = \int_{p_1}^{p_2} H(p) \, dp$ olduğunu gösterin. Demek ki hemen her yerde $F' = H$'dir.
2. $0 \le r < \rho$ için $\int_r^\rho \frac{p \, dp}{\sqrt{(p^2 - r^2)(\rho^2 - p^2)}} = \frac\pi2$ olduğunu gösterin.
3. @eq:abeq-radial-inversion formülünü her $r \ge 0$ için, @sec:abeq-inversion kısmının sonuçları olmadan ispatlayın.
4. @ex:abeq-radial-table ve @exr:abeq-cauchy-function içindeki hangi fonksiyonlar hipotezleri sağlar?
:::

::: exercise exr:abeq-cosine-kernel {level=3}
$c > 0$ olsun ve şu denklemi ele alın:
$$ \int_0^t \frac{\cos \big( c \sqrt{t^2 - s^2} \big)}{\sqrt{t^2 - s^2}} \, u(s) \, ds = f(t) , \qquad 0 < t < T . $$ {#eq:abeq-cosine-kernel}

1. Denklemi $t^2$ ve $s^2$ değişkenleriyle @eq:abeq-general biçimine getirin. En çok bir $u \in L^1(0, T)$ çözümü olduğunu gösterin.
2. $0 \le s < x$ için şunu gösterin:
$$ \int_s^x \frac{t \, \cosh \big( c \sqrt{x^2 - t^2} \big) \cos \big( c \sqrt{t^2 - s^2} \big)}{\sqrt{x^2 - t^2} \, \sqrt{t^2 - s^2}} \, dt = \frac\pi2 . $$ {#eq:abeq-cosine-identity}
$t^2 = s^2 + (x^2 - s^2) \sin^2 \psi$ alın ve bir çember üzerinde $\cosh z$ fonksiyonuna bakın.
3. Buradan $\int_0^x u(s) \, ds$ için bir formül çıkarın.
4. Denklemi $f = 1$ için çözün.
:::

::: exercise exr:abeq-three-space {level=3}
$f \in C^2(\mathbb{R}^3)$'ün kompakt desteği olsun. Bir $\omega$ birim vektörü ve $p \in \mathbb{R}$ için $P(\omega, p)$, $f$'nin $x \cdot \omega = p$ düzlemi üzerinden integrali olsun.

1. $f$ radyal, $f(x) = h(|x|)$ olsun. $P(\omega, p) = 2\pi \int_{|p|}^\infty h(r) \, r \, dr$ olduğunu gösterin. $r > 0$ için $h(r)$'yi ve $h(0)$'ı $P$'den, türevlerle ve integral olmadan bulun.
2. Şimdi $f$ keyfî olsun. Şunu gösterin:
$$ f(x) = - \frac{1}{8\pi^2} \int_{S^2} \partial_p^2 P(\omega, x \cdot \omega) \, d\sigma(\omega) . $$ {#eq:abeq-three-space}
Burada $\sigma$, birim küre üzerindeki alandır.
3. $f(x)$'i bulmak için hangi düzlemler gerekir? @thm:abeq-radon ile karşılaştırın.
:::

::: exercise exr:abeq-step {level=3}
$0 < \alpha < 1$ olsun, $k$, $0 \le s \le t \le 1$ üzerinde sürekli olsun ve bütün $s \le t, t'$ için $|k(t, s) - k(t', s)| \le M_1 |t - t'|$ olsun. Şöyle alın:
$$ (Au)(t) = \int_0^t \frac{k(t, s)}{(t - s)^\alpha} \, u(s) \, ds . $$
$A$'nın $L^2(0, 1)$ üzerinde kompakt bir operatör ve bütün $n$'ler için $s_n(A) \le C n^{\alpha - 1}$ olduğunu basamak fonksiyonlarıyla gösterin. $\alpha$, $M_1$ ve $M = \max |k|$ cinsinden bir $C$ sayısı verin.
:::

::: exercise exr:abeq-convex {level=4}
$K$, düzlemde dışbükey kompakt bir küme olsun.

1. Her $x \notin K$ noktası için, $K$'yi içeren ama $x$'i içermeyen kapalı bir daire olduğunu gösterin.
2. $f$ kompakt destekli sürekli bir fonksiyon olsun ve $K$'yi kesmeyen her doğru üzerinden integrali 0 olsun. $K$'nin dışında $f = 0$ olduğunu gösterin.
3. $f \in L^1(\mathbb{R}^2)$'nin kompakt desteği olsun ve doğrunun $K$'yi kesmediği hemen her $(\varphi, p)$ için $Rf(\varphi, p) = 0$ olsun. $K$'nin dışında hemen her yerde $f = 0$ olduğunu gösterin.
4. 2\. maddenin sonucu her $K$ kompakt kümesi için doğru mudur?
:::

::: exercise exr:abeq-phantom {level=2 compute=true}
Bir deneme cismi, yani bir *fantom*, $0.9 < r < 1$ için $f = 1$, $0.35 < r < 0.9$ için $f = 0.4$ ve $r < 0.35$ için $f = 0.7$ olan bir silindirdir.

1. $F(p)$'yi yazın.
2. $f$'yi $n$ tane $F(\frac in)$ değerinden, $n = 32$, $64$ ve $128$ için, @alg:abeq-rings ile hesaplayın. $j$ halkasındaki değeri, $f$'nin halkanın ortasındaki değeriyle karşılaştırın ve hatanın kareler ortalamasının karekökünü ve en büyük hatayı verin. Merkezdeki ve $r = 0.6$ yakınındaki değerler ne kadar iyidir?
3. En büyük hata neden 0'a yakınsamaz?
:::

::: exercise exr:abeq-lean {level=2 lean=true}
$0 < \alpha < 1$ olsun. $\int_0^1 \tau^{-\alpha} (1 - \tau)^{\alpha - 1} \, d\tau = \frac{\pi}{\sin \pi\alpha}$ olduğunu Lean ile ispatlayın.
:::

## Konuşalım

1. Abel denkleminin kesin bir formülü vardır. Onun için sayısal yöntemler neden yine de gerekir?
2. Bir doktor vücudun küçük bir bölgesinin resmini istiyor ve olabildiğince az ışın kullanmak istiyor. @ex:abeq-interior ve @thm:abeq-support bu istek hakkında ne söyler?
3. @thm:abeq-support teoreminde iki koşul kolayca unutulur: $f$'nin sürekli olması ve kompakt desteğinin olması. İkisinden hangisi daha önemlidir ve bunu tarayıcı yapan birine nasıl açıklardınız?
