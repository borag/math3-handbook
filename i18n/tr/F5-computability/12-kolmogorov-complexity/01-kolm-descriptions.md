---
title: Kısa betimlemeler
source: content/F5-computability/12-kolmogorov-complexity/01-kolm-descriptions.md
source_hash: "0163c297"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dizgiyi yazdıran program, o dizginin bir betimlemesidir. Bu kısımda dizgileri, makineleri ve en kısa betimlemenin uzunluğunu belirliyoruz ve makine seçiminin yalnızca bir sabit farkıyla önemli olduğunu gösteriyoruz.

## Dizgiler ve makineler

Dizgi, $\{ 0, 1 \}$ üzerinde sonlu bir kelimedir ve $|x|$ onun uzunluğudur. Dizgileri önce uzunluğa göre, sonra ikili sayıların sırasına göre sıralarız: $\varepsilon, 0, 1, 00, 01, \dots$. $n$ numaralı dizgi $\mathrm{str}(n)$'dir, yani $n + 1$'in ikili basamaklarından baştaki $1$ atılmış hâlidir. Böylece $\mathrm{str}(4) = 01$ olur, çünkü $5$ ikili düzende $101$'dir. Tersi $\mathrm{num}(x)$'tir, yani $1x$ ikili sayısının $1$ eksiğidir. $k$ uzunluğunda $2^k$ dizgi vardır ve $|\mathrm{str}(n)| = \lfloor \log_2(n + 1) \rfloor$.

Şeritten okunan bir program, parçalarının nerede bittiğini bilmelidir. Bir $s$ dizgisi için $\hat{s} = 1^{|s|} \, 0 \, s$ olsun; uzunluğu $2|s| + 1$'dir. Okuyucu ilk $0$'a kadar olan $1$'leri sayar, sonra o kadar bit okur. Bu yüzden hiçbir $\hat{s}$, başka bir $\hat{t}$'nin öz öneki değildir ve $\hat{s} \, p$ dizgisi yalnızca tek bir biçimde $s$ ile $p$'ye ayrılır. Bir $e$ sayısı için $\hat{e}$, $\mathrm{str}(e)$'nin kodunu gösterir.

::: definition def:kolm-complexity (Makine, karmaşıklık)
*Makine*, dizgilerden dizgilere giden kısmi hesaplanabilir bir $M$ fonksiyonudur; yani hesaplanabilir bir $f \colon \mathbb{N} \rightharpoonup \mathbb{N}$ için $M(p) = \mathrm{str}(f(\mathrm{num}(p)))$ olur. $M(p) = x$ olduğunda $p$ dizgisine $x$'in bir *$M$-betimlemesi* denir. $x$'in $M$ için karmaşıklığı
$$ C_M(x) = \min \{ |p| : M(p) = x \}, $$
değeridir; $x$'in hiç $M$-betimlemesi yoksa değer $\infty$'dur. $M_e(p) = \mathrm{str}(\varphi_e(\mathrm{num}(p)))$ olsun ve $U(\hat{e} \, p) = M_e(p)$ olsun; $U$, bu biçimde olmayan dizgilerde tanımsızdır. $x$'in **Kolmogorov karmaşıklığı** (Kolmogorov complexity) $C(x) = C_U(x)$ değeridir.
:::

::: lean def:kolm-complexity
:::

Her makine bir $e$ için $M_e$'dir, bu yüzden $U$ her makineyi çalıştırır. $U$ bir makinedir, çünkü evrensel fonksiyon hesaplanabilirdir (@thm:halt-universal): $q$ girdisinde $q$'nun başından $\hat{e}$'yi okuyun, sonra geri kalan üzerinde $e$ programını çalıştırın. Her dizginin bir $U$-betimlemesi vardır, bu yüzden $C(x)$ bir sayıdır.

## Küçük bir betimleme dili

$D$ makinesinin iki tür programı vardır. $1u$ programı $u$'yu yazdırır. $0 \, \hat{s} \, u$ programı $u$'yu $\mathrm{num}(s)$ kez tekrarlayarak yazdırır. Diğer programların çıktısı yoktur. Go'da `RunD` bu makinedir ve `DescribeD` en kısa $D$-betimlemesini bulur: ya $1x$ biçimindeki düz yazım, ya da $x = u^k$ olan her $u$ bloğu için $u$'nun tekrarı.

::: algorithm alg:kolm-upper ($C$ için üst sınırlar)
Girdi: $n$ uzunluğunda bir $x$ dizgisi.

1. $p = 1x$ olsun.
2. $n$'nin, $x$'in ilk $d$ biti $u$ için $x = u^{n/d}$ olan her böleni $d$ için: $q = 0 \, \widehat{n/d} \, u$ dizgisi $p$'den kısaysa $p \leftarrow q$ yapın.
3. $x$'in en kısa $D$-betimlemesi olan $p$'yi döndürün. İkinci bir sınır, `compress/flate`'in $x$'ten ürettiği bayt sayısının $8$ katıdır (@sec:kolm-uses).
:::

@fig:kolm-opening içindeki $(01)^{32}$ örüntüsü için sayım $k = 32$'dir, $\mathrm{str}(32) = 00001$ ve $\widehat{32} = 11111000001$ olur; böylece $0 \, \widehat{32} \, 01$ programı $1 + 11 + 2 = 14$ bittir. $\pi$'nin basamakları ve yazı tura sonuçları, $k \ge 2$ için $u^k$ biçiminde değildir; bu yüzden en kısa $D$-betimlemeleri $65$ bitlik düz yazımlardır. $C_D$, @alg:kolm-upper ile hesaplanabilir, ama yalnızca tek bir örüntü türünü görür.

## Değişmezlik teoremi

Daha iyi bir makine daha çok örüntü bulur. $U$ makinesi, bir sabit farkıyla her makine kadar iyidir.

::: theorem thm:kolm-invariance (Değişmezlik teoremi)
Her $M$ makinesi için, öyle bir $c_M$ sabiti vardır ki her $x$ dizgisi için $C(x) \le C_M(x) + c_M$ olur. $e$, $M$'nin bir indisi ise $c_M = |\hat{e}| = 2 \lfloor \log_2(e + 1) \rfloor + 1$ alınabilir.
:::

::: proof
$M = M_e$ olsun. $M(p) = x$ ise $U(\hat{e} \, p) = M_e(p) = x$ olur ve $|\hat{e} \, p| = |\hat{e}| + |p|$'dir. $p$'yi $C_M(x)$ uzunluğunda alın.
:::

::: lean thm:kolm-invariance
:::

Bu, **değişmezlik teoremi**dir (invariance theorem). Sabit $M$'ye ve $U$'ya bağlıdır, $x$'e bağlı değildir. Başka bir numaralandırmadan aynı biçimde kurulan bir $U'$ makinesi de teoremi sağlar; dolayısıyla bir $c$ sabiti için ve tüm $x$ için $|C_U(x) - C_{U'}(x)| \le c$ olur. $C$ hakkındaki “bir toplamsal sabit farkıyla” ifadeleri bu seçime bağlı değildir. @fig:kolm-invariance içindeki resim ispatı gösterir.

::: figure fig:kolm-invariance {fig=f5-kolm-invariance width=0.9}
Değişmezlik teoreminin ispatı. $x$'in $M_e$ makinesi için bir $p$ betimlemesi, $x$'in $U$ için $\hat{e} \, p$ betimlemesine dönüşür. Maliyet $|\hat{e}|$ bittir ve her $x$ için aynıdır.
:::

::: proposition prop:kolm-upper (Üst sınırlar)
1. Öyle bir $c$ sabiti vardır ki her $x$ için $C(x) \le |x| + c$ olur.
2. Dizgilerden dizgilere giden her hesaplanabilir $f$ için, öyle bir $c_f$ sabiti vardır ki her $x$ için $C(f(x)) \le C(x) + c_f$ olur.
:::

::: proof
1. @thm:kolm-invariance teoremini, $C_M(x) = |x|$ olan $M(p) = p$ makinesine uygulayın.
2. $M(p) = f(U(p))$ olsun. O zaman $M$ bir makinedir ve $x$'in bir $U$-betimlemesi olan $p$, $f(x)$'in bir $M$-betimlemesidir. Böylece $C_M(f(x)) \le C(x)$ olur ve @thm:kolm-invariance iddiayı verir.
:::

::: lean prop:kolm-upper
:::

Madde 1 ve $D$ için @thm:kolm-invariance gereğince $C(x) \le \min(|x|, C_D(x)) + c$ olur. $x = (01)^k$ için bu, $C(x) \le 2 \log_2(k + 1) + c'$ verir; bu değer $|x| = 2k$'nın çok altındadır.

::: check chk:kolm-descriptions
1. $\mathrm{str}(10)$'u, $\mathrm{num}(110)$'u ve $s = 110$ için $\hat{s}$ kodunu hesaplayın.
2. $D$ makinesi $0 \, 100 \, 1$ ve $0 \, 10$ girdilerinde ne yazdırır?
3. Değişmezlik teoremi neden sabitsiz olarak $C(x) \le C_M(x)$ vermez?
:::
