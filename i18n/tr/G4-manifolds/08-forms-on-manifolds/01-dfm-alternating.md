---
title: Alterne tensörler
source: content/G4-manifolds/08-forms-on-manifolds/01-dfm-alternating.md
source_hash: "589619ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir diferansiyel form, bir kovektör alanı gibi teğet vektörleri alır ve bir sayı verir. Bir $2$-form iki vektör alır ve bu vektörlerin yeri değişince işaret değiştirir. İlk resim düzlemdir. $u = (u^1, u^2)$ ve $v = (v^1, v^2)$ vektörleri için şunu yazalım:
$$ (dx \wedge dy)(u, v) = u^1 v^2 - u^2 v^1 = \det \begin{pmatrix} u^1 & v^1 \\ u^2 & v^2 \end{pmatrix} . $$
Bu, $u$ ve $v$ vektörlerinin paralelkenarının alanıdır. $u$'dan $v$'ye dönüş saat yönünün tersinde ise işaret $+$ olur. $u = (2, 0.5)$ ve $v = (0.5, 1.5)$ için değer $2 \cdot 1.5 - 0.5 \cdot 0.5 = 2.75$'tir. Yeri değiştirilmiş ikili için değer $-2.75$'tir. @fig:dfm-wedge bunu gösteriyor. Bu kısım, böyle fonksiyonları tek bir vektör uzayı üzerinde inceler. Sonraki kısım, bir manifoldun her noktasına böyle bir fonksiyon yerleştirir.

::: figure fig:dfm-wedge {fig=g4-dfm-wedge width=1.0}
İşaretli alan olarak $dx \wedge dy$ $2$-formu. (a) Düzlemin $u = (2, 0.5)$ ve $v = (0.5, 1.5)$ vektörleri ve paralelkenarları. $(dx \wedge dy)(u, v) = 2.75$ değeri paralelkenarın alanıdır. $u$'dan $v$'ye dönüş saat yönünün tersinde olduğu için işaret $+$'dır. (b) $\mathbb{R}^3$ içindeki $u = (1.6, 0.3, 0.8)$ ve $v = (0.4, 1.2, 1.0)$ vektörleri, paralelkenarları ve bu paralelkenarın $(x, y)$-düzlemindeki gölgesi. $(dx \wedge dy)(u, v) = 1.8$ değeri gölgenin işaretli alanıdır. Paralelkenarın $\lvert u \times v \rvert \approx 2.305$ alanı değildir.
:::

## Bir vektör uzayında alterne tensörler

$V$, $n$ boyutlu bir gerçek vektör uzayı olsun. Bölüm 7'de $V$ üzerindeki kovaryant $k$-tensörlerin uzayı, yani $V^k \to \mathbb{R}$ biçimindeki $k$-doğrusal dönüşümlerin uzayı, $T^k(V^*)$ ile yazılmıştı (@def:tlie-tensor-field). Bir paralelkenarın alanı bunlardan biridir ve fazladan bir özelliği vardır.

::: definition def:dfm-alternating-tensor (Alterne tensör)
$V$ üzerinde bir kovaryant $k$-tensör $\alpha$, argümanlarından ikisinin yeri her değiştiğinde işaret değiştiriyorsa **alterne tensör** (alternating tensor) denir:
$$ \alpha(v_1, \dots, v_i, \dots, v_j, \dots, v_k) = -\alpha(v_1, \dots, v_j, \dots, v_i, \dots, v_k) . $$
Alterne $k$-tensörler, $T^k(V^*)$ uzayının bir alt uzayı olan $\Lambda^k(V^*)$ uzayını oluşturur. $\Lambda^0(V^*) = \mathbb{R}$ alırız. $k = 1$ için koşul boş olduğundan $\Lambda^1(V^*) = V^*$ olur.
:::

Bir alterne tensör, A2'deki anlamda bir alterne dönüşümdür (@def:wedge-alternating): iki argüman eşitse değeri $0$'dır. Gerçekten, $v_i = v_j$ ise yer değiştirme $\alpha = -\alpha$ verir. Tersine, işaret kuralını bulmak için $\alpha(\dots, v + w, \dots, v + w, \dots) = 0$ ifadesini açın. $\{1, \dots, k\}$ kümesinin bir $\sigma$ permütasyonu için, yer değiştirmelerin bir çarpımı şunu verir:
$$ \alpha(v_{\sigma(1)}, \dots, v_{\sigma(k)}) = \operatorname{sgn}(\sigma) \, \alpha(v_1, \dots, v_k) . $$ {#eq:dfm-alt-permutation}
Bir alterne tensör, bağımlı vektörlerde sıfır olur. Yeniden sıraladıktan sonra $v_k = \sum_{i<k} c_i v_i$ olsun. Son yuvadaki doğrusallık, tekrarlanan argümanlı terimlerin bir toplamını verir. Dolayısıyla $k > n$ için $\Lambda^k(V^*) = 0$ olur.

Determinant ilk örnektir. $V = \mathbb{R}^n$ üzerinde, sütunları $v_j$ olan matrisin $\det(v_1, \dots, v_n)$ değeri bir alterne $n$-tensördür. $\mathbb{R}^n$ uzayının standart iç çarpımı alterne olmayan bir $2$-tensördür, çünkü $u \ne 0$ için $u \cdot u > 0$ olur.

## Kovektörlerin kama çarpımı

Kovektörler, determinantlar yoluyla alterne tensörler verir. $V^*$ içindeki $\omega^1, \dots, \omega^k$ kovektörleri için şunu tanımlayalım:
$$ (\omega^1 \wedge \dots \wedge \omega^k)(v_1, \dots, v_k) = \det \big( \omega^i(v_j) \big)_{i, j = 1}^{k} . $$ {#eq:dfm-wedge-det}
Determinant her sütunda doğrusaldır ve iki sütunun yeri değişince işaret değiştirir. Dolayısıyla bu bir alterne $k$-tensördür. Satırlar kovektörlere karşılık geldiği için, her $\omega^i$ değişkeninde doğrusaldır ve kovektörlerde alternedir. İki kovektör için,
$$ (\omega \wedge \eta)(u, v) = \omega(u) \, \eta(v) - \omega(v) \, \eta(u) . $$
$\mathbb{R}^2$ üzerinde $\omega = dx$ ve $\eta = dy$ için bu, girişteki işaretli alandır.

Kama, her dereceden alterne tensöre genişler. $\alpha \in \Lambda^k(V^*)$ ve $\beta \in \Lambda^l(V^*)$ için $\alpha \wedge \beta$ tensörü şu $(k + l)$-tensördür:
$$ (\alpha \wedge \beta)(v_1, \dots, v_{k+l}) = \frac{1}{k! \, l!} \sum_{\sigma} \operatorname{sgn}(\sigma) \, \alpha(v_{\sigma(1)}, \dots, v_{\sigma(k)}) \, \beta(v_{\sigma(k+1)}, \dots, v_{\sigma(k+l)}) , $$ {#eq:dfm-wedge}
burada $\sigma$, $\{1, \dots, k + l\}$ kümesinin permütasyonları üzerinden geçer. İki argümanın yer değiştirmesi terimleri permüte eder ve her terimin işaretini değiştirir. Bu yüzden $\alpha \wedge \beta$ alternedir. $1/(k! \, l!)$ çarpanı tekrarları ortadan kaldırır: yalnızca ilk $k$ ya da son $l$ yuvayı yeniden sıralayan permütasyonlar aynı terimi verir. $\alpha \in \Lambda^0(V^*) = \mathbb{R}$ için kama, bir sayıyla çarpmadır.

@eq:dfm-wedge kaması @eq:dfm-wedge-det ile uyuşur. İki kovektör için toplamın iki terimi vardır: $\sigma = \mathrm{id}$ ve yer değiştirme. Çarpan $1$'dir. $k$ kovektör için, @eq:dfm-wedge ile $k$ üzerinden yapılan bir tümevarım, çarpımın tüm $\sigma$'lar üzerinden $\operatorname{sgn}(\sigma) \, \omega^1(v_{\sigma(1)}) \cdots \omega^k(v_{\sigma(k)})$ toplamı olduğunu gösterir. Bu toplam determinanttır. Kama, N2 (@prop:df-wedge-rules) ve A2 (@prop:wedge-product-rules) kurallarına uyar.

$\alpha \in \Lambda^k(V^*)$, $\beta \in \Lambda^l(V^*)$ ve $\gamma \in \Lambda^m(V^*)$ için:

1. $\alpha \wedge \beta$, $\alpha$ ve $\beta$ değişkenlerinde çift doğrusaldır.
2. $(\alpha \wedge \beta) \wedge \gamma = \alpha \wedge (\beta \wedge \gamma)$.
3. $\beta \wedge \alpha = (-1)^{kl} \, \alpha \wedge \beta$. Özel olarak, bir $\omega$ kovektörü için $\omega \wedge \omega = 0$ olur.

Kural 1, @eq:dfm-wedge eşitliğinden açıktır. Kural 2 için, toplamların yeniden gruplanmasıyla iki taraf da $k + l + m$ yuvanın permütasyonları üzerinden alınan toplamın $1/(k! \, l! \, m!)$ katıdır. Kural 3 için, son $l$ yuvayı ilk $k$ yuvanın önüne taşıyan permütasyon $kl$ yer değiştirmenin çarpımıdır. $\omega \wedge \omega = 0$ kuralı tek dereceli her $\omega$ için geçerlidir ama çift derecede bozulabilir. $\mathbb{R}^4$ üzerinde,
$$ (dx^1 \wedge dx^2 + dx^3 \wedge dx^4) \wedge (dx^1 \wedge dx^2 + dx^3 \wedge dx^4) = 2 \, dx^1 \wedge dx^2 \wedge dx^3 \wedge dx^4 , $$ {#eq:dfm-square}
çünkü iki çapraz terim kural 3 gereğince eşittir ve $dx^1 \wedge dx^2 \wedge dx^1 \wedge dx^2$ karelerinde tekrarlanan bir çarpan vardır.

## Artan indisli bir taban

$e_1, \dots, e_n$, $V$ uzayının bir tabanı olsun ve $\varepsilon^1, \dots, \varepsilon^n$ da $V^*$ uzayının dual tabanı olsun. Artan bir indis kümesi $I = (i_1 < \dots < i_k)$ için şunu yazalım:
$$ \varepsilon^I = \varepsilon^{i_1} \wedge \dots \wedge \varepsilon^{i_k} . $$
@eq:dfm-wedge-det gereğince $\varepsilon^I(e_{j_1}, \dots, e_{j_k})$ değeri, $(j_1, \dots, j_k) = I$ için $1$'dir. Diğer her artan $J$ dizisi için $0$'dır, çünkü o zaman $\big( \varepsilon^{i_a}(e_{j_b}) \big)$ matrisinin bir satırı $0$ olur.

::: proposition prop:dfm-wedge-basis (Alterne tensörlerin bir tabanı)
$\{1, \dots, n\}$ kümesinin artan $k$-lileri $I$ için $\varepsilon^I$ tensörleri, $\Lambda^k(V^*)$ uzayının bir tabanını oluşturur. Her $\alpha \in \Lambda^k(V^*)$ için
$$ \alpha = \sum_{I} \alpha(e_{i_1}, \dots, e_{i_k}) \, \varepsilon^I , $$ {#eq:dfm-basis-expansion}
olur. Dolayısıyla $\dim \Lambda^k(V^*) = \binom{n}{k}$ eşitliği geçerlidir. $k = n$ için tek bir taban elemanı vardır ve $\varepsilon^1 \wedge \dots \wedge \varepsilon^n (v_1, \dots, v_n)$ değeri, $v_1, \dots, v_n$ vektörlerinin koordinatlarından oluşan matrisin determinantıdır.
:::

::: proof
$\beta$, @eq:dfm-basis-expansion eşitliğinin sağ tarafı olsun. Yukarıdaki $\varepsilon^I$ değerleri gereğince $\beta$ ve $\alpha$, taban vektörlerinin her artan dizisinde uyuşur. @eq:dfm-alt-permutation gereğince, farklı taban vektörlerinden oluşan her dizide uyuşurlar. Tekrar içeren dizilerde ikisi de $0$'dır. Taban vektörlerinin tüm dizilerinde uyuşan iki $k$-doğrusal dönüşüm eşittir. Dolayısıyla $\alpha = \beta$ olur ve $\varepsilon^I$ tensörleri $\Lambda^k(V^*)$ uzayını gerer. $\sum_I c_I \varepsilon^I = 0$ ise, bunu artan bir $J$ için $(e_{j_1}, \dots, e_{j_k})$ üzerinde hesaplayın. Bu, $c_J = 0$ verir; dolayısıyla $\varepsilon^I$ tensörleri bağımsızdır. $k = n$ için @eq:dfm-wedge-det, koordinatların $\big( \varepsilon^i(v_j) \big)$ matrisinin determinantını verir.
:::

$\mathbb{R}^n$ uzayının $x^1, \dots, x^n$ koordinatlarında, Bölüm 7'deki gibi dual taban için $dx^i$ ve $\varepsilon^I$ için $dx^I$ yazarız. O zaman $dx^I(v_1, \dots, v_k)$ değeri, $(v_1 \cdots v_k)$ matrisinin $I$ satırlarındaki minördür. $dx^i$ terimlerinin herhangi bir sırayla kaması $0$ ya da $\pm dx^I$ olur: indisleri sıralayın ve yer değiştirmeleri sayın. Örneğin $dx^3 \wedge dx^1 \wedge dx^2 = dx^1 \wedge dx^2 \wedge dx^3$, yani üç çarpanın devirli bir kaymasıdır.

::: example ex:dfm-oriented-plane (Yönlendirilmiş düzlem olarak $\mathbb{R}^3$ üzerinde bir $2$-form)
@prop:dfm-wedge-basis gereğince $\mathbb{R}^3$ üzerinde bir $2$-form, üç sayıyla $\alpha = a \, dy \wedge dz + b \, dz \wedge dx + c \, dx \wedge dy$ biçimindedir. $u$ ve $v$ üzerindeki değeri şudur:
$$ \alpha(u, v) = a (u^2 v^3 - u^3 v^2) + b (u^3 v^1 - u^1 v^3) + c (u^1 v^2 - u^2 v^1) = \mathbf{n} \cdot (u \times v) , \qquad \mathbf{n} = (a, b, c) . $$
Yani $\alpha$, $\mathbf{n}$ vektörünün $u$ ve $v$ paralelkenarından geçen akısıdır. $\mathbf{n} \ne 0$ için bu, paralelkenarın $\mathbf{n}^\perp$ düzlemi üzerindeki gölgesinin işaretli alanının $\lvert \mathbf{n} \rvert$ katıdır. $\alpha$'yı, bir dönme yönü olan $\mathbf{n}^\perp$ düzlemi ve $\lvert \mathbf{n} \rvert$ ölçeği olarak çizebiliriz. Dönme yönü, $\mathbf{n}$'nin ucundan bakıldığında saat yönünün tersidir. $\alpha = dx \wedge dy$ için $\mathbf{n} = (0, 0, 1)$ olur ve @fig:dfm-wedge içindeki (b) paneli gölgeyi $(x, y)$-düzleminde gösterir. Oradaki vektörler için $u \times v = (-0.66, -1.28, 1.8)$ olur. Yani $(dy \wedge dz)(u, v) = -0.66$, $(dz \wedge dx)(u, v) = -1.28$ ve $(dx \wedge dy)(u, v) = 1.8$ olur. Paralelkenarın alanı $\sqrt{0.66^2 + 1.28^2 + 1.8^2} \approx 2.305$'tir.
:::

$\mathbb{R}^4$ içinde bu resim bozulur. @eq:dfm-square formu iki kovektörün $\omega \wedge \eta$ kaması değildir. Çünkü kural 3 gereğince $(\omega \wedge \eta) \wedge (\omega \wedge \eta) = 0$ olur, oysa @eq:dfm-square sıfır değildir.

## İçsel çarpım

Bir $v$ vektörü, bir $k$-tensörü bir $(k - 1)$-tensöre dönüştürür: $v$'yi ilk yuvaya koyun.

::: definition def:dfm-interior-product (İçsel çarpım)
$v \in V$ ve $k \ge 1$ için $\alpha \in \Lambda^k(V^*)$ olsun. Şu alterne $(k - 1)$-tensöre $v$ ile $\alpha$'nın **içsel çarpım**ı (interior product) denir:
$$ (i_v \alpha)(v_1, \dots, v_{k-1}) = \alpha(v, v_1, \dots, v_{k-1}) . $$
$k = 0$ için $i_v \alpha = 0$ alırız.
:::

Kovektörler için @eq:dfm-wedge-det determinantını ilk sütun boyunca açın:
$$ i_v (\omega^1 \wedge \dots \wedge \omega^k) = \sum_{r=1}^k (-1)^{r-1} \, \omega^r(v) \, \omega^1 \wedge \dots \wedge \widehat{\omega^r} \wedge \dots \wedge \omega^k , $$ {#eq:dfm-interior-covectors}
burada şapka, dışarıda bırakılan bir çarpanı gösterir. $\mathbb{R}^3$ üzerinde $v = e_1$ için bu, $i_{e_1}(dx \wedge dy \wedge dz) = dy \wedge dz$ ve $i_{e_2}(dx \wedge dy \wedge dz) = -dx \wedge dz = dz \wedge dx$ verir. Genel bir $v$ için $i_v(dx \wedge dy \wedge dz) = v^1 \, dy \wedge dz + v^2 \, dz \wedge dx + v^3 \, dx \wedge dy$ olur. Bu, @ex:dfm-oriented-plane içindeki vektörü $v$ olan $2$-formdur.

İçsel çarpımın iki kuralı vardır. Birincisi, $\alpha(v, v, \dots) = 0$ olduğundan $i_v i_v \alpha = 0$ olur. İkincisi, $i_v$ bir antitüretmedir: $\alpha \in \Lambda^k(V^*)$ ve $\beta \in \Lambda^l(V^*)$ için
$$ i_v(\alpha \wedge \beta) = (i_v \alpha) \wedge \beta + (-1)^k \, \alpha \wedge (i_v \beta) . $$ {#eq:dfm-interior-antiderivation}
İki taraf da $\alpha$ ve $\beta$ değişkenlerinde çift doğrusaldır. Bu yüzden @prop:dfm-wedge-basis gereğince $\alpha$ ve $\beta$'yı kovektörlerin kamaları almak yeter. O zaman @eq:dfm-interior-covectors toplamını ilk $k$ çarpana ve son $l$ çarpana ayırır. Son $l$ çarpanın terimleri, listedeki yerleri $k$ kadar kaydığı için fazladan $(-1)^k$ işaretini alır.

## Bilgisayarla alterne tensörler

Katsayıları polinom olan $\mathbb{R}^n$ üzerindeki bir form, bir programda kesin olarak temsil edilebilir. Artan bir $I \subseteq \{1, \dots, n\}$ indis kümesi bir bit maskesidir: $dx^i$ için $i - 1$ numaralı bit. Bir form, maskelerden polinomlara giden bir dönüşümdür. Yalnızca $dx^I \wedge dx^J$ kamasının işareti emek ister.

::: algorithm alg:dfm-exterior-algebra (Polinom formların dış cebiri)
Girdi: $\mathbb{R}^n$ üzerinde katsayıları polinom olan, bit maskelerinden polinomlara dönüşümler olarak saklanan $\alpha = \sum_I a_I \, dx^I$ ve $\beta = \sum_J b_J \, dx^J$ formları; bir polinom dönüşümü $F \colon \mathbb{R}^m \to \mathbb{R}^n$; bir nokta ve vektörler.

1. $I \cap J = \emptyset$ olan her $(I, J)$ ikilisi için $dx^I \wedge dx^J = \pm dx^{I \cup J}$ işareti $(-1)^N$'dir. Burada $N$, $i > j$ olan $i \in I$, $j \in J$ ikililerinin sayısıdır. Her $j \in J$ için $I$'nın $j$'den büyük bitlerini sayın.
2. $\alpha \wedge \beta$ kaması, böyle her ikili için $I \cup J$ katsayısına $\pm a_I b_J$ ekler.
3. $F^* \alpha$ geri çekmesi, her $a_I \, dx^{i_1} \wedge \dots \wedge dx^{i_k}$ terimini $(a_I \circ F) \, dF^{i_1} \wedge \dots \wedge dF^{i_k}$ ile değiştirir. Burada $dF^i = \sum_j (\partial F^i / \partial y^j) \, dy^j$ olur ve kama adım 2 ile hesaplanır.
4. $\alpha$'nın bir $x$ noktasında $v_1, \dots, v_k$ vektörleri üzerindeki değeri $\sum_I a_I(x) \det(v_j^{i})_{i \in I}$ toplamıdır. Bu, minörlerin toplamıdır ve her minör işaretli permütasyonlar toplamıyla hesaplanır.

Çıktı: $\alpha \wedge \beta$, $F^* \alpha$ ve $\alpha_x(v_1, \dots, v_k)$ değeri.
:::

```go file=examples/G4/forms/forms.go region=algebra
// Form is a k-form on R^n with polynomial coefficients. The key of a term is the increasing index set I as a bit
// mask, bit i for dx_{i+1}, and its value is the coefficient of dx^I.
type Form struct {
    N, K int
    C    map[uint32]Poly
}

// NewForm returns the zero k-form on R^n.
func NewForm(n, k int) Form { return Form{N: n, K: k, C: map[uint32]Poly{}} }

// Fn returns the 0-form f.
func Fn(n int, f Poly) Form { return NewForm(n, 0).Plus(0, f) }

// Plus adds the term f dx^I, with I given as a bit mask, and returns the form.
func (w Form) Plus(I uint32, f Poly) Form {
    g := w.C[I].Add(f)
    if len(g) == 0 {
        delete(w.C, I)
    } else {
        w.C[I] = g
    }
    return w
}

// Sign returns the sign of the permutation p of 0, ..., len(p)-1: +1 for an even and -1 for an odd count of
// inversions.
func Sign(p []int) int {
    s := 1
    for i := range p {
        for j := i + 1; j < len(p); j++ {
            if p[i] > p[j] {
                s = -s
            }
        }
    }
    return s
}

// wedgeSign returns the sign of dx^I ∧ dx^J = sign dx^{I∪J}, which is 0 when I and J meet. It is the sign of the
// shuffle that sorts the indices of I followed by those of J, (-1) to the count of pairs i in I, j in J with i > j.
func wedgeSign(I, J uint32) int {
    if I&J != 0 {
        return 0
    }
    s := 1
    for j := J; j != 0; j &= j - 1 {
        low := uint32(1)<<bits.TrailingZeros32(j) - 1
        if bits.OnesCount32(I&^low&^(low+1))%2 == 1 {
            s = -s
        }
    }
    return s
}

// Add returns w + v, two forms of one degree.
func (w Form) Add(v Form) Form {
    out := NewForm(w.N, w.K)
    for I, f := range w.C {
        out.Plus(I, f)
    }
    for I, f := range v.C {
        out.Plus(I, f)
    }
    return out
}

// Wedge returns w ∧ v: the products of the coefficients times dx^I ∧ dx^J = ± dx^{I∪J}.
func (w Form) Wedge(v Form) Form {
    out := NewForm(w.N, w.K+v.K)
    for I, f := range w.C {
        for J, g := range v.C {
            if s := wedgeSign(I, J); s != 0 {
                out.Plus(I|J, f.Mul(g).Scale(int64(s)))
            }
        }
    }
    return out
}

// Pullback returns F^*w for the polynomial map F: R^m -> R^n with the components F[0], ..., F[n-1]: each term
// f dx^I becomes (f∘F) dF^{i_1} ∧ ... ∧ dF^{i_k}, with dF^i = sum_j (∂F^i/∂y^j) dy^j.
func (w Form) Pullback(F []Poly, m int) Form {
    out := NewForm(m, w.K)
    for I, f := range w.C {
        term := Fn(m, f.Compose(F))
        for i := 0; i < w.N; i++ {
            if I&(1<<i) != 0 {
                term = term.Wedge(Diff(m, F[i]))
            }
        }
        out = out.Add(term)
    }
    return out
}

// Value returns w_x(v_1, ..., v_k) = sum_I f_I(x) det(v_j^{i}) with i in I, the rows of I of the vectors v_j.
func (w Form) Value(x []float64, v [][]float64) float64 {
    s := 0.0
    for I, f := range w.C {
        var rows []int
        for i := 0; i < w.N; i++ {
            if I&(1<<i) != 0 {
                rows = append(rows, i)
            }
        }
        s += f.Eval(x) * minor(rows, v)
    }
    return s
}

// minor returns the determinant of the k x k matrix (v_j^{rows[a]}), by the sum over permutations.
func minor(rows []int, v [][]float64) float64 {
    k := len(rows)
    perm := make([]int, k)
    for i := range perm {
        perm[i] = i
    }
    s := 0.0
    var walk func(a int)
    walk = func(a int) {
        if a == k {
            t := float64(Sign(perm))
            for j := 0; j < k; j++ {
                t *= v[j][rows[perm[j]]]
            }
            s += t
            return
        }
        for b := a; b < k; b++ {
            perm[a], perm[b] = perm[b], perm[a]
            walk(a + 1)
            perm[a], perm[b] = perm[b], perm[a]
        }
    }
    walk(0)
    return s
}
```

Paketin testleri, bu kısmın kurallarını tam sayı katsayılı polinomlar üzerinde kesin olarak kontrol eder. $dx \wedge dy$ formunun @fig:dfm-wedge içindeki vektörler üzerindeki değeri $2.75$'tir, yeri değiştirilmiş ikili için $-2.75$'tir. $\mathbb{R}^4$ üzerindeki $30$ rastgele form üçlüsünde kama birleşmelidir ve kural 3'ü sağlar. @eq:dfm-square karesi $2 \, dx^1 \wedge dx^2 \wedge dx^3 \wedge dx^4$ çıkar. $20$ rastgele ikilide içsel çarpım @eq:dfm-interior-antiderivation eşitliğini ve $i_v i_v = 0$ eşitliğini sağlar.

## A2'deki dış kuvvet {#sec:dfm-alternating-link-a2 link=A2}

A2, bir vektör uzayının $\Lambda^k V$ [[exterior-power|dış kuvvetini]] evrensel bir özellikle kurdu (@def:wedge-exterior-power): her [[alternating-map|alterne dönüşüm]] $f \colon V^k \to W$, $\Lambda^k V \to W$ biçiminde tek bir doğrusal dönüşüm üzerinden çarpanlara ayrılır. $W = \mathbb{R}$ alındığında bu, $V$ üzerindeki alterne $k$-tensörlerin $\Lambda^k V$ üzerindeki doğrusal formlar olduğunu söyler. Yani $\Lambda^k(V^*) \cong (\Lambda^k V)^*$ olur. A2 ayrıca $e_S$ elemanlarının $\Lambda^k V$ uzayının bir tabanı olduğunu gösterdi (@thm:wedge-basis). @prop:dfm-wedge-basis içindeki $\varepsilon^I$ tabanı onun dual tabanıdır, çünkü $\varepsilon^I(e_{j_1}, \dots, e_{j_k})$ değeri $J = I$ için $1$, diğer durumlarda $0$'dır.

İkinci bir bakış açısı daha var. $\langle \omega^1 \wedge \dots \wedge \omega^k , v_1 \wedge \dots \wedge v_k \rangle = \det(\omega^i(v_j))$ eşleşmesi, $\Lambda^k(V^*)$ uzayını $V^*$ uzayının $\Lambda^k$ uzayıyla özdeşleştirir. O zaman $\Lambda(V^*)$ üzerinde A2'nin [[exterior-product|dış çarpımı]] (@def:wedge-exterior-product), @eq:dfm-wedge-det kamasıdır. A2, determinantı bir operatörün en üst kuvvet $\Lambda^n V$ üzerindeki etkisi olarak buldu (@thm:wedge-det-top). Dual tarafta bir $T \colon V \to V$ doğrusal dönüşümü $\Lambda^n(V^*)$ üzerinde $\alpha \mapsto \alpha(T \cdot, \dots, T \cdot)$ ile etki eder ve bu, $\det T$ ile çarpmadır. @sec:dfm-pullback bu kuralı manifold dönüşümleri için kullanır.

::: check chk:dfm-alternating
1. $u = (1, 2)$ ve $v = (3, 1)$ için $(dx \wedge dy)(u, v)$ ve $(dy \wedge dx)(u, v)$ değerlerini hesaplayın. $u$'dan $v$'ye dönüş saat yönünün tersinde mi?
2. $\mathbb{R}^3$ üzerinde $\alpha = dx \wedge dy + 2 \, dy \wedge dz$ formunu $\mathbf{n} \cdot (u \times v)$ biçiminde yazın. Hangi $u$ vektörleri için $i_u \alpha = 0$ olur?
3. $\dim V = 4$ için $\Lambda^2(V^*)$ uzayının boyutu kaçtır? $\Lambda^5(V^*)$ uzayının boyutu kaçtır?
:::
