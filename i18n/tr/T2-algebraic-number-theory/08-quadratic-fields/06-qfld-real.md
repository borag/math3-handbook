---
title: "Gerçek kuadratik cisimler"
source: content/T2-algebraic-number-theory/08-quadratic-fields/06-qfld-real.md
source_hash: "0b10741a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$d > 0$ için sonsuz sayıda birim vardır ve formlar her iki işaretten değerler alır. Her iki olgu da sınıfların sayımını zorlaştırır. Birbirlerine yardım da ederler: indirgenmiş formlar devirler hâlinde gelir ve bir devrin çevresinde bir tur bir birimdir.

## Birimler

::: proposition prop:qfld-units (Bir gerçek kuadratik cismin birimleri) {lean="none: this library has only the solutions of the Pell equation, not the units of the ring of integers"}
$d > 0$ bir temel diskriminant olsun. $\mathcal{O}_K$'de en küçük bir $\varepsilon > 1$ birimi vardır ve her birim, tam olarak bir $k \in \mathbb{Z}$ ile $\pm\varepsilon^k$'dir. $\varepsilon = (x + y\sqrt d)/2$'dir; burada $y$, $dy^2 - 4$ ya da $dy^2 + 4$'ün bir $x^2$ karesi olduğu en küçük pozitif tam sayıdır. İkisi de kareyse, ki bu yalnızca $d = 5$ için olur, $x^2 = dy^2 - 4$'tür.
:::

::: proof
@thm:pell-existence gereğince $x^2 - dy^2 = 1$ olan pozitif tam sayılar vardır, dolayısıyla bir $x + y\sqrt d > 1$ birimi vardır. $\eta = (x + y\sqrt d)/2$ herhangi bir $> 1$ birimi olsun. O zaman $\eta' = \pm\eta^{-1}$'dir, dolayısıyla $\lvert \eta' \rvert < 1$ olur. Buradan $x = \eta + \eta' > 0$ ve $y\sqrt d = \eta - \eta' > 0$'dır. Demek ki $x, y \geq 1$'dir ve herhangi bir sınırın altında böyle yalnızca sonlu sayıda birim vardır. $\varepsilon$ en küçüğü olsun.

$\eta > 0$ bir birim olsun ve $\varepsilon^k \leq \eta < \varepsilon^{k + 1}$ olsun. O zaman $\eta\varepsilon^{-k}$, $[1, \varepsilon)$ aralığında bir birimdir, dolayısıyla $1$'dir. $\eta < 0$ için $-\eta$'yı alın.

@eq:qfld-integers gereğince $> 1$ birimleri, $x, y \geq 1$ ve $x^2 - dy^2 = \pm 4$ olan $(x + y\sqrt d)/2$ sayılarıdır. Parite koşulu sağlanır, çünkü $x^2 \equiv dy^2 \pmod 4$'tür. $\varepsilon^k = (x_k + y_k\sqrt d)/2$ olsun. O zaman $y_{k+1} = (x_1y_k + y_1x_k)/2$'dir. $x_1 \geq 2$ için bu, $y_{k+1} > y_k$ verir, dolayısıyla $y$'si en küçük olan $\varepsilon$'dur. $x_1 = 1$ ise $dy_1^2 = 5$'tir, dolayısıyla $d = 5$ ve $\varepsilon = (1 + \sqrt 5)/2$ olur. $dy^2 + 4$ ve $dy^2 - 4$'ün ikisi de kareyse aralarındaki fark $8$'dir, dolayısıyla bunlar $9$ ve $1$'dir ve yine $d = 5$ olur.
:::

Bu, yalnızca $1$ normunu ve yalnızca $\mathbb{Z}[\sqrt d]$'yi ele alan @thm:pell-all-solutions teoreminden daha fazlasıdır. $\varepsilon$'a $K$'nin *temel birimi* deriz. $d = 5, 8, 12, 13$ için şudur:
$$ \frac{1 + \sqrt 5}{2}, \qquad 1 + \sqrt 2, \qquad 2 + \sqrt 3, \qquad \frac{3 + \sqrt{13}}{2}, $$
normları sırasıyla $-1, -1, 1, -1$'dir. $d = 40$ için, normu $-1$ olan $3 + \sqrt{10}$'dur. $d = 61$ için, normu $-1$ olan $\varepsilon = (39 + 5\sqrt{61})/2$'dir. Burada $\varepsilon^3 = 29\,718 + 3805\sqrt{61}$, $\mathbb{Z}[\sqrt{61}]$'deki ilk kuvvettir.

$\eta$, normu $1$ olan en küçük $> 1$ birimi olsun. Bu, $\varepsilon$ ya da $\varepsilon^2$'dir ve normu $1$ olan pozitif birimler $\eta$'nın kuvvetleridir.

## İndirgenmiş formlar ve indirgenmiş tabanlar

$d > 0$ için, diskriminantı $d$ olan bir $[a, b, c]$ formu şu koşullar sağlanıyorsa *indirgenmiştir*:
$$ ac < 0 \quad\text{ve}\quad b > \lvert a + c \rvert . $$ {#eq:qfld-reduced-real}
Böyle sonlu sayıda form vardır, çünkü $b^2 + 4\lvert ac \rvert = d$'dir. Koşulu @eq:qfld-root içindeki $\theta = (b + \sqrt d)/(2a)$ ve $\theta' = (b - \sqrt d)/(2a)$ köklerine çeviriyoruz.

::: lemma lem:qfld-reduced-real (Kökleriyle indirgenmiş formlar) {lean="none: Mathlib does not describe the reduced indefinite forms through their roots, and the proof is a long chain of inequalities"}
Diskriminantı $d > 0$ olan bir $[a, b, c]$ formu ancak ve ancak $\theta\theta' < 0$ ve $\lvert \theta \rvert > 1 > \lvert \theta' \rvert$ ise ve yine ancak ve ancak $0 < \sqrt d - b < 2\lvert a \rvert < \sqrt d + b$ ise indirgenmiştir.
:::

::: proof
$\theta\theta' = c/a$'dır, dolayısıyla $ac < 0$, $\theta\theta' < 0$ ve ayrıca $\lvert b \rvert < \sqrt d$ demektir. Bu geçerli olsun. O zaman $\lvert \theta \rvert = (\sqrt d + b)/(2\lvert a \rvert)$ ve $\lvert \theta' \rvert = (\sqrt d - b)/(2\lvert a \rvert)$'dir, dolayısıyla $\lvert \theta \rvert > 1 > \lvert \theta' \rvert$ eşitsizlikleri $0 < \sqrt d - b < 2\lvert a \rvert < \sqrt d + b$ olur. Tersine, bu son eşitsizlikler $b < \sqrt d$ ve $b > 0$ verir. Demek ki $b^2 < d$ ve $ac < 0$'dır ve $\lvert \theta \rvert$ ile $\lvert \theta' \rvert$'nün aynı değerleri ikinci denkliği verir. Birincisi için şunu hesaplarız:
$$ (\lvert \theta \rvert - 1)(1 - \lvert \theta' \rvert) = \lvert \theta \rvert + \lvert \theta' \rvert - 1 - \lvert \theta\theta' \rvert = \frac{\sqrt d - \lvert a \rvert - \lvert c \rvert}{\lvert a \rvert} . $$
Demek ki $\lvert \theta \rvert > 1 > \lvert \theta' \rvert$, $\lvert \theta \rvert > \lvert \theta' \rvert$ ve $\sqrt d > \lvert a \rvert + \lvert c \rvert$ demektir. Birinci koşul $b > 0$'dır. İkincisi $b^2 - 4ac > (a - c)^2$, yani $b^2 > (a + c)^2$'dir. İkisi birlikte $b > \lvert a + c \rvert$ demektir.
:::

Sıfırdan farklı bir $\mathfrak{a}$ kesirli idealini sabit tutun. $\mathfrak{a}$'nın bir $(u, v)$ tabanına şu koşullar sağlanıyorsa *indirgenmiş taban* deriz:
$$ 0 < u < v, \qquad \lvert u' \rvert > \lvert v' \rvert, \qquad u'v' < 0 . $$ {#eq:qfld-reduced-basis}
$\sigma = \pm 1$, $u'$'nün işareti olsun. O zaman $(u, \sigma v)$ yönlüdür, çünkü $\sigma(u'v - uv') > 0$'dır. Formu için $\theta = \sigma v/u$'dur, dolayısıyla lemma gereğince indirgenmiştir. Bu formda $a = \operatorname{N}(u)/\operatorname{N}\mathfrak{a}$ ve $c = \operatorname{N}(v)/\operatorname{N}\mathfrak{a}$'dır. Tersine, $(\alpha, \beta)$, formu indirgenmiş olan yönlü bir taban olsun ve her iki işaretin bir değişmesinden sonra $\alpha > 0$ olsun. O zaman $\theta = \beta/\alpha$'nın işareti $a$'nın işaretidir, bu ise $\alpha'$'nün işaretidir, dolayısıyla $(\alpha, \lvert \beta \rvert)$ indirgenmiş bir tabandır. Demek ki $\mathfrak{a}$'nın sınıfındaki indirgenmiş formlar, $\mathfrak{a}$'nın indirgenmiş tabanlarının formlarıdır.

::: theorem thm:qfld-cycles (İndirgenmiş formların devirleri) {lean="none: Mathlib has no theory of the cycles of reduced indefinite forms"}
$d > 0$ bir temel diskriminant olsun. Diskriminantı $d$ olan formların her sınıfı bir indirgenmiş form içerir. İndirgenmiş bir $[a, b, c]$ formu için, diskriminantı $d$ olan ve $b' \equiv -b \pmod{2c}$'yi sağlayan tam olarak bir indirgenmiş $[c, b', c']$ formu vardır; bu onun *sağ komşusudur*. Sağ komşuya geçme adımı her sınıfın indirgenmiş formlarını tek bir devir hâlinde permüte eder ve devirdeki formların sayısı çift sayıdır. Demek ki $h^+(d)$ sayısı sonludur ve devirlerin sayısıdır.
:::

::: proof
*Varlık.* $a$, sınıftaki formların ilk katsayıları arasında mutlak değeri en küçük olan olsun. Bir kaydırma $\lvert b \rvert \leq \lvert a \rvert$ olan bir $[a, b, c]$ formu verir ve $a$'nın seçimi gereğince $\lvert c \rvert \geq \lvert a \rvert$'dır. $ac > 0$ ise $d \leq a^2 - 4a^2 < 0$ olur, bu ise yanlıştır. Demek ki $d = b^2 + 4\lvert ac \rvert \geq 4a^2$'dir. Şimdi $\sqrt d - 2\lvert a \rvert < b < \sqrt d$ olacak biçimde yeniden kaydırın. O zaman $b > 0$ ve $2\lvert a \rvert \leq \sqrt d < \sqrt d + b$ olur. @lem:qfld-reduced-real gereğince form indirgenmiştir.

*Komşular.* İndirgenmiş bir $[c, b', c']$ formu için lemma $\sqrt d - 2\lvert c \rvert < b' < \sqrt d$ verir. Bu aralıkta, $-b$'nin $2c$ modülündeki sınıfından tam olarak bir sayı vardır. Demek ki en çok bir sağ komşu vardır. Onu bulmak için $(u, v)$, formu $[a, b, c]$ olan bir indirgenmiş taban olsun. Şunu koyun:
$$ w = u + kv, \qquad k = \Bigl\lfloor \frac{\lvert u' \rvert}{\lvert v' \rvert} \Bigr\rfloor \geq 1 . $$ {#eq:qfld-successor}
O zaman $w > v$ olur. $u'$ ve $v'$'nün işaretleri ters olduğundan $w' = u' + kv'$'nün mutlak değeri $\lvert u' \rvert - k\lvert v' \rvert$'dür; bu, $0$ ile $\lvert v' \rvert$ arasındadır ve $w'$'nün işareti $u'$'nün işaretidir. $0$ değildir, çünkü $w \neq 0$'dır. Demek ki $(v, w)$ indirgenmiş bir tabandır. Formu $[a, b, c]$'ye denktir ve ilk katsayısı $c$'dir. $(v, -\sigma w)$ yönlü tabanı, ortak $\sigma$ işareti farkıyla, $(\sigma v, -u - kv)$ tabanıdır. Bu, $(\alpha, \beta) \mapsto (\beta, -\alpha)$ yer değiştirmesi ve bir kaydırmadır, dolayısıyla orta katsayı $2c$ modülünde $-b$'dir.

*Yalnızca bir ardıl ve bir öncül.* $(v, w)$, verilen $v$ ile herhangi bir indirgenmiş tabansa $k \in \mathbb{Z}$ ile $w = \pm u + kv$'dir. $-$ işareti için $w' = -u' + kv'$ sayısının işareti yalnızca $k < 0$ ise $v'$'nünkinin tersidir ve o zaman $w < 0$ olur. Demek ki işaret $+$'dır ve $0 < \lvert u' \rvert - k\lvert v' \rvert < \lvert v' \rvert$, @eq:qfld-successor içindeki $k$'yi verir. Aynı biçimde $(u, v)$'nin, $t = v - \lfloor v/u \rfloor u$ olmak üzere tam olarak bir $(t, u)$ öncülü vardır. Demek ki bütün $(e_j, e_{j+1})$'lerin $\mathfrak{a}$'nın indirgenmiş tabanları olduğu, pozitif sayılardan oluşan bir $\dots, e_{-1}, e_0, e_1, \dots$ zinciri vardır. $e_{j+2} \geq e_j + e_{j+1} > 2e_j$'den, $j \to \infty$ için $e_j \to \infty$ ve $j \to -\infty$ için $e_j \to 0$ olduğunu görürüz.

*Yalnızca bir zincir vardır.* Şunu ileri sürüyoruz: $(u, v)$ indirgenmiş bir tabansa ve $\xi \in \mathfrak{a}$, $\lvert \xi \rvert < v$ olan ve $0$ olmayan bir elemansa $\lvert \xi' \rvert \geq \lvert u' \rvert$ olur. $\xi = xu + yv$ olsun. $y = 0$ ise bu geçerlidir. $y \neq 0$ ise $x$ ve $y$'nin işaretleri terstir, çünkü öyle olmasaydı $\lvert \xi \rvert \geq v$ olurdu. $u'$ ve $v'$'nün işaretleri de ters olduğundan $\lvert \xi' \rvert = \lvert x \rvert\lvert u' \rvert + \lvert y \rvert\lvert v' \rvert > \lvert u' \rvert$ olur.

Şimdi $(u, v)$, $\mathfrak{a}$'nın herhangi bir indirgenmiş tabanı olsun ve $e_j \leq u < e_{j+1}$ olsun. $(e_j, e_{j+1})$ ve $\xi = u$ için iddia $\lvert u' \rvert \geq \lvert e_j' \rvert$ verir. $(u, v)$ ve $\xi = e_j < v$ için iddia $\lvert e_j' \rvert \geq \lvert u' \rvert$ verir. Demek ki $u' = \pm e_j'$, buradan $u = \pm e_j$ olur ve ikisi de pozitif olduğundan $u = e_j$'dir. Ardılın tekliği gereğince $v = e_{j+1}$'dir.

*Devir.* $\mathfrak{a}$'nın iki $(u, v)$ ve $(u_1, v_1)$ indirgenmiş tabanının formu ne zaman aynıdır? O zaman $v/u = v_1/u_1$'dir, dolayısıyla $\lambda > 0$ ile $(u_1, v_1) = (\lambda u, \lambda v)$ olur. $\lambda\mathfrak{a} = \mathfrak{a}$'dan $\lambda$'nın bir birim olduğunu görürüz ve $\operatorname{N}(u_1) = \operatorname{N}(u)$, $\operatorname{N}(\lambda) = 1$ verir. Tersine, normu $1$ olan her pozitif birim formu korur. $\eta$ ile çarpma zinciri kendisine götürür ve sırayı korur, dolayısıyla öyle bir $n \geq 1$ vardır ki bütün $j$'ler için $\eta e_j = e_{j+n}$ olur. Normu $1$ olan bütün pozitif birimler $\eta$'nın kuvvetleridir. Demek ki $(e_0, e_1), \dots, (e_{n-1}, e_n)$'nin formları farklıdır ve sonra yinelenirler. Bunlar sınıfın bütün indirgenmiş formlarıdır. $e_j'$'nün işareti her adımda değişir ve $\eta' > 0$'dır, dolayısıyla $n$ çift sayıdır.
:::

Bir sınıfın indirgenmiş formları, komşuya geçme adımıyla birlikte, bir **indirgenmiş formların devri** (cycle of reduced forms) oluşturur. İspat bir turun ne yaptığını da gösterir: tabanı $\eta$ ile çarpar. $j$-inci formun $\theta_j$ kökü için $e_{j+1}/e_j = \lvert \theta_j \rvert$ olduğundan şunu elde ederiz:
$$ \eta = \prod_{j=1}^{n} \frac{b_j + \sqrt d}{2\lvert a_j \rvert} $$ {#eq:qfld-unit-product}
burada $[a_j, b_j, c_j]$, herhangi bir devrin $n$ formudur. Ayrıca @eq:qfld-successor içindeki $k_j$ sayılarıyla $e_{j+2}/e_{j+1} = k_j + e_j/e_{j+1}$'dir. Demek ki periyodik $(k_j)$ dizisi, köklerin, geriye doğru okunmuş sürekli kesridir. Bu, @thm:pell-from-cf teoremindeki gibi, bir sürekli kesrin bir periyodunun bir birim verdiğinin ikinci bir ispatıdır.

::: algorithm alg:qfld-cycles (İndirgenmiş formların devirleri) {lean="none: the algorithm computes the cycles of reduced indefinite forms, which Mathlib does not have"}
Girdi: bir $d > 0$ temel diskriminantı; birinci fonksiyon için ayrıca indirgenmiş bir form. Çıktı: formun sağ komşusu; bütün devirlerin, uzunluğu $h^+(d)$ olan listesi.

```go file=examples/T2/quadratic/quadratic.go region=cycles
// Next returns the right neighbor of the reduced form f of discriminant d > 0.
func Next(f Form, d int64) Form {
    s, m := isqrt(d), 2*abs(f.C)
    b := s - mod(s+f.B, m) // the largest b <= s with b = -f.B mod 2c
    return Form{f.C, b, (b*b - d) / (4 * f.C)}
}

// Cycles returns the cycles of the reduced forms of the fundamental
// discriminant d > 0. Their number is the narrow class number.
func Cycles(d int64) [][]Form {
    var cycles [][]Form
    seen := map[Form]bool{}
    for b := mod(d, 2); b*b < d; b += 2 {
        n := (d - b*b) / 4 // a and c have opposite signs, and |ac| = n
        for a := int64(1); a <= n; a++ {
            for _, f := range []Form{{a, b, -n / a}, {-a, b, n / a}} {
                if n%a != 0 || b <= abs(f.A+f.C) || seen[f] {
                    continue
                }
                var cycle []Form
                for g := f; !seen[g]; g = Next(g, d) {
                    seen[g] = true
                    cycle = append(cycle, g)
                }
                cycles = append(cycles, cycle)
            }
        }
    }
    return cycles
}
```
:::

## Sınıf sayısı ve dar sınıf sayısı

::: proposition prop:qfld-narrow (Sınıf sayısı ve dar sınıf sayısı) {lean="none: the proof that the narrow class number is the class number or twice it, by the sign of the norm of the fundamental unit, needs the exact sequence of the narrow class group, which Mathlib does not have"}
$d > 0$ bir temel diskriminant olsun. $\operatorname{N}(\varepsilon) = -1$ ise $h^+(d) = h(d)$'dir. $\operatorname{N}(\varepsilon) = 1$ ise $h^+(d) = 2h(d)$'dir.
:::

İspat @exr:qfld-narrow alıştırmasıdır. İspat, $f$ esas form olmak üzere formu $-f$ olan $\sqrt d\,\mathcal{O}_K$'nin sınıfını kullanır. $\operatorname{N}(\varepsilon) = -1$ için $[1, b, c]$ ve $[-1, b, -c]$ formları aynı devirdedir.

::: example ex:qfld-cycles (40, 12 ve 229 diskriminantları)
$d = 40$ için, iki devirde sekiz indirgenmiş form vardır (@fig:qfld-cycles):
$$ \begin{gathered} [1, 6, -1], [-1, 6, 1]; \\ [2, 4, -3], [-3, 2, 3], [3, 4, -2], [-2, 4, 3], [3, 2, -3], [-3, 4, 2] . \end{gathered} $$
Demek ki $h^+(40) = 2$'dir. Birinci devrin birimi $\bigl(\frac{6 + \sqrt{40}}{2}\bigr)^2 = (3 + \sqrt{10})^2 = 19 + 6\sqrt{10} = \eta$'dır. $\operatorname{N}(3 + \sqrt{10}) = -1$ olduğundan ayrıca $h(40) = 2$'dir.

$d = 12$ için devirler $[1, 2, -2], [-2, 2, 1]$ ve $[-1, 2, 2], [2, 2, -1]$'dir. Burada $\varepsilon = 2 + \sqrt 3$'ün normu $1$'dir. Demek ki $h^+(12) = 2$ ve $h(12) = 1$'dir. $\mathbb{Z}[\sqrt 3]$'ün her ideali esastır, ama $\sqrt 3\,\mathbb{Z}[\sqrt 3]$'ün normu pozitif olan bir üreteci yoktur.

$d = 229$ için, form sayıları $2$, $6$ ve $6$ olan üç devirde $14$ indirgenmiş form vardır. $\varepsilon = (15 + \sqrt{229})/2$'nin normu $-1$ olduğundan $h(229) = h^+(229) = 3$'tür.
:::

::: figure fig:qfld-cycles {fig=t2-qfld-cycles width=0.95}
$d = 40$ için indirgenmiş formların iki devri. Bir ok, bir formdan onun sağ komşusuna gider. İlk katsayılar her adımda işaret değiştirir.
:::

## Norm denklemlerinin çözümleri

T1'de $x^2 - dy^2 = n$'nin çözümleri, birimlerle çarpma altında sonlu sayıda aileye ayrılır (@prop:pell-general-classes). Kaç aile olduğunu idealler söyler. $\mathcal{O}_K$'nin, aynı $n \neq 0$ normlu iki elemanı ancak ve ancak oranları normu $1$ olan bir birim ise aynı ideali üretir. Demek ki normu $n$ olan elemanların, normu $1$ olan birimlere göre aileleri, normu $\lvert n \rvert$ olan ve normu $n$ olan bir üreteci bulunan ideallere karşılık gelir.

Örneğin $\mathbb{Z}[\sqrt 2]$'de $x^2 - 2y^2 = 7$ olsun. Normu $7$ olan iki ideal vardır, bunlar $7$'nin üstündeki iki asaldır ve bu halkanın bütün idealleri esastır. $1 + \sqrt 2$ biriminin normu $-1$'dir, dolayısıyla bunların her birinin normu $7$ olan bir üreteci vardır. Bunlar @ex:pell-general-7 örneğinin iki ailesidir.

::: check chk:qfld-real
1. @prop:qfld-units önermesinden $d = 24$ ve $d = 60$ için temel birimleri bulun.
2. Diskriminantı $13$ olan bütün indirgenmiş formları ve devirlerini bulun. @eq:qfld-unit-product eşitliğini kontrol edin.
3. $x^2 - 10y^2 = 2$'nin tam sayılarda bir çözümü var mıdır? Aynı şeye $x^2 - 10y^2 = -1$ ve $2x^2 + 4xy - 3y^2 = 3$ için karar vermek üzere $d = 40$'ın devirlerini kullanın.
:::
