---
title: Alıştırmalar
source: content/F5-computability/12-kolmogorov-complexity/exercises.md
source_hash: "dd469ebe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:kolm-zeros {level=1}
Bir $c$ sabiti için ve her $n$ için $C(0^n) \le \log_2(n + 1) + c$ olduğunu gösterin. $C_D(0^{16})$ değerini hesaplayın.
:::

::: exercise exr:kolm-count-short {level=1}
Uzunluğu $n$'den küçük kaç dizgi vardır? Uzunluğu en çok $n$ olan kaç dizgi vardır?
:::

::: exercise exr:kolm-go-program {level=1}
Uzunluğu $8192$ olan $(01)^{4096}$ örüntüsünü yazdıran kısa bir Go programı yazın. Programın bit cinsinden uzunluğunu $C_D$ ile ve @sec:kolm-uses içindeki `compress/flate` sınırıyla karşılaştırın. Bu üç değer neden sabitler farkıyla $C$ için üst sınırlardır?
:::

::: exercise exr:kolm-reverse {level=1}
$x^R$, $x$'in tersten yazılışı olmak üzere $C(x^R) \le C(x) + c$ olduğunu gösterin. Buradan $|C(x^R) - C(x)| \le c$ sonucunu çıkarın.
:::

::: exercise exr:kolm-double {level=2}
Bir $c$ sabiti için ve her $x$ için $C(xx) \le C(x) + c$ olduğunu gösterin.
:::

::: exercise exr:kolm-half {level=2}
Uzunluğu $n$ olan dizgilerin yarıdan fazlasının $C(x) \ge n - 1$ koşulunu sağladığını gösterin.
:::

::: exercise exr:kolm-not-monotone {level=2}
$C$'nin uzunlukla birlikte artmadığını gösterin: $|x| < |y|$ ve $C(x) > C(y)$ olacak şekilde $x, y$ dizgileri vardır.
:::

::: exercise exr:kolm-prefix-code {level=2}
Bir $n$ sayısı için $d(n) = \widehat{\ell} \, \mathrm{str}(n)$ olsun. Burada $\ell = |\mathrm{str}(n)|$ ve $\widehat{\ell}$, $\mathrm{str}(\ell)$'nin kodudur. Bu dizgilerin önek içermeyen bir küme oluşturduğunu ve $|d(n)| \le \log_2(n + 1) + 2 \log_2(\log_2(n + 1) + 1) + 1$ olduğunu gösterin.
:::

::: exercise exr:kolm-pair {level=2}
$C(xy) \le C(x) + C(y) + 2 \log_2(C(x) + 1) + c$ olduğunu gösterin.
:::

::: exercise exr:kolm-k-upper {level=2}
$K(x) \le |x| + 2 \log_2(|x| + 1) + c$ olduğunu gösterin.
:::

::: exercise exr:kolm-immune {level=3}
Yalnızca sıkıştırılamaz dizgilerden oluşan sonsuz bir h.s. dizgi kümesi olmadığını gösterin. Buradan $\{ x : C(x) < |x| \}$ kümesinin basit olduğunu (@def:tdeg-simple) çıkarın.
:::

::: exercise exr:kolm-partial {level=3}
$g$, dizgilerden $\mathbb{N}$'ye giden kısmi hesaplanabilir bir fonksiyon olsun ve $g(x)$'in tanımlı olduğu her yerde $g(x) \le C(x)$ olsun. $g$'nin tanım kümesi üzerinde sınırlı olduğunu gösterin.
:::

::: exercise exr:kolm-kraft-converse {level=3}
$\ell_0 \le \ell_1 \le \cdots$, $\sum_i 2^{-\ell_i} \le 1$ koşulunu sağlayan hesaplanabilir bir pozitif tam sayı dizisi olsun. Her $i$ için $K_M(\mathrm{str}(i)) \le \ell_i$ olan önek içermeyen bir $M$ makinesi kurun. @prop:grd-kraft içindeki inşayı kullanın.
:::

::: exercise exr:kolm-omega-degree {level=3}
$A = \{ i : \omega_i = 1 \}$, $\Omega$'nın $1$ olan bitlerinin konumlarından oluşan küme olsun. $A \equiv_T K$ olduğunu gösterin (@def:ahier-turing-reducible).
:::

::: exercise exr:kolm-kolmogorov1965 {level=4 source=kolmogorov1965}
Kolmogorov'un makalesini okuyun. Bilgi miktarını tanımlamak için üç yolu karşılaştırır: kombinatoryal, olasılıksal ve algoritmik. Her birini ifade edin ve üçüncüyü neden tercih ettiğini açıklayın.
:::

::: exercise exr:kolm-chaitin1974 {level=4 source=chaitin1974}
Chaitin'in makalesini okuyun. Bir biçimsel sistemdeki bilgiyi nasıl ölçer ve @thm:kolm-chaitin teoreminin hangi biçimini ispatlar? Onun sınırını metindeki $L_T$ sabitiyle karşılaştırın.
:::

::: exercise exr:kolm-compute {level=2 compute=true}
`examples/F5/kolm` Go paketini kullanın.

1. $n = 64$ ve $n = 8192$ için `Pattern(n)`, `PiBits(n)` ve `Flips(n)` üzerinde `Upper` çalıştırın. Hangi dizgi için hangi sınır daha iyidir ve neden?
2. $n \le 16$ ve $c \le 4$ için `Count(n, c)` çalıştırın ve her sayıyı $2^{n - c} - 1$ sınırıyla kontrol edin. Hangi $n$ için `Count(n, 0)` sıfırdır ve neden?
3. `OmegaStages(1024)` çalıştırın. $\Omega_{H, s}$ hangi aşamalarda ilk kez $3/4$ ve $7/8$ değerine ulaşır?
:::

::: exercise exr:kolm-lean {level=2 lean=true}
Mathlib'li Lean'de, `Nat.geomSum_eq` kullanarak her doğal sayı `n` için `∑ k ∈ Finset.range n, 2 ^ k < 2 ^ n` olduğunu ispatlayın. Bu, @thm:kolm-incompressible teoreminin hangi adımını kontrol eder?
:::

::: lean exr:kolm-lean
:::
