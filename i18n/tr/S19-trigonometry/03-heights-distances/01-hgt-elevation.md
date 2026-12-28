---
title: "Yükselme ve alçalma açıları"
source: content/S19-trigonometry/03-heights-distances/01-hgt-elevation.md
source_hash: "66b84643"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ağacın yüksekliğini bulmak için ağaçtan bilinen bir uzaklıkta durun ve tek bir açıyı ölçün. Bu kısımda ölçtüğümüz açılara ad veriyoruz ve onları ölçmek için basit bir araç yapıyoruz.

## Yukarı bakmak ve aşağı bakmak

Bir gözlemcinin gözünden bir cisme giden doğruya görüş doğrusu denir. Gözden geçen yatay doğru, zeminle paraleldir. Cisim gözden yüksekteyse gözlemci yukarı bakar. Cisim gözden alçaktaysa gözlemci aşağı bakar.

::: definition def:hgt-elevation (Yükselme açısı ve alçalma açısı)
$E$ bir gözlemcinin gözü, $T$ bir cisim olsun. $T$, $E$'den geçen yatay doğrunun yukarısındaysa bu yatay doğru ile $ET$ görüş doğrusu arasındaki açı, $T$'nin $E$'den **yükselme açısı**dır. $T$ yatay doğrunun aşağısındaysa bu açı, $T$'nin $E$'den **alçalma açısı**dır.
:::

İki açı da yataydan ölçülür, hiçbir zaman düşeyden ölçülmez. İkisi de $0^\circ$ ile $90^\circ$ arasındadır. @fig:hgt-elevation ikisini de gösteriyor.

::: figure fig:hgt-elevation {fig=s19-hgt-elevation width=1}
(a) Yerden 1.6 m yüksekteki bir göz, 25 m uzaktaki bir ağacın tepesini $32^\circ$ yükselme açısıyla görür. (b) 80 m yüksekliğindeki bir uçurumun $C$ tepesinden bir $B$ teknesinin alçalma açısı $12^\circ$'dir. Tekneden $C$'nin yükselme açısı da $12^\circ$'dir.
:::

::: example ex:hgt-tree (Bir ağacın yüksekliği)
Bir kişi düz zeminde bir ağaçtan 25 m uzakta duruyor ve ağacın tepesini $32^\circ$ yükselme açısıyla görüyor. Kişinin gözü yerden 1.6 m yüksekte. Ağaç kaç metre yüksekliğindedir?

@fig:hgt-elevation (a) içindeki resme bakın. Gözden geçen yatay doğru ağaca yerden 1.6 m yükseklikte değer. Bu doğrunun yukarısındaki dik üçgenin bir açısı $32^\circ$, komşu kenarı 25 m'dir. Karşı kenarı $25 \tan 32^\circ \approx 15.62$ m'dir. Ağaç yaklaşık $15.62 + 1.6 = 17.22$ m yüksekliğindedir.
:::

::: pitfall pit:hgt-eye (Gözün yüksekliği)
Açı gözde ölçülür, ayakta değil. Bu yüzden dik üçgen gözün yüksekliğinden başlar ve sonunda bu yüksekliği eklemeniz gerekir. @ex:hgt-tree örneğinde bunu unutursanız cevap 1.6 m eksik çıkar.
:::

## Karşılıklı yükselme ve alçalma açıları eşittir

::: proposition prop:hgt-equal (Yükselme ve alçalma)
$A$ ve $B$ iki nokta olsun ve $A$, $B$'den yüksekte olsun. $B$'nin $A$'dan alçalma açısı, $A$'nın $B$'den yükselme açısına eşittir.
:::

::: proof
$A$'dan ve $B$'den geçen yatay doğrular, $AB$ doğrusuyla aynı düşey düzlemdedir ve paraleldir. $AB$ doğrusu ikisini de keser. $A$'daki alçalma açısı ile $B$'deki yükselme açısı, bu paralel doğrularda iç ters açılardır, @fig:hgt-elevation (b) içindeki gibi. Bu yüzden eşittir (@thm:pll-parallel-alternate).
:::

Yani bir problem yüksek bir noktadan alçalma açısı verdiğinde, aynı açıyı alçak noktaya, dik üçgenin içine koyabilirsiniz.

::: example ex:hgt-cliff (Uçurumdan görülen bir tekne)
Denizden 80 m yüksekteki bir uçurumun tepesinden bir teknenin alçalma açısı $12^\circ$'dir. Tekne uçurumun eteğinden ne kadar uzaktadır?

@prop:hgt-equal gereği, uçurumun tepesinin tekneden yükselme açısı $12^\circ$'dir. Düşey kenarı 80 m olan dik üçgende $12^\circ$'nin komşu kenarı $x$ uzaklığıdır. Böylece $\tan 12^\circ = \frac{80}{x}$ ve $x = \frac{80}{\tan 12^\circ} \approx 376.4$ m olur.
:::

::: example ex:hgt-sun (Güneşin yükselme açısı)
30 m yüksekliğindeki bir bina düz zeminde 45 m uzunluğunda bir gölge düşürüyor. Güneşin binanın tepesinden geçen ışını gölgenin ucunda biter. Bu yüzden güneşin yükselme açısı $\alpha$ için $\tan \alpha = \frac{30}{45} = \frac23$ ve $\alpha \approx 33.69^\circ$ olur.
:::

## Açıölçer ve bir iplik

Bir yükselme açısını açıölçer, bir iplik ve küçük bir ağırlıkla ölçebilirsiniz. İpliği açıölçerin merkezine bağlayın ve ucuna ağırlığı asın. Açıölçerin düz kenarı boyunca ağacın tepesine bakın. İplik düşey asılır. İpliğin açıölçerin $90^\circ$ işaretiyle yaptığı açıyı okuyun (@fig:hgt-clinometer). Bu türden bir araca klinometre denir.

::: figure fig:hgt-clinometer {fig=s19-hgt-clinometer width=0.55}
Görüş doğrusu boyunca yataydan $\alpha$ açısıyla yukarı eğilmiş bir açıölçer. İplik merkezden düşey asılır. İplik ile $90^\circ$ işareti aynı $\alpha$ açısını yapar.
:::

Bu neden işe yarar? $90^\circ$ işareti düz kenara diktir, iplik de yataya diktir. Düz kenarı ve $90^\circ$ işaretini birlikte yataydan $\alpha$ açısı kadar çevirin. O zaman $90^\circ$ işareti düşeyle $\alpha$ açısı yapar. Yani iplik ile işaret arasındaki açı yükselme açısıdır. Çoğu açıölçerde ipliğin skalayı kestiği yerdeki sayıyı okursunuz. Bu sayı $90^\circ - \alpha$ ya da $90^\circ + \alpha$ olur, bu yüzden $90^\circ$'yi çıkarın ya da sayıyı $90^\circ$'den çıkarın.

El yapımı bir klinometre yaklaşık bir derece duyarlıkla ölçer. Böyle bir hatanın sonucu nasıl değiştirdiğini Kısım 2 gösterir.

::: check chk:hgt-elevation
1. Bir bayrak direğinin eteğinden 40 m uzaktaki bir noktadan direğin tepesinin yükselme açısı $27^\circ$'dir. Göz yerden 1.5 m yüksektedir. Bayrak direği kaç metre yüksekliğindedir?
2. 1200 m yükseklikteki bir pilot bir havalimanını $8^\circ$ alçalma açısıyla görüyor. Zemin boyunca ölçülürse uçak havalimanından ne kadar uzaktadır?
3. Güneşin yükselme açısı $45^\circ$'dir. 3 m yüksekliğindeki bir direğin gölgesi kaç metre uzunluğundadır?
:::
