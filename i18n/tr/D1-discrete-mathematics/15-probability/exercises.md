---
title: Alıştırmalar
source: content/D1-discrete-mathematics/15-probability/exercises.md
source_hash: "cc3c9436"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:dp-counting {level=1}
Düzgün bir uzayda sayarak her olasılığı bulun. Sonuçların ne olduğunu söyleyin.

1. Üç hilesiz zarda üç farklı sayı gelir.
2. 52 kartlık bir desteden çekilen 5 kartlık bir elde tam iki as vardır.
3. $\{a, b, c\}$ üzerinde rastgele seçilen 6 uzunluğundaki bir kelime her harfi iki kez kullanır.
4. $1, \dots, 10$ sayılarının rastgele bir permütasyonu 1'i 2'den önce koyar.
:::

::: exercise exr:dp-dice-events {level=1}
İki hilesiz zar atılıyor. $A$ “kırmızı zar çifttir”, $B$ “toplam çifttir”, $C$ de “toplam en az 10'dur” olayı olsun.

1. $\mathbb{P}(A)$, $\mathbb{P}(B)$, $\mathbb{P}(C)$, $\mathbb{P}(C \mid A)$ ve $\mathbb{P}(A \mid C)$ değerlerini bulun.
2. $A, B$ ve $A, C$ ve $B, C$ ikililerinden hangileri bağımsızdır?
3. $D$ “mavi zar çifttir” olayı olsun. $A$, $B$ ve $D$ ikişer ikişer bağımsız mıdır? Bağımsız mıdır?
:::

::: exercise exr:dp-expectation-small {level=1}
1. Hilesiz bir para, tura gelene ya da 3 kez atılana kadar atılıyor. Atış sayısının dağılımını ve ortalamasını bulun.
2. $M$, iki hilesiz zardaki sayıların büyüğü olsun. $k = 1, \dots, 6$ için $\mathbb{P}(M \le k)$ değerini bulun, sonra @prop:dp-tail-sum önermesiyle $\mathbb{E}[M]$'yi bulun.
3. İki hilesiz zarın toplamının varyansını bulun.
:::

::: exercise exr:dp-binomial-small {level=1}
Çoktan seçmeli bir testte 10 soru var ve her sorunun 4 seçeneğinden biri doğru. Bir öğrenci her cevabı rastgele tahmin ediyor.

1. En az 8 doğru cevap verme olasılığını bulun.
2. Doğru cevap sayısının beklenen değerini ve varyansını bulun.
3. En az 8 doğru cevap verme olasılığını Chebyshev eşitsizliğiyle sınırlayın ve madde 1 ile karşılaştırın.
:::

::: exercise exr:dp-bayes-tests {level=2}
@ex:dp-test örneğinde sonucu pozitif çıkan kişi testi ikinci kez yaptırıyor; sağlık durumu verildiğinde iki sonuç bağımsızdır.

1. İki pozitif sonuç verildiğinde kişinin hasta olma olasılığını bulun.
2. İlk pozitif sonuçtan sonraki hastalık olasılığının ikinci test için doğru “önsel” olduğunu gösterin: Bayes kuralında $0.01$ yerine $\mathbb{P}(I \mid T) \approx 0.161$ alınırsa madde 1'in cevabı çıkar.
3. Hastalık olasılığının $0.99$'u geçmesi için art arda kaç pozitif sonuç gerekir?
:::

::: exercise exr:dp-monty-random {level=2}
Monty Hall oyununu değiştirin: sunucu arabanın nerede olduğunu bilmiyor. Seçmediğiniz iki kapıdan birini rastgele, her birini $1/2$ olasılıkla seçerek açıyor. Sunucunun arkasında keçi olan bir kapı açtığı verildiğinde, kapı değiştirmenin kazanma olasılığını bulun. @fig:monty-hall içindeki resimle farkı açıklayın.
:::

::: exercise exr:dp-fixed-points {level=2}
$\{1, \dots, n\}$ kümesinin bir $\sigma$ permütasyonu düzgün rastgele seçiliyor. Sabit nokta, $\sigma(i) = i$ olan bir $i$'dir.

1. Sabit noktaların beklenen sayısının her $n \ge 1$ için 1 olduğunu ispatlayın.
2. Varyansının $n \ge 2$ için 1 olduğunu ispatlayın. (İpucu: göstergelerden oluşan bir toplamın karesini çift toplam olarak yazın.)
3. En az 4 sabit nokta olma olasılığının en çok $1/9$ olduğunu Chebyshev eşitsizliğiyle gösterin.
4. @prop:ie-derangement-limit gereğince hiç sabit nokta olmaması olasılığı $1/e \approx 0.368$'e yakınsar. Bu, madde 1 ve 2 ile tutarlı mıdır?
:::

::: exercise exr:dp-chebyshev-dice {level=2}
$S$, 100 hilesiz zarın toplamı olsun.

1. $\mathbb{E}[S]$ ve $\operatorname{Var}(S)$ değerlerini bulun.
2. $\mathbb{P}(\lvert S - 350 \rvert \ge 50)$ olasılığını Chebyshev eşitsizliğiyle sınırlayın.
3. $n$ zar için $S/n$ ortalamasının $7/2$'den en az $\varepsilon$ kadar sapmasının olasılığının en çok $35/(12 n \varepsilon^2)$ olduğunu gösterin.
:::

::: exercise exr:dp-simulate {level=2 compute=true}
`examples/D1/simulate` programını kullanın ya da tohumlu bir üreteçle kendi programınızı yazın.

1. $n = 10, 20, 23, 30, 40, 50$ kişi için, her durumda $T = 100\,000$ çalıştırmayla ortak doğum günü olasılığını tahmin edin ve @eq:dp-birthday ile karşılaştırın.
2. $n = 10, 50, 100$ için kupon toplayıcı probleminde $\mathbb{E}[T]$'yi tahmin edin ve $n H_n$ ile karşılaştırın.
3. @eq:dp-simulation-error gereğince madde 1'de ne büyüklükte bir hata beklersiniz? Tahminleriniz uyuşuyor mu?
:::

::: exercise exr:dp-lean-linearity {level=2 lean=true}
Lean'de sonlu bir olasılık uzayını, `[Fintype Ω]` koşullu bir `Ω` tipi ve bir ağırlık fonksiyonu `p : Ω → ℚ` olarak modelleyin ve şunu tanımlayın:

```lean
def expect {Ω : Type} [Fintype Ω] (p : Ω → ℚ) (X : Ω → ℚ) : ℚ := ∑ ω, p ω * X ω
```

1. `expect p (X + Y) = expect p X + expect p Y` eşitliğini ispatlayın. (`Finset.sum_add_distrib` ve `mul_add` kullanın.)
2. `expect p (fun ω => c * X ω) = c * expect p X` eşitliğini ispatlayın. (`Finset.mul_sum` kullanın.)
3. `A : Finset Ω` için `fun ω => if ω ∈ A then 1 else 0` gösterge fonksiyonunun beklenen değerinin `∑ ω ∈ A, p ω` olduğunu ispatlayın.
4. Üç ispattan hangisi $p \ge 0$ ve $\sum p = 1$ koşullarını kullanır?
:::

::: lean exr:dp-lean-linearity
:::

::: exercise exr:dp-coupon-tail {level=3}
$n$ çeşit kuponlu kupon toplayıcı probleminde, bir $c > 0$ sayısı için $t = \lceil n \ln n + c n \rceil$ olsun.

1. $t$ kutudan sonra $i$ numaralı çeşidin eksik olma olasılığının $(1 - 1/n)^t \le e^{-t/n}$ olduğunu gösterin.
2. $t$ kutudan sonra en az bir çeşidin eksik olma olasılığının en çok $e^{-c}$ olduğunu birleşim sınırıyla gösterin.
3. $n = 100$ için eksik çeşit olasılığını en çok $0.01$ yapmak kaç kutu gerektirir? $\mathbb{E}[T] = 100 H_{100} \approx 519$ ile karşılaştırın.
:::

::: exercise exr:dp-cut-greedy {level=3}
1. Bir $G$ çizgesinin köşelerinden oluşan herhangi bir $S$ kümesiyle başlayın. Kendi tarafında öbür taraftakinden daha çok komşusu olan bir köşe bulunduğu sürece, böyle bir köşeyi öbür tarafa taşıyın. Bu sürecin durduğunu ve ayrıtların en az yarısını içeren bir kesimle bittiğini ispatlayın.
2. Her çizgenin, ayrıtlarının en az yarısını içeren iki parçalı bir alt çizgesi olduğu sonucunu çıkarın.
3. $K_{2k}$ çizgesinin $k^2$ ayrıtlı bir kesimi olduğunu ve $k^2 / \binom{2k}{2} \to 1/2$ olduğunu ispatlayın. Yani @prop:large-cut önermesindeki $1/2$ sabiti iyileştirilemez.
:::

::: exercise exr:dp-independent-order {level=3}
$G$, dereceleri $d(v)$ olan $n$ köşeli bir çizge olsun. Köşeleri düzgün rastgele sıralayın; $I$ bütün komşularından önce gelen köşelerin kümesi olsun.

1. $I$'nın bir bağımsız küme olduğunu ispatlayın.
2. $\mathbb{P}(v \in I) = 1/(d(v) + 1)$ olduğunu ispatlayın ve $G$ çizgesinin en az $\sum_v 1/(d(v) + 1)$ köşeli bir bağımsız kümesi olduğu sonucunu çıkarın.
3. $n$ köşeli ve ortalama derecesi $d$ olan bir çizgenin en az $n/(d + 1)$ köşeli bir bağımsız kümesi olduğu sonucunu çıkarın. ($\sum_v 1/(d(v) + 1) \ge n^2 / \sum_v (d(v) + 1)$ olduğunu kullanın; bu, Cauchy ve Schwarz'ın bir eşitsizliğidir.)
:::

::: exercise exr:dp-quicksort {level=4}
Rastgele hızlı sıralama, herhangi bir sırayla verilen $z_1 < z_2 < \dots < z_n$ olan $n$ farklı sayıyı sıralar. Listesinden düzgün rastgele bir pivot seçer, pivotu öteki her elemanla karşılaştırır, sonra daha küçük elemanları ve daha büyük elemanları yeni rastgele pivotlarla aynı biçimde sıralar. $C$, karşılaştırma sayısı olsun.

1. $i < j$ olmak üzere $z_i$ ve $z_j$ elemanlarının neden en çok bir kez karşılaştırıldığını ve neden ancak ve ancak $\{z_i, z_{i+1}, \dots, z_j\}$ kümesinden seçilen ilk pivot $z_i$ ya da $z_j$ ise karşılaştırıldıklarını açıklayın.
2. $z_i$ ve $z_j$ elemanlarının $2/(j - i + 1)$ olasılıkla karşılaştırıldığı sonucunu çıkarın.
3. $\mathbb{E}[C] = 2(n + 1) H_n - 4n$ olduğunu ispatlayın ve bunu $n = 2$ ve $n = 3$ için kontrol edin.
4. Bölüm 16'daki $H_n$ sınırlarıyla $\mathbb{E}[C] = 2n \ln n + O(n)$ olduğu sonucunu çıkarın ve `examples/D1/simulate` içindeki `QuickCompares` simülasyonuyla karşılaştırın.
:::

## Konuşalım

- Doğruluğu $\%95$ olan bir testin pozitif sonucu, altı seferden ancak birinde hastalık anlamına gelebilir (@ex:dp-test). Bir doktorun böyle bir sonucu hastaya nasıl açıklaması gerektiğini ve hastanın ek olarak hangi bilgiye ihtiyaç duyduğunu tartışın.
- Olasılıksal yöntem iyi çizgelerin var olduğunu ispatlar ama bir tanesini göstermez. Nesneyi kurmayan bir varlık ispatının tatmin edici olup olmadığını, örnek olarak @prop:dp-random-graph ile tartışın.
- Bir simülasyon hata payı olan bir sayı, bir formül ise kesin bir sayı verir. Her birinin ne zaman daha yararlı olduğunu, örnek olarak doğum günü problemi ve kupon toplayıcı problemiyle tartışın.
