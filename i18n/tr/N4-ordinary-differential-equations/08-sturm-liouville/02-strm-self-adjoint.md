---
title: Öz-eşlenik biçim
source: content/N4-ordinary-differential-equations/08-sturm-liouville/02-strm-self-adjoint.md
source_hash: "d3e84ce0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek bir simetrik matrisin özdeğerleri gerçektir ve özvektörleri ortogonaldir; bunu @thm:spectral-real teoremi verir. $L y = -(p y')' + q y$ operatörü, @eq:strm-conditions koşullarıyla birlikte, $w$ ağırlığını içeren bir iç çarpım için aynı anlamda simetriktir. Bu kısım, özdeğerlerinin gerçek olduğunu, farklı özdeğerlere ait özfonksiyonların ortogonal olduğunu ve her özdeğerin bir çarpan farkıyla yalnızca bir özfonksiyonu bulunduğunu ispatlar.

## Ağırlıklı iç çarpım

::: definition def:strm-weighted (Ağırlıklı iç çarpım)
$w$ sürekli olsun ve $[a, b]$ üzerinde $w > 0$ olsun. $[a, b]$ üzerindeki iki sürekli $f$ ve $g$ fonksiyonu için şu sayıya **ağırlıklı iç çarpım** (weighted inner product) denir:
$$ \langle f, g \rangle_w = \int_a^b f(t) \, \overline{g(t)} \, w(t) \, dt , $$ {#eq:strm-weighted}
Normu $\| f \|_w = \langle f, f \rangle_w^{1/2}$ ile gösteririz.
:::

::: lean def:strm-weighted
:::

Bu, A2'deki anlamda bir [[inner-product|iç çarpımdır]]: $f$ bakımından doğrusaldır, $\langle g, f \rangle_w = \overline{\langle f, g \rangle_w}$ sağlar ve sürekli bir $f \ne 0$ için $\langle f, f \rangle_w = \int |f|^2 w \, dt > 0$ olur, çünkü integrand süreklidir, negatif değildir ve bir noktada pozitiftir. $w$ iki pozitif sabit $m_w$ ile $M_w$ arasında kaldığından şu eşitsizlik geçerlidir:
$$ m_w \int_a^b |f|^2 \, dt \le \| f \|_w^2 \le M_w \int_a^b |f|^2 \, dt , $$
Yani ağırlıklı norm ile integralin düz normu karşılaştırılabilir. Bir tel için $\| y \|_w^2 = \int y^2 \rho / T \, dt$, bir modun kinetik enerjisini ölçer. Burada karmaşık değerlere izin veriyoruz, çünkü ilk ispat onlara ihtiyaç duyar. Bütün katsayılar gerçektir, bu yüzden bir çözümün gerçek ve sanal kısımları da çözümdür ve bir sonraki kısımdan itibaren yalnızca gerçek fonksiyonlarla çalışırız.

## Lagrange özdeşliği

::: proposition prop:strm-lagrange (Lagrange özdeşliği)
$y$ ve $z$, $[a, b]$ üzerinde $C^2$ sınıfından olsun ve gerçek $p$ ile $q$ için $L y = -(p y')' + q y$ olsun. O zaman şu eşitlikler geçerlidir:
$$ z \, L y - y \, L z = -\big( p \, (y' z - y z') \big)' , $$ {#eq:strm-lagrange}
$$ \int_a^b \big( z \, L y - y \, L z \big) \, dt = \Big[ p \, (y z' - y' z) \Big]_a^b . $$ {#eq:strm-green}
$y$ ve $z$ ikisi de @eq:strm-conditions koşullarını sağlıyorsa @eq:strm-green eşitliğinin sağ tarafı $0$'dır.
:::

::: proof
Çarpım kuralı $\big( p (y' z - y z') \big)' = (p y')' z + p y' z' - p y' z' - y (p z')' = (p y')' z - y (p z')'$ verir. $z L y - y L z$ ifadesinde $q$'lu terimler birbirini götürür, bu yüzden $z L y - y L z = -(p y')' z + y (p z')'$ olur. Bu, @eq:strm-lagrange eşitliğidir. $[a, b]$ üzerinde integralini almak @eq:strm-green eşitliğini verir.

$a$ ucunda $\big( y(a), p(a) y'(a) \big)$ ve $\big( z(a), p(a) z'(a) \big)$ vektörlerinin ikisi de sıfırdan farklı $(\cos\alpha, -\sin\alpha)$ vektörüne ortogonaldir. Bu yüzden düzlemde $0$'dan geçen tek bir doğru üzerinde dururlar ve $y(a) \, p(a) z'(a) - p(a) y'(a) \, z(a)$ determinantı $0$ olur. Aynısı $b$ ucunda da geçerlidir.
:::

::: lean prop:strm-lagrange
:::

@eq:strm-lagrange özdeşliğine $L$ operatörü için **Lagrange özdeşliği** (Lagrange's identity) denir. $p (y' z - y z')$ fonksiyonu, $p$ ile $z$ ve $y$'nin Wronskiyeninin çarpımıdır. Bölüm 7'de aynı özdeşlik @eq:bvp-lagrange eşitliği olarak görülmüştü; orada operatör $(P y')' + Q y$ idi. Önermenin son cümlesi, $L$'nin integralin düz iç çarpımı için simetrik olduğunu söyler: koşulları sağlayan, $C^2$ sınıfından bütün $y$ ve $z$ için şu eşitlik geçerlidir:
$$ \int_a^b (L y) \, z \, dt = \int_a^b y \, (L z) \, dt $$
Karmaşık bir $z$ için bunu $\bar z$'ye uygularız. Açılar gerçek olduğundan $\bar z$ da koşulları sağlar.

## Gerçek özdeğerler ve ortogonal özfonksiyonlar

::: theorem thm:strm-real-orthogonal (Özdeğerler gerçektir, özfonksiyonlar ortogonaldir) {lean="none: this library has the orthogonality of the eigenfunctions, but not that every eigenvalue is real"}
Düzgün bir Sturm-Liouville problemi için her özdeğer gerçektir. $y$ ve $z$, $\lambda \ne \mu$ özdeğerlerine ait özfonksiyonlarsa $\langle y, z \rangle_w = 0$ olur.
:::

::: proof
$y \ne 0$ için $L y = \lambda w y$ olsun. $p$, $q$ ve $w$ gerçek olduğundan $\bar y$ fonksiyonu koşulları sağlar ve $L \bar y = \bar\lambda w \bar y$ denklemini çözer. $z = \bar y$ ile @prop:strm-lagrange gereğince şu bulunur:
$$ 0 = \int_a^b \big( \bar y \, L y - y \, L \bar y \big) \, dt = (\lambda - \bar\lambda) \int_a^b |y|^2 w \, dt . $$
İntegral pozitiftir, bu yüzden $\lambda = \bar\lambda$ olur.

Şimdi gerçek $\lambda \ne \mu$ için $L y = \lambda w y$ ve $L z = \mu w z$ olsun. Bir özfonksiyonun gerçek ya da sanal kısmı gerçek bir özfonksiyon olduğundan $y$ ve $z$'yi gerçek alabiliriz. O zaman @eq:strm-green eşitliği $0 = \int (z L y - y L z) \, dt = (\lambda - \mu) \int y z w \, dt$ verir, yani $\langle y, z \rangle_w = 0$ olur.
:::

Ağırlık ortogonalliğin içinde yer alır. @ex:strm-euler örneği için teorem şunu söyler:
$$ \int_0^1 \sin\Big( \frac{k\pi \ln(1 + t)}{\ln 2} \Big) \sin\Big( \frac{j\pi \ln(1 + t)}{\ln 2} \Big) \frac{dt}{1 + t} = 0 \qquad (j \ne k) , $$
Çünkü $y_j y_k w = \sin(\cdot) \sin(\cdot) / (1 + t)$ olur. $s = \ln(1 + t) / \ln 2$ değişken değiştirmesi bunu $\ln 2 \int_0^1 \sin k\pi s \, \sin j\pi s \, ds = 0$ biçimine getirir. Bu da @eq:bvp-sine-orthogonal eşitliğidir. Ağırlık olmadan integral $0$ değildir: $j = 1$ ve $k = 2$ için düz integral $\int_0^1 y_1 y_2 \, dt$ yaklaşık $-0.18$ olur.

## Basit özdeğerler

::: proposition prop:strm-simple (Özdeğerler basittir)
Düzgün bir Sturm-Liouville problemi için bir $\lambda$ özdeğerinin özfonksiyonları, gerçek bir $y$ özfonksiyonunun $c \ne 0$ olmak üzere $c \, y$ katlarıdır. Bir özfonksiyon, hiçbir noktada türeviyle birlikte sıfır olmaz.
:::

::: proof
$y$ ve $z$, $\lambda$ için özfonksiyonlar olsun. İkisi de ikinci mertebeden aynı doğrusal denklemi çözer ve ikisi de $a$ noktasındaki koşulu sağlar. @prop:strm-lagrange önermesinin ispatındaki gibi, Wronskiyenleri $a$ noktasında sıfırdır, bu yüzden @prop:lvar-wronskian-zero gereğince doğrusal bağımlıdırlar. Bir özfonksiyonun gerçek kısmı ya da sanal kısmı $0$ değildir ve bu kısım gerçek bir $y$ özfonksiyonudur, bu yüzden her özfonksiyon $c y$ biçimindedir. Bir $t_0$ noktasında $y(t_0) = y'(t_0) = 0$ ise başlangıç değer probleminin tekliği gereğince $y = 0$ olur. Bu bir özfonksiyon için yanlıştır.
:::

İspat yalnızca bir ucu kullanır. İki ucu birbirine bağlayan $y(a) = y(b)$, $p(a) y'(a) = p(b) y'(b)$ periyodik koşulları için bozulur. Bu koşullar da $L$'yi simetrik yapar, çünkü $p(a) = p(b)$ olduğunda @eq:strm-green eşitliğinin sınır terimi $p(b) W(b) - p(a) W(a) = 0$ olur. Bu yüzden @thm:strm-real-orthogonal onlar için de geçerlidir, ama özdeğerler basit olmayabilir: @prop:bvp-dirichlet-eigen gereğince $[0, 2\pi]$ üzerinde $-y'' = \lambda y$ için periyodik problemin $\lambda = n^2$ özdeğeri için $\cos nt$ ve $\sin nt$ olmak üzere iki özfonksiyonu vardır. Ayrıntıları @exr:strm-periodic ister.

Normalleştirilmiş özfonksiyonlar $\varphi_k = y_k / \| y_k \|_w$ fonksiyonlarıdır. Bunlar $\langle \cdot , \cdot \rangle_w$ için ortonormal bir küme oluşturur, gerçektir ve işaret farkıyla belirlidir. İki soru kalıyor. Özdeğerler var mıdır ve kaç tanedir? Sonlu boyutlu bir uzaydaki bir vektör özvektörlerin ortonormal tabanında açıldığı gibi, her fonksiyon da $\varphi_k$ cinsinden açılabilir mi? @sec:strm-pruefer ve @sec:strm-oscillation ilk soruyu Prüfer açısıyla, @sec:strm-expansion ise ikinci soruyu Green fonksiyonuyla yanıtlar.

::: check chk:strm-self-adjoint
1. $w = 1 + t^2$ için $[-1, 1]$ üzerinde $\langle 1, t \rangle_w = 0$ olduğunu gösterin.
2. $y = t$ için $L y = -(t^2 y')'$ ifadesini hesaplayın ve $y = t$ ile $z = 1$ için @eq:strm-lagrange eşitliğini kontrol edin.
3. Düzgün bir problemin tek bir özdeğer için $\sin t$ ve $\cos t$ özfonksiyonları olabilir mi?
:::
