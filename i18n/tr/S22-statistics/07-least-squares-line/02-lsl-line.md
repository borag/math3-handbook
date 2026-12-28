---
title: "En küçük kareler doğrusu"
source: content/S22-statistics/07-least-squares-line/02-lsl-line.md
source_hash: "da546332"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi doğrunun eğilmesine izin veriyoruz. $y = a + bx$ doğrusunun artık kareler toplamını olabildiğince küçük yapan $a$ ve $b$ sayılarını arıyoruz. Bunu iki adımda yapıyoruz: önce sabit bir $b$ eğimi için en iyi $a$ değerini ($y$-kesenini), sonra en iyi eğimi buluyoruz.

## Sabit bir eğim için en iyi y-keseni

$b$ eğimini sabitleyin. $y = a + bx$ doğrusunun artıkları şunlardır:
$$ e_i = (y_i - b x_i) - a . $$
Böylece $a$, $w_i = y_i - b x_i$ listesi için @prop:lsl-constant önermesindeki $c$ sabitinin rolünü oynar. @prop:sig-add ve @prop:sig-factor gereğince bu listenin ortalaması $\bar{w} = \bar{y} - b\bar{x}$ olur. @prop:lsl-constant gereğince en iyi $y$-keseni $a = \bar{y} - b\bar{x}$ değeridir.

Bu $y$-keseniyle doğru $y = \bar{y} + b(x - \bar{x})$ olur. Doğru, $(\bar{x}, \bar{y})$ ortalamalar noktasından geçer. Yani her eğim için, o eğimli en iyi doğru ortalamalar noktasından geçer. Artıkları şunlardır:
$$ e_i = (y_i - \bar{y}) - b(x_i - \bar{x}) . $$

## En iyi eğim

::: theorem thm:lsl-line (En küçük kareler doğrusu)
$(x_1, y_1), \dots, (x_n, y_n)$ çiftleri $\sigma_x > 0$ ve $\sigma_y > 0$ koşullarını sağlasın ve $r$ bunların korelasyon katsayısı olsun. Bütün $y = a + bx$ doğruları arasında artık kareler toplamı en küçük olan doğru yalnızca bir tanedir. Bu doğru için şu eşitlikler geçerlidir:
$$ b = r \, \frac{\sigma_y}{\sigma_x} , \qquad a = \bar{y} - b\bar{x} . $$
Doğru ortalamalar noktasından geçer ve artık kareler toplamı $n\sigma_y^2 (1 - r^2)$ olur.
:::

::: proof
$S(a, b)$, $y = a + bx$ doğrusunun artık kareler toplamı olsun. $b^* = r \frac{\sigma_y}{\sigma_x}$ ve $a^* = \bar{y} - b^* \bar{x}$ alalım.

Adım 1. Bu kısmın başında gösterildiği gibi, bütün $a$ ve $b$ için $S(a, b) \ge S(\bar{y} - b\bar{x}, b)$ olur. Eşitlik ancak ve ancak $a = \bar{y} - b\bar{x}$ ise sağlanır.

Adım 2. $Q(b) = S(\bar{y} - b\bar{x}, b)$ yazalım. $(y_i - \bar{y}) - b(x_i - \bar{x})$ artıklarının karelerini alıp toplayalım. Bunun için @prop:sig-add ve @prop:sig-factor kullanılır:
$$ Q(b) = \sum (y_i - \bar{y})^2 - 2b \sum (x_i - \bar{x})(y_i - \bar{y}) + b^2 \sum (x_i - \bar{x})^2 . $$
Üç toplam sırasıyla $n\sigma_y^2$, $n r \sigma_x \sigma_y$ (@prop:crr-formula gereğince) ve $n\sigma_x^2$ değerleridir. Böylece şu eşitlik geçerlidir:
$$ Q(b) = n \left( \sigma_x^2 b^2 - 2 r \sigma_x \sigma_y \, b + \sigma_y^2 \right) . $$
Parantezi $\sigma_x^2$'ye bölelim ve @thm:cs-complete ile tam kareye tamamlayalım:
$$ b^2 - 2 r \frac{\sigma_y}{\sigma_x} b + \frac{\sigma_y^2}{\sigma_x^2} = \left( b - r\frac{\sigma_y}{\sigma_x} \right)^2 + \frac{\sigma_y^2}{\sigma_x^2} (1 - r^2) . $$
Şimdi $n\sigma_x^2$ ile çarpalım:
$$ Q(b) = n\sigma_x^2 (b - b^*)^2 + n\sigma_y^2 (1 - r^2) . $$
@prop:cs-least gereğince $Q(b) \ge n\sigma_y^2(1 - r^2)$ olur. Eşitlik ancak ve ancak $b = b^*$ ise sağlanır.

Adım 3. Bütün $a$ ve $b$ için Adım 1 ve Adım 2 şunu verir: $S(a, b) \ge Q(b) \ge Q(b^*) = S(a^*, b^*)$. $S(a, b) = S(a^*, b^*)$ ise iki eşitsizlik de eşitlik olur. O zaman Adım 2'ye göre $b = b^*$ olur ve Adım 1'e göre $a = \bar{y} - b^* \bar{x} = a^*$ olur. Yani $y = a^* + b^* x$ doğrusu tek en iyi doğrudur. Adım 1'e göre bu doğru ortalamalar noktasından geçer.
:::

::: definition def:lsl-line (En küçük kareler doğrusu)
@thm:lsl-line teoremindeki doğruya çiftlerin **en küçük kareler doğrusu** denir. Birçok kitap ona $y$'nin $x$ üzerine regresyon doğrusu der.
:::

@fig:lsl-slope beş öğrenci için Adım 2'yi gösteriyor. Bütün doğrular $(3, 60)$ ortalamalar noktasından geçer. Artık kareler toplamı, $b$ eğimine göre bir paraboldür ve en küçük değerini $b = 4.5$ iken alır.

::: figure fig:lsl-slope {fig=s22-lsl-slope width=1}
(a) Beş öğrenci ve ortalamalar noktasından geçen, eğimleri 2, 4.5 ve 7 olan üç doğru. (b) $(3, 60)$ noktasından geçen ve eğimi $b$ olan doğrunun artık kareler toplamı $10(b - 4.5)^2 + 47.5$ olur.
:::

::: example ex:lsl-study (Beş öğrenci için doğru)
@ex:crr-study örneğindeki beş öğrenci için $r = 0.9$, $\sigma_x = \sqrt{2}$, $\sigma_y = 5\sqrt{2}$, $\bar{x} = 3$ ve $\bar{y} = 60$ olur. @thm:lsl-line gereğince şu değerler bulunur:
$$ b = 0.9 \cdot \frac{5\sqrt{2}}{\sqrt{2}} = 4.5 , \qquad a = 60 - 4.5 \cdot 3 = 46.5 . $$
En küçük kareler doğrusu $y = 46.5 + 4.5x$ olur: çalışılan her ek saate ortalama 4.5 puanlık bir artış karşılık gelir. Artık kareler toplamı $5 \cdot 50 \cdot (1 - 0.81) = 47.5$ olur. Bunu @ex:lsl-residuals örneğinde de bulmuştuk.
:::

::: example ex:lsl-drinks (İçecekler için doğru)
12 gün için $\bar{x} = 28.5$, $\sigma_x = 3.731$, $\bar{y} = 139.33$, $\sigma_y = 27.97$ ve $r = 0.9662$ olur. O zaman şu değerler bulunur:
$$ b = 0.9662 \cdot \frac{27.97}{3.731} = 7.25 , \qquad a = 139.33 - 7.2455 \cdot 28.5 = -67.2 . $$
En küçük kareler doğrusu $y = -67.2 + 7.25x$ olur. 30 derecelik bir gün için doğru, en yakın tam sayıya yuvarlayarak $-67.2 + 7.25 \cdot 30 = 150$ içecek tahmin eder.
:::

## z puanlarıyla doğru

En küçük kareler doğrusunun z puanlarıyla yazılmış kısa bir biçimi vardır. $\hat{y} = \bar{y} + r \frac{\sigma_y}{\sigma_x}(x - \bar{x})$ eşitliğinden $\bar{y}$'yi çıkarın ve $\sigma_y$'ye bölün:
$$ \frac{\hat{y} - \bar{y}}{\sigma_y} = r \cdot \frac{x - \bar{x}}{\sigma_x} . $$
Sözle: $y$'nin tahmin edilen z puanı, $x$'in z puanının $r$ katıdır. Ortalamadan bir standart sapma daha sıcak olan bir günün, ortalamadan $r = 0.97$ standart sapma fazla sattığı tahmin edilir. Bu biçim eğimi açıklar: $x$'in bir standart sapmasına $y$'nin $r$ standart sapması, yani $y$'nin $r\sigma_y$ birimi karşılık gelir. $x$'in $\sigma_x$ birimine bölünce $r\frac{\sigma_y}{\sigma_x}$ eğimi elde edilir.

::: remark rem:lsl-formula
@prop:crr-formula gereğince $r \frac{\sigma_y}{\sigma_x} = \frac{\frac{1}{n} \sum x_i y_i - \bar{x}\bar{y}}{\sigma_x^2}$ olur. Eğimin bu biçimi $\sigma_y$ gerektirmez. Beş öğrenci için bu biçim $\frac{189 - 180}{2} = 4.5$ verir.
:::

::: pitfall pit:lsl-units (Eğimin birimi vardır)
$r$ korelasyonunun birimi yoktur ama $b$ eğiminin birimi, $x$'in her birimi başına $y$ birimidir: derece başına içecek ya da saat başına puan. Birimler değişince eğim de değişir. Fahrenheit derece cinsinden, aynı $r$ ile içecek doğrusu derece başına $\frac{7.25}{1.8} = 4.03$ içecek artar.
:::

::: check chk:lsl-line
Bir kasabadaki yetişkinlerin boylarının ortalaması 170 cm, standart sapması 8 cm'dir (örnek veri). Kütlelerinin ortalaması 65 kg, standart sapması 10 kg'dır ve $r = 0.5$'tir. Kütleyi boydan tahmin etmek için en küçük kareler doğrusunu bulun ve 180 cm boyundaki bir yetişkinin tahmin edilen kütlesini hesaplayın.
:::
