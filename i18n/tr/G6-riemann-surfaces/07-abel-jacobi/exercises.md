---
title: "Alıştırmalar"
source: content/G6-riemann-surfaces/07-abel-jacobi/exercises.md
source_hash: "78b57683"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ajac-torus-matrix {level=1}
1. $\operatorname{Im}(\omega_2/\omega_1) > 0$ olmak üzere $\Lambda = \mathbb{Z}\omega_1 + \mathbb{Z}\omega_2$ olsun. $\mathbb{C}/\Lambda$'nın bir kanonik homoloji tabanını, normalleştirilmiş diferansiyelini ve periyot matrisini bulun.
2. $a, b$, $\mathbb{C}/(\mathbb{Z} + i\mathbb{Z})$ kare simidinin kanonik tabanı olsun. $a' = a + b$, $b' = b$ tabanı için periyot matrisini bulun.
:::

::: exercise exr:ajac-torus-intersection {level=1}
$a, b$ kare simidin kanonik tabanı olsun.

1. $(pa + qb) \cdot (ra + sb) = ps - qr$ olduğunu gösterin.
2. $(3a + 5b) \cdot d = 1$ olan bir $d$ sınıfı bulun.
3. $pa + qb$'nin ancak ve ancak $\gcd(p, q) = 1$ ise $H_1(X, \mathbb{Z})$'nin bir tabanının elemanı olduğunu gösterin.
:::

::: exercise exr:ajac-sphere {level=1}
1. $\operatorname{Jac} \mathbb{P}^1$'i ve $\mathbb{P}^1$'in Abel-Jacobi dönüşümünü bulun.
2. $D = 2 \cdot [0] + [1] - 3 \cdot [i]$ için @thm:ajac-abel teoremindeki fonksiyonu yazın.
3. @thm:ajac-embedding teoreminin ispatının hangi adımı $\mathbb{P}^1$ için geçersizdir?
:::

::: exercise exr:ajac-bilinear-check {level=1}
$\mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$ üzerinde $p, q, r, s$ sabitleriyle $\theta = p \, dz + q \, d\bar z$ ve $\eta = r \, dz + s \, d\bar z$ olsun. @eq:ajac-bilinear eşitliğinin iki tarafını hesaplayın.
:::

::: exercise exr:ajac-symmetric {level=2}
$\mathcal{A}$ ve $\mathcal{B}$, $\Omega(X)$'in herhangi bir tabanının periyot matrisleri olsun.

1. $\mathcal{A}^{\mathsf T} \mathcal{B}$'nin simetrik olduğunu gösterin. $\mathcal{B} \mathcal{A}^{-1}$'in simetrik olduğunu çıkarın.
2. $a'_k = b_k$, $b'_k = -a_k$'nin bir kanonik homoloji tabanı olduğunu ve periyot matrisinin $-Z^{-1}$ olduğunu gösterin.
:::

::: exercise exr:ajac-torus-inverse {level=2}
$X$'in cinsi $1$ olsun, $\psi \colon \mathbb{C}/\Lambda \to X$, $\psi(0) = p_0$ olan biholomorf bir dönüşüm olsun ve $\omega$, $\psi^* \omega = dz$ olan diferansiyel olsun.

1. $\Lambda$'nın $\omega$'nın periyot kafesi olduğunu ve Abel-Jacobi dönüşümünün $\psi^{-1}$ olduğunu gösterin.
2. Kökleri birbirinden farklı olan $y^2 = 4x^3 - ax - b$ üzerinde, $p_0 = \infty$ ile, $p, q, r$ bir $y = mx + c$ doğrusunun, katlılıklarıyla tekrarlanan noktaları olsun. $A(p) + A(q) + A(r) = 0$ olduğunu gösterin.
:::

::: exercise exr:ajac-sym-sphere {level=2}
1. $\{ (a : b), (c : d) \} \mapsto (ac : ad + bc : bd)$'nin biholomorf bir $\operatorname{Sym}^2 \mathbb{P}^1 \to \mathbb{P}^2$ dönüşümü olduğunu gösterin.
2. Köşegenin görüntüsü $\mathbb{P}^2$'deki hangi eğridir? Verilen bir noktayı içeren ikililerin görüntüsü hangi kümedir?
:::

::: exercise exr:ajac-theta-heat {level=2}
1. Her $z \in \mathbb{C}$ için $\theta(z, \tau)$'nun üst yarı düzlem üzerinde $\tau$'ya göre holomorf olduğunu gösterin.
2. $4 \pi i \, \partial \theta/\partial \tau = \partial^2 \theta/\partial z^2$ olduğunu gösterin.
:::

::: exercise exr:ajac-involution {level=2}
$h$'nin derecesi $2g + 2$ ve kökleri birbirinden farklı olsun, $g \geq 1$. $X$, $\infty$'un üzerindeki iki noktası $\infty_1, \infty_2$ ve involüsyonu $\sigma(x, y) = (x, -y)$ olan kompakt $y^2 = h(x)$ yüzeyi olsun.

1. $A(p) + A(\sigma(p))$'nin bütün $p \in X$ için aynı olduğunu gösterin.
2. Başlangıç noktası olarak bir dallanma noktası alın. $A$'nın $2g + 2$ dallanma noktasını, $2x = 0$ olan farklı $x$ noktalarına gönderdiğini ve bu noktaların toplamının $0$ olduğunu gösterin.
:::

::: exercise exr:ajac-fibres {level=2}
$X$, $h$'nin derecesinin $5$ ve köklerinin birbirinden farklı olduğu kompakt $y^2 = h(x)$ yüzeyi ve $p_0 = \infty$ olsun.

1. $A_2(p + q) = 0$'ın ancak ve ancak $q = \sigma(p)$ ise doğru olduğunu gösterin.
2. $\operatorname{Jac} X$'teki her $x \neq 0$'ın yalnız bir $D \in \operatorname{Sym}^2 X$ için $A_2(D)$ olduğunu gösterin. $x$'in böleni $p + q$ ise $-x$'in bölenini bulun.
:::

::: exercise exr:ajac-cut-open {level=3}
$X$'in bir kanonik homoloji tabanının $a_1, \dots, b_g$ kapalı eğrilerinden oluştuğunu varsayın. Ayrıca $4g$ kenarlı bir konveks $P$ çokgeni ve $P$'nin bir komşuluğundan $X$'e, şu özellikleri olan pürüzsüz bir $\kappa$ dönüşümü bulunduğunu varsayın. $P$'nin içi, difeomorf olarak ve yönüyle birlikte, eğrilerin tümleyeni üzerine gider. Saat yönünün tersine okunan kenarlar $a_1, b_1, a_1^{-1}, b_1^{-1}, \dots, b_g^{-1}$ eğrilerine gider. $\theta$ ve $\eta$, $X$ üzerinde kapalı formlar olsun.

1. $P$ üzerinde $\kappa^* \theta = dF$ ve $\int_X \theta \wedge \eta = \int_{\partial P} F \, \kappa^* \eta$ olduğunu gösterin.
2. $a_i, b_i, a_i^{-1}, b_i^{-1}$ dört kenarı üzerindeki integrali hesaplayın ve @eq:ajac-bilinear eşitliğini çıkarın.
:::

::: exercise exr:ajac-reciprocity {level=3}
@exr:ajac-cut-open alıştırmasındaki durumu ve $\Omega(X)$'in $\omega_1, \dots, \omega_g$ normalleştirilmiş tabanını alın. Aşağıdaki bütün noktalar ve yollar $P$'nin içinin görüntüsündedir.

1. $p \neq q$ olsun. $p$ ve $q$'da rezidüleri $1$ ve $-1$ olan basit kutupları olan, başka kutbu olmayan ve her $a_i$ eğrisi boyunca integrali $0$ olan yalnız bir üçüncü tür $\theta_{pq}$ diferansiyelinin bulunduğunu gösterin.
2. $\int_{b_i} \theta_{pq} = 2 \pi i \int_q^p \omega_i$ karşılıklılık formülünü gösterin.
3. $p_k \neq q_k$ ve $A(D) = 0$ ile $D = \sum_k (p_k - q_k)$ olsun. $\sum_k \theta_{p_k q_k}$'yi holomorf bir diferansiyelle, bütün periyotları $2 \pi i \mathbb{Z}$'de olacak biçimde düzeltin. @thm:ajac-abel teoremindeki yeterliği çıkarın.
:::

::: exercise exr:ajac-necessity {level=3}
Bu, @thm:ajac-abel teoremindeki gerekliğin ikinci bir ispatıdır. $f$, $\operatorname{div} f = \sum_k (p_k - q_k)$ olan sabit olmayan bir meromorf fonksiyon, $\gamma_k$'ler $q_k$'den $p_k$'ye yollar ve $\psi$, @lem:ajac-weak-solution içindeki, bu yollar için olan fonksiyonların çarpımı olsun.

1. $u = f/\psi$'nin sıfırı olmayan pürüzsüz bir fonksiyona genişlediğini ve $du/u$'nun, bütün periyotları $2 \pi i \mathbb{Z}$'de olan kapalı bir form olduğunu gösterin.
2. $\omega \in \Omega(X)$ için $\int_X \frac{du}{u} \wedge \omega = - 2 \pi i \sum_k \int_{\gamma_k} \omega$ olduğunu gösterin.
3. $\int_X \frac{du}{u} \wedge \omega = 2 \pi i \int_c \omega$ eşitliğini bütün $\omega \in \Omega(X)$ için sağlayan bir $c \in H_1(X, \mathbb{Z})$ sınıfının bulunduğunu gösterin. Sonuca varın.
:::

::: exercise exr:ajac-inversion-two {level=3}
$X$, @exr:ajac-fibres alıştırmasındaki yüzey ve $H = A_2(\operatorname{Sym}^2 X)$ olsun. $H = \operatorname{Jac} X$ olduğunu Riemann-Roch teoremi olmadan ispatlayın.

1. $H$'nin boş olmayan bir açık küme içerdiğini ve $-H = H$ olduğunu gösterin.
2. $p_1, \dots, p_4$, $x$'in farklı sonlu değerler aldığı noktalar olsun. $A(p_1) + \dots + A(p_4) \in H$ olduğunu göstermek için, $u$ bir polinom olmak üzere, bir $y - u(x)$ fonksiyonu kullanın.
3. $H$'nin bir alt grup olduğunu gösterin ve sonuca varın.
:::

::: exercise exr:ajac-jacobi {level=4 source=jacobi1835}
$X$, $h$'nin derecesinin $5$ ve köklerinin birbirinden farklı olduğu, $\omega_1 = dx/y$ ve $\omega_2 = x \, dx/y$ ile, kompakt $y^2 = h(x)$ yüzeyi olsun.

1. $v_1, v_2, v_3 \in \mathbb{C}$, $\mathbb{Q}$ üzerinde doğrusal bağımsız olsun. $\mathbb{C}$ üzerinde, periyotları $v_1, v_2, v_3$ olan bir meromorf fonksiyonun sabit olduğunu gösterin.
2. $y^2 = x^5 - 1$ üzerinde $dx/y$'nin periyotlarının $\mathbb{C}$'de yoğun olduğunu gösterin.
3. $U \subset \mathbb{C}^2$, $p_0 = \infty$ ile, $\operatorname{Jac} X$'teki sınıfı $A(X)$'te olmayan noktaların kümesi olsun. $(u, v) \in U$ için $p_1 + p_2$, $A(p_1) + A(p_2) = (u, v) \bmod \Lambda$ olan bölen olsun. $x(p_1) + x(p_2)$ ve $x(p_1) \, x(p_2)$'nin $U$ üzerinde, $\Lambda$ altında değişmez olan holomorf fonksiyonlar olduğunu gösterin.
:::

::: exercise exr:ajac-riemann-zeros {level=4 source=mumford1983}
@exr:ajac-cut-open alıştırmasındaki durumu, $g \geq 1$ ve normalleştirilmiş tabanla, alın. $P$ üzerinde $\kappa^* \omega_j = dF_j$ ve $F = (F_1, \dots, F_g)$ olsun. $e \in \mathbb{C}^g$ için $P$ üzerinde $\Theta(w) = \theta(F(w) - e, Z)$ olsun ve $\Theta$'nın $\partial P$ üzerinde sıfırı olmadığını varsayın.

1. $\Theta$'nın ve $d\Theta/\Theta$'nın değerlerini, $\partial P$'nin $\kappa$'nın aynı noktaya gönderdiği iki noktasında karşılaştırın.
2. $\Theta$'nın $P$'de, katlılıklarıyla sayıldığında, tam olarak $g$ sıfırı olduğunu gösterin.
3. $w_1, \dots, w_g$ sıfırlar olsun. $\kappa_0 \in \mathbb{C}^g$, $e$'ye bağlı olmamak üzere, $\sum_k F(w_k) = e + \kappa_0 \bmod \Lambda$ olduğunu gösterin.
:::

::: exercise exr:ajac-compute {level=2 compute=true}
$X$, kökleri $-1, -i, 0, i, 1$ sırasında alınan $y^2 = x^5 - x$ yüzeyi olsun.

1. $Z$'yi `periodmatrix` paketiyle hesaplayın, simetrik olduğunu ve $\operatorname{Im} Z$'nin pozitif tanımlı olduğunu kontrol edin ve elemanların tam değerlerini tahmin edin.
2. $n = 8, 16, 24, 32$ için hata, düğümlerin $n$ sayısına nasıl bağlıdır?
3. $p, q \in \{0, 1\}^2$ olan $16$ tane $z = \frac{1}{2}(p + Zq)$ noktasında $\theta(z, Z)$'yi hesaplayın. Değerlerin kaçı $0$'dır?
:::

::: exercise exr:ajac-lean {level=2 lean=true}
@ex:ajac-cubic örneğinde $x = \wp(z)$ ve $y = \wp'(z)$ koordinatları kübiğin denklemini sağlar. Bunu Lean'de `PeriodPair.deriv_weierstrassP` ve `PeriodPair.derivWeierstrassP_sq` ile ispatlayın.

```lean
import Mathlib.Analysis.SpecialFunctions.Elliptic.Weierstrass

example (L : PeriodPair) (z : ℂ) (hz : z ∉ L.lattice) :
    deriv L.weierstrassP z ^ 2 =
      4 * L.weierstrassP z ^ 3 - L.g₂ * L.weierstrassP z - L.g₃ := by
  sorry
```
:::
