---
title: "Olasılığın kuralları"
source: content/S21-counting-and-probability/07-equally-likely/02-eql-rules.md
source_hash: "35905a63"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

52 kartlık bir desteden bir kart çekiliyor. Kupa gelme olasılığı $\frac{13}{52}$, siyah papaz gelme olasılığı $\frac{2}{52}$'dir. Kupa ya da siyah papaz gelme olasılığı kaçtır? Hiçbir kart ikisi birden değildir, bu yüzden toplayabiliriz: $\frac{15}{52}$. Kupa ya da papaz gelme olasılığı kaçtır? Burada bir kart, kupa papazı, ikisi birden olur ve $\frac{13}{52}$ ile $\frac{4}{52}$'nin toplamı onu iki kez sayar. Bu kısım bu iki durumu kurala dönüştürür ve kuralları sayımlardan ispatlar.

## Birlikte gerçekleşemeyen olaylar

::: definition def:eql-exclusive (Ayrık olaylar) {lean="none: the school name for disjoint events, events whose intersection is empty"}
$A$ ve $B$ olayları birlikte gerçekleşemiyorsa, yani $A \cap B = \varnothing$ ise bu iki olaya **ayrık** denir. $A_1, A_2, \dots, A_k$ olaylarının herhangi ikisi ayrıksa bu olaylara da ayrık denir.
:::

“Kupa gelmesi” ile “siyah papaz gelmesi” ayrıktır. “Kupa gelmesi” ile “papaz gelmesi” ayrık değildir. Bir olay ile onun tümleyeni her zaman ayrıktır. Ayrık sözü, ortak elemanı olmayan iki küme için de kullanılır.

::: theorem thm:eql-addition (Toplama kuralı)
$A$ ve $B$ ayrık olaylarsa şu eşitlik vardır:
$$ P(A \cup B) = P(A) + P(B). $$
Daha genel olarak, $A_1, \dots, A_k$ ayrıksa $P(A_1 \cup \dots \cup A_k) = P(A_1) + \dots + P(A_k)$ olur.
:::

::: proof
$A$ ve $B$ kümelerinin ortak elemanı yoktur, bu yüzden toplama yoluyla sayma ilkesine (@thm:mpr-addition) göre $|A \cup B| = |A| + |B|$ olur. Her iki tarafı $|\Omega|$'ya bölün:
$$ P(A \cup B) = \frac{|A| + |B|}{|\Omega|} = \frac{|A|}{|\Omega|} + \frac{|B|}{|\Omega|} = P(A) + P(B). $$
$k$ olay için, ortak elemanı olmayan $k$ küme üzerindeki toplama yoluyla sayma ilkesi $|A_1 \cup \dots \cup A_k| = |A_1| + \dots + |A_k|$ verir ve aynı biçimde $|\Omega|$'ya böleriz.
:::

Bu, olasılığın **toplama kuralı**dır. S13 bu kuralı bir torbadan “kırmızı ya da mavi” çekmek için kullandı. Şimdi her ayrık olay çifti için bir ispatı var.

## Tümleyen

::: theorem thm:eql-complement (Tümleyen kuralı)
Her $A$ olayı için $P(A^c) = 1 - P(A)$ olur.
:::

::: proof
$A$ ve $A^c$ olayları ayrıktır ve $A \cup A^c = \Omega$ olur. Toplama kuralına ve @thm:eql-range teoremine göre $P(A) + P(A^c) = P(\Omega) = 1$ olur.
:::

Tümleyen kuralı, “en az bir” için kullanılan araçtır. “Bir zarın dört atışında en az bir altı gelmesi” olayının birçok durumu vardır: bir altı, iki altı, üç ya da dört altı. Tümleyeni olan “dört atışta hiç altı gelmemesi” olayının ise tek bir durumu vardır.

::: example ex:eql-four-rolls (Dört atışta en az bir altı)
Bir zar dört kez atılıyor. Örnek uzay, 1'den 6'ya kadar sayılardan oluşan 4 sayılık dizgilerin kümesidir, yani $|\Omega| = 6^4 = 1296$ olur. “Hiç altı gelmemesi” olayı, 1'den 5'e kadar sayılardan oluşan 4 sayılık dizgilerin kümesidir ve $5^4 = 625$ elemanı vardır. Böylece şunu buluruz:
$$ P(\text{en az bir altı}) = 1 - \frac{625}{1296} = \frac{671}{1296} \approx 0.518. $$
Dört atışta en az bir altıya bahis oynayan bir oyuncu, kaybettiğinden biraz daha sık kazanır. Bölüm 9 bu bahse geri dönecek.
:::

## Birlikte gerçekleşebilen olaylar

::: theorem thm:eql-union (Birleşimin olasılığı)
Herhangi iki $A$ ve $B$ olayı için şu eşitlik vardır:
$$ P(A \cup B) = P(A) + P(B) - P(A \cap B). $$
:::

::: proof
Bölüm 6'daki iki küme için içerme-dışlama ilkesine göre $|A \cup B| = |A| + |B| - |A \cap B|$ olur. Her terimi $|\Omega|$'ya bölün.
:::

@fig:eql-venn içindeki Venn şeması, neden çıkardığımızı gösterir. $P(A) + P(B)$ toplamı, $A \cap B$ merceğindeki çıktıları iki kez sayar, bu yüzden onları bir kez çıkarırız. $A$ ve $B$ ayrık olduğunda $P(A \cap B) = 0$ olur ve teorem yine toplama kuralını verir.

::: figure fig:eql-venn {fig=s21-eql-venn width=0.7}
$\Omega$ örnek uzayında $A$ ve $B$ olayları, bir dikdörtgenin içinde iki daire olarak. Ortadaki mercek $A \cap B$'dir. İki dairenin toplamı merceği iki kez kapsar.
:::

::: example ex:eql-heart-king (Kupa ya da papaz)
52 karttan bir kart için $H$ “kupa gelmesi”, $K$ “papaz gelmesi” olsun. O zaman $P(H) = \frac{13}{52}$, $P(K) = \frac{4}{52}$ olur ve $H \cap K$ kupa papazıdır, yani $P(H \cap K) = \frac{1}{52}$ olur. @thm:eql-union teoremine göre şunu buluruz:
$$ P(H \cup K) = \frac{13 + 4 - 1}{52} = \frac{16}{52} = \frac{4}{13}. $$
Bir sayımla kontrol edin: 13 kupa ve kupa olmayan 3 papaz 16 kart eder.
:::

Yukarıdaki kurallardan iki kural daha çıkar.

::: proposition prop:eql-subset (Daha küçük olay daha az olasıdır)
$A \subseteq B$ ise $P(A) \le P(B)$ olur ve $P(B) - P(A)$, $B$'nin gerçekleştiği ama $A$'nın gerçekleşmediği olasılıktır.
:::

::: proof
$A$ ve $B \cap A^c$ olayları ayrıktır ve birleşimleri $B$'dir, çünkü $B$'nin her çıktısı ya $A$'dadır ya da $A$'da değildir. Toplama kuralına göre $P(B) = P(A) + P(B \cap A^c)$ olur ve son terim en az 0'dır.
:::

::: proposition prop:eql-at-most (Birleşim toplamdan büyük olamaz)
Herhangi iki olay için $P(A \cup B) \le P(A) + P(B)$ olur.
:::

::: proof
@thm:eql-union teoremine göre $P(A) + P(B) - P(A \cup B) = P(A \cap B)$ olur ve $P(A \cap B) \ge 0$ olur.
:::

Böylece $P(A) + P(B)$ toplamı, “$A$ ya da $B$” olasılığı için hızlı bir üst sınırdır. Olaylar ayrık olduğunda toplam tam değeri verir.

::: pitfall pit:eql-add-always (Kesişen olayların olasılıklarını toplamak)
Mai şöyle diyor: “Cumartesi yağmur yağma olasılığı 0.5, pazar günü de 0.5. O hâlde hafta sonu kesinlikle yağmur yağar, çünkü $0.5 + 0.5 = 1$.” “Cumartesi yağmur yağması” ve “pazar yağmur yağması” olayları birlikte gerçekleşebilir, bu yüzden toplama kuralı uygulanmaz. @prop:eql-at-most yalnızca olasılığın en çok 1 olduğunu söyler ve gerçek değer kesişime bağlıdır. İki olasılığı toplamadan önce şunu sorun: iki olay birlikte gerçekleşebilir mi?
:::

::: check chk:eql-rules
1. 52 karttan bir kart çekiliyor. Kırmızı kart ya da as gelme olasılığını bulun.
2. “Kırmızı kart” ile “sinek” ayrık mıdır? Kırmızı kart ya da sinek gelme olasılığını bulun.
3. $P(A) = 0.6$, $P(B) = 0.5$ ve $P(A \cup B) = 0.8$ olsun. $P(A \cap B)$ değerini bulun.
4. Üç madenî para atılıyor. Tümleyeni kullanarak en az bir tura gelme olasılığını bulun.
:::
