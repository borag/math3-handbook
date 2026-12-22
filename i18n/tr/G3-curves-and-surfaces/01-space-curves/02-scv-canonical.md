---
title: Yerel kanonik form
source: content/G3-curves-and-surfaces/01-space-curves/02-scv-canonical.md
source_hash: "b14a6a0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir eğri, noktalarından birinin yakınında nasıl görünür? Noktadaki Frenet çatısı bu soru için doğal eksen takımıdır ve eğrinin bu eksenlerdeki Taylor açılımı soruyu yanıtlar. Yanıtın çatının her koordinat düzlemi için bir tane olmak üzere üç parçası vardır ve @fig:scv-twisted-cubic içindeki burulmuş kübik bu üçünü de zaten göstermişti.

## Üç düzlem

::: definition def:scv-osculating-plane (Çatının düzlemleri)
$\boldsymbol{\beta}$, $\kappa(s) > 0$ olan bir birim hızlı eğri olsun ve $\mathbf{T}, \mathbf{N}, \mathbf{B}$ onun $s$ noktasındaki çatısı olsun. $\boldsymbol{\beta}(s)$ noktasından geçen ve $\mathbf{T}$ ile $\mathbf{N}$ tarafından gerilen düzleme eğrinin $s$ noktasındaki **oskülatör düzlem**i (osculating plane) denir. $\boldsymbol{\beta}(s)$ noktasından geçen ve $\mathbf{N}$ ile $\mathbf{B}$ tarafından gerilen düzleme eğrinin **normal düzlem**i (normal plane), $\boldsymbol{\beta}(s)$ noktasından geçen ve $\mathbf{T}$ ile $\mathbf{B}$ tarafından gerilen düzleme de **rektifiyan düzlem**i (rectifying plane) denir.
:::

::: lean def:scv-osculating-plane
:::

Yani oskülatör düzlem, $(\mathbf{x} - \boldsymbol{\beta}(s)) \cdot \mathbf{B} = 0$ olan $\mathbf{x}$ noktalarının kümesidir. Normal düzlemin normal vektörü $\mathbf{T}$, rektifiyan düzlemin normal vektörü $\mathbf{N}$'dir. N2'deki oskülatör çember (@def:osculating-circle) oskülatör düzlemde yer alır. Herhangi bir parametreyle verilen bir eğri için @eq:scv-frame-any, $t$ noktasındaki oskülatör düzlemin $\boldsymbol{\gamma}(t)$ noktasından geçen, $\boldsymbol{\gamma}'(t)$ ile $\boldsymbol{\gamma}''(t)$ tarafından gerilen ve normal vektörü $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$ olan düzlem olduğunu gösterir.

## Açılım

::: proposition prop:scv-canonical-form (Yerel kanonik form)
$\boldsymbol{\beta}$, $\kappa(0) > 0$ olan $C^3$ sınıfından bir birim hızlı eğri olsun ve $\kappa, \kappa', \tau$ ile $\mathbf{T}, \mathbf{N}, \mathbf{B}$ bunların $s = 0$ noktasındaki değerlerini göstersin. O zaman şu eşitlik geçerlidir:
$$ \boldsymbol{\beta}(s) - \boldsymbol{\beta}(0) = \Big(s - \frac{\kappa^2 s^3}{6}\Big)\mathbf{T} + \Big(\frac{\kappa s^2}{2} + \frac{\kappa' s^3}{6}\Big)\mathbf{N} + \frac{\kappa\tau s^3}{6}\,\mathbf{B} + \mathbf{R}(s) , $$ {#eq:scv-canonical}
Burada $s \to 0$ iken $\lVert \mathbf{R}(s) \rVert / |s|^3 \to 0$ olur.
:::

::: proof
$\boldsymbol{\beta}$, $C^3$ sınıfından olduğu için her koordinatta Taylor teoremi $\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0) = s\boldsymbol{\beta}'(0) + \frac{s^2}{2}\boldsymbol{\beta}''(0) + \frac{s^3}{6}\boldsymbol{\beta}'''(0) + \mathbf{R}(s)$ eşitliğini verir; burada $\lVert \mathbf{R}(s) \rVert/|s|^3 \to 0$ olur. Ayrıca $\boldsymbol{\beta}' = \mathbf{T}$ ve $\boldsymbol{\beta}'' = \mathbf{T}' = \kappa\mathbf{N}$'dir. $0$ civarında $\kappa = \lVert \mathbf{T}' \rVert$ eğriliği pozitiftir ve $C^1$ sınıfındandır. Bu yüzden $\mathbf{N} = \mathbf{T}'/\kappa$ da $C^1$ sınıfındandır ve Frenet denklemleri şunu verir:
$$ \boldsymbol{\beta}''' = (\kappa\mathbf{N})' = \kappa'\mathbf{N} + \kappa(-\kappa\mathbf{T} + \tau\mathbf{B}) = -\kappa^2\mathbf{T} + \kappa'\mathbf{N} + \kappa\tau\mathbf{B} . $$
Bu üç türevi $s = 0$ noktasında açılımda yerine koyarız ve $\mathbf{T}$, $\mathbf{N}$ ve $\mathbf{B}$ yönündeki terimleri toplarız.
:::

$x, y, z$, $\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)$ vektörünün $\mathbf{T}, \mathbf{N}, \mathbf{B}$ tabanındaki koordinatları olsun. Yüksek mertebeli terimleri bir yana bırakırsak @eq:scv-canonical şunu söyler:
$$ x \approx s , \qquad y \approx \frac{\kappa}{2}s^2 , \qquad z \approx \frac{\kappa\tau}{6}s^3 . $$
Bu üç fonksiyon, @fig:scv-canonical içinde görüldüğü gibi, eğrinin çatının üç düzlemi üzerindeki izdüşümlerini betimler.

- Oskülatör düzlemde izdüşüm $y = \kappa x^2/2$ parabolüne yakındır. Eğri $\mathbf{N}$ yönüne doğru bükülür ve $y = \kappa x^2/2 + O(x^4)$ olan oskülatör çember onu en iyi izler.
- Rektifiyan düzlemde izdüşüm $z = \kappa\tau x^3/6$ kübiğine yakındır. $\tau \ne 0$ ise orijinde bir büküm noktası vardır.
- Normal düzlemde $y \approx \kappa s^2/2$ ve $z \approx \kappa\tau s^3/6$ olduğundan $z^2 \approx \frac{2\tau^2}{9\kappa}y^3$ olur. İzdüşümün bir sivri noktası, yani keskin bir ucu vardır. Bu uç orijindedir ve iki kol $\mathbf{N}$ boyunca uzanır.

::: figure fig:scv-canonical {fig=g3-scv-canonical width=1.0}
$\kappa = \tau = 1/2$ olan $(\cos(s/\sqrt2), \sin(s/\sqrt2), s/\sqrt2)$ helisi, $s = 0$ civarında, oradaki Frenet çatısında: oskülatör, rektifiyan ve normal düzlemlerdeki izdüşümler (sürekli çizgi) ve kanonik formun eğrileri (kesikli çizgi). Ortadaki panelin düşey ekseni ile sağdaki panelin iki ekseni uzatılmıştır.
:::

Burulmuş kübikte $t = 0$ noktasında bu yaklaşımlar kesindir. Orada çatı standart tabandır, $s'(0) = 1$, $\kappa = 2$ ve $\tau = 3$'tür. @fig:scv-twisted-cubic içindeki gölgeler $y = x^2 = \frac{\kappa}{2}x^2$, $z = x^3 = \frac{\kappa\tau}{6}x^3$ ve $z^2 = y^3 = \frac{2\tau^2}{9\kappa}y^3$ olur.

## Oskülatör düzlemi kesmek

$z$ koordinatı, $\boldsymbol{\beta}(s)$ noktasının $\boldsymbol{\beta}(0)$ noktasındaki oskülatör düzleme işaretli uzaklığıdır. Açılım bu düzlemi, noktadan geçen bütün öbür düzlemlerle karşılaştırır.

::: proposition prop:scv-osculating-contact (Oskülatör düzlemin teması en yakındır)
$\boldsymbol{\beta}$, $\kappa(0) > 0$ olan $C^3$ sınıfından bir birim hızlı eğri olsun ve $P$, $\boldsymbol{\beta}(0)$ noktasından geçen, birim normali $\mathbf{u}$ olan bir düzlem olsun. $d(s) = |(\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{u}|$ uzaklığı için, ancak ve ancak $P$ oskülatör düzlem ise $s \to 0$ iken $d(s)/s^2 \to 0$ olur. Bu durumda şu eşitlik geçerlidir:
$$ (\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{B} = \frac{\kappa\tau}{6}s^3 + o(s^3) , $$
dolayısıyla $\tau(0) \ne 0$ ise eğri, $\boldsymbol{\beta}(0)$ noktasındaki oskülatör düzlemini keser: küçük $s > 0$ için $\tau(0)\mathbf{B}$ tarafında, küçük $s < 0$ için öbür tarafta yer alır.
:::

::: proof
@eq:scv-canonical gereğince $(\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{u} = s(\mathbf{T} \cdot \mathbf{u}) + \frac{\kappa}{2}s^2(\mathbf{N} \cdot \mathbf{u}) + O(s^3)$ olur. $s^2$ ile bölündüğünde bu ifade ancak ve ancak $\mathbf{T} \cdot \mathbf{u} = 0$ ve $\kappa\,\mathbf{N} \cdot \mathbf{u} = 0$ ise $0$'a yakınsar. $\kappa > 0$ olduğundan bu, $\mathbf{u} = \pm\mathbf{B}$ demektir, yani $P$ oskülatör düzlemdir. $\mathbf{u} = \mathbf{B}$ için açılım formülü verir ve ana terimi $\kappa\tau s^3/6$'nın işareti $\tau s$'nin işaretidir.
:::

Demek ki teğet doğru eğriye birinci mertebeden değer. Teğet doğrudan geçen her düzlem ona bir taraftan ikinci mertebeden değer. Yalnızca oskülatör düzlem ona ikinci mertebeden değer ve onu keser. @fig:scv-osculating-cross içindeki resim, oskülatör düzleminden geçen bir helisi gösterir. Bir noktanın yakınında $\tau = 0$ olan bir eğri, @prop:cur-torsion-zero-planar gereğince orada oskülatör düzleminde kalır.

::: figure fig:scv-osculating-cross {fig=g3-scv-osculating-cross width=0.6}
$(\cos t, \sin t, t/2)$ helisi ve onun $(1, 0, 0)$ noktasındaki oskülatör düzlemi. Eğri $-\mathbf{B}$ tarafından gelir (kesikli çizgi, düzlemin arkasında), düzleme $\mathbf{T}$ boyunca değer ve $\tau > 0$ olduğundan $\mathbf{B}$ tarafında düzlemi terk eder.
:::

Burulmanın işaretinin artık bir resmi var. $\tau > 0$ ise eğri oskülatör düzlemini $\mathbf{B}$ yönünde geçer, yani sıradan bir vida gibi yükselir. $\tau < 0$ ise öbür yönde geçer.

::: check chk:scv-canonical
1. $(\cos t, \sin t, t)$ helisinin $t = 0$ noktasındaki normal düzleminin ve oskülatör düzleminin denklemlerini bulun.
2. Bir eğride $\tau(0) < 0$ olsun. Küçük $s > 0$ için $\boldsymbol{\beta}(s)$, $\boldsymbol{\beta}(0)$ noktasındaki oskülatör düzleminin hangi tarafında yer alır?
3. @eq:scv-canonical eşitliğini kullanarak $\boldsymbol{\beta}(s)$ noktasının $\boldsymbol{\beta}(0)$ noktasındaki teğet doğruya uzaklığının $\frac{\kappa}{2}s^2 + O(s^3)$ olduğunu gösterin.
:::
