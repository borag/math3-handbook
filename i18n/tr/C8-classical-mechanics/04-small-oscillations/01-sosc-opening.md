---
title: "Bir denge noktasının yakınında"
source: content/C8-classical-mechanics/04-small-oscillations/01-sosc-opening.md
source_hash: "10a9f6a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

En alçak noktasında bir sarkaç durgun kalabilir ve küçük bir itme küçük bir hareket verir. En yüksek noktada da durgun kalabilir, ama en küçük itme bile onu düşürür. Bu kısım hangi denge noktalarının birinci türden olduğunu söyler.

## Bir sistem nerede durgun kalabilir

$(Q, L)$, $L = T - U$ olan doğal bir mekanik sistem olsun. Kinetik enerjinin $(g_{ij}(q))$ matrisi pozitif tanımlıdır, dolayısıyla @prop:lagm-second-order-field gereğince hareketler, $TQ$ üzerinde pürüzsüz bir $Z$ vektör alanının integral eğrileridir. $\gamma(t) = p$ sabit eğrisi bir hareketse $p \in Q$ noktası sistemin bir denge noktasıdır. O zaman sistemin durumu, konumu $p$ ve hız vektörü $0$ olan, $TQ$'nun $(p, 0)$ noktasıdır.

::: proposition prop:sosc-equilibria (Doğal bir sistemin denge noktaları) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
$p \in Q$ noktası, ancak ve ancak $U$'nun bir kritik noktasıysa, yani $dU(p) = 0$ ise $L = T - U$'nun bir denge noktasıdır. $Z$ alanının sıfırları, $dU(p) = 0$ olan $(p, 0)$ noktalarıdır.
:::

Bunu @exr:sosc-equilibria alıştırmasında ispatlayacaksınız. @ex:lagm-double-pendulum örneğindeki çift sarkaç için $U = -2\cos\theta_1 - \cos\theta_2$'dir. Kritik noktalarda $\sin\theta_1 = \sin\theta_2 = 0$'dır. Demek ki simit üzerinde dört denge noktası vardır; her birinde çubukların her biri aşağıda ya da yukarıdadır.

## Bir minimum kararlıdır

Kararlılık durumun bir özelliğidir, dolayısıyla hem konum hem hız vektörü hakkındadır. $(p, 0)$, bir doğal haritada $Z$'nin kararlı bir denge noktasıysa (@def:lyap-stable) $p$ denge noktası kararlıdır. Yani, $p$ yakınında küçük bir hız vektörüyle başlayan bir hareket, bütün $t \ge 0$ için, küçük hız vektörleriyle $p$ yakınında kalır. Her harita aynı cevabı verir, çünkü bir harita değişimi her iki yönde de süreklidir.

::: theorem thm:sosc-lagrange-dirichlet (Lagrange ve Dirichlet) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
Doğal bir mekanik sistemin $U$ potansiyel enerjisinin $p$'de kesin bir yerel minimumu varsa $p$ kararlı bir denge noktasıdır.
:::

Bu, **Lagrange-Dirichlet teoremi**dir (Lagrange-Dirichlet theorem). Fikir, enerjinin bir [[lyapunov-function|Lyapunov fonksiyonu]] (@def:lyap-function) olmasıdır. $p$ yakınındaki $q$ için şunu alın:
$$ V(q, v) = E(q, v) - U(p) = T(q, v) + \bigl( U(q) - U(p) \bigr) $$ {#eq:sosc-lyapunov}
Her iki terim de pozitif ya da sıfırdır. Minimum kesin olduğundan, ikisi birden yalnızca $(p, 0)$'da sıfırdır. Enerji her hareket boyunca sabittir, dolayısıyla $\dot{V} = 0$'dır. İspatı @exr:sosc-lagrange-dirichlet alıştırmasında yazacaksınız. @fig:sosc-well bunun nedenini bir serbestlik derecesinde gösterir: enerjisi küçük olan bir hareket çukurda hapsolur.

::: figure fig:sosc-well {fig=c8-sosc-well width=0.95}
$U = \frac12q^2 - \frac13q^3$ ile $q'' = -U'(q)$ sistemi. (a) Potansiyelin $0$'da kesin bir minimumu, $1$'de yüksekliği $\frac16$ olan bir maksimumu vardır. (b) $E = \frac12v^2 + U$'nun $E = 0.02$, $0.07$ ve $0.13$ için düzey eğrileri, $(0, 0)$ çevresinde kapalı eğriler içerir (sürekli çizgiler). $\frac16$ düzeyi (kesikli) $(1, 0)$'dan geçer. $E > \frac16$ olan her hareket kaçar.
:::

$U$'nun Hesse matrisi çabuk bir test verir. $U$'nun $p$ kritik noktasındaki ikinci türevlerinin matrisi pozitif tanımlıysa $U$'nun orada kesin bir yerel minimumu vardır (@thm:second-derivative-test-rn) ve $p$ kararlıdır. Her iki çubuğu da aşağıda olan çift sarkaç için bu matris, elemanları $2$ ve $1$ olan köşegen matristir. Demek ki bu denge noktası kararlıdır.

## Bir maksimum kararsızdır

::: proposition prop:sosc-maximum-unstable (Bir maksimumda kararsızlık) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
$p$, $U$'nun, bir haritada ikinci türevler matrisi negatif tanımlı olan bir kritik noktası olsun. O zaman $p$ kararsız bir denge noktasıdır.
:::

::: proof
$q(p) = 0$ olan bir harita alın ve $U_0$, $U$'nun $0$'daki ikinci türevlerinin matrisi olsun. Chetaev teoremini (@thm:lyap-chetaev) şu fonksiyonla kullanıyoruz:
$$ V(q, v) = \sum_i q^i p_i , \qquad p_i = \frac{\partial L}{\partial v^i} = \sum_j g_{ij}(q)v^j . $$
Bir hareket boyunca $p_i' = \partial L/\partial q^i$'dir, dolayısıyla
$$ \dot{V} = \sum_i v^i p_i + \sum_i q^i\frac{\partial L}{\partial q^i} = 2T(q, v) + \tfrac12\sum_{i,j,k} q^i\frac{\partial g_{jk}}{\partial q^i}v^j v^k - \sum_i q^i\frac{\partial U}{\partial q^i} . $$
$0$ yakınında $2T \ge c\lVert v\rVert^2$ olan ve ikinci terimin en az $-C\lVert q\rVert\lVert v\rVert^2$ olduğu $c, C > 0$ sabitleri vardır. Üçüncü terim, $-q \cdot U_0q$ ile $o(\lVert q\rVert^2)$ olan bir hatanın toplamıdır. $-U_0$ pozitif tanımlı olduğundan, üçüncü terim $0$ yakınında bir $c' > 0$ için en az $c'\lVert q\rVert^2$'dir. Demek ki $(0, 0)$ merkezli, kapanışı haritanın tanım kümesinde olan öyle bir $B_r$ yuvarı vardır ki $B_r$ üzerinde, merkez dışında, $\dot{V} > 0$'dır.

$G$, $B_r$'nin $V > 0$ olan noktalarının kümesi olsun. $G$ açıktır. Küçük $s > 0$ ve herhangi bir $x \ne 0$ için $(sx, sx)$ noktası $G$'dedir, çünkü $V(sx, sx) = s^2\sum g_{ij}(sx)x^i x^j > 0$'dır. Demek ki $(0, 0)$ merkezli her yuvar $G$ ile kesişir. $G$ üzerinde hem $V$ hem $\dot{V}$ pozitiftir ve $G$'nin $B_r$'deki sınır noktalarında süreklilik gereği $V = 0$'dır. Demek ki $(0, 0)$ kararsızdır.
:::

Her iki çubuğu da yukarıda olan çift sarkaç bu önerme gereğince kararsızdır. Öbür iki denge noktasında Hesse matrisinin bir pozitif, bir negatif elemanı vardır ve sonuçların hiçbiri uygulanamaz. Kısım 4.3 onlara geri döner.

::: pitfall pit:sosc-converse (Teoremin söylemediği)
Minimum kesin olmalıdır. $Q = \mathbb{R}$, $L = \frac12v^2$ ve $U = 0$ için her nokta bir yerel minimumdur. Ama hareketler $q = a + bt$'dir ve $b \ne 0$ ile her sınırlı komşuluğu terk ederler. Demek ki hiçbir nokta kararlı değildir.

Karşıtı doğru değildir. $q \ne 0$ için $U(q) = e^{-1/q^2}\cos(1/q)$ ve $U(0) = 0$ olsun. Bu fonksiyon pürüzsüzdür ve $0$'a istediğiniz kadar yakında negatif değerler alır, dolayısıyla $0$ bir yerel minimum değildir. Yine de $0$ kararlıdır. $k \ge 1$ olmak üzere $a = 1/(2\pi k)$ ile $\pm a$ noktalarında potansiyelin değeri $h = e^{-1/a^2}$'dir ve bu noktalar arasında $\lvert U\rvert \le h$'dir. Bunların arasında, $h$'den küçük bir enerjiyle başlayan bir hareket hiçbir zaman $\pm a$'ya ulaşmaz ve $\frac12v^2 = E - U(q) < 2h$'dir. $k$ büyüdükçe hem $a$ hem $h$, $0$'a yakınsar.
:::

::: check chk:sosc-opening
1. $L = \frac12v^2 - \frac14(q^2 - 1)^2$'nin $\mathbb{R}$ üzerindeki denge noktalarını bulun ve her birinin kararlılığına karar verin.
2. Bir top yatay bir masada durgun durur. Potansiyel enerjisinin orada bir minimumu vardır. Bu denge noktası @def:lyap-stable anlamında kararlı mıdır?
3. @prop:sosc-maximum-unstable önermesinin ispatındaki $V$ ve $\dot{V}$'yi, en yüksek noktası $q = 0$'da olan $L = \frac12v^2 - \cos q$ sarkacı için hesaplayın.
:::
