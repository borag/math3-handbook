---
title: Bu fonksiyon doğrusal mı?
source: content/D14-computational-complexity/11-pcp-theorem/05-pcpg-linearity.md
source_hash: "794f4f8e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Alfabeyi sabit bir büyüklüğe geri getirmek için birkaç bitinden okunan ispatlara ihtiyacımız var. İlk adım bir özellik için bir testtir. $2^k$ bitlik bir tablo veriliyor. Bu tablo doğrusal bir fonksiyona mı aittir?

## Üç soru

$k \geq 1$ olsun. Noktalar, her koordinatta $2$ modülüne göre toplanan $\mathbb{F}_2^k$ içindeki kelimelerdir. $\alpha \in \mathbb{F}_2^k$ için $\mathbb{F}_2$'de $\alpha \cdot x = \alpha_1 x_1 + \dots + \alpha_k x_k$ olsun. Bir $f \colon \mathbb{F}_2^k \to \mathbb{F}_2$ fonksiyonu, bütün $x, y$ için $f(x) + f(y) = f(x + y)$ ise *doğrusaldır*. Doğrusal fonksiyonlar tam olarak $2^k$ tane $x \mapsto \alpha \cdot x$ fonksiyonudur: $i$ yerinde tek bir $1$ olan $e_i$ kelimesi için $\alpha_i = f(e_i)$ koyun ve toplayın. Özel olarak doğrusal bir fonksiyonun $0$'daki değeri $0$'dır, dolayısıyla $x \mapsto \alpha \cdot x + 1$ doğrusal değildir.

İki fonksiyonun $\mathrm{dist}(f, g)$ *uzaklığı*, farklı oldukları noktaların oranıdır. $\alpha \neq \beta$ ise $\alpha \cdot x$ ile $\beta \cdot x$ bütün $x$'lerin tam yarısında farklıdır, çünkü $(\alpha + \beta) \cdot x$ bunların yarısı için $1$ değerini alır. Demek ki iki farklı doğrusal fonksiyonun uzaklığı $\frac12$'dir. $f$'nin en yakın bir doğrusal fonksiyona uzaklığı için $\mathrm{dist}(f)$ yazarız.

$x$ ve $y$'yi bağımsız ve düzgün dağılımla seçen, $f(x)$, $f(y)$ ve $f(x + y)$'yi okuyan ve $f(x) + f(y) \neq f(x + y)$ ise reddeden teste **doğrusallık testi** (linearity test) denir. Bu test doğrusal fonksiyonları her zaman kabul eder. Bütün doğrusal fonksiyonlardan uzak olan bir fonksiyonu ne sıklıkla reddeder?

## Fourier katsayıları

$f$'nin değerlerini işaret olarak, $F(x) = (-1)^{f(x)}$ biçiminde yazın ve $\chi_\alpha(x) = (-1)^{\alpha \cdot x}$ koyun. $f$'nin *Fourier katsayıları* şunlardır:
$$ \hat f(\alpha) = \frac{1}{2^k} \sum_x F(x) \chi_\alpha(x) = 1 - 2 \, \mathrm{dist}(f, \alpha \cdot x) . $$ {#eq:pcpg-coefficient}
İkinci biçim geçerlidir, çünkü fonksiyonların aynı olduğu her nokta $+1$, öbür her nokta $-1$ verir. Demek ki en yakın doğrusal fonksiyon en büyük katsayıya aittir ve $\max_\alpha \hat f(\alpha) = 1 - 2 \, \mathrm{dist}(f)$ olur.

$\mathbb{F}_2^k$ üzerindeki gerçek değerli fonksiyonlar için $\langle F, H \rangle = 2^{-k} \sum_x F(x) H(x)$ iç çarpımını kullanın. $\chi_\alpha$ fonksiyonlarının uzunluğu $1$'dir. $\alpha \neq \beta$ için $\chi_\alpha \chi_\beta = \chi_{\alpha + \beta}$ fonksiyonu $1$ ve $-1$ değerlerini eşit sıklıkta alır, dolayısıyla $\langle \chi_\alpha, \chi_\beta \rangle = 0$'dır. Bunlardan $2^k$ tane vardır, dolayısıyla bir ortonormal taban oluştururlar ve $\hat f(\alpha) = \langle F, \chi_\alpha \rangle$ sayıları $F$'nin koordinatlarıdır. @prop:orth-parseval gereğince
$$ F = \sum_\alpha \hat f(\alpha) \chi_\alpha , \qquad \sum_\alpha \hat f(\alpha)^2 = \langle F, F \rangle = 1 . $$ {#eq:pcpg-parseval}

::: theorem thm:pcpg-blr (Blum, Luby ve Rubinfeld) {lean="none: the test is not in Mathlib; an exercise has the sum of the squared coefficients in Lean"}
$f \colon \mathbb{F}_2^k \to \mathbb{F}_2$ olsun ve $\delta$, doğrusallık testinin $f$'yi reddetme olasılığı olsun. O zaman
$$ 1 - 2 \delta = \sum_\alpha \hat f(\alpha)^3 , $$ {#eq:pcpg-cubes}
ve $\mathrm{dist}(f) \leq \delta$ olur.
:::

::: proof
$F(x) F(y) F(x + y)$ çarpımı test kabul ederse $1$, reddederse $-1$'dir. Demek ki bütün $x$ ve $y$ üzerinden ortalaması $1 - 2\delta$'dır. Her çarpan için @eq:pcpg-parseval açılımını yerine koyun ve $\chi_\gamma(x + y) = \chi_\gamma(x) \chi_\gamma(y)$ eşitliğini kullanın. Ortalama şu olur:
$$ \sum_{\alpha, \beta, \gamma} \hat f(\alpha) \hat f(\beta) \hat f(\gamma) \, \langle \chi_\alpha, \chi_\gamma \rangle \langle \chi_\beta, \chi_\gamma \rangle . $$
Yalnızca $\alpha = \beta = \gamma$ olan terimler kalır. Bu, @eq:pcpg-cubes eşitliğidir. Şimdi
$$ 1 - 2\delta = \sum_\alpha \hat f(\alpha) \, \hat f(\alpha)^2 \leq \max_\alpha \hat f(\alpha) \cdot \sum_\alpha \hat f(\alpha)^2 = 1 - 2 \, \mathrm{dist}(f) . $$
:::

Bu teoreme **Blum-Luby-Rubinfeld teoremi** (Blum-Luby-Rubinfeld theorem) denir. Test [@blumlubyrubinfeld1993] makalesinden, Fourier katsayılarıyla ispat [@bellareetal1996] makalesinden gelir. Teorem her $f$ için geçerlidir. Test en çok $20$'de $1$ olasılıkla reddediyorsa, her $k$ için, doğrusal bir fonksiyon noktaların en az $\%95$'inde $f$ ile aynıdır.

Programda bir tablo $2^k$ bitlik bir dilimdir ve bir $x$ noktası, en düşük basamak başta olmak üzere, ikili basamakları $x_1, x_2, \dots$ olan sayıdır. O zaman `x^y` iki noktanın toplamı, `OnesCount(alpha&x)&1` ise $\alpha \cdot x$'tir. İkinci fonksiyon $2^k \hat f(\alpha)$ tam sayılarını döndürür.

```go file=examples/D14/pcp/linearity.go region=linearity
// A function f from F_2^n to F_2 is a table with 2^n bits. The point x is the number with the binary
// digits x_1, x_2, ..., the lowest digit first. So the sum of two points is x ^ y.

// Rejections counts the pairs (x, y) for which the linearity test rejects f.
func Rejections(f []uint8) int {
    count := 0
    for x := range f {
        for y := range f {
            if f[x]^f[y] != f[x^y] {
                count++
            }
        }
    }
    return count
}

// Coefficients returns the sums of (-1)^(f(x) + alpha.x) over all x, one for each alpha. The sum for
// alpha is 2^n times the Fourier coefficient.
func Coefficients(f []uint8) []int {
    c := make([]int, len(f))
    for alpha := range c {
        for x, v := range f {
            c[alpha] += 1 - 2*(int(v)^bits.OnesCount(uint(alpha&x))&1)
        }
    }
    return c
}
```

::: example ex:pcpg-linearity (İki fonksiyon)
*Üç bitin çoğunluğu.* Bitlerin en az ikisi $1$ ise $1$'dir. $\hat f(\alpha)$ katsayıları, tek bir $1$'i olan üç $\alpha$ kelimesi için $\frac12$, $\alpha = (1, 1, 1)$ için $-\frac12$, öbür dördü için $0$'dır. Demek ki $1 - 2\delta = 3 \cdot \frac18 - \frac18 = \frac14$ ve $\delta = 0.375$ olur. Program $64$ ikiliden $24$'ünü sayar. Uzaklık $\frac12 (1 - \frac12) = 0.25$'tir: fonksiyon $x_1$'den $8$ noktanın $2$'sinde farklıdır.

*$x_1 x_2 + x_3 x_4$ fonksiyonu.* $16$ katsayının hepsi $\pm \frac14$'tür; onu pozitif, altısı negatiftir. Demek ki $1 - 2 \delta = \frac{10 - 6}{64} = \frac1{16}$ ve $\delta = 0.46875$ olur; programda bu $256$ ikiliden $120$'sidir. Uzaklık $0.375$, yani $16$ noktadan $6$'sıdır.
:::

@fig:pcpg-linearity, dört bitlik $65\,536$ fonksiyonun hepsi için $(\mathrm{dist}(f), \delta)$ ikilisini gösterir. Teorem, hiçbir noktanın doğrunun altında olmadığını söyler. $\delta = 3 \eta - 6 \eta^2$ eğrisi, $\eta$ uzaklığındaki bir fonksiyon için başka bir alt sınırdır ve @exr:pcpg-lower-curve onu ispatlar. İki sınır $\eta = \frac13$'te buluşur.

::: figure fig:pcpg-linearity {fig=d14-pcpg-linearity width=0.9}
Dört bitin bütün fonksiyonları: doğrusal fonksiyonlara uzaklık ve reddetme olasılığı. Hiçbir nokta doğrunun altında ya da eğrinin altında değildir.
:::

## Düzeltme

Doğrusal bir fonksiyona yalnızca yakın olan bir tablonun, bize gereken yerde yanlış bir değeri olabilir. Yine de doğru değeri bulabiliriz.

::: lemma lem:pcpg-correct (Kendi kendini düzeltme) {lean="none: two lines of counting"}
Doğrusal bir $\ell$ fonksiyonu için $\mathrm{dist}(f, \ell) \leq \eta$ olsun. Her sabit $x$ ve düzgün dağılımlı bir $z \in \mathbb{F}_2^k$ için $f(x + z) + f(z) = \ell(x)$ eşitliği en az $1 - 2 \eta$ olasılıkla geçerlidir.
:::

::: proof
$z$ ve $x + z$ noktalarının her ikisi de düzgün dağılımlıdır. Demek ki $f(z) \neq \ell(z)$ olmasının olasılığı en çok $\eta$'dır, $f(x + z) \neq \ell(x + z)$ olmasınınki de öyle. İkisi de gerçekleşmezse toplam $\ell(x + z) + \ell(z) = \ell(x)$'tir.
:::

“Sabit” sözcüğü önemlidir. Düzgün dağılımlı bir yerdeki bir soru, hiçbir düzeltme olmadan, en az $1 - \eta$ olasılıkla doğru bir değer bulur. Ama sonraki kısım özel biçimli yerlerde sorar ve orada tablo her seferinde yanlış olabilir.

::: check chk:pcpg-linearity
1. Test $f$'yi tam olarak dört ikiliden biri için reddediyor. Teorem uzaklık hakkında ne söyler?
2. $f = 1$ sabit fonksiyonu için $\delta$ ve $\mathrm{dist}(f)$'yi hesaplayın.
3. @lem:pcpg-correct neden tek $x$ yerini değil de iki yeri okur?
:::
