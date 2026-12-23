---
title: Ters çevirme formülü ve teklik
source: content/P3-probability-theory/06-characteristic-functions/03-chf-inversion.md
source_hash: "165183f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$U_1$ ve $U_2$, $[0, 1]$ üzerinde bağımsız ve düzgün dağılmış olsun. $U_1 + U_2$ toplamının yoğunluğu üçgen biçimlidir: $x = 0$'da $0$'dan başlayıp $x = 1$'de $1$'e çıkar ve $x = 2$'de yeniden $0$'a iner. @prop:chf-basic ve @prop:chf-sum gereğince karakteristik fonksiyonu şudur:
$$ \varphi(t) = \Big( \frac{e^{it} - 1}{it} \Big)^2 . $$
Üçgeni $\varphi$'den geri alabilir miyiz? Kesilmiş integrali deneyelim:
$$ f_T(x) = \frac{1}{2\pi} \int_{-T}^{T} e^{-itx} \varphi(t) \, dt . $$
Go programı bunu yamuk kuralıyla hesaplar ve $[-0.5, 2.5]$ üzerinde üçgenle karşılaştırır. En büyük fark $T = 5$ için $0.10449$, $T = 20$ için $0.03320$ ve $T = 100$ için $0.00633$'tür. En kötü nokta, $f_{100}(1) = 0.99367$ olan üst köşe $x = 1$'dir. $x = 0.5$ ve $x = 1.5$'te değer beş basamağa kadar $0.5$'tir. @fig:chf-inversion, üçgeni ve $T = 2$, $5$ ve $20$ için $f_T$'yi çizer.

::: figure fig:chf-inversion {fig=p3-chf-inversion width=0.8}
$U_1 + U_2$ toplamının üçgen yoğunluğu (kesikli çizgi) ve $T = 2$, $5$ ve $20$ için kesilmiş ters çevirme integralleri $f_T$. $T$ büyüdükçe $f_T$ üçgene yaklaşır. Küçük dalgalar, yoğunluğun pürüzsüz olmadığı üç köşenin yakınında kalır.
:::

Fark $1/T$ gibi azalır. Gerçekten de $\lvert e^{it} - 1 \rvert = 2 \lvert \sin(t/2) \rvert \le 2$ olduğundan $\lvert \varphi(t) \rvert \le 4/t^2$ olur. İntegralin $\lvert t \rvert > T$ olan kısmı da en çok $\frac{1}{2\pi} \cdot 2 \int_T^\infty 4 t^{-2} \, dt = \frac{4}{\pi T}$ kadardır. Bu sınır $T = 5$, $20$ ve $100$ için $0.255$, $0.0637$ ve $0.0127$'dir ve ölçülen farkların yaklaşık iki katıdır. Bu kısımda, integralin yoğunluğu olmayan dağılımlar için de dağılımı her zaman geri verdiğini ispatlayacağız.

## Sinüs integrali

::: lemma lem:chf-sine-integral (Sinüs integrali)
$T \ge 0$ için $S(T) = \int_0^T \frac{\sin x}{x} \, dx$ olsun. O zaman her $T$ için $\lvert S(T) \rvert \le 4$ olur ve $T \to \infty$ iken $S(T) \to \frac{\pi}{2}$ olur. Gerçek $\theta$ ve $T \ge 0$ için
$$ \int_0^T \frac{\sin \theta x}{x} \, dx = \operatorname{sgn}(\theta) \, S(\lvert \theta \rvert T) , $$
burada $\operatorname{sgn}(\theta)$, $\theta$ sırasıyla pozitif, sıfır ya da negatif olduğunda $1$, $0$ ya da $-1$'dir.
:::

::: proof
$S(T) \to \frac{\pi}{2}$ limiti @exr:mct-sinc-limit alıştırmasıdır. Bu alıştırmanın 1. maddesi $h(x) = 1/x$ ile $T' > T > 0$ için $\lvert S(T') - S(T) \rvert \le 2/T$ verir, dolayısıyla $\lvert S(T) - \frac{\pi}{2} \rvert \le 2/T$ olur. Böylece $T \ge 1$ için $\lvert S(T) \rvert \le \frac{\pi}{2} + 2 < 4$ bulunur. $T < 1$ için $\lvert \sin x / x \rvert \le 1$ eşitsizliği $\lvert S(T) \rvert \le 1$ verir. $\theta > 0$ için $y = \theta x$ alın. $\theta < 0$ için $\sin(\theta x) = -\sin(\lvert \theta \rvert x)$ eşitliğini kullanın. $\theta = 0$ için iki taraf da $0$'dır.
:::

## Ters çevirme formülü

::: theorem thm:chf-inversion (Ters çevirme formülü)
$\mu$, karakteristik fonksiyonu $\varphi$ olan, $\mathbb{R}$ üzerinde bir olasılık olsun. Gerçek $a < b$ için
$$ \lim_{T \to \infty} \frac{1}{2\pi} \int_{-T}^{T} \frac{e^{-ita} - e^{-itb}}{it} \, \varphi(t) \, dt = \mu\big((a, b)\big) + \tfrac12 \mu(\{a\}) + \tfrac12 \mu(\{b\}) . $$
$t = 0$'da kesrin değeri, limiti olan $b - a$'dır.
:::

Bu formüle **ters çevirme formülü** (inversion formula) denir. Lévy bunu 1925'te ispatlamıştır. Kesir, $[a, b]$ üzerinde bir integraldir:
$$ \frac{e^{-ita} - e^{-itb}}{it} = \int_a^b e^{-itu} \, du . $$
Yani formül, biçimsel olarak, $(a, b)$ kümesinin kütlesinin $\frac{1}{2\pi} \int e^{-itu} \varphi(t) \, dt$ ifadesinin $[a, b]$ üzerindeki integrali olduğunu söyler. $T$ üzerindeki limit ve uçlardaki yarım kütleler, formülü her dağılım için doğru yapar.

::: proof
$I_T$, soldaki integralin $\frac{1}{2\pi}$ çarpanı olmadan alınmış hâli olsun. $k(t) = \int_a^b e^{-itu} \, du$ olsun. @lem:chf-modulus gereğince $\lvert k(t) \rvert \le b - a$ olur. $\varphi(t) = \int e^{itx} \, d\mu(x)$ yazın. $(t, x) \mapsto k(t) e^{itx}$ fonksiyonu sürekli ve $[-T, T] \times \mathbb{R}$ üzerinde $b - a$ ile sınırlıdır. Lebesgue ölçüsü çarpı $\mu$ çarpım ölçüsüne göre bu kümenin ölçüsü $2T$'dir, yani sonludur. Bu yüzden gerçek ve sanal kısımlara uygulanan Fubini teoremi (@thm:fub-fubini) integrallerin yerini değiştirmemize izin verir:
$$ I_T = \int_{\mathbb{R}} \Big( \int_{-T}^{T} \frac{e^{it(x - a)} - e^{it(x - b)}}{it} \, dt \Big) \, d\mu(x) . $$
İç integralde $t$ ve $-t$ değerlerini bir araya getirin. Gerçek $c$ için @lem:chf-complex-exp gereğince $\frac{e^{itc} - e^{-itc}}{it} = \frac{2 \sin tc}{t}$ olur. Böylece iç integral şudur:
$$ J_T(x) = 2 \int_0^T \frac{\sin t(x - a)}{t} \, dt - 2 \int_0^T \frac{\sin t(x - b)}{t} \, dt = 2 \operatorname{sgn}(x - a) S(\lvert x - a \rvert T) - 2 \operatorname{sgn}(x - b) S(\lvert x - b \rvert T) $$
Bu eşitlik @lem:chf-sine-integral gereğince geçerlidir. Dolayısıyla her $x$ ve $T$ için $\lvert J_T(x) \rvert \le 16$ olur ve $T \to \infty$ iken
$$ J_T(x) \to \pi \big( \operatorname{sgn}(x - a) - \operatorname{sgn}(x - b) \big) = \begin{cases} 0 & x < a \text{ veya } x > b , \\ \pi & x = a \text{ veya } x = b , \\ 2\pi & a < x < b . \end{cases} $$
Herhangi bir $T_n \to \infty$ dizisi boyunca sınırlı yakınsaklık teoremi (@cor:mct-bounded) gereğince $I_T \to 2\pi \mu((a, b)) + \pi \mu(\{a\}) + \pi \mu(\{b\})$ olur. $2\pi$'ye bölün.
:::

## Teklik

::: theorem thm:chf-uniqueness (Karakteristik fonksiyon dağılımı belirler)
$\mathbb{R}$ üzerindeki iki olasılık $\mu$ ve $\nu$ aynı karakteristik fonksiyona sahipse $\mu = \nu$ olur. Yani aynı karakteristik fonksiyona sahip iki rastgele değişkenin dağılımı aynıdır.
:::

::: proof
Bir olasılığın, kütlesi $1/n$'den büyük olan $n$'den az noktası vardır. Bu yüzden $\mu(\{x\}) > 0$ ya da $\nu(\{x\}) > 0$ olan noktaların $A$ kümesi sayılabilirdir. Hiçbir aralık sayılabilir olmadığından, tümleyeni $D$, $\mathbb{R}$'de yoğundur. $D$ içinde $a < b$ için @thm:chf-inversion eşitliğinin sağ tarafı $\mu$ için $\mu((a, b])$, $\nu$ için $\nu((a, b])$'dir ve sol taraflar eşittir. Demek ki $\mu((a, b]) = \nu((a, b])$ olur.

Bir $b \in D$ sabitleyin ve $a_n \in D$ dizisi $-\infty$'a azalsın. Ölçülerin aşağıdan sürekliliği gereğince $\mu((-\infty, b]) = \lim_n \mu((a_n, b]) = \nu((-\infty, b])$ olur. Böylece $F_\mu$ ve $F_\nu$ dağılım fonksiyonları $D$ üzerinde eşittir. Herhangi bir $x$ için $x$'e azalarak yakınsayan $b_n \in D$ seçin. İki fonksiyon da sağdan süreklidir, bu yüzden $F_\mu(x) = F_\nu(x)$ olur. @thm:pspace-law-unique gereğince $\mu = \nu$ bulunur.
:::

Böylece @prop:chf-sum artık dağılımlar hakkında olgular ispatlar. Ortalamaları $\lambda$ ve $\kappa$ olan bağımsız Poisson değişkenlerinin toplamı, ortalaması $\lambda + \kappa$ olan Poisson değişkenidir. Dağılımları $N(m_1, s_1^2)$ ve $N(m_2, s_2^2)$ olan bağımsız normal değişkenlerin toplamı $N(m_1 + m_2, s_1^2 + s_2^2)$'dir, çünkü $e^{itm_1 - s_1^2 t^2/2} e^{itm_2 - s_2^2 t^2/2}$ ifadesi bu dağılımın karakteristik fonksiyonudur. Ayrıca @prop:chf-basic önermesinin 2. maddesi gereğince $\varphi$, ancak ve ancak $X$ ile $-X$'in dağılımları aynı ise gerçektir.

## İntegrallenebilir karakteristik fonksiyonlar

::: proposition prop:chf-density (İntegrallenebilir bir karakteristik fonksiyondan yoğunluk)
$\int_{\mathbb{R}} \lvert \varphi(t) \rvert \, dt < \infty$ ise $\mu$'nün sınırlı ve sürekli bir yoğunluğu vardır:
$$ f(x) = \frac{1}{2\pi} \int_{\mathbb{R}} e^{-itx} \varphi(t) \, dt . $$
:::

::: proof
$C = \int \lvert \varphi \rvert$ olsun. $x \mapsto e^{-itx} \varphi(t)$ fonksiyonu $x$ değişkenine göre süreklidir ve zarfı $\lvert \varphi(t) \rvert$'dir. Gerçek ve sanal kısımlara uygulanan @thm:mct-parameter-continuity gereğince $f$ süreklidir ve $\lvert f \rvert \le C / (2\pi)$ olur.

@thm:chf-inversion içinde integrand en çok $(b - a) \lvert \varphi(t) \rvert$'dir ve bu integrallenebilir bir fonksiyondur. Baskın yakınsaklık teoremi (@thm:mct-dominated) gereğince limit, $\mathbb{R}$ üzerindeki integraldir:
$$ \mu\big((a, b)\big) + \tfrac12 \mu(\{a\}) + \tfrac12 \mu(\{b\}) = \frac{1}{2\pi} \int_{\mathbb{R}} \Big( \int_a^b e^{-itu} \, du \Big) \varphi(t) \, dt . $$ {#eq:chf-inversion-integrable}
Sağ taraf en çok $(b - a) C / (2\pi)$'dir. $a$'yı sabitleyin ve $b$'yi $a$'ya doğru azaltın. Sol taraf en az $\frac12 \mu(\{a\})$ olduğundan $\mu(\{a\}) = 0$ bulunur. Yani $\mu$'nün atomu yoktur. $[a, b] \times \mathbb{R}$ üzerinde $e^{-itu} \varphi(t)$ integrandı, integrallenebilir olan $\lvert \varphi(t) \rvert$ ile sınırlıdır. Bu yüzden @thm:fub-fubini, @eq:chf-inversion-integrable içindeki integrallerin yerini değiştirir:
$$ \mu\big((a, b]\big) = \int_a^b f(u) \, du . $$
Sol taraf, her $a < b$ için gerçektir ve en az $0$'dır. $f$ sürekli olduğundan sanal kısmı $0$'dır ve $f \ge 0$ olur: aksi hâlde kısa bir aralık, gerçek olmayan ya da negatif bir integral verirdi. $\lambda_f(B) = \int_B f \, du$ olsun. Monoton yakınsaklık teoremi (@thm:mct-monotone) ile $a \to -\infty$ ve $b \to \infty$ almak $\lambda_f(\mathbb{R}) = 1$ verir. Böylece $\lambda_f$ ve $\mu$, $(a, b]$ aralıklarının π-sistemi üzerinde aynı değerleri alan olasılıklardır. @thm:pspace-law-unique gereğince $\mu = \lambda_f$ olur.
:::

$[-1, 1]$ üzerindeki düzgün dağılımın bir yoğunluğu vardır, ama $\int \lvert \sin t / t \rvert \, dt = \infty$ olur (@prop:lint-sinc). Yani koşul yeterlidir, gerekli değildir. Sıçraması olan bir yoğunluğun integrallenebilir bir $\varphi$'si olamaz, çünkü @prop:chf-density içindeki yoğunluk süreklidir.

::: example ex:chf-laplace-cauchy (Cauchy karakteristik fonksiyonu)
Laplace dağılımının yoğunluğu $\frac12 e^{-\lvert x \rvert}$'dir. Bu, ortalaması $1$ olan üstel $E$ ve bağımsız hilesiz bir işaret $\varepsilon = \pm 1$ için $\varepsilon E$'nin dağılımıdır. Bu yüzden karakteristik fonksiyonu, $E$ ve $-E$'ninkilerin ortalamasıdır:
$$ \varphi(t) = \frac12 \Big( \frac{1}{1 - it} + \frac{1}{1 + it} \Big) = \frac{1}{1 + t^2} . $$
Bu integrallenebilirdir ve $\int \frac{dt}{1 + t^2} = \pi$'dir. @prop:chf-density gereğince her $x$ için
$$ \frac12 e^{-\lvert x \rvert} = \frac{1}{2\pi} \int_{\mathbb{R}} \frac{e^{-itx}}{1 + t^2} \, dt , \qquad \text{yani} \qquad e^{-\lvert s \rvert} = \int_{\mathbb{R}} e^{its} \, \frac{1}{\pi (1 + t^2)} \, dt $$
olur, burada $s = -x$'tir. Sağ taraf, standart Cauchy dağılımının $s$'deki karakteristik fonksiyonudur. Bu, @prop:chf-table içindeki tablonun son satırını ispatlar. İki dağılımın rolleri yer değiştirir: her yoğunluk, sabit bir çarpan dışında, ötekinin karakteristik fonksiyonudur.
:::

## Atomlar

::: proposition prop:chf-atoms (Karakteristik fonksiyondan atomlar)
Her gerçek $a$ için
$$ \mu(\{a\}) = \lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} e^{-ita} \varphi(t) \, dt . $$
:::

::: proof
@thm:chf-inversion teoreminin ispatındaki gibi Fubini teoremiyle, limitten önceki sağ taraf $\int g_T(x - a) \, d\mu(x)$ olur, burada $g_T(0) = 1$ ve
$$ g_T(y) = \frac{1}{2T} \int_{-T}^{T} e^{ity} \, dt = \frac{\sin Ty}{Ty} \qquad (y \ne 0) . $$
Dolayısıyla $\lvert g_T \rvert \le 1$ ve $y \ne 0$ için $g_T(y) \to 0$ olur. Sınırlı yakınsaklık teoremi gereğince limit $\mu(\{a\})$'dır.
:::

$p = 0.3$ olan Bernoulli dağılımı ve $a = 1$ için $e^{-it} \varphi(t) = 0.7 e^{-it} + 0.3$ olur ve $[-T, T]$ üzerindeki ortalama $0.3 + 0.7 \frac{\sin T}{T}$'dir. Bu, $1$'deki kütle olan $0.3$'e yakınsar. Yoğunluğu olan bir dağılım için her limit $0$'dır.

## Bilgisayarda ters çevirme

::: algorithm alg:chf-inversion (Sayısal ters çevirme)
Girdi: $\varphi$, bir $x$ noktası, bir $T$ kesimi ve adım sayısı $m$. $h = 2T/m$ adımıyla $\frac{1}{2\pi} \int_{-T}^{T} e^{-itx} \varphi(t) \, dt$ için yamuk kuralını hesaplayıp gerçek kısmı tutarak döndürün.

```go file=examples/P3/charfn/charfn.go region=inversion
h := 2 * T / float64(m)
s := 0.0
for j := 0; j <= m; j++ {
    t := -T + h*float64(j)
    w := 1.0
    if j == 0 || j == m {
        w = 0.5
    }
    s += w * real(cmplx.Exp(complex(0, -t*x))*phi(t))
}
return s * h / (2 * math.Pi)
```
:::

Sonuçta iki hata vardır: en çok $\frac{1}{2\pi} \int_{\lvert t \rvert > T} \lvert \varphi \rvert$ kadar olan kesme hatası ve yamuk kuralının hatası. Standart normal dağılım, $T = 10$ ve $m = 2000$ için Go programı $x = 0$, $1$ ve $2$'de $0.398942$, $0.241971$ ve $0.053991$ verir. Bunlar $e^{-x^2/2} / \sqrt{2\pi}$ ile altı basamağın hepsinde uyuşur, çünkü $\lvert t \rvert > 10$ için $e^{-t^2/2}$, $10^{-21}$'den küçüktür.

::: check chk:chf-inversion
1. Karakteristik fonksiyonu $\cos t$ olan dağılım hangisidir? @thm:chf-uniqueness teoremini kullanın.
2. Poisson dağılımının karakteristik fonksiyonu $\mathbb{R}$ üzerinde integrallenebilir mi? @prop:chf-atoms, bu dağılım için $a = 0$ noktasında ne verir?
3. $[-1, 1]$ üzerindeki düzgün dağılımın bir yoğunluğu vardır, ama $\sin t / t$ integrallenebilir değildir. Bu, @prop:chf-density ile çelişir mi?
:::
