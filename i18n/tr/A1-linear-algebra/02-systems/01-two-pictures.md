---
title: İki resim
source: content/A1-linear-algebra/02-systems/01-two-pictures.md
source_hash: "175a0cb7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki bilinmeyenli iki denklem şöyle:

$$ \begin{aligned} x - 2y &= 1 \\ 3x + 2y &= 11 \end{aligned} $$ {#eq:two-by-two}

Böyle bir çifti okulda yerine koyma yoluyla çözmüş olabilirsiniz. Birinci denklem $x = 1 + 2y$ verir. Bunu ikinci denklemde yerine koyarsanız $3 + 6y + 2y = 11$ olur, buradan $y = 1$ ve sonra $x = 3$ bulunur. Yerine koyma iki denklem için işe yarar, ama beş denklemde hesap karmaşasında kaybolur. Kaybolmayan bir yöntem kurmadan önce bu küçük sistemi iki biçimde inceleyeceğiz. Her biçim bir resimdir ve her resim, öbürünün gizlediği bir şeyi açıklar.

## Satır resmi

Denklemleri tek tek alın. $x - 2y = 1$ denklemini sağlayan $(x, y)$ ikilileri düzlemde bir [[line>]] oluşturur. $(1, 0)$, $(3, 1)$ ve $(5, 2)$ bu doğrunun üç noktasıdır. $3x + 2y = 11$ denklemini sağlayan ikililer, $(1, 4)$ ve $(3, 1)$ noktalarından geçen ikinci bir doğru oluşturur. Sistemin bir çözümü iki denklemi de sağlamalıdır, yani iki doğru üzerinde birden bulunan bir noktadır. @fig:row-picture-2d iki doğruyu çiziyor. Doğrular $(3, 1)$ noktasında kesişir ve bu noktayı iki denklemde de kontrol edebilirsiniz: $3 - 2 = 1$ ve $9 + 2 = 11$.

::: figure fig:row-picture-2d {fig=a1-row-picture-2d width=0.55}
@eq:two-by-two sisteminin satır resmi. Her denklem bir doğrudur ve $(3, 1)$ çözümü, iki doğru üzerinde birden bulunan tek noktadır.
:::

Bu bakış biçimi **satır resmi** (row picture) adını alır. Sistemin her denklemini ayrı ayrı, düzlemde bir doğru ya da uzayda bir [[plane>]] olarak çizin ve hepsinin üzerinde bulunan noktaları arayın. Bu, okul cebirinin resmidir ve iki bilinmeyen için iyi çalışır. Üç bilinmeyende uzayda düzlemler çizmeniz gerekir, bu daha zordur. Dört bilinmeyende ise resmi hiç çizemezsiniz.

## Sütun resmi

Şimdi aynı sistemi satırlar boyunca değil, sütunlar boyunca okuyun. $x$ ile çarpılan sayılar bir [[vector>]] oluşturur, $y$ ile çarpılan sayılar ikinci bir vektör oluşturur, sağ taraflar da üçüncü bir vektör oluşturur:

$$ x \begin{bmatrix} 1 \\ 3 \end{bmatrix} + y \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$ {#eq:two-by-two-columns}

Vektörler arasındaki bu tek denklem, @eq:two-by-two içindeki iki denklemle aynı şeyi söyler. Birinci elemanları $x - 2y = 1$, ikinci elemanları $3x + 2y = 11$ der. Ama soru artık kulağa farklı geliyor. Şunu soruyor: $\mathbf{a}_1 = (1, 3)$ ve $\mathbf{a}_2 = (-2, 2)$ vektörlerinin hangi [[linear-combination>|doğrusal bileşimi]] $\mathbf{b} = (1, 11)$ vektörüdür? Cevap aynı sayı çiftidir, $x = 3$ ve $y = 1$:

$$ 3 \begin{bmatrix} 1 \\ 3 \end{bmatrix} + 1 \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} 3 - 2 \\ 9 + 2 \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$

@fig:column-picture-2d bu toplamı çiziyor. $\mathbf{a}_1$ vektörünün üç kopyası ve $\mathbf{a}_2$ vektörünün bir kopyası uç uca eklendiğinde $\mathbf{b}$ noktasında biter.

::: figure fig:column-picture-2d {fig=a1-column-picture-2d width=0.55}
Aynı sistemin sütun resmi. $\mathbf{a}_1$ ve $\mathbf{a}_2$ sütunları vektörlerdir ve $3\mathbf{a}_1 + \mathbf{a}_2 = \mathbf{b}$: $x = 3$, $y = 1$ çözümü, her sütundan kaç tane toplanacağını söyler.
:::

Bu, **sütun resmi**dir (column picture): sistemin sütunları vektörlerdir ve bilinmeyenler ağırlıklardır. Bir çözüm, sütunların bileşiminin sağ tarafa ulaşmasını sağlayan bir ağırlık seçimidir. İki resim farklı şeyler gösterir. Satır resminde çözüm, doğruların kesiştiği bir noktadır. Sütun resminde çözüm bir ağırlık listesidir ve baktığınız nokta $\mathbf{b}$'dir. Satır resmi, bir sistemin neden çözümsüz olabileceğini ya da bütün bir doğru boyunca çözümü olabileceğini açıklar. Sütun resmi soruyu vektörlerin bileşimleri hakkında bir soruya çevirir. Bölüm 4'ten itibaren kitabı bu soru yönlendirir. Bir sistem ancak ve ancak $\mathbf{b}$ sütunların [[span>|germesinde]] ise çözülebilir.

## Doğrusal denklem sistemleri ve matrisleri

Şimdi bir sistemin genel olarak ne olduğunu söyleyelim. @eq:two-by-two örüntüsü şudur: her denklem, sayılarla bilinmeyenlerin çarpımlarını toplar ve toplamı bir sayıya eşitler.

::: definition def:linear-system (Doğrusal denklem sistemi)
$m$ ve $n$ pozitif tam sayılar olsun. $x_1, \dots, x_n$ bilinmeyenli $m$ denklemlik bir **doğrusal denklem sistemi** (linear system), şu denklemlerden oluşan bir listedir:

$$ \begin{aligned} a_{11}x_1 + a_{12}x_2 + \dots + a_{1n}x_n &= b_1 \\ a_{21}x_1 + a_{22}x_2 + \dots + a_{2n}x_n &= b_2 \\ &\;\;\vdots \\ a_{m1}x_1 + a_{m2}x_2 + \dots + a_{mn}x_n &= b_m \end{aligned} $$

Burada $a_{ij}$ katsayıları ve $b_i$ sağ tarafları verilmiş gerçek sayılardır. Sistemin bir çözümü, $m$ denklemin hepsini sağlayan, $\mathbb{R}^n$ içindeki bir $\mathbf{x} = (x_1, \dots, x_n)$ vektörüdür. Sistemin [[solution-set|çözüm kümesi]], bütün çözümlerinin kümesidir.
:::

::: lean def:linear-system
:::

“Doğrusal” sözcüğü nelerin görünebileceğini söyler: her bilinmeyen bir sayıyla çarpılır ve çarpımlar toplanır. $x^2 + y = 1$ gibi bir denklem doğrusal değildir, $xy = 2$ ya da $\sin x = y$ de değildir. $a_{ij}$ içindeki ilk indis denklemi, ikinci indis bilinmeyeni belirtir. Yani $a_{23}$, ikinci denklemde $x_3$'ün katsayısıdır.

Katsayılar, $m$ satırlı ve $n$ sütunlu bir tabloyu doldurur. Bu tablo, sistemin **katsayılar matrisi** (coefficient matrix) $A$'dır. $i$. satır ve $j$. sütundaki elemanı $a_{ij}$'dir. $i$. satır $i$. denklemin katsayılarını, $j$. sütun ise $x_j$ bilinmeyeninin bütün denklemlerdeki katsayılarını tutar. @eq:two-by-two için

$$ A = \begin{bmatrix} 1 & -2 \\ 3 & 2 \end{bmatrix}, \qquad \mathbf{b} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$

Bölüm 3 matrisleri kendileri için inceler. Burada matris, bir sistemi bilinmeyenleri tekrar tekrar yazmadan yazmanın bir yoludur. Sütun resmi, bir matrisin bir vektöre nasıl etki etmesi gerektiğini söyler. $A$, $m$ satırlı ve $n$ sütunlu bir matris olsun; sütunları $\mathbb{R}^m$ içindeki $\mathbf{a}_1, \dots, \mathbf{a}_n$ vektörleri olsun. $\mathbf{x}$ de $\mathbb{R}^n$ içinde olsun. $A$ ile $\mathbf{x}$'in **matris-vektör çarpımı** (matrix-vector product), sütunların, ağırlıkları $\mathbf{x}$'in elemanları olan bileşimidir:

$$ A\mathbf{x} = x_1 \mathbf{a}_1 + x_2 \mathbf{a}_2 + \dots + x_n \mathbf{a}_n. $$ {#eq:matrix-vector}

Çarpım $\mathbb{R}^m$ içinde bir vektördür ve yalnızca $\mathbf{x}$'in eleman sayısı $A$'nın sütun sayısına eşit olduğunda tanımlıdır. Bu çarpımla @def:linear-system içindeki sistemin tamamı tek bir denklem olur:

$$ A\mathbf{x} = \mathbf{b}. $$ {#eq:system}

$A\mathbf{x}$'i hesaplamanın ikinci bir yolu vardır: satırlara göre. $x_1 \mathbf{a}_1 + \dots + x_n \mathbf{a}_n$ vektörünün $i$. elemanı $a_{i1}x_1 + \dots + a_{in}x_n$'dir. Bu, $A$'nın $i$. satırının $\mathbf{x}$ ile [[dot-product>|iç çarpımıdır]]. Böylece @eq:system aynı anda iki şey söyler. Sütunlara göre, sütunların bir bileşiminin $\mathbf{b}$ olduğunu söyler. Satırlara göre, her satırın $\mathbf{x}$ ile iç çarpımının $\mathbf{b}$'nin karşılık gelen elemanı olduğunu söyler ve bunlar satır resmindeki $m$ denklemdir.

::: example ex:matrix-vector (Çarpmanın iki yolu)
$A$, @eq:two-by-two sisteminin matrisi ve $\mathbf{x} = (3, 1)$ olsun. Sütunlara göre,

$$ A\mathbf{x} = 3 \begin{bmatrix} 1 \\ 3 \end{bmatrix} + 1 \begin{bmatrix} -2 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 \\ 11 \end{bmatrix}. $$

Satırlara göre, birinci eleman $(1, -2) \cdot (3, 1) = 3 - 2 = 1$, ikinci eleman $(3, 2) \cdot (3, 1) = 9 + 2 = 11$'dir. İki yol da $\mathbf{b}$'yi verir, dolayısıyla $\mathbf{x} = (3, 1)$, $A\mathbf{x} = \mathbf{b}$ denklemini çözer. El hesabı için satırlar daha hızlıdır. Anlamak için sütunlar size daha çok şey söyler.
:::

Çarpımın, tekrar tekrar kullanacağımız iki kuralı vardır. Bu kurallar, $A$'nın vektörlerin toplamlarına ve katlarına bir sayının davrandığı gibi davrandığını söyler.

::: proposition prop:mulvec-linear (Çarpım doğrusaldır)
Bir $A$ matrisi, $\mathbf{x}$, $\mathbf{y}$ vektörleri ve bir $c$ sayısı için: $A(\mathbf{x} + \mathbf{y}) = A\mathbf{x} + A\mathbf{y}$ ve $A(c\mathbf{x}) = c(A\mathbf{x})$.
:::

::: proof
$A$'nın sütunları $\mathbf{a}_1, \dots, \mathbf{a}_n$ olsun. @eq:matrix-vector gereğince $A(\mathbf{x} + \mathbf{y}) = (x_1 + y_1)\mathbf{a}_1 + \dots + (x_n + y_n)\mathbf{a}_n$ olur. Her terimi açın ve $x$'li terimlerle $y$'li terimleri toplayın. Sonuç $(x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n) + (y_1\mathbf{a}_1 + \dots + y_n\mathbf{a}_n) = A\mathbf{x} + A\mathbf{y}$ olur. Aynı biçimde $A(c\mathbf{x}) = (cx_1)\mathbf{a}_1 + \dots + (cx_n)\mathbf{a}_n = c(x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n) = c(A\mathbf{x})$ bulunur. İki adım da yalnızca Bölüm 1'deki vektör toplamı ve katları kurallarını kullanır.
:::

Lean bu iki kuralı, “ve” için $\land$ işaretiyle birleştirilmiş tek bir önerme olarak ifade eder:

::: lean prop:mulvec-linear
:::

Bir tür sistem o kadar sık karşımıza çıkar ki kendi adını alır.

::: definition def:homogeneous-system (Homojen sistem)
$A\mathbf{x} = \mathbf{b}$ doğrusal denklem sistemi, bütün sağ tarafları sıfırsa, yani $\mathbf{b} = \mathbf{0}$ ise **homojen** (homogeneous) adını alır.
:::

::: lean def:homogeneous-system
:::

$A\mathbf{x} = \mathbf{0}$ homojen sisteminin her zaman en az bir çözümü vardır: [[zero-vector>|sıfır vektörü]]. Çünkü $A\mathbf{0}$, bütün ağırlıkları sıfır olan bir sütun bileşimidir. Satır resminde doğrularının ya da düzlemlerinin hepsi orijinden geçer. @sec:homogeneous, başka çözümlerinin ne zaman olduğunu sorar.

## Üç bilinmeyenli üç denklem

Bu bölümün ana örneği şudur:

$$ \begin{aligned} x + y + z &= 6 \\ 2x + y - z &= 1 \\ x - y + 2z &= 5 \end{aligned} $$ {#eq:three-by-three}

Satır resminde her denklem uzayda bir düzlemdir. Bölüm 1'deki gibi [[normal-vector>|normal vektörleri]] $(1, 1, 1)$, $(2, 1, -1)$ ve $(1, -1, 2)$'dir. İki düzlem bir doğruda kesişir ve üçüncü düzlem bu doğruyu tek bir noktada keser. Bölümün açılış resmi @fig:systems-opening, üç düzlemi ve kesiştikleri $(1, 2, 3)$ noktasını çiziyor. Kontrol edin: $1 + 2 + 3 = 6$, $2 + 2 - 3 = 1$ ve $1 - 2 + 6 = 5$.

Sütun resminde $\mathbb{R}^3$ içinde üç sütun vardır ve aynı üç sayı onların ağırlıklarıdır:

$$ 1 \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix} + 2 \begin{bmatrix} 1 \\ 1 \\ -1 \end{bmatrix} + 3 \begin{bmatrix} 1 \\ -1 \\ 2 \end{bmatrix} = \begin{bmatrix} 1 + 2 + 3 \\ 2 + 2 - 3 \\ 1 - 2 + 6 \end{bmatrix} = \begin{bmatrix} 6 \\ 1 \\ 5 \end{bmatrix}. $$

Uzaydaki satır resmini elle çizmek zordur ve üç düzlem görmesi zor biçimlerde kesişebilir. Sütun resmi hâlâ üç ok ve bir toplamdır. Dört bilinmeyende iki resim de çizilemez, ama sütun resmi yine anlamlıdır: $\mathbb{R}^4$ içindeki dört vektörün bir bileşimi.

## Kaç çözüm var

Satır resmi, bir sistemin tek bir çözümü olması gerekmediğini hemen gösterir. @fig:lines-three-cases, düzlemdeki iki doğruya olabilecek üç durumu gösteriyor.

::: figure fig:lines-three-cases {fig=a1-lines-three-cases width=0.85}
İki bilinmeyenli iki denklem. (a) $x + y = 3$ ve $x - y = 1$ tek bir $(2, 1)$ noktasında kesişir. (b) $x + y = 3$ ve $x + y = 1$ paraleldir: hiçbir nokta ikisinin de üzerinde değildir. (c) $x + y = 3$ ve $2x + 2y = 6$ aynı doğrudur ve üzerindeki her nokta bir çözümdür.
:::

\(b) durumunda sol taraflar eşit, sağ taraflar eşit değildir. Bu yüzden bir çözüm $3 = 1$ olmasını gerektirirdi. (c) durumunda ikinci denklem birincinin iki katıdır, yani hiçbir şey eklemez ve çözüm kümesi bütün bir doğrudur. Uzayda üç düzlemin kesişmesi için daha çok yol vardır. @fig:planes-meet üç sonucu gösteriyor. (c) durumuna bir kez daha bakmaya değer: üç düzlemin hiçbir ikisi paralel değildir, yine de hiçbir nokta üçünün de üzerinde değildir. İlk iki denklem, $z = 3$ ve $x = 1$, $x + z = 4$ olmasını zorunlu kılar ve üçüncü denklem $x + z = 5$ ister.

::: figure fig:planes-meet {fig=a1-planes-meet width=0.9}
Uzayda üç düzlem. (a) @eq:three-by-three sisteminin düzlemleri tek bir noktada kesişir. (b) $z = 3$, $x = 1$ ve $x + z = 4$ düzlemleri bütün bir doğruyu paylaşır. (c) $z = 3$, $x = 1$ ve $x + z = 5$ düzlemleri ikişer ikişer üç paralel doğruda kesişir ve hiçbir nokta üçünün de üzerinde değildir.
:::

Şimdiye kadarki her resimde çözüm kümesi boş, tek bir nokta ya da sonsuzdur. Hiçbir zaman iki nokta ya da beş nokta değildir. @sec:general-solution, bunun denklem ve bilinmeyen sayısı ne olursa olsun her doğrusal denklem sistemi için geçerli olduğunu ispatlar.

::: pitfall pit:rows-and-columns
$A$'nın bir satırı bir denklemin katsayılarını tutar. Bir sütun ise bir bilinmeyenin bütün denklemlerdeki katsayılarını tutar. @eq:two-by-two için birinci sütun $(1, 3)$'tür, $(1, -2)$ değil. Satırları sütun resminin vektörleri olarak yazarsanız başka bir sistemi çözmüş olursunuz.
:::

::: pitfall pit:counting-equations
Denklem ve bilinmeyen sayıları çözüm sayısını belirlemez. Üç bilinmeyenli üç denklemin, @fig:planes-meet (c) içindeki gibi, çözümü olmayabilir. İki bilinmeyenli iki denklemin ise @fig:lines-three-cases (c) içindeki gibi sonsuz sayıda çözümü olabilir.
:::

::: check chk:two-pictures
1. $2x + y = 5$, $x - y = 1$ sistemini iki sütunun bir bileşimi olarak yazın ve sağ tarafa ulaşan ağırlıkları bulun.
2. $x + 2y = 3$, $2x + 4y = 5$ sisteminin satır resmini çizin. Kaç çözüm var?
3. $A = \begin{bmatrix} 1 & 0 & 2 \\ 0 & 1 & -1 \end{bmatrix}$ ve $\mathbf{x} = (1, 1, 1)$ için $A\mathbf{x}$'i sütunlara göre ve satırlara göre hesaplayın.
4. Şu denklemlerden hangileri $x$ ve $y$ bakımından doğrusaldır: $3x - y = 0$, $xy = 1$, $x + 2 = y$, $x + 1/y = 2$?
:::
