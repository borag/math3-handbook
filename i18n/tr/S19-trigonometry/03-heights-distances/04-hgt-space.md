---
title: "Uzayda üçgenler ve Dünya'nın büyüklüğü"
source: content/S19-trigonometry/03-heights-distances/04-hgt-space.md
source_hash: "d35a5c4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yükseklik ve uzaklık problemlerinin çoğu tek bir düzlemde değildir. Bir kule farklı yönlerdeki iki noktadan görülür ya da bir çatı iki yönde eğimlidir. Yöntem aynı kalır: dik üçgenleri tek tek bulun, her biri kendi düzleminde olsun.

## Bir doğru ve bir düzlem

Düşey bir kule düz bir zemin üzerinde duruyor. Zemindeki bir $A$ noktasından kulenin tepesi $P$'ye giden doğru eğik bir doğrudur. Kulenin ayağı $F$, zeminde $P$'nin altındaki noktadır. $P$'nin $A$'dan yükselme açısı, $PAF$ açısıdır.

::: definition def:hgt-line-plane (Bir doğru ile bir düzlem arasındaki açı)
Bir doğru bir düzlemi $A$ noktasında kessin ve $P$ doğrunun başka bir noktası olsun. $F$, $P$'den düzleme indirilen dikmenin ayağı olsun. $F \ne A$ ise $PAF$ açısı, doğrunun düzlemle yaptığı açıdır; kısaca doğrunun **düzlemle yaptığı açı**dır. $F = A$ ise doğru düzleme diktir ve açı $90^\circ$'dir.
:::

Açı, $P$'nin doğru üzerindeki seçimine bağlı değildir. Başka bir $P'$ noktası, $AF$ doğrusu üzerinde bir $F'$ ayağı verir ve $AFP$ ile $AF'P'$ dik üçgenleri benzerdir. Yani bir yükselme açısı, görüş doğrusu ile yatay düzlem arasındaki açıdır.

$PF$ dikmesi, düzlemde $F$'den geçen her doğruya diktir. Bu yüzden düzlemdeki bir $X$ noktası için her $PFX$ üçgeninin $F$'de bir dik açısı vardır. Bu bilgi, aşağıdaki örneklerdeki dik üçgenleri verir.

## İki yönden görülen bir kule

@fig:hgt-space içinde bir kule, güneyindeki bir noktadan ve doğusundaki bir noktadan görülüyor.

::: figure fig:hgt-space {fig=s19-hgt-space width=0.6}
Düz bir zemin üzerinde düşey bir $FP$ kulesi. $A$ noktası $F$'nin tam güneyinde, $B$ noktası tam doğusundadır. $AFP$, $BFP$ ve $AFB$ açıları dik açıdır.
:::

::: example ex:hgt-tower-space (İki gözlemci)
Bir kulenin ayağı $F$'nin 50 m tam güneyindeki $A$ noktasından, tepe $P$'nin yükselme açısı $38^\circ$'dir. $F$'nin tam doğusundaki bir $B$ noktasından $P$'nin yükselme açısı $26^\circ$'dir. Kulenin yüksekliğini ve $AB$ uzaklığını bulun.

@fig:hgt-space içindeki resme bakın. $AFP$ üçgeni düşey bir düzlemdedir ve dik açısı $F$'dedir. Böylece yükseklik $h = FP = 50 \tan 38^\circ \approx 39.06$ m olur. $BFP$ üçgeni başka bir düşey düzlemdedir ve dik açısı $F$'dedir. Böylece $FB = \frac{h}{\tan 26^\circ} \approx 80.09$ m olur. Üçüncü üçgen $AFB$ zemindedir. Güney ve doğu $F$'de bir dik açı yapar, bu yüzden $AB = \sqrt{50^2 + 80.09^2} \approx 94.42$ m olur.
:::

Üç dik üçgenin her biri kendi düzlemindedir. Her birini uzaydaki çizimin yanına düz olarak çizin ve üzerine bilinen uzunlukları yazın.

## Bir piramidin yüzleri ve ayrıtları

::: example ex:hgt-pyramid (Büyük Piramit)
Bir piramidin tabanı kenarı 230 m olan bir karedir ve tepesi $P$, tabanın $O$ merkezinin 146 m üstündedir. Bir yüz ile taban arasındaki açıyı ve bir ayrıt ile taban arasındaki açıyı bulun.

$M$, tabanın bir kenarının orta noktası olsun. O zaman $OM = 115$ m olur. $PM$ doğrusu yüz üzerinde kenara dik olarak yukarı çıkar ve yüzdeki en dik doğrudur. Bu doğru ile taban arasındaki açıyı, yüz ile taban arasındaki açı olarak alırız. Bu, $POM$ dik üçgenindeki $PMO$ açısıdır. Böylece $\tan \angle PMO = \frac{146}{115}$ olur ve açı yaklaşık $51.77^\circ$'dir.

$C$, tabanın bir köşesi olsun. $OC$ uzaklığı karenin köşegeninin yarısıdır: $115\sqrt2 \approx 162.63$ m. $PC$ ayrıtı ile taban arasındaki açı, $\tan \angle PCO = \frac{146}{162.63}$ olan $PCO$ açısıdır. Böylece bu açı yaklaşık $41.91^\circ$'dir.
:::

$OC > OM$ olduğu için ayrıt, yüzden daha az diktir. Bir ayrıt boyunca tırmanan kişi, bir yüzün ortasından dosdoğru tırmanan kişiden daha yavaş yükselir.

## Ufuk ne kadar uzakta

Dünya'nın yüzeyi, yarıçapı $R \approx 6371$ km olan bir küreye yakındır. Deniz kıyısındaki bir kişi denizi ufka kadar görür. Ufka giden görüş doğrusu, @fig:hgt-horizon içindeki gibi küreye teğettir.

::: figure fig:hgt-horizon {fig=s19-hgt-horizon width=0.55}
Dünya'nın $O$ merkezinden geçen bir kesit. $M$ noktası yüzeyden $h$ yüksekliktedir. $MH$ doğrusu çembere $H$'de teğettir, bu yüzden $OH \perp MH$. Ufkun $M$'den alçalma açısı $\theta$, $MOH$ açısına eşittir.
:::

::: example ex:hgt-horizon (Ufka olan uzaklık)
Bir kişinin gözü denizden $h$ yüksekliktedir. @fig:hgt-horizon içinde $MH$ teğeti $OH$ yarıçapına diktir (@thm:cir-tangent-radius). $OHM$ üçgeninde Pisagor bağıntısı şunu verir:
$$ MH^2 = (R + h)^2 - R^2 = 2Rh + h^2 . $$
$h$, $R$'nin yanında küçük olduğunda $h^2$ terimi çok küçüktür ve $MH \approx \sqrt{2Rh}$ olur. Denizden 1.7 m yüksekteki bir göz için $h = 0.0017$ km'dir ve $MH \approx \sqrt{2 \cdot 6371 \cdot 0.0017} \approx 4.65$ km olur.
:::

## Dünya'yı ölçmek

Ufuk, Dünya'yı ölçmenin bir yolunu da verir. Bir dağın tepesi $M$'den ufuk, yataydan biraz aşağıdadır. Bu $\theta$ açısı, ufkun alçalma açısıdır.

::: example ex:hgt-earth (Bir dağdan Dünya'nın yarıçapı)
$M$'deki yatay doğru $OM$'ye diktir ve $MH$ de $OH$'ye diktir. Bu yüzden $M$'deki iki doğru arasındaki açı, merkezdeki $MOH$ açısına eşittir: ikisi de $90^\circ - \angle OMH$'dır. $OHM$ dik üçgeninde şu eşitlik vardır:
$$ \cos \theta = \frac{OH}{OM} = \frac{R}{R + h} . $$
$R$ için çözelim: $R \cos \theta + h \cos \theta = R$, buradan şu bulunur:
$$ R = \frac{h \cos \theta}{1 - \cos \theta} . $$
$h = 1$ km olan ve alçalma açısı $\theta = 1.00^\circ$ olan bir dağ için bu, $R \approx 6565$ km verir.
:::

Bu yöntem, ölçülen açıya duyarlıdır. $\theta = 1.01^\circ$ için formül $R \approx 6435$ km, $\theta = 0.99^\circ$ için $R \approx 6698$ km verir. 0.01 derecelik bir hata $R$'yi $\%2$ değiştirir. Nedeni yine küçük bir farktır: $1 - \cos \theta$ sıfıra yakındır. Hava da yere yakın yerlerde ışığı büker ve bu alçalma açısını değiştirir. Bu yüzden yöntem Dünya'nın büyüklüğünü verir, ama çok basamağa kadar değil.

::: check chk:hgt-space
1. @ex:hgt-tower-space içinde, kulenin tepesinin $AB$'nin orta noktasından yükselme açısını bulun.
2. Bir küpün ayrıtı 1'dir. Küpün bir cisim köşegeni ile tabanı arasındaki açıyı bulun.
3. Denizden 100 m yüksekteki bir kulenin tepesinden bir kişi ne kadar uzağı görebilir?
:::
