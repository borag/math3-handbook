---
title: Shamir teoremi
source: content/D14-computational-complexity/10-interactive-proofs/07-ipsp-shamir.md
source_hash: "56674d6c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Operatörler olarak niceleyiciler

Niceleyicili bir $\forall x_1 \exists x_2 \cdots \varphi$ formülü, $2^n$ sonu olan bir oyundur. Geçen kısmın toplamlarının yerine başka işlemler koyarız. Bir $g$ polinomu ve bir $x_i$ değişkeni için $g|_{x_i = 0}$ ve $g|_{x_i = 1}$, $x_i$'nin yerine bir sayı konmuş polinomlar olsun. Şunu tanımlayın:
$$ \forall_i \, g = g|_{x_i = 0} \cdot g|_{x_i = 1} , \qquad \exists_i \, g = g|_{x_i = 0} + g|_{x_i = 1} - g|_{x_i = 0} \cdot g|_{x_i = 1} . $$ {#eq:ipsp-quantifiers}
$0$ ve $1$ sayıları üzerinde bunlar “ve” ile “veya”dır. Demek ki, önceki gibi, ispatlayıcıya değişkenleri birer birer sorabilirdik. Ama her operatörde bir çarpım vardır ve bu, kalan her değişkene göre dereceyi iki katına çıkarabilir. $x_n, \dots, x_2$ için olan $n - 1$ operatörden sonra $x_1$'e göre derece, $\hat\varphi$'deki derecenin $2^{n-1}$ katı olabilir.

Çıkış yolu, yalnızca $0$ ve $1$'deki değerlerin önemli olmasını ve orada $x^2 = x$ olmasını kullanır. **Doğrusallaştırma operatörü**nü (linearization operator) şöyle tanımlayın:
$$ \Lambda_i \, g = (1 - x_i) \cdot g|_{x_i = 0} + x_i \cdot g|_{x_i = 1} $$ {#eq:ipsp-linearize}
Bu polinom, $x_i \in \{0, 1\}$ olan noktalarda $g$ ile aynı değerleri alır ve $x_i$'ye göre derecesi en çok $1$'dir. Operatör, A. Shen'in teoreme verdiği ispattan gelir [@shen1992].

::: example ex:ipsp-linearize (Doğrusallaştırma)
$g = x^3 y + x^2 y^2$ olsun. $x = 0$ için $0$, $x = 1$ için $y + y^2$'dir. Demek ki $x$'e göre doğrusallaştırma $x (y + y^2)$ verir. Bu, $y = 0$ için $0$, $y = 1$ için $2x$'tir. Demek ki $y$'ye göre doğrusallaştırma $2xy$ verir. Genel olarak, $a \geq 1$ olan her $x^a$ kuvveti $x$ olur.
:::

Bir $Q_1 x_1 \cdots Q_n x_n \, \varphi$ formülü için her $Q_i$ niceleyicisinden sonra $x_1, \dots, x_i$ için doğrusallaştırmaları yazarız:
$$ Q_1 \Lambda_1 \; \; Q_2 \Lambda_1 \Lambda_2 \; \; Q_3 \Lambda_1 \Lambda_2 \Lambda_3 \; \; \cdots \; \; Q_n \Lambda_1 \cdots \Lambda_n \; \hat\varphi . $$ {#eq:ipsp-row}
Burada $Q_i$, $\forall_i$ ya da $\exists_i$ operatörünün yerini tutar. $\hat\varphi$'nin yanındaki operatör ilk uygulanır. $J = n + \frac{n(n+1)}2$ operatör vardır. @fig:ipsp-operators $n = 3$ için satırı gösterir.

::: figure fig:ipsp-operators {fig=d14-ipsp-operators width=1}
$n = 3$ için @eq:ipsp-row satırı. Her operatörün altında, uygulandığı polinomun o operatörün değişkenine göre derecesi için bir sınır vardır. $D$, $\hat\varphi$'nin bir değişkene göre en büyük derecesidir.
:::

::: lemma lem:ipsp-row (Değerler ve dereceler) {lean="none: Mathlib has multilinear maps, but not these operators on polynomials"}
$\hat\varphi$, $\mathbb{F}_p$ üzerinde $x_1, \dots, x_n$ değişkenli ve $\{0, 1\}^n$'nin her noktasında bir $\varphi$ formülünün $1$ ya da $0$ değerini alan bir polinom olsun. Her değişkene göre derecesi, $D \geq 1$ olmak üzere, en çok $D$ olsun.

1. @eq:ipsp-row satırının $\mathbb{F}_p$ içindeki değeri, $Q_1 x_1 \cdots Q_n x_n \, \varphi$ doğruysa $1$, yanlışsa $0$'dır.
2. $j$ numaralı operatör bir niceleyiciyse $d_j = 1$, son $n$ doğrusallaştırmadan biriyse $d_j = D$, öbür doğrusallaştırmalar için $d_j = 2$ olsun. O zaman $j$ numaralı operatörün sağındaki polinomun, bu operatörün değişkenine göre derecesi en çok $d_j$'dir ve $d_1 + \dots + d_J = n(n + D)$ olur.
:::

::: proof
*Madde 1.* Satırda sağdan başlayarak ilerleyin. Bir polinomun, koordinatları $0$ ve $1$ olan bütün noktalarda bir $\psi$ formülünün değerlerini aldığını varsayalım. $\Lambda_i$'den sonra bu hâlâ böyledir. $\forall_i$ ya da $\exists_i$'den sonra yeni polinom, @eq:ipsp-quantifiers gereğince, bu noktalarda $\forall x_i \psi$ ya da $\exists x_i \psi$'nin değerlerini alır. Bütün değerler $0$ ya da $1$'dir, dolayısıyla hiçbir $p$ asalı için $p$ modülüne göre hiçbir şey yok olamaz. Sonunda hiçbir değişken kalmaz.

*Madde 2.* Her $\Lambda_i$, $x_i$'ye göre dereceyi en çok $1$ yapar ve başka bir değişkene göre dereceyi yükseltmez. Demek ki $Q_k$'nin sağındaki polinomun bütün değişkenlerine göre derecesi en çok $1$'dir, çünkü $\Lambda_1, \dots, \Lambda_k$ uygulanmıştır. Bunlar $d_j = 1$ olan $n$ operatördür. Sonra $Q_k$ operatörü, her değişkene göre derecesi en çok $2$ olan bir polinom verir. $k \geq 2$ için bu polinom, solundaki $k - 1$ tane $\Lambda_{1}, \dots, \Lambda_{k-1}$ operatörüyle karşılaşır, dolayısıyla onlar için $d_j = 2$ yeterlidir. Bunlar birlikte $\frac{n(n-1)}{2}$ operatördür. Son $n$ doğrusallaştırma $\hat\varphi$'nin $D$ derecesiyle karşılaşır. Toplam $n + n(n-1) + nD = n^2 + nD$'dir.
:::

::: example ex:ipsp-row (Her x'in farklı bir y'si vardır)
Formül $\forall x \exists y \; (x \lor y) \land (\lnot x \lor \lnot y)$ olsun. Bu doğrudur: $y = 1 - x$ alın. Polinomu $\hat\varphi = (x + y - xy)(1 - xy)$'dir ve her değişkene göre derecesi $2$'dir. Satır, sağdan başlayarak şöyledir:

| Operatör | Sonuç |
| --- | --- |
| | $(x + y - xy)(1 - xy)$ |
| $\Lambda_x \Lambda_y$ | $x + y - 2xy$ |
| $\exists_y$ | $x + (1 - x) - x(1 - x) = 1 - x + x^2$ |
| $\Lambda_x$ | $1$ |
| $\forall_x$ | $1$ |
:::

## Shen'in protokolü

Operatörler soldan başlayarak kaldırılır. Her anda, satırın geri kalanının tanımladığı polinomun bir $r = (r_1, \dots, r_n)$ noktasındaki değeri hakkında bir iddia vardır.

::: lemma lem:ipsp-shen (Bir operatör satırı) {lean="none: a statement about protocols"}
$\hat\varphi$, $n$, $D$, $p$ ve satır @lem:ipsp-row içindeki gibi olsun. Satırın değerinin $1$ olduğu iddiası için $J$ turlu ve açık paralı bir protokol vardır. Doğrulayıcı $\hat\varphi$'yi bir noktada hesaplar ve bunun dışındaki işi $n$, $D$ ve $\log p$'ye göre polinomdur. İddia doğruysa dürüst ispatlayıcı onun $1$ olasılıkla kabul etmesini sağlar. İddia yanlışsa doğrulayıcı her ispatlayıcı için en çok $\frac{n(n + D)}{p}$ olasılıkla kabul eder.
:::

::: proof
$g_J = \hat\varphi$ olsun ve $g_{j-1}$, $j$ numaralı operatörün $g_j$'ye uygulanmasının sonucu olsun. Demek ki $g_0$ satırın değeridir. $r = (0, \dots, 0)$ ile ve $g_0$ için $c_0 = 1$ iddiasıyla başlayın.

*$j$ numaralı tur.* İddia $g_{j-1}(r) = c_{j-1}$'dir. (Yalnızca $g_{j-1}$ içinde geçen değişkenler önemlidir.) $x_i$, $j$ numaralı operatörün değişkeni olsun ve $s_j(X)$, $g_j$ polinomunun, $r_i$'nin yerinde $X$ bulunan $r$ noktasındaki değeri olsun. İspatlayıcı bir $\tilde{s}$ polinomunun $d_j + 1$ katsayısını gönderir. Bunlar $\mathbb{F}_p$'nin $d_j + 1$ elemanı değilse doğrulayıcı reddeder. $a = \tilde{s}(0)$ ve $b = \tilde{s}(1)$ ile doğrulayıcı şunu denetler:
$$ c_{j-1} = \begin{cases} ab & \text{operatör } \forall_i , \\ a + b - ab & \text{operatör } \exists_i , \\ (1 - r_i) a + r_i b & \text{operatör } \Lambda_i . \end{cases} $$ {#eq:ipsp-checks}
Sonra $r_i$ için yeni bir rastgele değer seçer, onu gönderir ve $c_j = \tilde{s}(r_i)$ koyar. $J$ numaralı turdan sonra $\hat\varphi(r) = c_J$ ise kabul eder.

*Tamlık.* Dürüst ispatlayıcı $\tilde{s} = s_j$ gönderir. O zaman @eq:ipsp-checks operatörlerin tanımı gereğince sağlanır ve sonraki iddia doğrudur.

*Sağlamlık.* $c_{j-1}$ yanlışsa ve denetleme geçilirse $\tilde{s} \neq s_j$ olur, çünkü $s_j$'nin $0$ ve $1$'deki değerleri doğru $g_{j-1}(r)$'yi verir. İkisinin de derecesi en çok $d_j$'dir. Demek ki yeni $r_i$'de en çok $\frac{d_j}{p}$ olasılıkla aynı değeri alırlar. @thm:ipsp-sum-check içindeki gibi, turlar üzerinden birleşim sınırı ve @lem:ipsp-row sonucu verir.
:::

Go'da bir operatör; operatörün türü, değişkeni ve $d_j$ için `Deg` sınırıyla bir `Step`'tir. `ForAll`, `Exists` ve `Linear` türleri sabitlerdir. `join` metodunda @eq:ipsp-checks içindeki üç durum vardır.

```go file=examples/D14/interactive/shen.go region=shen
// Step is one operator: Op is ForAll, Exists or Linear, and Var is its variable. Deg bounds the degree
// in Var of the polynomial to which the operator is applied.
type Step struct {
    Op       rune
    Var, Deg int
}

// join gives the value of the operator from the values a and b at 0 and 1. The point x of the variable
// matters only for Linear.
func (s Step) join(p Field, a, b, x int64) int64 {
    switch s.Op {
    case ForAll:
        return p.Norm(a * b)
    case Exists:
        return p.Norm(a + b - p.Norm(a*b))
    }
    return p.Norm(p.Norm((1-x)*a) + p.Norm(x*b))
}

// Shen checks the claim that all steps applied to g give the value 1. The prover gets the number of the
// step, the point and the claim, and returns values at 0, 1, ..., Deg.
func Shen(p Field, steps []Step, g Poly, prove func(j int, r []int64, c int64) []int64, rng *rand.Rand) bool {
    r, c := make([]int64, len(g.Deg)), int64(1)
    for j, step := range steps {
        s := prove(j, r, c)
        if len(s) != step.Deg+1 || step.join(p, s[0], s[1], r[step.Var]) != c {
            return false
        }
        r[step.Var] = rng.Int64N(int64(p))
        c = p.At(s, r[step.Var])
    }
    return g.At(r) == c
}
```

`prove` argümanı ispatlayıcıdır. Operatörün `j` numarasını, noktayı ve iddiayı alır ve polinomunun $0, \dots, d_j$'deki değerlerini döndürür. Aynı dosyadaki `Steps` fonksiyonu, $\forall \exists$ için `"AE"` gibi bir kelime için @eq:ipsp-row satırını yazar.

## Teorem

::: theorem thm:ipsp-shamir (Shamir) {lean="none: Mathlib has no interactive proofs and no space classes"}
$\mathrm{IP} = \mathrm{PSPACE}$. $\mathrm{PSPACE}$ içindeki her kümenin açık paralı ve tamlığı $1$ olan bir protokolü vardır.
:::

Bu, **Shamir teoremi**dir (Shamir's theorem) [@shamir1992]. Plan şudur. Önce $x$ girdisini niceleyicili bir formüle dönüştürürüz. Sonra onun matrisini $\mathbb{F}_p$ üzerinde bir polinoma dönüştürürüz. Protokol operatörleri birer birer kaldırır ve her adımın maliyeti bir rastgele noktadır. Sonunda hatayı, derecelerin toplamının $p$'ye bölümüyle sınırlarız.

::: proof
$\mathrm{IP} \subseteq \mathrm{PSPACE}$ kapsaması @prop:ipsp-in-pspace önermesidir. $A \in \mathrm{PSPACE}$ olsun. @cor:spcx-tqbf-cnf gereğince polinom zamanda bir fonksiyon $x$'i, $x \in A$ olması ancak ve ancak $\Phi$ doğruysa doğru olacak şekilde bir $\Phi = Q_1 x_1 \cdots Q_n x_n \, \varphi$ formülüne götürür. Burada $\varphi$, en çok üç literalli $m$ tümcenin bir tümel evetlemesidir. $N$, $\Phi$'nin uzunluğu olsun. @thm:ipsp-sharp-sat içindeki gibi, tekrarlanan literalleri ve her zaman doğru olan tümceleri çıkarırız. O zaman $n, m \leq N$ olur ve $\hat\varphi$'nin her değişkene göre derecesi en çok $D = N$'dir.

Doğrulayıcı $\Phi$'yi hesaplar ve deneme bölmesiyle en küçük $p > 12 N^2$ asalını bulur. $K = 12 N^2$ olsun. @lem:spcx-primes gereğince $2K^2$'ye kadar en az $K^2 / (1 + 2 \log K)$ asal vardır ve bu, $K \geq 12$ için $K$'den büyüktür. Demek ki $p \leq 2K^2 = 288 N^4$ olur ve arama polinom zaman alır. Sonra oyuncular @lem:ipsp-shen protokolünü çalıştırır.

$x \in A$ ise satırın değeri $1$'dir ve dürüst ispatlayıcı doğrulayıcıyı $1$ olasılıkla ikna eder. $x \notin A$ ise satırın değeri $0$'dır ve iddia yanlıştır. Paralardan elde edilen rastgele noktalar için $2$ çarpanıyla, her ispatlayıcı en çok şu olasılıkla başarılı olur:
$$ 2 \cdot \frac{n (n + D)}{p} \leq \frac{4 N^2}{12 N^2} = \frac13 . $$
Bütün mesajların uzunluğu polinomdur. Demek ki $A \in \mathrm{IP}$ olur.
:::

Demek ki $\mathrm{IP}$ sınıfı tümleyen alma altında kapalıdır; tanımı bunu göstermez.

## Bir kâhinle

İspat, $\hat\varphi$'nin içine $0$ ve $1$'den başka sayılar koyar. Sonraki kısmın gösterdiği gibi, ispat görelileşmez. Ama doğrulayıcı kâhini de bir polinom olarak ele alabiliyorsa ayakta kalır. O zaman sonucun *cebirselleştiğini* söyleriz. Bölüm 9 bu kelimeyi inceler.

Bir $A$ kümesinin bir $\tilde{A}$ *genişletmesi*, her $\ell$ uzunluğu ve her sonlu $\mathbb{F}$ cismi için, $\mathbb{F}$ üzerinde $\ell$ değişkenli ve her değişkene göre derecesi en çok $2$ olan bir polinom verir. Bu polinom, $w \in A$ olan her $w \in \{0, 1\}^\ell$ kelimesinde $1$, bu uzunluktaki öbür kelimelerde $0$ değerini alır. $\tilde{A}$ kâhinli bir makine bir cisim, bir uzunluk ve bir nokta sorar ve değeri bir adımda alır. $\mathrm{PSPACE}^A$ için soru şeridinin hücrelerini alana sayarız. Demek ki $p(n)$ alanda bir makine, uzunluğu en çok $p(n)$ olan kelimeler sorar.

::: proposition prop:ipsp-algebrizes (Shamir teoremi cebirselleşir) {lean="none: Mathlib has no oracle machines with bounds"}
Her $A$ kümesi ve $A$'nın her $\tilde{A}$ genişletmesi için $\mathrm{PSPACE}^A \subseteq \mathrm{IP}^{\tilde{A}}$ olur.
:::

::: proof
*$A$ içeren bir formül.* $M$, $A$ kâhiniyle $p(n)$ alanda $B$'ye karar versin ve $x$'in uzunluğu $n$ olsun. @thm:spcx-tqbf ispatını yeniden kullanırız. Artık bir konfigürasyonun bitleri soru şeridini de betimler: her hücre için “hücre boştur”, “hücrede $1$ harfi vardır” ve “kafa buradadır” bitleri. Hâlâ $O(p(n))$ bit vardır. Yalnızca $\operatorname{step}(C, D)$ formülü değişir. $C$ soru durumundaysa sonraki durum, soru şeridindeki $w$ kelimesine bağlıdır. $\ell = 0, \dots, p(n)$ için $A_\ell(w_1, \dots, w_\ell)$, $w_1 \dots w_\ell \in A$ ise doğru olan yeni bir tür atom olsun. Her $\ell$ için $\operatorname{step}(C, D)$'ye, $C$ içinde soru şeridinin $0, \dots, \ell - 1$ hücrelerinin boş olmadığı ve varsa $\ell$ hücresinin boş olduğu durum için bir koşul ekleriz. Koşul, $D$'nin durumunun ancak ve ancak $A_\ell(w_1, \dots, w_\ell)$ ise “evet” olduğunu söyler. Burada $w_i$, $C$'nin “$i - 1$ hücresinde $1$ harfi vardır” bitidir. Her iki durumda da $D$'nin soru şeridi boştur ve kafası $0$ hücresindedir. Bu, $O(p(n)^2)$ sembol ekler.

Önceki gibi, bu polinom zamanda, ancak ve ancak $x \in B$ ise doğru olan bir $Q_1 z_1 \cdots Q_k z_k \, \theta$ formülü verir. Burada $\theta$; değişkenlerden ve atomlardan $\lnot$, $\land$ ve $\lor$ ile kurulur.

*$\tilde{A}$ içeren bir polinom.* Bir $p$ asalını sabitleyin. Bağlaçların yerine @eq:ipsp-arithmetic ile verilenleri, her $A_\ell(z_{i_1}, \dots, z_{i_\ell})$ atomunun yerine de $\tilde{A}$'nın $\mathbb{F}_p$ ve $\ell$ için olan polinomunun $(z_{i_1}, \dots, z_{i_\ell})$ noktasındaki değerini koyun. Sonuç olan $\hat\theta$, $\{0, 1\}^k$'nin her noktasında $\theta$'nın değerini alır, çünkü $\tilde{A}$ orada doğru değerleri alır. Bir çarpımın derecesi en çok derecelerin toplamıdır. Demek ki $\theta$ içinde bir değişkenin bulunduğu her yer, o değişkene göre dereceye en çok $2$ ekler. $\theta$'nın $N$ sembolü varsa $\hat\theta$'nın her değişkene göre derecesi en çok $D = 2N$'dir ve geçmeyen değişkenleri dışarıda bırakırsak $k \leq N$ olur.

*Protokol.* Hem @lem:ipsp-row hem de @lem:ipsp-shen yalnızca $\{0, 1\}^k$'deki değerleri ve dereceyi kullanır, dolayısıyla $n$'nin yerinde $k$ ile $\hat\theta$ için de geçerlidir. Doğrulayıcı en küçük $p > 18 N^2$ asalını alır ve onu önceki gibi bulur. Hata en çok $2 \cdot \frac{k(k + 2N)}{p} \leq \frac{6 N^2}{18 N^2} = \frac13$'tür. Doğrulayıcının $\hat\theta$'ya yalnızca bir noktada, sonunda ihtiyacı vardır. Bu değeri içeriden dışarıya doğru hesaplar ve her atom için $\tilde{A}$'ya $\mathbb{F}_p$ cismini, $\ell$ uzunluğunu ve bir noktayı sorar.
:::

::: check chk:ipsp-shamir
1. @thm:ipsp-sharp-sat birçok asal gerektirdiği hâlde burada neden bir asal yeterlidir?
2. $1 - x + x^2$'nin $\Lambda_x$'ini hesaplayın ve $x = 2$'deki önceki ve sonraki değerleri karşılaştırın.
3. $\forall x \exists y$ için satırda beş tur vardır. $x$ için olan nokta hangi turlarda değişir?
:::
