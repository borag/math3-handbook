---
title: Alıştırmalar
source: content/F1-proofs/11-n-to-q/exercises.md
source_hash: "cf7e3609"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:nq-peano-or-not {level=1}
Başlangıcı $z$ ve adımı $s$ olan her kümenin bir Peano sistemi olup olmadığına karar verin (@def:peano-system). Değilse, sağlanmayan her aksiyomun adını verin ve bir gerekçe gösterin.

1. 2'nin kuvvetleri, $\{1, 2, 4, 8, \dots\}$, $z = 1$ ve $s(x) = 2x$ ile.
2. $\mathbb{Z}$, $z = 0$ ve $s(n) = n + 1$ ile.
3. $\mathbb{N}$, $z = 0$ ve $s(n) = n + 2$ ile.
4. $\{0\}$ kümesi, $z = 0$ ve $s(0) = 0$ ile.
5. $\mathbb{N}$, $z = 1$ ve $s(n) = n + 1$ ile.
:::

::: exercise exr:nq-compute-recursion {level=1}
1. $2 + 3$ ve $3 \cdot 2$ işlemlerini @eq:nq-add ve @eq:nq-mul ile, @sec:nat-arithmetic içindeki gibi adım adım hesaplayın. Gerektiğinde her sayıyı $3 = s(2)$ gibi bir ardıl olarak yazın.
2. Özyineleme teoremi (@thm:recursion-theorem), $X = \mathbb{N}$, $a = 3$ ve $g(x) = x^2$ için bir $f$ fonksiyonu verir. $f(0)$, $f(1)$, $f(2)$ ve $f(3)$ değerlerini hesaplayın ve $f(n)$ için bir formül bulun.
3. Teorem, $X = \{0, 1\}$, $a = 0$ ve $g(x) = 1 - x$ için hangi $f$ fonksiyonunu verir? $f(n) = 1$ olan $n$ sayılarının kümesini tarif edin.
:::

::: exercise exr:nq-add-assoc {level=1}
Her $k, m, n \in \mathbb{N}$ için $(k + m) + n = k + (m + n)$ olduğunu ispatlayın. $n$ üzerinden tümevarım kullanın ve yalnızca @eq:nq-add denklemini kullanın. Sonra @sec:nat-arithmetic içindeki sonuçlardan $s(n) = n + 1$ ve $n + 1 = 1 + n$ eşitliklerini ispatlayın.
:::

::: exercise exr:nq-pairs-compute {level=1}
Temsilcilerle hesaplayın ve her sonucu olağan bir tam sayı olarak veya en sade biçimde bir kesir olarak verin.

1. $\mathbb{Z}$ içinde $[(3, 7)] + [(5, 1)]$ ve $[(3, 7)] \cdot [(5, 1)]$.
2. $-[(4, 9)]$ ve $x + [(6, 2)] = [(1, 8)]$ eşitliğini sağlayan $x$ tam sayısı.
3. @eq:nq-rat-ops ile $\mathbb{Q}$ içinde $\frac23 + \frac{-1}{6}$ ve $\frac{3}{-4} \cdot \frac{8}{9}$.
4. $\frac{-4}{6}$ sayısının tersi ve sınıfında bulunan, $b > 0$ olan bir $(a, b)$ ikilisi.
:::

::: exercise exr:nq-decimals-compute {level=1 compute=true}
1. Uzun bölme ile $\frac{1}{13}$, $\frac37$ ve $\frac{1}{12}$ sayılarının ondalık açılımlarını bulun. Tekrar eden bloğu işaretleyin.
2. $0.\overline{36}$ ve $0.1\overline{6}$ sayılarını en sade biçimde kesir olarak yazın.
3. @sec:rationals içindeki `Expand` fonksiyonunu kullanarak, $\frac{1}{q}$ sayısının bloğunun, @prop:nq-decimal-repeats ile izin verilen en büyük uzunluk olan $q - 1$ basamaktan oluştuğu her $3 \leq q \leq 50$ sayısını bulun. Bu sayıların ortak noktası nedir?
:::

::: exercise exr:nq-lean-add-assoc {level=1 lean=true}
@sec:numbers-in-lean içindeki ortamda, `MyNat` üzerinde toplamanın birleşme özelliğine sahip olduğunun ispatını tamamlayın:

```lean
theorem add_assoc' (a b c : MyNat) : add (add a b) c = add a (add b c) := by
  induction c with
  | zero => sorry
  | succ k ih => sorry
```

Adımları @exr:nq-add-assoc için yazdığınız ispatla karşılaştırın.
:::

::: exercise exr:nq-mul-comm {level=2}
@prop:nq-mul-rules önermesinin 1, 3 ve 4. maddelerini ispatlayın. 3. madde için $n$ üzerinden tümevarım kullanın ve adımda 1. maddeyi kullanın.
:::

::: exercise exr:nq-int-order {level=2}
Tam sayılar için, @sec:integer-pairs içindeki gibi, $[(a, b)] \leq [(c, d)]$ ifadesi $a + d \leq b + c$ anlamına gelsin.

1. Bağıntının iyi tanımlı olduğunu ispatlayın: $(a, b) \sim (a', b')$ ve $(c, d) \sim (c', d')$ ise, ancak ve ancak $a' + d' \leq b' + c'$ ise $a + d \leq b + c$ olur.
2. Bağıntının $\mathbb{Z}$ üzerinde bir tam sıralama olduğunu ispatlayın.
3. Her $x, y, w$ tam sayısı için $x \leq y$ ifadesinin $x + w \leq y + w$ verdiğini ispatlayın.
:::

::: exercise exr:nq-minus-times-minus {level=2}
1. Yalnızca @prop:nq-int-rules önermesinin 1 ve 2. kurallarını kullanarak her $x, y$ tam sayısı için $x \cdot 0 = 0$, $(-x) y = -(xy)$ ve $(-x)(-y) = xy$ olduğunu ispatlayın.
2. $\odot$, $\mathbb{Z}$ üzerinde, @prop:nq-int-rules önermesinin 1 ve 2. kurallarının çarpım yerine $\odot$ ile geçerli olduğu herhangi bir çarpma olsun. $\odot$ işleminin, $\mathbb{N}$ kopyası üzerinde $\mathbb{N}$ çarpımıyla uyuştuğunu varsayalım: her $m, n \in \mathbb{N}$ için $m \odot n = mn$. Her $x$ ve $y$ tam sayısı için $x \odot y = xy$ olduğunu ispatlayın.
3. 2\. maddenin “eksi çarpı eksi artıdır” kuralı hakkında ne söylediğini açıklayın.
:::

::: exercise exr:nq-rat-order {level=2}
Paydaları pozitif ($b, d > 0$) olan rasyonel sayılar için, @sec:rationals içindeki gibi, $\frac{a}{b} \leq \frac{c}{d}$ ifadesi $ad \leq bc$ anlamına gelsin.

1. Bağıntının iyi tanımlı olduğunu ispatlayın. $\mathbb{Z}$ içinde $u \leq v$ ve $w > 0$ ifadelerinin $uw \leq vw$ verdiğini ve bunun karşıtını kullanın.
2. $x \leq y$ ifadesinin $x + w \leq y + w$ verdiğini, $0 \leq x$ ve $0 \leq y$ ifadelerinin $0 \leq xy$ verdiğini ispatlayın.
3. Ancak ve ancak $a$ ile $b$ aynı işaretliyse $\frac{a}{b} > 0$ olduğunu ispatlayın.
:::

::: exercise exr:nq-dense {level=2}
1. $x < y$ rasyonel sayılar olsun. $x < \frac{x + y}{2} < y$ olduğunu ispatlayın.
2. $x$ ile $y$ arasında sonsuz sayıda rasyonel sayı bulunduğu sonucuna varın.
3. $x > 0$ olan hiçbir rasyonel sayının en küçük pozitif rasyonel sayı olmadığını ispatlayın.
4. Her $x > 0$ rasyonel sayısı için $\frac{1}{n + 1} < x$ olacak şekilde bir $n$ doğal sayısı bulunduğunu ispatlayın.
:::

::: exercise exr:nq-lean-succ-mul {level=2 lean=true}
@sec:numbers-in-lean içindeki ortamda, orada tanımlandığı gibi `mul` ile, ispatı tamamlayın:

```lean
theorem succ_mul (m n : MyNat) : mul (succ m) n = add (mul m n) n := by
  induction n with
  | zero => rfl
  | succ k ih =>
    show add (mul (succ m) k) (succ m) = add (add (mul m k) m) (succ k)
    sorry
```

`ih`, `add_succ`, `add_assoc` ve `add_comm` kullanın. Bu, @prop:nq-mul-rules önermesinin hangi maddesidir?
:::

::: exercise exr:nq-decimals-rational {level=3}
1. $x = 0.\overline{b_1 b_2 \cdots b_l}$ olsun; bu, $l$ basamaklık bloğu ilk basamaktan itibaren tekrar eden bir ondalık gösterimdir. $B$, basamakları $b_1 b_2 \cdots b_l$ olan doğal sayı olsun. $x = \frac{B}{10^l - 1}$ olduğunu ispatlayın. @sec:rationals içindeki $0.\overline{27}$ örneğindeki gibi $(10^l - 1) x = B$ eşitliğini kullanabilirsiniz.
2. Bunu, $k + 1$. basamaktan itibaren tekrar eden $0.a_1 \cdots a_k \overline{b_1 \cdots b_l}$ ondalık gösterimine genişletin.
3. Bir gerçek sayının ancak ve ancak ondalık açılımı tekrar ediyorsa rasyonel olduğu sonucuna varın. 1. maddenin formülü $0.\overline{9}$ için ne verir?
:::

::: exercise exr:nq-gap-three {level=3}
$B = \{q \in \mathbb{Q} : q^2 < 3\}$ olsun.

1. Hiçbir rasyonel sayının karesinin 3 olmadığını ispatlayın.
2. @sec:gaps-in-q içindeki $N$ dönüşümü gibi bir $M(b)$ dönüşümü bulun ve @eq:nq-newton özdeşliklerinin yerini alan iki özdeşliği ispatlayın.
3. $B$ kümesinin $\mathbb{Q}$ içinde en küçük üst sınırı olmadığını ispatlayın.
4. 2'den başlayın ve $M$'yi üç kez uygulayın. Sonuç $\sqrt3$'e ne kadar yakındır?
:::

::: exercise exr:nq-recursion-parameter {level=3}
$X$ bir küme, $a \in X$ ve $h \colon \mathbb{N} \times X \to X$ bir fonksiyon olsun.

1. $f(0) = a$ eşitliğini ve her $n$ için $f(s(n)) = h(n, f(n))$ eşitliğini sağlayan tek bir $f \colon \mathbb{N} \to X$ fonksiyonu bulunduğunu ispatlayın. @thm:recursion-theorem teoremini $Y = \mathbb{N} \times X$ kümesine, $(0, a)$ başlangıcına ve $g(n, x) = (s(n), h(n, x))$ adımına uygulayın.
2. 1\. maddeyi kullanarak $n!$ sayısını tanımlayın.
3. Fibonacci sayıları $F_0 = 0$, $F_1 = 1$ ve $F_{n + 2} = F_{n + 1} + F_n$ eşitliklerini sağlar. @thm:recursion-theorem teoreminin $(F_n, F_{n + 1})$ ikililerini vermesi için bir $Y$ kümesi, bir başlangıç ve bir adım seçin.
:::

::: exercise exr:nq-lean-add-cancel {level=3 lean=true}
@sec:numbers-in-lean içindeki ortamda, sağdan sadeleştirmeyi ispatlayın:

```lean
theorem add_right_cancel' (m n k : MyNat) (h : add m k = add n k) : m = n := by
  sorry
```

`k` üzerinden tümevarım kullanın. Lean, `MyNat` tanımından `MyNat.succ.inj : succ a = succ b → a = b` lemmasını üretir. Bu lemma, @def:peano-system tanımındaki hangi aksiyomu ifade eder?
:::

::: exercise exr:nq-peano-unique {level=4 source=dedekind1888}
$(P, z, s)$ ve $(P', z', s')$ iki Peano sistemi olsun.

1. @thm:recursion-theorem teoremini kullanarak $\varphi(z) = z'$ ve $\varphi(s(n)) = s'(\varphi(n))$ olan bir $\varphi \colon P \to P'$ fonksiyonu elde edin.
2. $\varphi$ fonksiyonunun birebir örten olduğunu ispatlayın.
3. $\varphi$ fonksiyonunun toplamları ve çarpımları koruduğunu ispatlayın: $\varphi(m + n) = \varphi(m) + \varphi(n)$ ve $\varphi(mn) = \varphi(m) \varphi(n)$; burada her sistemin aritmetiği @sec:nat-arithmetic içindeki gibidir.

Demek ki herhangi iki Peano sistemi yalnızca elemanlarının adlarında ayrılır. Dedekind bunu 1888'de ispatladı.
:::

::: exercise exr:nq-ordered-field-contains-q {level=4}
$F$ bir sıralı cisim olsun: $x \leq y$ ifadesinin $x + w \leq y + w$ verdiği, $0 \leq x$ ve $0 \leq y$ ifadelerinin $0 \leq xy$ verdiği bir tam sıralamaya sahip bir cisim.

1. $F$ içinde $0 < 1$ olduğunu ispatlayın.
2. $\iota \colon \mathbb{N} \to F$ fonksiyonunu özyinelemeyle, $\iota(0) = 0$ ve $\iota(s(n)) = \iota(n) + 1$ olacak şekilde tanımlayın. $\iota$ fonksiyonunun toplamları, çarpımları ve sıralamayı koruduğunu ve birebir olduğunu ispatlayın.
3. $\iota$ fonksiyonunu $\iota([(a, b)]) = \iota(a) - \iota(b)$ ile $\mathbb{Z}$ kümesine, sonra $\iota(\frac{a}{b}) = \iota(a) \, \iota(b)^{-1}$ ile $\mathbb{Q}$ kümesine genişletin. Her iki kuralın da iyi tanımlı olduğunu ve $\mathbb{Q} \to F$ dönüşümünün birebir olduğunu, toplamları, çarpımları ve sıralamayı koruduğunu ispatlayın.

Demek ki her sıralı cisim $\mathbb{Q}$ kümesinin bir kopyasını içerir. Özellikle $\mathbb{R}$ de içerir.
:::

## Konuşalım

- Peano aksiyomları bir sayının ne olduğu hakkında hiçbir şey söylemez. Yalnızca sayıların birbirine nasıl bağlandığını söyler. 3 sayısı bir nesne midir, yoksa bir zincirdeki bir yer midir? @exr:nq-peano-unique alıştırmasının bu soruyu çözüp çözmediğini bir arkadaşınızla tartışın.
- “Eksi çarpı eksi artıdır” kuralı çoğu zaman bir olgu olarak öğretilir. @exr:nq-minus-times-minus alıştırmasından sonra, bunu ikililer kullanmadan daha küçük bir öğrenciye nasıl açıklarsınız?
- $\frac12$ rasyonel sayısı bu bölümde sonsuz sayıda ikiliden oluşan bir kümedir, Lean içinde ise indirgenmiş bir ikilidir. İkisi de aynı aritmetiği verir. Hangi tanımı tercih edersiniz ve neden?
- Rasyonel sayıların boşlukları vardır, yine de pratikte her ölçüm bir rasyonel sayı verir. Gerçek sayılara neden ihtiyacımız var? Lehte ve aleyhte argümanlar toplayın.
