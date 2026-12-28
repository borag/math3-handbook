---
title: Alıştırmalar
source: content/P5-information-theory/05-source-coding/exercises.md
source_hash: "c5e8c3ca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:srcd-read {level=1}
0011001111110'ı @sec:srcd-opening kısmındaki A koduyla, 01101110010'ı B koduyla okuyun. Sonra ikinci metnin ilk bitini 0'dan 1'e değiştirin ve metni yeniden okuyun. Harflere ne olur?
:::

::: exercise exr:srcd-lists {level=1}
Hangi uzunluk listeleri, iki basamaklı, tek türlü çözülebilen bir koda aittir? Varsa bir önek kodu verin.

1. 1, 3, 3, 3, 3
2. 2, 2, 2, 3, 3, 3
3. 1, 3, 3, 4, 4, 4, 4
:::

::: exercise exr:srcd-horses {level=1}
@sec:entr-opening kısmındaki, olasılıkları $\frac12, \frac14, \frac18, \frac1{16}$ ve dört kez $\frac1{64}$ olan sekiz at için Huffman kodunu bulun. Ortalama uzunluğunu entropiyle ve Shannon koduyla karşılaştırın.
:::

::: exercise exr:srcd-equality {level=1}
1. Beş harf üzerinde bir dağılım ve $L = H_3(X)$ olan üç basamaklı bir kod bulun. $H(X)$'i bit cinsinden hesaplayın.
2. Hangi $m$ için, $m$ harf üzerindeki düzgün dağılımın iki basamaklı ve $L = H(X)$ olan bir kodu vardır?
:::

::: exercise exr:srcd-uniform {level=2}
$m \ge 2$, $k = \lfloor \log m \rfloor$ olsun ve $X$, $m$ harf üzerinde düzgün dağılsın.

1. İki basamaklı Huffman kodunun, uzunluğu $k$ olan $2^{k+1} - m$ kelimesi ve uzunluğu $k + 1$ olan $2(m - 2^k)$ kelimesi olduğunu gösterin.
2. $L = k + 2 - 2^{k+1}/m$ olduğunu gösterin. $L - H$'yi $m = 3$, $5$ ve $6$ için hesaplayın.
:::

::: exercise exr:srcd-delay {level=2}
$a, b, c$'nin kelimeleri 0, 01, 11 olsun.

1. Bir metnin baştan nasıl okunacağını betimleyin. Bekleme süresi için hiçbir sınır olmadığını gösterin: her $k$ için, ilk harfleri farklı olan ve kod kelimeleri ilk $k$ bitte aynı olan iki metin bulun.
2. $\{0, 001, 11\}$ kodunun kalanlarını bulun. Bekleme süresi için bir sınır var mıdır?
:::

::: exercise exr:srcd-places {level=2}
$X^n$ için bir kod, her yer için bir koddan yapılmıştır: olasılığı pozitif olan her $x^{i-1}$ geçmişi için, sonraki harfin iki basamaklı bir önek kodu vardır. $x^n$'nin kelimesi $n$ kelimenin listesidir: $x_1$'e ait olan kelime, $x_1$'den sonra $x_2$'ye ait olan kelime ve böyle devam eder.

1. Bunun, $n$ uzunluğundaki metinler için bir önek kodu olduğunu gösterin.
2. Ortalama uzunluğunun en az $H(X^n)$ ve en az $n$ olduğunu gösterin. Ne zaman $H(X^n)$'ye eşittir?
:::

::: exercise exr:srcd-near-one {level=2}
1. Her $\varepsilon > 0$ için, iki basamaklı en iyi kodu $L > H + 1 - \varepsilon$ sağlayan bir dağılım olduğunu gösterin.
2. Bir en iyi kod için $L - H \ge 0.9$'dur. @eq:srcd-gallager en büyük olasılık hakkında ne der?
:::

::: exercise exr:srcd-fibonacci {level=2}
Bir dosyanın harflerinin sayımları $n_x \ge 1$ ve bunların toplamı $N$'dir. İki basamaklı Huffman kodunun ağacının derinliği $k$ olsun. Fibonacci sayıları $F_1 = F_2 = 1$ ve $F_{i+2} = F_{i+1} + F_i$ ile verilir.

1. Birleştirilen harflerin sayımlarının bir birleştirmeden sonrakine hiçbir zaman azalmadığını gösterin.
2. En derin bir yapraktan köke giden yolu izleyin. $w_i$, düğümün $i$ birleştirmeden sonraki sayımı olsun. $w_{i+1} \ge w_i + w_{i-1}$ ve $N \ge F_{k+2}$ olduğunu gösterin.
3. $N = F_{k+2}$ olan sayımlar bulun. Hangi dosyaların 32 bitten uzun bir kod kelimesi olabilir?
:::

::: exercise exr:srcd-order {level=2}
$x < y$, bir sözlükte $c(x)$'in $c(y)$'den önce gelmesini gerektiriyorsa kod sırayı korur. $a < b < c$ harflerinin olasılıkları $\varepsilon, 1 - 2\varepsilon, \varepsilon$ olsun. İki basamaklı, sırayı koruyan her önek kodunda $L \ge 2 - 2\varepsilon$ olduğunu gösterin. Buradan, her dağılım için sırayı koruyan bir kodla $L < H + C$ olmasını mümkün kılan en küçük $C$ sabitinin 2 olduğunu çıkarın.
:::

::: exercise exr:srcd-inner {level=2}
Bir önek kodu bir ağaç olarak çizilsin. Bir iç düğümün olasılığı, altındaki yaprakların olasılıklarının toplamıdır. $L$'nin, kök dahil bütün iç düğümlerin olasılıklarının toplamı olduğunu gösterin. Bunu @sec:srcd-opening kısmındaki B kodu için kontrol edin.
:::

::: exercise exr:srcd-markov {level=2}
$\{a, b\}$ üzerindeki bir Markov zinciri 0.8 ve 0.2 olasılıklarıyla başlar. $a$'dan sonra sonraki harf 0.9 olasılıkla $a$'dır. $b$'den sonra 0.4 olasılıkla $a$'dır.

1. Bu modelli aritmetik kod için $abb$'nin aralığını ve kod kelimesini bulun.
2. 1000 harf için kodun ortalama uzunluğunu sınırlayın. Onu, her harfi en az bir bitle yazan bir kodla karşılaştırın.
:::

::: exercise exr:srcd-two-fifths {level=3}
$p_1$ en büyük olasılık olsun.

1. Şunu gösterin: $p_1 > \frac25$ ise iki basamak için Huffman algoritması, eşit olasılıklarda yapılan her seçim için, olasılığı $p_1$ olan bir harfe uzunluğu 1 olan bir kelime verir.
2. Bölümün açılışıyla, $\frac25$'in yerine daha küçük bir sayı konamayacağını gösterin.
3. Şunu gösterin: $p_1 < \frac13$ ise hiçbir harfin uzunluğu 1 olan bir kelimesi yoktur.
:::

::: exercise exr:srcd-rare {level=3}
Bir madenî para $p$ olasılıkla 1 gösterir ve $L_n(p)$, $n$ atışlık bloklar için bir en iyi kodun ortalama uzunluğudur.

1. $n$'yi sabitleyin. $p \to 0$ için $L_n(p) \to 1$ olduğunu gösterin. Demek ki atış başına maliyetin entropiye bölümü sonsuza gider.
2. $n$, $p$'ye bağlı olsun. $p \to 0$ için, ancak ve ancak $n h(p) \to \infty$ ise $\frac{L_n(p)}{n h(p)} \to 1$ olduğunu gösterin.
3. $p = 0.001$ için, fazladan maliyeti en çok %1 olan bir $n$ blok uzunluğu verin.
:::

::: exercise exr:srcd-carry {level=3}
1. $S$ sol ucu $[0, 1)$ üzerinde düzgün dağılsın ve ona, $0 < \theta < 1$ sabit olmak üzere $\theta \, 2^{-s}$ ekleyin. $0 \le k < s$ için, $s$ yerindeki basamağa $\theta \, 2^{-k}$ olasılıkla bir elde gittiğini ve bu eldenin $s, s - 1, \ldots, s - k + 1$ yerlerinde en az $k$ tane bir bulduğunu gösterin.
2. Büyük $s$ için böyle bir elde ortalama kaç basamak değiştirir?
3. Üç harfin, $a, b, c$'nin her birinin olasılığı $\frac13$ olsun. $b^k c$ metninin kesin aritmetikte, yaklaşık $k \log 3$ tane birden oluşan bir dizi boyunca ilerleyen bir elde oluşturduğunu gösterin.
:::

::: exercise exr:srcd-morse {level=4 source=shannon1948}
Kelimeler noktalardan ve çizgilerden yapılmıştır. Bir nokta 1 saniye, bir çizgi 2 saniye sürer. $t(u)$, $u$ kelimesinin süresi ve $r = \frac{\sqrt5 - 1}2$, $r + r^2 = 1$ denkleminin pozitif kökü olsun.

1. Her önek kodu için $\sum_x r^{t(c(x))} \le 1$ olduğunu gösterin.
2. Buradan bir kod kelimesinin ortalama süresinin en az $H(X)/\log \frac1r = 1.440 \, H(X)$ olduğunu çıkarın.
3. $[0, 1)$'i nokta için uzunluğu $r$ olan bir sol parçaya ve çizgi için uzunluğu $r^2$ olan bir sağ parçaya bölün ve böyle devam edin. Sonlu bir alfabe üzerindeki, olasılıkları pozitif olan her dağılım için, ortalama süresi $\frac{H(X) + 1}{\log(1/r)} + 2$'nin altında olan bir önek kodu olduğunu gösterin.
:::

::: exercise exr:srcd-file {level=2 compute=true}
Uzun bir metin dosyası alın. $k = 0, 1, 2$ için, her baytın her $k$ baytlık bloktan sonra kaç kez geldiğini sayın.

1. Bu sıklıklar için, önündeki $k$ bayt verildiğinde bir baytın entropisini hesaplayın.
2. Dosyayı tam sayılı bir aritmetik kodlayıcıyla sıkıştırın. Kodlayıcının $k$ mertebeli modeli, her bloktan sonra her bayt için 1 sayımıyla başlar ve önceki baytlardan öğrenir. Büyüklükleri entropilerle karşılaştırın ve farkı açıklayın.
3. $k = 3$ için ne olur?
:::

::: exercise exr:srcd-lean-kraft {level=2 lean=true}
Mathlib, Kraft eşitsizliğini bir kelimeler kümesi için ifade eder. Onu Lean'de bir kodun uzunlukları için, yani harflerden kelimelere bir fonksiyon için ispatlayın.

```lean
import Mathlib.InformationTheory.Coding.Kraft
import Mathlib.Tactic

theorem kraft_lengths {ι : Type*} [Fintype ι] {D : ℕ} (hD : 0 < D)
    (c : ι → List (Fin D)) (hc : ∀ i j, c i <+: c j → i = j) :
    ∑ i, (1 / (D : ℝ)) ^ (c i).length ≤ 1 := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Kısa bir kod kelimesinin neden pahalı olduğunu birim aralıkla açıklayın. Sınıf arkadaşınızdan uzunlukları 1, 2, 3, 4, 4 olan bir kod bulmasını isteyin.
- **Tartışın.** Bir şirket her dosyayı küçülten bir program satıyor. McMillan eşitsizliği bu konuda ne der? Gerçek programlar neden yine de iyi çalışır?
- **Proje.** Siyah ve beyaz noktalı resimler için bir aritmetik kodlayıcı yazın. Model, üstteki ve soldaki noktaların renklerini kullansın. Büyüklük bu noktaların sayısıyla nasıl değişir?
