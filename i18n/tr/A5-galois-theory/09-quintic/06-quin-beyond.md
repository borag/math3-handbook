---
title: Köklerin ötesinde
source: content/A5-galois-theory/09-quintic/06-quin-beyond.md
source_hash: "69c6a665"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Abel-Ruffini teoremi tek bir araç kümesini sınırlar: cisim işlemleri ve $n$. dereceden kökler. Daha fazla araçla beşinci dereceden denklem çözülebilir. Bu kısım klasik yolları ispatsız anlatır. Bu yollar beşinci dereceden bir denklemi tek parametreli bir biçime indirger, sonra bu biçimi tek değişkenli yeni bir fonksiyonla çözer.

## Bring biçimi

Bir $g$ polinomuyla yapılan $y = g(x)$ yerine koyması, bir polinomu kökleri $g(\alpha_i)$ olan başka bir polinoma dönüştürür. Tschirnhaus 1683'te bu tür yerine koymaları, bir denklemden terimleri yok etmek için kullandı. Fikir tek bir olguya dayanır: yeni polinomun parçalanma cismi aynıdır.

::: proposition prop:quin-bring (Tschirnhaus dönüşümleri parçalanma cismini korur)
$K$, karakteristiği 0 olan bir cisim olsun. $f \in K[x]$, $n$. dereceden indirgenemez bir polinom ve $\alpha$ onun bir kökü olsun, $g \in K[x]$ de verilmiş olsun. $\beta = g(\alpha)$ elemanının $K$ üzerindeki derecesi $n$ ise $K(\beta) = K(\alpha)$ olur ve $\beta$'nın minimal polinomunun $K$ üzerindeki parçalanma cismi $f$'nin parçalanma cismiyle aynıdır.
:::

::: proof
$\beta = g(\alpha)$ olduğundan $K(\beta) \subseteq K(\alpha)$ olur. İkisinin de $K$ üzerindeki derecesi $n$'dir, bu yüzden kule yasasına göre eşittirler. $L$, $f$'nin bir parçalanma cismi ve $G = \operatorname{Gal}(L/K)$ olsun. $\prod_{\sigma \in G} (x - \sigma(\beta))$ polinomunun katsayıları $L^G = K$ içindedir (@thm:ftgt-fundamental) ve $\beta$ bu polinomun bir köküdür, bu yüzden $\beta$'nın minimal polinomu $h$ onu böler. Dolayısıyla $h$'nin her kökü bir $\sigma \in G$ için $\sigma(\beta) = g(\sigma(\alpha))$ biçimindedir ve $L$ içinde yer alır. Böylece $h$'nin $L$ içindeki parçalanma cismi $M$ için $M \subseteq L$ olur. $K(\beta) = K(\alpha)$ eşitliğine $\sigma$ uygulamak $K(\sigma\beta) = K(\sigma\alpha)$ verir, bu yüzden $M$, $f$'nin her $\sigma(\alpha)$ kökünü içerir. Demek ki $M = L$.
:::

::: lean prop:quin-bring
:::

::: definition def:quin-bring-form (Bring biçimi)
Bir $a$ sabiti için $x^5 + x + a$ biçiminde olan beşinci dereceden polinomun **Bring biçimi**nde (Bring's form) olduğu söylenir.
:::

::: lean def:quin-bring-form
:::

Bring 1786'da, Jerrard ise 1834'te, $g$ polinomu 4. dereceden olan ve her beşinci dereceden denklemi $y^5 + by + c$ biçimine getiren bir $y = g(x)$ yerine koyması buldu. Bu yerine koymanın katsayıları bir ikinci dereceden ve bir üçüncü dereceden denklemden gelir, bu yüzden yalnızca karekök ve küpkök gerektirir. Sonra $\lambda^4 = b$ olacak şekilde $y = \lambda z$ ölçeklemesi $z^5 + z + c/\lambda^5$ verir ve bu Bring biçimindedir. Bu adımlar kök kullanır, bu yüzden @prop:quin-bring ve @thm:quin-abel-ruffini gereğince $a$ bir değişken olduğunda $x^5 + x + a$ beşinci dereceden polinomu köklerle çözülebilir değildir. Geriye tek değişkenli bir fonksiyon kalır: $x^5 + x + a$ polinomunun, küçük $a$ için $-a$ yakınındaki $B(a)$ kökü. Buna Bring radikali denir. Bununla ve köklerle her beşinci dereceden denklem çözülebilir.

## Modüler fonksiyonlar ve ikosahedron

Hermite 1858'de Bring biçimini eliptik modüler fonksiyonlarla çözdü [@hermite1858]. $x^3 - 3x - 2\cos 3\theta$ denkleminin kökleri $2\cos\theta$, $2\cos(\theta + 2\pi/3)$ ve $2\cos(\theta + 4\pi/3)$'tür. Yani üç gerçek kök olduğunda bir trigonometrik fonksiyon üçüncü dereceden denklemi çözer. Hermite aynısını beşinci dereceden denklem için, bir basamak yukarıda buldu. Bir modüler fonksiyon ve onun 5. mertebeden dönüşümü, 6. dereceden bir denklemi, yani modüler denklemi sağlar. Hermite bu denklemin bir rezolventini Bring biçimiyle eşledi. Kronecker aynı yıl başka bir yol, Brioschi ise üçüncü bir yol buldu.

Klein bu çözümleri ikosahedron üzerine derslerinde geometriyle açıkladı [@klein1884]. Düzgün ikosahedronun dönmeleri, $A_5$ ile izomorf bir grup oluşturur (@exr:alt-icosahedron-a5). Bu grubun 60 elemanı vardır: birim eleman, karşılıklı köşelerden geçen 6 eksen etrafında 24 dönme, karşılıklı yüzlerden geçen 10 eksen etrafında 20 dönme ve karşılıklı ayrıtlardan geçen 15 eksen etrafında 15 dönme (@fig:quin-icosahedron). Bu sayılar $A_5$'in $1, 12, 12, 20, 15$ olan sınıf büyüklükleridir. Klein ikosahedronu Riemann küresi üzerine izdüşürdü. 60 dönmenin her yörüngesinde aynı değeri alan fonksiyon, 60. dereceden bir rasyonel fonksiyondur. Bu fonksiyonun tersi olan ikosahedron denklemini çözmek, diskriminantın karekökü de dâhil bazı karekökler eklendikten sonra her beşinci dereceden denklemi çözer.

::: figure fig:quin-icosahedron {fig=a5-quin-icosahedron width=0.6}
Her türden bir eksenin gösterildiği düzgün ikosahedron. Karşılıklı köşelerden geçen eksen: mertebe 5. Karşılıklı yüzlerin merkezlerinden geçen eksen: mertebe 3. Karşılıklı ayrıtların orta noktalarından geçen eksen: mertebe 2. 60 dönme, $A_5$ ile izomorf bir grup oluşturur.
:::

Demek ki beşinci dereceden denklem, köklerle olmasa da, 60. dereceden bir rasyonel fonksiyonu tersine çeviren bir fonksiyonla çözülebilir. Hilbert'in 1900'de ortaya koyduğu on üçüncü problem, 7. derece için böyle fonksiyonların kaç değişkene ihtiyaç duyduğunu sordu. Kolmogorov ve Arnold 1957'de iki değişkenli sürekli fonksiyonların yeterli olduğunu gösterdi, bu yüzden soru cebirsel ya da analitik fonksiyonlar içindir. Bu biçimiyle soru açıktır.

## Sayısal çözüm

Bir bilgisayar, formül kullanmadan beşinci dereceden bir denklemin köklerini istenen hassasiyetle bulur. @alg:quin-sturm içindeki Sturm sayımı her gerçek kökü rasyonel sayılardan oluşan bir aralığa yalıtır, ikiye bölme ya da Newton yöntemi de aralığı daraltır. Karmaşık kökler için Durand-Kerner yöntemi ya da eşlik matrisinin özdeğerleri kullanılır. Galois grubu bunların hiçbirini sınırlamaz. Abel-Ruffini teoremi, köklerle ilgili değil, bir tür formülle ilgili bir teoremdir.

::: check chk:quin-beyond
1. $\alpha$, $x^5 - 4x + 2$ polinomunun bir kökü ve $\beta = \alpha + 1$ olsun. $\beta$'nın minimal polinomu nedir ve grubu neden $S_5$'tir?
2. $y^5 + 16y + 32$ denklemini $y = \lambda z$ ile Bring biçimine getiren $\lambda$ sayısını bulun ve ortaya çıkan beşinci dereceden denklemi yazın.
3. $1 + 24 + 20 + 15 = 60$ olduğunu kontrol edin ve bu dört sayıyı @fig:quin-icosahedron içindeki eksenlerle eşleştirin.
:::
