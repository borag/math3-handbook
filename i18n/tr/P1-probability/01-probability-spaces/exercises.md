---
title: Alıştırmalar
source: content/P1-probability/01-probability-spaces/exercises.md
source_hash: "e551fd61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ps-axioms-compute {level=1}
$A$ ve $B$, $\mathbb{P}(A) = 0.5$, $\mathbb{P}(B) = 0.4$ ve $\mathbb{P}(A \cap B) = 0.1$ olan olaylar olsun. @thm:probability-properties kullanarak şunları bulun:

1. $\mathbb{P}(A \cup B)$;
2. $\mathbb{P}(A^c \cap B^c)$, yani iki olayın da gerçekleşmeme olasılığı;
3. $\mathbb{P}(A \setminus B)$;
4. $A$ ve $B$ olaylarından yalnızca birinin gerçekleşme olasılığı.
:::

::: exercise exr:ps-sigma-check {level=1}
$\Omega = \{1, 2, 3, 4\}$ olsun. Bu ailelerden hangileri $\Omega$ üzerinde σ-cebirdir? σ-cebir olmayan her aile için @def:sigma-algebra tanımındaki sağlanmayan bir kuralı belirtin.

1. $\{\varnothing, \{1, 2\}, \{3, 4\}, \Omega\}$.
2. $\{\varnothing, \{1\}, \{2, 3, 4\}, \{1, 2\}, \Omega\}$.
3. $\{\varnothing, \{1\}, \{2\}, \{1, 2\}, \{3, 4\}, \{1, 3, 4\}, \{2, 3, 4\}, \Omega\}$.
4. $\{\{1\}, \{2, 3, 4\}, \Omega\}$.
:::

::: exercise exr:ps-impossible-values {level=1}
Aşağıdaki değerlere sahip $A$ ve $B$ olaylarını içeren hiçbir olasılık uzayının bulunmadığını gösterin.

1. $\mathbb{P}(A) = 0.6$, $\mathbb{P}(B) = 0.7$ ve $\mathbb{P}(A \cap B) = 0.2$.
2. $\mathbb{P}(A) = 0.3$ ve $\mathbb{P}(A \cap B) = 0.4$.
3. $\mathbb{P}(A) = 0.5$, $\mathbb{P}(B) = 0.2$ ve $\mathbb{P}(A \cup B) = 0.4$.
:::

::: exercise exr:ps-dice-events {level=1}
Bir kırmızı ve bir mavi zar atın. @fig:ps-sample-space içindeki 36 sonuç eş olasılıklı olsun. Her olayı bir küme olarak yazın ya da sonuçlarını sayın ve olasılığını bulun.

1. İki sayının büyüğü 4'tür.
2. İki sayının çarpımı çifttir.
3. Toplam en az 10'dur.
4. İki sayının farkı tam 1'dir.
:::

::: exercise exr:ps-discrete-weights {level=1}
$\Omega = \{1, 2, 3, \ldots\}$ üzerinde $p(n) = c \cdot 4^{-n}$ olsun.

1. $p$'yi bir ağırlık fonksiyonu yapan $c$ sabitini bulun.
2. Sonucun tek sayı olma olasılığını bulun.
3. Sonucun en az 3 olma olasılığını bulun.
:::

::: exercise exr:ps-union-bound-use {level=2}
Bir test paketinde 20 test var. Her test $0.002$ olasılıkla yanlış alarm veriyor ve testler birbirine herhangi bir biçimde bağlı olabilir.

1. En az bir yanlış alarm olasılığı için bir üst sınır verin.
2. Bütün $A_1, \ldots, A_n$ olayları için şunu ispatlayın:
$$ \mathbb{P}(A_1 \cap \cdots \cap A_n) \ge 1 - \sum_{k=1}^{n} \mathbb{P}(A_k^c) . $$
3. Madde 2'yi kullanarak 20 testin hepsinin geçme olasılığı için bir alt sınır verin.
:::

::: exercise exr:ps-first-head-even {level=2}
Bir madenî para her atışta $p \in (0, 1)$ olasılıkla tura gösteriyor ve atışlar bağımsız. Bu yüzden ilk tura $n$'inci atışta $(1 - p)^{n-1} p$ olasılıkla gelir.

1. İlk turanın çift numaralı bir atışta gelme olasılığının $\frac{1 - p}{2 - p}$ olduğunu gösterin.
2. Bunun hilesiz bir madenî para için $\frac13$ verdiğini ve her $p$ için $\frac12$'den küçük olduğunu kontrol edin. İkinci olguyu sözle açıklayın.
3. İlk turanın 3'e bölünen bir atışta gelme olasılığını bulun.
:::

::: exercise exr:ps-two-sided-bound {level=2}
$A$, $B$ ve $C$ olaylar olsun. $S_1 = \mathbb{P}(A) + \mathbb{P}(B) + \mathbb{P}(C)$ ve $S_2 = \mathbb{P}(A \cap B) + \mathbb{P}(A \cap C) + \mathbb{P}(B \cap C)$ alın. Şunu ispatlayın:
$$ S_1 - S_2 \le \mathbb{P}(A \cup B \cup C) \le S_1 . $$
@sec:ps-rules içindeki üç olay formülünü kullanabilirsiniz. İki sınır ne zaman birbirine yakındır?
:::

::: exercise exr:ps-uniform-events {level=2}
Bir $x$ noktası $[0, 1]$ aralığında düzgün seçiliyor. Her olayın olasılığını bulun.

1. $x^2 < \frac12$.
2. $x$'in ilk iki ondalık basamağı eşittir.
3. $\sin(\pi x) > \frac12$.
4. $x$, $k = 1, 2, 3, \ldots$ için $[\frac{1}{2k + 1}, \frac{1}{2k}]$ aralıklarından birindedir. $1 - \frac12 + \frac13 - \frac14 + \cdots = \ln 2$ eşitliğini kullanın.
:::

::: exercise exr:ps-inclusion-exclusion-three {level=2}
1. @sec:ps-rules içindeki $\mathbb{P}(A \cup B \cup C)$ formülünü @thm:probability-properties teoreminin 4. maddesinden ispatlayın.
2. $\{1, 2, \ldots, 1000\}$ kümesinden düzgün bir biçimde bir sayı seçin. Sayının 2'ye, 3'e ya da 5'e bölünme olasılığını bulun.
:::

::: exercise exr:ps-lean-union-bound {level=2 lean=true}
Mathlib'de bir olasılık uzayı, bir `MeasurableSpace` taşıyan `Ω` tipi ve `IsProbabilityMeasure P` koşulunu sağlayan bir `P` ölçüsüdür. Bir kümeler dizisi için birleşim sınırı `MeasureTheory.measure_iUnion_le` teoremidir. İspatı tamamlayın.

```lean
open MeasureTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (A : ℕ → Set Ω) : P (⋃ n, A n) ≤ ∑' n, P (A n) := by
  sorry
```

Burada `⋃ n, A n` dizinin birleşimidir ve `∑' n` bir serinin toplamıdır. İfadeyi @thm:union-bound ile karşılaştırın. Lean ifadesi teoremin hangi varsayımına gerek duymuyor?
:::

::: lean exr:ps-lean-union-bound
:::

::: exercise exr:ps-buffon-simulation {level=2 compute=true}
@sec:ps-uniform-interval içindeki `examples/P1/buffon` Go paketini kullanın ya da @alg:buffon algoritmasıyla kendi programınızı yazın.

1. @sec:ps-uniform-interval içindeki tablodan her $\pi$ kestiriminin hatasını hesaplayın. $n$ 10 katına çıktığında hata onda birine iniyor mu?
2. Simülasyonu $\ell = d = 1$ ile $n = 10^6$ iğne ve birkaç tohum değeri için çalıştırın. Kesen iğnelerin oranını $\frac{2}{\pi}$ ile karşılaştırın.
3. Programı, @pit:ps-uniform-which içindeki gibi $\sin\theta$ değeri $[0, 1]$ aralığında düzgün olacak biçimde değiştirin. Kesen iğnelerin oranının $\frac{\ell}{2d}$ değerine yaklaştığını kontrol edin.
:::

::: exercise exr:ps-continuity-full {level=3}
$\mathcal{F}$, $\Omega$ üzerinde bir σ-cebir olsun ve $\mathbb{P} : \mathcal{F} \to [0, 1]$ fonksiyonu $\mathbb{P}(\Omega) = 1$ koşulunu ve ayrık $A$ ile $B$ için $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$ koşulunu sağlasın.

1. Birleşimi $A$ olan her artan olay dizisi için $\mathbb{P}(A_n) \to \mathbb{P}(A)$ olduğunu varsayın. $\mathbb{P}$'nin sayılabilir toplamsal olduğunu ispatlayın.
2. Bunun yerine, $\bigcap_n A_n = \varnothing$ olan her azalan olay dizisi için $\mathbb{P}(A_n) \to 0$ olduğunu varsayın. $\mathbb{P}$'nin sayılabilir toplamsal olduğunu ispatlayın.

@thm:continuity-of-probability ile birlikte bu, sayılabilir toplamsallığın süreklilikle aynı şey olduğunu gösterir.
:::

::: exercise exr:ps-generated-partition {level=3}
$\Omega$ bir küme olsun ve $C_1, \ldots, C_k$, $\Omega$'nın $k$ boş olmayan kümeye bir bölüntüsü olsun.

1. $\sigma(\{C_1, \ldots, C_k\})$ ailesinin $C_i$ kümelerinden bazılarının bütün birleşimlerinden oluşan aile olduğunu ve tam $2^k$ üyesi bulunduğunu ispatlayın.
2. $\Omega$ üzerindeki her sonlu σ-cebirin bu biçimde ortaya çıktığını ispatlayın. Yani sonlu bir σ-cebirin üye sayısı 2'nin bir kuvvetidir.
:::

::: exercise exr:ps-countable-null {level=3}
$\mathbb{P}$, $[0, 1]$ üzerindeki düzgün olasılık olsun.

1. $C = \{x_1, x_2, \ldots\} \subseteq [0, 1]$ sayılabilir bir küme ve $\varepsilon > 0$ olsun. $x_k$ noktasını uzunluğu $\varepsilon 2^{-k}$ olan bir aralıkla örtün ve birleşim sınırını kullanarak $\mathbb{P}(C) \le \varepsilon$ olduğunu gösterin. Bu, $\mathbb{P}$'nin noktalardaki değerini kullanmadan $\mathbb{P}(C) = 0$ olduğunu ispatlar.
2. $[0, 1]$ aralığından açık orta üçte biri $(\frac13, \frac23)$ çıkarın, sonra kalan iki parçanın açık orta üçte birlerini çıkarın ve böyle sürdürün. $K$, hiç çıkarılmayan noktaların kümesi olsun. $K$'nin bir Borel kümesi olduğunu ve $\mathbb{P}(K) = 0$ olduğunu gösterin.
3. $K$'nin sayılamaz olduğunu gösterin. Yani olasılığı 0 olan bir kümenin sayılabilir olması gerekmez.
:::

::: exercise exr:ps-atoms-countable {level=3}
$(\Omega, \mathcal{F}, \mathbb{P})$, her $\{\omega\}$ kümesinin bir olay olduğu bir olasılık uzayı olsun. $\mathbb{P}(\{\omega\}) > 0$ olan $\omega$ sonuçlarının kümesinin sayılabilir olduğunu ispatlayın. @sec:ps-beyond-finite içindeki dart modelinin, ağırlıklar nasıl seçilirse seçilsin, kesikli bir olasılık uzayı olamayacağı sonucuna varın.
:::

::: exercise exr:ps-buffon {level=4 source=buffon1777}
Bu, 1777'den kalma Buffon problemidir. Paralel doğrular birbirinden $d$ uzaklıkta durur ve uzunluğu $\ell \le d$ olan bir iğne, @sec:ps-uniform-interval içindeki modelde rastgele düşer.

1. İğnenin ancak ve ancak $x \le \frac{\ell}{2} \sin\theta$ ise bir doğruyu neden kestiğini açıklayın. Burada $x$, merkezin en yakın doğruya uzaklığı ve $\theta$, iğnenin doğrularla yaptığı dar açıdır. $\ell \le d$ koşulu, iğnenin olasılığı 0 olan durum dışında en çok bir doğruyu kesmesini neden sağlar?
2. Kesme olasılığının $\frac{2\ell}{\pi d}$ olduğunu ispatlayın.
3. $n$ atışta $h$ kez kesme oluyor. $h$ değerinin $\pi$ için nasıl bir kestirim verdiğini ve $h = 0$ olduğunda neyin ters gittiğini açıklayın.
4. Şimdi $\ell > d$ olsun. Kesme olasılığını bulun. Cevabınızın $\ell / d \to \infty$ iken 1'e yakınsadığını kontrol edin.
:::

## Konuşalım

- Her bir dart konumunun neden 0 olasılığa sahip olduğunu, buna rağmen dartın bir yere düştüğünü bir arkadaşınıza açıklayın. @fig:ps-dart içindeki resmi kullanın.
- Bir arkadaşınızla tartışın: “olasılığı 0” demek “imkânsız” demekle aynı mıdır? Cevabın önem taşıdığı günlük hayattan bir örnek bulun.
- Kolmogorov aksiyomları olasılığın ne anlama geldiği hakkında bir şey söylemez. Olasılık bir sıklık mıdır, bir inanç derecesi midir, yoksa başka bir şey midir? Her görüş için gerekçeler toplayın.
- Pek çok kişi “rastgele bir doğal sayı seçin” der. @sec:ps-discrete kısmındaki akıl yürütmeyle, daha fazla bilgi olmadan bunun neden bir anlamı olmadığını bir gruba açıklayın.
- Küçük proje: Parke tahtaları gibi paralel çizgileri olan bir zemine bir çubuğu 100 kez bırakın. Kesmeleri sayın, $\pi$ kestiriminizi hesaplayın ve verilerinizi ve formülü başkalarına gösterin.
