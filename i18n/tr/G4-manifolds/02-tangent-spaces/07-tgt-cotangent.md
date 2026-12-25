---
title: Kotanjant vektörler
source: content/G4-manifolds/02-tangent-spaces/07-tgt-cotangent.md
source_hash: "44919388"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$M$ üzerinde pürüzsüz bir $f$ fonksiyonunun her noktada bir diferansiyeli $df_p \colon T_pM \to T_{f(p)}\mathbb{R}$ vardır. Hedef uzay $\mathbb{R}$'nin bir kopyasıdır, bu yüzden $df_p$, $T_pM$ üzerinde bir doğrusal fonksiyoneldir. Teğet uzaylar üzerindeki doğrusal fonksiyoneller, birincisi kadar önemli ikinci bir uzaylar ailesi oluşturur. Bölüm 8, diferansiyel formları bunlardan kurar.

## Kotanjant uzay

::: definition def:tgt-cotangent-space (Kotanjant uzay)
$M$'nin $p$ noktasındaki **kotanjant uzay**ı (cotangent space), $T_pM$'nin [[dual-space|dual uzay]]ı $T_p^*M$'dir, yani $T_pM \to \mathbb{R}$ doğrusal dönüşümlerinin uzayıdır (@def:dual-space). Elemanlarına $p$ noktasındaki **kovektör**ler (covector) denir.
:::

::: lean def:tgt-cotangent-space
:::

Pürüzsüz bir $f$ fonksiyonu için $T_{f(p)}\mathbb{R}$ uzayını $c \, d/dt \mapsto c$ ile $\mathbb{R}$ ile özdeşleştirin. O zaman $df_p$ şu kovektör olur:
$$ df_p(v) = v(f) , \qquad v \in T_pM . $$ {#eq:tgt-df}
Gerçekten de $df_p(v)$, $g \mapsto v(g \circ f)$ türetmesidir ve onun $d/dt$ katsayısı, $\mathbb{R}$'nin $t$ koordinat fonksiyonu üzerindeki değeri olan $v(f)$'dir. Yani $df_p$, $f$'nin $p$ noktasındaki bütün teğet vektörler boyunca türevlerini kaydeder. $\mathbb{R}^n$'de $df_{\mathbf{a}}(\mathbf{v}) = \nabla f(\mathbf{a}) \cdot \mathbf{v}$ olur: kovektör, sütun vektörlerine etki eden kısmi türevler satırıdır.

::: proposition prop:tgt-dual-basis (Bir haritanın dual tabanı) {lean="none: this library has not stated it yet"}
$(x^i)$, $p$ noktasındaki pürüzsüz bir haritanın koordinatları olsun. $dx^1|_p, \dots, dx^n|_p$ kovektörleri, $\partial/\partial x^1|_p, \dots, \partial/\partial x^n|_p$ tabanının [[dual-basis|dual taban]]ını oluşturur (@def:dual-basis). $p$ yakınında pürüzsüz bir $f$ için ve her $\omega \in T_p^*M$ kovektörü için şu eşitlikler vardır:
$$ df_p = \sum_{i=1}^n \frac{\partial f}{\partial x^i}(p) \, dx^i|_p , \qquad \omega = \sum_{i=1}^n \omega\Big( \frac{\partial}{\partial x^i}\Big|_p \Big) \, dx^i|_p . $$ {#eq:tgt-df-coordinates}
$(\tilde{x}^j)$ ikinci bir haritanın koordinatları ise şu eşitlikler vardır:
$$ d\tilde{x}^j|_p = \sum_{i=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, dx^i|_p , \qquad \omega_i = \sum_{j=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, \tilde{\omega}_j , $$ {#eq:tgt-covector-change}
burada $\omega_i$ ve $\tilde{\omega}_j$, $\omega$'nın iki dual tabandaki bileşenleridir.
:::

::: proof
@eq:tgt-df ile $dx^i|_p(\partial/\partial x^j|_p) = \partial x^i/\partial x^j = \delta^i_j$ olur. Demek ki $dx^i|_p$ kovektörleri dual tabanı oluşturur. Bir doğrusal fonksiyonel, bir taban üzerindeki değerleriyle belirlenir. Bu, @eq:tgt-df-coordinates denkleminin ikinci formülünü verir. Birinci formül $\omega = df_p$ durumudur, çünkü @eq:tgt-coordinate-vector ile $df_p(\partial/\partial x^i|_p) = \partial f/\partial x^i(p)$ olur. @eq:tgt-covector-change denkleminin birinci formülü, $f = \tilde{x}^j$ için @eq:tgt-df-coordinates denklemidir. İkincisi için $\omega_i = \omega(\partial/\partial x^i|_p)$ yazarız ve $\partial/\partial x^i|_p$ vektörünü @eq:tgt-change-basis ile açarız.
:::

İki kuralı karşılaştırın. Bir teğet vektörün bileşenleri @eq:tgt-change-components ile değişir: yeni bileşenler, Jacobi matrisi ile eski bileşenlerin çarpımıdır. Bir kovektörün bileşenleri ters yönde değişir: eski bileşenler, devrik Jacobi matrisi ile yeni bileşenlerin çarpımıdır. Fizik bu yüzden teğet vektörlere kontravaryant, kovektörlere kovaryant der.

::: example ex:tgt-polar-covectors (Yine kutupsal koordinatlar)
$\mathbb{R}^2$'den bir ışın çıkarılmış kümede, $r = \sqrt{x^2 + y^2}$ ve $\theta$ açı olmak üzere, @eq:tgt-df-coordinates şunu verir:
$$ dr = \frac{x \, dx + y \, dy}{r} , \qquad d\theta = \frac{-y \, dx + x \, dy}{r^2} . $$
Dual taban bağıntılarını @ex:tgt-polar ile kontrol edin: $dr(\partial/\partial r) = (x\cos\theta + y\sin\theta)/r = 1$ ve $d\theta(\partial/\partial r) = (-y\cos\theta + x\sin\theta)/r^2 = 0$. $d\theta$ kovektörü, $\theta$'nın kendisi tanımlı olmadığı hâlde, bu formülle bütün delinmiş düzlemde tanımlıdır. Bölüm 10, delinmiş düzlemde $df = d\theta$ olan hiçbir pürüzsüz $f$ fonksiyonunun bulunmadığını gösterir. Bu, de Rham kohomolojisinin ilk örneğidir.
:::

::: example ex:tgt-height-covector (Yükseklik fonksiyonunun diferansiyeli)
@ex:tgt-height-differential gereğince, $\varphi_N$ haritasında şu eşitlik vardır:
$$ dh = \frac{4u^1}{(s + 1)^2} \, du^1 + \frac{4u^2}{(s + 1)^2} \, du^2 , $$
ve bu kovektör yalnızca güney kutbu olan $\mathbf{u} = \mathbf{0}$ noktasında sıfırdır. $\varphi_S$ haritasında yalnızca kuzey kutbunda sıfırdır. Yani $dh_p = 0$ eşitliği ancak ve ancak $p$ iki kutuptan biri ise sağlanır; bu kutuplar $h$'nin minimum ve maksimum noktalarıdır. Öteki bütün noktalarda $dh_p$ sıfırdan farklı bir kovektördür ve çekirdeği, $p$ noktasından geçen enlem çemberinin teğet doğrusudur.
:::

## Doğru yığınları olarak kovektörler

Bir teğet vektör bir oktur. Bir kovektör en iyi paralel doğrular ailesi olarak çizilir. $\mathbb{R}^2$'de $\omega = a \, dx + b \, dy \ne 0$ kovektörünün, $k \in \mathbb{Z}$ için $ax + by = k$ seviye doğruları vardır. $\omega(\mathbf{v})$ sayısı, $\mathbf{v}$ okunun bu doğrulardan kaçını işaretiyle birlikte kestiğini sayar. Daha büyük bir kovektörün doğruları daha sıktır. $df_p$ için doğrular, $f$'nin $p$ noktasındaki doğrusal kısmının seviye eğrileridir. Bunlar $f$'nin seviye eğrilerinin teğet doğrularıdır ve aralıklarını $f$'nin değişim hızı belirler. @fig:tgt-covector içindeki resim, $f(x, y) = x^2 + 2y^2$ için böyle bir yığını gösterir.

::: figure fig:tgt-covector {fig=g4-tgt-covector width=1.0}
Doğru yığını olarak bir kovektör. (a) $f(x, y) = x^2 + 2y^2$ fonksiyonunun $p = (1, 0.5)$ noktası yakınındaki $f = 0.25k$ seviye eğrileri. (b) $df_p = 2 \, dx + 2 \, dy$ kovektörü, $p$ yakınındaki bölgeden geçen $2x + 2y = 0.25k$ seviye doğrularıyla çizilmiştir. $p$ noktasındaki $\mathbf{v} = (0.25, 0.125)$ teğet vektörü, $p$'den geçen doğrudan sonra üçüncü doğruda biter, çünkü $df_p(\mathbf{v}) = 0.75$.
:::

Bu resim koordinat değişimine uyar. Düzlemi $x$ yönünde $2$ katına uzatın. Bir ok uzar ve bileşenleri $2$ katına çıkar. Bir doğru yığını seyrekleşir ve bileşenleri yarıya iner. Okun kestiği doğru sayısı değişmez.

## Kotanjant demet

::: definition def:tgt-cotangent-bundle (Kotanjant demet)
Kotanjant uzayların ayrık birleşimi olan $T^*M = \bigsqcup_{p \in M} T_p^*M$ kümesine, $\pi(p, \omega) = p$ izdüşümüyle birlikte, $M$'nin **kotanjant demet**i (cotangent bundle) denir. Pürüzsüz bir $(U, (x^i))$ haritası için doğal haritası, $\big( p, \sum_i \xi_i \, dx^i|_p \big)$ noktasını $(x^1(p), \dots, x^n(p), \xi_1, \dots, \xi_n)$ noktasına gönderir.
:::

::: lean def:tgt-cotangent-bundle
:::

@thm:tgt-tangent-bundle teoreminin ispatı kelimesi kelimesine yine işler. Tek değişiklik geçiş dönüşümündedir; bu dönüşüm artık şudur:
$$ (\mathbf{x}, \boldsymbol{\xi}) \mapsto \Big( \tau(\mathbf{x}), \, \big( D\tau(\mathbf{x})^{\mathsf T} \big)^{-1} \boldsymbol{\xi} \Big) , $$
bu da @eq:tgt-covector-change eşitliğinden çıkar. Elemanları pürüzsüz olan tersinir bir matrisin tersinin elemanları da pürüzsüzdür, bu yüzden bu dönüşüm pürüzsüzdür. Böylece $T^*M$, $2n$ boyutlu pürüzsüz bir manifold olur ve $\pi$ pürüzsüzdür.

$T_pM$ teğet uzayının ve $T_p^*M$ kotanjant uzayının boyutu $n$'dir, bu yüzden bu iki uzay izomorftur. Ama değişim kuralları farklı olduğu için manifolddan doğan bir izomorfizma yoktur. Her teğet uzay üzerindeki bir iç çarpım bir izomorfizma verir ve Bölüm 7 böyle bir seçime Riemann metriği der.

Kotanjant demet, klasik mekaniğin faz uzayıdır. Konumları $M$ manifoldunu oluşturan ve koordinatları $q^i$ olan bir sistemde durum, bir konumdan ve bir momentumdan oluşur ve momentum, $\sum_i p_i \, dq^i$ biçiminde bir kovektördür. Hamilton denklemleri $T^*M$ üzerinde bir vektör alanıdır. Klasik mekanik cildi olan C8, bu resimle başlar.

::: check chk:tgt-cotangent
1. $f(x, y) = x^2 y$ için $df_{(1, 2)}$ kovektörünü hesaplayın ve $\mathbf{v} = (1, -1)$ üzerinde değerlendirin.
2. $dx$'i $dr$ ve $d\theta$ cinsinden yazın.
3. $M = SO(3)$ için $T^*_pM$'nin boyutu nedir? $M = T^*S^2$ için nedir?
:::
