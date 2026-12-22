---
title: Alıştırmalar
source: content/F1-proofs/02-quantifiers/exercises.md
source_hash: "745764d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:quant-truth-values {level=1}
Her önermenin doğruluk değerini verin. $\exists$ içeren doğru bir önerme için bir tanık verin. $\forall$ içeren yanlış bir önerme için bir karşı örnek verin.

1. $\forall n \in \mathbb{N}, \; n^2 \ge 0$.
2. $\exists n \in \mathbb{N}, \; n + 5 = 2$.
3. $\exists x \in \mathbb{Z}, \; x + 5 = 2$.
4. $\forall x \in \mathbb{R}, \; x^2 + 1 > 0$.
5. $\forall n \in \mathbb{N}, \; n^2 + n$ çifttir.
6. $\exists x \in \mathbb{Q}, \; x^2 = \tfrac94$.
7. $\forall x \in \mathbb{R}, \; |x| = x$.
:::

::: exercise exr:quant-truth-sets {level=1}
Tanım kümesi 1'den 12'ye kadar olan doğal sayılardır. Her yüklemin doğruluk kümesini verin.

1. $x$, 12'yi böler.
2. $x^2 > 50$.
3. $x$ çifttir ve $x$, 12'yi böler.
4. $x$ tek sayıdır veya $x > 9$.
5. $x^2 - 7x + 12 = 0$.
6. $x$ çift ise $x > 6$.
:::

::: exercise exr:quant-symbols {level=1}
Her cümleyi simgelerle yazın. Her harfin tanım kümesinin ne olduğunu söyleyin.

1. Her tam sayı çifttir veya tektir.
2. Kendi karesine eşit olan bir gerçek sayı vardır.
3. Hiçbir doğal sayı negatif değildir.
4. Her pozitif gerçek sayının bir karekökü vardır.
5. En küçük bir doğal sayı vardır.
6. Her asal sayının tek sayı olduğu doğru değildir.
:::

::: exercise exr:quant-negate-words {level=1}
Her cümlenin değillemesini yazın. Değillemeyi sade sözcüklerle, “değil” en içe girecek şekilde yazın.

1. Odadaki her öğrencinin bir telefonu var.
2. Saat 7'den önce kalkan bir tren var.
3. Her $n$ tam sayısı için $n^2 \ge n$.
4. $x^2 = -1$ olan bir $x$ gerçek sayısı var.
5. 2'den büyük her çift sayı iki asalın toplamıdır.
6. Her gün ülkenin bir yerinde yağmur yağar.
:::

::: exercise exr:quant-lean-read {level=1 lean=true}
İşte dört satır Lean.

```lean
example : ∃ n : ℕ, n + n = 10 := ⟨5, rfl⟩
example : ∀ n : ℕ, 0 + n = n := fun n => Nat.zero_add n
example (h : ∀ x : ℤ, x * 0 = 0) : (7 : ℤ) * 0 = 0 := h 7
example : ∃ n : ℕ, n * n = 10 := ⟨3, rfl⟩
```

1. Her satırın önermesini bu kitabın simgeleriyle yazın.
2. $\exists$ içeren her satırda tanığı söyleyin. Üçüncü satırda `h` ispatının hangi nesneye uygulandığını söyleyin.
3. Lean bir satırı reddeder. Hangisini reddeder ve başka hiçbir tanık onu neden düzeltemez?
:::

::: exercise exr:quant-nested-truth {level=2}
Her önermenin doğruluk değerini bir gerekçeyle verin: bir tanık, İspatçı için bir kural ya da Şüpheci için kazandıran bir hamle.

1. $\forall x \in \mathbb{N}, \; \exists y \in \mathbb{N}, \; y > x$.
2. $\exists x \in \mathbb{N}, \; \forall y \in \mathbb{N}, \; y \ge x$.
3. $\exists x \in \mathbb{Z}, \; \forall y \in \mathbb{Z}, \; y \ge x$.
4. $\forall x, y \in \mathbb{Q}, \; x < y \Rightarrow \exists z \in \mathbb{Q}, \; x < z < y$.
5. $\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; x = 2y \vee x = 2y + 1$.
6. $\forall x \in \mathbb{Q}, \; x \ne 0 \Rightarrow \exists y \in \mathbb{Q}, \; xy = 1$.
7. $\forall x \in \mathbb{Z}, \; x \ne 0 \Rightarrow \exists y \in \mathbb{Z}, \; xy = 1$.
8. $\exists x \in \mathbb{R}, \; \forall y \in \mathbb{R}, \; xy = y$.
:::

::: exercise exr:quant-negate-nested {level=2}
Her önermenin değillemesini, “değil” en sona kadar içeri itilerek simgelerle yazın. Sonra önermenin ve değillemesinin hangisinin doğru olduğuna karar verin.

1. $\forall x \in \mathbb{R}, \; \exists y \in \mathbb{R}, \; x + y = 1$.
2. $\exists M \in \mathbb{R}, \; \forall n \in \mathbb{N}, \; n \le M$.
3. $\mathbb{R}$ üzerinde $\forall \varepsilon > 0, \; \exists \delta > 0, \; \delta < \varepsilon$.
4. $\forall x \in \mathbb{Z}, \; x \text{ çift} \Rightarrow \exists y \in \mathbb{Z}, \; x = 4y$.
:::

::: exercise exr:quant-condition {level=2}
Tanım kümesi $\mathbb{Z}$'dir.

1. $\forall x > 0, \; x^2 > x$ önermesini kısa yazım olmadan yazın ve doğru olup olmadığına karar verin.
2. $\exists x < 0, \; x^2 = 4$ önermesini kısa yazım olmadan yazın ve doğru olup olmadığına karar verin.
3. $x > 100$ olan hiçbir $x$ tam sayısı için $x^2 < 0$ olmadığı hâlde $\exists x, \; x > 100 \Rightarrow x^2 < 0$ önermesinin neden doğru olduğunu açıklayın.
4. $x > 0$ olan her $x$ tam sayısı için $x^2 > 0$ olduğu hâlde $\forall x, \; x > 0 \wedge x^2 > 0$ önermesinin neden yanlış olduğunu açıklayın.
:::

::: exercise exr:quant-finite-domain {level=2}
Tanım kümesi 1, 2, 3 sayılarıdır ve $P(x, y)$, “$x < y$” yüklemidir.

1. $\forall x \, \exists y \, P(x, y)$ önermesini “ve”, “veya” ve dokuz $P(a, b)$ önermesiyle, niceleyici kullanmadan yazın. Doğru mudur?
2. $\exists y \, \forall x \, P(x, y)$ için aynısını yapın.
3. Soru 1 ve 2'yi “$x \le y$” yüklemi için yeniden cevaplayın.
:::

::: exercise exr:quant-unique-proofs {level=2}
Her önermeyi ispatlayın ya da çürütün. Bir ispatta varlığı ve tekliği ayrı ayrı yazın.

1. $\exists! \, x \in \mathbb{R}, \; 3x - 7 = 2$.
2. $\exists! \, x \in \mathbb{R}, \; x^2 - 2x + 1 = 0$.
3. $\exists! \, x \in \mathbb{Z}, \; x^2 = x$.
4. $\exists! \, n \in \mathbb{N}, \; n + n = n$.
:::

::: exercise exr:quant-limit-game {level=2}
@sec:nested-quantifiers kısmındaki limit oyununu İspatçı olarak oynayın.

1. $a_n = \frac{1}{n + 1}$ ve $\varepsilon = 0.01$ için, her $n \ge N$ için $|a_n| < \varepsilon$ olacak şekilde bir $N$ indisi bulun.
2. $a_n = \frac{3}{n}$ ve $\varepsilon = 0.01$ için böyle bir $N$ bulun.
3. $a_n = \frac3n$ için, keyfî bir $\varepsilon > 0$ verildiğinde $N$'yi bulan bir kural verin ve bu kuralın kazandırdığını ispatlayın.
4. Şimdi Şüpheci olarak oynayın. $b_n = 1 + \frac1n$ dizisinin 0'a yakınsamadığını gösterin: her $N$ indisinin kaybettiği bir $\varepsilon > 0$ verin.
:::

::: exercise exr:quant-lean-push-neg {level=2 lean=true}
Her `sorry` yerine bir ispat yazın ve cevabınızı web düzenleyicisinde deneyin. `push Not` işleminden sonra, devam etmeden önce yeni hedefi yazın.

```lean
example : ¬ ∀ n : ℕ, n * n ≠ 16 := by
  push Not
  sorry

example : ¬ ∃ n : ℕ, n + 1 = 0 := by
  push Not
  sorry
```

`∃` içeren bir hedef için bir ikili, `∀` içeren bir hedef için `intro n` ve `omega` satırlarını kullanın.
:::

::: exercise exr:quant-distribute {level=3}
$P(x)$ ve $Q(x)$, bir $D$ tanım kümesi üzerinde yüklemler olsun.

1. $\forall x \, (P(x) \wedge Q(x))$ ile $\forall x \, P(x) \wedge \forall x \, Q(x)$ önermelerinin aynı doğruluk değerine sahip olduğunu ispatlayın.
2. $\exists x \, (P(x) \vee Q(x))$ ile $\exists x \, P(x) \vee \exists x \, Q(x)$ önermelerinin aynı doğruluk değerine sahip olduğunu ispatlayın.
3. $\forall x \, (P(x) \vee Q(x))$ ile $\forall x \, P(x) \vee \forall x \, Q(x)$ önermelerinin farklı doğruluk değerlerine sahip olabileceğini gösterin. İkisinden hangisi ötekini gerektirir?
4. $\exists x \, (P(x) \wedge Q(x))$ ile $\exists x \, P(x) \wedge \exists x \, Q(x)$ için aynısını yapın.
:::

::: exercise exr:quant-unique-forms {level=3}
$P(x)$ bir yüklem olsun. Aşağıdaki iki önermenin aynı doğruluk değerine sahip olduğunu ispatlayın: @def:unique-existence tanımındaki önerme,
$$ \exists x \, \bigl( P(x) \wedge \forall y \, (P(y) \Rightarrow y = x) \bigr) , $$
ve @sec:unique-existence kısmındaki ikinci biçim,
$$ \exists x \, P(x) \; \wedge \; \forall b \, \forall c \, \bigl( P(b) \wedge P(c) \Rightarrow b = c \bigr) . $$
:::

::: exercise exr:quant-bounded {level=3}
$\mathbb{R}$'den $\mathbb{R}$'ye bir $f$ fonksiyonu, $\exists M \in \mathbb{R}, \; \forall x \in \mathbb{R}, \; |f(x)| \le M$ olduğunda sınırlıdır.

1. $\forall x \in \mathbb{R}, \; \exists M \in \mathbb{R}, \; |f(x)| \le M$ önermesinin her $f$ fonksiyonu için doğru olduğunu gösterin. Bu neden her fonksiyonu sınırlı yapmaz?
2. “$f$ sınırlıdır” önermesinin değillemesini simgelerle ve sözcüklerle yazın.
3. $f(x) = x^2$ fonksiyonunun sınırlı olmadığını ispatlayın.
4. $f(x) = \frac{1}{1 + x^2}$ fonksiyonunun sınırlı olduğunu ispatlayın.
:::

::: exercise exr:quant-unique-numbers {level=3}
Gerçek sayılar hakkındaki tek türlü varlık önermelerinin her birini ispatlayın.

1. Öyle tek bir $e$ gerçek sayısı vardır ki her $x$ gerçek sayısı için $e \cdot x = x$ olur.
2. Her $a$ gerçek sayısı için $a + b = 0$ olan tek bir $b$ gerçek sayısı vardır.
3. Her $a \ne 0$ ve her $b$ ile $c$ için $ax + b = c$ olan tek bir $x$ gerçek sayısı vardır.
4. Madde 2'nin önermesini simgelerle yazın. $\forall a$ ile $\exists! \, b$ yer değiştirdiğinde önerme hâlâ doğru mudur?
:::

::: exercise exr:quant-prenex {level=4 source=enderton2001}
Bir formülün bütün niceleyicileri başta duruyorsa, örneğin $\forall x \, \exists y \, (P(x) \Rightarrow Q(y))$ formülündeki gibi, bu formül prenex biçimdedir. $P(x)$, en az bir nesnesi olan bir $D$ tanım kümesi üzerinde bir yüklem olsun ve $S$, içinde $x$ harfi geçmeyen bir önerme olsun.

1. $\forall x \, P(x) \wedge S$ ile $\forall x \, (P(x) \wedge S)$ önermelerinin aynı doğruluk değerine sahip olduğunu ve aynısının $\exists$ ile ve $\vee$ ile de geçerli olduğunu ispatlayın.
2. $(\forall x \, P(x)) \Rightarrow S$ ile $\exists x \, (P(x) \Rightarrow S)$ önermelerinin aynı doğruluk değerine sahip olduğunu ispatlayın. $D$'nin boş olmamasına nerede ihtiyaç duyarsınız?
3. $\forall x \, P(x) \Rightarrow \exists y \, Q(y)$ önermesinin bir prenex biçimini bulun.
4. Yüklemlerden $\neg$, $\wedge$, $\vee$, $\Rightarrow$ ve niceleyicilerle kurulan her formülün prenex biçimde denk bir formülünün neden bulunduğunu açıklayın.

Prenex biçim, matematiksel mantıkta standart bir adımdır [@enderton2001, Bölüm 2].
:::

## Konuşalım

- Açılıştaki yönetici ile temizlikçi arasındaki farkı bir arkadaşınıza açıklayın. Yalnızca “her” ve “bir” sözcüklerinin sırasıyla ayrılan başka bir günlük cümle çifti bulun.
- Okul kitaplarınızdan “bir sayı çifttir” ya da “bir üçgen ikizkenardır” gibi üç tanım toplayın. Bu tanımlar hangi niceleyicileri gizliyor?
- Bir arkadaşınızla $a_n = \frac1n$ ve $b_n = (-1)^n$ için limit oyununu oynayın. Her oyunu kim kazanır ve kazanan nasıl karar verir?
- “Her parlayan altın değildir.” Atasözünün ne demek istediğini ve sözcüklerinin ne söylediğini tartışın, ikisini de simgelerle yazın.
- Bir arkadaşınızla, boş tanım kümesi üzerinde “her $x$ için” önermesinin neden doğru olduğunu tartışın. Bu, Bölüm 1'deki hipotezi yanlış olan bir koşullu önermenin boş yere doğru olmasıyla uyuşuyor mu?
