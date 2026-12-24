---
title: Yazabildiğimiz Ramsey çizgeleri
source: content/D7-extremal-combinatorics/08-linear-algebra-method/06-ldim-ramsey.md
source_hash: "af7219ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Problem

Ramsey sayısı $R(t, t)$, $N$ köşeli her çizgede $t$ köşeli bir [[clique|klik]] ya da $t$ köşeli bir [[independent-set|bağımsız küme]] bulunmasını sağlayan en küçük $N$ sayısıdır. Rastgele bir çizge, her $t \ge 3$ için $R(t, t) > 2^{t/2}$ olduğunu gösterir (@thm:erdos-lower-bound). İspat böyle çizgelerin var olduğunu gösterir ama ayrıtlar için bir kural vermez. Köşesi çok olan, klikleri ve bağımsız kümeleri ise yalnızca küçük olan bir çizge yazabilir miyiz?

İlk deneme, her biri $t - 1$ köşeli olan $t - 1$ kliğin ayrık birleşimidir. Bu çizgenin $(t-1)^2$ köşesi vardır; $t$ köşeli bir kliği de $t$ köşeli bir bağımsız kümesi de yoktur. $t$'nin bir kuvvetinden fazlasını elde etmek zordur. Frankl ve Wilson'ın teoremi bunu başarır.

::: theorem thm:ldim-ramsey (Açık bir Ramsey çizgesi)
$p$ bir asal olsun. $G_p$, köşeleri $[p^3]$ kümesinin $p^2 - 1$ elemanlı alt kümeleri olan çizge olsun; burada farklı iki $A$ ve $B$ kümesi ancak ve ancak $\lvert A \cap B \rvert \equiv -1 \pmod p$ ise komşudur. O zaman $G_p$ çizgesinin $\binom{p^3}{p^2-1}$ köşesi vardır ve $G_p$'nin her kliğinin ve her bağımsız kümesinin en çok $\binom{p^3}{p-1}$ köşesi vardır.
:::

::: proof
$k = p^2 - 1$ olsun. Farklı iki $k$ elemanlı küme için kesişimin büyüklüğü $0, 1, \dots, p^2 - 2$ sayılarından biridir.

*Klikler.* Bir klikte ortaya çıkan büyüklükler $p$ modülüne göre $-1$'e denktir. 0 ile $p^2 - 2$ arasında bunlar $p - 1, 2p - 1, \dots, (p-1)p - 1$ sayılarıdır, yani $p - 1$ tanedir. Hepsi $k$'den küçüktür. $s = p - 1$ ile @thm:ldim-ray-chaudhuri-wilson gereğince bir kliğin en çok $\binom{p^3}{p-1}$ köşesi vardır.

*Bağımsız kümeler.* Bir bağımsız kümede ortaya çıkan büyüklükler $p$ modülüne göre $-1$'e denk değildir. Dolayısıyla sınıfları, $p - 1$ sınıflık bir küme olan $L = \{0, 1, \dots, p - 2\}$ içindedir. $k = p^2 - 1$ büyüklüğü $-1$'e denktir, bu yüzden sınıfı $L$'de değildir. Ayrıca $p - 1 \le k$ olur. @thm:ldim-frankl-wilson gereğince bir bağımsız kümenin en çok $\binom{p^3}{p-1}$ köşesi vardır.
:::

İki yarı, bir önceki kısmın iki teoremini kullanır. Bir klikte az sayıda büyüklük vardır, bir bağımsız kümede ise az sayıda sınıfta birçok büyüklük vardır. @fig:ldim-ramsey bu ayrımı $p = 3$ için gösterir.

::: figure fig:ldim-ramsey {fig=d7-ldim-ramsey width=1}
$p = 3$ durumu: $[27]$ içinde 8 elemanlı kümeler. Ölçek, bir kesişimin olası büyüklüklerini gösterir; 8 ise kümelerin büyüklüğüdür. 2 ve 5 büyüklükleri bir ayrıt verir. Bunlar, 8 gibi, $\equiv -1 \pmod 3$ koşulunu sağlar. Diğer altı büyüklük ayrıt vermez ve 0 ve 1 olmak üzere iki sınıfta bulunur. Böylece iki teoremin her biri $s = 2$ ile uygulanır ve her iki sınır da $\binom{27}{2} = 351$ olur.
:::

::: example ex:ldim-ramsey-three ($p = 2$ ve $p = 3$ için sayılar)
$p = 3$ için çizgenin $\binom{27}{8} = 2\,220\,075$ köşesi vardır ve hiçbir kliğin ve hiçbir bağımsız kümenin 351'den fazla köşesi yoktur. Aynı sınırı sağlayan kliklerin birleşiminin yalnızca $351^2 = 123\,201$ köşesi vardır.

$p = 2$ için köşeler $[8]$ içindeki 56 üçlüdür ve iki üçlü, tek bir ortak elemanları varsa komşudur. Sınır 8'dir. @sec:ldim-computing kısmındaki program, en büyük kliğin 7 köşesi, en büyük bağımsız kümenin 8 köşesi olduğunu bulur. Bir Fano düzleminin yedi doğrusu böyle bir kliktir. $\{1, 2, 3, 4\}$ içindeki dört üçlü ile $\{5, 6, 7, 8\}$ içindeki dört üçlü böyle bir bağımsız kümedir: iki üçlünün 2 ya da 0 ortak elemanı vardır.
:::

## Ne kadar hızlı büyür?

$t = \binom{p^3}{p-1}$ ve $N = \binom{p^3}{p^2-1}$ olsun. $1 \le b \le a$ için $(a/b)^b \le \binom{a}{b} \le (e a/b)^b$ olur. Buna göre $p \to \infty$ iken şunlar geçerlidir:

$$ \log t = (2 + o(1)) \, p \log p, \qquad \log N = (1 + o(1)) \, p^2 \log p . $$ {#eq:ldim-growth}

Birinci formülden $\log \log t = (1 + o(1)) \log p$, dolayısıyla $p = (\frac12 + o(1)) \log t / \log \log t$ elde edilir. Bunu ikinci formülde yerine koyalım:

$$ \log N = \Bigl( \tfrac14 + o(1) \Bigr) \frac{(\log t)^2}{\log \log t} . $$ {#eq:ldim-ramsey-growth}

Demek ki $N$, $t$'nin her sabit kuvvetinden daha hızlı büyür. Bu, bir kuralın verebileceği en iyi çizgenin $t^2$ ya da $t^3$ köşeli olduğu tahminini çürütür. Ama rastgele çizge yine de çok daha iyidir. Rastgele çizge için $\log N$, bir sabit çarpı $t$ gibi büyür; burada ise $\log N$ yaklaşık olarak $\log t$'nin karesi kadardır. Bilgisayar biliminden gelen daha sonraki inşalar rastgele çizgeye daha çok yaklaşır, bunları ele almıyoruz.

::: pitfall pit:ldim-explicit (Açık ne demektir)
Teorem $R(t, t)$ için yeni bir sınır değildir, çünkü rastgele çizge daha büyüğünü verir. Teoremin değeri kuraldadır. İki küme verildiğinde, komşu olup olmadıklarına çizgenin bir tablosu olmadan en çok $p^3$ adımda karar verebiliriz. $N$ köşeli bütün çizgelerin belli bir sıradaki listesi de uzun bir aramadan sonra iyi bir çizge verir, ama bu türden bir kural vermez.
:::

::: check chk:ldim-ramsey
1. $p = 5$ için kesişimin hangi büyüklükleri bir ayrıt verir ve bir kliğin kaç köşesi olmasına izin verilir?
2. @thm:ldim-ray-chaudhuri-wilson doğrudan kullanılırsa bağımsız kümeler için neden zayıf bir sınır verir?
3. $G_2$ içinde, $[7]$ üzerindeki bir Fano düzleminin yedi doğrusu bir kliktir. $[8]$ içinden sekizinci bir üçlü ekleyebilir miyiz?
:::
