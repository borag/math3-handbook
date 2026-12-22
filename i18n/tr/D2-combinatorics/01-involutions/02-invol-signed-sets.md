---
title: İşaretli kümeler ve involüsyonlar
source: content/D2-combinatorics/01-involutions/02-invol-signed-sets.md
source_hash: "aed2f021"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Saymadaki birçok formülde işaretler vardır: binom katsayılarının alterne toplamları, içerme ve dışlama ilkesi ve determinant formülü. İşaretli bir toplam, pozitif terimlerin sayısından negatif terimlerin sayısını çıkarır. Bu kısım, böyle bir toplamı hesaplamak için tek bir yöntem verir: pozitif terimleri negatif terimlerle eşleyin ve geriye kalanları sayın.

## İşaretli kümeler

::: definition def:invol-signed-set (İşaretli küme)
Bir $\operatorname{sgn}: A \to \{1, -1\}$ fonksiyonuyla birlikte verilen sonlu bir $A$ kümesine **işaretli küme** (signed set) denir. Bu kümenin [işaretli toplam]{.idx}ı şudur:
$$ \sum_{a \in A} \operatorname{sgn} a = \lvert A^+ \rvert - \lvert A^- \rvert , $$
burada $A^+$ ve $A^-$, işareti $1$ olan ve işareti $-1$ olan elemanlardır.
:::

::: lean def:invol-signed-set
:::

$[n]$ kümesinin alt kümelerinden oluşan işaretli bir kümede olağan işaret $(-1)^{\lvert S \rvert}$ olarak alınır. Bu işaretle $[n]$ kümesinin bütün alt kümelerinin işaretli toplamı $\sum_k (-1)^k \binom{n}{k}$ olur. @eq:bin-alternating gereğince bu toplam, $n \ge 1$ için $(1 - 1)^n = 0$'dır. İşaretli bir küme bir ağırlık da taşıyabilir. O zaman üreteç fonksiyonu $\sum_{a} \operatorname{sgn}(a)\, x^{w(a)}$ olur; bu, katsayıları pozitif ya da negatif olabilen tam sayılar olan bir seridir.

## İşareti değiştiren involüsyonlar

::: definition def:invol-sign-reversing (İşaret değiştiren involüsyon)
Her $a \in A$ için $\iota(\iota(a)) = a$ sağlayan bir $\iota: A \to A$ dönüşümüne $A$ kümesinin bir **involüsyon**u (involution) denir. $\iota(a) = a$ olan bir elemana $\iota$'nın bir [sabit nokta]{.idx}sı denir ve $\operatorname{Fix} \iota$ sabit noktaların kümesidir. $A$ işaretli bir küme olsun. Şu koşul sağlanıyorsa $\iota$'ya bir **işaret değiştiren involüsyon** (sign-reversing involution) denir:
$$ \operatorname{sgn} \iota(a) = -\operatorname{sgn} a \qquad \text{şu elemanların her biri için: } a \notin \operatorname{Fix} \iota . $$
:::

::: lean def:invol-sign-reversing
:::

Bir involüsyon kendi tersi olduğu için bir eşlemedir. $A$ kümesini sabit noktalara ve $a \neq \iota(a)$ olan $\{a, \iota(a)\}$ ikililerine ayırır. $\iota$ işareti değiştirdiğinde her ikilide bir pozitif ve bir negatif eleman bulunur.

::: theorem thm:invol-signed-sum (İşaretli toplam, sabit noktaların işaretli sayısıdır)
$\iota$, işaretli bir $A$ kümesinin işaret değiştiren bir involüsyonu olsun. O zaman
$$ \sum_{a \in A} \operatorname{sgn} a = \sum_{a \in \operatorname{Fix} \iota} \operatorname{sgn} a . $$ {#eq:invol-signed-sum}
$A$ üzerinde bir ağırlık da varsa ve her $a$ için $w(\iota(a)) = w(a)$ ise, $\operatorname{sgn} a$ yerine $\operatorname{sgn}(a)\, x^{w(a)}$ yazılınca aynı eşitlik geçerlidir. Özellikle bütün sabit noktalar pozitifse işaretli toplam $\lvert \operatorname{Fix} \iota \rvert$ olur.
:::

::: proof
$A \setminus \operatorname{Fix} \iota$ kümesi, $\{a, \iota(a)\}$ ikililerinin ayrık bir birleşimidir. Her ikilide iki işaret zıttır, bu yüzden ikili toplama $\operatorname{sgn} a + \operatorname{sgn} \iota(a) = 0$ katkısı yapar. Ağırlık varsa ikili $(\operatorname{sgn} a + \operatorname{sgn} \iota(a))\,x^{w(a)} = 0$ katkısı yapar, çünkü iki elemanın ağırlığı aynıdır. Yalnızca sabit noktalar kalır.
:::

::: lean thm:invol-signed-sum
:::

Teorem, cebirsel bir soruyu bir aramaya çevirir: alterne bir toplamı hesaplamak için, toplamın işaretle saydığı bir küme ve olabildiğince çok terimi birbirine götüren bir involüsyon bulun. İyi bir involüsyon az sayıda sabit nokta bırakır ve bunların hepsi aynı işaretlidir. İlk örnekte hiç sabit nokta yoktur.

::: example
$n \ge 1$ olmak üzere $[n]$ kümesinin alt kümeleri üzerinde $\iota(S) = S \triangle \{n\}$ olsun: $n$ eksikse $S$'ye ekleyin, varsa çıkarın. O zaman $\iota(\iota(S)) = S$ olur ve $\lvert \iota(S) \rvert = \lvert S \rvert \pm 1$ olduğu için $\iota$, $(-1)^{\lvert S \rvert}$ işaretini değiştirir. Hiç sabit noktası yoktur, bu yüzden $\sum_k (-1)^k \binom{n}{k} = 0$ olur. Bu, @eq:bin-alternating eşitliğinin bir dönüşümle ispatıdır. Bu dönüşüme $n$'nin [ekle-çıkar dönüşümü]{.idx} diyoruz.
:::

Yarıda biten bir toplam binom teoremi için daha zordur ama bir involüsyon için zor değildir.

::: proposition prop:invol-alternating-binomial (Kısmi bir alterne toplam)
$n \ge 1$ ve $0 \le m \le n - 1$ için
$$ \sum_{k=0}^{m} (-1)^k \binom{n}{k} = (-1)^m \binom{n-1}{m} . $$ {#eq:invol-alternating-binomial}
:::

::: proof
$A$, $\lvert S \rvert \le m$ olan $S \subseteq [n]$ alt kümelerinin kümesi olsun ve işareti $(-1)^{\lvert S \rvert}$ olsun. Bu kümenin işaretli toplamı sol taraftır. Sonuç $A$ içinde kalıyorsa $n$'yi ekleyin ya da çıkarın:
$$ \iota(S) = \begin{cases} S \triangle \{n\} & \text{eğer } \lvert S \triangle \{n\} \rvert \le m , \\ S & \text{değilse.} \end{cases} $$
$\iota(S) = S \triangle \{n\} = T$ ise $T \triangle \{n\} = S$ kümesi $A$ içindedir, bu yüzden $\iota(T) = S$ olur. Demek ki $\iota$ bir involüsyondur ve sabit noktaları dışında eleman sayısını bir değiştirir. Bir $S$ kümesi ancak ve ancak $n$ eklenince $m + 1$ eleman oluşacaksa, yani $n \notin S$ ve $\lvert S \rvert = m$ ise sabittir. Bunlar $[n - 1]$ kümesinin $m$ elemanlı alt kümeleridir ve her birinin işareti $(-1)^m$'dir. Şimdi @thm:invol-signed-sum teoremini uygulayın.
:::

::: lean prop:invol-alternating-binomial
:::

@fig:invol-pairing içindeki resim ispatı $n = 4$ ve $m = 2$ için gösterir. $1 - 4 + 6 = 3$ toplamı, daire içine alınmış kümelerin sayısıdır.

::: figure fig:invol-pairing {fig=d2-invol-pairing width=1.0}
$\{1, 2, 3, 4\}$ kümesinin en çok iki elemanlı 11 alt kümesi, $(-1)^{\lvert S \rvert}$ işaretlerine göre renklendirilmiştir. 4'ün ekle-çıkar dönüşümü, üst satırdaki her kümeyi alt satırda ona 4 eklenerek elde edilen kümeyle eşler. Daire içindeki üç küme üçüncü bir eleman alacağı için sabit kalır ve $1 - 4 + 6 = 3 = \binom{3}{2}$ olur.
:::

## Bir dönüşüm ne zaman involüsyondur

Bu bölümdeki ispatların hepsi tek bir örüntüyü izler. $a$ elemanının belirlediği bir eleman, bir yer ya da bir özellik bulun, sonra $a$'yı o yerde değiştirin. Örüntü dikkat ister: değişiklik, bir sonraki uygulamanın seçeceği yeri oynatmamalıdır.

::: pitfall
“$S \neq \varnothing$ ise $S$'nin en küçük elemanını çıkarın, değilse 1 ekleyin” kuralı, $[n]$ kümesinin alt kümeleri üzerinde bir involüsyon değildir. Bu kural $\{1, 2\}$ kümesini $\{2\}$ kümesine, sonra $\{2\}$ kümesini $\{1, 2\}$ kümesine değil $\varnothing$ kümesine götürür. İlk adımdan sonra en küçük eleman başka bir sayıdır, bu yüzden ikinci adım başka bir yeri değiştirir. $n$'nin ekle-çıkar dönüşümü işe yarar, çünkü yer, yani $n$ sayısı, $S$ için ve $\iota(S)$ için aynıdır.
:::

Bir program, önerilen bir involüsyonu küçük bir işaretli kümenin her elemanında test edebilir. `examples/D2/involution` içindeki `Check` fonksiyonu kümeyi, işareti ve dönüşümü alır, $\iota(a) \in A$, $\iota(\iota(a)) = a$ ve işaretin değişmesini test eder, sonra işaretli toplamı ve sabit noktaları döndürür. Bu fonksiyonun testi, @prop:invol-alternating-binomial önermesindeki involüsyonu bütün $n \le 10$ ve bütün $m < n$ için çalıştırır.

```go file=examples/D2/involution/involution.go region=check
for _, x := range set {
    sum += sign(x)
    y := f(x)
    switch {
    case !in[y]:
        return 0, nil, fmt.Errorf("f(%v) = %v is not in the set", x, y)
    case f(y) != x:
        return 0, nil, fmt.Errorf("f(f(%v)) = %v, not %v", x, f(y), x)
    case y == x:
        fixed = append(fixed, x)
    case sign(y) != -sign(x):
        return 0, nil, fmt.Errorf("f keeps the sign of %v", x)
    }
}
```

::: check chk:invol-signed-sets
1. $n = 5$ ve $m = 3$ için @eq:invol-alternating-binomial eşitliğinin iki tarafını bulun ve involüsyonun sabit noktalarını sıralayın.
2. $[3]$ kümesinin alt kümeleri üzerinde “$2 \notin S$ ise 1'i ekle ya da çıkar, değilse 3'ü ekle ya da çıkar” kuralı bir involüsyon mudur? İşareti değiştirir mi?
:::
