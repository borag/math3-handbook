---
title: Day evrişimi
source: content/F14-monoidal-categories/08-coends-day-convolution/07-cody-day.md
source_hash: "4d43ff23"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki sayı dizisinin, terimi $\sum_{i + j = n} a_i b_j$ olan bir Cauchy çarpımı vardır. İki küme dizisinin de vardır. Şöyle tanımlayın:
$$ (F * G)_n = \coprod_{i + j = n} F_i \times G_j . $$ {#eq:cody-cauchy-product}
Bütün $F_i$ ve $G_j$'ler tek elemanlıysa $(F * G)_n$'nin elemanları, $i + j = n$ olan $n + 1$ tane $(i, j)$ ikilisidir. Sayılarla $(1, 1, 1, \ldots) * (1, 1, 1, \ldots) = (1, 2, 3, \ldots)$ olur. Yalnızca $\mathbb{N}$'nin toplamasını kullandık. Onun yerini bir monoidal kategori alabilir mi?

## Tanım

::: definition def:cody-day (Day evrişimi)
$\mathcal{A}$ küçük bir monoidal kategori, $F, G \colon \mathcal{A} \to \mathsf{Set}$ de funktörler olsun. Bunların **Day evrişimi** (Day convolution) şu funktördür:
$$ (F * G)(c) = \int^{a, b} \mathcal{A}(a \otimes b, c) \times F(a) \times G(b) . $$ {#eq:cody-day}
Birim, $J = \mathcal{A}(I, -)$ funktörüdür.
:::

$(F * G)(c)$'nin bir elemanı, $x \in F(a)$, $y \in G(b)$ ve bir $h \colon a \otimes b \to c$ morfizması ile bir $[h; x, y]$ sınıfıdır (@fig:cody-day). $i + j = n$ eşitliğinin yerini bir dönüşüm alır. $x * y = [1_{a \otimes b}; x, y] \in (F * G)(a \otimes b)$ yazarız. O zaman $[h; x, y] = h (x * y)$ olur, dolayısıyla $x * y$ elemanları $F * G$'yi üretir. Koucun yapıştırma kuralı şu olur:
$$ (f x) * (g y) = (f \otimes g)(x * y) . $$ {#eq:cody-day-rule}

::: figure fig:cody-day {fig=f14-cody-day width=0.9}
Sonlu kümeler ve birebir örten fonksiyonlar için bir Day evrişiminin bir elemanı. $x$ ve $y$ ağaçlarının etiketleri $a = \{1, 2, 3\}$ ve $b = \{1, 2\}$'dir. Ayrık birleşimden $c = \{p, q, r, s, t\}$'ye giden birebir örten $h$ fonksiyonu yeni etiketler verir.
:::

::: lemma lem:cody-day-maps (Bir Day evrişiminden çıkan dönüşümler)
$H \colon \mathcal{A} \to \mathsf{Set}$ bir funktör olsun. $\psi(x, y) = t(x * y)$ kuralı, $t \colon F * G \to H$ doğal dönüşümlerinden şu dönüşüm ailelerine birebir örten bir fonksiyondur:
$$ \psi_{a, b} \colon F(a) \times G(b) \to H(a \otimes b) , \quad \text{şunlara göre doğal: } a \text{ ve } b . $$ {#eq:cody-day-maps}
:::

::: proof
@eq:cody-day-rule gereğince $\psi$ doğaldır. $t$'yi belirler, çünkü $t(h (x * y)) = h \, \psi(x, y)$ olur. Tersine, $\psi$ verilmiş olsun ve $t$'yi bu formülle tanımlayın. Yapıştırmaya saygı gösterir: $h (f \otimes g) \psi(x, y) = h \, \psi(f x, g y)$. $c$'ye göre doğaldır, çünkü $k$, $h (x * y)$'yi $(k h)(x * y)$'ye gönderir.
:::

## Monoidal yapı

::: theorem thm:cody-day (Day)
$\mathcal{A}$ küçük bir monoidal kategori olsun.

1. $[\mathcal{A}, \mathsf{Set}]$ kategorisi, $*$ çarpımı ve $J$ birimiyle monoidaldir. Yapısı şu formüllerle belirlenir:
$$ \alpha((x * y) * z) = \alpha^{-1}_{a, b, c} (x * (y * z)) , \quad \lambda(1_I * x) = \lambda_a^{-1} x , \quad \rho(x * 1_I) = \rho_a^{-1} x $$ {#eq:cody-day-structure}
burada $x \in F(a)$, $y \in G(b)$ ve $z \in H(c)$'dir.
2. Her iki yandan kapalıdır. $[G, H](a) = \operatorname{Nat}(G, H(a \otimes -))$ ile $\operatorname{Nat}(F * G, H) \cong \operatorname{Nat}(F, [G, H])$ olur ve $F * -$ funktörünün, $b$'nin bir funktörü olan $H \mapsto \operatorname{Nat}(F, H(- \otimes b))$ sağ eşleniği vardır.
3. $\mathcal{A}$ örgülü ise $[\mathcal{A}, \mathsf{Set}]$, $\sigma(x * y) = \sigma_{b, a}(y * x)$ ile örgülüdür. $\mathcal{A}$ simetrik ise $[\mathcal{A}, \mathsf{Set}]$ de simetriktir.
4. $\mathsf{y} \colon \mathcal{A}^{\mathrm{op}} \to [\mathcal{A}, \mathsf{Set}]$, $a \mapsto \mathcal{A}(a, -)$ funktörü bir monoidal funktördür. $\mathcal{A}(a, -) * \mathcal{A}(b, -) \to \mathcal{A}(a \otimes b, -)$ yapı dönüşümü $u * v$'yi $u \otimes v$'ye gönderir.
:::

::: proof
*Birleştirici.* @lem:cody-day-maps lemmasını iki kez kullanın. Her $z \in H(c)$ için, $(F * G) * H$'den $K$'ye bir dönüşüm bir $F * G \to K(- \otimes c)$ dönüşümü verir. Demek ki $(F * G) * H \to K$ dönüşümleri, $F(a) \times G(b) \times H(c) \to K((a \otimes b) \otimes c)$ doğal aileleridir. Aynı biçimde $F * (G * H) \to K$ dönüşümleri, değerleri $K(a \otimes (b \otimes c))$ içinde olan doğal ailelerdir. Birebir örten $K(\alpha_{a, b, c}^{-1})$ fonksiyonu, $K$'ye göre doğal olarak, ikisini birbirine bağlar. Yoneda lemması gereğince (@cor:yon-iso) iki funktör izomorftur. $K = F * (G * H)$ için birim dönüşüm $x * (y * z)$ ailesine, dolayısıyla $\alpha^{-1}_{a, b, c}(x * (y * z))$'ye karşılık gelir. Bu, birinci formüldür.

*Birim dönüşümleri.* $a$ ve $b$'ye göre doğal bir $\mathcal{A}(I, a) \times F(b) \to K(a \otimes b)$ ailesi, $a$ değişkeninde Yoneda lemması gereğince, doğal bir $F(b) \to K(I \otimes b)$ ailesiyle, yani $1_I$'daki değeriyle aynı şeydir. $\lambda_b$ ile bu, bir $F \to K$ dönüşümüdür. Demek ki $J * F \cong F$ olur ve $K = F$ için birim dönüşüm $1_I * x \mapsto \lambda_b^{-1} x$ verir. $\rho$ dönüşümü aynı biçimde bulunur. Formüller $\alpha$, $\lambda$ ve $\rho$'nun $F$, $G$ ve $H$'ye göre doğal olduğunu gösterir, çünkü bir $t * t'$ dönüşümü $x * y$'yi $t(x) * t'(y)$'ye gönderir.

*Beşgen ve üçgen.* Doğal dönüşümler morfizmaların etkisiyle değişmelidir, dolayısıyla ikisini de üreteçler üzerinde kontrol edebiliriz. $((F * G) * H) * L$'nin her elemanı bir $h$ morfizması için $h (((x * y) * z) * w)$'dir. Beşgenin iki yolu $((x * y) * z) * w$'yi $k (x * (y * (z * w)))$'ye gönderir. Burada $k$, ters birleştiricilerin, $a \otimes (b \otimes (c \otimes d))$'den $((a \otimes b) \otimes c) \otimes d$'ye giden iki bileşkesinden biridir. $\alpha * 1$ adımı için bu, $\alpha^{-1}(u) * w = (\alpha^{-1} \otimes 1)(u * w)$ biçimindeki @eq:cody-day-rule kuralını kullanır. $\mathcal{A}$'nın beşgeni gereğince iki bileşke eşittir.

Üçgen için $u \in J(a')$ olsun. O zaman $x * u = (1 \otimes u)(x * 1_I)$ olur, dolayısıyla $(x * 1_I) * y$ elemanları $(F * J) * G$'yi üretir. $\rho * 1$ dönüşümü böyle bir elemanı $(\rho_a^{-1} \otimes 1)(x * y)$'ye gönderir. $\alpha$ ve ardından $1 * \lambda$ dönüşümü $\alpha^{-1}_{a, I, b} (1 \otimes \lambda_b^{-1})(x * y)$ verir. $\mathcal{A}$'nın üçgeni gereğince ikisi eşittir.

*Kapalılık.* @eq:cody-day-maps içindeki gibi bir aile, $x \in F(a)$ için, $a$'ya göre doğal olan $\psi(x, -) \colon G \to H(a \otimes -)$ dönüşümünü verir. Bu, bir $F \to [G, H]$ dönüşümüdür ve böyle her dönüşüm bir aileden gelir. Öbür yan için $x$ yerine $y$'yi sabit tutun.

*Örgü.* $(x, y) \mapsto \sigma_{b, a}(y * x) \in (G * F)(a \otimes b)$ ailesi doğaldır, dolayısıyla $\sigma \colon F * G \to G * F$'yi tanımlar. Tersi $y * x$'i $\sigma_{b, a}^{-1}(x * y)$'ye gönderir. @eq:mcc-hexagon altıgeni için $(x * y) * z$ alın. İki taraf şunlardır:
$$ \alpha^{-1}_{a, b, c} \, \sigma_{b \otimes c, a} \, \alpha^{-1}_{b, c, a} (y * (z * x)) \quad \text{ve} \quad (\sigma_{b, a} \otimes 1) \, \alpha^{-1}_{b, a, c} \, (1 \otimes \sigma_{c, a}) (y * (z * x)) . $$
Bunlar, $b, c, a$ nesneleri için @def:mcc-braided içindeki öbür altıgen gereğince eşittir. Demek ki $*$ için her altıgen, $\mathcal{A}$ içindeki öbüründen çıkar. Simetrik durumda $\sigma \sigma (x * y) = \sigma_{b, a} \sigma_{a, b} (x * y) = x * y$ olur.

*Yoneda.* İki değişkende Yoneda lemması gereğince $\mathcal{A}(a, a') \times \mathcal{A}(b, b') \to K(a' \otimes b')$ doğal aileleri, $K(a \otimes b)$'nin elemanları, yani $\mathcal{A}(a \otimes b, -) \to K$ dönüşümleridir. Demek ki $u * v \mapsto u \otimes v$ dönüşümü bir izomorfizmadır. $J$ birimi $\mathsf{y}(I)$'dır. $\mathcal{A}^{\mathrm{op}}$ içinde birleştirici, $\mathcal{A}$'nın $\alpha^{-1}$ morfizmasıdır. @eq:mnct-lax-assoc karesinin her iki yolu da $(1_a * 1_b) * 1_c$'yi $\alpha^{-1}_{a, b, c}$'ye gönderir. Birim karelerinin her iki yolu da üreteçleri $\lambda^{-1}_a$ ve $\rho^{-1}_a$'ya gönderir.
:::

## Evrişim için monoidler

::: theorem thm:cody-day-monoids (Monoidler gevşek monoidal funktörlerdir)
$\mathcal{A}$ küçük bir monoidal kategori olsun. $([\mathcal{A}, \mathsf{Set}], *, J)$ içindeki monoidlerin kategorisi, $\mathcal{A} \to \mathsf{Set}$ gevşek monoidal funktörlerinin ve monoidal dönüşümlerin kategorisine izomorftur. Bir $(M, \mu, \eta)$ monoidi, $\varphi(x, y) = \mu(x * y)$ ve $\varphi_0 = \eta(1_I) \in M(I)$ ile $M$ funktörüne karşılık gelir.
:::

::: proof
@lem:cody-day-maps gereğince $\mu \colon M * M \to M$ dönüşümleri, $\varphi \colon M(a) \times M(b) \to M(a \otimes b)$ doğal aileleridir. Yoneda lemması gereğince $\eta \colon J \to M$ dönüşümleri, $M(I)$'nın $\varphi_0$ elemanlarıdır. Aksiyomları üreteçler üzerinde karşılaştırırız.

$(x * y) * z$ üzerinde $\mu (\mu * 1) = \mu (1 * \mu) \alpha$'nın iki tarafı $\varphi(\varphi(x, y), z)$ ve $\alpha^{-1}_{a, b, c} \, \varphi(x, \varphi(y, z))$'dir. $\alpha_{a, b, c}$ uygulayın: bu, @eq:mnct-lax-assoc eşitliğidir. $1_I * x$ üzerinde $\mu (\eta * 1) = \lambda$'nın iki tarafı $\varphi(\varphi_0, x)$ ve $\lambda_a^{-1} x$'tir. Bu, @eq:mnct-lax-unit eşitliklerinin yarısıdır ve $\rho$ öbür yarıyı verir. Bir $t \colon M \to M'$ dönüşümü ancak ve ancak $t(\varphi(x, y)) = \varphi'(t x, t y)$ ve $t(\varphi_0) = \varphi'_0$ ise monoidlerin bir morfizmasıdır. Bu, @eq:mnct-transformation koşuludur.
:::

::: example ex:cody-graded (Dereceli monoidler, cebirler ve uzaylar)
Toplama ile ve yalnızca birim morfizmalarla $\mathcal{A} = \mathbb{N}$ olsun. @eq:cody-cauchy-product için bir monoid bir *dereceli monoid*dir: birleşmeli bir $M_i \times M_j \to M_{i + j}$ çarpımı ve $M_0$ içinde bir birimi olan $M_n$ kümeleri. Bir örnek, uzunluğu $n$ olan sözcüklerin $M_n$ kümesidir. O zaman tabanları $M_n$ olan $K[M_n]$ uzayları bir dereceli cebir oluşturur (@prop:mnct-compose).

@eq:cody-day içinde vektör uzaylarını, $\otimes_K$ ve $\oplus$'u, $\mathcal{A}$ olarak da yalnızca birim morfizmaları olan bir $G$ grubunu kullanırsak $(V * W)_c = \bigoplus_{a b = c} V_a \otimes W_b$ elde ederiz. Bu, $G$-dereceli uzayların @def:mnct-graded içindeki tensör çarpımıdır.
:::

## Türler

$\mathsf{Bij}$, çarpımı ayrık birleşim olan, sonlu kümelerin ve birebir örten fonksiyonların kategorisi olsun. Bir $F \colon \mathsf{Bij} \to \mathsf{Set}$ funktörüne bir *tür* denir [@joyal1981]. $F(U)$'yu, $U$ etiketli ağaçlar gibi, $U$ üzerindeki yapıların bir kümesi olarak düşünün. Birebir örten bir fonksiyon etiketleri değiştirir. $\mathsf{Bij}$ kategorisi küçük değildir, ama her nesne $\{1, \ldots, n\}$ kümelerinden birine izomorftur, dolayısıyla kouçlar vardır.

::: proposition prop:cody-species (Türlerin çarpımı)
$F$ ve $G$ türleri ve sonlu bir $U$ kümesi için şu doğal birebir örten fonksiyon vardır:
$$ (F * G)(U) \cong \coprod_{S \subseteq U} F(S) \times G(U \setminus S) . $$ {#eq:cody-species}
$E(U) = \{\ast\}$ olsun; $\operatorname{Per}(U)$, $U$'nun permütasyonlarının kümesi, $\operatorname{Der}(U)$ da sabit noktası olmayan permütasyonların kümesi olsun. O zaman $\operatorname{Per} \cong E * \operatorname{Der}$ olur.
:::

::: proof
$h \colon A \amalg B \to U$ birebir örten bir fonksiyon olsun. $[h; x, y]$'yi, $h|_A x$ ve $h|_B y$ yapılarıyla birlikte $S = h(A)$ alt kümesine gönderin. Birebir örten $f$ ve $g$ fonksiyonları için $(h (f \amalg g); x, y)$ ve $(h; f x, g y)$ üçlülerinin görüntüsü aynıdır, dolayısıyla dönüşüm iyi tanımlıdır. Tersi, $(S, x, y)$'yi $[\mathrm{id}; x, y]$'ye gönderir; burada $\mathrm{id}$, $S \amalg (U \setminus S) \to U$ dönüşümüdür. Gerçekten @eq:cody-day-rule $[h; x, y] = [\mathrm{id}; h|_A x, h|_B y]$ verir.

$U$'nun bir permütasyonu, sabit noktalarının $S$ kümesi ve $U \setminus S$'nin sabit noktası olmayan bir permütasyonu ile verilir. Etiketlerin değişmesi buna saygı gösterir.
:::

$d_k$, $k$ elemanın sabit noktası olmayan permütasyonlarının sayısı olsun. $n$ eleman için $n! = \sum_{k} \binom{n}{k} d_{n - k}$ sayarız. $d_0, \ldots, d_4 = 1, 0, 1, 2, 9$ ile bu, $24 = 1 \cdot 9 + 4 \cdot 2 + 6 \cdot 1 + 4 \cdot 0 + 1 \cdot 1$, yani @fig:cody-species içindeki beş satırdır. $*$ çarpımı, $\sum_n |F(\{1, \ldots, n\})| \, t^n / n!$ kuvvet serilerinin çarpımı olur.

Program @eq:cody-species formülünü izler.

```go file=examples/F14/species/species.go region=product
// Species lists the structures of one kind on a list of labels.
type Species func(labels []int) []string

// Product is the Day convolution: a structure of f on a part of the labels
// and a structure of g on the rest.
func Product(f, g Species) Species {
    return func(labels []int) (out []string) {
        for mask := range 1 << len(labels) {
            part, rest := split(labels, mask)
            for _, x := range f(part) {
                for _, y := range g(rest) {
                    out = append(out, x+" * "+y)
                }
            }
        }
        return out
    }
}
```

::: check chk:cody-day
1. Büyüklük dizileri için, son elemandan sonra sıfırlar olmak üzere, $(1, 0, 2) * (0, 3, 1)$'i hesaplayın.
2. $\mathcal{A} = \mathbb{N}$ olsun. $J$ ve $\mathsf{y}(n)$ nedir ve @thm:cody-day içindeki madde 4 ne söyler?
3. $n$ elemanlı bir $U$ kümesi için $(E * E)(U)$'nun elemanlarını sayın. Bir eleman neyi betimler?
:::
