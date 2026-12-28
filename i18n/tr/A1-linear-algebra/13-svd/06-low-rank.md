---
title: Daha düşük rankla en iyi yaklaşım
source: content/A1-linear-algebra/13-svd/06-low-rank.md
source_hash: "820c04b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:reading-the-svd kısmındaki $A_k$ kısmi toplamları, $A$'nın en büyük $k$ parçasını tutar. Bu kısmın teoremi, rankı $k$ olan hiçbir başka matrisin $A$'ya daha yakın olmadığını söyler. Tekil değer ayrışımının veriyi sıkıştırmak için kullanılmasının nedeni budur: verilen bir boyut için en iyi özeti bulur.

::: theorem thm:eckart-young (Eckart ve Young)
$A$'nın indirgenmiş tekil değer ayrışımı @eq:svd-reduced olsun ve $k < r$ için $A_k = \sigma_1\mathbf{u}_1\mathbf{v}_1^{\mathsf T} + \dots + \sigma_k\mathbf{u}_k\mathbf{v}_k^{\mathsf T}$ olsun. Aynı boyutta ve $\operatorname{rank} B \le k$ olan her $B$ matrisi için,
$$ \lVert A - B \rVert \ge \lVert A - A_k \rVert = \sigma_{k+1} \qquad\text{ve}\qquad \lVert A - B \rVert_F \ge \lVert A - A_k \rVert_F = \sqrt{\sigma_{k+1}^2 + \dots + \sigma_r^2} . $$ {#eq:eckart-young}
:::

::: lean thm:eckart-young
:::

Önce iki eşitliğe bakalım. $A - A_k = \sigma_{k+1}\mathbf{u}_{k+1}\mathbf{v}_{k+1}^{\mathsf T} + \dots + \sigma_r\mathbf{u}_r\mathbf{v}_r^{\mathsf T}$ farkı, $\sigma_{k+1}, \dots, \sigma_r$ tekil değerleriyle kendisi de bir indirgenmiş tekil değer ayrışımı biçimindedir. Bu yüzden @thm:norm-sigma her iki normu da verir. Asıl iş iki eşitsizliktedir.

::: proof
*Spektral norm.* $B$'nin rankı en çok $k$ olsun. @thm:rank-nullity gereğince $B$'nin sıfır uzayının boyutu en az $n - k$'dir. $\mathbf{v}_1, \dots, \mathbf{v}_{k+1}$ vektörlerinin gerdiği $S$ uzayının boyutu $k + 1$'dir. İki boyutun toplamı $n$'den büyüktür, bu yüzden $N(B)$ ile $S$'nin ortak bir birim $\mathbf{x}$ vektörü vardır. $c_1^2 + \dots + c_{k+1}^2 = 1$ olmak üzere $\mathbf{x} = c_1\mathbf{v}_1 + \dots + c_{k+1}\mathbf{v}_{k+1}$ yazalım. O zaman $B\mathbf{x} = \mathbf{0}$ olur ve $\sigma_i c_i \mathbf{u}_i$ vektörleri ortogonaldir, dolayısıyla
$$ \lVert (A - B)\mathbf{x} \rVert^2 = \lVert A\mathbf{x} \rVert^2 = \sigma_1^2c_1^2 + \dots + \sigma_{k+1}^2c_{k+1}^2 \ge \sigma_{k+1}^2(c_1^2 + \dots + c_{k+1}^2) = \sigma_{k+1}^2 . $$
Böylece $\lVert A - B \rVert \ge \sigma_{k+1}$ bulunur. $i > r$ için $\sigma_i = 0$ alırsak bu gerekçe her $k$ için geçerlidir.

*Frobenius normu.* Aşağıdaki lemmayı $X = A - B$, $Y = B$ ve $j = k + 1$ ile kullanırız. $\operatorname{rank} B \le k$ olduğundan $\sigma_{k+1}(B) = 0$ olur ve lemma her $i$ için $\sigma_{i+k}(A) \le \sigma_i(A - B)$ verir. Kareleri toplarsak,
$$ \lVert A - B \rVert_F^2 = \sum_{i \ge 1} \sigma_i(A - B)^2 \ge \sum_{i \ge 1} \sigma_{i+k}(A)^2 = \sigma_{k+1}^2 + \dots + \sigma_r^2 . $$
:::

Lemma Weyl'e aittir. Burada $\sigma_i(X)$, $X$'in $i$ numaralı tekil değeridir ve $i$ tekil değer sayısından büyükse $\sigma_i(X) = 0$ olur.

::: lemma lem:weyl-singular (Weyl eşitsizliği)
Aynı boyutlu $X$ ve $Y$ matrisleri ve tüm $i, j \ge 1$ için,
$$ \sigma_{i+j-1}(X + Y) \le \sigma_i(X) + \sigma_j(Y) . $$
:::

::: proof
$X_{i-1}$ ve $Y_{j-1}$, $X$ ve $Y$'nin tekil değer ayrışımlarının sırasıyla $i - 1$ ve $j - 1$ terimli kısmi toplamları olsun. Toplamlarının rankı en çok $i + j - 2$'dir. @thm:eckart-young teoreminin spektral kısmını $k = i + j - 2$ ile $X + Y$'ye uygularsak ve üçgen eşitsizliğini kullanırsak,
$$ \sigma_{i+j-1}(X + Y) \le \lVert (X + Y) - (X_{i-1} + Y_{j-1}) \rVert \le \lVert X - X_{i-1} \rVert + \lVert Y - Y_{j-1} \rVert = \sigma_i(X) + \sigma_j(Y) . $$
:::

::: lean lem:weyl-singular
:::

Sürekli kullandığımız örnek ve $k = 1$ için hata matrisi, @sec:reading-the-svd kısmındaki ikinci parça olan $\begin{bmatrix} 1.5 & -1.5 \\ -0.5 & 0.5 \end{bmatrix}$ matrisidir. Rankı birdir, bu yüzden iki normu da $\sigma_2 = \sqrt5$ olur. Rankı bir olan hiçbir matris, iki normun hiçbirinde $A$'ya $\sqrt5$'ten daha yakın değildir.

$\sigma_{k+1}/\sigma_1$ ve $\lVert A - A_k \rVert_F/\lVert A \rVert_F$ bağıl hataları, yaklaşımın $A$'nın ne kadarını kaçırdığını gösterir. @fig:eckart-young-error içindeki resim bunları sonraki kısımdaki $128 \times 128$ boyutlu resim için çiziyor. Hata önce hızlı, sonra yavaş düşer. İki eğri de resmin rankı olan $k = 66$'da sıfıra ulaşır.

::: figure fig:eckart-young-error {fig=a1-eckart-young-error width=0.7}
@sec:image-compression kısmındaki $128 \times 128$ boyutlu resmin rankı $k$ olan en iyi yaklaşımının spektral normdaki ($\sigma_{k+1}/\sigma_1$) ve Frobenius normundaki bağıl hataları, $k$'ye karşı. İşaretler, @fig:compression-ranks içindeki ranklar olan $k = 1, 5, 20, 50$ noktalarındadır.
:::

::: pitfall pit:low-rank-entries
Rankı $k$ olan en iyi yaklaşım, iki normda en iyisidir. Verinin değer aralığına uymak zorunda değildir. Sonraki kısımdaki resmin gri değerleri 35 ile 250 arasındadır ama $A_{20}$ yaklaşımının elemanları 282.5'e kadar çıkar. Bu, bir resim dosyasının tutabileceği en büyük değer olan 255'in üstündedir. $A_k$'yi resim olarak yazan bir program, elemanları 0 ile 255 aralığına kırpmalıdır.
:::

Teorem, Frobenius normu için 1907'de Schmidt tarafından integral denklemleri üzerine bir makalede ispatlandı [@schmidt1907] ve 1936'da Eckart ve Young tarafından psikolojik testlerin çözümlenmesi için yeniden bulundu [@eckart1936]. Mirsky 1960'ta teoremi, ortogonal matrislerle değişmeyen bütün normlara genişletti; hikâyeyi Stewart anlatır [@stewart1993].

::: check chk:svd-low-rank
1. Bir matrisin tekil değerleri 10, 3, 1, 0.5'tir. Rankı 2 olan en iyi yaklaşımın hatası iki normda da kaçtır?
2. Rankı 1 olan hiçbir matris, spektral normda $\operatorname{diag}(5, 5)$'e $5$'ten daha yakın olamaz. Neden? En iyi olan tek midir?
3. $\mathbf{u}_i$, $\sigma_i$ ve $\mathbf{v}_i$'yi saklarsanız, $m \times n$ boyutlu bir matrisin rankı $k$ olan yaklaşımı kaç sayı saklar?
:::
