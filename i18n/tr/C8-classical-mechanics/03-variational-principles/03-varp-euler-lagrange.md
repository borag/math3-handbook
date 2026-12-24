---
title: "Euler-Lagrange denklemi"
source: content/C8-classical-mechanics/03-variational-principles/03-varp-euler-lagrange.md
source_hash: "6dbeb77a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Birinci varyasyon formülü ile temel lemma, bütün eğriler hakkındaki bir soruyu bir eğri için bir diferansiyel denkleme çevirir [@arnold1989, §12].

## Denklem

::: theorem thm:varp-euler-lagrange (Euler-Lagrange denklemi)
$q \colon [a, b] \to \mathbb{R}^n$, $t \mapsto L_v(q(t), q'(t), t)$'nin $C^1$ sınıfından olduğu kabul edilebilir bir eğri olsun. $L$ ve $q$, $C^2$ sınıfından olduğunda bu sağlanır. O zaman $q$, ancak ve ancak şu denklem sağlanıyorsa $S$'nin bir durağan eğrisidir:
$$ \frac{d}{dt} \frac{\partial L}{\partial v^i}(q, q', t) = \frac{\partial L}{\partial q^i}(q, q', t) , \qquad i = 1, \dots, n , \quad a \le t \le b . $$ {#eq:varp-euler-lagrange}
Bu, $L$'nin **Euler-Lagrange denklemi**dir (Euler-Lagrange equation).
:::

::: proof
$q$ boyunca $f = L_q - \frac{d}{dt}L_v$ olsun; bu, sürekli bir fonksiyondur. $h(a) = h(b) = 0$ olan $h$ için @eq:varp-first-variation-parts, $\delta S(q)[h] = \int_a^b f \cdot h \, dt$ verir. $f = 0$ ise $q$ durağandır. $q$ durağan ise, $a$ ve $b$ yakınında sıfır olan bütün pürüzsüz $h$'ler için integral sıfırdır ve @lem:varp-fundamental gereğince $f = 0$'dır.
:::

::: lean thm:varp-euler-lagrange
:::

Denklem yereldir: durağan bir eğrinin bir parçası durağandır. Bu, Bölüm 2'deki Lagrange denklemidir, ama şimdi integrand keyfîdir. $L = \frac12 v^2 - \frac12 q^2$ için bu, $q'' = -q$, yani osilatörün denklemidir.

::: example ex:varp-lines (Doğrular)
$\mathbb{R}^n$'deki uzunluk için, $v \ne 0$ kümesi üzerinde, $L = \lvert v \rvert$'dir. O zaman $L_q = 0$ ve $L_v = v/\lvert v \rvert$'dir. Regüler bir $\sigma$ $C^2$ eğrisi ancak ve ancak $\sigma'/\lvert\sigma'\rvert$ sabitse, yani $\sigma$, herhangi bir hızla tek yönde katedilen bir doğru parçasıysa durağandır. Düzlemdeki $y(x)$ grafikleri için @exr:varp-lines aynı sonuca varır.
:::

## Bir ilk integral

::: proposition prop:varp-beltrami (Beltrami özdeşliği)
$L(q, v)$, $C^2$ sınıfından olsun ve $t$'ye bağlı olmasın; $q$ da kabul edilebilir bir $C^2$ eğrisi olsun. $q$, @eq:varp-euler-lagrange denklemini çözerse
$$ q' \cdot L_v(q, q') - L(q, q') = \text{sabit} . $$ {#eq:varp-beltrami}
Tersine, $n = 1$ olsun, @eq:varp-beltrami sağlansın ve $[a, b]$'nin her alt aralığında $q' \ne 0$ olan bir nokta bulunsun. O zaman $q$, @eq:varp-euler-lagrange denklemini çözer.
:::

::: lean prop:varp-beltrami
:::

İspat @exr:varp-beltrami alıştırmasıdır. Şu özdeşliğe dayanır:
$$ \frac{d}{dt}\big( q' \cdot L_v - L \big) = q' \cdot \Big( \frac{d}{dt} L_v - L_q \Big) . $$ {#eq:varp-beltrami-identity}
Mekanikte @eq:varp-beltrami eşitliğinin sol tarafı enerji fonksiyonudur (@def:lagm-energy-function). $n = 1$ için bu, Euler-Lagrange denklemini birinci mertebeden bir denkleme indirger.

::: pitfall pit:varp-constants (İlk integralin sabit çözümleri)
Sabit bir eğri için $q' = 0$'dır, dolayısıyla bu eğri her $L$ için @eq:varp-beltrami eşitliğini sağlar. Euler-Lagrange denklemini ise yalnızca orada $L_q = 0$ ise çözer. @eq:varp-beltrami eşitliğini her kullandıktan sonra, nerede $q' = 0$ olduğunu kontrol edin.
:::

## Brakistokron

$0 \le x \le a$ üzerinde bir $y(x)$ grafiği olan bir tel için @eq:varp-descent-time, şu fonksiyonun integralidir:
$$ L(y, y') = \sqrt{\frac{1 + y'^2}{2gy}} , \qquad y > 0 . $$ {#eq:varp-brachistochrone-l}
$x = 0$'da tel için $y = 0$'dır ve orada $L$ tanımlı değildir.

::: proposition prop:varp-brachistochrone (Brakistokron) {lean="none: the proof needs a change of variables for curves that are not smooth at the start, which is not done in Lean"}
$a > 0$, $b > 0$ ve $r > 0$ olsun.

1. $x = r(\theta - \sin\theta)$, $y = r(1 - \cos\theta)$, $0 < \theta < 2\pi$ sikloidinin grafiği, $0 < x < 2\pi r$ üzerinde @eq:varp-brachistochrone-l fonksiyonunun Euler-Lagrange denklemini çözer.
2. $(x(\theta_1), y(\theta_1)) = (a, b)$ olan bir sikloit tek bir $r > 0$ ve tek bir $\theta_1 \in (0, 2\pi)$ için elde edilir. Onun iniş süresi $\theta_1\sqrt{r/g}$'dir.
3. $y(0) = 0$ ve $y(a) = b$ olan, $(0, a]$ üzerinde pozitif ve $C^1$ sınıfından olan bütün sürekli $y \colon [0, a] \to \mathbb{R}$ fonksiyonlarını ele alın. Bunlar arasında 2. maddedeki sikloidin iniş süresi en kısadır ve bu süreye sahip olan yalnız odur.
:::

Bu eğrilerden üçü @fig:varp-cycloid içindedir.

::: figure fig:varp-cycloid {fig=c8-varp-cycloid width=0.8}
Yarıçapı $r = 1$ olan bir çember $y = 0$ doğrusunun altında yuvarlanır ve kenarının bir noktası sikloidi çizer. Ölçeklenmiş sikloitler, işaretli noktalara giden brakistokronlardır. $(5, 1)$'e giden, $1.789660$ derinliğine iner ve yeniden yukarı çıkar.
:::

::: proof
*Madde 1.* $0 < \theta < 2\pi$ üzerinde $dx/d\theta = r(1 - \cos\theta) > 0$'dır. Demek ki $y$, $x$'in pürüzsüz ve pozitif bir fonksiyonudur ve $y' = \sin\theta/(1 - \cos\theta) = \cot(\theta/2)$'dir. @eq:varp-brachistochrone-l gereğince
$$ y' L_v - L = \frac{1}{\sqrt{2gy}} \Big( \frac{y'^2}{\sqrt{1 + y'^2}} - \sqrt{1 + y'^2} \Big) = \frac{-1}{\sqrt{2g\,y(1 + y'^2)}} . $$ {#eq:varp-brachistochrone-integral}
Sikloit üzerinde $y(1 + y'^2) = 2r\sin^2(\theta/2)/\sin^2(\theta/2) = 2r$'dir, dolayısıyla bu sabittir. Yalnızca $\theta = \pi$'de $y' = 0$ olduğundan, @prop:varp-beltrami önermesinin karşıt kısmı uygulanır.

*Madde 2.* $x/y = (\theta - \sin\theta)/(1 - \cos\theta)$ oranı $r$'ye bağlı değildir. Türevinin işareti şunun işaretidir:
$$ (1 - \cos\theta)^2 - (\theta - \sin\theta)\sin\theta = 4\sin\tfrac\theta2 \, \Big( \sin\tfrac\theta2 - \tfrac\theta2\cos\tfrac\theta2 \Big) . $$
$\varphi = \theta/2 \in (0, \pi)$ ile, $\sin\varphi - \varphi\cos\varphi$ fonksiyonu $0$'da $0$'dır ve türevi $\varphi\sin\varphi > 0$'dır. Demek ki $x/y$ kesin artandır. $\theta \to 0$ iken $0$'a yakınsar, $\theta \to 2\pi$ iken $\infty$'a ıraksar. $a/b$ değerini tek bir $\theta_1$'de alır ve o zaman $r = b/(1 - \cos\theta_1)$'dir. Süre @eq:varp-cycloid-time ile verilir.

*Madde 3.* $z = \sqrt y$ koyun. O zaman $y' = 2zz'$ ve $\sqrt{2g} \, T = \int_0^a F(z, z') \, dx$'tir; burada
$$ F(z, w) = \sqrt{z^{-2} + 4w^2} , \qquad z > 0 . $$ {#eq:varp-convex-integrand}
Bu $F$, $(1/z, 2w)$ vektörünün uzunluğudur. $1/z$ kesin dışbükey olduğundan, uzunluk $1/z > 0$ olan birinci bileşenle arttığından ve uzunluk dışbükey bir fonksiyon olduğundan $F$ dışbükeydir. $z$'nin sabit olmadığı doğru parçaları boyunca kesin dışbükeydir. $z$, 2. maddedeki sikloide ait olsun ve $u \ne z$, süresi sonlu olan başka bir eğriye ait olsun. @prop:ext-convex-tangent gereğince her $x \in (0, a]$'da
$$ F(u, u') - F(z, z') \ge F_z \cdot (u - z) + F_w \cdot (u' - z') , $$ {#eq:varp-tangent-inequality}
olur; türevler $(z, z')$ noktasında alınır ve kesin dışbükeylik ile orta noktadaki aynı eşitsizlik gereğince, $u(x) \ne z(x)$ olan yerde eşitsizlik kesindir.

$0 < \delta < a$ olsun. $z$'nin $[\delta, a]$ üzerindeki bir $z_s$ varyasyonu, $y$'nin $z_s^2$ varyasyonunu verir. Demek ki $z$, $[\delta, a]$ üzerinde $F$ için durağandır, çünkü 1. madde gereğince $y$ durağandır. Dolayısıyla $F_z = \frac{d}{dx} F_w$'dir ve @eq:varp-tangent-inequality eşitsizliğinin sağ tarafı $F_w \cdot (u - z)$'nin türevidir. $u(a) = z(a)$ olduğundan, sol tarafın $[\delta, a]$ üzerindeki integrali en az $-F_w(\delta)\,(u(\delta) - z(\delta))$'dır. Şimdi $\lvert F_w \rvert = 4\lvert w \rvert/F \le 2$'dir ve $\delta \to 0$ iken $u(\delta) - z(\delta) \to 0$'dır. Demek ki $[0, a]$ üzerindeki integral en az $0$'dır. @eq:varp-tangent-inequality eşitsizliği bir aralık üzerinde kesin olduğundan integral pozitiftir.
:::

Demek ki yalnızca sikloidin, başlangıçtan uzakta olan her aralık üzerinde durağan olduğunu bilmekle kalmıyoruz. Onun en hızlı grafik olduğunu biliyoruz. İspat, $x$ ekseni üzerinde grafik olmayan eğrileri kapsamaz. @fig:varp-cycloid içindeki $(\pi, 2)$ noktası için 2. madde $\theta_1 = \pi$ ve $r = 1$ verir. $(1, 1)$ için $\theta_1 = 2.412011$ ve $r = 0.572917$ verir; süre $0.582895$ s'dir, doğru parçası üzerinde ise $0.638551$ s'dir. $(5, 1)$ için $\theta_1 = 4.594586 > \pi$, $r = 0.894830$ ve $1.387657$ s verir, doğru parçası üzerinde ise süre $2.302328$ s'dir.

## Zincir eğrisi

::: example ex:varp-catenary (İki halka arasında bir sabun zarı)
Yarıçapları $1$ olan ve merkezleri $x$ ekseni üzerinde $(\pm\ell, 0)$'da bulunan iki halka arasındaki bir sabun zarı, alanı en küçük olan bir yüzeydir. Profili $y(x) > 0$ olan bir dönel yüzeyin alanı $2\pi\int_{-\ell}^{\ell} y\sqrt{1 + y'^2} \, dx$'tir. $L = y\sqrt{1 + y'^2}$'nin Euler-Lagrange denklemi şudur:
$$ y\,y'' = 1 + y'^2 , $$ {#eq:varp-catenary}
Bu, @exr:varp-catenary alıştırmasında türetilir. Çözümleri, $c > 0$ olmak üzere, $y = c\cosh((x - x_0)/c)$ zincir eğrileridir. Eşit uçlar $x_0 = 0$ ve $c\cosh(\ell/c) = 1$ verir. $u = \ell/c$ ile bu şudur:
$$ \ell = \frac{u}{\cosh u} , \qquad c = \frac{1}{\cosh u} . $$ {#eq:varp-catenary-ends}
$u/\cosh u$'nun türevinin işareti $1 - u\tanh u$'nun işaretidir ve $u\tanh u$, $0$'dan $\infty$'a artar. Demek ki $\ell$, $u^* = 1.199679$'a kadar artar ve sonra $0$'a doğru azalır. En büyük değeri $\ell^* = 0.662743$'tür. $\ell < \ell^*$ için iki zincir eğrisi, $\ell = \ell^*$ için bir zincir eğrisi vardır, $\ell > \ell^*$ için ise hiç yoktur (@fig:varp-catenary).

$\ell = 0.5$ için boyunların yarıçapları $c = 0.848338$ ve $0.235095$, alanlar ise $5.991797$ ve $6.845655$'tir. Halkaları dolduran iki diskin alanı $2\pi = 6.283185$'tir. Zincir eğrilerinin ikisi de durağandır, ama ikincisi disklerden bile iyi değildir.
:::

::: figure fig:varp-catenary {fig=c8-varp-catenary width=0.8}
Solda: $(\pm 0.5, 1)$'den geçen iki zincir eğrisi. Sağda: $u = \ell/c$'ye karşı, halkaların uzaklığının yarısı olan $\ell = u/\cosh u$. Yatay bir doğru grafiği $\ell^* = 0.662743$'ün altında iki kez keser, üstünde ise hiç kesmez.
:::

::: check chk:varp-euler-lagrange
1. $t > 0$ için $L = \frac12 t\,v^2$'nin Euler-Lagrange denklemini yazın ve çözün. @prop:varp-beltrami neden uygulanamaz?
2. $y = c$ eğrisi, brakistokron için @eq:varp-beltrami eşitliğini sağlar. Durağan mıdır?
3. $(0, 0)$'dan $(\pi/2 - 1, 1)$'e giden brakistokronu ve süresini bulun.
:::
