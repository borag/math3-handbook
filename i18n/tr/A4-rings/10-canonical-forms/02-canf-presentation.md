---
title: xI - A ile sunum
source: content/A4-rings/10-canonical-forms/02-canf-presentation.md
source_hash: "1d8b7047"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 8, $xI - A$ matrisinin $V_A$ için bir sunum matrisi olduğunu belirtmişti ve ispatı A2'den almıştı (@prop:modh-operator-presentation). Bu kısım aynı sonucu tam dizi diliyle, her $F$ cismi için yeniden ispatlar ve birinci dönüşümün birebir olduğunu da ekler.

$F[x]^n$, $n$ polinomdan oluşan sütunların serbest $F[x]$-modülü olsun ve standart tabanı $e_1, \dots, e_n$ olsun. Bu modül, sabit sütunlardan oluşan $F^n$'yi içerir. $F[x]$ üzerinde $n \times n$ boyutlu bir $M$ matrisi bu modül üzerinde $g \mapsto Mg$ ile etki eder.

::: theorem thm:canf-presentation (Bir operatörün sunumu)
$A$, bir $F$ cismi üzerinde $n \times n$ boyutlu bir matris olsun ve $\varepsilon: F[x]^n \to V_A$, $\varepsilon(e_i) = e_i$ koşulunu sağlayan homomorfizma olsun, yani
$$ \varepsilon(f_1, \dots, f_n) = f_1(A) e_1 + \dots + f_n(A) e_n . $$
O zaman $F[x]$-modüllerinin
$$ 0 \longrightarrow F[x]^n \xrightarrow{\ xI - A\ } F[x]^n \xrightarrow{\ \varepsilon\ } V_A \longrightarrow 0 $$
dizisi tamdır. Dolayısıyla $V_A \cong F[x]^n / (xI - A) F[x]^n$.
:::

::: proof
$F[x]^n$, $e_1, \dots, e_n$ tabanıyla serbest olduğu için $\varepsilon$ vardır ve bir homomorfizmadır (@thm:modh-free-universal). Sabit sütunlar üzerinde birim dönüşümdür, bu yüzden örtendir. Birinci dönüşümün görüntüsü $K = (xI - A) F[x]^n$ olsun.

$K \subseteq \ker \varepsilon$. $xI - A$ matrisinin $j$. sütunu $x e_j - \sum_i a_{ij} e_i$'dir. Bunun görüntüsü $A e_j - \sum_i a_{ij} e_i = 0$'dır, çünkü $\sum_i a_{ij} e_i$, $A$'nın $j$. sütunudur. Demek ki $\varepsilon$, $xI - A$ matrisinin sütunlarını sıfırlar. Bu sütunların gerdiği $K$ alt modülünü de sıfırlar.

$\ker \varepsilon \subseteq K$. Önce her $f \in F[x]^n$ elemanının $K$ alt modülüne göre bir sabit sütuna denk olduğunu gösterelim. Bir $c$ sabit sütunu için $(xI - A)c = xc - Ac$ sütunu $K$ içindedir, yani $xc \equiv Ac$ ve bu yine bir sabit sütundur. $k$ üzerinden tümevarımla $x^k c$, $A^k c$ sabit sütununa denktir. Her $f$, $x^k c$ biçimindeki terimlerin toplamıdır, dolayısıyla bir $c'$ sabit sütunu için $f \equiv c'$ olur. Şimdi $\varepsilon(f) = 0$ olsun. $K \subseteq \ker \varepsilon$ olduğundan $\varepsilon(c') = \varepsilon(f) = 0$ olur. Ama $\varepsilon(c') = c'$ olduğundan $c' = 0$ ve $f \in K$ bulunur.

Birinci dönüşüm birebirdir. $M = xI - A$ ve $\chi_A = \det M$ olsun. $\chi_A$, derecesi $n$ olan monik bir polinomdur, yani $\chi_A \neq 0$. Ek matris, her değişmeli halka üzerinde $\operatorname{adj}(M)\, M = \chi_A I$ eşitliğini sağlar, çünkü bu eşitlik matris elemanlarına göre bir polinom özdeşliğidir (@prop:adjugate). $Mg = 0$ ise $\chi_A g = 0$ olur. $F[x]$ bir tamlık bölgesi olduğundan $g$'nin her elemanı $0$'dır.

Modüller için birinci izomorfizma teoremi (@thm:modh-isomorphism-theorems) $V_A \cong F[x]^n / K$ sonucunu verir.
:::

Teorem, $e_1, \dots, e_n$ vektörlerinin $V_A$'yı ürettiğini söyler. Bunlar arasındaki bağıntılar $x e_j = A e_j$ sütunları ve bunların sonuçlarıdır. Bölümün geri kalanı bu diziye dayandığı için ona bir ad veriyoruz.

::: definition def:canf-operator-presentation (Operatörün sunumu)
$F$ üzerinde $n \times n$ boyutlu bir $A$ matrisi için @thm:canf-presentation içindeki tam dizi, $A$ matrisinin, ya da $T(v) = Av$ operatörünün, sunumudur; böyle bir diziye **operatörün sunumu** (presentation of an operator) denir. Tabanı olan bir $V$ uzayı üzerindeki bir $T$ operatörü için bu, $T$'nin o tabandaki matrisinin sunumudur.
:::

$B = S^{-1} A S$ taban değişimi, sunum matrisini $xI - B = S^{-1}(xI - A)S$ matrisine, yani $F[x]$ üzerinde denk bir matrise dönüştürür. Dolayısıyla modül ve ondan okuduğumuz her şey tabana bağlı değildir. @prop:modh-change-presentation gereğince $xI - A$ matrisine denk her matris de $V_A$ modülünü sunar. Smith normal biçimi de bunlara dahildir.

::: example ex:canf-presentation (Açılıştaki matrisin sunumu)
@ex:canf-module içindeki $A$ matrisi için
$$ xI - A = \begin{pmatrix} x & 0 & -1 \\ 2 & x - 3 & 0 \\ 2 & -2 & x - 1 \end{pmatrix} . $$
Bu matrisi $\mathbb{Q}[x]$ üzerinde indirgiyoruz. $-1$ tersinir elemanını köşeye getirmek için birinci sütunla son sütunun yerini değiştirin. Birinci satırın $x - 1$ katını son satıra, sonra birinci sütunun $x$ katını son sütuna ekleyin. Bu, birinci satırı ve sütunu temizler:
$$ \begin{pmatrix} -1 & 0 & x \\ 0 & x - 3 & 2 \\ x - 1 & -2 & 2 \end{pmatrix} \approx \begin{pmatrix} -1 & 0 & 0 \\ 0 & x - 3 & 2 \\ 0 & -2 & x^2 - x + 2 \end{pmatrix} . $$
Geriye kalan $2 \times 2$ bloğun elemanlarından biri $-2$ tersinir eleman olduğundan elemanlarının en büyük ortak böleni $1$'dir. Determinantı $(x - 3)(x^2 - x + 2) + 4 = x^3 - 4x^2 + 5x - 2$'dir. @prop:snf-minors gereğince Smith normal biçimi şudur:
$$ \operatorname{diag}\big(1,\ 1,\ (x - 1)^2 (x - 2)\big) . $$
Böylece $V_A \cong \mathbb{Q}[x]/(1) \oplus \mathbb{Q}[x]/(1) \oplus \mathbb{Q}[x]/((x - 1)^2(x - 2)) \cong \mathbb{Q}[x]/((x - 1)^2(x - 2))$ bulunur. Bu, $e_3$'ün $V_A$'yı ürettiği @ex:canf-module ile uyumludur. @fig:canf-presentation içindeki resim adımları gösteriyor.
:::

::: figure fig:canf-presentation {fig=a4-canf-presentation width=0.95}
@ex:canf-presentation içindeki $xI - A$ matrisinden Smith normal biçimine ve onun sunduğu modüle. Solda: $-1$ tersinir elemanı boyalı olan $xI - A$. Ortada: iki tersinir eleman ve $(x - 1)^2(x - 2)$ değişmez çarpanıyla Smith normal biçimi. Sağda: $V_A$ modülü; $\mathbb{Q}$ üzerinde $v, Av, A^2 v$ tabanı olan, $\mathbb{Q}[x]$ üzerinde devirli bir modül.
:::

$xI - A$ matrisinin determinantı $\chi_A$'dır. Smith normal biçiminin köşegen elemanlarının çarpımı da bir tersinir eleman çarpanı farkıyla aynıdır. Bu yüzden hiçbir köşegen eleman $0$ değildir ve Smith normal biçimi, derecesi en az $1$ olan monik $d_i$ polinomlarıyla $\operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ biçimindedir. Bu $d_i$ polinomları, A2'deki değişmez çarpanlardır (@def:rcf-invariant-factors).

::: check chk:canf-presentation
1. $A = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ için $V_A$'nın sunum matrisini yazın ve Smith normal biçimini bulun.
2. $A = \begin{pmatrix} 2 & 0 \\ 0 & 3 \end{pmatrix}$ için, $(xI - A) F[x]^2$ alt modülüne göre hangi sabit sütun $x^2 e_1 + x e_2$ sütununa denktir?
3. $xI - A$ biçimindeki bir sunum matrisinin Smith normal biçiminin köşegeninde neden hiçbir zaman sıfır bulunamaz?
:::
