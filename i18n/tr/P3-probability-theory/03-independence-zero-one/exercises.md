---
title: Alıştırmalar
source: content/P3-probability-theory/03-independence-zero-one/exercises.md
source_hash: "7bc57606"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:indep-two-events {level=1}
1. $A$ ve $B$, $\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B)$ olan olaylar olsun. $\sigma(A) = \{\varnothing, A, A^c, \Omega\}$ ve $\sigma(B)$ σ-cebirlerinin bağımsız olduğunu gösterin.
2. @ex:indep-xor örneğindeki $E_1$, $E_2$ ve $E_3$ olayları için $\sigma(E_1)$, $\sigma(E_2)$ ve $\sigma(E_3)$ σ-cebirlerinden herhangi ikisinin bağımsız olduğunu, üçünün birlikte bağımsız olmadığını gösterin.
:::

::: exercise exr:indep-xor-family {level=1}
1. $k = 2$ için, dört tohumun her biri için @def:indep-pairwise-family tanımındaki üç $Y_S$ bitini yazın ve @prop:indep-xor sonucunu sayarak kontrol edin.
2. $k = 3$ için, $Y_U = Y_S \oplus Y_T$ olan üç farklı maskeden oluşan $\{S, T, U\}$ kümelerini bulun. Bunların $7$ tane olduğunu gösterin.
3. Böyle bir küme oluşturmayan üç farklı maskenin karşılıklı bağımsız üç bit verdiğini gösterin.
:::

::: exercise exr:indep-tail-examples {level=1}
Her dizinin kuyruk σ-cebirini bulun.

1. $c_n$ sabitleri için $X_n = c_n$.
2. Tek bir $X$ rastgele değişkeni için, her $n$'de $X_n = X$.
3. Değerleri $(0, \infty)$ içinde olan bir $X$ rastgele değişkeni için $X_n = \mathbf{1}\{X > n\}$.

Bu üç dizinin hangileri bağımsızdır? Madde 3, Kolmogorov 0-1 yasasının karşıtı hakkında ne gösterir?
:::

::: exercise exr:indep-joint-cdf {level=2}
1. $X$ ve $Y$ gerçek rastgele değişkenlerinin, ancak ve ancak her $x, y \in \mathbb{R}$ için $\mathbb{P}(X \le x, Y \le y) = \mathbb{P}(X \le x) \, \mathbb{P}(Y \le y)$ ise bağımsız olduğunu @thm:indep-pi-system ile gösterin.
2. $(X, Y)$ çiftinin $\mathbb{R}^2$ üzerinde $f(x, y)$ yoğunluğu olsun. $X$ ile $Y$'nin, ancak ve ancak $X$ ve $Y$'nin $g$ ve $h$ yoğunlukları için hemen hemen her $(x, y)$'de $f(x, y) = g(x) h(y)$ ise bağımsız olduğunu gösterin.
3. $[0, 1]^2$ üzerinde $F(x, y) = \min(x, y)$ ortak dağılım fonksiyonu, bağımsız bir çifte mi aittir? Hangi çifte aittir?
:::

::: exercise exr:indep-pairwise-variance {level=2}
$k = 10$ alın ve ikişerli bağımsız ailenin $n = 1023$ bitinin toplamına $Z$ deyin.

1. $\mathbb{E}[Z]$ ve $\operatorname{Var}(Z)$ değerlerini @prop:indep-variance-pairwise ile hesaplayın.
2. $\mathbb{P}(|Z/n - \frac12| \ge 0.1)$ olasılığını Chebyshev eşitsizliği ile sınırlayın.
3. $Z$'nin kesin dağılımını ve madde 2'deki olasılığın kesin değerini bulun. Bunu sınırla ve $1023$ karşılıklı bağımsız hilesiz bit için olan, $10^{-9}$'un altındaki değerle karşılaştırın.
:::

::: exercise exr:indep-positive-io {level=2}
$X_n = \pm 1$ adımları için $S_n = X_1 + \cdots + X_n$ olsun.

1. $\{S_n > 0 \text{ olacak biçimde sonsuz çoklukta } n\}$ kümesinin değiştirilebilir bir olay olduğunu gösterin.
2. Bunun bir kuyruk olayı olmadığını gösterin. İpucu: yalnızca ilk adımda farklı olan öyle iki adım dizisi bulun ki biri olayın içinde, öbürü dışında olsun.
3. Hilesiz ve bağımsız adımlar için, olasılığını bulmak üzere @prop:indep-walk-return-01 sonucunu kullanın.
:::

::: exercise exr:indep-limsup-tail {level=2}
$X_1, X_2, \ldots$ gerçek rastgele değişkenler ve $S_n = X_1 + \cdots + X_n$ olsun.

1. $\limsup_n X_n$ ve $\limsup_n S_n / n$ değişkenlerinin kuyruk değişkenleri olduğunu gösterin.
2. $\limsup_n S_n / \sqrt{n}$ değişkeninin bir kuyruk değişkeni olduğunu gösterin. İpucu: sabit $k$ için $S_k / \sqrt{n} \to 0$.
3. $\limsup_n S_n$ değişkeninin her zaman bir kuyruk değişkeni olmadığını ve değiştirilebilir σ-cebir için ölçülebilir olduğunu gösterin.
4. $X_n$ bağımsız ve aynı dağılımlı ise bu değişkenlerden hangileri hemen hemen kesin olarak sabittir?
:::

::: exercise exr:indep-max-cut {level=2}
1. $G$, $m$ ayrıtlı ve $v$ köşeli bir çizge olsun ve $v < 2^k$ olsun. $k$ bitlik ikişerli ailenin $s = j + 1$ maskesine ait $Y_S$ bitiyle $j$ köşesini boyayın. $2^k$ tohum üzerinde kesimin ortalamasının tam olarak $m / 2$ olduğunu gösterin.
2. Bunu $5$ köşeli döngü çizgesi ve $k = 3$ için yapın. $8$ tohumun kesimlerini, ortalamalarını ve en iyisini bulun. En iyi kesim, döngü çizgesinin en büyük kesimlerinden biri midir?
:::

::: exercise exr:indep-radius-laws {level=2}
Bağımsız katsayıların aşağıdaki dağılımlarının her biri için $\sum_n X_n z^n$ serisinin hemen hemen kesin olarak geçerli olan yakınsaklık yarıçapını bulun.

1. $\frac{1}{\pi (1 + x^2)}$ yoğunluklu Cauchy dağılımı.
2. $t \ge e$ için $\mathbb{P}(|X_1| > t) = 1 / \log t$ olan dağılım.
3. $\mathbb{P}(X_1 = 0) = 1 - \frac1{100}$ ve $\mathbb{P}(X_1 = 1) = \frac1{100}$ olan dağılım.
:::

::: exercise exr:indep-infinite-mean {level=2}
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun ve $\mathbb{E}|X_1| = \infty$ olsun.

1. Her $K > 0$ için $\sum_n \mathbb{P}(|X_n| > Kn) = \infty$ olduğunu gösterin.
2. Buradan, hemen hemen kesin olarak $\limsup_n |X_n| / n = \infty$ olduğunu çıkarın.
3. Buradan şunu çıkarın: $1$ olasılıkla, $S_n / n$ sonlu bir limite yakınsamaz. İpucu: $X_n / n = S_n / n - \frac{n - 1}{n} \cdot S_{n-1}/(n - 1)$.
:::

::: exercise exr:indep-grouping-proof {level=3}
1. @thm:indep-grouping teoreminin ispatını tam olarak yazın. $\mathcal{P}_k$ sınıfının $\mathcal{G}_k$'yi üreten bir π-sistemi olduğunu ve onun için çarpım kuralının geçerli olduğunu ayrıntılı gösterin.
2. $X_1, X_2, \ldots$ bağımsız olsun. $f$, $g$ Borel fonksiyonları ve çarpım σ-cebirine göre ölçülebilir bir $h$ fonksiyonu için $f(X_1, X_2)$, $g(X_3, X_4, X_5)$ ve $h(X_6, X_7, \ldots)$ değişkenlerinin bağımsız olduğunu gösterin.
3. $\mathcal{F}_i$ σ-cebirleri yalnızca ikişerli bağımsız olduğunda, ayrık bloklar için bile teoremin geçersiz olduğunu bir örnekle gösterin.
:::

::: exercise exr:indep-kochen-stone {level=3}
$A_1, A_2, \ldots$ olaylar olsun, $N_n = \sum_{k \le n} \mathbf{1}_{A_k}$ ve $m_n = \mathbb{E}[N_n] \to \infty$ olsun.

1. $0 < \mathbb{E}[Z^2] < \infty$ olan her $Z \ge 0$ rastgele değişkeni için $\mathbb{P}(Z > 0) \ge \mathbb{E}[Z]^2 / \mathbb{E}[Z^2]$ olduğunu gösterin. İpucu: Cauchy-Schwarz eşitsizliğini $Z = Z \mathbf{1}\{Z > 0\}$ üzerine uygulayın.
2. Buradan $\mathbb{P}(\limsup_n A_n) \ge \limsup_n m_n^2 / \mathbb{E}[N_n^2]$ olduğunu çıkarın. Bu, ikinci lemmanın Erdős ile Rényi'nin ve Kochen ile Stone'un verdiği biçimidir.
3. Madde 2'nin @thm:indep-borel-cantelli-pairwise teoreminin madde 1'ini içerdiğini gösterin.
:::

::: exercise exr:indep-hewitt-savage-iid {level=3}
1. $X_1$ hilesiz bir bit olsun ve $n \ge 2$ için $X_n = 0$ olsun. $X_n$ değişkenlerinin bağımsız olduğunu, $\{X_n = 1 \text{ olacak biçimde bir } n\}$ olayının değiştirilebilir olduğunu ve olasılığının $\frac12$ olduğunu gösterin. @thm:indep-hewitt-savage teoreminin hangi varsayımı sağlanmaz?
2. @thm:indep-hewitt-savage teoreminin ispatında bu varsayımı kullanan adımı bulun.
3. Bağımsız ve aynı dağılımlı gerçek adımlar için $\{|S_n| \le 1 \text{ olacak biçimde sonsuz çoklukta } n\}$ olayının olasılığının $0$ ya da $1$ olduğunu gösterin.
:::

::: exercise exr:indep-longest-run-biased {level=3}
Tura gelme olasılığı $p \in (0, 1)$ olan bir madenî para atın ve $L_n$, ilk $n$ atıştaki en uzun tura serisi olsun. Hemen hemen kesin olarak $L_n / \log_{1/p} n \to 1$ olduğunu gösterin. @prop:indep-longest-run ispatını izleyin ve $2^{-r}$ yerine $p^r$ koyun.
:::

::: exercise exr:indep-grundbegriffe {level=4 source=kolmogorov1933}
Kolmogorov, 0-1 yasasını 1933 tarihli Grundbegriffe der Wahrscheinlichkeitsrechnung kitabının bir ekinde ispatladı. Eki okuyun ve teoremini bu bölümün diliyle ifade edin. O teoremi, dizinin bir fonksiyonu için koşullu olasılıklarla ifade eder. Onun ifadesini ve ispatını, $\mathcal{T}$ ile $\sigma(X_1, X_2, \ldots)$ σ-cebirlerinin bağımsızlığını kullanan @thm:indep-kolmogorov-01 ispatıyla karşılaştırın. Sonra, bağımsız değişkenlerin $\sum_n X_n$ serisinin yakınsaması olayı için 0-1 yasasını Kolmogorov'un ifade ettiği biçimde ispatlayın.
:::

::: exercise exr:indep-hewitt-savage-1955 {level=4 source=hewittsavage1955}
Edwin Hewitt ve Leonard Savage 1955'te “Symmetric measures on Cartesian products” makalesini yayımladı. Makalenin 0-1 yasasıyla ilgili bölümünü okuyun ve ispatını @thm:indep-hewitt-savage teoreminin yaklaştırma yoluyla yapılan ispatıyla karşılaştırın. Makalenin ana teoremi de Finetti teoremini genişletir: değiştirilebilir bir dizi, bağımsız ve aynı dağılımlı dizilerin bir karışımıdır. Bunu bit dizileri için ifade edin. Pólya torbasıyla ya da tek bir hilesiz $B$ biti için $X_n = B$ ile, değiştirilebilir bir dizinin değiştirilebilir σ-cebirinin aşikâr olması gerekmediğini gösterin.
:::

::: exercise exr:indep-longest-run-compute {level=2 compute=true}
$n = 10^3, 10^4, \ldots, 10^7$ için $L_n$ değerini ve $L_n - \log_2 n$ farkını, $2, \ldots, 11$ olan on tohumda hesaplamak için `examples/P3/zeroone` içindeki `LongestRunPrefixes` fonksiyonunu kullanın. Test dosyasındaki `newRNG` tohumlarını kullanın. $n = 10^3, 10^4, 10^5$ için `MeanLongestRun` ile $\mathbb{E}[L_n]$ beklenen değerini kesin olarak hesaplayın ve $\log_2 n - \frac23$ ile karşılaştırın. $L_n - \log_2 n$ değerinin tohumlar arasındaki yayılımı ne kadardır ve $n$ ile büyür mü? Bu, $L_n / \log_2 n \to 1$ yakınsamasının hızı hakkında ne söyler?
:::

::: exercise exr:indep-lean {level=2 lean=true}
Mathlib'de `iIndep m μ`, `m n` σ-cebirlerinin `μ` altında bağımsız olduğunu söyler ve `limsup m atTop` onların kuyruk σ-cebiridir. `iIndepSet s μ`, `s n` olaylarının bağımsız olduğunu söyler. Kolmogorov 0-1 yasasını, kuyruk σ-cebirinin kendisinden bağımsız olduğu bilgisinden ispatlayın. Sonra bağımsız olaylardan sonsuz çoklukta olayın gerçekleşmesi olayı için 0-1 yasasını ispatlayın.

```lean
open MeasureTheory ProbabilityTheory Filter

example {Ω : Type*} {m0 : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    {m : ℕ → MeasurableSpace Ω} (h_le : ∀ n, m n ≤ m0) (h_indep : iIndep m μ)
    {t : Set Ω} (ht : MeasurableSet[limsup m atTop] t) :
    μ t = 0 ∨ μ t = 1 := by
  sorry

example {Ω : Type*} {m0 : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    {s : ℕ → Set Ω} (hs : ∀ n, MeasurableSet (s n)) (h : iIndepSet s μ) :
    μ (limsup s atTop) = 0 ∨ μ (limsup s atTop) = 1 := by
  sorry
```
:::
