---
title: "Yenileme ödülü ve kendini yenileyen süreçler"
source: content/P4-stochastic-processes/07-renewal-theory/06-renw-reward.md
source_hash: "083e59aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lambanın yıllık maliyeti nedir? Cevap yalnızca iki ortalamaya ihtiyaç duyar: biri maliyet, biri bir döngünün uzunluğu için.

## Ödüller

::: theorem thm:renw-reward (Yenileme ödül teoremi) {lean="none: the proof needs the almost sure limit of the count divided by the time and Wald's identity for the mean part, which are not in Lean yet"}
$(X_n, Y_n)$, $n \ge 1$, bağımsız ve aynı dağılımlı çiftler olsun; burada $X_n > 0$'lar $\mu < \infty$ olan bir yenileme sürecinin boşluklarıdır ve $\mathbb{E}|Y_1| < \infty$'dur. $C_t = \sum_{n \le N_t} Y_n$, $t$ anına kadar tamamlanmış döngülerin ödülü olsun. O zaman
$$ \frac{C_t}{t} \to \frac{\mathbb{E}[Y_1]}{\mu} \quad \text{hemen hemen kesin olarak ve} \quad \frac{\mathbb{E}[C_t]}{t} \to \frac{\mathbb{E}[Y_1]}{\mu} . $$ {#eq:renw-reward}
Bu, **yenileme ödül teoremi**dir (renewal reward theorem).
:::

::: proof
*Hemen hemen kesin olarak.* $N_t \ge 1$ için $C_t / t = (C_t / N_t) \cdot (N_t / t)$ yazarız. $t \to \infty$ iken doğal sayılar üzerinden $N_t \to \infty$ olur, dolayısıyla güçlü yasa gereğince birinci çarpan $\mathbb{E}[Y_1]$'e yakınsar. İkincisi @eq:renw-rate gereğince $1/\mu$'ye yakınsar.

*Ortalamada.* $\mathcal{G}_n$, ilk $n$ çiftin $\sigma$-cebiri olsun. Ona göre $N_t + 1$, ortalaması sonlu olan bir durma zamanıdır, dolayısıyla $Y_n$'ler için Wald özdeşliği $\mathbb{E}[C_t] + \mathbb{E}[Y_{N_t + 1}] = \mathbb{E}[Y_1] \, (U(t) + 1)$ verir. @thm:renw-elementary gereğince $\mathbb{E}|Y_{N_t + 1}| / t \to 0$ olması yeter. @eq:renw-age-z içindeki gibi
$$ \mathbb{E}|Y_{N_t + 1}| = \mathbb{E}\Big[\sum_{n=0}^{N_t} z(t - S_n)\Big] , \qquad z(s) = \mathbb{E}\big[|Y_1| \, \mathbf{1}_{\{X_1 > s\}}\big] . $$
$z$ fonksiyonu azalandır, en çok $\mathbb{E}|Y_1|$'dir ve baskın yakınsaklık gereğince $0$'a yakınsar. $\varepsilon > 0$ verildiğinde, $z(b) \le \varepsilon$ olan bir $b$ seçin. $t - S_n \ge b$ olan terimler en çok $\varepsilon (1 + U(t))$ ekler. Ötekiler için $S_n \in (t - b, t]$'dir ve @eq:renw-window gereğince bunlar en çok $\mathbb{E}|Y_1| \, (2 + U(b))$ ekler. $t$'ye bölün: üst limit, her $\varepsilon > 0$ için, en çok $\varepsilon / \mu$'dür.
:::

Bir çiftin $X_n$ ve $Y_n$ değişkenleri bağımlı olabilir. $t$'yi kapsayan boşluk tipik değildir, dolayısıyla $\mathbb{E}[Y_{N_t + 1}]$ genel olarak $\mathbb{E}[Y_1]$ değildir, ama uzun vadede bu tek döngünün önemi yoktur.

::: example ex:renw-replacement (Ampulü bozulmadan değiştirmek)
Bir ampulün bozulması $5$ birime mal olur, çünkü birinin hemen gelmesi gerekir. Planlı bir değiştirme $1$ birime mal olur. Kural, her ampulü bozulduğunda ya da $c$ yaşında, hangisi önce gelirse o zaman, değiştirmektir. Bir döngünün uzunluğu $\min(X, c)$'dir ve maliyeti $X > c$ ise $1$, aksi hâlde $5$'tir. Gama ömürleri için $\mathbb{P}(X > c) = (1 + c) e^{-c}$ ve $\mathbb{E}[\min(X, c)] = 2 - (2 + c) e^{-c}$'dir, dolayısıyla bin saat başına maliyet şudur:
$$ \frac{5 - 4 (1 + c) e^{-c}}{2 - (2 + c) e^{-c}} . $$ {#eq:renw-replacement}
Planlı değiştirme olmadan, yani $c = \infty$ iken, bu $\frac52$'dir. Minimum, $c \approx 1.305$'te $2.265$'tir; bu $\%9$'luk bir tasarruftur. Üstel ömürler için planlı bir değiştirme hiçbir zaman kazandırmaz, çünkü eski bir ampul yenisi kadar iyidir (@exr:renw-replace-exponential).
:::

## Kendini yenileyen süreçler

Birçok ödül, bir kuyruğun boş olduğu süre gibi, zamanla büyür. Sıradaki kavram, yolu bağımsız ve aynı dağılımlı parçalara kesilen bir süreci kapsar.

::: definition def:renw-regenerative (Kendini yenileyen süreç)
$(Q_t)_{t \ge 0}$, değerleri ölçülebilir bir $E$ uzayında olan ve $(t, \omega) \mapsto Q_t(\omega)$ dönüşümü ölçülebilir olan bir süreç olsun.
$$ \big( X_n, \ (Q_{S_{n-1} + s})_{0 \le s < X_n} \big) , \quad n \ge 1 , $$
döngüleri bağımsız ve aynı dağılımlı olacak biçimde bir $(S_n)$ yenileme süreci varsa, bu sürece **kendini yenileyen süreç** (regenerative process) denir. $S_n$ zamanları onun *kendini yenileme zamanları*dır.
:::

::: lean def:renw-regenerative
:::

$A_t$ yaşı ve $R_t$ kalan ömrü kendini yenileyen süreçlerdir. $x$'ten başlayan ve zamanın bir basamak fonksiyonu olarak çizilen pozitif kalıcı bir zincir de öyledir: döngüler onun gezintileridir (@prop:cmc-excursions-iid).

::: proposition prop:renw-regenerative (Uzun vadeli zaman oranları) {lean="none: the proof rests on the renewal reward theorem, which is not in Lean yet"}
$(Q_t)$, $\mu < \infty$ olan kendini yenileyen bir süreç olsun ve $g : E \to \mathbb{R}$, $\mathbb{E}\big[\int_0^{X_1} |g(Q_s)| \, ds\big] < \infty$ olan ölçülebilir bir fonksiyon olsun. O zaman
$$ \frac1t \int_0^t g(Q_s) \, ds \to \frac1\mu \, \mathbb{E}\Big[ \int_0^{X_1} g(Q_s) \, ds \Big] \quad \text{hemen hemen kesin olarak} . $$ {#eq:renw-regenerative}
$g = \mathbf{1}_B$ için, $B$'de geçirilen zamanın oranı, tek bir döngüde $B$'de geçirilen ortalama sürenin $\mu$'ye oranına yakınsar.
:::

::: proof
$g \ge 0$ olsun ve $Y_n = \int_{S_{n-1}}^{S_n} g(Q_s) \, ds$ olsun. $(X_n, Y_n)$ çiftleri bağımsız ve aynı dağılımlıdır ve $\int_0^t g(Q_s) \, ds$, $C_t = Y_1 + \cdots + Y_{N_t}$ ile $C_t + Y_{N_t + 1}$ arasındadır. @thm:renw-reward gereğince $C_t / t \to \mathbb{E}[Y_1]/\mu$'dür. $Y_n$'lerin ortalamaları yakınsadığından hemen hemen kesin olarak $Y_n / n \to 0$'dır, dolayısıyla $Y_{N_t + 1}/t \to 0$'dır. Genel bir $g$ için pozitif ve negatif kısmı alın.
:::

@fig:renw-reward bir örnek gösterir. Burada $X$'in dağılımı aritmetik olabilir.

::: figure fig:renw-reward {fig=p4-renw-reward width=1.0 panels=2}
Sırayla çalışan ve dinlenen bir sunucu, yani kendini yenileyen bir süreç. (a) Sunucu çalışırken $1$ olan yol; her çalışma döneminin başında süreç kendini yeniler. Boyalı alanlar $Y_n$ ödülleridir. (b) Ortalaması $2$ olan çalışma süreleri ve ortalaması $1$ olan dinlenme süreleri için, $t$'ye kadar çalışmada geçen zamanın oranı, $\frac{2}{3}$ limitiyle.
:::

::: example ex:renw-time-averages (Limit dağılımı olmadan denetim paradoksu)
$Q_t = R_t$ ve $g(r) = r$ alın. Uzunluğu $X$ olan bir döngüde kalan ömür $X$'ten $0$'a iner ve altındaki alan $\frac12 X^2$'dir. Dolayısıyla $\mathbb{E}[X^2] < \infty$ için $\frac1t \int_0^t R_s \, ds$ ortalaması hemen hemen kesin olarak $\mathbb{E}[X^2]/(2\mu)$'ye yakınsar. Kısım 7.1'in depremleri için aynı alan verilerden okunabilir. İlki ile sonuncusu arasındaki bütün anlar üzerinden ortalaması alındığında, bir sonrakini bekleme $\sum X_n^2 / (2 \sum X_n) = 25.81$ gündür. Bu, $23.79$ günlük ortalama boşluktan uzundur.
:::

::: check chk:renw-reward
1. Bir makine, ortalaması 9 gün olan bir süre çalışır ve sonra ortalaması 1 gün olan bir süre onarılır. Zamanın hangi oranında çalışır? Burada neyin bağımsız ve aynı dağılımlı olması gerekir?
2. Lambadaki ampulün 1'den yaşlı olduğu zamanın uzun vadeli oranını bulun ve @chk:renw-age ile karşılaştırın.
3. Bir taksi, $X_n$ süresi tutan $n$ yolculuğunda $Y_n$ kazanır. Saatlik gelir $Y_n / X_n$'nin ortalaması mıdır?
:::
