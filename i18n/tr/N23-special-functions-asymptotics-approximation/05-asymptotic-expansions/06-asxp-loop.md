---
title: Daha büyük bir sektör ve ilmekler
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/06-asxp-loop.md
source_hash: "e01cbaa4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Döndürülmüş ışınlar

$\int_0^\infty e^{-zt} f(t) \, dt$ integrali $\operatorname{Re} z > c$ olmasını gerektirir. Ama tanımladığı fonksiyonun bir devamı olabilir ve o zaman açılım daha büyük bir sektörde geçerli olabilir. $f$, pozitif ekseni içeren bir sektörde holomorfsa, integrasyon yolunu bir $\varphi$ açısıyla döndürebiliriz. $t = e^{i\varphi} s$ ışını üzerinde üstel fonksiyon $e^{-z e^{i\varphi} s}$'dir ve $\operatorname{Re}(z e^{i\varphi}) > 0$ için azalarak 0'a yakınsar. Bu, $z$'nin başka bir yarı düzlemidir. @fig:asxp-turn ışınları ve sektörleri gösteriyor.

::: figure fig:asxp-turn {fig=n23-asxp-turn width=1}
Solda: $t$ düzlemi. İntegrand, $\beta = 60^\circ$ ile $|\arg t| < \beta$ sektöründe (açık renkli) holomorftur. İntegrasyon yolu pozitif eksen ya da açıları $\pm \beta'$ olan ışınlar olabilir; burada $\beta' = 50^\circ$'dir. Sağda: $z$ düzlemi. Açısı $\varphi$ olan ışın üzerindeki integral $\operatorname{Re}(z e^{i\varphi}) > 0$ yarı düzleminde yakınsar. Üç yarı düzlem $|\arg z| < \frac\pi2 + \beta'$ sektörünü, yani $140^\circ$'yi örter. Oklar $\arg z = 0$ ve $\arg z = \pm \beta'$ yönlerini gösterir. Bunlar $\varphi = 0$ ve $\varphi = \mp \beta'$ için yarı düzlemlerin orta yönleridir.
:::

::: theorem thm:asxp-watson-sector (Daha büyük bir sektörde Watson lemması) {lean="none: Mathlib has no expansion of a Laplace integral"}
$0 < \beta \le \frac\pi2$ olsun ve $f$, $|\operatorname{Arg} t| < \beta$ sektöründe holomorf olsun. $0 < \lambda_0 < \lambda_1 < \cdots$ ve $\lambda_n \to \infty$ olsun. Her $\beta' \in (0, \beta)$ için şunları varsayalım:

1. $t \to 0$ iken, $|\operatorname{Arg} t| \le \beta'$ için düzgün olarak, $f(t) \sim \sum_{n \ge 0} a_n t^{\lambda_n - 1}$'dir;
2. öyle $C, c \ge 0$ sabitleri vardır ki $|\operatorname{Arg} t| \le \beta'$ ve $|t| \ge 1$ için $|f(t)| \le C e^{c |t|}$'dir.

$0 < \delta < \beta$ olsun. O zaman bir $R > 0$ ve $W = \{ |z| > R, \ |\operatorname{Arg} z| < \frac\pi2 + \beta - \delta \}$ sektöründe holomorf olan bir $F$ fonksiyonu vardır; gerçek $z > R$ için $F(z) = \int_0^\infty e^{-zt} f(t) \, dt$'dir ve
$$ F(z) \sim \sum_{n=0}^{\infty} a_n \Gamma(\lambda_n) \, z^{-\lambda_n} \qquad (z \to \infty) , \ \text{düzgün olarak, küme: } W . $$ {#eq:asxp-watson-sector}
:::

Özdeşlik teoremi gereğince $F$, integralin $W$'ye tek devamıdır. İspat dört adımdır. Her ışın için bir integral tanımlarız. İki ışının, iki integralin de yakınsadığı yerde aynı fonksiyonu verdiğini gösteririz. Her $z$ için iyi bir ışın seçeriz. Son olarak bu ışın üzerinde Watson lemmasını uygularız.

::: proof
$\beta' = \beta - \frac\delta2$ olsun ve $C$ ile $c$'yi bu $\beta'$ için alalım. $N = 0$ ile birinci koşul gereğince ve $f$ sürekli olduğundan, öyle bir $K$ vardır ki $|\operatorname{Arg} t| \le \beta'$ ve $|t| \le 1$ için $|f(t)| \le K |t|^{\lambda_0 - 1}$'dir.

*Tek bir ışın.* $|\varphi| \le \beta'$ için şöyle olsun:
$$ I_\varphi(z) = e^{i\varphi} \int_0^\infty e^{-z e^{i\varphi} s} f(e^{i\varphi} s) \, ds . $$ {#eq:asxp-ray}
Bu, $e^{-zt} f(t)$'nin, açısı $\varphi$ olan ışın üzerindeki integralidir. $\operatorname{Re}(z e^{i\varphi}) > c$ için mutlak yakınsar ve @lem:gmfn-parameter gereğince orada holomorftur.

*İki ışın uyuşur.* $\varphi_1 < \varphi_2$ sayıları $[-\beta', \beta']$ içinde olsun ve $j = 1, 2$ için $\operatorname{Re}(z e^{i\varphi_j}) > c$ olsun. $I_{\varphi_1}(z) = I_{\varphi_2}(z)$ olduğunu ileri sürüyoruz. $\varphi \mapsto \operatorname{Re}(z e^{i\varphi}) = |z| \cos(\arg z + \varphi)$ fonksiyonu yalnızca uzunluğu en çok $\pi$ olan açık aralıklarda $c \ge 0$'dan büyüktür ve bu aralıkların arasındaki boşlukların uzunluğu en az $\pi$'dir. $\varphi_2 - \varphi_1 \le 2\beta' < \pi$ olduğundan iki sayı da bu aralıklardan birinde birlikte bulunur. Demek ki öyle bir $m > c$ vardır ki $\varphi_1 \le \varphi \le \varphi_2$ için $\operatorname{Re}(z e^{i\varphi}) \ge m$'dir. $e^{-zt} f(t)$'nin, $\rho \le |t| \le \rho'$, $\varphi_1 \le \operatorname{Arg} t \le \varphi_2$ bölgesinin sınırı üzerindeki integralini alırız. @thm:cint-simply-connected gereğince sonuç 0'dır. $|t| = \rho'$ yayının katkısı en çok $\pi \rho' C e^{(c - m) \rho'}$'dür ve bu, $\rho' \to \infty$ iken 0'a yakınsar. $|t| = \rho$ yayının katkısı en çok bir sabit çarpı $\rho \cdot \rho^{\lambda_0 - 1}$'dir ve bu, $\rho \to 0$ iken 0'a yakınsar. Demek ki iki ışın aynı integrali verir.

*İyi bir ışın.* $R > c / \sin \frac\delta2$ olsun ve $z \in W$ için $\theta = \operatorname{Arg} z$ olsun. O zaman $|\theta| < \frac\pi2 - \frac\delta2 + \beta'$'dür. $|\theta| \le \frac\pi2 - \frac\delta2$ ise $\varphi = 0$, $\theta > \frac\pi2 - \frac\delta2$ ise $\varphi = -\beta'$ ve $\theta < -(\frac\pi2 - \frac\delta2)$ ise $\varphi = \beta'$ alırız. $\beta' \le \frac\pi2 - \frac\delta2$ olduğundan her durumda
$$ |\theta + \varphi| \le \frac\pi2 - \frac\delta2 , \qquad \operatorname{Re}(z e^{i\varphi}) \ge |z| \sin \frac\delta2 > c . $$
Demek ki $\varphi \in \{ -\beta', 0, \beta' \}$ için üç $W_\varphi = \{ z \in W : \operatorname{Re}(z e^{i\varphi}) > c \}$ açık kümesi $W$'yi örter. $W_\varphi$ üzerinde $F = I_\varphi$ koyarız. İkinci adım gereğince bu iyi tanımlıdır ve $F$, $W$ üzerinde holomorftur.

*Açılım.* Bu üç açı için $g(s) = f(e^{i\varphi} s)$ olsun. O zaman $s \to 0+$ iken $g(s) \sim \sum a_n e^{i\varphi(\lambda_n - 1)} s^{\lambda_n - 1}$'dir ve $\int_0^\infty |g(s)| e^{-(c+1)s} \, ds < \infty$'dur. @thm:asxp-watson teoremini $g$'ye, $|\operatorname{Arg} \zeta| \le \frac\pi2 - \frac\delta2$ olan $\zeta = z e^{i\varphi}$ noktasında uygularız. $\operatorname{Arg} \zeta = \theta + \varphi$ olduğundan $\zeta^{-\lambda_n} = z^{-\lambda_n} e^{-i\varphi \lambda_n}$'dir. Demek ki $I_\varphi(z)$'nin $n$ numaralı terimi şudur:
$$ e^{i\varphi} \, a_n e^{i\varphi(\lambda_n - 1)} \, \Gamma(\lambda_n) \, z^{-\lambda_n} e^{-i\varphi \lambda_n} = a_n \Gamma(\lambda_n) z^{-\lambda_n} . $$
Üç ışın da aynı terimleri verir ve her $N$ için yalnızca üç sabit vardır. Bu, @eq:asxp-watson-sector açılımıdır.
:::

::: example ex:asxp-sector (Binet fonksiyonu)
@sec:asxp-watson kısmının sonundaki gibi $f(t) = \frac1t \big( \frac{1}{e^t - 1} - \frac1t + \frac12 \big)$ olsun. Kutupları, $k \ne 0$ olan $2\pi i k$ noktalarıdır ve her $|\operatorname{Arg} t| \le \beta' < \frac\pi2$ sektöründe $|t| \ge 1$ için sınırlıdır. Demek ki $\beta = \frac\pi2$ alabiliriz. Teorem, $|\operatorname{Arg} z| \le \pi - \delta$ için düzgün olarak, $\mu(z)$ için Stirling serisini verir. Bu, negatif eksenin çevresindeki küçük bir sektör farkıyla, yarıklı düzlemin tamamıdır. Daha fazlası olamaz, çünkü $\Gamma$'nın bu eksen üzerinde kutupları vardır.
:::

$\beta \le \frac\pi2$ kısıtlaması yalnızca $|\arg z| < \pi$ kalsın diyedir. $f$, $\beta > \frac\pi2$ olmak üzere $|\arg t| < \beta$ için holomorfsa, daha çok ışınla aynı ispat, $|z| > R$'nin ve $(-\frac\pi2 - \beta + \delta, \, \frac\pi2 + \beta - \delta)$ içindeki $\arg z$'nin bir fonksiyonunu verir. $\arg z$ ve $\arg z + 2\pi$ için farklı değerler alabilir, dolayısıyla logaritmanın yüzeyi üzerinde yaşar. @sec:asxp-stokes bunu $S$ için açık sınırlarla yapar.

## İlmek integralleri

$\lambda \le 0$ olan $t^{\lambda - 1}$ kuvvetleri 0'da integrallenebilir değildir, dolayısıyla Watson lemması onları dışarıda bırakır. 0'ın çevresinden dolanan bir yolda böyle bir sorun yoktur. Yol ayrıca sonsuzda $e^{xt}$'yi küçük tutmalıdır, dolayısıyla iki ucu da sol yarı düzlemdedir. $0 < \eta < \frac\pi2$ ve $r > 0$ için $H_{r,\eta}$, @sec:gmfn-hankel kısmındaki [[hankel-contour]] olsun. Sonsuzdan $\operatorname{Arg} t = -\pi + \eta$ ışını üzerinde gelir, 0'ın çevresinden $|t| = r$ çemberi üzerinde dolanır ve $\operatorname{Arg} t = \pi - \eta$ ışını üzerinde ayrılır.

::: theorem thm:asxp-loop (İlmekler için Watson lemması) {lean="none: Mathlib has no loop integrals of this kind"}
$0 < \eta < \frac\pi2$ olsun ve $f$, $|\operatorname{Arg} t| < \pi$ için holomorf olsun. $|\operatorname{Arg} t| \le \pi - \eta$ kapalı sektöründe, $|t| \ge 1$ için $|f(t)| \le C e^{c|t|}$ olan $C, c \ge 0$ sabitlerinin bulunduğunu ve şunun geçerli olduğunu varsayalım:
$$ f(t) \sim \sum_{n=0}^{\infty} a_n t^{\lambda_n - 1} \qquad (t \to 0) , \ \text{şunun için düzgün olarak: } |\operatorname{Arg} t| \le \pi - \eta , $$
Burada $\lambda_0 < \lambda_1 < \cdots$ gerçek sayılardır ve $\lambda_n \to \infty$'dur. O zaman $x > c / \cos \eta$ için şu integral
$$ J(x) = \frac{1}{2\pi i} \int_{H_{r,\eta}} e^{xt} f(t) \, dt $$ {#eq:asxp-loop}
mutlak yakınsar ve $r > 0$'a bağlı değildir. Ayrıca
$$ J(x) \sim \sum_{n=0}^{\infty} \frac{a_n}{\Gamma(1 - \lambda_n)} \, x^{-\lambda_n} \qquad (x \to +\infty) . $$ {#eq:asxp-loop-expansion}
$\lambda_n \in \{1, 2, 3, \dots\}$ olan terimler 0'dır.
:::

En iyi yarıçap $r = \frac1x$'tir. O zaman çemberin büyüklüğü, $e^{xt}$'nin değiştiği ölçektedir.

::: proof
Işınlar üzerinde $|e^{xt}| = e^{-x |t| \cos \eta}$'dır, dolayısıyla $x \cos \eta > c$ ise integral mutlak yakınsar. İki yarıçap için integrallerin farkı, yarıklı düzlemdeki kapalı bir eğri üzerinde bir integraldir, dolayısıyla 0'dır (@thm:cint-simply-connected).

*Bir kuvvet.* Gerçek $\lambda$ ve $x > 0$ için $r = \frac1x$ alır ve $\tau = xt$ koyarız. Bu, $H_{1/x,\eta}$'yı $H_{1,\eta}$'ya götürür ve $\operatorname{Arg}$'ı korur, dolayısıyla
$$ \frac{1}{2\pi i} \int_{H_{1/x,\eta}} e^{xt} t^{\lambda - 1} \, dt = \frac{x^{-\lambda}}{2\pi i} \int_{H_{1,\eta}} e^\tau \tau^{\lambda - 1} \, d\tau = \frac{x^{-\lambda}}{\Gamma(1 - \lambda)} , $$
Burada $z = 1 - \lambda$ ile Hankel integralini (@thm:gmfn-hankel) kullandık. $\lambda = 1, 2, 3, \dots$ için bu 0'dır.

*Kalan.* $N \ge 0$ sabit olsun ve $r_N(t) = f(t) - \sum_{n<N} a_n t^{\lambda_n - 1}$ olsun. Öyle $K$ ve $T \in (0, 1]$ vardır ki $|\operatorname{Arg} t| \le \pi - \eta$ ve $|t| \le T$ için $|r_N(t)| \le K |t|^{\lambda_N - 1}$'dir. Bu sektörde $|t| \ge T$ için, $c' = c + 1$ ve bir $C'$ ile $|r_N(t)| \le C' e^{c' |t|}$'dir, çünkü $f$'nin ve kuvvetlerin böyle bir sınırı vardır. $x > \frac1T$ ve $x \cos \eta > c'$ olsun ve $r = \frac1x$ alalım. $\frac{1}{2\pi i} \int e^{xt} r_N(t) \, dt$ integralinin üç parçası vardır.

- Çember üzerinde $|e^{xt}| \le e$'dir ve uzunluğu en çok $\frac{2\pi}{x}$'tir. Demek ki bu parça en çok $\frac{1}{2\pi} \cdot \frac{2\pi}{x} \cdot e K x^{1 - \lambda_N} = e K x^{-\lambda_N}$'dir.
- İki ışın üzerinde $\frac1x \le |t| \le T$ için $u = x |t|$ koyarız. Bu parça en çok $\frac{K}{\pi} \, x^{-\lambda_N} \int_1^\infty u^{\lambda_N - 1} e^{-u \cos \eta} \, du$'dur ve integral sonlu bir sayıdır.
- İki ışın üzerinde $|t| \ge T$ için sınır $\frac{C'}{\pi} \int_T^\infty e^{-(x \cos \eta - c') \rho} \, d\rho = \frac{C'}{\pi} \cdot \frac{e^{-(x \cos \eta - c') T}}{x \cos \eta - c'}$'dür. Bu, üstel olarak küçüktür.

Demek ki $N$ terimden sonraki hata $O(x^{-\lambda_N})$'dir.
:::

Terimleri yalnızca $f$'nin 0 yakınındaki değerleri verir. $f$'nin sol yarı düzlemde başka tekillikleri varsa kontur onların da çevresinden dolanmalıdır ve onların yakınındaki parçalar $x$'in kuvvetlerine göre üstel olarak küçüktür. Bölüm 10'da ters Laplace dönüşümü bu türden bir integraldir ve dönüşümün 0'daki bir tekilliği, asıl fonksiyonun büyük zamanlardaki davranışını verir.

::: example ex:asxp-loop (Dawson integrali)
$f(t) = \frac{t^{-1/2}}{1 + t}$ olsun. Yarıklı düzlemde holomorftur ve 0 yakınında $f(t) = \sum (-1)^n t^{n - 1/2}$'dir. Demek ki $\lambda_n = n + \frac12$'dir. Yansıma formülü (@thm:gz-reflection) gereğince $\frac{1}{\Gamma(\frac12 - n)} = \frac{(-1)^n}{\pi} \Gamma(n + \frac12) = \frac{(-1)^n}{\sqrt\pi} (\frac12)_n$'dir. İşaretler birbirini götürür ve teorem, $J(x) = \frac{1}{2\pi i} \int_{H_{r,\eta}} e^{xt} f(t) \, dt$ için şunu verir:
$$ J(x) \sim \frac{1}{\sqrt{\pi x}} \sum_{n=0}^{\infty} \Big( \frac12 \Big)_n x^{-n} = \frac{1}{\sqrt{\pi x}} \Big( 1 + \frac{1}{2x} + \frac{3}{4x^2} + \frac{15}{8x^3} + \cdots \Big) . $$ {#eq:asxp-dawson}

$J$ nedir? $(1 + t) f(t) = t^{-1/2}$ olduğundan, integral işareti altında türev alma $J'(x) + J(x) = \frac{1}{2\pi i} \int_{H_{r,\eta}} e^{xt} t^{-1/2} \, dt = \frac{1}{\sqrt{\pi x}}$ verir. $r = \frac1x$ ve $x \to 0+$ ile çemberin katkısı en çok $e r \cdot \frac{r^{-1/2}}{r - 1} \to 0$, ışınlarınki ise en çok $\frac1\pi \int_r^\infty \frac{\rho^{-1/2}}{\rho - 1} \, d\rho \to 0$'dır. Demek ki $x \to 0+$ iken $J(x) \to 0$ olur ve
$$ J(x) = e^{-x} \int_0^x \frac{e^s}{\sqrt{\pi s}} \, ds = \frac{2}{\sqrt\pi} \, e^{-x} \int_0^{\sqrt x} e^{u^2} \, du . $$
$x = 10$ noktasında $\sqrt{10 \pi} \, J(10) = 1.0607516$'dır ve kısmi toplamlar $1$, $1.05$, $1.0575$, $1.059375$, $1.0600313$'tür.
:::

@eq:asxp-dawson içindeki bütün terimler pozitiftir, dolayısıyla burada hata her adımda işaret değiştirmez. Sonraki iki kısım, böyle serilerin nereden geldiğini ve onları toplamanın işaretleri sırayla değişen serilerden neden daha zor olduğunu gösterir.

::: check chk:asxp-loop
1. $f(t) = \frac{1}{1 + t^2}$ olsun. @thm:asxp-watson-sector hangi $\beta$ için uygulanabilir? Açılım hangi sektörde geçerlidir?
2. $f(t) = \frac{1}{t^2 (1 + t)}$ için @eq:asxp-loop içindeki $J(x)$'in açılımını @eq:asxp-loop-expansion ile bulun. Sonra $J(x)$'i rezidülerle hesaplayın ve farkı açıklayın.
3. $\lambda_0 = -\frac12$ ise, ilmek yerine $\int_0^\infty$ gerçek integrali için teorem neden yanlıştır?
:::
