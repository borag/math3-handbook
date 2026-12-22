---
title: Alıştırmalar
source: content/F1-proofs/06-relations/exercises.md
source_hash: "7b463004"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rel-test-properties {level=1}
Her bağıntı için yansıyan, simetrik, ters simetrik ve geçişken olup olmadığına karar verin. Her cevap için kısa bir ispat ya da bir karşı örnek verin.

1. $\mathbb{Z}$ üzerinde: $a \mathrel{R} b$ ancak ve ancak $a \leq b + 1$ ise.
2. $\mathbb{R}$ üzerinde: $x \mathrel{R} y$ ancak ve ancak $xy > 0$ ise.
3. $\mathbb{R}$ üzerinde: $x \mathrel{R} y$ ancak ve ancak $xy \geq 0$ ise.
4. $\mathbb{Z}$ üzerinde: $a \mathrel{R} b$ ancak ve ancak $a - b$, 5'in katı ise.
5. $\{1, 2, 3, 4\}$ üzerinde: $R = \{(1, 1), (2, 2), (3, 3), (4, 4), (1, 3), (3, 4), (1, 4)\}$.
6. Bir kasabada yaşayan ve her biri tek bir sokakta oturan insanların kümesi üzerinde: $p \mathrel{R} q$ ancak ve ancak $p$ ile $q$ aynı sokakta oturuyorsa.
:::

::: exercise exr:rel-tables-graphs {level=1}
$A = \{1, 2, 3, 4\}$ ve $R = \{(1, 2), (2, 3), (3, 4), (4, 1), (2, 2)\}$ olsun.

1. $R$'nin tablosunu yazın ve yönlü çizgesini çizin.
2. $R^{-1}$'i bir ikililer kümesi olarak yazın ve yönlü çizgesini çizin.
3. $R$'yi yansıyan yapmak için hangi ikilileri eklemelisiniz? Simetrik yapmak için hangilerini?
4. $R$, $A$'dan $A$'ya bir fonksiyonun grafiği midir? $R^{-1}$ öyle midir?
:::

::: exercise exr:rel-classes-compute {level=1}
Denklik sınıflarını bulun.

1. $\mathbb{Z}$ üzerinde 5 modülünde denklik. Her sınıfın beş elemanını sıralayın.
2. $\mathbb{R}$ üzerinde $x \sim y$ ancak ve ancak $x - y \in \mathbb{Z}$ ise. $[0]$, $[\frac12]$ ve $[\pi]$ sınıflarını betimleyin ve her sınıfın $[0, 1)$ aralığındaki bir temsilcisini bulun.
3. $\mathbb{R}^2$ üzerinde $(x, y) \sim (x', y')$ ancak ve ancak $x^2 + y^2 = x'^2 + y'^2$ ise. Sınıfları düzlemde birer şekil olarak betimleyin.
4. @def:int-pair tanımındaki bağıntı. $a, b \leq 5$ olan $(a, b)$ ikililerinden $(1, 3)$'ün sınıfında olanları sıralayın.
:::

::: exercise exr:rel-hasse-draw {level=1}
1. 30'un bölenlerinin bölünebilmeye göre Hasse diyagramını çizin. Onu @fig:hasse-subsets içindeki resimle karşılaştırın ve benzerliği açıklayın.
2. $\{1, 2, \dots, 8\}$ kümesinin bölünebilmeye göre Hasse diyagramını çizin. Maksimal ve minimal elemanlarını bulun. En büyük eleman var mı?
3. $\{1, 2, 3, 4\}$ kümesinin $\leq$ sıralamasına göre Hasse diyagramını çizin.
:::

::: exercise exr:rel-bounds-compute {level=1}
$(\mathbb{R}, \leq)$ içinde her kümenin üst sınırlarını, alt sınırlarını, en küçük üst sınırını ve en büyük alt sınırını, varsa, bulun. Kümenin en büyük ve en küçük elemanı olup olmadığını da söyleyin.

1. $(0, 1]$.
2. $\{\frac{1}{n} : n = 1, 2, 3, \dots\}$.
3. $\{x \in \mathbb{R} : x^2 < 4\}$.
4. $\{(-1)^n : n \in \mathbb{N}\}$.
5. $\mathbb{Z}$.
:::

::: exercise exr:rel-five-equivalences {level=2}
1. $\{1, 2, 3\}$ üzerindeki beş denklik bağıntısının her birini bir ikililer kümesi olarak yazın ve her birinin bölüntüsünü verin.
2. Dört elemanlı bir kümenin tam 15 bölüntüsü olduğunu ispatlayın. Onları blokların büyüklüklerine göre sayın: $4$, $3 + 1$, $2 + 2$, $2 + 1 + 1$ ve $1 + 1 + 1 + 1$.
3. $\{1, 2, 3\}$ üzerindeki bağıntılardan kaç tanesi yansıyandır? Kaç tanesi hem yansıyan hem simetriktir?
:::

::: exercise exr:rel-congruence-classes {level=2}
$n$ bir pozitif tam sayı olsun.

1. $a \equiv b \pmod{n}$ denkliğinin ancak ve ancak $a$ ile $b$'nin $n$'ye bölümünden kalanları aynı ise sağlandığını ispatlayın.
2. $\mathbb{Z}_4$'ün çarpım tablosunu $[0], [1], [2], [3]$ sınıflarıyla yazın.
3. Her tam sayının karesinin 4 modülünde 0'a ya da 1'e denk olduğunu ispatlayın. $4k + 3$ biçimindeki hiçbir tam sayının iki karenin toplamı olmadığı sonucunu çıkarın.
:::

::: exercise exr:rel-kernel-equivalence {level=2}
$f \colon A \to B$ bir fonksiyon olsun ve $A$ üzerinde $a \sim a'$, $f(a) = f(a')$ anlamına gelsin.

1. $\sim$ bağıntısının bir denklik bağıntısı olduğunu ispatlayın.
2. $a$'nın sınıfının $f^{-1}(\{f(a)\})$ ters görüntüsü olduğunu ispatlayın.
3. $\bar f([a]) = f(a)$ kuralının bir $\bar f \colon A/{\sim} \to B$ fonksiyonu tanımladığını ve $\bar f$'nin birebir olduğunu ispatlayın.
4. $\bar f$'nin $A/{\sim}$ kümesinden $f(A)$ görüntü kümesine birebir örten bir fonksiyon olduğu sonucunu çıkarın.
:::

::: exercise exr:rel-intersection-union {level=2}
$R$ ve $S$, $A \times A$'nın alt kümeleri olarak görülen, bir $A$ kümesi üzerindeki denklik bağıntıları olsun.

1. $R \cap S$'nin bir denklik bağıntısı olduğunu ispatlayın. Sınıfları, $R$ ve $S$'nin sınıfları cinsinden nelerdir?
2. $\{1, 2, 3\}$ üzerinde bir örnekle $R \cup S$'nin bir denklik bağıntısı olmak zorunda olmadığını gösterin. Hangi özellik bozulabilir?
3. $A$ üzerindeki iki kısmi sıralamanın kesişimi bir kısmi sıralama mıdır?
:::

::: exercise exr:rel-well-defined {level=2}
Her kuralın iyi tanımlı olup olmadığına karar verin. İspatlayın ya da aynı sınıfın, farklı değerler veren iki temsilcisini verin.

1. $f \colon \mathbb{Z}_6 \to \mathbb{Z}_3$, $f([a]) = [a]$.
2. $g \colon \mathbb{Z}_3 \to \mathbb{Z}_6$, $g([a]) = [a]$.
3. $h \colon \mathbb{Z}_6 \to \mathbb{Z}_6$, $h([a]) = [3a]$.
4. $k \colon \mathbb{Z}_5 \to \mathbb{Z}_5$, $k([a]) = [a^3 + 2a]$.
5. $p \colon \mathbb{Z}_4 \to \mathbb{Z}_4$, $p([a]) = [2^a]$, yalnızca $a \geq 0$ için.
:::

::: exercise exr:rel-lean-equivalence {level=2 lean=true}
Lean'de Mathlib ile `Equivalence r`, `r` bağıntısının yansıyan, simetrik ve geçişken olduğu anlamına gelir. Aşağıdaki ispat, “3'e bölümünden kalanı aynı olmak” bağıntısının `ℕ` üzerinde bir denklik bağıntısı olduğunu gösterir. `constructor` taktiği hedefi üç özelliğe böler ve her `·` bunlardan birinin ispatını başlatır.

```lean
example : Equivalence (fun a b : ℕ => a % 3 = b % 3) := by
  constructor
  · intro a
    rfl
  · intro a b h
    exact h.symm
  · intro a b c hab hbc
    sorry
```

Birinci madde `rfl` ile sağlanır, çünkü iki taraf da `a % 3`'tür. İkinci maddede `h`, `a % 3 = b % 3` eşitliğidir ve `h.symm` onu ters çevirir. `sorry` yerine, aynı tarzda, `hab` ve `hbc`'den `a % 3 = c % 3`'ü ispatlayan tek bir satır yazın. Sonra ispatı, 7'ye bölümden kalan için aynısını gösterecek biçimde değiştirin.
:::

::: exercise exr:rel-rationals-quotient {level=3}
$F = \mathbb{Z} \times (\mathbb{Z} \setminus \{0\})$ olsun; bu, $b \neq 0$ olan $(a, b)$ tam sayı ikililerinin kümesidir. $(a, b)$ ikilisi $\frac{a}{b}$ kesrini temsil eder. $(a, b) \sim (c, d)$, $ad = bc$ anlamına gelsin.

1. $\sim$ bağıntısının $F$ üzerinde bir denklik bağıntısı olduğunu ispatlayın. Geçişkenliğin ispatında $d \neq 0$ olduğunu kullanın.
2. $[(a, b)] + [(c, d)] = [(ad + bc, bd)]$ kuralının iyi tanımlı olduğunu ispatlayın. $bd \neq 0$ neden geçerlidir?
3. $[(a, b)] \cdot [(c, d)] = [(ac, bd)]$ kuralının iyi tanımlı olduğunu ispatlayın.
4. $[(a, b)] \mapsto a$ kuralının iyi tanımlı olmadığını gösterin.
:::

::: exercise exr:rel-maximal-finite {level=3}
1. Kısmi sıralı bir kümenin boş olmayan her sonlu $S$ alt kümesinin bir maksimal elemanı olduğunu ispatlayın. (Herhangi bir elemandan başlayın; maksimal değilse daha büyük bir elemana geçin. Bu neden durmak zorundadır?)
2. Sonlu bir kısmi sıralı kümenin tek bir maksimal elemanı varsa, bu elemanın en büyük eleman olduğunu ispatlayın.
3. Madde 2'nin sonsuz kısmi sıralı kümelerde geçersiz olduğunu gösterin. $A = \mathbb{N} \cup \{m\}$ alın; burada $\mathbb{N}$ kendi $\leq$ sıralamasına sahiptir ve $m$ kendisinden başka hiçbir elemanla karşılaştırılamaz. $m$'nin tek maksimal eleman olduğunu ve $A$'nın en büyük elemanı olmadığını ispatlayın.
:::

::: exercise exr:rel-int-pairs-multiplication {level=3}
@def:int-pair tanımındaki $\sim$ bağıntısını kullanın.

1. $[(a, b)] \cdot [(c, d)] = [(e, f)]$ kuralının $(a - b)(c - d)$ ile örtüşmesini sağlayan $(e, f)$ ikilisini bulun; $e$ ve $f$ yalnızca toplama ve çarpma ile $a, b, c, d$'den oluşturulsun.
2. Bu kuralın iyi tanımlı olduğunu ispatlayın. (Her seferinde yalnızca bir ikiliyi değiştirin.)
3. $[(0, 1)] \cdot [(0, 1)] = [(1, 0)]$ olduğunu, yani $(-1) \cdot (-1) = 1$ olduğunu ispatlayın.
:::

::: exercise exr:rel-lub-lcm {level=3}
Pozitif tam sayıları bölünebilmeye göre sıralayın.

1. $\{a, b\}$ kümesinin en küçük üst sınırının $a$ ile $b$'nin en küçük ortak katı olduğunu ispatlayın. $a$ ile $b$'nin her ortak katının onların en küçük ortak katının bir katı olduğu bilgisini kullanabilirsiniz (Bölüm 8 bunu ispatlar).
2. Bütün pozitif tam sayıların kümesinin en küçük üst sınırını bulun ya da var olmadığını ispatlayın.
3. Kümeye 0'ı ekleyin ve $\mathbb{N}$'yi bölünebilmeye göre sıralayın; burada her $a$ için $a \mid 0$ olsun. 0'ın en büyük eleman olduğunu ve $\mathbb{N}$'nin her alt kümesinin bir en küçük üst sınırı olduğunu gösterin. (Boş olmayan her pozitif tam sayı kümesinin bir en küçük elemanı olduğunu kullanabilirsiniz.)
:::

::: exercise exr:rel-lean-dvd-trans {level=3 lean=true}
Lean'de `a ∣ b` (`\mid` ile yazılır), `∃ c, b = a * c` anlamına gelir. Bölünebilmenin `ℕ` üzerinde geçişken olduğunu ispatlayın:

```lean
example (a b c : ℕ) (h1 : a ∣ b) (h2 : b ∣ c) : a ∣ c := by
  obtain ⟨k, hk⟩ := h1
  sorry
```

`obtain`'den sonra `hk` hipotezi `b = a * k` olur. `h2`'nin çarpanını aynı biçimde alın. Sonra hedefin çarpanını, @ex:rel-divides-order örneğindeki ispatta olduğu gibi, bir sayı ve bir ispattan oluşan `⟨_, _⟩` ikilisi olarak verin. `rw` taktiği `hk` ile, ikinci eşitlikle ve `Nat.mul_assoc` ile ispatı bitirir. Son olarak, önermeyi tek satırda ispatlayan Mathlib lemmasını bulun.
:::

::: exercise exr:rel-szpilrajn {level=4 source=szpilrajn1930}
$A$ üzerindeki bir $\leq$ tam sıralaması, $a \preceq b$ olması $a \leq b$ olmasını gerektiriyorsa bir $\preceq$ kısmi sıralamasını genişletir. Örneğin pozitif tam sayılar üzerindeki $\leq$, bölünebilmeyi genişletir.

1. $\preceq$, $n$ elemanlı sonlu bir $A$ kümesi üzerinde bir kısmi sıralama olsun. $A$ üzerinde $\preceq$'yi genişleten bir tam sıralama olduğunu ispatlayın. $A$'nın bir minimal elemanı $a_1$'i alın (sıralama ters çevrilince @exr:rel-maximal-finite alıştırmasından böyle bir elemanın var olduğu çıkar), sonra $A \setminus \{a_1\}$'nin bir minimal elemanı $a_2$'yi alın ve böyle devam edin. $A$'yı $a_1, a_2, \dots, a_n$ olarak sıralayın ve bu sıralamanın $\preceq$'yi genişlettiğini ispatlayın.
2. $\{1, 2, 3, 4, 6, 12\}$ üzerinde bölünebilmeyi genişleten bütün tam sıralamaları bulun.
3. Edward Szpilrajn 1930'da, sonsuz kümeler de dâhil olmak üzere herhangi bir küme üzerindeki her kısmi sıralamanın bir tam sıralamaya genişletilebileceğini ispatladı [@szpilrajn1930]. $\mathbb{N}$'nin sonlu alt kümeleri için böyle bir sıralamayı elle kurabilirsiniz. $\mathbb{N}$'nin sonlu alt kümelerinin kümesi üzerinde, $S \subsetneq T$ olduğunda $S$'nin $T$'den önce geldiği bir tam sıralama bulun. ($S$ ile $T$'yi, $(S \setminus T) \cup (T \setminus S)$ kümesinin en büyük elemanına bakarak karşılaştırın.)
:::

## Konuşalım

- Bir arkadaşınıza, “aynı doğum gününe sahip” bağıntısının bir okulun insanlarını neden sınıflara ayırdığını, “arkadaştır” bağıntısının ise neden ayırmadığını açıklayın. Arkadaşlık için denklik bağıntısının üç özelliğinden hangisi bozulur?
- Bir bölüm kümesi, elemanlar arasındaki bazı farkları “unutur”. Matematik dışında farklı nesneleri aynı saydığımız örnekler bulun: aynı değerdeki madenî paralar, bir kitabın kopyaları, bir şarkının farklı oktavlardaki notaları. Her durumda denklik bağıntısı nedir ve sınıflar neyi temsil eder?
- Sözlük sıralaması bir sözlük için en iyi sıralama mıdır? Kelimeler üzerinde, örneğin önce uzunluğa göre gibi başka sıralamaları ve her birinin tam sıralamanın hangi özelliklerine sahip olduğunu tartışın.
