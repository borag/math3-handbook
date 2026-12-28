---
title: Cetvel ve pergelle çözülemeyen üç problem
source: content/S16-euclidean-geometry/11-constructions/05-cns-impossible.md
source_hash: "2f717754"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Üç problem

Milattan önce beşinci yüzyılın Yunan geometricileri üç çizim problemi ortaya attı [@heath1921v1, Bölüm VII]. Her birinde araçlar işaretsiz bir cetvel ve pergeldir. Kurallar da @sec:cns-rules kısmındaki kurallardır.

1. Küpün hacmini iki katına çıkarmak. Bir küpün ayrıtı verilmiş olsun. Hacmi bu küpün iki katı olan bir küpün ayrıtını çizin. Verilen ayrıt birim alınırsa bu, $\sqrt[3]{2}$ uzunluğunu ister.
2. Açıyı üçe bölmek. Bir açı verilmiş olsun. Bu açının üçte biri büyüklüğünde bir açı çizin.
3. Daireyi kareleştirmek. Bir daire verilmiş olsun. Alanı bu dairenin alanına eşit bir kare çizin. Yarıçap birim alınırsa dairenin alanı $\pi$ olur, bu yüzden bu problem $\sqrt{\pi}$ uzunluğunu ister.

S12, Bölüm 7'de birinci probleme ait olan Delos sunağının hikâyesi anlatılmıştı. İki bin yıldan uzun bir süre boyunca kimse bu üç problemden hiçbirini çözemedi ve çözümlerinin olmadığını da kimse ispatlayamadı. Cevaplar on dokuzuncu yüzyılda geldi ve cebirden geldi.

## Cevaplar

@thm:cns-field ve @rem:cns-only-these gereğince çizilebilir uzunluklar, 1'den dört işlem ve karekökle elde edilen pozitif sayılardır, başkası değil. Bu türden her sayı, tam sayı katsayılı bir polinom denkleminin köküdür. Örneğin $x = \sqrt{2 + \sqrt3}$ için $x^2 - 2 = \sqrt3$ olur, buradan $(x^2 - 2)^2 = 3$ ve $x^4 - 4x^2 + 1 = 0$ bulunur. İki karekök olduğu için derece 4'tür, yani 2'nin bir kuvvetidir. Pierre Wantzel 1837'de bunun genel kural olduğunu ve ilk iki problemi imkânsız kıldığını ispatladı [@wantzel1837]. Ferdinand Lindemann 1882'de $\pi$ sayısının böyle bir polinomun kökü olmadığını ispatladı [@lindemann1882].

::: theorem thm:cns-impossible (Küp ve üçe bölme)
(a) (Wantzel, 1837) Tam sayı katsayılı $x^3 + px^2 + qx + s = 0$ üçüncü dereceden denkleminin kesirler arasında kökü yoksa çizilebilir bir kökü de yoktur. Özellikle $x^3 - 2 = 0$ denkleminin kökü olan $\sqrt[3]{2}$ çizilebilir bir uzunluk değildir ve küpün hacmi iki katına çıkarılamaz.

(b) (Wantzel, 1837) $60^\circ$'lik açı üçe bölünemez: birim bir doğru parçasından $20^\circ$'lik bir açı çizilemez.
:::

::: theorem thm:cns-lindemann (Daire kareleştirilemez) {lean="none: Lindemann's theorem is quoted for its consequence, and its proof needs analysis far beyond this volume"}
(Lindemann, 1882) $\pi$ sayısı, sıfır polinomundan başka tam sayı katsayılı hiçbir polinomun kökü değildir. Bu yüzden $\sqrt\pi$ çizilebilir bir uzunluk değildir ve daire kareleştirilemez.
:::

Bu teoremleri bu kitapta ispatlamıyoruz. @thm:cns-impossible teoreminin ispatı cisimlerin cebirini ve derecelerini kullanır; bu ispat A5, Bölüm 3'tedir. @thm:cns-lindemann teoreminin ispatı analiz kullanır ve çok daha zordur. Yine de (b)'nin (a)'dan neden çıktığını görebiliriz. $20^\circ$'lik bir açı çizilebilseydi, bir dikme indirerek bir açısı bu açı, hipotenüsü 2 olan dik üçgen de çizilebilirdi. Sonraki bir ciltteki trigonometri, bu üçgende açıya komşu dik kenarın uzunluğu olan $x = 2\cos 20^\circ$ sayısının şu denklemin kökü olduğunu gösterir:
$$ x^3 - 3x - 1 = 0 . $$
Bu üçüncü dereceden denklemin rasyonel kökü yoktur (@exr:cns-no-fraction), bu yüzden (a)'ya göre $x$ çizilebilir bir uzunluk değildir.

\(b) maddesi hiçbir açının üçe bölünemeyeceğini söylemez. $90^\circ$'lik bir açı bölünebilir: üçte biri olan $30^\circ$, eşkenar üçgenin açısının yarısıdır. $180^\circ$'lik ve $45^\circ$'lik açılar da üçe bölünebilir. Teorem, her açı için işleyen tek bir çizim olmadığını söyler, çünkü çizim $60^\circ$ için başarısız olur.

::: pitfall pit:cns-impossible-meaning (“İmkânsız” ne demek)
“Kimse bir açıyı üçe bölemez” sözü, “henüz kimse bir yol bulamadı” demek değildir. Bu, kesin kurallarla ispatlanmış bir teoremdir: işaretsiz bir cetvel, pergel ve sonlu sayıda adım. Her yıl insanlar matematik bölümlerine “üçe bölme” çizimleri gönderir. Her biri bir kuralı bozar: cetvelde bir işaret kullanır, sonsuz sayıda adım kullanır ya da üçte birine yalnızca yakın bir açı verir. Milyonda bir hata payı olan bir çizim yine de tam doğru değildir ve yanlış bir iddianın geçerli bir ispatı olamaz. Böyle bir çizimi kontrol etmeden önce ölçün: hata çoğu zaman gözle görülür.
:::

Yaygın bir yanlış üçe bölme, karşı kenarı üç eşit parçaya böler. @fig:cns-wrong-trisection bunun neden başarısız olduğunu gösterir.

::: figure fig:cns-wrong-trisection {fig=s16-cns-wrong-trisection width=0.55}
Tepe açısı $120^\circ$ olan ikizkenar üçgende $D$ ve $E$ noktaları $BC$'yi üç eşit parçaya böler. $A$'daki açılar $30^\circ$, $60^\circ$ ve $30^\circ$'dir, üç tane $40^\circ$'lik açı değildir.
:::

@exr:cns-wrong-trisection, ortadaki açının her zaman üç açının en büyüğü olduğunu ispatlar.

## Başka araçlar ve düzgün çokgenler

Başka araçlarla problemler çözülebilir. Üzerinde iki işaret bulunan bir cetvel, her açıyı üçe bölmeye yeter. Aşağıdaki çizim, bize Arşimet'in adıyla ulaşan bir lemmalar derlemesinde bulunur. Yunanlılar, kayan işaretli bir cetvelle yapılan çizime *neusis* diyordu.

::: remark rem:cns-neusis (İşaretli cetvelle üçe bölme)
$\angle AOB = 3x$ bir açı olsun ve $A$ ile $B$, merkezi $O$ ve yarıçapı $r$ olan bir çember üzerinde bulunsun (@fig:cns-neusis). Bir cetvel üzerinde birbirinden $r$ uzaklıkta iki nokta işaretleyin. Cetveli $B$'den geçirin. $D$ işareti $AO$ doğrusunun $O$'nun ötesindeki bölümüne, $C$ işareti de çemberin $B$'den farklı bir noktasına gelene kadar cetveli kaydırıp döndürün. O zaman $\angle ODC = x$ olur, yani $\angle AOB$'nin üçte biri. Nedeni: $DCO$ ve $COB$ üçgenleri ikizkenardır ve dış açı teoremi (@cor:pll-exterior-angle) iki kez uygulanır (@exr:cns-neusis-proof). “gelene kadar kaydırıp döndürün” adımına @sec:cns-rules kuralları izin vermez: bu, çizdiğimiz doğruların ve çemberlerin kesişimi değildir.
:::

::: figure fig:cns-neusis {fig=s16-cns-neusis width=0.6}
Arşimet'in üçe bölmesi. $B$'den geçen cetvel, $CD = r$ olan $C$ ve $D$ işaretlerini taşır. O zaman $CD = CO = OB$ olur ve $D$'deki açı $\angle AOB$'nin üçte biridir.
:::

Düzgün çokgenler aynı türden son bir soru doğurur. Cetvel ve pergel, 3, 4, 5, 6, 8 ve 10 kenarlı düzgün çokgenleri çizer. Üçgenden ve beşgenden 15 kenarlı düzgün çokgeni de elde ederler, çünkü tam dönüş cinsinden $\frac{2}{5} - \frac{1}{3} = \frac{1}{15}$ olur. Yunanlılar bunların hepsini biliyordu [@joyce1996iv16]. 1796'da genç Carl Friedrich Gauss, 17 kenarlı düzgün çokgenin de çizilebildiğini buldu. 1801 tarihli kitabında çizilebilen bütün $n$ kenarlı düzgün çokgenleri tarif etti. $n$ sayısı, 2'nin bir kuvveti ile $2^{2^k} + 1$ biçimindeki farklı asal sayıların bir çarpımının çarpımı olmalıdır. Bu asallara Fermat asalları denir; 3, 5, 17, 257 ve 65 537 bunlardandır [@gauss1801, Kısım VII]. Gauss, bunların dışındaki $n$ değerleri için çizimin mümkün olmadığını ileri sürdü ve Wantzel bunu 1837'de ispatladı. Bu yüzden 7 kenarlı ve 9 kenarlı düzgün çokgenler çizilemez. 9 kenarlı çokgen yine üçe bölme problemidir: merkez açısı olan $40^\circ$, $120^\circ$'nin üçte biridir.

::: check chk:cns-impossible
1. Ayrıtı 3 olan bir küpün hacmini iki katına çıkarmak için hangi uzunluk gerekir?
2. $45^\circ$'lik açı cetvel ve pergelle üçe bölünebilir mi?
3. 12, 14, 20 ve 51 kenarlı düzgün çokgenlerden hangileri çizilebilir? ($51 = 3 \cdot 17$ olduğuna dikkat edin.)
:::
