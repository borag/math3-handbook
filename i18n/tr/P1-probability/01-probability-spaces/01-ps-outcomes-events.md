---
title: Deneyler, sonuçlar ve olaylar
source: content/P1-probability/01-probability-spaces/01-ps-outcomes-events.md
source_hash: "cdd90e73"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rastgele deney, sonucunu önceden kestiremediğimiz bir eylemdir: zar atmak, yazı tura atmak, bir iskambil destesinden kâğıt çekmek, otobüsün gelmesine kadar geçen süre. Şanslardan söz edebilmemiz için önce olası sonuçların neler olduğunu söylemeliyiz. Başlangıçtaki kırmızı ve mavi zarı alın. Bir sonuç $(i, j)$ ikilisidir. Burada $i$ kırmızı zardaki sayı, $j$ mavi zardaki sayıdır. Böyle 36 ikili vardır ve @fig:ps-sample-space bunları bir ızgara olarak gösterir.

::: definition def:ps-sample-space (Örnek uzay)
Bir rastgele deneyin olası bütün sonuçlarının $\Omega$ kümesine deneyin **örnek uzay**ı (sample space) denir. $\Omega$'nın bir $\omega$ elemanına **sonuç** (outcome) denir.
:::

::: lean def:ps-sample-space
:::

İki zar için $\Omega = \{1, \ldots, 6\} \times \{1, \ldots, 6\}$ olur. Bu, $\{1, \ldots, 6\}$ kümesinin iki kopyasının [[cartesian-product|Kartezyen çarpımıdır]]. Deneyin her yapılışı tek bir sonuç verir. İki farklı sonuç aynı yapılışta birlikte gerçekleşemez.

::: example ex:ps-sample-spaces (Örnek uzaylar)
1. Bir yazı tura atışı: $\Omega = \{H, T\}$. Burada $H$ turayı (heads), $T$ yazıyı (tails) gösterir.
2. Üç yazı tura atışı: $\Omega = \{H, T\}^3$. Bu, $H$ ve $T$ harfleriyle yazılmış, $HTT$ gibi, uzunluğu 3 olan 8 kelimenin kümesidir.
3. İlk tura gelene kadar yazı tura atmak: $\Omega = \{1, 2, 3, \ldots\}$. Burada $n$ sonucu, ilk turanın $n$'inci atışta geldiği anlamına gelir.
4. Bir otobüs için bekleme süresi, dakika cinsinden: $\Omega = [0, \infty)$.
:::

$\Omega$'nın seçimi modelin bir parçasıdır ve bir deneyin birkaç modeli olabilir. İki zar için yalnızca toplamı kaydedebiliriz: $\Omega' = \{2, 3, \ldots, 12\}$. Bu küme daha küçüktür ama sonuçları eşit olasılıklı değildir: 2 toplamı tek bir ikiliden, 7 toplamı altı ikiliden gelir. İyi bir örnek uzay, sorduğumuz soruları yanıtlamaya yetecek kadar ayrıntıyı kaydeder. Sonuçlar eşit olasılıklı olduğunda çoğu zaman işler daha kolaylaşır.

Örnek uzay olmayan bir küme: tek bir zar için $\{1, 2, 3, 4, 5, 6, \text{çift}\}$ kümesi bir örnek uzay değildir. 4 gösteren bir atış, listeden iki sonucu birden verir: 4'ü ve “çift”i. Bir örnek uzayın sonuçları birbirini dışlamalıdır.

## Küme olarak olaylar

Deneyle ilgili bir soru, bazı sonuçlar için doğru, diğerleri için yanlış olan bir önermedir. “Toplam 7'dir” önermesi $(1, 6)$ için doğru, $(2, 2)$ için yanlıştır. Yani bir önerme, doğru olduğu sonuçların kümesini seçer:
$$ A = \{(1, 6), (2, 5), (3, 4), (4, 3), (5, 2), (6, 1)\} . $$
Böyle bir kümeye olay deriz ve deneyin sonucu $A$ içinde olduğunda $A$ olayının gerçekleştiğini söyleriz. @sec:ps-axioms bu sözcüğü kesinleştirir. @fig:ps-sample-space içindeki ızgarada $A$ olayı boyalı köşegendir, “kırmızı zar 6 gösterir” olayı olan $B$ ise çerçeveli sütundur.

Mantığın sözcükleri, ispat dersindeki gibi, kümeler üzerinde işlemlere dönüşür. Tablo bunları gösterir.

| Sözle | Küme olarak |
| --- | --- |
| $A$ ya da $B$ gerçekleşir | $A \cup B$ [[union|birleşimi]] |
| $A$ ve $B$ gerçekleşir | $A \cap B$ [[intersection|kesişimi]] |
| $A$ gerçekleşmez | $A^c = \Omega \setminus A$ [[complement|tümleyeni]] |
| $A$ ve $B$ birlikte gerçekleşemez | $A \cap B = \varnothing$, olaylar [[disjoint|ayrıktır]] |
| $A$ gerçekleşince $B$ gerçekleşir | $A \subseteq B$ |
| bir sonuç gerçekleşir | $\Omega$, kesin olay |
| hiçbir sonuç gerçekleşmez | $\varnothing$, imkânsız olay |

İki zar için $A \cap B = \{(6, 1)\}$: toplam 7 olup kırmızı zar 6 gösteren tek ikili $(6, 1)$'dir. “Toplam 7 değildir” olayı olan $A^c$ kümesinin $36 - 6 = 30$ sonucu vardır. $A \cup B$ olayının $6 + 6 - 1 = 11$ sonucu vardır, çünkü $(6, 1)$ ikilisi iki kümede de bulunur.

## Sonlu model

Ayrık matematik dersinde sonlu olasılık uzayı, her sonuç için $p(\omega) \ge 0$ ağırlığı olan sonlu bir $\Omega$ kümesidir ve ağırlıkların toplamı 1'dir. Bir $A \subseteq \Omega$ kümesinin olasılığı şudur:
$$ \mathbb{P}(A) = \sum_{\omega \in A} p(\omega) . $$
$n$ sonucun hepsinin ağırlığı aynı $\frac1n$ ise bu, $\mathbb{P}(A) = |A| / n$ olur: uygun sonuçların sayısının bütün sonuçların sayısına oranı. İki zar için $\mathbb{P}(A) = \frac{6}{36} = \frac16$, $\mathbb{P}(B) = \frac16$ ve $\mathbb{P}(A \cap B) = \frac{1}{36}$'dır.

Sonlu modelde $\Omega$'nın her alt kümesi bir olaydır ve bir olasılığı vardır. İki kural geçerlidir. Birincisi, $\mathbb{P}(\Omega) = 1$. İkincisi, $A$ ve $B$ ayrıksa $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B)$ olur, çünkü $A \cup B$ üzerindeki toplam, $A$ üzerindeki toplam ile $B$ üzerindeki toplama ayrılır. Bir sonraki kısım, $\Omega$ sonsuz olduğunda bu iki kuralın yetmediğini gösterir.

::: example ex:ps-dice-worked (İki zarın olayları)
$C$, “iki sayıdan büyüğü en çok 3'tür” olayı olsun. O zaman $C = \{1, 2, 3\} \times \{1, 2, 3\}$ kümesinin 9 sonucu vardır ve $\mathbb{P}(C) = \frac{9}{36} = \frac14$'tür. “Büyük sayı tam 3'tür” olayı, $D = \{1, 2\} \times \{1, 2\}$ olmak üzere $C \setminus D$ kümesidir. $D \subseteq C$ olduğundan bu kümenin $9 - 4 = 5$ sonucu ve $\frac{5}{36}$ olasılığı vardır.
:::

::: pitfall pit:ps-outcome-vs-event (Bir sonuç bir olay değildir)
$(6, 1)$ sonucu $\Omega$'nın bir elemanıdır. “Sonuç $(6, 1)$'dir” olayı, tek elemanlı $\{(6, 1)\}$ kümesidir. Olasılıkları olaylara veririz, bu yüzden $\mathbb{P}((6, 1))$ değil, $\mathbb{P}(\{(6, 1)\})$ yazarız. Fark küçük görünür ama sonsuz bir $\Omega$ üzerinde önemlidir: orada tek elemanlı kümeler her zaman doğru yapı taşları değildir.
:::

::: check chk:ps-outcomes-events
1. “52 kâğıtlık bir desteden, ilkini geri koymadan, birbiri ardından iki kâğıt çekmek” deneyi için bir örnek uzay verin. Kaç sonucu vardır?
2. İki zar için “iki sayının farkı en az 4'tür” olayını küme olarak yazın ve olasılığını bulun.
3. $A$, $B$ ve $C$ olaylar olsun. “$A$ ile $B$'den yalnızca biri gerçekleşir” ve “$A$, $B$, $C$ olaylarından en az ikisi gerçekleşir” ifadelerini birleşim, kesişim ve tümleyenle yazın.
:::
