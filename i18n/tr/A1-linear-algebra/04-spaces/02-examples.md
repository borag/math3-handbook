---
title: Örnekler
source: content/A1-linear-algebra/04-spaces/02-examples.md
source_hash: "ea2bacb1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir vektör uzayı için bir küme, bir toplama, bir skaler çarpma, bir sıfır ve negatifler gerekir ve sekiz kural geçerli olmalıdır. Aşağıdaki her örnekte işlemler, nesnelerin taşıdığı sayılar üzerinde işler: elemanlar, katsayılar ya da değerler. Kurallar bu durumda geçerlidir, çünkü aynı kurallar gerçek sayılar için geçerlidir. Bu kısım, cildin geri kalanında kullanılan örnekleri gözden geçirir.

## Listeler ve tablolar

$\mathbb{R}^n$ uzayı, @prop:vector-arithmetic gereğince ilk örnektir. $m \times n$ matrislerin $\mathbb{R}^{m \times n}$ kümesi ikinci örnektir. Aynı boyutlu matrisler eleman eleman toplanır ve bir sayı her elemanı çarpar (@sec:matrices-as-maps). Sıfır, sıfır matristir ve $A = [a_{ij}]$ matrisinin negatifi $-A = [-a_{ij}]$ matrisidir. Sekiz kuralın her biri, $mn$ yerin her birinde gerçek sayıların bir kuralıdır. Aslında $m \times n$ bir matris, bir dikdörtgen içinde yazılmış $mn$ sayılık bir listedir ve işlemler şekle bakmaz. Bir vektör uzayı olarak $\mathbb{R}^{2 \times 3}$, elemanları iki satıra yerleştirilmiş $\mathbb{R}^6$'dır.

Matris çarpımının burada bir rolü yoktur. Bir vektör uzayında iki vektörün çarpımı yoktur ve matrisleri vektör olarak ele aldığımızda yalnızca toplamlarını ve katlarını kullanırız.

## Polinomlar

Bir $n \ge 0$ doğal sayısı için $\mathcal{P}_n$, katsayıları $a_0, \dots, a_n$ gerçek sayı olan
$$ p(x) = a_0 + a_1 x + a_2 x^2 + \dots + a_n x^n $$
biçimindeki polinomların kümesi olsun. $p$'nin derecesi, $a_k \neq 0$ olan en büyük $k$'dir. Bu yüzden $\mathcal{P}_n$, derecesi en çok $n$ olan polinomları ve bütün katsayıları 0 olan sıfır polinomunu içerir. İki polinom katsayı katsayı toplanır ve bir sayı her katsayıyı çarpar:
$$ (p + q)(x) = (a_0 + b_0) + (a_1 + b_1)x + \dots + (a_n + b_n)x^n, \qquad (cp)(x) = ca_0 + ca_1 x + \dots + ca_n x^n . $$
Toplam ve kat yine $\mathcal{P}_n$ içindedir. $\mathcal{P}_n$'nin bir polinomu, $\mathbb{R}^{n+1}$ içindeki katsayı listesi $(a_0, a_1, \dots, a_n)$ ile belirlenir ve iki işlem listeler üzerinde $\mathbb{R}^{n+1}$'in işlemleri gibi işler. Sekiz kural $\mathbb{R}^{n+1}$ içinde geçerli olduğu için $\mathcal{P}_n$ içinde de geçerlidir. Dolayısıyla $\mathcal{P}_n$ bir vektör uzayıdır.

::: example ex:polynomial-sum (Polinomların toplamı)
$\mathcal{P}_2$ içinde $p(x) = 1 + x - x^2$ ve $q(x) = -2 + x^2$ polinomlarını alın. Toplamları $(p + q)(x) = -1 + x$ olur. Bu, derecesi 1 olan bir polinomdur ve hâlâ $\mathcal{P}_2$ içindedir. Katsayı listeleriyle toplam $(1, 1, -1) + (-2, 0, 1) = (-1, 1, 0)$ biçiminde yazılır. @fig:polynomial-space içindeki (a) paneli üç grafiği çizer. Her $x$ için $p + q$'nun yüksekliği, $p$ ve $q$'nun yüksekliklerinin toplamıdır.
:::

::: figure fig:polynomial-space {fig=a1-polynomial-space width=0.95}
Vektör olarak polinomlar. (a) $p(x) = 1 + x - x^2$ ve $q(x) = -2 + x^2$ parabolleri toplanınca yine $\mathcal{P}_2$ içinde olan $p + q$ doğrusunu verir. (b) $2p$, $p/2$ ve $-p$ katları, $p$'nin grafiğini $x$ ekseninden yukarı ve aşağı doğru uzatır.
:::

Her dereceden bütün polinomların $\mathcal{P}$ kümesi de bir vektör uzayıdır. $\mathcal{P}$'nin iki polinomunun dereceleri bir $n$ için en çok $n$'dir, bu yüzden ikisi de $\mathcal{P}_n$ içindedir ve orada onları toplayıp kuralları kontrol edebiliriz. Her $\mathcal{P}_n$, $\mathcal{P}$ içinde yer alır ve $\mathcal{P}_0 \subseteq \mathcal{P}_1 \subseteq \mathcal{P}_2 \subseteq \cdots$ olur. $\mathcal{P}$ uzayı, hiçbir $k$ için kılık değiştirmiş bir $\mathbb{R}^k$ değildir: Bölüm 5, bunun için fazla büyük olduğunu gösterir.

## Fonksiyonlar

Bir polinomun katsayıları, polinomları toplamanın bir yolunu verir. Değerler başka bir yol verir. $p + q$'nun $x$ noktasındaki değeri $p(x) + q(x)$'tir ve bu toplama yolu yalnızca polinomlar için değil, gerçek değerli her fonksiyon için işler. $S$ bir küme olsun. $S$'den $\mathbb{R}$'ye giden bütün $f$ fonksiyonlarının kümesini $\mathcal{F}(S)$ ile gösteririz. $\mathcal{F}(S)$ içindeki $f$ ve $g$ için ve bir $c$ gerçek sayısı için $f + g$ toplamı ve $cf$ katı, şu değerlere sahip fonksiyonlardır:
$$ (f + g)(s) = f(s) + g(s), \qquad (cf)(s) = c\,f(s) \qquad \text{her } s \text{ için, tanım kümesi } S. $$ {#eq:pointwise}
İşlemlerin nokta nokta işlediğini söyleriz. $\mathcal{F}(S)$'nin sıfırı, her noktada değeri 0 olan sıfır fonksiyonudur ve $f$'nin negatifi, değerleri $(-f)(s) = -f(s)$ olan $-f$ fonksiyonudur.

::: proposition prop:function-space (Fonksiyonlar bir vektör uzayı oluşturur)
Her $S$ kümesi için, $S$'den $\mathbb{R}$'ye giden fonksiyonların $\mathcal{F}(S)$ kümesi, @eq:pointwise işlemleri, sıfır fonksiyonu ve $-f$ negatifleriyle birlikte bir vektör uzayıdır.
:::

::: proof
@eq:pointwise içindeki toplam ve kat, $S$'den $\mathbb{R}$'ye giden fonksiyonlardır, bu yüzden $\mathcal{F}(S)$ içindedirler. İki fonksiyon, her noktada aynı değere sahipse eşittir. Bu yüzden her kural, her $s$ noktasındaki değerler hakkında bir ifadedir ve orada gerçek sayıların bir kuralıdır. Örneğin 7. kural $c(f + g) = cf + cg$ olmasını ister. $s$ noktasında sol tarafın değeri $c\,(f(s) + g(s))$, sağ tarafın değeri $c\,f(s) + c\,g(s)$'tir ve bunlar gerçek sayılarda dağılma özelliğiyle eşittir. 3. kural $s$ noktasında $f(s) + 0 = f(s)$, 4. kural ise $f(s) + (-f(s)) = 0$ biçiminde okunur. Öbür kurallar da aynı yolla gösterilir.
:::

Önerme, küçük ya da büyük her $S$ kümesi için geçerlidir. $S = \{1, 2, \dots, n\}$ olduğunda $S$ üzerindeki bir fonksiyon $n$ değerlik bir listedir ve @sec:r-n, $\mathbb{R}^n$'nin vektörlerini zaten bu biçimde okumuştu. O zaman @eq:pointwise işlemleri $\mathbb{R}^n$'nin işlemleridir, yani $\mathbb{R}^n$, $\mathcal{F}(\{1, \dots, n\})$'dir. $S$, $[0, 1]$ aralığı olduğunda bir vektör, bütün aralık üzerinde tanımlı bir fonksiyondur ve grafiği bir eğridir. @fig:function-space iki durumu yan yana koyar.

::: figure fig:function-space {fig=a1-function-space width=0.95}
Fonksiyon uzaylarından iki vektör. (a) $\{1, 2, 3\}$ kümesi üzerindeki bir fonksiyonun üç değeri vardır, burada 2, $-1$ ve 1.5. Bu yüzden $\mathbb{R}^3$'ün $(2, -1, 1.5)$ vektörüdür. (b) $[0, 1]$ aralığı üzerindeki bir $f$ fonksiyonunun sonsuz sayıda noktanın her birinde bir değeri vardır. $2f$ katı her değeri iki katına çıkarır.
:::

Benzer biçimde $\mathbb{R}^{m \times n}$, $1 \le i \le m$ ve $1 \le j \le n$ olan $(i, j)$ ikililerinin $S$ kümesi için $\mathcal{F}(S)$'dir. $\mathcal{P}_n$ de $\mathcal{F}(\mathbb{R})$ içinde yer alır, çünkü bir polinom gerçek doğru üzerinde bir fonksiyondur. İki farklı polinomun bir noktada farklı değerleri vardır, bu yüzden polinomları toplamanın iki yolu, katsayılarla ve değerlerle, aynı polinomu verir.

## Diziler

Gerçek sayıların $(a_0, a_1, a_2, \dots)$ dizisi, $\{0, 1, 2, \dots\}$ kümesi üzerinde bir fonksiyondur: $k$'yi $a_k$'ye gönderir. @prop:function-space gereğince diziler bir vektör uzayı oluşturur. Diziler terim terim toplanır ve bir sayı her terimi çarpar, @fig:spaces-opening içindeki üçüncü panelde olduğu gibi. Bir dizi, sonsuz sayıda elemanı olan bir vektördür.

::: example ex:fibonacci-sum (Fibonacci kuralına uyan diziler)
$(0, 1, 1, 2, 3, 5, 8, 13, \dots)$ Fibonacci dizisi ve $(2, 1, 3, 4, 7, 11, 18, 29, \dots)$ Lucas dizisi, her ikisi de şu kurala uyar:
$$ a_{k+2} = a_{k+1} + a_k \qquad \text{şu değerler için: } k = 0, 1, 2, \dots $$ {#eq:fibonacci-rule}
Toplamları $(2, 2, 4, 6, 10, 16, 26, 42, \dots)$ dizisidir ve bu da kurala uyar: $4 = 2 + 2$, $6 = 4 + 2$, $10 = 6 + 4$. Bu bir rastlantı değildir. $\mathbf{a}$ ve $\mathbf{b}$, @eq:fibonacci-rule kuralına uyuyorsa
$$ a_{k+2} + b_{k+2} = (a_{k+1} + a_k) + (b_{k+1} + b_k) = (a_{k+1} + b_{k+1}) + (a_k + b_k) , $$
bu yüzden $\mathbf{a} + \mathbf{b}$ de kurala uyar. Aynı biçimde $c\mathbf{a}$ ve sıfır dizisi de kurala uyar.
:::

Demek ki @eq:fibonacci-rule kuralına uyan diziler iki işlem altında kapalıdır. Bir sonraki kısım, böyle bir kümenin sekiz kuralı yeniden kontrol etmeye gerek kalmadan kendi başına bir vektör uzayı olduğunu gösterir. Aynısı $A\mathbf{x} = \mathbf{0}$ homojen sisteminin çözümleri için de geçerlidir (@prop:homogeneous-closed). Her durumda küme, daha büyük bir vektör uzayının içinde yer alır ve onun işlemleri altında kapalıdır. Bu tür kümeler @sec:subspaces kısmının konusudur.

Bu kitabın Lean kütüphanesi $\mathcal{F}(S)$'yi, Lean fonksiyonlarının `S → ℝ` tipi olarak yazar. Mathlib onu zaten $\mathbb{R}$ üzerinde bir modül yapar ve işlemleri @eq:pointwise işlemleridir. Bağlı teorem, sekiz kuralı bu modülden kurar.

::: lean prop:function-space
:::

::: check chk:examples
1. $\mathcal{P}_3$ içinde $2(1 - x + x^3) - 3(x - x^2)$ ifadesini hesaplayın. $\mathbb{R}^4$ içindeki katsayı listesi nedir?
2. $S = \{a, b\}$ iki noktalı bir küme olsun. $\mathcal{F}(S)$, Bölüm 1'deki hangi uzayın kılık değiştirmiş hâlidir?
3. $(1, 3, 4, 7, 11, \dots)$ dizisi @eq:fibonacci-rule kuralına uyar. Onu, Fibonacci dizisinin bir katı ile Lucas dizisinin bir katının toplamı olarak yazın.
:::
