---
title: "Tekrarlanan denemeler"
source: content/S21-counting-and-probability/09-independent-events/03-idp-repeat.md
source_hash: "5030476d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bağımsızlığın çoğu kullanımında ikiden fazla olay vardır: bir madenî paranın on kez atılması, bir zarın dört kez atılması, bir makinenin yüz parçası. Bu kısım tanımı çok sayıda olaya genişletir, sonra de Méré'nin problemini çözer.

## Üç ya da daha fazla olay

Üç olay için her çifti sınamak yetmez. Sıradaki örnek bunun nedenini gösterir.

::: example ex:idp-pairwise (Çiftler yetmez)
İki hilesiz madenî para atın. $A$ “birinci para tura gelir”, $B$ “ikinci para tura gelir”, $C$ da “iki para farklı yüz gösterir” olayı olsun. TT, TY, YT, YY çıktılarının dördü de eş olasılıklıdır, bu yüzden
$$ \begin{gathered} P(A) = P(B) = P(C) = \tfrac{1}{2}, \\ P(A \cap B) = P(\{\text{TT}\}) = \tfrac{1}{4}, \quad P(A \cap C) = P(\{\text{TY}\}) = \tfrac{1}{4}, \quad P(B \cap C) = P(\{\text{YT}\}) = \tfrac{1}{4}. \end{gathered} $$
Yani her çift bağımsızdır. Ama $A \cap B \cap C = \emptyset$: iki para da tura geldiyse farklı değildir. Bu yüzden $P(A \cap B \cap C) = 0$ olur, $\frac{1}{8}$ değil. $A$ ve $B$'yi biliyorsak $C$'nin gerçekleşmediğini de biliriz.
:::

Bu yüzden üç olay için çarpım kuralını her çift için ve ayrıca üçünün birlikte gerçekleşmesi için isteriz. $n$ olay için bunu, iki ya da daha fazla olaydan oluşan her grup için isteriz.

::: definition def:idp-mutual (Karşılıklı bağımsız olaylar) {lean="none: the school form of ProbabilityTheory.iIndepSet for finitely many events"}
$A_1, A_2, \ldots, A_n$ olayları için, bunlardan iki ya da daha fazlası nasıl seçilirse seçilsin, seçilen olayların hepsinin gerçekleşme olasılığı bu olayların olasılıklarının çarpımına eşitse, bu olaylara karşılıklı bağımsız olaylar denir. Üç $A$, $B$, $C$ olayı için bu, şu dört eşitlik demektir:
$$ \begin{gathered} P(A \cap B) = P(A) P(B), \quad P(A \cap C) = P(A) P(C), \quad P(B \cap C) = P(B) P(C), \\ P(A \cap B \cap C) = P(A) P(B) P(C). \end{gathered} $$
:::

Bu kitapta ikiden fazla olay için “bağımsız” her zaman karşılıklı bağımsız demektir.

## Bağımsız denemeler

Bir [[trial]], bir deneyin bir kez yapılmasıdır: bir para atışı, bir zar atışı, bir şut. Tekrarlanan zar atışlarının iyi bir modelinde bir atışın sonucu öbürlerinden etkilenmez.

::: definition def:idp-trials (Bağımsız denemeler) {lean="none: a finite product of probability spaces, ProbabilityTheory.iIndepFun of the coordinates"}
$A_i$ yalnızca $i$ numaralı denemeye bağlı olmak üzere, her $A_1, A_2, \ldots, A_n$ olay listesi karşılıklı bağımsızsa, bir deneme dizisine **bağımsız denemeler** dizisi denir. O zaman
$$ P(A_1 \cap A_2 \cap \cdots \cap A_n) = P(A_1) \cdot P(A_2) \cdots P(A_n). $$
:::

Sonlu bir model için bu, saymayla uyumludur. Bir zarın dört kez atılmasının $6^4 = 1296$ eş olasılıklı çıktısı vardır (Bölüm 7). Hiç altı gelmeyen çıktılar, 1'den 5'e kadar sayılardan oluşan dörtlü dizilerdir. Bunlardan $5^4 = 625$ tane vardır ve $\frac{625}{1296} = \left(\frac{5}{6}\right)^4$ olur. Denemeler için çarpım kuralı aynı cevabı daha az işle verir.

## En az bir

Denemeler hakkında en sık sorulan soru şudur: en az bir başarı olasılığı nedir? Doğrudan yol çok sayıda durumu toplamak zorundadır. Tümleyen ise hızlıdır.

::: theorem thm:idp-at-least-one (En az bir başarı)
Her birinin başarı olasılığı $p$ olan $n$ bağımsız denemede en az bir başarı olasılığı şudur:
$$ 1 - (1 - p)^n. $$
:::

::: proof
“En az bir başarı” olayının tümleyeni “hiç başarı yok”, yani her denemede başarısızlıktır. Her başarısızlığın olasılığı $1 - p$'dir. Bağımsızlık gereğince $n$ başarısızlığın olasılığı $(1 - p)^n$ olur. Bunu 1'den çıkarın.
:::

::: example ex:idp-de-mere (De Méré'nin problemi)
Bir zar, dört atış: $p = \frac{1}{6}$ olur, bu yüzden en az bir altı gelme olasılığı şudur:
$$ 1 - \left(\tfrac{5}{6}\right)^4 = 1 - \tfrac{625}{1296} = \tfrac{671}{1296} \approx 0.518. $$
Bu, @ex:eql-four-rolls ile uyumludur. İki zar, 24 atış: bir çift altının olasılığı $p = \frac{1}{36}$ olur, bu yüzden şu sonuç çıkar:
$$ 1 - \left(\tfrac{35}{36}\right)^{24} \approx 1 - 0.509 = 0.491. $$
İlk bahis iyi, ikinci bahis kötüdür. İki zarın 25 atışında olasılık $1 - \left(\frac{35}{36}\right)^{25} \approx 0.506$ olur. Yani ikinci bahsi iyi yapan en küçük atış sayısı 25'tir.
:::

De Méré'nin kullandığı orantı, $1 - (1 - p)^n$ ifadesi $n$ ile orantılı olmadığı için yanlış çıkar. Küçük $n$ için bu ifade $np$'ye yakındır ama hiçbir zaman $np$'den büyük olmaz ve hiçbir zaman 1'i geçmez. @fig:idp-opening eğrilerin nasıl büküldüğünü gösterir.

## Denemeler için ağaçlar

Bir ağaç, birkaç denemenin çıktılarını gösterir. Her düzey bir denemedir ve bağımsızlık gereğince dal olasılıkları her düzeyde aynıdır.

::: example ex:idp-three-shots (Üç şut)
Bir oyuncu bir penaltıyı $p = 0.8$ olasılıkla gole çevirir, her şutta öbür şutlardan bağımsız olarak. Oyuncu üç şut atar (@fig:idp-trials). $q = 1 - p = 0.2$ olsun. Tek bir gol üç yolda gerçekleşir: GKK, KGK ve KKG. Her yolun olasılığı $p q^2 = 0.8 \cdot 0.04 = 0.032$ olur. Bu yüzden şu sonuç çıkar:
$$ P(\text{tek bir gol}) = 3 p q^2 = 0.096. $$
:::

::: figure fig:idp-trials {fig=s21-idp-trials width=0.8}
Üç bağımsız şut için bir ağaç. Gol (G) olasılığı $p$, kaçan şut (K) olasılığı $q = 1 - p$ olur. Bir yolun olasılığı, dallarının olasılıklarının çarpımıdır. Tek bir gol olan üç yol işaretlenmiştir. Her birinin olasılığı $p q^2$ olur.
:::

Ağacın sekiz yolu vardır. Bölüm 12, $n$ denemede $k$ başarı olan yolları bir binom katsayısıyla sayar.

::: pitfall pit:idp-due (Kumarbaz yanılgısı)
Hilesiz bir para art arda beş kez tura geliyor. Birçok kişi şimdi yazının “sırasının geldiğini” hisseder. Ama denemeler bağımsızdır, bu yüzden bir sonraki atışta yazı gelme olasılığı hâlâ $\frac{1}{2}$ olur. Bir [[streak]] parayı değiştirmez. Serinin süreceği yönündeki karşıt his de aynı nedenle yanlıştır. Eşit sonuçlardan oluşan uzun seriler insanların beklediğinden daha sık görülür: hilesiz bir paranın 100 atışında 5 ya da daha fazla eşit yüzden oluşan bir seri görülme olasılığı yaklaşık 0.97'dir.
:::

::: check chk:idp-repeat
1. Hilesiz bir para 6 kez atılıyor. En az bir tura gelme olasılığını bulun.
2. Bir zar 3 kez atılıyor. Üç atışın da çift gelme olasılığını ve atışlardan tam olarak birinin altı gelme olasılığını bulun.
3. Üç olay ikişer ikişer bağımsızdır. Bunların karşılıklı bağımsız olduğunu söyleyebilir misiniz?
:::
