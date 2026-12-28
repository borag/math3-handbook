---
title: Çözümler
source: content/P1-probability/01-probability-spaces/solutions.md
source_hash: "5e0eee02"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ps-outcomes-events
1. Bir sonuç, iki farklı kartın sıralı ikilisi $(c_1, c_2)$'dir. $52 \cdot 51 = 2652$ sonuç vardır.
2. Olay $\{(1, 5), (1, 6), (2, 6), (5, 1), (6, 1), (6, 2)\}$ kümesidir. 6 sonuç içerir, bu yüzden olasılığı $\frac{6}{36} = \frac16$'dır.
3. $A$ ve $B$'den yalnızca biri: $(A \cap B^c) \cup (A^c \cap B)$. $A$, $B$, $C$'den en az ikisi: $(A \cap B) \cup (A \cap C) \cup (B \cap C)$.
:::

::: answer chk:ps-beyond-finite
1. İlk tura, ilk üç atış yazı geldiğinde 3'üncü atıştan sonra gelir; bunun olasılığı $\frac18$'dir. Toplam olarak: $1 - \frac12 - \frac14 - \frac18 = \frac18$.
2. Her noktanın olasılığı 0'dır, bu yüzden toplam her küme için 0 verir. Olasılığı 1 olması gereken bütün kare için de 0 verir. Ayrıca sayılamaz bir kümedeki pozitif terimlerin toplamı bir sayı olarak anlam taşımaz.
3. $[0, 1]$ aralığını uzunluğu $\frac1n$ olan $n$ parçaya bölün. Köşegen, kenarı $\frac1n$ olan $n$ küçük karenin birleşimi içinde kalır. Toplam alan $n \cdot \frac{1}{n^2} = \frac1n$'dir. Bu yüzden köşegenin olasılığı her $n$ için en çok $\frac1n$'dir, yani 0'dır.
:::

::: answer chk:ps-axioms
1. Atomlar $\{1\}$, $\{2\}$ ve $\{3, 4\}$'tür. Bu yüzden σ-cebirin $2^3 = 8$ üyesi vardır:

   $$ \{\varnothing, \{1\}, \{2\}, \{3, 4\}, \{1, 2\}, \{1, 3, 4\}, \{2, 3, 4\}, \Omega\} . $$
2. Hayır. $\mathbb{N}$ kümesinin kendisi sonlu değildir, bu yüzden 1. kural sağlanmaz. 2. kural da sağlanmaz: sonlu bir kümenin tümleyeni sonsuzdur.
3. Hayır. Toplamlarla genişletme $\mathbb{P}(\Omega) = 0.5 + 0.3 + 0.3 = 1.1$ verir, 1 vermez.
:::

::: answer chk:ps-rules
1. $\mathbb{P}(A \cap B) = 0.6 + 0.5 - 0.8 = 0.3$ ve $\mathbb{P}(A \setminus B) = \mathbb{P}(A) - \mathbb{P}(A \cap B) = 0.3$.
2. Hayır. İçerme ve dışlama $\mathbb{P}(A \cup B) = 0.7 + 0.6 - 0.2 = 1.1 > 1$ verirdi.
3. İçerme ve dışlama ile $\mathbb{P}(A \cup B) \le 1$ olduğundan: $\mathbb{P}(A \cap B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cup B) \ge \mathbb{P}(A) + \mathbb{P}(B) - 1$.
:::

::: answer chk:ps-continuity
1. Birleşim $(0, 1]$'dir. Aşağıdan süreklilik $\mathbb{P}((0, 1]) = \lim (1 - \frac1n) = 1$ verir.
2. $\mathbb{P}(D_n) = 2^{-n}$. Olaylar azalır ve kesişimleri, bütün dizinin $HTHT\ldots$ olduğu olaydır. Bu tek bir sonuçtur. Olasılığı $\lim 2^{-n} = 0$'dır.
3. Olaylar monoton değildir: $A_1 = [0, \frac12]$, $A_2 = [\frac12, 1]$'nin alt kümesi değildir ve $A_2$ de $A_1$'in alt kümesi değildir. Burada her $n$ için $\mathbb{P}(A_n) = \frac12$'dir ama kümeler bir limit kümeye yaklaşmaz.
:::

::: answer chk:ps-discrete
1. $\sum_{k=1}^{\infty} 2^{-3k} = \frac{1/8}{1 - 1/8} = \frac17$.
2. $\sum_{n=0}^{\infty} 3^{-n} = \frac{1}{1 - 1/3} = \frac32$, bu yüzden $c = \frac23$.
3. $\{H, T\}^{\mathbb{N}}$ örnek uzayı sayılamazdır ve her sonucun olasılığı 0'dır. 0'a eşit ağırlıkların toplamı 0 eder, 1 etmez.
:::

::: answer chk:ps-uniform-interval
1. $\frac13 + \frac14 = \frac{7}{12}$. İlk basamak $[0.1, 0.2)$, $[0.3, 0.4)$, $[0.5, 0.6)$, $[0.7, 0.8)$ ve $[0.9, 1)$ aralıklarında tek sayıdır, bu yüzden olasılık $5 \cdot 0.1 = 0.5$'tir.
2. $[3, 3.5]$ aralığının olasılığı $\frac{0.5}{4} = \frac18$'dir ve 5 noktasının olasılığı 0'dır. Toplam $\frac18$'dir.
3. $\frac{2\ell}{\pi d} = \frac{2}{\pi} \approx 0.637$, bu da $\frac12$'den büyüktür.
:::

::: answer chk:ps-vitali
1. Evet: $\frac56 - \frac13 = \frac12$ rasyoneldir. Evet: $(\sqrt2 - 1) - (\sqrt2 - \frac54) = \frac14$ rasyoneldir.
2. “En çok bir” koşulu, $V_r$ kümelerinin ayrık olduğunun ispatında $v = w$ sonucunu verir. “En az bir” koşulu, birleşimin $[0, 1)$ olduğunun ispatında $y$'nin sınıfındaki $v$ noktasını verir.
3. $[0.7, 0.75)$ aralığının noktaları $[0.95, 1)$ aralığına, $[0.75, 0.9)$ aralığının noktaları $[0, 0.15)$ aralığına gider. Döndürülen küme $[0, 0.15) \cup [0.95, 1)$'dir. Uzunluğu $0.15 + 0.05 = 0.2$'dir, yani öncekiyle aynıdır.
:::

## Alıştırmalar

::: solution exr:ps-axioms-compute
1. $\mathbb{P}(A \cup B) = 0.5 + 0.4 - 0.1 = 0.8$.
2. De Morgan kurallarına göre $A^c \cap B^c = (A \cup B)^c$, bu yüzden olasılığı $1 - 0.8 = 0.2$'dir.
3. $A \cap B \subseteq A$ olduğundan fark kuralına göre $\mathbb{P}(A \setminus B) = \mathbb{P}(A) - \mathbb{P}(A \cap B) = 0.4$.
4. Yalnızca birinin gerçekleşmesi $(A \cup B) \setminus (A \cap B)$ kümesine karşılık gelir, bu yüzden olasılık $0.8 - 0.1 = 0.7$'dir.
:::

::: solution exr:ps-sigma-check
1. Evet. Tümleyenler eşleşir: $\{1, 2\}$ ile $\{3, 4\}$, $\varnothing$ ile $\Omega$. Üyelerin her birleşimi bir üyedir.
2. Hayır. 2. kural sağlanmaz: $\{1, 2\}$'nin tümleyeni $\{3, 4\}$ eksiktir.
3. Evet. Üyeler, $\{1\}$, $\{2\}$ ve $\{3, 4\}$ atomlarının bütün birleşimleridir ve bunlardan $2^3 = 8$ tane vardır. Atomların bir birleşiminin tümleyeni, öteki atomların birleşimidir.
4. Hayır. 2. kural sağlanmaz: $\varnothing = \Omega^c$ eksiktir.
:::

::: solution exr:ps-impossible-values
1. İçerme ve dışlama $\mathbb{P}(A \cup B) = 0.6 + 0.7 - 0.2 = 1.1$ verirdi ama bir olasılık en çok 1'dir.
2. $A \cap B \subseteq A$ olduğundan monotonluk $\mathbb{P}(A \cap B) \le \mathbb{P}(A) = 0.3$ verir, $0.4$ vermez.
3. $A \subseteq A \cup B$ olduğundan $\mathbb{P}(A \cup B) \ge \mathbb{P}(A) = 0.5$'tir, $0.4$ değil.
:::

::: solution exr:ps-dice-events
1. Büyük sayı $4 \cdot 4 = 16$ ikili için en çok 4, $9$ ikili için en çok 3'tür. Yani $16 - 9 = 7$ ikili için tam 4'tür ve olasılık $\frac{7}{36}$'dır.
2. Çarpım yalnızca iki sayı da tekse tektir, bu da $3 \cdot 3 = 9$ ikili demektir. Tümleyen kuralına göre çift çarpımın olasılığı $1 - \frac{9}{36} = \frac34$'tür.
3. Toplam 10 için 3 ikili, 11 için 2 ikili, 12 için 1 ikili vardır. Olasılık $\frac{6}{36} = \frac16$'dır.
4. $i = 1, \ldots, 5$ için $(i, i + 1)$ ikilileri ve bunların tersleri: 10 ikili. Olasılık $\frac{10}{36} = \frac{5}{18}$'dir.
:::

::: solution exr:ps-discrete-weights
1. $\sum_{n=1}^{\infty} 4^{-n} = \frac{1/4}{1 - 1/4} = \frac13$, bu yüzden $c = 3$.
2. $\sum_{k=0}^{\infty} 3 \cdot 4^{-(2k+1)} = \frac34 \cdot \frac{1}{1 - 1/16} = \frac34 \cdot \frac{16}{15} = \frac45$.
3. $\sum_{n=3}^{\infty} 3 \cdot 4^{-n} = 3 \cdot \frac{4^{-3}}{1 - 1/4} = \frac{1}{16}$. Kontrol olarak $1 - \frac34 - \frac{3}{16} = \frac{1}{16}$.
:::

::: solution exr:ps-union-bound-use
1. $F_k$, “$k$ numaralı test yanlış alarm veriyor” olayı olsun. @thm:union-bound gereğince $\mathbb{P}(F_1 \cup \cdots \cup F_{20}) \le 20 \cdot 0.002 = 0.04$.
2. De Morgan kurallarına göre $(A_1 \cap \cdots \cap A_n)^c = A_1^c \cup \cdots \cup A_n^c$. Tümleyen kuralı ve birleşim sınırı şunu verir:
$$ \mathbb{P}(A_1 \cap \cdots \cap A_n) = 1 - \mathbb{P}(A_1^c \cup \cdots \cup A_n^c) \ge 1 - \sum_{k=1}^{n} \mathbb{P}(A_k^c) . $$
3. $A_k = F_k^c$ alınırsa bütün testler en az $1 - 0.04 = 0.96$ olasılıkla geçer.
:::

::: solution exr:ps-first-head-even
1. Olay, $\{2k\}$, $k \ge 1$ olaylarının ayrık birleşimidir. Sayılabilir toplamsallık ve geometrik seri ile:
$$ \sum_{k=1}^{\infty} (1 - p)^{2k - 1} p = \frac{p(1 - p)}{1 - (1 - p)^2} = \frac{p(1 - p)}{p(2 - p)} = \frac{1 - p}{2 - p} . $$
2. $p = \frac12$ için: $\frac{1/2}{3/2} = \frac13$. Ayrıca $\frac{1 - p}{2 - p} < \frac12$ eşitsizliği $2 - 2p < 2 - p$, yani $p > 0$ demektir ve bu doğrudur. Sözle: atışları $(1, 2)$, $(3, 4)$ gibi çiftlere ayırın. Her çiftte ilk turanın tek numaralı atışta gelmesi çift numaralı atışta gelmesinden daha olasıdır, çünkü $(1 - p)^{2k-2} p > (1 - p)^{2k-1} p$.
3. $\sum_{k=1}^{\infty} (1 - p)^{3k - 1} p = \frac{p (1 - p)^2}{1 - (1 - p)^3}$. $p = \frac12$ için bu $\frac{1/8}{7/8} = \frac17$ eder, @chk:ps-discrete içindeki gibi.
:::

::: solution exr:ps-two-sided-bound
Sağdaki eşitsizlik, üç olay için birleşim sınırıdır. Soldaki için, üç olay formülü şunu verir:
$$ \mathbb{P}(A \cup B \cup C) = S_1 - S_2 + \mathbb{P}(A \cap B \cap C) \ge S_1 - S_2 , $$
çünkü bir olasılık negatif değildir. İki sınır $S_2$ kadar farklıdır, bu yüzden ikili kesişimlerin olasılıkları küçükse birbirine yakındırlar. O zaman $S_1$ toplamı, birleşimin olasılığı için iyi bir kestirimdir.
:::

::: solution exr:ps-uniform-events
1. $x \ge 0$ için $x^2 < \frac12$, $x < \frac{1}{\sqrt2}$ demektir. Olay $[0, \frac{1}{\sqrt2})$ aralığıdır ve olasılığı $\frac{1}{\sqrt2} \approx 0.707$'dir.
2. Olay, $[0.00, 0.01)$, $[0.11, 0.12)$ gibi $[0.99, 1)$'e kadar giden, her biri $0.01$ uzunluğunda 10 ayrık aralığın birleşimidir. Olasılık $0.1$'dir.
3. $x \in [0, 1]$ için $\sin(\pi x) > \frac12$, $\frac{\pi}{6} < \pi x < \frac{5\pi}{6}$ demektir. Olay $(\frac16, \frac56)$ aralığıdır ve olasılığı $\frac23$'tür.
4. $[\frac13, \frac12]$, $[\frac15, \frac14]$ gibi aralıklar ikişerli ayrıktır. Sayılabilir toplamsallık şunu verir:
$$ \sum_{k=1}^{\infty} \left(\frac{1}{2k} - \frac{1}{2k + 1}\right) = \frac12 - \frac13 + \frac14 - \frac15 + \cdots = 1 - \ln 2 \approx 0.307 . $$
Ortadaki serinin kısmi toplamları $1 - (1 - \frac12 + \frac13 - \cdots + \frac{1}{2N + 1})$'dir ve $1 - \ln 2$'ye yakınsar.
:::

::: solution exr:ps-inclusion-exclusion-three
1. İki olay kuralını $A \cup B$ ve $C$'ye uygulayın:
$$ \mathbb{P}(A \cup B \cup C) = \mathbb{P}(A \cup B) + \mathbb{P}(C) - \mathbb{P}((A \cup B) \cap C) . $$
Burada $(A \cup B) \cap C = (A \cap C) \cup (B \cap C)$ ve iki olay kuralı onun olasılığını $\mathbb{P}(A \cap C) + \mathbb{P}(B \cap C) - \mathbb{P}(A \cap B \cap C)$ olarak verir. $\mathbb{P}(A \cup B)$'yi de açın ve terimleri toplayın.
2. $D_k$, “$k$ ile bölünebilir” olayı olsun. O zaman $\mathbb{P}(D_k) = \lfloor 1000/k \rfloor / 1000$, $D_2 \cap D_3 = D_6$ ve benzerleri geçerlidir. Sayım şudur:
$$ 500 + 333 + 200 - 166 - 100 - 66 + 33 = 734 , $$
bu yüzden olasılık $0.734$'tür.
:::

::: solution exr:ps-lean-union-bound
Mathlib'deki teorem doğrudan uygulanır:

```lean
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (A : ℕ → Set Ω) : P (⋃ n, A n) ≤ ∑' n, P (A n) :=
  measure_iUnion_le A
```

Lean ifadesi `A n` kümelerinin ölçülebilir, yani olay olmasını istemez. Mathlib'de bir ölçü, dış ölçüsü aracılığıyla her alt kümeye bir değer verir ve birleşim sınırı bütün alt kümeler için geçerlidir. Değerler $[0, \infty]$ içinde yer alır, bu yüzden toplam her zaman vardır. `IsProbabilityMeasure P` örneği de gerekmez.
:::

::: solution exr:ps-buffon-simulation
1. $\pi \approx 3.14159$ alınırsa hatalar $0.510$, $0.157$, $0.017$, $0.008$ ve $0.004$'tür. Her adımda onda birine inmezler. Dört adımda yaklaşık 120'de birine inerler, bu da $\sqrt{10}^4 = 100$'e yakındır. Yani hata, rastgele iniş çıkışlarla birlikte $1/\sqrt{n}$ gibi davranır.
2. Oranlar $\frac{2}{\pi} \approx 0.6366$ değerine yakındır ve $n = 10^6$ için tohumdan tohuma bu değerden yaklaşık $0.0005$ kadar sapar.
3. `s := Direction(rng)` satırını `s := rng.Float64()` ile değiştirin. $\ell = d = 1$ için oran $\frac{2}{\pi}$'ye değil, $\frac{\ell}{2d} = 0.5$'e yaklaşır.
:::

::: hint exr:ps-continuity-full
1. Ayrık $A_1, A_2, \ldots$ verilsin ve $B_n = A_1 \cup \cdots \cup A_n$ olsun. $B_n$ olayları $\bigcup_k A_k$'ya doğru artar ve sonlu toplamsallık $\mathbb{P}(B_n) = \sum_{k \le n} \mathbb{P}(A_k)$ verir.
2. $C_n = \bigcup_{k > n} A_k$ olsun. $C_n$ olayları $\varnothing$'e doğru azalır ve $\mathbb{P}(\bigcup_k A_k) = \sum_{k \le n} \mathbb{P}(A_k) + \mathbb{P}(C_n)$'dir.
:::

::: hint exr:ps-generated-partition
1. Atomların bütün birleşimlerinden oluşan ailenin bir σ-cebir olduğunu ve atomları içeren her σ-cebirin bu birleşimlerin hepsini içerdiğini gösterin. Atomlar ayrık ve boş olmadığı için, farklı atom seçimleri farklı birleşimler verir.
2. Sonlu bir $\mathcal{F}$ σ-cebiri ve $\omega \in \Omega$ için $C(\omega)$, $\omega$'yı içeren $\mathcal{F}$ üyelerinin hepsinin kesişimi olsun. Farklı $C(\omega)$ kümelerinin bir bölüntü oluşturduğunu ve $\mathcal{F}$'yi ürettiğini gösterin.
:::

::: hint exr:ps-countable-null
1. Aralıkların toplam uzunluğu en çok $\sum_k \varepsilon 2^{-k} = \varepsilon$'dur.
2. $n$ adımdan sonra uzunluğu $3^{-n}$ olan $2^n$ kapalı aralık kalır. Bunların birleşimine $K_n$ deyin. Her $K_n$ aralıkların sonlu bir birleşimidir, bu yüzden bir Borel kümesidir ve $K = \bigcap_n K_n$'dir. Yukarıdan sürekliliği kullanın.
3. Noktaları 3 tabanında yazın. $K$'nin noktaları, 3 tabanındaki açılımı yalnızca 0 ve 2 basamaklarını kullananlardır. @sec:ps-beyond-finite içindeki yazı tura dizileriyle karşılaştırın.
:::

::: hint exr:ps-atoms-countable
Her $n \ge 1$ için $\mathbb{P}(\{\omega\}) > \frac1n$ olan en çok $n$ sonuç vardır, çünkü aksi hâlde bunlardan $n + 1$ tanesinin toplam olasılığı 1'i aşardı. Olasılığı pozitif olan sonuçların kümesi, bu sonlu kümelerin $n$ üzerinden birleşimidir.
:::

::: hint exr:ps-buffon
1. Hipotenüsü iğnenin yarısı, bir dik kenarı doğrulara dikme olan dik üçgeni çizin. $\ell \le d$ olan bir iğne iki doğruyu yalnızca $\theta = \frac{\pi}{2}$ ve $x = \frac{d}{2} = \frac{\ell}{2}$ ile, yani doğrulara dik durduğunda keser. Bu, alanı 0 olan bir kümedir.
2. Dikdörtgen içindeki $x \le \frac{\ell}{2} \sin\theta$ bölgesinin alanını @sec:ps-uniform-interval içindeki gibi hesaplayın ve $\frac{\pi d}{4}$'e bölün.
3. $\frac{h}{n} \approx \frac{2\ell}{\pi d}$ denklemini $\pi$ için çözün.
4. İğne, $x \le \min(\frac{\ell}{2} \sin\theta, \frac{d}{2})$ olduğunda keser. İntegrali $\theta_0 = \arcsin(d/\ell)$ noktasında bölün. Cevap şudur:
$$ \frac{2\ell}{\pi d}\left(1 - \sqrt{1 - d^2/\ell^2}\right) + 1 - \frac{2}{\pi} \arcsin\frac{d}{\ell} . $$
:::
