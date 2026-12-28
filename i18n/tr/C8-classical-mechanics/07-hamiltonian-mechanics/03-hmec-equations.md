---
title: "Hamilton denklemleri"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/03-hmec-equations.md
source_hash: "43349158"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lagrange denklemleri, $q(t)$ için ikinci mertebeden $n$ denklemdir. $(q, p)$ değişkenlerinde birinci mertebeden $2n$ denklem olurlar ve hepsini bir fonksiyon verir.

## Hamilton fonksiyonu

::: definition def:hmec-hamiltonian-function (Hamilton fonksiyonu) {lean="none: math3-lean has this definition for a configuration space that is an open set of a vector space, not yet for every manifold"}
$L$, $Q$ üzerinde hiperdüzenli bir Lagranjiyen, $E$ onun enerji fonksiyonu (@def:lagm-energy-function) olsun. $T^*Q$ üzerindeki $H = E \circ (\mathbb{F}L)^{-1}$ fonksiyonuna $L$'nin **Hamilton fonksiyonu** (Hamiltonian function) denir. Bir doğal haritada
$$ H(q, p) = \sum_{i=1}^n p_iv^i - L(q, v) , \qquad \text{burada } v \text{ şunu çözer: } p = \frac{\partial L}{\partial v}(q, v) . $$ {#eq:hmec-hamiltonian}
$L$, $t$'ye bağlıysa $H$ de bağlıdır.
:::

Enerji fonksiyonu $E = \sum v^i\,\partial L/\partial v^i - L$'dir, dolayısıyla iki betimleme uyuşur. $v \mapsto L(q, v)$, @prop:hmec-legendre-involution önermesindeki gibi dışbükeyse $p \mapsto H(q, p)$ onun Legendre dönüşümüdür. Bu durumda $H$'nin dönüşümü $L$'yi geri verir.

Bir doğal sistem için $p = Wv$ ve $T = \frac12v \cdot Wv$'dir. @ex:hmec-quadratic gereğince
$$ H(q, p) = \tfrac12p \cdot W(q)^{-1}p + U(q) , \qquad H = T + U . $$ {#eq:hmec-natural}

::: pitfall pit:hmec-express (H, q ile p'nin bir fonksiyonudur)
$\sum p_iv^i - L$ formülü, $H$'yi ancak $v$'nin yerine $q$ ve $p$ cinsinden ifadesi konduktan sonra verir. $\partial H/\partial q^i$ kısmi türevi $p$ sabit tutularak, $\partial L/\partial q^i$ ise $v$ sabit tutularak alınır. $L = \frac12mr^2\theta'^2$ için birincisi $\partial H/\partial r = -p_\theta^2/(mr^3)$, ikincisi $mr\theta'^2 = p_\theta^2/(mr^3)$'tür. İşaretleri zıttır.
:::

## Denklemler

::: theorem thm:hmec-hamilton-equations (Hamilton denklemleri) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
$L$, $Q$ üzerinde, $t$'ye bağlı olabilen hiperdüzenli bir Lagranjiyen ve $H$ onun Hamilton fonksiyonu olsun.

1. $Q$'daki bir $q(t)$ eğrisi, ancak ve ancak $T^*Q$'daki $(q, p)(t) = \mathbb{F}L(q(t), q'(t))$ eğrisi doğal haritalarda şu **Hamilton denklemleri**ni (Hamilton's equations) sağlıyorsa $L$'nin bir hareketidir:
    $$ \frac{dq^i}{dt} = \frac{\partial H}{\partial p_i} , \qquad \frac{dp_i}{dt} = -\frac{\partial H}{\partial q^i} , \qquad i = 1, \dots, n . $$ {#eq:hmec-hamilton}
2. @eq:hmec-hamilton denklemlerinin her $(q, p)(t)$ çözümü bu biçimdedir. Demek ki $q(t)$ bir harekettir ve $p = \mathbb{F}L(q, q')$'dür.
3. Her çözüm boyunca $dH/dt = \partial H/\partial t$'dir ve karşılık gelen noktalarda $\partial H/\partial t = -\partial L/\partial t$'dir. Özel olarak, $L$, $t$'ye bağlı değilse $H$ her çözüm boyunca sabittir.
:::

::: proof
Bir doğal haritada çalışalım. $(t, q, v) \mapsto (t, q, \partial L/\partial v)$ dönüşümü pürüzsüzdür, görüntüsü üzerine birebir örtendir ve türevinin determinantı $\det W \ne 0$'dır. Demek ki @thm:inverse-function gereğince tersi pürüzsüzdür ve $(t, q, p) \mapsto (t, q, V(t, q, p))$ biçimindedir. O zaman
$$ H = \sum_j p_jV^j - L(t, q, V) , \qquad p_j = \frac{\partial L}{\partial v^j}(t, q, V) . $$
Türev alalım. Her türevde, $V$'nin türevlerini içeren terimlerin çarpanları $p_j - \partial L/\partial v^j = 0$'dır. Geriye şunlar kalır:
$$ \frac{\partial H}{\partial p_i} = V^i , \qquad \frac{\partial H}{\partial q^i} = -\frac{\partial L}{\partial q^i} , \qquad \frac{\partial H}{\partial t} = -\frac{\partial L}{\partial t} , $$ {#eq:hmec-derivatives}
burada $L$'nin türevleri $(t, q, V)$'de alınır.

1. $q(t)$ boyunca $p(t) = \partial L/\partial v$ olsun. O zaman $V = q'$'dür, dolayısıyla @eq:hmec-hamilton denklemlerinin birinci yarısı her $q(t)$ eğrisi için geçerlidir. İkinci yarı, eğri boyunca $\frac{d}{dt}\partial L/\partial v^i = \partial L/\partial q^i$ olduğunu söyler; bunlar @eq:lagm-lagrange Lagrange denklemleridir.
2. $(q, p)(t)$ bir çözüm olsun. Birinci yarı $q' = V(t, q, p)$ der, dolayısıyla $p = \mathbb{F}L(q, q')$'dür. Şimdi 1. madde uygulanır.
3. Zincir kuralı ve @eq:hmec-hamilton gereğince
    $$ \frac{dH}{dt} = \sum_i \Bigl( \frac{\partial H}{\partial q^i}\frac{\partial H}{\partial p_i} - \frac{\partial H}{\partial p_i}\frac{\partial H}{\partial q^i} \Bigr) + \frac{\partial H}{\partial t} = \frac{\partial H}{\partial t} . $$
    Öbür iddia @eq:hmec-derivatives içindedir.
:::

3\. madde, yeni değişkenlerle @thm:lagm-energy teoremidir. $H$, $q^i$'yi içermiyorsa ikinci yarı hemen $p_i' = 0$ verir: döngüsel bir koordinatın momentumu bir [[first-integral|ilk integraldir]].

N4, $\mathbb{R}^{2n}$'nin açık kümeleri üzerinde $J = \begin{pmatrix} 0 & I \\ -I & 0 \end{pmatrix}$ ile $\mathbf{x}' = J\nabla H(\mathbf{x})$ sistemlerini inceledi (@def:lyap-hamiltonian). $\mathbf{x} = (q, p)$ için bunlar, $t$'ye bağlı olmayan bir $H$ ile @eq:hmec-hamilton denklemleridir. N4 bunların biçimini verilmiş kabul etti. Şimdi nereden geldiğini biliyoruz: $t$'ye bağlı olmayan her hiperdüzenli Lagranjiyen, her doğal haritada böyle bir sistem verir.

::: example ex:hmec-pendulum (L'den H'ye sarkaç)
$\nu > 0$, kütlesi $m$, uzunluğu $\ell$ olan bir sarkacın küçük salınımlarının açısal frekansı olsun. O zaman, yer çekimi ivmesi $\ell\nu^2$ olduğundan, @ex:lagm-pendulum örneğindeki gibi $L = \frac12m\ell^2q'^2 + m\ell^2\nu^2\cos q$'dur. Dört adımda hesaplayalım.

1. Momentum $p = m\ell^2q'$, yani askı noktası etrafındaki açısal momentumdur.
2. Geri dönüş $q' = p/(m\ell^2)$'dir.
3. Demek ki $H = pq' - L = \dfrac{p^2}{2m\ell^2} - m\ell^2\nu^2\cos q$'dur.
4. Hamilton denklemleri $q' = p/(m\ell^2)$ ve $p' = -m\ell^2\nu^2\sin q$'dur. Birlikte $q'' = -\nu^2\sin q$ verirler. $\nu = 1$ olan zaman birimlerinde bu, @eq:nwtn-pendulum denklemidir.

Zamanı $1/\nu$, momentumu $m\ell^2\nu$, enerjiyi $m\ell^2\nu^2$ birimleriyle ölçelim. O zaman $H = \frac12p^2 - \cos q$, $q' = p$ ve $p' = -\sin q$'dur. Bu, @fig:hmec-opening içindeki sistemdir.
:::

::: example ex:hmec-time (Zamana bağlı bir Lagranjiyen)
Doğru üzerinde, $m > 0$ ve $c > 0$ sabitleriyle, $L = e^{ct}\bigl( \frac12mv^2 - U(q) \bigr)$ olsun. O zaman $p = e^{ct}mv$ ve
$$ H = e^{-ct}\frac{p^2}{2m} + e^{ct}U(q) . $$ {#eq:hmec-time}
Hamilton denklemleri $q' = e^{-ct}p/m$ ve $p' = -e^{ct}U'(q)$'dur. $p$'yi yok ederek $mq'' = -U'(q) - cmq'$ elde ederiz. Bu, sürtünmeli bir noktadır. Demek ki sürtünmenin bir Hamilton fonksiyonu olabilir, ama $H$ zamana bağlıdır ve $p$, $mv$ değildir. $\frac12mv^2 + U$ enerjisi $e^{-ct}H$'dir ve nokta hareket ederken azalır.
:::

::: check chk:hmec-equations
1. $H = \frac12(p^2 + \nu^2q^2)$ için Hamilton denklemlerini $q(0) = a$ ve $p(0) = 0$ ile çözün. $(q, p)$ hangi eğri üzerinde ve hangi yönde hareket eder?
2. Doğru üzerindeki hangi $L(q, v)$ fonksiyonunun $v$'ye göre dönüşümü $H = \frac34\lvert p\rvert^{4/3} + U(q)$'dur? Bu $L$ düzenli midir?
3. $H(q, p)$, $t$'ye bağlı olmasın ve $z_*$ bir durgun durum olsun. $z_*$'ın yakınından başlayan her çözüm, $t \to \infty$ iken $z_*$'a yakınsayabilir mi?
:::
