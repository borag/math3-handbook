---
title: İki nokta
source: content/S14-linear-functions/04-two-points/02-tpt-two-points.md
source_hash: "aed49ea7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki noktadan bir cetvelle tek bir doğru çizebiliriz ve yalnızca bir tane. Demek ki iki nokta, bir doğru hakkında her şeyi söyler. Peki iki noktadan doğrunun denklemine nasıl ulaşırız? Aynı doğrunun başka iki noktasını alırsak aynı denklemi bulur muyuz? Bu kısımda iki soruyu da cevaplıyoruz. İkinci sorunun cevabı “evet” ve bunu cebirle ispatlıyoruz.

## Önce eğim, sonra denklem

$(1, 2)$ ve $(3, 8)$ noktalarını alın. Bu noktalardan geçen ve düşey olmayan bir doğrunun denklemi $y = mx + b$ biçimindedir. Önce $m$'yi, sonra $b$'yi buluruz.

::: example ex:tpt-two (İki noktadan geçen doğru)
$(1, 2)$ ve $(3, 8)$ noktalarından geçen doğrunun denklemini yazın. @fig:tpt-two-points içinde doğru görülüyor.

Adım 1. Birinci noktadan ikinciye eğimi bulun: $m = \frac{8 - 2}{3 - 1} = \frac{6}{2} = 3$.

Adım 2. Bir noktayı ve eğimi nokta-eğim biçiminde kullanın: $y - 2 = 3(x - 1)$.

Adım 3. Açın ve $y$'yi yalnız bırakın: $y - 2 = 3x - 3$, yani $y = 3x - 1$.

Adım 4. Diğer noktayla kontrol edin: $3 \times 3 - 1 = 9 - 1 = 8$. $(3, 8)$ noktası doğrunun üzerindedir.
:::

::: figure fig:tpt-two-points {fig=s14-tpt-two-points width=0.55}
$(1, 2)$ ve $(3, 8)$ noktalarından geçen doğru. Yatay değişim 2, düşey değişim 6'dır, bu yüzden eğim 3'tür. Doğru düşey ekseni $-1$'de keser ve denklemi $y = 3x - 1$'dir.
:::

Adım 2'de $(3, 8)$ noktasını da kullanabilirdik: $y - 8 = 3(x - 3)$, yani $y = 3x - 9 + 8 = 3x - 1$. Cevap aynıdır. Adım 4'te Adım 2'de kullanmadığımız noktayı kontrol ettik. Bu kontrol az emek ister ve işaret hatalarının çoğunu bulur.

Nokta-eğim biçimi yerine $b$'yi doğrudan da bulabiliriz. Bir noktayı $y = 3x + b$ içine koyun: $2 = 3 \times 1 + b$, yani $b = -1$. Bu, aynı işin başka bir sırayla yapılmasıdır.

## Teorem

Şimdi aynı işi harflerle yapalım. Bu, yöntemin her zaman işe yaradığını ve tek bir cevap verdiğini gösterir.

::: theorem thm:tpt-two-points (İki noktadan geçen doğru)
$P = (x_1, y_1)$ ve $Q = (x_2, y_2)$, $x_1 \neq x_2$ olan iki nokta olsun. Grafiği her iki noktadan geçen $y = mx + b$ denklemi tam olarak bir tanedir. Bu denklemin sayıları şunlardır:
$$m = \frac{y_2 - y_1}{x_2 - x_1} \quad \text{ve} \quad b = y_1 - m x_1.$$
Grafiği $P$ ve $Q$ noktalarından geçen doğrudur.
:::

::: proof
Önce böyle en çok bir denklem olduğunu gösterelim. $y = mx + b$ denkleminin grafiğinin $P$ ve $Q$ noktalarından geçtiğini varsayın. O zaman
$$y_1 = m x_1 + b \quad \text{ve} \quad y_2 = m x_2 + b.$$
İkinci denklemden birinciyi çıkarırız. $b$ sayısı yok olur:
$$y_2 - y_1 = m x_2 - m x_1 = m(x_2 - x_1).$$
$x_2 - x_1 \neq 0$ olduğu için buna bölebiliriz: $m = \frac{y_2 - y_1}{x_2 - x_1}$. Sonra birinci denklem $b = y_1 - m x_1$ verir. Demek ki $m$ ve $b$ yalnızca bu iki sayı olabilir.

Şimdi bu sayıların işe yaradığını gösterelim. $m$ ve $b$ teoremdeki iki sayı olsun. O zaman $m x_1 + b = m x_1 + y_1 - m x_1 = y_1$, yani $P$ grafiğin üzerindedir. Ayrıca
$$m x_2 + b = m x_2 + y_1 - m x_1 = y_1 + m(x_2 - x_1) = y_1 + (y_2 - y_1) = y_2,$$
yani $Q$ da grafiğin üzerindedir.

Son olarak, Bölüm 2'ye göre $y = mx + b$ denkleminin grafiği bir doğrudur. Bu doğru $P$ ve $Q$ noktalarından geçer, yani $P$ ve $Q$ noktalarından geçen doğrudur.
:::

Teoremdeki $m$ sayısı, Bölüm 2'de tanımlandığı gibi $P$'den $Q$'ya eğimdir.

## Herhangi iki nokta aynı denklemi verir

Bir doğrunun birçok noktası vardır. Aynı doğrunun başka iki noktasını alırsak adımlar aynı denklemi verir.

::: proposition prop:tpt-any-two (İki noktanın seçimi önemli değildir)
$L$ düşey olmayan bir doğru, $R$ ve $S$ de $L$'nin iki farklı noktası olsun. @thm:tpt-two-points ile verilen yöntem, $R$ ve $S$ ile kullanıldığında, $R$ ve $S$ noktalarını nasıl seçersek seçelim, $L$ doğrusunun Bölüm 3'teki $y = mx + b$ denklemini verir.
:::

::: proof
Bölüm 3'ün teoremine göre $L$, tek bir $y = mx + b$ denkleminin grafiğidir. $L$ düşey olmadığı için $R$ ve $S$ noktalarının birinci koordinatları farklıdır. İki nokta da $L$ üzerindedir, bu yüzden $y = mx + b$ grafiği ikisinden de geçer. @thm:tpt-two-points gereği bu özelliği taşıyan yalnızca bir denklem vardır. Demek ki yöntem, $R$ ve $S$ ile kullanıldığında $y = mx + b$ verir.
:::

Bu yüzden iki noktadan geçen doğrunun tek bir denklemi olduğunu söyleyebiliriz. Doğrunun farklı noktalarını seçen iki öğrenci aynı cevabı bulur.

## Kesirli ikinci bir örnek

::: example ex:tpt-fractions (Negatif sayılar ve kesirler)
$(-4, 5)$ ve $(2, 1)$ noktalarından geçen doğrunun denklemini yazın.

Adım 1. Eğim $m = \frac{1 - 5}{2 - (-4)} = \frac{-4}{6} = -\tfrac{2}{3}$'dir.

Adım 2. $(2, 1)$ noktasını kullanın: $y - 1 = -\tfrac{2}{3}(x - 2)$.

Adım 3. Açın: $y - 1 = -\tfrac{2}{3}x + \tfrac{4}{3}$, yani $y = -\tfrac{2}{3}x + \tfrac{7}{3}$.

Adım 4. $(-4, 5)$ ile kontrol edin: $(-\tfrac{2}{3}) \times (-4) + \tfrac{7}{3} = \tfrac{8}{3} + \tfrac{7}{3} = \tfrac{15}{3} = 5$.
:::

## Alt alta duran iki nokta

İki noktanın birinci koordinatı aynıysa ne olur? O zaman yatay değişim 0'dır ve eğim tanımsızdır. @fig:tpt-vertical bu durumu solda gösteriyor.

::: proposition prop:tpt-vertical (Alt alta duran iki nokta)
$P = (k, y_1)$ ve $Q = (k, y_2)$ birinci koordinatları aynı, $k$ olan iki farklı nokta olsun. O zaman $P$ ve $Q$ noktalarından geçen doğru, düşey $x = k$ doğrusudur. Grafiğinde her iki nokta da bulunan bir $y = mx + b$ denklemi yoktur.
:::

::: proof
İki nokta farklıdır ve birinci koordinatları aynıdır, bu yüzden $y_1 \neq y_2$. Her iki nokta da $x = k$ denklemini sağlar ve Bölüm 3'e göre $x = k$ grafiği bir doğrudur. Demek ki bu, $P$ ve $Q$ noktalarından geçen doğrudur.

$y = mx + b$ grafiğinin her iki noktadan geçtiğini varsayın. O zaman $y_1 = mk + b$ ve $y_2 = mk + b$, yani $y_1 = y_2$. Bu yanlıştır. Demek ki böyle bir denklem yoktur.
:::

::: figure fig:tpt-vertical {fig=s14-tpt-vertical width=0.8}
Solda: $(3, -1)$ ve $(3, 4)$ noktalarının birinci koordinatı aynıdır. Bunlardan geçen doğru düşey $x = 3$ doğrusudur ve eğimi tanımsızdır. Sağda: $(-2, 3)$ ve $(4, 3)$ noktalarının ikinci koordinatı aynıdır. Bunlardan geçen doğru yatay $y = 3$ doğrusudur ve eğimi 0'dır.
:::

Diğer özel durum @fig:tpt-vertical içindeki resmin sağındadır. İkinci koordinatları aynı olan $(-2, 3)$ ve $(4, 3)$ gibi iki nokta, $\frac{3 - 3}{4 - (-2)} = 0$ eğimini verir. @thm:tpt-two-points yöntemi her zamanki gibi işler: $b = 3 - 0 \times (-2) = 3$ ve doğru $y = 3$'tür.

::: example ex:tpt-same-point (Örnek olmayan bir durum)
“İki nokta” olarak verilen $(2, 5)$ ve $(2, 5)$ aslında tek bir noktadır. Yöntem işlemez: yatay ve düşey değişimin ikisi de 0'dır ve $\frac{0}{0}$ bir sayı değildir. Tek bir doğru da yoktur: $(2, 5)$ noktasından geçen her doğru her iki “noktadan” geçer. Bir doğruyu belirlemek için iki farklı nokta gerekir.
:::

::: pitfall pit:tpt-order (Eğimde karışık sıra)
Canan, $(1, 2)$ ve $(3, 8)$ noktalarından geçen doğrunun eğimini $\frac{8 - 2}{1 - 3} = -3$ diye hesaplıyor. Düşey değişimi birinci noktadan ikinciye, yatay değişimi ise ikinci noktadan birinciye almış. Cevabın işareti yanlış. İki farkı da aynı sırayla alın: $\frac{8 - 2}{3 - 1}$ ya da $\frac{2 - 8}{1 - 3}$. İkisi de 3 verir. Resme bakmak da yardım eder: doğru sağa doğru yükseliyor, bu yüzden eğimi pozitif olmalı.
:::

::: check chk:tpt-two-points
1. $(2, 3)$ ve $(5, 9)$ noktalarından geçen doğrunun denklemini yazın.
2. $(-1, 4)$ ve $(3, -2)$ noktalarından geçen doğrunun denklemini yazın.
3. $(-5, 2)$ ve $(-5, 7)$ noktalarından geçen doğrunun ve $(-5, 2)$ ile $(1, 2)$ noktalarından geçen doğrunun denklemlerini yazın.
4. Bao, $(0, 1)$ ve $(4, 3)$ noktalarından geçen doğruyu, Thu ise $(2, 2)$ ve $(6, 4)$ noktalarından geçen doğruyu buluyor. Thu aynı doğruyu bulduklarını söylüyor. Haklı mı?
:::
