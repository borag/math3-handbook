---
title: Alt kümeler ve eşitlik
source: content/F1-proofs/04-sets/02-subsets-and-equality.md
source_hash: "99a2f154"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

6'nın her böleni 12'nin de bölenidir. Bu yüzden $\{1, 2, 3, 6\}$ kümesi $\{1, 2, 3, 4, 6, 12\}$ kümesinin içinde yer alır. İki küme arasındaki bu bağıntı matematikte en sık görülen bağıntıdır ve kendine ait bir adı vardır.

::: definition def:subset (Alt küme)
$A$ ve $B$ birer küme olsun. $A$ kümesinin her elemanı $B$ kümesinin de elemanı ise $A$, $B$'nin bir **alt küme**si (subset) olur ve $A \subseteq B$ yazılır:
$$ \text{şu değerlerin her biri için: } x, \quad x \in A \implies x \in B . $$
$A \subseteq B$ ve $A \neq B$ ise $A$, $B$'nin bir **öz alt küme**sidir (proper subset) ve $A \subsetneq B$ yazılır.
:::

$A$, $B$ içinde yer alıyor ya da $B$, $A$'yı içeriyor da deriz. $A$, $B$'nin alt kümesi değilse $A \not\subseteq B$ yazarız. İşte bazı alt kümeler. $\{1, 2\} \subseteq \{1, 2, 3\}$ olur ve bu kapsama öz kapsamadır. Çift tam sayılar $\mathbb{Z}$'nin bir alt kümesini oluşturur. $[1, 2]$ aralığı $[0, 3]$ aralığının bir alt kümesidir. @sec:sets-and-elements kısmındaki sayı kümeleri bir zincir oluşturur,
$$ \mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R} , $$
ve her kapsama öz kapsamadır: $-2 \in \mathbb{Z}$ ama $-2 \notin \mathbb{N}$, ve böyle devam eder. @fig:subset-chain içindeki resim zinciri çizer.

::: figure fig:subset-chain {fig=f1-subset-chain width=0.8}
$\mathbb{N} \subseteq \mathbb{Z} \subseteq \mathbb{Q} \subseteq \mathbb{R}$ sayı kümeleri. Her sayı, onu içeren dört kümenin en küçüğünde yer alır. Yani $-2$ bir tam sayıdır ama doğal sayı değildir, $\tfrac12$ rasyoneldir ama tam sayı değildir. $\sqrt{2}$ ve $\pi$ sayıları gerçektir ama rasyonel değildir.
:::

## Bir kapsama nasıl ispatlanır

$A \subseteq B$ tanımı, “her $x$ için, $x \in A$ ise $x \in B$” biçiminde bir önermedir. Bölüm 3 böyle bir önermeyi nasıl ispatlayacağınızı anlatır. Keyfî bir $x$ alırsınız, $x \in A$ kabul edersiniz ve $x \in B$ sonucunu çıkarırsınız. Bu yüzden $A \subseteq B$ ispatı “$x \in A$ olsun.” sözleriyle başlar. Sonra $x$ hakkında bir şey öğrenmek için $A$'nın tanımını, $x \in B$ olduğunu göstermek için $B$'nin tanımını kullanır. “$x$, $A$'nın keyfî bir elemanı olduğundan $A \subseteq B$ olur.” sözleriyle biter.

::: example ex:sets-six-even (6'nın katları çifttir)
$S = \{n \in \mathbb{Z} \mid n = 6k \text{ olacak bir } k \in \mathbb{Z} \text{ vardır}\}$ kümesi 6'nın katlarının kümesi, $E = \{n \in \mathbb{Z} \mid n = 2m \text{ olacak bir } m \in \mathbb{Z} \text{ vardır}\}$ kümesi de çift tam sayıların kümesi olsun. $S \subseteq E$ olduğunu ispatlayalım.

$n \in S$ olsun. O zaman bir $k$ tam sayısı için $n = 6k$ olur. Yani $n = 2(3k)$ ve $3k$ bir tam sayıdır. $m = 3k$ alın: o zaman $n = 2m$ olur, yani $n \in E$. $n$, $S$'nin keyfî bir elemanı olduğundan $S \subseteq E$ olur.
:::

$A \not\subseteq B$ olduğunu göstermek için, Bölüm 2'deki gibi “her”in değillemesini alırsınız: $x \in A$ ve $x \notin B$ olan bir $x$ vardır. Böyle tek bir eleman yeter. Bu bir karşı örnektir. Örneğin $E \not\subseteq S$, çünkü $2 \in E$ ve $2 \notin S$: hiçbir $k$ tam sayısı için $6k = 2$ olmaz.

::: proposition prop:sets-subset-basics (Alt kümeler üzerine ilk olgular)
$A$, $B$ ve $C$ birer küme olsun.

1. $\varnothing \subseteq A$.
2. $A \subseteq A$.
3. $A \subseteq B$ ve $B \subseteq C$ ise $A \subseteq C$.
:::

::: proof
1. Şunu göstermeliyiz: her $x$ için, $x \in \varnothing$ ise $x \in A$. $x \in \varnothing$ hipotezi her $x$ için yanlıştır. Hipotezi yanlış olan bir koşullu önerme doğrudur (Bölüm 1). Demek ki önerme geçerlidir. Buna boş yere doğru deriz.
2. $x \in A$ ise $x \in A$.
3. $x \in A$ olsun. $A \subseteq B$ olduğundan $x \in B$. $B \subseteq C$ olduğundan $x \in C$. Yani $A \subseteq C$.
:::

::: pitfall pit:sets-in-versus-subset
$\in$ ve $\subseteq$ sembolleri farklıdır ve bunları karıştırmak kümelerde en sık yapılan hatadır. $\in$ sembolünün solunda bir nesne, $\subseteq$ sembolünün solunda bir küme durur. $A = \{1, 2\}$ için: $1 \in A$ ve $\{1\} \subseteq A$ doğrudur ama $\{1\} \in A$ yanlıştır, çünkü $A$'nın elemanları 1 ve 2 sayılarıdır, $\{1\}$ kümesi değil. $B = \{1, \{1\}\}$ için hem $\{1\} \in B$ hem $\{1\} \subseteq B$ doğrudur ve bunun iki ayrı nedeni vardır.
:::

## Kümelerin eşitliği

Bir küme yalnızca elemanlarıyla belirlenir, başka hiçbir şeyle değil. Bu, küme teorisinin ilk kuralıdır ve biz onu eşitliğin anlamı olarak alırız. $A$ ve $B$ kümeleri aynı elemanlara sahipse, yani her $x$ için $x \in A \iff x \in B$ ise eşittir. Bu kural genişleme aksiyomudur. Bir kümenin yalnızca içerdiği nesnelere, yani açılımına bağlı olduğunu, onu betimleyen sözlere bağlı olmadığını söyler. Bu yüzden $\{x \in \mathbb{R} \mid x^2 - 5x + 6 = 0\}$ ve $\{2, 3\}$ aynı kümedir, ikisini farklı biçimlerde betimlemiş olsak da.

::: proposition prop:extensionality (İki kapsamayla eşitlik)
$A$ ve $B$ kümeleri için ancak ve ancak $A \subseteq B$ ve $B \subseteq A$ ise $A = B$ olur.
:::

::: proof
Eşitlik kuralına göre $A = B$, her $x$ için $x \in A \iff x \in B$ demektir. Bir $P \iff Q$ iki yönlü koşullu önermesi, ancak ve ancak hem $P \implies Q$ hem $Q \implies P$ doğru olduğunda doğrudur (Bölüm 1). Yani $A = B$ şu demektir: her $x$ için $x \in A \implies x \in B$ ve her $x$ için $x \in B \implies x \in A$. Bu iki önerme $A \subseteq B$ ve $B \subseteq A$'dır.
:::

::: lean prop:extensionality
:::

Bu önerme bölümün ana yöntemidir. $A = B$ ispatlamak için iki kapsamayı ispatlayın: $A$'dan bir eleman alıp $B$'de olduğunu gösterin, sonra $B$'den bir eleman alıp $A$'da olduğunu gösterin. Matematikçiler bu yönteme çifte kapsama ya da eleman izleme der.

Hemen iki sonuç çıkar. Birincisi, sıra ve tekrar bir kümeyi değiştirmez: $\{1, 2, 3\} = \{3, 1, 1, 2\}$, çünkü her küme ötekinin alt kümesidir. İkincisi, yalnızca bir boş küme vardır. $E$ ve $E'$ elemanı olmayan iki küme ise @prop:sets-subset-basics önermesindeki madde 1'e göre $E \subseteq E'$ ve $E' \subseteq E$ olur, yani $E = E'$. Ayrıca ancak ve ancak $A \subseteq B$ ise ve $B$'nin $A$'da olmayan bir elemanı varsa $A \subsetneq B$ olur.

::: example ex:sets-interval-equality (Bir aralığa eşit olan küme)
$\{x \in \mathbb{R} \mid x^2 - 3x + 2 < 0\} = (1, 2)$ olduğunu ispatlayalım. Sol tarafa $L$ diyelim. $x^2 - 3x + 2 = (x - 1)(x - 2)$ olduğuna dikkat edin.

Önce $L \subseteq (1, 2)$. $x \in L$ olsun, yani $(x - 1)(x - 2) < 0$. İki gerçek sayının çarpımı ancak çarpanlardan biri pozitif, öbürü negatif olduğunda negatiftir. $x - 1 > x - 2$ olduğundan pozitif çarpan $x - 1$, negatif çarpan $x - 2$'dir. Yani $x > 1$ ve $x < 2$, yani $x \in (1, 2)$.

Sonra $(1, 2) \subseteq L$. $x \in (1, 2)$ olsun. O zaman $x - 1 > 0$ ve $x - 2 < 0$, yani $(x - 1)(x - 2) < 0$ ve $x \in L$. @prop:extensionality önermesine göre $L = (1, 2)$.
:::

Örneğin her yarısı kendi gerekçesini istedi. İki kümenin eşitliğini yalnızca tek bir kapsamayı kontrol ederek ispatlamak eksiktir ve eksik kalan yarı yanlış olabilir. $\{x \in \mathbb{R} \mid x^2 < 4\}$ kümesi $(-3, 3)$'ün bir alt kümesidir ama iki küme eşit değildir.

::: check chk:sets-subsets
1. Bunlardan hangileri doğrudur? $\varnothing \subseteq \{1\}$; $\varnothing \in \{1\}$; $\{2\} \subseteq \{1, \{2\}\}$; $\{2\} \in \{1, \{2\}\}$; $[0, 1] \subseteq (0, 2)$.
2. $\{n \in \mathbb{Z} \mid n = 4k \text{ olacak bir } k \in \mathbb{Z} \text{ vardır}\} \subseteq \{n \in \mathbb{Z} \mid n \text{ çifttir}\}$ olduğunu ispatlayın ve kapsamanın öz olduğunu gösterin.
3. $\{a, b\}$ kümesinin bütün alt kümelerini yazın.
:::
