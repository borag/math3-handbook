---
title: "Sıçrayan toplar ve tekrarlanan dozlar"
source: content/S20-sequences-and-series/11-infinite-geometric-series/04-igs-bounce.md
source_hash: "91ce5381"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4'te bir top 2 m yükseklikten düştü ve her sıçramadan sonra düştüğü yüksekliğin $\frac34$'ü kadar yükseldi. Modelde top sonsuza dek sıçrıyor. Top sonsuz uzunlukta bir yol mu alır? Sonsuz bir süre boyunca mı sıçrar?

## Topun aldığı yol

::: example ex:igs-ball (14 metre)
Top 2 m düşer. Sonra 1.5 m yükselir ve 1.5 m düşer, 1.125 m yükselir ve 1.125 m düşer ve bu böyle sürer. İlk düşüşten sonraki her yükseklik iki kez sayılır. $1.5, 1.125, \dots$ yükseklikleri, $a = 1.5$ ve $r = \frac34$ olan bir geometrik seri oluşturur. Bu yüzden toplam yol şudur (@fig:igs-bounce):
$$ 2 + 2\left(1.5 + 1.125 + \dots\right) = 2 + 2 \cdot \frac{1.5}{1 - \frac34} = 2 + 2 \cdot 6 = 14 \text{ m}. $$
:::

::: figure fig:igs-bounce {fig=s20-igs-bounce width=0.95}
İlk sekiz sıçramada topun zamana göre yüksekliği. Her yay, bir öncekinin $\frac34$'ü kadar yüksektir ve süresi bir öncekinin yaklaşık $0.87$ katıdır. Top toplam 14 m yol alır ve sıçramalar yaklaşık $8.9$ s sonra biter.
:::

İlk düşüş iki kez sayılmaz, bu yüzden bütün yol için formülde $a = 2$ koymayın. Güvenli bir yol, ilk birkaç uzaklığı $2 + 1.5 + 1.5 + 1.125 + 1.125 + \dots$ diye yazmak ve geometrik seriyi bunların içinde bulmaktır.

## Sıçramaların süresi

Fizikten bilindiği gibi, durgun hâlden $h$ metre düşen bir top için gereken süre, havayı ihmal edersek, $g \approx 9.8$ m/s² olmak üzere $\sqrt{2h/g}$ saniyedir. Top bir sıçramadan sonra $h$ metre yükselmek için de aynı süreye ihtiyaç duyar. Yükseklikler $\frac34$ çarpanıyla küçüldüğü için süreler $q = \sqrt{3/4} \approx 0.866$ çarpanıyla küçülür.

::: example ex:igs-ball-time (Sıçramalar biter)
İlk düşüş $t_0 = \sqrt{4/9.8} \approx 0.639$ s sürer. Ondan sonraki her sıçrama, bir düşüşün süresinin iki katı kadar sürer. Böylece sıçramalar $2t_0q$, $2t_0q^2$ ve benzeri sürelerde biter. Toplam süre şudur:
$$ t_0 + 2t_0\left(q + q^2 + \dots\right) = t_0\left(1 + \frac{2q}{1 - q}\right) \approx 0.639 \cdot 13.93 \approx 8.9 \text{ s}. $$
:::

Demek ki modelde top 9 s'den kısa bir sürede sonsuz sayıda sıçrar ve sonra durur. $q \approx 0.866$ oranı 1'e yakındır, bu yüzden süre serisi yavaş toplanır, ama $q < 1$ olduğu için bir toplamı vardır. Gerçek bir top daha erken durur, çünkü çok küçük sıçramalarda model geçerliliğini yitirir.

## Tekrarlanan dozlar

Bir ilaç vücuttan yavaş yavaş atılır. Bir hastanın her sabah 80 mg aldığını ve vücudun bir günde içindeki ilacın yarısını attığını düşünün. İlk dozdan sonra 80 mg vardır. İkinci dozdan sonra $40 + 80 = 120$ mg, üçüncüden sonra $60 + 80 = 140$ mg vardır ve böyle sürer (@fig:igs-dose).

::: figure fig:igs-dose {fig=s20-igs-dose width=0.95}
Her sabah 80 mg alınıp bir günde yarısı atıldığında, on gün boyunca vücuttaki ilacın kütlesi. Her sıçrama bir dozdur. $80, 120, 140, \dots$ zirveleri 160 mg'deki kesikli çizgiye yaklaşır, her dozdan önceki en düşük değerler ise 80 mg'ye yaklaşır.
:::

$n$. günün dozundan hemen sonra vücutta yeni doz, önceki dozun yarısı, ondan önceki dozun dörtte biri ve böyle ilk doza kadar geri giden miktarlar bulunur. Yani vücutta $80\left(1 + \frac12 + \dots + \frac{1}{2^{n-1}}\right)$ mg vardır. Bunlar, toplamı $\frac{80}{1 - \frac12} = 160$ olan bir geometrik serinin kısmi toplamlarıdır.

::: proposition prop:igs-dose (Tekrarlanan dozların düzeyi)
Bir $D$ dozu eşit zaman aralıklarıyla alınıyor ve bir aralıkta vücut ilacın $f$ kesrini tutuyor; burada $0 < f < 1$ olur. O zaman $n$. dozdan hemen sonra vücutta $D \cdot \frac{1 - f^n}{1 - f}$ bulunur. Bu miktarlar artar ve $\frac{D}{1 - f}$ değerinin altında kalır, ayrıca ona istediğimiz kadar yaklaşır. Her dozdan hemen önce vücutta, önceki dozdan sonraki miktarın $f$ katı bulunur.
:::

::: proof
$n$. dozdan hemen sonra $n$. dozun hepsi oradadır. $n - 1$. doz bir aralık boyunca tutulmuştur, bu yüzden ondan $fD$ kalır. $n - k$. doz $k$ aralık boyunca tutulmuştur, bu yüzden ondan $f^kD$ kalır. @thm:gsm-sum gereğince toplam $D\left(1 + f + \dots + f^{n-1}\right) = D \cdot \frac{1 - f^n}{1 - f}$ olur. $0 < f^n < 1$ olduğundan ve $f^n$, $n$ ile küçüldüğünden miktarlar artar ve $\frac{D}{1 - f}$ değerinin altında kalır. @thm:gsq-size gereğince $\frac{Df^n}{1 - f}$ farkı her pozitif sayıdan küçük olur.
:::

Bölüm 7 aynı düzeyi başka bir yoldan buldu. Her dozdan sonraki miktar $a_{n+1} = fa_n + D$ kuralına uyar ve bu kuralın sabit noktası $p = \frac{D}{1 - f}$ olur (@prop:rcs-linear). İndirgeme bağıntısı her seferinde bir güne bakar. Seri ise her doza bakar ve onu günler boyunca izler.

::: example ex:igs-loading (Daha büyük bir ilk doz)
Bir doktor her dozdan hemen sonra 300 mg düzeyini istiyor ve vücut bir doz aralığında ilacın $f = 0.4$ kesrini tutuyor. Doz $D = 300(1 - 0.4) = 180$ mg olmalıdır. Baştan 180 mg ile düzey 300 mg'ye ancak yavaş yavaş ulaşır: 180, 252, 280.8, .... 300 mg'lik bir ilk doz düzeyi hemen verir: bir aralık sonra $0.4 \cdot 300 = 120$ mg kalır ve $120 + 180 = 300$ mg yine elde edilir.
:::

::: check chk:igs-bounce
1. Bir top 3 m yükseklikten düşüyor ve her düşüşün $\%60$'ı kadar yükseliyor. Toplam yolu bulun.
2. Doz modelinde her 8 saatte bir 50 mg alınıyor ve 8 saat sonra bunun $\%70$'i kalıyor. Her dozdan sonraki miktarlar hangi düzeye yaklaşır? Her dozdan önceki miktarlar hangi düzeye yaklaşır?
:::
