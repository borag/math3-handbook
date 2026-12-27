---
title: Simplektik formlar
source: content/G4-manifolds/08-forms-on-manifolds/08-dfm-symplectic.md
source_hash: "fc98d8d6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yer çekimi $1$ olan bir ortamda uzunluğu $1$ olan bir sarkacın alt noktadan ölçülen açısı $q$, momentumu ise $p = q'$ olsun. Enerjisi $H = \frac12 p^2 - \cos q$, hareketi ise $q' = p$, $p' = -\sin q$ denklemleridir. Açı $S^1$ üzerinde yaşar, bu yüzden durumlar $S^1 \times \mathbb{R}$ silindirini oluşturur. @fig:dfm-pendulum hareketi çiziyor. Her yörünge $H$'nin bir seviye eğrisi üzerinde kalır ve akış, durumlardan oluşan her bölgenin alanını korur. Bu iki olgu da silindir üzerindeki tek bir $2$-formdan gelir.

::: figure fig:dfm-pendulum {fig=g4-dfm-pendulum width=1.0}
$H(q, p) = \frac12 p^2 - \cos q$ ile verilen sarkaç. (a) $q = \pi$ boyunca kesilip açılmış faz düzlemi. Hamilton alanı $X_H = p \, \partial_q - \sin q \, \partial_p$, $H$'nin seviye eğrilerine teğettir. $H = -0.5$, $0$ ve $0.5$ düzeylerindeki kapalı yörüngeler salınımdır ve $H = 2k^2 - 1$ olmak üzere $q = 2 \arcsin(k \sin s)$, $p = 2k \cos s$ biçimindedir. $H = 1$ düzeyindeki $p = \pm 2 \cos(q/2)$ ayırıcı eğrisi, salınımları $H = 1.6$ ve $2.6$ düzeylerindeki, üstten ve alttan dönen yörüngelerden ayırır. Oklar eğrileri akışın yönünde izler. (b) Aynı eğriler $S^1 \times \mathbb{R}$ silindiri üzerinde. $q$ eksen çevresindeki açı, $p$ ise yüksekliktir. Dönen yörüngeler, ayırıcı eğri ve $H = 0.5$ düzeyindeki salınım silindirin arkasından geçer ve arka taraftaki parçaları noktalı çizilmiştir.
:::

## Totolojik form

Silindir, @def:tgt-cotangent-bundle tanımındaki $T^*S^1$ kotanjant demetidir: bir durum, çemberin bir $q$ noktası ile $q$'daki bir $p \, dq$ kovektöründen oluşur. Her kotanjant demet, hiçbir seçim gerektirmeyen bir $1$-form taşır.

::: definition def:dfm-tautological-form (Totolojik 1-form) {lean="none: this library has no tautological one-form yet"}
$\pi \colon T^*M \to M$ kotanjant demet olsun. $T^*M$ üzerinde şöyle tanımlanan $\lambda$ formuna **totolojik 1-form** (tautological one-form) denir:
$$ \lambda_\xi(v) = \xi\big( d\pi_\xi(v) \big) , \qquad \xi \in T^*M , \quad v \in T_\xi(T^*M) . $$
:::

Tanım, $T^*M$'nin $\xi$ noktasındaki bir $v$ vektörünü alır, onu $M$'ye izdüşürür ve sonucu $\xi$'nin kendisine verir. $M$'nin bir $(q^1, \dots, q^n)$ haritası, $T^*M$'nin $(q^1, \dots, q^n, p_1, \dots, p_n)$ haritasını verir ve $\xi = \sum_i p_i \, dq^i$ olur. $\pi$ izdüşümü $p$'yi unutur, bu yüzden $d\pi(\partial_{q^i}) = \partial_{q^i}$ ve $d\pi(\partial_{p_i}) = 0$ olur. O zaman $\lambda(\partial_{q^i}) = p_i$ ve $\lambda(\partial_{p_i}) = 0$ olur, yani
$$ \lambda = \sum_{i=1}^n p_i \, dq^i . $$ {#eq:dfm-tautological}
Silindir üzerinde $\lambda = p \, dq$ olur. Formül bir koordinat seçimi gibi görünür ama tanım, bunun bütün kanonik haritalarda aynı olduğunu gösterir.

## Simplektik formlar

::: definition def:dfm-symplectic-form (Simplektik form) {lean="none: the definition uses the exterior derivative on a manifold, which this library has not defined yet"}
Bir $M$ manifoldu üzerinde, her noktada dejenere olmayan kapalı bir $2$-form $\omega$'ya **simplektik form** (symplectic form) denir; dejenere olmamak şu demektir: bütün $w \in T_pM$ vektörleri için $\omega_p(v, w) = 0$ ise $v = 0$ olur. $(M, \omega)$ ikilisine simplektik manifold denir.
:::

Her noktada $\omega_p$ dejenere olmayan bir alterne formdur. Bu yüzden A2'deki @thm:form-symplectic-basis gereğince $M$'nin boyutu çifttir. Bir yüzey üzerindeki bir $2$-form, bir noktada ancak ve ancak orada $0$ değilse dejenere değildir ve yüzey üzerindeki her $2$-form kapalıdır. Dolayısıyla $S^2$'nin alan formu $\omega$ ve $T^2$'nin $d\theta \wedge d\varphi$ formu simplektiktir. Başlıca örnekler kotanjant demetlerdir.

::: theorem thm:dfm-symplectic-canonical (Kanonik simplektik form) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
Bir $n$-manifoldun $T^*M$ kotanjant demeti üzerinde $\omega = -d\lambda$ bir simplektik formdur. Her kanonik haritada şu eşitlikler geçerlidir:
$$ \omega = \sum_{i=1}^n dq^i \wedge dp_i , \qquad \omega^n = (-1)^{n(n-1)/2} \, n! \; dq^1 \wedge \dots \wedge dq^n \wedge dp_1 \wedge \dots \wedge dp_n . $$ {#eq:dfm-canonical}
:::

::: proof
$\omega$ formu tamdır, bu yüzden kapalıdır. @eq:dfm-tautological eşitliğinden $d\lambda = \sum_i dp_i \wedge dq^i$ olur ve bu, ilk formülü verir. $v = \sum_i (a^i \partial_{q^i} + b_i \partial_{p_i})$ vektörü için @eq:dfm-interior-covectors eşitliği $i_v \omega = \sum_i (a^i \, dp_i - b_i \, dq^i)$ verir. Bu yalnızca $v = 0$ için $0$ olur, bu yüzden $\omega$ dejenere değildir. $\omega^n$ için $\tau_i = dq^i \wedge dp_i$ olan $2$-formlar değişmelidir ve $\tau_i \wedge \tau_i = 0$ olur. $(\tau_1 + \dots + \tau_n)^n$ içinde yalnızca farklı çarpanların çarpımları kalır ve $n!$ sıralamanın her biri $\tau_1 \wedge \dots \wedge \tau_n$ verir. Her $dp_i$'yi $dq^{i+1}, \dots, dq^n$ üzerinden sağa taşımak $n - i$ yer değiştirmeye mal olur ve $n - i$ değerlerinin toplamı $n(n-1)/2$'dir.
:::

$\omega^n$ formu, $T^*M$'nin Liouville hacim formudur ve hiçbir noktada $0$ değildir. $n = 2$ için teorem $\omega^2 = -2 \, dq^1 \wedge dq^2 \wedge dp_1 \wedge dp_2$ verir. A2, dejenere olmayan her alterne form için, formun @eq:dfm-canonical eşitliğinin ilk formülü gibi göründüğü bir taban bulunduğunu ispatlamıştı. Darboux teoremi, aynı şeyin bir simplektik manifoldun her noktasının yakınındaki bir haritada da geçerli olduğunu söyler. Bu teorem G16, Simplektik Geometri'de ispatlanır.

## Hamilton vektör alanları

Her $p$ noktasında, $T_pM$'den $T_p^*M$'ye giden $v \mapsto i_v \omega$ dönüşümü doğrusal ve birebirdir ve iki uzayın boyutu aynıdır. Bu yüzden bir izomorfizmadır ve her kovektör tek bir $v$ vektörü için $i_v \omega$ biçimindedir.

::: definition def:dfm-hamiltonian-field (Hamilton vektör alanı)
$(M, \omega)$ bir simplektik manifold ve $H$, $M$ üzerinde pürüzsüz bir fonksiyon olsun. Şu koşulu sağlayan $X_H$ vektör alanına $H$'nin **Hamilton vektör alanı** (Hamiltonian vector field) denir:
$$ i_{X_H} \omega = dH . $$ {#eq:dfm-hamiltonian}
:::

::: lean def:dfm-hamiltonian-field
:::

$X_H$ alanı pürüzsüzdür, çünkü izomorfizmanın tersinin bir haritada pürüzsüz bileşenleri vardır. $\omega = \sum_i dq^i \wedge dp_i$ olan kanonik koordinatlarda, yukarıdaki ispat $i_{X} \omega = dH$ koşulunun şu anlama geldiğini gösterir:
$$ X_H = \sum_{i=1}^n \Big( \frac{\partial H}{\partial p_i} \, \partial_{q^i} - \frac{\partial H}{\partial q^i} \, \partial_{p_i} \Big) , \qquad q^{i\prime} = \frac{\partial H}{\partial p_i} , \quad p_i' = -\frac{\partial H}{\partial q^i} . $$ {#eq:dfm-hamilton-equations}
Bunlar Hamilton denklemleridir. Sarkaç için $X_H = p \, \partial_q - \sin q \, \partial_p$ olur ve bu, kısmın başındaki harekettir. Alan formuyla verilen $S^2$ üzerinde $H = z$ yüksekliğini alın. @eq:dfm-rotation-interior gereğince $X = -y \, \partial_x + x \, \partial_y$ dönme alanı için $i_X \omega = dz$ olur. Demek ki yüksekliğin Hamilton alanı, düşey eksen etrafındaki dönmedir ve yörüngeleri enlem çemberleridir.

::: theorem thm:dfm-hamiltonian-flow (Hamilton akışları) {lean="none: the statement uses the Lie derivative, which this library has not defined yet"}
$(M, \omega)$ boyutu $2n$ olan bir simplektik manifold, $H$ pürüzsüz bir fonksiyon ve $\theta$, $X_H$'nin akışı olsun.

1. $X_H H = 0$ olur, bu yüzden $H$ her integral eğrisi boyunca sabittir.
2. $\mathcal{L}_{X_H} \omega = 0$ olur, bu yüzden $\theta_t$'nin tanım kümesi üzerinde $\theta_t^* \omega = \omega$ olur.
3. $\mathcal{L}_{X_H} \omega^n = 0$ olur, bu yüzden akış $\omega^n$ hacim formunu korur.
:::

::: proof
Madde 1 için, $\omega$ alterne olduğundan $X_H H = dH(X_H) = \omega(X_H, X_H) = 0$ olur. @thm:dfm-cartan ve $d\omega = 0$ gereğince şu bulunur:
$$ \mathcal{L}_{X_H} \omega = d(i_{X_H} \omega) + i_{X_H} d\omega = d(dH) = 0 , $$
ve @thm:tlie-invariance akışla ilgili iddiayı verir. Madde 3 için, @sec:dfm-cartan kısmındaki çarpım kuralı $\mathcal{L}_{X_H} \omega^n = n \, \mathcal{L}_{X_H} \omega \wedge \omega^{n-1} = 0$ verir.
:::

Madde 3, Liouville teoremidir: bir Hamilton sisteminin akışı, durumlardan oluşan her bölgenin hacmini korur. Sarkaç için $n = 1$ ve $\omega^1$, silindirin $dq \wedge dp$ alan formudur. $\mathbb{R}^{2n}$ koordinatlarında $X_H$'nin diverjansı $\sum_i (\partial_{q^i} \partial_{p_i} H - \partial_{p_i} \partial_{q^i} H) = 0$ olur ve @prop:dfm-divergence-free madde 3'ü yeniden verir. Paket, $i_{X_H} \omega = dH$ eşitliğini @eq:dfm-hamilton-equations denklemlerinden doğruladıktan sonra, madde 1 ve 2'yi $\mathbb{R}^4$ üzerindeki $20$ rastgele polinom $H$ fonksiyonu için kontrol eder.

Teoremin bir karşıtı vardır. $X$, $\mathcal{L}_X \omega = 0$ olan bir alan olsun. Cartan formülüne göre $i_X \omega$ kapalıdır. Tam ise, yani $i_X \omega = dH$ ise, $X = X_H$ olur. $S^2$ üzerinde her kapalı $1$-form tamdır ve bunu Bölüm 10 ispatlar. Dolayısıyla akışı kürenin alan formunu koruyan her alan Hamilton alanıdır. $\omega = d\theta \wedge d\varphi$ olan simit üzerinde $\partial_\varphi$ alanı $\omega$'yı korur. Ama @sec:dfm-closed-exact gereğince $i_{\partial_\varphi} \omega = -d\theta$ tam değildir, bu yüzden alan Hamilton alanı değildir.

## Hamilton sistemleri {#sec:dfm-symplectic-link-n4 link=N4}

N4, $\mathbb{R}^{2m}$'nin bir açık kümesi üzerindeki bir [[hamiltonian-system|Hamilton sistemini]] $\mathbf{x}' = J \nabla H$ olarak yazmıştı (@def:lyap-hamiltonian). Burada $\mathbf{x} = (\mathbf{u}, \mathbf{v})$ ve $\mathbf{u}' = \partial H / \partial \mathbf{v}$, $\mathbf{v}' = -\partial H / \partial \mathbf{u}$ olur. $\mathbf{u} = q$ ve $\mathbf{v} = p$ alınırsa bu, @eq:dfm-hamilton-equations denklemleridir. $J$ matrisi, işaret farkıyla, $\omega$'nın $\partial_q$, $\partial_p$ tabanındaki matrisidir ve N4'te görülen, $H$'nin çözümler boyunca sabit olduğu olgusu, @thm:dfm-hamiltonian-flow teoreminin madde 1'idir. Formlarla yazılan biçim, global koordinatların bulunmadığı $S^2$ ya da $T^*S^1$ gibi herhangi bir simplektik manifold üzerinde çalışır. C8, Klasik Mekanik, mekaniği bu resim üzerine kurar.

::: check chk:dfm-symplectic
1. $\mathbb{R}^2$ üzerinde $\omega = dq \wedge dp$ ile $H = \frac12 (q^2 + p^2)$ için $X_H$'yi hesaplayın ve akışını betimleyin.
2. $\mathbb{R}^4$ üzerinde $\omega = dx \wedge dy + dz \wedge dw$ formunun simplektik olduğunu gösterin ve $\omega \wedge \omega$'yı hesaplayın.
3. Alan formuyla verilen $S^2$ üzerinde $H = x$ için $X_H$ hangi alandır?
:::
