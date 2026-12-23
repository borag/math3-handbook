---
title: Parçalara kesilen bölgeler
source: content/N2-multivariable-calculus/13-green/03-green-pieces.md
source_hash: "0c0a098b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok bölge temel bölge değildir ama onları sonlu sayıda temel parçaya kesebiliriz. L biçimli bir bölge iki dikdörtgenin birleşimidir, bir dairesel halka da dört çeyreğin birleşimidir.

::: proposition prop:green-pieces (Parçalara kesilen bir bölge için Green teoremi) {lean="none: the proof needs Green's theorem for an elementary region, which this library has not stated yet"}
$D$, sınırı birbiriyle kesişmeyen sonlu sayıda parçalı $C^1$ kapalı eğrinin birleşimi olan, kapalı ve sınırlı bir küme olsun. $D = D_1 \cup \dots \cup D_k$ olsun. Burada her $D_i$ bir temel bölgedir ve herhangi iki parça en çok sınırlarının sonlu sayıda parçalı $C^1$ eğrisinde kesişir. $\mathbf{F} = (P, Q)$, $D$'yi içeren açık bir kümede $C^1$ sınıfından olsun. O zaman şu eşitlik sağlanır:
$$ \int_{\partial D} P \, dx + Q \, dy = \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$
:::

::: proof
Her parça için @thm:green-elementary uygulanıp toplanırsa şunu buluruz:
$$ \sum_{i=1}^k \int_{\partial D_i} P \, dx + Q \, dy = \sum_{i=1}^k \iint_{D_i} \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA . $$
İki parça içeriği sıfır olan bir kümede kesişir, bu yüzden sağ taraf @prop:volume-additive gereğince $D$ üzerindeki çift katlı integraldir.

Şimdi sol tarafa bakalım. Her $D_i$ parçasının sınırı iki türlü yaydan oluşur. Dış yay $D$'nin sınırı üzerindedir, iç yay ise başka bir $D_j$ parçasıyla paylaşılır. İç yayın bir noktasının yakınında $D_i$ bir tarafta, $D_j$ öbür tarafta kalır. Her parça kendi sınırının solunda kaldığı için $\partial D_i$ ve $\partial D_j$ yay boyunca zıt yönlerde ilerler, @fig:green-cancellation içindeki resimde olduğu gibi. @thm:line-integral-reparametrization gereğince yay üzerindeki iki eğrisel integral birbirini götürür. Geriye, her birinin solunda $D$ bulunan dış yaylar kalır. Bunlar birlikte $\partial D$'yi pozitif yönlendirmesiyle oluşturur, bu yüzden sol taraf $\int_{\partial D} P \, dx + Q \, dy$ olur.
:::

::: figure fig:green-cancellation {fig=n2-green-cancellation width=0.85}
Kesikli bir doğru parçasıyla $D_1$ ve $D_2$ dikdörtgenlerine kesilmiş L biçimli bir $D$ bölgesi. $D_1$'in sınırı kesikli doğru parçası boyunca yukarı, $D_2$'nin sınırı aşağı doğru ilerler. Doğru parçası üzerindeki iki eğrisel integral birbirini götürür ve dıştaki oklar $D$'nin sınırını oluşturur.
:::

## Bir dairesel halka

$A = \{ \mathbf{x} \in \mathbb{R}^2 : 1 \le \lVert \mathbf{x} \rVert \le 2 \}$ olsun. İki eksen $A$'yı dört çeyreğe keser ve her çeyrek bir temel bölgedir. Örneğin birinci bölgedeki çeyrek, $0 \le x \le 2$ için $\varphi_1$ ve $\varphi_2(x) = \sqrt{4 - x^2}$ fonksiyonlarının grafikleri arasındaki bölgedir. Burada $x \le 1$ için $\varphi_1(x) = \sqrt{1 - x^2}$, $x \ge 1$ için $\varphi_1(x) = 0$'dır.

Bölge sınırının solunda ve iç çemberin dışında kaldığından, @fig:green-annulus içindeki resmin gösterdiği gibi iç çember saat yönünde, dış çember saat yönünün tersine ilerler. Orijin merkezli, $r$ yarıçaplı, saat yönünün tersine dolaşılan çembere $C_r$ diyelim. O zaman $A$'yı içeren açık bir kümede $C^1$ sınıfından bir $\mathbf{F}$ alanı için şu eşitlik geçerlidir:
$$ \int_{C_2} \mathbf{F} \cdot d\mathbf{r} - \int_{C_1} \mathbf{F} \cdot d\mathbf{r} = \iint_A \operatorname{curl} \mathbf{F} \, dA . $$ {#eq:green-annulus}

::: figure fig:green-annulus {fig=n2-green-annulus width=0.6}
$1 \le \lVert \mathbf{x} \rVert \le 2$ dairesel halkası, eksenler üzerindeki kesikli doğru parçalarıyla dört çeyreğe kesilmiş. Dış çember saat yönünün tersine, iç çember saat yönünde ilerler, böylece halka her ikisinin de solundadır. Her kesikli doğru parçası üzerinde iki çeyreğin sınırları zıt yönlerde ilerler.
:::

::: example ex:green-annulus-field (Bir dairesel halka üzerinde alan)
$\mathbf{F} = (-y^3, x^3)$ olsun, böylece $\operatorname{curl} \mathbf{F} = 3x^2 + 3y^2$ olur. Kutupsal koordinatlarda @eq:green-annulus eşitliğinin sağ tarafı şudur:
$$ \int_0^{2\pi} \int_1^2 3r^2 \cdot r \, dr \, d\theta = 2\pi \cdot \frac{3}{4} (2^4 - 1) = \frac{45\pi}{2} . $$
$(r\cos t, r\sin t)$ ile parametrize edilen $C_r$ üzerinde eğrisel integral şudur:
$$ \int_0^{2\pi} \big( r^4 \sin^4 t + r^4 \cos^4 t \big) \, dt = r^4 \cdot \frac{3\pi}{2} , $$
çünkü $\int_0^{2\pi} \cos^4 t \, dt = \int_0^{2\pi} \sin^4 t \, dt = 3\pi/4$ olur. Böylece sol taraf $16 \cdot 3\pi/2 - 3\pi/2 = 45\pi/2$ olur.
:::

@eq:green-annulus gereğince, halka üzerinde $\operatorname{curl} \mathbf{F} = 0$ ise iki çember üzerindeki eğrisel integraller eşittir. Vektör alanının iç çemberin içinde tanımlı olmak zorunda değildir. Bunu bir sonraki kısımda, orijinde tanımlı olmayan açı alanı için kullanacağız.

::: pitfall pit:green-hole-orientation (İç sınır saat yönünde ilerler)
Delikli bir bölgede, bütün sınır eğrilerini saat yönünün tersine dolaşmak sık yapılan bir hatadır. O zaman dairesel halka formülü $\int_{C_2} + \int_{C_1}$ biçiminde olurdu ve bu, $\mathbf{F} = (-y, x)$ için bile bozulur: çift katlı integral $2 \operatorname{area}(A) = 6\pi$ iken $\int_{C_2} + \int_{C_1} = 8\pi + 2\pi = 10\pi$ olur. İç çember saat yönünde alınırsa $8\pi - 2\pi = 6\pi$ buluruz.
:::

::: check chk:green-pieces
1. $[-2, 2]^2$ karesinden $(-1, 1)^2$ açık karesini çıkarın ve kalan bölgeyi dört dikdörtgene kesin. İki sınır karesinin yönünü verin.
2. $\mathbf{F}$, orijin çıkarılmış $\mathbb{R}^2$ üzerinde $C^1$ sınıfından olsun ve $\operatorname{curl} \mathbf{F} = 0$ olsun. $\int_{C_1} \mathbf{F} \cdot d\mathbf{r} = \int_{C_5} \mathbf{F} \cdot d\mathbf{r}$ eşitliği neden doğrudur?
:::
