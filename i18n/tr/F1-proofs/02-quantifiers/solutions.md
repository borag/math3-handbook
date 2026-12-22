---
title: Çözümler
source: content/F1-proofs/02-quantifiers/solutions.md
source_hash: "d77828d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:quant-predicates
1. $\mathbb{N}$ üzerinde: 0, 1, 2, 3. $\mathbb{Z}$ üzerinde: $-3, -2, -1, 0, 1, 2, 3$.
2. $P(x) \wedge Q(x)$: 6, 8, 10. $P(x) \Rightarrow Q(x)$ koşullu önermesi yalnızca $x$ çift ve $x \le 4$ olduğunda yanlıştır, yani 2 ve 4 için. Bu yüzden doğruluk kümesi 1, 3, 5, 6, 7, 8, 9, 10'dur.
3. Evet. Her gerçek sayı ikilisi için bir önerme verir ve bu önermelerin her biri doğrudur. Bu yüzden doğruluk kümesi bütün ikililerden oluşur.
:::

::: answer chk:quant-for-all-exists
1. (a) Doğru: her $n$ için $n + 1 > n$. (b) Yanlış: $1^2 = 1$ ve $2^2 = 4$, öbür tam sayıların kareleri ise 0 ya da en az 4'tür. (c) Yanlış: $x = \tfrac12$ için $x^3 = \tfrac18 < \tfrac12$ bulunur. (d) Doğru, tanık $x = \tfrac23$.
2. $P(1) \vee P(2) \vee P(3) \vee P(4)$, burada $P(x)$ “$x^2 = x + 2$” önermesidir. Önermeler $1 = 3$, $4 = 4$, $9 = 5$ ve $16 = 6$'dır. İkincisi doğrudur, bu yüzden “veya” doğrudur ve tanık 2'dir.
3. $\forall n \in \mathbb{Z}, \; n \text{ tek} \Rightarrow n^2 \text{ tek}$.
4. $y$ harfi bağlıdır, $x$ değildir. Cümle, her gerçek $y$ için $x + y > y$ olduğunu söyler, yani $x > 0$ olduğunu. Bu yüzden cümle ancak ve ancak $x > 0$ ise doğrudur.
:::

::: answer chk:quant-negation
1. (a) $\exists x \in \mathbb{R}, \; x^2 \le 0$. (b) $\forall n \in \mathbb{N}, \; n^2 \ne 2n$. (c) $\exists x > 0, \; \forall y > 0, \; y \ge x$.
2. (a) Değilleme doğrudur, tanık $x = 0$. (b) Önerme doğrudur, tanık $n = 2$ (ya da $n = 0$). (c) Önerme doğrudur: $x > 0$ için İspatçı $y = \tfrac{x}{2}$ cevabını verir.
3. “Sınıfta Tolstoy'dan hiçbir kitap okumamış bir öğrenci vardır.”
:::

::: answer chk:quant-nested
1. (a) Doğru, tanık $x = 0$. (b) Yanlış: $y = 0$ için $x < 0$ olan hiçbir doğal sayı yoktur. (c) Doğru: İspatçı $y = x^2$ cevabını verir. (d) Yanlış: aynı $y$ hem $0^2$'ye hem $1^2$'ye eşit olamaz.
2. $\tfrac1n < 0.003$ olmalı, yani $n > 333.3\ldots$ Bu yüzden $N = 334$ kazanır.
3. $\exists x \in \mathbb{R}, \; \forall y \in \mathbb{R}, \; y^2 \ne x$. Değilleme doğrudur: $x = -1$ bir tanıktır, çünkü hiçbir gerçek sayının karesi negatif değildir.
:::

::: answer chk:quant-unique
1. Varlık: $5 \cdot 3 - 2 = 13$. Teklik: $5b - 2 = 13$ ve $5c - 2 = 13$ ise $5b = 5c$, yani $b = c$.
2. Birincisi doğrudur: $x^2 < 1$ olan tek tam sayı 0'dır. İkincisi yanlıştır: $-1$, 0 ve 1'in üçü de $x^2 < 2$ sağlar.
3. Ya $P(n)$ sağlayan hiçbir doğal sayı yoktur ya da $P$ sağlayan iki farklı doğal sayı vardır.
:::

::: answer chk:quant-lean
1. $\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; y > x$. Doğrudur: İspatçı $y = x + 1$ cevabını verir.
2. Tanık 4'tür.
3. `∀ n, ∃ m, n < m`.
:::

## Alıştırmalar

::: solution exr:quant-truth-values
1. Doğru: bir karenin değeri hiçbir zaman negatif değildir.
2. Yanlış: her $n$ doğal sayısı için $n + 5 \ge 5 > 2$.
3. Doğru, tanık $x = -3$.
4. Doğru: $x^2 \ge 0$, bu yüzden $x^2 + 1 \ge 1 > 0$.
5. Doğru: $n^2 + n = n(n + 1)$ ve iki ardışık sayıdan biri çifttir.
6. Doğru, tanık $x = \tfrac32$.
7. Yanlış, karşı örnek $x = -1$: $|-1| = 1 \ne -1$.
:::

::: solution exr:quant-truth-sets
1. 1, 2, 3, 4, 6, 12.
2. 8, 9, 10, 11, 12, çünkü $7^2 = 49$ ve $8^2 = 64$.
3. 2, 4, 6, 12.
4. 1, 3, 5, 7, 9, 10, 11, 12.
5. 3, 4, çünkü $x^2 - 7x + 12 = (x - 3)(x - 4)$.
6. Koşullu önerme yalnızca $x \le 6$ olan çift sayılar için yanlıştır, yani 2, 4 ve 6 için. Bu yüzden doğruluk kümesi 1, 3, 5, 7, 8, 9, 10, 11, 12'dir.
:::

::: solution exr:quant-symbols
1. $\forall n \in \mathbb{Z}, \; n \text{ çift} \vee n \text{ tek}$.
2. $\exists x \in \mathbb{R}, \; x^2 = x$.
3. $\neg \exists n \in \mathbb{N}, \; n < 0$ veya aynı anlamda $\forall n \in \mathbb{N}, \; n \ge 0$.
4. $\forall x \in \mathbb{R}, \; x > 0 \Rightarrow \exists y \in \mathbb{R}, \; y^2 = x$.
5. $\exists m \in \mathbb{N}, \; \forall n \in \mathbb{N}, \; m \le n$.
6. $\neg \forall p \in \mathbb{N}, \; p \text{ asal} \Rightarrow p \text{ tek}$.
:::

::: solution exr:quant-negate-words
1. Odada telefonu olmayan bir öğrenci vardır.
2. Her tren saat 7'de ya da daha geç kalkar.
3. $n^2 < n$ olan bir $n$ tam sayısı vardır. (Bu değilleme yanlıştır: önerme doğrudur.)
4. Her $x$ gerçek sayısı için $x^2 \ne -1$.
5. 2'den büyük olup iki asalın toplamı olmayan bir çift sayı vardır.
6. Ülkenin hiçbir yerinde yağmur yağmayan bir gün vardır.
:::

::: solution exr:quant-lean-read
1. Dört önerme şunlardır: $\exists n \in \mathbb{N}, \; n + n = 10$; $\forall n \in \mathbb{N}, \; 0 + n = n$; $\forall x \in \mathbb{Z}, \; x \cdot 0 = 0$ hipotezi altında $\mathbb{Z}$ içinde $7 \cdot 0 = 0$ önermesi; ve $\exists n \in \mathbb{N}, \; n \cdot n = 10$.
2. Birinci satırın tanığı 5'tir. Üçüncü satırda `h`, 7 tam sayısına uygulanır. Son satırın tanığı 3'tür.
3. Lean son satırı reddeder, çünkü $3 \cdot 3 = 9 \ne 10$. Başka hiçbir tanık da işe yaramaz: $3^2 = 9 < 10 < 16 = 4^2$, bu yüzden karesi 10 olan bir doğal sayı yoktur ve önerme yanlıştır.
:::

::: solution exr:quant-nested-truth
1. Doğru. İspatçı $y = x + 1$ cevabını verir.
2. Doğru, tanık $x = 0$: her doğal sayı en az 0'dır.
3. Yanlış. Her $x$ için Şüpheci $y = x - 1$ cevabını verir ve $x - 1 \ge x$ yanlıştır.
4. Doğru. $x < y$ için İspatçı $z = \frac{x + y}{2}$ cevabını verir. Bu sayı rasyoneldir ve $x$ ile $y$ arasındadır.
5. Doğru. $x$ çiftse bir $y$ tam sayısı için $x = 2y$ olur. $x$ tekse $x - 1$ çifttir, bu yüzden bir $y$ tam sayısı için $x = 2y + 1$ olur.
6. Doğru. $x \ne 0$ için İspatçı $y = \frac1x$ cevabını verir. Bu sayı rasyoneldir.
7. Yanlış. Şüpheci $x = 2$ seçer. O zaman her $y$ tam sayısı için $xy = 2y$ çifttir, bu yüzden $xy \ne 1$.
8. Doğru, tanık $x = 1$: her $y$ için $1 \cdot y = y$.
:::

::: solution exr:quant-negate-nested
1. $\exists x \in \mathbb{R}, \; \forall y \in \mathbb{R}, \; x + y \ne 1$. Önerme doğrudur: İspatçı $y = 1 - x$ cevabını verir.
2. $\forall M \in \mathbb{R}, \; \exists n \in \mathbb{N}, \; n > M$. Değilleme doğrudur: her $M$ için $M$'den büyük bir doğal sayı vardır. Yani doğal sayıların üst sınırı yoktur.
3. $\exists \varepsilon > 0, \; \forall \delta > 0, \; \delta \ge \varepsilon$. Önerme doğrudur: İspatçı $\delta = \frac{\varepsilon}{2}$ cevabını verir.
4. $\exists x \in \mathbb{Z}, \; x \text{ çift} \wedge \forall y \in \mathbb{Z}, \; x \ne 4y$. Değilleme doğrudur, tanık $x = 2$: bu sayı çifttir ve $4y = 2$ denkleminin tam sayı çözümü yoktur.
:::

::: solution exr:quant-condition
1. $\forall x, \; x > 0 \Rightarrow x^2 > x$. Yanlış, karşı örnek $x = 1$: $1 > 0$ ama $1^2 = 1$ sayısı 1'den büyük değildir.
2. $\exists x, \; x < 0 \wedge x^2 = 4$. Doğru, tanık $x = -2$.
3. $x = 0$ alın. $0 > 100$ hipotezi yanlıştır, bu yüzden koşullu önerme doğrudur ve 0 bir tanıktır. Önerme, “$x^2 < 0$ olan bir $x > 100$ vardır” için yanlış bağlacı kullanır. Doğrusu $\exists x, \; x > 100 \wedge x^2 < 0$ olurdu ve bu yanlıştır.
4. $x = 0$ için $x > 0$ parçası yanlıştır, bu yüzden “ve” yanlıştır ve 0 bir karşı örnektir. Önerme, her tam sayının pozitif olduğunu söyler. Amaçlanan önerme $\forall x, \; x > 0 \Rightarrow x^2 > 0$'dır ve bu doğrudur.
:::

::: solution exr:quant-finite-domain
1. $\bigl(P(1,1) \vee P(1,2) \vee P(1,3)\bigr) \wedge \bigl(P(2,1) \vee P(2,2) \vee P(2,3)\bigr) \wedge \bigl(P(3,1) \vee P(3,2) \vee P(3,3)\bigr)$. Üçüncü parça yanlıştır, çünkü tanım kümesinde 3'ten büyük bir $y$ yoktur. Bu yüzden önerme yanlıştır.
2. $\bigl(P(1,1) \wedge P(2,1) \wedge P(3,1)\bigr) \vee \bigl(P(1,2) \wedge P(2,2) \wedge P(3,2)\bigr) \vee \bigl(P(1,3) \wedge P(2,3) \wedge P(3,3)\bigr)$. Her parçada yanlış bir önerme vardır: $P(1,1)$, $P(2,2)$ ve $P(3,3)$. Bu yüzden önerme yanlıştır.
3. “$x \le y$” için iki önerme de doğrudur. Soru 2'de son parça doğrudur, çünkü $1 \le 3$, $2 \le 3$ ve $3 \le 3$. O zaman @prop:exists-forall-implies-forall-exists gereğince soru 1'deki önerme de doğrudur ve burada $y = 3$ her $x$ için işe yarar.
:::

::: solution exr:quant-unique-proofs
1. Doğru. Varlık: $3 \cdot 3 - 7 = 2$. Teklik: $3b - 7 = 2$ ve $3c - 7 = 2$ ise $3b = 3c$, yani $b = c$.
2. Doğru. Varlık: $1 - 2 + 1 = 0$. Teklik: $x^2 - 2x + 1 = (x - 1)^2$ ve bir kare yalnızca sayı 0 olduğunda 0'dır. Bu yüzden her çözümde $x - 1 = 0$, yani $x = 1$.
3. Yanlış: 0 ve 1 iki farklı çözümdür.
4. Doğru. Varlık: $0 + 0 = 0$. Teklik: $n + n = n$ eşitliğinde iki taraftan $n$ çıkarırsanız $n = 0$ bulursunuz. Bu yüzden her çözüm 0'dır.
:::

::: solution exr:quant-limit-game
1. $\frac{1}{n + 1} < 0.01$ olmalı, yani $n + 1 > 100$. Bu yüzden $N = 100$ kazanır.
2. $\frac3n < 0.01$ olmalı, yani $n > 300$. Bu yüzden $N = 301$ kazanır.
3. Kural: $N > \frac{3}{\varepsilon}$ olan bir $N$ doğal sayısı seçin. O zaman her $n \ge N$ için $n > \frac3\varepsilon$ olur, dolayısıyla $\frac3n < \varepsilon$ ve $|a_n - 0| < \varepsilon$.
4. Şüpheci $\varepsilon = 1$ seçer. Her $N$ indisi için Şüpheci $n = N$ cevabını verir ($N = 0$ ise $n = 1$). O zaman $|b_n| = 1 + \frac1n > 1$ olur, yani $|b_n| < 1$ sağlanmaz. Bu yüzden “$b_n$, 0'a yakınsar” önermesi yanlıştır.
:::

::: solution exr:quant-lean-push-neg
`push Not` sonrasında ilk hedef `∃ n, n * n = 16` olur. Bir ispatı `⟨4, rfl⟩` çiftidir. İkinci hedef `∀ n, n + 1 ≠ 0` olur ve `intro n` ile `omega` satırları onu ispatlar.

```lean
example : ¬ ∀ n : ℕ, n * n ≠ 16 := by
  push Not
  exact ⟨4, rfl⟩

example : ¬ ∃ n : ℕ, n + 1 = 0 := by
  push Not
  intro n
  omega
```
:::

::: hint exr:quant-distribute
Madde 1 ve 2 için her iki tarafın, ancak ve ancak diğeri yanlışsa yanlış olduğunu gösterin. Madde 3 için tam sayıları alın, $P(x)$ “$x$ çifttir”, $Q(x)$ “$x$ tektir” olsun. Madde 4 için aynı yüklemleri kullanın. Her çiftte $\forall P \vee \forall Q$ veya $\exists (P \wedge Q)$ hakkındaki önerme diğerini gerektirir.
:::

::: hint exr:quant-unique-forms
Birinci biçimden ikinciye: tanık $x$ varlığı verir ve özelliği sağlayan iki nesne $b$ ile $c$ ikisi de $x$'e eşittir. İkinci biçimden birinciye: birinci parçanın tanığı $x$'i alın ve ikinci parçayı $b = y$ ile $c = x$'e uygulayın.
:::

::: hint exr:quant-bounded
1. Her $x$ için İspatçı $M = |f(x)|$ seçebilir ve bu sayı $x$'e bağlıdır. “$f$ sınırlıdır” önermesinde aynı $M$ bütün $x$'lere yetmelidir. Yönetici ile temizlikçiyi karşılaştırın.
2. $\forall M, \; \exists x, \; |f(x)| > M$: hiçbir sayı bütün değerleri sınırlamaz.
3. Verilen bir $M$ için $x = |M| + 1$ deneyin.
4. $1 + x^2 \ge 1$.
:::

::: hint exr:quant-unique-numbers
1. Varlık: $e = 1$. Teklik: $e$ ve $e'$ ikisi de işe yarıyorsa, $e$'nin özelliğinde $x = 1$ koyun ve $e \cdot 1$'i $e'$'nin özelliğiyle karşılaştırın. Ya da birinde $x = e'$, ötekinde $x = e$ koyun.
2. Varlık: $b = -a$. Teklik: $a + b = 0$ ve $a + b' = 0$ ise çıkarma yapın.
3. Varlık: $x = \frac{c - b}{a}$. Teklik: @ex:quant-unique-linear örneğindeki gibi.
4. $\forall a \in \mathbb{R}, \; \exists! \, b \in \mathbb{R}, \; a + b = 0$. Sıra değişirse aynı $b$'nin her $a$'ya yetmesi gerekirdi.
:::

::: hint exr:quant-prenex
1. $S$ doğruysa iki taraf da $\forall x \, P(x)$ der. $S$ yanlışsa sol taraf yanlıştır. Sağ taraf da yanlıştır, çünkü $D$ içinde bir $a$ nesnesi vardır ve $P(a) \wedge S$ yanlıştır. Boş olmayan tanım kümesi, $\forall$ ile $\wedge$ için ve $\exists$ ile $\vee$ için önemlidir.
2. $A \Rightarrow S \equiv \neg A \vee S$ ve yer değiştirme kuralını kullanın. Boş tanım kümesinde sol taraf $S$, sağ taraf yanlıştır.
3. $\exists x \, \exists y \, (P(x) \Rightarrow Q(y))$; tanım kümesinin boş olmadığı durumda.
4. Formülü adım adım kurun. Her adımda bağlı harfleri, iki niceleyici aynı harfi paylaşmayacak biçimde yeniden adlandırın ve niceleyicileri madde 1 ve 2'deki kurallarla ve yer değiştirme kuralıyla dışarı taşıyın.
:::
