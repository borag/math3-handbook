---
title: Terazi yöntemi
source: content/S11-expressions-and-equations/06-undo-it/03-balance-method.md
source_hash: "16421f3c"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bölüm 5, bir denklemi dengede duran bir terazi olarak gösterdi. Sol kefe sol tarafı, sağ kefe sağ tarafı taşır. $3x + 5 = 20$ denklemi, solda üç $x$ kutusu ve 5 birim, sağda 20 birim bulunan bir terazidir. Her kutuda aynı bilinmeyen sayıda birim vardır. @fig:und-balance-one ilk adımı gösteriyor: her kefeden 5 birim alın. İki kefeden de aynı miktar alındığı için terazi dengede kalır.

::: figure fig:und-balance-one {fig=s11-und-balance-one width=0.8}
(a) $3x + 5 = 20$ denkleminin dengedeki terazisi, her kefede üzeri çizili 5 birimle. (b) Geriye kalan: üç kutuya karşı 15 birim, hâlâ dengede.
:::

Şimdi üç kutu 15 birimi dengeliyor. @fig:und-balance-two ikinci adımı gösteriyor. Her kefedekileri üç eşit paya ayırın ve her kefeden bir pay tutun. Bir kutu 5 birimi dengeler.

::: figure fig:und-balance-two {fig=s11-und-balance-two width=0.8}
(a) Üç kutu 15 birimi dengeler. (b) Her kefedekilerin üçte biri: bir kutu 5 birimi dengeler, böylece $x = 5$.
:::

Terazi adımları, önceki kısmın makine adımlarıyla aynıdır. Terazi, her adımın neden iki kefeyi de değiştirmesi gerektiğini gösterir: dengedeki bir terazi, yalnızca iki kefede de aynı değişiklik yapıldığında dengede kalır.

## Adımları sütun hâlinde yazın

Her yeni denklemi bir öncekinin altına, eşittir işaretleri aynı sütuna gelecek şekilde yazarız. Her satırın yanına, iki tarafa da yaptığınız işlemi yazın. Bu kayıt, okuyucunun çalışmanızı izlemesini ve bir hatayı bulmasını sağlar.

::: example ex:und-column (Bir adım sütunu)
$5x - 3 = 27$ denklemini çözün.

$$
\begin{aligned} 5x - 3 &= 27 && \text{denklem} \\ 5x - 3 + 3 &= 27 + 3 && \text{iki tarafa da 3 ekleme} \\ 5x &= 30 && \text{iki tarafı da hesaplama} \\ \frac{5x}{5} &= \frac{30}{5} && \text{iki tarafı da 5'e bölme} \\ x &= 6 && \text{iki tarafı da hesaplama} \end{aligned}
$$

Kontrol: $5 \cdot 6 - 3 = 30 - 3 = 27$. Adımlardan emin olduğunuzda, işlemi gösteren satırları yazmayabilir ve yalnızca sonuçları yazabilirsiniz.
:::

::: pitfall pit:und-one-side (Yalnızca bir tarafa yapılan işlem)
Bazı öğrenciler $3x + 5 = 20$ denkleminde sol taraftan 5 çıkarır ve $3x = 20$ yazar. Sağ taraf değişmediği için terazi bozulur. @fig:und-one-side bunu $x = 5$ için gösteriyor: sol kefede artık 15, sağ kefede 20 var. Yeni denklemin çözümü farklıdır. İşlemi her zaman iki tarafa da yapın.
:::

::: figure fig:und-one-side {fig=s11-und-one-side width=0.8}
(a) $3x + 5 = 20$ denkleminin dengedeki terazisi. (b) Yalnızca sol kefeden beş birim alınmış: $x = 5$ için sol kefede 15, sağ kefede 20 vardır, bu yüzden terazi bozulur.
:::

## Cevap olarak negatif sayılar

Bir denklemin cevabı negatif bir sayı olabilir. Adımlar aynıdır. $x + 9 = 4$ denkleminde, $x$'ten sağa doğru 9 birimlik bir sıçrama 4'e ulaşır. Demek ki $x$, 4'ün 9 birim solundadır. @fig:und-neg-line iki sıçramayı gösteriyor.

::: figure fig:und-neg-line {fig=s11-und-neg-line width=0.7}
$x$'ten sağa 9 birimlik sıçrama 4'e ulaşır. 4'ten sola 9 birimlik kesik çizgili sıçrama $x = -5$ noktasına ulaşır.
:::

::: example ex:und-negative (Sıfırın altındaki cevaplar)
$x + 9 = 4$, $-2x = 10$ ve $7 - x = 3$ denklemlerini çözün.

$$
\begin{aligned} x + 9 &= 4 && \text{denklem} \\ x &= -5 && \text{iki taraftan da 9 çıkarma} \end{aligned}
$$

Kontrol: $-5 + 9 = 4$.

$$
\begin{aligned} -2x &= 10 && \text{denklem} \\ x &= -5 && \text{iki tarafı da } -2\text{'ye bölün} \end{aligned}
$$

Kontrol: $-2 \cdot (-5) = 10$.

$7 - x = 3$ denkleminde bilinmeyen çıkarılmaktadır. Bilinmeyenin önünde artı işareti olması için önce iki tarafa da $x$ ekleyin.

$$
\begin{aligned} 7 - x &= 3 && \text{denklem} \\ 7 &= 3 + x && \text{iki tarafa da } x \text{ ekleme} \\ 4 &= x && \text{iki taraftan da 3 çıkarma} \end{aligned}
$$

Kontrol: $7 - 4 = 3$. Son satırdaki $4 = x$, $x = 4$ ile aynı şeyi söyler.
:::

Kutulu ve birimli terazi $x = -5$ cevabını gösteremez, çünkü bir kefede sıfırdan daha az birim bulunamaz. Sayı doğrusu ve Bölüm 5'teki hamleler her sayı için işe yarar. Bu yüzden cevap negatif olduğunda da adımlar aynı kalır.

## Cevap olarak kesirler

Cevap bir kesir de olabilir. $4x + 1 = 7$ denkleminde iki taraftan da 1 çıkarın: $4x = 6$. Dört eşit parça 6 eder, bu yüzden her parça $\frac{6}{4} = \frac{3}{2}$ olur. @fig:und-fraction-bar dört eşit parçaya bölünmüş 6 birimi gösteriyor.

::: figure fig:und-fraction-bar {fig=s11-und-fraction-bar width=0.6}
(a) Dört $x$ parçası ve 1'lik bir parça 7 eder, bu yüzden dört parça 6 eder. (b) Dört eşit parçaya bölünmüş altı birim: her parça $\frac{3}{2}$'tür.
:::

::: example ex:und-fraction (Cevap olarak bir kesir)
$4x + 1 = 7$ denklemini çözün.

$$
\begin{aligned} 4x + 1 &= 7 && \text{denklem} \\ 4x &= 6 && \text{iki taraftan da 1 çıkarma} \\ x &= \frac{3}{2} && \text{iki tarafı da 4'e bölme} \end{aligned}
$$

Kontrol: $4 \cdot \frac{3}{2} + 1 = 6 + 1 = 7$. $\frac{3}{2}$ cevabı, $1.5$ ile aynı sayıdır.
:::

::: pitfall pit:und-one-term (Yalnızca bir terimi bölmek)
Bazı öğrenciler $3x + 6 = 12$ denkleminde 3'e böler ve $x + 6 = 4$ yazar. $3x$ terimini bölmüşlerdir ama $6$ terimini bölmemişlerdir. Bir tarafı 3'e bölmek, o tarafın tamamını, yani içindeki her terimi bölmek demektir. @fig:und-groups her tarafı üç eşit gruba ayırıyor. Soldaki her grup $x + 2$, sağdaki her grup 4'tür. Böylece $x + 2 = 4$ ve $x = 2$ olur. Kontrol: $3 \cdot 2 + 6 = 12$. Yanlış $x + 6 = 4$ satırı $x = -2$ verir ve $3 \cdot (-2) + 6 = 0$ olur, 12 değil.
:::

::: figure fig:und-groups {fig=s11-und-groups width=0.7}
$3x + 6 = 12$ denkleminin karoları, her tarafta üç eşit gruba ayrılmış. Soldaki her grupta $x$ ve 2 birim, sağdaki her grupta 4 birim vardır.
:::

Daha güvenli sıra, önceki kısımdaki sıradır: önce 6 çıkarın, sonra 3'e bölün. Böylece bölünecek yalnızca bir terim kalır.

::: check chk:und-balance
1. $6x + 4 = 40$ denklemini çözün ve adımları sütun hâlinde yazın.
2. $x + 12 = 5$ ve $-3x = 21$ denklemlerini çözün.
3. $2x + 3 = 6$ denklemini çözün. Cevabı kesir olarak verin.
4. Bir öğrenci önce $4x + 8 = 20$, sonra $x + 8 = 5$ yazıyor. Nerede hata yapıldı? Denklemi çözün.
:::
