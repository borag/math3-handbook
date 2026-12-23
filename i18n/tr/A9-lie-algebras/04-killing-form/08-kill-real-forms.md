---
title: "Gerçek formlar"
source: content/A9-lie-algebras/04-killing-form/08-kill-real-forms.md
source_hash: "040dc89d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}$ üzerinde, verilen bir boyutta dejenere olmayan simetrik bir form uygun bir tabanda hep aynı görünür. $\mathbb{R}$ üzerinde formun bir imzası vardır ve Killing formu için bu, Lie cebirinin bir değişmezidir.

## İmza bir değişmezdir

::: proposition prop:kill-iso (İzomorfizmalar Killing formunu korur)
$\varphi \colon L \to L'$, bir $k$ cismi üzerindeki Lie cebirlerinin bir izomorfizması olsun. O zaman bütün $x, y \in L$ için $\kappa_{L'}(\varphi(x), \varphi(y)) = \kappa_L(x, y)$'dir. $k = \mathbb{R}$ ise $\kappa_L$ ve $\kappa_{L'}$'nün imzası aynıdır.
:::

::: proof
$z \in L'$ için $[\varphi(x), z] = \varphi([x, \varphi^{-1}(z)])$'dir. Demek ki $\operatorname{ad} \varphi(x) = \varphi \operatorname{ad} x\, \varphi^{-1}$ ve
$$ \operatorname{tr}(\operatorname{ad} \varphi(x) \operatorname{ad} \varphi(y)) = \operatorname{tr}(\varphi \operatorname{ad} x \operatorname{ad} y\, \varphi^{-1}) = \operatorname{tr}(\operatorname{ad} x \operatorname{ad} y) . $$
$k = \mathbb{R}$ olsun. $L$'nin, üzerinde $x \neq 0$ için $\kappa_L(x, x) > 0$ olan bir $U$ alt uzayı, aynı özelliği taşıyan bir $\varphi(U)$ alt uzayına gider ve $\varphi^{-1}$ ile geri döner. Aynısı $< 0$ ile de geçerlidir. Sylvester yasası (@thm:form-sylvester) gereğince imza, böyle alt uzayların en büyük boyutlarının çiftidir.
:::

::: lean prop:kill-iso
:::

İmzayı, A2'deki gibi (@def:form-signature), (pozitif karelerin sayısı, negatif karelerin sayısı) çifti olarak yazarız. $\mathfrak{sl}_2(\mathbb{R})$ için $h$, $e + f$ ve $e - f$ vektörleri $\kappa$'ya göre ortogonaldir ve değerleri $8$, $8$ ve $-8$'dir. $\mathfrak{so}_3$ için $\kappa(u, u) = -2|u|^2$'dir. Demek ki imzalar $(2, 1)$ ve $(0, 3)$'tür (@fig:kill-signature).

::: figure fig:kill-signature {fig=a9-kill-signature width=0.95}
$\kappa(x, x) = -1$ yüzeyleri. Solda (a): $u_1, u_2, u_3$ koordinatlı $\mathfrak{so}_3$'te bu, $2(u_1^2 + u_2^2 + u_3^2) = 1$, yani yarıçapı $1/\sqrt2$ olan bir küredir. Sağda (b): $\mathfrak{sl}_2(\mathbb{R})$'de $x = ph + q(e + f) + r(e - f)$ için bu, $8(r^2 - p^2 - q^2) = 1$, yani $r$ ekseni çevresinde iki kanatlı bir hiperboloittir.
:::

Bir $L$ gerçek Lie cebirinin [[complexification|karmaşıklaştırması]], parantezin karmaşık çift doğrusal genişlemesiyle birlikte, A2'deki $L_{\mathbb{C}}$ karmaşık vektör uzayıdır (@def:tp-complexification).

::: corollary cor:kill-real-forms (Karmaşıklaştırması aynı olan iki gerçek cebir) {lean="none: needs real forms and complexification of Lie algebras, which Mathlib does not have"}
$\mathfrak{sl}_2(\mathbb{R})$ ve $\mathfrak{so}_3$ gerçek Lie cebirleri izomorf değildir, ama karmaşıklaştırmalarının ikisi de $\mathfrak{sl}_2(\mathbb{C})$'ye izomorftur.
:::

::: proof
$(2, 1)$ ve $(0, 3)$ imzaları farklıdır, dolayısıyla @prop:kill-iso gereğince cebirler izomorf değildir. $\mathfrak{sl}_2(\mathbb{R})$'nin $e$, $h$, $f$ tabanı, karmaşıklaştırmasının, parantezleri $\mathfrak{sl}_2(\mathbb{C})$'ninkiler olan bir karmaşık tabanıdır. $\mathfrak{so}_3$ için izomorfizma sıradaki örnektedir.
:::

::: example ex:kill-same-complexification ($\mathfrak{so}_3$'ün karmaşıklaştırması)
$e_1, e_2, e_3$, $\mathfrak{so}_3$'ün $[e_1, e_2] = e_3$, $[e_2, e_3] = e_1$, $[e_3, e_1] = e_2$ olan tabanı olsun. Karmaşıklaştırmada $h' = 2ie_3$, $e' = e_1 + ie_2$ ve $f' = -e_1 + ie_2$ koyun. Bunlar bir karmaşık taban oluşturur ve
$$ \begin{aligned} [h', e'] &= 2i[e_3, e_1] - 2[e_3, e_2] = 2ie_2 + 2e_1 = 2e', \\ [h', f'] &= -2i[e_3, e_1] - 2[e_3, e_2] = -2ie_2 + 2e_1 = -2f', \\ [e', f'] &= i[e_1, e_2] - i[e_2, e_1] = 2ie_3 = h' . \end{aligned} $$
Demek ki $e \mapsto e'$, $h \mapsto h'$, $f \mapsto f'$, $\mathfrak{sl}_2(\mathbb{C})$'den bir izomorfizmadır. Killing formu bununla uyuşur: $\kappa(h', h') = (2i)^2 \cdot (-2) = 8$. $i$ çarpanı negatif bir kareyi pozitif bir kareye çevirir.
:::

## İmzayı hesaplama

A2'nin simetrik elemesi (@alg:form-inertia) imzayı yalnızca rasyonel aritmetikle bulur.

::: algorithm alg:kill-signature (Simetrik bir formun imzası)
Girdi: bir formun $x_1, \dots, x_d$ tabanındaki, $\mathbb{Q}$ üzerindeki simetrik matrisi. Çıktı: ortogonal bir tabanda pozitif, negatif ve sıfır olan köşegen elemanlarının sayıları.

1. $(x_p, x_p) \neq 0$ olan bir $x_p$ taban vektörü arayın. Yoksa $(x_i, x_j) \neq 0$ olan $i < j$ arayın, $x_i$'nin yerine $x_i + x_j$ koyun ve $p = i$ alın. Şimdi $(x_i, x_i)$, eski $(x_i, x_j)$'nin iki katıdır. Böyle bir çift yoksa form, kalan vektörler üzerinde $0$'dır. O zaman onları sıfır olarak sayın ve durun.
2. $(x_p, x_p)$'nin işaretini sayın.
3. Öteki her $x_i$'nin yerine, $x_p$'ye ortogonal olan $x_i - \frac{(x_i, x_p)}{(x_p, x_p)} x_p$'yi koyun ve $x_p$'yi atın. Kalan vektörlerle adım 1'e gidin.
:::

@thm:form-sylvester gereğince sayılar seçimlere bağlı değildir. Program yalnızca formun `a` matrisini tutar.

```go file=examples/A9/killing/killing.go region=signature
for len(a) > 0 {
    p := pivot(a) // the first p with a[p][p] != 0, or -1
    if p < 0 {
        i, j := entry(a) // the first i < j with a[i][j] != 0, or -1, -1
        if i < 0 {
            break // the form that is left is 0
        }
        addVector(a, i, j) // x_i becomes x_i + x_j, and a[i][i] becomes 2 a[i][j]
        p = i
    }
    if a[p][p].Sign() > 0 {
        plus++
    } else {
        minus++
    }
    a = split(a, p) // the form on the orthogonal space of x_p
}
return plus, minus, len(a)
```

Go paketi aşağıdaki tabloyu verir. Son satır, $\mathfrak{sl}_2(\mathbb{C})$ karmaşık cebirini, tabanı $e, h, f, ie, ih, if$ olan $6$ boyutlu bir gerçek cebir olarak alır.

| Gerçek Lie cebiri | boyut | $\kappa$'nın imzası |
| --- | --- | --- |
| $\mathfrak{so}_3$ | $3$ | $(0, 3)$ |
| $\mathfrak{sl}_2(\mathbb{R})$ | $3$ | $(2, 1)$ |
| $\mathfrak{so}_4$ | $6$ | $(0, 6)$ |
| $\mathfrak{sl}_3(\mathbb{R})$ | $8$ | $(5, 3)$ |
| $\mathfrak{so}_5$ | $10$ | $(0, 10)$ |
| $\mathbb{R}$ üzerinde $\mathfrak{sl}_2(\mathbb{C})$ | $6$ | $(3, 3)$ |

## Negatif tanımlı Killing formları

$n \ge 3$ için, $\mathbb{R}$ üzerindeki $\mathfrak{so}_n$ üzerinde $\kappa(x, x) = (n - 2)\operatorname{tr}(x^2) = -(n - 2)\sum_{i,j} x_{ij}^2$ formu negatif tanımlıdır. $L$, Killing formu negatif tanımlı olan herhangi bir gerçek Lie cebiri olsun. O zaman $L$ yarı basittir ya da $0$'dır ve $-\kappa$, $L$ üzerinde bir iç çarpımdır. @eq:kill-skew gereğince her $\operatorname{ad} x$, $-\kappa$ için ortonormal olan bir tabanda çarpık simetrik bir matristir. Demek ki $\operatorname{ad} x$, $\mathbb{C}$ üzerinde köşegenleştirilebilirdir ve özdeğerleri sanaldır (@cor:spec-real-normal-form). $x \neq 0$ için nilpotent değildir, çünkü $\operatorname{tr}((\operatorname{ad} x)^2) = \kappa(x, x) < 0$'dır. $\mathfrak{sl}_2(\mathbb{R})$'de $\operatorname{ad} e$ dönüşümü nilpotenttir.

$L_{\mathbb{C}} \cong M$ olduğunda $L$ gerçek Lie cebirine $M$ karmaşık Lie cebirinin bir gerçek formu denir. Demek ki $\mathfrak{sl}_2(\mathbb{C})$'nin $\mathfrak{sl}_2(\mathbb{R})$ ve $\mathfrak{so}_3$ gerçek formları vardır. Cartan bütün basit karmaşık Lie cebirlerinin gerçek formlarını sınıflandırdı. Bu kitap onun sınıflandırmasını kullanmaz. Bölüm 5'ten başlayarak $\mathbb{C}$ üzerinde çalışırız.

::: check chk:kill-real-forms
1. $\mathfrak{so}_3 \times \mathfrak{sl}_2(\mathbb{R})$ üzerinde $\kappa$'nın imzasını bulun.
2. $\mathbb{R}$ üzerinde $\mathfrak{sl}_2(\mathbb{C})$, $\mathfrak{so}_4$'e izomorf mudur? $\mathfrak{sl}_2(\mathbb{R}) \times \mathfrak{sl}_2(\mathbb{R})$'ye izomorf mudur?
3. $\mathfrak{b}_2$ gerçek cebirinin matrisi @ex:kill-b2 örneğindeki matristir. @alg:kill-signature hangi imzayı döndürür?
:::
