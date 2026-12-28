---
title: "Korelasyon katsayısı"
source: content/S22-statistics/06-correlation/02-crr-coefficient.md
source_hash: "9dd57083"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğrusal bir ilişkinin hem yönünü hem de gücünü gösteren tek bir sayı istiyoruz. Bu sayı $x$ ile $y$'nin birimlerine bağlı olmamalı, çizime de bağlı olmamalı. Bölüm 5 bize birimsiz bir araç verdi: z puanı.

## z puanlarının çarpımları

@fig:crr-quadrants içindeki gibi, $\bar{x}$ noktasından geçen bir düşey doğru ve $\bar{y}$ noktasından geçen bir yatay doğru çizin. Bu doğrular $(\bar{x}, \bar{y})$ ortalamalar noktasında kesişir ve grafiği dört parçaya böler.

::: figure fig:crr-quadrants {fig=s22-crr-quadrants width=0.6}
İçecek verileri ve ortalamalar noktasından geçen $x = \bar{x}$ ile $y = \bar{y}$ doğruları. $+$ ile işaretli parçalarda iki z puanı da aynı işaretlidir ve çarpımları pozitiftir. Burada 12 noktanın 10'u bu parçalardadır.
:::

$z_{x,i}$, $x_i$ değerinin $x$ değerleri listesindeki z puanı olsun. $z_{y,i}$ ise $y_i$ değerinin $y$ değerleri listesindeki z puanı olsun. Sağ üst parçadaki bir noktanın iki z puanı da pozitiftir. Sol alt parçadaki bir noktanın iki z puanı da negatiftir. Her iki durumda $z_{x,i} z_{y,i}$ çarpımı pozitiftir. Diğer iki parçada z puanlarının işaretleri zıttır ve çarpım negatiftir.

İlişki pozitif olduğunda noktaların çoğu sağ üst ve sol alt parçalarda bulunur ve çarpımların çoğu pozitiftir. İlişki negatif olduğunda çarpımların çoğu negatiftir. İlişki olmadığında noktalar dört parçaya dağılır ve pozitif çarpımlarla negatif çarpımlar birbirini götürür. Demek ki çarpımların ortalaması ilişkiyi ölçer.

::: definition def:crr-r (Korelasyon katsayısı)
$(x_1, y_1), \dots, (x_n, y_n)$, $\sigma_x > 0$ ve $\sigma_y > 0$ olan değer çiftleri olsun. Bu çiftlerin **korelasyon katsayısı**, z puanlarının çarpımlarının ortalamasıdır:
$$ r = \frac{1}{n} \sum_{i=1}^{n} z_{x,i} \, z_{y,i} = \frac{1}{n} \sum_{i=1}^{n} \frac{x_i - \bar{x}}{\sigma_x} \cdot \frac{y_i - \bar{y}}{\sigma_y} . $$
:::

Kısaca çoğu zaman “korelasyon” deriz. Bir z puanının birimi yoktur, bu yüzden $r$'nin de birimi yoktur. Bütün $x$ değerleri eşit olduğunda $\sigma_x = 0$ olur ve çiftlerin korelasyon katsayısı yoktur. Bu durumda bütün noktalar düşey bir doğru üzerindedir ve $x$ bize $y$ hakkında hiçbir şey söyleyemez.

Ortalamalar noktasından iki yönde de uzak olan bir nokta büyük bir çarpım verir. İki doğrudan birine yakın olan bir nokta, öbür koordinatı ne olursa olsun 0'a yakın bir çarpım verir. Bu yüzden iki yönde de uzakta kalan noktaların katkısı en büyüktür.

## Küçük bir örnek

::: example ex:crr-study (Çalışma saatleri ve puanlar)
Beş öğrenci bir sınav için çalıştıkları saatleri ve aldıkları puanları veriyor. Bu sayılar gerçek değildir, örnek için seçilmiştir. $r$ değerini bulun.

| Öğrenci | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Saat $x$ | 1 | 2 | 3 | 4 | 5 |
| Puan $y$ | 50 | 55 | 65 | 60 | 70 |

Ortalamalar $\bar{x} = 3$ ve $\bar{y} = 300 / 5 = 60$'tır. $x$'in sapmaları $-2, -1, 0, 1, 2$'dir ve kareleri toplamı 10'dur, bu yüzden $\sigma_x = \sqrt{10 / 5} = \sqrt{2}$. $y$'nin sapmaları $-10, -5, 5, 0, 10$'dur ve kareleri toplamı 250'dir, bu yüzden $\sigma_y = \sqrt{250 / 5} = 5\sqrt{2}$.

$x$'in z puanları $\frac{-2}{\sqrt{2}}, \frac{-1}{\sqrt{2}}, 0, \frac{1}{\sqrt{2}}, \frac{2}{\sqrt{2}}$'dir. $y$'nin z puanları sapmaların $5\sqrt{2}$'ye bölünmesiyle bulunur: $\frac{-2}{\sqrt{2}}, \frac{-1}{\sqrt{2}}, \frac{1}{\sqrt{2}}, 0, \frac{2}{\sqrt{2}}$. Çarpımlar $2, \frac{1}{2}, 0, 0, 2$'dir ve toplamları 4.5'tir. Böylece $r$ şudur:
$$ r = \frac{4.5}{5} = 0.9 . $$
Daha çok çalışan öğrenciler daha yüksek puan alma eğilimindedir ve beş nokta yükselen bir doğruya yakındır.
:::

@fig:crr-opening içindeki 12 gün için aynı işlem $\bar{x} = 28.5$ derece, $\sigma_x = 3.73$ derece, $\bar{y} = 139.3$ içecek ve $\sigma_y = 28.0$ içecek verir. 12 çarpımın ortalaması $r = 0.966$'dır.

## Elle hesap için bir formül

Tanım her z puanını ister. Hesap makinesiyle çalışırken ikinci bir formül çoğu zaman daha kısadır. Bu formül yalnızca $x_i$, $y_i$ ve $x_i y_i$ toplamlarını kullanır.

::: proposition prop:crr-formula (r için ikinci bir formül)
$\sigma_x > 0$ ve $\sigma_y > 0$ olan çiftler için şu eşitlik geçerlidir:
$$ r = \frac{\frac{1}{n} \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y})}{\sigma_x \sigma_y} = \frac{\frac{1}{n} \sum_{i=1}^{n} x_i y_i - \bar{x}\bar{y}}{\sigma_x \sigma_y} . $$
:::

::: proof
Birinci biçim, tanımdan @prop:sig-factor gereğince çıkar: $\frac{1}{\sigma_x \sigma_y}$ çarpanı toplamın her teriminde aynıdır, bu yüzden toplamın dışına çıkar.

İkinci biçim için her terimi açın: $(x_i - \bar{x})(y_i - \bar{y}) = x_i y_i - \bar{x} y_i - \bar{y} x_i + \bar{x}\bar{y}$. @prop:sig-add, @prop:sig-factor ve @prop:sig-constant gereğince şu eşitlik geçerlidir:
$$ \sum_{i=1}^{n} (x_i - \bar{x})(y_i - \bar{y}) = \sum_{i=1}^{n} x_i y_i - \bar{x} \sum_{i=1}^{n} y_i - \bar{y} \sum_{i=1}^{n} x_i + n\bar{x}\bar{y} . $$
$y_i$'lerin ve $x_i$'lerin toplamları $n\bar{y}$ ve $n\bar{x}$'tir. Böylece sağ taraf $\sum x_i y_i - n\bar{x}\bar{y} - n\bar{x}\bar{y} + n\bar{x}\bar{y} = \sum x_i y_i - n\bar{x}\bar{y}$ olur. $n$'ye bölün.
:::

::: example ex:crr-study-again (Çalışma verileri yeniden)
@ex:crr-study örneğinde $x_i y_i$ çarpımları 50, 110, 195, 240 ve 350'dir ve toplamları 945'tir. Böylece $\frac{1}{n} \sum x_i y_i = 189$ ve $\bar{x}\bar{y} = 3 \cdot 60 = 180$ olur. Ayrıca $\sigma_x \sigma_y = \sqrt{2} \cdot 5\sqrt{2} = 10$'dur. @prop:crr-formula gereğince $r = \frac{189 - 180}{10} = 0.9$ bulunur; sonuç öncekiyle aynıdır.
:::

::: pitfall pit:crr-rounding (İkinci formülde yuvarlama)
İkinci formülde $\frac{1}{n} \sum x_i y_i$ ve $\bar{x}\bar{y}$ sayıları çoğu zaman büyüktür ve birbirine yakındır. Bunları önce yuvarlarsanız farkları rakamlarının çoğunu kaybedebilir. Sonuna kadar bütün rakamları tutun ya da sapmalarla birinci biçimi kullanın.
:::

::: remark rem:crr-other-divisor
Birçok kitap ve hesap makinesi, standart sapmalar ve çarpımların toplamı için $n - 1$ bölenini kullanır. Bu iki değişiklik bölümde birbirini götürür, bu yüzden aynı $r$ değerini verirler.
:::

::: check chk:crr-coefficient
$(1, 4)$, $(3, 2)$, $(5, 3)$, $(7, 1)$ çiftlerinin korelasyon katsayısını bulun.
:::
