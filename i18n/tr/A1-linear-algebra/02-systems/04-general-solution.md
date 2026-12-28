---
title: Çözüm kümeleri
source: content/A1-linear-algebra/02-systems/04-general-solution.md
source_hash: "e50f0832"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uzayda paralel olmayan iki düzlem bir doğru boyunca kesişir. $x + y + z = 3$ ve $x - y + 3z = 1$ düzlemlerini alın ve genişletilmiş matrislerini satır indirgeyin. $R_2 \to R_2 - R_1$ adımı $(0, -2, 2, -2)$ satırını verir, $R_2 \to -\frac{1}{2}R_2$ adımı onu $(0, 1, -1, 1)$ yapar ve $R_1 \to R_1 - R_2$ adımı 2. sütunu temizler:

$$ \left[\begin{array}{rrr|r} 1 & 1 & 1 & 3 \\ 1 & -1 & 3 & 1 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 1 & 1 & 3 \\ 0 & -2 & 2 & -2 \end{array}\right] \longrightarrow \left[\begin{array}{rrr|r} 1 & 0 & 2 & 2 \\ 0 & 1 & -1 & 1 \end{array}\right]. $$

Pivot değişkenler $x$ ve $y$'dir, $z$ ise serbesttir. Satırlar $x = 2 - 2z$ ve $y = 1 + z$ der, bu yüzden çözümler şu noktalardır:

$$ \begin{bmatrix} x \\ y \\ z \end{bmatrix} = \begin{bmatrix} 2 - 2z \\ 1 + z \\ z \end{bmatrix} = \begin{bmatrix} 2 \\ 1 \\ 0 \end{bmatrix} + z \begin{bmatrix} -2 \\ 1 \\ 1 \end{bmatrix}, \qquad z \in \mathbb{R}. $$ {#eq:line-of-solutions}

Bu, serbest değişkenin parametre olduğu bir doğrunun parametrik biçimidir. @fig:free-variable-line iki düzlemi çizer ve doğrunun birkaç noktasını işaretler. $(2, 1, 0)$ noktası $z = 0$ değerinden gelir ve $(-2, 1, 1)$ vektörü doğru boyunca uzanır. Bu vektör, $x + y + z = 0$, $x - y + 3z = 0$ homojen sisteminin temel çözümüdür. Bu kısım, her çözüm kümesinin @eq:line-of-solutions ile aynı biçimde olduğunu gösterir: bir çözüm artı homojen sistemin bütün çözümleri.

::: figure fig:free-variable-line {fig=a1-free-variable-line width=0.5}
$x + y + z = 3$ ve $x - y + 3z = 1$ düzlemleri, $(2 - 2z, 1 + z, z)$ noktalarından oluşan doğru boyunca kesişir. Serbest değişken $z$'nin her değeri doğrunun bir noktasını verir.
:::

## Çözümün olduğu durum

Bir doğrusal denklem sistemi, en az bir çözümü varsa **tutarlı**dır (consistent), hiç çözümü yoksa tutarsızdır. Hangisi olduğunu satır indirgeme söyler. @eq:free-example sistemindeki son sağ tarafı 5'ten 6'ya değiştirin ve @ex:gauss-jordan örneğindeki adımları yineleyin:

$$ \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 2 & 6 & 1 & 7 & 4 \\ 1 & 3 & 2 & 8 & 6 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 2 & 6 & 5 \end{array}\right] \longrightarrow \left[\begin{array}{rrrr|r} 1 & 3 & 0 & 2 & 1 \\ 0 & 0 & 1 & 3 & 2 \\ 0 & 0 & 0 & 0 & 1 \end{array}\right]. $$

Son satır $0x_1 + 0x_2 + 0x_3 + 0x_4 = 1$ denklemidir, yani $0 = 1$. Bilinmeyenlerin hiçbir seçimi bunu sağlamaz, bu yüzden son sistemin çözümü yoktur ve @thm:row-operations-preserve gereğince ilk sistemin de yoktur. Satır resminde üçüncü düzlem, ilk ikisinin kesiştiği doğruyu kesmez. Gauss-Jordan bu satırı kullanıp üstündeki son sütunu temizleyerek devam ederdi ama hüküm şimdiden verilmiştir: genişletilmiş matrisin son sütununda bir pivot vardır.

Bir sistemin başarısız olmasının tek yolu $c \neq 0$ olmak üzere $(0, \dots, 0 \mid c)$ satırıdır. $(0, \dots, 0 \mid 0)$ sıfır satırı zararsızdır; bu satır $0 = 0$ denklemidir.

::: corollary cor:consistency (Tutarlılık)
$A\mathbf{x} = \mathbf{b}$ sisteminin ancak ve ancak $\operatorname{rank} [A \mid \mathbf{b}] = \operatorname{rank} A$ ise çözümü vardır.
:::

::: proof
$A$, $m \times n$ boyutlu olsun ve $[R \mid \mathbf{c}] = \operatorname{rref}([A \mid \mathbf{b}])$ olsun. İndirgenmiş basamak biçimindeki bir matrisin son sütununu atınca yine indirgenmiş basamak biçiminde bir matris kalır ve $[A \mid \mathbf{b}]$'yi $[R \mid \mathbf{c}]$'ye götüren satır işlemleri $A$'yı $R$'ye götürür. @thm:rref-unique gereğince $R = \operatorname{rref}(A)$. Demek ki $[A \mid \mathbf{b}]$'nin pivotları, $A$'nın pivotlarıdır; son sütun bir pivot sütunuysa bir pivot daha eklenir.

Son sütun bir pivot sütunuysa, pivotu $(0, \dots, 0 \mid 1)$ satırının baş elemanıdır, $R\mathbf{x} = \mathbf{c}$ sistemi $0 = 1$ denklemini içerir ve çözümü yoktur; ayrıca $\operatorname{rank} [A \mid \mathbf{b}] = \operatorname{rank} A + 1$ olur. Değilse iki rank eşittir. O zaman $R$'nin pivotları $1$'den $r$'ye kadar olan satırlarda ve $p_1, \dots, p_r$ sütunlarındadır. Ayrıca $c_{r+1}, \dots, c_m$ sıfırdır, çünkü sıfırdan farklı biri son sütunda bir pivot olurdu. Her serbest değişkeni 0 alın ve $i = 1, \dots, r$ için $x_{p_i} = c_i$ yazın. O zaman $R\mathbf{x}$'in $i \le r$ olan $i$. satırı $x_{p_i} = c_i$ olur, öbür satırlar $0 = 0$ der ve $\mathbf{x}$, $R\mathbf{x} = \mathbf{c}$ sistemini çözer. İki durumda da @thm:row-operations-preserve cevabı $A\mathbf{x} = \mathbf{b}$ sistemine geri taşır.
:::

::: lean cor:consistency
:::

Sütun resmi aynı şeyi başka bir dille söyler. $A\mathbf{x}$, $A$'nın sütunlarının bir bileşimidir, bu yüzden sistemin ancak ve ancak $\mathbf{b}$ sütunların bir bileşimiyse çözümü vardır. $A = \left[\begin{smallmatrix} 1 & 2 \\ 2 & 4 \end{smallmatrix}\right]$ alın. $\mathbf{a}_1 = (1, 2)$ ve $\mathbf{a}_2 = (2, 4)$ sütunları orijinden geçen aynı doğru üzerindedir ve bunların her bileşimi, @fig:consistency-column ile gösterildiği gibi, bu doğru üzerinde kalır. $\mathbf{b} = (3, 6)$ sağ tarafı doğru üzerindedir ve $[A \mid \mathbf{b}]$ matrisi $\left[\begin{smallmatrix} 1 & 2 & 3 \\ 0 & 0 & 0 \end{smallmatrix}\right]$ matrisine indirgenir; bunun rankı 1'dir, yani $A$'nın rankıdır. $\mathbf{b}' = (4, 3)$ sağ tarafı doğrunun dışındadır ve $R_2 \to R_2 - 2R_1$ işlemi $[A \mid \mathbf{b}']$ matrisini $\left[\begin{smallmatrix} 1 & 2 & 4 \\ 0 & 0 & -5 \end{smallmatrix}\right]$ matrisine çevirir; bunun rankı 2'dir.

::: figure fig:consistency-column {fig=a1-consistency-column width=0.5}
Matrisi aynı olan bir tutarlı ve bir tutarsız sistemin sütun resmi. $\mathbf{a}_1 = (1, 2)$ ve $\mathbf{a}_2 = (2, 4)$ sütunları aynı doğru üzerindedir ve bütün bileşimleri de öyle. $A\mathbf{x} = \mathbf{b}$ sisteminin, doğru üzerinde olan $\mathbf{b} = (3, 6)$ için çözümleri vardır, doğru üzerinde olmayan $\mathbf{b}' = (4, 3)$ için hiç çözümü yoktur.
:::

## Bir çözüm artı homojen çözümler

Bir sistemin tutarlı olduğu bilindiğinde, çözümlerinden herhangi biri bir **özel çözüm**dür (particular solution) ve genellikle $\mathbf{x}_p$ ile gösterilir. @cor:consistency için verilen ispat bir tane kurar: serbest değişkenleri 0 alın ve pivot değişkenleri son sütundan okuyun. @eq:line-of-solutions doğrusu için bu $\mathbf{x}_p = (2, 1, 0)$ verir. Ama onu diğerlerinden üstün kılan hiçbir şey yoktur; $(0, 2, 1)$ de aynı sistemin bir özel çözümüdür, iki denklemde de kontrol edebilirsiniz.

::: theorem thm:solution-structure (Çözüm kümesinin yapısı)
$\mathbf{x}_p$, $A\mathbf{x} = \mathbf{b}$ sisteminin bir çözümü olsun. O zaman $A\mathbf{x} = \mathbf{b}$ sisteminin çözümleri tam olarak $\mathbf{x}_p + \mathbf{x}_h$ vektörleridir; burada $\mathbf{x}_h$, $A\mathbf{x} = \mathbf{0}$ sisteminin bir çözümüdür.
:::

::: proof
$A\mathbf{x}_h = \mathbf{0}$ ise @prop:mulvec-linear gereğince $A(\mathbf{x}_p + \mathbf{x}_h) = A\mathbf{x}_p + A\mathbf{x}_h = \mathbf{b} + \mathbf{0} = \mathbf{b}$ olur, yani $\mathbf{x}_p + \mathbf{x}_h$ bir çözümdür. Tersine, $A\mathbf{x} = \mathbf{b}$ ise $\mathbf{x}_h = \mathbf{x} - \mathbf{x}_p$ alın. O zaman $A\mathbf{x}_h = A\mathbf{x} - A\mathbf{x}_p = \mathbf{b} - \mathbf{b} = \mathbf{0}$ ve $\mathbf{x} = \mathbf{x}_p + \mathbf{x}_h$ olur.
:::

@thm:rank-nullity ile birlikte bu, tutarlı bir sistemin **genel çözüm**ünü (general solution) verir: bir özel çözüm artı temel çözümlerin her doğrusal bileşimi,

$$ \mathbf{x} = \mathbf{x}_p + c_1\mathbf{s}_1 + \dots + c_k\mathbf{s}_k, \qquad c_1, \dots, c_k \in \mathbb{R}, $$ {#eq:general-solution}

burada $k = n - \operatorname{rank} A$. @eq:free-example için serbest değişkenleri 0 alan özel çözüm $\mathbf{x}_p = (1, 0, 2, 0)$'dır ve temel çözümler @sec:row-reduction kısmında bulunmuştu:

$$ \mathbf{x} = \begin{bmatrix} 1 \\ 0 \\ 2 \\ 0 \end{bmatrix} + x_2 \begin{bmatrix} -3 \\ 1 \\ 0 \\ 0 \end{bmatrix} + x_4 \begin{bmatrix} -2 \\ 0 \\ -3 \\ 1 \end{bmatrix}. $$

Bunu eleman eleman okuyun, $x_1 = 1 - 3x_2 - 2x_4$ ve $x_3 = 2 - 3x_4$ denklemlerini geri elde edersiniz. Genel çözüm, indirgenmiş biçimle aynı bilgidir; yalnızca biçimi görünsün diye düzenlenmiştir: çözüm kümesi, homojen sistemin çözümlerinin $\mathbf{x}_p$ kadar kaydırılmış hâlidir.

@fig:particular-plus-null en küçük durumu, iki bilinmeyenli tek bir denklemi gösterir. $x + 2y = 0$ denkleminin çözümleri orijinden geçen bir doğru oluşturur: $\mathbf{s} = (-2, 1)$ vektörünün skaler katları. $x + 2y = 4$ denkleminin çözümleri ise $\mathbf{x}_p = (4, 0)$ noktasından geçen paralel doğruyu oluşturur. Bu doğrunun her noktası $\mathbf{x}_p + c\mathbf{s}$ biçimindedir; $(0, 2)$ noktası $\mathbf{x}_p + 2\mathbf{s}$'dir.

::: figure fig:particular-plus-null {fig=a1-particular-plus-null width=0.5}
$x + 2y = 4$ denkleminin çözümleri, $x + 2y = 0$ denkleminin çözümlerinin $\mathbf{x}_p = (4, 0)$ özel çözümü kadar kaydırılmış hâlidir. Her çözüm $\mathbf{s} = (-2, 1)$ olmak üzere $\mathbf{x}_p + c\mathbf{s}$ biçimindedir; $(0, 2)$ noktasında $c = 2$'dir.
:::

## Üç durum

@fig:lines-three-cases içindeki doğrular ve @fig:planes-meet içindeki düzlemler, bir sistemin ya hiç çözümü olmadığını, ya tek bir çözümü olduğunu ya da sonsuz çoklukta çözümü olduğunu, hiçbir zaman iki ya da beş çözümü olmadığını düşündürüyordu. Şimdi bunu ispatlayabiliriz.

::: corollary cor:three-cases (Çözümsüz, tek çözüm ya da sonsuz çoklukta çözüm)
Gerçek sayılar üzerinde bir doğrusal denklem sisteminin ya hiç çözümü yoktur, ya tek bir çözümü vardır ya da sonsuz çoklukta çözümü vardır.
:::

::: proof
Sistem $n$ bilinmeyenli $A\mathbf{x} = \mathbf{b}$ olsun ve bir $\mathbf{x}_p$ çözümü olduğunu varsayalım. $A$'nın rankı $n$ ise serbest değişken ve temel çözüm yoktur, bu yüzden @thm:rank-nullity gereğince $A\mathbf{x} = \mathbf{0}$ sisteminin tek çözümü $\mathbf{0}$'dır ve @thm:solution-structure gereğince $A\mathbf{x} = \mathbf{b}$ sisteminin tek çözümü $\mathbf{x}_p$'dir. Rank $n$'den küçükse bir $\mathbf{s}$ temel çözümü vardır ve her $c$ gerçek sayısı için $\mathbf{x}_p + c\mathbf{s}$ bir çözümdür. İki farklı $c$ sayısı farklı vektörler verir, çünkü $\mathbf{s}$'nin bir elemanı 1'dir ve bu yüzden $c \ne c'$ iken $c\mathbf{s} \ne c'\mathbf{s}$ olur. Gerçek sayılar sonsuz çoklukta olduğundan çözümler de sonsuz çoklukta olur.
:::

::: lean cor:three-cases
:::

İspat hangi durumda olduğumuzu da söyler. $n$ bilinmeyenli bir sistem için $\operatorname{rank}[A \mid \mathbf{b}] > \operatorname{rank} A$ ise çözüm yoktur; iki rank da $n$'ye eşitse tek bir çözüm vardır; iki rank eşit ve $n$'den küçükse sonsuz çoklukta çözüm vardır. Matrisinin rankı $n$ olan kare bir sistemin, her $\mathbf{b}$ sağ tarafı için tek bir çözümü vardır; bu da @sec:elimination kısmındaki durumdur.

“Gerçek sayılar üzerinde” sözcükleri önemlidir. Bu bölümün yöntemi, toplanabilen, çıkarılabilen, çarpılabilen ve 0 dışında her sayıya bölünebilen her sayı kümesi için, yani cebirin cisim dediği yapılar için çalışır. $1 + 1 = 0$ olan ve yalnızca 0 ile 1 elemanlarından oluşan cisimde bir serbest değişkenin iki değeri vardır, sonsuz değil, ve $k$ serbest değişkenli bir sistemin tam olarak $2^k$ çözümü vardır. @exr:lights-out bir bulmacayı bu yolla çözer.

::: lean thm:solution-structure
:::

::: pitfall pit:zero-row
İndirgemenin sonundaki bir sıfır satırı, sistemin çözümsüz olduğu ya da çok çözümlü olduğu anlamına gelmez. $(0, \dots, 0 \mid 0)$ satırı $0 = 0$ der; uyarı işareti $c \ne 0$ olmak üzere $(0, \dots, 0 \mid c)$ satırıdır. Tek çözüm ile sonsuz çözüm arasında karar vermek için serbest değişkenleri sayın.
:::

::: check chk:solution-sets
1. Bir sistemin satır indirgemesi $\left[\begin{smallmatrix} 1 & 0 & 4 & 2 \\ 0 & 1 & -1 & 3 \\ 0 & 0 & 0 & 0 \end{smallmatrix}\right]$ ile bitiyor. Genel çözümü yazın.
2. $x + 2y = 3$, $2x + 4y = h$ sistemi hangi $h$ değerleri için tutarlıdır?
3. $(4, 0, -1)$, @eq:line-of-solutions içindeki sistemin bir özel çözümü müdür? Öyleyse $z$'nin hangi değeri onu verir?
4. 6 bilinmeyenli 4 denklemden oluşan bir sistem tutarlıdır ve matrisinin rankı 4'tür. Kaç çözümü vardır ve homojen sisteminin kaç temel çözümü vardır?
:::
