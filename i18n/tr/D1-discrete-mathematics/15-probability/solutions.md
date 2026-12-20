---
title: Çözümler
source: content/D1-discrete-mathematics/15-probability/solutions.md
source_hash: "64cb66e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dp-spaces
1. Sayılar 36 sonucun 6'sında aynıdır, bu yüzden $30/36 = 5/6$ olasılıkla farklıdır. 2, 3 ve 4 toplamları $1 + 2 + 3 = 6$ sonuçtan gelir ve olasılıkları $1/6$'dır.
2. $p(c) = 1 - 1/2 - 1/3 = 1/6$ ve $\mathbb{P}(\{a, c\}) = 1/2 + 1/6 = 2/3$.
3. @prop:dp-rules önermesinin 5. maddesi gereğince $\mathbb{P}(A \cap B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cup B) \ge 0.6 + 0.7 - 1 = 0.3$.
:::

::: answer chk:dp-conditional
1. 8 toplamı $(2, 6), (3, 5), (4, 4), (5, 3), (6, 2)$ olmak üzere 5 sonuçtan gelir, bu yüzden cevap $1/5$'tir.
2. $\mathbb{P}(\text{kırmızı}_1 \mid \text{kırmızı}_2) = (6/20) / (3/5) = 1/2$.
3. $\mathbb{P}(I \mid T) = 0.095 / (0.095 + 0.045) \approx 0.679$.
:::

::: answer chk:dp-independence
1. Evet: $\mathbb{P}(\text{kupa}) = 1/4$, $\mathbb{P}(\text{as}) = 1/13$ ve kupa asının olasılığı $1/52 = \frac{1}{4} \cdot \frac{1}{13}$'tür.
2. $0 \le \mathbb{P}(A \cap B) \le \mathbb{P}(A) = 0$, bu yüzden $\mathbb{P}(A \cap B) = 0 = \mathbb{P}(A) \, \mathbb{P}(B)$.
3. Hayır. $\mathbb{P}(A \cap B) = 0$ ama $\mathbb{P}(A) \, \mathbb{P}(B) > 0$.
:::

::: answer chk:dp-expectation
1. $0 \cdot \frac14 + 1 \cdot \frac12 + 2 \cdot \frac14 = 1$.
2. Doğrusallığa göre $10 \cdot \frac16 = \frac53$.
3. $\mathbb{E}[X^2] = (1 + 4 + 9 + 16 + 25 + 36)/6 = 91/6 \approx 15.17$ ve $\mathbb{E}[X]^2 = 49/4 = 12.25$. İkisi birbirinden farklıdır; aradaki fark varyanstır.
:::

::: answer chk:dp-variance
1. $100 \cdot \frac12 \cdot \frac12 = 25$.
2. $\mathbb{P}(X \ge 10) \le 2/10 = 1/5$.
3. $1/(4T \cdot 0.005^2) \le 0.05$ olmalıdır, bu yüzden $T \ge 200\,000$.
:::

::: answer chk:dp-trials
1. $\binom{6}{3}/2^6 = 20/64 = 5/16$ ve $1 - 2^{-6} = 63/64$.
2. $\binom{n}{2} \ge 365$ olmalıdır, yani $n(n - 1) \ge 730$. $27 \cdot 26 = 702$ ve $28 \cdot 27 = 756$ olduğu için cevap $n = 28$'dir.
3. $4 H_4 = 4 \cdot \frac{25}{12} = \frac{25}{3} \approx 8.33$.
:::

::: answer chk:dp-method
1. $K_4$'ün 6 ayrıtı vardır, bu yüzden en az 3 ayrıtlı bir kesimi vardır. İki köşeden oluşan $S$ kümesi 4 ayrıtlı bir kesim verir.
2. $\binom{4}{4} \, 2^{1 - 6} = 1/32$.
3. Bütün değerler en çok 2 olsaydı, @def:expectation-finite gereğince ortalama da en çok 2 olurdu.
:::

## Alıştırmalar

::: solution exr:dp-counting
1. Sonuçlar $6^3 = 216$ üçlüdür. Bunların $6 \cdot 5 \cdot 4 = 120$ tanesinde üç farklı sayı çıkar, bu yüzden olasılık $5/9$'dur.
2. Sonuçlar $\binom{52}{5}$ eldir. 4 astan 2'sini ve öteki 48 karttan 3'ünü seçin: $\binom{4}{2} \binom{48}{3} / \binom{52}{5} = 103\,776 / 2\,598\,960 \approx 0.040$.
3. Sonuçlar $3^6 = 729$ kelimedir. @thm:multinomial-count gereğince $6!/(2!\,2!\,2!) = 90$ kelime her harfi iki kez kullanır, bu yüzden olasılık $90/729 = 10/81$'dir.
4. 1 ve 2 değerlerini değiş tokuş etmek, 1'in 2'den önce geldiği permütasyonlarla 2'nin 1'den önce geldiği permütasyonlar arasında bir bire bir eşlemedir. Bu yüzden olasılık $1/2$'dir.
:::

::: solution exr:dp-dice-events
1. $\mathbb{P}(A) = \mathbb{P}(B) = 1/2$. 10, 11, 12 toplamları $3 + 2 + 1 = 6$ sonuçtan gelir, bu yüzden $\mathbb{P}(C) = 1/6$. $A \cap C$ olayı $\{(4, 6), (6, 4), (6, 5), (6, 6)\}$ kümesidir, bu yüzden $\mathbb{P}(C \mid A) = (4/36)/(1/2) = 2/9$ ve $\mathbb{P}(A \mid C) = 4/6 = 2/3$.
2. $A \cap B$ “iki zar da çift” olayıdır ve $9/36 = 1/4 = \mathbb{P}(A) \, \mathbb{P}(B)$: bağımsız. $\mathbb{P}(A \cap C) = 4/36$ ama çarpım $3/36$'dır: bağımsız değil. $B \cap C$ “toplam 10 ya da 12” olayıdır, olasılığı $4/36$'dır, çarpım ise $3/36$'dır: bağımsız değil.
3. $A \cap B$, $A \cap D$ ve $B \cap D$ olaylarının her biri “iki zar da çift” olayıdır ve olasılığı $1/4$'tür, bu yüzden üç olay ikişer ikişer bağımsızdır. $A \cap B \cap D$ de “iki zar da çift” olayıdır ve olasılığı $1/4 \ne 1/8$'dir, bu yüzden olaylar bağımsız değildir.
:::

::: solution exr:dp-expectation-small
1. Atış sayısı $N$ için $\mathbb{P}(N = 1) = 1/2$, $\mathbb{P}(N = 2) = 1/4$ ve $\mathbb{P}(N = 3) = 1/4$'tür, çünkü üçüncü atış, ne gelirse gelsin, iki yazıdan sonra yapılır. Böylece $\mathbb{E}[N] = 1/2 + 2/4 + 3/4 = 7/4$.
2. İki zar da en çok $k$ gösterirse $M \le k$ olur, bu yüzden $\mathbb{P}(M \le k) = k^2/36$. @prop:dp-tail-sum gereğince $\mathbb{E}[M] = \sum_{k=0}^{5} (1 - k^2/36) = 6 - 55/36 = 161/36 \approx 4.47$.
3. İki zar bağımsızdır ve her birinin varyansı $35/12$'dir, bu yüzden @prop:dp-variance-rules gereğince toplamın varyansı $35/6$'dır.
:::

::: solution exr:dp-binomial-small
1. Doğru cevap sayısı $X$'in dağılımı, $n = 10$ ve $q = 1/4$ olan binom dağılımıdır. Bu yüzden $\mathbb{P}(X \ge 8) = \bigl(\binom{10}{8} 3^2 + \binom{10}{9} 3 + 1\bigr)/4^{10} = 436/1\,048\,576 \approx 0.00042$.
2. Ortalama $10/4 = 2.5$, varyans $10 \cdot \frac14 \cdot \frac34 = 1.875$'tir.
3. $X \ge 8$ ise $\lvert X - 2.5 \rvert \ge 5.5$ olur, bu yüzden Chebyshev eşitsizliği $\mathbb{P}(X \ge 8) \le 1.875/5.5^2 \approx 0.062$ verir. Sınır doğrudur, ama gerçek değerin yaklaşık 150 katıdır.
:::

::: solution exr:dp-bayes-tests
1. Sağlık durumu verildiğinde iki sonuç bağımsızdır, bu yüzden $\mathbb{P}(TT \mid I) = 0.95^2$ ve $\mathbb{P}(TT \mid I^c) = 0.05^2$. @thm:bayes-finite gereğince $\mathbb{P}(I \mid TT) = 0.009025/(0.009025 + 0.002475) \approx 0.785$.
2. $0.161$ önsel olasılığıyla Bayes kuralı yine $0.95 \cdot 0.161 / (0.95 \cdot 0.161 + 0.05 \cdot 0.839) \approx 0.785$ verir.
3. $I$ için Bayes kuralını $I^c$ için Bayes kuralına bölün. $\mathbb{P}(I \mid \cdot)/\mathbb{P}(I^c \mid \cdot)$ bahis oranı $1/99$ ile başlar ve her pozitif sonuç onu $0.95/0.05 = 19$ ile çarpar. Bahis oranı 99'u geçtiğinde, yani $19^k > 9801$ olduğunda olasılık $0.99$'u geçer. $19^3 = 6859$ ve $19^4 = 130\,321$ olduğu için dört pozitif sonuç gerekir.
:::

::: solution exr:dp-monty-random
1 numaralı kapıyı seçtiğinizi varsayalım. Açılan kapının 2 ya da 3 olduğu altı (arabanın yeri, açılan kapı) ikilisinin her birinin olasılığı $\frac13 \cdot \frac12 = \frac16$'dır. Sunucu bunların dördünde keçi gösterir: araba 1 numaralı kapının arkasındadır (iki durum), 2 numaralı kapının arkasındadır ve 3 açılmıştır, ya da 3 numaralı kapının arkasındadır ve 2 açılmıştır. Kapı değiştirmek son ikisinde kazanır. Bu yüzden cevap $(2/6)/(4/6) = 1/2$'dir. @fig:monty-hall içindeki resimde sunucu arabanın olduğu kapıyı hiç açmaz, bu yüzden seçimi bilgi taşır. Burada ise sunucu arabayı da gösterebilirdi. Açtığı kapının arkasındaki keçi, arabayı göstermiş olacağı iki durumu dışarıda bırakır ve bu iki durumun ikisinde de araba sizin kapınızın arkasında değildi.
:::

::: solution exr:dp-fixed-points
1. $A_i$, $\sigma(i) = i$ olayı olsun. $i$'yi sabit bırakan $(n - 1)!$ permütasyon vardır, bu yüzden $\mathbb{P}(A_i) = 1/n$. @eq:dp-count-mean gereğince ortalama $n \cdot \frac1n = 1$'dir.
2. $X = \sum_i \chi_{A_i}$ olsun. $\chi_{A_i}^2 = \chi_{A_i}$ olduğu için $X^2 = \sum_i \chi_{A_i} + \sum_{i \ne j} \chi_{A_i \cap A_j}$. $i \ne j$ için $i$ ve $j$'yi sabit bırakan $(n - 2)!$ permütasyon vardır, bu yüzden $\mathbb{E}[X^2] = 1 + n(n - 1) \cdot \frac{(n-2)!}{n!} = 2$. @prop:dp-variance-rules gereğince $\operatorname{Var}(X) = 2 - 1 = 1$.
3. $X \ge 4$ ise $\lvert X - 1 \rvert \ge 3$ olur ve @thm:chebyshev-finite gereğince bunun olasılığı en çok $1/3^2 = 1/9$'dur.
4. Evet. Ortalaması 1, varyansı 1 olan bir rastgele değişken, $0.37$'ye yakın bir olasılıkla 0 olabilir; $X$'in en az 2 olan değerleri sıfırları dengeler.
:::

::: solution exr:dp-chebyshev-dice
1. Doğrusallığa göre $\mathbb{E}[S] = 100 \cdot \frac72 = 350$. Zarlar bağımsızdır, bu yüzden $\operatorname{Var}(S) = 100 \cdot \frac{35}{12} \approx 291.7$.
2. $\mathbb{P}(\lvert S - 350 \rvert \ge 50) \le 291.7/2500 \approx 0.117$.
3. @prop:dp-variance-rules gereğince $S/n$'nin ortalaması $7/2$, varyansı $\frac{1}{n^2} \cdot n \cdot \frac{35}{12} = \frac{35}{12 n}$'dir. @thm:chebyshev-finite teoremini $t = \varepsilon$ ile uygulayın.
:::

::: solution exr:dp-simulate
Tohum 1 ile yapılan bir çalıştırma şu sayıları verdi; sizinkiler biraz farklı olacaktır.

1. $n = 10, 20, 23, 30, 40, 50$ için tahminler $0.1168$, $0.4117$, $0.5078$, $0.7058$, $0.8909$ ve $0.9700$ oldu. @eq:dp-birthday eşitliğinden bulunan kesin değerler $0.1169$, $0.4114$, $0.5073$, $0.7063$, $0.8912$ ve $0.9704$'tür.
2. Her biri için 10 000 çalıştırmayla ortalamalar $29.37$, $224.61$ ve $518.04$ oldu; $n H_n$ değerleri ise $29.29$, $224.96$ ve $518.74$'tür.
3. Tahminin varyansı $p(1 - p)/T \le 1/(4T)$'dir, bu yüzden $T = 100\,000$ için standart sapması en çok $0.0016$'dır. Chebyshev eşitsizliği, $0.007$ ya da daha büyük bir hatanın olasılığının en çok $0.05$ olduğunu söyler. 1. maddedeki bütün hatalar $0.001$'in altındadır.
:::

::: solution exr:dp-lean-linearity
1. Tanımı açın, çarpımı toplam üzerine dağıtın ve toplamı ayırın:

```lean
theorem expect_add {Ω : Type} [Fintype Ω] (p : Ω → ℚ) (X Y : Ω → ℚ) :
    expect p (X + Y) = expect p X + expect p Y := by
  simp [expect, mul_add, Finset.sum_add_distrib]
```

2. Sabiti `Finset.mul_sum` ile toplamın dışına çıkarın ve terimleri karşılaştırın:

```lean
theorem expect_smul {Ω : Type} [Fintype Ω] (p : Ω → ℚ) (c : ℚ) (X : Ω → ℚ) :
    expect p (fun ω => c * X ω) = c * expect p X := by
  unfold expect
  rw [Finset.mul_sum]
  apply Finset.sum_congr rfl
  intro ω _
  ring
```

3. $p(\omega) \cdot 1$ terimi $A$ üzerinde kalır, $p(\omega) \cdot 0$ terimi $A$ dışında yok olur:

```lean
theorem expect_indicator {Ω : Type} [Fintype Ω] [DecidableEq Ω] (p : Ω → ℚ) (A : Finset Ω) :
    expect p (fun ω => if ω ∈ A then 1 else 0) = ∑ ω ∈ A, p ω := by
  unfold expect
  simp only [mul_ite, mul_one, mul_zero]
  rw [Finset.sum_ite_mem, Finset.univ_inter]
```

4. Hiçbiri. Doğrusallık sonlu toplamlar hakkında bir olgudur ve her ağırlık fonksiyonu için geçerlidir. $p \ge 0$ ve $\sum p = 1$ koşulları $\mathbb{P}(\Omega) = 1$ için ve @prop:dp-markov gibi eşitsizlikler için önemlidir.
:::

::: hint exr:dp-coupon-tail
Her kutu, bağımsız olarak $1 - 1/n$ olasılıkla $i$ numaralı çeşidi içermez; ayrıca $1 - x \le e^{-x}$'tir. 2. madde için $n$ sınırı toplayın: $n e^{-t/n} \le n e^{-\ln n - c} = e^{-c}$. 3. madde için $c = \ln 100$ alın; bu, $t = \lceil 200 \ln 100 \rceil = 922$ kutu verir, yani beklenen değerin neredeyse iki katı.
:::

::: hint exr:dp-cut-greedy
Her hamle kesime en az bir ayrıt ekler ve kesimin en çok $m$ ayrıtı vardır, bu yüzden süreç durur. Sonunda her köşenin ayrıtlarının en az yarısı kesimdedir. Bütün köşeler üzerinden toplayın: toplam her kesim ayrıtını iki kez sayar ve $2 \lvert \text{kesim} \rvert \ge \sum_v d(v)/2 = m$ verir. 3. madde için $K_{2k}$'nin $s$ köşeli bir $S$ kümesi, $s(2k - s) \le k^2$ ayrıtlı bir kesim verir.
:::

::: hint exr:dp-independent-order
$u$ ve $v$ komşuysa ve ikisi de $I$ içindeyse, her biri ötekinden önce gelir. 2. madde için $v$ ve onun $d(v)$ komşusu arasında her biri aynı olasılıkla ilk olur. Sonra @eq:dp-count-mean eşitliğini ve @prop:dp-first-moment önermesinin 1. maddesini kullanın.
:::

::: hint exr:dp-quicksort
$\{z_i, \dots, z_j\}$ kümesinden bir pivot seçilene kadar bu sayılar tek bir listede birlikte kalır. Bu ilk pivot $z_i$ ile $z_j$'nin ikisinden de farklıysa ve aralarında kalıyorsa, onları kalıcı olarak ayırır. $j - i + 1$ sayının her birinin bu ilk pivot olma olasılığı aynıdır. 3. madde için ikilileri $d = j - i + 1$ değerine göre gruplayın: belirli bir $d$ için $n - d + 1$ ikili vardır ve $\sum_{d=2}^{n} (n + 1 - d) \cdot \frac{2}{d} = 2(n + 1)(H_n - 1) - 2(n - 1)$. `QuickCompares` programının $n = 1000$ için 2000 denemeyle yapılan bir çalıştırması $10\,987.0$ ortalamasını verdi; formülün değeri ise $2 \cdot 1001 \cdot H_{1000} - 4000 \approx 10\,985.9$'dur.
:::
