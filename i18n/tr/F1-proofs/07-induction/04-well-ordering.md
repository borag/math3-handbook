---
title: İyi sıralama ilkesi
source: content/F1-proofs/07-induction/04-well-ordering.md
source_hash: "e65209e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eleman sayısı en az bir olan herhangi bir doğal sayı kümesi alın. Karın yağdığını gördüğünüz yılların kümesi, 1000'in üstündeki çift sayıların kümesi ve $\{14, 9, 3, 10, 6, 5\}$ kümesi örnektir. Bu kümelerin her birinin bir en küçük elemanı vardır. Sonuncu küme için bu eleman 3'tür. Bu, ispat gerektirmeyecek kadar apaçık görünür ama başka sayı sistemlerinde doğru değildir: pozitif rasyonel sayıların en küçük elemanı yoktur, çünkü $q / 2$ sayısı $q$'dan küçüktür. Bu kısımda boş olmayan her doğal sayı kümesinin bir en küçük elemanı olduğunu ispatlıyoruz ve bu olgunun başka bir biçimde tümevarım olduğunu gösteriyoruz.

## En küçük elemanlar

::: definition def:least-element
$S$, $\mathbb{N}$'nin bir alt kümesi olsun. Her $s \in S$ için $m \leq s$ ise $m \in S$ elemanına $S$'nin **en küçük eleman**ı (least element) denir.
:::

Bir kümenin en çok bir en küçük elemanı vardır: $m$ ve $m'$ ikisi de en küçük eleman ise $m \leq m'$ ve $m' \leq m$ olur, yani $m = m'$. En küçük eleman varsa onu $\min S$ ile yazarız.

::: example ex:ind-least-elements
1. $\{14, 9, 3, 10, 6, 5\}$ kümesinin en küçük elemanı 3'tür.
2. Asal sayılar kümesinin en küçük elemanı 2'dir.
3. $\{n \in \mathbb{N} : n^2 > 50\}$ kümesinin en küçük elemanı 8'dir, çünkü $7^2 = 49$ ve $8^2 = 64$.
4. Boş kümenin en küçük elemanı yoktur, çünkü hiç elemanı yoktur.
:::

@fig:least-element içindeki resim en küçük elemanı olan bir kümeyi ve en küçük elemanı olmayan bir rasyonel sayı kümesini gösteriyor.

::: figure fig:least-element {fig=f1-least-element width=1.0}
(a) Boş olmayan bir doğal sayı kümesinin en küçük elemanı vardır. (b) Rasyonel sayılardan oluşan $\{1, \tfrac12, \tfrac13, \dots\}$ kümesinin en küçük elemanı yoktur: elemanları kümede olmayan 0'a doğru yığılır.
:::

@fig:least-element içindeki (b) kümesi, en küçük elemanı olmayan bir örnektir. Bu küme pozitif rasyonel sayılardan oluşur, boş değildir ve her $1/n$ elemanı için $1/(n + 1)$ elemanı daha küçüktür. $\mathbb{Z}$ tam sayılar kümesinin de en küçük elemanı yoktur, çünkü $z - 1 < z$.

::: theorem thm:well-ordering (İyi sıralama ilkesi)
$\mathbb{N}$'nin boş olmayan her alt kümesinin bir en küçük elemanı vardır.
:::

::: proof
$S \subseteq \mathbb{N}$ olsun ve $S$'nin en küçük elemanı olmadığını varsayalım. $S$'nin boş olduğunu ispatlayacağız. $P(n)$, “$n \notin S$” önermesi olsun. Her $n$ için $P(n)$'yi güçlü tümevarımla ispatlıyoruz (@thm:strong-induction).

Başlangıç adımı. $0 \in S$ ise 0, $S$'nin en küçük elemanıdır, çünkü her $s \in \mathbb{N}$ için $0 \leq s$. O hâlde $0 \notin S$.

Tümevarım adımı. $k \in \mathbb{N}$ olsun ve $0, 1, \dots, k$ sayılarının $S$'de olmadığını varsayalım. $k + 1 \in S$ ise $S$'nin her elemanı en az $k + 1$ olur, yani $k + 1$, $S$'nin en küçük elemanıdır. Bu mümkün değildir, bu yüzden $k + 1 \notin S$.

Demek ki hiçbir doğal sayı $S$'de değildir ve $S$ boştur. Bu, teoremin karşıt tersidir.
:::

::: lean thm:well-ordering
:::

Teoremin adı sıralama teorisinden gelir: boş olmayan her alt kümesinin bir en küçük elemanı varsa bir sıralamaya iyi sıralama denir. $\mathbb{N}$ üzerindeki $\leq$ sıralamasının bir iyi sıralama olduğunu söyleyen ilkeye **iyi sıralama ilkesi** (well-ordering principle) denir.

## İyi sıralama tümevarımı verir

İyi sıralamayı tümevarımdan ispatladık. İspat ters yönde de işler, yani iki ilke $\mathbb{N}$ hakkında aynı şeyi söyler.

::: proposition prop:well-ordering-gives-induction (İyi sıralama tümevarımı verir)
$\mathbb{N}$'nin boş olmayan her alt kümesinin bir en küçük elemanı olduğunu varsayalım. $P(n)$ bir önerme olsun; $P(0)$ doğru olsun ve her $k \in \mathbb{N}$ için $P(k) \Rightarrow P(k + 1)$ olsun. O zaman her $n \in \mathbb{N}$ için $P(n)$ doğrudur.
:::

::: proof
$C = \{n \in \mathbb{N} : P(n) \text{ yanlış}\}$ olsun, yani karşı örnekler kümesi. $C$'nin boş olmadığını varsayalım. O zaman $C$'nin bir en küçük elemanı $m$ vardır. $P(0)$ doğru olduğu için $m \neq 0$, dolayısıyla bir $k \in \mathbb{N}$ için $m = k + 1$ olur. $k < m$ ve $m$ en küçük karşı örnek olduğu için $k \notin C$, yani $P(k)$ doğrudur. O zaman $P(k + 1) = P(m)$ doğrudur, yani $m \notin C$. Bu bir çelişkidir, dolayısıyla $C$ boştur.
:::

## En küçük karşı örnek

@prop:well-ordering-gives-induction önermesinin ispatı bir ispat yöntemi verir. Her $n$ için $P(n)$'nin doğru olduğunu ispatlamak için önermenin yanlış olduğunu varsayın, yanlış olduğu en küçük $n$'yi alın ve yine yanlış olduğu daha küçük bir $n$ bulun. Çelişki, karşı örnek olmadığını gösterir. Bu, en küçük karşı örnek yöntemidir. Güçlü tümevarımın başka bir kılıktaki hâlidir ve bazı ispatlar bu kılıkta daha doğal okunur.

::: example ex:ind-sqrt-two (2'nin karekökü)
$\sqrt{2}$ sayısının rasyonel sayı olmadığını ispatlıyoruz. Rasyonel olduğunu varsayalım. O zaman olası paydaların
$$ D = \{ b \in \mathbb{N} : b \geq 1 \text{ ve } b\sqrt{2} \in \mathbb{N} \} $$
kümesi boş değildir. $b$ bu kümenin en küçük elemanı olsun ve $a = b\sqrt{2}$ alalım; böylece $a \in \mathbb{N}$ olmak üzere $\sqrt{2} = a / b$ olur.

$1 < \sqrt{2} < 2$ olduğu için $b < a < 2b$ olur. $b' = a - b$ alalım. O zaman $0 < b' < b$ olur. Hesaplayalım:
$$ b' \sqrt{2} = a\sqrt{2} - b\sqrt{2} = \frac{a^2}{b} - a = 2b - a , $$
çünkü $a^2 = 2b^2$. $a < 2b$ olduğu için $2b - a$ pozitif bir tam sayıdır. Yani $b' \in D$ ve $b' < b$ olur. Bu, $b$'nin $D$'nin en küçük elemanı olarak seçilmesiyle çelişir. Demek ki $\sqrt{2}$ rasyonel değildir.
:::

Bölüm 3'teki @thm:no-rational-square-two teoreminin ispatında çift ve tek sayılar kullanılmıştı. Orada ayrıca, sadeleştirme durana kadar 2'ye sadeleştirerek $\sqrt{2} = p/q$ ve $p$ ile $q$'nun ikisi birden çift olmayacak biçimde yazılmıştı; sadeleştirmenin durmasının nedeni iyi sıralama ilkesidir. Buradaki ispat çift ve tek sayıları hiç kullanmaz. $\sqrt{2}$ için bir kesir alır ve paydası daha küçük bir kesir elde eder; iyi sıralama ilkesi bunun sonsuza kadar sürmesini engeller. @exr:ind-sqrt-three aynı fikri $\sqrt{3}$ için kullanır.

::: example ex:ind-prime-divisor (Bir asal bölen)
Her $n \geq 2$ sayısının bir asal böleni olduğunu ispatlıyoruz. Olmadığını varsayalım ve $n$ en küçük karşı örnek olsun. O zaman $n$ asal değildir, çünkü bir asal kendini böler. Yani $2 \leq a < n$ olmak üzere $n = ab$ olur. $a < n$ olduğu için $a$ bir karşı örnek değildir, dolayısıyla $a$'nın bir asal böleni $p$ vardır. O zaman $p$, $a$'yı böler ve $a$, $n$'yi böler, yani $p$, $n$'yi böler. Bu, $n$'nin seçimiyle çelişir.
:::

::: pitfall pit:ind-not-well-ordered
İyi sıralama ilkesi $\mathbb{N}$ hakkında ve $\{n \in \mathbb{Z} : n \geq -5\}$ gibi alttan sınırlı tam sayı kümeleri hakkında bir olgudur. $\mathbb{Z}$ için ve pozitif rasyonel ya da gerçek sayılar için yanlıştır. Bu kümeler üzerinde kurulan bir en küçük karşı örnek akıl yürütmesi hiçbir şey ispatlamaz, çünkü en küçük karşı örnek var olmayabilir. “$n$ en küçük karşı örnek olsun” yazmadan önce, karşı örneklerin boş olmayan bir doğal sayı kümesi ya da sabit bir sınırın üstündeki tam sayılardan oluşan bir küme oluşturduğunu kontrol edin.
:::

::: check chk:ind-well-ordering
1. $\{n \in \mathbb{N} : 2^n > 1000\}$ kümesinin en küçük elemanını bulun.
2. $\{x \in \mathbb{R} : x > 0\}$ kümesinin bir en küçük elemanı var mı? $\{x \in \mathbb{R} : x \geq 0\}$ kümesinin var mı?
3. @ex:ind-sqrt-two örneğinde $\sqrt{2} \approx 1.4 = 7/5$ alın. $b'$ ve $2b - a$ kaçtır ve bunlar neden ispatla çelişmez?
:::
