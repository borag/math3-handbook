---
title: İki ve üç küme
source: content/D1-discrete-mathematics/05-inclusion-exclusion/01-two-and-three-sets.md
source_hash: "59042c1e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'deki toplama ilkesi, ayrık kümelerin birleşimini sayar: $A \cap B = \varnothing$ olduğunda $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert$. Kümeler kesiştiğinde $\lvert A \rvert + \lvert B \rvert$ toplamı, $A \cap B$ kümesinin her elemanını iki kez sayar: bir kez $A$ içinde, bir kez de $B$ içinde. Bu kısım toplamı önce iki küme için, sonra üç küme için düzeltir.

## İki küme

::: proposition prop:ie-two-sets (İki küme)
$A$ ve $B$ sonlu kümeler olsun. O zaman
$$ \lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert . $$ {#eq:ie-two}
:::

::: proof
$A \cup B$ birleşimi, $A$ ile $B \setminus A$ kümelerinin ayrık birleşimidir. Bu yüzden @thm:sum-rule gereğince $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \setminus A \rvert$ olur. $B$ kümesi, $B \setminus A$ ile $A \cap B$ kümelerinin ayrık birleşimidir. Bu yüzden $\lvert B \rvert = \lvert B \setminus A \rvert + \lvert A \cap B \rvert$ olur. İkinci eşitlikten $\lvert B \setminus A \rvert$ değerini bulun ve birinci eşitlikte yerine koyun.
:::

::: lean prop:ie-two-sets
:::

Çoğu zaman soru, iki kümenin de dışında kalan elemanları sorar. $U$, $A$ ve $B$ kümelerini içeren sonlu bir küme olsun; ona evren deriz. $U$'nun ne $A$'da ne de $B$'de olan elemanları, $A \cup B$ kümesinin $U$ içindeki tümleyenini oluşturur, bu yüzden sayıları şudur:
$$ \lvert U \rvert - \lvert A \rvert - \lvert B \rvert + \lvert A \cap B \rvert . $$ {#eq:ie-two-none}
@fig:ie-venn-two içindeki sınıfta bu sayı $30 - 18 - 15 + 8 = 5$ olur.

::: example ex:ie-two-or-three (2'ye ya da 3'e bölünenler)
$1, 2, \dots, 100$ sayılarından kaçı 2'ye ya da 3'e bölünür? Pozitif bir $d$ tam sayısı için $[N]$ içindeki $d$'nin katları, $qd \le N < (q + 1) d$ olmak üzere $d, 2d, \dots, qd$ sayılarıdır, bu yüzden bunlardan $\lfloor N / d \rfloor$ tane vardır; burada $\lfloor x \rfloor$, $x$'ten küçük ya da ona eşit olan en büyük tam sayıdır. $A$, $[100]$ içindeki 2'nin katlarının kümesi, $B$ de 3'ün katlarının kümesi olsun. Bir sayı hem 2'ye hem 3'e bölündüğünde, yani 6'ya bölündüğünde $A \cap B$ içindedir. Böylece şu olur:
$$ \lvert A \cup B \rvert = \lfloor 100/2 \rfloor + \lfloor 100/3 \rfloor - \lfloor 100/6 \rfloor = 50 + 33 - 16 = 67 , $$
ve $100 - 67 = 33$ sayı ikisinin hiçbirine bölünmez.
:::

## Üç küme

$A$, $B$, $C$ üç kümesi için $\lvert A \rvert + \lvert B \rvert + \lvert C \rvert$ toplamı, tam iki kümede bulunan bir elemanı iki kez, üç kümenin hepsinde bulunan bir elemanı üç kez sayar. Üç ikili kesişimi çıkarmak birinci türü düzeltir, ama ikinci türü üç kez çıkarır, bu yüzden onu bir kez daha geri eklemek gerekir.

::: proposition prop:ie-three-sets (Üç küme)
$A$, $B$ ve $C$ sonlu kümeler olsun. O zaman
$$ \lvert A \cup B \cup C \rvert = \lvert A \rvert + \lvert B \rvert + \lvert C \rvert - \lvert A \cap B \rvert - \lvert A \cap C \rvert - \lvert B \cap C \rvert + \lvert A \cap B \cap C \rvert . $$ {#eq:ie-three}
:::

::: proof
@eq:ie-two eşitliğini $A \cup B$ ve $C$ kümelerine uygulayın:
$$ \lvert A \cup B \cup C \rvert = \lvert A \cup B \rvert + \lvert C \rvert - \lvert (A \cup B) \cap C \rvert . $$
Birinci terim, @eq:ie-two gereğince $\lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ olur. $(A \cup B) \cap C$ kesişimi, $A \cap C$ ile $B \cap C$ kümelerinin birleşimidir ve bu ikisinin kesişimi $A \cap B \cap C$ kümesidir. Bu yüzden @eq:ie-two eşitliği $\lvert (A \cup B) \cap C \rvert = \lvert A \cap C \rvert + \lvert B \cap C \rvert - \lvert A \cap B \cap C \rvert$ sonucunu verir. İki sonucu birleştirin.
:::

::: lean prop:ie-three-sets
:::

İkinci bir ispat, @fig:ie-venn-three içindeki gibi resmin bölgelerine bakar. $A \cup B \cup C$ kümesinin her elemanı yedi bölgeden tek birindedir ve @eq:ie-three eşitliğinin sağ tarafı her bölgenin elemanlarını tam bir kez sayar.

::: figure fig:ie-venn-three {fig=d1-venn-three width=0.7}
Üç kümenin yedi bölgesi ve @eq:ie-three eşitliğinin sağ tarafının her bölgedeki bir elemanı kaç kez saydığı. Bir kümedeki eleman bir kez sayılır; iki kümedeki eleman tek kümelerce iki kez sayılır, ikililerce bir kez çıkarılır; üç kümenin hepsindeki eleman üç kez sayılır, sonra üç kez çıkarılır, sonra bir kez eklenir.
:::

::: example ex:ie-none-of-three (2, 3 ve 5'in hiçbiri)
$1, \dots, 100$ sayılarından kaçı 2, 3 ve 5'in hiçbirine bölünmez? $A$, $B$, $C$, $[100]$ içindeki 2'nin, 3'ün ve 5'in katları olsun. Bu asallardan ikisine bölünen bir sayı onların çarpımına bölünür, bu yüzden ikili kesişimler 6'nın, 10'un ve 15'in katları, üçlü kesişim de 30'un katlarıdır. @eq:ie-three gereğince şu olur:
$$ \lvert A \cup B \cup C \rvert = (50 + 33 + 20) - (16 + 10 + 6) + 3 = 74 , $$
ve $100 - 74 = 26$ sayı bu üç sayının hiçbirine bölünmez.
:::

::: pitfall pit:ie-intersections (Kesişimleri dikkatle hesaplayın)
4'ün ve 6'nın ortak katları, $4 \cdot 6 = 24$'ün katları değil, [[least-common-multiple|en küçük ortak kat]] olan 12'nin katlarıdır. Örneğin 12, hem 4'ün hem 6'nın katıdır. @ex:ie-none-of-three örneğinde çarpım 2, 3 ve 5 için işe yarar, çünkü bu sayıların ortak çarpanı yoktur. Genel olarak, kesişimdeki bir elemanın sağlaması gereken koşulu yazın ve o kümeyi doğrudan sayın.
:::

::: check chk:ie-two-three
1. 40 kişilik bir grupta 25 kişi çayı, 20 kişi kahveyi, 10 kişi de ikisini birden seviyor. Kaç kişi hiçbirini sevmiyor?
2. $1, \dots, 60$ sayılarından kaçı 4'e ya da 6'ya bölünür?
3. Üç kümede $\lvert A \rvert = \lvert B \rvert = \lvert C \rvert = 10$, her ikili kesişimde 4 eleman var ve $\lvert A \cap B \cap C \rvert = 2$. $\lvert A \cup B \cup C \rvert$ değerini bulun.
:::
