---
title: Kuvvet serisi çözümleri
source: content/N4-ordinary-differential-equations/06-series-solutions/01-frob-ordinary.md
source_hash: "0fda378c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5, sürekli katsayılı bir doğrusal denklemin bütün aralıkta çözümlerinin bulunduğunu ispatladı, ama bu çözümler için bir formül vermedi. Katsayılar kuvvet serisi olduğunda çözümler de kuvvet serisidir ve katsayıları bir indirgeme bağıntısından çıkar. Bu kısım indirgeme bağıntısını bulur ve serinin, katsayıların serileri kadar uzağa yakınsadığını ispatlar.

## İndirgeme bağıntısı

@ex:foe-airy örneğindeki Airy denklemini, yani $y'' = t y$ denklemini alın ve bir [[power-series|kuvvet serisi]] olan $y = \sum_{k \ge 0} a_k t^k$ serisini deneyin. Yakınsaklık aralığının içinde seri terim terim türetilebilir, bu yüzden
$$ y'' = \sum_{k \ge 0} (k + 2)(k + 1) a_{k+2} t^k , \qquad t y = \sum_{k \ge 1} a_{k-1} t^k . $$
İki seri, ancak ve ancak katsayıları eşitse eşittir: $2 a_2 = 0$ ve $k \ge 1$ için $(k + 2)(k + 1) a_{k+2} = a_{k-1}$. $a_0 = y(0)$ ve $a_1 = y'(0)$ değerleri serbesttir ve indirgeme bağıntısı diğer bütün katsayıları bunlardan verir. $a_0 = 1$, $a_1 = 0$ ile ve $a_0 = 0$, $a_1 = 1$ ile iki çözüm elde ederiz:
$$ y_1(t) = 1 + \frac{t^3}{6} + \frac{t^6}{180} + \frac{t^9}{12960} + \cdots , \qquad y_2(t) = t + \frac{t^4}{12} + \frac{t^7}{504} + \frac{t^{10}}{45360} + \cdots . $$ {#eq:frob-airy-series}
Her katsayı, kendinden üç sıra önceki katsayının $k$ civarındaki iki sayının çarpımına bölünmesiyle bulunur. Yani $|a_{k+3}| \le |a_k| / (k + 2)^2$ olur, seriler her $t$ için yakınsar ve fonksiyonlar $\mathbb{R}$ üzerinde çözümdür. Wronskiyenleri $0$'da $1$ olduğu için bir temel sistem oluştururlar.

Aynı hesap
$$ y'' + p(t) y' + q(t) y = 0 $$ {#eq:frob-second-order}
denkleminin her biri için de işler; burada katsayılar $p(t) = \sum_{m} p_m t^m$ ve $q(t) = \sum_m q_m t^m$ kuvvet serileridir. İki kuvvet serisinin çarpımı Cauchy çarpımıdır, bu yüzden $p y'$ ifadesinin $t^k$ katsayısı $\sum_{j \le k} (j + 1) a_{j+1} p_{k-j}$ olur ve denklem şu biçimi alır:
$$ (k + 2)(k + 1) \, a_{k+2} = -\sum_{j=0}^{k} \big( (j + 1) a_{j+1} p_{k-j} + a_j q_{k-j} \big) , \qquad k \ge 0 . $$ {#eq:frob-recurrence}
Sağ taraf yalnızca $a_0, \dots, a_{k+1}$ katsayılarını içerir, bu yüzden yine bütün katsayıları $a_0$ ve $a_1$ belirler. Soru, serinin yakınsayıp yakınsamadığıdır.

::: definition def:frob-ordinary-point (Adi nokta)
$p$ ve $q$, $t_0$ noktasında analitikse, yani $t - t_0$ cinsinden, yakınsaklık yarıçapı pozitif olan kuvvet serileriyle veriliyorsa, $t_0$ noktasına @eq:frob-second-order denkleminin **adi nokta**sı (ordinary point) denir. Adi olmayan noktaya tekil nokta denir.
:::

::: lean def:frob-ordinary-point
:::

Polinom katsayılı $P(t) y'' + Q(t) y' + R(t) y = 0$ denkleminde $P$'ye böleriz. $P(t_0) \ne 0$ olan bir nokta adidir, çünkü o zaman $Q/P$ ve $R/P$, $t_0$'da analitiktir ([[analytic-function]]). $P$'nin bir sıfırı genel olarak bir tekil noktadır. @ex:lvar-legendre örneğindeki Legendre denklemi $(1 - t^2) y'' - 2t y' + 2y = 0$ için $\pm 1$ noktaları tekildir ve diğer bütün noktalar adidir.

## Majorantlarla yakınsaklık

İspat, $\mathbf{x}' = A(t) \mathbf{x}$ sistemleri için işler. @eq:frob-second-order denklemi, $\mathbf{x} = (y, y')$ ve şu matrisle eşlik sistemi olarak bu sistemlerin içinde yer alır:
$$ A(t) = \begin{pmatrix} 0 & 1 \\ -q(t) & -p(t) \end{pmatrix} . $$
$A_m$ matrisleriyle $A(t) = \sum_m A_m t^m$ biçimindeki bir matris fonksiyonu, her elemanı bir kuvvet serisiyse bir kuvvet serisidir. $\mathbf{x}(t) = \sum_k \mathbf{x}_k t^k$ serisi ancak ve ancak şu koşul sağlanırsa sistemi çözer:
$$ (k + 1) \, \mathbf{x}_{k+1} = \sum_{j=0}^{k} A_{k-j} \mathbf{x}_j , \qquad k \ge 0 , $$ {#eq:frob-system-recurrence}
Bu, katsayıların aynı biçimde karşılaştırılmasından çıkar.

::: theorem thm:frob-analytic (Adi noktada çözümler)
$A(t) = \sum_{m \ge 0} A_m t^m$ serisi $|t| < R$ için yakınsasın. Her $\mathbf{x}_0 \in \mathbb{R}^n$ için @eq:frob-system-recurrence içindeki $\mathbf{x}_k$ vektörleri, $|t| < R$ için yakınsayan bir $\mathbf{x}(t) = \sum_k \mathbf{x}_k t^k$ serisi verir ve $\mathbf{x}$, $(-R, R)$ üzerinde $\mathbf{x}' = A(t) \mathbf{x}$, $\mathbf{x}(0) = \mathbf{x}_0$ probleminin çözümüdür. Özel olarak, $0$ noktası @eq:frob-second-order denkleminin bir adi noktası olsun ve $p$ ile $q$ serileri $|t| < R$ için yakınsasın. O zaman @eq:frob-second-order denkleminin her çözümü, $(-R, R)$ üzerinde, katsayıları @eq:frob-recurrence ile verilen Taylor serisinin toplamıdır.
:::

::: proof
$0 < r < R$ olacak şekilde bir $r$ seçin. $\sum_m A_m r^m$ serisi yakınsar, bu yüzden terimleri sınırlıdır: bir $M$ sabiti ve bütün $m$ için $\lVert A_m \rVert \le M r^{-m}$. $c_k$ sayılarını $c_0 = \lVert \mathbf{x}_0 \rVert$ ve
$$ (k + 1) \, c_{k+1} = M \sum_{j=0}^{k} r^{-(k-j)} c_j . $$
ile tanımlayın. $k$ üzerinden tümevarımla $\lVert \mathbf{x}_k \rVert \le c_k$ olur: adım, @eq:frob-system-recurrence ve üçgen eşitsizliğinden gelir. Şimdi $C(t) = c_0 (1 - t/r)^{-Mr}$ olsun. Logaritmik türevi $C'/C = M/(1 - t/r) = M \sum_{m} r^{-m} t^m$ olur, yani $C' = M \big( \sum_m r^{-m} t^m \big) C$. Katsayıları karşılaştırmak, $C$'nin Taylor katsayılarının, aynı $c_0$ ile, $c_k$ sayılarının indirgeme bağıntısını sağladığını gösterir. Demek ki $c_k$ sayıları, $|t| < r$ için yakınsayan $c_0 (1 - t/r)^{-Mr}$ fonksiyonunun [[binomial-series|binom serisinin]] katsayılarıdır. O zaman karşılaştırmayla $\sum_k \mathbf{x}_k t^k$ serisi $|t| < r$ için mutlak yakınsar.

Seri, [[radius-of-convergence|yakınsaklık yarıçapı]] içinde terim terim türetilebilir ve $A(t) \mathbf{x}(t)$, mutlak yakınsak iki serinin Cauchy çarpımıdır. Böylece @eq:frob-system-recurrence, $|t| < r$ için $\mathbf{x}' = A \mathbf{x}$ olduğunu söyler. $r < R$ keyfi olduğundan seri $(-R, R)$ üzerinde yakınsar ve sistemi çözer. @thm:exu-picard-lindelof teoremindeki teklik gereğince bu, $\mathbf{x}(0) = \mathbf{x}_0$ olan çözümdür. Eşlik sisteminde $\mathbf{x}$'in ilk elemanı $y$'dir ve katsayıları @eq:frob-recurrence bağıntısını sağlar.
:::

$c_k$ sayılarına $\mathbf{x}_k$ vektörlerinin majorantı denir. Majorant yöntemi, problemi daha büyük katsayılı ve kapalı biçimde çözebildiğimiz bir problemle değiştirir. İspat yakınsaklıktan fazlasını verir. $\lVert \mathbf{x}(t) \rVert$ değerini $C(|t|)$ ile sınırlar ve bu sınır yalnızca $|t| = r$ noktasında patlar.

::: example ex:frob-radius (Yarıçap aralıktan küçük olabilir)
$y'' + \frac{1}{1 + t^2} \, y = 0$ denkleminin katsayısı $\mathbb{R}$ üzerinde süreklidir, bu yüzden @thm:lvar-global gereğince bütün çözümler $\mathbb{R}$ üzerinde vardır. $\frac{1}{1 + t^2} = \sum_m (-1)^m t^{2m}$ serisinin yarıçapı $1$'dir ve @thm:frob-analytic çözümlerin yalnızca $|t| < 1$ için yakınsadığını verir. Her $t_0 \in \mathbb{R}$ noktası adidir, bu yüzden çözümler $\mathbb{R}$ üzerinde analitiktir, ama $0$ noktasındaki Taylor serisinin $1$'in ötesinde yakınsaması gerekmez. Engel, gerçek doğrunun dışında, $1 + t^2$ ifadesinin $\pm i$ sıfırlarındadır. N5 bunu karmaşık değişkenli fonksiyonlarla açıklar.
:::

## Katsayıları hesaplamak

@eq:frob-recurrence indirgeme bağıntısı bir programdır. $a_{k+2}$ katsayısı için yaklaşık $k$ işlem gerekir, yani $n$ katsayı yaklaşık $n^2$ işleme mal olur.

::: algorithm alg:frob-recurrence (Bir seri çözümünün katsayıları)
1. girdi: $p_0, p_1, \dots$ ve $q_0, q_1, \dots$ katsayıları, $a_0 = y(0)$ ve $a_1 = y'(0)$ değerleri, katsayı sayısı $n$
2. $k = 0, 1, \dots, n - 3$ için: $s = \sum_{j=0}^{k} \big( (j + 1) a_{j+1} p_{k-j} + a_j q_{k-j} \big)$ ve $a_{k+2} = -s / \big( (k + 2)(k + 1) \big)$ olsun
3. $a_0, \dots, a_{n-1}$ değerlerini döndürün
:::

`examples/N4/series/series.go` içindeki `series` paketinin `Recurrence` fonksiyonu bu döngüyü uygular:

```go file=examples/N4/series/series.go region=recurrence
for k := 0; k+2 < n; k++ {
    s := 0.0
    for j := 0; j <= k; j++ {
        s += float64(j+1)*a[j+1]*coef(p, k-j) + a[j]*coef(q, k-j)
    }
    a[k+2] = -s / float64((k+2)*(k+1))
}
```

Airy denklemi için $p = 0$ ve $q = -t$ olur. $60$ katsayı ve @ex:foe-airy örneğindeki $\mathrm{Ai}$ başlangıç değerleriyle paketin testleri $\mathrm{Ai}(1) = 0.135292416312881$ ve $\mathrm{Ai}(-2) = 0.227407428201686$ değerlerini bulur ve bütün basamaklar doğrudur. Her $t$ için yakınsayan bir seri, daha büyük $|t|$ için yine de daha çok terim ister. @fig:frob-partial-sums, kısmi toplamları Runge-Kutta yönteminden gelen çözümle karşılaştırıyor.

::: figure fig:frob-partial-sums {fig=n4-frob-partial-sums width=0.9}
$-8 \le t \le 3$ için, $\mathrm{Ai}$ serisinin $6$, $12$ ve $24$ dereceye kadar kısmi toplamları (ince, noktalı ve kesikli çizgi), Runge-Kutta yönteminden gelen $\mathrm{Ai}$ ile (sürekli çizgi) karşılaştırılıyor. Her kısmi toplam $0$ yakınında $\mathrm{Ai}$'ye yakındır ve dereceyle büyüyen bir uzaklıkta ondan ayrılır. $6$, $12$ ve $24$ dereceli kısmi toplamlar, sırasıyla yaklaşık $t = -1.7$, $-2.8$ ve $-4.5$ noktalarına kadar $\mathrm{Ai}$'ye $0.02$ içinde kalır.
:::

Büyük $|t|$ için serinin terimleri önce büyür, sonra küçülür ve $t < 0$ için işaretleri sırayla değişir. Sonucu küçük olan büyük terimlerin toplamı, kayan noktalı hesapta basamak kaybettirir. Bu yüzden seri $0$ yakınında iyidir ve uzakta başka yöntemler devreye girer: denklemin integrasyonu ya da @sec:frob-hermite-airy kısmındaki asimptotik biçimler.

::: check chk:frob-ordinary
1. $t(1 - t) y'' + (1 - 2t) y' + y = 0$ denkleminin tekil noktalarını bulun.
2. $y'' + t y' + y = 0$ için @eq:frob-recurrence ile $a_2$, $a_3$ ve $a_4$ değerlerini bulun ve $e^{-t^2/2}$ ile karşılaştırın.
3. $(4 - t^2) y'' + y = 0$ denkleminin çözümleri için @thm:frob-analytic, $0$ noktasında hangi yarıçapı garanti eder?
:::
