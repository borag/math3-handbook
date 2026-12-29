---
title: "Tek değişkenli iki fonksiyon"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/03-otex-functions.md
source_hash: "70934bc7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:otex-extension teoreminin ispatı, iki ağırlıklı bir $\bar\partial$-denklemi çözer ve iki ağırlık da $t = -2 G_D(z_n, 0)$'ın fonksiyonlarıdır. Bu sayı pozitiftir ve $z_n = 0$ diliminde $\infty$'a gider. Bu kısımda iki fonksiyonu seçiyoruz. Bunlar, son kestirimden her çarpanı kaldıran bir özdeşlik için yapılmıştır.

## Özdeşlik

$t > 0$ için şunları alalım:
$$ s(t) = t + e^{-t} - 1 , \qquad h(t) = - \log s(t) , \qquad g(t) = h(t) + \log(1 - e^{-t}) . $$ {#eq:otex-hg}
$s(0) = 0$ ve $s'(t) = 1 - e^{-t} > 0$ olduğundan $t > 0$ için $s(t) > 0$'dır. Demek ki $g = \log(s'/s)$'dir.

::: lemma lem:otex-ode (h ve g için özdeşlik) {lean="none: not in Mathlib; the exercise at the end of the chapter proves it in Lean"}
Bütün $t > 0$ için $h' < 0$, $h'' > 0$ ve $0 < 1 - (g')^2 / h'' < 1$'dir ve şu geçerlidir:
$$ \Bigl( 1 - \frac{g'(t)^2}{h''(t)} \Bigr) \, e^{2 g(t) - h(t) + t} = 1 . $$ {#eq:otex-ode}
Ayrıca $e^{h(t) - 2 g(t)} < e^{t}$'dir.
:::

::: proof
$s'' = e^{-t}$ ve $s' = 1 - e^{-t}$ olgularını kullanıyoruz. $h = -\log s$'den $h' = -s'/s < 0$ ve şunu elde ederiz:
$$ h'' = \frac{(s')^2 - s s''}{s^2} , \qquad (s')^2 - s s'' = 1 - (1 + t) e^{-t} > 0 , $$ {#eq:otex-second}
çünkü $e^t > 1 + t$'dir. $g = \log s' - \log s$'den şunu elde ederiz:
$$ g' = \frac{s''}{s'} - \frac{s'}{s} = - \frac{(s')^2 - s s''}{s s'} = - h'' \, \frac{s}{s'} . $$
O hâlde $(g')^2 / h'' = h'' s^2 / (s')^2 = 1 - s s'' / (s')^2$'dir. Demek ki @eq:otex-ode eşitliğinin birinci çarpanı $s s'' / (s')^2$'dir. Pozitiftir ve $h'' > 0$ olduğundan 1'den küçüktür. İkinci çarpan $\frac{(s')^2}{s^2} \cdot s \cdot e^t = (s')^2 e^t / s$'dir. Çarpım $s'' e^t = 1$'dir. Son iddia $s / (s')^2 < 1 / s'' = e^t$'dir.
:::

İspat, bu çiftin nasıl bulunabileceğini gösterir. $g = \log(s'/s)$ ile özdeşlik $s'' = e^{-t}$ der. İki integral sabiti serbesttir ve @exr:otex-constants seçimimizin en iyisi olduğunu gösterir.

::: example ex:otex-values (Üç değer)
$t = 1$'de $s = e^{-1}$'dir, dolayısıyla $h(1) = 1$ ve $g(1) = 1 + \log(1 - e^{-1}) = 0.5413$'tür. $t = 4$'te değerler $h = -1.1047$ ve $g = -1.1232$'dir. $t = 10$'da $-2.19723$ ve $-2.19728$'dir. Büyük $t$ için iki fonksiyon da $-\log t$'ye yakındır ve farkları yaklaşık $e^{-t}$'dir.
:::

## Dilimin yakınındaki değişim

$t \to \infty$ için $h$ fonksiyonu hâlâ azalır ve $h''$ küçüktür. Dilimin yakınında bunun tersine ihtiyacımız var: üzerinde $h''$'nün büyük, $g$'nin sabit olduğu kısa bir aralık. Bu nedenle iki fonksiyonu da bir $T$ sayısından sonra değiştiriyoruz. İspatın $\chi$ kesme fonksiyonunu da orada seçiyoruz.

::: lemma lem:otex-tail (Kuyruk) {lean="none: not in Mathlib"}
Her $T > 0$ için şu özellikleri taşıyan $h_T, \chi_T \in C^\infty(0, \infty)$ fonksiyonları vardır. $(0, T]$ üzerinde $g_T = g$ ve $[T, \infty)$ üzerinde $g_T = g(T)$ alıyoruz.

1. $(0, T]$ üzerinde $h_T = h$'dir ve $h_T$, $[T + 1, \infty)$ üzerinde sabittir. Her yerde $h_T' \le 0$ ve $h_T'' \ge 0$'dır.
2. $t \ge T$ için $h_T(t) \le t + 2 g(T)$'dir.
3. $(0, T]$ üzerinde $\chi_T = 0$, $[T + 1, \infty)$ üzerinde $\chi_T = 1$ ve $0 \le \chi_T \le 1$'dir. $\chi_T' \ne 0$ olan her noktada $h_T'' > 0$ ve $t > T$'dir.
4. $\chi_T' = 0$ olan yerde integrali alınan fonksiyon 0 alınarak şu geçerlidir:
$$ \int_T^\infty \frac{\chi_T'(t)^2}{h_T''(t)} \, e^{2 g(T) - h_T(t)} \, dt \le 1 . $$ {#eq:otex-tail}
:::

@fig:otex-functions içinde $h_T$ fonksiyonu kısa bir aralıkta bükülür ve ondan sonra sabit kalır.

::: figure fig:otex-functions {fig=n15-otex-functions width=0.95 panels=2}
Solda: 0.5'ten 8'e kadar olan aralıkta $h$ ve $g$. Sağda: $T = 3$'ten sonraki değişim. $h_T$ fonksiyonu $T$'de $h$'den ayrılır, uzunluğu 0.4 olan bir aralıkta bükülür ve ondan sonra sabittir. $g_T$ fonksiyonu $T$'den başlayarak sabittir ve orada bir köşesi vardır.
:::

::: proof
$0 < \eta < 1$ olsun. $0 \le k \le 1$ olan, $(-\infty, T]$ üzerinde $k = 1$ ve $[T + \eta, \infty)$ üzerinde $k = 0$ olan bir $k \in C^\infty(\mathbb{R})$ seçin. $(T, T + \eta)$ üzerinde $b > 0$, başka yerde $b = 0$ ve $\int b \, dt = 1$ olan bir $b \in C^\infty(\mathbb{R})$ seçin. $\mu = \lvert h'(T) \rvert - \int_T^{T + \eta} h'' k \, dt$ alın. $h''> 0$ olduğundan integral en çok $h'(T + \eta) - h'(T)$'dir, dolayısıyla şu geçerlidir:
$$ \mu \ge \lvert h'(T + \eta) \rvert > 0 . $$ {#eq:otex-mu}
$h_T$, $h_T'' = h'' k + \mu b$ ve $(0, T]$ üzerinde $h_T = h$ olan fonksiyon olsun. $(0, T]$ üzerinde $k = 1$ ve $b = 0$ olduğundan bu mümkündür ve $h_T$ pürüzsüzdür. $t \ge T + \eta$ için $h_T'(t) = h'(T) + \int_T^{T+\eta} h'' k \, dt + \mu = 0$ elde ederiz. $h_T'$ arttığından her yerde en çok 0'dır. Bu, 1. maddedir.

*Madde 2.* $t \ge T$ için $h_T(t) \le h(T)$'dir. @lem:otex-ode lemmasının son iddiası gereğince $h(T) < T + 2 g(T) \le t + 2 g(T)$'dir.

*Madde 3 ve 4.* Şunları alalım:
$$ q = \mu \int_T^{T + \eta} b \, e^{h_T - 2 g(T)} \, dt , \qquad \chi_T(t) = \frac{\mu}{q} \int_T^t b \, e^{h_T - 2 g(T)} \, d\tau \ \text{, şunun için: } t \ge T , $$
ve $(0, T]$ üzerinde $\chi_T = 0$ olsun. Bu fonksiyon pürüzsüzdür ve $(T, T + \eta)$ üzerinde $h_T'' \ge \mu b > 0$ olduğundan 3. madde geçerlidir. @eq:otex-tail içinde integrali alınan fonksiyon şunu sağlar:
$$ \frac{\mu^2 b^2}{q^2 \, h_T''} \, e^{2 (h_T - 2 g(T))} \, e^{2 g(T) - h_T} \le \frac{\mu b}{q^2} \, e^{h_T - 2 g(T)} , $$
ve integrali en çok $1/q$'dur. Demek ki $q \ge 1$ olması gerekir.

*q'nun büyüklüğü.* $[T, T + \eta]$ üzerinde $h_T(t) \ge h(T) - \eta \lvert h'(T) \rvert$'dir, çünkü orada $\lvert h_T' \rvert \le \lvert h'(T) \rvert$'dir. @eq:otex-mu ile şunu elde ederiz:
$$ q \ge \lvert h'(T + \eta) \rvert \, e^{- \eta \lvert h'(T) \rvert} \, e^{h(T) - 2 g(T)} . $$
$\eta \to 0$ için sağ taraf $\lvert h'(T) \rvert \, e^{h(T) - 2 g(T)}$'ye yaklaşır. $T$'de bu, $\frac{s'}{s} \cdot \frac1s \cdot \frac{s^2}{(s')^2} = \frac{1}{s'(T)} = \frac{1}{1 - e^{-T}} > 1$'dir. Demek ki küçük $\eta$ için $q \ge 1$'dir.
:::

Büyük $T$ için $1/s'(T)$ sayısı 1'e yakındır. Demek ki @eq:otex-tail içindeki 1 üst sınırı neredeyse hiçbir şey kaybettirmez ve teoremin sabitinin keskin çıkmasının nedeni budur. $\chi_T$'nin seçimi neredeyse en iyi seçimdir. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ 1 = \Bigl( \int \chi' \, dt \Bigr)^2 \le \int \frac{(\chi')^2}{h''} \, e^{2 g(T) - h} \, dt \cdot \int h'' \, e^{h - 2 g(T)} \, dt , $$
ve $\chi'$, $h'' e^{h - 2 g(T)}$ ile orantılıysa eşitlik vardır. Küçük $\eta$ için $\mu b$ terimi, $h_T''$'nün $(T, T + \eta)$ üzerindeki integralinin neredeyse tamamını taşır ve bizim $\chi_T$'miz bu terimle yapılmıştır.

::: check chk:otex-functions
1. $t = 2$'de $h$ ve $g$'yi dört ondalık basamakla hesaplayın.
2. $t \to 0$ için $h(t)$ ve $s'(t)$'nin limitleri nedir? $t \ge t_0 > 0$ olan ispatta $h$'nin $t = 0$ yakınındaki kesin biçimi neden bir sorun değildir?
3. $\int_T^\infty e^{-h_T(t)} \, dt = \infty$ olduğunu gösterin. Aynısı $h$ için de doğru mudur?
:::
