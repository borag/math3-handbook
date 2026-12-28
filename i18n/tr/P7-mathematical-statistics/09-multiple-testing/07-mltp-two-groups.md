---
title: İki grup ve yerel oran
source: content/P7-mathematical-statistics/09-multiple-testing/07-mltp-two-groups.md
source_hash: "d55e5dba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hipotezlerin doğruluğu da rastgele ise, listedeki tek bir sonucun yanlış olma olasılığının bir anlamı vardır.

## Model

Bir **iki grup modeli**nde (two-groups model) [@efron2001], aynı dağılımlı $m$ bağımsız $(\theta_i, T_i)$ çifti vardır. $\theta_i = 0$ ise $H_i$ hipotezi doğrudur ve bunun olasılığı $\pi_0 \in (0, 1)$'dir. $\theta_i = 0$ verildiğinde $T_i$ istatistiğinin yoğunluğu $f_0$, değilse $f_1$'dir. Demek ki $T_i$'nin yoğunluğu $f = \pi_0 f_0 + (1 - \pi_0) f_1$'dir. İstatistiği verildiğinde bir hipotezin doğru olma olasılığına **yerel yanlış keşif oranı** (local false discovery rate) denir:
$$ \ell(t) = P(\theta_i = 0 \mid T_i = t) = \frac{\pi_0 f_0(t)}{f(t)} . $$
$f(t) = 0$ olan yerde $\ell(t) = 1$ koyarız. *Kuyruk oranı* $Q(z) = P(\theta_i = 0 \mid T_i \ge z)$, $T_i \ge z$ verildiğinde $\ell(T_i)$'nin ortalamasıdır.

::: example ex:mltp-two-groups (Kenardaki oran)
$\pi_0 = 0.95$ olsun ve $f_0$ ile $f_1$, $N(0, 1)$ ve $N(3, 1)$'in yoğunlukları olsun. Kuyruk oranı $z = 2.6826$'da $0.1$'dir ve böyle bir test bir etkiyi $0.625$ olasılıkla bulur. Ama $T_i = 2.6826$ olan bir sonuç $\ell(2.6826) = 0.354$ olasılıkla yanlıştır (@fig:mltp-two-groups). Her sonuç için $\ell(T_i) \le 0.2$ istersek kesim noktası $2.944$ olur ve oradaki kuyruk oranı $0.056$'dır.
:::

::: figure fig:mltp-two-groups {fig=p7-mltp-two-groups width=1.0 panels=2}
@ex:mltp-two-groups içindeki model. (a) paneli $0.95 f_0$ ve $0.05 f_1$'i gösterir; $2.6826$'nın sağındaki boyalı alanların oranı $1$'e $9$'dur. (b) paneli $Q(z)$ kuyruk oranını (siyah) ve $\ell(z)$ yerel oranını (renkli) gösterir.
:::

## En çok etkiyi bulan kural

Bu kısımda bir kural bütün $T = (T_1, \ldots, T_m)$ istatistiklerini ve rastlantıyı kullanabilir: $H_i$'yi $\delta_i(T) \in [0, 1]$ olasılıkla reddeder. Çiftler bağımsızdır, dolayısıyla $P(\theta_i = 0 \mid T) = \ell(T_i)$'dir. Buradan şu çıkar:
$$ E V = E \sum_i \delta_i(T) \, \ell(T_i) , \qquad E(R - V) = E \sum_i \delta_i(T) \, (1 - \ell(T_i)) . $$
İkinci sayı, bulunan etkilerin ortalama sayısıdır. *Marjinal oran* $\frac{E V}{E R}$, ortalamaların bir oranıdır, $\frac{V}{R}$'nin ortalaması değildir.

::: theorem thm:mltp-local-fdr (En iyi kuralın kesimi yerel orandadır) {lean="none: not in Mathlib"}
$0 < q < \pi_0$ ve $P(\ell(T_1) < q) > 0$ olsun.

1. Öyle $c \in (q, 1]$ ve $\gamma \in [0, 1]$ vardır ki şu kural için $E R > 0$ ve $E V = q \, E R$ olur: $\delta_i$, $\ell(T_i) < c$ için $1$, $\ell(T_i) = c$ için $\gamma$ ve $\ell(T_i) > c$ için $0$'dır.
2. $E V \le q \, E R$ olan bütün kurallar arasında, bulunan etkilerin ortalama sayısı en büyük olan bu kuraldır.
:::

::: proof
*Madde 1.* $q \le a \le 1$ için $H(a) = E \big[ (\ell(T_1) - q) \, \mathbf{1}\{\ell(T_1) < a\} \big]$ olsun. Bu fonksiyon azalmayandır ve soldan süreklidir, ayrıca $H(q) < 0$'dır. $c$, $H(a) \le 0$ olan bütün $a \in [q, 1]$'lerin en küçük üst sınırı olsun. O zaman $H(c) \le 0$'dır. $a \downarrow q$ için $H(a)$ değerleri $H(q) < 0$ sayısına gider, dolayısıyla $c > q$'dur. $h = (c - q) \, P(\ell(T_1) = c)$ koyalım. O zaman $H(c) + h \ge 0$'dır: $c < 1$ için bu, $a \downarrow c$ iken $H(a) > 0$ değerlerinin limitidir, $c = 1$ için ise $E \ell(T_1) - q = \pi_0 - q > 0$'dır. Demek ki bir $\gamma \in [0, 1]$ için $H(c) + \gamma h = 0$ olur. Bu denklem, $E V - q \, E R = 0$ denkleminin $m$'ye bölünmüşüdür. Ayrıca $E R > 0$'dır, çünkü $\ell < q$'nun olasılığı pozitiftir.

*Madde 2.* Bir $\delta$ kuralı için $\psi(t) = \frac1m \sum_i E[\delta_i(T) \mid T_i = t]$ olsun. Bu, tek bir istatistik için bir testtir ve şu sağlanır:
$$ \begin{aligned} E V - q \, E R &= m \int \psi \, (\ell - q) f \, dt , \\ E(R - V) &= m \int \psi \, (1 - \ell) f \, dt . \end{aligned} $$
Demek ki, $g_0 = (1 - \ell) f$ ve $g_1 = (\ell - q) f$ ile, $\int \psi g_1 \, dt \le 0$ koşulu altında en büyük $\int \psi g_0 \, dt$'yi ararız. Tek bir koşul ve $c_1 = 0$ ile @thm:umpt-generalized teoreminin 2. maddesi gereğince, madde 1'deki kuralın bir $k \ge 0$ için $g_0 > k g_1$ olan yerde reddetmesi, $g_0 < k g_1$ olan yerde reddetmemesi yeterlidir. $k = \frac{1 - c}{c - q}$ alın. $f > 0$ olan yerde
$$ (1 - \ell)(c - q) > (1 - c)(\ell - q) \iff c \, (1 - q) > \ell \, (1 - q) \iff \ell < c , $$
olur ve aynısı $>$ yerine $<$ ile de geçerlidir. $f = 0$ olan yerde iki fonksiyon da $0$'dır.
:::

Bütün kurallara izin verildiği hâlde en iyi kural her istatistiğe tek başına bakar. $q \ge \pi_0$ ise her şeyi reddetmek koşulu sağlar ve bütün etkileri bulur. @ex:mltp-two-groups içinde $\ell$, $t$'ye göre azalır, dolayısıyla en iyi kural $T_i$'de bir kesimdir. Genel olarak böyle olmayabilir.

## Uygulamada

$f$'yi ve $\pi_0$'ı bilmeyiz. Büyük $m$ için $f$'yi, bütün istatistiklerden birlikte, histogramlarından geçen pürüzsüz bir eğriyle; $\pi_0$'ı ise @eq:mltp-share ile ya da $1$ sınırıyla kestirebiliriz. Histogramın ortası $N(0, 1)$'e uymayabilir. O zaman Bradley Efron bir *ampirik sıfır dağılımı* önerir: orta parçaya uydurulan bir dağılım $f_0$'ın yerini alır [@efron2004c]. Ama bu, birçok küçük etkiyi gizleyebilir de.

::: check chk:mltp-two-groups
1. $F_0$, $f_0$'ın dağılım fonksiyonu olmak üzere $Q(z)$'nin en az $\pi_0 \, (1 - F_0(z))$ olduğunu gösterin.
2. @ex:mltp-two-groups içinde $\ell(3)$'ü hesaplayın.
3. “$\ell(T_i) \le 0.2$ ise reddedin” kuralı için neden $E V \le 0.2 \, E R$'dir? $q = 0.2$ için en iyi kural bu mudur?
:::
