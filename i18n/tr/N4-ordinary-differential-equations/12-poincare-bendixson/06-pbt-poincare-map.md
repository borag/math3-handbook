---
title: Poincaré dönüşümü ve çevrimlerin kararlılığı
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/06-pbt-poincare-map.md
source_hash: "04b31f2d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Poincaré, bir periyodik yörüngenin incelenmesini, bir doğru parçasının kendi içine dönüşümünün incelenmesine indirgedi. Yörüngenin bir noktasından geçen bir transversal üzerinde başlayan çözümleri, transversala geri dönene kadar izleyin. Her başlangıç noktasını dönüş noktasına gönderen dönüşümün sabit noktası yörüngenin noktasıdır ve oradaki türevi, yakındaki çözümlerin yörüngeye yaklaşıp yaklaşmadığına karar verir.

## Dönüş dönüşümü

$\Gamma$, periyodu $T$ olan bir periyodik yörünge olsun, $\mathbf{p} \in \Gamma$ olsun ve $L = \{ \mathbf{p} + s \mathbf{v} : |s| < \delta \}$, $\mathbf{p}$ noktasından geçen ve normali $\mathbf{n}$, $\mathbf{n} \cdot \mathbf{f}(\mathbf{p}) > 0$ olacak biçimde seçilmiş bir transversal olsun. $G(t, \boldsymbol{\eta}) = \mathbf{n} \cdot (\varphi_t(\boldsymbol{\eta}) - \mathbf{p})$ fonksiyonu $C^1$ sınıfındandır (@thm:dep-differentiable). Ayrıca $G(T, \mathbf{p}) = 0$ olur ve şu eşitsizlik geçerlidir:
$$ \partial_t G(T, \mathbf{p}) = \mathbf{n} \cdot \mathbf{f}(\mathbf{p}) > 0 . $$
Kapalı fonksiyon teoremi (@thm:implicit-function) gereğince $\mathbf{p}$ yakınında $C^1$ sınıfından bir $\tau$ fonksiyonu vardır ve $\tau(\mathbf{p}) = T$ ile $G(\tau(\boldsymbol{\eta}), \boldsymbol{\eta}) = 0$ sağlanır. Yani $\varphi_{\tau(\boldsymbol{\eta})}(\boldsymbol{\eta})$ noktası $L$'den geçen doğru üzerindedir ve $\boldsymbol{\eta}$ noktası $\mathbf{p}$'ye yakınsa bu nokta da $\mathbf{p}$'ye yakındır.

::: definition def:pbt-poincare-map (Poincaré dönüşümü)
$\Gamma$'nın $L$ üzerindeki **Poincaré dönüşümü** (Poincaré map) ya da dönüş dönüşümü, küçük $|s|$ için şu eşitlikle tanımlanan $P$ fonksiyonudur:
$$ \varphi_{\tau(\mathbf{p} + s \mathbf{v})}(\mathbf{p} + s \mathbf{v}) = \mathbf{p} + P(s) \, \mathbf{v} . $$
$\tau(\mathbf{p} + s \mathbf{v})$ sayısına *dönüş zamanı* denir.
:::

::: lean def:pbt-poincare-map
:::

$P$ fonksiyonu $C^1$ sınıfındandır ve $P(0) = 0$ olur. Küçük $s$ için $\tau$, çözümün $L$ ile karşılaştığı ilk $t > 0$ zamanıdır. Gerçekten de $\Gamma$ yörüngesi $L$ ile yalnızca $\mathbf{p}$ noktasında kesişir (@prop:pbt-one-crossing). Bu yüzden $\varepsilon \le t \le T - \varepsilon$ için $\varphi_t(\mathbf{p})$, $L$'den pozitif bir uzaklıkta kalır ve süreklilik nedeniyle $\mathbf{p}$'ye yakın $\boldsymbol{\eta}$ için $\varphi_t(\boldsymbol{\eta})$ de öyle kalır. $P$'nin sabit noktaları $L$'yi kesen periyodik yörüngelerdir ve $P^k(s)$ yinelemeleri bir çözümün ardışık kesişimleridir. @thm:pbt-monotone gereğince dönüşüm artandır: iki çözüm $L$ üzerindeki sıralarını değiştiremez.

@eq:pbt-polar için, $L$ pozitif $x$ ekseni üzerinde ve $s = r - 1$ olmak üzere, @eq:pbt-polar-solution şunu verir:
$$ P(s) = \big( 1 + ((1 + s)^{-2} - 1) e^{-4\pi} \big)^{-1/2} - 1 , \qquad P'(0) = e^{-4\pi} , $$
ve dönüş zamanı her $s$ için $2\pi$'dir. $P'(0)$ türevi çok küçüktür: bir tur, çembere olan uzaklığı $e^{-4\pi} \approx 3.5 \cdot 10^{-6}$ çarpanıyla küçültür.

## Dönüşümün türevi

$P'(0)$ türevi için $\Gamma$ yakınındaki çözümleri bilmek gerekmez, yalnızca $\Gamma$'nın kendisini bilmek yeter.

::: theorem thm:pbt-cycle-stability (Bir çevrimin kararlılığı)
$\gamma(t) = \varphi_t(\mathbf{p})$, periyodu $T$ olan bir periyodik çözüm olsun ve $P$, $\mathbf{p}$ noktasından geçen bir transversal üzerindeki Poincaré dönüşümü olsun. O zaman şu eşitlik geçerlidir:
$$ P'(0) = \exp \int_0^T \operatorname{div} \mathbf{f}(\gamma(t)) \, dt . $$ {#eq:pbt-multiplier}
$P'(0) < 1$ ise $\Gamma$ yakınında başlayan her çözüm $\Gamma$'ya yakınsar ve $\Gamma$ çeken bir limit çevrimdir. $P'(0) > 1$ ise $\Gamma$ iten bir limit çevrimdir.
:::

::: proof
$M = D_{\boldsymbol{\xi}} \varphi_T(\mathbf{p})$ olsun; bu, akışın başlangıç noktasına göre türevidir. @thm:dep-differentiable gereğince bu, $Y(0) = I$ ile $Y' = D\mathbf{f}(\gamma(t)) \, Y$ varyasyonel denkleminin çözümünün $T$ anındaki değeridir. @ex:dep-variational-velocity gereğince $\gamma'(t) = \mathbf{f}(\gamma(t))$ bu denklemi sağlar, dolayısıyla $M \mathbf{f}(\mathbf{p}) = \mathbf{f}(\gamma(T)) = \mathbf{f}(\mathbf{p})$ olur.

$\ell$, $\ell(\mathbf{v}) = 1$ ve $\ell(\mathbf{f}(\mathbf{p})) = 0$ koşullarını sağlayan doğrusal form olsun; $\mathbf{v}$ ve $\mathbf{f}(\mathbf{p})$ bağımsız olduğundan böyle bir form vardır. O zaman $\boldsymbol{\eta} = \mathbf{p} + s \mathbf{v}$ için $P(s) = \ell(\varphi_{\tau(\boldsymbol{\eta})}(\boldsymbol{\eta}) - \mathbf{p})$ olur. Zincir kuralı gereğince şu eşitlik elde edilir:
$$ P'(0) = \ell \big( \mathbf{f}(\mathbf{p}) \, D\tau(\mathbf{p}) \mathbf{v} + M \mathbf{v} \big) = \ell(M \mathbf{v}) . $$
Böylece $\mathbf{f}(\mathbf{p})$, $\mathbf{v}$ tabanında $M$ matrisi $\begin{pmatrix} 1 & \ast \\ 0 & P'(0) \end{pmatrix}$ olur ve $\det M = P'(0)$ bulunur. Liouville formülü (@thm:dep-liouville) $\det M = \exp \int_0^T \operatorname{tr} D\mathbf{f}(\gamma(t)) \, dt$ verir ve $D\mathbf{f}$'nin izi diverjanstır.

$P'(0) < 1$ olsun ve $P'(0) < k < 1$ olacak şekilde bir $k$ seçin. Küçük $|s|$ için $|P(s)| \le k |s|$ olur. Bu yüzden $P^j(s)$ yinelemeleri geometrik hızla $0$'a yakınsar ve kesişim noktalarının $\mathbf{p}$'ye uzaklığı da öyle yakınsar. İki kesişim arasında çözüm $T$'ye yakın bir süre ilerler ve akışın sürekliliği nedeniyle $\Gamma$'ya yakın kalır. $\Gamma$ yakınında başlayan bir çözüm, akışın sürekliliği ve @lem:pbt-flow-box gereğince $T$'ye yakın bir süre içinde $L$ ile $\mathbf{p}$ yakınında karşılaşır. Dolayısıyla $\Gamma$'ya yakınsar. $\Gamma$ yakınında başka bir periyodik yörünge yoktur, çünkü böyle bir yörünge $P$'nin ikinci bir sabit noktasını verirdi. $P'(0) > 1$ için bunu $-\mathbf{f}$'ye uygulayın; onun Poincaré dönüşümü $P^{-1}$'dir.
:::

$P'(0)$ sayısı $\mathbf{p}$ ya da $L$ seçimine bağlı değildir, çünkü @eq:pbt-multiplier eşitliğinin sağ tarafı bağlı değildir. $M$ matrisi, $\gamma$ boyunca varyasyonel denklemin monodromi matrisidir; bu, katsayıları $T$-periyodik olan bir doğrusal sistemdir. Özdeğerleri @def:lvar-floquet-multiplier tanımındaki Floquet çarpanlarıdır ve ispat bunların yörünge boyunca yöndeki $1$ ile $P'(0)$ olduğunu gösterir. $P'(0) \ne 1$ ise periyodik yörünge *hiperboliktir*.

@eq:pbt-polar için diverjans $2 - 4r^2$'dir; bu, birim çember üzerinde $-2$ eder ve @eq:pbt-multiplier yine $P'(0) = e^{-4\pi}$ verir. @eq:pbt-annulus sistemindeki halka için integral $-14.066$'dır. $\mu = 1$ olan van der Pol çevrimi için, $\operatorname{div} \mathbf{f} = \mu (1 - x^2)$ olduğundan integral $-7.059$ olur ve $P'(0) \approx 8.6 \cdot 10^{-4}$ bulunur (@fig:pbt-poincare-map). Diverjansın negatif olduğu yerde daha çok zaman geçiren bir çevrim daha hızlı çeker. $P'(0) = 1$ olduğunda test başarısız olur; @exr:pbt-semistable alıştırmasındaki yarı kararlı çevrimde olduğu gibi.

## Liénard teoremi

Liénard 1928'de, van der Pol çevrimini de içeren bir denklem sınıfı için bu çevrimin tek olduğunu ispatladı. Sonucu ifade ediyoruz; [@hirsch2013, Bölüm 12], @sec:pbt-trapping kısmındaki $\alpha \mapsto \beta$ dönüşümünü @prop:pbt-van-der-pol önermesindeki gibi enerji tahminleriyle inceleyen bir ispat verir.

::: proposition prop:pbt-lienard (Liénard teoremi)
$x'' + g(x) x' + h(x) = 0$ denklemini ele alın. Burada $g$ ve $h$, $\mathbb{R}$ üzerinde $C^1$ sınıfındandır, $h$ tek fonksiyondur ve $x > 0$ için $h(x) > 0$ olur, $g$ ise çift fonksiyondur. $G(x) = \int_0^x g$ olsun ve $G$'nin tek bir pozitif sıfırı $a$ olduğunu, $(0, a)$ üzerinde $G < 0$ olduğunu, $(a, \infty)$ üzerinde $G$'nin pozitif ve artan olduğunu ve $G(x) \to \infty$ olduğunu varsayın. O zaman sistemin tek bir periyodik yörüngesi vardır ve bu yörünge, $\mathbf{0}$ denge noktası dışındaki her yörüngeyi çeker.
:::

Van der Pol denkleminde $g(x) = \mu (x^2 - 1)$, $h(x) = x$, $G(x) = \mu (x^3/3 - x)$ ve $a = \sqrt3$ olur. Bu yüzden her $\mu > 0$ için çevrimi tektir ve $\mathbf{0}$ dışındaki her çözüm ona yakınsar.

::: figure fig:pbt-poincare-map {fig=n4-pbt-poincare-map panels=2 width=1.0}
$\mu = 1$ olan van der Pol sisteminin pozitif $x$ ekseni üzerindeki Poincaré dönüşümü, @alg:pbt-poincare-map ile hesaplanmıştır. (a) $P$'nin grafiği ve köşegen; sabit nokta $s^* = 2.0086$'dır ve $P'(s^*) \approx 8.6 \cdot 10^{-4}$ olur. Basamaklar $s = 0.2$'den başlayan yinelemeleri gösterir. (b) Düzlemdeki karşılık gelen yörünge.
:::

## Dönüşümün hesaplanması

Dönüşüm, çözümler kesite geri dönene kadar izlenerek hesaplanır. Dönüş noktası, bir adım boyunca $\mathbf{n} \cdot (\mathbf{x} - \mathbf{p})$ fonksiyonunun sıfırıdır ve kiriş yöntemi onu son adımın büyüklüğünü ayarlayarak bulur.

::: algorithm alg:pbt-poincare-map (Bir kesite tek dönüş)
1. girdi: $\mathbf{f}$ alanı, kesitin bir $\mathbf{p}$ noktası ve bir $\mathbf{v}$ yönü, bir $s$ parametresi, bir $h > 0$ adımı ve $N$ adım sayısı
2. $\mathbf{n} \leftarrow (-v_2, v_1)$, $g(\mathbf{x}) = \mathbf{n} \cdot (\mathbf{x} - \mathbf{p})$, $\mathbf{x} \leftarrow \mathbf{p} + s \mathbf{v}$, $t \leftarrow 0$
3. $\sigma \leftarrow$ $\mathbf{n} \cdot \mathbf{f}(\mathbf{x})$'in işareti; bu $0$ ise hatayla durun
4. $N$ kez tekrarlayın:
5. $\quad$ $\mathbf{y} \leftarrow$ $\mathbf{x}$'ten başlayarak $h$ büyüklüğünde @alg:foe-rk4 ile bir adım
6. $\quad$ $\sigma g(\mathbf{x}) < 0 \le \sigma g(\mathbf{y})$ ise: $\mathbf{x}$'ten $\theta$ büyüklüğünde bir adımdan sonra $g = 0$ olacak şekilde bir $\theta \in (0, h]$ değerini, $0$ ve $h$ ile başlatılan kiriş yöntemiyle bulun; son noktanın parametresini ve $t + \theta$ zamanını döndürün
7. $\quad$ $\mathbf{x} \leftarrow \mathbf{y}$, $t \leftarrow t + h$
8. hatayla durun: dönüş yok
:::

Adım 6'daki test, $g = 0$ olan başlangıcı atlar ve yalnızca ilk kesişimin yönündeki kesişimleri sayar. `poincare` adlı Go paketinin `Return` fonksiyonu algoritmayı izler.

```go file=examples/N4/poincare/poincare.go region=return
x := c.Point(s)
fx := f(0, x)
sigma := -c.V[1]*fx[0] + c.V[0]*fx[1]
if sigma == 0 {
    return 0, 0, ErrTangent
}
sigma = math.Copysign(1, sigma)
t := 0.0
for k := 0; k < maxSteps; k++ {
    y := rk.RK4(f, 0, x, h)
    g0, g1 := sigma*c.side(x), sigma*c.side(y)
    if g0 < 0 && g1 >= 0 {
        // secant method for the step theta with side = 0
        a, b := 0.0, h
        ga, gb := g0, g1
        z := y
        for it := 0; it < 50 && math.Abs(gb) > 1e-14; it++ {
            th := b - gb*(b-a)/(gb-ga)
            z = rk.RK4(f, 0, x, th)
            a, ga = b, gb
            b, gb = th, sigma*c.side(z)
        }
        return c.coord(z), t + b, nil
    }
    x = y
    t += h
}
return 0, 0, ErrNoReturn
```

$P$'nin bir sabit noktası $P(s) - s$ fonksiyonunun sıfırıdır ve `Cycle` fonksiyonu onu kiriş yöntemiyle bulur. Kutupsal sistem için paketin testleri $P(s)$'i yukarıdaki formülden $10^{-8}$ doğrulukla, $e^{-4\pi}$ çarpanını ise $\%0.1$ doğrulukla bulur. $\mu = 1$ olan van der Pol sistemi için $(2.0086, 0)$ noktasından geçen çevrimi $6.6633$ periyoduyla bulurlar ve $P$'nin bir fark bölümü $\log P'(s^*) \approx -7.06$ verir; bu, @eq:pbt-multiplier eşitliğinin $-7.059$ değeriyle uyuşur.

## Gevşeme salınımları

Küçük $\mu$ için van der Pol çevrimi yarıçapı $2$ olan çembere yakındır ve periyodu $2\pi$'ye yakındır. Büyük $\mu$ için biçimi değişir. Liénard düzleminde $y = \mu w$ ve $F(x) = \mu \hat F(x)$ yazın; burada $\hat F(x) = x^3/3 - x$ olsun. O zaman şu sistem elde edilir:
$$ x' = \mu \big( w - \hat F(x) \big) , \qquad w' = -x / \mu . $$
$w = \hat F(x)$ eğrisinden uzakta $x$ değişkeni $\mu$ mertebesinde bir hızla hızlı hareket eder, $w$ ise $1/\mu$ mertebesinde bir hızla yavaş hareket eder. Dolayısıyla çözüm eğriye yatay olarak sıçrar ve sonra $|x| \ge 1$ olan dış kollarından biri boyunca sürünür; $x = \pm 1$ noktasındaki bir dirseğe ulaşınca öbür kola sıçrar. $(1, -\frac23)$ dirseğinden yapılan sıçrama $x = -2$ noktasına iner, çünkü $\hat F(-2) = -\frac23$ olur. $w = \hat F(x)$ kolunda $w' = (x^2 - 1) x' = -x/\mu$ olur, dolayısıyla $x = 2$'den $x = 1$'e sürünme süresi şudur:
$$ \mu \int_1^2 \frac{x^2 - 1}{x} \, dx = \mu \Big( \frac32 - \ln 2 \Big) . $$
İki kol $T \approx (3 - 2\ln 2) \mu \approx 1.614 \mu$ periyodunu verir ve genlik $2$'ye yakın kalır. Ani boşalmalarla biten bu tür yavaş birikimlere *gevşeme salınımları* (relaxation oscillations) denir; van der Pol bunları kalp atışını modellemek için kullandı. @fig:pbt-relaxation, $\mu = 10$ için çevrimi ve $x(t)$ çözümünü gösterir; hesaplanan periyot $19.08$'dir. Baş terim olan $16.14$, yaklaşık $3$ kadar eksik kalır. Açılımın bir sonraki terimi $7.014 \, \mu^{-1/3}$'tür; bu terim dirseklerin yakınında geçen süreden gelir ve tahmini $19.4$'e getirir.

::: figure fig:pbt-relaxation {fig=n4-pbt-relaxation panels=2 width=1.0}
$\mu = 10$ olan van der Pol denkleminin gevşeme salınımları. (a) $x$ ve $w = y / \mu$ düzlemindeki çevrim (vurgu renginde), $w = x^3/3 - x$ kübiğinin (kesikli) dış kollarını izler ve dirseklerde karşıya sıçrar. (b) $x(t)$ çözümü sürünür ve sıçrar; periyot $19.08$'dir.
:::

::: check chk:pbt-poincare-map
1. Bir çevrim için $P'(0) = 0.2$ olsun. Yakındaki bir çözümün uzaklığının $10^{-6}$ katına inmesi için yaklaşık kaç tur gerekir?
2. $\mathbf{x}' = J \nabla H$ biçimindeki bir Hamilton sisteminin kapalı bir yörüngesi için $\int_0^T \operatorname{div} \mathbf{f}(\gamma(t)) \, dt$ kaçtır?
3. $\mu = 5$ için $(3 - 2\ln 2)\mu$ ile tahmin edilen periyodu hesaplayın ve hesaplanan $11.61$ ile karşılaştırın.
:::
