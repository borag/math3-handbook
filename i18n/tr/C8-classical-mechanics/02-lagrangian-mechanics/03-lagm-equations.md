---
title: "Lagrange denklemleri"
source: content/C8-classical-mechanics/02-lagrangian-mechanics/03-lagm-equations.md
source_hash: "055dbae7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

D'Alembert ilkesi $n$ koordinat için $n$ denklem verir. Bu biçimde her birinde bütün noktaların ivmeleri gerekir. Lagrange, kinetik ve potansiyel enerjinin yettiğini buldu [@lagrange1788].

## İlkeden denklemlere

Bilinen kuvvetlerin bir potansiyeli olsun: gradyan $\mathbf{x}$'e göre olmak üzere $\mathbf{F} = -\nabla U(\mathbf{x}, t)$. $\mathbf{x} = \mathbf{X}(q, t)$ olsun; burada sabit tutulan her $t$ için $\mathbf{X}(\cdot, t)$ dönüşümü, $Q_t$'nin bir haritasının tersidir. Hareket etmeyen bir kısıt için $\mathbf{X}$, $t$'ye bağlı değildir. Bir $q(t)$ hareketinin hız vektörü $\mathbf{x}' = \mathbf{V}(q, q', t)$'dir; burada
$$ \mathbf{V}(q, v, t) = \sum_{i=1}^n v^i \frac{\partial\mathbf{X}}{\partial q^i}(q, t) + \frac{\partial\mathbf{X}}{\partial t}(q, t) . $$ {#eq:lagm-velocity}
Demek ki kinetik enerji bir $T(q, v, t) = \frac12\mathbf{V} \cdot m\mathbf{V}$ fonksiyonu, potansiyel enerji de bir $U(q, t) = U(\mathbf{X}(q, t), t)$ fonksiyonu olur. Burada $q$ ve $v$, $2n$ tane bağımsız değişkendir.

::: proposition prop:lagm-lagrange-equations (Lagrange denklemleri)
$L(q, v, t) = T(q, v, t) - U(q, t)$ olsun. Her pürüzsüz $q(t)$ eğrisi ve $\mathbf{x}(t) = \mathbf{X}(q(t), t)$ için
$$ (m\mathbf{x}'' + \nabla U) \cdot \frac{\partial\mathbf{X}}{\partial q^i} = \frac{d}{dt}\frac{\partial L}{\partial v^i}(q, q', t) - \frac{\partial L}{\partial q^i}(q, q', t) , \qquad i = 1, \dots, n . $$ {#eq:lagm-identity}
Demek ki $\mathbf{x}(t)$, ancak ve ancak $q(t)$ şunu sağlıyorsa ideal kısıtlı bir harekettir:
$$ \frac{d}{dt}\frac{\partial L}{\partial v^i}(q, q', t) = \frac{\partial L}{\partial q^i}(q, q', t) , \qquad i = 1, \dots, n . $$ {#eq:lagm-lagrange}
:::

::: proof
Plan: iki özdeşlik, türevi $\mathbf{x}''$'den $T$'ye taşır.

@eq:lagm-velocity gereğince $\partial\mathbf{V}/\partial v^i = \partial\mathbf{X}/\partial q^i$'dir. Ayrıca eğri boyunca
$$ \frac{d}{dt}\frac{\partial\mathbf{X}}{\partial q^i} = \sum_j \frac{\partial^2\mathbf{X}}{\partial q^j \partial q^i}(q^j)' + \frac{\partial^2\mathbf{X}}{\partial t \, \partial q^i} = \frac{\partial\mathbf{V}}{\partial q^i}(q, q', t) . $$
Demek ki $\partial T/\partial v^i = m\mathbf{x}' \cdot \partial\mathbf{X}/\partial q^i$ ve $\partial T/\partial q^i = m\mathbf{x}' \cdot \partial\mathbf{V}/\partial q^i$'dir ve çarpım kuralı şunu verir:
$$ \frac{d}{dt}\frac{\partial T}{\partial v^i} = m\mathbf{x}'' \cdot \frac{\partial\mathbf{X}}{\partial q^i} + m\mathbf{x}' \cdot \frac{\partial\mathbf{V}}{\partial q^i} = m\mathbf{x}'' \cdot \frac{\partial\mathbf{X}}{\partial q^i} + \frac{\partial T}{\partial q^i} . $$
Zincir kuralı gereğince $\nabla U \cdot \partial\mathbf{X}/\partial q^i = \partial U/\partial q^i$'dir; ayrıca $\partial U/\partial v^i = 0$'dır. @eq:lagm-identity eşitliğini elde etmek için iki sonucu toplayın. Son ifade, @thm:lagm-dalembert teoreminin 3. maddesidir; hareketli bir kısıtta bu, sabit tutulan her anda uygulanır.
:::

::: lean prop:lagm-lagrange-equations
:::

@eq:lagm-lagrange denklemlerine **Lagrange denklemleri** (Lagrange's equations) denir. İçlerinde kısıt kuvveti ve ivme gerekmez. Potansiyeli olmayan başka $\mathbf{F}_1$ kuvvetleri etki ederse, aynı ispat sağ tarafa $\mathbf{F}_1 \cdot \partial\mathbf{X}/\partial q^i$'yi koyar.

Yöntemin dört adımı vardır. $q$ koordinatlarını seçin. Konumları, sonra hız vektörlerini, sonra $T$ ve $U$'yu hesaplayın. $L = T - U$ koyun. Her koordinat için bir denklem yazın.

## Dört sistem

::: example ex:lagm-pendulum (Sarkaç)
$\mathbf{X}(q) = \ell(\sin q, -\cos q)$'dan $\mathbf{x}' = \ell q'(\cos q, \sin q)$ elde ederiz. Demek ki
$$ L = \frac12 m\ell^2 v^2 + mg\ell\cos q , \qquad \frac{d}{dt}(m\ell^2 q') = -mg\ell\sin q , \qquad q'' = -\frac{g}{\ell}\sin q . $$
Bu, Bölüm 1'in denklemidir. Çubuktaki gerilme hiçbir yerde ortaya çıkmaz.
:::

::: example ex:lagm-double-pendulum (Çift sarkaç)
Kütlelerin ikisi de $m$, çubukların ikisi de $\ell$ olsun. @eq:lagm-pendulum-charts ile $\mathbf{x}_1' = \ell\theta_1'(\cos\theta_1, \sin\theta_1)$ ve $\mathbf{x}_2' = \mathbf{x}_1' + \ell\theta_2'(\cos\theta_2, \sin\theta_2)$'dir. İki birim vektör $\theta_1 - \theta_2$ açısı yapar, dolayısıyla
$$ \begin{aligned} T &= \tfrac12 m\lvert\mathbf{x}_1'\rvert^2 + \tfrac12 m\lvert\mathbf{x}_2'\rvert^2 = m\ell^2\bigl( \theta_1'^2 + \tfrac12\theta_2'^2 + \theta_1'\theta_2'\cos(\theta_1 - \theta_2) \bigr) , \\ U &= -mg\ell(2\cos\theta_1 + \cos\theta_2) . \end{aligned} $$
$L$'yi $m\ell^2$'ye böleriz; bu, denklemleri değiştirmez. Zaman birimini de $g/\ell = 1$ olacak biçimde seçeriz:
$$ L = \theta_1'^2 + \tfrac12\theta_2'^2 + \theta_1'\theta_2'\cos(\theta_1 - \theta_2) + 2\cos\theta_1 + \cos\theta_2 . $$ {#eq:lagm-double-l}
$\Delta = \theta_1 - \theta_2$ olsun. $\theta_1$ için
$$ \frac{d}{dt}\bigl( 2\theta_1' + \theta_2'\cos\Delta \bigr) = 2\theta_1'' + \theta_2''\cos\Delta - \theta_2'(\theta_1' - \theta_2')\sin\Delta , \qquad \frac{\partial L}{\partial\theta_1} = -\theta_1'\theta_2'\sin\Delta - 2\sin\theta_1 . $$
$\theta_1'\theta_2'\sin\Delta$ çarpımları birbirini götürür. $\theta_2$'nin denklemi benzerdir ve birlikte
$$ \begin{aligned} 2\theta_1'' + \cos\Delta \, \theta_2'' &= -\sin\Delta \, \theta_2'^2 - 2\sin\theta_1 , \\ \cos\Delta \, \theta_1'' + \theta_2'' &= \sin\Delta \, \theta_1'^2 - \sin\theta_2 . \end{aligned} $$ {#eq:lagm-double-equations}
Küçük açılar için bunlar $2\theta_1'' + \theta_2'' = -2\theta_1$ ve $\theta_1'' + \theta_2'' = -\theta_2$ doğrusal denklemleridir. $\theta_2 = \mp\sqrt2\,\theta_1$ ile, frekansları $\sqrt{2 \pm \sqrt2}$, yani $1.847759$ ve $0.765367$ olan çözümleri vardır. Bölüm 4 böyle frekansları her denge noktası için bulur.
:::

::: example ex:lagm-spherical-pendulum (Küresel sarkaç)
@eq:lagm-pendulum-charts içindeki $\theta, \varphi$ koordinatlarında $\partial\mathbf{X}/\partial\theta$ ve $\partial\mathbf{X}/\partial\varphi$ vektörleri ortogonaldir ve uzunlukları $\ell$ ve $\ell\sin\theta$'dır. Demek ki
$$ L = \tfrac12 m\ell^2\bigl( \theta'^2 + \sin^2\theta \, \varphi'^2 \bigr) + mg\ell\cos\theta , $$ {#eq:lagm-spherical-l}
ve Lagrange denklemleri şunlardır:
$$ \theta'' = \sin\theta\cos\theta \, \varphi'^2 - \frac{g}{\ell}\sin\theta , \qquad \frac{d}{dt}\bigl( m\ell^2\sin^2\theta \, \varphi' \bigr) = 0 . $$ {#eq:lagm-spherical}
$\varphi$ açısı $L$'de geçmez, dolayısıyla $m\ell^2\sin^2\theta \, \varphi'$ büyüklüğü sabittir. Bu, düşey eksene göre açısal momentumdur. Bölüm 5, $L$'nin her simetrisinin böyle bir sabit verdiğini gösterir.
:::

::: example ex:lagm-hoop-equation (Dönen halkadaki boncuk)
Bir boncuk, yarıçapı $R$ olan sürtünmesiz bir halka üzerinde kayıyor ve bir motor halkayı düşey çapının etrafında sabit $\Omega$ açısal hızıyla döndürüyor. En alçak noktadan ölçülen $q$ açısıyla
$$ \mathbf{X}(q, t) = R(\sin q\cos\Omega t, \sin q\sin\Omega t, -\cos q) . $$
Bu kısıt hareket eder. Hız vektörünün halka boyunca $Rq'$ bileşeni ve ona dik $R\Omega\sin q$ bileşeni vardır, dolayısıyla
$$ L = \tfrac12 mR^2\bigl( v^2 + \Omega^2\sin^2 q \bigr) + mgR\cos q , \qquad q'' = \Omega^2\sin q\cos q - \frac{g}{R}\sin q . $$ {#eq:lagm-hoop}
$\Omega = 0$ için bu bir sarkaçtır. @sec:lagm-rotating hızlı bir halkanın sahip olduğu yeni denge noktalarını bulur.
:::

::: check chk:lagm-equations
1. Kütlesi $m$ olan bir nokta düzlemde $U = U(r)$ ile hareket ediyor. $L$'yi $(r, \theta)$ kutupsal koordinatlarında yazın ve Lagrange denklemlerini bulun.
2. @ex:lagm-double-pendulum örneğinde, @eq:lagm-double-equations içindeki $\theta_2$ denklemini kontrol edin.
3. @ex:lagm-spherical-pendulum örneğinde top $\varphi' = 0$ ve $\theta \ne 0$ ile başlıyor. Hangi hareket ortaya çıkar?
:::
