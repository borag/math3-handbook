---
title: "Bir toplamın ortalaması"
source: content/S21-counting-and-probability/11-numbers-from-chance/04-rvr-linearity.md
source_hash: "8da94793"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$E(X)$ değerini tanımdan bulmak için $X$ değişkeninin bütün dağılımına ihtiyacınız vardır. Açılış sorusundaki kendi kartını alan öğrencilerin sayısı için dağılım, Bölüm 6'daki düzensiz sıralamaları gerektirir. Bu kısımda ortalamayı hiçbir dağılım kullanmadan buluruz. Araç tek bir kuraldır: bir toplamın ortalaması, ortalamaların toplamıdır.

## Beklenen değerin doğrusallığı

::: theorem thm:rvr-linearity (Bir toplamın ortalaması)
$X$ ve $Y$, aynı örnek uzay üzerinde iki rastgele değişken olsun. O zaman şu eşitlik geçerlidir:
$$ E(X + Y) = E(X) + E(Y). $$
Daha genel olarak, aynı örnek uzay üzerindeki $X_1, \dots, X_n$ rastgele değişkenleri için $E(X_1 + X_2 + \dots + X_n) = E(X_1) + E(X_2) + \dots + E(X_n)$ olur.
:::

::: proof
@thm:rvr-outcomes gereğince şu eşitlik geçerlidir:
$$ E(X + Y) = \sum_{\omega} \big(X(\omega) + Y(\omega)\big)\, p(\omega) = \sum_{\omega} X(\omega)\, p(\omega) + \sum_{\omega} Y(\omega)\, p(\omega) = E(X) + E(Y). $$
$n$ rastgele değişken için iki değişkenli kuralı $n - 1$ kez kullanın: $E(X_1 + \dots + X_n) = E(X_1 + \dots + X_{n-1}) + E(X_n)$ ve böyle sürdürün.
:::

Bu kurala **beklenen değerin doğrusallığı** denir. @prop:rvr-linear ile birlikte $E(aX + bY + c) = aE(X) + bE(Y) + c$ sonucunu verir. Kuralın hiçbir koşulu yoktur. $X$ ve $Y$ rastgele değişkenleri herhangi bir biçimde birbirine bağlı olabilir. Örneğin $Y$, $X$'in bir fonksiyonu olabilir.

İki zar için toplam $S = R + B$ olur: kırmızı sayı artı mavi sayı. Her birinin ortalaması 3.5'tir, bu yüzden tablo olmadan $E(S) = 3.5 + 3.5 = 7$ bulunur. On zar için beklenen toplam $10 \cdot 3.5 = 35$'tir, oysa bu toplamın dağılımını hesaplamak uzun sürer.

## Gösterge değişkenleri

::: definition def:rvr-indicator (Gösterge değişkeni) {lean="none: the school name for the indicator function of an event, Set.indicator with the value 1 in Mathlib"}
$A$ bir olay olsun. $A$ olayının **gösterge değişkeni**, $\omega$ çıktısı $A$ içindeyse $I_A(\omega) = 1$, $\omega$ çıktısı $A$ içinde değilse $I_A(\omega) = 0$ olan $I_A$ rastgele değişkenidir.
:::

Yani $A$ olduğunda $I_A = 1$, olmadığında $I_A = 0$ olur. Dağılımının iki değeri vardır: $P(I_A = 1) = P(A)$ ve $P(I_A = 0) = 1 - P(A)$. Böylece şu eşitlik çıkar:
$$ E(I_A) = 1 \cdot P(A) + 0 \cdot (1 - P(A)) = P(A). $$

Şimdi $X$ değişkeninin, $A_1, \dots, A_n$ olaylarından kaçının gerçekleştiğini saydığını düşünün. Her çıktıda $I_{A_1} + \dots + I_{A_n}$ toplamı, gerçekleşen her olay için 1, gerçekleşmeyen her olay için 0 ekler. Yani $X = I_{A_1} + \dots + I_{A_n}$ olur ve doğrusallık şunu verir:
$$ E(X) = P(A_1) + P(A_2) + \dots + P(A_n). $$
Bir sayımın ortalamasını bulmak için saydığı olayların olasılıklarını toplayın. Olayların birbirine nasıl bağlı olduğunu bilmemiz gerekmez.

::: example ex:rvr-own-cards (Kendi kartını alan öğrenciler)
$n$ öğrencinin adının yazılı olduğu $n$ kartı, her öğrenciye bir kart düşecek biçimde rastgele bir sırayla dağıtın. $A_i$, $i$ numaralı öğrencinin kendi kartını alması olayı olsun. Bunun gerçekleştiği dağıtımlar, öbür $n - 1$ kartın sıralamalarıdır, bu yüzden $P(A_i) = \frac{(n - 1)!}{n!} = \frac{1}{n}$ olur. Kendi kartını alan öğrencilerin sayısı $X = I_{A_1} + \dots + I_{A_n}$ olduğundan
$$ E(X) = n \cdot \frac{1}{n} = 1. $$
Bu, her $n$ için açılış sorusunun cevabıdır. @fig:rvr-table bunu $n = 3$ için kontrol eder. $n = 5$ için @prop:inx-fixed, $k = 0, 1, \dots, 5$ sabit adı olan çekilişlerin sayısını 44, 45, 20, 10, 0 ve 1 olarak verir ve gerçekten $\frac{45 + 2 \cdot 20 + 3 \cdot 10 + 5 \cdot 1}{120} = \frac{120}{120} = 1$ olur.
:::

::: figure fig:rvr-table {fig=s21-rvr-table width=0.75}
3 kartın 3 öğrenciye 6 dağıtımı, her satırda bir dağıtım. $I_1$, $I_2$ ve $I_3$ sütunları, 1, 2 ya da 3 numaralı öğrenci kendi kartını aldığında 1 gösterir. Son sütun bunların toplamı $X$'tir. $I_1$, $I_2$ ve $I_3$ sütunlarının her birinde iki tane 1 vardır, bu yüzden $X$ sütununun toplamı $2 + 2 + 2 = 6$ eder ve $E(X) = \frac{6}{6} = 1$ olur.
:::

::: example ex:rvr-faces (Altı atışta yüzler)
Bir zarı 6 kez atın. Kaç farklı yüz görmeyi beklersiniz? $A_j$, $j$ yüzünün en az bir kez gelmesi olayı olsun. Tümleyen kuralıyla $P(A_j) = 1 - \left(\frac{5}{6}\right)^6 = 1 - \frac{15\,625}{46\,656} \approx 0.665$ olur. Farklı yüzlerin sayısı $I_{A_1} + \dots + I_{A_6}$ olduğundan ortalaması $6 \cdot 0.665 \approx 3.99$'dur. Ortalamada altı atış, 6 yüzün yalnızca yaklaşık 4'ünü gösterir.
:::

::: example ex:rvr-aces-five (Beş kartta as sayısı)
5 kart dağıtın ve $A$ as sayısı olsun. $C_i$, dağıtımın $i$ numaralı kartının as olması olayı olsun. Dağıtımın her kartı, @ex:eql-second-card örneğindeki gibi $\frac{4}{52} = \frac{1}{13}$ olasılıkla astır. Bu yüzden $E(A) = \frac{5}{13}$ olur. İki kart için kural $\frac{2}{13}$ verir. Bu, @chk:rvr-expected kutusundaki 4. maddenin cevabıdır.
:::

::: pitfall pit:rvr-product (Bir çarpımın ortalaması)
Doğrusallık, toplamlar için bir kuraldır. Çarpım için $E(XY) = E(X)E(Y)$ eşitliği genel olarak yanlıştır. Bir madenî parayı atın ve $X = Y$ tura göstergesi olsun. O zaman $XY = X$ olur, çünkü $1 \cdot 1 = 1$ ve $0 \cdot 0 = 0$. Yani $E(XY) = \frac{1}{2}$ ama $E(X)E(Y) = \frac{1}{4}$. Çarpımlar için kuralın ne zaman doğru olduğunu @sec:rvr-spread gösterir.
:::

::: check chk:rvr-linearity
1. 4 zarın üzerindeki sayıların beklenen toplamını bulun.
2. Bir testte 20 soru var ve her birinde seçilecek 4 cevap var. Canan her cevabı rastgele tahmin ediyor. Doğru cevapların beklenen sayısını bulun.
3. Bir madenî parayı 10 kez atın. “Değişim”, bir atışın kendinden önceki atıştan farklı olduğu yerdir. Beklenen değişim sayısını bulun.
4. Altı arkadaş bir yılbaşı çekilişi yapıyor. Kimsenin kendi adını almama olasılığını bulmak için Bölüm 6'daki $D_6 = 265$ sayısını kullanın. Kendi adını alan arkadaşların beklenen sayısı kaçtır?
:::
