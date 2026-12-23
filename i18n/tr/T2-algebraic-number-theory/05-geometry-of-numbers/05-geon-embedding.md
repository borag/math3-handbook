---
title: "Kanonik gömme"
source: content/T2-algebraic-number-theory/05-geometry-of-numbers/05-geon-embedding.md
source_hash: "d09d9873"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $K$, derecesi $n$ ve imzası $(r_1, r_2)$ olan bir sayı cismi olsun (@def:nfld-signature). $K$'nin bütün gömmelerini aynı anda kullanıyoruz. $\sigma_1, \dots, \sigma_{r_1}$ gerçek gömmeler olsun. Her karmaşık gömme çiftinden birini seçin ve seçilenlere $\sigma_{r_1+1}, \dots, \sigma_{r_1+r_2}$ deyin. O zaman bütün gömmeler $\sigma_1, \dots, \sigma_{r_1+r_2}$ ve $\bar\sigma_{r_1+1}, \dots, \bar\sigma_{r_1+r_2}$ eşlenikleridir.

::: definition def:geon-embedding (Kanonik gömme)
$K$ **sayı cisminin kanonik gömmesi** (canonical embedding of a number field), şu $j_K \colon K \to \mathbb{R}^n$ dönüşümüdür:
$$ j_K(\alpha) = \bigl( \sigma_1(\alpha), \dots, \sigma_{r_1}(\alpha), \operatorname{Re}\sigma_{r_1+1}(\alpha), \operatorname{Im}\sigma_{r_1+1}(\alpha), \dots, \operatorname{Re}\sigma_{r_1+r_2}(\alpha), \operatorname{Im}\sigma_{r_1+r_2}(\alpha) \bigr) . $$
:::

::: lean def:geon-embedding
:::

Koordinatların sayısı $r_1 + 2r_2 = n$'dir. Dönüşüm toplamsaldır ve birebirdir. Gömmelerin başka bir sırası koordinatları permüte eder, bir çiftte başka bir seçim ise bir sanal kısmın işaretini değiştirir. Bunların hiçbiri bir hacmi değiştirmez.

$\mathbb{R}^n$'nin bir noktasını, $x_i$'ler gerçek ve $z_k$'ler karmaşık olmak üzere $(x_1, \dots, x_{r_1}, z_1, \dots, z_{r_2})$ olarak yazıyoruz; burada $z_k$ iki gerçek koordinatın yerini tutar. @eq:nfld-trace-norm gereğince $\alpha$'nın normu, $j_K(\alpha) = (x_1, \dots, z_{r_2})$ noktasının bir fonksiyonudur. Bir çiftin iki gömmesi $z_k\bar z_k$ çarpanını verir, dolayısıyla şu geçerlidir:
$$ \operatorname{N}(\alpha) = x_1 \cdots x_{r_1} \, \lvert z_1 \rvert^2 \cdots \lvert z_{r_2} \rvert^2 . $$ {#eq:geon-norm}

::: theorem thm:geon-covolume (İdealler kafestir)
$\mathfrak{a}$, $\mathcal{O}_K$'nin sıfırdan farklı bir ideali olsun. O zaman $j_K(\mathfrak{a})$, $\mathbb{R}^n$'de bir kafestir ve şu geçerlidir:
$$ \operatorname{covol}(j_K(\mathfrak{a})) = 2^{-r_2}\sqrt{\lvert d_K \rvert} \cdot \operatorname{N}\mathfrak{a} . $$
Özel olarak $\operatorname{covol}(j_K(\mathcal{O}_K)) = 2^{-r_2}\sqrt{\lvert d_K \rvert}$'dir.
:::

::: proof
Bir değişmeli grup olarak $\mathfrak{a}$ serbesttir ve bir $\alpha_1, \dots, \alpha_n$ tabanı vardır (@cor:nfld-ideal-rank). $A$, sütunları $j_K(\alpha_1), \dots, j_K(\alpha_n)$ olan gerçek matris olsun. $j_K(\mathfrak{a})$ grubunu bu sütunlar üretir. Demek ki $\lvert\det A\rvert$'nın teoremdeki sayı olduğunu göstermeliyiz. Bu sayı $0$ değildir ve o zaman sütunlar $\mathbb{R}^n$'nin bir tabanıdır.

$M$, $K$'nin $n$ gömmesinden her $\sigma$ için bir $(\sigma(\alpha_1), \dots, \sigma(\alpha_n))$ satırı olan karmaşık matris olsun. Gerçek bir gömme $M$'de ve $A$'da aynı satırı verir. Bir çift, $M$'nin iki $z$ ve $\bar z$ satırını ve $z = x + iy$ olmak üzere $A$'nın iki $x$ ve $y$ satırını verir. $\bar z$ satırını $z$ satırına ekleyin. $2x$ ve $\bar z = x - iy$ satırlarını elde ederiz. Birincinin yarısını ikinciden çıkarın; bu, $2x$ ve $-iy$'yi verir. Bu adımlar determinantı değiştirmez. Demek ki her çift bir $-2i$ çarpanı verir ve şu geçerlidir:
$$ \det M = \pm(-2i)^{r_2}\det A, \qquad \lvert\det A\rvert = 2^{-r_2}\lvert\det M\rvert . $$ {#eq:geon-det}

@prop:nrmd-square gereğince $(\det M)^2$, $\alpha_1, \dots, \alpha_n$'nin diskriminantıdır. $\omega_1, \dots, \omega_n$ bir tam taban ve $\alpha_k = \sum_l c_{kl}\omega_l$ olsun. O zaman diskriminant @prop:nrmd-change gereğince $\det(c_{kl})^2d_K$'dir ve @prop:idfn-norm-determinant gereğince $\lvert\det(c_{kl})\rvert = \operatorname{N}\mathfrak{a}$'dır. Demek ki $\lvert\det M\rvert = \sqrt{\lvert d_K\rvert} \cdot \operatorname{N}\mathfrak{a}$ olur.
:::

::: lean thm:geon-covolume
:::

Demek ki Bölüm 2'nin izlerle tanımladığı diskriminantın karekökü, $2$'nin bir kuvveti farkıyla bir hacimdir. $\mathcal{O}_K$ için @eq:geon-det eşitliğinin karesi $d_K = (-4)^{r_2}(\det A)^2$'dir. Bu, $d_K$'nin işaretinin $(-1)^{r_2}$ olduğunu yeniden gösterir.

::: example ex:geon-covolumes (Üç tam sayılar halkası)
1. $K = \mathbb{Q}(\sqrt2)$ için $j_K(1) = (1, 1)$ ve $j_K(\sqrt2) = (\sqrt2, -\sqrt2)$ vektörleri $j_K(\mathcal{O}_K)$'nin bir tabanıdır. Determinant $-2\sqrt2$'dir ve eş hacim $\sqrt8 = \sqrt{d_K}$'dir. Bu, @fig:nfld-real-dense şeklinin alt kısmıdır.
2. $K = \mathbb{Q}(\sqrt{-5})$ için taban $(1, 0)$, $(0, \sqrt5)$'tir. $\sqrt5$ eş hacmi, teoremin $r_2 = 1$ ile söylediği gibi $\frac12\sqrt{20}$'dir.
3. $\theta = \sqrt[3]2$ ile $K = \mathbb{Q}(\theta)$ için $\mathcal{O}_K = \mathbb{Z}[\theta]$ ve $d_K = -108$'dir (@sec:nrmd-finding). Kafes $\mathbb{R} \times \mathbb{C} = \mathbb{R}^3$'tedir ve eş hacmi $\frac12\sqrt{108} = 3\sqrt3 = 5.19\ldots$'dur.
:::

::: pitfall pit:geon-normalization ($2^{-r_2}$ çarpanı)
Bazı kitaplar $\mathbb{C}$'yi $\mathbb{R}^2$ ile başka bir biçimde özdeşleştirir ya da her karmaşık koordinattaki alanı $2$ ile çarpar. [@neukirch1999, Bölüm I] içinde hacim bizimkinin $2^{r_2}$ katıdır, dolayısıyla $\mathcal{O}_K$'nin oradaki eş hacmi $\sqrt{\lvert d_K \rvert}$'dir. Dışbükey kümelerin hacimleri aynı çarpanı alır. Demek ki Minkowski teoremi her iki durumda da aynı elemanları verir, ama iki kitabın hacimleri birbirine karıştırılmamalıdır.
:::

@fig:geon-real-field, $\mathbb{Q}(\sqrt2)$'nin kafesini $0$ çevresindeki bir kareyle gösterir. Karenin üzerinde $\lvert x \rvert + \lvert y \rvert$ toplamı sınırlıdır, dolayısıyla $\lvert xy \rvert$ çarpımı da sınırlıdır. Bu, sıradaki kısmın fikridir.

::: figure fig:geon-real-field {fig=t2-geon-real-field width=0.68}
$\alpha'$, $\alpha$'nın eşleniği olmak üzere, düzlemin $(\alpha, \alpha')$ noktaları olarak $\mathbb{Q}(\sqrt2)$'nin tam sayıları. $\lvert x \rvert + \lvert y \rvert \leq t$ karesinin alanı $2t^2 = 4\sqrt8$'dir, dolayısıyla $0$'dan başka bir kafes noktası içermek zorundadır. $\pm(1, 1)$'i içerir. Kare $xy = \pm t^2/4$ eğrilerinin arasındadır, dolayısıyla noktalarının normunun mutlak değeri en çok $\sqrt2$'dir.
:::

::: check chk:geon-embedding
1. $K = \mathbb{Q}(i)$ için $j_K$'yi yazın ve $(2 + i)$ idealinin eş hacmini bulun.
2. $K = \mathbb{Q}(\sqrt{-3})$ ve $K = \mathbb{Q}(\sqrt5)$ için $j_K(\mathcal{O}_K)$'nin eş hacmini bulun.
3. $K = \mathbb{Q}(\zeta_5)$ cisminin diskriminantı $125$'tir. $r_1$'i, $r_2$'yi ve $j_K(\mathcal{O}_K)$'nin eş hacmini bulun.
:::
