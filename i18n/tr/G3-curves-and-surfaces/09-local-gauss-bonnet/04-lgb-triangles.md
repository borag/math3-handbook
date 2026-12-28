---
title: Jeodezik üçgenler
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/04-lgb-triangles.md
source_hash: "8ee0a8bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemde bir üçgenin açıları toplamı $\pi$'dir. Bir top üzerine büyük çemberlerin üç yayıyla bir üçgen çizerseniz toplam daha büyük olur. Örneğin bir köşesi kuzey kutbunda, iki köşesi ekvatorda ve boylamları $90^\circ$ farklı olan üçgenin üç dik açısı vardır. Eyer biçimli bir yüzeyde toplam daha küçüktür. Yerel Gauss-Bonnet teoremi tam miktarı verir ve @fig:lgb-triangles içindeki resim üç durumu gösteriyor.

## Açılar toplamı

::: definition def:lgb-geodesic-triangle (Jeodezik üçgen)
Pozitif yönlendirilmiş sınırı, kenarları jeodezik yayları (@def:geo-geodesic) olan bir eğrisel çokgen olan basit bir bölgeye **jeodezik çokgen** (geodesic polygon) denir. Üç köşesi olan bir jeodezik çokgene **jeodezik üçgen** (geodesic triangle) denir. Bir jeodezik çokgenin iç açıları, $\theta_i$ dış açıları olmak üzere $\pi - \theta_i$ sayılarıdır.
:::

Dış açılar $(-\pi, \pi)$ aralığında olduğundan iç açılar $(0, 2\pi)$ aralığındadır. Birim hızlı bir jeodeziğin her noktasında $\kappa_g = 0$ olur, bu yüzden bir jeodezik çokgenin kenarları boyunca @eq:lgb-gauss-bonnet içindeki ilk toplam $0$'dır.

::: theorem thm:lgb-angle-sum (Bir jeodezik çokgenin açılar toplamı) {lean="none: this library has only the step from the local Gauss-Bonnet formula, which is a hypothesis here"}
$P$, $n$ köşeli ve $\alpha_1, \dots, \alpha_n$ iç açılı bir jeodezik çokgen olsun. O zaman
$$ \alpha_1 + \dots + \alpha_n = (n - 2)\pi + \iint_P K\,dA . $$ {#eq:lgb-angle-sum}
Özel olarak, $\alpha$, $\beta$, $\gamma$ iç açılı bir jeodezik $T$ üçgeninde $\alpha + \beta + \gamma = \pi + \iint_T K\,dA$ olur.
:::

::: proof
Kenarlarda $\kappa_g = 0$ olduğundan @thm:lgb-gauss-bonnet, $\iint_P K\,dA + \sum_{i=1}^{n} (\pi - \alpha_i) = 2\pi$ eşitliğini verir. $\alpha_i$'lerin toplamını yalnız bırakın.
:::

Demek ki farkın işaretini $K$'nin işareti belirler. $K > 0$ olan yerde bir jeodezik üçgenin açıları toplamı $\pi$'den büyük, $K < 0$ olan yerde küçüktür. $K = 0$ olan bir yüzeyde ise tam $\pi$'dir. Açılar ve eğrilik içsel olduğundan, arazide büyük üçgenlerin açılarını ölçen bir haritacı, araziden ayrılmadan üçgenlerin içindeki toplam eğriliği bulabilir.

::: figure fig:lgb-triangles {fig=g3-lgb-triangles width=1.0}
Üç jeodezik üçgen. (a) Birim küre üzerinde, köşeleri kuzey kutbunda ve ekvatorun $0^\circ$ ile $70^\circ$ boylamlarında olan üçgen. Açılar $70^\circ$, $90^\circ$ ve $90^\circ$'dir, toplam $180^\circ$'yi $70^\circ$ aşar; bu da $7\pi/18$ alanına eşittir. (b) Bir silindir üzerinde: kenarlar iki helis ve bir çemberdir, toplam $180^\circ$'dir. (c) Psödoküre üzerinde, @ex:lgb-pseudosphere-triangle içindeki üçgen: toplam $164.9^\circ$'dir ve $180^\circ$'den $0.264$ alanı kadar eksiktir.
:::

::: example ex:lgb-cylinder-triangle (Silindir üzerinde bir üçgen)
$\mathbf{x}(u, v) = (\cos u, \sin u, v)$ silindirinde katsayılar $E = G = 1$ ve $F = 0$'dır, bu yüzden harita düzlemden gelen bir yerel izometridir ve $K = 0$ olur. Jeodezikler düzlemin doğrularının görüntüleridir: $v = \text{sabit}$ çemberleri, düşey doğrular ve helisler. Köşeleri $(0, 0)$, $(2, 0)$ ve $(1, 1.5)$ olan düzlem üçgenini alın. Görüntüsü, kenarları $v = 0$ çemberinin bir yayı ve helislerin iki yayı olan bir jeodezik üçgendir. Harita açıları koruduğundan iç açılar düzlem üçgeninin açılarıdır ve toplamları, @thm:lgb-angle-sum teoreminin $K = 0$ için söylediği gibi $\pi$'dir.
:::

## Girard teoremi

$r$ yarıçaplı bir kürede eğrilik $1/r^2$ sabitidir ve jeodezikler büyük çemberlerdir. O zaman @thm:lgb-angle-sum bir alan formülüne dönüşür.

::: theorem thm:lgb-girard (Girard teoremi) {lean="none: this library has only the step from the angle sum of a geodesic triangle, which is a hypothesis here"}
$r$ yarıçaplı bir küre üzerinde, $\alpha$, $\beta$, $\gamma$ iç açılı bir jeodezik $T$ üçgeninin alanı şudur:
$$ A(T) = r^2\,(\alpha + \beta + \gamma - \pi) . $$ {#eq:lgb-girard}
:::

::: proof
@thm:lgb-angle-sum gereğince $\alpha + \beta + \gamma - \pi = \iint_T r^{-2}\,dA = A(T)/r^2$.
:::

$\alpha + \beta + \gamma - \pi$ sayısı, üçgenin [küresel fazlalık]{.idx} değeridir. Teoremin eğriliği hiç kullanmayan ikinci bir ispatı vardır ve @fig:lgb-girard içindeki resim bu ispatı gösteriyor. Bir $\mathbf{p}$ noktasından karşıt $-\mathbf{p}$ noktasına giden iki büyük yarım çember küreyi iki [küresel ikigen]{.idx}e ayırır. Köşelerindeki açısı $\alpha$ olan bir küresel ikigenin alanı $2\alpha r^2$'dir. Gerçekten de $\mathbf{p}$'den geçen eksen etrafındaki bir dönme, küresel ikigenleri aynı açılı küresel ikigenlere taşır, bu yüzden bir küresel ikigenin alanı $\alpha$ ile orantılıdır. $\alpha = \pi$ için küresel ikigen bir yarım küredir, alanı $2\pi r^2$'dir.

Şimdi $T$'nin üç kenarını büyük çemberlere uzatın. Bu çemberlerin her çifti küreyi dört küresel ikigene ayırır. Açısı $\alpha$ olan köşede, $T$'yi içeren küresel ikigeni ve karşıt $-T$ üçgenini içeren karşıt küresel ikigeni alın. Böylece açısı $\alpha$ olan iki küresel ikigen elde edilir. Aynı yolla açısı $\beta$ olan iki ve $\gamma$ olan iki küresel ikigen bulunur. Bu altı küresel ikigen küreyi örter. $T$'nin ve $-T$'nin her noktasını üç kez, alanı olmayan üç çemberin yayları dışında kalan her noktayı bir kez örterler. Bu yüzden şu eşitlik geçerlidir:
$$ 2(2\alpha r^2 + 2\beta r^2 + 2\gamma r^2) = 4\pi r^2 + 2A(T) + 2A(-T) = 4\pi r^2 + 4A(T) , $$
Bu da @eq:lgb-girard eşitliğidir. İki ispat olması gerektiği gibi uyuşur: küre için yerel Gauss-Bonnet teoremi ve küresel ikigenlere ayırma aynı şeyi ölçer.

::: figure fig:lgb-girard {fig=g3-lgb-girard width=1.0}
Girard teoreminin küresel ikigenlerle ispatı. (a) Bir jeodezik $T$ üçgeni ve kenarlarının üç büyük çemberi. (b) Açısı $\alpha$ olan iki küresel ikigen: $T$'yi içeren küresel ikigen ve $-T$'yi içeren karşıt küresel ikigen. (c) Altı küresel ikigen birlikte: $T$'yi ve $-T$'yi üçer kez, kürenin geri kalanını bir kez örterler.
:::

::: example ex:lgb-icosahedron (Küresel yirmiyüzlü)
Düzgün bir yirmiyüzlünün yirmi yüzünü merkezinden $r$ yarıçaplı çevrel küreye izdüşürün. Bu, küreyi örten, on iki köşenin her birinde beş tane olan yirmi eş jeodezik üçgen verir. Demek ki her açı $2\pi/5$'tir ve @eq:lgb-girard gereğince her üçgenin alanı $r^2(6\pi/5 - \pi) = \pi r^2/5$ olur. Yirmi üçgenin alanı, olması gerektiği gibi, kürenin alanı olan $4\pi r^2$'dir.
:::

## Negatif eğrilikli üçgenler

Bölüm 12, psödokürenin $K = -1$ olduğunu ve üst yarı düzlemin $v > 1$ bölgesinin $(du^2 + dv^2)/v^2$ metriğiyle psödokürenin üzerine bir yerel izometriyle gönderildiğini gösterir (@ex:ccs-pseudosphere-map). Bu haritada jeodezikler düşey doğrular ve merkezleri $u$ ekseninde olan yarım çemberlerdir (@thm:ccs-hyperbolic-geodesics). Metrik standart iç çarpımın bir katı olduğundan açılar düzlemin açılarıdır.

::: example ex:lgb-pseudosphere-triangle (Psödoküre üzerinde bir üçgen)
Yarı düzlemde $A = (0, 1.5)$, $B = (0, 4)$ ve $C = (1.5, 2.5)$ noktalarını alın. $AB$ kenarı $u = 0$ doğrusu üzerindedir. $AC$ kenarı, $A$ ve $C$'den geçen ve merkezi $u$ ekseninde, $(25/12, 0)$ noktasında olan yarım çember üzerindedir. $BC$ kenarı da merkezi $(-5/2, 0)$ olan yarım çember üzerindedir. Üç yay $v > 1$ bölgesinde kalır, bu yüzden görüntüleri psödoküre üzerinde bir jeodezik üçgeni sınırlar. Yayların köşelerdeki teğetleri arasındaki açılar yaklaşık $35.75^\circ$, $57.99^\circ$ ve $71.13^\circ$'dir ve toplamları $164.88^\circ$'dir. Üçgenin alanı şudur:
$$ \int_0^{1.5} \int_{v_1(u)}^{v_2(u)} \frac{dv\,du}{v^2} \approx 0.26394 , $$
Burada $v_1$ ve $v_2$ iki yarım çemberi tanımlar. $K = -1$ olduğundan @thm:lgb-angle-sum, açılar toplamının $\pi - 0.26394$ yani $164.88^\circ$ olduğunu söyler. @exr:lgb-pseudosphere-triangle alıştırması ayrıntıları istiyor.
:::

Psödoküre üzerinde her jeodezik üçgenin açılar toplamı $\pi$'den küçüktür ve alanı $\pi$ eksi bu toplamdır, bu yüzden kenarları ne kadar uzun olursa olsun $\pi$'den küçüktür (@prop:ccs-hyperbolic-area).

## Küçük üçgenler

Açılar toplamı, küçük bir jeodezik üçgenin düzlem üçgeninden ne kadar uzak olduğunu da söyler. Küre üzerinde cevap, haritacıların klasik bir kuralıdır.

::: theorem thm:lgb-legendre (Legendre teoremi)
$T$, $r$ yarıçaplı bir küre üzerinde, $a$, $b$, $c$ kenarlı, $\alpha$, $\beta$, $\gamma$ açılı ve $\varepsilon = \alpha + \beta + \gamma - \pi$ küresel fazlalıklı bir jeodezik üçgen olsun. $\alpha'$, $\beta'$, $\gamma'$, aynı $a$, $b$, $c$ kenarlarına sahip düzlem üçgeninin açıları olsun. Üç kenar da en çok $\ell$ ise şu eşitlik geçerlidir:
$$ \alpha' = \alpha - \frac{\varepsilon}{3} + O\Big( \frac{\ell^4}{r^4} \Big) , $$
Aynısı $\beta'$ ve $\gamma'$ için de geçerlidir.
:::

Teoremi burada ispatlamıyoruz. Mesajı şudur: $\ell^2/r^2$ mertebesine kadar küre, $\varepsilon$ fazlalığını üç açıdan eşit olarak alır. @eq:lgb-girard gereğince fazlalık, alanın $r^2$'ye oranıdır ve alan düzlem üçgeninin alanına yakındır. Bu yüzden bir haritacı küresel bir üçgeni düzlem üçgeni gibi çözebilir: ölçülen her açıdan fazlalığın üçte birini çıkarır ve düzlem formüllerini kullanır. Dünya üzerinde ($r \approx 6371$ km) üç kenarı $50$ km olan bir üçgenin alanı yaklaşık $1083$ km$^2$'dir ve fazlalığı yaklaşık $2.67 \times 10^{-5}$, yani $5.5$ yay saniyesidir. Bu küçüktür ama on sekizinci yüzyılın iyi aletlerinin hatalarından büyüktür.

::: check chk:lgb-triangles
1. Birim küre üzerinde bir jeodezik üçgenin açıları $\frac{\pi}{2}$, $\frac{\pi}{3}$ ve $\frac{\pi}{3}$'tür. Alanını bulun.
2. $K < 0$ olan bir yüzey üzerinde bir jeodezik üçgenin iki dik açısı olabilir mi?
3. Bir yüzey üzerinde bir jeodezik dörtgenin dört dik açısı var. Toplam eğriliği kaçtır?
:::
