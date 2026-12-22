---
title: Alıştırmalar
source: content/A1-linear-algebra/08-eigenvalues/exercises.md
source_hash: "e307f2e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:eig-find-two {level=1}
Her matris için özdeğerleri ve her özdeğer için bir özvektör bulun.

1. $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$
2. $\begin{bmatrix} 5 & -2 \\ 6 & -2 \end{bmatrix}$
3. $\begin{bmatrix} 0 & 1 \\ -2 & 3 \end{bmatrix}$

Her cevabı $A\mathbf{v} = \lambda\mathbf{v}$ ile kontrol edin. Özdeğerlerin toplamını ve çarpımını da iz ve determinantla kontrol edin.
:::

::: exercise exr:eig-test-vectors {level=1}
$A = \begin{bmatrix} 1 & 2 & 0 \\ 2 & 1 & 0 \\ 0 & 0 & 3 \end{bmatrix}$ olsun. $(1, 1, 0)$, $(1, -1, 0)$, $(0, 0, 1)$ ve $(1, 0, 0)$ vektörlerinden hangileri $A$'nın özvektörüdür ve hangi özdeğerler için? $E_3$ özuzayının bir tabanını ve boyutunu bulun.
:::

::: exercise exr:eig-charpoly-three {level=1}
Her matrisin karakteristik polinomunu ve özdeğerlerini bulun. İkincisi için @eq:eig-charpoly-small kullanın.

1. $\begin{bmatrix} 1 & 2 & 3 \\ 0 & 4 & 5 \\ 0 & 0 & 6 \end{bmatrix}$
2. $\begin{bmatrix} 0 & 0 & 6 \\ 1 & 0 & -11 \\ 0 & 1 & 6 \end{bmatrix}$
:::

::: exercise exr:eig-from-trace-det {level=1}
1. Bir $2 \times 2$ matrisin izi 5, determinantı 6'dır. Özdeğerlerini bulun.
2. Özdeğerleri 3 ve $-1$ olan, üçgen olmayan bir $2 \times 2$ matris bulun.
3. Bir $3 \times 3$ matrisin özdeğerleri 2, 2 ve $-1$'dir. $\operatorname{tr} A$ ve $\det A$ değerlerini bulun. $A$ tersinir midir?
:::

::: exercise exr:eig-diagonalize-two {level=1}
$A = \begin{bmatrix} 1 & 4 \\ 1 & 1 \end{bmatrix}$ matrisini köşegenleştirin. Ayrışımı kullanarak $A^k$ için bir formül bulun ve iki çarpımla hesapladığınız $A^3$ ile kontrol edin.
:::

::: exercise exr:eig-complex-two {level=1}
$A = \begin{bmatrix} 1 & -2 \\ 1 & 3 \end{bmatrix}$ matrisinin karmaşık özdeğerlerini ve modüllerini bulun. $2 - i$ özdeğeri için bir özvektör bulun ve @prop:eig-real-form içindeki gibi $A = PCP^{-1}$ yazın. $AP = PC$ eşitliğini kontrol edin.
:::

::: exercise exr:eig-polynomial {level=2}
$A\mathbf{v} = \lambda\mathbf{v}$ olsun ve $q(t) = c_0 + c_1 t + \dots + c_m t^m$ bir polinom olsun. $q(A) = c_0 I + c_1 A + \dots + c_m A^m$ yazın.

1. $q(A)\mathbf{v} = q(\lambda)\mathbf{v}$ olduğunu ispatlayın.
2. $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ için $A^3 - 2A + I$ matrisinin özdeğerlerini bulun.
3. $A^2 = A$ ise $A$'nın her özdeğerinin 0 ya da 1 olduğunu ispatlayın.
:::

::: exercise exr:eig-transpose {level=2}
1. $A$ ile $A^{\mathsf T}$ matrislerinin karakteristik polinomlarının aynı olduğunu ispatlayın.
2. $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ için $A^{\mathsf T}$'nin özvektörlerini bulun ve $A$'nın özvektörleriyle karşılaştırın.
3. $A^{\mathsf T}$'nin 5 için her özvektörünün, $A$'nın 2 için her özvektörüne dik olduğunu gösterin.
:::

::: exercise exr:eig-nilpotent {level=2}
Bir $N$ kare matrisi, bir $k \ge 1$ için $N^k = 0$ ise nilpotenttir.

1. Nilpotent bir matrisin tek özdeğerinin 0 olduğunu ispatlayın.
2. Sıfır olmayan nilpotent bir matrisin köşegenleştirilebilir olmadığını ispatlayın.
3. $N = \begin{bmatrix} 0 & 1 & 2 \\ 0 & 0 & 3 \\ 0 & 0 & 0 \end{bmatrix}$ için $p_N$ polinomunu bulun ve $N^3 = 0$ olduğunu kontrol edin.
:::

::: exercise exr:eig-projection {level=2}
$P$, $P^2 = P$ olan bir $n \times n$ matris olsun.

1. Her $\mathbf{x}$ vektörünün $P\mathbf{x}$ ile $\mathbf{x} - P\mathbf{x}$ vektörlerinin toplamı olduğunu, $P\mathbf{x}$ sıfır değilse $E_1$ içinde olduğunu ve $\mathbf{x} - P\mathbf{x}$ sıfır değilse $E_0$ içinde olduğunu ispatlayın.
2. $P$'nin köşegenleştirilebilir olduğunu ve $\operatorname{tr} P = \operatorname{rank} P$ olduğu sonucunu çıkarın.
3. 2\. maddeyi, @ex:eig-gallery içindeki $\frac{1}{5}\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$ izdüşümü için kontrol edin.
:::

::: exercise exr:eig-double-root {level=2}
$\lambda^2 - p\lambda - q = 0$ denkleminin $r \neq 0$ çift katlı köküne sahip olduğunu varsayın; yani $p = 2r$ ve $q = -r^2$ olsun.

1. $a_k = r^k$ ve $a_k = k\,r^k$ dizilerinin ikisinin de $a_{k+2} = p\,a_{k+1} + q\,a_k$ bağıntısını sağladığını ispatlayın.
2. Her çözümün $a_k = (c_1 + c_2 k)\,r^k$ biçiminde olduğunu ispatlayın.
3. $a_0 = 0$ ve $a_1 = 1$ ile $a_{k+2} = 4a_{k+1} - 4a_k$ bağıntısını çözün ve @ex:eig-repeated-root ile karşılaştırın.
:::

::: exercise exr:eig-two-state {level=2}
$0 < a, b < 1$ ve $M = \begin{bmatrix} 1 - a & b \\ a & 1 - b \end{bmatrix}$ olsun. $M$'nin sütunlarının toplamı 1'dir.

1. $M$'nin özdeğerlerinin 1 ve $1 - a - b$ olduğunu gösterin ve her biri için bir özvektör bulun.
2. $|1 - a - b| < 1$ olduğunu gösterin ve $\mathbf{x} = (1, 0)$ için $k \to \infty$ iken $M^k\mathbf{x}$ limitini bulun.
3. $a = 0.1$ ve $b = 0.3$ için limiti hesaplayın. Bölüm 9 böyle bir matrise Markov matrisi der.
:::

::: exercise exr:eig-defective-family {level=3}
$A = \begin{bmatrix} 1 & a & b \\ 0 & 1 & c \\ 0 & 0 & 2 \end{bmatrix}$ matrisi hangi $a$, $b$, $c$ sayıları için köşegenleştirilebilirdir? Her durumda her özdeğerin her iki katlılığını verin.
:::

::: exercise exr:eig-commuting {level=3 lean=true}
$A$ ve $B$, $AB = BA$ olan $n \times n$ matrisler olsun ve $A$'nın $n$ farklı gerçek özdeğeri olsun.

1. $B$'nin $A$'nın her özuzayını kendi içine gönderdiğini ispatlayın.
2. $A$'nın her özvektörünün $B$'nin de özvektörü olduğunu ispatlayın.
3. Aynı $P$ matrisinin hem $A$'yı hem $B$'yi köşegenleştirdiği sonucunu çıkarın.
:::

::: exercise exr:eig-shifted-power {level=3 compute=true}
$G = \begin{bmatrix} 0.95 & 0.05 \\ 0.05 & 0.95 \end{bmatrix}$ olsun; özdeğerleri 1 ve 0.9'dur.

1. Kuvvet yöntemi için bir program yazın ya da @sec:power-method kısmındaki programı kullanın. $\mathbf{x}_0 = (1, 0)$ ile başlayarak $\mathbf{x}_k$'nin ikinci elemanı 1'e $10^{-8}$ kadar yaklaşana dek adımları sayın.
2. Yöntemi bunun yerine $G - 0.85I$ üzerinde çalıştırın. Neden daha az adım gerektirdiğini açıklayın ve adım sayısını özdeğerlerin oranından tahmin edin.
3. $G - 0.95I$ için ne olur? Özdeğerlerle açıklayın.
:::

::: exercise exr:eig-cayley-hamilton {level=3 lean=true}
1. Her $2 \times 2$ matrisin $A^2 - (\operatorname{tr} A)A + (\det A)I = 0$ eşitliğini sağladığını ispatlayın.
2. 1\. maddeyi kullanarak $\det A \neq 0$ iken $A^{-1}$ matrisini $A$ ve $I$ matrislerinin bir bileşimi olarak yazın ve $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ için kontrol edin.
3. $A$, köşegenleştirilebilir bir $n \times n$ matris olsun. @exr:eig-polynomial içindeki gösterimle $p_A(A) = 0$ olduğunu ispatlayın.
:::

::: exercise exr:eig-gershgorin {level=4 source=gershgorin1931}
1931'de Semyon Gershgorin, bir matrisin özdeğerlerinin içinde bulunması gereken bir bölge verdi. $n \times n$ bir $A$ matrisi için $R_i = \sum_{j \neq i} |a_{ij}|$, $i$. satırın köşegen dışındaki elemanlarının mutlak değerlerinin toplamı olsun. $D_i$, $\mathbb{C}$ içinde merkezi $a_{ii}$ ve yarıçapı $R_i$ olan disk olsun.

1. $\mathbf{v} \neq \mathbf{0}$ için $A\mathbf{v} = \lambda\mathbf{v}$ olsun ve $v_i$, $\mathbf{v}$'nin mutlak değeri en büyük olan elemanı olsun. $A\mathbf{v} = \lambda\mathbf{v}$ eşitliğinin $i$. satırını kullanarak $|\lambda - a_{ii}| \le R_i$ olduğunu ispatlayın. Böylece her özdeğer $D_1, \dots, D_n$ disklerinden birinin içindedir.
2. $\begin{bmatrix} 10 & 1 & 0 \\ 1 & 5 & 1 \\ 0 & 1 & 1 \end{bmatrix}$ matrisi için diskleri çizin. Özdeğerler hakkında ne söylüyorlar? Kuvvet yöntemi ve ters yineleme ile yapılan bir hesapla karşılaştırın.
3. Her $i$ için $|a_{ii}| > R_i$ ise matris kesin olarak köşegen baskın (strictly diagonally dominant) bir matristir. Böyle bir matrisin tersinir olduğunu ispatlayın.
:::

::: exercise exr:eig-ab-ba {level=4 source=hornjohnson2013}
$A$, $m \times n$ bir matris ve $B$, $n \times m$ bir matris olsun; $m \le n$ olsun.

1. Blok matrislerin şu özdeşliğini kontrol edin:
$$ \begin{bmatrix} AB & 0 \\ B & 0 \end{bmatrix}\begin{bmatrix} I_m & A \\ 0 & I_n \end{bmatrix} = \begin{bmatrix} I_m & A \\ 0 & I_n \end{bmatrix}\begin{bmatrix} 0 & 0 \\ B & BA \end{bmatrix} . $$
2. @prop:similar-charpoly ve @exr:block-triangular ile $p_{BA}(t) = t^{n-m}\,p_{AB}(t)$ olduğu sonucunu çıkarın. Böylece $AB$ ve $BA$ matrislerinin sıfırdan farklı özdeğerleri aynıdır ve cebirsel katlılıkları da aynıdır.
3. $\mathbf{u}$ ve $\mathbf{w}$, $\mathbb{R}^n$ içinde vektörler olsun. $n \times n$ boyutundaki $\mathbf{u}\mathbf{w}^{\mathsf T}$ matrisinin özdeğerlerini bulun ve $\det(I + \mathbf{u}\mathbf{w}^{\mathsf T}) = 1 + \mathbf{w} \cdot \mathbf{u}$ olduğunu ispatlayın.

Bu özdeşlik [@hornjohnson2013, Kısım 1.3] içinde yer alır ve orada çarpımların özdeğerleri için kullanılır.
:::

## Konuşalım

- Bir özvektörün ne olduğunu bir arkadaşınıza resimle ve formülsüz anlatın. Tek yönde uzatılmış bir lastik bandı ya da bir ekranda uzatılmış bir fotoğrafı kullanın ve dönmeyen yönleri bulun.
- Bir arkadaşınızla tartışın: “tipik” bir $2 \times 2$ matris köşegenleştirilebilir midir? @fig:trace-det-plane ve @ex:eig-family örneğini kullanın ve “tipik” sözcüğünün ne anlama gelmesi gerektiğini söyleyin.
- $I$ ve $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ matrislerinin özdeğerleri, izleri ve determinantları aynıdır. Onları birbirinden ayırmak için hangi sayıları ya da özellikleri hesaplayabileceğinizi tartışın.
- Küçük bir proje: genç ve yetişkin hayvanlardan oluşan bir popülasyon alın. Her yetişkinin yılda ortalama $f$ yavrusu olsun, yavruların $s$ oranında bir kısmı yetişkin olacak kadar hayatta kalsın ve yetişkinlerin $a$ oranında bir kısmı yılı sağ geçirsin. Modeli $\mathbf{u}_{k+1} = A\mathbf{u}_k$ olarak yazın, büyüme hızını en büyük özdeğer olarak bulun ve popülasyonun büyüdüğü $f$ değerlerini bulun.
