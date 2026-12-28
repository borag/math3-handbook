---
title: "İki açı ve bir uzaklık"
source: content/S19-trigonometry/03-heights-distances/02-hgt-two-angles.md
source_hash: "7b5b0e2d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@ex:hgt-tree örneğinde ağacın dibine yürüyüp uzaklığı ölçebiliyorduk. @fig:hgt-opening içindeki kule bir nehrin karşı kıyısında durur, bu yüzden dibine ulaşılamaz. O zaman tek bir açı yetmez: nehre yakın alçak bir kule ile nehirden uzak yüksek bir kule aynı açıyı verebilir. İkinci bir ölçüme ihtiyacımız var.

## Bir doğru boyunca geriye yürümek

Tepenin yükselme açısını, dibiyle aynı doğru üzerinde bulunan iki $A$ ve $B$ noktasından ölçün ve $AB$ uzaklığını ölçün (@fig:hgt-two-angles). Daha yakın olan $B$ noktası daha büyük açıyı verir.

::: figure fig:hgt-two-angles {fig=s19-hgt-two-angles width=0.85}
Yüksekliği $h$ olan bir cismin tepesi $P$, düz zemindeki dibi $F$. $A$ ve $B$ noktaları $F$ ile aynı doğru üzerindedir ve $AB = d$. $A$ noktasından $P$'nin yükselme açısı $\alpha$, $B$ noktasından $\beta$'dır ve $\alpha < \beta$.
:::

::: proposition prop:hgt-two-angles (İki açıdan bir yükseklik)
@fig:hgt-two-angles içinde, $0^\circ < \alpha < \beta < 90^\circ$ iken şu eşitlik geçerlidir:
$$ h = \frac{d \tan \alpha \tan \beta}{\tan \beta - \tan \alpha} . $$ {#eq:hgt-two-angles}
:::

::: proof
$AFP$ ve $BFP$ üçgenlerinin $F$ köşesinde dik açısı ve ortak $FP = h$ kenarı vardır. $BFP$ üçgeninde $\tan \beta = \frac{h}{FB}$ olduğundan $FB = \frac{h}{\tan \beta}$ olur. $AFP$ üçgeninde de aynı biçimde $FA = \frac{h}{\tan \alpha}$ olur. $B$, $A$ ile $F$ arasında olduğu için $FA - FB = d$ olur:
$$ \frac{h}{\tan \alpha} - \frac{h}{\tan \beta} = d, \qquad h \cdot \frac{\tan \beta - \tan \alpha}{\tan \alpha \tan \beta} = d . $$
$\alpha < \beta$ olduğundan $\tan \alpha < \tan \beta$ olur (@prop:rtt-increasing), bu yüzden $\tan \beta - \tan \alpha$ ile bölebiliriz. Bu, formülü verir.
:::

@eq:hgt-two-angles denklemini ezberlemeniz gerekmez. Bir problemde $FA = \frac{h}{\tan \alpha}$ ve $FB = \frac{h}{\tan \beta}$ denklemlerini yazın ve çözün. İspat yolu gösterir.

::: example ex:hgt-thirty (30° ve 60° açıları)
$A$ noktasından bir kulenin tepesinin yükselme açısı $30^\circ$'dir. Kuleye doğru 20 m yürüdükten sonra bu açı $60^\circ$ olur. O zaman şunu buluruz:
$$ h = \frac{20 \cdot \frac{\sqrt3}{3} \cdot \sqrt3}{\sqrt3 - \frac{\sqrt3}{3}} = \frac{20}{\frac{2\sqrt3}{3}} = 10\sqrt3 \approx 17.32 \text{ m}. $$
Bu, Bölüm 2'deki @ex:spa-two-angles örneğidir. Orada aynı cevabı bir ikizkenar üçgenle bulmuştuk.
:::

::: example ex:hgt-river (Bir nehrin genişliği)
Bir nehrin karşı kıyısında bir ağaç duruyor. Ağacın karşısındaki, yakın kıyıda bulunan bir $B$ noktasından ağacın tepesinin yükselme açısı $40^\circ$'dir. Nehirden 15 m daha uzakta, aynı doğru üzerindeki bir $A$ noktasından bu açı $28^\circ$'dir. Ağacın yüksekliğini ve nehrin genişliğini bulun.

$d = 15$, $\alpha = 28^\circ$ ve $\beta = 40^\circ$ için @eq:hgt-two-angles denkleminden şunu buluruz:
$$ h = \frac{15 \tan 28^\circ \tan 40^\circ}{\tan 40^\circ - \tan 28^\circ} \approx \frac{15 \cdot 0.5317 \cdot 0.8391}{0.3074} \approx 21.77 \text{ m}. $$
Nehrin genişliği $FB = \frac{h}{\tan 40^\circ} \approx 25.95$ m'dir. Bu adımda $h$'nin yuvarlanmış değerini değil, tam değerini kullandık.
:::

## Aynı noktadan iki açı

Bazen iki açı tek bir noktadan, biri ötekinin üstünde duran iki nesneye bakılarak ölçülür.

::: example ex:hgt-flagpole (Bir binanın üstündeki bayrak direği)
Bir binanın çatısında bir bayrak direği duruyor. Binadan 40 m uzaktaki bir noktadan binanın tepesinin yükselme açısı $35^\circ$, bayrak direğinin tepesinin yükselme açısı $41^\circ$'dir. Bayrak direği kaç metre uzunluğundadır?

İki tepe de aynı dibin üstündedir ve yatay uzaklık 40 m'dir. Binanın tepesi gözün $40 \tan 35^\circ$ kadar yukarısındadır, direğin tepesi ise gözün $40 \tan 41^\circ$ kadar yukarısındadır. Direk bu ikisinin farkıdır:
$$ 40 (\tan 41^\circ - \tan 35^\circ) \approx 40 (0.8693 - 0.7002) \approx 6.76 \text{ m}. $$
Gözün yüksekliği burada önem taşımaz, çünkü sadeleşir.
:::

## Açılardaki hatalar nasıl yayılır

Bir klinometre bir açıyı yaklaşık bir derece duyarlıkla ölçer. Yükseklikteki hata ne kadar büyüktür? @ex:hgt-river örneğini alın ve yalnızca $A$ noktasındaki açıyı değiştirin.

| $\alpha$ | $27^\circ$ | $28^\circ$ | $29^\circ$ |
|---|---|---|---|
| $h$ (m) | 19.46 | 21.77 | 24.50 |

Bir derecelik hata yüksekliği $\%10$'dan fazla değiştirir. Nedeni @eq:hgt-two-angles denkleminin paydasındadır. İki açı birbirine yakın olduğunda $\tan \beta - \tan \alpha$ farkı küçüktür ve payda çok küçükken paydadaki küçük bir hata, bölümde büyük bir hataya yol açar.

::: pitfall pit:hgt-close-angles (Birbirine çok yakın noktalar)
$A$ ve $B$ birbirine yakınsa iki açı neredeyse eşit olur ve sonuç güvenilmez çıkar. Noktaları, açılar en az $10^\circ$ farklı olacak biçimde seçin. Her açıyı birkaç kez ölçün ve aritmetik ortalamayı kullanın.
:::

::: check chk:hgt-two-angles
1. $A$ noktasından bir uçurum tepesinin yükselme açısı $20^\circ$, 50 m daha yakın olan $B$ noktasından $35^\circ$'dir. Uçurumun yüksekliğini bulun.
2. @fig:hgt-two-angles içinde $AF$ uzaklığını $d$, $\alpha$ ve $\beta$ ile bulun.
3. Bir sütunun üstünde 3 m boyunda bir heykel duruyor. Zemindeki bir noktadan heykelin tepesinin yükselme açısı $50^\circ$, heykelin dibinin yükselme açısı $45^\circ$'dir. Nokta sütundan kaç metre uzaktadır?
:::
