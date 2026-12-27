---
title: Tek terimlilerin çoğu ortadadır
source: content/T8-diophantine-approximation/08-roth/03-drot-counting.md
source_hash: "9bc70d7e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yardımcı polinom için, küçük ağırlıklı olup sıfır olması gereken her Taylor katsayısı bir doğrusal koşuldur. Bu yüzden $B = \{I \in \mathbb{Z}^m : 0 \leq i_h \leq d_h \text{ her } h \text{ için}\}$ kutusunun kaç $I$ noktasının küçük bir $i_1/d_1 + \dots + i_m/d_m$ ağırlığına sahip olduğunu bilmemiz gerekir. Kutunun $N = (d_1 + 1)\cdots(d_m + 1)$ noktası vardır. Ağırlık $0$ ile $m$ arasında değişir ve $I \mapsto (d_1 - i_1, \dots, d_m - i_m)$ dönüşümü $w$ ağırlığını $m - w$ yapar. Dolayısıyla ortalama ağırlık $\frac m2$'dir.

## Lemma

::: lemma lem:drot-counting (Sayma lemması) {lean="none: Mathlib has Hoeffding's inequality for sums of independent variables, but not this count"}
$d_1, \dots, d_m$ pozitif tam sayılar ve $\varepsilon \geq 0$ olsun. Şu eşitsizliği sağlayan $I \in B$ noktalarının sayısı
$$ \frac{i_1}{d_1} + \dots + \frac{i_m}{d_m} \leq \frac m2 - \varepsilon m $$ {#eq:drot-small-weight}
en çok $e^{-2\varepsilon^2m}N$'dir.
:::

::: proof
$t \geq 0$ olsun ve $I$'nın ağırlığını $w(I)$ ile gösterelim. @eq:drot-small-weight eşitsizliğini sağlayan her nokta için $t(\frac m2 - \varepsilon m - w(I)) \geq 0$ olur, dolayısıyla bu nokta şu toplama en az $1$ katkı yapar:
$$ S = \sum_{I\in B}e^{t(m/2 - \varepsilon m - w(I))} = e^{-t\varepsilon m}\prod_{h=1}^m\,\sum_{i=0}^{d_h}e^{t(1/2 - i/d_h)} , $$ {#eq:drot-moment}
diğer her nokta da pozitif bir sayı katkısı yapar. Demek ki bu noktaların sayısı en çok $S$'dir. Kutu üzerindeki toplam bir çarpıma ayrılır, çünkü $B$, $\{0, \dots, d_h\}$ kümelerinin çarpımıdır ve bir toplamın üsteli bir çarpımdır.

$h$'yi sabit tutalım ve $d = d_h$ olsun. $i = 0, \dots, d$ için $y_i = \frac12 - \frac id$ sayıları $[-\frac12, \frac12]$ aralığındadır ve $y_{d-i} = -y_i$ olur. Bu yüzden üstellerinin toplamı şudur:
$$ \sum_{i=0}^de^{ty_i} = \sum_{i=0}^d\cosh(ty_i) \leq (d + 1)\cosh\frac t2 \leq (d + 1)\,e^{t^2/8} . $$
Birinci eşitsizlik doğrudur, çünkü $\cosh$ çift fonksiyondur ve $[0, \infty)$ üzerinde artar. İkincisi kuvvet serilerini terim terim karşılaştırır: $\cosh u = \sum_k u^{2k}/(2k)!$ ve $e^{u^2/2} = \sum_k u^{2k}/(2^kk!)$, ayrıca $(2k)! \geq 2^kk!$.

Böylece $S \leq e^{-t\varepsilon m + mt^2/8}N$ olur. $-t\varepsilon m + mt^2/8$ üssü en küçük değerini $t = 4\varepsilon$ noktasında alır ve orada $-2\varepsilon^2m$'ye eşittir.
:::

Bu ispat *üstel moment yöntemi*dir ve tek koordinat için elde edilen sınır, ortalaması etrafında simetrik olan sınırlı bir değişken için Hoeffding lemmasıdır [@hoeffding1963]. Olasılık diliyle, $B$'nin bir $I$ noktasını, $N$ noktanın hepsi eşit olasılıklı olacak şekilde rastgele çekeriz. O zaman $i_1, \dots, i_m$ koordinatları bağımsızdır, çünkü sonlu bir çarpım kümesi üzerindeki düzgün ölçü, çarpanlar üzerindeki düzgün ölçülerin çarpımıdır. @eq:drot-moment içindeki çarpanlara ayrılma budur ve lemma, Hoeffding eşitsizliğinin bir özel durumudur.

Sınır $d_h$ sayılarına bağlı değildir. Kısım 8.7'deki ispatın buna ihtiyacı vardır, çünkü o ispat önce $m$'yi, en son da dereceleri sabitler.

## Bütün dereceler on iken sayım

::: example ex:drot-count-ten (Her koordinatta on)
Bütün $d_h = 10$ ve $\varepsilon = \frac1{10}$ olsun. O zaman @eq:drot-small-weight eşitsizliği $i_1 + \dots + i_m \leq 4m$ der. $m = 2$ için bunlar $1 + 2 + \dots + 9 = 45$ noktadır. Diğer durumları bir program sayar.

| $m$ | $\sum i_h \leq 4m$ olan noktalar | $N = 11^m$ | oran | $e^{-2\varepsilon^2m}$ |
| --- | --- | --- | --- | --- |
| $2$ | $45$ | $121$ | $0.3719$ | $0.9608$ |
| $4$ | $4341$ | $14\,641$ | $0.2965$ | $0.9231$ |
| $8$ | $43\,792\,749$ | $214\,358\,881$ | $0.2043$ | $0.8521$ |
:::

Sınır, sayımdan uzaktır: $m = 40$ ve $\varepsilon = \frac1{10}$ için oran $0.024$, sınır ise $0.449$'dur. @fig:drot-counting her ikisini gösterir.

::: figure fig:drot-counting {fig=t8-drot-counting width=0.9}
$\{0, \dots, 10\}^m$ kutusunun noktaları içinde $i_1 + \dots + i_m \leq 4m$ koşulunu sağlayanların oranı, $m = 1, \dots, 40$ için, logaritmik ölçekte. Düz eğri, @lem:drot-counting ile verilen $e^{-m/50}$ sınırıdır; burada $\varepsilon = \frac1{10}$ alınmıştır. Kesikli eğri, Chebyshev eşitsizliğinden gelen $10/m$ sınırıdır.
:::

$i_h/d_h$ değişkeninin varyansı $\frac{d_h + 2}{12d_h}$'dir, bu da $\frac1{10}$ eder ($d_h = 10$ için). Chebyshev eşitsizliği oranı $\frac{m/10}{(m/10)^2} = \frac{10}m$ ile sınırlar. Bu, $13 \leq m \leq 127$ için Hoeffding sınırından daha iyidir ama yalnızca $\frac1m$ gibi azalır (@exr:drot-chebyshev).

## Bir ve iki değişken neden yetmez

Küçük ağırlıklı her nokta, katsayıları $\mathbb{Q}(\alpha)$ içinde olan bir koşul verir; bu da rasyonel katsayılı $n$ koşul demektir. Koşul sayısının en çok $\frac N2$, bilinmeyen sayısının $N$ olması için oranın en çok $\frac1{2n}$ olması gerekir. $m = 1$ için oran yaklaşık $\frac12 - \varepsilon$, $m = 2$ için ise yaklaşık $\frac{(1 - 2\varepsilon)^2}2$'dir. $n \geq 2$ ve küçük $\varepsilon$ için her ikisi de $\frac1{2n}$'nin üstündedir. İki değişkenle $(\frac12 - \varepsilon)m$ indeksinden vazgeçip daha küçük bir indeks almak gerekir ve bu, Dyson'ın $\sqrt{2n}$ üssünü verir (@eq:dsie-dyson-count). Çok sayıda değişkenle oran, sabit tutulan her $\varepsilon > 0$ için $0$'a gider.

::: check chk:drot-counting
1. $\{0, \dots, 4\}^2$ kümesinin $i_1 + i_2 \leq 3$ koşulunu sağlayan noktalarını sayın ve sonucu, $d_h = 4$, $m = 2$ ve doğru $\varepsilon$ için @lem:drot-counting ile verilen sınırla karşılaştırın.
2. Hangi $m$ için $e^{-2\varepsilon^2m} \leq \frac16$ olur ($\varepsilon = \frac1{10}$ alın)?
3. İspat, $y_{d-i} = -y_i$ olduğunu nerede kullanır?
:::
