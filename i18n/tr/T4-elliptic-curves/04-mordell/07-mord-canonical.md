---
title: Kanonik yükseklik
source: content/T4-elliptic-curves/04-mordell/07-mord-canonical.md
source_hash: "06c920dc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Naif yükseklik, $h(2P) \approx 4h(P)$ bağıntısını yalnızca sınırlı bir hata payıyla sağlar. Néron ve Tate bu hatayı bir limitle ortadan kaldırdı. Sonuçta nokta ikiye katlanınca bir kare gibi tam olarak 4 ile çarpılan ve modele bağlı olmayan bir yükseklik elde edilir.

## Limit

$E$, @eq:mord-integral biçiminde $\mathbb{Q}$ üzerinde bir eliptik eğri olsun. @thm:mord-height-lemmas teoreminin (b) ve (c) maddeleri, şu eşitsizliği sağlayan bir $c_E = \max(\kappa, \kappa'')$ sabiti verir:
$$ |h(2P) - 4h(P)| \leq c_E \quad \text{şu noktaların her biri için: } P \in E(\mathbb{Q}) . $$ {#eq:mord-double-error}
Rasyonel katsayılı herhangi bir başka Weierstrass modelinde naif yükseklik, @lem:mord-shape lemmasından önce gösterildiği gibi, bu yükseklikten sınırlı bir miktarla farklıdır. Bu yüzden @eq:mord-double-error her modelde geçerlidir; yalnız $c_E$ sabiti modele bağlıdır.

::: definition def:mord-canonical (Kanonik yükseklik)
$E$, bir Weierstrass modelinin naif yüksekliği $h$ olan, $\mathbb{Q}$ üzerinde bir eliptik eğri olsun. $P \in E(\mathbb{Q})$ noktasının **kanonik yükseklik**i (canonical height) şudur:
$$ \hat{h}(P) = \lim_{n \to \infty} \frac{h(2^nP)}{4^n} . $$
:::

Buna Néron-Tate yüksekliği de denir. İki model, birbirinden sınırlı bir miktarla farklı naif yükseklikler verir ve $4^n$'ye bölmek bu farkı yok eder. Bu yüzden $\hat{h}$, $\mathbb{Q}$ üzerindeki izomorfizma farkı dışında yalnızca eğriye bağlıdır.

::: proposition prop:mord-canonical-quadratic (Kanonik yükseklik bir kuadratik formdur)
$E$, $\mathbb{Q}$ üzerinde bir eliptik eğri olsun ve $c_E$, @eq:mord-double-error içindeki gibi olsun.

(a) $\hat{h}(P)$ limiti her $P$ için vardır ve $|\hat{h}(P) - h(P)| \leq c_E/3$ olur.

(b) $\hat{h}(2P) = 4\hat{h}(P)$, $\hat{h}(-P) = \hat{h}(P)$ ve $\hat{h}(P) \geq 0$.

(c) Ancak ve ancak $P$ sonlu mertebeliyse $\hat{h}(P) = 0$'dır.

(d) Her $P, Q$ için $\hat{h}(P + Q) + \hat{h}(P - Q) = 2\hat{h}(P) + 2\hat{h}(Q)$'dir. Böylece her $n$ tam sayısı için $\hat{h}(nP) = n^2\hat{h}(P)$ olur ve $\langle P, Q \rangle = \hat{h}(P + Q) - \hat{h}(P) - \hat{h}(Q)$ çift doğrusaldır.
:::

::: proof
*(a) maddesi.* $a_n = h(2^nP)/4^n$ olsun. @eq:mord-double-error eşitsizliğini $2^nP$ noktasına uygulayın ve $4^{n+1}$'e bölün:
$$ |a_{n+1} - a_n| \leq \frac{c_E}{4^{n+1}} . $$
$m > n$ için bu adımların toplamı $|a_m - a_n| \leq c_E(4^{-n-1} + 4^{-n-2} + \dots) = c_E/(3 \cdot 4^n)$ verir. Yani $(a_n)$ bir Cauchy dizisidir ve yakınsar. $n = 0$ alıp $m \to \infty$ yaparsak $|\hat{h}(P) - h(P)| \leq c_E/3$ elde ederiz.

*(b) maddesi.* $2P$ için dizi $h(2^{n+1}P)/4^n = 4a_{n+1}$ olur, dolayısıyla $\hat{h}(2P) = 4\hat{h}(P)$. $2^nP$ ve $-2^nP$ noktalarının $x$ değeri aynıdır, bu yüzden $\hat{h}(-P) = \hat{h}(P)$. Her $a_n \geq 0$ olduğundan $\hat{h}(P) \geq 0$.

*(c) maddesi.* $P$ sonlu mertebeliyse $2^nP$ noktaları sonlu bir küme oluşturur, bu yüzden $h(2^nP)$ sınırlıdır ve $\hat{h}(P) = 0$. Tersine, $\hat{h}(P) = 0$ olsun. (b) gereğince her $k$ için $\hat{h}(2^kP) = 0$ ve (a) gereğince $h(2^kP) \leq c_E/3$. Yüksekliği en çok $c_E/3$ olan noktalar, $x$'e uygulanan @prop:mord-finite-height gereğince sonludur. Böylece bir $j < k$ için $2^jP = 2^kP$ olur ve $P$ sonlu mertebelidir.

*(d) maddesi.* Bunun için naif yükseklik üzerinde yaklaşık bir paralelkenar kuralı gerekir: $h(P + Q) + h(P - Q) - 2h(P) - 2h(Q)$ sınırlıdır. İspatı, $x(P + Q) + x(P - Q)$ ve $x(P + Q)\,x(P - Q)$ için $x(P)$ ve $x(Q)$ cinsinden verilen formüllerde, @thm:mord-height-lemmas teoremindeki gibi basamakları saymaya dayanır. Burada vermiyoruz ve [@silverman2009, Kısım VIII.9] kaynağına başvuruyoruz. Kuralı kabul edersek, $P$ ve $Q$ yerine $2^nP$ ve $2^nQ$ alın, $4^n$'ye bölün ve $n \to \infty$ yapın. Sınırlı hata kaybolur ve tam kural çıkar. $Q = P$ ile $n$ üzerine tümevarım $\hat{h}(nP) = n^2\hat{h}(P)$ verir. $\langle P, Q \rangle$ ifadesinin çift doğrusallığı, aynı kaynakta verilen cebirsel bir argümanla tam kuraldan çıkar.
:::

(d) gereğince $\hat{h}$, $E(\mathbb{Q}) \otimes \mathbb{R} \cong \mathbb{R}^r$ üzerinde pozitif yarı tanımlı bir kuadratik forma genişler. Aslında orada pozitif tanımlıdır; bunu ispatlamadığımız ek bir sonuçtur [@silverman2009, Kısım VIII.9]. $P_1, \dots, P_r$ noktaları burulma alt grubu modülünde $E(\mathbb{Q})$'yu üretiyorsa, $(\tfrac12\langle P_i, P_j \rangle)$ matrisinin determinantı $E$'nin *regülatörü*dür. $\tfrac12$ çarpanı köşegen elemanları $\hat{h}(P_i)$ yapar, bu yüzden 37a için regülatör $0.0511$'dir. Regülatör, rasyonel noktalar kafesinin hacmini ölçer ve Birch ile Swinnerton-Dyer sanısında yer alır.

Bazı kitaplar naif yüksekliği yarıya böler, çünkü $x$, $E$ üzerinde bir fonksiyon olarak derecesi 2'dir. Onların kanonik yüksekliği bizimkinin yarısıdır; kondüktörü 37 olan eğri için $0.0256$'dır.

## Limitin hesaplanması

$h(2^nP)/4^n$ dizisi yalnızca ikiye katlamayı gerektirir. Kesin aritmetikte $2^nP$ noktasının basamak sayısı $4^n$ gibi büyür, bu yüzden $n = 12$ için payın yaklaşık 372 000 basamağı vardır. İşi küçük tutan iki yöntem vardır. Birincisi, yalnızca $x$ koordinatı gerekir ve @eq:mord-phi-psi içindeki dördüncü dereceden formlar onu ikiye katlar. Uzun Weierstrass biçimi için @eq:mord-phi-psi içinde $X = 4x$ yazmak $x(2P) = \Phi(x, 1)/\Psi(x, 1)$ verir; burada
$$ \Phi = X^4 - b_4X^2Z^2 - 2b_6XZ^3 - b_8Z^4 , \qquad \Psi = 4X^3Z + b_2X^2Z^2 + 2b_4XZ^3 + b_6Z^4 . $$
İkincisi, $\Phi(X, Z)$ ve $\Psi(X, Z)$ ifadelerinin ortak çarpanı, @eq:mord-sylvester gereğince, Sylvester matrislerinin determinantı $R$'yi böler. Bu yüzden en büyük ortak bölen, iki dev değerle değil, küçük $R$ sayısıyla alınır.

::: algorithm alg:mord-canonical (İkiye katlayarak kanonik yükseklik)
Girdi: bir Weierstrass denkleminin $a_1, \dots, a_6$ tam sayıları, bir $P \neq O$ noktası ve adım sayısı $n$.
1. $b_2, b_4, b_6, b_8$ değerlerinden $\Phi$, $\Psi$ ve determinant $R$'yi hesaplayın
2. $X/Z \gets x(P)$ en sade biçimde, $Z > 0$ olacak şekilde
3. $k = 0, \dots, n$ için:
4. $\log\max(|X|, Z)/4^k$ değerini kaydedin; $Z = 0$ ise bundan sonra 0 kaydedin
5. $(X, Z) \gets (\Phi(X, Z), \Psi(X, Z))$, $R$ ile ortak çarpanına bölünerek
6. kaydedilen değerleri döndürün
:::

Adım $k$'daki değerin $\hat{h}(P)$'den uzaklığı, (a) maddesinin ispatı gereğince en çok $c_E/(3 \cdot 4^k)$'dır.

```go file=examples/T4/height/canonical.go region=canonical
// Canonical lists h(2^k P)/4^k for k = 0, ..., n. These tend to the
// canonical height of P, and the error at step k is at most c_E/(3 * 4^k).
func Canonical(E *ellcurve.Curve[*big.Rat], P ellcurve.Point[*big.Rat], n int) ([]float64, error) {
    f, err := Duplication(E)
    if err != nil || !E.OnCurve(P) {
        return nil, ErrNotIntegral
    }
    out := make([]float64, 0, n+1)
    if P.Inf {
        return append(out, make([]float64, n+1)...), nil
    }
    R := f.Resultant()
    X, Z := new(big.Int).Set(P.X.Num()), new(big.Int).Set(P.X.Denom())
    scale := 1.0
    for k := 0; k <= n; k++ {
        if Z.Sign() == 0 { // 2^k P = O, so P has finite order
            out = append(out, 0)
            continue
        }
        h := LogAbs(Z)
        if X.Sign() != 0 && X.CmpAbs(Z) > 0 {
            h = LogAbs(X)
        }
        out = append(out, h/scale)
        X, Z = f.DoubleX(X, Z, R)
        scale *= 4
    }
    return out, nil
}
```

::: example ex:mord-canonical-37a (Kondüktörü 37 olan eğri üzerinde kanonik yükseklik)
$y^2 + y = x^3 - x$ için $b_2 = 0$, $b_4 = -2$, $b_6 = 1$ ve $b_8 = -1$ olur; böylece $\Phi = X^4 + 2X^2Z^2 - 2XZ^3 + Z^4$ ve $\Psi = 4X^3Z - 4XZ^3 + Z^4$ bulunur. Determinantları $R = 1369 = 37^2 = \Delta^2$'dir. $P = (0, 0)$ için $h(2^nP)/4^n$ değerleri, altı basamağa yuvarlanmış olarak şöyledir.

| $n$ | 0 | 1 | 2 | 3 | 4 | 6 | 8 | 10 | 12 |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| $h(2^nP)/4^n$ | 0 | 0 | 0.043322 | 0.050295 | 0.051101 | 0.051101 | 0.051111 | 0.051111 | 0.051111 |

Böylece altı basamağa kadar $\hat{h}(P) = 0.051111$ olur; daha fazla basamakla $0.0511114082$ bulunur.
:::

Yakınsama düzensizdir. Değerler üç adım boyunca $0.051101$ civarında kalır, sonra $0.051111$'e yükselir (@fig:mord-canonical). Her adım, @eq:mord-double-error içindeki hata terimini $4^{n+1}$'e bölerek ekler.

::: figure fig:mord-canonical {fig=t4-mord-canonical width=0.85}
$y^2 + y = x^3 - x$ üzerinde $P = (0, 0)$ için ve $0 \le n \le 12$ aralığında $h(2^nP)/4^n$ değerleri; limit $\hat{h}(P) = 0.0511114$. $n = 4$'ten itibaren her değerin limitten uzaklığı en çok $1.1 \times 10^{-5}$'tir.
:::

(d) maddesi, @fig:mord-height-growth içindeki parabolü açıklar: $h(nP) = \hat{h}(nP) + O(1) = 0.0511\,n^2 + O(1)$ ve hata $c_E/3$ ile sınırlıdır.

::: check chk:mord-canonical
1. @prop:mord-canonical-quadratic önermesini ve tabloyu kullanarak kondüktörü 37 olan eğri üzerinde $\hat{h}(2P)$ ve $\hat{h}(3P)$ değerlerini bulun.
2. $T$, mertebesi 2 olan bir nokta olsun. Yalnızca (b) maddesini kullanarak $\hat{h}(T) = 0$ olduğunu gösterin.
3. Naif yükseklik yarıya bölünürse $0.0511$ değerine ne olur?
:::
