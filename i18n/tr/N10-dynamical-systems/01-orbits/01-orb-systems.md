---
title: Dinamik sistemler
source: content/N10-dynamical-systems/01-orbits/01-orb-systems.md
source_hash: "2c7c990b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dinamik sistem, bir uzayın noktalarını hareket ettiren ve tekrar tekrar uygulanan bir kuraldır. Kural adım adım, bir dönüşüm olarak işleyebilir ya da bir diferansiyel denklemin akışı gibi zaman içinde sürekli işleyebilir. Bu kısım her ikisi için sözcükleri belirler ve kitabın geri kalanının sürekli döndüğü örnekleri tanıtır.

## Dönüşümler ve yinelemeleri

::: definition def:orb-dynamical-system (Kesikli dinamik sistem)
Bir $X$ metrik uzayının kendi içine giden sürekli bir $f \colon X \to X$ dönüşümüne **kesikli dinamik sistem** (discrete dynamical system) denir. Yinelemeleri $f^0 = \mathrm{id}_X$ ve $n \ge 0$ için $f^{n+1} = f \circ f^n$ ile verilir. $f$ bir homeomorfizma ise $f^{-n}$, $f^{-1}$'in $n$-inci yinelemesidir.
:::

Yinelemeler S17'deki fonksiyon yinelemeleridir ve
$$ f^{m+n} = f^m \circ f^n \qquad (m, n \ge 0) , $$ {#eq:orb-iterates}
eşitliğini sağlar. $f$ bir homeomorfizma ise bu eşitlik bütün $m$ ve $n$ tam sayıları için geçerlidir. $n$ sayısı zamanın rolünü oynar. $x$'i şimdiki durum, $f(x)$'i bir adım sonraki durum olarak düşünürüz, böylece $f^n(x)$, $n$ adım sonraki durumdur. Kural, N4'teki otonom denklemde olduğu gibi zamanla değişmez.

Bu bölümdeki tanımların anlamlı olması için bir dönüşümün sürekli olması gerekmez; aşağıdaki ikiye katlama dönüşümü de $[0, 1)$ üzerinde bir dönüşüm olarak sürekli değildir. Çember üzerinde bir dönüşüm olarak süreklidir ve onun için doğru uzay çemberdir. Kitabın büyük kısmı bir aralığın, çemberin, düzlemin ya da $\mathbb{R}^n$'nin $C^1$ ya da $C^2$ sınıfından dönüşümleriyle çalışır.

## Kitabın örnekleri

Beş dönüşüm kitabın her kesiminde yeniden karşımıza çıkar.

$\alpha$ kadar **çember dönmesi** (rotation of the circle), $R_\alpha(x) = x + \alpha \bmod 1$ ile verilir. Bu, uçları birleştirilmiş $[0, 1)$ aralığı olan $\mathbb{R}/\mathbb{Z}$ çemberinin bir dönüşümüdür. Her dönme bir homeomorfizmadır ve $R_\alpha^n = R_{n\alpha}$ olur. @sec:orb-circle kısmında, yörüngelerinin $\alpha$'nın rasyonel olup olmamasına göre iki farklı biçimde davrandığı gösterilir.

$[0, 1)$ üzerinde ya da çember üzerinde $D(x) = 2x \bmod 1$ ile verilen dönüşüme **ikiye katlama dönüşümü** (doubling map) denir. İkili düzende $D$, noktadan sonraki ilk basamağı siler:
$$ D(0.b_1 b_2 b_3 \ldots) = 0.b_2 b_3 b_4 \ldots . $$ {#eq:orb-doubling-binary}
Yani $x$'in yörüngesi, $x$'in ikili basamaklarını tek tek okur. İlk $40$ basamağı aynı olan iki nokta arasındaki uzaklık en çok $2^{-40}$'tır ve $40$ adım sonra herhangi bir yerde olabilirler. Bu, N4'teki hassas bağımlılığın en yalın hâlidir.

$[0, 1]$ üzerinde $T(x) = 1 - |2x - 1|$ ile verilen dönüşüme **çadır dönüşümü** (tent map) denir; yani $x \le \frac12$ için $T(x) = 2x$, $x \ge \frac12$ için $T(x) = 2 - 2x$ olur. Grafiği yüksekliği $1$ olan bir çadırdır. $D$ gibi $2$ çarpanıyla uzatır ve $[0, 1]$ aralığını iki kez örter. $D$'den farklı olarak kesmek yerine katlar, bu yüzden aralık üzerinde süreklidir.

Lojistik dönüşüm, $0 < \mu \le 4$ parametresiyle $[0, 1]$ üzerinde $f_\mu(x) = \mu x (1 - x)$ ile verilir. Bu, N1'deki lojistik denklemin kesikli biçimidir: büyüklüğü $x_n$ olan bir nüfus, en büyük olası büyüklüğünün bir kesri olarak ifade edildiğinde, bir sonraki kuşakta $x_{n+1} = \mu x_n (1 - x_n)$ olur. Küçük nüfuslar $\mu$ çarpanıyla büyür ve kalabalıklaşma büyümeyi yavaşlatır. @fig:orb-opening içindeki resim üç yörüngeyi gösterir. Bölüm 7 bütün aileyi ele alır.

Bir $g$ fonksiyonunun kökü için Newton yöntemi şu dönüşümdür:
$$ N(x) = x - \frac{g(x)}{g'(x)} . $$ {#eq:orb-newton}
N1 bunu, hızlı yakınsadığı basit bir kökün yakınında inceler. Bir dinamik sistem olarak çok daha fazlasını yapabilir ve gerçek kökü olmayan $g(x) = x^2 + 1$ için kaotiktir (@sec:orb-conjugacy).

::: example ex:orb-logistic-fixed
$f_\mu$'nün sabit noktaları $\mu x (1 - x) = x$ denkleminin çözümleridir. Bunlar $0$ ve $p_\mu = 1 - 1/\mu$'dür. $p_\mu$, $\mu > 1$ için $(0, 1)$ aralığındadır. $\mu = 2.8$ için $p_\mu = 9/14 = 0.642857$ bulunur ve @fig:orb-opening içinde $0.2$'nin yörüngesi bu noktaya yakınsar. $\mu = 3.3$ için yörünge, $f_\mu$'nün yerlerini değiştirdiği iki noktaya yakınsar. $\mu = 3.9$ için yörünge hiçbir düzen göstermez.
:::

## Akışlar ve birim zaman dönüşümleri

Akış, noktaları sürekli olarak hareket ettirir. $W \subseteq \mathbb{R}^n$ açık kümesi üzerindeki otonom bir $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sistemi için N4, $\varphi_t(\boldsymbol{\xi})$ akışını tanımlar. Bu, $\boldsymbol{\xi}$'den başlayan çözümün $t$ anındaki değeridir (@def:exu-flow). Akış
$$ \varphi_0 = \mathrm{id} , \qquad \varphi_{t + s} = \varphi_t \circ \varphi_s , $$ {#eq:orb-flow-group}
eşitliklerini, iki tarafın da tanımlı olduğu her yerde sağlar. Bütün çözümler bütün zamanlar için varsa her $\varphi_t$, tersi $\varphi_{-t}$ olan, $W$'nin bir homeomorfizmasıdır.

Bir akış dönüşümler verir: sabit her $\tau > 0$ için $\varphi_\tau$ dönüşümü bir kesikli dinamik sistemdir ve @eq:orb-flow-group gereğince yinelemeleri $\varphi_\tau^n = \varphi_{n\tau}$ olur. $\varphi_1$ dönüşümüne akışın **birim zaman dönüşümü** (time-one map) denir. Bir stroboskopun yaptığı gibi akışı tam sayı zamanlarda örnekler. $\theta'' = -\sin \theta$ sarkacı için birim zaman dönüşümü, $(\theta, \theta')$ durumunu bir birim zaman sonraki duruma gönderir. Akışla aynı denge noktalarına sahiptir ve akışın her kapalı yörüngesi dönüşümün bir değişmez eğrisidir.

Her dönüşümün bir birim zaman dönüşümü olduğu doğru değildir. Doğru üzerindeki bir akış her noktayı monoton biçimde hareket ettirir ve iki çözüm birbirini geçemez. Dolayısıyla $\mathbb{R}$ üzerindeki bir akışın birim zaman dönüşümü artandır. $x \mapsto -x/2$ dönüşümü $\mathbb{R}$'nin azalan bir homeomorfizmasıdır, bu yüzden hiçbir akışın birim zaman dönüşümü değildir. Çadır dönüşümü ve lojistik dönüşüm gibi birebir olmayan aralık dönüşümleri akışlardan daha da uzaktır: bir akışın yörüngesi başka bir yörüngeyle hiçbir zaman birleşmez. Bir boyutta dönüşümlerin kaotik olabilmesinin, akışların ise üç boyut gerektirmesinin nedenlerinden biri budur (N4, Bölüm 12).

| | kesikli zaman | sürekli zaman |
| --- | --- | --- |
| kural | bir $f \colon X \to X$ dönüşümü | bir $\mathbf{f}$ vektör alanı |
| $n$ ya da $t$ anındaki durum | $f^n(x)$ | $\varphi_t(\boldsymbol{\xi})$ |
| bir durağan nokta | $f(p) = p$ | $\mathbf{f}(\mathbf{p}) = \mathbf{0}$ |
| bir periyodik hareket | $f^n(x) = x$ | $\varphi_T(\boldsymbol{\xi}) = \boldsymbol{\xi}$ |
| doğrusal model | $x \mapsto A x$ | $\mathbf{x}' = A \mathbf{x}$ |
| kararlı olma koşulu | özdeğerlerin modülü $1$'den küçüktür | özdeğerlerin gerçek kısmı negatiftir |

Tablo iki tür zamanı eşleştirir. Son iki satır Bölüm 2'den gelir ve $e^{tA}$ aracılığıyla birbirine karşılık gelir: $\mathbf{x}' = A\mathbf{x}$ sisteminin birim zaman dönüşümü $\mathbf{x} \mapsto e^{A} \mathbf{x}$'tir. Bunun özdeğerleri, $A$'nın $\lambda$ özdeğerleri için $e^\lambda$'dır ve ancak ve ancak $\operatorname{Re} \lambda < 0$ ise $|e^\lambda| < 1$ olur.

::: check chk:orb-systems
1. $D^3(\frac15)$ ve $T^3(\frac15)$ değerlerini hesaplayın.
2. $\mu = 3.9$ için $f_\mu$'nün sabit noktalarını bulun.
3. $x \mapsto x^3$ dönüşümü neden $\mathbb{R}$ üzerinde bir akışın birim zaman dönüşümüdür? Vektör alanını bulun. (İpucu: $x > 0$ için $\varphi_t(x) = x^{3^t}$.)
:::
