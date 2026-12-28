---
title: Hesaplama
source: content/G9-differential-topology/11-immersions-h-principle/09-hpri-computing.md
source_hash: "3444cf3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün ispatları birer inşadır. Bu kısım oluklu bir eğri yapar, kürenin içini dışına çevirmeyi bir formül olarak yazar ve formülde hiç kırışık olmadığını bir programa ispatlatır.

## Verilen uzunlukta bir eğri

::: algorithm alg:hpri-corrugate (Oluklandırma)
**Girdi:** bir $f$ dönüşümü, bir $j$ yönü, $\overline{\gamma_q} = \partial_jf(q)$ olan $\gamma_q$ ilmekleri, bir $N$ doğal sayısı, bir $q = (p, x)$ noktası.

**Çıktı:** @eq:hpri-corrugation ile verilen $f_N(q)$ değeri, $\chi = 1$ için.

1. $u$, $N x_j$ sayısının kesirli kısmı olsun. Buna izin vardır, çünkü $\Gamma(q, u)$ fonksiyonunun $u$'ya göre periyodu $1$'dir.
2. $I_1 = \int_0^u \gamma_q(s) \, ds$ ve $I_2 = \int_0^1 \gamma_q(s) \, ds$ integrallerini bir integral kuralıyla hesaplayın.
3. $f(q) + \frac{1}{N} (I_1 - u I_2)$ değerini döndürün.
:::

Adım 3'te $\partial_jf(q)$ değil, $I_2$ ortalaması kullanılır. Bu yüzden $f$'nin hiçbir türevi gerekmez ve $I_2$'de bir hata olsa bile sonuç $x_j$'ye göre süreklidir.

```go file=examples/G9/immersions/corrugate.go region=corrugate
func Corrugate(f func(float64) complex128, gamma Loops, N int) func(float64) complex128 {
    n := float64(N)
    return func(x float64) complex128 {
        g := func(s float64) complex128 { return gamma(x, s) }
        u := n*x - math.Floor(n*x)
        wave := integral(g, u) - complex(u, 0)*integral(g, 1)
        return f(x) + wave/complex(n, 0)
    }
}
```

@ex:hpri-long-curve içindeki tablo bu programdan gelir. $\alpha$ sayısı ikiye bölme yöntemiyle bulunur, çünkü $J$, $[0, \pi]$ üzerinde azalandır. Başka bir program @eq:hpri-wg ile verilen düzenli homotopiyi $100$ adımda izler. Bu homotopi iki dönüşlü çemberden $e^{2\pi i s} + 2 e^{4\pi i s}$ eğrisine gider ve program komşu türevler arasındaki küçük açıları toplar. Her adımda dönüş sayısı $2$'dir.

## Formüllerle içini dışına çevirme

Aşağıdaki formüller Bednorz ve Bednorz'u [@bednorz2019] izler. Parametreleriyle birlikte silindir, $h$ koordinatı, uçları kapatan dönüşümler ve açmanın birinci bileşeni onlarındır. @lem:hpri-cylinder içindeki normal vektör hesabı da onlarındır. Düşey bir öteleme dışında üç şeyi değiştirdik. Bir üstel fonksiyonun yerinde $1 + 2az$ çarpanı durur, $a$ ve $p$ parametreleri birlikte hareket eder ve açmadaki yükseklik daha basittir.

*Bir silindir.* Kutupları çıkarılmış küre bir silindirdir. $S^2$'nin bir noktasını $\zeta \in \mathbb{C}$, $s \in \mathbb{R}$ ve $|\zeta|^2 + s^2 = 1$ olmak üzere $(\zeta, s)$ diye yazın. $\zeta \neq 0$ için $\varphi$, $\zeta$'nın açısı ve $h = 2s/|\zeta|^2$ olsun. $h = 2s/(1 - s^2)$, $-\infty$'dan $\infty$'a arttığı için $(h, \varphi)$, kutupları çıkarılmış küre üzerinde koordinatlardır. Gerçek $t$ için ve $p \in [0, 1]$ için $u = e^{i\varphi}$, $\kappa = 1 - p$ ve şunu koyalım:
$$ G_{t,p}(h, \varphi) = (w, z), \qquad w = tu + i(hu + p \overline{u}), \qquad z = h \sin 2\varphi - \frac{t}{2} \cos 2\varphi - \kappa h . $$ {#eq:hpri-cylinder}
Yalnızca $p = 1$, $|t| \leq 3/2$ olan ikilileri ve $t = 3/2$, $0 \leq p \leq 1$ olan ikilileri kullanırız. $\varphi$'yi sabit tutarsak görüntü bir doğrudur. Yani her yüzey, her $\varphi$ için bir tane olmak üzere doğrulardan oluşur.

::: lemma lem:hpri-cylinder (Silindirde kırışık yoktur) {lean="none: a computation for one family of maps; it was not formalized"}
Bu $(t, p)$ ikilileri için $G_{t,p}$ dönüşümü bir daldırmadır. $t = 3/2$ için $|w| \geq 1/2$ olur.
:::

::: proof
$w$'nin türevleri $w_h = iu$ ve $w_\varphi = itu - hu + p\overline{u}$'dur. $G_h \times G_\varphi$ normal vektörünün düşey bileşeni $\overline{w_h} w_\varphi$'nin sanal kısmıdır, bu da $h - p \cos 2\varphi$'dir. Bunun $0$ olmadığı yerde dönüşüm bir daldırmadır. $h = p \cos 2\varphi$ olsun. O zaman $w_\varphi = iu(t - p \sin 2\varphi)$ olur. Normal vektörün yatay bileşenini bir karmaşık sayı olarak yazarız:
$$ \begin{aligned} i(z_h w_\varphi - z_\varphi w_h) &= -u \bigl( (\sin 2\varphi - \kappa)(t - p \sin 2\varphi) - 2p \cos^2 2\varphi - t \sin 2\varphi \bigr) \\ &= u \bigl( p(2 - \sin^2 2\varphi - \kappa \sin 2\varphi) + \kappa t \bigr) . \end{aligned} $$
$p = 1$ için $\kappa = 0$ olur ve $u$'nun çarpanı en az $1$'dir. $t = 3/2$ için bu çarpan en az $p(1 - \kappa) + \kappa t = p^2 + \frac{3}{2}(1 - p) > 0$'dır. Demek ki normal vektör hiçbir zaman $\mathbf{0}$ değildir.

$w \overline{u} = t + ih + ip\overline{u}^2$ eşitliğinden $|w|^2 = (t + p \sin 2\varphi)^2 + (h + p \cos 2\varphi)^2$ elde ederiz. $t = 3/2$ için birinci kare en az $1/4$'tür.
:::

*Uçları kapatmak.* $h \to \pm\infty$ iken silindir sonsuza gider. İki dönüşüm onu geri getirir. $a = p/4$ ile şunlar olsun:
$$ C(w, z) = \Bigl( \frac{w}{(p + |w|^2)^{1/4}}, \ \frac{z}{p + |w|^2} \Bigr), \qquad E(w, z) = \Bigl( \frac{(1 + 2az) w}{a^2 + |w|^2}, \ \frac{z(a^2 - |w|^2) + a}{a^2 + |w|^2} \Bigr) . $$ {#eq:hpri-closing}
$C$ dönüşümü yüzeyi uzakta düzleştirir, $E$ ise bir evirtime benzer: sonsuzu $(0, 0)$ noktasına getirir. $F_{t,p} = E \circ C \circ G_{t,p}$ koyarız. $(\zeta, s)$ koordinatlarında, kutuplardaki bütün paydalar sadeleşir. Şunlarla
$$ \begin{aligned} A &= t|\zeta|^2 + 2is + ip \overline{\zeta}^2, & Z &= 2s \operatorname{Im} \zeta^2 - \tfrac{t}{2} |\zeta|^2 \operatorname{Re} \zeta^2 - 2 \kappa s |\zeta|^2 , \\ S &= p|\zeta|^4 + |A|^2, & D &= \tfrac{p^2}{16} |\zeta|^2 \sqrt{S} + |A|^2 \end{aligned} $$
şunu elde ederiz:
$$ F_{t,p}(\zeta, s) = \frac{1}{D} \Bigl( \Bigl( 1 + \frac{pZ}{2S} \Bigr) S^{1/4} A \zeta, \ \frac{Z}{S} \Bigl( \frac{p^2}{16} |\zeta|^2 \sqrt{S} - |A|^2 \Bigr) + \frac{p}{4} |\zeta|^2 \sqrt{S} \Bigr) . $$ {#eq:hpri-explicit}
Bunu kontrol etmek için şuna dikkat edin: $A\zeta = |\zeta|^3 w$, $Z = |\zeta|^4 z$ ve $S = |\zeta|^4 (p + |w|^2)$, burada $(w, z) = G_{t,p}(h, \varphi)$.

*Açma.* $p = 0$ ve $t = 3/2$ için yüzey henüz yuvarlak bir küre değildir. $\lambda \in [0, 1]$ ve $\mu = 1 - \lambda$ için, $t = 3/2$ ile ve $p = 0$ için olan $Z$ ile, şunu koyalım:
$$ A_\lambda = t(\mu |\zeta|^2 + \lambda) + 2i\mu s, \qquad F^\lambda(\zeta, s) = \Bigl( \frac{A_\lambda \zeta}{|A_\lambda|^{3/2}}, \ -\frac{\mu Z}{|A_0|^2} + \frac{\lambda s}{\sqrt{t}} \Bigr) . $$ {#eq:hpri-unwind}
O zaman $F^0 = F_{3/2, 0}$ olur ve $F^1(\zeta, s) = (\zeta, s)/\sqrt{t}$, yarıçapı $\sqrt{2/3}$ olan yuvarlak küredir.

::: proposition prop:hpri-explicit (İçini dışına çevirmenin açık bir örneği) {lean="none: a computation for one family of maps; it was not formalized"}
Yukarıdaki $(t, p)$ ikilileri için bütün $F_{t,p}$ dönüşümleri ve bütün $F^\lambda$ dönüşümleri $S^2 \to \mathbb{R}^3$ pürüzsüz daldırmalarıdır ve parametrelere pürüzsüz biçimde bağlıdır. $R(w, z) = (iw, z)$ olsun. O zaman $F_{-t,1}(\zeta, s) = R \bigl( F_{t,1}(i\zeta, -s) \bigr)$ olur. Şu yol, ölçek farkıyla, kürenin içini dışına çevirir:
$$ \iota/\sqrt{t} = F^1 \to F^0 = F_{3/2,0} \to F_{3/2,1} \to F_{-3/2,1} \to -\iota/\sqrt{t} $$
Yolun son parçası, $(\zeta, s)$ yerine $(i\zeta, -s)$ konmuş ve değerlere $R$ uygulanmış olarak, birinci parçanın tersten gidilmiş hâlidir.
:::

::: proof
*Plan.* Kutupların dışında, $C$ ve $E$'nin onları kullandığımız yerlerde birebir daldırmalar olduğunu gösteririz. Kutuplarda diferansiyeli hesaplarız. Açma doğrudan bir hesaptır.

*$C$ dönüşümü.* Bu dönüşüm $z$'yi $|w|$'nin pozitif bir fonksiyonuyla çarpar ve $|w| = \varrho$ değerini $\varrho (p + \varrho^2)^{-1/4}$ yapar. Bu fonksiyonun türevi $(p + \varrho^2)^{-5/4} (p + \varrho^2/2)$'dir; bu, $p > 0$ için pozitiftir, $p = 0$ için de $\varrho > 0$ ise pozitiftir. Demek ki $p > 0$ için $C$, $\mathbb{R}^3$'ten görüntüsüne bir difeomorfizmadır. $p = 0$ için $w \neq 0$ kümesi üzerinde bir difeomorfizmadır ve @lem:hpri-cylinder gereğince $G_{3/2,0}$'ın değerleri bu kümededir.

*$E$ dönüşümü.* $a = 0$ için bu, $(w, z) \mapsto (w/|w|^2, -z)$ dönüşümüdür, yani $w \neq 0$ kümesinin bir difeomorfizmasıdır. $a > 0$ için $\sigma(v) = (2v, 1 - |v|^2)/(1 + |v|^2)$, bir stereografik izdüşümün $S^2$ üzerine olan tersi olsun. O zaman şu geçerlidir:
$$ E(w, z) = \Bigl( 0, \frac{1}{2a} \Bigr) + \frac{1 + 2az}{2a} \, \sigma \Bigl( \frac{w}{a} \Bigr) . $$
Bunlar $(0, 1/2a)$ noktası çevresinde kutupsal koordinatlardır; uzaklık $(1 + 2az)/2a$, yön $\sigma(w/a)$'dır. Demek ki $E$, $1 + 2az > 0$ kümesi üzerinde birebir bir daldırmadır.

*$C \circ G$'nin değerleri bu kümededir.* $(w, z) = G_{t,p}(h, \varphi)$ için $\frac{p}{2} |z| < p + |w|^2$ olduğunu göstermeliyiz. $y = |h + p \cos 2\varphi|$ olsun. O zaman $|h| \leq y + p$ ve $|z| \leq (y + p)(1 + \kappa) + \frac{3}{4}$ olur, burada $1 + \kappa = 2 - p$'dir. $p(2 - p) \leq 1$ olduğu için bu şunu verir:
$$ \frac{p}{2} |z| \leq \frac{y}{2} + \frac{p}{2} + \frac{3p}{8} \leq y^2 + \frac{1}{16} + \frac{7p}{8} . $$
$p = 1$ için sağ taraf $1 + y^2 \leq p + |w|^2$'den küçüktür. $t = 3/2$ için $p + y^2 + \frac{1}{4} \leq p + |w|^2$'den küçüktür. Demek ki $F_{t,p}$ kutupların dışında bir daldırmadır.

*Kutuplar.* $\zeta = 0$'da $s = \pm 1$, $A = 2is$, $Z = 0$ ve $S = D = 4$ olur. Kutupların dışında $S = |\zeta|^4 (p + |w|^2)$ pozitiftir, çünkü $p > 0$ ya da $|w| \geq \frac{1}{2}$ olur; o zaman $D > 0$ da olur. Demek ki $S$ ve $D$ bütün küre üzerinde pozitiftir ve @eq:hpri-explicit pürüzsüzdür. Bir kutbun yakınında $\zeta$ bir koordinattır. Birinci bileşenin $\zeta = 0$'daki diferansiyeli $S^{1/4} A / D = is/\sqrt{2} \neq 0$ ile çarpmadır. Demek ki $F_{t,p}$ kutuplarda bir daldırmadır.

*Açma.* $A_\lambda$ sayısı hiçbir zaman $0$ değildir: $s = 0$'da $t$'dir; $s \neq 0$ için ya $\mu s \neq 0$ olur ya da $\mu = 0$ ve $A_\lambda = t$ olur. Kutuplarda birinci bileşenin diferansiyeli $A_\lambda/|A_\lambda|^{3/2} \neq 0$ ile çarpmadır. Öbür noktalar için birinci bileşeni $w = \varrho e^{i(\varphi + \theta)}$ diye yazın; burada $\varrho$ ve $A_\lambda$'nın açısı $\theta$ yalnızca $s$'ye bağlıdır. O zaman $w_\varphi = iw$ ve $w_s = (\varrho'/\varrho + i\theta')w$ olur. Normal vektörün düşey bileşeni $\operatorname{Im}(\overline{w_s} w_\varphi) = \varrho \varrho'$'dür. $x = |\zeta|^2 = 1 - s^2$ ile şu geçerlidir:
$$ \varrho^4 = \frac{x^2}{t^2 (\mu x + \lambda)^2 + 4\mu^2 (1 - x)} , $$
ve bunun $x$'e göre türevinin işareti $t^2 \lambda (\mu x + \lambda) + 4\mu^2 - 2\mu^2 x$'in işaretidir. Bu, $0 < x \leq 1$ için pozitiftir. Demek ki $x' = 0$ olan $s = 0$ ekvatoru dışında $\varrho' \neq 0$'dır.

Ekvator üzerinde $w_s = i\theta' w$ olur ve normal vektörün yatay kısmı $i(H_s w_\varphi - H_\varphi w_s) = -(H_s - \theta' H_\varphi) w$'dir, burada $H$ yüksekliktir. Orada $\theta' = 2\mu/t$'dir. Silindirin koordinatlarında $Z/|A_0|^2 = (h \sin 2\varphi - \frac{t}{2} \cos 2\varphi - h)/(t^2 + h^2)$ olur ve $s = 0$'da $dh/ds = 2$'dir. Demek ki şunlar geçerlidir:
$$ H_\varphi = -\frac{\mu}{t} \sin 2\varphi, \qquad H_s = \frac{2\mu}{t^2} (1 - \sin 2\varphi) + \frac{\lambda}{\sqrt{t}}, \qquad H_s - \theta' H_\varphi = \frac{2\mu}{t^2} (1 - \lambda \sin 2\varphi) + \frac{\lambda}{\sqrt{t}} > 0 . $$

*Simetri.* $p = 1$ ile, $(t, \zeta, s)$ yerine bir yerde $(-t, \zeta, s)$, öbüründe $(t, i\zeta, -s)$ koyun. $(i\zeta)^2 = -\zeta^2$ olduğu için $A(t; i\zeta, -s) = -A(-t; \zeta, s)$ ve $Z(t; i\zeta, -s) = Z(-t; \zeta, s)$ elde ederiz, $S$ ve $D$ de eşittir. Demek ki yükseklikler eşittir ve $F_{t,1}(i\zeta, -s)$'nin birinci bileşeni, $-i$ çarpı $F_{-t,1}(\zeta, s)$'nin birinci bileşenidir. İddia budur.

*Yol.* Her parça bir düzenli homotopidir ve her parametrede @lem:pou-step içindeki basamak kullanılınca parçalar birbirine pürüzsüz biçimde uyar. Son parça $R(F_{3/2,1}(i\zeta, -s)) = F_{-3/2,1}(\zeta, s)$'de başlar ve $R(F^1(i\zeta, -s)) = (i \cdot i\zeta, -s)/\sqrt{t} = -(\zeta, s)/\sqrt{t}$'de biter.
:::

@fig:hpri-eversion altı aşamayı gösteriyor. Ortada, $t = 0$ için, simetri $F_{0,1}(\zeta, s) = R(F_{0,1}(i\zeta, -s))$ olduğunu söyler. Uzayın dörtte bir dönüşü yüzeyi kendisine götürür ve kırmızı yüz ile mavi yüzün yerlerini değiştirir. Demek ki içini dışına çevirmenin ortasında iki yüz eşit haklara sahiptir.

::: figure fig:hpri-eversion {fig=g9-hpri-eversion width=1.0}
@prop:hpri-explicit ile verilen içini dışına çevirmenin kesilip açılmış altı aşaması. İlk kürenin dış yüzü kırmızı, iç yüzü mavidir. (a) Yuvarlak küre $F^1$. (b) Burulmuş küre $F^0$. (c) $F_{3/2,1}$. (d) $F_{3/4,1}$. (e) Orta aşama $F_{0,1}$. (f) $F_{-3/2,1}$: artık dış yüzün büyük kısmı mavidir.
:::

$F_{t,p}$ için program budur. `T` tipi bir sayı tipi olabilir. İspatta ise aralıklar içeren fonksiyonların bir tipidir. Dosyada $F^\lambda$ için ikinci bir fonksiyon vardır.

```go file=examples/G9/immersions/eversion.go region=bend
func Bend[T Real[T]](a, b, s, t, p T) [3]T {
    r := a.Sq().Add(b.Sq())
    c, d := a.Sq().Sub(b.Sq()), a.Mul(b).Scale(2) // zeta^2 = c + id
    x := t.Mul(r).Add(p.Mul(d))                   // A = x + iy
    y := s.Scale(2).Add(p.Mul(c))
    z := s.Mul(d).Scale(2).Sub(t.Mul(r).Mul(c).Scale(0.5)).
        Sub(t.Const(1).Sub(p).Mul(s).Mul(r).Scale(2))
    n := x.Sq().Add(y.Sq())
    S := p.Mul(r.Sq()).Add(n)
    root := S.Sqrt()
    e := p.Mul(r).Mul(root).Scale(0.25)
    g := e.Mul(p).Scale(0.25)
    h, i := z.Mul(S.Inv()), g.Add(n).Inv()
    k := i.Mul(root.Sqrt()).Mul(t.Const(1).Add(p.Mul(h).Scale(0.5)))
    return [3]T{
        k.Mul(x.Mul(a).Sub(y.Mul(b))),
        k.Mul(x.Mul(b).Add(y.Mul(a))),
        i.Mul(h.Mul(g.Sub(n)).Add(e)),
    }
}
```

## Kırışıklar için bir test

Bir program @prop:hpri-explicit önermesini bizim hesabımız olmadan doğrulayabilir mi? Program $d(F_{t,p})_x$'in en küçük tekil değerine, yani bir birim teğet vektörün görüntüsünün en küçük uzunluğuna bakabilir. @fig:hpri-test her aşama için küre üzerindeki minimumu gösteriyor. Ama bir ızgaranın boşlukları vardır ve bir kırışık bu boşluklarda saklanabilir. Normal vektörün ne kadar hızlı değiştiği için bir sınıra ihtiyacımız var.

::: figure fig:hpri-test {fig=g9-hpri-test width=1.0}
İçini dışına çevirmenin ilk yarısı boyunca, diferansiyelin bütün küre üzerindeki en küçük tekil değeri. Simetri gereğince ikinci yarının değerleri aynıdır. Kesikli eğri, kürenin yarılarını birbirinin içinden iten dönüşüme aittir. Bu eğri kırışıkta $0$'a ulaşır.
:::

Küre, bir küpün altı yüzünün görüntüsüdür: koordinatları $(v_1, v_2) \in [-1, 1]^2$ olan bir yüz $(\pm 1, v_1, v_2)/\sqrt{1 + v_1^2 + v_2^2}$'ye ya da bunun bir permütasyonuna gider. Bir yüz üzerinde $n = \partial_1 f \times \partial_2 f$ olsun; bu, $(v_1, v_2, t)$'nin bir fonksiyonudur, burada $t$ ailenin parametresidir. Dönüşüm, $n \neq \mathbf{0}$ olan yerde bir daldırmadır.

::: lemma lem:hpri-clear (Kırışıksız bir kutu) {lean="none: Mathlib has the mean value inequality that the proof uses"}
$B \subset \mathbb{R}^3$, merkezi $c$ ve yarı kenarları $\delta_1, \delta_2, \delta_3$ olan bir kutu olsun. $n \colon B \to \mathbb{R}^3$ dönüşümü $C^1$ olsun ve $d \in \mathbb{R}^3$ bir vektör olsun. Şunu varsayalım:
$$ d \cdot n(c) > \sum_{j=1}^3 \delta_j L_j, \qquad L_j \geq \max_B \, \lvert d \cdot \partial_j n \rvert . $$ {#eq:hpri-clear}
O zaman $n$'nin $B$ içinde sıfırı yoktur.
:::

::: proof
$b \in B$ için $g(\tau) = d \cdot n(c + \tau(b - c))$ olsun, burada $0 \leq \tau \leq 1$'dir. O zaman $|g'(\tau)| \leq \sum_j |b_j - c_j| L_j \leq \sum_j \delta_j L_j$ olur. Demek ki $d \cdot n(b) = g(1) \geq g(0) - \sum_j \delta_j L_j > 0$'dır.
:::

$L_j$ sayıları bir kutu için Lipschitz sabitleridir. Bunlar için $f$'nin bütün kutu üzerindeki ikinci türevleri gerekir ve bunları elle hesaplamayız. @alg:trnv-certificate içindeki gibi, her sayının yerine onu içeren bir aralık konur ve her işlem alt ucu aşağıya, üst ucu yukarıya yuvarlar. Program bir fonksiyonun değerini türevleriyle birlikte taşır, çarpım kuralını ve zincir kuralını kullanır. Böylece kayan noktalı sayıların hataları aralıkların içinde kalır. Test “temiz” derse @eq:hpri-clear eşitsizliği kesin sayılar için geçerlidir. Bu, programın ve makinenin kendi kurallarına uyduğunu varsayar.

::: algorithm alg:hpri-crease-test (Kırışık testi)
**Girdi:** $S^2 \to \mathbb{R}^3$ dönüşümlerinin bir $f$ ailesi, bir zaman aralığı, bir derinlik.

**Çıktı:** “kırışık yok” ya da hâlâ açık olan küçük bir kutu.

1. Küpün yüzlerinin zaman aralığıyla çarpımını kutulara bölün.
2. Merkezi $c$ olan bir kutu için $d$, $n(c)$'nin yaklaşık bir değeri olsun. Kutu üzerinde $d \cdot n(c)$ ve $d \cdot \partial_j n$ için aralıklar hesaplayın ve @eq:hpri-clear eşitsizliğini bunların uçlarıyla test edin.
3. Eşitsizlik geçerliyse kutu temizdir. Değilse kutuyu, $\delta_j L_j$ çarpımı en büyük olan kenarı ortadan bölerek iki yarıya ayırın ve her yarı için adım 2'ye gidin. Bir $L_j$ sınırı sonsuzsa en uzun kenarı bölün.
4. Bir kutu derinliğin izin verdiği kadar bölünmüşse ve temiz değilse onu döndürün. Bütün kutular temizse “kırışık yok” döndürün.
:::

```go file=examples/G9/immersions/crease.go region=clear
func (b Box) Clear(f Family) (bool, [3]float64) {
    mid, box := b.normal(f, false), b.normal(f, true)
    var d [3]float64
    for i := range d {
        d[i] = mid[0][i].Lo
    }
    low := dot(d, mid[0]).Lo
    var part [3]float64
    for j := range part {
        s := dot(d, box[j+1])
        part[j] = up(max(-s.Lo, s.Hi) * b.Rad[j])
        low = down(low - part[j])
    }
    return low > 0, part
}
```

$w$'yi $-w$ yapan $(\zeta, s) \mapsto (-\zeta, s)$ dönmesi sayesinde altı yüzden dördü yeter. Program, içini dışına çevirmenin ilk yarısında kırışık olmadığını ispatlar. Hiçbir kutu açık kalmaz:

| Parça | Aile | Parametre | Kutular |
| --- | --- | --- | ---: |
| açma | $F^\lambda$ | $0 \leq \lambda \leq 1$ | $144142$ |
| $F^0$'dan $F_{3/2,1}$'e | $F_{3/2,p}$ | $0 \leq p \leq 1$ | $1462997$ |
| orta | $F_{t,1}$ | $0 \leq t \leq 3/2$ | $5325423$ |

İkinci yarı, @prop:hpri-explicit içindeki simetri gereğince aynıdır. Bu çalıştırma yoğun bir sunucuda iki saatten az sürdü. `-full` seçeneği olmadan test, her parametre aralığının ellide birine bakar.

“Bir kutu hâlâ açık” cevabı hiçbir şey ispatlamaz: derinlik fazla küçük olabilir. @ex:hpri-flat içindeki $(x, y, (1 - 2t)z)$ ailesi için test her derinlikte böyle bitmek zorundadır. $24$ derinliğiyle, $|t - \frac{1}{2}| < 0.0002$ olan bir zamanda ekvatorun bir noktasını içeren kutular döndürür. Kırışık da buradadır.

::: pitfall pit:hpri-grid (Küçük bir sayı sıfır değildir, pozitif bir sayı da ispat değildir)
Bir ızgara üzerindeki en küçük tekil değer her aşama için pozitifti. Bu, ızgara noktaları arasında bir kırışık bulunması olasılığını dışlamaz. Öte yandan @fig:hpri-test içindeki $0.11$ minimumu küçüktür ama bir kırışık işareti değildir. Sonlu sayıda değeri bir ispata dönüştüren, yalnızca @lem:hpri-clear içindeki gibi değişim için bir sınırdır.
:::

::: check chk:hpri-computing
1. @alg:hpri-corrugate içinde, adım 3 $\partial_jf(q)$ değerini kullanırsa ve $I_2$'nin sayısal değeri bundan $10^{-3}$ kadar farklıysa ne ters gider?
2. $F_{0,1}$'i ekvatorun $(\zeta, 0)$ noktalarında, $\zeta = 1$ ve $\zeta = i$ için hesaplayın.
3. Test, $n(c)$'ye yakın olan $d$ vektörünü kullanır. @lem:hpri-clear başka bir $d$ için yanlış mıdır? Bu seçim neden iyidir?
:::
