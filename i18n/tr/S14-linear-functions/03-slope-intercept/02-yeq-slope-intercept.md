---
title: Eğim-kesişim biçimi
source: content/S14-linear-functions/03-slope-intercept/02-yeq-slope-intercept.md
source_hash: "b91404ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = -\tfrac{1}{2}x + 2$ denklemi, doğrusu hakkında iki bilgiyi birden söyler. Doğru düşey ekseni 2'de keser ve sağa doğru her birim için $\tfrac{1}{2}$ birim aşağı iner. Bu iki bilgiyle doğruyu tablo yapmadan çizebiliriz. Bir ızgara üzerinde bir doğru gördüğümüzde de iki bilgiyi okuyup denklemini yazabiliriz. Bu kısım, iki bilginin her zaman bu biçimde birbirine uyduğunu gösterir.

## y = mx + b biçimi

::: definition def:yeq-form (Eğim-kesişim biçimi) {lean="none: the school name for writing a line as the graph of x to m times x plus b, with the slope m and the y-intercept b"}
$m$ ve $b$ birer sayı olmak üzere $y = mx + b$ denklemi **eğim-kesişim biçimi**ndedir. Bu denklemin doğrusunun eğimi $m$, $y$-kesişimi $b$'dir.
:::

Ad, iki sayının ne olduğunu söyler. $x$'in önündeki sayı eğimdir, sonda eklenen sayı ise $y$-kesişimidir. İşte eğim-kesişim biçiminde yazılmış bazı denklemler ve iki sayıları.

1. $y = 4x - 1$: eğim 4, $y$-kesişimi $-1$'dir.
2. $y = -x + 7$: eğim $-1$, $y$-kesişimi 7'dir.
3. $y = \tfrac{2}{3}x$: eğim $\tfrac{2}{3}$, $y$-kesişimi 0'dır.
4. $y = 5$: eğim 0, $y$-kesişimi 5'tir. Bunu $y = 0x + 5$ diye okuyabiliriz.

$y = 3 - 2x$ denklemi eğim-kesişim biçiminde yazılmamıştır ama onu bu biçime getirebiliriz: $y = -2x + 3$. $x = 4$ denklemi bu biçime getirilemez. Doğrusu düşeydir ve Kısım 3 bunu ele alır.

## Düşey olmayan her doğrunun böyle tek bir denklemi vardır

Bölüm 2, her $y = mx + b$ denkleminin bir doğru verdiğini gösterdi. Şimdi ters yöne gidiyoruz: doğrudan denkleme.

::: theorem thm:yeq-unique (Bir doğrunun denklemi)
$L$ düşey olmayan bir doğru olsun. Eğimi $m$, $y$-kesişimi $b$ olsun. O hâlde $L$, $y = mx + b$ denkleminin grafiğidir. Eğim-kesişim biçiminde yazılmış başka hiçbir denklemin grafiği $L$ değildir.
:::

::: proof
$L$ doğrusu düşey olmadığından düşey ekseni tam olarak bir $A = (0, b)$ noktasında keser. Yani $y$-kesişimi $b$ vardır. Bölüm 2'ye göre $L$ doğrusunun bir $m$ eğimi de vardır.

$B = (1, m + b)$ olsun. $A$'dan $B$'ye eğim $\frac{(m + b) - b}{1 - 0} = m$'dir. Bölüm 2'deki bir noktanın doğru üzerinde olup olmadığını kontrol etme kuralına göre $B$ noktası $L$ üzerindedir. Böylece $L$, $A$ ve $B$ noktalarından geçen doğrudur. Bölüm 2'nin ana teoremine göre $y = mx + b$ denkleminin grafiği de $A$ ve $B$ noktalarından geçen doğrudur. İki farklı noktadan yalnızca bir doğru geçer. Demek ki $L$, $y = mx + b$ denkleminin grafiğidir.

Şimdi $L$ doğrusunun $y = m'x + b'$ denkleminin de grafiği olduğunu varsayalım. @prop:yeq-y-intercept uyarınca bu grafiğin $y$-kesişimi $b'$'dür ve Bölüm 2'ye göre eğimi $m'$'dür. Ama $L$ doğrusunun bir tane $y$-kesişimi ve bir tane eğimi vardır. Bu yüzden $b' = b$ ve $m' = m$ olur, iki denklem aynıdır.
:::

Böylece düşey olmayan her doğrunun $y = mx + b$ biçiminde bir “adı” vardır ve iki farklı ad iki farklı doğru verir. Bir doğrunun “denklemi”nden söz edebilmemizin nedeni budur.

## Denklemden doğruya

$y = mx + b$ doğrusunu çizmek için Bölüm 2'deki gibi $y$-kesişiminden başlayın ve eğimle yürüyün.

::: example ex:yeq-draw (Denklemi verilen bir doğruyu çizmek)
@fig:yeq-draw içindeki gibi $y = \tfrac{3}{4}x - 2$ doğrusunu çizin.

Adım 1. İki sayıyı okuyun. $y$-kesişimi $-2$, eğim $\tfrac{3}{4}$'tür.

Adım 2. Düşey eksen üzerinde $(0, -2)$ noktasını işaretleyin.

Adım 3. $\tfrac{3}{4}$ eğimi, 4 yatay değişim ve 3 düşey değişim demektir. Sağa 4, yukarı 3 yürüyün: $(4, 1)$ noktasına varırsınız. Bir kez daha yürüyün: $(8, 4)$.

Adım 4. Noktalardan geçen doğruyu çizin. Bir noktayı denklemde kontrol edin: $\tfrac{3}{4} \times 4 - 2 = 3 - 2 = 1$.
:::

::: figure fig:yeq-draw {fig=s14-yeq-draw width=0.6}
$y = \tfrac{3}{4}x - 2$ doğrusu. $y$-kesişimi $-2$'den başlayın, sonra iki kez sağa 4 ve yukarı 3 yürüyün.
:::

## Doğrudan denkleme

Bir doğrunun denklemini grafiğinden yazmak için $y$-kesişimini okuyun ve eğimi, doğrunun ızgaranın köşelerinde duran iki noktasından bulun.

::: example ex:yeq-read (Grafikten denklem okumak)
@fig:yeq-read bir doğru gösteriyor. Denklemini yazın.

Adım 1. Doğru düşey ekseni $(0, 3)$ noktasında keser. Yani $b = 3$.

Adım 2. Doğrunun ızgara köşesinde duran ikinci bir noktasını bulun. Doğru $(2, -2)$ noktasından geçer.

Adım 3. $(0, 3)$ noktasından $(2, -2)$ noktasına eğim $\frac{(-2) - 3}{2 - 0} = -\tfrac{5}{2}$'tir.

Adım 4. Denklem $y = -\tfrac{5}{2}x + 3$'tür.

Adım 5. Üçüncü bir noktayla kontrol edin. Doğru $(4, -7)$ noktasından geçer ve $-\tfrac{5}{2} \times 4 + 3 = -10 + 3 = -7$'dir.
:::

::: figure fig:yeq-read {fig=s14-yeq-read width=0.5}
$(0, 3)$, $(2, -2)$ ve $(4, -7)$ noktalarından geçen bir doğru. $y$-kesişimi 3, eğimi $-\tfrac{5}{2}$'tir.
:::

Doğru düşey ekseni bir ızgara köşesinde kesmediğinde $b$'yi resimden iyi okuyamayız. O zaman eğimi bulmak için köşelerde duran iki noktayı kullanırız ve $b$'yi hesaplarız. Bölüm 4 bunu genel olarak yapar.

::: example ex:yeq-not-form (Örnek olmayan bir durum)
$y = x^{2} + 1$ denklemi “bir şey artı 1” biçimindedir ama eğim-kesişim biçiminde değildir. Sağ tarafı, bir sayının $x$ ile çarpımı artı bir sayı değildir. Grafiği bir doğru değildir: $(0, 1)$ noktasından $(1, 2)$ noktasına eğim 1, $(0, 1)$ noktasından $(2, 5)$ noktasına eğim 2'dir. $y = \tfrac{2}{x}$ denklemi de eğim-kesişim biçiminde değildir, çünkü $x$ paydadadır.
:::

::: pitfall pit:yeq-sign-of-b ($b$'nin işareti)
Mai, $y = 3x - 4$ denkleminin $y$-kesişimini 4 diye okuyor. Ama $3x - 4 = 3x + (-4)$ olduğundan $b = -4$'tür ve doğru düşey ekseni orijinin altında keser. Eksi işareti sayıya aittir. Aynı şekilde $y = -x + 2$ denkleminin eğimi $-1$'dir, 1 ya da 0 değildir.
:::

::: check chk:yeq-form
1. $y = -3x + 5$, $y = x - 8$, $y = 6 - \tfrac{1}{2}x$ ve $y = -2$ denklemlerinin eğimini ve $y$-kesişimini verin.
2. $y = -\tfrac{2}{3}x + 1$ doğrusunu $y$-kesişimi ve eğimle çizin.
3. Bir doğru $(0, -1)$ ve $(3, 5)$ noktalarından geçiyor. Denklemini yazın.
4. $(4, -6)$ noktasından geçen, eğimi 0 olan doğrunun denklemini yazın.
:::
