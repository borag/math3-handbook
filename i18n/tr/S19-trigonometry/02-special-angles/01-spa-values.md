---
title: "30°, 45° ve 60° açıları"
source: content/S19-trigonometry/02-special-angles/01-spa-values.md
source_hash: "f7be2b11"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de hesap makinesi kullanmadan $\sin 45^\circ = \frac{\sqrt2}{2}$ değerini bulduk (@ex:rtt-forty-five). İki açının daha, $30^\circ$ ve $60^\circ$'nin, değerleri de bu türdendir. Üç açının değerlerini de S16'daki iki özel üçgenden okuruz.

## Kenarları bilinen iki üçgen

$30^\circ$, $45^\circ$ ve $60^\circ$ açıları bu bölümün **özel açı**larıdır. Bunların her biri, kenarlarını tam olarak bildiğimiz bir dik üçgenin açısıdır. @fig:spa-special iki üçgeni gösteriyor. Kenar uzunluklarını, kesir çıkmayacak biçimde olabildiğince küçük seçeriz.

::: figure fig:spa-special {fig=s19-spa-special width=0.9}
(a) Bir köşegen, kenarı 1 olan bir kareyi iki dik üçgene ayırır. Her birinin iki açısı $45^\circ$, dik kenarları 1 ve hipotenüsü $\sqrt2$'dir. (b) Bir yükseklik, kenarı 2 olan bir eşkenar üçgeni iki dik üçgene ayırır. Her birinin açıları $30^\circ$ ve $60^\circ$, hipotenüsü 2, dik kenarları 1 ve $\sqrt3$'tür.
:::

\(a) resminde Pisagor bağıntısı köşegeni $\sqrt{1 + 1} = \sqrt2$ olarak verir. (b) resminde bir eşkenar üçgenin yüksekliği tabanı orta noktasında keser (@cor:cgr-isosceles-half), bu yüzden kısa dik kenar 1'dir. Pisagor bağıntısı yüksekliği $\sqrt{4 - 1} = \sqrt3$ olarak verir. Yarım üçgenin tepesindeki açı $60^\circ$'nin yarısıdır ve kısa dik kenar 1 onun karşısında bulunur. Bunlar, $s = 1$ için @prop:pyt-special içindeki bilgilerdir.

::: proposition prop:spa-values (Özel açıların oranları)
$$ \sin 30^\circ = \frac12, \qquad \cos 30^\circ = \frac{\sqrt3}{2}, \qquad \tan 30^\circ = \frac{1}{\sqrt3} = \frac{\sqrt3}{3}, $$
$$ \sin 45^\circ = \frac{\sqrt2}{2}, \qquad \cos 45^\circ = \frac{\sqrt2}{2}, \qquad \tan 45^\circ = 1, $$
$$ \sin 60^\circ = \frac{\sqrt3}{2}, \qquad \cos 60^\circ = \frac12, \qquad \tan 60^\circ = \sqrt3 . $$
:::

::: proof
$45^\circ$ için @fig:spa-special içindeki (a) üçgenini kullanın. Karşı kenar ve komşu kenar ikisi de 1'dir, hipotenüs $\sqrt2$'dir. Yani $\sin 45^\circ = \cos 45^\circ = \frac{1}{\sqrt2}$ ve $\tan 45^\circ = \frac11 = 1$. $\frac{1}{\sqrt2}$ kesrinin payını ve paydasını $\sqrt2$ ile çarparak $\frac{\sqrt2}{2}$ bulun.

$30^\circ$ için (b) üçgenini kullanın. $30^\circ$'nin karşısındaki kenar 1, komşu kenar $\sqrt3$ ve hipotenüs 2'dir. Yani $\sin 30^\circ = \frac12$, $\cos 30^\circ = \frac{\sqrt3}{2}$ ve $\tan 30^\circ = \frac{1}{\sqrt3} = \frac{\sqrt3}{3}$.

$60^\circ$ için aynı üçgeni öbür dar açıdan görün. Şimdi karşı kenar $\sqrt3$, komşu kenar 1'dir. Yani $\sin 60^\circ = \frac{\sqrt3}{2}$, $\cos 60^\circ = \frac12$ ve $\tan 60^\circ = \sqrt3$.
:::

$60^\circ$ için değerler, $30^\circ$ için değerlerde sinüs ile kosinüsün yer değiştirmesiyle bulunur. Bu, @prop:rtt-complement ile uyumludur, çünkü $30^\circ$ ve $60^\circ$ tümler açılardır. Sayıları Bölüm 1'deki tabloyla kontrol edebilirsiniz: $\frac{\sqrt3}{2} \approx 0.8660$ ve $\sqrt3 \approx 1.7321$.

## Aklınızda tutacağınız tablo

Dokuz değer tek bir tabloya sığar. Bir açının üç oranını almak için bir sütunu okuyun.

| | $30^\circ$ | $45^\circ$ | $60^\circ$ |
|---|---|---|---|
| $\sin$ | $\frac12$ | $\frac{\sqrt2}{2}$ | $\frac{\sqrt3}{2}$ |
| $\cos$ | $\frac{\sqrt3}{2}$ | $\frac{\sqrt2}{2}$ | $\frac12$ |
| $\tan$ | $\frac{\sqrt3}{3}$ | 1 | $\sqrt3$ |

Tabloyu unuttuğunuzda birkaç saniyede yeniden kurabilirsiniz. Sinüsleri şöyle yazın:
$$ \sin 30^\circ = \frac{\sqrt1}{2}, \qquad \sin 45^\circ = \frac{\sqrt2}{2}, \qquad \sin 60^\circ = \frac{\sqrt3}{2} . $$ {#eq:spa-pattern}
Kökün altındaki sayılar 1, 2, 3 diye artar. Kosinüsler, @prop:rtt-complement gereği, aynı üç sayının ters sıradaki hâlidir. Tanjant, sinüsün kosinüse bölümüdür (@prop:rtt-basic).

@fig:spa-quarter örüntüyü tek bir resimde gösteriyor. Hipotenüsü 1 olan üç üçgeni, açıları aynı $O$ noktasında olacak biçimde üst üste koyun. Hipotenüslerin uçları yarıçapı 1 olan bir çember üzerinde bulunur. Yükseklikler sinüslerdir ve @prop:rtt-increasing önermesinin dediği gibi açıyla birlikte artar.

::: figure fig:spa-quarter {fig=s19-spa-quarter width=0.55}
Yarıçapı 1 ve merkezi $O$ olan bir çeyrek çember. $30^\circ$, $45^\circ$ ve $60^\circ$ yönlerindeki yarıçaplar üç dik üçgenin hipotenüsleridir. Yükseklikleri $\frac{\sqrt1}{2}$, $\frac{\sqrt2}{2}$ ve $\frac{\sqrt3}{2}$'tür, yani üç açının sinüsleridir.
:::

Örüntü $0^\circ$ ve $90^\circ$ için de geçerlidir: $\frac{\sqrt0}{2} = 0$ ve $\frac{\sqrt4}{2} = 1$ (Bölüm 5). Ama başka açılara uymaz: $75^\circ$ açısının sinüsü $\frac{\sqrt4}{2} = 1$ değildir. Gerçek değerini Kısım 3 bulur.

::: pitfall pit:spa-half-root (Hangi oran yarımdır)
Öğrenciler sık sık $\sin 30^\circ$ ile $\cos 30^\circ$ değerlerini karıştırır. Hafızanızı değil resmi kullanın: eşkenar üçgenin yarısında en kısa kenar en küçük açının karşısındadır (@thm:iso-larger-side). Yani $30^\circ$'nin karşısındaki kenar kısa dik kenar 1'dir ve $\sin 30^\circ = \frac12$'dir. $\frac12$'den küçük bir sinüs, $30^\circ$'den küçük bir açıya aittir.
:::

## Tam değerden açıya geri dönüş

@cor:rtt-one-angle gereği bir dar açı, üç oranından herhangi biriyle belirlenir. Bu yüzden bir oran tablodaki değerlerden birine eşit olduğunda açıyı tam olarak biliriz.

::: example ex:spa-reverse (Oranı bilinen açılar)
Her durumda $A$ dar açısını bulun.

(a) $\tan A = \sqrt3$. Tablo $\tan 60^\circ = \sqrt3$ verir, yani $A = 60^\circ$.

(b) $2 \cos A = \sqrt2$. O zaman $\cos A = \frac{\sqrt2}{2} = \cos 45^\circ$, yani $A = 45^\circ$.

(c) $\sin A = \frac{1}{\sqrt{4}}$. Bu $\frac12 = \sin 30^\circ$ eder, yani $A = 30^\circ$.

(d) $\sqrt3 \tan A = 1$. O zaman $\tan A = \frac{1}{\sqrt3} = \tan 30^\circ$, yani $A = 30^\circ$.
:::

::: example ex:spa-roof (Açısı tam $30^\circ$ olan bir çatı)
Bir çatı, $3\sqrt3$ m'lik yatay uzaklık boyunca 3 m yükselir. Çatının yatayla yaptığı $A$ açısı için $\tan A = \frac{3}{3\sqrt3} = \frac{1}{\sqrt3}$'dir. Yani tam olarak $A = 30^\circ$ olur. Çatının eğimli kısmı hipotenüstür ve uzunluğu $\frac{3}{\sin 30^\circ} = 6$ m'dir.
:::

::: check chk:spa-values
1. Dokuz değerin tablosunu ezberden yazın. Sonra @fig:spa-special ile kontrol edin.
2. $\sqrt2 \sin A = 1$ olan $A$ dar açısını ve $\tan B = \frac{\sqrt3}{3}$ olan $B$ dar açısını bulun.
3. $\sin 30^\circ$ ile $\cos 30^\circ$ değerlerinden hangisi büyüktür? Tabloyla ve @prop:rtt-increasing ile cevaplayın.
:::
