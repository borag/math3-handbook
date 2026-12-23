---
title: "Kuaterniyon cebirleri"
source: content/T5-local-fields/11-hilbert-symbol/08-lqfm-quaternion.md
source_hash: "0fc7fa24"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rankı $4$ olan biricik anizotrop form bir cebirin normudur. Bu bölümde $(a, b)$ sembol olduğundan @def:csa-quaternion-algebra tanımındaki [[quaternion-algebra|kuaterniyon cebiri]] için $\mathsf A_{a, b}$ yazıyoruz. Bu cebirin, $i^2 = a$, $j^2 = b$ ve $ji = -ij$ olan $1, i, j, ij$ tabanı vardır. @eq:csa-norm gereğince normu şu kuadratik formdur:
$$ N(x_0 + x_1i + x_2j + x_3ij) = x_0^2 - ax_1^2 - bx_2^2 + abx_3^2 , \qquad N \cong \langle 1, -a, -b, ab \rangle . $$ {#eq:lqfm-quaternion-norm}
Norm çarpımsaldır: $N(xy) = N(x)N(y)$ (@prop:csa-quaternion-norm). @prop:csa-quaternion-simple gereğince iki durum vardır. $N$ izotropsa $\mathsf A_{a, b} \cong M_2(K)$, yani matrislerin cebiridir. $N$ anizotropsa $\mathsf A_{a, b}$ bir bölme cebiridir.

$v = x_1i + x_2j + x_3ij$ olmak üzere bir $x_0 + v$ kuaterniyonunun *saf kısmı* $v$'dir. $x_0 = 0$ ise kuaterniyon *saftır*. Saf $v$ için $N(v) = -v^2$'dir.

::: lemma lem:lqfm-quaternion-norm (Norm cebiri belirler) {lean="none: Mathlib has quaternion algebras, but not the link between their isomorphism and their norm forms"}
$K$, karakteristiği $2$ olmayan bir cisim olsun. $K$ üzerindeki iki kuaterniyon cebiri, ancak ve ancak normları denk kuadratik formlarsa izomorftur.
:::

::: proof
*Cebirden norma.* Saf kuaterniyonlar taban kullanılmadan betimlenebilir. $(x_0 + v)^2 = x_0^2 + v^2 + 2x_0v$ ve $v^2 = -N(v) \in K$ eşitliklerinden, ancak ve ancak $x_0 = 0$ ya da $v = 0$ ise $x^2 \in K$ olduğunu görürüz. Demek ki $x \neq 0$ ancak ve ancak $x^2 \in K$ ve $x \notin K$ ise saftır. Dolayısıyla cebirlerin bir $\varphi : \mathsf A \to \mathsf A'$ izomorfizması saf kuaterniyonları saf kuaterniyonlara götürür. $K$ üzerinde birim dönüşümdür. Demek ki $N(\varphi(x_0 + v)) = x_0^2 - \varphi(v)^2 = x_0^2 - v^2 = N(x_0 + v)$'dir ve normlar denktir.

*Normdan cebire.* $\mathsf A = \mathsf A_{a, b}$ ve $\mathsf A'$'nün normları denk olsun. $N_0$ ve $N_0'$, saf kuaterniyonların $V$ ve $V'$ uzayları üzerindeki normlar olsun. O zaman $N \cong \langle 1 \rangle \perp N_0$ ve $N' \cong \langle 1 \rangle \perp N_0'$'dür. @thm:lqfm-cancellation gereğince $N_0 \cong N_0'$'dür. Demek ki $N_0'(f(v)) = N_0(v)$ olan, birebir örten ve doğrusal bir $f : V \to V'$ dönüşümü vardır. $u = f(i)$ ve $w = f(j)$ koyun. O zaman $u^2 = -N_0'(u) = -N_0(i) = a$ ve aynı biçimde $w^2 = b$'dir. Şimdi $i$ ve $j$, $N_0$ için ortogonaldir, dolayısıyla $u$ ve $w$, $N_0'$ için ortogonaldir. Demek ki $N_0'(u + w) = N_0'(u) + N_0'(w)$, yani $(u + w)^2 = u^2 + w^2$'dir. Bu, $uw + wu = 0$ olduğunu söyler. @lem:csa-quaternion-maps gereğince $\varphi(i) = u$ ve $\varphi(j) = w$ olan bir $\varphi : \mathsf A_{a, b} \to \mathsf A'$ homomorfizması vardır. Çekirdeği bir idealdir ve $1$'i içermez. $\mathsf A_{a, b}$ basit olduğundan $\varphi$ birebirdir. İki cebirin de boyutu $4$'tür, dolayısıyla $\varphi$ bir izomorfizmadır.
:::

::: theorem thm:lqfm-quaternion (Bir yerel cisim üzerinde kuaterniyon cebirleri) {lean="none: the proof needs the Hilbert symbol as a norm condition and the norm forms of quaternion algebras, which this library has not stated yet"}
$K$, karakteristiği $2$ olmayan bir yerel cisim olsun.

1. $a, b \in K^\times$ için ancak ve ancak $(a, b) = 1$ ise $\mathsf A_{a, b} \cong M_2(K)$'dir.
2. İzomorfizma farkıyla, $K$ üzerinde bölme cebiri olan tam olarak bir $D$ kuaterniyon cebiri vardır. Demek ki ancak ve ancak $(a, b) = -1$ ise $\mathsf A_{a, b} \cong D$'dir.
3. Denklik farkıyla, $D$'nin normu, $K$ üzerinde rankı $4$ olan biricik anizotrop kuadratik formdur.
:::

::: proof
1. $N$'nin ancak ve ancak $(a, b) = 1$ ise izotrop olduğunu gösteriyoruz. $(a, b) = 1$ ve $(x, y, z) \neq 0$ ile $z^2 = ax^2 + by^2$ olsun. O zaman $z + xi + yj \neq 0$'ın normu $z^2 - ax^2 - by^2 = 0$'dır. Karşıtı için $x \neq 0$ ile $N(x) = 0$ olsun. Bu, $x_0^2 - ax_1^2 = b\,(x_2^2 - ax_3^2)$ demektir. $a$ bir kareyse $(a, b) = 1$'dir. Değilse iki taraf, $\alpha = x_0 + x_1\sqrt a$'nın normu ve $b$ ile $\beta = x_2 + x_3\sqrt a$'nın normunun çarpımıdır. $\alpha$ ve $\beta$'dan biri $0$ ise öteki de $0$'dır ve $x = 0$ olur. Demek ki ikisi de $0$'dan farklıdır ve $b = N(\alpha/\beta)$'dır. @prop:lqfm-norm gereğince $(a, b) = 1$'dir.

2. @thm:lqfm-symbol gereğince $(a, b) = -1$ olan $a, b$ vardır, dolayısıyla bir bölme cebiri vardır. Normu anizotroptur ve rankı $4$'tür. @cor:lqfm-anisotropic gereğince rankı $4$ olan bütün anizotrop formlar denktir. Demek ki böyle iki bölme cebirinin normları denktir ve @lem:lqfm-quaternion-norm gereğince cebirler izomorftur.

3. Bu yine aynı sonuçtur.
:::

$(a, b) = 1$'i @prop:lqfm-norm önermesindeki koşul olarak okursak birinci madde her cisim üzerinde geçerlidir. Öteki iki madde özeldir. $\mathbb{Q}$ üzerinde bölme cebiri olan sonsuz sayıda kuaterniyon cebiri vardır. $\mathbb{R}$ üzerinde teorem doğrudur ve $D$, Hamilton'ın cebiridir. $\mathbb{R}$ üzerinde 3. madde için “işaret farkıyla” eklemeliyiz, çünkü $-N$ formu da anizotroptur.

Teorem diskriminantı açıklar. $\langle 1, -a, -b, ab \rangle$ normunun diskriminantı her zaman $1$'dir ve @eq:lqfm-rules ile kısa bir hesap gereğince $\varepsilon = (-1, -1)(a, b)$'dir. Demek ki @thm:lqfm-isotropy teoreminde bir sıfır için olan $\varepsilon = (-1, -1)$ koşulu, $(a, b) = 1$ koşuludur.

::: example ex:lqfm-hamilton (Yerlerin her birinde Hamilton kuaterniyonları)
$a = b = -1$ olsun. $(-1, -1)_v$ sembolü $v = 2$ ve $v = \infty$ için $-1$, tek sayı olan $p$ için $1$'dir. Demek ki katsayıları $\mathbb{Q}_p$'de olan kuaterniyonlar, tek sayı olan $p$ için $M_2(\mathbb{Q}_p)$ cebiri, $p = 2$ için ise bir bölme cebiridir. Bu yine $n = 4$ için @ex:lqfm-sums-of-squares örneğidir.

$\mathbb{Q}_2$ üzerinde $(5, 2) = -1$ de geçerlidir. Demek ki $\mathsf A_{5, 2} \cong \mathsf A_{-1, -1}$'dir. Bunu görmek için $\mathsf A_{-1, -1}$'de $u^2 = 5$, yani $x^2 + y^2 + z^2 = -5$ olan saf bir $u = xi + yj + zij$ arıyoruz. Bir çözüm $u = i + j + \sqrt{-7}\,ij$'dir, çünkü $1 + 1 - 7 = -5$'tir.
:::

## Bölme cebirine içeriden bakış

$D$ bölme cebirinin, derecesi $4$ olan bir cisim genişlemesi gibi, bir değerlemesi vardır. Onu görmek için iyi bir taban alıyoruz. $L = K(\sqrt\eta)$, uygun bir $\eta$ birimi için, dallanmamış kuadratik genişleme olsun. $K = \mathbb{Q}_2$ için $\eta = 5$ alıyoruz. @prop:lunr-norm-units gereğince $(\eta, \pi) = -1$'dir. Demek ki $D \cong \mathsf A_{\eta, \pi}$'dir. $x_0 + x_1i$ elemanları $L$'nin bir kopyasını oluşturur ve her $x \in D$, $\alpha, \beta \in L$ ile $x = \alpha + \beta j$'dir. Burada $\bar\alpha$ eşlenik olmak üzere $j\alpha = \bar\alpha j$ ve $j^2 = \pi$'dir. O zaman @eq:lqfm-quaternion-norm şöyle okunur:
$$ N(\alpha + \beta j) = N_{L/K}(\alpha) - \pi N_{L/K}(\beta) . $$ {#eq:lqfm-norm-pair}

::: proposition prop:lqfm-quaternion-valuation (Bölme cebirinin değerlemesi) {lean="none: the proof is long and is left to a later pass"}
$D = \mathsf A_{\eta, \pi}$ yukarıdaki gibi olsun ve $x \in D$ için $w(0) = \infty$ olmak üzere $w(x) = v_K(N(x))$ olsun. O zaman
$$ w(\alpha + \beta j) = \min\bigl( 2v_L(\alpha),\ 2v_L(\beta) + 1 \bigr) , $$ {#eq:lqfm-quaternion-valuation}
ve bütün $x, y \in D$ için $w(xy) = w(x) + w(y)$ ve $w(x + y) \geq \min( w(x), w(y) )$'dir. $\mathcal{O}_D = \{ x : w(x) \geq 0 \}$ kümesi $\mathcal{O}_L \oplus \mathcal{O}_Lj$ halkasıdır. $w(x) \geq 1$ olan elemanlar $j\mathcal{O}_D$ idealidir ve $\mathcal{O}_D/j\mathcal{O}_D$, $q^2$ elemanlı cisimdir.
:::

::: proof
$L/K$ dallanmamış olduğundan $v_K(N_{L/K}(\alpha)) = 2v_L(\alpha)$'dır. Demek ki @eq:lqfm-norm-pair eşitliğinde birinci terimin değerlemesi çift sayı, ikincininki tek sayıdır. Bunlar farklıdır, dolayısıyla toplamın değerlemesi küçük olanıdır. Bu, @eq:lqfm-quaternion-valuation eşitliğidir. Çarpım kuralı, $N$ çarpımsal olduğu için geçerlidir. Toplam kuralı @eq:lqfm-quaternion-valuation eşitliğinden çıkar, çünkü $\alpha$ ve $\beta$ koordinatları için $v_L$ bu özelliği taşır.

@eq:lqfm-quaternion-valuation gereğince $w(x) \geq 0$, $v_L(\alpha) \geq 0$ ve $v_L(\beta) \geq 0$ demektir. İki kural $\mathcal{O}_D$'nin bir halka olduğunu gösterir. $w(x) \geq 1$ olan elemanlar $v_L(\alpha) \geq 1$ olanlardır. $w(j) = 1$ olduğundan bunlar $w(y) \geq 0$ olan $jy$ elemanlarıdır. Bölüm halkası $\mathcal{O}_L/\pi\mathcal{O}_L$, yani $L$'nin kalan sınıfı cismidir.
:::

@fig:lqfm-quaternion, $K = \mathbb{Q}_2$ için taban vektörlerinin düzeylerini gösterir.

::: figure fig:lqfm-quaternion {fig=t5-lqfm-quaternion width=0.8}
$\mathbb{Q}_2$ üzerindeki, $i^2 = 5$ ve $j^2 = 2$ olan $\mathsf A_{5, 2}$ bölme cebirinin $1, i, j, ij$ tabanı ve bunların $2$'nin kuvvetleriyle çarpımları. Yükseklik, normun $w$ değerlemesidir. $j$ ile çarpma bir düzey yukarı, $2$ ile çarpma iki düzey yukarı çıkar.
:::

::: example ex:lqfm-quaternion-levels ($\mathbb{Q}_2$ üzerinde düzeyler)
$\mathsf A_{5, 2}$'de $1, i, j, ij$'nin normları $1, -5, -2, 10$'dur. Demek ki, resimdeki gibi, düzeyleri $0, 0, 1, 1$'dir. Ortogonal bir tabandaki düzeyler $\mathcal{O}_D$'nin tamamını göstermez. $1$ ve $i$'nin düzeyi $0$ olduğu hâlde $1 + i$ elemanının normu $1 - 5 = -4$ ve düzeyi $2$'dir. Demek ki $\frac{1 + i}2$'nin düzeyi $0$'dır ve bu eleman $\mathcal{O}_D$'dedir. $L$'de bu, $x^2 - x - 1$'in bir kökü olan $\frac{1 + \sqrt5}2$'dir.
:::

Bölüm 6'nın diliyle, $D$'nin $K$ üzerinde kalan sınıfı derecesi $2$, dallanma indeksi $2$'dir ve $2 \cdot 2 = 4$ onun boyutudur. $D$'de yeni olan $j\alpha = \bar\alpha j$ bağıntısıdır: $j$ ile eşleme, kalan sınıfı cismi üzerinde $c \mapsto c^q$ Frobenius dönüşümü olarak etki eder. Bir cisimde bu, birim dönüşümdür.

::: corollary cor:lqfm-quaternion-fields (Bütün kuadratik genişlemeler tek bir cebirde) {lean="none: the proof needs the uniqueness of the quaternion division algebra, which this library has not stated yet"}
$K$, karakteristiği $2$ olmayan bir yerel cisim, $D$ onun bölme cebiri olan kuaterniyon cebiri ve $c \in K^\times$ kare olmayan bir eleman olsun. O zaman $u^2 = c$ olan bir $u \in D$ vardır. Demek ki $D$, $K$'nin her kuadratik genişlemesinin bir kopyasını içerir.
:::

::: proof
$D \cong \mathsf A_{a, b}$ olsun. Saf bir $u$ kuaterniyonu için $u^2 = ax_1^2 + bx_2^2 - abx_3^2$'dir. Rankı $3$ olan bu formun diskriminantı $-1$'dir. @cor:lqfm-values gereğince, belki $-(-1) = 1$ dışında, her sınıfı temsil eder. Demek ki $c$'yi temsil eder. $x, y \in K$ olmak üzere $x + yu$ elemanları $K(\sqrt c)$'ye izomorf bir cisim oluşturur.
:::

$\mathbb{Q}_2$ üzerinde, boyutu $4$ olan tek bir cebir yedi kuadratik cismin hepsini içerir. T6'da $K$ üzerindeki merkezî bölme cebirlerinin sınıfları bir grup, Brauer grubu, olur. Bir yerel cisim için bu grup $\mathbb{Q}/\mathbb{Z}$'dir ve $D$'nin sınıfı, onun mertebesi $2$ olan biricik elemanıdır.

::: check chk:lqfm-quaternion
1. $\mathbb{Q}$'nun hangi $v$ yerleri için $\mathbb{Q}_v$ üzerindeki $\mathsf A_{-1, 3}$ bir bölme cebiridir?
2. $\mathbb{Q}_2$ üzerindeki $\mathsf A_{5, 2}$'de $x = 2 + i + 3j$'nin ve $x = 3 + i + 2j$'nin $w(x)$ düzeyini bulun.
3. $D$, bir $K$ yerel cismi üzerinde bölme cebiri olan kuaterniyon cebiri olsun. Her $c \in K^\times$'in $D$'nin bir elemanının normu olduğunu gösterin.
:::
