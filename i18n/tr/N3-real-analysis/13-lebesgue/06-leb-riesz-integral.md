---
title: Riesz yöntemiyle Lebesgue integrali
source: content/N3-real-analysis/13-lebesgue/06-leb-riesz-integral.md
source_hash: "8a1f9c56"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Riemann integrali, bir fonksiyonu sıkıştıran alt ve üst basamak fonksiyonlarından doğar. Bu kısmın integrali yalnızca bir yanı kullanır: basamak fonksiyonlarının artan dizilerini ve hemen her yerde alınan limitleri. Bu, Frigyes Riesz'in yöntemidir. Basamak fonksiyonları hakkında iki lemma gerekir ve ikisi de $[a, b]$ aralığının kompaktlığına dayanır. Bu kısımda bütün fonksiyonlar sabit bir $[a, b]$ aralığında tanımlıdır. $\varphi_n \uparrow f$ h.h.y. ifadesi, her noktada $\varphi_1 \le \varphi_2 \le \dots$ olduğunu ve hemen her $x$ için $\varphi_n(x) \to f(x)$ olduğunu söyler.

## Basamak fonksiyonları üzerine iki lemma

::: theorem thm:leb-monotone-lemmas (Basamak fonksiyonlarının monoton dizileri)
$(\varphi_n)$, $[a, b]$ üzerinde basamak fonksiyonlarından oluşan bir dizi olsun.

1. $\varphi_1 \ge \varphi_2 \ge \dots \ge 0$ ise ve hemen her yerde $\varphi_n \to 0$ ise, $\int_a^b \varphi_n \to 0$ olur.
2. $\varphi_1 \le \varphi_2 \le \dots$ ise ve $\int_a^b \varphi_n$ integralleri üstten sınırlıysa, hemen her $x$ için $(\varphi_n(x))$ bir gerçek sayıya yakınsar.
:::

::: proof
Madde 1 için $B = \sup \varphi_1$ olsun. Böylece her $n$ için $0 \le \varphi_n \le B$ olur. $E$, $\varphi_n(x) \not\to 0$ olan noktaların kümesi ile bütün $\varphi_n$ fonksiyonlarının bölüntü noktalarının birleşimi olsun. Bu küme, sıfır ölçülü bir küme ile sayılabilir bir kümenin birleşimidir, dolayısıyla sıfır ölçülüdür. $\varepsilon > 0$ alalım ve $E$'yi toplam uzunluğu $\varepsilon$'dan küçük olan $I_1, I_2, \dots$ açık aralıklarıyla örtelim.

$x \in [a, b] \setminus E$ olsun. Bir $n_x$ için $\varphi_{n_x}(x) < \varepsilon$ olur. $x$ noktası, $\varphi_{n_x}$ fonksiyonunun bölüntüsünün açık bir parçasının içindedir. Bu yüzden $x$ çevresindeki bir $J_x$ açık aralığında $\varphi_{n_x} < \varepsilon$ olur. Dizi azalandır, bu yüzden $n \ge n_x$ olan her $n$ için $J_x$ üzerinde $\varphi_n < \varepsilon$ olur. $I_j$ ve $J_x$ aralıkları $[a, b]$ için bir açık örtü oluşturur. @thm:cpt-heine-borel gereğince bunlardan sonlu çoklukta tanesi $[a, b]$'yi örter. Bunlar $I_1, \dots, I_p$ ve $J_{x_1}, \dots, J_{x_q}$ olsun. $N$, $n_{x_1}, \dots, n_{x_q}$ sayılarının en büyüğü ve $G = I_1 \cup \dots \cup I_p$ olsun. $n \ge N$ için $G$'nin dışında $\varphi_n < \varepsilon$ ve $G$ üzerinde $\varphi_n \le B$ olur. Böylece $\varphi_n \le \varepsilon + B \mathbf 1_G$ olur ve şu eşitsizlik geçerlidir:
$$ \int_a^b \varphi_n \le \varepsilon (b - a) + B \varepsilon . $$
Bu, her $n \ge N$ için geçerlidir, dolayısıyla $\int_a^b \varphi_n \to 0$ olur.

Madde 2 için $\varphi_n$ yerine $\varphi_n - \varphi_1$ alın. Bu durumda $\varphi_n \ge 0$ olur ve bir $M > 0$ için her $n$'de $\int_a^b \varphi_n \le M$ sağlanır. $(\varphi_n(x))$ dizisi artandır, bu yüzden $\infty$'a ıraksamadıkça yakınsar. $E$, dizinin $\infty$'a ıraksadığı noktaların kümesi olsun ve $\varepsilon > 0$ alalım. $E_n$, $\varphi_n > M / \varepsilon$ olan noktaların kümesi olsun. Bu küme, bazıları tek nokta olan sonlu sayıda aralığın birleşimidir ve toplam uzunluğu $|E_n|$ şu eşitsizliği sağlar:
$$ \frac{M}{\varepsilon} |E_n| \le \int_a^b \varphi_n \le M , $$ {#eq:leb-chebyshev}
dolayısıyla $|E_n| \le \varepsilon$ olur. $E_n$ kümeleri $n$ ile birlikte büyür ve $E$ bunların birleşiminin içinde yer alır. Bu birleşim, $E_1$ ile $E_{n+1} \setminus E_n$ farklarının birleşimidir. Bunların her biri yine sonlu sayıda aralığın birleşimidir ve bütün bu aralıkların uzunlukları toplamı $\lim |E_n| \le \varepsilon$ eder. Bu aralıklardan $j$. aralığı $\varepsilon / 2^j$ kadar daha uzun bir açık aralığa genişletin. Bu açık aralıklar $E$'yi örter ve toplam uzunlukları en çok $2 \varepsilon$'dur. Dolayısıyla $E$ sıfır ölçülüdür.
:::

@eq:leb-chebyshev eşitsizliği, basamak fonksiyonları için Chebyshev eşitsizliğidir: integrali küçük olan negatif olmayan bir fonksiyon yalnızca kısa bir küme üzerinde büyüktür.

## Üst fonksiyonlar

::: definition def:leb-upper-function (Üst fonksiyon)
$f \colon [a, b] \to \mathbb{R}$ fonksiyonu için hemen her yerde $\varphi_n \uparrow f$ olacak ve $\int_a^b \varphi_n$ integralleri sınırlı olacak biçimde $\varphi_n$ basamak fonksiyonları varsa, $f$'ye **üst fonksiyon** (upper function) denir. Bu fonksiyonun integrali şudur:
$$ \int_a^b f = \lim_{n \to \infty} \int_a^b \varphi_n . $$ {#eq:leb-upper-integral}
:::

$\int_a^b \varphi_n$ integralleri artandır ve sınırlıdır, bu yüzden limit vardır. @thm:leb-monotone-lemmas içindeki 2. madde gereğince integralleri sınırlı olan artan bir basamak fonksiyonu dizisinin hemen her yerde bir limiti vardır. Dolayısıyla üst fonksiyonlar çoktur. Her basamak fonksiyonu, sabit dizi ile bir üst fonksiyondur. Hemen her yerde $0$ olan her fonksiyon, $\varphi_n = 0$ alınarak integrali $0$ olan bir üst fonksiyondur.

::: theorem thm:leb-well-defined (Bir üst fonksiyonun integrali iyi tanımlıdır)
Hemen her yerde $\varphi_n \uparrow f$ ve $\psi_n \uparrow g$ olsun; burada $\varphi_n$ ve $\psi_n$, integralleri sınırlı olan basamak fonksiyonlarıdır. Hemen her yerde $f \le g$ ise $\lim \int_a^b \varphi_n \le \lim \int_a^b \psi_n$ olur. Özel olarak @eq:leb-upper-integral integrali $(\varphi_n)$ dizisinin seçimine bağlı değildir.
:::

::: proof
$k$'yi sabitleyin. Her $n$ için $\chi_n = \max(\varphi_k - \psi_n, 0)$ olsun. Bu bir basamak fonksiyonudur, $\chi_n \ge 0$ olur ve $n$ büyüdükçe $\chi_n$ azalır. Hemen her yerde $\varphi_k \le f \le g$ ve $\psi_n \to g$ olduğundan, hemen her yerde $\chi_n \to \max(\varphi_k - g, 0) = 0$ olur. @thm:leb-monotone-lemmas içindeki 1. madde gereğince $\int_a^b \chi_n \to 0$ olur. $\varphi_k \le \psi_n + \chi_n$ olduğundan şu eşitsizlik geçerlidir:
$$ \int_a^b \varphi_k \le \int_a^b \psi_n + \int_a^b \chi_n \le \lim_{m \to \infty} \int_a^b \psi_m + \int_a^b \chi_n , $$
ve $n \to \infty$ iken $\int_a^b \varphi_k \le \lim_m \int_a^b \psi_m$ elde edilir. Şimdi $k \to \infty$ olsun. $f$ ve $g$ aynı üst fonksiyonun iki adıysa eşitsizlik iki yönde de geçerlidir, dolayısıyla iki limit eşittir.
:::

$f$ ve $g$ üst fonksiyonlarsa $f + g$, $c \ge 0$ sabiti için $c f$, $\max(f, g)$ ve $\min(f, g)$ de üst fonksiyondur: aynı işlemi basamak fonksiyonlarına uygulayın. İntegral toplamsaldır ve hemen her yerde $f \le g$ olması $\int_a^b f \le \int_a^b g$ sonucunu verir. Ama $-f$ bir üst fonksiyon olmak zorunda değildir (@exr:leb-upper-not-symmetric). Üst fonksiyonlar toplama göre kapalıdır, farka göre değil. Bu yüzden farkları alırız.

## Lebesgue integrallenebilir fonksiyonlar

::: definition def:leb-integrable (Lebesgue integrallenebilir fonksiyon)
$f \colon [a, b] \to \mathbb{R}$ fonksiyonu için hemen her yerde $f = u - v$ olacak biçimde $u$ ve $v$ üst fonksiyonları varsa, $f$'ye **Lebesgue integrallenebilir** (Lebesgue integrable) fonksiyon denir.
:::

::: definition def:leb-integral (Lebesgue integrali)
$f = u - v$ Lebesgue integrallenebilir fonksiyonunun **Lebesgue integrali** (Lebesgue integral) $\int_a^b f = \int_a^b u - \int_a^b v$ değeridir.
:::

Bu değer $u$ ve $v$'ye bağlı değildir. Hemen her yerde $u - v = u' - v'$ ise hemen her yerde $u + v' = u' + v$ olur ve bunlar @thm:leb-well-defined gereğince integralleri eşit olan üst fonksiyonlardır. Üst fonksiyonların integralinin toplamsallığı o zaman $\int u - \int v = \int u' - \int v'$ sonucunu verir. Aynı biçimde Lebesgue integrallenebilir fonksiyonlar bir vektör uzayı oluşturur, integral doğrusaldır ve hemen her yerde $f \ge 0$ olması $\int_a^b f \ge 0$ sonucunu verir. $f = u - v$ için $|f|$ fonksiyonu hemen her yerde $\max(u, v) - \min(u, v)$ fonksiyonuna eşittir, dolayısıyla $|f|$ de Lebesgue integrallenebilirdir. Hemen her yerde eşit olan iki fonksiyonun Lebesgue integrali aynıdır.

::: theorem thm:leb-riemann-agree (İki integral örtüşür)
$[a, b]$ üzerinde Riemann integrallenebilir her $f$ fonksiyonu bir üst fonksiyondur, dolayısıyla Lebesgue integrallenebilirdir. Lebesgue integrali, Riemann integraline eşittir.
:::

::: proof
$P_n$, $[a, b]$ aralığının $2^n$ eşit parçaya bölüntüsü olsun. Her $P_{n+1}$, $P_n$'nin inceltmesidir. $s_n(x)$, iç kısmı $x$'i içeren $P_n$ parçası üzerinde $f$'nin infimumu olsun ve $P_n$'nin noktalarında $s_n(x) = f(x)$ alalım. O zaman $s_n$ bir basamak fonksiyonudur, $s_n \le f$ ve $\int_a^b s_n = L(f, P_n)$ olur. $P_{n+1}$'in bir parçası $P_n$'nin bir parçasının içinde yer alır ve daha küçük bir küme üzerindeki infimum daha büyüktür. Dolayısıyla $s_n \le s_{n+1}$ olur; bu, bölüntü noktalarında da geçerlidir.

$x$, $f$'nin sürekli olduğu ve hiçbir $P_n$'nin noktası olmayan bir nokta olsun. $\varepsilon > 0$ alalım ve $|y - x| < \delta$ için $f(y) > f(x) - \varepsilon$ olacak biçimde $\delta > 0$ seçelim. $(b - a)/2^n < \delta$ olduğunda $x$'i içeren $P_n$ parçası $(x - \delta, x + \delta)$ içinde kalır, dolayısıyla $f(x) - \varepsilon \le s_n(x) \le f(x)$ olur. Böylece $s_n(x) \to f(x)$ olur. @thm:leb-criterion gereğince bunun bozulabileceği noktalar, sıfır ölçülü bir küme ile sayılabilir bir kümenin birleşimidir. Dolayısıyla hemen her yerde $s_n \uparrow f$ olur.

$L(f, P_n)$ integralleri $U(f, P_0)$ ile sınırlıdır, bu yüzden $f$ bir üst fonksiyondur. $P_n$'nin inceliği $0$'a yakınsar, dolayısıyla @thm:riemann-sums-converge gereğince $U(f, P_n) - L(f, P_n) \to 0$ olur ve @cor:ri-sequence-of-partitions ile $L(f, P_n) \to \int_a^b f$ elde edilir. Bu limit, @eq:leb-upper-integral gereğince $f$'nin Lebesgue integralidir.
:::

Demek ki $\int_a^b f$ gösterimi güvenlidir: iki integral de varsa eşittirler. Yeni integral daha ileriye ulaşır.

::: example ex:leb-unbounded (Sınırsız bir fonksiyon)
$0 < x \le 1$ için $f(x) = x^{-1/2}$ ve $f(0) = 0$ olsun. Fonksiyon sınırsızdır, bu yüzden $[0, 1]$ üzerinde Riemann integrali yoktur. $s_n$, $k = 1, \dots, 2^n$ için $((k-1)/2^n, k/2^n)$ parçası üzerinde $f$'nin infimumu olan $(k/2^n)^{-1/2}$ değerine, $x = k/2^n$ noktalarında ve $x = 0$ noktasında ise $f(x)$ değerine eşit olan basamak fonksiyonu olsun. @thm:leb-riemann-agree ispatındaki gibi $s_n \le s_{n+1}$ olur. Ayrıca $f$, $(0, 1]$ üzerinde sürekli olduğundan her $x > 0$ için $s_n(x) \to f(x)$ olur. İntegraller şunlardır:
$$ \int_0^1 s_n = 2^{-n/2} \sum_{k=1}^{2^n} k^{-1/2} . $$
$n = 1, \dots, 6$ için bunlar $1.2071$, $1.3922$, $1.5455$, $1.6660$, $1.7574$ ve $1.8253$'tür. $k^{-1/2} \le \int_{k-1}^{k} t^{-1/2} \, dt$ ve $k^{-1/2} \ge \int_{k}^{k+1} t^{-1/2} \, dt$ eşitsizliklerinden şunu elde ederiz:
$$ 2 \big( \sqrt{1 + 2^{-n}} - 2^{-n/2} \big) \le \int_0^1 s_n \le 2 . $$
Böylece $f$ bir üst fonksiyondur ve Lebesgue integrali $2$'dir. Bu, N1'deki has olmayan Riemann integralinin de değeridir.
:::

@fig:leb-upper-functions bu örneğin ilk basamak fonksiyonlarını gösteriyor. Şişman Cantor kümesi ikinci bir örnek verir. $G = [0, 1] \setminus S$ çıkarılan açık aralıkların birleşimi, $G_k$ de ilk $k$ aşamada çıkarılanların birleşimi olsun. $\mathbf 1_{G_k}$ basamak fonksiyonları her noktada $\mathbf 1_G$'ye artarak yakınsar ve integralleri $\frac12 - 2^{-k-1}$'dir. Böylece $\mathbf 1_G$, integrali $\frac12$ olan bir üst fonksiyondur. O zaman $\mathbf 1_S = 1 - \mathbf 1_G$ fonksiyonu Lebesgue integrallenebilirdir ve integrali $\frac12$'dir. @prop:leb-l1-not-complete önermesinin istediği değer budur ve bu değer, $\mathbf 1_{S_k}$ integrallerinin limitidir. Dirichlet fonksiyonu hemen her yerde $0$'dır, dolayısıyla Lebesgue integrali $0$'dır.

::: figure fig:leb-upper-functions {fig=n3-leb-upper-functions width=0.85}
$(0, 1]$ üzerinde $x^{-1/2}$ fonksiyonu ve altında $4$ ve $8$ parçalı $s_2$ ve $s_3$ basamak fonksiyonları. Bunlar fonksiyona artarak yakınsar ve $1.3922$ ile $1.5455$ olan integralleri $2$'ye artarak yakınsar. $0$ yakınında basamaklar sınırsız büyür ama altlarındaki alan $2$'nin altında kalır.
:::

::: check chk:leb-riesz-integral
1. $[0, 1]$ aralığındaki rasyonel sayıların gösterge fonksiyonunun bir üst fonksiyon olduğunu gösterin. İntegrali kaçtır?
2. $f$ bir üst fonksiyon ve $\varphi$ bir basamak fonksiyonu olsun. $f - \varphi$ bir üst fonksiyon mudur?
3. @ex:leb-unbounded içinde $s_n$ basamak fonksiyonu, $x = k/2^n$ noktalarında $f(x)$ değerini alıyor. Bu noktalarda $0$ değerini alsaydı, $s_n \le s_{n+1}$ sıralamasında ne bozulurdu?
:::
