---
title: "Doğrusal olmayan bir özdeğer problemi"
source: content/N11-elliptic-equations/08-eigenvalue-problems/07-eei-ground-state.md
source_hash: "5655824f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Başka bir küre üzerinde bir minimum

Birinci özfonksiyon, $\lVert v \rVert_{L^2} = 1$ olan fonksiyonlar arasında $\lVert \nabla v \rVert^2$'yi en küçük yapar. Bunun yerine $L^p$ normunu sabit tutarsak ne elde ederiz? Denklem doğrusal olmaktan çıkar ve ışığı odaklayan bir ortamdaki duran dalgaları betimler. Şunun pozitif çözümlerini arıyoruz:
$$ -\Delta u = |u|^{p-2} u \ \text{\ şurada: } U , \qquad u = 0 \ \text{\ şunun üzerinde: } \partial U . $$ {#eq:eei-power}

$n \ge 3$ için $2^* = \frac{2n}{n-2}$, @def:esm-sobolev-exponent tanımının $p = 2$ için Sobolev üssü olsun. $n \le 2$ için $2^* = \infty$ yazarız. $w \in H_0^1(U)$'nun *enerjisi* şudur:
$$ J(w) = \frac12 \int_U |\nabla w|^2 \, dx - \frac1p \int_U |w|^p \, dx . $$ {#eq:eei-energy}

::: theorem thm:eei-ground-state (En küçük enerjili bir pozitif çözüm)
$U$ sınırlı ve bağlantılı, sınırı $C^\infty$ sınıfından olsun ve $2 < p < 2^*$ olsun.

1. $m = \min \{ \lVert \nabla v \rVert^2 : v \in H_0^1(U), \, \lVert v \rVert_{L^p} = 1 \}$ sayısı pozitiftir ve ona bir $v \ge 0$ için ulaşılır.
2. $u = m^{1/(p-2)} v$ fonksiyonu @eq:eei-power probleminin bir çözümüdür. Bütün $\gamma \in (0, 1)$ için $C^{2,\gamma}(\bar U)$'dadır, $U$'da pozitiftir ve $u \in C^\infty(U)$'dur.
3. @eq:eei-power probleminin $H_0^1(U)$'daki her $w \ne 0$ zayıf çözümü için $J(w) \ge J(u) = \big( \frac12 - \frac1p \big) m^{p/(p-2)}$'dir.
:::

$0$ olmayan bütün çözümler arasında en küçük enerjili bir çözüm, bir **temel durum çözümü**dür (ground state solution).

::: proof
*Madde 1.* $v_j$, $m$ infimum olmak üzere, $\lVert v_j \rVert_{L^p} = 1$ ve $\lVert \nabla v_j \rVert^2 \to m$ olan bir dizi olsun. $H_0^1(U)$'da sınırlıdır. Bir alt dizi, bir $v$'ye $H_0^1(U)$'da zayıf, $p < 2^*$ olduğundan @thm:esm-rellich-kondrachov gereğince $L^p(U)$'da kuvvetli yakınsar. Demek ki $\lVert v \rVert_{L^p} = 1$ ve $\lVert \nabla v \rVert^2 \le m$'dir. Bu yüzden $v$ minimuma ulaşır ve $v \ne 0$ olduğundan $m > 0$'dır. $|v|$ fonksiyonunun normları @lem:esb-truncation gereğince aynıdır. Demek ki $v \ge 0$ olsun.

*Denklem.* $\psi \in H_0^1(U)$ olsun. $s \mapsto \lVert \nabla (v + s\psi) \rVert^2 \, \lVert v + s\psi \rVert_{L^p}^{-2}$ fonksiyonunun $s = 0$'da bir minimumu vardır. $\int |v + s\psi|^p$'nin $0$'daki türevi, baskın yakınsaklık gereğince, $p \int v^{p-1} \psi$'dir. Demek ki
$$ \int_U \nabla v \cdot \nabla \psi \, dx = m \int_U v^{p-1} \psi \, dx . $$
$\alpha = m^{1/(p-2)}$ ile $u = \alpha v$ koyun. O zaman $\alpha m = \alpha^{p-1}$'dir ve $u$, $-\Delta u = u^{p-1}$'in bir zayıf çözümüdür.

*Çözüm sınırlıdır.* $n \ge 3$ olsun. $q = 2^*$ için $u \in L^q(U)$ olduğunu biliyoruz. $q \ge 2^*$ ile $u \in L^q(U)$ olduğunu varsayın. O zaman $r = \frac{q}{p-1} > 1$ ile $u^{p-1} \in L^r(U)$'dur. @thm:ecz-solvability teoreminin 2. maddesi gereğince $u \in W^{2,r}(U)$'dur. $r > \frac n2$ ise @thm:esm-embedding gereğince $u$ sınırlıdır. $r < \frac n2$ ise $\frac{1}{q'} = \frac1r - \frac2n$ ile $u \in L^{q'}(U)$'dur. $x = \frac1q$ için bu, şu adımdır:
$$ x \mapsto (p - 1) x - \frac2n , \qquad \text{sabit noktası: } x_* = \frac{2}{n (p - 2)} . $$ {#eq:eei-ladder}
$x_*$'a uzaklık her adımda $p - 1 > 1$ ile çarpılır. İlk değer $\frac{1}{2^*} = \frac{n-2}{2n}$, tam da $p < 2^*$ olduğu için $x_*$'dan küçüktür. Demek ki değerler azalır ve sonlu sayıda adımdan sonra $r > \frac n2$ olur. $r = \frac n2$ ortaya çıkarsa bu adımdan önce $q$'yu biraz düşürün. $n \le 2$ için başlangıçta bütün $q < \infty$ için $u \in L^q(U)$'dur ve tek bir adım yeter.

*Çözüm pürüzsüzdür.* Artık $u^{p-1}$ sınırlıdır, dolayısıyla bütün $r < \infty$ için $u \in W^{2,r}(U)$'dur ve $u \in C^1(\bar U)$'dur. $s \mapsto s^{p-1}$ fonksiyonu $s \ge 0$ için $C^1$ sınıfındandır, dolayısıyla bütün $\gamma < 1$ için $u^{p-1} \in C^{0,\gamma}(\bar U)$'dur. @thm:esc-solvability gereğince $C^{2,\gamma}(\bar U)$'da bu sağ taraflı bir çözüm vardır. Bu aynı zamanda bir zayıf çözümdür ve yalnız bir tane vardır. Demek ki $u \in C^{2,\gamma}(\bar U)$'dur. $-\Delta u \ge 0$, $u \ge 0$ ve $u \ne 0$'dır. @cor:emx-positive gereğince $U$'da $u > 0$'dır. $\bar B \subset U$ olan bir $B$ yuvarında $u$'nun değerleri $\delta > 0$ olan bir $[\delta, M]$ aralığındadır. Orada $s^{p-1}$, $C^\infty(\mathbb{R})$'deki bir fonksiyonla aynıdır ve @prop:esc-semilinear gereğince $u \in C^\infty(B)$'dir.

*Madde 3.* $w \ne 0$ bir zayıf çözüm olsun. $w$ test fonksiyonu $\lVert \nabla w \rVert^2 = \lVert w \rVert_{L^p}^p$ verir, dolayısıyla $J(w) = \big( \frac12 - \frac1p \big) \lVert w \rVert_{L^p}^p$'dir. $m$'nin tanımı gereğince $m \lVert w \rVert_{L^p}^2 \le \lVert w \rVert_{L^p}^p$'dir, bu yüzden $\lVert w \rVert_{L^p}^{p-2} \ge m$'dir. $w = u$ için eşitlik vardır.
:::

::: example ex:eei-ladder (Kaç adım?)
$n = 3$ olsun; o zaman $2^* = 6$'dır ve ilk $q$, $6$'dır. $p = 4$ için $r = \frac63 = 2 > \frac32$ elde ederiz ve $u$ tek bir adımdan sonra sınırlıdır. $p = 5.5$ için $r = \frac{6}{4.5} = \frac43$ ve $\frac{1}{q'} = \frac34 - \frac23 = \frac1{12}$ elde ederiz. Demek ki $q$, $6$'dan $12$'ye gider ve sonraki $r = \frac{12}{4.5} = 2.67$ yeterince büyüktür. $p = 6$ için $\frac16$ noktası sabit noktadır ve merdiven hiçbir yere götürmez.
:::

::: example ex:eei-cubic (Bir aralık üzerindeki denklem)
$(0, 1)$ üzerinde $u(0) = u(1) = 0$ ve $u > 0$ ile $-u'' = u^3$ olsun. $u'$ ile çarpın: $\frac12 u'^2 + \frac14 u^4 = \frac14 M^4$; burada $M$, $x = \frac12$'deki en büyük değerdir. Demek ki
$$ \frac12 = \int_0^M \frac{\sqrt2 \; du}{\sqrt{M^4 - u^4}} = \frac{\sqrt2}{M} \int_0^1 \frac{ds}{\sqrt{1 - s^4}} , \qquad M = 2 \sqrt2 \cdot 1.311029 = 3.7081 . $$
Böyle yalnız bir $M$ vardır, dolayısıyla yalnız bir pozitif çözüm vardır. Doğrusal bir denklem için bir çözümün her katı bir çözümdür. Burada büyüklüğü denklem seçer.
:::

## Kritik üs

$p \ge 2^*$ için ne olur? Kompakt gömme yitirilir, onunla birlikte ispatın 1. maddesi de. Bu, yöntemin bir zayıflığı olabilirdi. Değildir.

::: theorem thm:eei-pohozaev (Pohozaev özdeşliği)
$U$ sınırlı, sınırı $C^\infty$ sınıfından olsun ve $p > 2$ olsun.

1. $u$, @eq:eei-power probleminin $\bar U$ üzerinde $C^2$ sınıfından bir çözümü olsun. O zaman
$$ \Big( \frac np - \frac{n-2}{2} \Big) \int_U |u|^p \, dx = \frac12 \int_{\partial U} (\partial_\nu u)^2 \; x \cdot \nu \, dS . $$ {#eq:eei-pohozaev}
2. $n \ge 3$ olsun ve $U$ bağlantılı ve $0$'a göre yıldız biçimli olsun. $p > 2^*$ için $\bar U$ üzerinde $C^2$ sınıfından hiçbir $u \ne 0$ çözümü yoktur. $p = 2^*$ için hiçbir pozitif çözüm yoktur.
:::

::: proof
*Madde 1.* $F = (x \cdot \nabla u) \nabla u - \frac12 |\nabla u|^2 x + \frac1p |u|^p x$ için şunu hesaplarız:
$$ \operatorname{div} F = \nabla (x \cdot \nabla u) \cdot \nabla u + (x \cdot \nabla u) \Delta u - \frac n2 |\nabla u|^2 - \frac12 x \cdot \nabla |\nabla u|^2 + \frac np |u|^p + |u|^{p-2} u \, x \cdot \nabla u . $$
Birinci terim $|\nabla u|^2 + \frac12 x \cdot \nabla |\nabla u|^2$'dir. ($u$, $C^2$ sınıfından olduğundan, görünen bütün türevler süreklidir.) İkinci ve son terim denklem gereğince birbirini götürür. Demek ki
$$ \operatorname{div} F = - \frac{n-2}{2} |\nabla u|^2 + \frac np |u|^p . $$
$\partial U$ üzerinde $u = 0$ ve $\nabla u = (\partial_\nu u) \nu$'dür, dolayısıyla $F \cdot \nu = \frac12 (\partial_\nu u)^2 \, x \cdot \nu$'dür. İntegral alın ve $u$ test fonksiyonundan elde ettiğimiz $\int |\nabla u|^2 = \int |u|^p$'yi kullanın.

*Madde 2.* $x \in \partial U$ ise $0$'dan $x$'e giden doğru parçası $\bar U$'dadır. Demek ki $-x$ yönü kesin olarak $U$'nun dışını göstermez, bu da $x \cdot \nu \ge 0$ demektir. @eq:eei-pohozaev eşitliğinin sağ tarafı $\ge 0$'dır. $p > 2^*$ için sol taraftaki çarpan negatiftir, dolayısıyla $\int |u|^p = 0$'dır. $p = 2^*$ için sol taraf $0$'dır. $u > 0$ ise @cor:emx-positive gereğince $\partial U$ üzerinde $\partial_\nu u < 0$'dır, dolayısıyla $\partial U$'nun tümünde $x \cdot \nu = 0$'dır. Ama $\int_{\partial U} x \cdot \nu \, dS = n |U| > 0$'dır.
:::

@eq:eei-pohozaev eşitliği **Pohozaev özdeşliği**dir (Pohozaev identity). İspat, Hadamard formülününkidir: bölgeyi $V(x) = x$ ile hareket ettirir ve değişimleri karşılaştırırız. $J$'deki iki integral farklı kuvvetlerle ölçeklenir. $u$'yu birinci integrali koruyan çarpanla da çarparsak ikincisi yalnızca $p = 2^*$ için aynı kalır. O durumda bir çözüm, enerji değişmeden bir noktaya büzülebilir ve bir minimumlaştırıcı dizi bunu yapar. @fig:eei-pohozaev birim yuvarda, $2^*$'a yakın $p$ için ne olduğunu gösteriyor.

::: figure fig:eei-pohozaev {fig=n11-eei-pohozaev width=0.8}
$\mathbb{R}^3$'ün birim yuvarında $-\Delta u = u^{p-1}$'in pozitif radyal çözümünün en büyük değeri $u(0)$, $p$'ye karşı. $p = 4$ için $6.897$ ve $p = 5.5$ için $7.22$'dir. $p = 4.75$ yakınında $5.98$ minimumu vardır ve $p \to 6 = 2^*$ için ve $p \to 2$ için sınırsız büyür.
:::

Yıldız biçimli olmak biçim üzerine bir koşuldur ve ona ihtiyacımız vardır. $1 < |x| < 2$ dairesel halkasında *radyal* fonksiyonlar arasında bir minimum her $p > 2$ için vardır, çünkü bir dairesel halkadaki radyal fonksiyonlar bir değişkenli fonksiyonlardır. Bir yuvar üzerinde özdeşlik daha çoğunu söyler (@exr:eei-pohozaev-ball).

::: check chk:eei-ground-state
1. @thm:eei-ground-state teoreminin ispatı $p > 2$'yi nerede kullanır?
2. $u$, $U$'da @eq:eei-power problemini çözsün. $u(x / R)$'nin hangi katı onu $RU$'da çözer?
3. @eq:eei-pohozaev içinde $n = 1$, $U = (-\frac12, \frac12)$ ve $p = 4$ olsun. Özdeşliği @ex:eei-cubic ile test edin.
4. $\varphi_1$ test fonksiyonuyla, $\mu \ge \lambda_1$ için $-\Delta u = \mu u + u^{p-1}$'in pozitif çözümü olmadığını gösterin.
:::
