---
title: Üstel büyüme
source: content/D2-combinatorics/11-coefficient-asymptotics/01-acf-exponential-growth.md
source_hash: "99e5c640"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1, dizileri büyük O gösterimiyle karşılaştırdı (@def:big-o). Bu bölüm daha fazlasını ister: $a_n / b_n \to 1$ olacak şekilde bir $b_n$ formülü. Bu durumda $a_n \sim b_n$ yazarız ve $a_n$ dizisinin $b_n$'ye [asimptotik]{.idx} olduğunu söyleriz. Örneğin Fibonacci sayıları $\varphi = (1 + \sqrt5)/2$ ile $F_n \sim \varphi^n / \sqrt5$ bağıntısını, Catalan sayıları da $C_n \sim 4^n / (\sqrt\pi \, n^{3/2})$ bağıntısını sağlar. Bu bölümdeki formüllerin çoğu şu biçimdedir:
$$ a_n \sim C \, K^n n^{\beta} , $$ {#eq:acf-shape}
Bu formülün üç parçasının büyüklüğü farklıdır. Üstel çarpan $K^n$ en büyüğüdür, $n^\beta$ çarpanı daha yavaş büyür, $C$ sabiti ise en sonda gelir. Bu kısım $K$'yi bulur.

## Büyüme hızı

::: definition def:acf-growth-rate (Üstel büyüme hızı) {lean="none: this library has it only for real sequences and a finite growth rate"}
Gerçek ya da karmaşık sayılardan oluşan bir $(a_n)$ dizisi ve bir $K \ge 0$ sayısı her $\varepsilon > 0$ için şu iki koşulu sağlıyorsa, $K$ sayısına dizinin **üstel büyüme hızı** (exponential growth rate) denir:

1. Yeterince büyük bütün $n$ için $\lvert a_n \rvert \le (K + \varepsilon)^n$ ve
2. sonsuz sayıda $n$ için $\lvert a_n \rvert \ge (K - \varepsilon)^n$.

$\lvert a_n \rvert^{1/n}$ sayıları sınırsızsa büyüme hızı $\infty$'dur.
:::

Her dizinin tek bir büyüme hızı vardır: bu, $\lvert a_n \rvert^{1/n}$ dizisinin alt dizilerinin limitlerinin en büyüğüdür, yani N1'deki üst limittir. $\lvert a_n \rvert^{1/n}$ dizisinin limiti varsa büyüme hızı bu limittir. Diziyi her $(1 + \varepsilon)^n$ çarpanından daha az değiştiren bir çarpan büyüme hızında kaybolur: $n^{3/n} \to 1$ olduğu için $n^3 2^n$ ve $2^n / n$ dizilerinin ikisinin de büyüme hızı 2'dir. Yani büyüme hızı, @eq:acf-shape içindeki $K$'yi görür, başka bir şeyi görmez.

::: example ex:acf-catalan-growth (Catalan sayıları)
Merkezî binom katsayısı $\binom{2n}{n}$, toplamı $4^n$ olan $2n + 1$ tane $\binom{2n}{k}$ sayısının en büyüğüdür. Bu yüzden $4^n / (2n + 1) \le \binom{2n}{n} \le 4^n$ olur. $C_n = \binom{2n}{n} / (n + 1)$ ile şunu elde ederiz:
$$ \frac{4^n}{(n + 1)(2n + 1)} \le C_n \le 4^n , $$
ve iki tarafın $n$. dereceden kökü de 4'e yakınsar. Yani Catalan sayılarının büyüme hızı 4'tür. $n! \ge (n/2)^{n/2}$ olduğu için faktöriyellerin büyüme hızı $\infty$'dur. Bell sayıları da her $K^n$'den hızlı büyür ve @sec:acf-saddle-bound kısmında gösterildiği gibi $B_n / n!$ sayılarının büyüme hızı 0'dır. Etiketli nesnelerin sayımında incelenmesi doğal olan, üstel üreteç fonksiyondur.
:::

## Oranlar

$a_{n+1} / a_n$ oranlarını hesaplamak kolaydır ve bu oranlar büyüme hızını çoğu zaman verir.

::: lemma lem:acf-ratio (Büyüme için oran testi)
$a_n > 0$ olsun ve $a_{n+1} / a_n \to K$ olsun. O zaman $a_n^{1/n} \to K$ olur.
:::

::: proof
$\varepsilon > 0$ olsun ve $m \ge N$ için $K - \varepsilon \le a_{m+1}/a_m \le K + \varepsilon$ olacak şekilde bir $N$ seçin. Bu sınırları $m = N, \dots, n - 1$ için çarpın:
$$ a_N (K - \varepsilon)^{n - N} \le a_n \le a_N (K + \varepsilon)^{n - N} . $$
$n$. dereceden kökleri alın. Her $c > 0$ sabiti için $c^{1/n} \to 1$ olduğundan iki tarafın $n$. dereceden kökleri $K - \varepsilon$ ve $K + \varepsilon$ değerlerine yakınsar. Yani yeterince büyük bütün $n$ için $K - 2\varepsilon \le a_n^{1/n} \le K + 2\varepsilon$ olur.
:::

::: lean lem:acf-ratio
:::

Lemmanın karşıtı geçersizdir. Çift $n$ için $a_n = 2^n$, tek $n$ için $a_n = 2^{n+1}$ olan dizide $a_n^{1/n} \to 2$ olur ama oranlar dönüşümlü olarak 4 ve 1'dir. @fig:acf-ratio içindeki resim bu kitaptaki üç dizinin oranlarını gösterir. Fibonacci sayılarının oranları $\varphi$'ye hızla ulaşır. Catalan sayılarının oranları $C_{n+1}/C_n = 2(2n + 1)/(n + 2) = 4 - 6/(n + 2)$ olur ve 4'e yalnızca $1/n$ hızıyla yaklaşır.

::: figure fig:acf-ratio {fig=d2-acf-ratio width=0.9}
Catalan sayıları, Motzkin sayıları ve Fibonacci sayıları için $n \le 40$ olmak üzere $a_{n+1}/a_n$ oranları ve büyüme hızları olan 4, 3 ve $\varphi \approx 1.618$ değerlerinde renkli kesikli doğrular. Fibonacci oranları $n = 8$'den itibaren üç basamak doğrulukla $\varphi$ ile uyuşur. Diğer ikisi limitlerine aşağıdan, $1/n$ gibi yaklaşır.
:::

Yavaş yaklaşmanın bir anlamı vardır. $a_n \sim C K^n n^\beta$ ise ve oranların $1/n$ cinsinden bir açılımı varsa şu eşitlik geçerlidir:
$$ \frac{a_{n+1}}{a_n} = K \Bigl( 1 + \frac{1}{n} \Bigr)^{\beta} \bigl( 1 + o(1/n) \bigr) = K \Bigl( 1 + \frac{\beta}{n} + o(1/n) \Bigr) . $$
Catalan sayıları için $4 - 6/(n + 2) = 4 (1 - \frac{3}{2n} + \dots)$ olduğundan oranlar $\beta = -3/2$ değerini öngörür. Fibonacci sayılarının oranları $\varphi$'ye geometrik hızla yakınsar ve öngörülen $\beta$ değeri 0'dır. Oranlar, @eq:acf-shape biçimini tahmin etmek için hızlı bir denemedir. Bölümün geri kalanı bu tür tahminleri üreteç fonksiyondan ispatlar.

## Rasyonel üreteç fonksiyonlar

Bölüm 6, rasyonel üreteç fonksiyonlu bir dizinin büyümesini, paydanın mutlak değeri en küçük olan kökünden buldu (@eq:tfm-dominant). Aşağıdaki önerme, büyüme hızı için bu kuralın genel biçimidir.

::: proposition prop:acf-rational-growth (Rasyonel bir fonksiyonun büyüme hızı) {lean="none: needs partial fractions over `ℂ`"}
$A(x) = P(x)/Q(x)$ olsun. Burada $P$ ve $Q$ polinomlarının ortak kökü yoktur, $Q(0) \ne 0$ ve $Q$'nun bir kökü vardır. $\rho$, $Q$'nun karmaşık köklerinin en küçük mutlak değeri olsun. O zaman $A$'nın $a_n$ katsayılarının üstel büyüme hızı $1/\rho$'dur.
:::

::: proof
Basit kesirlere ayırarak (@rem:gf-partial-fractions), $\deg P$'den büyük $n$ için şunu yazarız:
$$ a_n = \sum_{i} q_i(n) \, \lambda_i^n , $$
burada $1/\lambda_i$ sayıları $Q$'nun farklı kökleridir ve $q_i$, derecesi kökün katlılığından bir eksik olan bir polinomdur. $P$ ve $Q$'nun ortak kökü olmadığından hiçbir $q_i$ sıfır değildir. @def:acf-growth-rate içindeki üst sınır bu toplamdan hemen görülür: $c$ ve $d$ sabitleriyle $\lvert a_n \rvert \le c \, n^{d} \rho^{-n}$ olur.

Alt sınır için $d$, $\lvert \lambda_i \rvert = 1/\rho$ olan $q_i$ polinomlarının en büyük derecesi olsun ve $c_i$, bu $q_i$ polinomlarındaki $n^d$'nin katsayısı olsun. Bu katsayı bazı $q_i$ için 0'dır, en az biri için 0 değildir. $\lvert \omega_i \rvert = 1$ olmak üzere $\lambda_i = \omega_i / \rho$ yazın. O zaman şu eşitlik geçerlidir:
$$ \frac{a_n \rho^n}{n^d} = S(n) + o(1), \qquad S(n) = \sum_i c_i \, \omega_i^n . $$
$n = 0, \dots, N - 1$ üzerinde $\lvert S(n) \rvert^2$'nin ortalaması şudur:
$$ \sum_i \lvert c_i \rvert^2 + \sum_{i \ne j} c_i \bar c_j \, \frac1N \sum_{n=0}^{N-1} (\omega_i / \omega_j)^n . $$
Her iç toplam, birim çember üzerinde ve $\omega_i/\omega_j \ne 1$ oranlı bir geometrik toplamdır, bu yüzden sınırlıdır ve ikinci terim 0'a yakınsar. Böylece ortalama $\sum \lvert c_i \rvert^2 > 0$ değerine yakınsar ve bir $\delta > 0$ ile sonsuz sayıda $n$ için $\lvert S(n) \rvert \ge \delta$ olur. Bu $n$ değerlerinin yeterince büyük olanları için $\lvert a_n \rvert \ge \tfrac{\delta}{2} n^d \rho^{-n}$ olur ve bu da en az $(1/\rho - \varepsilon)^n$ kadardır.
:::

$Q$'nun kökleri karmaşık düzlemde aranmalıdır. $1/(1 + x^2)$ fonksiyonu bütün gerçek doğru üzerinde tanımlı ve pürüzsüzdür, ama katsayıları $1, 0, -1, 0, 1, \dots$ olur ve büyüme hızı 1'dir. Nedeni, $1 + x^2$ polinomunun $\pm i$ kök çiftidir. Bölümün ilk ilkesi budur: üreteç fonksiyonun tanımlı olmaktan çıktığı karmaşık düzlem noktaları, yani [tekillik]{.idx}leri, büyüme hızını verir ve önemli olan en yakın olanlardır. Bir sonraki kısım, N1 ile bir Bağlantı kısmı olarak, bunu bütün kuvvet serileri için kesinleştirir. @sec:acf-poles ise rasyonel fonksiyonlar için $n^\beta$ çarpanını ekler.

::: check chk:acf-exponential-growth
1. $n^2 3^n$, $\binom{3n}{n}$ ve çift $n$ için $5^n$, tek $n$ için 0 olan dizinin büyüme hızlarını bulun.
2. Pozitif bir dizinin oranları $a_{n+1}/a_n = 3 - 15/(2n) + O(1/n^2)$ biçimindedir. Bu oranlar @eq:acf-shape içindeki hangi $K$ ve $\beta$ değerlerini öngörür?
3. $1/(1 - x - 2x^2)$ ve $1/(4 + x^2)$ fonksiyonlarının katsayılarının büyüme hızını bulun.
:::
