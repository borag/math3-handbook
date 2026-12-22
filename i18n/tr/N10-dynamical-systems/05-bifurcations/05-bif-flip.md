---
title: Flip çatallanması
source: content/N10-dynamical-systems/05-bifurcations/05-bif-flip.md
source_hash: "88455ece"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çarpan $-1$ olduğunda sabit nokta kaybolmaz: orada $f(x) - x$ fonksiyonunun türevi $-2$'dir, bu yüzden kapalı fonksiyon teoremine göre sabit nokta $\mu$ değiştikçe devam eder. Değişen şey ikinci yinelemedir. Sabit nokta, $f^2$'nin de bir sabit noktasıdır; oradaki çarpanı $\lambda^2$'dir ve bu çarpan $1$'den geçer. Bu noktadan $f^2$'nin bir sabit nokta çifti ayrılabilir. Bu noktalar $f$ tarafından sabitlenmez, bu yüzden periyodu $2$ olan bir çevrim oluştururlar. Bu kısım, bunun üç türev üzerindeki bir koşul altında gerçekleştiğini ispatlar ve sonucu lojistik dönüşüme uygular.

::: definition def:bif-flip (Flip çatallanması)
$f(x, \mu)$, $\mu$'ye sürekli olarak bağlı bir $p(\mu)$ sabit noktası olan bir dönüşüm ailesi olsun. $f_{\mu_0}$ dönüşümünün $p(\mu_0)$ noktasında çarpanı $-1$ ise ve şu koşul sağlanıyorsa, aile $\mu_0$ değerinde bir **flip çatallanması** (flip bifurcation) gösterir. $\mu_0$'ın bir tarafında periyodu $2$ olan bir çevrim vardır ve bu çevrim $\mu \to \mu_0$ iken $p(\mu_0)$ noktasına büzülür. Öbür tarafta $p(\mu_0)$ yakınında böyle bir çevrim yoktur. Buna **periyot ikilenmesi çatallanması** da denir.
:::

## Teorem

Sabit noktayı $0$'a taşıyın, böylece her $\mu$ için $f(0, \mu) = 0$ olsun, ve $\lambda(\mu) = f_x(0, \mu)$ olsun. Çatallanmayı belirleyen katsayı şudur:
$$ c = \frac14 f_{xx}(0, 0)^2 + \frac16 f_{xxx}(0, 0) . $$ {#eq:bif-flip-coefficient}
$f(x, 0) = -x + ax^2 + bx^3 + O(x^4)$ ise $c = a^2 + b$ olur. Bu, @eq:bif-flip-normal normal biçiminin katsayısıdır. Bileşke alınınca şu bulunur:
$$ f(f(x, 0), 0) = x - 2(a^2 + b) x^3 + O(x^4) = x - 2c x^3 + O(x^4) , $$ {#eq:bif-flip-second}
çünkü $f(y) = -y + ay^2 + by^3 + \cdots$ ifadesinde $y = -x + ax^2 + bx^3 + \cdots$ alınırsa, $-y$ terimi $x - ax^2 - bx^3$, $ay^2$ terimi $ax^2 - 2a^2 x^3$, $by^3$ terimi $-bx^3$ verir.

::: theorem thm:bif-flip (Flip çatallanması)
$f(x, \mu)$, $\mathbb{R}$ üzerinde her $\mu$ için $f(0, \mu) = 0$ olan $C^4$ sınıfından bir dönüşüm ailesi olsun. $\lambda(\mu) = f_x(0, \mu)$ için $\lambda(0) = -1$ ve $\lambda'(0) \ne 0$ olsun ve @eq:bif-flip-coefficient içinde $c \ne 0$ olsun. O zaman öyle $\varepsilon > 0$ ve $\mu_0 > 0$ vardır ki $0 < |\mu| < \mu_0$ için $0$ noktası $f_\mu$'nün $(-\varepsilon, \varepsilon)$ içindeki tek sabit noktasıdır ve:

1. $\lambda'(0)\mu/c < 0$ ise $f_\mu$'nün $(-\varepsilon, \varepsilon)$ içinde periyodu $2$ olan tek bir çevrimi vardır. Bu çevrimin $x_1 < 0 < x_2$ noktaları $x_i^2 = -\lambda'(0)\mu/c \, (1 + o(1))$ eşitliğini sağlar ve çarpanı şudur:
$$ (f_\mu^2)'(x_i) = 1 - 4c x_i^2 (1 + o(1)) = 1 + 4\lambda'(0)\mu \, (1 + o(1)) , $$ {#eq:bif-flip-multiplier}
dolayısıyla çevrim $c > 0$ ise çeker, $c < 0$ ise iter;
2. $\lambda'(0)\mu/c > 0$ ise $f_\mu$'nün $(-\varepsilon, \varepsilon)$ içinde periyodu $2$ olan bir çevrimi yoktur.
:::

::: proof
$f_x(0, 0) = -1$ olduğundan, $(0, 0)$ yakınındaki $(x, \mu)$ için $f(x, \mu) - x = x \int_0^1 (f_x(sx, \mu) - 1) \, ds$ yazılır ve integral $-2$'ye yakındır. Demek ki $0$ yakınında tek sabit nokta $0$'dır. $f^2(x, \mu) = f(f(x, \mu), \mu)$ olsun. Bu, $f^2(0, \mu) = 0$ olan $C^4$ sınıfından bir fonksiyondur. Şunu tanımlayın:
$$ G(x, \mu) = \frac{f^2(x, \mu) - x}{x} = \int_0^1 \big( f^2_x(sx, \mu) - 1 \big) \, ds , $$
bu fonksiyon $C^3$ sınıfındandır. $0$ yakınındaki $x \ne 0$ için $G(x, \mu) = 0$ eşitliği ancak ve ancak $x$, $f_\mu^2$'nin $f_\mu$ tarafından sabitlenmeyen bir sabit noktası, yani periyodu $2$ olan bir çevrimin bir noktası ise sağlanır. Zincir kuralına göre $f^2_x(0, \mu) = \lambda(\mu)^2$ olduğundan şunlar bulunur:
$$ G(0, \mu) = \lambda(\mu)^2 - 1 , \qquad G_\mu(0, 0) = 2\lambda(0)\lambda'(0) = -2\lambda'(0) \ne 0 . $$
@eq:bif-flip-second gereğince $G(x, 0) = -2cx^2 + O(x^3)$ olur, yani $G_x(0, 0) = 0$ ve $G_{xx}(0, 0) = -4c$.

@thm:bder-implicit-function gereğince $G$'nin $(0, 0)$ yakınındaki sıfırları, $m(0) = 0$ olan $\mu = m(x)$ biçiminde bir $C^3$ eğrisi oluşturur. @thm:bif-hopf ispatındaki gibi $m'(0) = 0$ ve $m''(0) = -G_{xx}/G_\mu = -2c/\lambda'(0)$ olur, dolayısıyla şu bulunur:
$$ m(x) = kx^2 + O(x^3) , \qquad k = -\frac{c}{\lambda'(0)} . $$
$(-\delta, 0)$ ve $(0, \delta)$ aralıklarının her birinde $m$ kesin monotondur ve değerleri $k$'nin işaretindedir. $\mu$ öbür işaretteyse $G(\cdot, \mu)$ fonksiyonunun $0$ yakınında $x \ne 0$ için sıfırı yoktur; bu, 2. maddeyi verir. $k$ ile aynı işaretli küçük $\mu$ için $(-\delta, 0)$ içinde tek bir $x_1$ sıfırı ve $(0, \delta)$ içinde tek bir $x_2$ sıfırı vardır ve $x_i^2 = (\mu/k)(1 + o(1))$ olur. $0$ yakınındaki periyodu $2$ olan bir çevrimin iki farklı noktası vardır, ikisi de $G$'nin sıfırıdır ve $f(x, \mu) = -x(1 + o(1))$ olduğundan $f_\mu$ her birini $0$'ın öbür tarafına gönderir. Demek ki tek çevrim $\{ x_1, x_2 \}$ çevrimidir. Bu, çarpan dışında 1. maddeyi ispatlar.

$G$'nin bir sıfırında $f^2_x = 1 + G + xG_x = 1 + xG_x$ olur. $G(x, m(x)) = 0$ eşitliğinin türevi alınırsa $G_x = -G_\mu \, m'(x) = -(-2\lambda'(0) + o(1))(2kx + O(x^2)) = -4cx(1 + o(1))$ bulunur. Böylece $f^2_x(x_i, \mu) = 1 - 4cx_i^2(1 + o(1))$ olur ve çarpan çevrimin iki noktasında aynıdır (@prop:orb-cycle-derivative). $x_i^2 = -\lambda'(0)\mu/c \, (1 + o(1))$ yazılınca @eq:bif-flip-multiplier içindeki ikinci biçim bulunur.
:::

$0$ sabit noktasının çarpanı $\lambda(\mu) = -1 + \lambda'(0)\mu + o(\mu)$ olduğundan nokta, $\lambda'(0)\mu < 0$ iken iten, $\lambda'(0)\mu > 0$ iken çekendir. $c > 0$ ise çevrim $0$'ın iten olduğu tarafta bulunur ve çekendir: flip süperkritiktir ve çeken bir sabit nokta kararlılığını periyodu iki katı olan çeken bir çevrime devreder. $c < 0$ ise iten bir çevrim çeken sabit noktayı çevreler ve ona doğru büzülür: flip subkritiktir.

## Lojistik dönüşüm

::: proposition prop:bif-logistic-flip (Lojistik dönüşümün ilk flipi)
$f_\mu(x) = \mu x(1 - x)$ lojistik ailesi, $\mu = 3$ değerinde, $p_3 = \frac23$ sabit noktasında süperkritik bir flip çatallanması gösterir. $\mu$, $3$'ün biraz üstündeyken periyodu $2$ olan yeni çevrim çeker, noktaları $p_\mu = 1 - 1/\mu$ sabit noktasına $\frac13\sqrt{\mu - 3} \, (1 + o(1))$ uzaklıktadır ve çarpanı $1 - 4(\mu - 3)(1 + o(1))$'dür.
:::

::: proof
$x = p_\mu + y$ ve $\nu = \mu - 3$ alalım. $\mu p_\mu(1 - p_\mu) = p_\mu$ ve $\mu(1 - 2p_\mu) = 2 - \mu$ olduğundan şu bulunur:
$$ g(y, \nu) = f_\mu(p_\mu + y) - p_\mu = (2 - \mu) y - \mu y^2 = -(1 + \nu) y - (3 + \nu) y^2 . $$
Böylece $g(0, \nu) = 0$, $\lambda(\nu) = -1 - \nu$ ve $\lambda'(0) = -1$, $g_{yy}(0, 0) = -6$ ve $g_{yyy} = 0$ olur. Dolayısıyla $c = \frac14 \cdot 36 = 9 > 0$ ve @thm:bif-flip uygulanır. $\lambda'(0)\nu/c = -\nu/9$ olduğundan çevrim $\nu > 0$ için vardır, $y_i^2 = \frac{\nu}{9}(1 + o(1))$ olur ve çarpanı $1 + 4\lambda'(0)\nu(1 + o(1)) = 1 - 4\nu(1 + o(1))$'dür.
:::

Lojistik dönüşümde her şey açık biçimde bellidir. @ex:orb-logistic-two-cycle örneğinde çevrim şu noktalardan oluşur:
$$ q_{1,2} = \frac{(\mu + 1) \mp \sqrt{(\mu + 1)(\mu - 3)}}{2\mu} , $$
bu noktalar orta noktaları $(\mu + 1)/(2\mu)$'ye $\sqrt{(\mu + 1)(\mu - 3)}/(2\mu)$ uzaklıktadır. Orta nokta $p_\mu$'ye $\nu/(2\mu)$ uzaklıkta olduğundan $p_\mu$'ye uzaklıklar $\frac13 \sqrt\nu \, (1 + O(\sqrt\nu))$ olur. Çevrimin çarpanı $4 + 2\mu - \mu^2 = 1 - 4\nu - \nu^2$'dir. Teorem ilk terimleri doğru verir. Kesin çarpan $\mu = 1 + \sqrt6$ değerinde $-1$'e ulaşır ve orada çevrimin kendi flipi olur. Bölüm 7 buradan devam eden flip çağlayanını izler. İlk flip gerçekleşirken ikinci yineleme @fig:bif-flip içindeki resimdedir.

::: figure fig:bif-flip {fig=n10-bif-flip panels=3 width=1.0}
Lojistik dönüşümün ikinci yinelemesi $f_\mu^2$ (vurgulu) ve köşegen, $p_\mu$ sabit noktası yakınında. (a) $\mu = 2.9$: grafik köşegeni $p_\mu = 0.6552$ noktasında, $(2 - \mu)^2 = 0.81$ eğimiyle bir kez keser. (b) $\mu = 3$: köşegene $p_3 = \frac23$ noktasında $1$ eğimiyle değer ve kübik terim yüzünden onu orada keser. (c) $\mu = 3.2$: $p_\mu = 0.6875$ noktasında eğim $1.44$'tür ve $0.5130$ ile $0.7995$ noktalarındaki iki yeni kesişim çeken $2$-çevrimi oluşturur.
:::

Aynı teorem, akışların periyodik yörüngelerine bir Poincaré dönüşümü aracılığıyla uygulanır. $\mathbb{R}^3$ içindeki bir periyodik yörüngenin çarpanı $-1$'den geçtiğinde, iki kez dolandıktan sonra kapanan, periyodu yaklaşık iki katı olan yeni bir periyodik yörünge ortaya çıkar. Düzlemde bu olamaz, çünkü düzlemdeki bir periyodik yörüngenin Poincaré dönüşümü artandır ve çarpanı pozitiftir.

## Bir dalı izlemek

Verilen bir ailenin çatallanmalarını bulmak için sabit noktaların bir dalı sayısal olarak izlenir ve çarpanlar gözlenir. $\mathbb{R}^n$ üzerindeki bir dönüşüm için $F(x, \mu) = f(x, \mu) - x$, bir vektör alanı için $F = V$ yazın. Dal, $\mathbb{R}^{n+1}$ içinde $F = 0$ olan bir eğridir. $\mu$ üzerinde adım atıp $x$'i Newton yöntemiyle çözmek, dalın $\mu$ içinde geri döndüğü ve $D_x F$'nin tekil olduğu bir katlanmada işe yaramaz. Bunun yerine sözde yay uzunluğu ile devam ettirme, eğri boyunca adım atar. Dalın, $DF(u)$'nun rankının $n$ olduğu bir $u = (x, \mu)$ noktasında birim teğet $t$, $DF(u)$'nun çekirdeğini gerer. $DF(u)$'nun satırları ve $t$ satırıyla kurulan $(n + 1) \times (n + 1)$ matris bu durumda tersinirdir, katlanmada da. Bir sonraki nokta, eğri boyunca bir $s$ adımı için $F(v) = 0$, $t \cdot (v - u - st) = 0$ denklemlerine Newton yöntemi uygulanarak bulunur. Bir katlanmada $t$'nin $\mu$ bileşeni işaret değiştirir. Bir dönüşüm için, $\det(D_x f + I) = \prod_i (\lambda_i + 1)$ değeri, gerçek bir $\lambda_i$ çarpanının $-1$'den geçtiği yerde işaret değiştirir. Karmaşık bir çift ise $|\lambda + 1|^2 > 0$ katkısını yapar.

::: algorithm alg:bif-continuation (Sözde yay uzunluğu ile devam ettirme)
1. girdi: $F \colon \mathbb{R}^{n+1} \to \mathbb{R}^n$, dala yakın bir $(x_0, \mu_0)$ noktası, bir $s > 0$ adımı, adım sayısı ve bir $f$ dönüşümü için $F = f - x$ olup olmadığı
2. $(x_0, \mu_0)$ noktasını $\mu$ sabit tutularak Newton yöntemiyle düzeltin ve birim teğet $t$'yi $DF(u) \, t = 0$, $e_{n+1} \cdot t = 1$ denklemlerinden bulun
3. tekrarlayın: $p = u + st$ tahminini yapın; $p$'yi $F(v) = 0$, $t \cdot (v - p) = 0$ denklemlerine Newton yöntemi uygulayarak $v$'ye düzeltin; yeni teğet $w$'yi $DF(v) \, w = 0$, $t \cdot w = 1$ denklemlerinden bulun ve normalleştirin
4. $t$ ve $w$'nin $\mu$ bileşenlerinin işaretleri zıtsa $u$ ile $v$ arasında bir katlanma vardır. Bir dönüşüm için $\det(D_x F + 2I)$ değeri $u$ ve $v$ noktalarında zıt işaretliyse aralarında bir flip vardır; her birini $s$ adımı üzerinde ikiye bölme yöntemiyle bulun
5. $(v, w)$ noktasına geçin ve sonunda noktaları ile bulunan katlanmaları ve flipleri döndürün
:::

```go file=examples/N10/continuation/continuation.go region=continuation
step := func(u, t []float64, s float64) ([]float64, []float64, error) {
    p := make([]float64, n+1)
    for k := range p {
        p[k] = u[k] + s*t[k]
    }
    v, err := correct(F, p, t)
    if err != nil {
        return nil, nil, err
    }
    w, err := tangent(F, v, t)
    return v, w, err
}
for i := 0; i < steps; i++ {
    v, w, err := step(u, t, ds)
    if err != nil {
        return pts, evs, err
    }
    // a fold: the mu-component of the tangent changes sign
    if t[n]*w[n] < 0 {
        e, err := locate(step, u, t, ds, func(_, w []float64) float64 { return w[n] })
        if err == nil {
            evs = append(evs, Event{"fold", e})
        }
    }
    // a flip: det(D_x f + I) changes sign
    if isMap && flipTest(F, u)*flipTest(F, v) < 0 {
        e, err := locate(step, u, t, ds, func(v, _ []float64) float64 { return flipTest(F, v) })
        if err == nil {
            evs = append(evs, Event{"flip", e})
        }
    }
    u, t = v, w
    pts = append(pts, Point{X: append([]float64{}, u[:n]...), Mu: u[n]})
}
```

$t \cdot w = 1$ koşulu gidiş yönünü korur. Programın testleri onu dört aileyle çalıştırır. $x' = \mu - x^2$ için katlanmayı $\mu = 0$ değerinde bulur. $x' = \mu + x - x^3$ için katlanmaları $\mu = \pm 2/(3\sqrt3) = \pm 0.3849$ değerlerinde bulur. Burada dal iki kez geri döner: bu, @eq:foe-hysteresis içindeki histerezistir. Lojistik dönüşüm için flipi $\mu = 3$, $x = \frac23$ noktasında bulur. $b = 0.3$ olan Hénon dönüşümü $(x, y) \mapsto (1 - ax^2 + y, \, bx)$ için flipi $a = \frac34 (1 - b)^2 = 0.3675$ değerinde bulur (@exr:bif-henon-flip).

::: check chk:bif-flip
1. $f(x, \mu) = -(1 + \mu)x + x^2$ için @eq:bif-flip-coefficient içindeki $c$'yi hesaplayın ve periyodu $2$ olan çevrimin $\mu = 0$'ın hangi tarafında bulunduğuna ve çekip çekmediğine karar verin.
2. $\mathbb{R}$ üzerinde artan bir dönüşümün sabit noktası neden flip çatallanması gösteremez?
3. $\mu = 3.2$ için lojistik dönüşümün $\{ 0.5130, 0.7995 \}$ çevrimi vardır. Çarpanını @ex:orb-logistic-two-cycle ile hesaplayın ve $1 - 4(\mu - 3)$ ile karşılaştırın.
:::
