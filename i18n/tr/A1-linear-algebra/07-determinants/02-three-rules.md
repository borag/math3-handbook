---
title: Üç kural
source: content/A1-linear-algebra/07-determinants/02-three-rules.md
source_hash: "7782a1f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi bir paralelyüzün $n$ ayrıtını, $n \times n$ boyutlu bir $A$ matrisinin $\mathbf{r}_1, \dots, \mathbf{r}_n$ satırları olarak yazıyoruz ve @sec:volume kısmındaki özelliklere sahip tek bir $D(A)$ sayısını arıyoruz. O kısmın ikinci özelliği olan ölçekleme, daha güçlü bir kuralın yarısıdır. $i$. satır dışındaki bütün satırları sabit tutun. O zaman $D$, $i$. satırın doğrusal bir fonksiyonudur: $A\mathbf{x}$ çarpımının $\mathbf{x}$'in toplamlarına ve katlarına uyması gibi (@prop:mulvec-linear), $D$ de bu satırın toplamlarına ve katlarına uyar.

Toplam için, ortak bir $\mathbf{u}$ kenarı olan ve ikinci kenarları $\mathbf{v}$ ile $\mathbf{w}$ olan iki paralelkenar alın. $\mathbf{v} + \mathbf{w}$ vektörünün $\mathbf{u}$ doğrusuna göre yüksekliği, $\mathbf{v}$ ile $\mathbf{w}$'nin yüksekliklerinin toplamıdır. Bu yüzden $\mathbf{u}$, $\mathbf{v} + \mathbf{w}$ üzerindeki alan, öbür iki alanın toplamıdır. @fig:linearity-in-a-row bunu gösteriyor. İşaretli alanlar için bu, koşulsuz geçerlidir: $D(\mathbf{u}, \mathbf{v} + \mathbf{w}) = D(\mathbf{u}, \mathbf{v}) + D(\mathbf{u}, \mathbf{w})$. Koordinatlarda bu, $a(d + d') - b(c + c') = (ad - bc) + (ad' - bc')$ kuralıdır.

::: figure fig:linearity-in-a-row {fig=a1-linearity-in-a-row width=0.95}
Alan, bir kenarda doğrusaldır. (a) $\mathbf{u} = (3, 0)$, $\mathbf{v} = (0.5, 1)$ üzerindeki ve $\mathbf{u}$, $\mathbf{w} = (1, 1.5)$ üzerindeki paralelkenarların alanları 3 ve 4.5'tir. (b) $\mathbf{u}$ ile $\mathbf{v} + \mathbf{w} = (1.5, 2.5)$ üzerindeki paralelkenarın $\mathbf{u}$ doğrusuna göre yüksekliği $1 + 1.5$, alanı $3 + 4.5 = 7.5$'tir.
:::

::: definition def:determinant (Determinant)
$n \times n$ matrisler için bir determinant fonksiyonu, her $n \times n$ boyutlu $A$ matrisine bir $D(A)$ sayısı veren ve şu üç özelliğe sahip bir $D$ kuralıdır:

1. $D$ her satırda doğrusaldır: diğer satırlar sabit kalırsa her yerde $D(\dots, \mathbf{r} + \mathbf{s}, \dots) = D(\dots, \mathbf{r}, \dots) + D(\dots, \mathbf{s}, \dots)$ ve $D(\dots, c\mathbf{r}, \dots) = c\, D(\dots, \mathbf{r}, \dots)$ olur;
2. $A$'nın iki satırı eşitse $D(A) = 0$ olur;
3. $D(I) = 1$.

@thm:det-unique gereğince her $n$ için tek bir determinant fonksiyonu vardır. Bu fonksiyonun $A$'daki değerine $A$'nın **determinant**ı denir ve $\det A$ ya da $|A|$ diye yazılır.
:::

::: lean def:determinant
:::

Çubuklu gösterimde satırlar iki dikey çizgi arasına yazılır: $\begin{vmatrix} a & b \\ c & d \end{vmatrix} = \det \begin{bmatrix} a & b \\ c & d \end{bmatrix}$. $n = 1$ için tek determinant fonksiyonu $D([a]) = a$'dır, çünkü 1. ve 3. kurallara göre $D([a]) = a\,D([1]) = a$ olur.

Üç kural hesap yapmaya yeter. İşte $2 \times 2$ durumu. Satırları $(a, b) = a\mathbf{e}_1 + b\mathbf{e}_2$ ve $(c, d) = c\mathbf{e}_1 + d\mathbf{e}_2$ diye yazın ve 1. kuralı önce 1. satırda, sonra 2. satırda kullanın:
$$ D\!\begin{bmatrix} a & b \\ c & d \end{bmatrix} = ac\, D(\mathbf{e}_1, \mathbf{e}_1) + ad\, D(\mathbf{e}_1, \mathbf{e}_2) + bc\, D(\mathbf{e}_2, \mathbf{e}_1) + bd\, D(\mathbf{e}_2, \mathbf{e}_2) . $$
2\. kural ilk ve son terimi yok eder, 3. kural da $D(\mathbf{e}_1, \mathbf{e}_2) = 1$ verir. Sonraki önerme $D(\mathbf{e}_2, \mathbf{e}_1) = -1$ verir. Böylece
$$ \det \begin{bmatrix} a & b \\ c & d \end{bmatrix} = ad - bc , $$ {#eq:det-two}
bulunur. Bu, @sec:volume kısmındaki işaretli alandır ve @eq:inverse-two içinde matrisin tersinin olup olmadığına karar veren sayıdır.

## Üç sonuç

Üç kural, Bölüm 2'deki her satır işleminin etkisini verir.

::: proposition prop:axiom-consequences (Satır işlemleri ve bir determinant fonksiyonu)
$D$ bir determinant fonksiyonu ve $A$ bir $n \times n$ matris olsun.

1. $A$'nın bir satırı sıfırsa $D(A) = 0$ olur.
2. $B$, $A$'dan iki satırın yer değiştirmesiyle elde edilirse $D(B) = -D(A)$ olur.
3. $B$, $A$'dan $j$. satırın $c$ katının $i$. satıra eklenmesiyle elde edilirse ($i \neq j$) $D(B) = D(A)$ olur.
:::

::: proof
*Madde 1.* Sıfır satırı, kendisinin $0$ katıdır. Bu yüzden 1. kurala göre $D(A) = 0 \cdot D(A) = 0$ olur.

*Madde 3.* 1. kuralı $i$. satırda kullanırsak $D(\dots, \mathbf{r}_i + c\mathbf{r}_j, \dots, \mathbf{r}_j, \dots) = D(\dots, \mathbf{r}_i, \dots, \mathbf{r}_j, \dots) + c\, D(\dots, \mathbf{r}_j, \dots, \mathbf{r}_j, \dots)$ buluruz. Son matriste $j$. satır iki yerde bulunur, bu yüzden 2. kurala göre değeri 0'dır.

*Madde 2.* Yalnızca $i$. ve $j$. satırları yazıyoruz, çünkü diğer satırlar sabit kalır. Her iki yerinde de $\mathbf{r}_i + \mathbf{r}_j$ bulunan matrisin iki satırı eşittir. Önce 2. kuralı, sonra her iki yerde 1. kuralı kullanırsak şunu buluruz:
$$ 0 = D(\mathbf{r}_i + \mathbf{r}_j, \mathbf{r}_i + \mathbf{r}_j) = D(\mathbf{r}_i, \mathbf{r}_i) + D(\mathbf{r}_i, \mathbf{r}_j) + D(\mathbf{r}_j, \mathbf{r}_i) + D(\mathbf{r}_j, \mathbf{r}_j) . $$
İlk ve son terim 2. kurala göre 0'dır. Böylece $D(\mathbf{r}_j, \mathbf{r}_i) = -D(\mathbf{r}_i, \mathbf{r}_j)$ olur.
:::

::: lean prop:axiom-consequences
:::

Bölüm 2'deki üçüncü satır işlemi, yani $c \neq 0$ için $R_i \to cR_i$, $D$'yi $c$ ile çarpar. Bu, 1. kuraldır. Böylece her satır işlemi $D$'nin değerini, $D$'ye bağlı olmayan bir sayıyla çarpar: $-1$ ile, $c$ ile ya da $1$ ile. 3. madde, @fig:shear-preserves-area içindeki kaymanın şimdi her boyuttaki hâlidir.

## Tek bir determinant

::: theorem thm:det-unique (Tek bir determinant)
Her $n \ge 1$ için $n \times n$ matrisler üzerinde tek bir determinant fonksiyonu vardır.
:::

::: proof
Önce en çok bir tane vardır. $D$ ve $D'$ iki determinant fonksiyonu, $A$ da bir $n \times n$ matris olsun. Gauss-Jordan indirgemesi (@alg:gauss-jordan), $A$'yı satır işlemleriyle indirgenmiş basamak biçimi olan $R$'ye götürür. @prop:axiom-consequences ve 1. kurala göre her işlem $D$ ve $D'$ fonksiyonlarını aynı sıfırdan farklı sayıyla çarpar. Bu yüzden aynı $m \neq 0$ sayısı için $D(R) = m\,D(A)$ ve $D'(R) = m\,D'(A)$ olur. $R = I$ ise 3. kurala göre $D(R) = D'(R) = 1$ olur. $R \neq I$ ise $R$'nin pivot sayısı $n$'den azdır, bu yüzden son satırı sıfırdır ve @prop:axiom-consequences içindeki 1. maddeye göre $D(R) = D'(R) = 0$ olur. Her iki durumda da $D(R) = D'(R)$ olur ve böylece $D(A) = D'(A)$ bulunur.

İkinci olarak, bir tane vardır. @sec:permutations kısmındaki @thm:det-formula bir fonksiyon yazar ve üç kuralı onun için kontrol eder.
:::

::: lean thm:det-unique
:::

Teklik ispatı aynı zamanda bir yöntemdir. $\det A$ değerini, $A$'yı indirgeyen satır işlemlerinden hesaplar ve @sec:by-elimination bunu hızlı hâle getirir. Varlık daha çok çaba ister, çünkü yöntem, $A$'nın iki farklı indirgemesinin aynı sayıyı verdiğini göstermez. Hiçbir seçime bağlı olmayan bir formül bunu çözer.

::: remark rem:exchange-rule (2. kuralın başka bir biçimi)
Pek çok kitap, 2. kural yerine @prop:axiom-consequences içindeki 2. maddeyi kural olarak alır: iki satırın yer değiştirmesi işareti değiştirir. Gerçek ve karmaşık sayılar için bu iki biçim aynı şeyi söyler. $A$'nın iki satırı eşitse, bu satırların yer değiştirmesi $A$'yı olduğu gibi bırakır ve $D(A)$'nın işaretini değiştirir. Böylece $D(A) = -D(A)$ ve $D(A) = 0$ olur. Son adım 2'ye böler. @sec:general-solution kısmındaki, $1 + 1 = 0$ olan ve iki elemanı 0 ile 1 olan cisimde yer değiştirme biçimi eşit satırlar hakkında hiçbir şey söylemez ve doğru olan 2. kuraldır. @exr:lights-out bu cisimde hesap yapar.
:::

::: pitfall pit:det-sum
Determinant her satırda doğrusaldır, bütün matriste değil. Genel olarak $\det(A + B) \neq \det A + \det B$ olur. $A = B = I_2$ için sol taraf $\det(2I_2) = 4$, sağ taraf 2'dir.
:::

::: pitfall pit:det-scalar
Bütün matrisi $c$ ile çarpmak, $n$ satırının her birini $c$ ile çarpar. Bu yüzden $\det(cA) = c^n \det A$ olur, $c \det A$ değil. Uzayda bir küpün bütün ayrıtlarını iki katına çıkarmak hacmini $2^3 = 8$ ile çarpar.
:::

::: check chk:three-rules
1. Yalnızca üç kuralı kullanarak $\det \begin{bmatrix} 0 & 3 \\ 2 & 0 \end{bmatrix}$ değerini bulun.
2. $3 \times 3$ boyutlu bir $A$ matrisi için $\det A = 5$'tir. $\det(2A)$ ile $\det(-A)$ değerini ve $A$'nın 1. ile 3. satırları yer değiştirmiş hâlinin determinantını bulun.
3. $A$'nın 3. satırı, 1. satırı ile 2. satırının toplamıdır. $\det A = 0$ olduğunu gösterin.
:::
