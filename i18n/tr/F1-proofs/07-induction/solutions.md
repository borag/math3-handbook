---
title: Çözümler
source: content/F1-proofs/07-induction/solutions.md
source_hash: "225af490"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ind-principle
1. $S$, $P(n)$ önermesinin doğru olduğu $n \in \mathbb{N}$ sayılarının kümesidir. @def:natural-numbers tanımındaki 4. özellik, yani tümevarım aksiyomu, $S = \mathbb{N}$ olduğunu gösterir.
2. Başlangıç adımı: $3^0 = 1 \geq 1$. Adım: $3^k \geq 2k + 1$ ise $3^{k+1} = 3 \cdot 3^k \geq 6k + 3 \geq 2k + 3 = 2(k + 1) + 1$.
3. @cor:ind-start-at-m gereğince her $n \geq 5$ için. $P(0), \dots, P(4)$ hakkında hiçbir şey ispatlamaz.
:::

::: answer chk:ind-proofs
1. $r = 3$ ve $n = 6$ ile: $(3^7 - 1)/2 = 2186 / 2 = 1093$.
2. Başlangıç adımı: $2 = 1 \cdot 2$. Adım: $k(k + 1) + 2(k + 1) = (k + 1)(k + 2)$. Tümevarımsız: $2 + 4 + \dots + 2n = 2(1 + 2 + \dots + n) = n(n + 1)$.
3. Adımda $(1 + x)^k \geq 1 + kx$ eşitsizliğini $1 + x$ ile çarpar. Bunun için $1 + x \geq 0$ gerekir.
4. $16 = 2^4$ olduğundan $(4^4 - 1)/3 = 255/3 = 85$ tromino.
:::

::: answer chk:ind-strong
1. $Q(k)$ önermesinin $P(0), \dots, P(k)$ önermelerini verdiği ve ikinci varsayımın bunları $P(k + 1)$ önermesine dönüştürdüğü tümevarım adımı.
2. 8'den itibaren: $8 = 3 + 5$, $9 = 3 + 3 + 3$, $10 = 5 + 5$ ve $7$ mümkün değildir. Adım, $k - 2$ tutarına 3 sentlik bir pul ekler, yani 3 adım geriye uzanır ve ispat için üç başlangıç adımı gerekir: 8, 9 ve 10.
3. Adım, $k - 1$ için iddia olan $2^{k-1} = 1$ eşitliğini kullanır. $k = 0$ için bu, $-1$ için iddiadır ve tümevarım hipotezinin kapsamı dışındadır. Bu yüzden adım $k = 0$ için hiçbir şey ispatlamaz ve gerçekten $2^1 = 2 \neq 1$. $k \geq 1$ için adım doğrudur, ama zincir ilk halkada kopar.
:::

::: answer chk:ind-well-ordering
1. 10, çünkü $2^9 = 512$ ve $2^{10} = 1024$.
2. Hayır: $x > 0$ için $x/2$ daha küçük bir elemandır. Evet: 0, $\{x \in \mathbb{R} : x \geq 0\}$ kümesinin en küçük elemanıdır.
3. $a = 7$ ve $b = 5$ ile: $b' = 2$ ve $2b - a = 3$. İspat için $b'\sqrt{2} = 2b - a$ gerekir ve bu eşitlik $a^2 = 2b^2$ eşitliğini kullanmıştı. Burada $49 \neq 50$ olduğundan $7/5$, $\sqrt{2}$ değildir ve $2\sqrt{2} \neq 3$.
:::

::: answer chk:ind-recursion
1. $1 + 8 + 27 + 64 = 100$ ve $1 \cdot 3 \cdot 5 \cdot 7 = 105$.
2. 0, boş toplam: $5 \leq i \leq 4$ koşulunu sağlayan hiçbir $i$ yoktur.
3. $F_{11} = 89$ ve $F_{12} = 144$. $n = 6$ için: $1 + 1 + 4 + 9 + 25 + 64 = 104 = 8 \cdot 13 = F_6 F_7$.
4. $2F_{11} - 1 = 177$.
:::

::: answer chk:ind-binomial
1. $1, 8, 28, 56, 70, 56, 28, 8, 1$.
2. $\binom{10}{3} = 10!/(3! \, 7!) = (10 \cdot 9 \cdot 8)/6 = 120$ ve $9 > 7$ olduğundan $\binom{7}{9} = 0$.
3. $x^4 + 8x^3 + 24x^2 + 32x + 16$.
4. 3 elemanlı $\binom{6}{3} = 20$ alt küme vardır ve toplam $2^6 = 64$ alt küme vardır.
:::

::: answer chk:ind-lean
1. `P 0` olan `zero` hedefi ve `ih : P k` hipoteziyle birlikte `P (k + 1)` olan `succ k ih` hedefi.
2. `k * (k + 1) + 2 * (k + 1) = (k + 1) * (k + 1 + 1)`.
3. `ℕ` içinde bölme aşağı yuvarlar, bu yüzden $/2$ içeren biçimle çalışmak daha zordur. $2 \cdot \operatorname{sumTo}(n) = n(n + 1)$ biçimi yalnızca toplama ve çarpma kullanır ve `ring` bunu halleder.
:::

## Alıştırmalar

::: solution exr:ind-closed-sums
1. Başlangıç adımı: $1 = 1 \cdot 2 \cdot 3 / 6$. Adım: $\frac{k(k+1)(2k+1)}{6} + (k + 1)^2 = \frac{(k + 1)(2k^2 + k + 6k + 6)}{6} = \frac{(k + 1)(k + 2)(2k + 3)}{6}$.
2. Başlangıç adımı: $1 = 1^2$. Adım: $\frac{k^2 (k + 1)^2}{4} + (k + 1)^3 = \frac{(k + 1)^2 (k^2 + 4k + 4)}{4} = \left( \frac{(k + 1)(k + 2)}{2} \right)^2$.
3. Başlangıç adımı: $2 = 1 \cdot 2 \cdot 3 / 3$. Adım: $\frac{k(k + 1)(k + 2)}{3} + (k + 1)(k + 2) = \frac{(k + 1)(k + 2)(k + 3)}{3}$.
:::

::: solution exr:ind-telescoping
Değerler $\tfrac12, \tfrac23, \tfrac34, \tfrac45$ olduğundan tahmin $\frac{n}{n + 1}$ olur. Başlangıç adımı: $\frac{1}{1 \cdot 2} = \frac12$. Adım: $\frac{k}{k + 1} + \frac{1}{(k + 1)(k + 2)} = \frac{k(k + 2) + 1}{(k + 1)(k + 2)} = \frac{(k + 1)^2}{(k + 1)(k + 2)} = \frac{k + 1}{k + 2}$.
:::

::: solution exr:ind-divisibility
1. Başlangıç adımı: $6^0 - 1 = 0$. Adım: $6^k - 1 = 5m$ ise $6^{k+1} - 1 = 6(6^k - 1) + 5 = 5(6m + 1)$.
2. Başlangıç adımı: $10^0 - 1 = 0$. Adım: $10^k - 1 = 9m$ ise $10^{k+1} - 1 = 10(10^k - 1) + 9 = 9(10m + 1)$.
3. Başlangıç adımı: $0^3 - 0 = 0$. Adım: $(k + 1)^3 - (k + 1) = (k^3 - k) + 3k^2 + 3k = (k^3 - k) + 3k(k + 1)$. Birinci terim, hipotez gereğince 6'nın katıdır. $k(k + 1)$ çift olduğundan $3k(k + 1)$ de 6'nın katıdır.
:::

::: solution exr:ind-compute-notation
1. $1 + 3 + 5 + 7 + 9 = 25$, $1 + 2 + 4 + 8 + 16 = 31$ ve $2^5 = 32$.
2. Değerler $\tfrac12, \tfrac13, \tfrac14, \tfrac15$ olduğundan tahmin $\frac1n$ olur. Başlangıç adımı: $1 - \frac12 = \frac12$. Adım: $\frac{1}{k} \left(1 - \frac{1}{k + 1}\right) = \frac{1}{k} \cdot \frac{k}{k + 1} = \frac{1}{k + 1}$.
3. $7!/5! = 7 \cdot 6 = 42$ ve $10!/(8! \, 2!) = (10 \cdot 9)/2 = 45$.
:::

::: solution exr:ind-pascal-rows
1. 8\. satır: $1, 8, 28, 56, 70, 56, 28, 8, 1$. 9. satır: $1, 9, 36, 84, 126, 126, 84, 36, 9, 1$. 10. satır: $1, 10, 45, 120, 210, 252, 210, 120, 45, 10, 1$. Ayrıca $\binom{10}{4} = (10 \cdot 9 \cdot 8 \cdot 7)/24 = 210$.
2. $a = 2x$ ve $b = -1$ ile: $32x^5 - 80x^4 + 80x^3 - 40x^2 + 10x - 1$.
3. $\binom{12}{3} = 220$.
:::

::: solution exr:ind-two-pow-square
1. $n = 0$ ve $n = 1$ için doğrudur ($1 > 0$ ve $2 > 1$). $n = 2, 3, 4$ için doğru değildir ($4 = 4$, $8 < 9$, $16 = 16$). $n = 5$ ve $n = 6$ için doğrudur: $32 > 25$ ve $64 > 36$.
2. Önce $k \geq 5$ için: $k^2 \geq 5k = 2k + 3k > 2k + 1$. Şimdi 5'ten başlayan tümevarım. Başlangıç adımı: $32 > 25$. Adım: $k \geq 5$ için $2^k > k^2$ ise $2^{k+1} = 2 \cdot 2^k > 2k^2 = k^2 + k^2 > k^2 + 2k + 1 = (k + 1)^2$.
:::

::: solution exr:ind-bernoulli-more
1. Başlangıç adımı: iki taraf da 1'dir. Adım: $1 + x > 0$ olduğundan
$(1 + x)^{k+1} \geq \left(1 + kx + \tfrac{k(k-1)}{2} x^2\right)(1 + x) \geq 1 + (k + 1)x + \left(\tfrac{k(k-1)}{2} + k\right) x^2 = 1 + (k + 1)x + \tfrac{(k+1)k}{2} x^2$. Burada $\tfrac{k(k-1)}{2} x^3 \geq 0$ terimini atarız.
2. @prop:bernoulli-inequality önermesinde $x = -\frac{1}{2n} \geq -1$ alın: $\left(1 - \frac{1}{2n}\right)^n \geq 1 - \frac{n}{2n} = \frac12$.
3. Madde 1'de $x = 1$ alın: $2^n \geq 1 + n + \frac{n(n - 1)}{2} = 1 + \frac{n}{2} + \frac{n^2}{2} > \frac{n^2}{4}$.
:::

::: solution exr:ind-power-laws
1. $m$'yi sabitleyin. Başlangıç adımı: $x^{m+0} = x^m = x^m \cdot 1 = x^m x^0$. Adım: $x^{m+k+1} = x^{m+k} x = x^m x^k x = x^m x^{k+1}$, tanım, hipotez ve birleşme özelliği ile.
2. Başlangıç adımı: $(x^m)^0 = 1 = x^0$. Adım: $(x^m)^{k+1} = (x^m)^k x^m = x^{mk} x^m = x^{mk + m} = x^{m(k+1)}$, madde 1 gereğince.
3. Başlangıç adımı: $1 = 1 \cdot 1$. Adım: $(xy)^{k+1} = (xy)^k (xy) = x^k y^k x y = x^{k+1} y^{k+1}$, değişme özelliği ile.
:::

::: solution exr:ind-sqrt-three
$\sqrt{3}$'ün rasyonel olduğunu varsayalım. O zaman $b\sqrt{3} \in \mathbb{N}$ olan $b \geq 1$ sayılarının $D$ kümesi boş değildir. $b$ bu kümenin en küçük elemanı ve $a = b\sqrt{3}$ olsun, yani $a^2 = 3b^2$. $1 < \sqrt{3} < 2$ olduğundan $b < a < 2b$ elde ederiz, yani $b' = a - b$ için $0 < b' < b$ olur. Bu durumda $b'\sqrt{3} = a\sqrt{3} - b\sqrt{3} = \frac{a^2}{b} - a = 3b - a$ bir doğal sayıdır ve $a < 2b$ olduğundan pozitiftir. Yani $b' \in D$ ve $b' < b$, bu bir çelişkidir. $1 < \sqrt{3}$ sınırı $b' > 0$ verir, $\sqrt{3} < 2$ ise $b' < b$ verir.
:::

::: solution exr:ind-hockey-stick
Başlangıç adımı $n = k$: @lem:ind-choose-edge gereğince $\binom{k}{k} = 1 = \binom{k+1}{k+1}$. Adım: $\sum_{i=k}^{n+1} \binom{i}{k} = \binom{n+1}{k+1} + \binom{n+1}{k} = \binom{n+2}{k+1}$, Pascal kuralı gereğince. $k = 2$ ve $n = 6$ için: $1 + 3 + 6 + 10 + 15 = 35 = \binom{7}{3}$. Elemanlar üçgenin bir köşegeni boyunca uzanır ve toplam köşegenin ucundan bir adım dışarıda durur, bu yüzden işaretler bir hokey sopası biçimi oluşturur.
:::

::: solution exr:ind-find-flaw
Adım, yalnızca $a \geq 1$ ve $b \geq 1$ olduğunda doğal sayı olan $a - 1$ ve $b - 1$ sayılarını kullanır. $k = 0$ ve $(a, b) = (1, 0)$ için $\max(a, b) = 1$ olur, ama $b - 1$, $\mathbb{N}$ içinde değildir, bu yüzden $P(0)$ uygulanamaz. $P(0) \Rightarrow P(1)$ adımı bozulur ve $P(1)$ yanlıştır.
:::

::: solution exr:ind-lean-even-sum
`odd_sum` ispatı değişmeden çalışır:

```lean
theorem even_sum (n : ℕ) :
    ∑ i ∈ Finset.range n, (2 * i + 2) = n * (n + 1) := by
  induction n with
  | zero => simp
  | succ k ih =>
    rw [Finset.sum_range_succ, ih]
    ring
```

Adımda `ring`, `k * (k + 1) + (2 * k + 2) = (k + 1) * (k + 1 + 1)` hedefini kapatır.
:::

::: solution exr:ind-fib-calls-compute
1. Sayılar $1, 1, 3, 5, 9, 15, 25, \dots$ şeklindedir ve $n = 30$ için sayı 2 692 537'dir, bu da $2F_{31} - 1$ eder. `examples/F1/recursion/recursion_test.go` test dosyası bunu $n \leq 30$ için kontrol eder.
2. `FibRec(n)` fonksiyonunun süresi, çağrı sayısı olan $2F_{n+1} - 1$ ile yaklaşık orantılıdır. Bu yüzden $n$'nin her adımında yaklaşık 1.6 katına, her 5 adımında yaklaşık 11 katına çıkar. `FibIter(35)` 35 toplama yapar, ölçülemeyecek kadar hızlıdır.
3. Bir çözüm: $n = 0$ için hiçbir şey yapmayan, aksi hâlde `move(n-1, from, via, to)` çağıran, $n$ numaralı diskin hamlesini yazdıran ve `move(n-1, via, to, from)` çağıran bir `move(n, from, to, via)` fonksiyonu. Hamle sayısı $m_n$, $m_0 = 0$ ve $m_{n+1} = 2m_n + 1$ bağıntısını sağlar, bu yüzden @sec:recursive-definitions kısmının başındaki gibi $m_n = 2^n - 1$ olur.
:::

::: hint exr:ind-tromino-count
1. Önce merkez trominoyu deliği içermeyen üç çeyreğe yerleştirin, sonra aynısını her çeyreğin içinde yapın.
2. İspat, çeyreklerin dört döşemesini ve bir merkez trominoyu kullanır: $t_1 = 1$ ve $t_{n+1} = 4t_n + 1$.
3. Kare sayısı 35'tir ve $3$, 35'i bölmez.
:::

::: hint exr:ind-stamps-three-five
2. $k + 1$ tutarını ödemek için $k - 2$ tutarını ödeyin ve 3 sentlik bir pul ekleyin. Bu yüzden üç başlangıç adımına ihtiyacınız var.
3. Bir 5 sentlik pulu iki 3 sentlik pulla ya da üç 3 sentlik pulu iki 5 sentlik pulla değiştirin.
:::

::: hint exr:ind-fibonacci-identities
1. $n$ üzerinde tümevarım, $F_{k+2} - 1 + F_{k+1} = F_{k+3} - 1$ ile.
2. Adımda $F_{k+2} F_k - F_{k+1}^2 = (F_{k+1} + F_k) F_k - F_{k+1} (F_k + F_{k-1})$ yazın ve $k$ için hipotezi kullanın.
3. İki başlangıç adımı, $n = 0$ ve $n = 1$, sonra $n$ ve $n + 1$ için özdeşlikleri toplayın.
4. Madde 3'te $m = n$ alın.
:::

::: hint exr:ind-binet
2. $n = 0$ ve $n = 1$ için kontrol edin. Adımda madde 1 gereğince $\varphi^{k+2} = \varphi^{k+1} + \varphi^k$ olur, $\psi$ için de aynısı geçerlidir.
3. İki başlangıç adımı; sonra $\varphi^{k-1} + \varphi^{k-2} = \varphi^{k-2}(\varphi + 1) = \varphi^k$.
:::

::: hint exr:ind-binary-unique
2'nin farklı kuvvetlerinin bir toplamındaki en büyük kuvvet, toplam tarafından belirlenir: $2^0 + \dots + 2^{m-1} < 2^m$ eşitsizliği gereğince, en büyük kuvveti $2^m$ olan bir toplam en az $2^m$ ve $2^{m+1}$'den küçüktür. Böylece $a_1 = b_1$ olur. Bu kuvveti iki taraftan da çıkarın ve daha küçük toplam için tümevarım hipotezini kullanın.
:::

::: hint exr:ind-lean-geometric
İlk iki yeniden yazmadan sonra hedef `2 * (∑ i ∈ Finset.range k, 3 ^ i + 3 ^ k) + 1 = 3 ^ k * 3` olur. `← ih` yeniden yazması her `3 ^ k` ifadesini `2 * (∑ i ∈ Finset.range k, 3 ^ i) + 1` ile değiştirir. Sonra iki taraf da tek bir toplamın polinomlarıdır ve `ring` bunların eşit olduğunu kontrol eder.
:::

::: hint exr:ind-am-gm
2. $A$ ve $B$ iki yarının ortalamaları olsun. $n$ durumu $\sqrt[n]{x_1 \cdots x_n} \leq A$ ve $\sqrt[n]{x_{n+1} \cdots x_{2n}} \leq B$ verir. 2 durumu $\sqrt{AB} \leq \frac{A + B}{2}$ verir.
3. $x_n = A$ ile, $n$ sayının tamamının ortalaması $A$'dır, bu yüzden $n$ durumu $x_1 \cdots x_{n-1} A \leq A^n$ verir. $A$'ya bölün.
4. Her $n$ için $2^m \geq n$ olacak şekilde $m$ seçin ve $2^m$'den $n$'ye geriye doğru gidin.
:::
