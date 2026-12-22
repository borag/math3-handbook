---
title: Kalanlar ve ağırlıklar
source: content/D11-olympiad-combinatorics/02-invariants/03-ivt-remainders.md
source_hash: "4aeb80cb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Parite, 2 modülünde kalandır. Bir hamle bir niceliği 3'ün, 5'in ya da başka bir $n$'nin katı kadar değiştiriyorsa, $n$ modülünde kalan bir değişmezdir. O zaman F1 Bölüm 9'daki gibi [[congruence|denkliklerle]] çalışırız. Çoğu zaman doğru nicelik düz bir toplam değil, ağırlıklı bir toplamdır. Ağırlıkları, her hamle $n$'nin bir katını ekleyecek biçimde seçeriz.

## Bukalemunlar

Sıradaki bulmaca eskidir ve birçok derlemede yer almıştır. Bir adada 13 gri, 15 kahverengi ve 17 koyu kırmızı bukalemun var. Farklı renklerden iki bukalemun karşılaşınca ikisi de üçüncü renge dönüşür. Başka hiçbir renk değişimi olmaz. 45 bukalemunun hepsi sonunda aynı renge dönüşmüş olabilir mi?

Durumu $(g, b, c)$ olarak yazın: gri, kahverengi ve koyu kırmızı bukalemunların sayıları. Bir gri ile bir kahverengi bukalemunun karşılaşması $(g - 1, b - 1, c + 2)$ verir ve öbür karşılaşmalar da buna benzer. Her karşılaşma iki sayıya $-1$, üçüncü sayıya $+2$ ekler. Bu yüzden iki sayının her farkını 0 ya da $\pm 3$ kadar değiştirir. $g - b$, $b - c$ ve $c - g$ farklarının 3 modülündeki kalanları değişmezdir.

Başlangıçta $g - b = -2$, $b - c = -2$ ve $c - g = 4$ olur ve bunların hiçbiri 3'e bölünmez. Bütün bukalemunlar aynı renkte olsaydı iki sayı 0 olurdu ve farkları 3'e bölünürdü. Yani cevap hayırdır.

Değişmez daha fazlasını söyler. Sonda $g = b = 0$ olduğundan, bütün bukalemunların koyu kırmızı olabilmesi için başlangıçta $g \equiv b \pmod 3$ olması gerekir. Bir alıştırma, bu koşulun, önemsiz bir istisna dışında yeterli olduğunu gösterir.

## Beşgen oyunu

Sıradaki problem, 2011 ABD Matematik Olimpiyatı'nın 2. problemiydi [@usamo2011].

::: example ex:ivt-pentagon (USAMO 2011, Problem 2)
Düzgün bir beşgenin her köşesine bir tam sayı yazılmıştır ve beş tam sayının toplamı 2011'dir. Bir hamlede, negatif de olabilen bir $m$ tam sayısı ve iki komşu köşe seçilir. Bu iki köşedeki tam sayılardan $m$ çıkarılır, bunlara karşı olan köşeye, yani ikisine de komşu olmayan köşeye $2m$ eklenir. Birkaç hamle sonunda bir köşede 2011, diğer dört köşede 0 varsa oyun o köşede kazanılmıştır. Başlangıç tam sayıları nasıl seçilirse seçilsin, oyunun tek bir köşede kazanılabileceğini ispatlayın.
:::

Köşeleri beşgenin çevresinde $0, 1, 2, 3, 4$ diye numaralandırın ve numaraları 5 modülünde okuyun; böylece 4 numaralı köşe 0 numaralı köşenin yanındadır. $x_i$, $i$ köşesindeki tam sayı olsun. $\{i + 2, i + 3\}$ kenarının karşısındaki köşe $i$'dir. Bu yüzden bir hamle, bir $i$ ve bir $m$ için $x_i$'ye $2m$, $x_{i+2}$ ve $x_{i+3}$'e $-m$ ekler. @fig:ivt-pentagon bir hamleyi gösteriyor.

::: figure fig:ivt-pentagon {fig=d11-ivt-pentagon}
Beşgen oyunundan bir hamle. Solda: köşeler 0'dan 4'e kadar olan ağırlıkları taşıyor, hamle 0 numaralı köşede ve onun karşısındaki işaretli kenarda etki ediyor. Sağda: $m = 100$ ile yapılan hamleden sonraki durum. Toplam 2011 olarak kalır, ağırlıklı toplam 5 modülünde 3 olarak kalır.
:::

Beş tam sayının toplamı değişmez, ama toplam problemde 2011 olarak sabitlenmiştir ve köşeleri birbirinden ayırmaz. $i$ köşesine $i$ ağırlığını verin ve şuna bakın:
$$ W = 0 \cdot x_0 + 1 \cdot x_1 + 2 \cdot x_2 + 3 \cdot x_3 + 4 \cdot x_4 . $$
$i$ köşesindeki bir hamle $W$'yi şu kadar değiştirir: $i$ köşesinin ağırlığının $2m$ katı eksi $i + 2$ ve $i + 3$ köşelerinin ağırlıklarının $m$ katı. Her köşenin ağırlığı, 5 modülünde numarasına denktir. Bu yüzden değişim 5 modülünde şuna denktir:
$$ 2m \cdot i - m (i + 2) - m (i + 3) = -5m \equiv 0 . $$
Yani $W \bmod 5$ bir değişmezdir.

::: proposition prop:ivt-pentagon-unique (En çok bir kazanan köşe)
Beşgen oyunu yalnızca $k \equiv W \pmod 5$ olan $k$ köşesinde kazanılabilir. Burada $W$, başlangıç tam sayılarının ağırlıklı toplamıdır.
:::

::: proof
Oyun $k$ köşesinde kazanılmışsa son durumda $x_k = 2011$ ve diğer bileşenler 0'dır. Bu yüzden ağırlıklı toplamı $2011k \equiv k \pmod 5$ olur. $W \bmod 5$ bir değişmez olduğundan $k \equiv W \pmod 5$ olur ve $\{0, 1, 2, 3, 4\}$ içinde bunu sağlayan yalnızca bir $k$ köşesi vardır.
:::

Bu, problemin yarısını ispatlar: en çok bir köşe. Öbür yarı, oyunu o köşede kazandıran hamleleri ister. @exr:ivt-pentagon-win bunları kurar. 2011 sayısı da rol oynadı: 5'e bölünmez, bu yüzden son ağırlıklı toplam $2011k$ köşeyi, yani $k$'yi belirler.

## MIU bulmacası

D. Hofstadter, Gödel, Escher, Bach adlı kitabına [@hofstadter1979] M, I ve U harflerinden oluşan dizgilerle ilgili bir bulmacayla başlar. MI dizgisiyle başlarız ve dört kuralı kullanabiliriz. Burada $x$ ve $y$, boş da olabilen herhangi dizgilerdir.

1. Bir dizgi I ile bitiyorsa sonuna U ekleyebiliriz: $x\mathrm{I} \to x\mathrm{IU}$.
2. M'den sonraki her şeyi ikiye katlayabiliriz: $\mathrm{M}x \to \mathrm{M}xx$.
3. III'ü U ile değiştirebiliriz: $x\mathrm{III}y \to x\mathrm{U}y$.
4. UU'yu silebiliriz: $x\mathrm{UU}y \to xy$.

MU dizgisine ulaşabilir miyiz? @fig:ivt-miu kuralların ürettiği ilk dizgileri gösteriyor.

::: figure fig:ivt-miu {fig=d11-ivt-miu}
MI'dan bir, iki ve üç kural uygulanarak elde edilen dizgiler. Her dizginin altında I harflerinin sayısının 3 modülündeki kalanı yazılıdır. Her dizgi için bu kalan 1 ya da 2'dir, hiçbir zaman 0 değildir.
:::

::: proposition prop:ivt-miu (MU'ya ulaşılamaz)
MI'dan dört kuralla elde edilen her dizgide I harflerinin sayısı 3'e bölünmez. Özellikle MU elde edilemez.
:::

::: proof
$n$, I harflerinin sayısı olsun. 1. ve 4. kurallar $n$'yi değiştirmez. 3. kural $n$'yi 3 azaltır. 2. kural $n$'yi ikiye katlar. Yani $n \bmod 3$ bir değişmez değildir, ama “$n$ 3'e bölünmez” özelliğini her kural korur: $3 \nmid n$ ise $3 \nmid n - 3$ olur ve 3 asal olduğundan ve $3 \nmid 2$ olduğundan $3 \nmid 2n$ olur. MI'da $n = 1$ olduğundan ondan elde edilen her dizgide $3 \nmid n$ olur. MU'da ise $n = 0$ olur.
:::

::: lean prop:ivt-miu
:::

Buradaki değişmez bir sayı değil, bir önermenin doğruluk değeridir: “$3 \nmid n$”. Hiçbir hamle onu değiştirmediği sürece, en azından ortaya çıkabilen durumlarda, durumun herhangi bir fonksiyonu işe yarar.

::: check chk:ivt-remainders
1. Bukalemunları 14 gri, 15 kahverengi ve 17 koyu kırmızı olarak değiştirin. Değişmez, bütün bukalemunların hangi renkte bitmesine izin verir?
2. Beşgen oyununda $0, 1, 2, 3, 4$ köşelerindeki tam sayılar $1000, 1011, 0, 0, 0$'dır. Oyun hangi köşede kazanılabilir?
3. MUII, MIIIIII ve MUUU dizgilerinden hangilerini @prop:ivt-miu eler?
:::
