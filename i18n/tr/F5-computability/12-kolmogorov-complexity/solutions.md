---
title: Çözümler
source: content/F5-computability/12-kolmogorov-complexity/solutions.md
source_hash: "a4c48934"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:kolm-descriptions
1. $11$, ikili düzende $1011$'dir, yani $\mathrm{str}(10) = 011$. $\mathrm{num}(110) = 1110_2 - 1 = 13$. Kod $\hat{s} = 111 \, 0 \, 110$ olur.
2. $0 \, 100 \, 1$ içinde $100$ kodu $s = 0$ verir ve $\mathrm{num}(s) = 1$ olur, bu yüzden $D$, $1$'i bir kez yazdırır. $0 \, 10$ içinde kod $s$'nin bir bitini duyurur ve program önce biter, bu yüzden $D$'nin çıktısı yoktur.
3. Boş programda, $C(x) > 0$ olan sabit bir $x$ dizgisini yazdıran bir $M$ makinesi için $C_M(x) = 0 < C(x)$ olur.
:::

::: answer chk:kolm-incompressible
1. En çok $2^{15} - 1 = 32\,767$, yani uzunluğu $15$'ten küçük betimlemelerin sayısı.
2. Her $n$ için $C(x) \ge n$ olan bir dizgi vardır.
3. $k = \mathrm{num}(s)$ kopyalı bir $0 \, \hat{s} \, u$ programının uzunluğu $2 + 2 \lfloor \log_2(k + 1) \rfloor + n/k$'dır. Bu uzunluk $k = 2$ için $4 + n/2$, $k \ge 3$ için en az $6 + n/k$, $k \ge 7$ için en az $8 + n/k$ olur. Her $n \le 9$ ve $n$'nin her böleni $k$ için bu uzunluk en az $n$'dir.
:::

::: answer chk:kolm-uncomputable
1. $B$'nin tam olduğu iddiasında: tanımsız bir $g(x)$, aramanın sonsuza kadar takılıp kalmasına yol açardı.
2. Evet. En çok $31$ dizgi için $C(x) < 5$ olur, bu yüzden sonlu bir tablo onu hesaplar. Sınırlıdır, bu yüzden bir çelişki yoktur.
3. İkisi de değil. Tümleyeni @prop:kolm-from-above gereğince h.s.'dir. Kendisi de h.s. olsaydı karar verilebilir olurdu (@thm:cenum-complement). Karar verilebilir olsaydı, sıkıştırılamaz dizgilerden oluşan sonsuz bir h.s. küme olurdu ve bu @exr:kolm-immune ile çelişirdi.
:::

::: answer chk:kolm-chaitin
1. İlk paragrafta: $T$, $\mathsf{Q}$'nun ispatladığını ispatlar.
2. İspatlayabilir. Teorem $L < L_T$ için bir şey söylemez.
3. İspat, $M_T$'nin $\mathrm{str}(L_T)$ üzerinde sonsuza kadar çalıştığını gösterir: bulacağı bir teorem yoktur.
:::

::: answer chk:kolm-prefix
1. Evet. Toplam $\frac{1}{2} + \frac{1}{4} + \frac{1}{8} + \frac{1}{8} = 1$'dir.
2. Her $p$ için $M_e(p) = p$ ise $U$, $\hat{e} \, 0$ ve $\hat{e} \, 00$ üzerinde durur.
3. Madde 1, $r = a < \Omega_M$ ister. $\Omega_M = a$ ise aşamalar sonsuza kadar $a$'nın altında kalabilir.
:::

::: answer chk:kolm-uses
1. O zaman her $n$ için yaklaşık $2k \log_2 \log_2 n$ bitlik bir betimleme vardır ve bu, $\mathrm{str}(n)$'den çok daha kısadır.
2. O zaman kesim $0$'lar bloğuna düşer, bu yüzden yapıştırılan kelime $x \, 0^{2n} \, y^R$ olur ve $y \ne x$ iken palindrom değildir.
3. Hayır. $\pi$'nin basamakları `compress/flate`'i yener ama $C$ değerleri küçüktür.
:::

## Alıştırmalar

::: solution exr:kolm-zeros
$M(p) = 0^{\mathrm{num}(p)}$ makinesi, $\mathrm{str}(n)$ üzerinde $0^n$ yazdırır, bu yüzden $C_M(0^n) = \lfloor \log_2(n + 1) \rfloor$ olur. @thm:kolm-invariance teoremini uygulayın. `DescribeD`, $0 \, 1110001 \, 00$ programıyla $C_D(0^{16}) = 10$ verir: sekiz tane $00$ kopyası.
:::

::: solution exr:kolm-count-short
Uzunluğu $k$ olan $2^k$ dizgi vardır, bu yüzden $1 + 2 + \dots + 2^{n - 1} = 2^n - 1$ dizginin uzunluğu $n$'den küçüktür ve $2^{n + 1} - 1$ dizginin uzunluğu en çok $n$'dir.
:::

::: solution exr:kolm-go-program
```go file=examples/F5/kolm/pattern/main.go region=program
package main

import (
    "fmt"
    "strings"
)

func main() { fmt.Print(strings.Repeat("01", 4096)) }
```

Bu dosya $98$ bayt, yani $784$ bittir; buna karşılık $C_D = 28$'dir ve `compress/flate` $8 \cdot 14 = 112$ bit verir. Go araç zinciri, $D$ ve açıcı birer makinedir, bu yüzden @thm:kolm-invariance teoremi her uzunluğu, kendi sabitiyle birlikte $C$ için bir sınıra çevirir.
:::

::: solution exr:kolm-reverse
@prop:kolm-upper önermesinin 2. maddesini $f(x) = x^R$ için uygulayın. $(x^R)^R = x$ olduğundan aynı sınır ters yönde de geçerlidir.
:::

::: solution exr:kolm-double
@prop:kolm-upper önermesinin 2. maddesini $f(x) = xx$ için uygulayın.
:::

::: solution exr:kolm-half
$n \ge 1$ için @thm:kolm-incompressible teoreminde $c = 1$ alın: en az $2^n - 2^{n - 1} + 1 = 2^{n - 1} + 1$ dizgi için $C(x) \ge n - 1$ olur. $n = 0$ için tek dizgi olan $\varepsilon$ bu koşulu sağlar.
:::

::: solution exr:kolm-not-monotone
$x$, uzunluğu $m$ olan sıkıştırılamaz bir dizgi olsun ve $y = 0^{m + 1}$ alın. O zaman @exr:kolm-zeros gereğince $C(y) \le \log_2(m + 2) + c$ olur ve bu, yeterince büyük $m$ için $m \le C(x)$'ten küçüktür.
:::

::: solution exr:kolm-prefix-code
Bir okuyucu, bulabileceği bir yerde biten $\widehat{\ell}$'yi çözer ve sonra $\ell$ bit okur. $d(n)$, $d(n')$'nin öneki ise, kodlar önek içermeyen bir küme oluşturduğundan uzunlukları kodlayan iki kod aynıdır, yani $\ell = \ell'$ ve $\mathrm{str}(n) = \mathrm{str}(n')$ olur. Uzunluk $2 \lfloor \log_2(\ell + 1) \rfloor + 1 + \ell$'dir ve $\ell \le \log_2(n + 1)$'dir.
:::

::: solution exr:kolm-pair
$M$, önce $\widehat{m}$'yi, sonra $m$ bitlik $p$'yi okusun ve geri kalanı $q$ olarak alsın. $U(p) \, U(q)$ yazdırsın. $p$ ve $q$, $x$ ile $y$'nin en kısa betimlemeleri ise programın uzunluğu $C(x) + C(y) + 2 \lfloor \log_2(C(x) + 1) \rfloor + 1$ olur. @thm:kolm-invariance teoremini uygulayın.
:::

::: solution exr:kolm-k-upper
$M$, $\widehat{\ell}$'yi ve sonra $\ell$ bitlik $u$'yu okusun, $u$'yu yazdırsın ve başka her dizgide çıktı vermesin. @exr:kolm-prefix-code gereğince tanım kümesi önek içermeyen bir kümedir ve $K_M(x) = |x| + 2 \lfloor \log_2(|x| + 1) \rfloor + 1$ olur. @sec:kolm-prefix kısmındaki $K$'nın değişmezliğini uygulayın.
:::

::: solution exr:kolm-immune
$A$'nın sıkıştırılamaz dizgilerden oluşan sonsuz bir h.s. küme olduğunu varsayın. $B$, $p$ üzerinde $L = \mathrm{num}(p)$ alsın, $A$'yı listelesin ve $|x| > L$ olan ilk üyeyi $x$ olarak yazdırsın. O zaman $B$ tamdır ve $L < |x| \le C(x) \le \log_2(L + 1) + c_B$ olur. Bu, yeterince büyük $L$ için bozulur. $\{ x : C(x) < |x| \}$ kümesi @prop:kolm-from-above gereğince h.s.'dir ve tümleyeni @thm:kolm-incompressible gereğince sonsuzdur.
:::

::: solution exr:kolm-partial
$g$'nin tanım kümesinde sınırsız olduğunu varsayın. $B$, $p$ üzerinde $L = \mathrm{num}(p)$ alsın, $g$'yi bütün dizgilerde dönüşümlü yürütmeyle (@alg:halt-dovetail) çalıştırsın ve $g(x) > L$ olan ilk bulunan $x$'i yazdırsın. O zaman $B$ tamdır ve @thm:kolm-uncomputable teoreminin ispatı bir çelişki verir.
:::

::: solution exr:kolm-kraft-converse
$c_i = \sum_{j < i} 2^{-\ell_j}$ olsun ve $p_i$, $c_i$'nin ilk $\ell_i$ ikili basamağı olsun. @prop:grd-kraft önermesindeki gibi hiçbir $p_i$ bir başkasının öneki değildir. Toplam sonlu olduğundan $\ell_i$ değerleri sınırsızdır. Bu yüzden $M$, $p$ üzerinde $\ell_i > |p|$ olana kadar $p_0, p_1, \dots$ değerlerini hesaplar, $p = p_i$ ise $\mathrm{str}(i)$ yazdırır, aksi hâlde sonsuza kadar çalışır.
:::

::: solution exr:kolm-omega-degree
$K \le_T A$: @sec:kolm-prefix kısmındaki $g$ ile, $e \in K$ ancak ve ancak $V$, $\widehat{g(e)}$ üzerinde duruyorsa geçerlidir. @thm:kolm-omega-halting teoreminin 3. maddesi bunu $\Omega$'nın ilk $|\widehat{g(e)}|$ bitinden karara bağlar. $A \le_T K$: $\Omega$ irrasyonel olduğundan ve $\Omega_{V, s}$, $\Omega$'ya doğru arttığından, $\Omega_{V, s}$'nin ilk $i$ biti yeterince büyük her $s$ için $\Omega$'nınkilerle aynıdır. Yani $A$ limitte hesaplanabilirdir ve @thm:ahier-limit ile @prop:ahier-empty-jump gereğince $A \le_T \emptyset' \equiv_T K$ olur.
:::

::: solution exr:kolm-kolmogorov1965
Kombinatoryal: $A$ sonlu bir küme ise $A$'nın bir elemanı $\log_2 |A|$ bit taşır. Olasılıksal: bir rastgele değişkenin Shannon entropisi. Algoritmik: en uygun yöntem için nesneye ait en kısa programın uzunluğu. Kolmogorov üçüncüsünü tercih eder, çünkü tek bir nesneyi ölçer ve bir olasılık dağılımına ihtiyaç duymaz.
:::

::: solution exr:kolm-chaitin1974
Chaitin bir biçimsel sistemi, teoremlerini listeleyen bir programın büyüklüğüyle ölçer. $n$ büyüklüğündeki bir sistem “$C(x) > L$” önermesini yalnızca $L < n + c$ için ispatlar ve $c$ sistemden bağımsızdır. Metinde $L_T$, $M_T$'nin bir indisi $e$ için $c_T = |\hat{e}|$'yi yaklaşık $\log_2 c_T$ kadar aşar.
:::

::: solution exr:kolm-compute
1. Örüntü, $\pi$ ve yazı tura atışları için $(C_D, 8 \cdot \text{flate})$ ikilileri, $n = 64$ için $(14, 72)$, $(65, 120)$, $(65, 112)$ ve $n = 8192$ için $(28, 112)$, $(8193, 8272)$, $(8193, 8272)$'dir. $D$ her seferinde kazanır: düz yazımı yalnızca bir bit fazladır, `compress/flate` ise başlık ekler.
2. Her sayım kendi sınırının altındadır. $n \le 9$ için `Count(n, 0)` sıfırdır (@chk:kolm-incompressible).
3. $\Omega_{H, s}$, $3/4$'e ilk olarak $s = 3$'te, $7/8$'e $s = 7$'de ulaşır.
:::

::: solution exr:kolm-lean
```lean
example (n : ℕ) : ∑ k ∈ Finset.range n, 2 ^ k < 2 ^ n := by
  rw [Nat.geomSum_eq (le_refl 2) n]
  have h : 1 ≤ 2 ^ n := Nat.one_le_two_pow
  omega
```

`Nat.geomSum_eq` toplamı $(2^n - 1)/(2 - 1)$ biçimine çevirir ve `omega` işi $1 \le 2^n$ ile bitirir. Bu, @sec:kolm-incompressible kısmının başındaki sayımdır: $n$'den kısa program sayısı, uzunluğu $n$ olan dizgilerin sayısından azdır.
:::
