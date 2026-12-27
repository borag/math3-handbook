---
title: Kovektör alanları
source: content/G4-manifolds/07-tensors-lie-derivative/01-tlie-covectors.md
source_hash: "12883678"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, bir manifoldun her $p$ noktasına $T_pM$'nin duali olan $T_p^*M$ kotanjant uzayını bağladı ve bu uzayları $T^*M$ kotanjant demetinde topladı (@def:tgt-cotangent-bundle). @sec:vbd-constructions gereğince $T^*M$, $n$ rankında bir vektör demeti olan $(TM)^*$ dual demetidir. Bir vektör alanı $TM$'nin bir kesitidir. Aynı biçimde, bir kovektör alanı da $T^*M$'nin bir kesitidir.

::: definition def:tlie-covector-field (Kovektör alanı)
$M$ pürüzsüz bir manifold olsun. $M$ üzerinde bir **kovektör alanı** (covector field), $T^*M$ kotanjant demetinin bir $\omega$ kesitidir (@def:vbd-section): her $p$ noktasına bir $\omega_p \in T_p^*M$ kovektörü atar. $\omega \colon M \to T^*M$ pürüzsüz ise bu alana **pürüzsüz kovektör alanı** denir. $M$ üzerindeki pürüzsüz kovektör alanları bir $\mathfrak{X}^*(M)$ vektör uzayı oluşturur.
:::

::: lean def:tlie-covector-field
:::

N2'deki gibi kovektör alanlarına bir-form da denir; orada $\mathbb{R}^n$'nin bir açık kümesi üzerindeki bir [[one-form|bir-form]], $\mathbb{R}^n$ üzerindeki doğrusal fonksiyonlardan oluşan bir alandır (@def:differential-1-form). Bir $(U, (x^i))$ haritasında $dx^1|_p, \dots, dx^n|_p$ kovektörleri, $\partial/\partial x^1|_p, \dots, \partial/\partial x^n|_p$ vektörlerinin dual tabanıdır (@prop:tgt-dual-basis). Bu yüzden her kovektör alanının $U$ üzerinde bileşenleri vardır:
$$ \omega = \sum_{i=1}^n \omega_i \, dx^i , \qquad \omega_i(p) = \omega_p\Big( \frac{\partial}{\partial x^i}\Big|_p \Big) . $$ {#eq:tlie-covector-components}
$T^*M$'nin doğal haritasında $\omega$'nın yerel temsilcisi $\mathbf{x} \mapsto (\mathbf{x}, \omega_1, \dots, \omega_n)$'dir. Dolayısıyla $\omega$, ancak ve ancak bileşenleri bir atlasın her haritasında pürüzsüz fonksiyonlar ise pürüzsüzdür. Bir kovektör alanı ile bir vektör alanı, $\omega(X)(p) = \omega_p(X_p)$ olacak biçimde bir $\omega(X)$ fonksiyonu verir. Bir haritada $\omega(X) = \sum_i \omega_i X^i$ olur, bu yüzden $\omega$ ve $X$ pürüzsüz ise $\omega(X)$ pürüzsüzdür.

::: example ex:tlie-differential (Bir fonksiyonun diferansiyeli)
$f \in C^\infty(M)$ olsun. @def:tgt-differential içindeki $df_p$ diferansiyelleri, her $X$ vektör alanı için $df(X) = Xf$ olan bir $df$ kovektör alanı oluşturur. @eq:tgt-df-coordinates gereğince bir haritadaki bileşenleri, pürüzsüz olan $\partial f/\partial x^i$ kısmi türevleridir. Bu yüzden $df$ pürüzsüz bir kovektör alanıdır. Koordinat fonksiyonları, $U$ üzerinde sabit $\delta^i_j$ bileşenli $dx^i$ kovektör alanlarını verir.
:::

Her kovektör alanı bir diferansiyel olmak zorunda değildir. Bir haritada $\omega = df$ ise $\omega_i = \partial f/\partial x^i$ olur ve karışık kısmi türevlerin eşitliği şunu verir:
$$ \frac{\partial \omega_i}{\partial x^j} = \frac{\partial \omega_j}{\partial x^i} \qquad \text{şu değerlerin her biri için: } i, j . $$ {#eq:tlie-closed}
$\mathbb{R}^2$ üzerindeki $x \, dy$ alanı bu testi geçemez, çünkü $\partial x/\partial x = 1$ ve $\partial 0/\partial y = 0$'dır. Bu yüzden $x \, dy$, hiçbir açık kümede hiçbir $f$ fonksiyonu için $df$ değildir. @eq:tlie-closed testi, N2'deki [[closed-field|kapalı alan]] testidir (@def:closed-field). Aşağıdaki açı formu bu testi geçer, ama yine de bir diferansiyel değildir.

## Geri çekme

$F \colon M \to N$ pürüzsüz dönüşümü, teğet vektörleri diferansiyeli ile ileri taşır. Kovektörleri ise geriye taşır. $N$ üzerindeki bir $\omega$ kovektör alanı için $F^*\omega$ geri çekmesi, $M$ üzerinde şu koşulu sağlayan kovektör alanıdır:
$$ (F^*\omega)_p(v) = \omega_{F(p)}\big( dF_p(v) \big) , \qquad v \in T_pM . $$ {#eq:tlie-pullback-covector}
Burada $F$ herhangi bir pürüzsüz dönüşüm olabilir. Bir vektör alanı yalnızca bir difeomorfizma ile ileri itilebilir (@def:vff-pushforward), çünkü bir dönüşüm iki noktayı bir noktaya gönderebilir ve örten olmak zorunda değildir. $N$ üzerindeki bir kovektör alanının her $F(p)$ noktasında bir değeri vardır, bu yüzden her dönüşümle geri çekilir.

$M$'nin $(x^i)$ ve $N$'nin $(y^j)$ haritalarında @eq:tlie-pullback-covector içine $v = \partial/\partial x^i$ koyun. O zaman $dF_p(\partial/\partial x^i) = \sum_j (\partial F^j/\partial x^i) \, \partial/\partial y^j$ olur, burada $F^j = y^j \circ F$'dir, dolayısıyla
$$ F^*\Big( \sum_j \omega_j \, dy^j \Big) = \sum_{i, j} (\omega_j \circ F) \, \frac{\partial F^j}{\partial x^i} \, dx^i . $$ {#eq:tlie-pullback-coordinates}
Analizdeki gibi $y^j = F^j(\mathbf{x})$ ve $dy^j = \sum_i (\partial F^j/\partial x^i) \, dx^i$ yazarız. Bileşenler pürüzsüzdür, bu yüzden $F^*\omega$ pürüzsüzdür. Zincir kuralı (@thm:tgt-chain-rule) şu kuralları verir:
$$ F^*(df) = d(f \circ F) , \qquad F^*(h \, \omega) = (h \circ F) \, F^*\omega , \qquad (G \circ F)^* = F^* \circ G^* , $$ {#eq:tlie-pullback-rules}
burada $f, h \in C^\infty(N)$ ve $F \colon M \to N$, $G \colon N \to P$ pürüzsüz dönüşümlerdir. Birincisi için $(F^*df)_p(v) = df_{F(p)}(dF_p v) = d(f \circ F)_p(v)$'dir. $M$, $N$'nin bir altmanifoldu ve $F = \iota$ içerme dönüşümü ise $\iota^*\omega$, $\omega$'nın $M$'ye teğet vektörlere kısıtlamasıdır.

::: example ex:tlie-polar-pullback (Kutupsal koordinatlar)
$(0, \infty) \times \mathbb{R}$ üzerinde $P(r, t) = (r\cos t, r\sin t)$ olsun. $dx = \cos t \, dr - r\sin t \, dt$ ve $dy = \sin t \, dr + r\cos t \, dt$ ile
$$ P^*(-y \, dx + x \, dy) = -r\sin t(\cos t \, dr - r\sin t \, dt) + r\cos t(\sin t \, dr + r\cos t \, dt) = r^2 \, dt . $$
Dolayısıyla $\omega = (-y \, dx + x \, dy)/(x^2 + y^2)$ kovektör alanı $P^*\omega = dt$ olarak geri çekilir.
:::

## Açı formu

@ex:tlie-polar-pullback içindeki $\omega$ kovektör alanı $\mathbb{R}^2 \setminus \{0\}$ üzerinde her yerde tanımlıdır ve bileşenleri N2'deki [[angle-field|açı alanının]] bileşenleridir (@eq:li-angle-field). Bir ışın çıkarılmış düzlemde $\theta$ açısı pürüzsüz bir fonksiyondur ve @ex:tgt-polar-covectors gereğince $d\theta = \omega$'dır. Bu nedenle $\omega$'ya açı formu denir ve $d\theta$ diye yazılır, oysa $\mathbb{R}^2 \setminus \{0\}$ kümesinin tamamında pürüzsüz olan tek bir $\theta$ fonksiyonu yoktur. @fig:tlie-angle-form içindeki resim nedenini gösterir: $\theta$'nın seviye çizgileri ışınlardır ve orijinin çevresinde bir kez dolaşınca $\theta$, $2\pi$ kadar artar.

::: figure fig:tlie-angle-form {fig=g4-tlie-angle-form width=1.0}
Açı formu. (a) Negatif $x$-ekseni çıkarılmış düzlemde, $\theta \in (-\pi, \pi)$ için açının $\theta = k\pi/6$ seviye çizgileri. Her $d\theta_p$ kovektörü, $p$'den geçen ışın üzerinde $0$'dır ve çizgiler, $\lVert d\theta_p \rVert = 1/r$'nin büyük olduğu orijin yakınında sıklaşır. (b) $\theta \in (-\pi, \pi)$ için $\theta$'nın birim çember boyunca grafiği. Kesimde $2\pi$ kadar sıçrar, oysa $d\theta$ orada pürüzsüzdür.
:::

Bir kovektör alanının diferansiyel olup olmadığını test etmek için, N2'deki gibi onun eğriler boyunca integralini alırız. Bir $\gamma \colon [a, b] \to M$ eğrisi, sürekli ise ve bir $a = t_0 < t_1 < \dots < t_k = b$ bölüntüsünün her aralığında pürüzsüz ise parçalı pürüzsüzdür.

::: definition def:tlie-line-integral (Bir kovektör alanının eğrisel integrali)
$\omega$, $M$ üzerinde pürüzsüz bir kovektör alanı olsun ve $\gamma \colon [a, b] \to M$, $t_0 < \dots < t_k$ bölüntüsüyle parçalı pürüzsüz olsun. $\omega$'nın $\gamma$ boyunca eğrisel integrali şudur:
$$ \int_\gamma \omega = \sum_{m=1}^k \int_{t_{m-1}}^{t_m} \omega_{\gamma(t)}\big( \gamma'(t) \big) \, dt . $$ {#eq:tlie-line-integral}
:::

::: lean def:tlie-line-integral
:::

$\gamma$ tek bir haritada yatıyorsa @eq:tlie-covector-components şunu verir: $\omega_{\gamma(t)}(\gamma'(t)) = \sum_i \omega_i(\gamma(t)) \, (\gamma^i)'(t)$. Yani eğrisel integral, $(\omega_1, \dots, \omega_n)$ vektör alanının $\gamma$ eğrisi boyunca koordinatlardaki eğrisel integralidir (@def:line-integral-vector anlamında). Tanımdan üç kural çıkar.

1. Yönü koruyan bir parametre değişimi $\int_\gamma \omega$'yı değiştirmez, yönü ters çeviren ise işaretini değiştirir. Bu, değişken değiştirme kuralıdır, çünkü $\gamma \circ \phi$'nin hız vektörü $\phi'(s) \, \gamma'(\phi(s))$'dir.
2. $\int_\gamma df = f(\gamma(b)) - f(\gamma(a))$. Gerçekten $df(\gamma'(t)) = (f \circ \gamma)'(t)$'dir ve analizin temel teoremi bölüntünün her aralığında geçerlidir.
3. $F$ pürüzsüz bir dönüşüm ise $\int_\gamma F^*\omega = \int_{F \circ \gamma} \omega$, çünkü $(F^*\omega)(\gamma'(t)) = \omega(dF(\gamma'(t))) = \omega((F \circ \gamma)'(t))$'dir.

Dolayısıyla bir diferansiyelin, $\gamma(a) = \gamma(b)$ olan kapalı bir eğri boyunca eğrisel integrali $0$'dır.

::: proposition prop:tlie-angle-form (Açı formu bir diferansiyel değildir) {lean="none: this library has not stated it yet"}
$\mathbb{R}^2 \setminus \{0\}$ üzerinde $\omega = (-y \, dx + x \, dy)/(x^2 + y^2)$ olsun ve $\iota \colon S^1 \to \mathbb{R}^2 \setminus \{0\}$ içerme dönüşümü olsun.

1. $\omega$, @eq:tlie-closed koşulunu sağlar ve bir $\theta$ açı fonksiyonunun pürüzsüz olduğu her açık kümede $\omega = d\theta$'dır.
2. $\omega$'nın $c(t) = (\cos t, \sin t)$, $t \in [0, 2\pi]$ birim çemberi boyunca bir tam tur için eğrisel integrali $2\pi$'dir.
3. $\mathbb{R}^2 \setminus \{0\}$ üzerinde $df = \omega$ olan pürüzsüz bir $f$ fonksiyonu yoktur.
4. $S^1$ üzerindeki $\iota^*\omega$ kovektör alanının sıfırı yoktur ve $S^1$ üzerinde $df = \iota^*\omega$ olan pürüzsüz bir $f$ fonksiyonu yoktur.
:::

::: proof
1. $r^2 = x^2 + y^2$ ile $\partial_y(-y/r^2) = (y^2 - x^2)/r^4 = \partial_x(x/r^2)$. İkinci iddia @ex:tgt-polar-covectors örneğidir.
2. $c = P \circ \sigma$ ve $\sigma(t) = (1, t)$ olduğundan, 3. kural ve @ex:tlie-polar-pullback gereğince integral $\int_\sigma dt = \int_0^{2\pi} dt = 2\pi$'dir.
3. $df = \omega$ olsaydı 2. kural $\int_c \omega = f(c(2\pi)) - f(c(0)) = 0$ verirdi, bu da 2. maddeye aykırıdır.
4. $S^1$'in açı haritası bir $t \mapsto c(t)$ parametrizasyonudur ve 2. maddenin ispatı gereğince $c^*\omega = dt$'dir. Dolayısıyla her noktada $(\iota^*\omega)(\partial_t) = 1$'dir ve $\iota^*\omega$'nın sıfırı yoktur. $f$, $S^1$ üzerinde pürüzsüz bir fonksiyon olsun. $S^1$ kompakt olduğundan $f$ bir $p$ noktasında maksimum değerini alır. Açı haritasında $f \circ c$ de maksimum değerini $p$'nin açısında alır, bu yüzden türevi orada $0$'dır ve $df_p = 0$'dır. Dolayısıyla $df \ne \iota^*\omega$.
:::

Madde 4'ün ispatı daha fazlasını gösterir: kompakt bir manifoldda her fonksiyonun diferansiyelinin bir sıfırı vardır. $\iota^*\omega$ kovektör alanı, çember üzerindeki açının $d\theta$ alanıdır. @exr:tlie-angle-closed gereğince $S^1$ üzerindeki her kovektör alanı, $\iota^*\omega$'nın sabit bir katı ile bir diferansiyelin toplamıdır. Bölüm 10 bunu birinci de Rham kohomoloji grubuna dönüştürür: $H^1(S^1) \cong \mathbb{R}$.

::: check chk:tlie-covectors
1. $\mathbb{R}^2$'den $\mathbb{R}^2$'ye $F(s, t) = (s + t, st)$ dönüşümü için $F^*(x \, dy)$'nin bileşenlerini bulun.
2. $c(t) = (\cos t, \sin t)$, $t \in [0, 2\pi]$ birim çemberi için $\int_c x \, dy$ değerini hesaplayın. $x \, dy$, $\mathbb{R}^2 \setminus \{0\}$ üzerinde bir diferansiyel midir?
3. $\omega = 2xy \, dx + x^2 \, dy$, $\mathbb{R}^2$ üzerinde bir fonksiyonun diferansiyeli midir? Öyleyse fonksiyonu bulun.
:::
