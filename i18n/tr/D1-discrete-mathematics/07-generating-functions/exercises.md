---
title: Alıştırmalar
source: content/D1-discrete-mathematics/07-generating-functions/exercises.md
source_hash: "6965c2ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:gf-simple-series {level=1}
Aşağıdaki her $(a_n)_{n \ge 0}$ dizisinin sıradan üreteç fonksiyonunu polinomların kesri olarak yazın.

1. $1, 0, 1, 0, 1, 0, \dots$
2. $a_n = 3^n$.
3. $a_n = n + 2$.
4. $0, 0, 1, 1, 1, \dots$
5. $a_n = (-1)^n (n + 1)$.
:::

::: exercise exr:gf-read-coefficients {level=1}
Her seride, her $n \ge 0$ için $x^n$'nin katsayısını bulun.

1. $\frac{1}{1 - 5x}$.
2. $\frac{x^3}{(1 - x)^2}$.
3. $\frac{(1 + x)^2}{1 - x}$.
4. $\frac{1}{1 - x^3}$.
:::

::: exercise exr:gf-small-catalan {level=1}
1. $C_0, \dots, C_4$ değerlerinden başlayarak @eq:gf-catalan-rule kuralıyla $C_5$, $C_6$ ve $C_7$ değerlerini hesaplayın.
2. İki düğümlü iki ikili ağacı çizin ve Kısım 4'teki $w$ fonksiyonuyla bunların Dyck yollarını bulun.
3. Dışbükey bir beşgenin beş üçgenlemesini çizin.
:::

::: exercise exr:gf-small-partitions {level=1}
1. 6'nın 11 bölüntüsünü listeleyin.
2. 6'nın parçaları birbirinden farklı olan bölüntülerini ve bütün parçaları tek sayı olan bölüntülerini işaretleyin ve $n = 6$ için @thm:odd-equals-distinct teoremini kontrol edin.
3. 8'in kaç bölüntüsünün bütün parçaları 1 ya da 2'dir? Cevabınızı Kısım 3'teki formülle kontrol edin.
:::

::: exercise exr:gf-solve-recurrences {level=2}
Her indirgeme bağıntısını üreteç fonksiyonlar ve basit kesirlere ayırma ile çözün.

1. $a_0 = 0$ ve $a_1 = 1$ olmak üzere $n \ge 2$ için $a_n = 5a_{n-1} - 6a_{n-2}$.
2. $a_0 = 1$ ve $a_1 = 6$ olmak üzere $n \ge 2$ için $a_n = 6a_{n-1} - 9a_{n-2}$.
3. $a_0 = 1$ olmak üzere $n \ge 1$ için $a_n = a_{n-1} + 2^n$.
:::

::: exercise exr:gf-change {level=2}
1. $n$ senti 2 ve 3 sentlik madenî paralarla ödemenin yollarının sayısı $c_n$ olsun; bunun üreteç fonksiyonunu yazın.
2. İki serinin çarpımından $c_0, \dots, c_{12}$ değerlerini hesaplayın.
3. $c_n$ sayısının, $0 \le e \le n/3$ olan ve $n - 3e$ çift olan $e$ tam sayılarının sayısı olduğunu gösterin.
4. 20 senti 1, 5 ve 10 sentlik madenî paralarla kaç yolla ödeyebilirsiniz?
:::

::: exercise exr:gf-sum-of-squares {level=2}
Bir $A(x)$ serisi için $x A'(x)$ serisinin katsayıları $n a_n$'dir.

1. $\frac{1}{1 - x}$ ile başlayarak bunu iki kez kullanın ve $\sum_{n \ge 0} n^2 x^n = \frac{x(1 + x)}{(1 - x)^3}$ olduğunu gösterin.
2. $1 - x$'e bölün ve @eq:gf-negative-powers eşitliğini kullanarak $1^2 + 2^2 + \dots + n^2 = \frac{n(n + 1)(2n + 1)}{6}$ olduğunu gösterin.
:::

::: exercise exr:gf-egf-basics {level=2}
1. $2^n$, $n$ ve $(n + 1)!$ dizilerinin üstel üreteç fonksiyonlarını bulun.
2. $w_n$, $\{a, b, c\}$ alfabesi üzerinde, çift sayıda $a$ harfi içeren $n$ uzunluğundaki kelimelerin sayısı olsun. $(w_n)$ dizisinin üstel üreteç fonksiyonunun neden $\frac{E(x) + E(-x)}{2} \cdot E(2x)$ olduğunu açıklayın ve $w_n = \frac{3^n + 1}{2}$ sonucunu çıkarın.
:::

::: exercise exr:gf-partitions-compute {level=2 compute=true}
$p(0), \dots, p(1000)$ değerlerini büyük tam sayılarla iki yoldan hesaplayan bir program yazın: @alg:partition-numbers algoritmasıyla ve şu beşgen indirgeme bağıntısıyla:
$$ p(n) = \sum_{j \ge 1} (-1)^{j+1} \Bigl( p\bigl(n - \tfrac{j(3j - 1)}{2}\bigr) + p\bigl(n - \tfrac{j(3j + 1)}{2}\bigr) \Bigr) , $$
burada $m < 0$ için $p(m) = 0$'dır. @exr:gf-pentagonal alıştırması bu indirgeme bağıntısını ispatlar.

1. İki yolun aynı sonucu verdiğini kontrol edin ve çalışma sürelerini karşılaştırın.
2. $p(n)$ değerinin işaretli 64 bitlik bir tam sayıya sığmadığı en küçük $n$ değerini bulun.
3. Ramanujan, $p(5k + 4)$ sayısının 5'e bölündüğünü gözlemledi. Bunu $5k + 4 \le 1000$ için kontrol edin.
4. 100'ün parçaları birbirinden farklı olan bölüntülerinin sayısını @eq:gf-distinct-product çarpanlarıyla hesaplayın.
:::

::: exercise exr:gf-catalan-lean {level=2 lean=true}
Mathlib'de `catalan : ℕ → ℕ`, @eq:gf-catalan-rule kuralıyla tanımlanır; bu kural `catalan_succ` teoremidir. `catalan_eq_centralBinom_div` teoremi, her `n : ℕ` için `catalan n = n.centralBinom / (n + 1)` der; burada `Nat.centralBinom n`, $\binom{2n}{n}$ sayısıdır ve `/` doğal sayılarda bölmedir.

1. @thm:catalan-formula teoremini bütün $n$ için Lean'de yazın ve `catalan_eq_centralBinom_div` teoremiyle ispatlayın.
2. `catalan 4 = 14` eşitliğini ispatlayın.
3. `/` işlemindeki bölme aşağı yuvarlar. `(n + 1) * catalan n = n.centralBinom` diyen `succ_mul_catalan_eq_centralBinom` teoremini kullanarak yuvarlamanın burada neden önemli olmadığını açıklayın.
:::

::: lean exr:gf-catalan-lean
:::

::: exercise exr:gf-catalan-binomial {level=2}
(N1'e bağlantı, isteğe bağlı.) Kısım 7, $C_n = -\frac12 \binom{1/2}{n+1} (-4)^{n+1}$ eşitliğini binom serisinin katsayısıyla yazar (@def:ps-binomial-series). $m \ge 1$ için $\binom{1/2}{m}$ değerini faktöriyellerin kesri olarak hesaplayın ve formülün $\frac{1}{n+1}\binom{2n}{n}$ verdiğini gösterin.
:::

::: exercise exr:gf-central-binomial {level=3}
$B(x) = \sum_{n \ge 0} \binom{2n}{n} x^n$ olsun.

1. $(1 - 4x) B'(x) = 2 B(x)$ olduğunu gösterin.
2. $(1 - 4x) B(x)^2$ ifadesinin türevinin 0 olduğunu gösterin ve $B(x)^2 = \frac{1}{1 - 4x}$ sonucunu çıkarın.
3. Her $n \ge 0$ için $\sum_{k=0}^{n} \binom{2k}{k} \binom{2n - 2k}{n - k} = 4^n$ olduğunu çıkarın.
:::

::: exercise exr:gf-motzkin {level=3}
$n$ uzunluğundaki bir Motzkin yolu, $(1, 1)$, $(1, -1)$ ve $(1, 0)$ adımlarıyla $(0, 0)$ noktasından $(n, 0)$ noktasına gider ve eksenin altına hiç inmez. Bunların sayısı $M_n$ olsun, $M_0 = 1$ ve $M(x) = \sum M_n x^n$ olsun.

1. Bir yolu ilk adımından keserek $M(x) = 1 + x M(x) + x^2 M(x)^2$ olduğunu gösterin.
2. $D(x) = 1 - x - 2x^2 M(x)$ olsun. $D(x)^2 = 1 - 2x - 3x^2$ olduğunu gösterin.
3. @thm:catalan-formula teoreminin ispatını izleyerek $n \ge 2$ için $(n + 2) M_n = (2n + 1) M_{n-1} + 3(n - 1) M_{n-2}$ olduğunu gösterin ve $M_0, \dots, M_6$ değerlerini hesaplayın.
:::

::: exercise exr:gf-glaisher-three {level=3}
$n \ge 0$ olsun. $n$'nin hiçbir parçası 3'e bölünmeyen bölüntülerinin sayısının, hiçbir parçası üç ya da daha fazla kez geçmeyen bölüntülerinin sayısına eşit olduğunu gösterin.

1. Bunu üreteç fonksiyonlarla, $1 + x^k + x^{2k} = \frac{1 - x^{3k}}{1 - x^k}$ eşitliğinden ispatlayın.
2. Bunu Glaisher'in ispatı tarzında bir birebir eşlemeyle ispatlayın.
3. $n = 6$ için her iki türden bölüntüleri listeleyin.
:::

::: exercise exr:gf-involutions {level=3}
Her $i$ için $\sigma(\sigma(i)) = i$ olan bir $\sigma$ permütasyonuna $[n]$ kümesinin bir involüsyonu denir. Bunların sayısı $t_n$ olsun, $t_0 = 1$ olsun ve $\hat{T}(x)$, $(t_n)$ dizisinin üstel üreteç fonksiyonu olsun.

1. $n$'nin görüntüsüne bakarak $n \ge 2$ için $t_n = t_{n-1} + (n - 1) t_{n-2}$ olduğunu gösterin.
2. $\hat{T}'(x) = (1 + x) \hat{T}(x)$ sonucunu çıkarın.
3. $G(x) = E(x) \cdot \sum_{k \ge 0} \frac{x^{2k}}{2^k k!}$ olsun. $G'(x) = (1 + x) G(x)$ olduğunu gösterin ve $\hat{T}(x) = G(x)$ sonucunu çıkarın.
4. $t_n = \sum_{k} \frac{n!}{k! \, 2^k (n - 2k)!}$ sonucunu çıkarın ve bu toplamı $k$ çiftli involüsyonları sayarak açıklayın.
:::

::: exercise exr:gf-sicherman {level=3}
Sıradan iki zardan başka, altışar yüzlü iki zar bulun; öyle ki 2'den 12'ye kadar her toplam, sıradan iki zardaki kadar yolla gelsin (@ex:gf-dice). Her yüz pozitif bir tam sayı gösterir. $x + x^2 + \dots + x^6 = x (1 + x)(1 + x + x^2)(1 - x + x^2)$ çarpanlara ayırmasını kullanın.
:::

::: exercise exr:gf-bell-egf {level=3}
$B_n$, $[n]$ kümesinin boş olmayan bloklara bölüntülerinin sayısı olsun, $B_0 = 1$ olsun ve $\hat{B}(x)$ onun üstel üreteç fonksiyonu olsun.

1. @eq:gf-stirling-egf eşitliğini kullanarak $\hat{B}(x) = \sum_{k \ge 0} \frac{(E(x) - 1)^k}{k!}$ olduğunu gösterin.
2. $\hat{B}'(x) = E(x) \hat{B}(x)$ olduğunu gösterin.
3. $B_{n+1} = \sum_{k=0}^{n} \binom{n}{k} B_k$ sonucunu çıkarın ve $B_0, \dots, B_6$ değerlerini hesaplayın. Bu kural için bir sayma ispatı da verin.
:::

::: exercise exr:gf-partition-radius {level=3}
(N1'e bağlantı, isteğe bağlı.) Bu alıştırma, @eq:gf-euler-product serisinin yakınsaklık yarıçapının 1 olduğunu gösterir.

1. $0 < x < 1$ ve $K \ge n$ olsun. Sağ taraf artık bir sayı olmak üzere $p(n) x^n \le \prod_{k=1}^{K} \frac{1}{1 - x^k}$ olduğunu gösterin.
2. $0 \le t < 1$ için $-\ln(1 - t) \le \frac{t}{1 - t}$ olduğunu gösterin.
3. Her $0 < x < 1$ için $p(n) \le x^{-n} \exp\bigl( \frac{x}{(1 - x)^2} \bigr)$ olduğunu çıkarın.
4. $\limsup p(n)^{1/n} \le 1$ olduğunu ve yarıçapın 1 olduğunu çıkarın.
:::

::: exercise exr:gf-pentagonal {level=4 source=franklin1881}
Bu alıştırma, Euler'in beşgen sayı teoremini F. Franklin'in birebir eşlemesiyle ispatlar [@franklin1881]:
$$ \prod_{k \ge 1} (1 - x^k) = 1 + \sum_{j \ge 1} (-1)^j \bigl( x^{j(3j-1)/2} + x^{j(3j+1)/2} \bigr) = 1 - x - x^2 + x^5 + x^7 - x^{12} - x^{15} + \dots . $$

1. Soldaki $x^n$ katsayısının $q_e(n) - q_o(n)$ olduğunu gösterin; burada $q_e(n)$ ve $q_o(n)$, $n$'nin, parçaları birbirinden farklı olan ve parça sayısı sırasıyla çift ve tek olan bölüntülerini sayar.
2. $\lambda$, parçaları birbirinden farklı olan bir bölüntü olsun. $s$ onun en küçük parçası olsun ve $\sigma$, $\lambda_1, \dots, \lambda_r$ sayılarının $\lambda_1, \lambda_1 - 1, \dots, \lambda_1 - r + 1$ olduğu en büyük $r$ olsun. $s \le \sigma$ ise en küçük parçayı çıkarın ve en büyük $s$ parçanın her birine 1 ekleyin. $s > \sigma$ ise en büyük $\sigma$ parçanın her birinden 1 çıkarın ve yeni bir en küçük parça olarak $\sigma$ ekleyin. Bu dönüşümün, işlemediği bazı $\lambda$ bölüntüleri dışında, parça sayısını bir değiştirdiğini ve kendisinin tersi olduğunu gösterin.
3. Dönüşümün yalnızca $n = \frac{j(3j - 1)}{2}$ ya da $n = \frac{j(3j + 1)}{2}$ iken ve $j$ parçalı tek bir bölüntü için işlemediğini gösterin. Teoremi çıkarın.
4. Teoremi @eq:gf-euler-product ile çarparak @exr:gf-partitions-compute içindeki beşgen indirgeme bağıntısını ispatlayın.
:::

## Konuşalım

- Bu bölümde $x$ bir semboldür ve Kısım 7 dışında asla bir sayı değildir. $x$ bir sayı olmak zorunda olsaydı Kısım 4 ve 5'teki ispatlarda neyin ters gideceğini tartışın.
- Kısım 5'te @thm:odd-equals-distinct teoreminin iki ispatı var. Hangisi size daha çok şey açıklıyor ve yeni bir özdeşlik için hangisini bulmak daha kolay olurdu?
- Kısım 4'teki üç aile, ikili ağaçlarla aynı kurala uyar. Bir arkadaşınızla dördüncü bir aile bulun ve kuralı veren kesimi bulun.
- Hangi durumda sıradan, hangi durumda üstel üreteç fonksiyon seçersiniz? Kuralınızı @exr:gf-egf-basics kelimelerinde ve @exr:gf-change içindeki para ödemesinde deneyin.
- Bölüntü sayıları $n$'nin her kuvvetinden hızlı, $c > 1$ olan her $c^n$'den yavaş büyür. Böyle bir büyümenin, $n$'nin bütün bölüntülerini listeleyen bir program için ne anlama geldiğini tartışın.
