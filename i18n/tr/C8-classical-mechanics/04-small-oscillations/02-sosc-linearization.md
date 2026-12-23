---
title: "Doğrusallaştırma"
source: content/C8-classical-mechanics/04-small-oscillations/02-sosc-linearization.md
source_hash: "ce2c55a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir minimumun yakınında bir potansiyel parabole benzer. Yalnızca bu parabolü tutarsak denklemler doğrusal olur. Bu kısım bu adımı kesinleştirir ve neyin yitirildiğini söyler.

## Kuadratik kısımlar

$p$, doğal $L = T - U$ sisteminin bir denge noktası olsun. $q(p) = 0$ olan bir harita alın. $U$'nun birinci türevleri $0$'da sıfırdır, dolayısıyla Taylor polinomu bir sabit ve bir kuadratik formla başlar.

::: definition def:sosc-quadratic-parts (Kuadratik kısımlar)
$T_0$ ve $U_0$, elemanları şunlar olan simetrik matrisler olsun:
$$ (T_0)_{ij} = g_{ij}(0) , \qquad (U_0)_{ij} = \frac{\partial^2 U}{\partial q^i\partial q^j}(0) . $$
Kinetik ve potansiyel enerjinin $p$'deki kuadratik kısımları şunlardır:
$$ T_2(v) = \tfrac12\, v \cdot T_0v , \qquad U_2(q) = \tfrac12\, q \cdot U_0q . $$ {#eq:sosc-quadratic}
$L_2(q, v) = T_2(v) - U_2(q)$ fonksiyonu, $p$'deki doğrusallaştırılmış Lagranjiyendir.
:::

::: lean def:sosc-quadratic-parts
:::

Burada $q$ ve $v$, $n$ sayıdan oluşan sütunlardır. $T_0$ matrisi her zaman pozitif tanımlıdır. $U_0$ matrisi ise yalnızca simetriktir.

$\tilde{q} = \chi(q)$, $\chi(0) = 0$ olan başka bir harita olsun ve $J = D\chi(0)$ olsun. O zaman
$$ T_0 = J^{\mathsf T}\tilde{T}_0J , \qquad U_0 = J^{\mathsf T}\tilde{U}_0J . $$ {#eq:sosc-congruence}
$p$'de $\tilde{v} = Jv$ olduğundan birinci kural geçerlidir. İkincisi için $U(q) = \tilde{U}(\chi(q))$'nun iki kez türevini alın. $\chi$'nin ikinci türevlerini içeren terimlerde bir $\partial\tilde{U}/\partial\tilde{q}^i$ çarpanı vardır ve bu, $p$'de $0$'dır.

## Doğrusal denklemler

::: proposition prop:sosc-linearized (Doğrusallaştırılmış sistem)
$Z$ alanının $(p, 0)$'daki doğrusallaştırması şu doğrusal sistemdir:
$$ q' = v , \qquad T_0v' = -U_0q . $$ {#eq:sosc-first-order}
Çözümleri, $L_2$ Lagranjiyeninin hareketleridir, yani şu denklemin çözümleridir:
$$ T_0q'' + U_0q = 0 . $$ {#eq:sosc-linear}
:::

::: proof
@eq:lagm-natural-equations gereğince alan, $G(q)a = -\nabla U(q) - b(q, v)$ olmak üzere $Z(q, v) = (v, a(q, v))$'dir. Burada $G = (g_{ij})$'dir, $\nabla U$ kısmi türevlerin sütunudur ve $b$'nin her elemanı $b_{jk}(q)v^jv^k$ terimlerinin bir toplamıdır. $b$, $v$'ye göre kuadratik olduğundan $(0, 0)$'daki türevi $0$'dır. $G(q)a = -\nabla U(q) - b$'nin, $a = 0$ olan $(0, 0)$'da türevini alın. O zaman $a$'nın $(\delta q, \delta v)$ yönündeki türevi, $G(0)\,\delta a = -U_0\,\delta q$'nun $\delta a$ çözümüdür. $G(0) = T_0$ olduğundan bu, @eq:sosc-first-order sistemidir. $L_2$'nin Lagrange denklemleri $\frac{d}{dt}(T_0q') = -U_0q$'dur; bu, @eq:sosc-linear denklemidir.
:::

::: lean prop:sosc-linearized
:::

Demek ki hareket denklemlerini doğrusallaştırabilir ya da $L$'nin kuadratik kısmını tutabiliriz. İkinci yol daha kısadır, çünkü hiçbir hareket denklemi gerektirmez.

::: example ex:sosc-hoop-frequency (Dönen halkadaki boncuk)
@prop:lagm-hoop gereğince, yarıçapı $R$ olan bir halkadaki boncuğun, $\Omega^2 > g/R$ olduğunda, $\cos q_* = g/(R\Omega^2)$ olan bir $q_*$ denge noktası vardır. Denklemi, $V(q) = -mgR\cos q - \frac12mR^2\Omega^2\sin^2 q$ ile $L = \frac12mR^2v^2 - V(q)$'nun denklemidir. Demek ki $T_0 = mR^2$ ve $U_0 = V''(q_*) = mgR\cos q_* - mR^2\Omega^2\cos 2q_*$'dır. Bunda $g/R = \Omega^2\cos q_*$ ve $\cos 2q_* = 2\cos^2 q_* - 1$ koyun. Sonuç $U_0 = mR^2\Omega^2\sin^2 q_*$'dır. Doğrusal denklem, $x = q - q_*$ için, $x'' = -\Omega^2\sin^2 q_*\,x$'tir; frekansı, @prop:lagm-hoop önermesindeki $\Omega\sin q_*$'dır.
:::

## Doğrusal denklemlerin karar verdikleri

$U_0$ pozitif tanımlı olsun. Kısım 4.3'te, o zaman @eq:sosc-linear denkleminin bütün çözümlerinin salınımların toplamları olduğunu göreceğiz. $n = 1$ için doğrusallaştırılmış sistem bir [[center-equilibrium|merkez]]dir; daha büyük $n$ için ise @eq:sosc-first-order sisteminin bütün özdeğerleri, $\nu > 0$ olmak üzere, $\pm i\nu$ biçimindedir. Doğrusal olmayan küçük terimler, yine de uzun bir süre boyunca hareketi uzağa itebilir.

Genel sistemler için bu gerçekten olur. @prop:lzn-center-fails, doğrusallaştırması aynı merkez olan ve çözümleri sarmal çizerek uzaklaşan sistemler verir. Demek ki doğrusallaştırma kararlılığı ispatlamaz. Mekanikte ispat enerjiden gelir: $U_0$ pozitif tanımlıysa $U$'nun kesin bir minimumu vardır ve @thm:sosc-lagrange-dirichlet doğrusal olmayan sistemin kendisine uygulanır.

Yaklaşım ne kadar iyidir? $q = \varepsilon x$ koyun. $(x, x')$ için denklemler $x$, $x'$ ve $\varepsilon$'a göre pürüzsüzdür ve $\varepsilon = 0$'da doğrusal denklemlerdir. Demek ki sabit tutulan sınırlı bir zaman aralığında, $\varepsilon$ küçük olduğunda $x$, @eq:sosc-linear denkleminin aynı başlangıçlı çözümüne yakındır (@thm:dep-continuous). Uzun aralıklarda bu bozulabilir: sarkacın periyodu genlikle büyür, dolayısıyla birçok salınımdan sonra iki hareketin adımları uyuşmaz.

::: pitfall pit:sosc-flat (Tekil bir $U_0$ matrisi)
$U_0$ pozitif tanımlı değilse, kuadratik kısım genel olarak kararlılığa karar vermez. $\mathbb{R}$ üzerinde $T = \frac12v^2$ ile $q^4$ ve $-q^4$ potansiyellerinin ikisi için de $0$'da $U_0 = 0$'dır ve doğrusal denklem aynıdır: $q'' = 0$. Birincinin kesin bir minimumu vardır, dolayısıyla $0$ kararlıdır. İkincisi için $q'' = 4q^3$'tür ve herhangi bir $q > 0$'da durgun hâlden başlayan bir hareket uzaklaşır.
:::

::: check chk:sosc-linearization
1. @exr:lagm-parabola alıştırmasındaki $y = kx^2$ teli üzerinde, kütlesi $m$ olan bir nokta için, $x = 0$'da, $x$ koordinatıyla $T_0$'ı ve $U_0$'ı bulun. Sonra frekansı bulun.
2. Koordinat olarak aynı telin yay uzunluğunu kullanın. Neden hiç hesap yapmadan aynı frekansı elde edersiniz?
3. Bir sistemin doğrusallaştırılmış Lagranjiyeni $L_2 = \frac12v^2$'dir. Denge noktasının kararlılığı hakkında ne biliyorsunuz?
:::
