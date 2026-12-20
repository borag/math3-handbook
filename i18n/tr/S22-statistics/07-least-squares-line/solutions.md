---
title: Çözümler
source: content/S22-statistics/07-least-squares-line/solutions.md
source_hash: "5a59b935"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lsl-residuals
Tahmin edilen değerler 1, 2, 3, 4'tür, bu yüzden artıklar $0, 1, -1, 2$ ve artık kareler toplamı $0 + 1 + 1 + 4 = 6$'dır. En iyi yatay doğru $y = \bar{y} = 3$'tür. Artıkları $-2, 0, -1, 3$'tür ve kareleri toplamı $4 + 0 + 1 + 9 = 14$'tür.
:::

::: answer chk:lsl-line
Eğim $b = 0.5 \cdot \frac{10}{8} = 0.625$ kg/cm'dir ve $a = 65 - 0.625 \cdot 170 = -41.25$'tir. Doğru $\hat{y} = -41.25 + 0.625x$'tir. 180 cm için $-41.25 + 112.5 = 71.25$ kg tahmin eder.
:::

::: answer chk:lsl-regression
(a) z puanı 2'dir, bu yüzden tahmin edilen z puanı $0.5 \cdot 2 = 1$'dir, yani 70 puan. (b) z puanı $-1.5$'tir, tahmin edilen z puanı $-0.75$'tir, yani 52.5 puan. (c) @prop:crr-swap ve ikinci doğru gereğince tahmin edilen ilk puan da 70'tir, 80 değil.
:::

::: answer chk:lsl-fit
(a) $r^2 = 0.64$, yani %64. (b) $\sigma_e = 15\sqrt{1 - 0.64} = 15 \cdot 0.6 = 9$. (c) Doğrunun ıskalamaları $x$ ile birlikte büyür. Büyük $x$ için yapılan tahminler, tek sayı olan $\sigma_e$'nin gösterdiğinden daha az güvenilirdir.
:::

::: answer chk:lsl-predict
(a) $-67.2 + 7.25 \cdot 26 = 121.3$, yaklaşık 121 içecek. (b) Hayır: 15 derece, verinin 22 ile 35 arasındaki aralığının dışındadır, bu yüzden bir ekstrapolasyondur. (c) Sıcaklığı içecek sayısından tahmin etmek için kullanılan doğru; içecek doğrusunun $x$ için çözülmüş hâli değil.
:::

## Alıştırmalar

::: solution exr:lsl-from-summary
$b = -0.6 \cdot \frac{6}{4} = -0.9$ ve $a = 50 - (-0.9) \cdot 20 = 68$. Doğru $\hat{y} = 68 - 0.9x$'tir ve $x = 25$ için $68 - 22.5 = 45.5$ tahmin eder.
:::

::: solution exr:lsl-residuals-small
Tahmin edilen değerler 2.5, 4, 5.5, 7'dir. Artıklar $0.5, 1, -1.5, 1$'dir ve artık kareler toplamı $0.25 + 1 + 2.25 + 1 = 4.5$'tir.
:::

::: solution exr:lsl-z
(a) $0.7 \cdot (-1.5) = -1.05$. (b) $0.7 \cdot 2 = 1.4$. (c) 0: $x$'in ortalamasındaki bir nokta için $y$'nin ortalaması tahmin edilir.
:::

::: solution exr:lsl-share
(a) $r^2 = 0.09$ ve $\sqrt{0.91} = 0.95$. (b) $r^2 = 0.81$ ve $\sqrt{0.19} = 0.44$. (c) $r^2 = 0.49$ ve $\sqrt{0.51} = 0.71$. $r$'nin işaretinin bir rolü yoktur.
:::

::: solution exr:lsl-extrapolate
(b) ve (d) ekstrapolasyondur: 0 ile 12 ay arasındaki aralığın dışında kalırlar. (a) ve (c) bu aralığın içindedir.
:::

::: solution exr:lsl-pattern
(a) Doğrusal biçim uygundur. (b) İlişki eğriseldir; bir eğri, bir doğrudan daha iyi uyar. (c) Doğru çevresindeki yayılım $x$ ile birlikte büyür, bu yüzden büyük $x$ için yapılan tahminler daha az güvenilirdir.
:::

::: solution exr:lsl-four-points
Ortalamalar $\bar{x} = 2.5$ ve $\bar{y} = 5$'tir. Sapmalar $-1.5, -0.5, 0.5, 1.5$ ve $-2, 0, -1, 3$'tür. Çarpımların toplamı $3 + 0 - 0.5 + 4.5 = 7$'dir ve $x$ sapmalarının kareleri toplamı 5'tir. Bu yüzden $b = \frac{7}{5} = 1.4$ ve $a = 5 - 1.4 \cdot 2.5 = 1.5$. Doğru $y = 1.5 + 1.4x$'tir. Artıkları $0.1, 0.7, -1.7, 0.9$'dur ve kareleri toplamı $0.01 + 0.49 + 2.89 + 0.81 = 4.2 < 4.5$'tir.
:::

::: solution exr:lsl-five
@exr:crr-five alıştırmasının çözümünden $\sum (x_i - \bar{x})(y_i - \bar{y}) = -34$ ve $\sum (x_i - \bar{x})^2 = 40$'tır. Bu yüzden $b = -0.85$ ve $a = 6 + 0.85 \cdot 6 = 11.1$. Doğru $y = 11.1 - 0.85x$'tir. Artıklar $-0.4, -0.7, 2, -0.3, -0.6$'dır. Toplamları 0'dır ve artık kareler toplamı $0.16 + 0.49 + 4 + 0.09 + 0.36 = 5.1$'dir. Ayrıca $r^2 = 0.922^2 = 0.85$ ve $n\sigma_y^2 (1 - r^2) = 34 \cdot 0.15 = 5.1$'dir. Toplam $\sum (x_i - \bar{x}) e_i = 1.6 + 1.4 + 0 - 0.6 - 2.4 = 0$'dır.
:::

::: solution exr:lsl-check-data
Burada $\sigma_x = \sqrt{5}$ ve $\sigma_y = \frac{\sqrt{5}}{2}$'dir, bu yüzden $b = -0.8 \cdot \frac{1}{2} = -0.4$ ve $a = 2.5 + 0.4 \cdot 4 = 4.1$. Doğru $y = 4.1 - 0.4x$'tir.
:::

::: solution exr:lsl-fahrenheit
$t = 1.8x + 32$ eşitliğinden $x = \frac{t - 32}{1.8}$ bulunur. Böylece $y = a + \frac{b}{1.8}(t - 32) = \left(a - \frac{32b}{1.8}\right) + \frac{b}{1.8} t$. Eğim Fahrenheit derecesi başına $\frac{7.2455}{1.8} = 4.03$ içecektir ve kesişim $-67.16 - 128.81 = -195.97$'dir.
:::

::: solution exr:lsl-study-back
Eğim $r \frac{\sigma_x}{\sigma_y} = 0.9 \cdot \frac{\sqrt{2}}{5\sqrt{2}} = 0.18$'dir. Doğru $\hat{x} = 3 + 0.18(y - 60)$'tır. 70 puan için $3 + 1.8 = 4.8$ saat tahmin eder. $70 = 46.5 + 4.5x$ denklemini çözmek $x = 5.22$ verir; bu, ortalama olan 3'ten daha uzaktır.
:::

::: solution exr:lsl-slope-sums
@thm:lsl-line ve @prop:crr-formula gereğince $b = r \frac{\sigma_y}{\sigma_x} = \frac{\frac{1}{n}\sum x_i y_i - \bar{x}\bar{y}}{\sigma_x \sigma_y} \cdot \frac{\sigma_y}{\sigma_x}$'dir; bu, formülün kendisidir. Dört nokta için $\sum x_i y_i = 3 + 10 + 12 + 32 = 57$'dir, bu yüzden $b = \frac{14.25 - 12.5}{1.25} = 1.4$.
:::

::: solution exr:lsl-add-trend
@exr:lsl-slope-sums gereğince yeni eğim $\frac{\frac{1}{n} \sum x_i (y_i + k x_i) - \bar{x}(\bar{y} + k\bar{x})}{\sigma_x^2}$'dir. Pay $\left(\frac{1}{n} \sum x_i y_i - \bar{x}\bar{y}\right) + k\left(\frac{1}{n}\sum x_i^2 - \bar{x}^2\right)$'dir. İkinci parantez, $y = x$ alınarak @prop:crr-formula ve @prop:crr-swap ile ya da doğrudan $\sigma_x^2$'dir. Bu yüzden yeni eğim $b + k$'dir.
:::

::: solution exr:lsl-product
$b_1 = r \frac{\sigma_y}{\sigma_x}$ ve $b_2 = r \frac{\sigma_x}{\sigma_y}$'dir, bu yüzden $b_1 b_2 = r^2$.
:::

::: solution exr:lsl-tests-80
Doğruyla: $23.3 + 0.614 \cdot 80 = 72.4$. z puanlarıyla: $z_x = \frac{80 - 59.7}{9.76} = 2.08$, bu yüzden tahmin edilen z puanı $0.605 \cdot 2.08 = 1.26$'dır ve puan $59.95 + 1.26 \cdot 9.91 = 72.4$'tür.
:::

::: hint exr:lsl-median
$c \le 1$, $1 \le c \le 2$, $2 \le c \le 10$ ve $c \ge 10$ aralıklarına ayırın. Her birinde $T$, $c$'nin doğrusal bir fonksiyonudur: örneğin $1 \le c \le 2$ için $T(c) = 11 - c$ ve $2 \le c \le 10$ için $T(c) = c + 7$. Bu yüzden $T$ 2'ye kadar azalır ve ondan sonra artar. $T(2) = 9$'dur, oysa $\frac{13}{3}$ ortalaması $T = \frac{34}{3} = 11.3$ verir.
:::

::: hint exr:lsl-origin
Toplam $\sum (y_i - b x_i)^2 = b^2 \sum x_i^2 - 2b \sum x_i y_i + \sum y_i^2$'dir; baş katsayısı pozitif olan, $b$'ye göre ikinci dereceden bir ifadedir. Tam kareye tamamlayın ya da @thm:mm-quadratic-extreme kullanın. Beş öğrenci için $b = \frac{945}{55} = 17.2$'dir.
:::

::: hint exr:lsl-orthogonal
$\hat{y}_i = \bar{y} + b(x_i - \bar{x})$ yazın. O zaman $\sum \hat{y}_i e_i = \bar{y} \sum e_i + b \sum (x_i - \bar{x}) e_i$. İki toplam da @thm:lsl-residuals gereğince 0'dır.
:::

::: hint exr:lsl-mean-point
@thm:lsl-line teoreminin ispatı gereğince $Q(b) - Q(b^*) = n\sigma_x^2 (b - b^*)^2$'dir. @fig:lsl-slope içinde $n\sigma_x^2 = 10$ ve $b^* = 4.5$'tir, bu yüzden eğimi 2 olan doğrunun artık kareler toplamı $47.5 + 10 \cdot 6.25 = 110$'dur.
:::

::: hint exr:lsl-galton
Eğim, çocukların standart sapmasının anne baba ortalamasının standart sapmasına oranının $r$ katıdır: $\frac{2}{3} = r \cdot \frac{\sigma}{\sigma / \sqrt{2}} = r\sqrt{2}$. Bu yüzden $r = \frac{2}{3\sqrt{2}} = 0.47$. Yayılım için @prop:lsl-split önermesini kullanın: tahminlerin varyansı $r^2 \sigma^2$'dir ve artıklar $(1 - r^2)\sigma^2$ varyansını ekler.
:::
