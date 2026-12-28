---
title: "Zaman ve enerji"
source: content/C8-classical-mechanics/05-symmetry-noether/05-symn-time.md
source_hash: "e16878da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 2, $L$ $t$'ye bağlı olmadığında enerjinin sabit olduğunu ispatladı. Bu, zaman kaydırmaları altında bir simetridir. Ama böyle bir kaydırma $Q$'nun bir dönüşümü değildir. Zamanı konfigürasyon uzayına ekliyoruz [@arnold1989, §20].

## Koordinat olarak zaman

$L$, $Q$ üzerinde $t$'ye bağlı olabilen bir Lagranjiyen olsun. $Q$'daki bir eğriyi, zaman olması gerekmeyen bir $\tau$ parametresiyle betimleyin: $q = q(\tau)$, $dt/d\tau > 0$ olmak üzere $t = t(\tau)$. Bu, $Q \times \mathbb{R}$ genişletilmiş konfigürasyon uzayında bir eğridir. Onun $(dq/d\tau, dt/d\tau)$ hız vektörü için $(w, u)$ yazın. $Q$'daki hız vektörü $w/u$'dur ve $dt = u\,d\tau$'dur. Demek ki $\int L\,dt$ etkisi, $\tau$ üzerinden şunun integralidir:
$$ \hat{L}(q, t, w, u) = L\Bigl(q, \frac wu, t\Bigr)u , \qquad u > 0 . $$ {#eq:symn-extended}
Bu, $Q \times \mathbb{R}$ üzerinde, teğet demetin $u > 0$ açık parçasında tanımlı bir Lagranjiyendir. Lagrange denklemleri ve @thm:symn-noether teoreminin ispatı Lagranjiyenin yalnızca yükseltilmiş eğrinin yakınındaki değerlerini kullanır, dolayısıyla $\hat{L}$ için de geçerlidir.

::: proposition prop:symn-energy (Enerji, zaman kaydırmalarının integralidir) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
1. $t$ koordinatının momentumu, $L$'nin $E$ enerji fonksiyonuyla, $\partial\hat{L}/\partial u = -E(q, w/u, t)$'dir.
2. Bir $q(t)$ eğrisi, ancak ve ancak $dt/d\tau > 0$ olan her $\tau$ parametresi için $(q(\tau), t(\tau))$ eğrisi $\hat{L}$'nin Lagrange denklemlerini sağlıyorsa $(Q, L)$'nin bir hareketidir.
3. $L$, $t$'ye bağlı değilse $h_s(q, t) = (q, t + s)$ kaydırmaları $\hat{L}$'yi korur ve Noether integralleri $-E$'dir.
:::

::: proof
1. Zincir kuralı ve @def:lagm-energy-function, $v = w/u$'da şunu verir:
$$ \frac{\partial\hat{L}}{\partial u} = L - \sum_i \frac{w^i}{u}\frac{\partial L}{\partial v^i} = L - \sum_i v^i\frac{\partial L}{\partial v^i} = -E , \qquad \frac{\partial\hat{L}}{\partial w^i} = \frac{\partial L}{\partial v^i} . $$ {#eq:symn-extended-momenta}
2. $d/d\tau = u\,d/dt$ olduğundan $\hat{L}$'nin $q^i$ için denklemi $u\bigl( \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i} \bigr) = 0$'dır; bu, $L$'nin Lagrange denklemidir. $t$ için denklem $u\bigl( -\frac{dE}{dt} - \frac{\partial L}{\partial t} \bigr) = 0$'dır. @thm:lagm-energy gereğince her hareket boyunca sağlanır.
3. $L$, $t$'ye bağlı değilse $t$, $\hat{L}$'de bulunmaz. Üreteç $\partial/\partial t$'dir ve @eq:symn-noether-integral, 1. maddeyle birlikte, $-E$ verir.
:::

Demek ki momentum uzaya nasıl aitse enerji de zamana öyle aittir, bir eksi işaretiyle. $t$ için denklem öbür $n$ denklemden çıkar, çünkü $\tau$ parametresini serbestçe seçebiliriz. @exr:symn-noether1918 bunu kesinleştirir.

::: example ex:symn-turning-field (Dönen bir alan)
Bir alan $z$ ekseni etrafında $\Omega$ açısal hızıyla dönsün; yani $R_\alpha$, $\alpha$ açısıyla dönme olmak üzere, $U(\mathbf{x}, t) = U_0(R_{-\Omega t}\mathbf{x})$ olsun. Genel olarak ne $E$ ne $M_z$ sabittir. Ama $\mathbb{R}^3 \times \mathbb{R}$'nin
$$ h_s(\mathbf{x}, t) = (R_{\Omega s}\mathbf{x}, t + s) $$
dönüşümleri $\hat{L}$'yi korur. Üreteçleri $(\Omega\mathbf{e}_3 \times \mathbf{x}, 1)$'dir, dolayısıyla Noether integrali şudur:
$$ I = \Omega M_z - E . $$ {#eq:symn-turning}
Alanla birlikte dönen çerçevede $\mathbf{x} = R_{\Omega t}\mathbf{y}$ ve $\mathbf{x}' = R_{\Omega t}(\mathbf{y}' + \Omega\mathbf{e}_3 \times \mathbf{y})$'dir. Bu şunu verir:
$$ E - \Omega M_z = \tfrac12m\lvert\mathbf{y}'\rvert^2 + U_0(\mathbf{y}) - \tfrac12m\lvert\Omega\mathbf{e}_3 \times \mathbf{y}\rvert^2 . $$
Bu, dönen çerçevenin @eq:lagm-frame-energy enerji fonksiyonudur. Astronomide ona Jacobi integrali denir [@jacobi1836] ve onu @exr:symn-jacobi alıştırmasında kullanacaksınız.
:::

## L'yi bir zaman türevi kadar değiştiren dönüşümler

Galileo'nun ilkesi gereğince, bir $\mathbf{x} \mapsto \mathbf{x} + \mathbf{u}t$ düzgün hareketi, $N$ noktanın hareketlerini hareketlere götürür. Ama kinetik enerjiyi değiştirir, dolayısıyla $L$'yi korumaz. $L$'yi bir fonksiyonun zaman türevi kadar değiştirir ve böyle bir terim denklemleri değiştirmez (@prop:lagm-gauge). Noether teoreminin bu durum için bir biçimi vardır.

::: proposition prop:symn-up-to-derivative (Bir zaman türevi farkıyla simetri) {lean="none: math3-lean proves this for a configuration space that is an open set of a vector space, not yet for every manifold"}
$X(q, t)$, $Q$ üzerinde bir vektör alanı ve $f(q, t)$ bir fonksiyon olsun; ikisi de pürüzsüz olsun. Bir haritadaki her pürüzsüz $q(t)$ eğrisi için şunun geçerli olduğunu varsayalım:
$$ \sum_i \Bigl( \frac{\partial L}{\partial q^i}X^i + \frac{\partial L}{\partial v^i}\frac{d}{dt}X^i(q, t) \Bigr) = \frac{d}{dt}f(q, t) . $$ {#eq:symn-quasi}
O zaman $\sum_i \frac{\partial L}{\partial v^i}X^i - f$ her hareket boyunca sabittir.
:::

@eq:symn-quasi eşitliğinin sol tarafı, eğri $X$ yönünde hareket ettiğinde $L$'nin eğri boyunca birinci mertebeden değişimidir. $f = 0$ ve $t$ içermeyen bir $X$ için bu, @thm:symn-noether teoreminin birinci kısmıdır. Önermeyi @exr:symn-noether alıştırmasında ispatlayacaksınız.

::: proposition prop:symn-boost (Düzgün hareket dönüşümleri kütle merkezinin hareketini verir)
$U$, bütün noktalar aynı vektör kadar kaydırıldığında değişmemek üzere, $L = \frac12\sum_i m_i\lvert\mathbf{v}_i\rvert^2 - U(\mathbf{x})$ olsun. $m = \sum_i m_i$ olsun. $\mathbf{u} \in \mathbb{R}^3$ için $h_s(\mathbf{x}_i) = \mathbf{x}_i + st\mathbf{u}$ olsun. Her eğri boyunca $h_s$, $L$'yi
$$ \frac{d}{dt}\Bigl( s\,m\mathbf{X} \cdot \mathbf{u} + \tfrac12s^2m\lvert\mathbf{u}\rvert^2t \Bigr) , $$ {#eq:symn-boost}
kadar değiştirir ve her hareket boyunca, $\mathbf{K} = m\mathbf{X} - t\mathbf{P}$ olmak üzere, $\mathbf{K} \cdot \mathbf{u}$ sabittir.
:::

::: lean prop:symn-boost
:::

İspat @exr:symn-boost alıştırmasıdır. $\mathbf{K}$'nin formülünde $t$ vardır. Demek ki $\mathbf{K}$, $TQ \times \mathbb{R}$ üzerinde bir fonksiyondur, $TQ$ üzerindeki $Z$ alanının bir ilk integrali değildir.

| Simetri | İntegral | Gereken |
| --- | --- | --- |
| uzay kaydırmaları | $\mathbf{P}$ | $U$ kaydırmalar altında değişmez |
| dönmeler | $\mathbf{M}$ | $U$ orijin etrafındaki dönmeler altında değişmez |
| zaman kaydırması | $E$ | $L$, $t$'ye bağlı değildir |
| düzgün hareket dönüşümleri, $df/dt$ farkıyla | $m\mathbf{X} - t\mathbf{P}$ | $U$ kaydırmalar altında değişmez |

::: check chk:symn-time
1. $L = \frac12mv^2 - U(q)$ için $\hat{L}$'yi hesaplayın ve $\partial\hat{L}/\partial u = -E$'yi kontrol edin.
2. Bir boncuk, bir motorun düşey çapı etrafında sabit bir açısal hızla döndürdüğü bir halka üzerinde hareket ediyor. Enerji fonksiyonu sabit midir? $T + U$ mudur?
3. Bir doğru üzerindeki serbest bir nokta için, $x = x_0 + v_0t$ boyunca $K = mx - tp$ yazın. Değeri nedir?
:::
