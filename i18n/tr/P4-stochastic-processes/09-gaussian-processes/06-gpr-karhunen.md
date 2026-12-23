---
title: "Karhunen-Loève açılımı"
source: content/P4-stochastic-processes/09-gaussian-processes/06-gpr-karhunen.md
source_hash: "2d63c8e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kovaryansı $\Sigma$ olan bir Gauss vektörünün, $\Sigma$'nın özvektörlerinin tabanında, bağımsız koordinatları vardır (@thm:spectral-real). $[0, 1]$ üzerindeki bir süreç de, vektörlerin yerinde fonksiyonlar ve matris çarpımının yerinde bir integralle, aynı özelliğe sahiptir. Bu kısımda $L^2$, $[0, 1]$ üzerinde karesi integrallenebilir fonksiyonların uzayıdır.

::: proposition prop:gpr-mercer (Mercer teoremi) {lean="none: Mercer's theorem is not in Mathlib"}
$K$, $[0, 1]$ üzerinde sürekli bir kovaryans fonksiyonu olsun. O zaman, sonlu ya da sayılabilir sayıda $\lambda_1 \ge \lambda_2 \ge \cdots > 0$ sayısı ve $L^2$'de ortonormal olan sürekli $e_1, e_2, \ldots$ fonksiyonları vardır ve bunlar için şunlar geçerlidir:
$$ \int_0^1 K(s, t) \, e_k(t) \, dt = \lambda_k e_k(s) , \qquad K(s, t) = \sum_k \lambda_k e_k(s) e_k(t) , $$ {#eq:gpr-mercer}
Burada seri $[0, 1]^2$ üzerinde mutlak ve düzgün yakınsar.
:::

Bu, Mercer'in 1909 tarihli teoremidir [@mercer1909]. Onu burada ispatlamıyoruz. @exr:gpr-mercer alıştırması, kompakt özeşlenik operatörler için spektral teoremden başlayarak adımları verir. $s = t$ ve bir integral daha ile @eq:gpr-mercer şunu verir:
$$ \int_0^1 K(t, t) \, dt = \sum_k \lambda_k . $$ {#eq:gpr-trace}

::: theorem thm:gpr-karhunen-loeve (Karhunen-Loève teoremi) {lean="none: the proof rests on Mercer's theorem, which is not in Lean yet"}
$K$, $[0, 1]$ üzerinde sürekli bir kovaryans fonksiyonu olsun; $\lambda_k$ ve $e_k$, @prop:gpr-mercer önermesindeki gibi olsun.

1. $(X_t)_{0 \le t \le 1}$, kovaryansı $K$ olan ve yolları hemen hemen kesin olarak sürekli olan merkezlenmiş bir Gauss süreci olsun. O zaman
$$ Z_k = \frac{1}{\sqrt{\lambda_k}} \int_0^1 X_t \, e_k(t) \, dt $$ {#eq:gpr-coefficients}
değişkenleri bağımsız ve standart normaldir ve
$$ \sup_{0 \le t \le 1} \mathbb{E}\Big[ \Big( X_t - \sum_{k \le n} \sqrt{\lambda_k} \, Z_k \, e_k(t) \Big)^2 \Big] = \sup_{0 \le t \le 1} \sum_{k > n} \lambda_k e_k(t)^2 \to 0 . $$ {#eq:gpr-kl}
2. Tersine, $Z_1, Z_2, \ldots$ bağımsız ve standart normal olsun. Her bir $t$ için $\sum_k \sqrt{\lambda_k} Z_k e_k(t)$ serisi kareler ortalamasında yakınsar ve toplamları, kovaryansı $K$ olan merkezlenmiş bir Gauss süreci oluşturur.
:::

Madde 1'deki seriye $X$'in **Karhunen-Loève açılımı** (Karhunen-Loève expansion) denir.

::: proof
Tek bir olguyu iki kez kullanırız. Merkezlenmiş normal $V_m$ değişkenleri $V$'ye hemen hemen kesin olarak ya da kareler ortalamasında yakınsıyorsa ve $\operatorname{Var} V_m \to v$ ise $V \sim \mathcal{N}(0, v)$'dir; burada $\mathcal{N}(0, 0)$, $0$ sabitinin dağılımıdır. Bunu görmek için $\mathbb{E}[e^{iuV_m}] = e^{-u^2 \operatorname{Var}(V_m)/2}$ eşitliğinin iki tarafında $m \to \infty$ alın.

1. Sürekli olmayan yolların sıfır ölçülü kümesi üzerinde $X = 0$ koyarız. @eq:gpr-coefficients içindeki integral, $R_{k,m} = \frac1m \sum_{j=1}^{m} X_{j/m} e_k(j/m)$ Riemann toplamlarının limitidir, dolayısıyla $Z_k$ bir rastgele değişkendir. $K$ ve $e_k$'ler sürekli olduğundan $m \to \infty$ için
$$ \mathbb{E}[R_{k,m} R_{l,m}] \to \int_0^1 \!\! \int_0^1 K(s, t) e_k(s) e_l(t) \, ds \, dt = \lambda_k \mathbf{1}\{k = l\} , \qquad \mathbb{E}[X_t R_{k,m}] \to \lambda_k e_k(t) . $$
$X_t$, $Z_1, \ldots, Z_n$'nin bir $V$ doğrusal bileşimini ele alın. $V$, $X_t$ ve $\lambda_k^{-1/2} R_{k,m}$'lerin aynı $V_m$ bileşimlerinin limitidir. Bunlar merkezlenmiştir, normal ya da sabittir ve varyansları yakınsar. Dolayısıyla $V$ normal ya da sabittir ve varyansı limit varyanstır. @prop:lind-gaussian-linear gereğince $(X_t, Z_1, \ldots, Z_n)$ vektörü bir Gauss vektörüdür ve
$$ \mathbb{E}[Z_k Z_l] = \mathbf{1}\{k = l\} , \qquad \mathbb{E}[X_t Z_k] = \sqrt{\lambda_k} \, e_k(t) . $$
Birinci denklem bağımsız standart normal $Z_k$'leri verir (@prop:lind-uncorrelated-independent). İkisiyle birlikte, karenin açılımı @eq:gpr-kl içindeki ortalamanın $K(t, t) - \sum_{k \le n} \lambda_k e_k(t)^2$ olduğunu gösterir. Bu, $\sum_{k > n} \lambda_k e_k(t)^2$'dir ve @prop:gpr-mercer gereğince $0$'a düzgün yakınsar.

2. $S_n(t)$ kısmi toplam olsun. $m < n$ için $\mathbb{E}[(S_n(t) - S_m(t))^2] = \sum_{m < k \le n} \lambda_k e_k(t)^2$'dir, dolayısıyla kısmi toplamlar kareler ortalamasında bir Cauchy dizisidir ve bir $X_t$ limiti vardır. Her $\sum_i a_i X_{t_i}$ bileşimi, $\sum_i a_i S_n(t_i)$'nin kareler ortalamasında limitidir, dolayısıyla normal ya da sabittir. Son olarak $\mathbb{E}[X_s X_t] = \lim_n \sum_{k \le n} \lambda_k e_k(s) e_k(t) = K(s, t)$'dir.
:::

Teorem, serinin hemen hemen her yolda düzgün yakınsadığını iddia etmez. Bölüm 10 bunu @eq:gpr-wiener-series serisi için ve dolayısıyla köprünün açılımı için ispatlar.

::: example ex:gpr-bridge-expansion (Bir sinüs serisi olarak köprü)
$K(s, t) = \min(s, t) - st$, $f$ sürekli ve $u(s) = \int_0^1 K(s, t) f(t) \, dt$ olsun. O zaman
$$ u(s) = (1 - s) \int_0^s t f(t) \, dt + s \int_s^1 (1 - t) f(t) \, dt . $$
Dolayısıyla $u(0) = u(1) = 0$'dır ve iki kez türev almak $u'' = -f$'yi verir. $\lambda > 0$ ile $u = \lambda f$ ise $\lambda f'' = -f$ ve $f(0) = f(1) = 0$'dır, dolayısıyla $f$, $k \ge 1$ ve $\lambda = 1/(k^2 \pi^2)$ olmak üzere, $\sin(k \pi t)$'nin bir katıdır. Tersine, $f = \sin(k \pi t)$ için $f/(k^2\pi^2)$ fonksiyonunun, $u$ gibi, ikinci türevi $-f$'dir ve iki uçta değeri $0$'dır, dolayısıyla ikisi eşittir. @prop:gpr-mercer önermesinin listesi bunların her birini içerir. $f$ bütün $e_k$'lere ortogonal olsaydı @eq:gpr-mercer $u = 0$ verirdi. Demek ki
$$ e_k(t) = \sqrt2 \sin(k \pi t) , \qquad \lambda_k = \frac{1}{k^2 \pi^2} , \qquad X_t = \sqrt2 \sum_{k \ge 1} Z_k \frac{\sin(k \pi t)}{k \pi} . $$ {#eq:gpr-bridge-series}
Burada @eq:gpr-trace, $\frac16 = \sum_k 1/(k^2 \pi^2)$ olur; bu, Euler'in $\sum 1/k^2 = \pi^2/6$ eşitliğidir.

Şimdi $B$, $[0, 1]$ üzerinde bir Brown hareketi ve $Z_0 = B_1$ olsun. @prop:gpr-bridge gereğince, $Z_0$'dan bağımsız bir $X$ köprüsüyle, $B_t = t Z_0 + X_t$'dir. Dolayısıyla her bir $t$ için, kareler ortalamasında,
$$ B_t = t Z_0 + \sqrt2 \sum_{k \ge 1} Z_k \frac{\sin(k \pi t)}{k \pi} , $$ {#eq:gpr-wiener-series}
Burada $Z_0, Z_1, \ldots$ bağımsız standart normaldir.
:::

Brown hareketinin kendisinin Karhunen-Loève açılımı farklıdır. Fonksiyonları ve sayıları şunlardır:
$$ e_k(t) = \sqrt2 \sin\big( (k - \tfrac12) \pi t \big) , \qquad \lambda_k = \frac{1}{(k - \frac12)^2 \pi^2} \qquad (k \ge 1) , $$ {#eq:gpr-brownian-eigen}
Bunlar aynı yöntemle bulunur (@exr:gpr-eigenvalues). $\int_0^1 \mathbb{E}[B_t^2] \, dt = \frac12$ toplamı, $\lambda_k$'lerin toplamıdır. Birincisi, yani $4/\pi^2 \approx 0.405$, bunun $\%81$'idir; ilk dördü birlikte $\%95$'i, ilk $50$'si $\%99.6$'sıdır (@fig:gpr-karhunen).

::: figure fig:gpr-karhunen {fig=p4-gpr-karhunen width=1.0 panels=2}
$[0, 1]$ üzerinde Brown hareketi. (a) İlk dört özfonksiyon, $e_1, \ldots, e_4$. (b) Açılımının $50$ terimiyle simüle edilmiş tek bir yol ve ilk $4$ terimin toplamı, numpy tohumu $5$ ile.
:::

::: check chk:gpr-karhunen
1. $K(s, t) = 1$ için $\lambda_k$ sayıları ve $e_k$ fonksiyonları nelerdir?
2. Madde 1'in hangi varsayımı @eq:gpr-coefficients içindeki integrali anlamlı kılar?
3. @eq:gpr-wiener-series ile @eq:gpr-brownian-eigen neden birbiriyle çelişmez?
:::
