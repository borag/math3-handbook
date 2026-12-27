---
title: Üstel dönüşüm
source: content/G4-manifolds/12-lie-groups/04-lgp-exponential.md
source_hash: "2a0072e8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathrm{GL}_n(\mathbb{R})$ üzerinde $A$'nın sol değişmez alanı $A^L(g) = gA$ ile verilir. $I$'dan geçen integral eğrisi $\gamma' = \gamma A$, $\gamma(0) = I$ denklemini çözer ve @def:matrix-exponential içindeki [[matrix-exponential|matris üsteli]] çözümü $\gamma(t) = e^{tA}$ olarak verir. Bu çözüm bütün $t$ için tanımlıdır. $e^{(s + t)A} = e^{sA} e^{tA}$ eşitliğini sağlar, yani $(\mathbb{R}, +)$ grubundan bu gruba bir homomorfizmadır. Afin grupta $E_1 + E_2$ alanının $(1, 0)$'dan geçen integral eğrisi $(e^t, e^t - 1)$ eğrisidir (@fig:lgp-left-invariant) ve @eq:lgp-affine eşitliği $(e^s, e^s - 1)(e^t, e^t - 1) = (e^{s + t}, e^{s + t} - 1)$ sonucunu verir. Bu kısım, her sol değişmez alanın bu biçimde davrandığını gösterir.

::: definition def:lgp-one-parameter-subgroup (Tek parametreli alt grup)
Bir $G$ Lie grubunda, $\gamma(s + t) = \gamma(s) \gamma(t)$ eşitliğini sağlayan, yani homomorfizma olan pürüzsüz bir $\gamma \colon \mathbb{R} \to G$ dönüşümüne **tek parametreli alt grup** (one-parameter subgroup) denir.
:::

::: lean def:lgp-one-parameter-subgroup
:::

Ad geleneseldir: alt grup, görüntüsü değil dönüşümün kendisidir. $S^1$ üzerinde $t \mapsto e^{ict}$ dönüşümleri, $T^2$ üzerinde ise $t \mapsto (e^{iat}, e^{ibt})$ dönüşümleri tek parametreli alt gruplardır. $b/a$ irrasyonel ise ikincisinin görüntüsü $T^2$ içinde yoğundur (@prop:sie-dense-line).

::: theorem thm:lgp-exponential (Tek parametreli alt gruplar) {lean="none: the statement uses maximal integral curves, which this library has not defined yet"}
$G$ bir Lie grubu olsun, $v \in \mathfrak{g}$ alın ve $\gamma_v$, $v^L$ alanının $\gamma_v(0) = e$ koşulunu sağlayan maksimal integral eğrisi olsun.

1. $v^L$ alanı tamdır ve akışı $\theta_t(g) = g \gamma_v(t)$ ile, yani $\gamma_v(t)$ ile sağ ötelemeyle verilir.
2. $\gamma_v$ eğrisi, $\gamma_v'(0) = v$ olan bir tek parametreli alt gruptur. Her tek parametreli alt grup $\gamma$, $v = \gamma'(0)$ için $\gamma_v$'ye eşittir.
:::

::: proof
1. @thm:vff-integral-curves gereğince $\gamma_v$, bir $(-\varepsilon, \varepsilon)$ aralığında tanımlıdır. $g \in G$ için $t \mapsto g \gamma_v(t) = L_g(\gamma_v(t))$ eğrisinin hızı $d(L_g) \, v^L(\gamma_v(t)) = v^L(g \gamma_v(t))$ olur, çünkü $v^L$ sol değişmezdir. Demek ki bu eğri $v^L$ alanının $g$'den geçen bir integral eğrisidir ve her $g$ için aynı aralıkta tanımlıdır. Bir $g$'den geçen maksimal integral eğrisi $c$'nin yalnızca bir $b < \infty$ anına kadar tanımlı olduğunu varsayalım. $t_0 \in (b - \varepsilon, b)$ alın. O zaman $t \mapsto c(t_0) \gamma_v(t - t_0)$, $t_0$ anında $c(t_0)$'dan geçen ve $t_0 + \varepsilon > b$ anına kadar yaşayan bir integral eğrisidir. Bu, maksimallikle çelişir. Aynısı negatif zamanlar için de geçerlidir. Böylece $v^L$ tamdır ve $g$'den geçen integral eğrisi $g \gamma_v(t)$'dir.
2. $s$'yi sabitleyin. $t \mapsto \gamma_v(s + t)$ ve $t \mapsto \gamma_v(s) \gamma_v(t)$ eğrilerinin ikisi de $v^L$ alanının $\gamma_v(s)$'den geçen integral eğrileridir: birincisi zamanın kaydırılmasıyla, ikincisi 1. madde gereğince. Tekliğe göre $\gamma_v(s + t) = \gamma_v(s) \gamma_v(t)$. Tersine, $\gamma'(0) = v$ olan bir tek parametreli alt grup $\gamma$ alın. $\gamma(t + s) = L_{\gamma(t)} \gamma(s)$ eşitliğinin $s$'ye göre $s = 0$'daki türevini alın: $\gamma'(t) = d(L_{\gamma(t)})_e \, v = v^L(\gamma(t))$. Demek ki $\gamma$, $v^L$ alanının $e$'den geçen bir integral eğrisidir ve $\gamma = \gamma_v$.
:::

Sol değişmez bir alanın akışı bir sağ ötelemedir. Bu bir rastlantı değildir: sağ ötelemeler sol ötelemelerle değişmelidir ve alanın görmediği dönüşümler sol ötelemelerdir.

::: definition def:lgp-exponential (Üstel dönüşüm) {lean="none: Mathlib has no exponential map of a Lie group"}
$\exp(v) = \gamma_v(1)$ ile tanımlanan $\exp \colon \mathfrak{g} \to G$ dönüşümüne $G$ **Lie grubunun üstel dönüşümü** (exponential map of a Lie group) denir.
:::

$s \in \mathbb{R}$ için $t \mapsto \gamma_v(st)$ eğrisi, $0$'da hızı $sv$ olan bir tek parametreli alt gruptur. Teoreme göre $\gamma_{sv}(t) = \gamma_v(st)$ olur ve $\exp(tv) = \gamma_v(t)$ elde ederiz: tek parametreli alt gruplar, $t \mapsto \exp(tv)$ eğrileridir.

::: proposition prop:lgp-exp-local (Üstel dönüşümün özellikleri) {lean="none: the statement uses the exponential map of a Lie group, which this library has not defined yet"}
1. $\exp$ dönüşümü pürüzsüzdür ve $d\exp_0 \colon \mathfrak{g} \to T_eG$ birim dönüşümdür. Dolayısıyla $\exp$, $\mathfrak{g}$ içinde $0$'ın bir komşuluğunu $e$'nin bir komşuluğu üzerine difeomorf olarak götürür.
2. $H$ bir matris Lie grubuysa ve $A \in \mathfrak{h}$ ise $\exp(A) = e^A$ olur. Özel olarak her $t$ için $e^{tA} \in H$.
:::

::: proof
1. $G \times \mathfrak{g}$ üzerinde $\Xi(g, v) = \big( v^L(g), 0 \big)$ tanımlayın. Bu pürüzsüzdür, çünkü $v^L(g) = dm\big( (g, 0), (e, v) \big)$ ifadesi $(g, v)$'ye pürüzsüz olarak bağlıdır. @thm:lgp-exponential gereğince integral eğrileri $t \mapsto (g \gamma_v(t), v)$ eğrileridir ve bütün $t$ için tanımlıdır. @thm:vff-fundamental-flows gereğince akışı $\Theta$ pürüzsüzdür, dolayısıyla $\exp(v) = \mathrm{pr}_1 \Theta_1(e, v)$ pürüzsüzdür. Sonra $d\exp_0(v) = \frac{d}{dt}\big|_{t = 0} \exp(tv) = \gamma_v'(0) = v$. Gerisini ters fonksiyon teoremi (@thm:tgt-inverse-function) verir.
2. $H$ üzerinde $A$'nın sol değişmez alanı, $\mathrm{GL}_n(\mathbb{R})$ üzerindeki $A^L$ ile $\iota$-ilişkilidir (@prop:lgp-commutator ispatı). Dolayısıyla $I$'dan geçen integral eğrisi, $A^L$ alanının $\mathrm{GL}_n(\mathbb{R})$ içinde $I$'dan geçen bir integral eğrisidir, yani $e^{tA}$'dır.
:::

$e$'nin bir komşuluğunda tanımlı olan, $\exp$'in $e$ yakınındaki tersine $\log$ diyoruz. 1. madde gereğince $\log$ pürüzsüzdür ve $d\log_e$ birim dönüşümdür. Bu yüzden bir matris grubunda $\log(g) = (g - I) + O(\lVert g - I \rVert^2)$.

## Dönmeler

$SO(3)$ içinde üstel dönüşümün kapalı bir biçimi vardır.

::: proposition prop:lgp-rodrigues (Rodrigues formülü) {lean="none: this library has not stated it yet"}
Bir birim vektör $\mathbf{n}$ ve $t \in \mathbb{R}$ için, $K = \hat{\mathbf{n}}$ olmak üzere,
$$ \exp(tK) = e^{tK} = I + \sin t \, K + (1 - \cos t) \, K^2 = R(\mathbf{n}, t) . $$ {#eq:lgp-rodrigues}
Dolayısıyla $\exp \colon \mathfrak{so}(3) \to SO(3)$ örtendir ve $SO(3)$'ün tek parametreli alt grupları, sabit bir eksen etrafında sabit bir $c$ hızıyla yapılan $t \mapsto R(\mathbf{n}, ct)$ dönmeleridir.
:::

::: proof
$\mathbf{x} \in \mathbb{R}^3$ için $K^2 \mathbf{x} = \mathbf{n} \times (\mathbf{n} \times \mathbf{x}) = (\mathbf{n} \cdot \mathbf{x}) \mathbf{n} - \mathbf{x}$. Dolayısıyla $K^2 = \mathbf{n}\mathbf{n}^{\mathsf{T}} - I$ ve $K\mathbf{n} = \mathbf{0}$ olduğundan $K^3 = K\mathbf{n}\mathbf{n}^{\mathsf{T}} - K = -K$. O zaman $K^{2m+1} = (-1)^m K$ ve $K^{2m+2} = (-1)^m K^2$ olur ve @def:matrix-exponential içindeki seri ikiye ayrılır:
$$ e^{tK} = I + \Big( t - \frac{t^3}{3!} + \frac{t^5}{5!} - \cdots \Big) K + \Big( \frac{t^2}{2!} - \frac{t^4}{4!} + \cdots \Big) K^2 = I + \sin t \, K + (1 - \cos t) \, K^2 . $$
Bu, @eq:smf-rodrigues içindeki $R(\mathbf{n}, t)$, yani $\mathbf{n}$ etrafında $t$ kadar dönmedir. @lem:smf-axis gereğince her dönme bir $R(\mathbf{n}, \theta)$'dır, dolayısıyla $\exp$ örtendir. $\mathfrak{so}(3)$'ün her elemanı bir birim $\mathbf{n}$ için $cK$'dır ve $\exp(t cK) = R(\mathbf{n}, ct)$.
:::

Bölüm 1 bu formülle @eq:smf-rodrigues olarak, verilen bir eksen ve açıyla tanımlı bir dönme biçiminde karşılaşmıştı. Şimdi formül $\theta \hat{\mathbf{n}}$ çarpık simetrik matrisinin üstelidir, dolayısıyla her dönme bir tek parametreli alt grup üzerindedir. Bu formüle **Rodrigues formülü** (Rodrigues' formula) denir [@rodrigues1840]. @prop:smf-so3-ball içindeki yuvarda $\mathbf{v}$ noktası $R(\mathbf{v}/\lVert \mathbf{v} \rVert, \lVert \mathbf{v} \rVert) = \exp(\hat{\mathbf{v}})$ dönmesini temsil eder. Yani yuvar, $\exp$'in uzunluğu en çok $\pi$ olan vektörler üzerindeki görüntüsüdür. Bir tek parametreli alt grup bir çap boyunca ilerler, bir sınır noktasında yuvardan çıkar ve aynı dönmeyi temsil eden karşıt noktadan geri girer (@fig:lgp-exponential).

::: figure fig:lgp-exponential {fig=g4-lgp-exponential width=1.0}
@prop:smf-so3-ball içindeki $\pi$ yarıçaplı yuvarda $SO(3)$'ün tek parametreli alt grupları. (a) $t \mapsto \exp(t\hat{\mathbf{n}})$ biçimindeki üç alt grup, her biri $I$ merkezinden geçen bir çaptır ve $t = -\pi$'den $t = \pi$'ye kadar gider. (b) $t \in [0, 2\pi]$ için $R(\mathbf{n}, t)$ alt grubu: $t = \pi$'de sınıra ulaşır, aynı dönme olan karşıt noktaya atlar ve merkeze döner.
:::

Üstel dönüşüm her kompakt bağlantılı Lie grubu için örtendir. Bu teorem grup üzerinde bir Riemann metriği gerektirir ve bu bölümün kapsamı dışındadır [@hall2015]. $T^n$ simidi için üstel dönüşüm, örten olan $(t_1, \dots, t_n) \mapsto (e^{it_1}, \dots, e^{it_n})$ dönüşümüdür. $T^n$ değişmeli olduğundan bu dönüşüm bir homomorfizmadır.

## Üstelin örten olmadığı bir grup

Kompakt olmayan gruplarda, grup bağlantılı olsa bile $\exp$ bazı elemanları kaçırabilir.

::: proposition prop:lgp-sl2-not-onto (SL(2, R)'nin üstel dönüşümü örten değildir) {lean="none: this library has not stated it yet"}
Her $X \in \mathfrak{sl}(2, \mathbb{R})$ için $\operatorname{tr} e^X \ge -2$ olur ve eşitlik yalnızca $e^X = -I$ ise sağlanır. Dolayısıyla
$$ g = \begin{pmatrix} -2 & 0 \\ 0 & -1/2 \end{pmatrix} \in SL(2, \mathbb{R}) $$
matrisi, hiçbir $X \in \mathfrak{sl}(2, \mathbb{R})$ için $\exp(X)$ değildir.
:::

::: proof
İzi $0$ olan $2 \times 2$ bir matris, Cayley-Hamilton teoremi gereğince $X^2 = -\det(X) I$ eşitliğini sağlar. $\delta = -\det X$ olsun, yani $X^2 = \delta I$. Seriyi üç durumda toplayın. $\delta = \mu^2 > 0$ ise çift ve tek kuvvetler $e^X = \cosh\mu \, I + \frac{\sinh\mu}{\mu} X$ verir ve bunun izi $2\cosh\mu \ge 2$'dir. $\delta = 0$ ise $e^X = I + X$ olur ve izi $2$'dir. $\delta = -\omega^2 < 0$ ise $e^X = \cos\omega \, I + \frac{\sin\omega}{\omega} X$ olur ve izi $2\cos\omega \ge -2$'dir. Eşitlik için $\cos\omega = -1$ gerekir, dolayısıyla $\sin\omega = 0$ ve $e^X = -I$. $g$ matrisinin izi $-5/2 < -2$'dir.
:::

$SL(2, \mathbb{R})$ bağlantılıdır, dolayısıyla @lem:lgp-generated gereğince $\exp$'in görüntüsü yine de onu üretir. Burada $g = (-I) \operatorname{diag}(2, 1/2) = \exp(\pi F') \exp\big( (\ln 2) H \big)$ olur. Bu eşitlikte $F' = E - F$ ve $H$, @eq:lgp-sl2-brackets içindeki matrislerdir. Yani $g$, iki üstelin çarpımıdır. @fig:lgp-sl2 boşluğu gösterir.

::: figure fig:lgp-sl2 {fig=g4-lgp-sl2 width=1.0}
$SL(2, \mathbb{R})$ içinde $\exp$'in görüntüsü. (a) $X \in \mathfrak{sl}(2, \mathbb{R})$ için $e^X$'in izinin $\delta = -\det X$'e göre grafiği: $\delta < 0$ için $2\cos\sqrt{-\delta}$, $\delta > 0$ için $2\cosh\sqrt{\delta}$. Eğri hiçbir zaman $-2$'nin altına inmez ve $-2$'nin altındaki iz bandı kaçırılır. (b) $SL(2, \mathbb{R})$'nin $\operatorname{diag}(x, 1/x)$ köşegen matrisleri, $(x, 1/x)$ düzleminde bir hiperboldür. $x > 0$ kolu, izi $0$ olan köşegen matrislerin $\exp$'idir. $x < 0$ kolunda yalnızca $-I$ noktası bir üsteldir ve $g$ işaretlenmiştir.
:::

## Üstelin hesaplanması

A1, $e^A$'yı ölçekleme ve kare alma yöntemiyle hesapladı (@alg:expm). `examples/G4/liegroup` paketi bu kısmın formüllerini kayan noktalı sayılarla test etmek için aynı yöntemi kullanır.

::: algorithm alg:lgp-exp (Bir Lie cebirindeki matrisin üsteli)
girdi: bir kare matris $A$, örneğin $\mathfrak{so}(3)$ ya da $\mathfrak{sl}(2, \mathbb{R})$ içinde.

1. $B = A/2^s$ matrisinin satır toplamı normu en çok $\frac{1}{2}$ olacak şekilde en küçük $s \ge 0$ değerini seçin.
2. $e^B$'nin Taylor serisini $B^{18}/18!$ terimine kadar toplayın.
3. Sonucun karesini $s$ kez alın.

çıktı: $e^A$; bağıl hata, kare almaların yuvarlama hatasına yakındır.
:::

```go file=examples/G4/liegroup/liegroup.go region=exp
// Exp returns e^A by scaling and squaring: it halves A until its norm is at most 1/2, sums the Taylor series
// of the small matrix to 18 terms, and squares the result as many times as it halved.
func Exp(a Mat) Mat {
    n := len(a)
    s := 0
    for nm := Norm(a); nm > 0.5; nm /= 2 {
        s++
    }
    b := Comb(math.Ldexp(1, -s), a, 0, a)
    sum, term := Identity(n), Identity(n)
    for k := 1; k <= 18; k++ {
        term = Comb(1/float64(k), Mul(term, b), 0, b)
        sum = Comb(1, sum, 1, term)
    }
    for i := 0; i < s; i++ {
        sum = Mul(sum, sum)
    }
    return sum
}
```

Testler, bileşenleri $[-6, 6]$ aralığında olan $200$ rastgele $\mathbf{w}$ için $\hat{\mathbf{w}}$'nin `Exp` değerini @eq:lgp-rodrigues ile karşılaştırır ve $10^{-11}$ düzeyinde uyum bulur. Sonuçların ortogonal ve determinantı $1$ olduğunu kontrol ederler, böylece $\exp$'in $\mathfrak{so}(3)$'ü $SO(3)$ içine götürdüğü görülür. $500$ rastgele $X \in \mathfrak{sl}(2, \mathbb{R})$ için, @prop:lgp-sl2-not-onto ile söylendiği gibi, $-I$ olmayan hiçbir $e^X$'in izinin $-2$ ya da daha küçük olmadığını doğrularlar. Ayrıca değişmeli iki matris için $e^{A + B} = e^A e^B$ eşitliğini, değişmeli olmayan $E$ ve $F$ için ise bu eşitliğin bozulduğunu kontrol ederler.

::: check chk:lgp-exponential
1. $SL(2, \mathbb{R})$ içinde $\begin{pmatrix} t & 0 \\ 0 & -t \end{pmatrix}$ ve $\begin{pmatrix} 0 & t \\ 0 & 0 \end{pmatrix}$ matrislerinin $\exp$ değerini hesaplayın.
2. Afin grupta $(1, 0)$ noktasında hızı $v_2 = \partial/\partial b$ olan tek parametreli alt grubu bulun.
3. $\begin{pmatrix} -1 & 1 \\ 0 & -1 \end{pmatrix} \in SL(2, \mathbb{R})$ bir üstel midir? @prop:lgp-sl2-not-onto ispatını kullanın.
:::
