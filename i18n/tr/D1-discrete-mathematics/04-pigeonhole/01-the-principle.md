---
title: İlke
source: content/D1-discrete-mathematics/04-pigeonhole/01-the-principle.md
source_hash: "49352106"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1 Bölüm 10, $n + 1$ elemanlı bir kümeden $n$ elemanlı bir kümeye birebir bir fonksiyon olmadığını ispatladı ve bundan güvercin yuvası ilkesini çıkardı: @cor:card-pigeonhole. İlkeyi şimdi nesneler ve kutular diliyle yeniden ifade ediyoruz ve yalnızca toplama ilkesini kullanan ikinci bir ispat veriyoruz.

::: theorem thm:pigeonhole (Güvercin yuvası ilkesi)
$A$ ve $B$, $\lvert A \rvert > \lvert B \rvert$ olan sonlu kümeler ve $f \colon A \to B$ bir fonksiyon olsun. O zaman $A$'nın $f(a) = f(a')$ olan iki $a \ne a'$ elemanı vardır. Sözle: $n$ kutuya $n$'den fazla nesne konursa, bir kutuya en az iki nesne düşer.
:::

::: proof
Her $b \in B$ için $A_b = \{a \in A \mid f(a) = b\}$, $b$ kutusundaki nesnelerin kümesi olsun. Her $a \in A$ tek bir $A_b$ kümesinde, yani $A_{f(a)}$ kümesinde yer alır. Bu yüzden $A_b$ kümeleri ikişer ikişer ayrıktır ve birleşimleri $A$'dır. @thm:sum-rule toplama ilkesi gereğince
$$ \lvert A \rvert = \sum_{b \in B} \lvert A_b \rvert . $$
Her kutuda en çok bir nesne olsaydı toplam en çok $\lvert B \rvert$ olurdu ve bu, $\lvert A \rvert$'dan küçüktür. Demek ki bir $A_b$ kümesinin iki $a \ne a'$ elemanı vardır ve $f(a) = f(a') = b$ olur.
:::

::: lean thm:pigeonhole
:::

$A_b$ kümeleri $f$'nin lifleridir ve $\lvert A \rvert = \sum_b \lvert A_b \rvert$ özdeşliği, ilkenin bu bölümdeki bütün biçimlerinin kaynağıdır. Karşıt ters biçimiyle teorem şunu söyler: sonlu kümeler arasında [[injective|birebir]] bir $f \colon A \to B$ fonksiyonu $\lvert A \rvert \le \lvert B \rvert$ olmasını gerektirir. Mathlib bu teoremi `Fintype.exists_ne_map_eq_of_card_lt` olarak ifade eder.

İlke bize bir kutuda iki nesne olduğunu söyler. Hangi kutu olduğunu söylemez ve bulmak için bakmaktan başka bir yol vermez. Gücü de sınırı da budur: varlığı yalnızca sayarak ispatlar, bu yüzden fonksiyon hakkında iki kümenin büyüklüklerinden başka hiçbir şey bilmediğimizde bile uygulanır.

## Kutuları seçmek

Bir problemde nesneler genellikle verilir, kutular verilmez. Güvercin yuvası ilkesiyle yapılan bir ispatın üç adımı vardır: kutuları seçin, kutuların nesnelerden az olduğunu kontrol edin ve aynı kutudaki iki nesnenin istediğimizi verdiğini kontrol edin.

::: example ex:pig-consecutive (İki ardışık sayı)
$\{1, 2, \dots, 2n\}$ kümesinden herhangi $n + 1$ sayı seçin. O zaman seçilen sayılardan ikisi ardışıktır. Kutular olarak şu $n$ ikiliyi alın:
$$ \{1, 2\}, \ \{3, 4\}, \ \dots, \ \{2n - 1, 2n\} . $$
Her sayı bir ikilide yer alır ve $n + 1$ sayı $n$ ikiliye konunca bir ikiliye iki sayı düşer. Bir ikilinin iki sayısı ardışıktır. Ardışık sayıların 1'den büyük ortak böleni olmadığı için, seçilen sayılardan ikisinin aralarında asal olduğunu da elde ederiz. $n + 1$ sınırı en iyi sınırdır: $1, 3, \dots, 2n - 1$ tek sayıları iki ardışık sayı içermez.
:::

::: example ex:pig-remainders (Kalanlar)
Herhangi $n + 1$ tam sayı arasında, farkı $n$'ye bölünen iki sayı vardır. Kutular, F1 Bölüm 8'deki gibi, $n$'ye bölmede elde edilen $0, 1, \dots, n - 1$ kalanlarıdır. Aynı $r$ kalanına sahip iki tam sayı $qn + r$ ve $q'n + r$ biçimindedir ve farkları $(q - q')n$, $n$'ye bölünür. F1 Bölüm 10 $n = 5$ durumunu verdi.
:::

::: example ex:pig-hairs (Başlardaki saçlar)
Bir başta bir milyondan az saç teli vardır, yani bir başın saç sayısı $0, 1, \dots, 999\,999$ olan bir milyon sayıdan biridir. İki milyon kişilik bir şehirde, bu sayıların sayısından daha fazla insan vardır. Bu yüzden şehirde iki kişinin saç sayısı aynıdır. İlke bu iki kişiyi gösteremez. $3\,500\,000$ kişilik bir şehir için Kısım 2'deki genel biçim daha fazlasını verir: bir saç sayısı en az 4 kişide ortaktır.
:::

Son örnek eskidir: 1622 tarihli bir kitap bile bu biçimde akıl yürütmüştü [@rittaud2014]. Notlar tarihçeyi daha ayrıntılı verir.

::: check chk:pig-principle
1. Bir çekmecede 5 renkte çorap var. Karanlıkta aynı renkten iki çorap aldığınızdan emin olmak için kaç çorap almalısınız?
2. $\{1, \dots, 10\}$ kümesinden 6 sayı seçin. Neden bunlardan ikisinin toplamı 11'dir?
3. $\{1, \dots, 10\}$ kümesinden hiçbir ikisi ardışık olmayan 5 sayı verin ve bunun @ex:pig-consecutive ile neden çelişmediğini açıklayın.
:::
