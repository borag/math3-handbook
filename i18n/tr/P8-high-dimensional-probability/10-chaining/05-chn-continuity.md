---
title: Sürekli yollar
source: content/P8-high-dimensional-probability/10-chaining/05-chn-continuity.md
source_hash: "4cf5b380"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir entropi integrali sürekli yollar da verir. İntegralin $0$ yakınındaki kısmı [[modulus-of-continuity|süreklilik modülü]]nü sınırlar.

::: theorem thm:chn-continuity (Sürekli versiyon ve modülü) {lean="none: Mathlib has no entropy condition for a continuous version"}
$(X_t)_{t \in T}$, $d$ için $K$ sabitiyle alt Gauss artışlı, merkezlenmiş bir süreç olsun ve $\int_0^\infty \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon$ sonlu olsun.

1. Bütün yolları $T$ üzerinde düzgün sürekli olan bir versiyon vardır.
2. Bu versiyon ve her $\delta > 0$ için
$$ \mathbb{E} \sup_{d(s, t) < \delta} \lvert X_s - X_t \rvert \le 37 K \int_0^\delta \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon . $$ {#eq:chn-modulus}
@eq:chn-exponential sağlanıyorsa $37K$ yerine $26$ yazılabilir.
:::

Madde 2 için her zincir bir noktadan $\delta$ yarıçaplı bir ağa götürür. İki noktanın uzaklığı $\delta$'dan küçükse, zincirlerinin bu ağdaki uçları da birbirine yakındır.

::: proof
*Sonlu kümeler için bir sınır.* $\Delta = \Delta(T)$ olsun. $\delta \ge \Delta$ ise @eq:chn-two-point eşitsizliği @eq:chn-modulus eşitsizliğinden daha güçlüdür. Bu yüzden $0 < \delta < \Delta$ olsun ve $F \subseteq T$ sonlu olsun. $k \ge 0$ için $r_k = 2^{-k} \delta$ koyalım. $U_k$, $M_k = N(T, d, r_k)$ noktalı ve $r_k$ yarıçaplı yuvarları olan bir ağ olsun. Her $s \in U_k$, $k \ge 1$, noktasına $U_{k-1}$ içinde, uzaklığı $r_{k-1}$'den küçük olan bir ebeveyn verelim. $t \in F$ için $t_m \in U_m$ noktası $d(t, t_m) < r_m$ koşulunu sağlasın ve ebeveynleri $t_0 \in U_0$ noktasına kadar izleyelim. O zaman
$$ d(t, t_0) < r_m + \sum_{k=1}^m r_{k-1} = r_m + 2\delta - 2 r_m < 2 \delta . $$

*Zincirler.* $M$ tane $\lvert X_s - X_{s'} \rvert$ sayısının en büyüğü, $2M$ artışın en büyüğüdür. Bu yüzden @eq:chn-links gereğince
$$ \mathbb{E} \max_{t \in F} \lvert X_t - X_{t_0} \rvert \le 2 K r_m \sqrt{\log(2 \lvert F \rvert)} + \sum_{k=1}^m 2 K r_{k-1} \sqrt{\log(2 M_k)} . $$
$k \ge 1$ için $r_k < \Delta/2$ olur, dolayısıyla $M_k \ge 2$ ve $\log(2 M_k) \le 2 \log M_k$. @thm:chn-dudley teoreminin ispatındaki gibi $\sum_{k \ge 1} r_k \sqrt{\log M_k} \le 2 \int_0^{\delta/2} \sqrt{\log N} \, d\varepsilon$. Büyük $m$ için sağ taraf en çok $8 \sqrt2 \, K \int_0^{\delta/2} \sqrt{\log N} \, d\varepsilon$ artı istediğimiz kadar küçük bir sayıdır.

*Uçlar.* $s, t \in F$ ve $d(s, t) < \delta$ olsun. O zaman $d(s_0, t_0) < 5\delta$. Her iki sıra da sayıldığında en çok $M_0^2$ tane $(s_0, t_0)$ ikilisi vardır, bu yüzden en büyük $\lvert X_{s_0} - X_{t_0} \rvert$ değerinin ortalaması en çok $2K \cdot 5 \delta \sqrt{\log M_0^2} = 10 \sqrt2 \, K \delta \sqrt{\log N(T, d, \delta)} \le 10 \sqrt2 \, K \int_0^\delta \sqrt{\log N} \, d\varepsilon$ olur. Bunu zincirler için bulunan sınırın iki katına ekleriz ve şunu elde ederiz:
$$ \mathbb{E} \max_{s, t \in F, \; d(s, t) < \delta} \lvert X_s - X_t \rvert \le 26 \sqrt2 \, K \int_0^\delta \sqrt{\log N(T, d, \varepsilon)} \, d\varepsilon , $$ {#eq:chn-modulus-finite}
burada $26 \sqrt 2 = 36.8$. @eq:chn-exponential altında $2K$ yerine $\sqrt2$ gelir ve çarpan $26$ olur.

*Versiyon.* $N(T, d, \varepsilon)$ sayıları sonludur, bu yüzden $T$'nin sayılabilir yoğun bir $D$ alt kümesi vardır. $\omega(\delta)$, $d(s, t) < \delta$ olan $s, t \in D$ üzerinden $\lvert X_s - X_t \rvert$ değerlerinin supremumu olsun. Monoton yakınsaklık (@thm:mct-monotone) gereğince $\mathbb{E} \omega(\delta)$ en çok @eq:chn-modulus-finite eşitsizliğinin sağ tarafı kadardır. İntegral sonludur, bu yüzden $\delta \to 0$ için $\mathbb{E} \omega(\delta) \to 0$. Ama $\delta$ azalırken $\omega(\delta)$ artmaz, bu yüzden limiti her yol için vardır. Bu limitin ortalaması $0$'dır ve hemen hemen kesin olarak $\omega(\delta) \to 0$. Bu olay üzerinde yol $D$ üzerinde düzgün süreklidir ve, önce aralarındaki uzaklık $0$ olan noktaları özdeşleştirirsek, @thm:cmpl-extension gereğince $T$'ye düzgün sürekli bir $\tilde X$ genişlemesi vardır. Bu olayın dışında $\tilde X = 0$ koyalım.

$t \in T$ ve $s_k \to t$ olacak şekilde $s_k \in D$ olsun. O zaman hemen hemen kesin olarak $X_{s_k} \to \tilde X_t$ ve olasılıkta $X_{s_k} \to X_t$. Bu yüzden hemen hemen kesin olarak $\tilde X_t = X_t$ olur ve $\tilde X$ bir versiyondur. Yolları sürekli olduğu için @eq:chn-modulus içindeki supremum hemen hemen kesin olarak $\omega(\delta)$'ya eşittir.
:::

## Brown hareketi

::: corollary cor:chn-brownian (Brown hareketinin modülü) {lean="none: it rests on thm:chn-continuity"}
$(B_t)$ bir Brown hareketi olsun. Öyle evrensel $c, C > 0$ sabitleri vardır ki $0 < \delta \le 1$ için
$$ c \, \sqrt{\delta \log(e/\delta)} \le \mathbb{E} \max_{s, t \in [0, 1], \; \lvert s - t \rvert \le \delta} \lvert B_s - B_t \rvert \le C \sqrt{\delta \log(e/\delta)} , $$ {#eq:chn-brownian-modulus}
ve $C = 37$ yeterince büyüktür.
:::

::: proof
*Üst sınır.* $d(s, t) = \sqrt{\lvert s - t \rvert}$ olsun. @eq:chn-line-cover gereğince $\varepsilon \le 1$ için $N([0, 1], d, \varepsilon) \le \varepsilon^{-2}$: $\varepsilon^2 > \frac12$ için sol taraf $1$'dir, $\varepsilon^2 \le \frac12$ için ise en çok $\frac{1}{2\varepsilon^2} + 1 \le \varepsilon^{-2}$ olur. $\varepsilon = \sqrt\delta \, v$ koyalım. Karekök içbükeydir ve $\int_0^1 \log(1/v) \, dv = 1$, bu yüzden
$$ \int_0^{\sqrt\delta} \sqrt{\log N} \, d\varepsilon \le \sqrt\delta \int_0^1 \sqrt{\log(1/\delta) + 2 \log(1/v)} \, dv \le \sqrt{\delta \, ( \log(1/\delta) + 2 )} \le \sqrt{2 \delta \log(e/\delta)} . $$
$26$ çarpanıyla @eq:chn-modulus gereğince, $\lvert s - t \rvert < \delta$ üzerinden supremumun ortalaması en çok $26 \sqrt2 \sqrt{\delta \log(e/\delta)}$ olur. Yollar süreklidir, bu yüzden $\lvert s - t \rvert = \delta$ olan ikililer hiçbir şeyi değiştirmez.

*Alt sınır.* $m = \lfloor 1/\delta \rfloor \ge 1$ olsun. $[(i-1)\delta, i \delta]$, $i \le m$, aralıkları üzerindeki artışlar $\sqrt\delta \, g_i$ biçimindedir; burada $g_i$ bağımsız standart Gauss değişkenleridir. @prop:sgv-gaussian-maximum gereğince öyle bir $c_1 > 0$ sabiti vardır ki $\mathbb{E} \max_{i \le m} \lvert g_i \rvert \ge c_1 \sqrt{\log(em)}$ eşitsizliği bütün $m \ge 1$ için sağlanır. $m \ge 1/(2\delta)$ ve $\log(e/\delta) \ge 1$ olduğu için $\log(em) \ge \log(e/\delta) - \log 2 \ge (1 - \log 2) \log(e/\delta)$ olur.
:::

@fig:chn-modulus bu mertebeyi bir yol için gösteriyor.

::: figure fig:chn-modulus {fig=p8-chn-modulus width=0.95 panels=2}
(a) Brown hareketinin $[0, 1]$ üzerindeki bir yolu. (b) Bu yol için $\lvert s - t \rvert \le \delta$ koşulu altındaki en büyük $\lvert B_s - B_t \rvert$ değeri (noktalar), $\delta$'ya karşı. Düz eğri $\sqrt{2 \delta \log(1/\delta)}$, kesikli eğri $\sqrt\delta$'dır. Her iki eksen de logaritmiktir.
:::

## Kosinüslerin rastgele bir toplamı

::: example ex:chn-cosines ($1/k$ katsayıları)
$g_1, g_2, \ldots$ bağımsız standart Gauss değişkenleri olsun ve $t \in [0, 2\pi]$ için şunu tanımlayalım:
$$ X_t = \sum_{k=1}^\infty \frac{g_k}{k} \cos kt . $$
Her $t$ için seri $L^2$ içinde yakınsar ve $(X_t)$ merkezlenmiş bir Gauss sürecidir. Ama hemen hemen kesin olarak $\sum \frac1k \lvert g_k \rvert = \infty$ olur, bu yüzden sürekli yollar için bir argümana ihtiyacımız var. $h = \lvert s - t \rvert$ için $\lvert \cos ks - \cos kt \rvert \le 2 \lvert \sin(kh/2) \rvert$ olur ve dolayısıyla
$$ d(s, t)^2 \le \sum_{k=1}^\infty \frac{4 \sin^2(kh/2)}{k^2} = \sum_{k=1}^\infty \frac{2 (1 - \cos kh)}{k^2} = \pi h - \frac{h^2}{2} \le \pi h . $$
Son toplam bir parabolün Fourier serisidir. Bu yüzden $N([0, 2\pi], d, \varepsilon) \le \pi^2/\varepsilon^2 + 1$ olur, entropi integrali sonludur ve sürecin sürekli yolları olan bir versiyonu vardır. @eq:chn-modulus gereğince sürecin $h$ uzaklığı üzerindeki artışları, Brown hareketindeki gibi, en çok $\sqrt{h \log(1/h)}$ mertebesindedir. @exr:chn-cosines başka katsayıları ele alır.
:::

## Kuyrukların yerine momentler {#sec:chn-p4-link link=P4}

P4 sürekliliği momentlerden ispatlar: $b > 0$ olmak üzere $\mathbb{E} \lvert X_s - X_t \rvert^p \le C \lvert s - t \rvert^{1+b}$ ise sürekli bir versiyon vardır (@thm:bmc-kolmogorov-chentsov, $\alpha = p$ ve $\beta = b$ ile). $1 + b \le p$ için bu da zincirlemedir; uzaklık $\lvert s - t \rvert^{(1+b)/p}$ olur ve $N^{1/p}$, $\sqrt{\log N}$ ifadesinin yerine geçer (@exr:chn-moments). Brown hareketi için momentler yalnızca $\frac12$'den küçük Hölder mertebelerini verir. P4 ayrıca @eq:chn-brownian-modulus için kesin sabiti de içerir: @thm:bpth-levy-modulus gereğince modülün $\sqrt{2\delta \log(1/\delta)}$ ifadesine oranı, $\delta \to 0$ için hemen hemen kesin olarak $1$'e yakınsar.

::: check chk:chn-continuity
1. @ex:chn-bad-version içindeki $(Y_t)$ sürecinin $K$ sabiti istediğimiz kadar küçüktür. @thm:chn-continuity hangi versiyonu verir?
2. $[0, 1]$ üzerinde merkezlenmiş bir süreç, $d(s, t) = \lvert s - t \rvert^{1/10}$ ile @eq:chn-exponential koşulunu sağlıyor. Sürekli bir versiyonu var mıdır?
3. Yalnızca ortalamasının $0$'a yakınsadığını biliyorsak, $\omega(\delta)$'nın limiti neden hemen hemen kesin olarak $0$'dır?
:::
