---
title: Schwarz türevi
source: content/N10-dynamical-systems/07-logistic-family/05-logi-schwarzian.md
source_hash: "895b89f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çatallanma diyagramı her $\mu$ için en çok bir çeken çevrim gösterir ve bu çevrimi $\frac12$ noktasının yörüngesini izleyerek bulur. Bu iki olgu da bir aralığın her pürüzsüz dönüşümü için geçerli değildir. İkisi de lojistik dönüşüm için geçerlidir, çünkü türevlerinin belli bir bileşimi negatiftir. Bu bileşimi 1978'de Singer buldu [@singer1978].

## Schwarz türevi

::: definition def:logi-schwarzian (Schwarz türevi)
$f$, bir aralıkta $C^3$ bir fonksiyon olsun. $f'(x) \ne 0$ olan bir $x$ noktasında $f$'nin **Schwarz türevi** (Schwarzian derivative) şu ifadedir:
$$ S f(x) = \frac{f'''(x)}{f'(x)} - \frac32 \left( \frac{f''(x)}{f'(x)} \right)^2 . $$ {#eq:logi-schwarzian}
:::

Lojistik dönüşüm için $f_\mu'(x) = \mu (1 - 2x)$, $f_\mu'' = -2\mu$ ve $f_\mu''' = 0$ olur, dolayısıyla her $\mu$ için ve $x \ne \frac12$ olduğunda şu eşitsizlik geçerlidir:
$$ S f_\mu(x) = -\frac32 \cdot \frac{4}{(1 - 2x)^2} = -\frac{6}{(1 - 2x)^2} < 0 $$
Türevinin yalnızca gerçek kökleri olan ve derecesi en az $2$ olan her polinom için $S f < 0$ olur (@exr:logi-schwarzian-examples). Bir Möbius dönüşümü $(ax + b)/(cx + d)$ için $S f = 0$ olur ve $S f$, $f$'nin böyle bir dönüşümden ne kadar uzak olduğunu ölçer.

$N = f''/f' = (\log |f'|)'$ alınırsa tanım şu biçimi alır:
$$ S f = N' - \tfrac12 N^2 , $$ {#eq:logi-schwarzian-n}
çünkü $N' = f'''/f' - (f''/f')^2$ olur. Bu biçim bir sonraki hesabı kısaltır.

::: proposition prop:logi-schwarzian-composition (Bir bileşkenin Schwarz türevi)
$f$ ve $g$ dönüşümleri $C^3$ olsun ve $f'(x) \ne 0$, $g'(f(x)) \ne 0$ olsun. O zaman
$$ S(g \circ f)(x) = S g(f(x)) \, f'(x)^2 + S f(x) . $$ {#eq:logi-composition}
Özel olarak, tanımlı oldukları her yerde $S f < 0$ ve $S g < 0$ ise $S(g \circ f) < 0$ olur ve $(f^n)' \ne 0$ olan noktalarda her $n \ge 1$ için $S(f^n) < 0$ olur.
:::

::: proof
$h = g \circ f$ olsun. Zincir kuralına (@thm:chain-rule) göre $\log |h'| = \log |g' \circ f| + \log |f'|$ olur ve türev alınca şu bulunur:
$$ N_h = (N_g \circ f) \, f' + N_f . $$
$(N_g \circ f)' = (N_g' \circ f) f'$ ve $f'' = N_f f'$ eşitliklerini kullanarak yeniden türev alalım:
$$ N_h' = (N_g' \circ f) \, f'^2 + (N_g \circ f) \, N_f f' + N_f' . $$
Ayrıca $\frac12 N_h^2 = \frac12 (N_g \circ f)^2 f'^2 + (N_g \circ f) N_f f' + \frac12 N_f^2$ olur. Çıkarınca ortadaki terimler sadeleşir ve @eq:logi-schwarzian-n eşitliği @eq:logi-composition eşitliğini verir. $S g < 0$ ve $S f < 0$ ise sağdaki iki terim de negatiftir. $f^n$ için iddia tümevarımla çıkar, çünkü $(f^n)'(x) \ne 0$ olması, $f'$'nin $x, f(x), \ldots, f^{n-1}(x)$ noktalarında sıfır olmaması demektir.
:::

@fig:logi-schwarzian içindeki resim $S f_\mu$ ve $S(f_\mu^2)$ fonksiyonlarını gösteriyor. İkincisinin üç vadisi vardır. Bunlar $f_\mu^2$'nin üç kritik noktasındadır: $\frac12$ noktası ve $f_\mu$'nün $\frac12$'ye gönderdiği iki nokta.

::: figure fig:logi-schwarzian {fig=n10-logi-schwarzian panels=2 width=1.0}
Logaritmik ölçekte Schwarz türevi, $-1$'den $-10^4$'e kadar. (a) $S f_\mu(x) = -6/(1 - 2x)^2$, her $\mu$ için aynıdır: uçlarda $-6$'ya eşittir ve $\frac12$'de $-\infty$'a ıraksar. (b) $\mu = 3.2$ için $S(f_\mu^2)$, @eq:logi-composition ile hesaplanmıştır. Tanımlı olduğu her yerde negatiftir ve $f_\mu^2$'nin üç kritik noktasında $-\infty$'a ıraksar.
:::

## Minimum ilkesi

Negatif bir Schwarz türevi, $|f'|$'nin biçimini denetler.

::: lemma lem:logi-minimum (Minimum ilkesi)
$f$, bir $J$ aralığında $C^3$ olsun ve $J$ üzerinde $f' \ne 0$ ve $S f < 0$ olsun. O zaman $|f'|$ fonksiyonunun $J$'nin iç kısmında yerel minimumu yoktur. Özel olarak, kapalı bir $[u, v] \subseteq J$ aralığında $|f'|$ en küçük değerini yalnızca $u$ ya da $v$ noktasında alır.
:::

::: proof
$J$ üzerinde $f' > 0$ olsun. Değilse $f$ yerine, aynı Schwarz türevine sahip olan $-f$ alınır. $f'$'nin yerel minimum aldığı bir iç nokta $x$ olsun. O zaman $f''(x) = 0$ olur ve $S f(x) = f'''(x)/f'(x) < 0$ olduğundan $f'''(x) < 0$ bulunur. İkinci türev testine göre $f'$ fonksiyonunun $x$'te kesin bir yerel maksimumu vardır. Bu, yerel minimum olmasıyla çelişir.
:::

## Singer teoremi

$\{ q_0, \ldots, q_{m-1} \}$, $[0, 1]$ aralığının sürekli bir $f$ dönüşümünün çeken bir çevrimi olsun. Yani her $q_j$, $f^m$'nin çeken bir sabit noktasıdır (@def:orb-attracting-point). $q_j$'nin *havzası*, $n \to \infty$ iken $f^{mn}(x) \to q_j$ olan $x$ noktalarının kümesidir. Bu küme açıktır, çünkü @def:orb-attracting-point tanımındaki gibi $q_j$'nin bir $U$ komşuluğunun $f^{mn}$ altındaki ters görüntülerinin birleşimidir. Çevrimin *doğrudan havzası*, bu havzaların $q_j$ noktalarını içeren bileşenlerinin birleşimidir.

::: theorem thm:logi-singer (Singer teoremi)
$f \colon [0, 1] \to [0, 1]$ dönüşümü $C^3$ olsun, sonlu sayıda kritik noktası olsun ve diğer bütün noktalarda $S f < 0$ olsun. O zaman $f$'nin çeken her çevriminin doğrudan havzası, $f$'nin bir kritik noktasını ya da $0$ noktasını ya da $1$ noktasını içerir.
:::

::: proof
$\{ q_0, \ldots, q_{m-1} \}$, $q_{j+1} = f(q_j)$ olan çeken bir çevrim olsun ve $W_j$, $q_j$'nin havzasının $q_j$'yi içeren bileşeni olsun. Hiçbir $W_j$'nin $f$'nin bir kritik noktasını, $0$'ı ya da $1$'i içermediğini varsayalım. $f$ dönüşümü $q_j$'nin havzasını $q_{j+1}$'in havzasına gönderir ve $f(W_j)$ bağlantılıdır ve $q_{j+1}$'i içerir, dolayısıyla $f(W_j) \subseteq W_{j+1}$ olur ve $W_m = W_0$ alınır. $g = f^m$ ve $W = W_0 = (a, b)$ olsun. $W$, $0$ ve $1$'i içermediği için açık bir aralıktır. O zaman $g(W) \subseteq W$ olur ve $W, f(W), \ldots, f^{m-1}(W)$ kümeleri kritik nokta içermediği için zincir kuralına göre $W$ üzerinde $g' \ne 0$ olur. Böylece $g$, $W$ üzerinde kesin monotondur ve @prop:logi-schwarzian-composition gereğince orada $S g < 0$ olur.

$a$ uç noktası $q_0$'ın havzasında değildir ve süreklilikten $g(a) \in [a, b]$ olur. $g(a)$, $W$ içinde olsaydı, süreklilikten $a$'nın bir komşuluğu $W$ içine gönderilirdi ve havzada olurdu, bu durumda $W$ bileşeni daha büyük olurdu. Dolayısıyla $g(a) \in \{ a, b \}$ olur ve aynı biçimde $g(b) \in \{ a, b \}$ olur. $g$, $[a, b]$ üzerinde kesin monoton olduğundan $\{ a, b \}$ kümesini kendisi üzerine gönderir. $h = g^2$ olsun. $h$, $[a, b]$ üzerinde artandır, $a$, $q_0$ ve $b$ noktalarını sabit tutar ve $W$ üzerinde $S h < 0$ olur. $(a, q_0)$ üzerinde $h(x) > x$ olur: aksi hâlde @lem:logi-monotone gereğince $x$'in $h$ altındaki yörüngesi $[a, x]$ içindeki bir sabit noktaya azalarak yakınsardı, oysa yörünge $q_0$'a yakınsar. Aynı biçimde $(q_0, b)$ üzerinde $h(x) < x$ olur. Ortalama değer teoremine göre $h'(u) = 1$ olan bir $u \in (a, q_0)$ ve $h'(v) = 1$ olan bir $v \in (q_0, b)$ vardır.

$q_0$, $h$ altında çektiği için @prop:orb-repelling gereğince $h'(q_0) \le 1$ olur. $h'(q_0) < 1$ ise $h'$, $[u, v]$ üzerinde en küçük değerini bir iç noktada alır. $h'(q_0) = 1$ ise ya en küçük değer $1$'den küçüktür ve bir iç noktada alınır, ya da $1$'dir ve $q_0$'da alınır. İkisi de @lem:logi-minimum ile çelişir.
:::

Lojistik dönüşüm için teoremin iki sonucu vardır ve bunlar @alg:logi-diagram algoritmasını haklı çıkarır.

::: corollary cor:logi-one-cycle (Tek çeken çevrim)
$1 < \mu \le 4$ olsun. O zaman $f_\mu$'nün en çok bir çeken çevrimi vardır ve böyle bir çevrimi varsa doğrudan havzası $\frac12$'yi içerir, dolayısıyla $\frac12$'nin yörüngesi bu çevrime yakınsar.
:::

::: proof
$f_\mu'(0) = \mu > 1$ olduğu için $0$ sabit noktası iter. Çeken bir çevrimin doğrudan havzası $0$'ı içeremez, çünkü o zaman $0$ çevrim tarafından çekilirdi, oysa $0$ iten bir sabit noktadır. $1$'i de içeremez, çünkü o zaman $f_\mu(1) = 0$ doğrudan havzada olurdu. Dolayısıyla @thm:logi-singer gereğince tek kritik nokta olan $\frac12$'yi içerir. İki farklı çeken çevrimin doğrudan havzaları ayrıktır, bu yüzden en çok bir çeken çevrim vardır.
:::

$\mu = 4$ iken $\frac12$'nin yörüngesi $\frac12, 1, 0, 0, \ldots$ olur ve iten sabit noktada biter. Dolayısıyla $f_4$'ün hiç çeken çevrimi yoktur. $S f < 0$ varsayımı önemlidir. Artan bir fonksiyon köşegeni üç kez kesebilir ve eğimler sırasıyla $1$'den küçük, $1$'den büyük ve $1$'den küçük olabilir. $f(0) = f(1) = 0$, $f'(0) > 1$ olan, bir kritik noktası ve böyle artan bir kolu bulunan bir $[0, 1]$ dönüşümü alın. Alttaki çeken sabit noktası iki iten noktanın arasında kalır, dolayısıyla doğrudan havzası ne kritik noktayı ne de $[0, 1]$'in bir ucunu içerir. @thm:logi-singer gereğince Schwarz türevi bir yerde pozitiftir. @exr:logi-convex, $S f < 0$ olmasının $1/\sqrt{|f'|}$ fonksiyonunun dışbükey olması demek olduğunu gösterir.

::: check chk:logi-schwarzian
1. $f(x) = e^x$ için ve $x > 0$ olmak üzere $f(x) = x^3$ için $S f$ ifadesini hesaplayın.
2. $f$ için $S f < 0$ olsun. $(f^3)'(x) \ne 0$ olan bir $x$ noktasında $S(f^3)$ ifadesinin işareti nedir?
3. $\mu = 3.2$ iken @cor:logi-one-cycle gereğince $[0, 1]$ aralığının hangi noktası $2$-çevriminin doğrudan havzasındadır?
:::
