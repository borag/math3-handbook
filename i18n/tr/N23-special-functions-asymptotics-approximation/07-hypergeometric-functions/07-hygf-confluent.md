---
title: Konfluent fonksiyonlar
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/07-hygf-confluent.md
source_hash: "421b5f5d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir parametre eksik

$F(a, b; c; \frac zb)$'de $b \to \infty$ yaparız. Denklemin $z = b$ tekil noktası sonsuza gider; orada zaten başka bir tekil nokta vardır. Seride $\frac{(b)_n}{b^n} \to 1$'dir ve bir parametre yok olur.

::: definition def:hygf-confluent (Konfluent hipergeometrik fonksiyonlar) {lean="none: Mathlib has the series of M, divided by a gamma factor, as a case of Complex.regularizedHGFun, but not U"}
$a \in \mathbb{C}$, $c \in \mathbb{C} \setminus \{0, -1, -2, \dots\}$ ve $z \in \mathbb{C}$ için $M$ **konfluent hipergeometrik fonksiyon**u (confluent hypergeometric function) şudur:
$$ M(a, c, z) = \sum_{n=0}^{\infty} \frac{(a)_n}{(c)_n \, n!} \, z^n . $$ {#eq:hygf-kummer-m}
$\operatorname{Re} a > 0$, $c \in \mathbb{C}$ ve $\operatorname{Re} z > 0$ için şöyle olsun:
$$ U(a, c, z) = \frac{1}{\Gamma(a)} \int_0^\infty e^{-zt} t^{a-1} (1 + t)^{c-a-1} \, dt . $$ {#eq:hygf-kummer-u}
:::

$M$'nin iki teriminin oranı $\frac{(n + a) \, z}{(n + c)(n + 1)}$'dir. 0'a yakınsar, dolayısıyla $M$, $z$'nin bir tam fonksiyonudur. $M$'ye Kummer fonksiyonu, $U$'ya Tricomi fonksiyonu denir. Bildiğimiz bazı fonksiyonlar $M$'nin özel durumlarıdır:
$$ M(a, a, z) = e^z , \qquad \operatorname{erf} x = \frac{2x}{\sqrt\pi} \, M \big( \tfrac12, \tfrac32, -x^2 \big) , \qquad \gamma(a, x) = \frac{x^a}{a} \, M(a, a + 1, -x) . $$ {#eq:hygf-confluent-members}
Son ikisi @exr:hygf-erf ve @exr:hygf-incomplete alıştırmalarıdır.

*Denklem.* $M$'nin $u_n$ katsayıları $(n + 1)(n + c) u_{n+1} = (n + a) u_n$'yi sağlar. @prop:hygf-ode içindeki gibi bu, $\theta (\theta + c - 1) w = z (\theta + a) w$, yani şu demektir:
$$ z w'' + (c - z) w' - a w = 0 . $$ {#eq:hygf-kummer-equation}
$U$ fonksiyonu da onu sağlar. $\varphi(t) = e^{-zt} t^{a-1} (1 + t)^{c-a-1}$ olsun. $w = \int_0^\infty \varphi(t) \, dt$ için @lem:gmfn-parameter, integral işareti altında türev almamıza izin verir ve @eq:hygf-kummer-equation denkleminin sol tarafı şudur:
$$ \int_0^\infty \varphi(t) \, \big( z t^2 - (c - z) t - a \big) \, dt = -\int_0^\infty \frac{d}{dt} \Big( e^{-zt} t^a (1 + t)^{c-a} \Big) \, dt = 0 . $$

::: proposition prop:hygf-kummer (Kummer dönüşümü) {lean="none: Mathlib has the series as a case of Complex.regularizedHGFun, but no transformation"}
$c \notin \{0, -1, -2, \dots\}$ için $\; M(a, c, z) = e^z M(c - a, c, -z)$'dir.
:::

::: proof
İki serinin çarpımı gereğince sağda $z^n$'nin katsayısı şudur:
$$ \sum_{k=0}^{n} \frac{(-1)^k (c - a)_k}{(c)_k \, k! \, (n - k)!} = \frac{1}{n!} \sum_{k=0}^{n} \frac{(-n)_k (c - a)_k}{(c)_k \, k!} = \frac{1}{n!} \cdot \frac{(a)_n}{(c)_n} . $$
Burada $\frac{n!}{(n - k)!} = (-1)^k (-n)_k$'yi ve sonra $b = c - a$ ile Vandermonde toplamını (@cor:hygf-vandermonde) kullandık.
:::

$n \ge 0$ bir tam sayı olmak üzere $a = -n$ için $M(a, c, z)$ bir polinomdur. $c = 1$ için bunlar, Bölüm 8'in incelediği Laguerre polinomlarıdır. @fig:hygf-confluent bunlardan üçünü ve polinom olmayan bir fonksiyonu gösteriyor.

::: figure fig:hygf-confluent {fig=n23-hygf-confluent width=0.8}
$a = -1, -2, -3$ ve $a = \frac12$ için $M(a, 1, x)$ fonksiyonları. $a = -n$ için fonksiyon, $n$ pozitif sıfırı olan $n$. dereceden bir polinomdur. $a = \frac12$ için $e^x/\sqrt{\pi x}$ gibi büyür.
:::

## Büyük argümanlar

$U$ için araç Watson lemmasıdır. @thm:asxp-watson içindeki üsler gerçektir. Burada $a$ karmaşıktır, bu yüzden önce karmaşık üslü bir biçimi ispatlıyoruz. İspat aynıdır.

::: lemma lem:hygf-watson (Karmaşık üslü Watson lemması) {lean="none: Mathlib has the gamma integral but no expansion of a Laplace integral"}
$\operatorname{Re} \alpha > 0$ olsun. $f \colon (0, \infty) \to \mathbb{C}$ parçalı sürekli olsun ve $t \ge 1$ için $|f(t)| \le C e^{\kappa t}$ olsun. Her $N \ge 1$ için, $t \to 0$ iken $f(t) = \sum_{n < N} h_n t^{\alpha + n - 1} + O(t^{\operatorname{Re} \alpha + N - 1})$ olduğunu varsayalım. $0 < \delta < \frac\pi2$ olsun. O zaman $|\operatorname{Arg} \zeta| \le \frac\pi2 - \delta$ için düzgün olarak
$$ \int_0^\infty e^{-\zeta t} f(t) \, dt \sim \zeta^{-\alpha} \sum_{n=0}^{\infty} h_n \, \Gamma(\alpha + n) \, \zeta^{-n} \qquad (\zeta \to \infty) . $$
:::

::: proof
$N \ge 1$ olsun ve $f_N$, $f$ eksi ilk $N$ terim olsun. $t \ge 1$ için her terim en çok $|h_n| \, t^{\operatorname{Re} \alpha + N - 1}$'dir. Demek ki öyle bir $B$ sabiti vardır ki $\kappa_1 = \max(\kappa, 0)$ olmak üzere bütün $t > 0$ için $|f_N(t)| \le B \, t^{\operatorname{Re} \alpha + N - 1} e^{\kappa_1 t}$'dir. $|\operatorname{Arg} \zeta| \le \frac\pi2 - \delta$ için $\operatorname{Re} \zeta \ge |\zeta| \sin \delta$'dır. $|\zeta| \sin \delta \ge 2 \kappa_1$ ise
$$ \bigg| \int_0^\infty e^{-\zeta t} f_N(t) \, dt \bigg| \le B \, \frac{\Gamma(\operatorname{Re} \alpha + N)}{(\operatorname{Re} \zeta - \kappa_1)^{\operatorname{Re} \alpha + N}} \le B \, \Gamma(\operatorname{Re} \alpha + N) \Big( \frac{2}{|\zeta| \sin \delta} \Big)^{\operatorname{Re} \alpha + N} . $$
Bu, $O(|\zeta^{-\alpha - N}|)$'dir, çünkü $|\zeta^{-\alpha}|$ ile $|\zeta|^{-\operatorname{Re} \alpha}$ arasındaki çarpan sınırlıdır. İlk $N$ terim $h_n \Gamma(\alpha + n) \zeta^{-\alpha - n}$'yi verir. Bu formül $\zeta > 0$ için gama integralidir ve iki taraf da $\operatorname{Re} \zeta > 0$ için holomorftur.
:::

::: theorem thm:hygf-confluent-asymptotic (Sonsuzda konfluent fonksiyonlar) {lean="none: Mathlib has the series of M as a case of Complex.regularizedHGFun, but no expansion at infinity"}
$0 < \delta < \frac\pi2$ olsun.

1. $\operatorname{Re} a > 0$ ve $c \in \mathbb{C}$ olsun. $U(a, c, z)$ fonksiyonunun $\operatorname{Re} z > 0$'dan $|\arg z| < \frac{3\pi}{2}$ sektörüne bir holomorf devamı vardır ve $|\arg z| \le \frac{3\pi}{2} - \delta$ için düzgün olarak
$$ U(a, c, z) \sim z^{-a} \sum_{n=0}^{\infty} \frac{(a)_n (a - c + 1)_n}{n!} \, (-z)^{-n} \qquad (z \to \infty) . $$ {#eq:hygf-u-asymptotic}
2. $a$ ve $c$'nin hiçbiri $\{0, -1, -2, \dots\}$ içinde olmasın. $|\operatorname{Arg} z| \le \frac\pi2 - \delta$ için düzgün olarak
$$ M(a, c, z) \sim \frac{\Gamma(c)}{\Gamma(a)} \, e^z z^{a - c} \sum_{n=0}^{\infty} \frac{(1 - a)_n (c - a)_n}{n!} \, z^{-n} \qquad (z \to \infty) . $$ {#eq:hygf-m-asymptotic}
:::

Madde 1'de sektör tam bir turdan geniştir. Demek ki argümanları $\arg z$ ve $\arg z - 2\pi$ olan $z$ noktaları burada farklıdır. Sektör, logaritmanın yüzeyi üzerindedir ve verilen argümanla $z^s = e^{s (\ln |z| + i \arg z)}$'dir.

::: proof
*Madde 1, devam.* $f(t) = t^{a-1} (1 + t)^{c-a-1}$ fonksiyonu yarıklı düzlemde, yani $|\arg t| < \pi$ için holomorftur. Plan, integralin yolunu döndürmektir. $|\gamma| < \pi$ için şöyle olsun:
$$ U_\gamma(z) = \frac{1}{\Gamma(a)} \int_0^\infty e^{-z e^{i\gamma} r} f(e^{i\gamma} r) \, e^{i\gamma} \, dr , \qquad |\arg z + \gamma| < \frac\pi2 . $$
Bu, $e^{-zt} f(t)$'nin $\arg t = \gamma$ ışını boyunca integralidir. Yakınsar, çünkü $\operatorname{Re}(z e^{i\gamma}) > 0$'dır ve $f$ en çok bir kuvvet gibi büyür. @lem:gmfn-parameter gereğince $U_\gamma$ kendi sektöründe holomorftur ve $U_0 = U$'dur.

$\gamma_1 < \gamma_2$ olsun ve $z$ ikisinin de sektöründe olsun. Aralarındaki bütün $\gamma$'lar için, bir $\eta > 0$ ile $\cos(\arg z + \gamma) \ge \eta$'dır. Cauchy teoremi (@thm:cint-simply-connected) gereğince $e^{-zt} f(t)$'nin iki ışın boyunca $|t| = r$'den $|t| = R$'ye kadar integralleri, iki yay boyunca integraller kadar farklıdır. Büyük yay, $C$ ve $K$ sabitleriyle en çok $C R^{K} e^{-\eta |z| R}$ verir, küçük yay ise $O(r^{\operatorname{Re} a})$ verir. $R \to \infty$ ve $r \to 0$ iken ikisi de 0'a yakınsar. Demek ki $U_{\gamma_1}(z) = U_{\gamma_2}(z)$'dir. $|\gamma| < \pi$ için sektörler $|\arg z| < \frac{3\pi}{2}$'yi örter ve $U_\gamma$ fonksiyonları birlikte orada tek bir holomorf fonksiyondur.

*Madde 1, açılım.* $t = 0$ yakınında $f(t) = \sum_n \frac{(-1)^n (a - c + 1)_n}{n!} t^{a + n - 1}$'dir. @lem:hygf-watson lemmasını, $r$'nin $f(e^{i\gamma} r) e^{i\gamma}$ fonksiyonu için, $\alpha = a$ ve $\zeta = z e^{i\gamma}$ ile kullanırız. Onun katsayıları $e^{i\gamma(a + n)}$ çarpanını içerir ve $\zeta^{-a-n} = e^{-i\gamma(a + n)} z^{-a-n}$'dir. Demek ki lemma her $\gamma$ için aynı terimleri verir:
$$ \frac{\Gamma(a + n)}{\Gamma(a)} \cdot \frac{(-1)^n (a - c + 1)_n}{n!} \, z^{-a-n} = \frac{(a)_n (a - c + 1)_n}{n!} \, z^{-a} (-z)^{-n} , $$
Bu, $|\arg z + \gamma| \le \frac\pi2 - \frac\delta2$ için düzgün olarak geçerlidir. $\gamma = 0$, $\pm \frac\pi2$, $\pm (\pi - \frac\delta2)$ beş değeri birlikte $|\arg z| \le \frac{3\pi}{2} - \delta$'yı örter.

*$\operatorname{Re} c > \operatorname{Re} a > 0$ için madde 2.* @thm:hygf-euler-integral ispatındaki gibi, ama $e^{zt}$'nin serisiyle, şunu elde ederiz:
$$ M(a, c, z) = \frac{\Gamma(c)}{\Gamma(a) \Gamma(c - a)} \int_0^1 e^{zt} t^{a-1} (1 - t)^{c-a-1} \, dt = \frac{\Gamma(c) \, e^z}{\Gamma(a) \Gamma(c - a)} \int_0^1 e^{-zt} t^{c-a-1} (1 - t)^{a-1} \, dt . $$ {#eq:hygf-m-integral}
Son integralin $[\frac12, 1]$ üzerindeki parçası $O(e^{-\operatorname{Re} z/2})$'dir ve bu, sektörde $\frac1z$'nin her kuvvetinden küçüktür. $(0, \frac12]$ üzerindeki parça için @lem:hygf-watson lemmasını $\alpha = c - a$ ve $h_n = \frac{(1 - a)_n}{n!}$ ile kullanırız. Bu, @eq:hygf-m-asymptotic açılımını verir.

*Genel olarak madde 2.* @eq:hygf-raise-c ve @eq:hygf-raise-b için olduğu gibi, katsayıların karşılaştırılması şunu gösterir:
$$ \begin{aligned} M(a, c, z) &= M(a, c + 1, z) + \tfrac{a}{c (c + 1)} \, z \, M(a + 1, c + 2, z) , \\ M(a, c, z) &= M(a + 1, c + 1, z) - \tfrac{c - a}{c (c + 1)} \, z \, M(a + 1, c + 2, z) . \end{aligned} $$ {#eq:hygf-confluent-raise}
@eq:hygf-m-asymptotic açılımının, birinci satırın sağındaki iki fonksiyon için geçerli olduğunu varsayalım. O zaman sol tarafın, $p_n$'nin $a$ ve $c$'nin bir polinomu olduğu bir $\frac{\Gamma(c)}{\Gamma(a)} e^z z^{a-c} \sum_n p_n z^{-n}$ açılımı vardır. $\operatorname{Re} c > \operatorname{Re} a > 0$ için $p_n = \frac{(1 - a)_n (c - a)_n}{n!}$ olduğunu biliyoruz, çünkü bir açılımın katsayıları tek biçimde belirlidir. Bir açık kümede uyuşan iki polinom eşittir, dolayısıyla bu, bütün $a$ ve $c$'ler için geçerlidir. İkinci satır için $p_n$, $a$ ve $c$'nin paydası $a$ olan rasyonel bir fonksiyonudur ve aynı akıl yürütme işler. Şimdi @thm:hygf-continuation ispatındaki gibi ilerleriz. Birinci satır $c - a$'yı yükseltir ve iddiayı $\operatorname{Re} a > 0$ ve bütün $c$'ler için ispatlar. Sonra ikinci satır $a$'yı yükseltir ve onu bütün $a \notin \{0, -1, -2, \dots\}$ için ispatlar.
:::

Sol yarı düzlemde $M$'nin açılımı Kummer dönüşümünden çıkar. $c - a$, $\{0, -1, -2, \dots\}$ içinde değilse, orada $M$'nin büyüklüğü $z^{-a}$'nınki gibidir. Demek ki $M$ bir yanda $e^z$ gibi, öteki yanda bir kuvvet gibi büyür ve @sec:asxp-stokes böyle bir değişimi açıklar. $U$ fonksiyonu, @eq:hygf-kummer-equation denkleminin $z \to +\infty$ iken $e^z$ içermeyen çözümüdür. Bu özellik onu bir çarpan farkıyla belirler, çünkü $M$ ve $U$ doğrusal bağımsızdır (@exr:hygf-wronskian).

::: example ex:hygf-u-ten (U'nun bir değeri)
$a = c = 1$ için $U(1, 1, z) = \int_0^\infty \frac{e^{-zt}}{1 + t} \, dt$'dir ve @eq:asxp-integral-laplace gereğince bu, Bölüm 5'teki $S$ fonksiyonuyla $\frac1z S(\frac1z)$'dir. Açılım $\frac1z \big( 1 - \frac1z + \frac{2}{z^2} - \frac{6}{z^3} + \cdots \big)$'dür. $z = 10$'da dört terim $0.0914$ verir, $U(1, 1, 10) = 0.0915633$'tür. $-0.00016$ hatası mutlak değerce, atlanan ilk terim $0.00024$'ten küçüktür.

$M(\frac12, 1, 10)$ için @eq:hygf-m-asymptotic açılımının üç terimi $\frac{e^{10}}{\sqrt{10 \pi}} \big( 1 + \frac{1}{40} + \frac{9}{3200} \big) = 4039.09$ verir, değer ise $4042.75$'tir.
:::

## Bessel fonksiyonları

Bessel fonksiyonları, sanal bir argümanla konfluent aileye aittir. $\nu$, $2\nu \notin \{-1, -2, -3, \dots\}$ olan bir gerçek sayı olsun. $x > 0$ ve @def:frob-bessel içindeki $J_\nu$ fonksiyonu için
$$ J_\nu(x) = \frac{(x/2)^\nu}{\Gamma(\nu + 1)} \, e^{-ix} \, M \big( \nu + \tfrac12, 2\nu + 1, 2ix \big) . $$ {#eq:hygf-bessel}
İspat için $w(z) = M(\nu + \frac12, 2\nu + 1, z)$ ve $f(x) = e^{-ix} w(2ix)$ olsun. $z = 2ix$ ile @eq:hygf-kummer-equation içine $w = e^{ix} f$ koyar, $2i e^{-ix}$ ile çarpar ve şunu elde ederiz:
$$ x f'' + (2\nu + 1) f' + x f = 0 , \qquad f(0) = 1 . $$
Bir $f = \sum f_n x^n$ kuvvet serisi için bu, $f_{-1} = 0$ ile $n \ge 1$ için $n (n + 2\nu) f_n = -f_{n-2}$ olduğunu söyler. $n (n + 2\nu)$ çarpanı 0 değildir. Demek ki $n$ tek sayı ise $f_n = 0$'dır ve $f_{2m} = \frac{(-1)^m}{4^m \, m! \, (\nu + 1)_m}$'dir. Bu, $\frac{(x/2)^\nu}{\Gamma(\nu + 1)}$ çarpanı olmadan @eq:frob-bessel-series serisidir.

::: check chk:hygf-confluent
1. Kummer dönüşümünü kullanarak $\operatorname{erf} x$'i, $e^{-x^2}$ çarpı terimleri pozitif olan bir seri olarak yazın.
2. $x \to \infty$ iken $M(2, 5, -x)$'in baş terimi nedir?
3. @eq:hygf-u-asymptotic içindeki seri hangi $a$ ve $c$ için sona erer ve o zaman neden $U$'nun kesin değeridir? Önce $a - c + 1 = 0$'ı deneyin.
:::
