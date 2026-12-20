---
title: Doğal sayılar ve tümevarım
source: content/F1-proofs/07-induction/01-natural-numbers.md
source_hash: "6f615902"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İlk birkaç tek sayıyı toplayın ve toplamlara bakın:
$$ 1 = 1, \quad 1 + 3 = 4, \quad 1 + 3 + 5 = 9, \quad 1 + 3 + 5 + 7 = 16, \quad 1 + 3 + 5 + 7 + 9 = 25 . $$
Toplamlar $1, 4, 9, 16, 25$ karelerdir. İlk $n$ tek sayının toplamı her $n$ için $n^2$ gibi görünüyor. Beş durum bunu ispatlamaz, bin durum da ispatlamaz. Örüntüler bozulabilir. $n = 0, 1, 2, \dots$ için $n^2 + n + 41$ sayıları $41, 43, 47, 53, 61, 71, \dots$ olur ve $n = 39$'a kadar her biri asaldır. Ama $n = 40$ için değer $1600 + 40 + 41 = 1681 = 41^2$'dir ve bu asal değildir. @ex:pf-euler-fails bunu göstermişti. Bir önermeyi bütün doğal sayılar için ispatlamak istiyorsak hepsini aynı anda kapsayan bir yönteme ihtiyacımız var. Bu kısım, doğal sayıların ne olduğunu belirledikten sonra bu yöntemi verir.

## Doğal sayılar

Doğal sayıları saymaktan tanıyorsunuz: 0'dan başlayın ve tekrar tekrar 1 ekleyin. Aşağıdaki olgular, bu kitabın ispatlarında kullandığımız olgulardır. Bölüm 11 bunlardan yola çıkar ve $\mathbb{N}$'nin aritmetiğini kurar.

::: definition def:natural-numbers (Doğal sayılar)
**Doğal sayı**lar (natural numbers) $0, 1, 2, 3, \dots$ sayılarıdır ve $\mathbb{N}$ bunların kümesidir. Her $n \in \mathbb{N}$ için $n + 1$ sayısı $n$'nin **ardıl**ıdır (successor). Şu özellikleri kullanırız.

1. $0 \in \mathbb{N}$ ve $n \in \mathbb{N}$ ise $n + 1 \in \mathbb{N}$.
2. $0$ hiçbir doğal sayının ardılı değildir: her $n \in \mathbb{N}$ için $n + 1 \neq 0$.
3. Farklı sayıların ardılları farklıdır: $n + 1 = m + 1$ ise $n = m$.
4. Bir $S \subseteq \mathbb{N}$ kümesi 0'ı içeriyorsa ve $n$'yi içerdiğinde $n + 1$'i de içeriyorsa $S = \mathbb{N}$.
:::

Bu kitapta ve serinin her cildinde doğal sayılar 0'dan başlar. Birçok kitap onları 1'den başlatır. Lean ve onun kütüphanesi Mathlib de bizim gibi 0'dan başlatır. Bir önerme pozitif sayılara ihtiyaç duyduğunda $n \geq 1$ yazarız.

Dördüncü özellik, $\mathbb{N}$'de fazladan eleman olmadığını söyler. 0'dan başlayın ve ardılları alın: önce 0, sonra 1, sonra 2 gelir ve böyle sürer. Her doğal sayı bir adımda ortaya çıkar. 0'ı içeren ve “1 ekle” adımı altında kapalı olan bir küme, ortaya çıkan her sayıyı içermek zorundadır ve bu da $\mathbb{N}$'nin tamamıdır. İşte 4. özelliğin sağlanmadığı bir küme. $T$, $0, 1, 2, \dots$ sayılarını ve $\tfrac12, \tfrac32, \tfrac52, \dots$ yarımlarını birlikte içeren küme olsun ve ardıl yine $x + 1$ olsun. O zaman $T$, $\mathbb{N}$ yerine $T$ konarak 1'den 3'e kadar olan özelliklere sahiptir. Oysa $\{0, 1, 2, \dots\}$ alt kümesi 0'ı içerir ve 1 eklemeye göre kapalıdır, ama $T$'nin tamamı değildir. Yarımlar, 0'dan başlayan hiçbir adım zincirinin ulaşmadığı fazla elemanlardır ve 4. özellik onları dışarıda bırakan kuraldır.

Okuldan bildiğiniz $\mathbb{N}$ aritmetiğini ve sıralamasını da kullanırız: kurallarıyla toplama ve çarpma ve bir $k \in \mathbb{N}$ için $n = m + k$ olduğunda $m \leq n$.

## Tümevarım ilkesi

Dördüncü özellik kümelerden söz eder. Çoğu zaman her $n$ için bir $P(n)$ önermesini, örneğin “$1 + 3 + \dots + (2n - 1) = n^2$” önermesini ispatlamak isteriz. Kümelerden önermelere geçmek kolaydır: önermenin sağlandığı sayıların kümesini alın.

::: theorem thm:induction (Tümevarım ilkesi)
$P(n)$, bir $n$ doğal sayısı hakkında bir önerme olsun. Şunları varsayalım:

1. $P(0)$ doğrudur ve
2. her $k \in \mathbb{N}$ için $P(k)$ doğruysa $P(k + 1)$ doğrudur.

O zaman her $n \in \mathbb{N}$ için $P(n)$ doğrudur.
:::

::: proof
$S = \{n \in \mathbb{N} \mid P(n) \text{ doğrudur}\}$ olsun. Birinci hipotezden $0 \in S$. $k \in S$ olsun. O zaman $P(k)$ doğrudur, dolayısıyla ikinci hipotezden $P(k + 1)$ doğrudur ve $k + 1 \in S$. Yani $S$, 0'ı içerir ve $k$'yi içerdiğinde $k + 1$'i de içerir. @def:natural-numbers tanımındaki 4. özellik gereğince $S = \mathbb{N}$. Yani her $n \in \mathbb{N}$ için $P(n)$ doğrudur.
:::

::: lean thm:induction
:::

@thm:induction teoremini kullanan bir ispata **tümevarımla ispat** (proof by induction) denir. İki parçası vardır. **Başlangıç adımı** (base case), $P(0)$'ın ispatıdır. **Tümevarım adımı** (inductive step), keyfî bir $k$ için $P(k) \Rightarrow P(k + 1)$ koşullu önermesinin ispatıdır. Tümevarım adımında $P(k)$'yi varsayar ve $P(k + 1)$'i çıkarırız. $P(k)$ varsayımı **tümevarım hipotezi**dir (induction hypothesis). Bu, $P(k)$'nin her $k$ için doğru olduğu iddiası değildir. Bir koşullu önermenin hipotezidir ve bu koşullu önermeyi Bölüm 3'teki doğrudan yolla ispatlarız: hipotezi varsayın, hükmü çıkarın. @fig:dominoes içindeki iki parça bunlardır: itme başlangıç adımıdır, dominoların aralığı tümevarım adımıdır.

::: example ex:ind-first-proof (2'nin kuvvetleri büyür)
Her $n \in \mathbb{N}$ için $2^n \geq n + 1$ olduğunu ispatlayalım. $P(n)$, $2^n \geq n + 1$ önermesi olsun.

Başlangıç adımı. $2^0 = 1 \geq 0 + 1$, yani $P(0)$ doğrudur.

Tümevarım adımı. $k \in \mathbb{N}$ olsun ve $P(k)$'yi, yani $2^k \geq k + 1$ eşitsizliğini varsayalım. O zaman şu sağlanır:
$$ 2^{k+1} = 2 \cdot 2^k \geq 2(k + 1) = 2k + 2 \geq k + 2 , $$
burada ilk eşitsizlik tümevarım hipotezini, son eşitsizlik $k \geq 0$ koşulunu kullanır. Yani $2^{k+1} \geq (k + 1) + 1$ olur ve bu $P(k + 1)$'dir.

@thm:induction gereğince her $n \in \mathbb{N}$ için $2^n \geq n + 1$.
:::

Tümevarım adımını yeniden okuyun. Tek bir durumu kontrol etmez. Keyfî bir $k$ için, $k$ değerindeki eşitsizliğin $k + 1$ değerindeki eşitsizliği verdiğini ispatlar. $k = 0$ ile uygulandığında $P(0)$'dan $P(1)$'i, $k = 1$ ile uygulandığında $P(1)$'den $P(2)$'yi verir ve domino sırası boyunca böyle sürer.

## Başka bir sayıdan başlamak

Bazı önermeler ilk birkaç sayı için yanlış, belli bir noktadan sonra doğrudur. $2^n > 2n$ eşitsizliği $n = 1$ ve $n = 2$ için sağlanmaz, $n = 0$ için ve her $n \geq 3$ için sağlanır. Tümevarım herhangi bir doğal sayıdan başlayabilir.

::: corollary cor:ind-start-at-m (Bir başlangıç sayısından tümevarım)
$m \in \mathbb{N}$ olsun ve $P(n)$, bir $n$ doğal sayısı hakkında bir önerme olsun. $P(m)$ doğru olsun ve her $k \geq m$ için $P(k)$ doğruysa $P(k + 1)$ doğru olsun. O zaman her $n \geq m$ için $P(n)$ doğrudur.
:::

::: proof
$j \in \mathbb{N}$ için $Q(j)$, $P(m + j)$ önermesi olsun. O zaman $Q(0)$, $P(m)$'dir ve doğrudur. $Q(j)$ doğruysa $m + j \geq m$ olmak üzere $P(m + j)$ doğrudur, dolayısıyla hipotezden $P(m + j + 1)$ doğrudur ve bu $Q(j + 1)$'dir. @thm:induction gereğince her $j \in \mathbb{N}$ için $Q(j)$ doğrudur. Her $n \geq m$, bir $j \in \mathbb{N}$ için $n = m + j$ biçimindedir, dolayısıyla $P(n)$ doğrudur.
:::

::: example ex:ind-start-at-three (3'ten itibaren bir eşitsizlik)
Her $n \geq 3$ için $2^n > 2n$ olduğunu ispatlayalım. Başlangıç adımı: $2^3 = 8 > 6$. Tümevarım adımı: $k \geq 3$ ve $2^k > 2k$ olsun. O zaman $2^{k+1} = 2 \cdot 2^k > 4k = 2k + 2k \geq 2k + 2$ olur, çünkü $2k \geq 6 \geq 2$. Yani $2^{k+1} > 2(k + 1)$. @cor:ind-start-at-m gereğince eşitsizlik her $n \geq 3$ için sağlanır.
:::

::: pitfall pit:ind-no-base-case
Başlangıç adımı olmayan bir tümevarım adımı hiçbir şey ispatlamaz. $P(n)$, $n = n + 1$ gibi yanlış bir önerme olsun. Tümevarım adımı işler: $k = k + 1$ ise iki tarafa 1 eklemek $k + 1 = k + 2$ verir ve bu $P(k + 1)$'dir. Ama $P(0)$, $0 = 1$ der ve bu yanlıştır, dolayısıyla hiçbir domino devrilmez. Başlangıç adımını her seferinde kontrol edin, onu gerektirmeyecek kadar kolay görünse bile.
:::

::: check chk:ind-principle
1. @thm:induction teoreminin ispatında $S$ kümesi nedir ve $S = \mathbb{N}$ olduğunu $\mathbb{N}$'nin hangi özelliği gösterir?
2. Her $n \in \mathbb{N}$ için $3^n \geq 2n + 1$ olduğunu tümevarımla ispatlayın.
3. Bir öğrenci $P(5)$'i ispatlıyor ve her $k \geq 5$ için $P(k) \Rightarrow P(k + 1)$'i ispatlıyor. Bu, hangi $n$ için $P(n)$'yi ispatlar?
:::
