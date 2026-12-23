---
title: "Tauber türü bir teorem ve ispat"
source: content/T3-analytic-number-theory/03-prime-number-theorem/04-anpt-tauberian.md
source_hash: "93ef2ada"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$-\frac{\zeta'(s)}{\zeta(s)}$ fonksiyonunu $\sigma = 1$ doğrusunun her noktasının yakınında biliyoruz ve $\psi(x)$ toplamlarını istiyoruz. Bir fonksiyondan katsayılarına geri dönen bir teoreme Tauber türü teorem denir.

Küçük bir örnek zorluğu gösterir. $t \ge 0$ için $f(t) = \cos t$ olsun. $\operatorname{Re} z > 0$ için $\int_0^\infty f(t) e^{-zt}\, dt = \frac{z}{z^2 + 1}$'dir ve bunun $z = 0$'daki değeri 0'dır. Ama $\int_0^T \cos t\, dt = \sin T$ integralinin limiti yoktur. Fonksiyon bunu bilir: $\operatorname{Re} z = 0$ doğrusu üzerinde, $\pm i$'de kutupları vardır. Newman'ın teoremi, böyle tekil noktalar olmayınca integralin yakınsadığını söyler.

::: theorem thm:anpt-newman (Newman'ın analitik teoremi)
$f \colon [0, \infty) \to \mathbb{C}$ sınırlı olsun, ayrıca sınırlı her aralıkta Riemann integrallenebilir olsun. $\operatorname{Re} z > 0$ için $g(z) = \int_0^\infty f(t)\, e^{-zt}\, dt$ olsun. $g$'nin, $\operatorname{Re} z \ge 0$ olan bütün $z$'leri içeren bir açık $U$ kümesi üzerinde holomorf bir fonksiyona genişlediğini varsayın. O zaman $\int_0^\infty f(t)\, dt$ integrali yakınsar ve değeri $g(0)$'dır.
:::

Bu teorem **Newman'ın Tauber teoremi**dir (Newman's Tauberian theorem). Plan, $g(0) - \int_0^T f(t)\, dt$'yi 0'ın çevresinde bir kontur integrali olarak yazmaktır (@fig:anpt-contour). İntegrali alınan fonksiyondaki ustaca seçilmiş bir çarpan, 0'dan uzak parçaları küçültür; doğrunun solundaki parçada da $\operatorname{Re} z < 0$ ile $e^{zT}$ bulunur ve bu, $T \to \infty$ iken 0'a yakınsar.

::: figure fig:anpt-contour {fig=t3-anpt-contour width=0.62}
Newman'ın konturu. $C_+$ sağdaki yarım çemberdir. $C_-$, $\operatorname{Re} z = -\delta$ üzerindeki doğru parçasından ve iki kısa yaydan oluşur ve $U$ kümesinin (gölgeli, sınırı noktalı) içindedir. $g_T$ tam fonksiyonu için onun yerine kesikli $C_-'$ yarım çemberini kullanabiliriz.
:::

::: proof
Bütün $t$'ler için $\lvert f(t) \rvert \le B$ olsun. $T > 0$ için $g_T(z) = \int_0^T f(t)\, e^{-zt}\, dt$ olsun. Her $z$ için $e^{-zt} = \sum_k \frac{(-zt)^k}{k!}$ serisi $0 \le t \le T$ için düzgün yakınsar, dolayısıyla @prop:nsp-integral-limit gereğince $g_T(z) = \sum_k \frac{(-z)^k}{k!} \int_0^T f(t)\, t^k\, dt$ olur. Bu kuvvet serisi her $z$ için yakınsar, dolayısıyla $g_T$, $\mathbb{C}$ üzerinde holomorftur. $T \to \infty$ iken $g_T(0) \to g(0)$ olduğunu göstermeliyiz.

*Kontur.* $R > 0$'ı sabit tutun. $-iR$'den $iR$'ye doğru parçası, açık $U$ kümesinin kompakt bir alt kümesidir. Demek ki $0 < \delta \le \frac R2$ olan öyle bir $\delta$ vardır ki $-\delta \le \operatorname{Re} z \le 0$, $\lvert \operatorname{Im} z \rvert \le R$ dikdörtgeni $U$'nun içindedir. Bu $\delta$, $R$'ye bağlıdır. $C$, $\lvert z \rvert \le R$ ve $\operatorname{Re} z \ge -\delta$ olan bütün $z$'lerin kümesinin, pozitif yönlü sınırı olsun. $C$ ve içi $U$'nun içindedir. @fig:anpt-contour içindeki gibi, $C_+$, $C$'nin $\operatorname{Re} z \ge 0$ olan parçası, $C_-$ de geri kalanı olsun.

$(g(z) - g_T(z))\, e^{zT} \big( 1 + \frac{z^2}{R^2} \big) \frac1z$ fonksiyonu, rezidüsünün $g(0) - g_T(0)$ olduğu $z = 0$ dışında, $U$ üzerinde holomorftur. Rezidü teoremi (@thm:res-residue-theorem) gereğince
$$ g(0) - g_T(0) = \frac{1}{2\pi i} \oint_C \big( g(z) - g_T(z) \big)\, e^{zT} \Big( 1 + \frac{z^2}{R^2} \Big) \frac{dz}{z} . $$ {#eq:anpt-newman-contour}
$z = x + iy$ yazın. $\lvert z \rvert = R$ çemberi üzerinde $\frac1z = \frac{\bar z}{R^2}$'dir ve dolayısıyla
$$ \Big( 1 + \frac{z^2}{R^2} \Big) \frac1z = \frac{\bar z + z}{R^2} = \frac{2x}{R^2} . $$ {#eq:anpt-newman-factor}

*$C_+$ üzerindeki integral.* $x > 0$ için
$$ \lvert g(z) - g_T(z) \rvert = \Big\lvert \int_T^\infty f(t)\, e^{-zt}\, dt \Big\rvert \le B \int_T^\infty e^{-xt}\, dt = \frac{B e^{-xT}}{x} . $$
$\lvert e^{zT} \rvert = e^{xT}$'dir. @eq:anpt-newman-factor ile integrali alınan fonksiyonun mutlak değeri en çok $\frac{B e^{-xT}}{x} \cdot e^{xT} \cdot \frac{2x}{R^2} = \frac{2B}{R^2}$'dir. Süreklilik gereğince bu, $x = 0$ olan iki uçta da geçerlidir. $C_+$'nın uzunluğu $\pi R$'dir. Demek ki @eq:anpt-newman-contour eşitliğine katkı en çok $\frac{1}{2\pi} \cdot \frac{2B}{R^2} \cdot \pi R = \frac BR$'dir.

*$g_T$'li parçanın $C_-$ üzerindeki integrali.* $g_T$ fonksiyonu $\mathbb{C}$ üzerinde holomorftur. Bu yüzden $C_-$'nin yerine $\lvert z \rvert = R$, $x \le 0$ olan $C_-'$ yarım çemberini koyabiliriz, çünkü 0 noktası iki eğrinin arasında değildir. $x < 0$ için $\lvert g_T(z) \rvert \le B \int_0^T e^{-xt}\, dt \le \frac{B e^{-xT}}{\lvert x \rvert}$ olur. Önceki gibi, integrali alınan fonksiyon en çok $\frac{2B}{R^2}$, katkı da en çok $\frac BR$'dir.

*$g$'li parçanın $C_-$ üzerindeki integrali.* Burada $e^{zT}$ çarpanı dışında hiçbir şey $T$'ye bağlı değildir. $M$, $\big\lvert g(z) \big( 1 + \frac{z^2}{R^2} \big) \frac1z \big\rvert$'nin, 0'ı içermeyen kompakt $C_-$ eğrisi üzerindeki en büyük değeri olsun. $M$, $R$ ve $\delta$'ya bağlıdır. Doğru parçası üzerinde $\lvert e^{zT} \rvert = e^{-\delta T}$'dir ve doğru parçasının uzunluğu en çok $2R$'dir. İki yayın her birinde $\lvert x \rvert \le \delta \le \frac R2$'dir. $z = R e^{i\varphi}$ ile $\lvert \sin \varphi \rvert = \sqrt{1 - \frac{x^2}{R^2}} \ge \frac12$ olur, dolayısıyla yay üzerindeki küçük bir adımın uzunluğu $\lvert dz \rvert = \frac{\lvert dx \rvert}{\lvert \sin \varphi \rvert} \le 2 \lvert dx \rvert$'tir. Demek ki katkı en çok şudur:
$$ \frac{M}{2\pi} \Big( 2R\, e^{-\delta T} + 2 \int_{-\delta}^0 e^{xT} \cdot 2\, dx \Big) \le \frac{M}{2\pi} \Big( 2R\, e^{-\delta T} + \frac4T \Big) . $$
$R$, $\delta$ ve $M$ sabit tutulduğunda bu, $T \to \infty$ iken 0'a yakınsar.

*Son.* Üç sınır $\limsup_{T \to \infty} \lvert g(0) - g_T(0) \rvert \le \frac{2B}{R}$ verir. Sol taraf $R$'ye bağlı değildir ve $R$ herhangi bir pozitif sayıydı. Demek ki üst limit 0'dır.
:::

::: pitfall pit:anpt-order
Seçimlerin sırası önemlidir. Önce $R$, sonra $\delta$ ve $M$ sabitlenir, ondan sonra $T$ sonsuza ıraksar. $R$ ile $T$'yi birlikte büyütemezsiniz: $R$ büyüdükçe $\delta$ genişliği 0'a doğru küçülebilir ve $M$ büyüyebilir, bunların hızı hakkında da hiçbir şey bilmiyoruz. Teoremin bir limit vermesinin ve hata terimi vermemesinin nedeni budur.
:::

## İntegrallerden toplamlara

::: theorem thm:anpt-tauberian (Dirichlet serileri için Tauber türü teorem)
$a_1, a_2, \dots$ karmaşık sayılarının $A(x) = \sum_{n \le x} a_n$ toplamları $x \ge 1$ için $A(x) = O(x)$ koşulunu sağlasın. O zaman $F(s) = \sum a_n n^{-s}$ serisi $\sigma > 1$ için yakınsar. $F(s) - \frac{c}{s - 1}$, $\sigma \ge 1$ olan bütün $s$'leri içeren bir açık küme üzerinde holomorf bir fonksiyona genişleyecek biçimde bir $c$ sabitinin var olduğunu varsayın.

(a) $\int_1^\infty \frac{A(x) - cx}{x^2}\, dx$ integrali yakınsar.

(b) Bütün $n$'ler için $a_n \ge 0$ ise $x \to \infty$ iken $\frac{A(x)}{x} \to c$ olur. Demek ki $c \ne 0$ ise $A(x) \sim cx$'tir.
:::

::: proof
(a) Kısmi toplama, $F(s)$'nin $\sigma > 1$ için yakınsadığını ve $F(s) = s \int_1^\infty A(x)\, x^{-s - 1}\, dx$ olduğunu gösterir (@prop:ands-integral-formula). $t \ge 0$ için $f(t) = A(e^t)\, e^{-t} - c$ olsun. $A(x) = O(x)$ olduğundan bu fonksiyon sınırlıdır. Sınırlı her aralıkta sonlu sayıda sıçraması vardır, dolayısıyla orada Riemann integrallenebilirdir. $\operatorname{Re} z > 0$ için $x = e^t$ değişken değişimi şunu verir:
$$ \int_0^\infty f(t)\, e^{-zt}\, dt = \int_1^\infty \frac{A(x)}{x^{z + 2}}\, dx - \frac cz = \frac{F(z + 1)}{z + 1} - \frac cz = \frac{1}{z + 1} \Big( F(z + 1) - \frac cz - c \Big) . $$ {#eq:anpt-shift}
Varsayım gereğince son fonksiyon, $\operatorname{Re} z \ge 0$ olan bütün $z$'leri içeren bir açık kümeye genişler. @thm:anpt-newman gereğince $\int_0^\infty f(t)\, dt$ integrali yakınsar. $x = e^t$ ile bu, $\int_1^\infty \frac{A(x) - cx}{x^2}\, dx$'tir.

(b) Şimdi $a_n \ge 0$'dır, dolayısıyla $A$ azalmaz. Ayrıca $c = \lim_{\sigma \to 1} (\sigma - 1) F(\sigma) \ge 0$'dır. (a)'daki integral yakınsadığından, $u$ büyük olduğunda, $\frac{A(t) - ct}{t^2}$'nin $[u, v]$ üzerindeki integrali bütün $v > u$ için istediğimiz kadar küçüktür.

$\limsup \frac{A(x)}{x} > c$ olduğunu varsayın. O zaman, istenildiği kadar büyük $x$'ler için $A(x) \ge c'x$ olacak biçimde bir $c' > c$ vardır. $c\kappa \le c'$ olan bir $\kappa > 1$ seçin. Böyle bir $x$ ve $x \le t \le \kappa x$ için $A(t) \ge A(x) \ge c'x$ olur. $t = xv$ ile
$$ \int_x^{\kappa x} \frac{A(t) - ct}{t^2}\, dt \ge \int_x^{\kappa x} \frac{c'x - ct}{t^2}\, dt = \int_1^\kappa \frac{c' - cv}{v^2}\, dv . $$
Son integral $x$'e bağlı değildir. Pozitiftir, çünkü $c > 0$ ise $v < \kappa$ için $cv < c\kappa \le c'$, $c = 0$ ise $c' > 0$'dır. Bu bir çelişkidir, çünkü $x$ istenildiği kadar büyük olabilir.

$\liminf \frac{A(x)}{x} < c$ olduğunu varsayın. O zaman $A(x) \ge 0$ olduğundan $c > 0$'dır. $0 < c' < c$ olan ve istenildiği kadar büyük $x$'ler için $A(x) \le c'x$ koşulunu sağlayan bir $c'$ vardır. $\kappa = \frac{c'}{c} < 1$ olsun. $\kappa x \le t \le x$ için $A(t) \le A(x) \le c'x$ olur ve dolayısıyla
$$ \int_{\kappa x}^x \frac{A(t) - ct}{t^2}\, dt \le \int_\kappa^1 \frac{c' - cv}{v^2}\, dv < 0 , $$
çünkü $v > \kappa$ için $cv > c\kappa = c'$'dür. Yine sınır $x$'e bağlı değildir ve $\kappa x$ istenildiği kadar büyük olabilir; bu bir çelişkidir. Demek ki iki limit de $c$'dir.
:::

::: theorem thm:anpt-prime-number (Asal sayı teoremi)
$x \to \infty$ iken $\psi(x) \sim x$, $\theta(x) \sim x$, $\pi(x) \sim \frac{x}{\log x}$ ve $\pi(x) \sim \operatorname{li}(x)$ olur. $n$. asal, $n \to \infty$ iken $p_n \sim n \log n$ bağıntısını sağlar.
:::

::: proof
@thm:anpt-tauberian içinde $a_n = \Lambda(n) \ge 0$ alın. Toplamlar $\psi(x)$'tir ve @eq:anpt-psi-bound gereğince $\psi(x) \le 4x$'tir; bu, Chebyshev'in sınırlarının (@thm:cheb-bounds) bir sonucudur. Fonksiyon $F(s) = -\frac{\zeta'(s)}{\zeta(s)}$'dir. @lem:anpt-log-derivative gereğince $F(s) - \frac{1}{s - 1}$ fonksiyonu, $\sigma \ge 1$ olan bütün $s$'leri içeren bir açık küme üzerinde holomorftur. Demek ki $c = 1$ ve $\psi(x) \sim x$'tir. Öteki ifadeler @prop:anpt-equivalents ve @prop:anpt-li-expansion gereğince çıkar.
:::

$\psi(x) \sim x$ içindeki 1 sayısı, $-\frac{\zeta'(s)}{\zeta(s)}$'nin $s = 1$'deki rezidüsüdür; bu da $\zeta(s)$'nin kutbunun mertebesidir. İspat hata terimi vermez: $10^6$'da fark $\psi(x) - x = -413.40$'tır ve teorem yalnızca bunun $o(x)$ olduğunu söyler.

::: check chk:anpt-tauberian
1. $1 + \frac{z^2}{R^2}$ çarpanı @thm:anpt-newman ispatının hangi adımı için gereklidir? O olmadan $C_+$ üzerinde hangi sınırı elde edersiniz?
2. @thm:anpt-newman içinde $f(t) = e^{-t}$ alın. $g$ nedir ve $g(0) - g_T(0)$ ne kadar hızlı 0'a yakınsar?
3. $n$, 2'nin bir kuvvetiyse $a_n = 1$, değilse $a_n = 0$ olsun. $F(s)$, $c$ ve $\frac{A(x)}{x}$'in limiti nedir? Açık küme üzerine varsayım sağlanır mı?
:::
