---
title: Bonferroni eşitsizlikleri
source: content/D1-discrete-mathematics/05-inclusion-exclusion/06-bonferroni.md
source_hash: "067e3a72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:inclusion-exclusion teoremindeki toplamın $2^n$ terimi vardır. Yirmi özellik için bu, sayılacak bir milyondan çok kesişim demektir ve çoğu zaman bunların çoğunu saymak zordur. Bu kısım, toplamın erken kesilip yine de yararlı bir cevap verebileceğini gösterir: her kısmi toplam bir üst ya da bir alt sınırdır ve hangisi olduğunu işaretler söyler.

## Kısmi toplamlar

Kısım 2'deki gösterimi koruyun ve @eq:ie-general içindeki terimleri $J$'nin eleman sayısına göre gruplayın. $0 \le j \le n$ için şunu tanımlayalım:
$$ S_j = \sum_{J \subseteq [n], \; \lvert J \rvert = j} \lvert A_J \rvert , $$
Böylece $S_0 = \lvert U \rvert$, $S_1 = \lvert A_1 \rvert + \dots + \lvert A_n \rvert$ olur ve $S_2$, ikili kesişimlerin eleman sayılarının toplamıdır. $N_0$, özelliklerin hiçbirine sahip olmayan elemanların sayısı olsun. O zaman @thm:inclusion-exclusion şöyle okunur:
$$ N_0 = S_0 - S_1 + S_2 - \dots + (-1)^n S_n . $$
$(-1)^t S_t$ teriminden sonra durursak ne olur? Cevap, binom katsayıları için tek bir özdeşliğe dayanır.

::: lemma lem:ie-partial-binomial (Kısmi alterne toplamlar)
$m \ge 1$ ve $t \ge 0$ tam sayılar olsun. O zaman
$$ \sum_{j=0}^{t} (-1)^j \binom{m}{j} = (-1)^t \binom{m - 1}{t} . $$
:::

::: proof
$t$ üzerinden tümevarım uygulayın. $t = 0$ için iki taraf da 1'dir. Özdeşliğin $t$ için geçerli olduğunu varsayın. Pascal kuralı $\binom{m}{t+1} = \binom{m-1}{t+1} + \binom{m-1}{t}$ eşitliğini verir, bu yüzden şu olur:
$$ \sum_{j=0}^{t+1} (-1)^j \binom{m}{j} = (-1)^t \binom{m-1}{t} + (-1)^{t+1} \binom{m-1}{t+1} + (-1)^{t+1} \binom{m-1}{t} = (-1)^{t+1} \binom{m-1}{t+1} . $$
$t \ge m$ için sağ taraf, $(1-1)^m$ tam toplamının olması gerektiği gibi, 0'dır.
:::

::: lean lem:ie-partial-binomial
:::

::: theorem thm:bonferroni (Bonferroni eşitsizlikleri)
$A_1, \dots, A_n$, sonlu bir $U$ kümesinin alt kümeleri ve $0 \le t \le n$ olsun. O zaman
$$ N_0 \le \sum_{j=0}^{t} (-1)^j S_j \quad \text{$t$ çiftse,} \qquad N_0 \ge \sum_{j=0}^{t} (-1)^j S_j \quad \text{$t$ tekse.} $$
:::

::: proof
@thm:inclusion-exclusion teoreminin ispatındaki gibi, kısmi toplamın her $x$ elemanını kaç kez saydığını sayın. $m$, $x$'in özelliklerinin sayısı olsun. O zaman $x$, $\lvert J \rvert = j$ olan $A_J$ kümelerinin $\binom{m}{j}$ tanesinde bulunur, dolayısıyla kısmi toplama $\sum_{j=0}^{t} (-1)^j \binom{m}{j}$ katkı yapar. $m = 0$ ise bu değer 1'dir, yani $x$'in $N_0$'a katkısıyla aynıdır. $m \ge 1$ ise @lem:ie-partial-binomial gereğince değer $(-1)^t \binom{m-1}{t}$ olur, oysa $x$, $N_0$'a 0 ekler. Böylece şu olur:
$$ \sum_{j=0}^{t} (-1)^j S_j - N_0 = (-1)^t \sum_{x \,:\, m(x) \ge 1} \binom{m(x) - 1}{t} , $$
burada $m(x)$, $x$'in özelliklerinin sayısıdır. Sağdaki toplam 0'dan küçük değildir, bu yüzden fark ya $(-1)^t$ ile aynı işaretlidir ya da 0'dır.
:::

::: lean thm:bonferroni
:::

İspat eşitsizliklerden fazlasını, hatanın kendisini verir. $m \le t$ için $\binom{m-1}{t} = 0$ olduğundan, $t$'den fazla özelliğe sahip eleman azsa hata küçüktür.

## Örnekler

$t = 1$ için teorem $N_0 \ge \lvert U \rvert - \sum_i \lvert A_i \rvert$ olduğunu söyler. Birleşim biçiminde bu, birleşim sınırıdır:
$$ \lvert A_1 \cup \dots \cup A_n \rvert \le \lvert A_1 \rvert + \dots + \lvert A_n \rvert , $$
Bir birleşimi saymak zor olduğunda denenecek ilk tahmin budur; P1 onu olasılıklar biçiminde kullanır. $t = 2$ için teorem birleşime bir alt sınır verir: $\lvert A_1 \cup \dots \cup A_n \rvert \ge S_1 - S_2$.

::: example ex:ie-bonferroni-primes (2, 3, 5, 7'nin hiçbiri)
$[1000]$ içinde 2, 3, 5 ve 7'nin hiçbirine bölünmeyen sayıları sayın. Dört asal şunları verir:
$$ S_0 = 1000, \quad S_1 = 500 + 333 + 200 + 142 = 1175, \quad S_2 = 166 + 100 + 71 + 66 + 47 + 28 = 478 , $$
$$ S_3 = 33 + 23 + 14 + 9 = 79, \quad S_4 = 4 . $$
Kısmi toplamlar $1000$, $-175$, $303$, $224$ ve $228$ olur; sonuncusu kesin sayıdır. Bunları @fig:ie-bonferroni içindeki resim gösterir: @thm:bonferroni teoreminin dediği gibi, sırayla gerçek değerin üstünde ve altında kalırlar.
:::

::: figure fig:ie-bonferroni {fig=d1-bonferroni-bounds width=0.8}
$[1000]$ içinde 2, 3, 5, 7'nin hiçbirine bölünmeyen sayılar için $\sum_{j \le t} (-1)^j S_j$ kısmi toplamları. Çift $t$ için toplamlar (dolu noktalar), kesikli çizgiyle gösterilen doğru sonuç 228'in üst sınırları, tek $t$ için toplamlar (boş noktalar) ise alt sınırlarıdır.
:::

Örnekteki ilk sınırlar zayıftır: $-175$ doğru bir alt sınırdır ama hiçbir şey söylemez. Kısmi toplamlar, düzensiz sıralamalarda olduğu gibi $S_j$ terimleri küçüldüğünde yararlıdır. Orada $S_j = \binom{n}{j} (n - j)! = n!/j!$ olur, dolayısıyla sınırlar $D_n / n!$'in, $\sum_k (-1)^k / k!$ serisinin ardışık herhangi iki kısmi toplamı arasında olduğunu söyler. Her $n \ge 3$ için $t = 2$'de durmak, $[n]$'nin bütün permütasyonlarının en çok yarısının düzensiz sıralama olduğunu, $t = 3$'te durmak da en az üçte birinin düzensiz sıralama olduğunu gösterir.

::: example ex:ie-birthdays (Ortak doğum günleri, kaba bir sınır)
23 kişinin her biri 365 günden birini yazıyor. $365^{23}$ listenin kaçında aynı günü yazan en az bir kişi çifti vardır? $\binom{23}{2} = 253$ çiftin her biri için $B_{ab}$, $a$ ve $b$ kişilerinin aynı günü yazdığı listelerin kümesi olsun. Her $B_{ab}$ kümesinde $365^{22}$ liste vardır, bu yüzden birleşim sınırı en çok $253 \cdot 365^{22}$ liste verir; bu, bütün listelerin $253/365 \approx 0.69$'u kadardır. P1'in hesapladığı kesin oran yaklaşık $0.51$'dir.
:::

::: check chk:ie-bonferroni
1. @ex:ie-none-of-three örneğinde $t = 1$ ve $t = 2$ için sınırları hesaplayın ve 26'nın doğru tarafında kaldıklarını kontrol edin.
2. $D_5 / 5!$ değerine sınır koymak için @thm:bonferroni teoremini $t = 2$ ve $t = 3$ ile kullanın ve $44/120$ ile karşılaştırın.
3. Hiçbir elemanın ikiden fazla özelliği yoksa kısmi toplam hangi $t$ için $N_0$'a eşittir?
:::
