---
title: Bir yama için Stokes teoremi
source: content/N2-multivariable-calculus/15-stokes-gauss/02-sg-stokes-patch.md
source_hash: "d0fb4424"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$R = [a, b] \times [c, d]$, $uv$-düzleminde bir dikdörtgen olsun ve $\mathbf{r}$, $R$'yi uzaya göndersin. @def:positively-oriented-boundary içindeki pozitif yönlendirilmiş $\partial R$ sınırı, $R$'nin dört kenarını sırayla dolaşır. Bu sınırın görüntüsü uzayda kapalı bir eğridir:
$$ \mathbf{r}(\partial R) : \quad \text{dört eğri: } \mathbf{r}(u, c), \ \mathbf{r}(b, v), \ \mathbf{r}(u, d), \ \mathbf{r}(a, v) , $$
birinci eğride $u$ artar, ikincide $v$ artar, üçüncüde $u$ azalır, dördüncüde $v$ azalır. Bu eğriye yamanın [sınır eğrisi]{.idx} deriz. @fig:sg-stokes-patch bir yamayı, sınır eğrisini ve $\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$ normalini gösteriyor. Başınız $\mathbf{N}$ yönünde olacak biçimde sınır eğrisi boyunca yürürseniz yüzey solunuzda kalır. Bu, [sağ el kuralı]{.idx}dır: sağ elinizin parmakları sınır eğrisi boyunca kıvrıldığında başparmak $\mathbf{N}$ yönünü gösterir.

::: figure fig:sg-stokes-patch {fig=n2-stokes-patch width=0.95}
(a) $R = [0, 1] \times [0, 1]$ dikdörtgeni ve pozitif yönlendirilmiş sınırı. (b) Dikdörtgenin $\mathbf{r}(u, v) = (u, v, 0.3 + 0.4 \sin(2.5u) \cos(2v))$ yaması altındaki görüntüsü, $\partial R$'den gelen oklarıyla $\mathbf{r}(\partial R)$ sınır eğrisi ve $\mathbf{r}(0.5, 0.5)$ noktasındaki $\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$ normali. Yönlendirmeler sağ el kuralı gereğince uyuşur.
:::

## Teorem

::: lemma lem:sg-curl-antisymmetric (Rotasyonel ve türev)
$\mathbf{F}$, $U \subseteq \mathbb{R}^3$ açık kümesi üzerinde $C^1$ sınıfından olsun, $J = D\mathbf{F}(\mathbf{x})$ bu alanın $U$'nun bir $\mathbf{x}$ noktasındaki Jacobi matrisi olsun ve $\mathbf{c} = \operatorname{curl} \mathbf{F}(\mathbf{x})$ olsun. O zaman $\mathbb{R}^3$'ün her $\mathbf{w}$, $\mathbf{v}$ ve $\mathbf{u}$ vektörü için şunlar geçerlidir:
$$ (J - J^{\mathsf{T}}) \mathbf{w} = \mathbf{c} \times \mathbf{w} , \qquad \mathbf{v} \cdot J \mathbf{u} - \mathbf{u} \cdot J \mathbf{v} = \mathbf{c} \cdot (\mathbf{u} \times \mathbf{v}) . $$
:::

::: proof
$J$ matrisinin $i$'nci satır ve $j$'nci sütundaki elemanı $\partial F_i / \partial x_j$'dir. $(J - J^{\mathsf{T}}) \mathbf{w}$ vektörünün ilk koordinatı şudur:
$$ (P_y - Q_x) w_2 + (P_z - R_x) w_3 = c_2 w_3 - c_3 w_2 , $$
bu da $\mathbf{c} \times \mathbf{w}$ vektörünün ilk koordinatıdır. Diğer iki koordinat, harfler devirli olarak kaydırılarak yapılan aynı hesaptır. İkinci formül için $\mathbf{v} \cdot J\mathbf{u} - \mathbf{u} \cdot J\mathbf{v} = \mathbf{v} \cdot J\mathbf{u} - \mathbf{v} \cdot J^{\mathsf{T}}\mathbf{u} = \mathbf{v} \cdot (\mathbf{c} \times \mathbf{u})$ olur. A1'deki karma çarpım kuralı (@prop:triple-product) gereğince bu, $\mathbf{c} \cdot (\mathbf{u} \times \mathbf{v})$'ye eşittir.
:::

::: lean lem:sg-curl-antisymmetric
:::

::: theorem thm:stokes-patch (Bir yama için Stokes teoremi) {lean="none: the proof needs the line integral pulled back to the rectangle and the symmetry of the second derivatives of r, and it is long"}
$R = [a, b] \times [c, d]$ olsun ve $\mathbf{r}$, $R$'yi içeren bir açık kümeden $\mathbb{R}^3$'e giden $C^2$ sınıfından bir dönüşüm olsun. $\mathbf{F}$, $\mathbf{r}(R)$'yi içeren bir $U$ açık kümesi üzerinde $C^1$ sınıfından bir vektör alanı olsun. O zaman şu eşitlik geçerlidir:
$$ \oint_{\mathbf{r}(\partial R)} \mathbf{F} \cdot d\mathbf{r} = \iint_R \operatorname{curl} \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \big( \mathbf{r}_u \times \mathbf{r}_v \big) \, du \, dv . $$ {#eq:sg-stokes-patch}
$\mathbf{r}$, $R$ üzerinde görüntüsü $S$ olan bir regüler yüzey yamasıysa sağ taraf, @def:flux-integral içindeki $\iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S}$ akısıdır.
:::

@eq:sg-stokes-patch formülüne **Stokes teoremi** (Stokes's theorem) denir. İspat, eğrisel integrali dikdörtgene geri taşır, orada Green teoremini uygular ve ortaya çıkan skaler rotasyoneli zincir kuralıyla hesaplar.

::: proof
$R$'yi içeren bir açık küme üzerinde iki fonksiyon tanımlayalım:
$$ p(u, v) = \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \mathbf{r}_u(u, v) , \qquad q(u, v) = \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \mathbf{r}_v(u, v) . $$
$\mathbf{F}$ $C^1$, $\mathbf{r}$ ise $C^2$ sınıfından olduğu için bu fonksiyonlar $C^1$ sınıfındandır.

Önce eğrisel integrali taşıyalım. $t \mapsto (u(t), v(t))$, $\partial R$'nin bir kenarı boyunca ilerlesin. Bunun görüntüsü olan $t \mapsto \mathbf{r}(u(t), v(t))$ eğrisinin hız vektörü, zincir kuralı (@thm:chain-rule-rn) gereğince $\mathbf{r}_u u' + \mathbf{r}_v v'$ olur. Dolayısıyla şu eşitlik geçerlidir:
$$ \mathbf{F}(\mathbf{r}) \cdot \frac{d}{dt} \mathbf{r}\big( u(t), v(t) \big) = p \, u' + q \, v' , $$
yani $\mathbf{F}$'nin kenarın görüntüsü boyunca eğrisel integrali, $(p, q)$ düzlem alanının kenar boyunca eğrisel integraline eşittir. Dört kenarı toplayınca şu bulunur:
$$ \oint_{\mathbf{r}(\partial R)} \mathbf{F} \cdot d\mathbf{r} = \int_{\partial R} p \, du + q \, dv . $$

Sonra dikdörtgen için Green teoremi (@thm:green-rectangle) bunu $\iint_R (q_u - p_v) \, du \, dv$ integraline çevirir. İntegrandı hesaplayalım. $J = D\mathbf{F}(\mathbf{r}(u, v))$ yazalım. Zincir kuralı ve iç çarpımın çarpım kuralı gereğince şunlar bulunur:
$$ q_u = J\mathbf{r}_u \cdot \mathbf{r}_v + \mathbf{F}(\mathbf{r}) \cdot \mathbf{r}_{vu} , \qquad p_v = J\mathbf{r}_v \cdot \mathbf{r}_u + \mathbf{F}(\mathbf{r}) \cdot \mathbf{r}_{uv} . $$
$\mathbf{r}$ dönüşümü $C^2$ sınıfından olduğu için Schwarz teoremi (@thm:schwarz) gereğince $\mathbf{r}_{uv} = \mathbf{r}_{vu}$ olur ve ikinci terimler birbirini götürür. $\mathbf{u} = \mathbf{r}_u$ ve $\mathbf{v} = \mathbf{r}_v$ alınırsa @lem:sg-curl-antisymmetric gereğince şu bulunur:
$$ q_u - p_v = \mathbf{r}_v \cdot J\mathbf{r}_u - \mathbf{r}_u \cdot J\mathbf{r}_v = \operatorname{curl} \mathbf{F}(\mathbf{r}) \cdot (\mathbf{r}_u \times \mathbf{r}_v) . $$
Bu, @eq:sg-stokes-patch formülünün integrandıdır. Teoremin son cümlesi, $D = R$ alınarak @def:flux-integral ile elde edilir.
:::

Teorem, $\mathbf{r}$'nin birebir olmasını da $\mathbf{N} \ne \mathbf{0}$ olmasını da gerektirmez. Bu yüzden diskler ve yarım küreler gibi yüzeyler için kullanışlıdır: bunların bir dikdörtgen üzerindeki doğal dönüşümleri sınırda birebir değildir. $R$'nin bir kenarı tek bir noktaya gönderiliyorsa bu kenarın görüntüsü eğrisel integrale 0 katkı yapar. İki kenar aynı eğrinin üzerine zıt yönlerde gönderiliyorsa katkıları birbirini götürür. İki durumda da sınır eğrisi, gördüğümüz kenara indirgenir.

::: example ex:sg-stokes-paraboloid (Bir paraboloit)
$\mathbf{F} = (z, x, y)$ olsun ve $S$, $z = 1 - x^2 - y^2$ paraboloidinin $xy$-düzleminin üstünde kalan parçası olsun. $R = [0, 1] \times [0, 2\pi]$ üzerinde $\mathbf{r}(s, \theta) = (s \cos\theta, \ s \sin\theta, \ 1 - s^2)$ dönüşümünü kullanın. $s = 0$ kenarı en üstteki $(0, 0, 1)$ noktasına gider. $\theta = 0$ ve $\theta = 2\pi$ kenarları aynı eğriye zıt yönlerde gider. $s = 1$ kenarı, $xy$-düzlemindeki birim çembere saat yönünün tersine gider. Yani eğrisel integral, birim çember etrafındaki dolaşımdır. $\mathbf{r} = (\cos\theta, \sin\theta, 0)$ için $\mathbf{F} = (0, \cos\theta, \sin\theta)$ olur ve şu bulunur:
$$ \oint \mathbf{F} \cdot d\mathbf{r} = \int_0^{2\pi} (0, \cos\theta, \sin\theta) \cdot (-\sin\theta, \cos\theta, 0) \, d\theta = \int_0^{2\pi} \cos^2\theta \, d\theta = \pi . $$
Öbür taraf için $\operatorname{curl} \mathbf{F} = (1 - 0, \ 1 - 0, \ 1 - 0) = (1, 1, 1)$ olur ve şu bulunur:
$$ \mathbf{r}_s \times \mathbf{r}_\theta = (\cos\theta, \sin\theta, -2s) \times (-s \sin\theta, s \cos\theta, 0) = (2s^2 \cos\theta, \ 2s^2 \sin\theta, \ s) . $$
$\cos\theta$ ve $\sin\theta$ içeren terimlerin $[0, 2\pi]$ üzerindeki integrali 0'dır, bu yüzden akı $\int_0^{2\pi} \int_0^1 s \, ds \, d\theta = \pi$'dir. İki taraf uyuşur. Normalin üçüncü koordinatı pozitiftir, yani normal yukarı bakar; çember de sağ el kuralının söylediği gibi yukarıdan bakıldığında saat yönünün tersine döner.
:::

## Rotasyonelin anlamı

Şimdi @eq:sg-curl-limit formülünü ispatlayabiliriz. $\mathbf{n}$ bir birim vektör olsun ve $\mathbf{a}$, $\mathbf{b}$, $\mathbf{n}$ ortonormal olacak ve $\mathbf{a} \times \mathbf{b} = \mathbf{n}$ olacak biçimde $\mathbf{a}$ ile $\mathbf{b}$ birim vektörlerini seçin. $\mathbf{p}$ çevresinde, $\mathbf{n}$'ye ortogonal düzlemdeki $\rho$ yarıçaplı $D_\rho$ diski, $[0, \rho] \times [0, 2\pi]$ dikdörtgeninin şu dönüşüm altındaki görüntüsüdür:
$$ \mathbf{r}(s, \theta) = \mathbf{p} + s \cos\theta \, \mathbf{a} + s \sin\theta \, \mathbf{b} . $$

::: proposition prop:sg-curl-circulation (Dolaşım yoğunluğu olarak rotasyonel) {lean="none: the proof needs Stokes's theorem for a patch, which this library has not stated yet"}
$\mathbf{F}$, $\mathbf{p}$ noktasını içeren bir $U$ açık kümesi üzerinde $C^1$ sınıfından olsun ve $\mathbf{n}$, $D_\rho$ ile $\mathbf{r}$ yukarıdaki gibi olsun. $C_\rho$, $D_\rho$'nun $\theta \mapsto \mathbf{r}(\rho, \theta)$ ile dolaşılan sınır çemberi olsun. O zaman @eq:sg-curl-limit geçerlidir.
:::

::: proof
Burada $\mathbf{r}_s \times \mathbf{r}_\theta = (\cos\theta \, \mathbf{a} + \sin\theta \, \mathbf{b}) \times s(-\sin\theta \, \mathbf{a} + \cos\theta \, \mathbf{b}) = s (\cos^2\theta + \sin^2\theta) \, \mathbf{a} \times \mathbf{b} = s \, \mathbf{n}$ olur. @ex:sg-stokes-paraboloid örneğindeki gibi $\mathbf{r}$'nin sınır eğrisi $C_\rho$'ya indirgenir. Böylece @thm:stokes-patch şunu verir:
$$ \oint_{C_\rho} \mathbf{F} \cdot d\mathbf{r} = \int_0^{2\pi} \int_0^\rho g\big( \mathbf{r}(s, \theta) \big) \, s \, ds \, d\theta , \qquad g = \mathbf{n} \cdot \operatorname{curl} \mathbf{F} . $$
$\varepsilon > 0$ olsun. $g$ sürekli olduğundan $\rho$ küçükken $D_\rho$ üzerinde $\lvert g(\mathbf{x}) - g(\mathbf{p}) \rvert < \varepsilon$ olur. $s$'nin $[0, \rho] \times [0, 2\pi]$ üzerindeki integrali $\pi \rho^2$'dir. Dolayısıyla sağ taraf $\pi \rho^2 g(\mathbf{p})$'den en çok $\pi \rho^2 \varepsilon$ kadar farklıdır ve $\pi \rho^2$'ye bölmek limiti verir.
:::

::: check chk:sg-stokes-patch
1. @thm:stokes-patch ifadesini $\mathbf{F} = (-y, x, 0)$ alanı ve birim kürenin üst yarısı için, küresel koordinatların $[0, \pi/2] \times [0, 2\pi]$ üzerindeki $\mathbf{r}(\varphi, \theta)$ dönüşümüyle doğrulayın. Dikdörtgenin hangi kenarları eğrisel integrale katkı yapar?
2. $[0, 1]^2$ üzerinde $\mathbf{r}(u, v) = (v, u, 0)$ olsun. $\mathbf{r}_u \times \mathbf{r}_v$ çarpımını ve sınır eğrisinin yönünü hesaplayın. Sağ el kuralını kontrol edin.
:::
