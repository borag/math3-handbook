---
title: Sturm-Liouville problemleri
source: content/N4-ordinary-differential-equations/08-sturm-liouville/01-strm-problems.md
source_hash: "62b0d5c3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$T$ gerilimi altında, birim uzunluk başına yoğunluğu $\rho(t)$ olan bir tel, $\rho \, u_{\tau\tau} = T u_{tt}$ dalga denklemine göre hareket eder. Burada $\tau$ zaman, $t$ konumdur. Mod, şeklini koruyan $u = y(t) \cos(\omega \tau)$ hareketidir. Bu hareket $-T y'' = \omega^2 \rho \, y$ denklemini verir, yani $y$, $w = \rho / T$ ve $\lambda = \omega^2$ olmak üzere $-y'' = \lambda w y$ denklemini çözer. İletkenliği $k(t)$, birim uzunluk başına ısı sığası $c(t)$ olan bir çubuk da sıcaklığının modları için aynı biçimde $-(k y')' = \lambda c \, y$ denklemini verir. İkisi de tek bir denklemin örnekleridir.

## Denklem ve koşullar

::: definition def:strm-problem (Sturm-Liouville problemi)
$p$, $q$ ve $w$, $[a, b]$ üzerinde gerçek fonksiyonlar olsun. Şu özdeğer problemine **Sturm-Liouville problemi** (Sturm-Liouville problem) denir:
$$ -(p y')' + q y = \lambda w y \quad \text{aralık: } [a, b] , $$ {#eq:strm-equation}
$$ \cos\alpha \; y(a) - \sin\alpha \; p(a) y'(a) = 0 , \qquad \cos\beta \; y(b) - \sin\beta \; p(b) y'(b) = 0 , $$ {#eq:strm-conditions}
Burada $0 \le \alpha < \pi$ ve $0 < \beta \le \pi$'dir. Problemin $y \ne 0$ olan bir çözümü varsa $\lambda$ sayısına özdeğer, bu çözüme de $\lambda$ için bir özfonksiyon denir.
:::

::: lean def:strm-problem
:::

$L y = -(p y')' + q y$ yazarız, böylece denklem $L y = \lambda w y$ olur. $p$ fonksiyonu sertlik, $q$ bir geri çağırıcı kuvvet, $w$ ise ağırlıktır, yani telin yoğunluğudur. $p = w = 1$, $q = 0$ ve $L y = -y''$ için bu, @def:bvp-eigenvalue tanımındaki problemdir. @eq:strm-conditions koşulları, $\gamma_a = \gamma_b = 0$ olan @eq:bvp-separated ayrık koşullarıdır ve her uçta tek bir açıyla yazılmıştır. Ayrık bir koşulun katsayı vektörü sıfır değildir, bu yüzden $[0, \pi)$ içinde tek bir $\alpha$ için $(\cos\alpha, -\sin\alpha)$ vektörünün bir katıdır. $b$ ucu için, @sec:strm-oscillation kısmında açıklanan bir nedenle, $\beta$ açısını $(0, \pi]$ içinde alırız. $y(a) = 0$ Dirichlet koşulu $\alpha = 0$, $y(b) = 0$ koşulu ise $\beta = \pi$ demektir. $y'(a) = 0$ ve $y'(b) = 0$ Neumann koşulları $\alpha = \beta = \frac{\pi}{2}$ demektir. $c > 0$ olmak üzere $p(b) y'(b) + c \, y(b) = 0$ koşulunda $\cot\beta = -c$ olur, yani $\beta$, $(\frac{\pi}{2}, \pi)$ içindedir.

::: definition def:strm-regular (Düzgün problem)
$[a, b]$ sınırlı kapalı bir aralık, $p$ fonksiyonu $[a, b]$ üzerinde $p > 0$ olan $C^1$ sınıfından, $q$ ve $w$ fonksiyonları sürekli ve $[a, b]$ üzerinde $w > 0$ ise Sturm-Liouville problemine bir **düzgün Sturm-Liouville problemi** (regular Sturm-Liouville problem) denir. Aksi hâlde problem tekildir.
:::

::: lean def:strm-regular
:::

Düzgün bir problemin tekil noktası yoktur. $y'' + \frac{p'}{p} y' + \frac{\lambda w - q}{p} y = 0$ biçiminde katsayılar $[a, b]$ üzerinde süreklidir. Bu yüzden @thm:lvar-global gereğince her başlangıç değer problemi, $[a, b]$ aralığının tamamında $C^2$ sınıfından tek bir çözüme sahiptir. Bölümün geri kalanında, tekil olduğu söylenmedikçe her problem düzgündür.

## Her denklem bu biçimdedir

Sürekli katsayılı $y'' + P_1 y' + P_0 y + \lambda R y = 0$ denklemi, $p = \exp \int P_1 \, dt$ ile çarpıldıktan sonra @eq:strm-equation biçimini alır. $p' = P_1 p$ olduğundan şu eşitlik geçerlidir:
$$ p y'' + P_1 p \, y' = (p y')' , $$
Böylece denklem $(p y')' + p P_0 \, y + \lambda p R \, y = 0$ olur. Demek ki $q = -p P_0$ ve $w = p R$ olur. $p$ çarpanı, Bölüm 7'de bir denklemi @eq:bvp-self-adjoint öz-eşlenik biçimine getiren integrasyon çarpanıdır. $[a, b]$ üzerinde $R > 0$ ise problem düzgündür.

Bölüm 6'daki iki denklem tekil problemleri gösterir. $x^2 y'' + x y' + (\lambda x^2 - \nu^2) y = 0$ Bessel denklemi $x$'e bölününce şu biçimi alır:
$$ (x y')' - \frac{\nu^2}{x} y + \lambda x y = 0 , $$
Burada $p = x$, $q = \nu^2 / x$ ve $w = x$'tir. $0 < c$ olmak üzere $[c, d]$ aralığında düzgündür. $[0, 1]$ üzerinde tekildir, çünkü $p(0) = 0$ ve $q$ sınırlı değildir. $[-1, 1]$ üzerindeki $\big( (1 - x^2) y' \big)' + \lambda y = 0$ Legendre denkleminde $p = 1 - x^2$ olur ve $p$ iki uçta da sıfırdır. Bu tür problemler başka türden koşullar ister. @sec:frob-legendre kısmında, iki uçta da yalnızca Legendre polinomlarının sınırlı kaldığı bulunmuştu. Dolayısıyla sınırlı özfonksiyonlar, $\lambda = n(n + 1)$ özdeğerleriyle $P_n$ fonksiyonlarıdır. @exr:strm-forms bu türden üç denklemi daha @eq:strm-equation biçimine getirir.

## Yoğunluğu değişen bir tel

::: example ex:strm-euler (Bir ucu daha ağır bir tel)
$[0, 1]$ üzerinde $w(t) = 1/(1 + t)^2$ olsun ve $y(0) = y(1) = 0$ koşullarını alalım. $-y'' = \lambda w y$ denklemi $(1 + t)^2 y'' + \lambda y = 0$ olur. Bu, Bölüm 5'teki gibi $s = 1 + t$ cinsinden bir Euler denklemidir. $y = s^r$ denemesi $r(r - 1) + \lambda = 0$ verir, yani $r = \frac12 \pm \sqrt{\frac14 - \lambda}$.

$\lambda < \frac14$ için çözümler, iki gerçek ve farklı $r_1 \ne r_2$ üssüyle $c_1 s^{r_1} + c_2 s^{r_2}$ biçimindedir. $s = 1$ ve $s = 2$ noktalarındaki koşullar $c_1 + c_2 = 0$ ve $c_1 (2^{r_1} - 2^{r_2}) = 0$ verir, yani $y = 0$ olur. $\lambda = \frac14$ için çözümler $\sqrt{s} \, (c_1 + c_2 \ln s)$ biçimindedir ve yine iki koşulu da yalnızca $y = 0$ sağlar. $\lambda > \frac14$ için $\mu = \sqrt{\lambda - \frac14}$ alalım. Çözümler $\sqrt{s} \, \big( c_1 \cos(\mu \ln s) + c_2 \sin(\mu \ln s) \big)$ biçimindedir ve $y(0) = 0$ koşulu $c_1 = 0$ verir. O zaman $y(1) = c_2 \sqrt{2} \sin(\mu \ln 2) = 0$ için $\mu \ln 2 = k\pi$ gerekir. Böylece özdeğerler ve özfonksiyonlar şöyledir:
$$ \lambda_k = \frac14 + \Big( \frac{k\pi}{\ln 2} \Big)^2 , \qquad y_k(t) = \sqrt{1 + t} \, \sin\Big( \frac{k\pi \ln(1 + t)}{\ln 2} \Big) , \qquad k \ge 1 . $$ {#eq:strm-euler}
İlk dört özdeğer $20.79$, $82.42$, $185.13$ ve $328.93$'tür. $y_k$ fonksiyonunun $(0, 1)$ içindeki sıfırları, $\ln(1 + t) = \frac{j}{k} \ln 2$ koşulunu sağlayan noktalardır, yani $j = 1, \dots, k - 1$ için $t = 2^{j/k} - 1$.
:::

@fig:strm-opening içindeki resim dört modu gösteriyor. Yoğunluk, sol uçta $1$ değerinden sağ uçta $\frac14$ değerine düşer ve modların sıfırları, $\sin k\pi t$ fonksiyonunun $\frac{j}{k}$ sıfırlarının solunda yer alır. Özdeğerler, yoğunlukları $1$ ve $\frac14$ olan düzgün tellerinkilerin arasında kalır: $k^2 \pi^2 < \lambda_k < 4 k^2 \pi^2$. @sec:strm-rayleigh, $\frac14$ ile $1$ arasındaki her yoğunluk için bu türden sınırların neden geçerli olduğunu açıklar.

Örnek, bölümün genel olarak ispatlayacağı üç özelliği taşır. Özdeğerler gerçektir ve sonsuza ıraksayan artan bir dizi oluşturur. $k$-ıncı özfonksiyonun aralığın içinde $k - 1$ sıfırı vardır. Ve $\lambda_k$, $k^2$ gibi büyür: burada $\lambda_k / k^2 \to \pi^2 / (\ln 2)^2$ olur ve $\ln 2 = \int_0^1 \sqrt{w / p} \, dt$ eşitliği geçerlidir.

::: check chk:strm-problems
1. $y'' + 2 y' + \lambda y = 0$ denklemini Sturm-Liouville biçiminde yazın.
2. $y'(a) = 0$ ve $y(b) = 0$ koşulları için $\alpha$ ve $\beta$ açılarını bulun.
3. $[0, 1]$ üzerindeki $-(t y')' = \lambda y$ problemi düzgün müdür? Peki $[1, 2]$ üzerinde düzgün müdür?
:::
