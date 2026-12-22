---
title: Koşullu olasılık ve Bayes kuralı
source: content/D1-discrete-mathematics/15-probability/02-conditional-finite.md
source_hash: "0660c951"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgi parçası olasılıkları değiştirir. İki zarın toplamının en az 10 olduğunu biliyorsanız, kırmızı zarda 6 gelmesi daha olası hâle gelir. Koşullu olasılık bunu kesinleştirir: yalnızca bilgiyle uyuşan sonuçları tutarız ve ağırlıklarını, toplamları yeniden 1 olacak biçimde ölçekleriz.

## Bir olaya göre koşullandırma

::: definition def:conditional-probability-finite (Koşullu olasılık)
$B$, $\mathbb{P}(B) > 0$ olan bir olay olsun. Bir $A$ olayı için, $B$ verildiğinde $A$'nın **koşullu olasılık** (conditional probability) değeri denen sayı şudur:
$$ \mathbb{P}(A \mid B) = \frac{\mathbb{P}(A \cap B)}{\mathbb{P}(B)} . $$
:::

::: lean def:conditional-probability-finite
:::

Düzgün uzayda bu bir sayım oranıdır, $\mathbb{P}(A \mid B) = \lvert A \cap B \rvert / \lvert B \rvert$: $B$'nin sonuçları yeni bir düzgün uzay oluşturur ve $A$'nın sonuçlarını bu uzayda sayarız. İki zar için “toplam en az 10'dur” olayı $B$'nin 6 sonucu vardır: $(4, 6), (5, 5), (6, 4), (5, 6), (6, 5), (6, 6)$. Bunların üçünde kırmızı zar 6'dır; bu yüzden kırmızı zarın 6 gelmesinin koşullu olasılığı $3/6 = 1/2$'dir, bilgi olmadan ise $1/6$'dır.

$A \mapsto \mathbb{P}(A \mid B)$ fonksiyonu da $\Omega$ üzerinde bir olasılıktır: her $\omega \in B$ sonucuna $p(\omega) / \mathbb{P}(B)$ ağırlığını, diğer her sonuca 0 ağırlığını verir. Bu yüzden @prop:dp-rules önermesindeki kurallar onun için de geçerlidir.

Tanımı $\mathbb{P}(B)$ ile çarparsanız $\mathbb{P}(A \cap B) = \mathbb{P}(B) \, \mathbb{P}(A \mid B)$ çarpma kuralını elde edersiniz. Bu kural, art arda iki olayın olasılığını hesaplar: önce birinci olay, sonra birincisi verildiğinde ikinci olay. @fig:conditional-tree içindeki resimde olduğu gibi bir olasılık ağacı bu kuralı çizer.

::: figure fig:conditional-tree {fig=d1-conditional-tree width=0.85}
3 kırmızı ve 2 mavi top bulunan bir torbadan geri koymadan yapılan iki çekiliş için bir olasılık ağacı. Her ayrıtın üzerinde, yukarısındaki yol verildiğinde geçerli olan koşullu olasılık yazılıdır. Bir yaprağın olasılığı, yolu boyunca olasılıkların çarpımıdır ve dört yaprağın olasılıklarının toplamı 1'dir. İkinci top işaretli iki yaprakta kırmızıdır; bunların toplamı $6/20 + 6/20 = 3/5$'tir.
:::

## Toplam olasılık kuralı

$\Omega$'nın $B_1, \dots, B_k$ olaylarına bir bölüntüsü, her $A$ olayını ayrık $A \cap B_i$ parçalarına ayırır. Çarpma kuralıyla birlikte bu, ikinci ana kuralı verir.

::: theorem thm:total-probability-finite (Toplam olasılık kuralı)
$B_1, \dots, B_k$ ikişer ikişer ayrık olaylar olsun; birleşimleri $\Omega$ olsun ve her $i$ için $\mathbb{P}(B_i) > 0$ olsun. O zaman her $A$ olayı için şu eşitlik geçerlidir:
$$ \mathbb{P}(A) = \sum_{i=1}^{k} \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i) . $$ {#eq:dp-total}
:::

::: proof
$A \cap B_1, \dots, A \cap B_k$ kümeleri ikişer ikişer ayrıktır ve birleşimleri $A \cap \Omega = A$'dır. @prop:dp-rules önermesinin 2. maddesi ve $k$ üzerinde tümevarımla $\mathbb{P}(A) = \sum_i \mathbb{P}(A \cap B_i)$ olur. Çarpma kuralına göre her terim $\mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)$'dir.
:::

::: lean thm:total-probability-finite
:::

@fig:conditional-tree içindeki resimde bölüntü ilk topun rengine göredir. İkinci top $\mathbb{P}(\text{kırmızı}_2) = \frac{2}{4} \cdot \frac{3}{5} + \frac{3}{4} \cdot \frac{2}{5} = \frac{3}{5}$ olasılıkla kırmızıdır; bu, ilk top için olan olasılıkla aynıdır. Simetri nedeniyle bu bir rastlantı değildir: beş topun her sıralanışı eş olasılıklıdır ve ikinci sıra birinci sıradan farksızdır.

## Bayes kuralı

Çoğu zaman $\mathbb{P}(A \mid B)$'yi biliriz ve $\mathbb{P}(B \mid A)$'yı isteriz. Bir hastalık testi hasta kişiler üzerinde denenir, ama sonucu pozitif çıkan bir hasta, gerçekten hasta olup olmadığını bilmek ister. Bu iki koşullu olasılık Bayes kuralıyla birbirine bağlanır.

::: theorem thm:bayes-finite (Bayes kuralı)
$B_1, \dots, B_k$, @thm:total-probability-finite teoremindeki gibi olsun ve $A$, $\mathbb{P}(A) > 0$ olan bir olay olsun. O zaman her $j$ için şu eşitlik geçerlidir:
$$ \mathbb{P}(B_j \mid A) = \frac{\mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j)}{\sum_{i=1}^{k} \mathbb{P}(A \mid B_i) \, \mathbb{P}(B_i)} . $$
:::

::: proof
Tanım ve çarpma kuralı gereğince $\mathbb{P}(B_j \mid A) = \mathbb{P}(A \cap B_j) / \mathbb{P}(A) = \mathbb{P}(A \mid B_j) \, \mathbb{P}(B_j) / \mathbb{P}(A)$ olur. $\mathbb{P}(A)$ yerine @eq:dp-total toplamını yazın.
:::

::: lean thm:bayes-finite
:::

::: example ex:dp-test (Bir tıbbi test)
Bir hastalık bir nüfusun $\%1$'ini etkiliyor. Bir test, hastaların $\%95$'inde ve sağlıklıların $\%5$'inde pozitif çıkıyor. Bir kişinin testi pozitif çıkıyor. $I$ “hasta” olayı, $T$ de “pozitif” olayı olsun. O zaman şu bulunur:
$$ \mathbb{P}(I \mid T) = \frac{0.95 \cdot 0.01}{0.95 \cdot 0.01 + 0.05 \cdot 0.99} = \frac{0.0095}{0.059} \approx 0.161 . $$
Yani pozitif bir sonuç, ancak yaklaşık $\%16$ olasılıkla hastalık anlamına gelir. @fig:bayes-test içindeki resim bunun nedenini sayılarla gösteriyor: 10 000 kişiden 100'ü hastadır ve bunların 95'inin testi pozitif çıkar, ama 9900 sağlıklı kişiden 495'inin testi de pozitif çıkar.
:::

::: figure fig:bayes-test {fig=d1-bayes-test width=0.8}
@ex:dp-test örneğindeki testin 10 000 kişi üzerinde bir sayım tablosu olarak gösterimi. “Pozitif” sütununda $95 + 495 = 590$ kişi vardır ve bunların yalnızca 95'i hastadır; bu yüzden $\mathbb{P}(I \mid T) = 95/590 \approx 0.161$'dir.
:::

::: pitfall pit:dp-inverse (İki koşullu olasılık)
$\mathbb{P}(T \mid I) = 0.95$ ve $\mathbb{P}(I \mid T) \approx 0.16$ farklı sayılardır. Bir hastalık nadir olduğunda, test iyi olsa bile pozitif sonuçların çoğu çok sayıdaki sağlıklı kişiden gelir. Olayla koşulun yerini değiştirmeyin.
:::

## Monty Hall problemi

Bir yarışma programında üç kapı var. Kapılardan birinin arkasında bir araba, diğer ikisinin her birinin arkasında bir keçi var. Bir kapı seçersiniz. Arabanın yerini bilen sunucu, başka bir kapıyı açıp keçiyi gösterir ve size üçüncü kapıya geçme fırsatı sunar. Kapı değiştirmeli misiniz? @fig:monty-hall içindeki resim oyunu bir ağaç olarak çiziyor.

::: figure fig:monty-hall {fig=d1-monty-hall width=0.9}
İlk olarak 1 numaralı kapıyı seçtiğinizde Monty Hall oyunu. Ağaç önce arabanın yerine, sonra sunucunun açtığı kapıya göre dallanır. Kapı değiştirmek, arabanın 2 ya da 3 numaralı kapının arkasında olduğu yapraklarda kazanır; bunların toplam olasılığı $2/3$'tür. Kapıda kalmak yalnızca araba 1 numaralı kapının arkasındayken kazanır.
:::

1 numaralı kapıyı seçtiğinizi varsayalım ve oyunu @fig:monty-hall içindeki resimdeki gibi modelleyelim. Araba her kapının arkasında $1/3$ olasılıkla bulunur. Araba 1 numaralı kapının arkasındaysa sunucu 2 ya da 3 numaralı kapıyı $1/2$'şer olasılıkla açar. Araba 2 ya da 3 numaralı kapının arkasındaysa sunucu keçili öteki kapıyı açmak zorundadır. Kapı değiştirmek ancak ve ancak ilk seçtiğiniz kapının arkasında keçi varsa kazanır ve bunun olasılığı $2/3$'tür. Bayes kuralı da aynı cevabı verir: sunucunun 3 numaralı kapıyı açtığı verildiğinde, arabanın 2 numaralı kapının arkasında olma olasılığı şudur:
$$ \frac{1 \cdot \frac{1}{3}}{\frac{1}{2} \cdot \frac{1}{3} + 1 \cdot \frac{1}{3} + 0 \cdot \frac{1}{3}} = \frac{2}{3} . $$
Cevap, sunucunun uyduğu kurallara bağlıdır. Sunucu rastgele bir kapı açsaydı ve bu kapının arkasından rastlantıyla bir keçi çıksaydı, kapı değiştirmek yalnızca $1/2$ olasılıkla kazanırdı (@exr:dp-monty-random).

::: check chk:dp-conditional
1. İki zar atılıyor ve toplam 8 geliyor. İki zarın da 4 gelmiş olma olasılığı nedir?
2. @fig:conditional-tree içindeki resimde, ikinci topun kırmızı olduğu verildiğinde ilk topun kırmızı olma olasılığını bulun.
3. @ex:dp-test örneğinde hastaların payını $\%10$ yapın. $\mathbb{P}(I \mid T)$ şimdi kaçtır?
:::
