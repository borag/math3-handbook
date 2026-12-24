---
title: "Kummer ölçütü ve düzensiz asallar"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/08-cyfd-criterion.md
source_hash: "74c67686"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 6'nın teoremi düzenli asallar gerektirir ve düzenli asalın tanımı büyük bir cismin sınıf grubunu gerektirir. $p = 37$ için cismin derecesi $36$'dır. Kummer yalnızca rasyonel sayılar kullanan bir test buldu. Bu kısımda onu ifade ediyor ve kullanıyoruz. İkinci durum hakkında bilinenleri de betimliyoruz.

## Bernoulli sayıları

$B_0, B_1, B_2, \dots$ Bernoulli sayıları, $\frac{z}{e^z - 1} = \sum_{k \geq 0} B_k\frac{z^k}{k!}$ olan rasyonel sayılardır. N5, @prop:laur-bernoulli gereğince $B_0 = 1$ ve şu eşitlikle verilirler:
$$ \sum_{j=0}^{k} \binom{k+1}{j}B_j = 0 \quad \text{şunun için: } k \geq 1 . $$ {#eq:cyfd-bernoulli}
Demek ki $B_1 = -\frac12$'dir ve tek sayı olan her $k \geq 3$ için $B_k = 0$ olur. Sonraki değerler şunlardır:
$$ B_2 = \tfrac16, \quad B_4 = -\tfrac1{30}, \quad B_6 = \tfrac1{42}, \quad B_8 = -\tfrac1{30}, \quad B_{10} = \tfrac5{66}, \quad B_{12} = -\tfrac{691}{2730} . $$

::: theorem thm:cyfd-criterion (Kummer ölçütü) {lean="none: the criterion of Kummer through Bernoulli numbers needs the analytic class number formula for cyclotomic fields, which Mathlib does not have"}
$p$ tek sayı olan bir asal olsun. O zaman $p$ ancak ve ancak $B_2, B_4, \dots, B_{p-3}$ sayılarından hiçbirinin payını bölmüyorsa düzenlidir.
:::

Buna **Kummer ölçütü** (Kummer's criterion) denir ve onu ispatsız ifade ediyoruz. İspatı, $\mathbb{Q}(\zeta_p)$'nin sınıf sayısı için analizden gelen bir formül kullanır. Washington'ın kitabında vardır [@washington1997]; dayandığı sınıf sayısı formülünü ise Bölüm 10 ispatlar. $p = 3$ için liste boştur, $p = 5$ için ise yalnızca $B_2 = \frac16$'dır. Demek ki ölçüt @prop:cyfd-euclidean ile uyuşur. $691$ asalı $B_{12}$'nin payını böler, dolayısıyla $691$ düzensizdir.

## Ölçütle hesap

Paylar hızla büyür. $B_{32}$'nin payı $-7\,709\,321\,041\,217 = -37 \cdot 683 \cdot 305\,065\,927$'dir. Demek ki $37$ düzensizdir. Daha büyük bir $p$ için sayıların kendilerine ihtiyacımız yoktur. @eq:cyfd-bernoulli eşitliğinde $B_k$'nin katsayısı $k + 1$'dir ve $k \leq p - 3$ için $p$'ye bölünmez. Demek ki tümevarımla $p$, $k \leq p - 3$ olan hiçbir $B_k$'nin paydasını bölmez ve hepsini $\mathbb{F}_p$'de hesaplayabiliriz.

::: algorithm alg:cyfd-irregular (Düzensiz asallar)
Girdi: tek sayı olan bir $p$ asalı. Çıktı: $p$'nin $B_k$'nin payını böldüğü $k \leq p - 3$ çift sayıları. $p$ asalı ancak ve ancak liste boş ise düzenlidir.

```go file=examples/T2/cyclotomic/cyclotomic.go region=irregular
// BernoulliMod returns the classes of the Bernoulli numbers B_0, ..., B_{p-3}
// modulo the odd prime p. None of them has p in its denominator.
func BernoulliMod(p int64) []int64 {
    inv := make([]int64, p) // inv[a]*a = 1 in F_p
    inv[1] = 1
    for a := int64(2); a < p; a++ {
        inv[a] = (p - p/a) * inv[p%a] % p
    }
    b := make([]int64, p-2)
    b[0] = 1
    for k := int64(1); k <= p-3; k++ {
        sum, c := int64(0), int64(1) // c is the binomial (k+1 over j)
        for j := int64(0); j < k; j++ {
            sum = (sum + c*b[j]) % p
            c = c * (k + 1 - j) % p * inv[j+1] % p
        }
        b[k] = (p - sum) * inv[k+1] % p
    }
    return b
}

// Irregular returns the even k with 2 <= k <= p-3 for which p divides the
// numerator of B_k. By Kummer's criterion p is regular if there is none.
func Irregular(p int64) []int64 {
    var ks []int64
    for k, b := range BernoulliMod(p) {
        if k > 0 && k%2 == 0 && b == 0 {
            ks = append(ks, int64(k))
        }
    }
    return ks
}
```
:::

::: lean alg:cyfd-irregular
:::

Süre $p^2$ ile orantılıdır. Bu, birkaç bine kadar olan bütün $p$'ler için yeterince iyidir.

::: example ex:cyfd-irregular (200'den küçük düzensiz asallar)
$200$'den küçük düzensiz asallar şunlardır:
$$ 37, \quad 59, \quad 67, \quad 101, \quad 103, \quad 131, \quad 149, \quad 157 . $$
$k$ indisleri ilk yedisi için $32$, $44$, $58$, $68$, $24$, $22$ ve $130$'dur. $157$ asalı iki payı böler: $B_{62}$ ve $B_{110}$'unkini. Demek ki $200$'den küçük, tek sayı olan $45$ asaldan $37$'si düzenlidir (@fig:cyfd-irregular).
:::

::: figure fig:cyfd-irregular {fig=t2-cyfd-irregular width=0.95}
$200$'den küçük, tek sayı olan asallar. Koyu sekiz kutu, paylarını böldükleri $B_k$ Bernoulli sayılarının $k$ indisleriyle birlikte, düzensiz asallardır.
:::

$5$'ten $1000$'e kadar olan $166$ asaldan $64$'ü, yaklaşık $\%39$'u, düzensizdir. Rastgele kalanlı bir model bununla uyuşur. $p$ asalının bir payı bölmek için, her birinin olasılığı $\frac1p$ olan $\frac{p-3}{2}$ şansı vardır. Demek ki hiç başarı olmamasının olasılığı büyük $p$ için yaklaşık $e^{-1/2} = 0.607$'dir. Bu bir tahmindir, ispat değildir. Sonsuz sayıda düzenli asal olup olmadığı bile bilinmiyor. Düzensiz asallar için bir teorem vardır.

::: theorem thm:cyfd-infinite (Jensen 1915) {lean="none: the proof uses the criterion of Kummer through Bernoulli numbers, which Mathlib does not have"}
Sonsuz sayıda düzensiz asal vardır.
:::

İlk ispatı Jensen yayımladı [@jensen1915]. @exr:cyfd-infinitely-many alıştırmasında teoremi Carlitz'in yoluyla [@carlitz1954], Kummer ölçütünden ve Bernoulli sayıları üzerine orada ifade edilen, bilinen iki teoremden ispatlıyorsunuz.

## İkinci durum

Kummer birinci durumdan fazlasını ispatladı.

::: theorem thm:cyfd-regular-flt (Kummer 1850) {lean="none: Mathlib does not have the theorem of Kummer on the Fermat equation for regular primes"}
$p$ düzenli bir asal ise $x^p + y^p = z^p$ ve $xyz \neq 0$ olan hiçbir $x, y, z$ tam sayısı yoktur.
:::

Bu teoremi burada ispatlamıyoruz [@kummer1850; @edwards1977]. Ama ispatın neye benzediğini söyleyebiliriz, çünkü @thm:cyfd-three onun bir örneğidir. $p \mid z$ olsun. Bütün $x + \zeta^i y$ çarpanları artık $\lambda$'ya bölünür ve bunlardan tek biri $\lambda^2$'ye bölünür. $\lambda$'ya böldükten sonra idealler aralarında asaldır ve $p$'nin düzenliliği, $p$-inci kuvvetleri, birimler farkıyla, çarpanlar olan sayılar verir. Çarpanlardan üçü arasındaki doğrusal bir bağıntı, $\varepsilon$ ve $\varepsilon_1$ birimleriyle ve $\lambda$'nın daha küçük bir üssüyle yeni bir denklemdir:
$$ x_1^p + \varepsilon y_1^p = \varepsilon_1\lambda^{mp}z_1^p $$
Bir iniş için $\varepsilon$'un bir $p$-inci kuvvet olması gerekir. Denklem, $\varepsilon$'un $p$ modülünde bir tam sayıya denk olduğunu gösterir. $p = 3$ için bu yerde $\varepsilon = \pm1$ olmasını kullandık (@lem:cyfd-unit-three). Genel durum için Kummer aşağıdaki ifadeyi ispatladı. Ona da Kummer lemması denir ve @lem:cyfd-kummer-units lemmasından çok daha derindir.

::: theorem thm:cyfd-second-lemma ($p$-inci kuvvet olan birimler) {lean="none: the second lemma of Kummer on units needs p-adic methods for class numbers that Mathlib does not have"}
$p$ düzenli bir asal olsun ve $u$, $\mathbb{Z}[\zeta]$'nın $p$ modülünde bir tam sayıya denk olan bir birimi olsun. O zaman $u$, bir birimin $p$-inci kuvvetidir.
:::

Bu, ispatsız ifade edilmiştir [@washington1997]. Bir ispat, $\mathbb{Q}(\zeta)$'nın, $u$'nun bir $p$-inci köküyle elde edilen genişlemesini inceler. $u$ bir $p$-inci kuvvet değilse bu, derecesi $p$ olan dallanmamış bir genişlemedir ve sınıf cismi teorisi mertebesi $p$ olan bir sınıf bulur. Düzensiz bir asal için ikinci durum başka yöntemler gerektirir.

::: check chk:cyfd-criterion
1. $7$ modülünde @eq:cyfd-bernoulli eşitliğini kullanarak $B_2$ ve $B_4$'ün $\mathbb{F}_7$'deki sınıflarını hesaplayın. $7$ düzenli midir?
2. $B_{16}$'nın payı $-3617$'dir ve $3617$ bir asaldır. Bu, $3617$ asalı hakkında ne söyler?
3. Yukarıdaki değerlerden $11$ ve $13$'ün düzenli olduğunu gösterin. Her biri için hangi $B_k$'lere ihtiyacınız vardır?
:::
