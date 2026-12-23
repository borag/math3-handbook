---
title: "Bir koneksiyonun eğriliği"
source: content/G8-riemannian-geometry/02-levi-civita-connection/05-lcc-curvature.md
source_hash: "6c001233"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$'de iki koordinat yönü boyunca türevler değişmelidir. Bir koneksiyon için değişmeliliğin bozulması bir tensördür ve onu, @fig:lcc-loop içindeki gibi, bir vektörü küçük bir ilmeğin çevresinde taşıdığınızda görebilirsiniz.

::: figure fig:lcc-loop {fig=g8-lcc-loop width=1.0}
Birim küre üzerinde küçük karelerin çevresinde taşıma. (a) $\varphi = 60^\circ$ yakınında, $\varphi$ ve $\theta$ koordinatlarında kenarları $s = t = 0.4$ olan kare. Bir vektör önce $\partial_\varphi$, sonra $\partial_\theta$ boyunca gider ve dönmüş olarak geri gelir. (b) Gittikçe küçülen kareler için açının $st$'ye bölünmüşü. Bu, $\partial_\varphi$ ile $\partial_\theta$'nın paralelkenarının alanı olan $\sin 60^\circ = 0.866$'ya yakınsar.
:::

::: definition def:lcc-curvature (Eğrilik)
$\nabla$, $E$ üzerinde bir koneksiyon olsun. $\nabla$ için **koneksiyonun eğriliği** (curvature of a connection), $X$, $Y$ vektör alanlarını ve bir $s$ kesitini şuna gönderen dönüşümdür:
$$ R(X, Y) s = \nabla_X \nabla_Y s - \nabla_Y \nabla_X s - \nabla_{[X, Y]} s . $$ {#eq:lcc-curvature}
:::

$R$ dönüşümü her değişkenine göre fonksiyonlar üzerinde doğrusaldır. $R(X, Y)(fs)$'de $f$'nin türevlerinin toplamı $\big( X(Yf) - Y(Xf) - [X, Y]f \big) s = 0$'dır ve karışık terimler birbirini götürür. $R(fX, Y) s$'de $(Yf) \nabla_X s$ terimi bir kez $\nabla_Y$'den, bir kez de parantezden, karşıt işaretlerle gelir. Demek ki $R$ bir tensördür ve $X$ ile $Y$'ye göre çarpık simetriktir. $M$ üzerinde, değerleri $\operatorname{End} E$'de olan bir $2$-formdur. $p$'de $R(u, v) \colon E_p \to E_p$ dönüşümü yalnızca $u, v \in T_pM$'ye bağlıdır.

Bir çatıda $R(X, Y) s_j = \Omega^i_j(X, Y) \, s_i$ olan $\Omega^i_j$ $2$-formları vardır. $\omega \wedge \omega$ çarpımı, elemanlar için $\wedge$ kullanılan matris çarpımıdır.

::: theorem thm:lcc-structure (Yapı denklemi)
Koneksiyon formlarının matrisi $\omega$ olan bir çatıda eğrilik formlarının $\Omega$ matrisi şudur:
$$ \Omega = d\omega + \omega \wedge \omega , \qquad \Omega^i_j = d\omega^i_j + \omega^i_k \wedge \omega^k_j . $$ {#eq:lcc-structure}
$s'_j = a^i_j s_i$ çatısında $\Omega' = a^{-1} \, \Omega \, a$'dır.
:::

::: proof
$\nabla_Y s_j = \omega^k_j(Y) \, s_k$'nin $X$ boyunca türevini alın, $X$ ile $Y$'nin yerini değiştirin ve çıkarın. Sonra $\nabla_{[X, Y]} s_j = \omega^i_j([X, Y]) \, s_i$'yi çıkarın. $s_i$'nin katsayısının iki parçası vardır. $X(\omega^i_j(Y)) - Y(\omega^i_j(X)) - \omega^i_j([X, Y])$ parçası, @eq:dfm-invariant-formula gereğince $d\omega^i_j(X, Y)$'dir. $\omega^i_k(X) \, \omega^k_j(Y) - \omega^i_k(Y) \, \omega^k_j(X)$ parçası $(\omega^i_k \wedge \omega^k_j)(X, Y)$'dir. Son iddia geçerlidir, çünkü $R(X, Y)$ lifin doğrusal bir dönüşümüdür ve $\Omega(X, Y)$ onun matrisidir.
:::

Bir doğru demeti için $\omega \wedge \omega = 0$'dır ve $a$, $\Omega$ ile değişmelidir. Demek ki $\Omega = d\omega$, $M$'nin tamamında tek bir $2$-formdur.

::: example ex:lcc-sphere-curvature (Küre)
@eq:lcc-sphere-forms eşitliğinden $\Omega^2_1 = d(\cos\varphi \, d\theta) = -\sin\varphi \, d\varphi \wedge d\theta$'dır, çünkü öbür terimlerde, $0$ olan bir $\omega^1_1$ ya da $\omega^2_2$ çarpanı vardır. $e_1, e_2$ ortonormal çifti üzerinde bu $-1$'dir. Demek ki
$$ R(e_1, e_2) e_1 = -e_2 , \qquad R(e_1, e_2) e_2 = e_1 , \qquad \langle R(e_1, e_2) e_2, e_1 \rangle = 1 . $$ {#eq:lcc-sphere-curvature}
Son sayı birim kürenin Gauss eğriliğidir.
:::

::: example ex:lcc-tautological-curvature (Totolojik doğru demeti)
@eq:lcc-tautological-form eşitliğinden, $z = x + iy$ ve $d\bar{z} \wedge dz = 2i \, dx \wedge dy$ ile,
$$ \Omega = d\omega = \frac{d\bar{z} \wedge dz}{(1 + |z|^2)^2} = \frac{2i \, dx \wedge dy}{(1 + |z|^2)^2} , \qquad \int_{\mathbb{C}P^1} \Omega = 2i \int_0^\infty \frac{2\pi \rho \, d\rho}{(1 + \rho^2)^2} = 2\pi i . $$ {#eq:lcc-tautological-integral}
İntegral, $\mathbb{C}P^1$'in $dx \wedge dy$ yönlendirmesini kullanır. Kısım 2.6, bu demet üzerindeki her koneksiyonun aynı sayıyı verdiğini gösterir.
:::

Resim, $R$'nin küçük ilmeklerin çevresindeki taşımayı ölçtüğünü düşündürür. $X$ ve $Y$ koordinat alanları olsun. Kenarları $s$ ve $t$ olan karenin çevresinde, önce $X$, sonra $Y$ boyunca taşıma, $(s, t)$'ye göre üçüncü mertebeden terimler farkıyla $1 - st \, R(X, Y)$'dir (@exr:lcc-small-square). Bir doğru demeti için kesin bir önerme vardır. $D$ diski bir çatının tanım kümesinin içindeyse, sınırının çevresinde pozitif yönde bir kez taşıma, @eq:lcc-parallel-equation ve Stokes teoremi gereğince, $e^{-\int_{\partial D} \omega} = e^{-\int_D \Omega}$ ile çarpmadır.

## Paralel çatılar ne zaman vardır

::: definition def:lcc-flat (Düz koneksiyon)
Bir **düz koneksiyon** (flat connection), eğriliği $0$ olan bir koneksiyondur.
:::

::: theorem thm:lcc-flat (Sıfır eğrilik ve paralel çatılar)
$E \to M$ üzerindeki bir $\nabla$ koneksiyonu, ancak ve ancak $M$'nin her noktasının, üzerinde $E$'nin bir paralel çatısı bulunan bir komşuluğu varsa düzdür.
:::

Bileşenlerle, bir $s = y^j s_j$ paralel kesiti $dy = -\omega y$'yi çözer. Toplam uzay üzerinde Frobenius teoremini kullanırız.

::: proof
$s_1, \dots, s_r$ bir paralel çatı ise orada $\omega = 0$ ve $\Omega = 0$'dır.

$R = 0$ olsun. Üzerinde bir çatı bulunan bir $U$ harita bölgesi alın; böylece lifler üzerindeki $y^1, \dots, y^r$ koordinatlarıyla $E|_U = U \times \mathbb{R}^r$ olur. $U \times \mathbb{R}^r$ üzerinde şu $1$-formları düşünün:
$$ \eta^i = dy^i + \omega^i_j \, y^j . $$ {#eq:lcc-eta}
Bunların her noktadaki $H$ ortak çekirdeğinin boyutu $n$'dir ve lif yönüyle yalnızca $0$'da kesişir. $H$'nin involütif olduğunu gösterelim. Matris biçiminde $\eta = dy + \omega y$'dir, dolayısıyla
$$ d\eta = d\omega \, y - \omega \wedge dy = d\omega \, y - \omega \wedge (\eta - \omega y) = \Omega \, y - \omega \wedge \eta . $$ {#eq:lcc-d-eta}
$V$ ve $W$, $H$'de olan vektör alanları olsun. @eq:dfm-invariant-formula gereğince $\eta([V, W]) = -d\eta(V, W)$'dir, çünkü $\eta(V) = \eta(W) = 0$'dır. $\Omega = 0$ ve @eq:lcc-d-eta ile bu $0$'dır, dolayısıyla $[V, W]$, $H$'dedir.

@thm:frb-frobenius gereğince her $(p, v)$ noktasından $H$'nin $n$ boyutlu bir integral manifoldu geçer. Bunun $(p, v)$'deki teğet uzayı lif yönüyle yalnızca $0$'da kesişir, dolayısıyla $U$'ya izdüşümü $(p, v)$'de bir yerel difeomorfizmadır. Bu noktanın yakınında bu manifold, $p$'nin bir komşuluğundan $\mathbb{R}^r$'ye giden, $y(p) = v$ olan bir $y$ dönüşümünün grafiğidir. $\eta$ formları grafik üzerinde sıfırdır, dolayısıyla $dy + \omega y = 0$'dır ve $y$ bir paralel kesittir. $\mathbb{R}^r$'nin bir $v_1, \dots, v_r$ tabanı için bu, $p$'nin yakınında bir paralel çatı verir.
:::

Karmaşık demetler için aynı ispat, lifler üzerindeki gerçek koordinatlarla işler.

::: pitfall pit:lcc-local-only
Teorem yereldir. Çember üzerinde, $a$ gerçek olmak üzere $\nabla = d + ia \, d\theta$ ile aşikâr karmaşık doğru demetini alın. Bir çember üzerindeki bir $2$-form $0$'dır, dolayısıyla $\nabla$ düzdür. Ama paralel kesitleri $e^{-ia\theta}$'nın katlarıdır ve böyle bir fonksiyon çemberin çevresinde yalnızca $a$ bir tam sayı ise kapanır.
:::

::: check chk:lcc-curvature
1. $\mathbb{R}^2 \times \mathbb{R}^2$ üzerinde, $A$'nın sıfırdan farklı biricik elemanı $A^1_2 = x \, dy$ olmak üzere, $\nabla = d + A$'nın eğriliğini hesaplayın.
2. $\nabla$, gerçek bir demet üzerinde bir metrik koneksiyon olsun. $\Omega$'nın her ortonormal çatıda çarpık simetrik olduğunu gösterin.
3. Gerçek bir doğru demetinin bir metriği vardır. Üzerindeki her metrik koneksiyonun düz olduğunu gösterin.
:::
