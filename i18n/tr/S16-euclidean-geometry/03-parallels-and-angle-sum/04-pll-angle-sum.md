---
title: Bir üçgenin iç açıları toplamı
source: content/S16-euclidean-geometry/03-parallels-and-angle-sum/04-pll-angle-sum.md
source_hash: "4ba27a4e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi bölümün başındaki teoremi ispatlayabiliriz. İspat, S12, Bölüm 2'deki ispatın aynısıdır, ama artık her adımın aksiyomlardan gelen bir gerekçesi var ve Aksiyom 6'nın nerede devreye girdiğini görebiliriz.

::: theorem thm:pll-angle-sum (Bir üçgenin iç açıları toplamı)
Bir üçgenin üç açısının toplamı $180^\circ$'dir.
:::

@fig:pll-angle-sum fikri gösteriyor: karşı köşeden bir kenara çizilen bir paralel.

::: figure fig:pll-angle-sum {fig=s16-pll-angle-sum width=0.57}
$C$ noktasından geçen $DE$ doğrusu $AB$'ye paraleldir. $C$ noktasındaki iç ters açılar üçgenin $\alpha$ ve $\beta$ açılarını tekrarlar ve $\gamma$ ile birlikte $C$ noktasındaki doğru açıyı doldurur.
:::

::: proof
$ABC$, $A$, $B$ ve $C$ köşelerindeki açıları $\alpha$, $\beta$ ve $\gamma$ olan bir üçgen olsun. $DE$, $C$ noktasından geçen ve $AB$'ye paralel olan doğru olsun. $D$, $AC$ doğrusunun $B$'nin bulunmadığı tarafında, $E$ ise $BC$ doğrusunun $A$'nın bulunmadığı tarafında olsun (@fig:pll-angle-sum).

| İfade | Gerekçe |
| --- | --- |
| 1. $C$ noktasından geçen ve $AB$'ye paralel bir $DE$ doğrusu vardır | @cor:pll-parallel-exists |
| 2. $\angle DCA = \alpha$ | $DE$ ve $AB$ paralellerinin $AC$ kesenine göre iç ters açıları, @thm:pll-parallel-alternate |
| 3. $\angle ECB = \beta$ | $BC$ kesenine göre iç ters açılar, @thm:pll-parallel-alternate |
| 4. $\angle DCA + \angle ACB + \angle BCE = 180^\circ$ | $D$, $C$, $E$ bir doğru üzerindedir; açıların toplanması ve komşu bütünler açılar, @def:prf-axiom-protractor |
| 5. $\alpha + \gamma + \beta = 180^\circ$ | 2, 3 ve 4 |

4\. adım, $A$ ve $B$ noktalarının $DE$ doğrusunun aynı tarafında olduğunu kullanır; bu doğrudur, çünkü $AB$ doğru parçası kendisine paralel olan $DE$ doğrusunu kesmez. Böylece $CA$ ve $CB$ ışınları $DCE$ doğru açısını üç parçaya ayırır.
:::

Aksiyom 6 yalnızca 2. ve 3. adımda, @thm:pll-parallel-alternate aracılığıyla devreye girer. 1. adım yeni bir aksiyom gerektirmez: paralel, @cor:pll-parallel-exists ile zaten vardır.

İlk sonuç, S12'nin dış açılarla ilgili önermesidir. Onu @thm:pll-exterior-inequality eşitsizliğiyle karşılaştırın: artık dış açının tam ölçüsünü biliyoruz.

::: corollary cor:pll-exterior-angle (Dış açı teoremi)
Bir üçgenin bir dış açısı, komşu olmayan iki iç açısının toplamına eşittir.
:::

::: proof
$\angle ACD$, $ABC$ üçgeninin $C$ köşesindeki dış açısı olsun. @eq:pll-linear-pair ile $\angle ACD = 180^\circ - \angle ACB$ olur. @thm:pll-angle-sum gereği $180^\circ - \angle ACB = \angle A + \angle B$ olur.
:::

@fig:pll-exterior-angle, iç açılar toplamını kullanmayan ikinci bir ispatı gösteriyor. $BA$'ya paralel olan $CE$ doğrusu dış açıyı, $\alpha$'nın bir kopyasına (iç ters açılar) ve $\beta$'nın bir kopyasına (yöndeş açılar) ayırır.

::: figure fig:pll-exterior-angle {fig=s16-pll-exterior-angle width=0.57}
$CE$ doğrusu $BA$'ya paraleldir. $\angle ACD$ dış açısını, bir iç ters açı olan $\angle ACE = \alpha$ ve bir yöndeş açı olan $\angle ECD = \beta$ olarak ikiye ayırır.
:::

İç açılar toplamından, sonraki her bölümde kullanacağımız bir dizi sonuç çıkar.

::: corollary cor:pll-angle-facts (İç açılar toplamının sonuçları)
(a) Bir dik üçgenin iki dar açısının toplamı $90^\circ$'dir.

(b) Bir eşkenar üçgenin her açısı $60^\circ$'dir.

(c) Bir üçgenin iki açısı başka bir üçgenin iki açısına eşitse üçüncü açılar da eşittir.

(d) Eşit kenarları arasındaki açı $\theta$ olan bir ikizkenar üçgende her taban açısı $90^\circ - \frac{\theta}{2}$'dir.
:::

::: proof
(a) $\angle C = 90^\circ$ ise $\angle A + \angle B = 180^\circ - 90^\circ = 90^\circ$ olur. (b) Eşkenar üçgen, her kenarı taban alınarak ikizkenardır, bu yüzden @thm:cgr-base-angles gereği üç açının hepsi eşittir. Her biri $180^\circ \div 3 = 60^\circ$'dir. (c) Her iki üçgende üçüncü açı, $180^\circ$'den öbür iki açının toplamı çıkarılarak bulunur ve bu toplamlar eşittir. (d) Taban açıları @thm:cgr-base-angles gereği eşittir, bu yüzden her biri $\frac{1}{2}(180^\circ - \theta)$'dır.
:::

::: example ex:pll-algebra-angles
Bir üçgenin açıları $x + 10^\circ$, $2x$ ve $3x - 40^\circ$'dir. @thm:pll-angle-sum gereği $6x - 30^\circ = 180^\circ$ olur, yani $x = 35^\circ$ ve açılar $45^\circ$, $70^\circ$ ve $65^\circ$'dir. Kontrol edin: $45 + 70 + 65 = 180$.
:::

::: example ex:pll-exterior-use
$ABC$ üçgeninin $C$ köşesindeki dış açısı $130^\circ$'dir ve $\angle A = 2\angle B$'dir. @cor:pll-exterior-angle gereği $\angle A + \angle B = 130^\circ$ olur, yani $3\angle B = 130^\circ$. O zaman $\angle B = 43\tfrac{1}{3}^\circ$, $\angle A = 86\tfrac{2}{3}^\circ$ ve $\angle ACB = 180^\circ - 130^\circ = 50^\circ$ olur.
:::

::: example ex:pll-bisector-angle
$ABC$ üçgeninde $\angle A = 70^\circ$ ve $\angle B = 50^\circ$'dir. $C$ açısının açıortayı $AB$'yi $D$ noktasında keser. $\angle ADC$'yi bulalım. Önce $\angle C = 180^\circ - 70^\circ - 50^\circ = 60^\circ$ olur, yani $\angle ACD = 30^\circ$. $ADC$ üçgeninde $\angle ADC = 180^\circ - 70^\circ - 30^\circ = 80^\circ$ olur. Kontrol olarak, $\angle BDC$, $ADC$ üçgeninin bir dış açısıdır, yani $70^\circ + 30^\circ = 100^\circ$'dir ve gerçekten $80^\circ + 100^\circ = 180^\circ$ eder.
:::

::: pitfall pit:pll-circular (İspatlardan bir döngü)
İşte iç açılar toplamının bir “ispatı”. “Dış açı teoremi ile $\angle ACD = \angle A + \angle B$ olur. Her iki yana $\angle ACB$ ekleyin: $180^\circ = \angle A + \angle B + \angle ACB$.” Her adım doğrudur, ama dış açı teoremi @cor:pll-exterior-angle içinde iç açılar toplamından ispatlandı. Böylece ispat, ispatlaması gerekeni kullanır; bu, @pit:prf-circular içindeki hatadır. Bu ancak dış açı teoreminin @fig:pll-exterior-angle içindeki gibi kendine ait bir ispatı varsa bir ispat olur. Bir teoremi gerekçe olarak gösterirken, onun ispatının sizin ispatladığınız önermeyi kullanmadığını kontrol edin.
:::

::: remark rem:pll-sum-and-axiom (İç açılar toplamı ve Aksiyom 6)
İç açılar toplamı Aksiyom 6'ya ihtiyaç duyar ve bir bakıma Aksiyom 6'nın kendisidir. Yalnızca ilk beş aksiyomla her üçgenin iç açıları toplamının en çok $180^\circ$ olduğu ispatlanabilir. Tek bir üçgenin iç açıları toplamı tam $180^\circ$ ise her üçgenin de öyle olduğu ve Aksiyom 6'nın bundan çıktığı da ispatlanabilir. Yani bölümün başındaki Gauss'un dağ üçgeni, aksiyom için yerinde bir sınamaydı. @exr:pll-saccheri ve @exr:pll-legendre bu teorinin ilk adımlarını atar.
:::

::: check chk:pll-angle-sum
1. Bir üçgenin iki açısı $38^\circ$ ve $57^\circ$'dir. Üçüncü açıyı ve üç dış açıyı bulun.
2. Bir dik üçgenin bir açısı $24^\circ$'dir. Diğer dar açıyı bulun.
3. @thm:pll-angle-sum ispatındaki hangi adımlar Aksiyom 6'yı kullanır?
4. Bir ikizkenar üçgenin taban açısı $90^\circ$ olabilir mi? İki farklı gerekçe verin.
:::
