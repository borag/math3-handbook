---
title: "Silmenin sınırları"
source: content/D4-probabilistic-method/02-alterations/07-altr-limits.md
source_hash: "9ed35383"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$R(3, k)$ Ramsey sayısı, $n$ köşeli her çizgenin bir üçgeni ya da $k$ köşeli bir bağımsız kümesi olmasını sağlayan en küçük $n$'dir. $p$'si küçük olan rastgele bir çizgede az üçgen vardır ve silme yöntemi onları yok eder. Her büyük bağımsız kümeden de bir köşe çıkarabiliriz, ama böyle kümeler seyrek değilse bunun bedeli çok yüksektir. Bu yüzden $p$, üçgenler için küçük, bağımsız kümeler için büyük olmalıdır.

::: proposition prop:altr-r3k ($R(3, k)$ için silme) {lean="none: an asymptotic random construction; the proof is long"}
Her $k \ge 11$ için
$$ R(3, k) > \frac{1}{300} \left( \frac{k}{\ln k} \right)^{3/2} . $$
:::

::: proof
*Her $n$ için bir çizge.* $n \ge 3$, $p = n^{-2/3}$ ve $k(n) = \lceil 4 n^{2/3} \ln n \rceil + 1$ olsun. $G(n, p)$'yi alın. $T$ üçgenlerin, $J$ ise $k(n)$ köşeli bağımsız kümelerin sayısı olsun. Beklenen değerin doğrusallığı gereğince
$$ \mathbb{E}[T] = \binom{n}{3} p^3 \le \frac{n^3 p^3}{6} = \frac{n}{6} . $$
$a = k(n)$ yazın. $a$ köşeli bir küme $(1 - p)^{\binom{a}{2}}$ olasılıkla bağımsızdır ve $\binom{n}{a} \le n^a$'dır, bu yüzden $1 - p \le e^{-p}$ ile
$$ \mathbb{E}[J] \le \left( n \, e^{-p (a - 1)/2} \right)^a . $$
$a - 1 \ge 4 n^{2/3} \ln n$ olduğundan $p (a - 1)/2 \ge 2 \ln n$ olur ve taban en çok $1/n$'dir. Demek ki $\mathbb{E}[J] \le n^{-a} \le 1/3$. Her üçgenden ve her bağımsız $a$-kümeden bir köşe çıkarın. Kalan çizgede üçgen yoktur, $a$ köşeli bağımsız küme yoktur ve en az $n - T - J$ köşe vardır. $n - T - J$'nin beklenen değeri en az $n - n/6 - 1/3$'tür ve bu $n/2$'den büyüktür. Demek ki çizgenin $n/2$'den çok köşesinin kaldığı bir sonuç vardır ve $R(3, k(n)) > n/2$ olur.

*$n$'den $k$'ye.* $k \ge 11$ olsun. $k(3) = 11$ olduğundan $k(n) \le k$ olan bir en büyük $n \ge 3$ vardır. O zaman $R(3, k) \ge R(3, k(n)) > n/2$. $k(n) > n^{2/3}$ olduğundan $n < k^{3/2}$ ve $n + 1 \le 2n \le k^2$ olur. $k(n + 1) > k$ olduğundan
$$ k - 2 < 4 (n + 1)^{2/3} \ln(n + 1) \le 4 \cdot 2^{2/3} n^{2/3} \cdot 2 \ln k < 13 \, n^{2/3} \ln k . $$
$k \ge 11$ için $k - 2 > k/2$'dir, dolayısıyla $n^{2/3} > k / (26 \ln k)$. Demek ki
$$ R(3, k) > \frac{n}{2} > \frac{1}{2 \cdot 26^{3/2}} \left( \frac{k}{\ln k} \right)^{3/2} > \frac{1}{300} \left( \frac{k}{\ln k} \right)^{3/2} . $$
:::

$3/2$ üssü ispattaki dengeden gelir. Üçgenler $p \le c \, n^{-2/3}$ olmasını zorunlu kılar, o zaman da bağımsız kümeler $k \ge c' \, n^{2/3} \ln n$ olmasını zorunlu kılar.

## Daha iyi sınırlar

Gerçek değer daha büyüktür. Bölüm 5'in yerel lemması, J. Spencer'ın gösterdiği gibi, $R(3, k) \ge c (k / \ln k)^2$ verir [@spencer1977]. J. H. Kim, doğru $k^2 / \ln k$ mertebesini 1995'te, birçok küçük adımı olan rastgele bir süreçle buldu. Üçgensiz süreç rastgele ayrıtları birer birer ekler ve hiçbir zaman bir üçgen kapatmaz. T. Bohman aynı mertebeyi ispatlamak için bunu kullandı [@bohman2009] ve sonraki çalışmalar sabiti iyileştirdi. $R(3, k) \le (1 + o(1)) k^2 / \ln k$ üst sınırı J. B. Shearer'a aittir. Demek ki silme yöntemi burada yanlış üssü verir. Bunun nedeni, her kötü olayı tek başına onarması ve hepsinin bedelini ödemesidir; oysa kötü olayların çoğu birbirinden uzaktır. Yerel lemma bu bağımsızlığı kullanır.

## Bölümün ele almadıkları

Silme yönteminin daha birçok kullanımı vardır. Hiperçizgelerin Turán sayıları ve iki parçalı çizgelerin ekstremal sayıları için alt sınırlar verir; ayrıca hiçbir üç noktası aritmetik dizi oluşturmayan kümeler verir. Rödl'ün kemirme yöntemi (nibble), birçok turun her birinde nesnenin küçük bir rastgele parçasını seçer ve çatışmaları siler; hiperçizgelerde neredeyse mükemmel eşlemeler bulur. Alon ve Spencer'ın kitabında [@alon2016, Bölüm 3] daha çok örnek vardır; Molloy ve Reed'in kitabı [@molloy2002] kemirme yöntemini çizge boyamaları için kullanır.

::: check chk:altr-limits
1. @prop:altr-r3k önermesinin ispatı $p (a - 1)/2 \ge 2 \ln n$ eşitsizliğini nerede kullanıyor?
2. Kalan çizgenin bir bağımsız kümesi neden rastgele çizgenin de bir bağımsız kümesidir?
3. $k = 1000$ için $(k / \ln k)^{3/2}$ ile $(k / \ln k)^2$'yi karşılaştırın.
:::
