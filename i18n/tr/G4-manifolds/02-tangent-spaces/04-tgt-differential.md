---
title: Koordinatlarda diferansiyel
source: content/G4-manifolds/02-tangent-spaces/04-tgt-differential.md
source_hash: "dfdc75c5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pürüzsüz bir dönüşüm eğrileri eğrilere taşır, bu yüzden teğet vektörleri de teğet vektörlere taşımalıdır. Türetmelerle bu tek bir satırda yapılır. Bu kısımda pürüzsüz bir dönüşümün diferansiyelini tanımlıyoruz, zincir kuralını ispatlıyoruz, sonra haritalarla her teğet uzaya koordinatlar yerleştiriyoruz. Sonuç şudur: $\dim T_pM = n$ ve bu koordinatlarda diferansiyel, N2'deki Jacobi matrisidir.

## Diferansiyel

::: definition def:tgt-differential (Diferansiyel)
$F \colon M \to N$ pürüzsüz bir dönüşüm ve $p \in M$ olsun. Şu denklemle verilen $dF_p \colon T_pM \to T_{F(p)}N$ dönüşümüne $F$'nin $p$ noktasındaki **diferansiyel**i (differential) denir:
$$ dF_p(v)(f) = v(f \circ F) \qquad \text{şu değerler için: } v \in T_pM , \ f \in C^\infty(N) . $$ {#eq:tgt-differential}
:::

::: lean def:tgt-differential
:::

$f \circ F$ fonksiyonu @prop:tgt-composition gereğince $M$ üzerinde pürüzsüzdür, bu yüzden sağ taraf anlamlıdır. $dF_p(v)$ dönüşümü $f$'ye göre doğrusaldır ve $F(p)$ noktasında bir türetmedir:
$$ dF_p(v)(fg) = v\big( (f \circ F)(g \circ F) \big) = f(F(p)) \, dF_p(v)(g) + g(F(p)) \, dF_p(v)(f) . $$
$dF_p$ dönüşümü $v$'ye göre de doğrusaldır, çünkü türetmelerin toplamı ve katları değer değer alınır. Yani $dF_p$, teğet uzaylar arasında bir doğrusal dönüşümdür. Birçok kitap onu $F_*$ ile gösterir ve ona ileri itme der. @fig:tgt-differential içindeki resim, tanımın arkasındaki düşünceyi gösterir; aşağıdaki @prop:tgt-velocity-derivation önermesi bu düşünceyi kesinleştirir: $dF_p$, $p$'den geçen bir eğrinin hızını görüntüsünün hızına gönderir.

::: figure fig:tgt-differential {fig=g4-tgt-differential width=1.0}
$\varphi_N \colon S^2 \setminus \{ N \} \to \mathbb{R}^2$ stereografik haritasının diferansiyeli. (a) $S^2$ üzerinde $p$ noktasından geçen bir $\gamma$ eğrisi ve $p$ noktasındaki teğet düzlemde yer alan $\gamma'(0)$ hızı. (b) Düzlemdeki $\varphi_N \circ \gamma$ görüntü eğrisi ve onun $d(\varphi_N)_p\big( \gamma'(0) \big)$ hızı.
:::

::: theorem thm:tgt-chain-rule (Zincir kuralı)
$F \colon M \to N$ ve $G \colon N \to P$ pürüzsüz dönüşümler ve $p \in M$ olsun. O zaman şu eşitlik vardır:
$$ d(G \circ F)_p = dG_{F(p)} \circ dF_p . $$ {#eq:tgt-chain-rule}
Ayrıca $d(\mathrm{id}_M)_p = \mathrm{id}_{T_pM}$. $F$ bir difeomorfizma ise $dF_p$ bir izomorfizmadır ve tersi $d(F^{-1})_{F(p)}$'dir.
:::

::: proof
$v \in T_pM$ ve $f \in C^\infty(P)$ için şu eşitlik vardır:
$$ d(G \circ F)_p(v)(f) = v(f \circ G \circ F) = dF_p(v)(f \circ G) = dG_{F(p)}\big( dF_p(v) \big)(f) . $$
Birim dönüşüm $d(\mathrm{id})_p(v)(f) = v(f)$ verir. $F$'nin pürüzsüz bir tersi $F^{-1}$ varsa @eq:tgt-chain-rule denklemini $F^{-1} \circ F = \mathrm{id}_M$ ve $F \circ F^{-1} = \mathrm{id}_N$ eşitliklerine uygulayın.
:::

::: lean thm:tgt-chain-rule
:::

Bunu N2'deki zincir kuralıyla karşılaştırın: orada ispat için kalan terimlere ilişkin kestirimler gerekiyordu. Burada bütün analiz @thm:tgt-basis içindedir ve zincir kuralı tanımın biçimsel bir sonucudur. Analiz, $dF_p$'yi koordinatlarda hesaplarken geri gelir.

Diferansiyel açık alt kümelere de uyar. $U \subseteq M$ açıksa $F|_U = F \circ \iota$ ve $d(F|_U)_p = dF_p \circ d\iota_p$ olur. @prop:tgt-open-subset içindeki özdeşleştirme altında $d\iota_p$ birim dönüşümdür, yani $d(F|_U)_p = dF_p$. Bir diferansiyeli $p$ çevresindeki herhangi bir açık kümede hesaplayabiliriz.

::: corollary cor:tgt-dimension (Teğet uzayın boyutu) {lean="none: the proof needs the theorem on the tangent space of Euclidean space, which this library has not stated yet"}
$M$ pürüzsüz bir $n$-manifold ve $p \in M$ olsun. O zaman $\dim T_pM = n$.
:::

::: proof
$(U, \varphi)$, $p$ noktasında pürüzsüz bir harita olsun. @prop:tgt-composition gereğince $\varphi \colon U \to \varphi(U)$ bir difeomorfizmadır, dolayısıyla @thm:tgt-chain-rule gereğince $d\varphi_p \colon T_pU \to T_{\varphi(p)}\varphi(U)$ bir izomorfizmadır. Birinci uzay @prop:tgt-open-subset gereğince $T_pM$'dir ve ikincisinin boyutu @thm:tgt-basis gereğince $n$'dir.
:::

## Öklid uzayları arasındaki diferansiyeller

Açık bir $U \subseteq \mathbb{R}^n$ kümesi için, @thm:tgt-basis yardımıyla $T_{\mathbf{a}}U$ uzayını $\mathbb{R}^n$ ile özdeşleştiririz: $\mathbf{v}$ vektörü $D_{\mathbf{v}}|_{\mathbf{a}}$ türetmesinin yerine geçer. Bu özdeşleştirme altında $dF_{\mathbf{a}}$ nedir?

::: proposition prop:tgt-jacobian (Diferansiyel Jacobi matrisidir) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
$U \subseteq \mathbb{R}^n$ ve $V \subseteq \mathbb{R}^m$ açık olsun ve $F \colon U \to V$ pürüzsüz olsun. O zaman şu eşitlik vardır:
$$ dF_{\mathbf{a}}\Big( \frac{\partial}{\partial x^j}\Big|_{\mathbf{a}} \Big) = \sum_{i=1}^m \frac{\partial F^i}{\partial x^j}(\mathbf{a}) \, \frac{\partial}{\partial y^i}\Big|_{F(\mathbf{a})} . $$ {#eq:tgt-jacobian}
Yani koordinat türetmelerinin tabanlarında $dF_{\mathbf{a}}$ dönüşümünün matrisi $\big( \partial F^i/\partial x^j(\mathbf{a}) \big)$ [[jacobian-matrix|Jacobi matrisi]]dir ve $\mathbf{w} = DF(\mathbf{a})\mathbf{v}$ olmak üzere $dF_{\mathbf{a}}(D_{\mathbf{v}}) = D_{\mathbf{w}}$ olur; burada $DF(\mathbf{a})$, N2'deki [[total-derivative|tam türev]]dir.
:::

::: proof
@eq:tgt-basis gereğince, $dF_{\mathbf{a}}(\partial/\partial x^j|_{\mathbf{a}})$ içinde $\partial/\partial y^i$'nin katsayısı, onun $y^i$ koordinat fonksiyonu üzerindeki değeridir. Bu değer $\partial/\partial x^j|_{\mathbf{a}} (y^i \circ F) = \partial F^i/\partial x^j(\mathbf{a})$'dir.
:::

Yani Öklid uzaylarının açık kümeleri için yeni bir şey yoktur: diferansiyel tam türevdir. Fark, $dF_p$'nin artık her manifold üzerinde anlamlı olmasıdır.

## Koordinat teğet vektörleri

Bir harita bunu $T_pM$ üzerinde koordinatlara çevirir. $(U, \varphi)$, $p$ noktasında pürüzsüz bir harita olsun ve $\varphi = (x^1, \dots, x^n)$ yazın. Böylece $x^i$ koordinat fonksiyonları $U$ üzerinde pürüzsüz fonksiyonlardır.

::: definition def:tgt-coordinate-vectors (Koordinat teğet vektörleri)
$(U, \varphi)$ haritasının $p$ noktasındaki **koordinat teğet vektörleri** (coordinate tangent vectors) şunlardır:
$$ \frac{\partial}{\partial x^i}\Big|_p = (d\varphi_p)^{-1}\Big( \frac{\partial}{\partial x^i}\Big|_{\varphi(p)} \Big) , \qquad i = 1, \dots, n . $$
Bunlar, $p$ yakınında tanımlı bir $f$ fonksiyonuna, yerel temsilcisinin kısmi türevleriyle etki eder:
$$ \frac{\partial}{\partial x^i}\Big|_p f = \frac{\partial \hat{f}}{\partial x^i}\big( \varphi(p) \big) , \qquad \hat{f} = f \circ \varphi^{-1} . $$ {#eq:tgt-coordinate-vector}
:::

::: lean def:tgt-coordinate-vectors
:::

Formül, $F = \varphi^{-1}$ ile @eq:tgt-differential denkleminden çıkar, çünkü $(d\varphi_p)^{-1} = d(\varphi^{-1})_{\varphi(p)}$. @cor:tgt-dimension ve ispatı gereğince, $p$ noktasındaki koordinat teğet vektörleri $T_pM$'nin bir tabanını oluşturur. Her $v \in T_pM$ için şu eşitlik vardır:
$$ v = \sum_{i=1}^n v(x^i) \, \frac{\partial}{\partial x^i}\Big|_p , $$ {#eq:tgt-components}
bunu $d\varphi_p$ ve @eq:tgt-basis uygulayarak görürsünüz. $v^i = v(x^i)$ sayıları, $v$'nin haritadaki bileşenleridir.

::: example ex:tgt-north-pole (Kuzey kutbunda koordinat vektörleri)
$S^2$'nin $\varphi_S$ haritasını alın: $\varphi_S(N) = \mathbf{0}$ ve $\varphi_S^{-1}(\mathbf{u}) = (2\mathbf{u}, 1 - s)/(1 + s)$. $f$, $\mathbb{R}^3$ üzerinde pürüzsüz bir fonksiyon olsun ve onun $S^2$'ye kısıtlamasını kullanın. @eq:tgt-coordinate-vector ve zincir kuralı gereğince şu eşitlik vardır:
$$ \frac{\partial}{\partial u^1}\Big|_N f = \frac{\partial}{\partial u^1} f\big( \varphi_S^{-1}(\mathbf{u}) \big) \Big|_{\mathbf{u} = \mathbf{0}} = \nabla f(N) \cdot \frac{\partial \varphi_S^{-1}}{\partial u^1}(\mathbf{0}) = \nabla f(N) \cdot (2, 0, 0) , $$
çünkü $\partial s/\partial u^1 = 2u^1$, $\mathbf{0}$'da sıfırdır. Yani $\partial/\partial u^1|_N$, $2\mathbf{e}_1$ boyunca yönlü türev gibi, $\partial/\partial u^2|_N$ ise $2\mathbf{e}_2$ boyunca yönlü türev gibi etki eder. Bunlar @sec:tgt-velocities içindeki $N^\perp$ düzlemini gererler. $2$ çarpanı, $\varphi_S$ haritasının $N$ yakınında uzunlukları yarıya indirdiğini söyler.
:::

## Koordinatlarda diferansiyel

Şimdi $F \colon M \to N$ pürüzsüz olsun. $p$ noktasında $(U, \varphi) = (x^j)$ ve $F(p)$ noktasında $(V, \psi) = (y^i)$ haritaları olsun ve $F(U) \subseteq V$ olsun. $\hat{F} = \psi \circ F \circ \varphi^{-1}$ olsun. $U$ üzerinde $F = \psi^{-1} \circ \hat{F} \circ \varphi$ olduğundan zincir kuralı ve @prop:tgt-jacobian şunu verir:
$$ dF_p\Big( \frac{\partial}{\partial x^j}\Big|_p \Big) = \sum_{i=1}^m \frac{\partial \hat{F}^i}{\partial x^j}\big( \varphi(p) \big) \, \frac{\partial}{\partial y^i}\Big|_{F(p)} . $$ {#eq:tgt-differential-coordinates}
Sözle ifade edersek: koordinat teğet vektörlerinin tabanlarında $dF_p$'nin matrisi, yerel temsilcinin Jacobi matrisidir. Pratikte diferansiyelleri böyle hesaplarız.

::: example ex:tgt-height-differential (Yükseklik fonksiyonunun diferansiyeli)
@eq:tgt-height-north gereğince, yükseklik fonksiyonunun $\varphi_N$ haritasındaki hâli $\hat{h} = (s - 1)/(s + 1)$'dir. Kısmi türevleri şunlardır:
$$ \frac{\partial \hat{h}}{\partial u^i} = \frac{2u^i (s + 1) - 2u^i (s - 1)}{(s + 1)^2} = \frac{4u^i}{(s + 1)^2} . $$
Yani $dh_p\big( \partial/\partial u^i|_p \big) = 4u^i/(s + 1)^2 \cdot d/dt$ ve burada $d/dt$, $\mathbb{R}$'nin koordinat vektörüdür. Bu ifade yalnızca güney kutbu olan $\mathbf{u} = \mathbf{0}$'da sıfırdır. $\varphi_S$ haritasında $\hat{h} = (1 - s)/(1 + s)$ ile yapılan aynı hesap, $dh$'nin kuzey kutbunda sıfır olduğunu ve bu haritada başka hiçbir yerde sıfır olmadığını gösterir.
:::

::: example ex:tgt-column-differential (Birim matriste dönme grubu)
@ex:tgt-column içindeki $F(A) = A\mathbf{e}_3$ dönüşümünü, $I$ noktasında $c(I) = \mathbf{0}$ olan Cayley haritası $c$'yi ve $F(I) = N$ noktasında $\varphi_S$ haritasını alın. Küçük $\mathbf{w}$ için $c^{-1}(\mathbf{w}) = (I - \hat{\mathbf{w}})(I + \hat{\mathbf{w}})^{-1} = I - 2\hat{\mathbf{w}} + O(\lVert \mathbf{w} \rVert^2)$ olur. $\hat{\mathbf{w}}\mathbf{e}_3 = \mathbf{w} \times \mathbf{e}_3 = (w^2, -w^1, 0)$ olduğundan şu eşitlikler vardır:
$$ F\big( c^{-1}(\mathbf{w}) \big) = (-2w^2, \, 2w^1, \, 1) + O(\lVert \mathbf{w} \rVert^2) , \qquad \hat{F}(\mathbf{w}) = \varphi_S\big( F(c^{-1}(\mathbf{w})) \big) = (-w^2, \, w^1) + O(\lVert \mathbf{w} \rVert^2) . $$
Yani $dF_I$'nin matrisi $\begin{pmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \end{pmatrix}$'dir. Rankı $2$'dir ve çekirdeği $\partial/\partial w^3|_I$ tarafından gerilir. $z$ ekseni etrafındaki dönmelerin eğrileri $\mathbf{e}_3$'ü sabit bırakır ve bunların hızları bu çekirdeği oluşturur.
:::

## Koordinat değişimi

$p$ noktasındaki iki harita, $T_pM$'nin iki tabanını verir. Bunlar birbiriyle nasıl ilişkilidir? @eq:tgt-differential-coordinates denklemini birim dönüşüme uygulayın: kaynakta $\varphi = (x^i)$ haritasını, hedefte $\tilde{\varphi} = (\tilde{x}^j)$ haritasını alın. Yerel temsilci, $\tilde{\varphi} \circ \varphi^{-1}$ geçiş dönüşümüdür.

::: proposition prop:tgt-change-of-coordinates (Koordinat değişimi kuralı) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
$(x^i)$ ve $(\tilde{x}^j)$, $p$ noktasındaki iki pürüzsüz haritanın koordinatları olsun. O zaman şu eşitlik vardır:
$$ \frac{\partial}{\partial x^i}\Big|_p = \sum_{j=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, \frac{\partial}{\partial \tilde{x}^j}\Big|_p , $$ {#eq:tgt-change-basis}
burada $\partial \tilde{x}^j/\partial x^i(p)$, $\tilde{\varphi} \circ \varphi^{-1}$ geçiş dönüşümünün $\varphi(p)$ noktasındaki kısmi türevidir. $v \in T_pM$ vektörünün bileşenleri şöyle değişir:
$$ \tilde{v}^j = \sum_{i=1}^n \frac{\partial \tilde{x}^j}{\partial x^i}(p) \, v^i . $$ {#eq:tgt-change-components}
:::

::: proof
Birinci formül, $M$'nin birim dönüşümü için @eq:tgt-differential-coordinates denklemidir. İkincisi için @eq:tgt-components gereğince $\tilde{v}^j = v(\tilde{x}^j)$'dir. $v = \sum_i v^i \, \partial/\partial x^i|_p$ yazın ve @eq:tgt-coordinate-vector denklemini $f = \tilde{x}^j$ için uygulayın.
:::

@eq:tgt-change-components kuralı, @sec:tgt-velocities kısmındaki ikinci yoldur: bir teğet vektörün her haritada bir bileşen vektörü vardır ve bunlar geçiş dönüşümünün Jacobi matrisiyle değişir. Fizikteki eski kontravaryant vektör tanımı budur.

::: example ex:tgt-polar (Kutupsal koordinatlar)
Bir ışın çıkarılmış $\mathbb{R}^2$ üzerinde, $x = r\cos\theta$ ve $y = r\sin\theta$ olan $(r, \theta)$ kutupsal haritasını alın. $(x^i) = (r, \theta)$ ve $(\tilde{x}^j) = (x, y)$ ile @eq:tgt-change-basis gereğince şu eşitlikler vardır:
$$ \frac{\partial}{\partial r} = \cos\theta \, \frac{\partial}{\partial x} + \sin\theta \, \frac{\partial}{\partial y} , \qquad \frac{\partial}{\partial \theta} = -r\sin\theta \, \frac{\partial}{\partial x} + r\cos\theta \, \frac{\partial}{\partial y} . $$
$\partial/\partial r$ vektörü $\mathbf{0}$'dan uzağa bakan birim vektördür ve $\partial/\partial \theta$ vektörünün uzunluğu $r$'dir ve bu vektör çember boyunca yönelir. Bir koordinat vektörü yalnızca kendi koordinatına değil, bütün haritaya bağlıdır. $\tilde{\theta} = \theta - r$ olan $(r, \tilde{\theta})$ haritasında birinci koordinat vektörü $\partial/\partial r + \partial/\partial \theta$'dır, çünkü $\tilde{\theta}$'nın sabit kaldığı bir eğri boyunca hem $r$ hem $\theta$ $1$ hızıyla artar.
:::

@fig:tgt-coordinate-change içindeki resim, $S^2$'nin bir noktadaki iki haritasını gösterir. $\varphi_N$ stereografik haritası ile boylam ve enlem haritası aynı düzlemin iki tabanını verir.

::: figure fig:tgt-coordinate-change {fig=g4-tgt-coordinate-change width=0.9}
Boylamı $\pi/4$ ve enlemi $\pi/6$ olan $p$ noktasında $T_pS^2$'nin iki koordinat tabanı. $\partial/\partial u^1$ ve $\partial/\partial u^2$ vektörleri $\varphi_N$ stereografik haritasından, $\partial/\partial \theta$ ve $\partial/\partial \phi$ vektörleri boylam $\theta$ ve enlem $\phi$ haritasından gelir. İki haritanın ızgara çizgileri de $p$'den geçer.
:::

## Eğrilerin hızları

$M$ içinde pürüzsüz bir eğri, açık bir $J$ aralığı üzerinde pürüzsüz bir $\gamma \colon J \to M$ dönüşümüdür. Hızı, $\mathbb{R}$'nin birim vektörünün görüntüsüdür.

::: definition def:tgt-velocity (Bir eğrinin hızı)
$\gamma \colon J \to M$ pürüzsüz bir eğri ve $t_0 \in J$ olsun. Şu vektöre $\gamma$ eğrisinin $t_0$ anındaki hızı denir; **bir eğrinin hızı** (velocity of a curve) böyle tanımlanır:
$$ \gamma'(t_0) = d\gamma_{t_0}\Big( \frac{d}{dt}\Big|_{t_0} \Big) \in T_{\gamma(t_0)}M . $$
Bu vektör fonksiyonlara $\gamma'(t_0) f = (f \circ \gamma)'(t_0)$ ile etki eder.
:::

::: lean def:tgt-velocity
:::

$(x^i)$ haritasında eğrinin bileşenleri $\hat{\gamma}^i = x^i \circ \gamma$'dir ve @eq:tgt-differential-coordinates, $\gamma'(t_0) = \sum_i (\hat{\gamma}^i)'(t_0) \, \partial/\partial x^i|_{\gamma(t_0)}$ verir. $M$, $\mathbb{R}^n$'nin açık bir kümesiyse bu, N1 ve N2'deki olağan hız vektörüdür.

::: proposition prop:tgt-velocity-derivation (Her teğet vektör bir hızdır) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
$v \in T_pM$ olsun. $\gamma(0) = p$ ve $\gamma'(0) = v$ olan pürüzsüz bir $\gamma \colon (-\delta, \delta) \to M$ eğrisi vardır. $F \colon M \to N$ pürüzsüz ise $(F \circ \gamma)'(0) = dF_p(v)$ olur.
:::

::: proof
$(U, \varphi)$, $p$ noktasında bir harita ve $\hat{\mathbf{v}} = (v(x^1), \dots, v(x^n))$, $v$'nin bileşenleri olsun. $\lvert t \rvert < \delta$ için $\varphi(p) + t\hat{\mathbf{v}} \in \varphi(U)$ olacak biçimde $\delta > 0$ seçin ve $\gamma(t) = \varphi^{-1}\big( \varphi(p) + t\hat{\mathbf{v}} \big)$ olsun. Bileşenleri $\hat{\gamma}^i(t) = x^i(p) + t v^i$'dir ve türevleri $v^i$'dir, bu yüzden @eq:tgt-components gereğince $\gamma'(0) = v$ olur. Son ifade zincir kuralıdır: $(F \circ \gamma)'(0) = d(F \circ \gamma)_0(d/dt) = dF_p\big( \gamma'(0) \big)$.
:::

Yani @sec:tgt-velocities kısmındaki ilk yol da $T_pM$'yi verir. $p$'den geçen iki eğri, ancak ve ancak bileşenlerinin $0$'daki türevleri bir haritada, dolayısıyla her haritada aynıysa aynı türetmeyi tanımlar.

## Seviye kümeleri

Şimdi $M$, $\mathbb{R}^N$ içinde bir küme olduğunda $T_pM$'yi N2'deki teğet uzayla karşılaştırıyoruz. $\iota \colon M \to \mathbb{R}^N$ içerme dönüşümünün $d\iota_p \colon T_pM \to T_p\mathbb{R}^N = \mathbb{R}^N$ diferansiyeli vardır.

::: proposition prop:tgt-level-set (Türetmeler ve hızlar uyuşur) {lean="none: this library has the tangent space as the space of derivations at a point, but not this result"}
$M \subseteq \mathbb{R}^N$, haritaları @lem:smf-ambient-charts koşullarını sağlayan pürüzsüz bir $n$-manifold olsun. Yani her ters harita $\mathbb{R}^N$'ye giden pürüzsüz bir dönüşümdür ve her harita, $\mathbb{R}^N$'nin açık bir kümesi üzerindeki pürüzsüz bir dönüşümün kısıtlamasıdır. O zaman $d\iota_p$ birebirdir ve görüntüsü, $M$ kümesinin N2 anlamındaki $T_pM$ teğet uzayıdır (@def:tangent-space-level-set). $M$, pürüzsüz bir $\mathbf{G}$ dönüşümünün $\mathbf{G} = \mathbf{c}$ seviye kümesi ise ve $p$, $\mathbf{G}$'nin regüler noktasıysa, bu görüntü $\ker D\mathbf{G}(p)$'dir.
:::

::: proof
$(U, \varphi)$, $p$ noktasında bir harita olsun ve $O \supseteq U$ açık kümesi üzerinde pürüzsüz bir $\Phi$ dönüşümünün kısıtlaması olsun. $\varphi$ haritasında ve $\mathbb{R}^N$'nin birim haritasında $\iota$'nın yerel temsilcisi $\varphi^{-1}$'dir, bu yüzden $d\iota_p$'nin matrisi $D(\varphi^{-1})(\varphi(p))$'dir. $\varphi(U)$ üzerinde $\Phi \circ \varphi^{-1} = \mathrm{id}$ olduğundan ve N2'deki zincir kuralından $D\Phi(p) \, D(\varphi^{-1})(\varphi(p)) = I_n$ olur. Yani $D(\varphi^{-1})(\varphi(p))$ birebirdir, $d\iota_p$ de öyle.

$v \in T_pM$ olsun ve $\gamma$'yı @prop:tgt-velocity-derivation içindeki gibi alın. O zaman $d\iota_p(v) = (\iota \circ \gamma)'(0)$'dır: bu, $M$ içindeki pürüzsüz bir eğrinin $\mathbb{R}^N$ içindeki hızıdır, dolayısıyla N2'deki uzayda yer alır. Tersine, $\mathbf{w} = \mathbf{c}'(0)$ olsun; burada $\mathbf{c}$, $M$ içinde $\mathbf{c}(0) = p$ olan $C^1$ sınıfında bir eğridir. $0$ yakınında eğri $U$ içinde kalır ve $\varphi \circ \mathbf{c} = \Phi \circ \mathbf{c}$ $C^1$ sınıfındadır. O zaman $\mathbf{c} = \varphi^{-1} \circ (\varphi \circ \mathbf{c})$ ve $\mathbf{w} = D(\varphi^{-1})(\varphi(p)) \, (\varphi \circ \mathbf{c})'(0)$, $d\iota_p$'nin görüntüsündedir. Son ifade, N2'deki @prop:tangent-space-kernel önermesidir.
:::

$S^2$ için koşullar @thm:smf-sphere ispatıyla sağlanır, dolayısıyla $d\iota_p(T_pS^2) = \mathbf{p}^\perp$ olur. Bundan sonra $T_pS^2$'yi bu yolla $\mathbf{p}^\perp$ düzlemiyle özdeşleştiririz. Aynısını $S^n$ ve Bölüm 3'teki öteki seviye kümeleri için de yaparız.

## Diferansiyelleri hesaplamak

@eq:tgt-differential-coordinates formülü bir algoritma verir. `examples/G4/tangent` paketi bir türetmeyi merkezî farkla, bir diferansiyeli de yerel temsilcinin Jacobi matrisinden hesaplar.

::: algorithm alg:tgt-derivation (Merkezî farklarla bir türetme)
Girdi: $\mathbb{R}^n$'nin açık bir kümesi üzerinde pürüzsüz bir $f$ fonksiyonu, bir $\mathbf{x}$ noktası, bir $\mathbf{v}$ vektörü ve bir $h > 0$ adımı.

1. $f(\mathbf{x} + h\mathbf{v})$ ve $f(\mathbf{x} - h\mathbf{v})$ değerlerini hesaplayın.
2. $\big( f(\mathbf{x} + h\mathbf{v}) - f(\mathbf{x} - h\mathbf{v}) \big)/(2h)$ değerini döndürün.

Çıktı: $h^2$ mertebesinde bir hatayla $D_{\mathbf{v}} f(\mathbf{x})$.
:::

```go file=examples/G4/tangent/tangent.go region=derivation
// Derivation returns the derivation at x along v of a function f on an open set of R^n, by the central difference
// (f(x + hv) - f(x - hv))/(2h). Its error is of order h^2 for a smooth f.
func Derivation(f func(x []float64) float64, x, v []float64, h float64) float64 {
    n := len(x)
    plus := make([]float64, n)
    minus := make([]float64, n)
    for i := 0; i < n; i++ {
        plus[i] = x[i] + h*v[i]
        minus[i] = x[i] - h*v[i]
    }
    return (f(plus) - f(minus)) / (2 * h)
}
```

Hata, Taylor teoremi gereğince $h^2$ mertebesindedir: $f(\mathbf{x} \pm h\mathbf{v})$ içindeki $h^2$ mertebesinden terimler farkta birbirini götürür. Testler bunu kontrol eder. $\mathbf{x} = (0.3, 0.7)$ noktasında ve $\mathbf{v} = (1, 2)$ için, $f = e^x \cos y$ için, $h = 10^{-2}$ ve $h = 5 \cdot 10^{-3}$ adımlarındaki hatalar $1.603 \cdot 10^{-4}$ ve $4.007 \cdot 10^{-5}$'tir ve oranları $3.9999$'dur. Testler ayrıca bu türetme için @eq:tgt-leibniz Leibniz kuralını $1000$ rastgele noktada kontrol eder ve en büyük sapma $2.24 \cdot 10^{-9}$'dur. @ex:tgt-polar içindeki kutupsal kuralı da $200$ rastgele noktada kontrol eder.

::: algorithm alg:tgt-pushforward (Haritalarda diferansiyel)
Girdi: $M$'nin bir harita tersi $\varphi^{-1}$, bir $F \colon M \to N$ dönüşümü, $N$'nin bir $\psi$ haritası, bir $\mathbf{x} = \varphi(p)$ noktası, $p$ noktasındaki bir teğet vektörün bileşenleri $\mathbf{v}$ ve bir $h$ adımı.

1. $\hat{F} = \psi \circ F \circ \varphi^{-1}$ yerel temsilcisini oluşturun.
2. $j = 1, \dots, n$ için $\hat{F}$'nin $\mathbf{x}$ noktasındaki $J$ Jacobi matrisinin $j$. sütununu, $\mathbf{e}_j$ boyunca @alg:tgt-derivation ile hesaplayın.
3. $J\mathbf{v}$ değerini döndürün.

Çıktı: @eq:tgt-differential-coordinates gereğince $dF_p(v)$'nin $\psi$ haritasındaki bileşenleri.
:::

```go file=examples/G4/tangent/tangent.go region=pushforward
// Map is a map between open sets of R^n and R^m, such as the local representative psi o F o phi^{-1} of a smooth
// map F between manifolds in the charts phi and psi.
type Map func(x []float64) []float64

// Local returns the local representative psi o F o phi^{-1} of F, from the inverse of the chart phi of the source,
// the map F on the points of the source, and the chart psi of the target.
func Local[P, Q any](phiInv func(x []float64) P, f func(p P) Q, psi func(q Q) []float64) Map {
    return func(x []float64) []float64 { return psi(f(phiInv(x))) }
}

// Jacobian returns the m x n Jacobian matrix of f at x by central differences with the step h: its column j is the
// derivation of the m coordinates of f along the coordinate vector e_j.
func Jacobian(f Map, x []float64, h float64) [][]float64 {
    n := len(x)
    m := len(f(x))
    jac := make([][]float64, m)
    for i := range jac {
        jac[i] = make([]float64, n)
    }
    e := make([]float64, n)
    for j := 0; j < n; j++ {
        e[j] = 1
        for i := 0; i < m; i++ {
            fi := func(y []float64) float64 { return f(y)[i] }
            jac[i][j] = Derivation(fi, x, e, h)
        }
        e[j] = 0
    }
    return jac
}

// Pushforward returns the differential dF_p(v) in coordinates: the Jacobian matrix of the local representative at
// the point x = phi(p), times the coordinate vector v of a tangent vector at p.
func Pushforward(f Map, x, v []float64, h float64) []float64 {
    jac := Jacobian(f, x, h)
    out := make([]float64, len(jac))
    for i, row := range jac {
        for j, a := range row {
            out[i] += a * v[j]
        }
    }
    return out
}
```

Testler algoritmayı bu bölümün örnekleri üzerinde çalıştırır. Yükseklik fonksiyonu için $\mathbf{u} = (1, 0)$ noktasında, yani $(1, 0, 0)$ noktasında diferansiyel $(1, 0)$'dır, tıpkı $4\mathbf{u}/(s + 1)^2$'nin öngördüğü gibi. $I$ noktasında $A \mapsto A\mathbf{e}_3$ dönüşümü için Jacobi matrisi @ex:tgt-column-differential içindeki matristir ve $\partial/\partial w^3$'ün ileri itilmişi $\mathbf{0}$'dır.

::: check chk:tgt-differential
1. $F \colon \mathbb{R}^2 \to \mathbb{R}^2$, $F(x, y) = (x^2 - y^2, 2xy)$ olsun. $dF_{(1, 1)}(\partial/\partial x)$ vektörünü $\partial/\partial x, \partial/\partial y$ tabanında yazın.
2. Kutupsal koordinatlarda $\partial/\partial x$ vektörünü $\partial/\partial r$ ve $\partial/\partial \theta$ cinsinden ifade edin.
3. $\gamma(t) = \varphi_N^{-1}(t, 0)$ eğrisinin $t = 0$ anındaki hızı, $\mathbb{R}^3$ vektörü olarak nedir?
:::
