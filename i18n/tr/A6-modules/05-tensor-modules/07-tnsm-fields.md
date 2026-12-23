---
title: Cisimlerin tensör çarpımı
source: content/A6-modules/05-tensor-modules/07-tnsm-fields.md
source_hash: "6bf1eae4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Daha büyük bir cisim üzerinde kök eklemek

@ex:tnsm-gaussian-mod-p ve @prop:tnsm-cc aşağıdaki kalıbı paylaşır.

::: theorem thm:tnsm-fields (Eklenen kökle tensör çarpımları) {lean="none: the proof needs an isomorphism from the tensor product with a field made by adjoining a root to a quotient of a polynomial ring, a long construction that is not in Lean yet"}
$k \subseteq L$ cisimler, $f \in k[x]$ derecesi $n \geq 1$ olan monik bir polinom ve $K = k[x]/(f)$ olsun. $L[x]$ içinde $f = g_1^{e_1} \cdots g_r^{e_r}$ olsun; burada $g_i$ polinomları birbirinden farklı, monik ve indirgenemezdir.

1. $\bar x^j \otimes c \mapsto c\bar x^j$ ile verilen bir $K \otimes_k L \cong L[x]/(f)$ $k$-cebiri izomorfizması vardır.
2. $L[x]/(f) \cong L[x]/(g_1^{e_1}) \times \dots \times L[x]/(g_r^{e_r})$.
3. $K \otimes_k L$ içinde sıfırdan farklı bir nilpotent eleman ancak ve ancak bir $e_i \geq 2$ ise vardır. Bütün $e_i = 1$ ise $K \otimes_k L$, $L$ üzerinde dereceleri $\deg g_i$ olan $r$ tane $L[x]/(g_i)$ cisminin çarpımıdır.
:::

::: proof
1. @thm:tnsm-algebra teoreminin 3. maddesini $\bar x \mapsto \bar x$ dönüşümüne ve $L$'nin içerme dönüşümüne uygulamak, 1. maddedeki $h$ dönüşümünü verir. Bu dönüşüm $L$-doğrusaldır ve $K \otimes_k L$'nin $L$ üzerindeki $\bar x^j \otimes 1$, $j < n$, tabanını (@prop:quo-polys-mod-p, @thm:tnsm-free) $L[x]/(f)$'nin $\bar x^j$ tabanına götürür.

2. Birbirinden farklı monik indirgenemez polinomlar aralarında asaldır. Bu yüzden $(g_i^{e_i})$ idealleri ikişer ikişer aralarında asaldır (@def:rcrt-coprime) ve çarpımları $(f)$'dir. @thm:rcrt-crt teoremini uygulayın.

3. $e_i \geq 2$ ise $g_i$'nin sınıfı $L[x]/(g_i^{e_i})$ içinde sıfırdan farklı bir nilpotent elemandır. Bütün $e_i = 1$ ise $L[x]/(g_i)$ halkaları cisimdir (@prop:rquo-irreducible-maximal) ve cisimlerin çarpımında sıfırdan farklı nilpotent eleman yoktur.
:::

## Üç örnek

::: example ex:tnsm-sqrt2 ($\mathbb{Q}(\sqrt 2)$'nin iki kopyası)
$K = L = \mathbb{Q}(\sqrt 2)$ olsun. $L$ üzerinde $f = x^2 - 2 = (x - \sqrt 2)(x + \sqrt 2)$ olur. Teorem şunu verir:
$$ \mathbb{Q}(\sqrt 2) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt 2) \cong \mathbb{Q}(\sqrt 2) \times \mathbb{Q}(\sqrt 2), \qquad a \otimes b \mapsto (ab, \ \sigma(a)b) , $$
burada $\sigma(p + q\sqrt 2) = p - q\sqrt 2$.
:::

::: example ex:tnsm-cube-root ($\mathbb{Q}(\sqrt[3]{2})$'nin iki kopyası)
$\alpha = \sqrt[3]{2}$ ve $K = L = \mathbb{Q}(\alpha)$ olsun. $L$ üzerinde şu eşitlik geçerlidir:
$$ x^3 - 2 = (x - \alpha)(x^2 + \alpha x + \alpha^2) . $$
İkinci dereceden çarpan $L \subseteq \mathbb{R}$ üzerinde indirgenemezdir, çünkü kökleri $\alpha\omega$ ve $\alpha\omega^2$ gerçek değildir ($\omega = e^{2\pi i/3}$). Böylece şu izomorfizma vardır:
$$ \mathbb{Q}(\alpha) \otimes_{\mathbb{Q}} \mathbb{Q}(\alpha) \cong \mathbb{Q}(\alpha) \times \mathbb{Q}(\alpha)[x]/(x^2 + \alpha x + \alpha^2) . $$
İkinci çarpanın $\mathbb{Q}$ üzerindeki derecesi $6$'dır ve $x^3 - 2$ polinomunun $\alpha$ ile $\bar x$ köklerini içerir. Bu yüzden bu çarpan bir parçalanma cismidir: $\mathbb{Q}(\alpha, \alpha\omega)$.
:::

::: example ex:tnsm-inseparable (Nilpotent elemanlı bir tensör çarpımı)
$k = \mathbb{F}_p(t)$ ve $u^p = t$ olacak şekilde $K = k(u)$ olsun. $K$ üzerinde Frobenius dönüşümü (@prop:idom-frobenius-hom) şunu verir:
$$ x^p - t = x^p - u^p = (x - u)^p . $$
Demek ki $x^p - t$ polinomunun $k[x]$ içindeki, derecesi $0 < j < p$ olan monik bir çarpanı $(x - u)^j$ olur ve onun $x^{j-1}$ katsayısı $-ju$, $k$ içinde yer alır. $\mathbb{F}_p$ içinde $j \neq 0$ olduğundan $u \in k$ olur, yani $t = (a/b)^p$ olacak biçimde $a$ ve $b$ polinomları vardır. Ama $\deg(t\,b^p) = 1 + p\deg b$ ile $\deg a^p = p \deg a$ birbirinden farklıdır. Böylece $x^p - t$, $k$ üzerinde indirgenemezdir ve $K = k[x]/(x^p - t)$ cisminin derecesi $p$'dir.

Burada $r = 1$ ve $e_1 = p$ olduğundan $K \otimes_k K \cong K[x]/((x - u)^p)$ olur. Bu durumda $\varepsilon = u \otimes 1 - 1 \otimes u$ elemanı, $x - u$'nun sıfırdan farklı sınıfına gider ve şu eşitlik geçerlidir:
$$ \varepsilon^p = u^p \otimes 1 - 1 \otimes u^p = t \otimes 1 - 1 \otimes t = 0 , $$
çünkü $t \in k$ tensör işaretinin öbür yanına geçebilir. Dolayısıyla $K \otimes_k K$ cisimlerin çarpımı değildir. @fig:tnsm-inseparable, $\varepsilon$'nin kuvvetlerini gösterir.
:::

::: figure fig:tnsm-inseparable {fig=a6-tnsm-inseparable width=0.9}
$K = \mathbb{F}_p(t)(u)$, $u^p = t$ ve $p = 2, 3, 5$ için $K \otimes_k K$ içinde $\varepsilon = u \otimes 1 - 1 \otimes u$ elemanının kuvvetleri. Her ok, $\varepsilon$ ile çarpmadır. $1, \varepsilon, \dots, \varepsilon^{p-1}$ kuvvetleri, $K \otimes_k K \cong K[x]/((x - u)^p)$ cebirinin $K$ üzerindeki bir tabanıdır ve bir sonraki adım $0$'a ulaşır.
:::

## Çarpanları hesaplamak

Sayı cisimleri için $\mathbb{Q}$ üzerinde tek bir çarpanlara ayırma yeterlidir. $C(f)$ ve $C(g)$, $f$ ile $g$'nin eşlik matrisleri (@def:rcf-companion) olsun. Karakteristik polinomları $f$ ve $g$'dir (@thm:rcf-cyclic-companion).

::: lemma lem:tnsm-kronecker-sum ($K \otimes L$ için tek bir üreteç) {lean="none: the proof needs the root formula for a resultant and a choice that makes a polynomial squarefree, a long argument that is not in Lean yet"}
$f, g \in \mathbb{Q}[x]$ monik ve indirgenemez polinomlar olsun. Dereceleri $m$ ve $n$, karmaşık kökleri $\alpha_1, \dots, \alpha_m$ ve $\beta_1, \dots, \beta_n$ olsun. $K = \mathbb{Q}[x]/(f)$, $L = \mathbb{Q}[y]/(g)$ ve $s \in \mathbb{Q}$ olsun. $h$, $C(f) \otimes I_n + s\, I_m \otimes C(g)$ matrisinin karakteristik polinomu olsun:
$$ h(t) = \det\bigl(tI_{mn} - C(f) \otimes I_n - s\, I_m \otimes C(g)\bigr) = \prod_{i=1}^m \prod_{j=1}^n (t - \alpha_i - s\beta_j) . $$ {#eq:tnsm-kronecker-sum}
$h$'nin katlı kökü yoksa $t \mapsto \tau = \bar x \otimes 1 + s(1 \otimes \bar y)$ ile $\mathbb{Q}[t]/(h) \cong K \otimes_{\mathbb{Q}} L$ olur. Bu, sonlu sayıda $s$ dışında her $s$ için geçerlidir.
:::

::: proof
Matris rasyoneldir, bu yüzden $h \in \mathbb{Q}[t]$ olur. @prop:tp-kronecker-eigen önermesini $C(f)$ ve $s\,C(g)$ matrislerine uygularsak, katlılıklarıyla birlikte özdeğerlerinin @eq:tnsm-kronecker-sum içindeki gibi $\gamma_{ij} = \alpha_i + s\beta_j$ toplamları olduğunu buluruz.

$\theta : \mathbb{Q}[t] \to A = K \otimes_{\mathbb{Q}} L$ dönüşümü $t$'yi $\tau$'ya göndersin; $A$'nın boyutu $mn$'dir. $\dim A$ sonlu olduğundan, bir monik $p_0$ için $\ker \theta = (p_0)$ olur. @thm:tnsm-algebra teoreminin 3. maddesi, $K$ üzerinde $\alpha_i$'deki değerlendirmeyi ve $L$ üzerinde $\beta_j$'deki değerlendirmeyi, $\chi_{ij}(\tau) = \gamma_{ij}$ olan bir $\chi_{ij} : A \to \mathbb{C}$ dönüşümünde birleştirir. Böylece $h$'nin birbirinden farklı $mn$ kökü için $p_0(\gamma_{ij}) = \chi_{ij}(p_0(\tau)) = 0$ olur ve $h$, $p_0$'ı böler. Ama $\mathbb{Q}[t]/(p_0)$, $A$ içine gömülür, bu yüzden $\deg p_0 \leq mn$ olur. Dolayısıyla $p_0 = h$ ve $\theta$, $A$ üzerine örtendir.

$\mathbb{Q}$ üzerinde indirgenemez polinomların kökleri birbirinden farklıdır, çünkü bu polinomlar türevleriyle aralarında asaldır. Bu yüzden $(i, j) \neq (k, l)$ için $\gamma_{ij} = \gamma_{kl}$ olması $j \neq l$ ve $s = (\alpha_k - \alpha_i)/(\beta_j - \beta_l)$ olmasını gerektirir. Bu, yalnızca sonlu sayıda $s$ değerini dışarıda bırakır.
:::

Böylece, $h$'nin monik indirgenemez çarpanları $h_i$ için $K \otimes_{\mathbb{Q}} L \cong \prod_i \mathbb{Q}[t]/(h_i)$ olur (@thm:rcrt-crt). $f, g \in \mathbb{Z}[x]$ ve $s \in \mathbb{Z}$ iken $h \in \mathbb{Z}[t]$ olur. @prop:pring-irreducible-over-fraction-field biçimindeki Gauss lemması (@thm:pring-gauss-lemma) gereğince $h$'nin $\mathbb{Q}[t]$ içindeki monik çarpanlarının katsayıları tam sayıdır. Böylece her $h_i$'yi yaklaşık köklerden bulabilir ve kesin olarak kontrol edebiliriz.

::: algorithm alg:tnsm-fields (Sayı cisimlerinin tensör çarpımının çarpanları) {lean="none: the proof that the method is correct rests on the tensor product of fields and the generator lemma of this chapter, which are not in Lean yet"}
Girdi: dereceleri $m$ ve $n$ olan monik indirgenemez $f, g \in \mathbb{Z}[x]$. Çıktı: $h$'nin monik indirgenemez çarpanları $h_1, \dots, h_r$; burada $\mathbb{Q}[x]/(f) \otimes_{\mathbb{Q}} \mathbb{Q}[y]/(g) \cong \prod_i \mathbb{Q}[t]/(h_i)$.

1. $s = 1, 2, 3, \dots$ için
2. | $C(f) \otimes I_n + s\, I_m \otimes C(g)$ matrisinin karakteristik polinomu $h$'yi kesin olarak hesaplayın
3. | $\gcd(h, h') = 1$ olunca durun
4. $h$'nin $mn$ karmaşık kökünün yaklaşık değerlerini hesaplayın
5. $d = 1, 2, \dots, mn$ için ve henüz kullanılmamış $d$ kökten oluşan her $S$ kümesi için
6. | $\prod_{\gamma \in S}(t - \gamma)$ polinomunun katsayılarını tam sayıya yuvarlayın; bu $q$'yu verir
7. | $q$, $\mathbb{Z}[t]$ içinde $h$'yi kalansız bölüyorsa $q$'yu çıktı olarak verin, $S$ içindeki kökleri kullanılmış diye işaretleyin ve $h$ yerine $h/q$ alın
8. $h = 1$ olunca durun
:::

Her $q$ indirgenemezdir, çünkü has bir çarpan daha küçük bir kümeden gelirdi ve o daha önce bulunurdu. Yanlış bir $q$, 7. adımdaki kalansız bölmede başarısız olur, bu yüzden hiçbir zaman çıktı olmaz. `examples/A6/tensor` içindeki `FieldFactors(f, g []int64)` fonksiyonu bu adımları izler. 2. adımdaki matrisi `examples/A2/tensor` içindeki Kronecker çarpımıyla kurar ve karakteristik polinomunu kesin olarak hesaplar:

```go file=examples/A6/tensor/tensor.go region=norm
X, Y := companion(f), companion(g)
A := a2.Kron(X, identity(len(g)-1))
B := a2.Kron(identity(len(f)-1), Y)
n := len(A)
m := make([][]*big.Rat, n)
for i := range m {
    m[i] = make([]*big.Rat, n)
    for j := range m[i] {
        m[i][j] = new(big.Rat).SetInt64(int64(A[i][j]) + s*int64(B[i][j]))
    }
}
return charPoly(m)
```

::: example ex:tnsm-field-factors (Algoritma iki örnekte)
$f = g = x^2 - 2$ için $s = 1$, çift katlı $0$ köküne sahip $h = t^2(t^2 - 8)$ verir. $s = 2$ kaydırması şunu verir:
$$ h = t^4 - 20t^2 + 36 = (t^2 - 2)(t^2 - 18) , $$
yani @ex:tnsm-sqrt2 örneğindeki gibi derecesi $2$ olan iki cisim elde edilir.

$f = g = x^3 - 2$ için $s = 1$ yine başarısız olur, çünkü $\alpha_i + \alpha_j = \alpha_j + \alpha_i$. $s = 2$ ile şu bulunur:
$$ h = t^9 - 54t^6 + 108t^3 - 5832 = (t^3 - 54)(t^6 + 108) . $$
@fig:tnsm-fields kökleri gösterir: $t^3 - 54$ çarpanı $\mathbb{Q}(\alpha)$'yı, $t^6 + 108$ çarpanı ise @ex:tnsm-cube-root içindeki derecesi $6$ olan cismi verir.
:::

::: figure fig:tnsm-fields {fig=a6-tnsm-fields width=0.9}
(a) $x^3 - 2$ polinomunun $\alpha_1 = \sqrt[3]{2}$, $\alpha_2$ ve $\alpha_3$ kökleri. (b) $s = 2$ için $h$'nin $\alpha_i + 2\alpha_j$ biçimindeki dokuz kökü. Dış çember üzerindeki üç $3\alpha_i$ sayısı, $\mathbb{Q}(\sqrt[3]{2})$ çarpanı olan $t^3 - 54$'ün kökleridir. İç çember üzerindeki $i \neq j$ olan altı sayı, derecesi $6$ olan çarpan $t^6 + 108$'in kökleridir.
:::

::: check chk:tnsm-fields
1. @thm:tnsm-fields ile $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{R}$ cebirini betimleyin.
2. $\mathbb{Q}(\sqrt 2) \otimes_{\mathbb{Q}} \mathbb{Q}(\sqrt 3)$ cebirinde $0$ ve $1$ dışında neden idempotent eleman yoktur?
3. $f = g$ polinomunun derecesi $m \geq 2$ olsun. $s = -1$ kaydırması neden hiçbir zaman kökleri birbirinden farklı bir $h$ polinomu vermez?
:::
