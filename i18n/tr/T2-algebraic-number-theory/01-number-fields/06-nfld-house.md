---
title: "Büyüklüğü sınırlı tam sayılar"
source: content/T2-algebraic-number-theory/01-number-fields/06-nfld-house.md
source_hash: "bec80752"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir rasyonel tam sayının bir büyüklüğü, yani mutlak değeri vardır ve büyüklüğü en çok $B$ olan yalnızca sonlu sayıda tam sayı vardır. Bir sayı cisminin tam sayıları için bir tek mutlak değer yetmez, çünkü $\sqrt 2 - 1$'in istediğimiz kadar küçük kuvvetleri vardır. Bir tam sayıyı bütün eşlenikleriyle ölçeriz.

::: definition def:nfld-house (Ev)
$\alpha$, bir sayı cisminin bir elemanı, $\mathbb{C}$ içindeki eşlenikleri de $\alpha_1, \dots, \alpha_d$ olsun. $\alpha$ **cebirsel tam sayının evi** (house of an algebraic integer) ve herhangi bir cebirsel sayının evi şudur:
$$ \operatorname{house}(\alpha) = \max_{1 \leq i \leq d} \lvert \alpha_i \rvert . $$ {#eq:nfld-house}
:::

::: lean def:nfld-house
:::

Birçok kitap evi, $\alpha$ harfinin üzerinde küçük bir çatı olarak çizer ve ad buradan gelir. $\alpha$, derecesi $n$ olan bir $K$ sayı cisminde bulunuyorsa @prop:nfld-embeddings şunu gösterir:
$$ \operatorname{house}(\alpha) = \max_{1 \leq i \leq n} \lvert \sigma_i(\alpha) \rvert . $$ {#eq:nfld-house-embeddings}
Sağ taraf $K$'ye bağlı gibi görünür, ama sol taraf bağlı değildir. Örneğin $\operatorname{house}(\sqrt 2 - 1) = 1 + \sqrt 2$ eşitliği $\mathbb{Q}(\sqrt 2)$'de de $\mathbb{Q}(\sqrt 2, \sqrt 3)$'te de geçerlidir.

::: proposition prop:nfld-house (Ev için kurallar)
$\alpha$ ve $\beta$ bir $K$ sayı cisminin elemanları olsun.

1. $\operatorname{house}(\alpha + \beta) \leq \operatorname{house}(\alpha) + \operatorname{house}(\beta)$ ve $\operatorname{house}(\alpha\beta) \leq \operatorname{house}(\alpha)\operatorname{house}(\beta)$.
2. $k \geq 1$ için $\operatorname{house}(\alpha^k) = \operatorname{house}(\alpha)^k$.
3. $\alpha$ sıfırdan farklı bir cebirsel tam sayı ise $\operatorname{house}(\alpha) \geq 1$ olur.
:::

::: proof
Madde 1 ve 2 her $\lvert \sigma_i(\cdot) \rvert$ için geçerlidir ve @eq:nfld-house-embeddings eşitliğinde maksimumu alırız. 3. madde için, $\alpha$'nın eşleniklerinin çarpımı $\pm m_\alpha(0)$'dır. Bu, @prop:nfld-minimal-polynomial gereğince bir rasyonel tam sayıdır ve $0$ değildir, çünkü $m_\alpha$ indirgenemezdir ve $\alpha \neq 0$'dır. Demek ki çarpımın mutlak değeri en az $1$'dir ve çarpanlarından birininki de öyledir.
:::

::: lean prop:nfld-house
:::

## Sonlu sayıda tam sayı

::: theorem thm:nfld-bounded (Eşlenikleri sınırlı tam sayılar) {lean="none: this library has the statement only for the integers of one number field, not for all algebraic integers of bounded degree"}
$n \geq 1$ bir tam sayı ve $B \geq 0$ bir gerçek sayı olsun. Derecesi en çok $n$ olan ve bütün eşleniklerinin mutlak değeri en çok $B$ olan cebirsel tam sayıların sayısı sonludur.
:::

::: proof
$\alpha$, derecesi $d \leq n$ ve eşlenikleri $\alpha_1, \dots, \alpha_d$ olan böyle bir tam sayı olsun. Minimal polinomu şudur:
$$ m_\alpha(x) = \prod_{i=1}^{d} (x - \alpha_i) = x^d + a_1x^{d-1} + \dots + a_d , $$
burada $(-1)^ka_k$, $\alpha_i$'lerden indisleri birbirinden farklı $k$ tanesinin bütün çarpımlarının toplamıdır. Böyle $\binom{d}{k}$ çarpım vardır ve her birinin mutlak değeri en çok $B^k$'dir, dolayısıyla şu geçerlidir:
$$ \lvert a_k \rvert \leq \binom{d}{k}B^k \qquad (1 \leq k \leq d) . $$ {#eq:nfld-coefficient-bound}
$a_k$'ler @prop:nfld-minimal-polynomial gereğince rasyonel tam sayılardır. Demek ki her $a_k$ için sonlu sayıda seçenek ve derecesi en çok $n$ olan sonlu sayıda $m_\alpha$ polinomu vardır. Her birinin en çok $n$ kökü vardır.
:::

Bütün varsayımlar gereklidir. $\sqrt[k]{2}$ sayılarının hepsinin evi en çok $2$'dir, ama dereceleri büyür. Sınır da bütün eşlenikler için geçerli olmalıdır: $\sqrt 2 - 1$'in kuvvetleri, $(0, 1)$ aralığında, derecesi $2$ olan sonsuz sayıda tam sayıdır. $\alpha$ sayısı bir tam sayı da olmalıdır, çünkü $0$ ile $1$ arasında sonsuz sayıda rasyonel sayı vardır.

Bir polinomun köklerinin bir diskin içinde olup olmadığına karar verebilirsek ispat bir algoritmadır. Köklerin yuvarlama hatalarıyla hesaplanması, bir kök çemberin üzerindeyken başarısız olur. Bir sonraki test yalnızca rasyonel sayılar kullanır.

::: proposition prop:nfld-disc-test (Bir disk için kesin bir test) {lean="none: the proof counts exactly the roots in a disc of the polynomial whose roots are the products of pairs of roots, and Mathlib has no resultants of this kind and no counting of roots in the manner of Sturm"}
$f \in \mathbb{Q}[x]$ monik, karmaşık kökleri, tekrarlarıyla birlikte, $\alpha_1, \dots, \alpha_d$ ve $B \geq 0$ olsun. Şunu koyun:
$$ P(y) = \prod_{i=1}^{d}\prod_{j=1}^{d} (y - \alpha_i\alpha_j) . $$ {#eq:nfld-products}
Bütün $\alpha_i$'ler ancak ve ancak $P(y + B^2)$'nin bütün katsayıları en az $0$ ise $\lvert \alpha_i \rvert \leq B$'yi sağlar.
:::

::: proof
$f$'nin kökleri karmaşık eşlenik alma altında kapalıdır, dolayısıyla $P$'nin kökleri de öyledir ve $P$'nin katsayıları gerçektir. $h$, $\lvert \alpha_i \rvert$'lerin maksimumu olsun. $P$'nin bütün köklerinin mutlak değeri en çok $h^2$'dir. $\lvert \alpha_i \rvert = h$ ise $\overline{\alpha_i}$ de $f$'nin bir köküdür, dolayısıyla $h^2 = \alpha_i\overline{\alpha_i}$, $P$'nin bir köküdür.

$h \leq B$ olsun. $P$'nin gerçek bir $\rho$ kökü $P(y + B^2)$'nin $y + (B^2 - \rho)$ çarpanını verir. Bir $\rho, \overline{\rho}$ çifti şu çarpanı verir:
$$ y^2 + 2(B^2 - \operatorname{Re}\rho)y + \lvert B^2 - \rho \rvert^2 . $$
$\lvert \rho \rvert \leq B^2$ olduğundan bütün bu katsayılar en az $0$'dır, çarpımın katsayıları da öyledir.

$h > B$ olsun. O zaman $h^2 - B^2$, $P(y + B^2)$'nin pozitif bir köküdür. Bu polinom moniktir ve katsayıları en az $0$ olan monik bir polinomun pozitif sayılardaki değerleri pozitiftir. Demek ki katsayılardan en az biri negatiftir.
:::

$P$'nin katsayıları $f$'ninkilerden, kökler kullanılmadan elde edilir. $s_k = \sum_i \alpha_i^k$ ise $d^2$ tane $\alpha_i\alpha_j$ çarpımının $k$-inci kuvvet toplamı $s_k^2$'dir. [[newton-identities|Newton özdeşlikleri]] (A5, @prop:splf-newton-identities) $f$'nin katsayılarından $s_k$'lere, $s_k^2$ sayılarından da geri, $P$'nin katsayılarına götürür.

::: algorithm alg:nfld-bounded (Derecesi en çok $n$ ve evi en çok $B$ olan bütün tam sayılar) {lean="none: the algorithm keeps a polynomial by the exact test for a disc, whose proof needs a count of roots that Mathlib does not have"}
Girdi: $n \geq 1$ ve bir $B \geq 0$ rasyonel sayısı.

1. $d = 1, \dots, n$ için, $\mathbb{Z}[x]$ içinde, her $k$ için $\lvert a_k \rvert \leq \binom{d}{k}B^k$ olan bütün monik $f = x^d + a_1x^{d-1} + \dots + a_d$ polinomlarını listeleyin
2. bütün kökleri $\lvert \alpha_i \rvert \leq B$'yi sağlıyorsa $f$'yi tutun; bunun için @prop:nfld-disc-test testini kullanın
3. tutulan, derecesi daha küçük iki polinomun çarpımı olan her $f$'yi çıkarın
4. kalan polinomların köklerini döndürün
:::

3\. adım indirgenemez polinomları bırakır. $f \in \mathbb{Z}[x]$ monik ve $\mathbb{Q}$ üzerinde indirgenebilir ise, Gauss lemması gereğince $\mathbb{Z}[x]$ içindeki, derecesi daha küçük monik polinomların bir çarpımıdır (A4, @thm:pring-gauss-lemma). Onların kökleri $f$'nin kökleridir, dolayısıyla 2. adım onları tutmuştur. Program 2. adımı şöyle yapar.

```go file=examples/T2/nfld/nfld.go region=indisc
// InDisc reports whether all complex roots of the monic polynomial f lie in
// the disc |z| <= b, for a rational b >= 0. The test is exact.
func InDisc(f Poly, b *big.Rat) bool {
    n := len(f) - 1
    s := powerSums(f, n*n)
    for _, v := range s {
        v.Mul(v, v) // the power sums of the n^2 products of two roots
    }
    p := fromPowerSums(s)
    for _, c := range p.shift(new(big.Rat).Mul(b, b)) {
        if c.Sign() < 0 {
            return false
        }
    }
    return true
}
```

::: example ex:nfld-degree-two (Derece 2 ve ev en çok 2)
$d = 2$ ve $B = 2$ için sınırlar $\lvert a_1 \rvert \leq 4$ ve $\lvert a_2 \rvert \leq 4$'tür, dolayısıyla test edilecek $81$ polinom vardır. Algoritma, $52$ kökü olan $26$ indirgenemez polinom bırakır. $x^2 - 2$, $x^2 - 3$ ve $x^2 \pm x - 1$ polinomlarının dördünün de kökleri gerçektir; bunlar toplam $8$ köktür. Öteki $44$ sayı gerçek değildir ve @fig:nfld-house içindeki deseni oluşturur. $1$. derecede beş tam sayı vardır: $0, \pm 1, \pm 2$.
:::

::: figure fig:nfld-house {fig=t2-nfld-house width=0.75}
Derecesi $2$ olan ve bütün eşlenikleri yarıçapı $2$ olan kapalı diskin içinde bulunan $52$ cebirsel tam sayı. Birim çember üzerindeki, içi boş çizilmiş altı sayı birim köklerdir.
:::

## En küçük büyüklük

$B = 1$ ile $d = 2$ için sınırlar $\lvert a_1 \rvert \leq 2$ ve $\lvert a_2 \rvert \leq 1$'dir. $15$ polinomdan üçü kalır: $x^2 + 1$, $x^2 + x + 1$ ve $x^2 - x + 1$. Bunların kökleri, mertebeleri $4$, $3$ ve $6$ olan birim köklerdir. Derecesi $2$ olan başka hiçbir tam sayının evi $1$ değildir. Kronecker bunun her derecede kural olduğunu ispatladı [@kronecker1857]. Buna **eşlenikler üzerine Kronecker teoremi** (Kronecker's theorem on conjugates) deriz.

::: theorem thm:nfld-kronecker (Kronecker)
$\alpha \neq 0$, bütün eşleniklerinin mutlak değeri en çok $1$ olan bir cebirsel tam sayı olsun. O zaman $\alpha$ bir birim köktür.
:::

::: proof
$K = \mathbb{Q}(\alpha)$ olsun; derecesi $n$ olsun. $\alpha, \alpha^2, \alpha^3, \dots$ kuvvetleri $K$'nin tam sayılarıdır, dolayısıyla dereceleri en çok $n$'dir. @prop:nfld-house gereğince $\operatorname{house}(\alpha^k) = \operatorname{house}(\alpha)^k \leq 1$ olur. $B = 1$ ile @thm:nfld-bounded gereğince böyle tam sayıların sayısı sonludur. Demek ki iki kuvvet eşittir, diyelim ki $k < l$ için $\alpha^k = \alpha^l$ olur. $\alpha \neq 0$ olduğundan $\alpha^{l-k} = 1$ elde ederiz.
:::

::: lean thm:nfld-kronecker
:::

İspat evin iki özelliğini de kullanır: $\alpha$'nın bir kuvvetinin büyüklüğü, $\alpha$'nın büyüklüğünün aynı kuvvetidir ve küçük olan az sayıda tam sayı vardır. Tersine, bir birim kökün evi $1$'dir, çünkü her eşleniği yine bir birim köktür. Demek ki evi $1$ olan tam sayılar birim köklerdir ve sıfırdan farklı öteki her tam sayının evi $1$'den büyüktür. Ev $1$'e ne kadar yakın olabilir? @exr:nfld-smallest-house bu soruyu izler.

::: pitfall pit:nfld-kronecker (Tek bir eşlenik yetmez)
Varsayım, bir cebirsel tam sayının bütün eşleniklerini ister.

1. $(3 + 4i)/5$ sayısının ve eşleniğinin mutlak değeri $1$'dir. Ama minimal polinom $x^2 - \tfrac65x + 1$'dir, dolayısıyla sayı bir tam sayı değildir ve bir birim kök değildir.
2. $x^4 - 2x^3 + x^2 - 2x + 1$ polinomu indirgenemezdir ve birim çember üzerinde iki kökü vardır. Bunlar mutlak değeri $1$ olan tam sayılardır, ama birim kök değildirler, çünkü üçüncü bir eşlenik gerçektir ve yaklaşık $1.883$'tür.
:::

İkinci örneği kontrol etmek için $x^2$'ye bölün ve $y = x + 1/x$ koyun. Denklem $y^2 - 2y - 1 = 0$ olur, dolayısıyla $y = 1 \pm \sqrt 2$ olur. $-2$ ile $2$ arasında bulunan $y = 1 - \sqrt 2$ için iki $x$ çözümü birim çember üzerindedir. $y = 1 + \sqrt 2 > 2$ için çözümler gerçektir ve biri $1$'den büyüktür. $\pm 1$ sayıları kök değildir, dolayısıyla $\mathbb{Q}$ üzerinde doğrusal bir çarpan yoktur. İkinci dereceden bir çarpanın kökleri ya karmaşık çift ya da iki gerçek sayıdır, ama $1 - \sqrt 2$ ve $1 + \sqrt 2$ toplamları rasyonel değildir.

::: check chk:nfld-house
1. $(1 + \sqrt 5)/2$'nin evi nedir ve tersinin evi nedir?
2. @alg:nfld-bounded algoritması $n = 1$ ve $B = 3/2$ için hangi polinomları listeler ve hangi sayıları döndürür?
3. $\alpha = (1 + \sqrt{-15})/4$ sayısının ve eşleniğinin mutlak değeri $1$'dir. $\alpha$ bir birim kök müdür?
:::
