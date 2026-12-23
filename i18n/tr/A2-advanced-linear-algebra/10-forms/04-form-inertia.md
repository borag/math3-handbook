---
title: Sylvester'ın eylemsizlik yasası
source: content/A2-advanced-linear-algebra/10-forms/04-form-inertia.md
source_hash: "02477c71"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## İmza

$\mathbb{R}$ üzerinde @thm:form-orthogonal-basis, her simetrik forma $\operatorname{diag}(d_1, \dots, d_n)$ köşegen matrisini verir. Her $d_k \neq 0$ için $v_k$ vektörünü $\sqrt{|d_k|}$ sayısına bölmek, her elemanı $1$, $-1$ ya da $0$ yapar. @fig:form-congruence içindeki resimde görüldüğü gibi, farklı ortogonal tabanlar farklı $d_k$ sayıları verir. Sylvester yasası, her bir işaretin sayısının bütün ortogonal tabanlarda aynı olduğunu söyler.

::: definition def:form-signature (İmza)
$B$, $n$ boyutlu gerçek bir uzayda simetrik bir çift doğrusal form olsun ve bir ortogonal tabandaki matrisi $\operatorname{diag}(d_1, \dots, d_n)$ köşegen matrisi olsun. $n_+$, $n_-$ ve $n_0$ ile $d_k$ sayılarından pozitif, negatif ve sıfır olanların sayısını gösterelim. $(n_+, n_-)$ ikilisine $B$ formunun, kuadratik formunun ve matrisinin **imza**sı (signature) denir.
:::

::: lean def:form-signature
:::

Tanım ancak bir sonraki teoremden sonra anlam kazanır.

::: theorem thm:form-sylvester (Sylvester'ın eylemsizlik yasası)
$Q$, $n$ boyutlu gerçek bir $V$ uzayında bir kuadratik form olsun ve $v_1, \dots, v_n$, $Q(v_k) = d_k$ olan bir ortogonal taban olsun. O zaman $n_+$, $U$ içindeki her $u \neq 0$ için $Q(u) > 0$ olan $U$ alt uzaylarının en büyük boyutudur. Aynı biçimde $n_-$, $Q$ formunun negatif tanımlı olduğu alt uzayların en büyük boyutudur ve $n_0 = \dim \operatorname{rad} B$ olur. Yani bu üç sayı ortogonal tabana bağlı değildir.
:::

::: proof
Tabanı, $d_1, \dots, d_p > 0$ ve $d_{p+1}, \dots, d_n \le 0$ olacak biçimde sıralayın. $u = \sum_k x_kv_k$ için $Q(u) = \sum_k d_kx_k^2$ olur. $U = \operatorname{span}(v_1, \dots, v_p)$ üzerinde bu değer $u \neq 0$ için pozitiftir, dolayısıyla en büyük boyut en az $p$'dir. Şimdi $Q$ formunun pozitif tanımlı olduğu bir $W$ alt uzayı alın ve $N = \operatorname{span}(v_{p+1}, \dots, v_n)$ olsun. $N$ içindeki her $u$ için $Q(u) = \sum_{k > p} d_kx_k^2 \le 0$ olur. Böylece $W \cap N = 0$ ve
$$ \dim W \le n - \dim N = p . $$
Bu, $n_+$ için iddiayı ispatlar. $n_-$ için bunu $-Q$ formuna uygulayın. Bir ortogonal tabanda radikal, $d_k = 0$ olan $v_k$ vektörleri tarafından gerilir, dolayısıyla $n_0 = \dim \operatorname{rad} B$ olur.
:::

::: lean thm:form-sylvester
:::

@fig:form-sylvester içindeki resim, $x^2 - y^2$ için iki ortogonal taban gösterir. Her birinde $Q > 0$ olan bir vektör ve $Q < 0$ olan bir vektör vardır.

::: figure fig:form-sylvester {fig=a2-form-sylvester width=0.6}
$Q(x, y) = x^2 - y^2$ formunun $Q > 0$ (renkli) ve $Q < 0$ (gri) bölgeleri; bölgeleri $y = \pm x$ izotrop doğruları ayırır. Siyah: standart taban. Renkli: $B$ için ortogonal olan $w_1 = (2, 1)$, $w_2 = (1, 2)$ tabanı; $Q(w_1) = 3$ ve $Q(w_2) = -3$. İki vektör, $y = x$ doğrusuna göre birbirinin yansımasıdır. Her ortogonal tabanın her bölgede bir vektörü vardır.
:::

::: theorem thm:form-real-classification (Kongrüentlik farkıyla gerçek simetrik matrisler) {lean="none: Mathlib has the equivalence of a real quadratic form with a sum of squares with weights 1, minus 1 and 0, but not the matrix form up to congruence"}
Her gerçek simetrik $A$ matrisi, şu biçimdeki tek bir matrise kongrüenttir:
$$ \begin{pmatrix} I_{n_+} & & \\ & -I_{n_-} & \\ & & 0 \end{pmatrix} . $$
Yani iki gerçek simetrik $n \times n$ matris, ancak ve ancak imzaları aynıysa kongrüenttir. Rank, $n_+ + n_-$ sayısıdır.
:::

::: proof
@thm:form-orthogonal-basis ve yukarıdaki ölçekleme böyle bir matris verir. İmzaları farklı olan iki böyle matris, @thm:form-sylvester gereğince kongrüent değildir. Kongrüentlik bir denklik bağıntısıdır, dolayısıyla imzaları aynı olan iki matris aynı normal biçime, dolayısıyla birbirine kongrüenttir.
:::

Böylece gerçek simetrik $n \times n$ matrisler, $n_+ + n_- \le n$ olan her $(n_+, n_-)$ ikilisi için bir tane olmak üzere $(n + 1)(n + 2)/2$ sınıfa ayrılır. @fig:form-signature-table içindeki resim, $n = 3$ için 10 sınıfı gösterir.

::: figure fig:form-signature-table {fig=a2-form-signature-table width=0.7}
Üç değişkenli gerçek kuadratik formların sınıfları; her imza için $(n_+, n_-)$ noktasında bir nokta. Aynı köşegen doğru üzerindeki noktaların $n_+ + n_-$ rankı aynıdır. Renkli: rankı 3 olan dört dejenere olmayan sınıf. Her noktanın etiketi, $(2, 1)$ için $x^2 + y^2 - z^2$ gibi o sınıftan bir formdur.
:::

## İmzayı hesaplamanın üç yolu

İlk yolu spektral teorem verir. Gerçek simetrik bir $A$ matrisi, $O$ ortogonal ve $D$ özdeğerlerin köşegeni olmak üzere $A = ODO^{\mathsf T}$ biçimindedir (@thm:spectral-real). $O^{\mathsf T} = O^{-1}$ olduğundan bu aynı zamanda bir kongrüentliktir. Dolayısıyla $n_+$ ve $n_-$, pozitif ve negatif özdeğerleri, her birini katlılığı kadar sayar. @ex:form-elimination örneğindeki matrisin özdeğerleri $-0.516$, $0.171$ ve $11.34$ olduğundan imzası $(2, 1)$'dir. $1$, $-3$ ve $\frac13$ pivotları çok daha az işle aynı sonucu verir. Bu ikinci yoldur ve karekök ya da yineleme gerektirmez. $\mathbb{Q}$ üzerinde kesin aritmetik, elemanları rasyonel olan bir matrisin kesin imzasını verir.

`Inertia` Go fonksiyonu @alg:form-inertia algoritmasını $\mathbb{Q}$ üzerinde çalıştırır ve pivotların işaretlerini sayar. Testler, mertebesi en çok 12 olan rastgele tam sayı matrisleri için bu sayıları, Bölüm 9'daki Jacobi yönteminden gelen özdeğerlerin işaretleriyle karşılaştırır.

Üçüncü yol, sol üst $k \times k$ blokların $D_k = \det A_k$ öncü esas minörlerini kullanır. Her $D_k \neq 0$ ise onarıma gerek yoktur, pivotlar $D_0 = 1$ olmak üzere $d_k = D_k/D_{k-1}$ olur ve $n_-$, $1, D_1, \dots, D_n$ dizisindeki işaret değişimlerinin sayısıdır (@exr:form-jacobi-minors). Bütün $D_k > 0$ ise bu, A1'deki pozitif tanımlı matrisler testidir (@thm:positive-definite-tests). $A = \begin{pmatrix} a & 1 \\ 1 & c \end{pmatrix}$ için minörler $a$ ve $ac - 1$'dir ve @fig:form-signature-regions bunların verdiği üç bölgeyi gösterir.

::: figure fig:form-signature-regions {fig=a2-form-signature-regions width=0.6}
Matrisi $\begin{pmatrix} a & 1 \\ 1 & c \end{pmatrix}$ olan $ax^2 + 2xy + cy^2$ formunun imzası, $a$ ve $c$ değişkenlerinin bir fonksiyonu olarak. Renkli: $(2, 0)$, pozitif tanımlı. Koyu gri: $(0, 2)$, negatif tanımlı. Beyaz: $(1, 1)$. $ac = 1$ hiperbolü (siyah) üzerinde form dejeneredir; sağ kolda imza $(1, 0)$, sol kolda $(0, 1)$ olur.
:::

@fig:form-signature-regions, imzanın matris bölgeleri üzerinde sabit olduğunu ve yalnızca determinantın sıfır olduğu yerde değiştiğini gösterir. Dejenere olmayan bir formun elemanlarındaki küçük değişiklikler imzasını değiştirmez (@exr:form-signature-stable).

::: check chk:form-inertia
$Q(x) = x_1^2 + 4x_1x_2 + x_2^2 + 2x_3^2$ formunun imzasını simetrik yok etmeyle bulun ve özdeğerlerle kontrol edin.
:::
