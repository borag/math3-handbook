---
title: Alıştırmalar
source: content/G2-classical-geometry/03-space-isometries/exercises.md
source_hash: "0ff54875"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:isp-permutation-axis {level=1}
Her dönmenin eksenini ve açısını bulun.

1. Satırları $(0, 1, 0)$, $(0, 0, 1)$, $(1, 0, 0)$ olan matris.
2. Satırları $(0, 1, 0)$, $(1, 0, 0)$, $(0, 0, -1)$ olan matris.
:::

::: exercise exr:isp-tetra-dual {level=1}
Köşeleri $(1, 1, 1)$, $(1, -1, -1)$, $(-1, 1, -1)$, $(-1, -1, 1)$ olan dörtyüzlünün dört yüzünün merkezlerini bulun. Bu merkezlerin düzgün bir dörtyüzlünün köşeleri olduğunu gösterin. Birinci dörtyüzlüyü ikinciye dönüştüren çarpanı ve matrisi verin.
:::

::: exercise exr:isp-icosahedron-edges {level=1}
@thm:isp-five-solids içindeki yirmiyüzlünün her köşesi için, uzaklığı $2$ olan tam beş başka köşe bulunduğunu ve köşeler arasındaki bütün öbür uzaklıkların daha büyük olduğunu gösterin. Buradan yirmiyüzlünün $30$ ayrıtı ve $20$ yüzü olduğunu çıkarın ve Euler formülünü kontrol edin.
:::

::: exercise exr:isp-two-reflections {level=2}
$(x, y, z) \mapsto (-y, x, z)$ dönmesini iki düzleme göre yansımanın çarpımı olarak yazın. Sonra $(x, y, z) \mapsto (-y, x, z + 2)$ vida hareketini dört yansımanın çarpımı olarak yazın ve üçünün yetmediğini gösterin.
:::

::: exercise exr:isp-types {level=2}
Her izometrinin türünü bulun. Bir dönme, vida hareketi ya da dönel yansıma için eksenini ve açısını, bir yansıma ya da kayan yansıma için düzlemini verin.

1. $(x, y, z) \mapsto (z + 1, x + 1, y + 1)$.
2. $(x, y, z) \mapsto (2 - x, -y, -z)$.
3. $(x, y, z) \mapsto (x + 1, y, -z)$.
4. $(x, y, z) \mapsto (-y, x, -z)$.
:::

::: exercise exr:isp-prism {level=2}
Bir kutunun tabanı kenarı $1$ olan bir kare, yüksekliği $2$'dir. Dönme grubunu ve tam simetri grubunu mertebeleriyle birlikte bulun. Her biri @thm:isp-finite-o3 içindeki hangi türdendir?
:::

::: exercise exr:isp-octahedral-classes {level=2}
Sekizyüzlü grubu $\mathcal{O}$'nun eşlenik sınıflarını bulun. @lem:isp-conjugate lemmasını kullanın ve her sınıfı, @thm:isp-octahedral içindeki izomorfizma altında $S_4$'ün bir devir tipiyle eşleştirin.
:::

::: exercise exr:isp-rodrigues-111 {level=2}
@thm:isp-rodrigues teoremini kullanarak $\mathbf{u} = (1, 1, 1)/\sqrt{3}$ ekseni etrafında $2\pi/3$ dönmesinin matrisini bulun. Bunu @ex:isp-cyclic içindeki $C$ matrisiyle karşılaştırın. $-2\pi/3$ dönmesi nedir?
:::

::: exercise exr:isp-cube-48 {level=2}
$(\pm 1, \pm 1, \pm 1)$ küpünün tam simetri grubunun $\mathcal{O} \times \{\pm I\}$ olduğunu ve $48$ eleman içerdiğini gösterin. Bunların kaçı düzleme göre yansımadır, kaçı dönel yansımadır?
:::

::: exercise exr:isp-euler-eigen {level=3}
@thm:isp-euler teoremine özdeğerlerle ikinci bir ispat verin. $A$, $SO(3)$ içinde olsun. $A$'nın her karmaşık özdeğerinin mutlak değerinin $1$ olduğunu ve karakteristik polinomun gerçek bir kökü bulunduğunu gösterin. Üç özdeğerin çarpımını kullanarak $1$'in bir özdeğer olduğunu gösterin.
:::

::: exercise exr:isp-five-solids-unique {level=3}
Schläfli simgesi aynı olan iki düzgün çokyüzlünün benzer olduğunu gösterin. İkisini de ayrıtları eşit olacak biçimde ölçekleyin. Birincinin bir köşesini ve ayrıtlarını ikincinin köşesine ve ayrıtlarına götürün ve bu izometrinin birinci cismin tamamını ikinci cismin üzerine gönderdiğini gösterin.
:::

::: exercise exr:isp-pole-icosahedron {level=3}
@thm:isp-finite-so3 içindeki $(2, 3, 5)$ durumunu tamamlayın. $\Omega$, $12$ kutuptan oluşan yörünge olsun. $\Omega$ içindeki her $p$ için $-p$'nin $\Omega$ içinde olduğunu ve öbür $10$ noktanın $p$'ye dik düzlemlerde iki düzgün beşgen oluşturduğunu gösterin. Sonra $\Omega$'nın düzgün bir yirmiyüzlünün köşeler kümesi olduğunu gösterin.
:::

::: exercise exr:isp-trace-class {level=3}
$SO(3)$ içindeki iki elemanın ancak ve ancak izleri aynıysa $SO(3)$ içinde eşlenik olduğunu gösterin. Aynısı $\mathcal{O}$ grubunda doğru mu? $\mathcal{I}$ grubunda?
:::

::: exercise exr:isp-full-groups {level=3 compute=true}
$\mathcal{I} \times \{\pm I\}$ grubunun $120$ elemanını listelemek için, üreteçler arasında $-I$ olacak biçimde `examples/G2/rot3` içindeki `Generate` fonksiyonunu kullanın. Elemanları determinanta ve ize göre sıralayın. $15$ yansımayı ve aynalarının düzlemlerini bulun, yön değiştiren öbür elemanların dönel yansıma olduğunu kontrol edin. Aynısını küpün tam grubunun $48$ elemanı için yapın.
:::

::: exercise exr:isp-euler-sphere {level=4 source=euler1776}
Euler teoremini bir küre için ifade etti: bir kürenin merkezi etrafındaki her harekette bir çap yerinde kalır. Bunu matris kullanmadan, geometriyle ispatlayın. Hareket bir $A$ noktasını $B$'ye, $B$ noktasını $C$'ye götürsün ve $AB$ ile $BC$ yaylarını ikiye bölen düzlemlere bakın.
:::

::: exercise exr:isp-klein-vertices {level=4 source=klein1884}
Klein yirmiyüzlüyü, iki köşesi kutuplarda olacak biçimde birim kürenin içine koyar ve küreyi kuzey kutbundan karmaşık düzleme stereografik olarak izdüşürür. $\varepsilon = e^{2\pi i/5}$ olsun. Köşelerin $0$, $\infty$ ve $\nu = 0, \ldots, 4$ için $\varepsilon^\nu(\varepsilon + \varepsilon^4)$ ile $\varepsilon^\nu(\varepsilon^2 + \varepsilon^3)$ biçimindeki on noktaya gittiğini gösterin.
:::

::: exercise exr:isp-dihedral-angle {level=4 source=coxeter1973}
Coxeter, $\{p, q\}$ düzgün çokyüzlüsünün dihedral açısı $\delta$'yı $\sin(\delta/2) = \cos(\pi/q) / \sin(\pi/p)$ ile verir. Bu formülü ispatlayın ve beş cisim için $\delta$'yı hesaplayın. Küp ve sekizyüzlü için bulduğunuz değerleri @thm:isp-five-solids içindeki koordinatlarla kontrol edin.
:::

## Konuşalım

- Bir vida hareketinin sabit noktası yoktur ama sabit bir doğrusu, yani ekseni vardır. Uzayın hangi izometrilerinin sabit bir doğrusu, hangilerinin sabit bir noktası vardır?
- Beş Platon cismi zarlarda, moleküllerde ve virüslerde görülür. Birçok virüs neden küp biçiminde değil de yirmiyüzlü biçimindedir?
- Proje: beş cismin kâğıttan modellerini yapın. Her biri için dönme eksenlerini işaretleyin ve dönmeleri @prop:isp-order ile sayın.
