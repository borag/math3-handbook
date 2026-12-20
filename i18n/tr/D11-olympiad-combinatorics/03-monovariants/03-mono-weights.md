---
title: Ağırlıklar ve potansiyeller
source: content/D11-olympiad-combinatorics/03-monovariants/03-mono-weights.md
source_hash: "0cad5c5c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir monovaryant, bir durumun erişilemez olduğunu da ispatlayabilir. $f$ hiç artmıyorsa ve $f$ başlangıçta hedefteki değerinden küçükse, hiçbir hamle dizisi oraya götürmez. Bu, @prop:ivt-unreachable testinin eşitlik yerine eşitsizlikle yazılmış hâlidir. En ünlü kullanımı, J. H. Conway'in 1961'de bulduğu bir bulmacadır.

## Conway'in askerleri

Karelerden oluşan sonsuz bir tahtanın üzerinden yatay bir doğru çizin. Askerler doğrunun altındaki bazı karelerde durur: her karede en çok bir asker vardır ve toplamda sonlu sayıdadırlar. Bir asker, pul solitere oyunundaki gibi hareket eder: solundaki, sağındaki, üstündeki ya da altındaki bir karede duran bir askerin üzerinden atlar ve ötesindeki boş kareye iner. Üzerinden atlanan asker tahtadan çıkar. Amaç, bir askeri doğrunun mümkün olduğunca yukarısına çıkarmaktır.

Doğrunun üstündeki ilk satıra 1. satır, sonrakine 2. satır deyin, böyle devam edin. 1. satıra iki asker ulaşır: biri ötekinin altında durur ve alttaki asker onun üzerinden yukarı atlar. 2. satıra dört asker, 3. satıra sekiz asker, 4. satıra yirmi asker ulaşır [@berlekamp2004, Bölüm 23]. Bu sayılar mümkün olan en küçük sayılardır. Ne kadar büyük olursa olsun hiçbir ordu 5. satıra ulaşamaz.

::: proposition prop:mono-conway (Conway'in askerleri)
Doğrunun altındaki hiçbir sonlu asker kümesi bir askeri 5. satıra çıkaramaz.
:::

Plan, her kareye bir ağırlık vermektir. Böylece asker bulunan karelerin toplam ağırlığı hiç artmaz. Sonra ordunun başlangıçta çok az ağırlıkla başladığını göstereriz.

## Bir karenin ağırlığı

Hedef olarak 5. satırda bir $T$ karesi seçin. Bir $Q$ karesi için $d(Q)$, her adımda bir kare sola, sağa, yukarı ya da aşağı giderek $Q$'dan $T$'ye kaç adımda varıldığını göstersin. Yani $d(Q)$, yatay uzaklık artı dikey uzaklıktır. $0 < x < 1$ olacak şekilde bir $x$ sayısı seçin ve $Q$ karesine $x^{d(Q)}$ ağırlığını verin. Hedefin ağırlığı $x^0 = 1$'dir ve $T$'den uzak karelerin ağırlıkları küçüktür. @fig:mono-conway, $T$ çevresindeki uzaklıkları gösteriyor.

::: figure fig:mono-conway {fig=d11-mono-conway}
Conway'in askerleri. Askerler kalın doğrunun altındaki gölgeli kareleri doldurur ve hedef $T$ 5. satırdadır. Her kare, $T$'ye olan $d$ uzaklığını gösterir ve ağırlığı $x = (\sqrt5 - 1)/2$ için $x^d$'dir. Doğrunun hemen altındaki karelerde $d \ge 5$'tir.
:::

$W$, asker bulunan karelerin toplam ağırlığı olsun. Bir atlayış, bir askeri düz bir çizgi üzerinde iki kare taşır ve aradaki askeri kaldırır. Bir doğru boyunca $T$'ye uzaklık her karede 1 değişir. Bu yüzden bir atlayış, ilgili üç karenin uzaklıklarına göre üç biçimden birindedir.

- $T$'ye doğru: atlayan asker $d$ uzaklığındadır, üzerinden atladığı asker $d - 1$ uzaklığındadır ve $d - 2$ uzaklığına iner. $x^d + x^{d-1}$ ağırlığı gider ve $x^{d-2}$ gelir.
- $T$'den uzağa: uzaklıklar $d$, $d + 1$ ve $d + 2$'dir. $x^d + x^{d+1}$ ağırlığı gider ve $x^{d+2}$ gelir.
- $T$'nin sütununu ya da satırını aşarak: uzaklıklar $d$, $d - 1$ ve $d$'dir. $x^d + x^{d-1}$ ağırlığı gider ve $x^d$ gelir, yani $W$, $x^{d-1}$ kadar düşer.

$W$'nin hiç artmamasını istiyoruz. $T$'ye doğru atlayış tehlikeli olandır, çünkü bir askeri yaklaştırır. $x$'i, bu atlayış $W$'yi sabit tutacak biçimde seçin: $x^{d-2} = x^d + x^{d-1}$, yani
$$ x^2 + x = 1 . $$
Pozitif kök $x = (\sqrt5 - 1)/2 \approx 0.618$'dir. Bu, $1/\varphi = \varphi - 1$ değeridir. Burada $\varphi = (1 + \sqrt5)/2$, D1'deki [[golden-ratio|altın orandır]]. Bu $x$ ile $T$'den uzağa bir atlayış $W$'yi $x^{d+2} - x^d - x^{d+1} = x^{d+2} - x^{d-1} < 0$ kadar değiştirir, çünkü $x^d + x^{d+1} = x^{d-1}(x + x^2) = x^{d-1}$'dir. Demek ki hiçbir atlayış $W$'yi artırmaz ve $W$ bir monovaryanttır.

## Yarı düzlemin ağırlığı

Bir asker $T$'ye ulaşırsa, $T$ karesinin ağırlığı 1 olduğu için o anda $W \ge 1$ olur. Yani başlangıçta $W \ge 1$ olmalıdır. Şimdi her sonlu ordu için başlangıçta $W < 1$ olduğunu gösteriyoruz.

Doğrunun altındaki bütün karelerin ağırlıklarını toplayın. $T$'nin sütununu 0. sütun alın. Doğrunun altındaki en üst satırda 0. sütundaki karenin uzaklığı 5'tir, $c$ sütunundaki karenin uzaklığı ise $5 + \lvert c \rvert$'dir. Geometrik serinin toplamından, bu satırın ağırlığı şudur:
$$ x^5 \left(1 + 2x + 2x^2 + 2x^3 + \cdots\right) = x^5 \left(1 + \frac{2x}{1 - x}\right) = x^5 \cdot \frac{1 + x}{1 - x} , $$
Daha aşağıdaki her satır, bütün uzaklıklara 1 ekler, yani bir üstteki satırın ağırlığının $x$ katı kadar ağırlığa sahiptir. Doğrunun altındaki bütün yarı düzlemin ağırlığı şudur:
$$ x^5 \cdot \frac{1 + x}{1 - x} \cdot \left(1 + x + x^2 + \cdots\right) = \frac{x^5 (1 + x)}{(1 - x)^2} . $$
Şimdi $x^2 + x = 1$ eşitliğini iki kez kullanın: $1 - x = x^2$ ve $x(1 + x) = 1$, yani $1 + x = 1/x$. Yarı düzlemin ağırlığı şudur:
$$ \frac{x^5 \cdot x^{-1}}{x^4} = 1 . $$

::: proof
(@prop:mono-conway için.) Sonlu bir ordu, yarı düzlemin yalnızca sonlu sayıda karesini doldurur ve boş karelerin ağırlığı pozitiftir. Bu yüzden ordunun ağırlığı $W_0$, bütün yarı düzlemin ağırlığı olan 1'den küçüktür. Hiçbir atlayış $W$'yi artırmaz, bu yüzden her anda $W \le W_0 < 1$'dir. $T$ üzerinde bir asker olsaydı $W \ge 1$ olurdu. Demek ki hiçbir asker $T$'ye ulaşamaz. 5. satırın her karesi hedef olabilir, bu yüzden hiçbir asker 5. satıra ulaşamaz.
:::

Argüman 5. satırda bir nedenle durur. 4. satırda bir hedef için yarı düzlemin ağırlığı $1/x > 1$'dir ve ispat çöker. Bu böyle olmalıdır, çünkü yirmi asker 4. satıra ulaşır. Bütün yarı düzlemi dolduran sonsuz bir ordunun bile ağırlığı tam olarak 1'dir ve yine de sonlu sayıda atlayışta 5. satıra ulaşamaz. Bir asker $T$ üzerinde durduğunda, tahtada kalan askerler de pozitif bir ağırlık taşır, bu yüzden $W$, 1'den büyük olurdu.

## Ağırlıklar ve potansiyeller

$W$ ağırlığı, yalnızca kareye bağlı bir değerin askerler üzerinden toplamıdır. Böyle bir monovaryanta, fizikteki potansiyel enerjiye benzetilerek çoğunlukla potansiyel denir. Bu örüntü, tahta üzerindeki taşlarla ilgili problemlerde yaygındır. Her kareye bir ağırlık verin, her hamle türü için toplamın değişimini yazın ve ağırlıkları hiçbir hamle toplamı artırmayacak biçimde seçin. En iyi ağırlıklar, en tehlikeli hamlenin toplamı sabit tutmasını sağlar. Burada bu hamle hedefe doğru atlayıştı ve bu seçim altın oranı verdi.

::: check chk:mono-weights
1. İki askerin 1. satıra, dört askerin 2. satıra ulaştığını gösterin. Askerleri ve atlayışları çizin.
2. Hedef 1. satırda olduğunda yarı düzlemin ağırlığını hesaplayın. @prop:mono-conway ispatı 1. satırı dışlayabilir mi?
3. Bir asker $T$'nin satırı boyunca, 2 uzaklığından 1 uzaklığının üzerinden atlayıp 0 uzaklığına iniyor. $W$'nin değişimini $x^2 + x = 1$ ile kontrol edin.
:::
