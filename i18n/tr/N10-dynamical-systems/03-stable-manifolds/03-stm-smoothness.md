---
title: Pürüzsüzlük
source: content/N10-dynamical-systems/03-stable-manifolds/03-stm-smoothness.md
source_hash: "5a71849c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:stm-unstable-manifold içindeki grafik Lipschitz'tir, ama bir $C^1$ dönüşümün $C^1$ kararsız manifoldu olmalıdır ve bu manifold $p$ noktasında $E^u$'ya teğet olmalıdır. Bunu ispatlamak için $f$'nin noktaların yanında teğet düzlemlere de etki etmesini sağlarız. $Df(x)$ türevi, kararsız koni içindeki bir düzlemi aynı koni içindeki başka bir düzleme götürür ve bu etki de bir büzülmedir. Argüman, bir parametreye bağlı büzülmeler hakkında bir lemma ister.

::: theorem thm:stm-smooth (Pürüzsüz kararsız manifoldlar)
@thm:stm-unstable-manifold içinde $\sigma$ dönüşümü $C^1$ sınıfındadır ve $D\sigma(0) = 0$ olur. Dolayısıyla yerel kararsız küme, $p$ noktasında $E^u$'ya teğet bir $C^1$ disktir. $f$ dönüşümü $C^k$ sınıfındaysa, $1 \le k \le \infty$, $\sigma$ da $C^k$ sınıfındadır. Aynısı yerel kararlı küme için de geçerlidir: bu küme, $p$ noktasında $E^s$'ye teğet bir $C^k$ disktir.
:::

$W^u_{B_r}(p)$ kümesine $p$'nin *yerel kararsız manifoldu* $W^u_{\mathrm{loc}}(p)$ denir ve $W^s_{\mathrm{loc}}(p) = W^s_{B_r}(p)$ kümesi onun yerel kararlı manifoldudur. @thm:stm-unstable-manifold gereğince $W^u_{\mathrm{loc}}(p)$ içindeki geri yörüngeler $p$'ye yakınsar, bu yüzden @prop:stm-global uygulanır ve
$$ W^u(p) = \bigcup_{k \ge 0} f^k\big( W^u_{\mathrm{loc}}(p) \big) , \qquad W^s(p) = \bigcup_{k \ge 0} f^{-k}\big( W^s_{\mathrm{loc}}(p) \big) . $$ {#eq:stm-global-manifolds}
Her $f^k(W^u_{\mathrm{loc}}(p))$, boyutu $E^u$'nun boyutuna eşit bir $C^k$ disktir ve her biri bir öncekini içerir. Birleşim, N4'teki gibi, $p$'nin *kararsız manifoldu*dur. Bu manifold, $E^u$'nun, türevi birebir olan pürüzsüz bir dönüşüm altındaki birebir görüntüsüdür; ama kendine istendiği kadar yakın bir biçimde geri dönebilir, bu yüzden kapalı bir alt küme ya da bir grafik olmak zorunda değildir.

## Lif büzülmeleri

::: lemma lem:stm-fiber-contraction (Lif büzülmeleri)
$X$ ve $Y$ tam metrik uzaylar olsun. $T \colon X \to X$, sabit noktası $x^*$ olan bir büzülme olsun. $S \colon X \times Y \to Y$ dönüşümü, her $x, y, y'$ için $d(S(x, y), S(x, y')) \le \kappa \, d(y, y')$ eşitsizliğini $\kappa < 1$ ile sağlasın. $y^*$, $S(x^*, \cdot)$ dönüşümünün sabit noktası olsun ve $x \mapsto S(x, y^*)$ dönüşümünün $x^*$ noktasında sürekli olduğunu varsayalım. O zaman $\Phi(x, y) = (T(x), S(x, y))$ dönüşümünün her yörüngesi $(x^*, y^*)$ noktasına yakınsar.
:::

::: proof
$(x_k, y_k) = \Phi^k(x_0, y_0)$ olsun, yani $x_k \to x^*$. $e_k = d(y_k, y^*)$ ve $\eta_k = d(S(x_k, y^*), S(x^*, y^*))$ olsun; $\eta_k$ değeri $0$'a yakınsar. Üçgen eşitsizliğiyle
$$ e_{k+1} \le d\big( S(x_k, y_k), S(x_k, y^*) \big) + d\big( S(x_k, y^*), y^* \big) \le \kappa e_k + \eta_k . $$
Böylece $e_k \le e_0 + \sup_j \eta_j / (1 - \kappa)$ sınırlıdır. $e = \limsup e_k$ alındığında eşitsizlik $e \le \kappa e$ verir, yani $e = 0$ olur.
:::

Lemma, $\Phi$'nin $X \times Y$ üzerinde bir büzülme olmasını istemez. Zaten $\Phi$ bir büzülme olmayabilir, çünkü $S$, $x$'e yalnızca sürekli olacak biçimde bağlı olabilir.

## Pürüzsüzlüğün ispatı

::: proof (@thm:stm-smooth teoreminin $k = 1$ için ispatı)
@thm:stm-unstable-manifold teoreminin ispatındaki $\tilde f = A + \tilde F$ dönüşümünü alın. @prop:hgr-cutoff ispatına göre $\tilde F$ dönüşümü $C^1$ sınıfındadır, $\lVert D\tilde F(x) \rVert \le \delta$ sağlanır ve $D\tilde F$ bir yuvarın dışında sıfır olur, bu yüzden düzgün süreklidir. $\sigma^*$ dönüşümünün $C^1$ olduğunu göstermek yeterlidir.

*Düzlemler.* $L$, $\lVert P \rVert \le 1$ olan doğrusal $P \colon E^u \to E^s$ dönüşümlerinin kümesi olsun ve $E$, $\lVert E \rVert \le \delta$ olan doğrusal bir dönüşüm olsun. @lem:stm-graph-image ispatı $F$'nin sınırlılığını yalnızca son cümlesinde kullanır. $f$ yerine $A + E$ doğrusal dönüşümüne uygulandığında, $A + E$ dönüşümünün $P \in L$ dönüşümünün grafiğini doğrusal bir dönüşümün grafiği üzerine götürdüğünü gösterir. Bu dönüşümü $(A + E)_* P \in L$ ile yazarız. @prop:stm-global-graph ispatındaki kestirim, $E^u$'nun birim yuvarı üzerinde alındığında $\lVert (A + E)_* P - (A + E)_* Q \rVert \le (\lambda + 2\delta) \lVert P - Q \rVert$ verir.

*Lif büzülmesi.* $\Lambda$, $E^u$'dan $L$'ye giden sürekli dönüşümlerin düzgün uzaklıkla oluşturulan uzayı olsun. Bu uzay tamdır. $\sigma \in \Sigma$ ve $P \in \Lambda$ için şunu tanımlayın:
$$ S(\sigma, P)(c) = D\tilde f(x)_* \, P(a) , \qquad a = g^{-1}(c) , \quad x = a + \sigma(a) , $$ {#eq:stm-plane-transform}
Burada $g$, $\sigma$ için @lem:stm-graph-image içindeki dönüşümdür. Böylece $S$, $\sigma$ grafiğinin $x$ noktasındaki düzlemi $f(x)$ noktasındaki bir düzleme taşır. $S$, $P$ bakımından $\lambda + 2\delta$ sabitiyle bir büzülmedir. $\sigma$ bakımından süreklidir: $\sigma, \tau \in \Sigma$ için iki $g$ dönüşümü en çok $\delta d(\sigma, \tau)$ kadar farklıdır, dolayısıyla @lem:stm-graph-image gereğince tersleri en çok $\mu^{-1} \delta d(\sigma, \tau)$ kadar farklıdır ve $D\tilde F$ düzgün süreklidir. @lem:stm-fiber-contraction gereğince, $\Phi(\sigma, P) = (\Gamma\sigma, S(\sigma, P))$ dönüşümü altında $(0, 0)$ noktasının yörüngesi $(\sigma^*, P^*)$ noktasına yakınsar.

*Türevler.* $(\sigma_j, P_j) = \Phi^j(0, 0)$ olsun. $\sigma_j$ dönüşümünün $C^1$ olduğunu ve $D\sigma_j = P_j$ eşitliğini tümevarımla gösteririz. Bu, $j = 0$ için doğrudur. Önermenin $j$ için doğru olduğunu varsayalım. $g(a) = \tilde f_u(a + \sigma_j(a))$ dönüşümünün türevi $A_u + D\tilde F_u(x)(I + P_j(a))$'dır. Bu türev tersinirdir, çünkü $\lVert A_u^{-1} D\tilde F_u(x)(I + P_j(a)) \rVert \le \lambda \delta < 1$. Böylece @thm:bder-inverse-function gereğince $g^{-1}$ dönüşümü $C^1$ sınıfındadır ve $\sigma_{j+1} = \tilde f_s \circ (I + \sigma_j) \circ g^{-1}$ dönüşümü de $C^1$ sınıfındadır. Grafiği $\tilde f(\text{grafik } \sigma_j)$ kümesidir. Bu grafiğin $\tilde f(x)$ noktasındaki teğet düzlemi, $x$ noktasındaki teğet düzlemin $D\tilde f(x)$ altındaki görüntüsüdür ve bu düzlem $P_j(a)$ grafiğidir. Böylece @eq:stm-plane-transform gereğince $D\sigma_{j+1} = P_{j+1}$ olur.

Dolayısıyla $\sigma_j \to \sigma^*$ ve $D\sigma_j \to P^*$ düzgün yakınsar. Türevleri düzgün yakınsayan $C^1$ dönüşümlerin düzgün limiti $C^1$ sınıfındadır ve türevi, türevlerin limitidir. Bu, @prop:nsp-derivative-limit önermesidir ve ortalama değer eşitsizliğine dayanan ispatı birçok değişkende de işler. Böylece $\sigma^*$ dönüşümü $C^1$ sınıfındadır ve $D\sigma^* = P^*$ olur. $c = 0$ için $x = 0$ ve $D\tilde f(0) = A$ olur, dolayısıyla $P^*(0) = A_* P^*(0) = A_s P^*(0) A_u^{-1}$. $P \mapsto A_s P A_u^{-1}$ dönüşümünün sabiti $\lambda^2 < 1$'dir, bu yüzden tek sabit noktası $0$'dır ve $D\sigma^*(0) = 0$ olur.
:::

$k \ge 2$ için, $k$ mertebesine kadar olan türevler başka lifler olarak eklenir. Her birine, sabiti $\lambda^{k}$ ve daha alçak mertebeden türevleri içeren bir büzülme etki eder. Ayrıntılar [@hirsch1977] ve [@palis1982] kaynaklarındadır. Sonucu ispatsız kullanırız. Kararlı manifold için bütün bunları $f^{-1}$'e uygulayın.

Bir boyutlu bir kararsız manifold @thm:stm-smooth teoreminden yararlanılarak hesaplanabilir. $p$ yakınında, kararsız özvektör $v$'ye teğet bir eğridir. Bu yüzden $p + s_0 v$ noktasından $f(p + s_0 v)$ noktasına giden kısa bir doğru parçası ona $O(s_0^2)$ kadar yakın durur. Bu *temel doğru parçası*nın yinelemeleri, @eq:stm-global-manifolds gereğince, $W^u(p)$'nin $v$ tarafındaki dalını örter. Dışarı itildikçe hata küçülür, çünkü bir farkın kararlı kısmı büzülür.

::: algorithm alg:stm-unstable (Bir kararsız manifold dalı)
1. girdi: düzlemsel bir $f$ dönüşümü, kararsız özdeğeri $\mu$ ve birim özvektörü $v$ olan bir $p$ eyeri, bir başlangıç değeri $s_0$, bir nokta aralığı $h$, bir parça sayısı $m$; $\mu < 0$ ise $f$ yerine $f \circ f$ alın
2. $a \leftarrow p + s_0 v$, $b \leftarrow f(a)$ olsun ve $t \in [0, 1]$ için $z(t) = a + t(b - a)$ olsun
3. $k = 0, \dots, m - 1$ için: $f^k(z(0))$ ve $f^k(z(1))$ değerlerini hesaplayın; $|f^k(z(t_0)) - f^k(z(t_1))| > h$ olduğu sürece her $[t_0, t_1]$ parametre aralığını ikiye bölün; $f^k(z(t))$ noktalarını $t$ sırasıyla ekleyin
4. kırık çizgiyi döndürün; bu çizgi $a$'dan başlayıp $a$'dan geçen $W^u(p)$ dalı boyunca uzanır
:::

```go file=examples/N10/manifold/manifold.go region=unstable
a := Vec{p[0] + s0*v[0], p[1] + s0*v[1]}
b := g(a)
seg := func(t float64) Vec { return Vec{a[0] + t*(b[0]-a[0]), a[1] + t*(b[1]-a[1])} }
iter := func(z Vec, k int) Vec {
    for i := 0; i < k; i++ {
        z = g(z)
    }
    return z
}
curve := []Vec{a}
for k := 0; k < pieces; k++ {
    // stack of parameter intervals, processed left to right
    type item struct {
        t0, t1 float64
        z0, z1 Vec
        depth  int
    }
    z0, z1 := iter(seg(0), k), iter(seg(1), k)
    stack := []item{{0, 1, z0, z1, 0}}
    for len(stack) > 0 {
        it := stack[len(stack)-1]
        stack = stack[:len(stack)-1]
        if Dist(it.z0, it.z1) > h && it.depth < maxDepth {
            tm := (it.t0 + it.t1) / 2
            zm := iter(seg(tm), k)
            stack = append(stack, item{tm, it.t1, zm, it.z1, it.depth + 1},
                item{it.t0, tm, it.z0, zm, it.depth + 1})
            continue
        }
        curve = append(curve, it.z1)
    }
}
return curve, nil
```

Parçalar tam olarak birleşir, çünkü bir parçanın son noktası $f^k(b)$, sonraki parçanın ilk noktası $f^{k+1}(a)$'dır. Her yeni nokta $f$'nin $k$ kez hesaplanmasına mal olur, bu yüzden $k$-inci parçanın maliyeti $k$ ile ve parçanın uzunluğuyla artar. Paket yöntemi @prop:stm-parabola önermesindeki dönüşümün tersi üzerinde kontrol eder ve bu dönüşümün $y = x^2$ kararsız manifoldunu $10^{-6}$ hassasiyetle bulur. Yöntemi Hénon dönüşümü üzerinde de kontrol eder; orada örneklenen noktaların görüntüleri eğriye en çok $3 \cdot 10^{-3}$ uzaklıktadır. @fig:stm-opening bu yolla çizildi.

::: check chk:stm-smoothness
1. $E = 0$ için $A_* P = A_s P A_u^{-1}$ olduğunu gösterin ve $(A_*)^j P$ yinelemelerini bulun.
2. @alg:stm-unstable algoritması, $\mu < 0$ olduğunda neden $f \circ f$ kullanır?
3. $y = x^2$ parabolü, @eq:stm-parabola-map dönüşümünün kararlı manifoldudur. Onun $0$ noktasında $E^s$'ye teğet olduğunu doğrudan kontrol edin ve global kararsız manifoldu verin.
:::
