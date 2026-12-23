---
title: "Sayı cisimleri"
source: content/T2-algebraic-number-theory/01-number-fields/02-nfld-fields.md
source_hash: "f77bce9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$a$ ve $b$ rasyonel olmak üzere $a + b\sqrt{-26}$ sayıları, $\mathbb{Q}$ üzerinde boyutu $2$ olan bir cisim oluşturur. Derecesi daha yüksek olan denklemler, boyutu daha yüksek olan cisimlere götürür.

::: definition def:nfld-number-field (Sayı cismi)
$\mathbb{Q}$'yu içeren ve $\mathbb{Q}$ üzerinde bir vektör uzayı olarak boyutu sonlu olan bir $K$ cismine **sayı cismi** (number field) denir. $n = [K : \mathbb{Q}]$ boyutu $K$'nin derecesidir.
:::

::: lean def:nfld-number-field
:::

Derecesi $2$ olan bir sayı cismi bir *kuadratik cisim*, derecesi $3$ olan bir sayı cismi ise bir *kübik cisim*dir. A5, @thm:fext-finite-algebraic gereğince $K$'nin her $\alpha$ elemanı $\mathbb{Q}$ üzerinde cebirseldir ve $m_\alpha$ minimal polinomunun derecesi $n$'yi böler. Kübik bir cisimde bu derece $1$ ya da $3$'tür, dolayısıyla $\mathbb{Q}$'nun dışındaki her eleman cismi üretir.

Tanım, $K$'yi karmaşık sayıların içine koymaz. Bu önemlidir: $\mathbb{Q}[x]/(x^3 - 2)$ cismi $\mathbb{C}$'nin içinde üç biçimde bulunur ve hiçbir biçim ötekilerden daha iyi değildir. $\mathbb{Q}(\sqrt[3]{2})$ ya da $\mathbb{Q}(i)$ yazdığımızda böyle bir kopyanın adını koyarız.

## Tek bir üreteç yeter

$\mathbb{Q}$'nun karakteristiği $0$ olduğundan $\mathbb{Q}$'nun her sonlu genişlemesi ayrılabilirdir (A5, @thm:sepn-char-zero). Demek ki ilkel eleman teoremi her $K$ sayı cismine uygulanır (A5, @thm:sepn-primitive-element) ve bir $\theta \in K$ için $K = \mathbb{Q}(\theta)$ olur. $f = m_\theta$ olsun; derecesi $n$'dir. A5, @thm:fext-simple-structure gereğince $1, \theta, \dots, \theta^{n-1}$ sayıları $K$'nin $\mathbb{Q}$ üzerinde bir tabanını oluşturur ve şu geçerlidir:
$$ \mathbb{Q}[x]/(f) \cong K, \qquad u(x) + (f) \mapsto u(\theta) . $$ {#eq:nfld-presentation}
Demek ki bir sayı cismi, indirgenemez tek bir polinomla verilir. Tablo, bu kitapta geri gelen dört cismi gösterir.

| Cisim | $f(x)$ | $n$ | $\mathbb{Q}$ üzerinde bir taban |
| --- | --- | --- | --- |
| $\mathbb{Q}(\sqrt 2)$ | $x^2 - 2$ | 2 | $1, \sqrt 2$ |
| $\mathbb{Q}(i)$ | $x^2 + 1$ | 2 | $1, i$ |
| $\mathbb{Q}(\sqrt[3]{2})$ | $x^3 - 2$ | 3 | $1, \sqrt[3]{2}, \sqrt[3]{4}$ |
| $\mathbb{Q}(\zeta_5)$ | $x^4 + x^3 + x^2 + x + 1$ | 4 | $1, \zeta_5, \zeta_5^2, \zeta_5^3$ |

Burada $\zeta_5 = e^{2\pi i/5}$'tir ve son polinom A5, @thm:cycl-irreducible gereğince indirgenemezdir. Nokta kümeleri olarak dört cisim farklı görünür. $a + b\sqrt 2$ sayıları gerçek sayı doğrusu üzerindedir ve orada yoğundur, $a + bi$ sayıları ise düzlemde yoğundur. $\mathbb{Q}(\sqrt[3]{2})$ cismi de gerçek sayı doğrusu üzerindedir, ama $\mathbb{C}$ içindeki öteki iki kopyası orada değildir. @sec:nfld-embeddings bütün kopyaları aynı anda gösteren resimleri çizer.

::: example ex:nfld-sqrt23 (İki karekökü olan bir cisim)
$\mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminin derecesi $4$'tür ve onu $\theta = \sqrt 2 + \sqrt 3$ üretir. $\theta^2 = 5 + 2\sqrt 6$'dan $(\theta^2 - 5)^2 = 24$ elde ederiz, dolayısıyla $\theta$ şunun bir köküdür:
$$ f(x) = x^4 - 10x^2 + 1 . $$
Bu, $\theta$'nın minimal polinomudur (A5, @ex:fext-minpoly-sqrt23). Eski üreteçler yeni üretece göre polinomlardır: $\theta^3 = 11\sqrt 2 + 9\sqrt 3$, dolayısıyla şunlar geçerlidir:
$$ \sqrt 2 = \tfrac12(\theta^3 - 9\theta), \qquad \sqrt 3 = \tfrac12(11\theta - \theta^3) . $$
:::

## Bir sayı cisminde hesaplama

@eq:nfld-presentation gereğince bir program $K$'nin bir elemanını, rasyonel katsayılı ve derecesi $n$'den küçük bir $u$ polinomu olarak saklar. Çarpım, $f$ modülünde indirgenmiş polinom çarpımıdır. Ters, $f$ ve $u$ için Öklid algoritmasından gelir.

::: algorithm alg:nfld-arithmetic ($\mathbb{Q}(\theta) = \mathbb{Q}[x]/(f)$ içinde aritmetik)
Girdi: derecesi $n$ olan monik ve indirgenemez bir $f$ ve derecesi $n$'den küçük $u, v \in \mathbb{Q}[x]$.

1. çarpım: $u$ ile $v$'yi çarpın ve $uv$'nin $f$ ile bölümünden kalanı döndürün
2. ters, $u \neq 0$ için: $(r_0, t_0) = (f, 0)$ ve $(r_1, t_1) = (u, 1)$ koyun
3. | $r_1$ sabit olmadığı sürece: $q$ ve $r$, $r_0$'ın $r_1$ ile bölümündeki bölüm ve kalan olsun ve $(r_0, t_0), (r_1, t_1)$ yerine $(r_1, t_1), (r, t_0 - qt_1)$ koyun
4. | $t_1/r_1$ değerini döndürün
5. minimal polinom: $1, u, u^2, \dots$ kuvvetlerini $\mathbb{Q}^n$ içinde vektörler olarak yazın, $u^k = \sum_{i < k} c_iu^i$ olan en küçük $k$'yi bulun ve $x^k - \sum_{i < k} c_ix^i$ polinomunu döndürün
:::

::: lean alg:nfld-arithmetic
:::

Her anda $r_0 - t_0u$ ve $r_1 - t_1u$, $f$'nin katlarıdır. Bu başlangıçta geçerlidir ve 3. adım onu korur. Kalanların dereceleri düşer ve en büyük ortak bölenleri $\gcd(f, u) = 1$'dir, çünkü $f$ indirgenemezdir ve $u$'nun derecesi daha küçüktür. Demek ki döngü sabit bir $r_1 \neq 0$ ile biter ve o zaman $K$ içinde $t_1u = r_1$ olur. 5. adım bir $k \leq n$'de durur ve $u(\theta)$ kökü olan en küçük dereceli monik polinomu döndürür; bu, minimal polinomdur (A5, @prop:fext-minpoly-unique).

```go file=examples/T2/nfld/nfld.go region=inverse
// Inverse returns the inverse of u. At each step r0 - t0*u and r1 - t1*u are
// multiples of F, and the degree of r1 falls until r1 is a constant c != 0.
func (k Field) Inverse(u Poly) (Poly, error) {
    r0, r1 := k.F, u
    t0, t1 := Poly(nil), NewPoly(1)
    for len(r1) > 1 {
        q, r := r0.DivMod(r1)
        r0, r1 = r1, r
        t0, t1 = t1, t0.AddMul(big.NewRat(-1, 1), q.Mul(t1))
    }
    if len(r1) == 0 {
        return nil, errors.New("nfld: u is 0, or F is not irreducible")
    }
    return Poly(nil).AddMul(new(big.Rat).Inv(r1[0]), t1), nil
}
```

::: example ex:nfld-cbrt10-inverse (Paydası olan bir ters)
$\theta = \sqrt[3]{10}$ ve $u = \theta - 1$ olsun. Burada tek bir bölme yeter: $x^3 - 10 = (x - 1)(x^2 + x + 1) - 9$. Demek ki $(\theta - 1)(\theta^2 + \theta + 1) = 9$ ve şu geçerlidir:
$$ \frac{1}{\theta - 1} = \frac{1 + \theta + \theta^2}{9} . $$
Bu sayının üç katı $b = (1 + \theta + \theta^2)/3 = 3/(\theta - 1)$'dir. Bir sonraki kısımda bir sürprizle geri gelir.
:::

::: check chk:nfld-fields
1. Kübik bir cisim $\sqrt 2$'yi içerir mi?
2. $\mathbb{Q}(\theta) = \mathbb{Q}[x]/(x^3 - 2)$ içinde $\theta^5$'i ve $\theta$'nın tersini hesaplayın.
3. @alg:nfld-arithmetic algoritmasının 5. adımı $u = 2$ için ne döndürür?
:::
