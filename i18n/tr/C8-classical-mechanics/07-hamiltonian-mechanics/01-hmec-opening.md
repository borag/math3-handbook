---
title: "Hızlardan momentumlara"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/01-hmec-opening.md
source_hash: "631c03a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lagrange denklemleri $\frac{d}{dt}(\partial L/\partial v^i) = \partial L/\partial q^i$ biçimindedir. Solda değişim hızı verilen büyüklük hız değildir. $L$'nin hıza göre türevidir ve @pit:lagm-canonical-momentum ona kanonik momentum adını verdi.

## Momentum bir kovektördür

$L$, $n$ boyutlu bir $Q$ manifoldu üzerinde bir [[lagrangian-function|Lagranjiyen]] olsun (@def:lagm-lagrangian). $T_qQ$ teğet uzayı üzerinde $v \mapsto L(q, v)$, bir vektör uzayı üzerinde pürüzsüz bir fonksiyondur. $v$'deki türevi doğrusal bir $T_qQ \to \mathbb{R}$ dönüşümü, yani @def:tgt-cotangent-space tanımındaki $T_q^*Q$ [[cotangent-bundle|kotanjant uzayının]] bir elemanıdır.

::: definition def:hmec-legendre-map (Legendre dönüşümü) {lean="none: math3-lean has this definition for a configuration space that is an open set of a vector space, not yet for every manifold"}
$Q$ üzerindeki bir $L$ Lagranjiyeninin **Legendre dönüşümü** (Legendre map), şöyle tanımlanan $\mathbb{F}L \colon TQ \to T^*Q$ dönüşümüdür:
$$ \mathbb{F}L(q, v)(w) = \frac{d}{ds}L(q, v + sw)\Big|_{s = 0} , \qquad v, w \in T_qQ . $$ {#eq:hmec-legendre-map}
$p = \mathbb{F}L(q, v)$ kovektörüne $(q, v)$'deki **eşlenik momentum** (conjugate momentum) denir. Bir doğal haritada bileşenleri şunlardır:
$$ p_i = \frac{\partial L}{\partial v^i}(q, v) , \qquad i = 1, \dots, n . $$ {#eq:hmec-momentum}
$L$, $t$'ye bağlıysa her an için böyle bir dönüşüm vardır.
:::

Tanım yalnızca $T_qQ$ vektör uzayını kullanır, dolayısıyla bir haritaya bağlı değildir. Bunu bileşenler de gösterir. $\tilde{q} = \tau(q)$ harita değişimi altında hızlar $\tilde{v} = D\tau(q)v$ ile değişir. Zincir kuralı $p = D\tau(q)^{\mathsf T}\tilde{p}$ verir; bu, kovektörler için @eq:tgt-covector-change kuralıdır. Bir hız ile bir momentum aynı türden vektörler değildir ve ancak $L$ verildiğinde karşılaştırılabilirler.

::: example ex:hmec-polar-momentum (Kutupsal koordinatlarda momentumlar)
Düzlemde kütlesi $m$ olan serbest bir nokta için $L = \frac12m(r'^2 + r^2\theta'^2)$'dir. Demek ki $p_r = mr'$ ve $p_\theta = mr^2\theta'$'dür. İkincisi, @eq:nwtn-m-polar içindeki açısal momentumdur. Kütle ile hızın bir bileşeninin çarpımı değildir ve birimleri $p_r$'ninkilerden farklıdır. $p_r \cdot r' + p_\theta \cdot \theta'$ çarpımının birimleri, her haritada olduğu gibi, bir enerjinin birimleridir.
:::

## Düzenli ve hiperdüzenli Lagranjiyenler

$(q, v)$ yerine $(q, p)$ kullanmak için geri dönebilmemiz gerekir. Bir doğal haritada $W = (\partial^2L/\partial v^i\partial v^j)$, @prop:lagm-second-order-field önermesindeki matris olsun. $\mathbb{F}L$'nin $(q, v)$ ve $(q, p)$ koordinatlarındaki türevi şudur:
$$ \begin{pmatrix} I & 0 \\ * & W \end{pmatrix} , \qquad \text{determinantı şudur:} \quad \det W . $$ {#eq:hmec-fl-derivative}

::: definition def:hmec-hyperregular (Düzenli ve hiperdüzenli Lagranjiyenler) {lean="none: math3-lean has this definition for a configuration space that is an open set of a vector space, not yet for every manifold"}
$W$, $TQ$'nun her noktasında tersinirse $Q$ üzerindeki $L$ Lagranjiyenine düzenli denir. $\mathbb{F}L \colon TQ \to T^*Q$ bir difeomorfizma ise $L$'ye **hiperdüzenli Lagranjiyen** (hyperregular Lagrangian) denir. $L$, $t$'ye bağlıysa bunun her anda geçerli olması gerekir.
:::

@eq:hmec-fl-derivative ve ters fonksiyon teoremi (@thm:inverse-function) gereğince $L$, ancak ve ancak $\mathbb{F}L$ bir [[local-diffeomorphism|yerel difeomorfizma]] ise düzenlidir. Demek ki hiperdüzenli bir $L$ düzenlidir, ama karşıtı yanlıştır.

::: example ex:hmec-three-lagrangians (Doğru üzerinde üç Lagranjiyen)
1. $m > 0$ olmak üzere $L = \frac12mv^2 - U(q)$ için $p = mv$'dir. Bu $L$ hiperdüzenlidir.
2. $L = e^v$ için $p = e^v$ ve $W = e^v > 0$'dır. Bu $L$ düzenlidir. Ama yalnızca $p > 0$ momentumları ortaya çıkar, dolayısıyla $L$ hiperdüzenli değildir.
3. $L = \frac14v^4$ için $p = v^3$'tür. Dönüşüm birebir örtendir, ama $W = 3v^2$, $v = 0$'da $0$'dır ve $v = p^{1/3}$ tersi orada pürüzsüz değildir. Demek ki $L$ düzenli değildir.
:::

Mekaniğin bir sisteminde kinetik enerji bir [[riemannian-metric|Riemann metriğidir]] ve her şey yolundadır.

::: proposition prop:hmec-natural-legendre (Bir doğal sistemin Legendre dönüşümü) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
$L = \frac12\langle v, v\rangle_q - U(q)$, bir [[natural-mechanical-system|doğal mekanik sistemin]] Lagranjiyeni olsun. O zaman $L$ hiperdüzenlidir ve
$$ \mathbb{F}L(q, v) = \langle v, \cdot\,\rangle_q . $$
Bir doğal haritada $p = W(q)v$'dir; burada $W(q) = (g_{ij}(q))$ metriğin matrisidir. Demek ki $\mathbb{F}L$, her teğet uzayda, metriğin verdiği $T_qQ \to T_q^*Q$ doğrusal izomorfizmasıdır.
:::

::: proof
$L(q, v + sw) = L(q, v) + s\langle v, w\rangle_q + \frac12s^2\langle w, w\rangle_q$'dir. $s = 0$'daki türev $\langle v, w\rangle_q$'dir. Bir haritada bu $\sum g_{ij}(q)v^iw^j$'dir, dolayısıyla $p = W(q)v$'dir ve @def:hmec-hyperregular tanımının matrisi $W(q)$'dur. Bu matris pozitif tanımlıdır, dolayısıyla $v = W(q)^{-1}p$'dir. Böylece $\mathbb{F}L$ birebir örtendir ve $W(q)^{-1}$'in elemanları pürüzsüz olduğundan tersinin bileşenleri pürüzsüzdür.
:::

@fig:hmec-legendre-map, bu dönüşümü bir elips üzerindeki bir boncuk için gösteriyor. Konfigürasyon uzayı bir çemberdir, $TQ$ ile $T^*Q$'nun ikisi de silindirdir. Ama $TQ$'da hızın sabit olduğu bir çember, $T^*Q$'da momentumun sabit olduğu bir çember değildir.

::: figure fig:hmec-legendre-map {fig=c8-hmec-legendre-map width=1.0}
Bir elips üzerinde, $(1.3\cos q, 0.7\sin q)$ noktasındaki, kütlesi $1$ olan serbest bir boncuğun Legendre dönüşümü. (a) $v = 0$, $v = \pm\frac12$ ve $v = \pm1$ eğrileriyle teğet demet. (b) Bunların, $p = (1.69\sin^2q + 0.49\cos^2q)\,v$ ile, kotanjant demetteki görüntüleri. Her düşey doğru, aynı $q$'nun düşey doğrusuna doğrusal bir dönüşümle gider ve çarpan $q$'ya bağlıdır.
:::

Sarkaç için çarpan sabittir: $p = m\ell^2v$. İki faz resminin aynı görünmesinin nedeni budur.

::: check chk:hmec-opening
1. $b$ sabit olmak üzere $L = \frac12m\ell^2v^2 + bv$ için eşlenik momentumu bulun. $L$ hiperdüzenli midir?
2. Bir nokta, $\lvert v\rvert < c_0$ için $L = -mc_0^2\sqrt{1 - v^2/c_0^2}$ ile hareket ediyor. $v \mapsto p$'nin $(-c_0, c_0)$'dan $\mathbb{R}$ üzerine birebir örten olduğunu gösterin ve $v$'yi $p$'den bulun.
3. Kutupsal koordinatlarda $p_r$ ve $p_\theta$'yı $x$, $y$, $p_x$ ve $p_y$ ile ifade edin.
:::
