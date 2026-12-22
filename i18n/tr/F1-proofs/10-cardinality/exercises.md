---
title: Alıştırmalar
source: content/F1-proofs/10-cardinality/exercises.md
source_hash: "c7599faf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:card-explicit-bijections {level=1}
Her küme çifti arasında bir birebir örten fonksiyon verin ve onun ters fonksiyonunu yazın. İki fonksiyonun birbirinin tersi olduğunu kontrol edin.

1. $\mathbb{N}$ ve $\{5, 6, 7, \dots\}$.
2. $\mathbb{N}$ ve $\mathbb{N}$ içindeki 3'ün katlarından oluşan $\{0, 3, 6, 9, \dots\}$ kümesi.
3. $\mathbb{Z}$ ve tek tam sayılar kümesi.
4. $[0, 1]$ ve $[2, 5]$.
5. $\{1, 2, 3\} \times \{1, 2\}$ ve $\{1, 2, 3, 4, 5, 6\}$.
:::

::: exercise exr:card-finite-or-not {level=1}
Her kümenin sonlu mu, sayılabilir sonsuz mu, yoksa sayılamaz mı olduğuna karar verin. Kısa bir gerekçe verin; mümkün olduğunda bölümdeki bir sonuca dayanın.

1. $\{n \in \mathbb{N} \mid n^2 < 1000\}$.
2. Asal sayılar kümesi.
3. $[0, 1]$ içindeki rasyonel sayılar kümesi.
4. $[0, 1]$ içindeki irrasyonel sayılar kümesi.
5. $\mathcal{P}(\{1, 2, \dots, 10\})$.
6. a'dan z'ye harflerle yazılan, sonlu uzunluktaki bütün kelimelerin kümesi.
7. $\mathcal{P}(\mathbb{N})$.
:::

::: exercise exr:card-pairing-compute {level=1 compute=true}
$\pi(m, n) = T(m + n) + n$, @prop:card-pairing içindeki Cantor eşlemesi olsun; burada $T(d) = d(d + 1)/2$.

1. $\pi(5, 2)$ ve $\pi(0, 10)$ değerlerini hesaplayın.
2. 50\. ve 1000. sıradaki ikilileri bulun.
3. $T(d) \leq p$ eşitsizliğinin ancak ve ancak $2d + 1 \leq \sqrt{8p + 1}$ olduğunda sağlandığını ispatlayın. $p$ sırasının köşegeninin $d = \big\lfloor (\sqrt{8p + 1} - 1)/2 \big\rfloor$ olduğu sonucuna varın; burada $\lfloor x \rfloor$, $x$'i aşmayan en büyük tam sayıdır.
4. Bu formülle $\pi$'nin tersini hesaplayan bir program yazın. Yuvarlama hatası girmesin diye tam sayı karekökü kullanın; örneğin Go'da `math/big`, Python'da `math.isqrt`. Programı $p = 0, 1, \dots, 10^5$ için @alg:pairing içindeki `Unpair` ile karşılaştırarak test edin.
:::

::: exercise exr:card-pigeonhole-apply {level=1}
Güvercin yuvası ilkesini kullanın (@cor:card-pigeonhole). Her maddede güvercinlerin ve yuvaların ne olduğunu belirtin.

1. 367 kişilik her grupta iki kişinin doğum günü aynıdır.
2. $\{1, 2, \dots, 10\}$ kümesinden altı farklı sayı seçin. Bunlardan ikisinin toplamının 11 olduğunu ispatlayın.
3. Herhangi beş tam sayıdan ikisinin farkı 4'ün katıdır.
4. $\{1, 2, \dots, 100\}$ kümesinden 51 farklı sayı seçin. Bunlardan ikisinin ardışık olduğunu ispatlayın.
:::

::: exercise exr:card-diagonal-list {level=1}
0 ve 1'lerden oluşan dizilerin bir listesi aşağıdaki gibi başlıyor. Her dizinin yalnızca ilk beş terimi gösterilmiştir.

| | | | | | |
| --- | --- | --- | --- | --- | --- |
| $f(0)$ | 0 | 0 | 0 | 0 | 0 |
| $f(1)$ | 1 | 1 | 1 | 1 | 1 |
| $f(2)$ | 0 | 1 | 0 | 1 | 0 |
| $f(3)$ | 1 | 0 | 1 | 0 | 1 |
| $f(4)$ | 1 | 1 | 0 | 0 | 1 |

1. @thm:cantor-diagonal içindeki $d$ dizisinin ilk beş terimini yazın.
2. Her $k \leq 4$ için $d$'nin $f(k)$'dan ilk ayrıldığı yeri bulun.
3. Arkadaşınız $d$'yi listeye yeni bir ilk satır olarak ekliyor ve öbür satırları aşağı kaydırıyor. Yeni liste bütün dizileri içerir mi? Açıklayın.
:::

::: exercise exr:card-lean-pigeonhole {level=1 lean=true}
İspatı Lean'de Mathlib ile tamamlayın:

```lean
example (f : Fin 10 → Fin 9) : ∃ x y, x ≠ y ∧ f x = f y := by
  sorry
```

@sec:cardinality-in-lean içindeki lemmayı kullanın. Önermenin 10 güvercin ve 9 yuva için ne anlama geldiğini sözle açıklayın.
:::

::: exercise exr:card-finite-subsets {level=2}
$F$, $\mathbb{N}$'nin sonlu alt kümelerinin kümesi olsun.

1. Sonlu bir $S \subseteq \mathbb{N}$ için $b(S) = \sum_{n \in S} 2^n$ olsun; $b(\varnothing) = 0$. $b(\{0, 2, 3\})$ değerini hesaplayın ve $b(S) = 100$ olan $S$ kümesini bulun.
2. $b \colon F \to \mathbb{N}$ fonksiyonunun birebir örten olduğunu ispatlayın. (Bir sayının 2 tabanındaki yazılışını kullanın.)
3. $\mathbb{N}$'nin sonsuz alt kümelerinin kümesinin sayılamaz olduğu sonucuna varın.
:::

::: exercise exr:card-interval-bijection {level=2}
1. $x \mapsto \frac{x}{1 - x}$ fonksiyonunun $(0, 1)$'den $(0, \infty)$'a birebir örten olduğunu ispatlayın ve tersini bulun.
2. $x \mapsto \frac1x$ fonksiyonunun $(0, 1)$'den $(1, \infty)$'a birebir örten olduğunu ispatlayın.
3. $\mathbb{R}$'den $(0, \infty)$'a birebir örten bir fonksiyon verin.
4. 1\. ve 3. maddeleri ve @prop:card-equinumerous-equivalence sonucunu kullanarak $(0, 1) \approx \mathbb{R}$ için, @ex:card-interval-line içindekinden farklı ikinci bir ispat verin.
:::

::: exercise exr:card-union-finite {level=2}
1. $A$ ve $B$, $\lvert A \rvert = m$ ve $\lvert B \rvert = n$ olan ayrık sonlu kümeler olsun. $A \cup B$'den $\{1, \dots, m + n\}$'ye birebir örten bir fonksiyon kurun ve $\lvert A \cup B \rvert = m + n$ sonucuna varın.
2. Herhangi iki sonlu $A$ ve $B$ kümesi için $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ olduğunu ispatlayın. ($A \cup B$'yi ayrık $A$ ve $B \setminus A$ kümelerinin birleşimi olarak yazın.)
3. $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$ olduğunu $\lvert B \rvert$ üzerinden tümevarımla ispatlayın.
:::

::: exercise exr:card-equinumerous-power {level=2}
$h \colon A \to B$ birebir örten bir fonksiyon olsun.

1. $S \mapsto h(S)$ fonksiyonunun $\mathcal{P}(A)$'dan $\mathcal{P}(B)$'ye birebir örten olduğunu ispatlayın. (Tersini bulun.)
2. $(a, a') \mapsto (h(a), h(a'))$ fonksiyonunun $A \times A$'dan $B \times B$'ye birebir örten olduğunu ispatlayın.
3. $\mathcal{P}(\mathbb{Q}) \approx \mathcal{P}(\mathbb{N})$ ve $\mathbb{Q} \times \mathbb{Q} \approx \mathbb{N}$ olduğu sonucuna varın.
:::

::: exercise exr:card-calkin-wilf-compute {level=2}
@fig:calkin-wilf-tree içindeki Calkin-Wilf ağacını kullanın.

1. Beşinci düzeyin 16 kesrini soldan sağa yazın.
2. $\frac ab$ kesrinin ebeveyni, $a < b$ ise $\frac{a}{b - a}$, $a > b$ ise $\frac{a - b}{b}$ kesridir. Nedenini açıklayın ve $\frac37$'nin ebeveynlerini köke kadar izleyin.
3. Kökten $\frac37$'ye inen yolu L (sol çocuk) ve R (sağ çocuk) harflerinden oluşan bir kelime olarak yazın. Kelimeyi, L'yi 0 ve R'yi 1 alarak 2 tabanında bir sayı olarak okuyun. Onu, $\frac37$'nin kendi düzeyindeki, soldan 0'dan başlayarak sayılan sırasıyla karşılaştırın.
4. $\frac37$, bütün pozitif rasyonel sayıların 1'den başlayarak sayılan listesinde kaçıncı sırada yer alır?
:::

::: exercise exr:card-irrationals-uncountable {level=2}
1. İrrasyonel sayıların $\mathbb{R} \setminus \mathbb{Q}$ kümesinin sayılamaz olduğunu ispatlayın. (Sayılabilir olsaydı, @prop:card-union-two $\mathbb{R}$ için ne derdi?)
2. $a < b$ olmak üzere her $(a, b)$ aralığının sayılamaz çoklukta irrasyonel sayı içerdiğini ispatlayın.
3. Bir gerçek sayı, tam sayı katsayılı ve sıfırdan farklı bir polinomun kökü ise cebirseldir, değilse aşkındır. @exr:card-algebraic-countable sonucunu kabul edin. Aşkın sayıların var olduğunu ispatlayın.
:::

::: exercise exr:card-no-universal-set {level=2}
Her kümeyi eleman olarak içeren bir $V$ kümesi olduğunu varsayalım.

1. $\mathcal{P}(V) \subseteq V$ olduğunu ispatlayın.
2. $\mathcal{P}(V) \to V$ içerme fonksiyonunu kullanarak $V$'den $\mathcal{P}(V)$'ye örten bir fonksiyon kurun.
3. @thm:cantor-power-set ile böyle bir $V$ kümesinin var olmadığı sonucuna varın.
4. Cantor teoreminin ispatındaki $D$ kümesini 2. maddedeki örten fonksiyonunuz için yazın ve onu @thm:russell içindeki Russell kümesiyle karşılaştırın.
:::

::: exercise exr:card-lean-cantor {level=2 lean=true}
@sec:cardinality-in-lean içindeki `diagonal` ispatı, `ℕ` yerine herhangi bir tip için de çalışır. İspatı tamamlayın:

```lean
example {α : Type} (f : α → α → Bool) : ¬ Function.Surjective f := by
  intro hf
  obtain ⟨a, ha⟩ := hf (fun x => !f x x)
  sorry
```

Sonra bu sonucun $\alpha = \mathbb{N}$ için neden @thm:cantor-diagonal olduğunu, herhangi bir $\alpha$ için de neden @thm:cantor-power-set teoreminin bir biçimi olduğunu açıklayın.
:::

::: exercise exr:card-closed-open-interval {level=3}
1. $[0, 1]$'den $(0, 1)$'e birebir örten bir fonksiyon verin. ($0, 1, \frac12, \frac13, \frac14, \dots$ noktalarını Hilbert'in otelindeki misafirler gibi kaydırın, öbür bütün noktaları sabit tutun.)
2. $[0, 1)$'den $(0, 1)$'e birebir örten bir fonksiyon verin.
3. $A$ sonsuz bir küme ve $a \in A$ olsun. $A$'nın sayılabilir sonsuz bir alt kümesi olduğunu varsayalım. $A \setminus \{a\} \approx A$ olduğunu ispatlayın.
:::

::: exercise exr:card-functions-uncountable {level=3}
$\mathbb{N}^{\mathbb{N}}$, $\mathbb{N}$'den $\mathbb{N}$'ye bütün fonksiyonların kümesi olsun.

1. $\mathbb{N}^{\mathbb{N}}$'nin sayılamaz olduğunu bir köşegen yöntemiyle ispatlayın. ($f_0, f_1, \dots$ listesinden $g(n) \neq f_n(n)$ olan $g$'yi kurun.)
2. $\{0, 1\}^{\mathbb{N}}$'den birebir bir fonksiyonla ikinci bir ispat verin.
3. $\mathbb{N} \to \mathbb{N}$ kesin artan fonksiyonlarının kümesinin sayılamaz olduğunu ispatlayın. (Böyle bir fonksiyonu değerler kümesiyle ilişkilendirin ve @exr:card-finite-subsets sonucunu kullanın.)
4. Belli bir yerden sonra 0 olan $\mathbb{N} \to \mathbb{N}$ fonksiyonlarının kümesinin sayılabilir olduğunu ispatlayın.
:::

::: exercise exr:card-infinite-countable-subset {level=3}
$A$ sonsuz bir küme olsun.

1. $A$'nın elemanlarından oluşan, birebir bir $a_0, a_1, a_2, \dots$ dizisi kurun: $a_0 \in A$ seçin ve $a_{n+1}$'i $A \setminus \{a_0, \dots, a_n\}$ içinden seçin. Bu kümenin neden hiçbir zaman boş olmadığını açıklayın.
2. $A$'nın sayılabilir sonsuz bir alt kümesi olduğu sonucuna varın. 1. madde hangi aksiyomu kullanır?
3. $A$'nın kendi bir öz alt kümesiyle eşgüçlü olduğunu ispatlayın. (Hilbert'in otelinde olduğu gibi her $a_n$'i $a_{n+1}$'e taşıyın.) Bu, @prop:card-finite-proper-subset önermesinin karşıtıdır.
:::

::: exercise exr:card-divisor-pigeonhole {level=3}
$n \geq 1$ olsun ve $\{1, 2, \dots, 2n\}$ kümesinden $n + 1$ farklı sayı seçin.

1. Seçilen her sayıyı, $k \in \mathbb{N}$ ve $m$ tek sayı olmak üzere $2^k m$ biçiminde yazın. $m$ kaç değer alabilir?
2. Seçilen sayılardan birinin bir başkasını böldüğünü ispatlayın.
3. $n$ sayının yetmediğini gösterin: $\{1, \dots, 2n\}$ içinde hiçbiri bir başkasını bölmeyen $n$ sayı bulun.
4. Seçilen sayılardan ikisinin 1'den büyük ortak böleni olmadığını ispatlayın.
:::

::: exercise exr:card-lean-odd {level=3 lean=true}
@sec:cardinality-in-lean içindeki `evenEquiv` örneğini izleyin ve $\mathbb{N}$ ile tek sayı olan doğal sayılar arasındaki birebir örten fonksiyonu tamamlayın:

```lean
def oddEquiv : ℕ ≃ {n : ℕ // Odd n} where
  toFun n := ⟨2 * n + 1, odd_two_mul_add_one n⟩
  invFun m := m.1 / 2
  left_inv n := by
    sorry
  right_inv m := by
    sorry
```

Mathlib'de `Odd n`, `∃ k, n = 2 * k + 1` demektir. `(oddEquiv 4).1` ve `oddEquiv.symm ⟨11, by decide⟩` değerlerini elle hesaplayın, sonra `#eval` ile kontrol edin.
:::

::: exercise exr:card-algebraic-countable {level=4 source=cantor1874}
Bir gerçek sayı, tam sayı katsayılı ve sıfırdan farklı bir polinomun kökü ise cebirseldir. 1874'te Cantor cebirsel sayıların sayılabilir bir küme oluşturduğunu ispatladı ve böylece aşkın sayıların var olduğuna dair yeni bir ispat buldu [@cantor1874].

1. $k \geq 1$ dereceli bir polinomun en çok $k$ gerçek kökü olduğunu ispatlayın. (Çarpan teoremini kullanın: $p(r) = 0$ ise $k - 1$ dereceli bir $q$ polinomu için $p(x) = (x - r) q(x)$ olur.)
2. Cebirsel sayılar kümesinin sayılabilir olduğunu ispatlamak için @ex:card-polynomials ve @prop:card-countable-union sonuçlarını kullanın.
3. Cantor bir polinom listesi kullanmadı. $c_k \neq 0$ olmak üzere her $c_0 + c_1 x + \dots + c_k x^k$ polinomuna $N = k + \lvert c_0 \rvert + \lvert c_1 \rvert + \dots + \lvert c_k \rvert$ yüksekliğini verdi. Her $N$ için yüksekliği $N$ olan yalnızca sonlu sayıda polinom olduğunu ispatlayın ve bu olguyla 2. maddeye ikinci bir ispat verin.
4. Yüksekliği en çok 3 olan polinomları ve onların verdiği cebirsel sayıları listeleyin.
:::

::: exercise exr:card-plane-line {level=4 source=cantor1878}
1877'de Cantor bir karenin, bir kenarından daha fazla noktası olmadığını buldu ve Dedekind'e “Görüyorum ama inanmıyorum” diye yazdı. İspatı 1878'de yayımladı [@cantor1878]. $Q = (0, 1) \times (0, 1)$ olsun.

1. $(0, 1)$'den $Q$'ya birebir bir fonksiyon verin.
2. Her $x \in (0, 1)$ sayısını, bir yerden sonra hep 9 ile sürmeyen bir $0.x_1 x_2 x_3 \dots$ ondalık gösterimiyle yazın. $g(x, y) = 0.x_1 y_1 x_2 y_2 x_3 y_3 \dots$ olsun; burada $x$ ve $y$'nin basamakları dönüşümlü gelir. $g$'nin $Q$'dan $(0, 1)$'e birebir bir fonksiyon olduğunu ispatlayın.
3. $g$'nin örten olmadığını ispatlayın. ($0.191919\dots$ sayısına bakın.)
4. $Q \approx (0, 1)$ ve sonra $\mathbb{R} \times \mathbb{R} \approx \mathbb{R}$ sonucuna varın.
:::

## Konuşalım

- Hilbert'in oteli doludur ve yine de yeni bir misafiri kabul eder. Sonlu kümelerin hangi özelliğinin burada geçerli olmadığını bir arkadaşınıza açıklayın ve @sec:finite-sets içinde sonlu kümelerin farklı davrandığı yeri bulun.
- Galileo 1638'de kare sayıların bütün sayılarla eşlenebildiğini gördü ve “daha az”, “eşit” ve “daha çok” sözcüklerinin sonsuz kümelere uygulanmadığı sonucuna vardı. Cantor sözcükleri korudu ve onlara yeni bir anlam verdi. Kimin haklı olduğunu bir arkadaşınızla tartışın ve “aynı büyüklükte” için iyi bir tanımın ne yapması gerektiğini konuşun.
- Gerçek sayıların çoğunun sonlu bir tanımı yoktur (@sec:diagonal-argument). Böyle sayılar $\sqrt 2$ veya $\pi$ ile aynı anlamda var mıdır? Bir ispatta “var olmak”ın ne demek olduğunu konuşun.
- Süreklilik hipotezi olağan aksiyomlardan ne ispatlanabilir ne de çürütülebilir. Doğru mudur, yanlış mıdır, yoksa soru boş mudur? Her görüş için argüman toplayın.
