---
title: Yamalardan oluşan yüzeyler
source: content/N2-multivariable-calculus/15-stokes-gauss/03-sg-stokes-surface.md
source_hash: "5a2f755f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir küre, kapaklı bir silindir ya da bir teneke kutunun yüzeyi tek bir regüler yamayla verilemez. Böyle bir yüzeyi yamalara böleriz, her yamaya @thm:stokes-patch uygularız ve sonuçları toplarız. Akılar toplanınca bütün yüzeyden geçen akıyı verir. Eğrisel integraller toplanınca bütün yüzeyin kenarı boyunca alınan eğrisel integrali verir, çünkü her iç kenar her iki yönde birer kez olmak üzere iki kez dolaşılır ve bu iki dolaşım birbirini götürür. @fig:sg-stokes-cancellation bunu dört yamaya bölünmüş bir yüzey için gösteriyor.

::: figure fig:sg-stokes-cancellation {fig=n2-stokes-cancellation width=0.75}
Dört yamaya bölünmüş bir yüzey. Her yamanın sınır eğrisi, yamanın biraz içinde çizilmiştir. Dört yamanın da normali yukarı yönlüdür. Her iç kenar boyunca iki komşu eğri zıt yönlerde gider, bu yüzden eğrisel integralleri birbirini götürür. Geriye yüzeyin dış kenarı kalır ve yukarıdan bakıldığında saat yönünün tersine dolaşılır.
:::

## Sınırın yönlendirmesi

Götürme olabilmesi için yamaların yönlendirmeleri birbirine uymalıdır. Bunun için yönlendirilmiş bir yüzeye ve kenarında yönlendirmeye uyan bir yöne ihtiyaç vardır.

::: definition def:sg-induced-orientation (Sınırın indüklenmiş yönlendirmesi) {lean="none: the definition uses a vector that points into a curved surface, which this library has not defined yet"}
$S$, $\mathbf{n}$ yönlendirmesine sahip bir yüzey olsun. Kenarı $\partial S$, sonlu sayıda parçalı $C^1$ kapalı eğrinin birleşimi olsun. Eğrinin $\mathbf{v} \ne \mathbf{0}$ hız vektörüne sahip olduğu $\partial S$ üzerindeki her $\mathbf{p}$ noktasında $\mathbf{n}(\mathbf{p}) \times \mathbf{v}$ vektörü $S$'nin içine bakıyorsa, bu eğriler üzerindeki yöne **indüklenmiş yönlendirme** (induced orientation) denir. Bu yönle birlikte kenarı $\partial S$ ile gösteririz.
:::

$\mathbf{n} = \mathbf{e}_3$ olan $xy$-düzlemi için $\mathbf{e}_3 \times \mathbf{v} = (-v_2, v_1, 0)$ vektörü, $\mathbf{v}$'nin saat yönünün tersine çeyrek tur döndürülmüşüdür. Bu durumda tanım, @def:positively-oriented-boundary ile aynıdır. Bir dikdörtgen üzerindeki ve $\mathbf{n} = \mathbf{N}/\lVert \mathbf{N} \rVert$ olan bir yama için indüklenmiş yönlendirme, @sec:sg-stokes-patch kısmındaki sınır eğrisinin yönüdür. Sözle: başınız $\mathbf{n}$ yönünde olacak biçimde $\partial S$ boyunca yürüyün, yüzey solunuzda kalır. $\mathbf{n}$ yerine $-\mathbf{n}$ alırsak $\partial S$'nin yönü de değişir ve Stokes formülünün iki tarafının da işareti değişir.

::: theorem thm:stokes-surface (Stokes teoremi) {lean="none: the statement uses surfaces made of several patches and the induced orientation, which this library has not defined yet"}
$S$, yalnızca kenarları boyunca buluşan sonlu sayıda $C^2$ sınıfından regüler yamadan oluşan, $\mathbf{n}$ yönlendirmesine sahip kompakt ve yönlendirilmiş bir yüzey olsun. Kenarı $\partial S$, indüklenmiş yönlendirmeyle, sonlu sayıda parçalı $C^1$ kapalı eğrinin birleşimi olsun. $\mathbf{F}$, $S$'yi içeren bir açık küme üzerinde $C^1$ sınıfından olsun. O zaman şu eşitlik geçerlidir:
$$ \oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} = \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} . $$ {#eq:sg-stokes}
:::

Bu teoremi bu genellikte ispatlamıyoruz. Yamaların, @thm:stokes-patch içindeki gibi dikdörtgenler üzerinde dönüşümler olduğunu varsayın. Her iç kenarın da iki dikdörtgenin birer kenarının görüntüsü olduğunu ve bu iki kenarın zıt yönlerde dolaşıldığını varsayın. O zaman ispat, @eq:sg-stokes-patch eşitliğinin yamalar üzerinden toplanmasıdır. Akı integralleri @def:flux-integral gereğince toplanır ve iç kenarlar üzerindeki eğrisel integraller birbirini götürür. Tam bir ispat, teoremdeki her yüzeyin bu biçimde kesilebileceğini göstermelidir ve kenarlı yüzey kavramının kesin bir tanımını gerektirir. Bunlar G4 Manifoldlar cildinin araçlarıdır. Bu bölümdeki her yüzey için kesimi elle veriyoruz.

Teorem bir yönlendirme ister. @prop:mobius-not-orientable içindeki Möbius şeridinin yönlendirmesi yoktur, bu yüzden bir rotasyonelin ondan geçen akısının anlamı yoktur ve @thm:stokes-surface onun hakkında bir şey söylemez.

## Sonuçlar

Kenarları ve kenar üzerindeki indüklenmiş yönleri aynı olan $S_1$ ve $S_2$ yüzeyleri için şu eşitlik geçerlidir:
$$ \iint_{S_1} \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = \iint_{S_2} \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} , $$ {#eq:sg-same-boundary}
çünkü iki taraf da aynı eğrisel integrale eşittir. Bu yüzden @fig:sg-same-boundary içindeki gibi daha kolay yüzeyi seçebiliriz.

::: example ex:sg-hemisphere-disc (Yarım küre ve disk)
$\mathbf{F} = (y z, \ x z + x, \ x y)$ olsun ve $S$, dış normalli birim kürenin üst yarısı olsun. $(yz, xz, xy)$ alanı $xyz$'nin gradyanıdır, bu yüzden @chk:sg-curl-div gereğince rotasyoneli $\mathbf{0}$'dır ve $\operatorname{curl} \mathbf{F} = \operatorname{curl}(0, x, 0) = (0, 0, 1)$ olur. $S$'nin kenarı, yukarıdan bakıldığında saat yönünün tersine dolaşılan birim çemberdir. $xy$-düzlemindeki $\mathbf{e}_3$ normalli $D$ birim diskinin de kenarı ve bu kenarın yönü aynıdır. $D$ üzerinde integrand $\operatorname{curl} \mathbf{F} \cdot \mathbf{e}_3 = 1$ olur, bu yüzden şu bulunur:
$$ \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = \iint_D 1 \, dA = \pi . $$
Yarım küre üzerinde doğrudan hesap, @eq:surf-sphere-normal eşitliğindeki normali ister ve aynı sayıyı verir (@exr:sg-hemisphere).
:::

Küre ya da simit gibi bir [kapalı yüzey]{.idx}in kenarı yoktur. O zaman @eq:sg-stokes eşitliğinin sol tarafı 0'dır:
$$ \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = 0 \quad \text{her kapalı yönlendirilmiş yüzey için: } S . $$ {#eq:sg-closed-curl}
Küre için bunu iki yamayla görebiliriz. Dış normalli üst ve alt yarım kürenin kenarı aynıdır (ekvator), ama bu kenarın iki yarım kürede aldığı yönler zıttır. Yukarıdan bakıldığında üst yarım kürenin kenarı saat yönünün tersine, alt yarım kürenin kenarı saat yönünde dolaşılır. Bu yüzden iki akı birbirini götürür.

Stokes teoremi öbür yönde de işe yarar. Zor bir eğrisel integrali, seçtiğimiz bir yüzeyden geçen akıya çevirir.

::: example ex:sg-stokes-ellipse (Akıyla bir eğrisel integral)
$C$, $z = y$ düzleminin $x^2 + y^2 = 1$ silindirini kestiği eğri olsun ve yukarıdan bakıldığında saat yönünün tersine dolaşılsın. $\mathbf{F} = (-y^3, \ x^3, \ -z^3)$ olsun. Eğri bir elipstir ve doğrudan parametrizasyon, $\sin^4$ ve $\cos^4$ içeren bir integral verir. Bunun yerine $S$, düzlemin silindirin içindeki parçası, yani birim disk üzerinde $f(x, y) = y$ fonksiyonunun grafiği olsun ve normali yukarı yönlü $(0, -1, 1)$ olsun. İndüklenmiş yönlendirmeyle kenarı $C$'dir. Burada $\operatorname{curl} \mathbf{F} = (0, 0, 3x^2 + 3y^2)$ olur ve @eq:surf-graph-flux gereğince şu bulunur:
$$ \oint_C \mathbf{F} \cdot d\mathbf{r} = \iint_{x^2 + y^2 \le 1} 3(x^2 + y^2) \, dA = \int_0^{2\pi} \int_0^1 3 s^3 \, ds \, d\theta = \frac{3\pi}{2} . $$
:::

::: pitfall pit:sg-stokes-orientation (Normali ve kenarı uyumlu seçin)
Stokes teoremindeki işaret, $\mathbf{n}$ ile $\partial S$'nin yönü arasındaki uyuma bağlıdır. Üst yarım kürede dış normal alındığında ekvator, yukarıdan bakıldığında saat yönünün tersine dolaşılmalıdır, saat yönünde değil. Teoremi kullanmadan önce kenarın bir noktasında sağ el kuralını kontrol edin.
:::

::: check chk:sg-stokes-surface
1. $S$, @chk:surf-integral içindeki dış normalli kapalı teneke kutu olsun. $\mathbf{F} = (x^2 z, \ e^y, \ \sin(xz))$ olsun. Neden $\iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} = 0$ olduğunu hesaplamadan açıklayın.
2. $S$, $x^2 + y^2 = 1$, $0 \le z \le 1$ silindirinin dış normalli yan yüzü olsun. Kenarı iki çemberden oluşur. Bunların indüklenmiş yönlerini bulun.
:::
