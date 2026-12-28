---
title: "Neden, zaman ve regresyon"
source: content/S22-statistics/11-mistakes/03-mis-cause.md
source_hash: "712b1ae2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sık yapılan bir hata, neden-sonuç ilişkisini gösteremeyecek verilerde neden görmektir. Bölüm 6, bir korelasyonun neden-sonuç ilişkisini ispatlamadığını gösterdi (@sec:crr-cause). Ayakkabı numarası ve okuma örneği de bunu gösteriyordu (@ex:crr-shoes). Bu kısım sahte bir nedeni görmenin iki yolunu daha ekliyor: zaman içindeki sıra ve ortalamaya doğru çekim.

## Bundan sonra, öyleyse bundan dolayı

::: definition def:mis-post-hoc (Post hoc yanılgısı)
Yalnızca B olayı A olayından sonra geldiği için B'nin A'dan kaynaklandığı sonucuna varmaya **post hoc yanılgısı** denir. Adı, “post hoc, ergo propter hoc” Latince söz öbeğinden gelir: bundan sonra, öyleyse bundan dolayı.
:::

Huff bu hataya ayırdığı bölümü “Post Hoc Rides Again” diye adlandırır [@huff1954]. Hata doğaldır, çünkü bir neden her zaman sonucundan önce gelir. Ama bunun karşıtı doğru değildir: pek çok olay, bir sonucun nedeni olmadan ondan önce gelir.

::: example ex:mis-cold (Nezleye çare)
Nezle olan bir adam bir hafta boyunca bitki çayı içer. Haftanın sonunda nezle geçer. Adam çayın kendisini iyileştirdiğini söyler. Ama nezlelerin çoğu hiçbir tedavi olmadan bir iki hafta içinde geçer, bu yüzden bu durum çay için bir kanıt sunmaz. Çayı test etmek için Bölüm 1'deki gibi çay alan bir grup ve çay almayan bir grup gerekir.
:::

## Ortalamaya doğru regresyon

Sıradaki hatayı görmek daha zordur. İnsanları ya da yerleri aşırı bir değer yüzünden seçip sonra onları yeniden ölçtüğümüzde ortaya çıkar. Bölüm 7, [[regression-effect|regresyon etkisini]] en küçük kareler doğrusuyla buldu (@def:lsl-regression-effect): ilk değeri aşırı olan çiftlerin ikinci değeri ortalama olarak daha az aşırıdır. Burada aynı etkiyi, her sayının sayılabildiği ve hiç doğrunun olmadığı küçük bir modelde görüyoruz.

Bir sınav puanını iki parçanın toplamı olarak düşünün. Bir parça öğrencinin gerçek becerisidir. Öbür parça şanstır: çıkan sorular, önceki gecenin uykusu. En yüksek puanı alan öğrencinin becerisi büyük olasılıkla yüksektir ve büyük olasılıkla şansı da iyidir. Sonraki sınavda beceri kalır ama şans yenidir.

::: example ex:mis-skill-luck (Beceri ve şans)
Bu modeldeki sayılar gerçek veri değildir. Her öğrencinin bir becerisi $s$ vardır ve bu 1, 2, 3, 4 ya da 5'ten biridir. İki sınavın her birinde öğrencinin bir şansı $\ell_1$ ya da $\ell_2$ vardır ve bu $-2$, $-1$, 0, 1 ya da 2'den biridir. Puanlar $t_1 = s + \ell_1$ ve $t_2 = s + \ell_2$'dir. $5^3 = 125$ tane $(s, \ell_1, \ell_2)$ üçlüsünün hepsi eş olasılıklıdır, bu yüzden her üçlü için bir öğrenci olmak üzere 125 öğrencilik bir sınıf alırız. Puanlar $-1$ ile 7 arasında değişir ve her sınavın ortalaması 3'tür.
:::

::: proposition prop:mis-regression (Bir grubun ikinci puanı)
@ex:mis-skill-luck örneğinde, $-1$ ile 7 arasındaki bir $t$ için ilk puanı $t$ olan öğrencileri alın. Bunların ikinci puan ortalaması $\frac{t + 3}{2}$'dir.
:::

::: proof
$s + \ell_1 = t$ olduğunda bir öğrencinin $t_1 = t$'dir. Verilen bir $s$ becerisi için böyle tek bir şans vardır, $\ell_1 = t - s$; ancak bu sayının $-2$ ile 2 arasında olması gerekir. Yani grubun becerileri, $1 \leq s \leq 5$ ve $t - 2 \leq s \leq t + 2$ olan doğal sayılardır, yani $u = \max(1, t - 2)$ ile $v = \min(5, t + 2)$ arasındaki sayılardır. Her $(s, \ell_1)$ çifti $\ell_2$'nin 5 değeriyle birlikte görünür. Bu yüzden grupta $u$ ile $v$ arasındaki her beceri için 5 öğrenci vardır ve bunların $\ell_2$ ortalaması $\frac{-2 - 1 + 0 + 1 + 2}{5} = 0$'dır. $t_2 = s + \ell_2$ ortalaması, $u$ ile $v$ arasındaki becerilerin ortalamasına 0 eklenmiş hâlidir. Ardışık doğal sayıların ortalaması ilk ile son sayının ortalamasıdır, $\frac{u + v}{2}$. $t \leq 3$ ise $u = 1$ ve $v = t + 2$ olur, yani $u + v = t + 3$. $t \geq 3$ ise $u = t - 2$ ve $v = 5$ olur, yani yine $u + v = t + 3$. Böylece ikinci puan ortalaması $\frac{t + 3}{2}$'dir.
:::

İkinci puan ortalaması $\frac{t + 3}{2}$, ilk puan $t$ ile sınıfın ortalaması 3'ün tam ortasında yer alır. @fig:mis-regression içindeki resim bunu gösteriyor. İlk puanı en yüksek olan öğrenciler, yani 6 ve 7 alanlar, 15 öğrencidir. Bunların ilk puan ortalaması $\frac{19}{3} \approx 6.3$, ikinci puan ortalaması $\frac{14}{3} \approx 4.7$'dir. İlk puanı en düşük olan 15 öğrencinin, yani $-1$ ve 0 alanların, ilk puan ortalaması $-\frac{1}{3}$, ikinci puan ortalaması $\frac{4}{3}$'tür. Sınavlar arasında hiçbir şey değişmediği hâlde en iyiler kötüleşti, en kötüler iyileşti.

::: figure fig:mis-regression {fig=s22-mis-regression width=0.8}
@ex:mis-skill-luck örneğinde, her ilk puan için o puanı alan öğrencilerin ikinci puan ortalaması. Noktalar, eşit puanların kesik çizgisinden daha yatık olan $t_2 = \frac{t_1 + 3}{2}$ doğrusu üzerinde yer alır.
:::

Bu, Bölüm 7'deki regresyon etkisinin, tam olarak hesaplanabilen bir örneğidir. Ortalamalardan geçen doğrunun eğimi $\frac12$'dir. Burada beceri ile şansın yayılımı aynıdır, bu yüzden ortalama olarak aşırı bir sapmanın yarısı beceri, yarısı şanstır. İkinci puanların yayılımı ilk puanların yayılımıyla aynıdır. Yani sınıf birbirine daha çok benzer hâle gelmez, yalnızca aşırı bir ilk değer yüzünden seçilen grup ortalamaya doğru kayar.

Bir ligde en iyi yılını geçiren bir spor takımı ya da bir sınıfta en düşük notu alan bir öğrenci, genellikle bir sonraki sefer ortalamaya doğru kayar. Aşırı değerin bir kısmı şanstı ve şans tekrar etmez. Değişimi arada yapılan bir eyleme bağlamak, Bölüm 7'deki regresyon yanılgısıdır (@pit:lsl-fallacy).

::: pitfall pit:mis-regression-cause (En kötü grupla ilgilenmek)
Bir kasaba geçen yıl en çok kaza olan 10 yola hız kameraları koyar ve ertesi yıl bu yollarda daha az kaza olur. Ortalamaya doğru regresyon yüzünden, kamera olmasa da bu yollarda büyük olasılıkla daha az kaza olurdu. Kameraların etkisini bulmak için bir grup tehlikeli yol alın ve bunların yarısına, rastgele seçerek, kamera verin (@def:sty-rce).
:::

::: check chk:mis-cause
1. Bir kadın sırt ağrısının en kötü olduğu günde bir şifacıya gider. İki gün sonra ağrısı azalmıştır. Şifacıyı içermeyen iki neden söyleyin.
2. @ex:mis-skill-luck örneğinde, ilk puanı 5 olan öğrencilerin ikinci puan ortalamasını bulun.
3. İlk puanı 3 olan öğrencilerin ikinci puan ortalamasının neden 3 olduğunu açıklayın.
:::
