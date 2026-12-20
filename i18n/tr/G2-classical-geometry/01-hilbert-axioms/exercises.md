---
title: Alıştırmalar
source: content/G2-classical-geometry/01-hilbert-axioms/exercises.md
source_hash: "f1f78a3a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:hax-four-point {level=1}
@ex:hax-small-models içindeki dört noktalı modelin bir afin düzlem olduğunu gösterin. Altı doğrusunu paralel doğru sınıflarına ayırın.
:::

::: exercise exr:hax-two-lines {level=1}
Bir geliş geometrisinin iki farklı doğrusunun en çok bir ortak noktası olduğunu I1'den ispatlayın.
:::

::: exercise exr:hax-point-two-lines {level=1}
Bir geliş geometrisinde her noktanın en az iki doğru üzerinde olduğunu ispatlayın.
:::

::: exercise exr:hax-f3-plane {level=1}
$\mathbb{F}_3$ üzerindeki afin düzlemde $(0, 0)$ noktasından geçen dört doğruyu noktalarıyla birlikte yazın. $(1, 1)$ ve $(2, 0)$ noktalarından geçen doğruyu bulun.
:::

::: exercise exr:hax-seven-points {level=2}
Bir geliş geometrisinin şu iki özelliği vardır: her doğrunun tam üç noktası vardır ve herhangi iki doğru kesişir. Bu geometrinin tam yedi noktası ve yedi doğrusu olduğunu ispatlayın.
:::

::: exercise exr:hax-isosceles-converse {level=2}
Bir Hilbert düzleminde $ABC$, $B$ ve $C$ köşelerindeki açıları eş olan bir üçgen olsun. $AB \cong AC$ olduğunu ispatlayın. $ABC$ ve $ACB$ üçgenleri için AKA kuralını kullanın.
:::

::: exercise exr:hax-summit-angles {level=2}
$ABCD$ Saccheri dörtgeninin üst açılarının eş olduğunu ispatlayın. $DAB$ ve $CBA$ üçgenleri için KAK kuralını, sonra KKK kuralını kullanın.
:::

::: exercise exr:hax-taxicab-circle {level=2}
1. $O = (0, 0)$ için $d_T(O, P) = 1$ koşulunu sağlayan $P$ noktalarının kümesini çizin. Bunun bir kare olduğunu gösterin ve köşelerini bulun.
2. Yarıçapı $1$ olan, merkezleri farklı ve sonsuz çoklukta ortak noktası olan iki taksi çemberi bulun.
:::

::: exercise exr:hax-n-squared {level=2}
@prop:hax-finite-affine-counts önermesinin 3. maddesini ispatlayın: mertebesi $n$ olan bir afin düzlemin $n^2$ noktası vardır. Bir noktadan geçen doğruların üzerindeki noktaları sayın.
:::

::: exercise exr:hax-crossbar-proof {level=3}
@thm:hax-crossbar teoremini ispatlayın. $A$'nın $C$ ile $E$ arasında olduğu bir $E$ noktası alın ve Pasch aksiyomunu $EBC$ üçgenine ve $AD$ doğrusuna uygulayın.
:::

::: exercise exr:hax-summit-obtuse {level=3}
Derece ölçüsü olan bir Hilbert düzleminde, bir Saccheri dörtgeninin üst açılarının geniş açı olmadığını ispatlayın. $AC$ köşegeninin $A$ ve $C$ köşelerindeki açıların iç bölgesinde kaldığını kabul edin.
:::

::: exercise exr:hax-rectangle {level=3}
Derece ölçüsü olan bir Hilbert düzleminde çalışın.

1. Her üçgenin açı toplamının $180$ olduğunu kabul edin. Her Saccheri dörtgeninin bir dikdörtgen olduğunu ispatlayın.
2. Bir dikdörtgenin var olduğunu kabul edin. Her üçgenin açı toplamının $180$ olduğunu ispatlayın. @thm:hax-saccheri-legendre teoremini ve @thm:hax-parallel-equivalents teoreminden önce anılan olguyu kullanın.
:::

::: exercise exr:hax-pasch-independent {level=3}
Bu alıştırma, Pasch aksiyomunun I1, I2, I3 ve B1, B2, B3 aksiyomlarından çıkmadığını gösterir. $\mathbb{R}^2$'nin noktalarını ve doğrularını alın. $P(s) = (s, 1 - s)$ noktalarından oluşan $m$ doğrusu üzerinde, $\varphi(s)$ sayısı $\varphi(r)$ ile $\varphi(u)$ arasında kesin olarak bulunuyorsa $P(s)$, $P(r)$ ile $P(u)$ arasında olsun. Burada $\varphi$, $1$ ile $3$'ün yerini değiştirir ve öbür her gerçek sayıyı sabit bırakır. Öbür her doğru üzerinde alışılmış arasında olma bağıntısını koruyun.

1. I1, I2, I3 ve B1, B2, B3 aksiyomlarının sağlandığını gösterin.
2. $A = (0, 1)$, $B = (0, -1)$, $C = (2, -1)$ olsun ve $\ell$, $x$ ekseni olsun. $\ell$ doğrusunun $AB$ doğru parçasıyla kesiştiğini, $AC$ ile de $BC$ ile de kesişmediğini gösterin.
:::

::: exercise exr:hax-separation-collinear {level=3}
@thm:hax-plane-separation teoreminin ispatını tamamlayın. $A$, $B$, $C$, $m$ doğrusunun farklı noktaları olsun, hiçbiri $\ell$ üzerinde olmasın ve $\ell$, $AB$ ve $BC$ doğru parçalarıyla kesişsin. $\ell$ doğrusunun $AC$ doğru parçasıyla kesişmediğini ispatlayın. Geçişkenliğin ispatındaki gibi, $m$ dışında bir $E$ noktası kullanın.
:::

::: exercise exr:hax-affine-search {level=3 compute=true}
$0, 1, \dots, 8$ noktaları üzerinde mertebesi $3$ olan bütün afin düzlemleri bulan bir program yazın ve izomorfizmaya kadar kaç tane olduğuna karar verin. Sonra aynısını mertebe $4$ için yapın. Aramayı kısaltmak için @prop:hax-finite-affine-counts önermesindeki sayımları kullanın ve arama başlamadan önce olabildiğince çok doğruyu sabitleyin.
:::

::: exercise exr:hax-pasch-interior {level=4 source=pasch1882}
Bir Hilbert düzleminde $D$, $ABC$ üçgeninin her açısının iç bölgesinde bir nokta olsun. $D$'den geçen ve hiçbir köşeden geçmeyen her doğrunun üçgenin tam iki kenarıyla kesiştiğini ispatlayın.
:::

::: exercise exr:hax-saccheri-acute {level=4 source=saccheri1733}
Bir Hilbert düzleminde $ABCD$, üst açıları dar açı olan bir Saccheri dörtgeni olsun. $CD$ üst kenarının $AB$ tabanından daha uzun olduğunu, yani $AB$'nin $CD$'nin bir parçasına eş olduğunu ispatlayın. $AB$'nin orta noktası $M$'yi ve $CD$'nin orta noktası $N$'yi kullanın ve önce $MN$ doğrusunun her ikisine de dik olduğunu gösterin.
:::

::: exercise exr:hax-non-archimedean {level=4 source=hilbert1902}
Hilbert, $t$ değişkeninin fonksiyonlarından oluşan bir $\Omega(t)$ sıralı cismi kurdu. Bu cisimde $t$ her doğal sayıdan büyüktür ve her $\omega$ için $\sqrt{1 + \omega^2}$ vardır. @thm:hax-cartesian-model teoremindeki tanımlarla $\Omega(t)^2$ düzlemi bir Hilbert düzlemidir [@hilbert1902, Kısım 12].

1. Arşimet aksiyomunun, $(0, 0)$ noktasından $(1, 0)$ noktasına ve $(0, 0)$ noktasından $(t, 0)$ noktasına giden doğru parçaları için geçersiz olduğunu gösterin.
2. $\alpha$, $(0, 0)$ noktasındaki ve $(1, 0)$ ile $(t, 1)$ noktalarından geçen ışınlar arasındaki açı olsun; tanjantı $u = 1/t$ olsun. Tanjantı $s$ olan bir açı ile yanına eklenen $\alpha$ açısının, tanjantı $(s + u)/(1 - su)$ olan bir açı verdiğini bilinen bir olgu olarak kabul edin. Yan yana eklenen $k$ tane $\alpha$ açısının her $k$ için tanjantı en çok $2k/t$ olan bir açı verdiğini gösterin.
3. Bu düzlemin derece ölçüsü olmadığı sonucunu çıkarın.
:::

## Konuşalım

- Hilbert KAK kuralını aksiyom yaptı, Öklid ise bir üçgeni hareket ettirerek ispatladı. Şekilleri hareket ettirmeye dair bir aksiyom ne söylemek zorunda olurdu? Cevabınızı Bölüm 2'deki izometrilerle karşılaştırın.
- 1882'den önce kimse Pasch aksiyomundan kuşku duymadı, ama aksiyom Öklid'in listesinde yoktu. Herkesin kullandığı bir önerme, aksiyom listesinden neden kaybolabilir?
- Proje: Fano düzleminin yedi noktasının, doğruları doğrulara taşıyan bütün bire bir örten fonksiyonlarını, akıllıca bir sırayla elle ya da bir programla listeleyin. Kaç tane vardır ve bunların kaçı verilen bir noktayı sabit bırakır?
