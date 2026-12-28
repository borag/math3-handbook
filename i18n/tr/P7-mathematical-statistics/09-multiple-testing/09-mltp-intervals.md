---
title: Bir seçimden sonraki aralıklar
source: content/P7-mathematical-statistics/09-multiple-testing/09-mltp-intervals.md
source_hash: "28435b62"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir rapor çoğu zaman güven aralıklarını yalnızca ilginç görünen parametreler için verir. O zaman düzey göründüğü gibi değildir (@pit:cint-selected).

## Seçim ne yapar

$X \sim N(\theta, 1)$ olsun ve $X \pm 1.96$ aralığını yalnızca $\lvert X \rvert > 1.96$ ise bildirin. Aralığın bildirildiği verildiğinde, aralık $\theta$'yı $\theta$'ya bağlı bir olasılıkla içerir:

| $\theta$ | 0 | 0.5 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- | --- |
| Olasılık | 0 | 0.596 | 0.844 | 0.951 | 0.971 | 0.970 |

$\theta = 0$ için aralığı ancak ve ancak yanlışsa bildiririz. Her aralık için, seçildiği verildiğinde, bir düzey vaat edemeyiz, ama yanlış aralıkların ortalama payını denetleyebiliriz.

::: definition def:mltp-fcr (Yanlış kapsama oranı)
Bir kural $m$ parametreden $R$ tanesini seçsin ve seçilen her biri için bir aralık versin. $W$, seçilen parametrelerden kendi aralığının dışında kalanların sayısı olsun. $E \big[ \frac{W}{\max(R, 1)} \big]$ sayısına **yanlış kapsama oranı** (false coverage rate) denir.
:::

## Seçilen parametreler için daha geniş aralıklar

$T_i$, $\theta_i$'nin kestiricisi olsun ve seçim kuralı $T_1, \ldots, T_m$'ye bağlı olsun. $0 \le a \le 1$ için $C_i(T_i; a)$, düzeyi $1 - a$ olan bir aralık olsun, yani $P(\theta_i \notin C_i(T_i; a)) \le a$ olsun. Her $i$ için ve öteki kestiricilerin sabit değerleri için, $R$ sayısı, $i$'nin seçildiği bütün $T_i$ değerleri için aynıysa kurala *basit* deriz.

::: theorem thm:mltp-fcr (Benjamini ve Yekutieli, yanlış kapsama oranı) {lean="none: not in Mathlib"}
$T_1, \ldots, T_m$ bağımsız, seçim kuralı basit ve $0 < q \le 1$ olsun. $R \ge 1$ parametre seçilirse her birine $C_i(T_i; \frac{q R}{m})$ aralığını verin. O zaman yanlış kapsama oranı en çok $q$'dur.
:::

::: proof
$i$'yi ve öteki kestiricilerin değerlerini sabitleyin. $R_i$, $i$ seçildiğinde $R$'nin aldığı değer olsun; $i$ hiçbir zaman seçilmiyorsa $R_i = 1$ olsun. $i$'nin orandaki payı şunun ortalamasıdır:
$$ \frac1R \, \mathbf{1} \Big\{ i \text{ seçilir}, \ \theta_i \notin C_i \big( T_i; \tfrac{q R}{m} \big) \Big\} \le \frac{1}{R_i} \, \mathbf{1} \Big\{ \theta_i \notin C_i \big( T_i; \tfrac{q R_i}{m} \big) \Big\} . $$
$T_i$ kestiricisi ötekilerden, dolayısıyla $R_i$'den bağımsızdır. Ötekiler verildiğinde sağ tarafın ortalaması en çok $\frac{1}{R_i} \cdot \frac{q R_i}{m} = \frac{q}{m}$'dir. $m$ parametre üzerinden toplam en çok $q$'dur.
:::

Teorem [@benjaminiyekutieli2005] makalesindendir. $\lvert T_i \rvert > 1.96$ gibi sabit bir kesim basit bir kuraldır (@fig:mltp-chosen-intervals): $i$ seçilirse $R$, ötekilerden kesim noktasını aşanların sayısının $1$ fazlasıdır. Yalnızca $T_i$'ye bağlı $p_i$ p-değerleriyle @alg:mltp-bh de @eq:mltp-leave-one gereğince basittir. “Bütün kestirimlerin ortalamasının üstündeki bütün kestirimleri seçin” kuralı $m \ge 3$ için basit değildir, çünkü $T_i$ ortalamayı kaydırır.

$p_i$, $\theta_i = 0$ hipotezinin p-değeri olsun ve $C_i(T_i; a)$, $a$ düzeyindeki testin reddetmediği değerlerin kümesi olsun (@thm:hyt-duality). @alg:mltp-bh $i$'yi seçerse $p_i \le \frac{q R}{m}$'dir ve @thm:mltp-fcr içindeki aralık $0$'ı içermez. Demek ki aralıklar testlerle uyuşur.

::: figure fig:mltp-chosen-intervals {fig=p7-mltp-chosen-intervals width=0.9 panels=2}
Standart hatası $1$ olan yirmi kestirim. $\lvert T_i \rvert > 1.96$ sabit kesimi bunların yedisini seçer (kalın renkli aralıklar). Noktalar gerçek değerlerdir; seçilen parametreler için doludur. (a) paneli $0.95$ düzeyindeki bütün aralıkları gösterir; seçilenlerden $4$ ve $9$ numaralı olanlar noktalarını ıskalar. (b) paneli seçilen aralıkları $0.9825$ düzeyiyle gösterir. Yedisi de noktasını içerir, ama $4$ ve $16$ numaralı olanlar $0$'ı içerir; bu, @alg:mltp-bh ile olamaz.
:::

::: example ex:mltp-chosen (Seçilen yedi ve sekiz parametre)
@fig:mltp-chosen-intervals içinde düzey $1 - \frac{0.05 \cdot 7}{20} = 0.9825$ ve yarı genişlik $1.960$ yerine $2.376$'dır. On beş bağımsız kestirimi olan bir çalışma, $p_i \le 0.04$ olan sekizini bildirirse düzey $1 - \frac{0.05 \cdot 8}{15} = 0.9733$'tür. Bonferroni aralıkları her seçime karşı korur (@prop:cint-bonferroni); düzeyleri $0.9967$'dir.
:::

::: check chk:mltp-intervals
1. $m$ parametrenin hepsi seçilir. @thm:mltp-fcr içindeki aralıkların düzeyi nedir?
2. Sabit bir $k$ ile “en büyük $k$ kestirimi seçin” kuralı basit midir?
3. Tabloda $\theta = 3$ için olasılık $0.95$'in üstündedir. Neden?
:::
