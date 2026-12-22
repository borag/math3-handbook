---
title: Hiperbolik sabit noktalar
source: content/N10-dynamical-systems/02-hartman-grobman/02-hgr-hyperbolic.md
source_hash: "3be8a259"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$p$ sabit noktasının yakınında bir $C^1$ dönüşüm kendi türevine yakındır: $f(p + y) = p + Df(p) y + o(|y|)$. Bu kısım, türevin $p$ yakınındaki yörüngelerin ne yaptığını ne zaman belirlediğini sorar ve en basit durumda, yani türevin büzen olduğu durumda, yanıt verir.

## Tanım

::: definition def:hgr-hyperbolic-fixed-point (Hiperbolik sabit nokta)
$f$, $U \subseteq \mathbb{R}^n$ açık kümesinden $\mathbb{R}^n$'ye giden, $p$ sabit noktasına sahip bir $C^1$ dönüşüm olsun ve $A = Df(p)$ tersinir olsun. $A$ bir hiperbolik doğrusal dönüşüm (@def:hgr-hyperbolic-linear) ise $p$ noktasına **hiperbolik sabit nokta** (hyperbolic fixed point) denir. Asal periyodu $k$ olan bir $p$ periyodik noktası, $f^k$ için hiperbolik bir sabit nokta ise hiperbolik periyodik noktadır.
:::

$A$'nın her özdeğerinin modülü $1$'den küçükse hiperbolik sabit nokta bir *çukur*, her özdeğerin modülü $1$'den büyükse bir *kaynak*, diğer durumlarda bir *eyer*dir. Bir boyutta $A = f'(p)$ olur ve çukurlar ile kaynaklar, $f'(p) \ne 0$ olduğunda @thm:orb-attracting ve @prop:orb-repelling içindeki çeken ve iten sabit noktalardır. @sec:orb-cobweb kısmındaki nötr sabit noktalar hiperbolik olmayanlardır. @prop:orb-cycle-derivative gereğince $D(f^k)(p) = Df(f^{k-1}(p)) \cdots Df(f(p)) \, Df(p)$ olur ve bir çevrimin farklı noktalarına ait matrisler zincir kuralıyla eşleniktir, bu yüzden bir çevrimin ya bütün noktaları hiperboliktir ya da hiçbiri değildir.

::: example ex:hgr-henon (Hénon dönüşümünün sabit noktaları)
Hénon dönüşümü [@henon1976] şudur:
$$ H(x, y) = (1 - a x^2 + y, \ b x) , $$ {#eq:hgr-henon}
burada $a = 1.4$ ve $b = 0.3$'tür. Bir sabit noktada $y = bx$ ve $a x^2 + (1 - b) x - 1 = 0$ olur, dolayısıyla şunu buluruz:
$$ x = \frac{-(1 - b) \pm \sqrt{(1 - b)^2 + 4a}}{2a} , $$
yani $x_+ = 0.6314$ ve $x_- = -1.1314$. Türev, satırları $(-2ax, 1)$ ve $(b, 0)$ olan matristir; izi $-2ax$, determinantı $-b$'dir. $p_+ = (0.6314, 0.1894)$ noktasında özdeğerleri $-1.9237$ ve $0.1559$'dur, bu yüzden $p_+$ bir eyerdir ve kararsız tarafta bir yansıma vardır. $p_- = (-1.1314, -0.3394)$ noktasında özdeğerleri $3.2598$ ve $-0.0920$'dır ve $p_-$ da bir eyerdir. @fig:hgr-opening içindeki resim, $p_+$ yakınındaki yörüngeleri gösterir.
:::

## Akışlar ve birim zaman dönüşümleri

Bir akış ile onun birim zaman dönüşümü aynı denge noktalarına ve sabit noktalara, ayrıca aynı hiperboliklik kavramına sahiptir.

::: proposition prop:hgr-time-one (Bir denge noktasında birim zaman dönüşümü)
$\mathbf{p}$, $\mathbf{f}$ fonksiyonu $C^1$ sınıfından olan $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sisteminin bir denge noktası olsun, $B = D\mathbf{f}(\mathbf{p})$ olsun ve $\varphi_1$ akışın birim zaman dönüşümü olsun. O zaman $D\varphi_1(\mathbf{p}) = e^{B}$ olur ve ancak ve ancak $\mathbf{p}$ hiperbolik bir denge noktasıysa (@def:lzn-hyperbolic) $\varphi_1$'in hiperbolik bir sabit noktasıdır. $e^B$'nin kararlı alt uzayı $B$'nin kararlı alt uzayıdır; kararsız alt uzaylar için de aynısı geçerlidir.
:::

::: proof
@prop:lzn-flow-derivative gereğince $D\varphi_t(\mathbf{p}) = e^{tB}$ olur. $\mu$, $B$'nin bir özdeğeriyse $e^{\mu}$, $e^B$'nin aynı genelleştirilmiş özuzaya sahip bir özdeğeridir ve $e^B$'nin her özdeğeri bu biçimde ortaya çıkar. $|e^{\mu}| = e^{\operatorname{Re} \mu}$ olduğundan, $\operatorname{Re} \mu$ negatif, sıfır ya da pozitif olduğunda modül sırasıyla $1$'den küçük, $1$'e eşit ya da $1$'den büyüktür.
:::

Birim zaman dönüşümü olmayan dönüşümler için karşıt yön geçerli değildir. $(x, y) \mapsto (-2x, y/2)$ düzlem dönüşümü hiperbolik bir eyerdir, ama @sec:hgr-linear-maps kısmının sonundaki açıklama gereğince hiçbir doğrusal akışın birim zaman dönüşümü değildir. @fig:hgr-time-one içindeki resim, bir eyer yakınındaki akışı kendi birim zaman dönüşümünün yörüngeleriyle karşılaştırır.

::: figure fig:hgr-time-one {fig=n10-hgr-time-one panels=2 width=1.0}
(a) $x' = -x$, $y' = y + x^2$ sisteminin orijindeki eyeri yakınında çözümler; renkli olarak kararlı eğri $y = -x^2/3$ ve kararsız eğri $x = 0$ gösterilmiştir. (b) Aynı sistemin birim zaman dönüşümünün yörüngeleri: noktalar, çözümlerin tam sayı zamanlarında geçtiği noktalardır ve (a) resmindeki eğriler üzerinde yer alır.
:::

## Çukurlar çeker

Uyarlanmış norm, doğrusal büzülmeyi $f$'nin $p$ yakınındaki bir büzülmesine dönüştürür.

::: proposition prop:hgr-sink (Çukurlar çeker)
$p$, $C^1$ dönüşümü $f$'nin bir çukuru olsun; $\lambda < 1$ ve $\lVert \cdot \rVert$ normu, $A = Df(p)$ ve $E^s = \mathbb{R}^n$ için @thm:hgr-adapted-norm içindeki gibi olsun. $\lambda < \mu < 1$ koşulunu sağlayan her $\mu$ için öyle bir $r > 0$ vardır ki bu normda $p$ merkezli $r$ yarıçaplı $B$ yuvarı için $f(B) \subseteq B$ olur ve şu eşitsizlik sağlanır:
$$ \lVert f^k(x) - p \rVert \le \mu^k \lVert x - p \rVert \qquad (x \in B, \ k \ge 0) . $$
:::

::: proof
$f(p + y) = p + Ay + R(y)$ yazalım. O zaman $DR(0) = 0$ olur ve $DR$ sürekli olduğundan, $\lVert y \rVert \le r$ için $\lVert DR(y) \rVert \le \mu - \lambda$ olacak şekilde bir $r > 0$ vardır. Yuvar dışbükeydir, bu yüzden ortalama değer eşitsizliği (@thm:bder-mean-value) orada $\lVert R(y) \rVert \le (\mu - \lambda) \lVert y \rVert$ verir. Bu durumda $\lVert f(p + y) - p \rVert \le \lambda \lVert y \rVert + (\mu - \lambda) \lVert y \rVert = \mu \lVert y \rVert$ olur; bu da $f(B) \subseteq B$ olduğunu ispatlar ve tümevarım istenen eşitsizliği verir.
:::

Bu önerme, N4'teki @thm:lzn-attracting teoreminin dönüşüm biçimidir ve bir boyutta @thm:orb-attracting teoremine dönüşür. Kaynak, $f^{-1}$'in bir çukurudur ve $f^{-1}$, ters fonksiyon teoremiyle (@thm:bder-inverse-function) $p$ yakınında vardır. Bu yüzden bir kaynağın yakınındaki, $p$'den farklı her nokta bir komşuluğu terk eder. Eyer daha zordur: bazı noktalar $p$'ye yakınsar, çoğu uzaklaşır ve sonraki kısım, resmin yine doğrusal dönüşümün resmi olduğunu gösterir.

::: check chk:hgr-hyperbolic
1. $(x, y) \mapsto (x/2 + y^2, 3y + x^3)$ dönüşümünün $0$ sabit noktasını sınıflandırın.
2. $a = 0$ ve $b = 0.3$ için Hénon dönüşümünün sabit noktalarını bulun ve sınıflandırın.
3. $x' = -x$, $y' = -2y$ sisteminin birim zaman dönüşümü $(x, y) \mapsto (e^{-1} x, e^{-2} y)$'dir. Orijin bu dönüşümün bir çukuru mudur?
:::
