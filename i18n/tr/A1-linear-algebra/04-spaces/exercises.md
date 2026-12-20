---
title: Alıştırmalar
source: content/A1-linear-algebra/04-spaces/exercises.md
source_hash: "9c75fa31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:which-subspaces {level=1}
Bu kümelerden hangileri alt uzaydır? Her biri için ya @thm:subspace-test testini geçtiğini ispatlayın ya da sağlanmayan bir koşulu bir örnekle belirtin.

1. $\mathbb{R}^3$ içindeki, $x = 2y$ ve $z = 0$ olan $(x, y, z)$ vektörleri.
2. $\mathbb{R}^2$ içindeki, $x^2 = y^2$ olan $(x, y)$ vektörleri.
3. $\mathbb{R}^3$ içindeki, $x - y + 3z = 0$ olan $(x, y, z)$ vektörleri.
4. $\mathbb{R}^2$ içindeki, $xy \ge 0$ olan $(x, y)$ vektörleri.
5. $\mathcal{P}_3$ içindeki, $p(2) = 0$ ve $p(-2) = 0$ olan $p$ polinomları.
:::

::: exercise exr:span-membership {level=1}
1. $\mathbb{R}^3$ içinde $(3, 1, 5)$ vektörü, $(1, 0, 1)$ ve $(1, 1, 2)$ vektörlerinin germesinde midir? $(1, 2, 3)$ vektörü bu germede midir?
2. $\mathcal{P}_2$ içinde $2 + 3x - x^2$ polinomu, $1 + x$, $x - x^2$ ve $1 + x^2$ polinomlarının germesinde midir? Öyleyse ağırlıkları bulun.
3. $(1, 1)$ ve $(1, -1)$ vektörlerinin $\mathbb{R}^2$'yi gerdiğini gösterin.
:::

::: exercise exr:axioms-check {level=1}
1. $\mathbb{R}^2$ kümesinde olağan toplamayı koruyun ve $c \ge 0$ için $c \odot (x, y) = (cx, cy)$, $c < 0$ için $c \odot (x, y) = (0, 0)$ olarak tanımlayın. Sekiz kuraldan hangileri sağlanmaz?
2. Pozitif gerçek sayıların $V$ kümesinde toplamı $x \oplus y = xy$, katı da $c \odot x = x^c$ olarak tanımlayın. Sıfır vektörünü ve $x$'in negatifini bulun, sekiz kuralı kontrol edin. $V$ bir vektör uzayı mıdır?
3. $\mathbb{R}$ kümesinde $x \oplus y = x + y + 1$ ve $c \odot x = cx + c - 1$ olarak tanımlayın. Sıfır vektörünü bulun ve $\mathbb{R}$'nin bu işlemlerle bir vektör uzayı olup olmadığına karar verin.
:::

::: exercise exr:null-column-small {level=1}
Her matris için $N(A)$'yı geren temel çözümleri ve $C(A)$ için bir denklemi ya da denklemleri bulun.

1. $A = \begin{bmatrix} 1 & 2 \\ 3 & 6 \end{bmatrix}$.
2. $A = \begin{bmatrix} 1 & 0 & -1 \\ 0 & 1 & 2 \end{bmatrix}$.
3. $A = \begin{bmatrix} 1 & 1 \\ 1 & 2 \\ 1 & 3 \end{bmatrix}$.
:::

::: exercise exr:f2-arithmetic {level=1}
1. $\mathbb{F}_2^4$ içinde $(1, 0, 1, 1) + (1, 1, 0, 1)$ toplamını hesaplayın ve $\operatorname{span}((1, 1, 0, 0), (0, 1, 1, 0))$ kümesinin dört vektörünü sıralayın.
2. 3'e bölümdeki kalanlar olan $\mathbb{F}_3 = \{0, 1, 2\}$ için toplama ve çarpma tablolarını yazın. Sıfırdan farklı her elemanın tersini bulun ve $\mathbb{F}_3$'ün bir cisim olduğu sonucuna varın.
3. $\mathbb{F}_3^2$ kaç vektör içerir? Orijinden geçen kaç doğrusu vardır?
:::

::: exercise exr:sum-intersection-small {level=1}
$\mathbb{R}^3$ içinde $U = \operatorname{span}((1, 0, 0), (0, 1, 0))$ ve $W = \operatorname{span}((0, 1, 1))$ olsun.

1. $U + W$ ve $U \cap W$ kümelerini bulun. Toplam direkt midir?
2. Şimdi $W' = \operatorname{span}((1, 1, 0), (0, 1, 1))$ olsun. $U + W'$ ve $U \cap W'$ kümelerini bulun.
:::

::: exercise exr:null-column-space {level=2}
$A = \begin{bmatrix} 1 & 2 & 0 & 3 \\ 2 & 4 & 1 & 4 \\ 3 & 6 & 1 & 7 \end{bmatrix}$ olsun.

1. $\operatorname{rref}(A)$ matrisini ve temel çözümleri bulun. $N(A)$'yı bir germe olarak yazın.
2. $C(A)$'yı $A$'nın iki sütununun germesi olarak yazın ve onun için bir $\alpha b_1 + \beta b_2 + \gamma b_3 = 0$ denklemi bulun.
3. @alg:column-space-test ile $(1, 3, 4)$ ve $(1, 3, 5)$ vektörlerinin $C(A)$ içinde olup olmadığına karar verin. İçinde olan için $A\mathbf{x} = \mathbf{b}$ denkleminin bir çözümünü, sonra da bütün çözümlerini verin.
:::

::: exercise exr:recurrence-subspace {level=2}
$W$, her $k \ge 0$ için $a_{k+2} = a_{k+1} + 2a_k$ olan $(a_0, a_1, a_2, \dots)$ dizilerinin kümesi olsun.

1. $W$'nin dizilerin uzayının bir alt uzayı olduğunu gösterin.
2. $(1, r, r^2, r^3, \dots)$ dizisinin $W$ içinde olduğu $r$ sayılarını bulun.
3. $W$'nin $a_0 = 0$, $a_1 = 3$ olan dizisini 2. kısımdaki dizilerin bir bileşimi olarak yazın. Sonra $a_k$ için bir formül verin.
:::

::: exercise exr:matrix-subspaces {level=2}
$2 \times 2$ matrislerin bu kümelerinden hangileri $\mathbb{R}^{2 \times 2}$'nin alt uzaylarıdır? Her cevap için bir gerekçe verin ve her alt uzay için onu geren bir matris listesi yazın.

1. Simetrik matrisler.
2. İzi $a_{11} + a_{22} = 0$ olan matrisler.
3. Üst üçgen matrisler.
4. Tersinir matrisler.
5. $A^2 = 0$ olan $A$ matrisleri.
6. Sabit $B = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ matrisi için $AB = BA$ olan $A$ matrisleri.
:::

::: exercise exr:function-subspaces {level=2}
Bu kümelerden hangileri $\mathcal{F}(\mathbb{R})$'nin alt uzaylarıdır? Her cevap için bir gerekçe verin.

1. $f(0) = 0$ olan $f$ fonksiyonları.
2. $f(0) = 1$ olan $f$ fonksiyonları.
3. Her $x$ için $f(x + 1) = f(x)$ olan $f$ fonksiyonları.
4. Her $x$ için $f(x) \ge 0$ olan $f$ fonksiyonları.
5. Sonlu sayıda nokta dışında her yerde 0 olan $f$ fonksiyonları.
6. Her $x$ için $\lvert f(x) \rvert \le 1$ olan $f$ fonksiyonları.
:::

::: exercise exr:even-odd {level=2}
1. $f(x) = x^3 + 2x^2 - x + 5$ fonksiyonunu ve $x \neq 1$, $x \neq -1$ için $g(x) = 1/(1 - x)$ fonksiyonunu bir çift kısma ve bir tek kısma ayırın.
2. $\mathcal{P}_n$ içinde çift polinomların $x$'in çift kuvvetleri, tek polinomların tek kuvvetleri tarafından gerildiğini ve $\mathcal{P}_n$'nin bunların direkt toplamı olduğunu gösterin.
3. $P$, $\mathbb{R}^n$ içindeki bir vektörün elemanlarının sırasını tersine çeviren matris olsun, yani $P^2 = I$. $\mathbb{R}^n$'nin, $P\mathbf{v} = \mathbf{v}$ olan vektörlerle $P\mathbf{v} = -\mathbf{v}$ olan vektörlerin direkt toplamı olduğunu gösterin. $(1, 2, 3, 4)$ vektörünü ayırın.
:::

::: exercise exr:negatives-from-axioms {level=2}
Her önermeyi sekiz kuraldan ve @sec:axioms kısmındaki sonuçlardan ispatlayın. Kullandığınız her kuralı belirtin.

1. $c\mathbf{v} = \mathbf{0}$ ise $c = 0$ ya da $\mathbf{v} = \mathbf{0}$.
2. $(-c)\mathbf{v} = -(c\mathbf{v}) = c(-\mathbf{v})$.
3. $\mathbf{u} + \mathbf{w} = \mathbf{v} + \mathbf{w}$ ise $\mathbf{u} = \mathbf{v}$.
4. $\mathbf{v} \neq \mathbf{0}$ ve $c\mathbf{v} = d\mathbf{v}$ ise $c = d$.
:::

::: exercise exr:union-of-two {level=3 lean=true}
$U$ ve $W$, bir $V$ vektör uzayının alt uzayları olsun.

1. $U \cup W$ kümesinin ancak ve ancak $U \subseteq W$ ya da $W \subseteq U$ ise bir alt uzay olduğunu ispatlayın.
2. $V$'nin, ikisi de $V$'den farklı iki alt uzayın birleşimi olamayacağı sonucuna varın.
3. $U + W$ kümesinin, $U \cup W$'yi içeren en küçük alt uzay olması anlamında, $U \cup W$'nin germesi olduğunu gösterin.
:::

::: exercise exr:hamming-distance {level=3}
$\mathbb{F}_2^n$ içindeki iki kelime arasındaki uzaklık, kelimelerin farklı olduğu yerlerin sayısıdır. Bir kelimenin ağırlığı, içindeki 1'lerin sayısıdır.

1. $\mathbf{u}$ ile $\mathbf{v}$ arasındaki uzaklığın $\mathbf{u} + \mathbf{v}$ kelimesinin ağırlığı olduğunu gösterin.
2. Hamming kodunun sıfırdan farklı her kelimesinin ağırlığının en az 3 olduğunu gösterin. Ağırlığı 1 ya da 2 olan bir kelimenin $H$'nin bir sütununu sıfır yapacağını ya da iki sütununu eşit yapacağını kullanın.
3. İki farklı kod kelimesinin en az 3 yerde farklı olduğu sonucuna ve tek hatalı bir kelimenin gönderilen kod kelimesine, öbür kod kelimelerinden daha yakın olduğu sonucuna varın.
4. 16 kod kelimesini sıralayın ve her ağırlıktan olanları sayın.
:::

::: exercise exr:same-null-space {level=3}
$A$, $m \times n$ boyutlu bir matris olsun.

1. Her tersinir $m \times m$ boyutlu $E$ matrisi için $N(EA) = N(A)$ olduğunu gösterin. $N(A) = N(\operatorname{rref}(A))$ sonucuna varın.
2. Her $n \times p$ boyutlu $B$ matrisi için $C(AB) \subseteq C(A)$ ve $N(B) \subseteq N(AB)$ olduğunu gösterin.
3. $B$ tersinir olduğunda $C(AB) = C(A)$ olduğunu gösterin ve $C(AB) \neq C(A)$ olan bir örnek verin.
4. $N(A^{\mathsf T}A) = N(A)$ olduğunu gösterin. $\mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = \lVert A\mathbf{x} \rVert^2$ eşitliğini kullanın.
:::

::: exercise exr:subspaces-of-plane {level=3}
$S$, $\mathbb{R}^2$'nin bir alt uzayı olsun.

1. $S \neq \{\mathbf{0}\}$ olsun ve $S$ içinde $\mathbf{v} \neq \mathbf{0}$ alın. $S$'nin $\operatorname{span}(\mathbf{v})$ doğrusunu içerdiğini gösterin.
2. $S$'nin bu doğrunun üzerinde olmayan bir $\mathbf{w}$ vektörünü de içerdiğini varsayın. $\mathbf{v}$ ve $\mathbf{w}$ vektörlerinin $\mathbb{R}^2$'yi gerdiğini, dolayısıyla $S = \mathbb{R}^2$ olduğunu gösterin. Sütunları birbirinin katı olmayan bir $2 \times 2$ matrisin tersinir olduğunu kullanabilirsiniz.
3. $\mathbb{R}^2$'nin alt uzaylarının $\{\mathbf{0}\}$, orijinden geçen doğrular ve $\mathbb{R}^2$ olduğu sonucuna varın.
:::

::: exercise exr:finite-union {level=4 source=roman2008}
Bu alıştırma, @exr:union-of-two içindeki sonucu daha fazla alt uzaya genişletir.

1. $U_1, \dots, U_k$, bir gerçek $V$ vektör uzayının, her biri $V$'den farklı alt uzayları olsun. $V \neq U_1 \cup \dots \cup U_k$ olduğunu gösterin. Bir yol: $U_1$ dışında bir $\mathbf{u}$ seçin, tümevarımla $U_2 \cup \dots \cup U_k$ dışında bir $\mathbf{w}$ vektörü seçin; $k + 1$ farklı $t$ sayısı için $\mathbf{w} + t\mathbf{u}$ vektörlerine bakın ve ikisinin aynı $U_i$ içinde olduğunu gösterin.
2. İspat $\mathbb{R}$'nin hangi özelliğini kullandı? $\mathbb{F}_2^2$'nin, orijinden geçen üç doğrusunun birleşimi olduğunu gösterin.
3. $F$, $q$ elemanlı bir cisim olsun. $F^2$'nin orijinden geçen tam $q + 1$ doğrusu olduğunu ve $F^2$'nin bunların birleşimi olduğunu gösterin.

Roman, alt uzayların birleşimlerini her büyüklükteki cisim üzerinde ele alır [@roman2008, Bölüm 1].
:::

::: exercise exr:fibonacci-space {level=4 compute=true source=hefferon2020}
$W$, $a_{k+2} = a_{k+1} + a_k$ olan dizilerin alt uzayı olsun.

1. $W$'nin bir dizisinin $a_0$ ve $a_1$ ile belirlendiğini ve $\mathbf{a} \mapsto (a_0, a_1)$ dönüşümünün, $W$ ile $\mathbb{R}^2$ arasında toplamları ve katları koruyan bire bir bir eşleme olduğunu gösterin.
2. $(1, r, r^2, \dots)$ dizisinin $W$ içinde olduğu iki $r$ sayısını bulun ve Fibonacci dizisini bu iki dizinin bir bileşimi olarak yazın. Bu, $\varphi = (1 + \sqrt5)/2$ ve $\psi = (1 - \sqrt5)/2$ için $F_k = (\varphi^k - \psi^k)/\sqrt5$ Binet formülünü verir.
3. $F_k$'yi kuralla tam sayı aritmetiğinde ve Binet formülüyle `float64` içinde hesaplayan bir program yazın. Formülün yuvarlanmış değerinin $F_k$'den farklı olduğu ilk $k$ değerini bulun ve nedenini açıklayın.
4. Formülü kullanarak $F_{k+1}/F_k$ oranının $\varphi$'ye yaklaştığını gösterin.

Hefferon, doğrusal yineleme bağıntılarını vektör uzaylarıyla kitabının bir konusunda çözer [@hefferon2020, Konu: Linear Recurrences].
:::

## Konuşalım

- Bir arkadaşınızla, bir vektör uzayının sekiz kuralının neden uzunluklar, açılar ya da iki vektörün çarpımı hakkında hiçbir şey söylemediğini tartışın. Bölüm 1'deki hangi sonuçlar bir fonksiyon uzayında geçerli kalır, hangileri için daha fazlası gerekir?
- Bir alt uzayın neden orijinden geçmesi gerektiğini bir arkadaşınıza açıklayın. Düzlemde orijinden geçmeyen bir doğru kullanın ve testin hangi koşulunun ilk önce sağlanmadığını gösterin.
- Hamming kodunun 4 veri biti için neden tam 3 denetim bitine ihtiyaç duyduğunu tartışın. 15 yer ve 4 denetim biti olduğunda ne değişir?
- Birine alt uzay testini düzlemdeki üç kümeyle öğretin: orijinden geçen bir doğru, bir çember ve iki eksen. Her küme için sağlanmayan koşulu onun bulmasına izin verin.
- Küçük bir proje: kısa bir mesajı, bir arkadaşınızın yaptığı ve her 7'lik blokta bir bitini değiştirebileceği “gürültülü bir hat” üzerinden gönderin. Her harfi Hamming kodunun iki bloğu olarak kodlayın, sendromla çözün ve mesajı aslıyla karşılaştırın.
