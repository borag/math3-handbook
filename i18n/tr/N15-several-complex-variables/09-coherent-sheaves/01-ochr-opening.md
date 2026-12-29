---
title: "Bağıntılar"
source: content/N15-several-complex-variables/09-coherent-sheaves/01-ochr-opening.md
source_hash: "1661b7cb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f_1, \dots, f_q$, açık bir $\Omega \subseteq \mathbb{C}^n$ kümesi üzerinde holomorf fonksiyonlar olsun. Bunların açık bir $U \subseteq \Omega$ kümesi üzerindeki bir *bağıntısı*, $U$ üzerinde holomorf fonksiyonlardan oluşan ve $a_1f_1 + a_2f_2 + \dots + a_qf_q = 0$ olan bir $(a_1, \dots, a_q)$ vektörüdür.

$a$ ve $b$ birer bağıntıysa ve $h$, $U$ üzerinde holomorfsa $a + b$ ve $ha$ da bağıntıdır. Demek ki $U$ üzerindeki bağıntılar $\mathcal{O}(U)$ halkası üzerinde bir modül oluşturur. Aynı biçimde $f_i$'lerin bir $c$ noktasındaki filizleri arasındaki bağıntılar $\mathcal{O}_{n, c}$ üzerinde bir modül oluşturur.

::: example ex:ochr-two (İki fonksiyon ve üç fonksiyon)
*$(z, w)$ ikilisi.* $(a, b)$, $c \in \mathbb{C}^2$'deki filizlerin bir bağıntısı olsun; demek ki $az = -bw$'dir. $w$'nin $c$'deki filizi bir asal eleman ya da bir tersinir elemandır ve birinci durumda $z$'yi bölmez. Demek ki bir $h$ filizi için $a = hw$'dir. O zaman $hwz = -bw$ ve $b = -hz$'dir. Buna göre her $c$ noktasında şu geçerlidir:

$$ (a, b) = h \cdot (w, -z) . $$ {#eq:ochr-pair}

*$(z^2, zw, w^2)$ üçlüsü.* İki bağıntı $(w, -z, 0)$ ve $(0, w, -z)$'dir. $(a, b, e)$, $c$'de herhangi bir bağıntı olsun. $az^2 + bzw + ew^2 = 0$ eşitliğinden $z$'nin $ew^2$'yi böldüğünü görürüz, dolayısıyla bir $h$ filizi için $e = -hz$'dir. $h \cdot (0, w, -z)$'yi çıkarırız. Geriye $az^2 + (b - hw)zw = 0$, yani $az + (b - hw)w = 0$ olan $(a, b - hw, 0)$ kalır. @eq:ochr-pair gereğince bu, $(w, -z, 0)$'ın bir katıdır. Demek ki şu geçerlidir:

$$ (a, b, e) = g \cdot (w, -z, 0) + h \cdot (0, w, -z) . $$ {#eq:ochr-triple}

Bu iki bağıntı, her $c \in \mathbb{C}^2$ noktasında, bütün ötekileri üretir.
:::

İki durumda da, *her* noktadaki filizlerin bağıntılarını üreten sonlu bir bağıntı listemiz vardır. Genel olarak iki soru ortaya çıkar.

1. *Bir noktada.* $c$'deki filizlerin bağıntıları $\mathcal{O}_{n, c}^q$'nun bir alt modülüdür. Bu halka @thm:wprp-noetherian gereğince Noether halkasıdır. Demek ki @prop:noeth-fg-module gereğince sonlu sayıda bağıntı bu alt modülü üretir.
2. *Yakındaki noktalarda.* 1\. sorudaki sonlu sayıda bağıntı, $c$ yakınındaki fonksiyonların vektörleridir. $c'$ yakındaki bir nokta olsun. Bunların $c'$'deki filizleri $c'$'deki bütün bağıntıları üretir mi? $c'$'deki bir bağıntı, $c'$ yakınındaki fonksiyonların bir vektörüdür ve $c$'de tanımlı olması gerekmez. Demek ki 1. sorunun cevabı bunun hakkında hiçbir şey söylemez.

İkili ve üçlü için, doğrudan bir hesapla, cevap evettir. $n = 1$ için de evettir. $c$ yakınında $0$ olan fonksiyonları dışarıda bırakırsak $c$ yakınında, sıfırı olmayan $u_i$ fonksiyonlarıyla, $f_i = (z - c)^{m_i}u_i$'dir. $m_1$ en küçük üs olsun. O zaman, $c$ yakınında holomorf $g_i$'lerle, $f_i = g_if_1$'dir ve $a_1 = -\sum_{i > 1} a_ig_i$ olan bağıntılar, yakındaki her noktada, bütün bağıntılardır.

Pürüzsüz fonksiyonlar, ispatlanacak bir şey olduğunu gösterir.

::: example ex:ochr-smooth (Çok fazla bağıntısı olan pürüzsüz bir fonksiyon)
$x > 0$ için $\varphi(x) = e^{-1/x}$ ve $x \le 0$ için $\varphi(x) = 0$ olsun. Bu, $\mathbb{R}$ üzerinde pürüzsüz bir fonksiyondur. $\mathcal{E}_0$, $0$'daki pürüzsüz fonksiyon filizlerinin halkası olsun ve $J = \{\psi \in \mathcal{E}_0 : \psi\varphi = 0\}$, yalnızca $\varphi$ fonksiyonunun bağıntıları olsun. $x > 0$ için $\varphi(x) \ne 0$'dır. Demek ki $J$, bütün küçük $x > 0$'lar için $0$ olan filizlerden oluşur. Örneğin $\varphi(-x) \in J$'dir, dolayısıyla $J \ne 0$'dır.

$\psi \in J$ olsun. Süreklilik gereğince $\psi(0) = 0$'dır, dolayısıyla @prop:tgt-hadamard gereğince, pürüzsüz bir $g$ ile, $\psi = xg$'dir. Küçük $x > 0$'lar için $g(x) = 0$ da geçerlidir, dolayısıyla $g \in J$'dir. Buna göre $J = xJ$'dir. $x$ filizi yerel $\mathcal{E}_0$ halkasının maksimal idealindedir. $J$'nin sonlu sayıda üreteci olsaydı Nakayama lemması (@thm:jrad-nakayama) gereğince $J = 0$ olurdu. Demek ki $J$ sonlu üreteçli değildir.
:::

@fig:ochr-relations içinde, sağdaki eğriler $\varphi$ ve $\varphi(-x)$'tir. $\psi \ne 0$'dan $\psi/x, \psi/x^2, \dots$ bağıntılarını elde ederiz ve bunların hiçbiri kendinden öncekilerin bir katı değildir.

::: check chk:ochr-opening
1. $(z, w, z + w)$ üçlüsünün, $\mathbb{C}^2$'nin her noktasında, bütün bağıntılarını üreten iki bağıntı bulun.
2. $0$ yakınında $\psi(x) \cdot x = 0$ olan bütün $\psi \in \mathcal{E}_0$'ları bulun. @ex:ochr-smooth örneğinden farklı olan nedir?
:::
