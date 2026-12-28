---
title: "Birim değişimleri ve karşılaştırmalar"
source: content/S22-statistics/05-z-scores/02-zsc-change.md
source_hash: "174ee616"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sıcaklık santigrat derece ya da Fahrenheit derece ile, bir uzunluk santimetre ya da inç ile verilebilir. Listenin değerleri birimle birlikte değişir. Burada z puanlarının değişmediğini, ya da en çok işaret değiştirdiğini ispatlıyoruz. Sonra z puanlarını iki farklı listenin değerlerini karşılaştırmak için kullanıyoruz.

## Doğrusal bir birim değişimi

Santigrat derece $c$ değerinden Fahrenheit derece $f$ değerine geçiş $f = 1.8c + 32$ ile verilir. Metreden santimetreye geçiş $y = 100x$ ile verilir. İkisi de doğrusaldır: $a \ne 0$ ve $b$ sayılarıyla $y = ax + b$.

::: proposition prop:zsc-change (Birim değişiminden sonra z puanları)
$x_1, \dots, x_n$, ortalaması $\bar{x}$ ve standart sapması $\sigma_x > 0$ olan bir liste olsun. $a \ne 0$ ve $b$ sayılar olsun ve $y_i = a x_i + b$ olsun. O zaman:

1. $y_i$ değerlerinin ortalaması $\bar{y} = a\bar{x} + b$, standart sapmaları $\sigma_y = |a| \, \sigma_x$ olur;
2. $a > 0$ ise her $y_i$ değerinin z puanı $x_i$ değerininkiyle aynıdır; $a < 0$ ise $y_i$ değerinin z puanı, $x_i$ değerinin z puanının ters işaretlisidir.
:::

::: proof
1. @prop:sig-add, @prop:sig-factor ve @prop:sig-constant gereğince $\sum (a x_i + b) = a \sum x_i + nb$ olur. $n$'ye bölün: $\bar{y} = a\bar{x} + b$. Böylece her sapma $y_i - \bar{y} = a x_i + b - a\bar{x} - b = a(x_i - \bar{x})$ olur. Karesi $a^2 (x_i - \bar{x})^2$ olur. @prop:sig-factor gereğince bu karelerin ortalaması $a^2 \sigma_x^2$ olur. Standart sapma $\sqrt{a^2 \sigma_x^2} = |a| \, \sigma_x$ olur.

2. 1\. madde gereğince $\sigma_y > 0$ olur ve şu eşitlik geçerlidir:
$$ \frac{y_i - \bar{y}}{\sigma_y} = \frac{a(x_i - \bar{x})}{|a| \, \sigma_x} = \frac{a}{|a|} \cdot \frac{x_i - \bar{x}}{\sigma_x} . $$
$\frac{a}{|a|}$ çarpanı $a > 0$ iken 1, $a < 0$ iken $-1$ olur.
:::

::: example ex:zsc-temps (İki birimde bir hafta)
Örnek bir haftanın en yüksek sıcaklıkları 28, 29, 30, 31, 32, 33 ve 34 santigrat derecedir. Ortalama 31'dir. Sapmaların kareleri toplamı $9 + 4 + 1 + 0 + 1 + 4 + 9 = 28$ eder, bu yüzden $\sigma = \sqrt{28 / 7} = 2$ olur. En sıcak günün, yani 34 derecenin z puanı $\frac{34 - 31}{2} = 1.5$ olur.

Fahrenheit derece cinsinden liste $f = 1.8c + 32$ ile 82.4, 84.2, 86, 87.8, 89.6, 91.4, 93.2 olur. @prop:zsc-change gereğince ortalama $1.8 \cdot 31 + 32 = 87.8$, standart sapma $1.8 \cdot 2 = 3.6$ olur. En sıcak günün z puanı yine $\frac{93.2 - 87.8}{3.6} = 1.5$ olur.
:::

z puanı listedeki bir konumdur ve birim değişimi bir değeri kendi listesi içinde yerinden oynatmaz. $a < 0$ olan bir değişim listeyi ters çevirir: en büyük değer en küçük olur. Örnek olarak “gereken dakika” değerinden “kazanılan dakika” değerine geçiş verilebilir. Bu yüzden z puanları işaret değiştirir.

## İki listenin değerlerini karşılaştırmak

İki listeden alınan iki değerin birimleri ya da yayılımları farklı olabilir. z puanları aynı ölçektedir, bu yüzden onları karşılaştırabiliriz.

::: example ex:zsc-lan (Canan'ın iki sınavı)
@fig:zsc-opening içinde matematik sınavının ortalaması 60, standart sapması 10, İngilizce sınavının ortalaması 72, standart sapması 4'tür. Canan matematikten 70, İngilizceden 80 aldı.

z puanları matematikte $\frac{70 - 60}{10} = 1$, İngilizcede $\frac{80 - 72}{4} = 2$ olur. Sınıfla karşılaştırınca Canan İngilizcede daha başarılıdır. Ortalamanın üstündeki ham fark daha küçüktü, 10 puana karşılık 8 puan, ama İngilizce puanları birbirine çok daha yakındı.
:::

Bazı sınavlar her sonucu, ortalaması ve standart sapması sabit olan yeni bir ölçekte bildirir. Sık yapılan bir seçim ortalama 50 ve standart sapma 10'dur; bildirilen puan da $50 + 10z$ olur. @prop:zsc-change gereğince yeni listenin ortalaması 50, standart sapması 10 olur ve her z puanı aynı kalır. Bu ölçekte Canan'ın matematik puanı $50 + 10 \cdot 1 = 60$, İngilizce puanı $50 + 10 \cdot 2 = 70$ olur. Böyle bir ölçekteki puanlar doğrudan karşılaştırılır, çünkü bunlar yeni bir birimde z puanlarıdır.

::: pitfall pit:zsc-direction (Hangi yön daha iyi?)
Bir yarışta kısa süre iyidir. 100 metrede z puanı $-2$ olan bir koşucu hızlıdır, uzun atlamada z puanı $2$ olan bir atlayıcı uzağa atlar. Karşılaştırmadan önce listeleri, iki listede de büyük değer daha iyi olacak biçimde yazın ya da z puanlarının mutlak değerlerini dikkatle karşılaştırın.
:::

::: pitfall pit:zsc-shape (Eşit z puanları, farklı seyreklik)
z puanı 2, bazı listelerde seyrek, bazılarında yaygındır. @ex:nor-waits örneğindeki bekleme sürelerinde ortalama 10 dakika, standart sapma 8.15 dakikadır. 26 ve 33 değerlerinin z puanları 1.96 ve 2.82'dir. Yani 20 değerin 2'sinin, başka bir deyişle %10'unun z puanı 1.96 ya da daha büyüktür. Normal bir listede ise yalnızca %2.5'i $z = 1.96$ değerinin üstündedir. İki z puanı ancak iki listenin biçimleri birbirine benziyorsa anlamlı biçimde karşılaştırılır.
:::

::: check chk:zsc-change
Bir uzunluk listesinin ortalaması 2.5 m, standart sapması 0.4 m'dir. (a) Ortalamayı ve standart sapmayı santimetre cinsinden bulun. (b) Bir uzunluğun metre cinsinden z puanı 1.2'dir. Santimetre cinsinden z puanı kaçtır?
:::
