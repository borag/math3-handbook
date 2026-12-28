---
title: Alıştırmalar
source: content/P5-information-theory/01-entropy-chain-rule/exercises.md
source_hash: "2623d262"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:entr-loaded-die {level=1}
Hileli bir zar $\frac12$ olasılıkla 6, diğer sayıların her birini de $\frac1{10}$ olasılıkla gösteriyor. Entropisini önce tanımdan, sonra gruplama kuralıyla hesaplayın. Bu entropi $\log 6$ değerinin ne kadar altındadır?
:::

::: exercise exr:entr-heads {level=1}
$K$, hilesiz bir madenî paranın iki atışındaki tura sayısı olsun. $H(K)$ değerini hesaplayın. Aynısını üç atış için yapın. Sonuçların neden 2'nin ve 3'ün altında olduğunu açıklayın.
:::

::: exercise exr:entr-function-equality {level=1}
$X$, $\{-2, -1, 0, 1, 2\}$ üzerinde düzgün dağılımlı olsun. $H(X^3)$, $H(X^2)$ ve $H(X \mid X^2)$ değerlerini hesaplayın. Sonra bu küme üzerinde $H(X^2) = H(X)$ eşitliğini sağlayan bütün dağılımları betimleyin.
:::

::: exercise exr:entr-sum-pair {level=1}
$X$ ve $Y$ bağımsız olsun ve değerlerini sonlu sayı kümelerinde alsın. $H(X, X + Y) = H(X) + H(Y)$ olduğunu gösterin. İki hilesiz zar için $H(X \mid X + Y)$ değerini bundan çıkarın.
:::

::: exercise exr:entr-submodular {level=2}
$H(X, Y, Z) + H(Y) \le H(X, Y) + H(Y, Z)$ olduğunu zincir kuralıyla ispatlayın. Eşitlik ne zaman sağlanır?
:::

::: exercise exr:entr-twelve-coins {level=2}
On iki madenî paradan biri sahtedir ve diğerlerinden ya daha hafif ya da daha ağırdır. Bir terazi iki para grubunu karşılaştırır. Sonucu “sol daha ağır”, “sağ daha ağır” ya da “eşit” olur. Ağırlık farkı bilinmemektedir ve istediğiniz kadar küçük olabilir. Bir yöntem, sahte parayı belirlemeli ve onun hafif mi ağır mı olduğunu söylemelidir.

1. 24 durumun hepsi eşit olasılıklıdır. İki tartının hiçbir zaman yetmediğini gösterin.
2. Belirli bir yöntem için üç tartı yetiyor. Bu yöntemin ilk tartısının dört parayı dört parayla karşılaştırması gerektiğini gösterin.
3. Üç tartısı da önceden belirlenmiş bir yöntem bulun.
:::

::: exercise exr:entr-given-mean {level=2}
$X$, değerlerini $\{0, 1, 2, \ldots\}$ kümesinde alsın ve beklenen değeri $\mu > 0$ olsun. $H(X) \le (\mu + 1) \log (\mu + 1) - \mu \log \mu$ olduğunu gösterin ve eşitliği sağlayan biricik dağılımı bulun.
:::

::: exercise exr:entr-sum {level=2}
$X$ ve $Y$ bağımsız olsun ve değerlerini sonlu sayı kümelerinde alsın. $H(X + Y) \ge \max(H(X), H(Y))$ olduğunu ispatlayın. Bağımsız olmayan ve $H(X) = H(Y) = 1$ ile $H(X + Y) = 0$ eşitliklerini sağlayan bir ikili verin.
:::

::: exercise exr:entr-determined {level=2}
$X$, $Y$ ve $Z$ sonlu sayıda değer alsın.

1. $H(Y \mid X) = 0$ eşitliğinin ancak ve ancak $\mathbb{P}(Y = f(X)) = 1$ olacak şekilde bir $f$ fonksiyonu varsa sağlandığını gösterin.
2. $H(X \mid Z) \le H(X \mid Y) + H(Y \mid Z)$ olduğunu ispatlayın.
3. $H(X \mid Y) = H(Y \mid Z) = 0$ ise madde 1 ve 2 ne söyler?
:::

::: exercise exr:entr-transpositions {level=2}
Bir destede $n \ge 2$ kart var. Bir adımda, $\binom n2$ ikili arasından eşit olasılıkla iki yer seçilir ve bu yerlerdeki kartlar birbiriyle değiştirilir. Adımlar bağımsızdır. $\Pi_t$, sabit bir ilk sıralamadan başlayarak $t$ adım sonra destenin sıralaması olsun.

1. $H(\Pi_t) \le t \log \binom n2$ olduğunu ve her $t \ge 1$ için $H(\Pi_t) \le \log (n!/2)$ olduğunu gösterin.
2. $n = 52$ için, $H(\Pi_t)$ değerinin $\log(n!/2) - 1$ değerinden büyük olabilmesi için en az kaç adım gerekir?
3. Şimdi $i = 1, 2, \ldots, n - 1$ için, $i$ yerindeki kartı $\{i, \ldots, n\}$ içinden düzgün dağılımla rastgele seçilen bir yerdeki kartla, önceki seçimlerden bağımsız olarak değiştirin. Sondaki sıralamanın düzgün dağılımlı olduğunu gösterin ve seçimlerin entropisini $\log n!$ ile karşılaştırın.
:::

::: exercise exr:entr-doubly-stochastic {level=2}
$M$, sonlu $\mathcal{X}$ kümesi üzerinde çift stokastik bir matris, $p$ de $\mathcal{X}$ üzerinde bir dağılım olsun.

1. $H(pM) \ge H(p)$ olduğunu ispatlayın.
2. Her $p$ dağılımı için $H(pM) = H(p)$ olduğunu varsayın. $M$ matrisinin her satırında ve her sütununda bir tane 1 elemanı bulunduğunu gösterin.
:::

::: exercise exr:entr-largest-atom {level=2}
$X$, değerlerini sonlu bir alfabede alsın ve $P = \max_x p(x)$, $X$'i doğru tahmin etmenin en iyi olasılığı olsun.

1. $H(X) \ge \log(1/P)$ olduğunu ispatlayın ve eşitlik durumlarını bulun.
2. Demek ki en iyi tahmin en az $2^{-H(X)}$ olasılıkla doğrudur. Bunun çok daha iyi olabileceğini gösterin: her $B$ sayısı için $P = \frac12$ ve $H(X) \ge B$ olan bir dağılım bulun.
:::

::: exercise exr:entr-log-moment {level=3}
$X$, değerlerini $\{1, 2, 3, \ldots\}$ kümesinde alsın ve dağılımı $p$ olsun.

1. $H(X) \le 1 + 2 \, \mathbb{E}[\log X]$ olduğunu gösterin. Demek ki $\mathbb{E}[\log X]$ sonluysa entropi de sonludur.
2. $H(X) = \infty$ olan ve $0 < s < 1$ koşulunu sağlayan her $s$ için $\mathbb{E}[(\log X)^s] < \infty$ olan bir dağılım bulun.
3. $p(1) \ge p(2) \ge \cdots$ olsun. $\mathbb{E}[\log X] \le H(X)$ olduğunu gösterin. $p$ üzerindeki koşulun gerekli olduğunu bir örnekle gösterin.
:::

::: exercise exr:entr-two-letters {level=3}
$F$, toplamı 1 olan $p_i \ge 0$ sayılarından oluşan her $(p_1, \ldots, p_m)$, $m \ge 2$, listesine bir gerçek sayı versin. Şunları varsayın: $F$ listenin sırasına bağlı değildir; $F(t, 1 - t)$, $t \in [0, 1]$ değişkeninin sürekli bir fonksiyonudur; $F(\frac12, \frac12) = 1$ olur; ve $m \ge 3$ ile $s = p_1 + p_2 > 0$ için şu eşitlik sağlanır:
$$ F(p_1, p_2, p_3, \ldots, p_m) = F(s, p_3, \ldots, p_m) + s \, F\Big( \frac{p_1}s, \frac{p_2}s \Big) . $$
$F$'nin düzgün dağılımlar için büyüdüğüne dair bir koşul yoktur. $F = H$ olduğunu beş adımda ispatlayın. $A(m)$, düzgün dağılım için alınan değer olsun ve $A(1) = 0$ olsun.

1. $F(1, 0) = 0$ olduğunu, olasılığı 0 olan harflerin atılabileceğini ve gruplama kuralının gruplara her ayırma için geçerli olduğunu gösterin. Bundan $A(mn) = A(m) + A(n)$ eşitliğini çıkarın.
2. $\delta_n = F(\frac1n, 1 - \frac1n)$ olsun. $n A(n) = \sum_{k=2}^n k \delta_k$ olduğunu gösterin ve bundan $A(n) - A(n - 1) \to 0$ sonucunu çıkarın.
3. $g(n) = A(n) - \log n$ olsun. $g(n)/\log n \to 0$ olduğunu gösterin. *İpucu:* $g(n)$ değerini $g(\lfloor n/2 \rfloor)$ ile karşılaştırın.
4. Her $n$ için $A(n) = \log n$ olduğu sonucunu çıkarın.
5. İspatı tamamlayın.
:::

::: exercise exr:entr-optimal-tree {level=3}
Bir ağaç $p$ dağılımını üretsin ve $c_k(x)$, bu ağacın $k$ derinliğinde $x$ harfini taşıyan yapraklarının sayısı olsun.

1. $x$ harfinin ortalama atış sayısına $\sum_{j \ge 0} t_j(x)$ kadar katkı yaptığını gösterin; burada $t_j(x) = \sum_{k > j} c_k(x) 2^{-k}$ olur.
2. $t_j(x) \ge p(x) - 2^{-j} \lfloor 2^j p(x) \rfloor$ olduğunu ve basamakların ağacı için eşitliğin sağlandığını gösterin.
3. $p$ için hiçbir ağacın ortalama atış sayısının, basamakların bir ağacınınkinden küçük olmadığı sonucunu çıkarın. Bu ağacın ortalaması sonluysa, hangi ağaçlar bu ortalamaya ulaşır?
:::

::: exercise exr:entr-unknown-bias {level=4 source=elias1972}
Bir madenî para bilinmeyen bir $p$ olasılığıyla tura gösteriyor; burada $0 < p < 1$ ve atışlar bağımsızdır. Aşağıdaki bütün yöntemler her $p$ için değiştirilmeden çalışmalıdır.

1. (John von Neumann [@vonneumann1951]) Parayı iki kez atın. Önce tura, sonra yazı gelirse 0 yazın, önce yazı, sonra tura gelirse 1 yazın, diğer durumlarda yeniden iki kez atın. Yazılan harfin hilesiz bir bit olduğunu ve ortalama atış sayısının $\frac1{p(1-p)}$ olduğunu gösterin.
2. $n \ge 2$ olsun. 1 olasılıkla sona eren ve $n$ harfli bir alfabeden düzgün dağılımlı bir harf veren bir yöntem betimleyin.
3. Parayı $N$ kez atın ve $K$ tura sayısı olsun. $K = k$ verildiğinde $\binom Nk$ kelimenin hepsi eşit olasılıklıdır. $\binom Nk$ sayısını 2'nin farklı kuvvetlerinin toplamı olarak yazın, kelimeleri bu büyüklüklerde bloklara ayırın ve kelime $2^j$ büyüklüğündeki blokta yer alıyorsa $j$ bit yazın. Bitlerin sayısı $J$ verildiğinde, bitlerin hilesiz ve bağımsız olduğunu gösterin.
4. $N h(p) - \log (N + 1) - 2 \le \mathbb{E}[J] \le N h(p)$ olduğunu ispatlayın. Demek ki $N$ büyük olduğunda yöntem her atıştan yaklaşık $h(p)$ hilesiz bit elde eder. *İpucu:* $K = k$ verildiğinde $J$'nin entropisi en çok 2'dir ve $H(K) \le \log(N + 1)$ olur.
:::

::: exercise exr:entr-text {level=2 compute=true}
`examples/P5/entropy/entropy.go` dosyası, kamu malı olan İngilizce bir metni, Gettysburg Konuşması'nı içerir. Yalnızca harflerini, büyük ve küçük harf ayrımı yapmadan sayın. $p$, bütün metindeki 26 sıklığın dağılımı olsun.

1. $H(p)$ değerini hesaplayın. Sonra ilk 25, 100 ve 400 harfteki sıklıkların entropisini hesaplayın.
2. $p$ dağılımından $n$ bağımsız harf çekin ve sıklıklarının entropisini hesaplayın. Bunu $n = 25$, 100, 400 ve 1600 için birçok kez tekrarlayın. Ortalama hata nedir?
3. Bu tahminin beklenen değerinin her $p$ dağılımı ve her $n$ için en çok $H(p)$ olduğunu ispatlayın.
:::

::: exercise exr:entr-lean-bound {level=2 lean=true}
@thm:entr-bounds içindeki üst sınırı doğal logaritmayla Lean'de ispatlayın. İşe yarayacak adlar `Real.log_le_sub_one_of_pos` ve `Finset.sum_le_sum` adlarıdır. `Real.negMulLog` fonksiyonu $-x \ln x$ fonksiyonudur.

```lean
example (n : ℕ) (p : Fin n → ℝ) (h0 : ∀ i, 0 ≤ p i) (h1 : ∑ i, p i = 1) :
    ∑ i, Real.negMulLog (p i) ≤ Real.log n := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** Kazanma olasılığı yüksek bir atın neden kısa bir soru listesi alması gerektiğini sekiz at örneğiyle açıklayın. Sonra sınıf arkadaşınızdan, A yönteminin en iyi yöntem olduğu bir yarış bulmasını isteyin.
- **Tartışın.** Bir haber metni uzundur ama herkesin beklediği şeyi söyler. Tek kelimelik bir mesaj hayatınızı değiştirebilir. İkisinden hangisinin entropisi daha fazladır ve entropi neyi dışarıda bırakır?
- **Proje.** On arkadaşınızla yirmi soru oyunu oynayın ve her nesnenin ne sıklıkla seçildiğini yazın. Seçimin entropisini tahmin edin. @exr:entr-text gereğince, tahmininiz fazla mı küçük, yoksa fazla mı büyük?
