---
title: "r'nin özellikleri"
source: content/S22-statistics/06-correlation/03-crr-properties.md
source_hash: "e1b1ca96"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki örneklerde $r = 0.9$ ve $r = 0.966$ çıktı, ikisi de 1'den küçüktü. Şimdi $r$'nin her zaman $-1$ ile 1 arasında kaldığını ve uç değerlerin bir doğru üzerindeki noktalara ait olduğunu ispatlayacağız. Sonra $r$'nin birimlere bağlı olmadığını göstereceğiz.

## r'nin değer aralığı

::: theorem thm:crr-range (r, -1 ile 1 arasındadır)
$\sigma_x > 0$ ve $\sigma_y > 0$ olan çiftler için şu eşitsizlik geçerlidir:
$$ -1 \le r \le 1 . $$
:::

::: proof
$u_i = z_{x,i}$ ve $v_i = z_{y,i}$ yazalım. @prop:zsc-mean-sd gereğince, her z puanı listesinin ortalaması 0, standart sapması 1'dir. Bu yüzden karelerinin ortalaması 1'dir:
$$ \sum_{i=1}^{n} u_i^2 = n , \qquad \sum_{i=1}^{n} v_i^2 = n . $$
$r$'nin tanımına göre $\sum u_i v_i = nr$ olur.

Kareler toplamı hiçbir zaman negatif olmaz. Kareleri açalım ve @prop:sig-add ile @prop:sig-factor kullanalım:
$$ 0 \le \sum_{i=1}^{n} (u_i + v_i)^2 = \sum u_i^2 + 2\sum u_i v_i + \sum v_i^2 = n + 2nr + n = 2n(1 + r) . $$
Buradan $1 + r \ge 0$ yani $r \ge -1$ bulunur. Aynı biçimde şu eşitsizlik geçerlidir:
$$ 0 \le \sum_{i=1}^{n} (u_i - v_i)^2 = n - 2nr + n = 2n(1 - r) , $$
bu yüzden $r \le 1$ olur.
:::

İspat, iki sınırdan fazlasını verir. z puanlarının fark karelerinin ortalaması $\frac{1}{n} \sum (u_i - v_i)^2 = 2(1 - r)$ olur. $r$, 1'e yakın olduğunda her noktanın iki z puanı birbirine yakındır. $r$, $-1$'e yakın olduğunda $u_i + v_i$ toplamları 0'a yakındır.

## Uç değerler: bir doğru üzerindeki noktalar

::: theorem thm:crr-line (Ancak ve ancak noktalar bir doğru üzerindeyse r = 1 ya da r = -1 olur)
Çiftler için $\sigma_x > 0$ ve $\sigma_y > 0$ olsun.

1. Ancak ve ancak bütün noktalar eğimi pozitif tek bir doğru üzerindeyse $r = 1$ olur.
2. Ancak ve ancak bütün noktalar eğimi negatif tek bir doğru üzerindeyse $r = -1$ olur.
:::

::: proof
1. $r = 1$ olsun. @thm:crr-range teoreminin ispatı gereğince $\sum (u_i - v_i)^2 = 2n(1 - r) = 0$ olur. Kareler toplamı ancak her kare 0 olduğunda 0'dır, bu yüzden her $i$ için $v_i = u_i$ olur. Yani şu eşitlikler geçerlidir:
$$ \frac{y_i - \bar{y}}{\sigma_y} = \frac{x_i - \bar{x}}{\sigma_x} , \qquad y_i = \bar{y} + \frac{\sigma_y}{\sigma_x} (x_i - \bar{x}) . $$
Böylece her $(x_i, y_i)$ noktası, pozitif eğimi $\frac{\sigma_y}{\sigma_x}$ olan $y = \bar{y} + \frac{\sigma_y}{\sigma_x}(x - \bar{x})$ doğrusu üzerindedir.

Şimdi her noktanın $a > 0$ olmak üzere $y = ax + b$ doğrusu üzerinde olduğunu varsayalım. O zaman her $i$ için $y_i = a x_i + b$ olur. @prop:zsc-change gereğince $y_i$ değerinin z puanı $x_i$ değerininkine eşittir, yani $v_i = u_i$ olur. Sonra @prop:zsc-mean-sd gereğince $r = \frac{1}{n} \sum u_i^2 = 1$ bulunur.

2. $\sum (u_i + v_i)^2 = 2n(1 + r)$ ile aynı ispat, $v_i = -u_i$ ve $y = \bar{y} - \frac{\sigma_y}{\sigma_x}(x - \bar{x})$ doğrusunu verir. Tersine, $a < 0$ olan bir doğru @prop:zsc-change gereğince $v_i = -u_i$ verir ve sonra $r = -1$ olur.
:::

Yatay bir doğru üzerindeki noktalarda $\sigma_y = 0$ olur, bu yüzden bunların hiçbir $r$ değeri yoktur. Uçların arasında, $r$'nin 1'e ya da $-1$'e yakın olması, noktaların @fig:crr-strength içindeki (d) paneli gibi bir doğruya yakın durduğunu söyler.

::: pitfall pit:crr-percent (r, noktaların yüzdesi değildir)
$r = 0.5$ değeri, noktaların yarısının bir doğru üzerinde olduğu anlamına gelmez. İlişkinin $r = 1$ olan ilişkinin “yarısı kadar güçlü” olduğu anlamına da gelmez. @fig:crr-strength içindeki panelleri karşılaştırın: $r = 0.5$ olan bulut geniştir, $r = 0.95$ olan bulut dardır. Bölüm 7, $r^2$ üzerinden $r$'yi daha iyi okumanın bir yolunu verir.
:::

## Birimlerin değişmesi

Başka bir ülkedeki bir dükkân sıcaklığı Fahrenheit derece cinsinden, satışları da yüz içeceklik birimlerle kaydedebilir. Grafik yeni ölçekler alır ama noktalar birbirine göre yerlerini korur. Korelasyonun değişmemesi gerekir ve değişmez.

::: proposition prop:crr-units (Birim değişimlerinden sonra r)
$a \ne 0$, $b$, $c \ne 0$ ve $d$ birer sayı olsun ve $x_i' = a x_i + b$, $y_i' = c y_i + d$ olsun. $a$ ve $c$ aynı işaretliyse yeni $(x_i', y_i')$ çiftlerinin korelasyon katsayısı, eski çiftlerinki gibi $r$'dir. $a$ ve $c$ zıt işaretliyse yeni korelasyon katsayısı $-r$ olur.
:::

::: proof
@prop:zsc-change gereğince $x_i'$ değerinin z puanı $\frac{a}{|a|} z_{x,i}$, $y_i'$ değerinin z puanı $\frac{c}{|c|} z_{y,i}$ olur. z puanlarının her çarpımı $\frac{a}{|a|} \cdot \frac{c}{|c|}$ çarpanını alır. Bu çarpan, $a$ ve $c$ aynı işaretliyse 1, değilse $-1$'dir. @prop:sig-factor gereğince çarpımların ortalaması da aynı çarpanı alır.
:::

::: example ex:crr-units (Başka birimlerle içecekler)
Fahrenheit derece cinsinden $x' = 1.8x + 32$ olur. Yüz içeceklik birimlerle $y' = \frac{1}{100} y$ olur. İki çarpan da pozitiftir, bu yüzden 12 günün $r$ değeri yine $0.966$ kalır. Bunun yerine 40'ın altındaki dereceleri sayarsak, yani $x' = 40 - x$ alırsak çarpan $-1$ olur ve $r$, $-0.966$ olur.
:::

## Rolleri değiştirmek

::: proposition prop:crr-swap (r, x ile y'nin sırasına bağlı değildir)
$(x_i, y_i)$ çiftlerinin ve yerleri değiştirilmiş $(y_i, x_i)$ çiftlerinin korelasyon katsayısı aynıdır.
:::

::: proof
İki değişkenin yerini değiştirmek, her $z_{x,i} z_{y,i}$ çarpımındaki iki çarpanın yerini değiştirir. Bir çarpım çarpanlarının sırasına bağlı olmadığından çarpımların ortalaması aynı kalır.
:::

Demek ki $r$ ilişkiyi ölçer, tek yönlü bir tahmini değil. Bölüm 7, $x$'ten $y$'yi tahmin etmek için en iyi doğrunun, $y$'den $x$'i tahmin etmek için en iyi doğru olmadığını gösterir, oysa ikisi de aynı $r$'yi kullanır.

::: pitfall pit:crr-slope (r, eğim değildir)
Korelasyon, bulutun dikliğini vermez. İçeceklerde $r = 0.966$'dır ama eğilim doğrusu her derece için yaklaşık 7.2 içecek yükselir. Yüz içeceklik birimlerle 0.072 yükselir ve $r$ yine 0.966 kalır. Eğimi yatık bir bulutun $r$ değeri 1'e yakın olabilir, dik bir bulutun $r$ değeri küçük olabilir. Bölüm 7, en iyi doğrunun eğiminin $r \frac{\sigma_y}{\sigma_x}$ olduğunu ispatlar.
:::

::: check chk:crr-properties
Bir sınıfın boyları $x$ (cm cinsinden) ve kütleleri $y$ (kg cinsinden) için $r = 0.6$ olsun. Her durumda $r$ kaçtır? (a) Boylar metre, kütleler gram cinsindendir. (b) Boylar santimetre cinsindendir ve her kütle $100 - y$ ile değiştirilir. (c) Kütleler yatay eksende, boylar düşey eksendedir.
:::
