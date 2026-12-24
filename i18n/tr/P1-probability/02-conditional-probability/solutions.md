---
title: Çözümler
source: content/P1-probability/02-conditional-probability/solutions.md
source_hash: "a4b571d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cp-conditioning
1. 8 toplamının beş sonucu vardır: $(2,6), (3,5), (4,4), (5,3), (6,2)$. Yalnızca $(4,4)$ aynı sayıyı iki kez gösterir, bu yüzden cevap $1/5$'tir.
2. Koşul $\{\mathrm{GB}, \mathrm{GG}\}$ olayıdır ve olasılığı $1/2$'dir. İçindeki “ikisi de kızdır” olayı $\{\mathrm{GG}\}$'dir. Cevap $(1/4)/(1/2) = 1/2$'dir.
3. @thm:conditional-is-probability gereğince $\mathbb{P}(\cdot \mid B)$ bir olasılık ölçüsüdür ve her olasılık ölçüsü her olaya en çok $\mathbb{P}(\Omega) = 1$ değerini verir. Doğrudan bir ispat: $A \cap B \subseteq B$ olduğundan $\mathbb{P}(A \cap B) \le \mathbb{P}(B)$.
:::

::: answer chk:cp-total-bayes
1. $U_1$ ve $U_2$ iki torba, $R$ da “top kırmızıdır” olayı olsun. O zaman $\mathbb{P}(R) = \frac{2}{5} \cdot \frac{1}{2} + \frac{4}{5} \cdot \frac{1}{2} = \frac{3}{5}$.
2. $\mathbb{P}(U_2 \mid R) = \frac{(4/5)(1/2)}{3/5} = \frac{2}{3}$.
3. $\mathbb{P}(D \mid T) = \frac{0.95 \cdot 0.5}{0.95 \cdot 0.5 + 0.05 \cdot 0.5} = 0.95$. Aynı test artık çok daha güvenilir bir cevap verir, çünkü önsel olasılık $0.02$ değil $0.5$'tir. Bir test sonucu bir önsel olasılığı yalnızca günceller, onun yerine geçmez.
:::

::: answer chk:cp-independence
1. $\mathbb{P}(A \cap B) = 0.4 + 0.5 - 0.7 = 0.2 = 0.4 \cdot 0.5$, bu yüzden olaylar bağımsızdır.
2. $\mathbb{P}(A \cap A) = \mathbb{P}(A)^2$ olduğunda, yani $\mathbb{P}(A) = \mathbb{P}(A)^2$ olduğunda $A$ kendisinden bağımsızdır. $x = x^2$ denkleminin çözümleri $0$ ve $1$'dir.
3. Hayır. $B \cap C = \{\mathrm{HH}\}$ olayının olasılığı $1/4$'tür ve $A \cap (B \cap C) = \{\mathrm{HH}\}$ olayının olasılığı da $1/4$'tür, ama $\mathbb{P}(A) \, \mathbb{P}(B \cap C) = 1/8$'dir. Karşılıklı bağımsızlık, $A$'yı $B \cap C$'den bağımsız yapardı.
:::

::: answer chk:cp-trials
1. İlk üç atış yazı, dördüncü tura gelir: $(1/2)^4 = 1/16$.
2. 6'dan fazla atış ancak ve ancak ilk 6 atışta hiç altı gelmezse gerekir: $(5/6)^6 \approx 0.335$.
3. $1/(2 - p)$ ifadesinde $p = 1/6$ koyun: ilk oyuncu $6/11 \approx 0.545$ olasılıkla kazanır.
:::

::: answer chk:cp-borel-cantelli
1. Hayır. $\sum n^{-3/2}$ serisi yakınsaktır (N1'deki p-serisi, @prop:p-series), bu yüzden birinci lemma gereğince olaylardan 1 olasılıkla yalnızca sonlu tanesi gerçekleşir. Bunun için bağımsızlık gerekmez.
2. Olaylar bağımsızsa evet: @prop:p-series gereğince $\sum 1/\sqrt{n} = \infty$, bu yüzden ikinci lemma uygulanır. Bağımsızlık yoksa cevap hayır olabilir. $U$, $[0, 1]$ üzerinde düzgün olsun ve $A_n = \{U < 1/\sqrt{n}\}$ alın. O zaman $\mathbb{P}(A_n) = 1/\sqrt{n}$ olur, ama $U > 0$ olan bir nokta $A_n$ içinde yalnızca $n < 1/U^2$ için bulunur, bu yüzden $A_n$ olaylarından yalnızca sonlu tanesi gerçekleşir.
3. $\bigcup_{m=1}^{\infty} \bigcap_{n=m}^{\infty} A_n$: bir $m$ indisinden itibaren her $A_n$ gerçekleşir.
:::

::: answer chk:cp-puzzles
1. $2/3$. Durum, kapıların adları değiştirilmiş hâliyle @ex:cp-monty-hall ile aynıdır: seçtiğiniz kapının arkasında araba $1/3$ olasılıkla vardır ve sunucu bunu hiç değiştirmez.
2. $1/3$. Bu, @ex:cp-two-children içindeki ilk hikâyenin erkekler yerine kızlarla yazılmış hâlidir.
3. Şimdi $N = 100\,000$ ve $Nq = 1$ olur, bu yüzden $\mathbb{P}(\text{suçlu} \mid \text{uyuşma}) = 1/(1 + 1) = 1/2$.
:::

## Alıştırmalar

::: solution exr:cp-urn-draws
$R_1$ ve $R_2$, “birinci top kırmızıdır” ve “ikinci top kırmızıdır” olayları olsun.

1. Kırmızı bir toptan sonra torbada 3 kırmızı ve 6 mavi top kalır, bu yüzden $\mathbb{P}(R_2 \mid R_1) = 3/9 = 1/3$.
2. Çarpma kuralına göre $\mathbb{P}(R_1 \cap R_2) = \frac{4}{10} \cdot \frac{3}{9} = \frac{2}{15}$.
3. $\mathbb{P}(R_2) = \mathbb{P}(R_2 \mid R_1) \, \mathbb{P}(R_1) + \mathbb{P}(R_2 \mid R_1^c) \, \mathbb{P}(R_1^c) = \frac{3}{9} \cdot \frac{4}{10} + \frac{4}{9} \cdot \frac{6}{10} = \frac{36}{90} = \frac{2}{5}$. Bu, $\mathbb{P}(R_1)$ ile aynıdır: siz bakmadan önce ikinci topun kırmızı olması, birinci topun kırmızı olması kadar olasıdır.
4. $\mathbb{P}(R_1 \mid R_2) = \frac{2/15}{2/5} = \frac{1}{3}$, 1. maddedekiyle aynıdır. İki çekiliş simetrik roller oynar.
:::

::: solution exr:cp-cards-given
Eşit olasılıklı $\binom{52}{2} = 1326$ ikili vardır. Bunlardan $\binom{48}{2} = 1128$ tanesinde as yoktur, $\binom{4}{2} = 6$ tanesinde iki as vardır.

1. En az bir as: $1326 - 1128 = 198$ ikili. Cevap $6/198 = 1/33$'tür.
2. İlk kart maça asıysa, ikinci kart diğer 51 karttan biridir, her birinin olasılığı aynıdır ve bunların 3'ü astır. Cevap $3/51 = 1/17$'dir.

Bu iki koşul farklı olaylardır. “En az bir as” koşulu, bir as ve bir başka karttan oluşan pek çok ikili için de sağlanır ve bunlar iki aslı ikilileri seyreltir. “İlk kart maça asıdır” koşulu bir kartı sabitler ve diğerini serbest bırakır. @ex:cp-two-children içindeki ilk iki hikâyenin farkı budur.
:::

::: solution exr:cp-dice-sum
8 toplamının $(2,6), (3,5), (4,4), (5,3), (6,2)$ beş sonucu vardır ve bunlardan ikisi 6 içerir. Bu yüzden ilk cevap $2/5$'tir. En az bir 6 içeren $36 - 25 = 11$ sonuç vardır ve bunlardan ikisinin toplamı 8'dir. Bu yüzden ikinci cevap $2/11$'dir.
:::

::: solution exr:cp-independent-check
$\mathbb{P}(A \cap B) = 0.3 + 0.5 - 0.65 = 0.15 = 0.3 \cdot 0.5$, bu yüzden $A$ ve $B$ bağımsızdır. @prop:cp-independent-complements gereğince $A$ ve $B^c$ de bağımsızdır, bu yüzden $\mathbb{P}(A \mid B^c) = \mathbb{P}(A) = 0.3$. Doğrudan: $\mathbb{P}(A \cap B^c) = 0.3 - 0.15 = 0.15$ ve $\mathbb{P}(B^c) = 0.5$.
:::

::: solution exr:cp-disjoint-not-independent
1. $\mathbb{P}(A \cap B) = \mathbb{P}(\emptyset) = 0$, ama $\mathbb{P}(A) \, \mathbb{P}(B) > 0$. Olasılıkları pozitif olan ayrık olaylar birbirini dışlar, bu yüzden $A$'nın gerçekleştiğini bilmek bize $B$'nin gerçekleşmediğini söyler.
2. $\mathbb{P}(A) = 0$ ise $A \cap B \subseteq A$ olduğundan $0 \le \mathbb{P}(A \cap B) \le 0$ olur, yani $\mathbb{P}(A \cap B) = 0 = \mathbb{P}(A) \, \mathbb{P}(B)$. $\mathbb{P}(A) = 1$ ise $\mathbb{P}(A^c) = 0$ olur, bu yüzden birinci durum gereği $A^c$, $B$'den bağımsızdır ve @prop:cp-independent-complements gereğince $A$ da $B$'den bağımsızdır.
:::

::: solution exr:cp-test-bayes
$D$, “kişide hastalık vardır” olayı olsun; $T_1$ ve $T_2$ de iki pozitif sonuç olsun.

1. $\mathbb{P}(D \mid T_1) = \frac{0.98 \cdot 0.005}{0.98 \cdot 0.005 + 0.03 \cdot 0.995} = \frac{0.0049}{0.0049 + 0.02985} = \frac{0.0049}{0.03475} \approx 0.141$.
2. $D$ verildiğinde iki sonuç bağımsızdır, bu yüzden $\mathbb{P}(T_1 \cap T_2 \mid D) = 0.98^2$ ve aynı biçimde $\mathbb{P}(T_1 \cap T_2 \mid D^c) = 0.03^2$. O zaman şu bulunur:
$$\mathbb{P}(D \mid T_1 \cap T_2) = \frac{0.98^2 \cdot 0.005}{0.98^2 \cdot 0.005 + 0.03^2 \cdot 0.995} = \frac{0.004802}{0.004802 + 0.0008955} \approx 0.843.$$
3. Yeni olasılık ölçüsü olarak $\mathbb{P}(\cdot \mid T_1)$ ölçüsünü kullanın (@thm:conditional-is-probability). Bu ölçüde $D$'nin olasılığı $0.141$'dir ve $D$ ya da $D^c$ verildiğinde ikinci test eskisi gibi davranır. $0.0049/0.03475$ önsel olasılığıyla Bayes kuralı $\frac{0.98 \cdot 0.0049}{0.98 \cdot 0.0049 + 0.03 \cdot 0.02985}$ değerini verir, bu da aynı $0.843$ sayısıdır.
:::

::: solution exr:cp-gambler
1. $H_n$, “$n$'inci atış tura gelir” olayı ve $C = H_1 \cap \dots \cap H_4$ olsun. @prop:cp-independent-complements gereğince $H_1, \dots, H_4, H_5^c$ olayları karşılıklı bağımsızdır, bu yüzden $\mathbb{P}(C \cap H_5^c) = \mathbb{P}(C) \, \mathbb{P}(H_5^c)$. $\mathbb{P}(C)$'ye bölün: cevap $\mathbb{P}(H_5^c) = 1/2$'dir.
2. Tümleyen “beş tura”dır ve olasılığı $1/32$'dir, bu yüzden cevap $31/32$'dir.
3. O, ilk atıştan önceki bakış açısıyla beş atışta en az bir yazı gelme olasılığını hesapladı. Oysa dört turadan sonraki beşinci atışı soruyordu. Dört tura çoktan geldi ve parayı değiştirmez.
:::

::: solution exr:cp-alternate
1. Her tur, Ayşe'nin ve sonra Eren'in atışından oluşur. Ayşe ilk turda $1/6$ olasılıkla kazanır ve oyun $\frac{5}{6} \cdot \frac{2}{3} = \frac{5}{9}$ olasılıkla sonraki tura geçer. Turlar bağımsızdır, bu yüzden şu eşitlik geçerlidir:
$$\mathbb{P}(\text{Ayşe kazanır}) = \sum_{j=0}^{\infty} \left(\frac{5}{9}\right)^j \frac{1}{6} = \frac{1/6}{1 - 5/9} = \frac{3}{8}.$$
2. Eren'in ilk atışında kazanmaması gerekir; bunun olasılığı $2/3$'tür. Sonra oyun 1. maddedeki oyun olur. Bu yüzden Ayşe $\frac{2}{3} \cdot \frac{3}{8} = \frac{1}{4}$ olasılıkla kazanır.
3. Oyun $j$ turdan fazla $(5/9)^j$ olasılıkla sürer. Oyunun hiç bitmemesi olayı bu olayların her birinin içindedir, bu yüzden olasılığı her $j$ için en çok $(5/9)^j$'dir, yani $0$'dır.
:::

::: solution exr:cp-three-cards
Altı yüz vardır ve her biri $1/6$ olasılıkla gördüğünüz yüzdür. Altı yüzden üçü kırmızıdır: ikisi kırmızı kartta, biri karışık kartta. Kırmızı bir yüz gördüğünüz verildiğinde bu üçünün her biri eşit olasılıklıdır ve bunlardan ikisinde öbür yüz de kırmızıdır. Bu yüzden cevap $2/3$'tür. $1/2$ cevabı, “kart ya kırmızı karttır ya karışık karttır, bu yüzden her birinin olasılığı $1/2$'dir” akıl yürütmesinden gelir. Bu akıl yürütme, kırmızı kartın 1 olasılıkla, karışık kartın ise yalnızca $1/2$ olasılıkla kırmızı gösterdiğini unutur. Bayes kuralıyla, $\mathbb{P}(\text{kırmızı kart} \mid \text{kırmızı yüz}) = \frac{1 \cdot \frac{1}{3}}{1 \cdot \frac{1}{3} + \frac{1}{2} \cdot \frac{1}{3} + 0 \cdot \frac{1}{3}} = \frac{2}{3}$.
:::

::: solution exr:cp-birthdays
1. $A_k$, “$k$ numaralı kişinin doğum günü $1, \dots, k - 1$ numaralı kişilerinkinden farklıdır” olayı olsun. $A_1 \cap \dots \cap A_k$ verildiğinde ilk $k$ doğum günü $k$ farklı gündür ve $k + 1$ numaralı kişi bunlardan $1 - k/365$ olasılıkla kaçınır. Çarpma kuralı çarpımı verir.
2. Çarpım $n = 22$ için yaklaşık $0.524$, $n = 23$ için yaklaşık $0.493$'tür. Bu yüzden $n = 23$, ortak bir doğum gününün olasılığı $1/2$'den fazla olan en küçük sayıdır.
3. Her çarpan en çok $e^{-k/365}$'tir, bu yüzden çarpım en çok $e^{-(1 + 2 + \dots + (n-1))/365} = e^{-n(n-1)/730}$'dur.
:::

::: solution exr:cp-bayes-lean
Mathlib'de `cond_eq_inv_mul_cond_mul hms hmt μ`, `μ[t | s] = (μ s)⁻¹ * μ[s | t] * μ t` eşitliğini ispatlar. Burada $t$, $A$ ve $s$, $B$ olduğundan önce $B$'nin ölçülebilirlik ispatı gelir:

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (μ : Measure Ω) [IsFiniteMeasure μ]
    (A B : Set Ω) (hA : MeasurableSet A) (hB : MeasurableSet B) :
    μ[A | B] = (μ B)⁻¹ * μ[B | A] * μ A := by
  exact cond_eq_inv_mul_cond_mul hB hA μ
```

İfade $\mu(B)$'yi paydada tutar. @thm:bayes bir adım daha ileri gider ve $\mathbb{P}(B)$'yi toplam olasılık kuralıyla $\mathbb{P}(B \mid A) \, \mathbb{P}(A) + \mathbb{P}(B \mid A^c) \, \mathbb{P}(A^c)$ olarak yazar. Lean ifadesi ayrıca $\mu(B) > 0$ varsayımına da ihtiyaç duymaz: $\mu(B) = 0$ olduğunda koşullu ölçü sıfır ölçüsüdür ve iki taraf da $0$'dır.
:::

::: solution exr:cp-secretary-sim
Aşağıdaki program, Go'nun `math/rand/v2` paketiyle rastgele bir sıra çeker ve kuralı oynar. $n - 1$ sırası en iyi adayı temsil eder. Fonksiyon, kuralın en iyi adayı kabul ettiği sıraların oranını döndürür.

```go file=examples/P1/secretary/secretary.go region=simulate
wins := 0
perm := make([]int, n)
for t := 0; t < trials; t++ {
    for i := range perm {
        perm[i] = i // the ranks 0, ..., n-1; n-1 is the best candidate
    }
    rng.Shuffle(n, func(i, j int) { perm[i], perm[j] = perm[j], perm[i] })
    best := -1 // the best rank among the first r candidates
    for i := 0; i < r; i++ {
        best = max(best, perm[i])
    }
    for i := r; i < n; i++ {
        if perm[i] > best { // the first candidate better than each earlier one
            if perm[i] == n-1 {
                wins++
            }
            break
        }
    }
}
return float64(wins) / float64(trials)
```

$n = 100$ ve her $r$ için $10^6$ sıra ile, $r = 10, 20, \dots, 90$ için kestirimler yaklaşık $0.23$, $0.33$, $0.36$, $0.37$, $0.35$, $0.31$, $0.25$, $0.18$ ve $0.10$'dur. Bunların en iyisi $r = 40$'tır ve $r = 37$'ye yakındır. @exr:cp-secretary içindeki kesin formül, tüm $r$ değerleri içinde en büyük değer olan $P_{100}(37) \approx 0.3710$ sonucunu ve $P_{100}(40) \approx 0.3695$ sonucunu verir. $10^6$ sıra ile bir kestirimin hatası yaklaşık $0.0005$'tir, bu yüzden simülasyon $r = 36$, $37$ ve $38$'i birbirinden ayıramaz: kesin değerleri $0.0003$'ten az farklıdır.
:::

::: hint exr:cp-blocks
1. Sonlu sayıda $k_1 < \dots < k_m$ indisi alın. $F_{k_1} \cap \dots \cap F_{k_m}$ kesişimi, $I_{k_j}$ kümelerinin birleşimindeki $i$ indisleri için $E_i$ olaylarının kesişimidir. Birleşim ayrıktır, bu yüzden $E_i$ olayları için çarpım kuralı her $k_j$ için bir çarpıma ayrılır ve bunların her biri $\mathbb{P}(F_{k_j})$'dir.
2. Farklı tuş vuruşları için $\{\text{vuruş } i = c\}$ olayları, modele göre karşılıklı bağımsızdır. Her $A_k$, $I_k = \{4k - 3, \dots, 4k\}$ bloğu için $F_k$'dir.
3. İki hilesiz madenî para atın, $E_i$ “$i$ numaralı para tura gelir” olayı olsun ve $I_1 = \{1\}$ ile $I_2 = \{1, 2\}$ alın. O zaman $F_2 \subseteq F_1$ olur ve $\mathbb{P}(F_1 \cap F_2) = 1/4 \ne 1/8$.
:::

::: hint exr:cp-runs
1. Atışları 10'luk ayrık bloklara bölün. “$k$ numaralı blok tamamen tura” olayları @exr:cp-blocks gereğince karşılıklı bağımsızdır, her birinin olasılığı $2^{-10}$'dur ve toplamları sonsuzdur.
2. $\mathbb{P}(B_n) = 2^{-n}$, yakınsak bir geometrik seridir. Birinci lemmayı kullanın. Bağımsızlık gerekmez.
3. Evet. $n^2 + \log_2 n < (n + 1)^2$ olduğundan bloklar ayrıktır. Ve $\mathbb{P}(C_n) = 2^{-\lfloor \log_2 n \rfloor} \ge 1/n$, bu yüzden toplam harmonik seriyle karşılaştırılarak ıraksar.
:::

::: hint exr:cp-triple-product
1. $A = \{1, 2, 3, 4\}$, $B = \{1, 2, 3, 5\}$ ve $C = \{1, 6, 7, 8\}$ kümelerini deneyin.
2. Yeterlilik (“if”) yönü için bir alt aile seçin ve onun dışındaki indisler için $A_i$ ya da $A_i^c$ seçimleri üzerinden çarpım kuralını toplayın. Bu çarpımların her toplamı çarpanlarına ayrılır ve her $\mathbb{P}(A_i) + \mathbb{P}(A_i^c)$ çarpanı 1'dir. Gereklilik (“only if”) yönü için @prop:cp-independent-complements kullanın.
:::

::: hint exr:cp-conditional-independence
1. Toplam olasılık kuralına göre $\mathbb{P}(H_1) = \mathbb{P}(H_2) = (p + q)/2$ ve $\mathbb{P}(H_1 \cap H_2) = (p^2 + q^2)/2$.
2. $\frac{p^2 + q^2}{2} - \left(\frac{p + q}{2}\right)^2 = \left(\frac{p - q}{2}\right)^2$.
3. $\mathbb{P}(H_2 \mid H_1) = 0.53/0.7 \approx 0.757$, yani $0.7$'den fazladır. Bir tura, daha sık tura gösteren paranın lehine bir kanıttır.
:::

::: hint exr:cp-limsup-bounds
1. $\omega$, $n$'den itibaren her $A_k$ içinde bulunuyorsa $\bigcap_{k \ge n} A_k$ içindedir. Tümleyen için De Morgan kurallarını iki kez kullanın.
2. $\bigcap_{k \ge n} A_k \subseteq A_n$ ve $\bigcap_{k \ge n} A_k$ kümeleri $\liminf A_n$ kümesine artarak yaklaşır. İlk eşitsizlik için aşağıdan sürekliliği, son eşitsizlik için tümleyenleri kullanın.
3. $U$, $[0, 1]$ üzerinde düzgün olsun; çift $n$ için $A_n = \{U \le 1/2\}$ ve tek $n$ için $A_n = \{U \ge 1/4\}$ alın. Dört sayı $1/4$, $1/2$, $3/4$ ve $1$'dir.
:::

::: hint exr:cp-secretary
1. Kural, $r$'inci yerden sonra gelen ve kendinden önceki bütün adayları geçen ilk adayı kabul eder. En iyi aday $i > r$ yerindeyse, kural $i$'inci yere yalnızca $r + 1$ ile $i - 1$ arasındaki yerlerde kendinden öncekilerin hepsini geçen bir aday yoksa ulaşır. Bu, ancak ve ancak ilk $i - 1$ adayın en iyisi ilk $r$ aday arasındaysa gerçekleşir.
2. En iyi aday $i$'inci yerde $1/n$ olasılıkla bulunur. Bu verildiğinde, ilk $i - 1$ adayın en iyisi o $i - 1$ yerin her birinde aynı olasılıkla bulunur, bu yüzden $r/(i-1)$ olasılıkla ilk $r$ içindedir.
3. $P_4(1) = \frac{1}{4}(1 + \frac{1}{2} + \frac{1}{3}) = \frac{11}{24}$, $P_4(2) = \frac{10}{24}$, $P_4(3) = \frac{6}{24}$ ve $r = 0$ olan kural $\frac{6}{24}$ olasılıkla kazanır.
4. $\sum_{i=r+1}^{n} \frac{1}{i-1}$ toplamı, $\int_{x}^{1} \frac{dt}{t} = -\ln x$ için bir Riemann toplamıdır. $-x \ln x$ ifadesinin türevi $-\ln x - 1$'dir ve $x = 1/e$ noktasında sıfırdır, oradaki değer de $1/e$'dir.
5. Ferguson'un derlemesi [@ferguson1989] bu akıl yürütmeyi geriye doğru tümevarımla verir.
:::
