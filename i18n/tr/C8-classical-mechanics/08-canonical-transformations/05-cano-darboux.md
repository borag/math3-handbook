---
title: "Darboux teoremi"
source: content/C8-classical-mechanics/08-canonical-transformations/05-cano-darboux.md
source_hash: "4b91cf3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kotanjant demette doğal koordinatlar kanoniktir. Alan formuyla bir küre gibi bir simplektik manifold ise böyle koordinatlar olmadan verilir. Bunlar var mıdır?

## Bir noktada

Tek bir noktada soru doğrusal cebirdir. @thm:form-symplectic-basis gereğince, dejenere olmayan $\omega_z$ formuyla $T_zN$ uzayının bir $e_1, \dots, e_n, f_1, \dots, f_n$ [[symplectic-basis|simplektik tabanı]] vardır:
$$ \omega_z(e_i, e_j) = 0 , \qquad \omega_z(f_i, f_j) = 0 , \qquad \omega_z(e_i, f_j) = \delta_{ij} . $$
@alg:form-symplectic-basis bir tane hesaplar. Bir vektörün koordinatları $(q, p)$ olsun, yani $w = \sum(q^ie_i + p_if_i)$ olsun. Bunlarla $\omega_z = \sum dq^i \wedge dp_i$'dir. Özel olarak, $\mathbb{R}^{2n}$ üzerinde sabit katsayılı bir formun doğrusal kanonik koordinatları vardır. Değişken katsayılı bir form için, $z$'de uyarlanmış bir harita genel olarak $z$'nin yakınındaki öbür noktalarda uyarlanmış değildir.

## Düzlemde

::: proposition prop:cano-darboux-planar (Bir alan formu için kanonik koordinatlar)
$f$, açık bir $U \subseteq \mathbb{R}^2$ kümesi üzerinde sıfırı olmayan pürüzsüz bir fonksiyon ve $\sigma = f\,dx \wedge dy$ olsun. Açık $R = (x_0 - a, x_0 + a) \times (y_0 - b, y_0 + b)$ dikdörtgeni $U$'nun içinde olsun. O zaman
$$ X = x , \qquad Y(x, y) = \int_{y_0}^yf(x, s)\,ds $$ {#eq:cano-darboux-planar}
$R$ üzerinde kanonik koordinatlardır: $(X, Y)$ dönüşümü $R$'den açık bir küme üzerine bir difeomorfizmadır ve $dX \wedge dY = \sigma$'dır.
:::

::: lean prop:cano-darboux-planar
:::

Bunu @exr:cano-darboux-planar alıştırmasında ispatlarsınız. İntegral $R$'de kalır; bir dikdörtgen almamızın nedeni budur. Genel bir $U$'da $(x, y_0)$'dan $(x, y)$'ye giden düşey doğru parçası $U$'dan çıkabilir.

::: example ex:cano-darboux-planar (Alanın düz şeritleri)
Düzlem üzerinde $f = 1 + x^2 + y^2$ ve $y_0 = 0$ olsun. O zaman $Y = (1 + x^2)y + \frac13y^3$'tür. @fig:cano-darboux-planar içinde $Y = \text{sabit}$ eğrileri $x$ ve $y$ düzleminde çizilmiştir. $x = \text{sabit}$ doğrularıyla birlikte düzlemi, $\sigma$-alanı aynı $\frac14$ olan hücrelere ayırırlar. $X$ ve $Y$ düzleminde bu hücreler eşit karelerdir.
:::

::: figure fig:cano-darboux-planar {fig=c8-cano-darboux-planar width=0.95}
$\sigma = (1 + x^2 + y^2)\,dx \wedge dy$ için kanonik koordinatlar. (a) $x = \text{sabit}$ doğruları ve $Y = \text{sabit}$ eğrileri; değerlerin aralığı $\frac12$'dir. (b) $X$ ve $Y$ koordinatlarında aynı ağ. Boyalı hücrenin (a)'da $\sigma$-alanı $\frac14$, (b)'de alışılmış alanı $\frac14$'tür.
:::

::: example ex:cano-sphere (Küre üzerinde yükseklik)
Birim küre üzerinde $\varphi$ boylamını ve $\lvert\beta\rvert < \pi/2$ ile $\beta$ enlemini kullanın. Dışa doğru normal için alan formu $\cos\beta\,d\varphi \wedge d\beta$'dır. $y_0 = 0$ ile $Y = \sin\beta$'yı, yani $z$ yüksekliğini elde ederiz. Demek ki $\sigma = d\varphi \wedge dz$'dir ve boylam ile yükseklik, kutuplardan ve bir meridyenden uzakta kanonik koordinatlardır. Alanları korurlar: iki yükseklik arasındaki kuşağın alanı, yüksekliklerin farkının $2\pi$ katıdır.
:::

## Genel teorem

::: theorem thm:cano-darboux (Darboux teoremi) {lean="none: Mathlib does not have the theorem of Darboux, and the book gives only the idea of the proof here"}
$\omega$, $2n$ boyutlu bir $N$ manifoldu üzerinde kapalı ve dejenere olmayan bir $2$-form olsun. O zaman $N$'nin her noktasının kanonik koordinatları olan bir komşuluğu, yani $\omega = \sum_i dq^i \wedge dp_i$ olan bir haritası vardır.
:::

Bu teoremi, G4'ün @sec:dfm-symplectic kısmında yaptığı gibi, ifade eder ve tam ispatı G16'ya (@thm:darb-darboux) bırakırız. İspatlar [@arnold1989, §43] ve [@lee2013, Bölüm 22] içindedir. Moser'in fikri kısadır. Noktanın $0$ olduğu ve $0$'da $\omega$'nın, sabit katsayılarla genişletilmiş $\omega_0 = \sum dq^i \wedge dp_i$ standart biçimini aldığı bir harita seçin. İki formu $\omega_t = \omega_0 + t(\omega - \omega_0)$ ile birleştirin. $0$'ın yakınında $0 \le t \le 1$ için her $\omega_t$ dejenere olmayan bir formdur. Poincaré lemması (@thm:drc-poincare-lemma) gereğince $\omega - \omega_0 = d\alpha$'dır ve $0$ noktasında $\alpha = 0$ seçebiliriz. $Z_t$ alanları $i_{Z_t}\omega_t = -\alpha$ ile verilsin. Bu alanların akışı $0$'ın yakınında $\omega_0$'ı $\omega$'ya taşır, çünkü $\omega_t$'nin $t$'ye göre değişimi ile $Z_t$ boyunca değişimi birbirini götürür. Adımları @exr:cano-moser alıştırmasında tamamlarsınız.

$\omega$ üzerindeki her iki varsayım da gereklidir. Her noktanın yakınında $\omega = \sum dq^i \wedge dp_i$ ise $\omega$ kapalıdır ve dejenere değildir.

Teoremin şaşırtıcı bir yanı vardır. Bir [[riemannian-metric|Riemann metriğinin]] bir eğriliği vardır ve genel olarak hiçbir harita onu bir noktanın yakınında düz metriğe eşit yapmaz. Bir simplektik formun böyle bir yerel değişmezi yoktur. Bir noktanın yakınında, aynı boyutlu bütün simplektik manifoldlar aynı görünür. Aralarındaki farklar yalnızca büyük ölçekte, örneğin toplam hacimde ortaya çıkabilir.

::: check chk:cano-darboux
1. $r > 0$, $\lvert\theta\rvert < \pi$ üzerinde $r\,dr \wedge d\theta$ için $X = r$ olan $(X, Y)$ kanonik koordinatlarını bulun. $Y = \theta$ olan başkalarını bulun.
2. $\sigma = (1 + y^2)\,dx \wedge dy$ olsun. $y_0 = 0$ ile @prop:cano-darboux-planar kullanarak $(X, Y)$'yi bulun.
3. $\mathbb{R}^4$ üzerinde $\sigma = (1 + (q^2)^2)\,dq^1 \wedge dp_1 + dq^2 \wedge dp_2$ olsun. @thm:cano-darboux neden uygulanmaz?
:::
