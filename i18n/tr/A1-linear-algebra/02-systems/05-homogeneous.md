---
title: Homojen sistemler
source: content/A1-linear-algebra/02-systems/05-homogeneous.md
source_hash: "500909d0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Homojen bir $A\mathbf{x} = \mathbf{0}$ sisteminin her zaman bir çözümü vardır: $A\mathbf{0} = \mathbf{0}$ olduğundan $\mathbf{x} = \mathbf{0}$. Bu, **aşikâr çözüm**dür (trivial solution). Bu yüzden homojen bir sistem için asıl soru, sistemin tutarlı olup olmadığı değildir. Asıl soru, $\mathbf{0}$'dan başka bir çözümün olup olmadığıdır ve Bölüm 4 ve 5 bu soru üzerine kuruludur. $A\mathbf{x} = \mathbf{0}$ sisteminin sıfırdan farklı bir çözümü, $A$'nın sütunlarının ağırlıklarının en az biri sıfırdan farklı olan ve toplamı sıfır vektörünü veren bir doğrusal bileşimidir. Bu çözüm, bir sütunun öbürlerinden kurulabildiğini söyler. Kimyacılar bu soruyla bir tepkimeyi denkleştirirken karşılaşır (@sec:networks) ve Bölüm 5 boyut fikrini bunun üzerine kurar.

Önce üç bilinmeyenli tek bir denkleme bakın: $x + 2y - z = 0$. Çözümleri orijinden geçen bir düzlem oluşturur. Satır indirgemenin yapacağı bir şey yoktur: $[1 \;\; 2 \;\; {-1}]$ matrisi zaten indirgenmiş basamak biçimindedir, $x$ pivot değişkendir, $y$ ve $z$ serbesttir. Temel çözümler

$$ \mathbf{s}_1 = \begin{bmatrix} -2 \\ 1 \\ 0 \end{bmatrix} \ (y = 1, z = 0), \qquad \mathbf{s}_2 = \begin{bmatrix} 1 \\ 0 \\ 1 \end{bmatrix} \ (y = 0, z = 1), $$

olur ve @thm:rank-nullity gereğince çözümler $c_1\mathbf{s}_1 + c_2\mathbf{s}_2$ doğrusal bileşimleridir. @fig:null-plane düzlemi, içindeki iki temel çözümle birlikte çiziyor. Toplamları $(-1, 1, 1)$ aynı düzlemdedir, ikisinden birinin her skaler katı da öyledir: $-1 + 2 - 1 = 0$ olduğunu kontrol edebilirsiniz.

::: figure fig:null-plane {fig=a1-null-plane width=0.5}
$x + 2y - z = 0$ denkleminin çözümleri orijinden geçen bir düzlem oluşturur. $\mathbf{s}_1 = (-2, 1, 0)$ ve $\mathbf{s}_2 = (1, 0, 1)$ temel çözümleri bu düzlemdedir, toplamları da öyledir: düzlem toplama ve skaler katlara göre kapalıdır.
:::

## Çözümlerin toplamları ve katları

Resmin tek bir düzlem için gösterdiği şey, her homojen sistem için geçerlidir.

::: proposition prop:homogeneous-closed (Homojen bir sistemin çözümleri)
$\mathbf{x}$ ve $\mathbf{y}$, $A\mathbf{x} = \mathbf{0}$ sistemini çözüyorsa, $\mathbf{x} + \mathbf{y}$ ve her $c$ sayısı için $c\mathbf{x}$ de onu çözer.
:::

::: proof
@prop:mulvec-linear gereğince $A(\mathbf{x} + \mathbf{y}) = A\mathbf{x} + A\mathbf{y} = \mathbf{0} + \mathbf{0} = \mathbf{0}$ ve $A(c\mathbf{x}) = c(A\mathbf{x}) = c\mathbf{0} = \mathbf{0}$.
:::

::: lean prop:homogeneous-closed
:::

Demek ki homojen bir sistemin çözümleri, $\mathbf{0}$'ı içeren ve toplamlara ve katlara göre kapalı olan bir küme oluşturur. Bölüm 4 böyle bir kümeye alt uzay, bu kümeye de $A$'nın sıfır uzayı der. Sağ tarafı sıfırdan farklı olan bir sistemde böyle bir özellik yoktur. @fig:particular-plus-null içindeki $x + 2y = 4$ denkleminin çözümleri $\mathbf{0}$'ı içermez ve $(4, 0)$ ile $(0, 2)$ çözümlerinin toplamı olan $(4, 2)$ bir çözüm değildir.

## Denklemlerden çok bilinmeyen

Homojen bir sistemin sıfırdan farklı bir çözümü ne zaman vardır? Ancak ve ancak bir serbest değişkeni varsa. Bir serbest değişken varsa, onun temel çözümünde 1 olan bir eleman vardır ve bu çözüm $\mathbf{0}$ değildir. Serbest değişken yoksa @thm:rank-nullity, tek çözümün boş bileşim olan $\mathbf{0}$ olduğunu söyler. Yani $A\mathbf{x} = \mathbf{0}$ sisteminin ancak ve ancak $\operatorname{rank} A = n$ ise yalnızca aşikâr çözümü vardır; burada $n$ bilinmeyen sayısıdır. Rank satır sayısını aşamayacağından, kısa ve geniş bir matris buna ulaşamaz.

::: corollary cor:more-unknowns (Denklemlerden çok bilinmeyen)
Denklemlerden daha çok bilinmeyeni olan homojen bir sistemin $\mathbf{0}$'dan farklı bir çözümü vardır.
:::

::: proof
Sistem $A\mathbf{x} = \mathbf{0}$ olsun ve $m$ denklemi, $n > m$ bilinmeyeni bulunsun. $\operatorname{rref}(A)$ matrisinin her pivotu kendi satırındadır, bu yüzden $\operatorname{rank} A \le m < n$. En az bir sütunda pivot yoktur, dolayısıyla bir serbest değişken vardır ve onun temel çözümü, bir elemanı 1 olan bir çözümdür.
:::

Sonuç hesaplamaz, sayar: sıfırdan farklı bir çözümün var olduğunu, onu bulmadan söyler. $\mathbb{R}^2$ içindeki üç vektörün ya da $\mathbb{R}^4$ içindeki beş vektörün hiçbir zaman doğrusal bağımsız olamamasının nedeni budur. Bölüm 5 bunu, bir uzayın her tabanının aynı sayıda vektör içerdiğini ispatlamak için kullanır.

## Temel çözümlerin sütunlar hakkında söylediği

@eq:free-example matrisine geri dönün; sütunları $\mathbf{a}_1 = (1, 2, 1)$, $\mathbf{a}_2 = (3, 6, 3)$, $\mathbf{a}_3 = (0, 1, 2)$ ve $\mathbf{a}_4 = (2, 7, 8)$'tür. Matrisin 3 satırı ve 4 sütunu vardır, bu yüzden @cor:more-unknowns, $A\mathbf{x} = \mathbf{0}$ için sıfırdan farklı bir çözüm vaat eder. @sec:row-reduction iki tane bulmuştu: $\mathbf{s}_1 = (-3, 1, 0, 0)$ ve $\mathbf{s}_2 = (-2, 0, -3, 1)$ temel çözümleri. Bunları sütun resminde kontrol edin. $A\mathbf{s}_1 = -3\mathbf{a}_1 + \mathbf{a}_2$ ve

$$ -3 \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix} + \begin{bmatrix} 3 \\ 6 \\ 3 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}, \qquad -2 \begin{bmatrix} 1 \\ 2 \\ 1 \end{bmatrix} - 3 \begin{bmatrix} 0 \\ 1 \\ 2 \end{bmatrix} + \begin{bmatrix} 2 \\ 7 \\ 8 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \\ 0 \end{bmatrix}. $$

Sütunlar hakkında birer ifade olarak okunduğunda, iki temel çözüm $\mathbf{a}_2 = 3\mathbf{a}_1$ ve $\mathbf{a}_4 = 2\mathbf{a}_1 + 3\mathbf{a}_3$ der. Her serbest sütun, ondan önceki pivot sütunların bir doğrusal bileşimidir ve temel çözüm ağırlıkları kaydeder. $\mathbf{a}_1$ ve $\mathbf{a}_3$ pivot sütunları, daha önceki sütunlardan elde edilemeyen sütunlardır. Dört sütunun her doğrusal bileşimi zaten $\mathbf{a}_1$ ve $\mathbf{a}_3$'ün bir doğrusal bileşimidir. Yani bu sistemin sütun resminde dört sütun $\mathbb{R}^3$ içinde yalnızca bir düzlemi gerer. @sec:general-solution kısmındaki $\mathbf{b} = (1, 4, 6)$ vektörünün bu düzlemin dışında kalabilmesinin nedeni budur.

Bölüm 5 bunu bir teoreme dönüştürür: $A$'nın pivot sütunları, sütunların germesinin bir tabanıdır ve rank onun boyutudur.

En sık karşılaşılan durum kare matristir. $n \times n$ boyutlu bir $A$ matrisi için şu dört ifade aynı şeyi söyler. Birincisi, $A\mathbf{x} = \mathbf{0}$ sisteminin yalnızca aşikâr çözümü vardır. İkincisi, $\operatorname{rank} A = n$. Üçüncüsü, $\operatorname{rref}(A)$ köşegeninde 1, başka her yerde 0 olan matristir. Dördüncüsü, $A\mathbf{x} = \mathbf{b}$ sisteminin her $\mathbf{b}$ için tek bir çözümü vardır. İlk üçünün denkliği ispatladıklarımızdan çıkar. Dördüncüsü @cor:consistency sonucundan çıkar, çünkü $[A \mid \mathbf{b}]$ matrisinin yalnızca $n$ satırı vardır ve bu yüzden $n$'den fazla pivotu olamaz. Bölüm 3 böyle bir matrise tersinir der.

::: lean cor:more-unknowns
:::

::: pitfall pit:homogeneous-only
@cor:more-unknowns homojen sistemler hakkındadır. Denklemlerden çok bilinmeyeni olan ve sağ tarafı sıfırdan farklı olan bir sistemin hiç çözümü olmayabilir: $x + y + z = 1$, $x + y + z = 2$. Sonucun verdiği şudur: böyle bir sistemin bir çözümü varsa, sonsuz çoklukta çözümü vardır.
:::

::: pitfall pit:more-equations
Bilinmeyenlerden çok denklem olması, aşikâr çözümün tek çözüm olmasını zorunlu kılmaz. $x + y = 0$, $2x + 2y = 0$, $3x + 3y = 0$ üç denkleminin $(1, -1)$ çözümü vardır. Yalnızca rank önemlidir.
:::

::: check chk:homogeneous
1. $x_1 - x_2 + 2x_3 - x_4 = 0$ denkleminin temel çözümlerini bulun.
2. $\left[\begin{smallmatrix} 1 & 2 & 3 \\ 4 & 5 & 6 \end{smallmatrix}\right]\mathbf{x} = \mathbf{0}$ sisteminin sıfırdan farklı bir çözümü var mı? Hesaplamadan cevap verin, sonra bir tane bulun.
3. $\mathbf{x}$, $A\mathbf{x} = \mathbf{0}$ sistemini ve $\mathbf{y}$, $A\mathbf{y} = \mathbf{b}$ sistemini çözüyorsa, $\mathbf{x} + \mathbf{y}$ hangi sistemi çözer?
4. $k$ hangi sayılar olduğunda $x + ky = 0$, $kx + 4y = 0$ sisteminin sıfırdan farklı bir çözümü vardır?
:::
