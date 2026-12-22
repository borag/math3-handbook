---
title: "Alıştırmalar"
source: content/D5-coding-theory/01-codes-channel/exercises.md
source_hash: "ce6c4ad1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:chan-distances-five {level=1}
$C = \{10110, 01101, 11000, 00011\}$ olsun. Altı uzaklığı, ağırlıkları, $d(C)$'yi, oranı ve göreli uzaklığı hesaplayın. $C$ kaç hatayı düzeltir? @ex:chan-no-six örneğindeki sayımın bir $(5, 5, 3)$ kodunu dışlamadığını gösterin; oysa `MaxCode` araması böyle bir kod bulmaz.
:::

::: exercise exr:chan-ball-small {level=1}
$\{0, 1\}^7$ içinde $B(0000000, 1)$'in 8 kelimesini ve $\{0, 1, 2\}^4$ içinde $B(0000, 1)$'in 9 kelimesini listeleyin. $V_2(7, 1) = 8$, $V_3(4, 1) = 9$ ve $V_2(10, 2) = 56$ olduğunu @eq:chan-ball-volume ile kontrol edin. $2^4 \cdot V_2(7, 1) = 2^7$ ve $3^2 \cdot V_3(4, 1) = 3^4$ olduğunu gösterin.
:::

::: exercise exr:chan-six {level=1}
Bir kodun en küçük uzaklığı 6'dır. Bu kod kaç hatayı saptar ve en yakın kod kelimesine çözme kaç hatayı düzeltir? Çözücü, $y$'ye uzaklığı en çok 2 olan bir kod kelimesi varsa onu döndürür, yoksa bir hata bildirir. Çözücünün en çok 2 hatayı düzelttiğini ve 3 hatanın her örüntüsünü bildirdiğini gösterin.
:::

::: exercise exr:chan-entropy-values {level=1}
$h(0.01)$, $h(0.1)$ ve $h(0.25)$ değerlerini ve $p = 0.01$ ile $0.1$ için $1 - h(p)$ sayılarını üç basamağa kadar hesaplayın. $h(x) = h(1 - x)$ olduğunu ispatlayın. $1 - h(p) = 1/2$ olan $p < 1/2$ sayısını iki basamağa kadar bulun.
:::

::: exercise exr:chan-metric-equality {level=2}
$A$ herhangi bir alfabe ve $x, y, z \in A^n$ olsun. $d(x, z) = d(x, y) + d(y, z)$ eşitliğinin ancak ve ancak her $i$ için $y_i \in \{x_i, z_i\}$ ise sağlandığını ispatlayın. Buradan, tam olarak $2^{d(x, z)}$ tane $y$ kelimesinin eşitlik verdiği sonucunu çıkarın. $A = \{0, 1\}$ için bu sayımı $Q_n$ küpündeki en kısa yollarla açıklayın.
:::

::: exercise exr:chan-ml-qary {level=2}
Hata olasılığı $p$ olan $q$'lu simetrik kanal her harfi, ötekilerden bağımsız olarak, $1 - p$ olasılıkla korur ve onun yerine öteki $q - 1$ harfin her birini $p/(q - 1)$ olasılıkla koyar. $\mathbb{P}(y \mid x)$'i $d(x, y)$ cinsinden bulun. $0 < p < 1 - 1/q$ olduğunda en çok olabilirlikle çözmenin en yakın kod kelimesine çözme olduğunu ispatlayın. $p = 1 - 1/q$ olduğunda kanal ne yapar?
:::

::: exercise exr:chan-correct-sharp {level=2}
$C$, en küçük uzaklığı $d$ olan bir kod olsun ve $c, c' \in C$, $d(c, c') = d$ olan kod kelimeleri olsun. $C$'nin $d$ hatayı saptamadığını gösterin. $2t \ge d$ için, $d(y, c) \le t$ olan ve $c$'nin $y$'ye en yakın tek kod kelimesi olmadığı bir $y$ bulun. Demek ki @thm:chan-correct-detect keskindir.
:::

::: exercise exr:chan-hamming-fail {level=2}
Hamming kodunun $1 - (1 - p)^7 - 7p(1 - p)^6$ başarısızlık olasılığını $p = 0.01$ ve $p = 0.001$ için hesaplayın. $p \to 0$ iken bunun $21 p^2 + O(p^3)$ olduğunu gösterin, 21 sayısını açıklayın ve sonucu, kodsuz 4 bit için $1 - (1 - p)^4$ ile karşılaştırın.
:::

::: exercise exr:chan-weight-parity {level=2}
$x, y \in \mathbb{F}_2^n$ için $x \wedge y$, tam olarak hem $x$'te hem $y$'de 1 bulunan yerlerde 1 içeren kelime olsun. $\operatorname{wt}(x + y) = \operatorname{wt}(x) + \operatorname{wt}(y) - 2 \operatorname{wt}(x \wedge y)$ olduğunu ispatlayın. Buradan, bütün ağırlıkları çift sayı olan bir ikili kodun bütün uzaklıklarının çift sayı olduğu sonucunu çıkarın. Hamming kodunun her kelimesine, ağırlığını çift sayı yapan bir bit ekleyin ve sonucun bir $(8, 16, 4)$ kodu olduğunu gösterin.
:::

::: exercise exr:chan-repetition-bound {level=2}
$p = 0.1$ için uzunluğu 5 olan tekrar kodunun $P_5$ başarısızlık olasılığını hesaplayın ve onu @prop:chan-repetition önermesinin sınırıyla karşılaştırın. Bir bilgisayarla, $P_n < 10^{-6}$ olan en küçük $n$ tek sayısını bulun. Bu kodun oranı kaçtır?
:::

::: exercise exr:chan-compute-bsc {level=2 compute=true}
`examples/D5/channel` içindeki `Simulate` ile, 4 bitlik $10^5$ rastgele veri kelimesini (tohum 1), $p = 0.05$ olan ikili simetrik kanaldan tekrar koduyla ve Hamming koduyla gönderin. Başarısızlık sayılarını @sec:chan-channel kısmındaki formüllerle, standart sapma cinsinden karşılaştırın. Bunu $p = 0.01$ ve $p = 0.2$ için tekrarlayın. Hamming düzeninin daha seyrek başarısız olduğu bir $p < 1/2$ var mıdır?
:::

::: exercise exr:chan-lean-triangle {level=2 lean=true}
Mathlib ile Lean 4'te, `Fin n → ZMod 2` üzerindeki Hamming uzaklığının simetrik olduğunu ve üçgen eşitsizliğini sağladığını `hammingDist_comm` ve `hammingDist_triangle` ile ispatlayın. Bu uzaklığın, farkın ağırlığı olduğunu ispatlayın (`hammingDist_eq_hammingNorm`) ve uzunluğu 5 olan iki kelime arasındaki bir uzaklığı `decide` ile hesaplayın.
:::

::: exercise exr:chan-ball-entropy-limit {level=3}
$q \ge 2$ ve $0 \le x \le 1 - 1/q$ olsun. Şunu ispatlayın:
$$ \lim_{n \to \infty} \frac{1}{n} \log_q V_q(n, \lfloor xn \rfloor) = h_q(x) . $$
Ayrıca $1 - 1/q < x \le 1$ için limitin 1 olduğunu gösterin.
:::

::: exercise exr:chan-shannon-bec {level=3}
$0 \le p < 1$ ve $0 < R < 1 - p$ olsun. @thm:chan-shannon-bsc teoreminin, silinti olasılığı $p$ olan ikili silinti kanalı için biçimini ispatlayın. Yeterince büyük her $n$ için, uzunluğu $n$ olan, $2^{\lceil Rn \rceil}$ kod kelimeli ve her kod kelimesi için $\varepsilon$'dan küçük bir olasılıkla başarısız olan bir kod bulun. Ulaşan bitlerde $y$ ile uyuşan tek kod kelimesini döndüren çözücüyü kullanın.
:::

::: exercise exr:chan-bec-linear {level=3}
$H$, $\mathbb{F}_2$ üzerinde bir $r \times n$ matris olsun ve $C$, A1'in Hamming kodunda olduğu gibi, onun sıfır uzayı olsun. İkili silinti kanalından bir $c$ kod kelimesi gönderilir ve bir $E$ kümesinin konumları silinir. $E$'nin dışında $y$ ile uyuşan kod kelimelerinin, $i \in E$ olmak üzere $c_i$ bilinmeyenlerinde doğrusal bir sistemi çözdüğünü ve bu sistemin ancak ve ancak $H$'nin $E$'deki sütunları doğrusal bağımsızsa tek bir çözümü olduğunu gösterin. Hamming kodu için her 2 silintinin düzeltildiğini gösterin; düzeltilmeyen 3 silintilik bir küme ve düzeltilen 3 silintilik bir küme bulun.
:::

::: exercise exr:chan-shannon-words {level=4 source=shannon1948}
Shannon [@shannon1948], saniyede $H$ bitlik bir kaynağın, kapasitesi saniyede $C \ge H$ bit olan bir kanaldan, istenildiği kadar küçük bir hata sıklığıyla gönderilebileceğini söyler. Onun örneği saniyede 1000 bit gönderir ve 100 bitten 1'i yanlış ulaşır.

1. Shannon, kanalın saniyede 81 bit kaybettiğini ve 919 bit taşıdığını bulur. Bu sayıları $h$'den elde edin.
2. Onun hata sıklığı iletiler üzerinden bir ortalamadır. $2^{k+1}$ kod kelimesi olan ve ortalama başarısızlığı $\varepsilon/2$'den küçük olan bir kodun, her biri $\varepsilon$'dan küçük bir olasılıkla başarısız olan $2^k$ kod kelimesi içerdiğini gösterin. Demek ki ortalamalı biçim ile @thm:chan-shannon-bsc aynı oranları verir.
3. Uzun gecikmelere izin verilirse, saniyede 900 bitlik bir kaynağın bu kanaldan $10^{-9}$'dan küçük bir hata sıklığıyla nasıl gönderileceğini @thm:chan-shannon-bsc ile açıklayın.
:::
