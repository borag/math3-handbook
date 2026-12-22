---
title: Bölüntülerin üreteç fonksiyonları
source: content/D2-combinatorics/05-partition-identities/01-ptid-generating-functions.md
source_hash: "79fc9b18"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$n$ tam sayısının bir bölüntüsü, $n$'yi pozitif tam sayıların toplamı olarak yazmanın bir yoludur ve terimlerin sırası dikkate alınmaz (@def:integer-partition). Bölüntüyü Ferrers diyagramı olarak çizeriz: her parça için bir hücre satırı vardır ve en büyük parça en üsttedir. D1 Bölüm 7, $p(n)$ sayılarının üreteç fonksiyonunu sonsuz bir çarpım olarak buldu. Bölüm 4 ise aynı seriyi parça sayısına göre sıraladı. Bu kısım bu çarpımları tek bir gösterimde toplar, sonra her Ferrers diyagramını üç bölgeye keserek yeni bir özdeşlik elde eder.

## Bölüntü sınıfları için çarpımlar

Bölüm 4'teki gibi değişken olarak $q$ kullanırız. Euler çarpımı @eq:gf-euler-product şöyle yazılır:
$$ \sum_{n \ge 0} p(n) \, q^n = \prod_{j \ge 1} \frac{1}{1 - q^j} . $$ {#eq:ptid-euler-product}
$1/(1 - q^j) = 1 + q^j + q^{2j} + \dots$ çarpanı, $j$'ye eşit kaç parça olacağını seçer. $n$'nin bir bölüntüsünde $n$'den büyük parça yoktur, bu yüzden $q^n$'nin katsayısını yalnızca $j \le n$ olan çarpanlar etkiler. Sonsuz çarpıma, D1 Bölüm 7'deki gibi, formal kuvvet serisi olarak anlam veren budur.

Aynı akıl yürütme, parça parça ifade edilebilen her koşul için bir çarpım verir. Parçalar pozitif tam sayılardan oluşan bir $S$ kümesinde olmak zorundaysa, $j \in S$ olan çarpanları tutun. Her parça en çok bir kez geçebiliyorsa $j$ için çarpan $1 + q^j$ olur. Her parça $k$ defadan az geçebiliyorsa çarpan $1 + q^j + \dots + q^{(k-1)j}$ olur. Bu çarpımların her biri $\prod_j (1 - a q^j)^{\pm 1}$ biçimindedir ve bu tür çarpımlar için kısa bir gösterim yer kazandırır.

::: definition def:ptid-q-pochhammer (q-Pochhammer sembolü)
$a$, bir değişken ya da $q$ ve başka değişkenlerden oluşan bir tek terimli olsun. $n \ge 0$ tam sayısı için **q-Pochhammer sembolü** (q-Pochhammer symbol) şudur:
$$ (a; q)_n = (1 - a)(1 - aq)(1 - aq^2) \cdots (1 - aq^{n-1}) , $$ {#eq:ptid-q-pochhammer}
burada $(a; q)_0 = 1$ alınır. $(a; q)_\infty = \prod_{i \ge 0} (1 - a q^i)$ sonsuz çarpımı, $q$'nun her kuvveti sonlu sayıda çarpandan geldiğinde tanımlıdır. $(q)_n = (q; q)_n = (1 - q)(1 - q^2) \cdots (1 - q^n)$ yazarız.
:::

::: lean def:ptid-q-pochhammer
:::

$(q)_k$ gösterimi Bölüm 4'teki gösterimdir. Orada @eq:qan-box-limit eşitliğinin paydasıydı. @def:qan-q-factorial tanımındaki $q$-faktöriyel $[n]_q! = (q)_n / (1 - q)^n$ olur. $(a; q)_\infty$ sonsuz çarpımı, $j \ge 1$ için $a = \pm q^j$ olduğunda ve $j \ge 1$ ile ikinci bir $x$ değişkeni için $a = x q^j$ olduğunda tanımlıdır. $a = 1$ ya da $a = q^{-1}$ için tanımlı değildir, çünkü o zaman bir çarpan 0 olur ya da negatif bir kuvvet taşır.

Ana bölüntü sınıfları için çarpımlar artık kısadır:
$$ \sum_{n \ge 0} p(n) \, q^n = \frac{1}{(q; q)_\infty} , \qquad \prod_{j \ge 1} (1 + q^j) = (-q; q)_\infty , \qquad \prod_{j \text{ tek}} \frac{1}{1 - q^j} = \frac{1}{(q; q^2)_\infty} . $$ {#eq:ptid-three-products}
İkinci seri parçaları birbirinden farklı olan bölüntüleri, üçüncü seri bütün parçaları tek sayı olan bölüntüleri sayar. Parçaları en çok $k$ olan bir bölüntünün serisi, @eq:gf-partitions-at-most gereğince $1/(q)_k$'dir.

@thm:odd-equals-distinct ispatı tek satıra iner. Her $1 + q^j$ çarpanı $(1 - q^{2j})/(1 - q^j)$'dir, dolayısıyla
$$ (-q; q)_\infty = \frac{(q^2; q^2)_\infty}{(q; q)_\infty} = \frac{1}{(q; q^2)_\infty} , $$ {#eq:ptid-odd-distinct}
çünkü payın $1 - q^{2j}$ çarpanları, paydanın üssü çift olan çarpanlarını sadeleştirir. Sabit terimi 1 olan bir serinin tersi vardır, bu yüzden bölme yapılabilir.

## En çok k parçalı bölüntüler

En çok $k$ parçalı bir bölüntü ile parçaları en çok $k$ olan bir bölüntü, eşlenik alma ile birbirine bağlanır. Eşlenik alma Ferrers diyagramını köşegenine göre yansıtır, böylece satırları sütunlara çevirir (@def:conjugate-partition).

::: proposition prop:ptid-at-most-k-parts (En çok k parça)
$k \ge 0$ olsun. Her $n$ için, $n$'nin en çok $k$ parçalı bölüntülerinin sayısı, bütün parçaları en çok $k$ olan bölüntülerinin sayısına eşittir ve
$$ \sum_{\lambda \text{ en çok } k \text{ parçalı}} q^{|\lambda|} = \frac{1}{(q)_k} = \frac{1}{(1 - q)(1 - q^2) \cdots (1 - q^k)} . $$ {#eq:ptid-at-most-k-parts}
Tam $k$ parçalı bölüntülerin serisi $q^k / (q)_k$'dir.
:::

::: proof
Eşlenik alma, $n$'nin bölüntüleri üzerinde, parça sayısını en büyük parçaya çeviren bir eşlemedir (@thm:conjugate-partition). Dolayısıyla iki sayı eşittir ve seri, parçaları en çok $k$ olan durum için @eq:gf-partitions-at-most serisidir. Tam $k$ parçalı bir bölüntünün ilk sütununda $k$ hücre vardır. Bu sütunu çıkarın; geriye $n - k$'nin en çok $k$ parçalı bir bölüntüsü kalır. Bu bir eşlemedir ve $q^k$ çarpanını verir.
:::

::: lean prop:ptid-at-most-k-parts
:::

Bölüm 4 aynı seriyi bir Gauss binom katsayısının limiti olarak (@cor:qan-box-limit) ve Euler çarpımlarında bir katsayı olarak (@thm:qan-euler-infinite) buldu. Tam $k$ parçalı ve parçaları birbirinden farklı olan bölüntülerin serisi $q^{k(k+1)/2} / (q)_k$'dir (@eq:qan-distinct-by-parts): parçalardan $k, k - 1, \dots, 1$ merdivenini çıkarın. Aynı hamleyi başka merdivenlerle @sec:ptid-triple-product ve @sec:ptid-rogers-ramanujan kısımlarında yine kullanırız.

## Durfee karesi

Bir bölüntünün Ferrers diyagramı, sol üst köşesinde bir hücre karesiyle başlar. Bu tür en büyük kare diyagramı üç bölgeye keser ve her bölge daha küçük bir bölüntüdür.

::: definition def:ptid-durfee-square (Durfee karesi)
$\lambda = (\lambda_1, \dots, \lambda_\ell)$ bir bölüntü olsun. Onun **Durfee karesi** (Durfee square), Ferrers diyagramının sol üst köşesindeki $d \times d$ hücrelik en büyük karedir. Kenarı $d$, $\lambda_i \ge i$ olan en büyük $i$'dir ve boş bölüntü için $d = 0$'dır.
:::

::: lean def:ptid-durfee-square
:::

Kenarı $i$ olan kare diyagrama ancak ve ancak ilk $i$ satırın her birinde en az $i$ hücre varsa, yani $\lambda_i \ge i$ ise sığar. $\lambda_i \ge i$ ise $\lambda_{i-1} \ge \lambda_i \ge i > i - 1$ olur, dolayısıyla $\lambda_i \ge i$ olan $i$ değerleri $1, \dots, d$ aralığını oluşturur. $\lambda'$ bölüntüsünün Durfee karesi, $\lambda$'nın Durfee karesinin yansımasıdır, yani ikisinin kenarı aynıdır.

@fig:ptid-durfee, 34'ün $8 + 7 + 6 + 5 + 3 + 2 + 2 + 1$ bölüntüsü için kesimi gösteriyor. Bu bölüntünün Durfee karesinin kenarı 4'tür, çünkü $\lambda_4 = 5 \ge 4$ ve $\lambda_5 = 3 < 5$. Karenin sağındaki hücreler $4 + 3 + 2 + 1$ bölüntüsünü, altındaki hücreler $3 + 2 + 2 + 1$ bölüntüsünü oluşturur.

::: figure fig:ptid-durfee {fig=d2-ptid-durfee width=0.9}
34'ün $8 + 7 + 6 + 5 + 3 + 2 + 2 + 1$ bölüntüsü ve renkli gösterilen, kenarı 4 olan Durfee karesi. Karenin sağındaki hücreler en çok 4 parçalı $4 + 3 + 2 + 1$ bölüntüsünü oluşturur. Altındaki hücreler parçaları en çok 4 olan $3 + 2 + 2 + 1$ bölüntüsünü oluşturur. Büyüklükler toplamı $16 + 10 + 8 = 34$'tür.
:::

::: theorem thm:ptid-durfee (Durfee karesi özdeşliği) {lean="none: needs the Durfee decomposition with partitions in a box"}
$q$ değişkenli formal kuvvet serileri olarak,
$$ \sum_{d \ge 0} \frac{q^{d^2}}{(q)_d^2} = \frac{1}{(q; q)_\infty} . $$ {#eq:ptid-durfee}
:::

::: proof
$\lambda$'nın Durfee karesinin kenarı $d$ olsun. Karenin sağındaki hücreler, sıfır parçalar atılarak, $\alpha = (\lambda_1 - d, \dots, \lambda_d - d)$ bölüntüsünü oluşturur. Bu bölüntünün en çok $d$ parçası vardır. Karenin altındaki hücreler $\beta = (\lambda_{d+1}, \lambda_{d+2}, \dots)$ bölüntüsünü oluşturur. Parçaları en çok $d$'dir, çünkü $\lambda_{d+1} \ge d + 1$ olsaydı daha büyük bir kare elde edilirdi. Böylece $\lambda$, $|\lambda| = d^2 + |\alpha| + |\beta|$ olan bir $(d, \alpha, \beta)$ üçlüsü verir.

Tersine, $d \ge 0$ olsun, $\alpha$'nın en çok $d$ parçası olsun ve $\beta$'nın parçaları en çok $d$ olsun. $i \le d$ için $\lambda_i = d + \alpha_i$ alın ($\alpha$'nın parçası daha azsa $\alpha_i = 0$) ve $\lambda_{d+i} = \beta_i$ alın. $\lambda_d \ge d \ge \beta_1$ olduğundan bu bir bölüntüdür. Durfee karesinin kenarı $d$'dir, çünkü $\lambda_d \ge d$ ve $\lambda_{d+1} = \beta_1 < d + 1$. İki dönüşüm birbirini geri alır. @prop:ptid-at-most-k-parts gereğince, verilen bir $d$ için üçlülerin serisi $q^{d^2} \cdot \frac{1}{(q)_d} \cdot \frac{1}{(q)_d}$'dir. $d$ üzerinden toplayın ve @eq:ptid-euler-product eşitliğini kullanın.
:::

$q^n$'nin katsayısını yalnızca $d^2 \le n$ olan terimler etkiler, dolayısıyla @eq:ptid-durfee eşitliğinin sol tarafı her $n$ için yaklaşık $\sqrt{n}$ terimin toplamıdır. $n = 4$ için $d = 1$ terimi $q/(1 - q)^2 = q + 2q^2 + 3q^3 + 4q^4 + \dots$ olur ve $d = 2$ terimi $q^4$ ile başlar. $q^4$'ün katsayısı $4 + 1 = 5 = p(4)$'tür. $4$, $3 + 1$, $2 + 1 + 1$ ve $1 + 1 + 1 + 1$ bölüntülerinin karesi 1 kenarlıdır, $2 + 2$ bölüntüsünün karesi ise 2 kenarlıdır.

Bu özdeşlik, bu bölümün yeniden kullandığı bir yöntemin örneğidir. Bir eşleme her nesneyi üreteç fonksiyonları bilinen bölgelere keser ve kesimin biçimi üzerinden alınan toplam, bilinen bir serinin yeni bir biçimini verir. @sec:ptid-triple-product kareyle değil bir dikdörtgenle keser ve Jacobi üçlü çarpımını elde eder.

::: check chk:ptid-generating-functions
1. $6 + 4 + 3 + 3 + 1$ bölüntüsünün Durfee karesini ve karenin sağındaki ile altındaki iki bölüntüyü bulun.
2. @eq:ptid-durfee eşitliğinin sol tarafında $q^5$'in katsayısını bulun ve $p(5)$ ile karşılaştırın.
3. Bütün parçaları 3 modülünde 1'e denk olan bölüntülerin üreteç fonksiyonunu bir $q$-Pochhammer sembolüyle yazın.
:::
