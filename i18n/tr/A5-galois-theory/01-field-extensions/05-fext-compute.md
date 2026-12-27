---
title: K(α) içinde hesaplama
source: content/A5-galois-theory/01-field-extensions/05-fext-compute.md
source_hash: "367c476c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:fext-simple-structure gereğince, $K(\alpha)$ içindeki her eleman, derecesi $n = \deg m_\alpha$ sayısından küçük olan tek bir $f$ polinomu için $f(\alpha)$ biçimindedir. Bu yüzden bir bilgisayar bir elemanı, $f$ polinomunun $n$ katsayısından oluşan bir liste olarak saklayabilir. Bu kısım çarpımlar ve terslerin yöntemlerini verir ve her elemana iki sayı karşılık getirir: normunu ve izini.

## Çarpımlar

$f(\alpha)$ ile $g(\alpha)$ elemanlarını çarpmak için polinomları çarpın ve $m = m_\alpha$ ile bölün: $\deg r < n$ olmak üzere $fg = qm + r$ ise $f(\alpha)g(\alpha) = r(\alpha)$ olur, çünkü $m(\alpha) = 0$.

::: algorithm alg:fext-arith (K[x]/(m) içinde aritmetik)
1. toplamı bulmak için $f$ ile $g$ polinomlarını katsayı katsayı toplayın
2. $f$ ile $g$ polinomlarını çarpın
3. $\deg r < n$ olmak üzere $fg = qm + r$ elde etmek için $fg$ polinomunu $m$ ile kalanlı bölün
4. çarpım olarak $r$ polinomunu döndürün
:::

$m = x^3 - 2$ olan $\mathbb{Q}(\sqrt[3]{2})$ içinde, $1 + \theta$ ile $1 - \theta + \theta^2$ elemanlarının çarpımı $1 + \theta^3 = 3$ olur. `numfield` paketi, birden çok üreteci olan bir genişlemenin elemanını da aynı biçimde saklar: $x_1^{e_1} \cdots x_r^{e_r}$ kuvvet çarpımlarından oluşan tabandaki koordinatlarıyla. İki taban tek terimlisini çarpmak için üsleri toplar ve her $x_k^{e}$ kuvvetini, $x_k$ üretecinin $m_k$ polinomuna göre kalanıyla değiştirir. Bunu her seferinde bir üreteç için yapar.

```go file=examples/A5/numfield/numfield.go region=arith
// the coefficients of x^(e_i + e_j), one variable at a time
terms := map[int]*big.Rat{0: c}
stride := 1
for k, d := range a.deg {
    r := a.red[k][ei[k]+ej[k]]
    next := map[int]*big.Rat{}
    for pos, w := range terms {
        for s := 0; s <= r.Degree(); s++ {
            if r[s].Sign() == 0 {
                continue
            }
            q := pos + s*stride
            if next[q] == nil {
                next[q] = new(big.Rat)
            }
            next[q].Add(next[q], t.Mul(w, r[s]))
        }
    }
    terms = next
    stride *= d
}
```

## Tersler

A4'teki @prop:rquo-irreducible-maximal ispatı aynı zamanda bir yöntemdir ve A4 bunu @alg:rquo-quotient-field olarak $\mathbb{F}_p$ üzerinde çalıştırdı. Her cisim üzerinde aynı biçimde işler. $f(\alpha) \neq 0$ olsun. O zaman $m$, $f$ polinomunu bölmez ve $m$ indirgenemez olduğu için $\gcd(m, f) = 1$ olur. [[extended-euclidean-algorithm|Genişletilmiş Öklid algoritması]], $sm + tf = 1$ olacak şekilde $s$ ve $t$ polinomlarını verir. $\alpha$ noktasında bu, $t(\alpha)f(\alpha) = 1$ demektir.

::: algorithm alg:fext-inverse (K[x]/(m) içinde ters)
1. $d$ monik olmak üzere $sm + tf = d$ eşitliğini sağlayan $d$, $s$ ve $t$ polinomlarını bulmak için genişletilmiş Öklid algoritmasını $m$ ve $f$ üzerinde çalıştırın
2. eğer $\deg d \geq 1$ ise
3. | “ters yok” döndürün: $f(\alpha) = 0$ ya da $m$ indirgenemez değil
4. $t$ polinomunun $m$ ile bölümünden kalanı döndürün
:::

::: example ex:fext-inverse-cbrt2 (Q(∛2) içinde iki ters)
$\theta = \sqrt[3]{2}$ olsun. $1 + \theta + \theta^2$ elemanının tersini bulmak için $x^3 - 2$ polinomunu $x^2 + x + 1$ ile bölün:
$$ x^3 - 2 = (x - 1)(x^2 + x + 1) - 1 . $$
Böylece $(x - 1)(x^2 + x + 1) - (x^3 - 2) = 1$ ve $t = x - 1$ olur. Bu, @eq:fext-cbrt-inverse denklemi olan $(1 + \theta + \theta^2)^{-1} = \theta - 1$ sonucunu verir. $1 + \theta$ elemanının tersini bulmak için $x^3 - 2$ polinomunu $x + 1$ ile bölün:
$$ x^3 - 2 = (x^2 - x + 1)(x + 1) - 3 . $$
Böylece $(x^2 - x + 1)(x + 1) - (x^3 - 2) = 3$ olur ve
$$ \frac{1}{1 + \sqrt[3]{2}} = \frac{1 - \sqrt[3]{2} + \sqrt[3]{4}}{3} . $$
:::

Paketin `InvEuclid` fonksiyonu bu adımları A2'deki polinomlarla ve onların kesin rasyonel katsayılarıyla yapar.

```go file=examples/A5/numfield/numfield.go region=inverse
g := poly.FromRats(u)
d, _, t := poly.ExtGCD(a.mods[0], g)
if d.Degree() != 0 {
    return nil, ErrNotInvertible
}
return a.FromPoly(t), nil
```

## α ile çarpma doğrusal bir dönüşümdür

$\beta \in L$ için $\beta$ ile çarpma, $K$ üzerinde doğrusal bir dönüşümdür:
$$ \mu_\beta \colon L \to L, \qquad x \mapsto \beta x . $$
Bu dönüşüm doğrusaldır, çünkü $c \in K$ için $\beta(x + y) = \beta x + \beta y$ ve $\beta(cx) = c(\beta x)$ olur. A2, sonlu boyutlu bir uzaydaki her operatöre bir minimal polinom karşılık getirdi (A2, @def:minp-minimal-polynomial). $\mu_\alpha$ için bu polinom, elemanın minimal polinomudur.

::: proposition prop:fext-operator-minpoly (Bir elemanın minimal polinomu, bir operatörün minimal polinomu olarak)
$L/K$ sonlu bir genişleme ve $\alpha \in L$ olsun. O zaman $\alpha$, $K$ üzerinde cebirseldir ve $\mu_\alpha$ operatörünün minimal polinomu $m_{\mu_\alpha}$, $m_\alpha$ polinomuna eşittir. $K(\alpha)$ üzerinde, $1, \alpha, \dots, \alpha^{n-1}$ tabanında $\mu_\alpha$ dönüşümünün matrisi, [[companion-matrix|eşlik matrisi]] olan $C(m_\alpha)$'dır ve karakteristik polinomu $m_\alpha$'dır.
:::

::: proof
$f \in K[x]$ için $f(\mu_\alpha)$ operatörü $\mu_{f(\alpha)}$ operatörüdür, çünkü $\mu_\alpha^k = \mu_{\alpha^k}$ ve $\beta \mapsto \mu_\beta$ dönüşümü $K$ üzerinde doğrusaldır. Şimdi $\mu_{f(\alpha)}$, $1$ elemanını $f(\alpha)$ elemanına gönderir, bu yüzden bu operatör ancak ve ancak $f(\alpha) = 0$ ise sıfırdır. Yani operatörü sıfırlayan polinomlar, kökü $\alpha$ olan polinomlardır. $L$ sonlu boyutlu olduğu için operatörün sıfırdan farklı bir minimal polinomu vardır. Bu yüzden $\alpha$ cebirseldir ve iki monik üreteç eşittir. $K(\alpha)$ üzerinde $1$ vektörünün $\mu_\alpha$ altındaki görüntüleri $\alpha, \alpha^2, \dots$ olur. Böylece $1$, $K(\alpha)$ uzayını devirli alt uzay olarak üretir ve $1, \alpha, \dots, \alpha^{n-1}$ tabanındaki matris, A2'deki @thm:rcf-cyclic-companion gereğince $C(m_\alpha)$ olur.
:::

::: lean prop:fext-operator-minpoly
:::

$\theta = \sqrt[3]{2}$ için $1, \theta, \theta^2$ elemanlarının görüntüleri $\theta, \theta^2, 2$ olur (@fig:fext-companion), dolayısıyla
$$ \mu_\theta = \begin{pmatrix} 0 & 0 & 2 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix}, \qquad \det(xI - \mu_\theta) = x^3 - 2 . $$

::: figure fig:fext-companion {fig=a5-fext-companion width=0.85}
$\mathbb{Q}(\theta)$ cisminin $1, \theta, \theta^2$ tabanında $\theta = \sqrt[3]{2}$ ile çarpma. Solda: taban vektörleri nokta olarak ve her birinden görüntüsüne giden bir okla gösterilmiştir: $1 \mapsto \theta$, $\theta \mapsto \theta^2$ ve $\theta^2 \mapsto 2$, yani ilk vektörün iki katı. Sağda: sütunları görüntüler olan matris. Bu, $x^3 - 2$ polinomunun eşlik matrisidir.
:::

## Norm ve iz

::: definition def:fext-norm-trace (Cisim normu ve cisim izi)
$L/K$ sonlu bir genişleme ve $\beta \in L$ olsun. $\beta$ elemanının **cisim normu** (field norm) $N_{L/K}(\beta) = \det \mu_\beta$ değeridir ve **cisim izi** (field trace) $\operatorname{Tr}_{L/K}(\beta) = \operatorname{tr} \mu_\beta$ değeridir. $N_{L/K}$ dönüşümüne $L$'den $K$'ye norm da deriz.
:::

::: lean def:fext-norm-trace
:::

Determinant ve iz tabana bağlı değildir, bu yüzden norm ve iz iyi tanımlıdır ve $K$ içinde yer alır. Cisimler açık olduğunda $N$ ve $\operatorname{Tr}$ yazarız.

::: proposition prop:fext-norm-multiplicative (Norm ve iz için kurallar)
$L/K$, $n$ dereceli sonlu bir genişleme olsun; $\beta, \gamma \in L$ ve $c \in K$ olsun.

1. $N(\beta\gamma) = N(\beta)N(\gamma)$ ve $\operatorname{Tr}(\beta + \gamma) = \operatorname{Tr}(\beta) + \operatorname{Tr}(\gamma)$.
2. $N(c) = c^n$ ve $\operatorname{Tr}(c) = nc$.
3. Ancak ve ancak $\beta \neq 0$ ise $N(\beta) \neq 0$ olur.
4. $L = K(\alpha)$ ve $m_\alpha = x^n + a_{n-1}x^{n-1} + \dots + a_0$ ise $N(\alpha) = (-1)^n a_0$ ve $\operatorname{Tr}(\alpha) = -a_{n-1}$ olur.
:::

::: proof
1. $\mu_{\beta\gamma} = \mu_\beta \circ \mu_\gamma$ ve $\mu_{\beta + \gamma} = \mu_\beta + \mu_\gamma$ olur. Determinant çarpımsaldır ve iz toplamsaldır.
2. $\mu_c$, $n$ boyutlu bir uzayın birim dönüşümünün $c$ katıdır.
3. $\beta \neq 0$ ise $\mu_{\beta^{-1}}$, $\mu_\beta$ dönüşümünün tersidir, bu yüzden $\det \mu_\beta \neq 0$ olur. Ayrıca $\mu_0 = 0$ olur.
4. @prop:fext-operator-minpoly gereğince karakteristik polinom $\det(xI - \mu_\alpha)$, $m_\alpha$ polinomudur. Bu polinomun sabit terimi $\det(-\mu_\alpha) = (-1)^n N(\alpha)$ ve $x^{n-1}$ katsayısı $-\operatorname{tr} \mu_\alpha$ olur.
:::

::: lean prop:fext-norm-multiplicative
:::

::: example ex:fext-norms (Normlar ve izler)
1. $d$ bir kare olmamak üzere $\mathbb{Q}(\sqrt d)$ içinde $\mu_{a + b\sqrt d}$ dönüşümünün $1, \sqrt d$ tabanındaki matrisinin sütunları $(a, b)$ ve $(bd, a)$ olur. Böylece $N(a + b\sqrt d) = a^2 - db^2$ olur, bu A4'teki [[ring-norm|norm]]dur ve $\operatorname{Tr}(a + b\sqrt d) = 2a$ olur.
2. $\mathbb{Q}(\sqrt[3]{2})$ içinde $m_\theta = x^3 - 2$ olduğundan $N(\theta) = 2$ ve $\operatorname{Tr}(\theta) = 0$ olur. $1 + \theta$ elemanının minimal polinomu $(x - 1)^3 - 2 = x^3 - 3x^2 + 3x - 3$ olduğundan $N(1 + \theta) = 3$ ve $\operatorname{Tr}(1 + \theta) = 3$ olur. @ex:fext-inverse-cbrt2 içindeki paydada bulunan 3, bu normdur.
3. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ içinde $1 + \sqrt 2 + \sqrt 3$ elemanının normu $-8$ olur. Bu, $1 \pm \sqrt 2 \pm \sqrt 3$ biçimindeki dört sayının çarpımıdır. @exr:fext-norm-conjugates, normun neden böyle bir çarpım olduğunu gösterir.
4. $\mathbb{F}_4/\mathbb{F}_2$ içinde $m_\alpha = x^2 + x + 1$ olduğundan $N(\alpha) = 1$ ve $\operatorname{Tr}(\alpha) = 1$ olur.
:::

Norm, terslerin paydalarını açıklar. Cayley-Hamilton teoremi gereğince $\mu_\beta$ dönüşümünün karakteristik polinomu $\chi$ onu sıfırlar ve $\chi(0) = (-1)^n N(\beta)$ olur. Böylece $\beta^{-1}$, $\beta$ elemanının bir polinomunun $N(\beta)$ ile bölünmüş hâlidir. Paketin `Inv` fonksiyonu $\beta$ elemanının minimal polinomunu aynı biçimde kullanır. `Norm` ve `Trace` fonksiyonları matrisi aşağıdaki gibi kurar, sonra determinantını ve izini kesin rasyonel sayılarla hesaplar.

::: algorithm alg:fext-norm-trace (Çarpma matrisiyle norm ve iz)
1. $L$ cisminin $K$ üzerindeki her $b_j$ taban vektörü için
2. | $\beta b_j$ elemanını hesaplayın ve koordinatlarını $M$ matrisinin $j$. sütunu olarak yazın
3. Gauss yok etmesiyle $\det M$ değerini ve $\operatorname{tr} M$ değerini döndürün
:::

```go file=examples/A5/numfield/numfield.go region=matrix
for j := 0; j < a.dim; j++ {
    b := a.Zero()
    b[j].SetInt64(1)
    c := a.Mul(u, b)
    for i := range m {
        m[i][j] = c[i]
    }
}
```

Paketin testleri $N(1 + \sqrt[3]{2}) = 3$, $\operatorname{Tr}(\sqrt[3]{2}) = 0$ ve $N(1 + \sqrt 2 + \sqrt 3) = -8$ sonuçlarını kontrol eder, ayrıca @prop:fext-norm-multiplicative içindeki 1. kuralı $\mathbb{Q}(\sqrt 2, \sqrt 3)$ içinden iki örnek elemanla kontrol eder. Testler ayrıca beş $d$ değeri için $N(a + b\sqrt d) = a^2 - db^2$ eşitliğini kontrol eder.

::: pitfall pit:fext-norm-depends (Norm iki cisme de bağlıdır)
$\sqrt 2$ elemanının $\mathbb{Q}(\sqrt 2)$ cisminden $\mathbb{Q}$ cismine normu $-2$'dir, ama $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminden $\mathbb{Q}$ cismine normu $4$'tür ve $\mathbb{Q}(\sqrt 2)$ cisminden yine kendisine normu $\sqrt 2$'dir. İkiden fazla cisim söz konusu olduğunda normun iki cismini her zaman yazın.
:::

::: check chk:fext-compute
1. $\mathbb{Q}(\sqrt[3]{2})$ içinde $(1 + \theta)^2$ ve $\theta^4$ elemanlarını $1, \theta, \theta^2$ tabanında yazın.
2. $\theta = \sqrt[3]{2}$ için $N(\theta^2)$ ve $\operatorname{Tr}(\theta^2)$ değerlerini hesaplayın.
3. $\mathbb{Q}(i)$ içinde $N(3 + 4i)$ değerini hesaplayın. $\beta^2 = 3 + 4i$ olacak şekilde bir $\beta$ elemanı bulun ve $N(\beta)^2 = N(3 + 4i)$ olduğunu kontrol edin.
:::
