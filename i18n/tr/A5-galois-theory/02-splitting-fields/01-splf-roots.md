---
title: Kökler nerede?
source: content/A5-galois-theory/02-splitting-fields/01-splf-roots.md
source_hash: "4712656c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $K$ cismi üzerindeki bir polinomun $K$ içinde kökü olmayabilir. Bölüm 1 her seferinde bir kök ekliyordu. Bu kısım bütün kökleri birden arıyor ve üç küçük polinomla başlıyor.

1. $x^2 + 1$ polinomunun $\mathbb{R}$ içinde kökü yoktur, çünkü bir gerçek sayının karesi negatif değildir. $\mathbb{C} = \mathbb{R}(i)$ içinde $(x - i)(x + i)$ olarak çarpanlarına ayrılır.
2. $x^2 - 2$ polinomunun $\mathbb{Q}$ içinde kökü yoktur. $\mathbb{Q}(\sqrt 2)$ içinde $(x - \sqrt 2)(x + \sqrt 2)$ olarak çarpanlarına ayrılır.
3. $x^2 + x + 1$ polinomunun $\mathbb{F}_2$ içinde kökü yoktur, çünkü 0'da da 1'de de değeri 1'dir. $\alpha^2 = \alpha + 1$ olan $\mathbb{F}_4 = \mathbb{F}_2(\alpha)$ içinde $(x - \alpha)(x - \alpha - 1)$ olarak çarpanlarına ayrılır. Gerçekten $\alpha + (\alpha + 1) = 1$ ve $\alpha(\alpha + 1) = \alpha^2 + \alpha = 1$ olur. Bunlar katsayılardır, çünkü $\mathbb{F}_2$ içinde $-1 = 1$'dir.

Her durumda tek bir kök yetti. Cisim ikinci dereceden monik bir polinomun bir kökünü içerdiğinde, öbür kök, işareti değiştirilmiş $x$ katsayısından birinci kökün çıkarılmasıdır. Yani cisim iki kökü de içerir.

::: definition def:splf-splits (Bir polinomun parçalanması)
$L/K$ bir genişleme ve $f \in K[x]$, derecesi $n \geq 1$ olan bir polinom olsun.
$$ f = c\,(x - \alpha_1)(x - \alpha_2) \cdots (x - \alpha_n) $$
olacak biçimde $c \in K$ ve $\alpha_1, \dots, \alpha_n \in L$ varsa $f$, $L$ üzerinde **parçalanır** (splits) denir. $L$ üzerinde parçalanan bir polinoma $L$ üzerinde parçalanan polinom denir.
:::

::: lean def:splf-splits
:::

$\alpha_i$'lerin birbirinden farklı olması gerekmez ve $c$, $f$'nin baş katsayısıdır. $f$, $L$ üzerinde parçalanıyorsa $\alpha_1, \dots, \alpha_n$ onun $L$ içindeki ve her daha büyük cisimdeki bütün kökleridir. Daha büyük bir cisimdeki bir $\beta$ kökü $c\prod(\beta - \alpha_i) = 0$ verir, yani $\beta$, $\alpha_i$'lerden biridir. Çarpan teoremine (A4, @prop:pring-factor-theorem) göre $f$, $L$ üzerinde ancak ve ancak $L$ içinde katlılıklarıyla sayıldığında $n$ kökü varsa parçalanır.

::: proposition prop:splf-split-factors (Parçalanma ve çarpanlar)
$L/K$ bir genişleme olsun ve $f = gh$ olsun. Burada $g, h \in K[x]$ polinomlarının dereceleri en az 1'dir. Bu durumda $f$, $L$ üzerinde ancak ve ancak $g$ ve $h$ ikisi de $L$ üzerinde parçalanıyorsa parçalanır.
:::

::: proof
$g$ ve $h$ parçalanıyorsa, çarpanlara ayrılışları çarpılınca $f$'nin bir çarpanlara ayrılışı elde edilir. Tersine, $f$ @def:splf-splits içindeki gibi parçalansın. $L[x]$ halkası bir esas ideal bölgesidir, bu yüzden içinde tek türlü çarpanlama vardır (A4, @thm:ufd-pid-ufd) ve $f$'nin $L[x]$ içindeki indirgenemez çarpanları $x - \alpha_i$'lerdir. Böylece $f$'nin $L[x]$ içindeki her çarpanı, özellikle $g$ ve $h$, bunlardan bazılarının çarpımının bir sabitle çarpılmış hâlidir.
:::

::: lean prop:splf-split-factors
:::

## 2'nin küpkökleri

Şimdi $\mathbb{Q}$ üzerinde $f = x^3 - 2$ polinomunu ve $\theta = \sqrt[3]{2}$ sayısını alın. $\mathbb{Q}(\theta)$ içinde polinomun $\theta$ kökü vardır ve $x - \theta$'ya bölmek şunu verir:
$$ x^3 - 2 = (x - \theta)(x^2 + \theta x + \theta^2) . $$
İkinci dereceden çarpanın diskriminantı $\theta^2 - 4\theta^2 = -3\theta^2 < 0$ olduğundan bu çarpanın gerçek kökü yoktur. $\mathbb{Q}(\theta)$ cismi $\mathbb{R}$ içinde yer alır, bu yüzden $x^3 - 2$, $\mathbb{Q}(\theta)$ üzerinde parçalanmaz. Diğer iki kök, @fig:splf-opening içindeki üçgenin köşelerinde bulunan $\omega\theta$ ve $\omega^2\theta$'dır. Burada bir kök yetmedi.

Aynısı diğer iki kök için de geçerlidir. $x$'in sınıfını $\omega\theta$'ya gönderen $\mathbb{Q}[x]/(x^3 - 2) \to \mathbb{Q}(\omega\theta)$ dönüşümü bir izomorfizmadır (@thm:fext-simple-structure). Bunu, $\theta$ için aynı dönüşümün tersiyle bileştirin. Sonuç, $\theta$'yı $\omega\theta$'ya gönderen bir $\mathbb{Q}(\theta) \to \mathbb{Q}(\omega\theta)$ izomorfizmasıdır. $x^3 - 2$, $\mathbb{Q}(\omega\theta)$ üzerinde parçalansaydı, geri giden izomorfizma onu $\mathbb{Q}(\theta)$ üzerinde de parçalardı. Yani $\mathbb{Q}$ üzerinde derecesi 3 olan hiçbir cisim üç kökü birden içermez.

Üç kökü de içeren bir cisim $\theta$'yı ve $\omega = \omega\theta/\theta$'yı içerir, dolayısıyla $\mathbb{Q}(\theta, \omega)$'yı içerir. Bu cismin $\mathbb{Q}$ üzerindeki derecesi 6'dır (@ex:fext-cbrt2-omega). Yani açılıştaki sorunun cevabı 6'dır, bu da bir kökün derecesinin iki katıdır.

::: pitfall pit:splf-one-root (Bir kök bütün kökleri vermez)
İkinci dereceden bir polinomda bir kök diğerini verir. Üçüncü dereceden bir polinomda vermeyebilir: $\mathbb{Q}(\sqrt[3]{2})$, $x^3 - 2$'nin yalnız bir kökünü içerir ve öbür ikisini içermez. Bazı üçüncü dereceden polinomlarda tek bir kök yeter. @ex:splf-cubic-one-root, $x^3 - 3x + 1$ polinomunun her kökünün, başka herhangi bir kökün polinomu olduğunu gösterir.
:::

::: check chk:splf-roots
1. $x^2 + 1$, $\mathbb{F}_2$ üzerinde parçalanır mı? $\mathbb{F}_3$ üzerinde? $\mathbb{F}_5$ üzerinde?
2. $x^4 - 4$ polinomunu $\mathbb{Q}$ üzerinde, $\mathbb{Q}(\sqrt 2)$ üzerinde ve $\mathbb{Q}(\sqrt 2, i)$ üzerinde çarpanlarına ayırın. Bu cisimlerin hangisi üzerinde parçalanır?
3. $f \in K[x]$ polinomunun derecesi 2 olsun ve $f$'nin bir $\alpha \in L$ kökü olsun. Diğer kökü $\alpha$ ve $f$'nin katsayıları cinsinden yazın.
:::
