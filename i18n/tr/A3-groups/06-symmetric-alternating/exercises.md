---
title: Alıştırmalar
source: content/A3-groups/06-symmetric-alternating/exercises.md
source_hash: "cb51d1ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:alt-decompose {level=1}
Her permütasyonu ayrık devirlerin çarpımı olarak yazın ve mertebesini ve işaretini bulun.

1. $\{1, \dots, 6\}$ kümesinin, alt satırı $3\ 5\ 1\ 6\ 2\ 4$ olan permütasyonu.
2. $S_5$ içinde $(1\ 2\ 3)(2\ 3\ 4)(3\ 4\ 5)$.
3. $S_5$ içinde $(1\ 2)(1\ 3)(1\ 4)(1\ 5)$.
:::

::: exercise exr:alt-classes-s4 {level=1}
1. $S_4$ grubunun beş eşlenik sınıfının büyüklüklerini bulmak için @prop:alt-class-size sonucunu kullanın ve toplamlarının 24 ettiğini kontrol edin.
2. $S_4$ içinde $(1\ 2\ 3\ 4)$ elemanının merkezleyeninin mertebesini bulun ve elemanlarını listeleyin.
:::

::: exercise exr:alt-sign-cycle-type {level=1}
1. $S_6$ grubunun devir tiplerini listeleyin ve hangilerinin çift olduğunu söyleyin.
2. Mertebesi tek sayı olan bir permütasyonun çift olduğunu gösterin.
3. Her çift permütasyonun mertebesi tek sayı mıdır? Bir ispat ya da bir örnek verin.
:::

::: exercise exr:alt-fifteen-check {level=1}
On beş bulmacasının her tahtasında taşlar anlatıldığı gibi yerleştirilmiştir. Sıralı tahtanın bu tahtaya ulaşıp ulaşamayacağına @prop:alt-fifteen-puzzle ile karar verin.

1. Boşluk yerindedir ve taşlar ters sıradadır: 15 numaralı taş 1. hücrede, 14 numaralı taş 2. hücrede, böyle devam eder ve 1 numaralı taş 15. hücrededir.
2. Boşluk sol üstteki 1. hücrededir ve $1, \dots, 15$ taşları $2, \dots, 16$ hücrelerinde sıralıdır.
3. Boşluk yerindedir ve tahta, sol üstten sağ alta giden köşegenine göre yansıtılmıştır. Yani $i$. satır ve $j$. sütundaki taş, $j$. satıra ve $i$. sütuna gider.
:::

::: exercise exr:alt-s6-counts {level=2}
1. $S_6$ grubunun on bir devir tipini, sınıflarının büyüklükleriyle birlikte listeleyin ve büyüklüklerin toplamının 720 ettiğini kontrol edin.
2. $A_6$ grubunun sınıflarını ve büyüklüklerini bulun ve toplamlarının 360 ettiğini kontrol edin.
:::

::: exercise exr:alt-max-order-s10 {level=2}
1. $S_{10}$ grubunun elemanlarının mertebelerinin en büyüğünü ve mertebesi bu olan bir eleman bulun.
2. $A_{10}$ grubunun elemanlarının mertebelerinin en büyüğünü bulun.
:::

::: exercise exr:alt-conjugators {level=2}
$\tau = (1\ 2\ 3)(4\ 5)$ ve $\rho = (2\ 5\ 4)(1\ 3)$ olsun.

1. $\sigma\tau\sigma^{-1} = \rho$ olan $\sigma \in S_5$ permütasyonlarının bir $\sigma_0 C_{S_5}(\tau)$ sol yan kümesi oluşturduğunu ve bunların 6 tane olduğunu gösterin.
2. Bunları listeleyin ve kaçının çift olduğunu söyleyin.
:::

::: exercise exr:alt-two-generators {level=2}
1. $c = (1\ 2\ \dots\ n)$ olsun. $0 \leq k \leq n - 2$ için $c^{k}(1\ 2)c^{-k} = (k{+}1\ \ k{+}2)$ olduğunu gösterin. $(1\ 2)$ ve $c$ elemanlarının $S_n$ grubunu ürettiği sonucunu çıkarın.
2. $(1\ 3)$ ve $(1\ 2\ 3\ 4)$ elemanlarının $S_4$ grubunu üretmediğini gösterin. Hangi grubu üretirler?
:::

::: exercise exr:alt-cycle-powers {level=2}
$c$ bir $k$-devir, $m$ bir tam sayı ve $d = \gcd(k, m)$ olsun.

1. $c^m$ elemanının, uzunluğu $k/d$ olan $d$ tane ayrık devrin çarpımı olduğunu gösterin.
2. Hangi $m$ değerleri için $c^m$ yine bir $k$-devirdir?
3. $k$ tek sayı olduğunda bir $k$-devrin bir permütasyonun karesi olduğunu gösterin. Bir transpozisyon bir permütasyonun karesi midir?
:::

::: exercise exr:alt-compute {level=2 compute=true}
`examples/A3/` içindeki `perm` ve `schreiersims` paketlerini kullanın.

1. Testleri çalıştırın ve küp grubunun mertebesini, ayrıca iki yüz çevirmesiyle üretilen $\langle U, R \rangle$ grubunun mertebesi olan 73 483 200 sayısını okuyun.
2. Sekiz bulmacasını, tahtanın sağ alt 3'e 3'lük köşesinde, boşluğun 2'ye 2'lik bloklar çevresindeki dört döngüsüyle oynayın. Bir programla bunların mertebesi $8!/2$ olan bir grup ürettiğini gösterin.
3. $n = 7$ için @thm:alt-an-simple ispatındaki dört komütatörü, her durumun her $\sigma$ elemanı için kontrol edin.
:::

::: exercise exr:alt-inverse-conjugate {level=3}
1. Her $\sigma \in S_n$ elemanının $S_n$ içinde $\sigma^{-1}$ ile eşlenik olduğunu gösterin.
2. $(1\ 2\ 3\ 4\ 5)$ elemanının $A_5$ içinde tersiyle eşlenik olduğunu gösterin.
3. $(1\ 2\ 3\ 4\ 5)$ elemanının $A_5$ içinde karesiyle eşlenik olmadığını gösterin.
:::

::: exercise exr:alt-three-cycles-proof {level=3}
$n \geq 3$ olsun. $k = 3, \dots, n$ için $(1\ 2\ k)$ biçimindeki $n - 2$ devrin $A_n$ grubunu ürettiğini gösterin. Önce, farklı $a, b, c \geq 3$ için şunları kontrol edin:
$$ (1\ a\ b) = (1\ 2\ b)(1\ 2\ a)^{-1}, \quad (2\ a\ b) = (1\ 2\ b)^{-1}(1\ 2\ a), \quad (a\ b\ c) = (1\ 2\ a)^{-1}(1\ b\ c)(1\ 2\ a) . $$
:::

::: exercise exr:alt-commutator-sn {level=3}
@sec:hom-abelianization kısmındaki $G'$ komütatör alt grubunu hatırlayın.

1. $[(a\ b), (a\ c)]$ elemanının bir 3-devir olduğunu gösterin ve $n \geq 2$ için $S_n' = A_n$ sonucunu çıkarın.
2. $n \geq 5$ için $A_n' = A_n$ olduğunu gösterin.
3. $A_4'$ grubunu bulun.
:::

::: exercise exr:alt-normal-s4 {level=3}
$S_4$ grubunun bütün normal alt gruplarını bulun. $1, 3, 8, 6, 6$ sınıf büyüklüklerini ve Lagrange teoremini kullanın, sınıfların hangi birleşimlerinin alt grup olduğunu kontrol edin.
:::

::: exercise exr:alt-a4-no-six {level=3}
1. @ex:alt-classes-a4 içindeki $12 = 1 + 3 + 4 + 4$ sınıf denklemiyle $A_4$ grubunun mertebesi 6 olan bir alt grubu olmadığını gösterin.
2. $A_4$ içinde destekleri farklı iki 3-devrin $A_4$ grubunu ürettiği sonucunu çıkarın.
:::

::: exercise exr:alt-icosahedron-a5 {level=3}
Yirmiyüzlünün karşılıklı ayrıtlarının orta noktalarından geçen 15 eksen, eksenleri birbirine dik olan 5 üçlüye ayrılır. Bu olguyu verilmiş kabul edin. $I$, yirmiyüzlünün dönme grubu olsun.

1. $I$ grubunun 5 üçlü üzerinde etki ettiğini ve bir köşe ekseni çevresinde $2\pi/5$ kadar dönmenin bunları bir 5-devir olarak permüte ettiğini gösterin.
2. $I$ grubunun basit olmasını kullanarak, bu etkinin görüntüsü $A_5$ içinde olan, birebir bir $I \to S_5$ homomorfizması verdiğini gösterin.
3. $I \cong A_5$ sonucunu çıkarın.
:::

::: exercise exr:alt-fifteen-story {level=4 source=johnson1879}
Johnson ve Story, boşluk yerindeyken on beş bulmacasının taşlarının her çift dizilişine ulaşılabileceğini ispatladı [@johnson1879]. Bu alıştırma, bu bölümün araçlarıyla bir ispat verir. Hücreleri satır satır 1'den 16'ya numaralandırın, böylece boşluğun yeri 16 olur.

1. $H$, boşluğun başlangıç yerinden başlangıç yerine yaptığı yürüyüşlerin ürettiği, $1, \dots, 15$ hücrelerinin permütasyonlarının kümesi olsun. $H$ kümesinin $A_{15}$ grubunun bir alt grubu olduğunu gösterin.
2. $B$, hücrelerden oluşan 2'ye 2'lik bir blok ve $f \in B$, boşluğun yerinden $f$ hücresine, $B$ bloğunun diğer üç hücresine girmeden yürüyebileceği bir hücre olsun. $H$ grubunun, $B \setminus \{f\}$ içindeki üç hücrenin iki 3-devrini de içerdiğini gösterin.
3. $K$, bir kümenin permütasyonlarından oluşan ve $|Y| \geq 4$ olan bir $Y$ alt kümesinin her 3-devrini içeren bir grup olsun. $y_1, y_2 \in Y$ ve $z \notin Y$ olmak üzere $(y_1\ y_2\ z)$ elemanı $K$ içinde olsun. $K$ grubunun $Y \cup \{z\}$ kümesinin her 3-devrini içerdiğini gösterin.
4. Hücreleri $\{11, 12, 15\}$ kümesinden başlayarak birer birer ekleyin ve 2. ve 3. maddeleri ile @exr:alt-a4-no-six alıştırmasını kullanarak $H = A_{15}$ olduğunu gösterin.
:::

::: exercise exr:alt-gods-number {level=4 source=rokicki2013}
Küpün bir hamlesi bir yüzü iki yönden birinde çeyrek tur ya da yarım tur çevirir, bu yüzden 18 hamle vardır. 2010'da Rokicki, Kociemba, Davidson ve Dethridge büyük bir hesaplamayla her konumun en çok 20 hamlede çözülebileceğini ispatladı [@rokicki2013]. Bu alıştırma sayarak bir alt sınır verir.

1. En kısa bir hamle dizisinde art arda gelen iki hamle aynı yüzü çevirmez. $j \geq 1$ uzunluğunda böyle en çok $18 \cdot 15^{j-1}$ dizi olduğunu gösterin.
2. En az 17 hamle gerektiren bir konum olduğu sonucunu çıkarın.
3. Karşılıklı yüzlerin çevirmeleri değişmelidir, bu yüzden en kısa bir dizi, böyle bir çift sabit bir sırada olacak şekilde alınabilir. Bu kuralla dizileri bir programla sayın ve en az 18 hamle gerektiren bir konum olduğunu gösterin.
:::
