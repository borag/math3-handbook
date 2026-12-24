---
title: Çözümler
source: content/D12-algorithms/03-divide-conquer/solutions.md
source_hash: "3f527cb9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dac-pattern
1. $j$. düzeyde $n/2^j$ büyüklüğünde $2^j$ düğüm vardır, bu yüzden düzeyin toplamı $2^j (n/2^j)^2 = n^2/2^j$ olur. Toplamlar düzeyden düzeye yarıya iner, bu yüzden kök baskındır ve $T(n) = \Theta(n^2)$ olur.
2. $4^k = n^2$ yaprak vardır, her biri 4 çocuk arasından yapılan $k$ seçimlik bir yola karşılık gelir.
3. $L = 3$ ve $R = 1, 2$ olur ve $R$ içinde inversiyon yoktur. Birleştirme, 3 beklerken 1'i, 3 beklerken 2'yi taşır, bu yüzden sayım 2'dir.
:::

::: answer chk:dac-closest-pair
1. Her çağrıda şeridi sıralamak $\Theta(n \log n)$ adıma mal olur ve $T(n) = 2T(n/2) + \Theta(n \log n)$ bağıntısı $\Theta(n \log^2 n)$ verir. Sıralı iki yarıyı birleştirmek yalnızca $O(n)$ tutar.
2. $x$'e göre sıra $(0, 0), (1, 0), (3, 0), (3, 1)$ olur, bu yüzden $m = 2$ ve $x_m = 3$ bulunur. Sonra $\delta_L = 1$, $\delta_R = 1$ ve $\delta = 1$ olur. $|x - 3| < 1$ şeridi, aralarındaki uzaklık 1 olan $(3, 0)$ ve $(3, 1)$ noktalarını içerir, bu yüzden $\delta = 1$ kalır.
3. Hayır, aynı yarıdan geliyorlarsa olamaz: $P_L$ içindeki noktalar birbirinden en az $\delta_L \ge \delta$ uzaktadır, $P_R$ içindeki noktalar da birbirinden en az $\delta_R \ge \delta$ uzaktadır.
:::

::: answer chk:dac-akra-bazzi
1. $4 \cdot 2^{-p} = 1$ için $p = 2$ bulunur. $2 \cdot 2^{-p} = 1$ için $p = 1$ bulunur.
2. Evet: $bx \le u \le x$ ve büyük $x$ için $u^2 \log u$ değeri $b^2 x^2 \cdot \frac12 \log x$ ile $x^2 \log x$ arasında kalır. Hayır: $\log = \ln$ alındığında $g(x/2)/g(x) = e^{-2 \ln 2 \ln x + (\ln 2)^2}$ değeri 0'a yakınsar.
3. İkisi de değil: $\frac12 + \frac13 + \frac16 = 1$ olduğu için $p = 1$ ve $T(x) = \Theta(x \log x)$ olur.
:::

::: answer chk:dac-akra-examples
1. $2 \cdot 4^{-p} = 1$ için $p = \frac12$ bulunur ve $\int_1^x u^{1/2} u^{-3/2} \, du = \ln x$ olur. Böylece $T(x) = \Theta(\sqrt{x} \log x)$ elde edilir.
2. $\varphi(1) = \frac78 < 1$ olduğu için $p < 1$ ve @ex:dac-median-recurrence içindeki gibi $T(x) = \Theta(x)$ olur.
3. $p = 1$ ve $\int_1^x u \ln u / u^2 \, du = \frac12 (\ln x)^2$ olur. Böylece $T(x) = \Theta(x \log^2 x)$ elde edilir.
:::

::: answer chk:dac-karatsuba
1. $z_2 = 1 \cdot 3 = 3$, $z_0 = 2 \cdot 4 = 8$ ve $z_1 = 3 \cdot 7 = 21$ bulunur. Orta terim $21 - 8 - 3 = 10$ olur ve $3 \cdot 100 + 10 \cdot 10 + 8 = 408$ elde edilir.
2. $s = 1$ ile $3^6 = 729$ bulunur. $s = 8$ ile her biri 64 çarpım içeren, büyüklüğü 8 olan $3^3 = 27$ çağrı vardır, yani toplam 1728 çarpım.
3. Katsayılar kesin kalır ve toplamlar $n - h$ uzunluğunu korur. Önce elde yapılsaydı toplamların bir fazla basamağı olurdu ve orta terim özen isterdi.
:::

::: answer chk:dac-point-value
1. $2 + 2(3 + 2(-1 + 2 \cdot 4)) = 36$ bulunur, 3 çarpma ve 3 toplama ile.
2. $1 - 3x + 2x^2$.
3. Çarpımın derecesi 6'dır, bu yüzden 7 nokta gerekir.
:::

::: answer chk:dac-fft
1. $(10, -2 - 2i, -2, -2 + 2i)$.
2. $a_0, a_8, a_4, a_{12}, a_2, a_{10}, a_6, a_{14}, a_1, a_9, a_5, a_{13}, a_3, a_{11}, a_7, a_{15}$.
3. $\frac{1024}{2} \cdot 10 = 5120$ çarpma gerekir, tanımla yapılan işlemde ise yaklaşık $1024^2 = 1\,048\,576$ çarpma gerekir.
:::

## Alıştırmalar

::: solution exr:dac-tree-draw
$j$. düzeyde $n/4^j$ büyüklüğünde $3^j$ düğüm vardır ve toplamı $(\frac34)^j n$ olur: düzeyler $n$, $\frac34 n$ ve $\frac{9}{16} n$ verir. Toplamlar geometrik olarak azalır, bu yüzden kök baskındır ve $T(n) = \Theta(n)$ olur. Bütün düzeylerin toplamı, yapraklar hariç $4n$'den azdır. $3^k = n^{\log_4 3}$ yaprak vardır ve bu sayı $n$'den küçüktür.
:::

::: solution exr:dac-exponents
1. $z + 2z^2 = 1$ için $z = \frac12$ ve $p = 1$ bulunur. İntegral $\ln x$ olur, bu yüzden $T(x) = \Theta(x \log x)$ elde edilir.
2. $4z + z^2 = 1$ için $z = \sqrt5 - 2 \approx 0.236$ ve $p = -\log_2(\sqrt5 - 2) \approx 2.083$ bulunur. $p > 1$ olduğu için integral sınırlıdır ve $T(x) = \Theta(x^p)$ olur.
3. $2z + 8z^2 = 1$ için $z = \frac14$ ve $p = 2$ bulunur. İntegral $\ln x$ olur, bu yüzden $T(x) = \Theta(x^2 \log x)$ elde edilir.
:::

::: solution exr:dac-karatsuba-hand
$x_1 = 12$, $x_0 = 34$, $y_1 = 56$ ve $y_0 = 78$ ile: $z_2 = 672$, $z_0 = 2652$ ve $z_1 = 46 \cdot 134 = 6164$ bulunur. Orta terim $6164 - 2652 - 672 = 2840$ olur ve $672 \cdot 10^4 + 2840 \cdot 10^2 + 2652 = 7\,006\,652 = 1234 \cdot 5678$ elde edilir.
:::

::: solution exr:dac-transform-4
Tanıma göre $y_k = 2 - i^k + i^{3k}$ olur ve bu $(2, 2 - 2i, 2, 2 + 2i)$ verir. Yarılarla: $(2, 0)$ çift kısmının, kök $-1$ ile dönüşümü $e = (2, 2)$ olur. $(-1, 1)$ tek kısmının dönüşümü $d = (0, -2)$ olur. Sonra $y_0 = e_0 + d_0 = 2$, $y_2 = e_0 - d_0 = 2$, $y_1 = e_1 + i d_1 = 2 - 2i$ ve $y_3 = e_1 - i d_1 = 2 + 2i$ bulunur.
:::

::: solution exr:dac-count-run
İkişerli dört birleştirme 1, 1, 1 ve 1 sayar. $3, 6$ ile $1, 8$ birleştirmesi 2 sayar, $2, 5$ ile $4, 7$ birleştirmesi 1 sayar. $1, 3, 6, 8$ ile $2, 4, 5, 7$ son birleştirmesi $3 + 2 + 2 + 1 = 8$ sayar. Toplam 15'tir ve 28 çiftin hepsini sayarak da 15 bulunur.
:::

::: solution exr:dac-n-log-n
Burada $p = 1$ ve $\int_1^x u \ln u / u^2 \, du = \frac12 (\ln x)^2$ olur, bu yüzden $T(x) = \Theta(x \log^2 x)$ elde edilir. Ağaçta $j < k$ için $j$. düzeyde $n/2^j$ büyüklüğünde $2^j$ düğüm vardır ve toplam $n \ln(n/2^j) = n (k - j) \ln 2$ olur. $j = 0, \dots, k - 1$ üzerinden bu $n \ln 2 \cdot k(k+1)/2$ verir ve yapraklar $\Theta(n)$ ekler. Böylece $T(n) = \Theta(n \log^2 n)$ olur.
:::

::: solution exr:dac-closest-line
$x_i < x_l < x_j$ olsun. O zaman $x_j - x_i > x_l - x_i$ olur, bu yüzden komşu olmayan bir çift, tek en yakın çift olamaz. $O(n \log n)$ adımda sıralayın ve $n - 1$ komşu çifti deneyin. Şeritte $P_L$ noktaları $(x_m - \delta, x_m]$ aralığında, yani uzunluğu $\delta$ olan yarı açık bir aralıkta yer alır. Bu aralıktaki iki nokta arasındaki uzaklık $\delta$'dan azdır, bu yüzden orada $P_L$'nin en çok bir noktası bulunur. Aynısı $P_R$ için de geçerlidir. Böylece şeritte en çok iki nokta bulunur.
:::

::: solution exr:dac-inverse-4
$a_j = \frac14 \cdot 4 \cdot i^{-j} = i^{-j}$ olur, bu yüzden $a = (1, -i, -1, i)$ bulunur. Kontrol: $y_k = \sum_j i^{j(k-1)}$ değeri $k = 1$ için 4, diğer durumlarda 0'dır.
:::

::: solution exr:dac-product-values
$0, 1, -1, 2, -2, 3, -3$ noktalarında $A$'nın değerleri $1, 2, 0, 9, -7, 28, -26$, $B$'nin değerleri $-1, 0, -2, 7, -9, 26, -28$ olur. Çarpımlar $-1, 0, 0, 63, 63, 728, 728$ olur ve bunlar $x^6 - 1$ polinomunun değerleridir. 7 nokta ile @prop:dac-interpolation gereğince, derecesi 7'den küçük ve bu değerleri alan tek bir polinom vardır.
:::

::: solution exr:dac-akra-power
$c \ne p$ için $J_i(x) = \int_{b_i x}^x u^{c-p-1} \, du = x^{c-p} (1 - b_i^{c-p})/(c - p)$ olur. Böylece $E(x) = x^p \sum_i a_i b_i^p J_i(x) = x^c \sum_i a_i (b_i^p - b_i^c)/(c - p)$ elde edilir. Bu, $d = (1 - \sum_i a_i b_i^c)/(c - p)$ olmak üzere $d x^c$ biçimindedir. $\varphi$ azalan olduğu için $c > p$ iken $\varphi(c) < 1$ ve $c < p$ iken $\varphi(c) > 1$ olur. Bu yüzden pay ile payda aynı işaretlidir ve $d > 0$ olur. $c = p$ için $J_i(x) = \ln(1/b_i)$ ve $d = \sum_i a_i b_i^p \ln(1/b_i) > 0$ olur. Şimdi $d_1 = d_2 = d$ eşitliği bütün $x > x_0$ için geçerlidir ve ispattaki tümevarım $C \ge 1/d$ ve $c \le 1/d$ ile işler.
:::

::: solution exr:dac-seven-points
1. $\delta^*$, 4. satırdan sonra $\delta$'nın değeri olsun. $s_j$, $s_i$'den yediden çok sıra sonra geliyorsa @prop:dac-strip gereğince $y(s_j) \ge y(s_i) + \delta^*$ olur. Bu yüzden $|s_i - s_j| \ge \delta^*$ olur ve bu çift $\delta$'yı $\delta^*$'nin altına indiremez. O zaman @thm:dac-closest-pair ispatı sorunsuz işler.
2. Bütün noktaların $x = x_m$ olduğu durumda değere göre bölme hepsini tek parçaya koyar ve çağrı hiç bitmez. Konuma göre bölme ise her zaman $\lfloor n/2 \rfloor$ ve $\lceil n/2 \rceil$ büyüklüğünde parçalar verir. İspat yalnızca $P_L$ içinde $x \le x_m$ ve $P_R$ içinde $x \ge x_m$ olmasını ister ve bu, konuma göre bölme için geçerlidir.
:::

::: solution exr:dac-toom-3
$c = c_0 + c_1 t + \dots + c_4 t^4$ olsun ve çarpımlar $P_0 = c(0)$, $P_1 = c(1)$, $P_{-1} = c(-1)$, $P_2 = c(2)$ ve $P_\infty = a_2 b_2 = c_4$ olsun. O zaman $c_0 = P_0$ ve $c_2 = (P_1 + P_{-1})/2 - c_0 - c_4$ olur. $S = (P_1 - P_{-1})/2 = c_1 + c_3$ ve $R = P_2 - c_0 - 4c_2 - 16c_4 = 2c_1 + 8c_3$ olsun. O zaman $c_3 = (R - 2S)/6$ ve $c_1 = S - c_3$ olur ve bu bölmelerin hepsi kesindir. $a(1)$, $a(-1)$ ve $a(2)$ değerlerinin $n/3 + O(1)$ basamağı vardır, bu yüzden $T(n) = 5T(n/3 + O(1)) + O(n)$ olur. Üs $p = \log_3 5 > 1$ olur ve $T(n) = \Theta(n^{\log_3 5})$ elde edilir.
:::

::: solution exr:dac-padding
1. $N$, $N \ge 2n - 1$ olan en küçük 2 kuvvetidir, bu yüzden $N/2 < 2n - 1$ ve $N < 4n$ olur. Üç dönüşüm $O(N \log N) = O(n \log n)$ işlem tutar.
2. $A(x) = A_0(x^3) + x A_1(x^3) + x^2 A_2(x^3)$ olur. Burada $A_r$, indisi 3 modülünde $r$ olan katsayılara sahip polinomdur. Şimdi $\omega^3$ ilkel bir $(n/3)$. dereceden birim köktür ve $y_k = A_0(\omega^{3k}) + \omega^k A_1(\omega^{3k}) + \omega^{2k} A_2(\omega^{3k})$ olur. Üç değer $k$'ye göre $n/3$ periyoduyla yinelenir, bu yüzden $n/3$ uzunluğunda üç dönüşümden gelirler. Böylece $T(n) = 3T(n/3) + O(n) = O(n \log n)$ olur.
3. $N$. dereceden birim köklerdeki $A(e^{2\pi i k/N})$ değerleri. Bunlar $n$. dereceden birim köklerdeki değerler değildir.
:::

::: solution exr:dac-real-transform
$a_j$ gerçek ve $\overline{\omega} = \omega^{-1}$ olduğu için $y_{n-k} = \sum_j a_j \omega^{-jk} = \overline{\sum_j a_j \omega^{jk}} = \overline{y_k}$ olur. $A_k$ ve $B_k$, $a$ ile $b$'nin dönüşümleri olsun, yani $Y_k = A_k + i B_k$. O zaman, $n - k$ indisi $n$ modülünde alınarak, $\overline{Y_{n-k}} = \overline{A_{n-k}} - i \overline{B_{n-k}} = A_k - i B_k$ olur. Böylece $A_k = (Y_k + \overline{Y_{n-k}})/2$ ve $B_k = (Y_k - \overline{Y_{n-k}})/(2i)$ elde edilir.
:::

::: solution exr:dac-akra-sum
$j \ge 1$ tam sayısı ve $j \le u \le j + 1$ için, $b = \frac12$ ile polinom büyüme koşulu büyük $j$ için $g(u) = \Theta(g(j))$ verir ve $u^{-p-1} = \Theta(j^{-p-1})$ olur. Böylece $\int_j^{j+1} g(u) u^{-p-1} \, du = \Theta(g(j) j^{-p-1})$ olur. $j$ üzerinden toplayın: toplam ile integral, ilk terimlerden gelen bir sabit ve son terimlerden gelen $O(g(x) x^{-p-1})$ kadar farklıdır. İkisi de $O(1 + \int_{x/2}^x g(u) u^{-p-1} \, du)$ olur, bu yüzden iki biçim aynı mertebededir. $T(x) = T(x/2) + T(x/3) + x^2$ için $\varphi(0) = 2$ ve $\varphi(1) = \frac56$ olur, bu yüzden $0 < p < 1$ ve $p \approx 0.788$ bulunur. $\int_1^x u^{1-p} \, du$ ve $\sum_{u < x} u^{1-p}$ ifadelerinin ikisi de $\Theta(x^{2-p})$ olur, bu yüzden $T(x) = \Theta(x^2)$ elde edilir.
:::

::: solution exr:dac-gauss-split
$\omega^n = 1$ ile $\omega^{jk} = \omega^{j_1 k_2} \omega_1^{j_1 k_1} \omega_2^{j_2 k_2}$ olur. Burada $\omega_1 = \omega^{r_2}$ ve $\omega_2 = \omega^{r_1}$, mertebeleri $r_1$ ve $r_2$ olan ilkel köklerdir. Böylece
$$
y_{k_2 + r_2 k_1} = \sum_{j_1 < r_1} \omega_1^{j_1 k_1} \Bigl( \omega^{j_1 k_2} \sum_{j_2 < r_2} a_{j_1 + r_1 j_2} \omega_2^{j_2 k_2} \Bigr) .
$$
İç toplamlar $r_2$ uzunluğunda $r_1$ tane dönüşümdür, $\omega^{j_1 k_2}$ çarpanları $n$ çarpımdır ve dış toplamlar $r_1$ uzunluğunda $r_2$ tane dönüşümdür. Tanımlara göre bu $r_1 r_2^2 + n + r_2 r_1^2 = n(r_1 + r_2 + 1)$ çarpma eder. $n = 12 = 3 \cdot 4$ için bu 96'dır, doğrudan hesapta ise 144'tür.
:::

::: solution exr:dac-binary-carry
$(x_0 + x_1)(y_0 + y_1) = \alpha\beta 2^{2h} + (\alpha v + \beta u) 2^h + uv$ olur, burada $y_0 + y_1 = \beta 2^h + v$. $uv$ çarpımı, $h$ bitlik sayıların tek bir çarpımıdır. $\alpha v$ ve $\beta u$ terimleri 0'dır ya da bir kopyadır, kaydırmalar ve toplamalar $O(h)$ bit işlemi tutar. $z_1 - z_0 - z_2 = x_0 y_1 + x_1 y_0$ orta terimi negatif değildir, bu yüzden çıkarmalar doğal sayılarda kalır. Böylece $n = 2^k$ için $T(n) = 3T(n/2) + O(n)$ bit işlemi olur ve @thm:master-theorem gereğince $T(n) = O(n^{\log_2 3})$ elde edilir. Diğer $n$ değerleri bir sonraki 2 kuvvetine tamamlanır.
:::

::: solution exr:dac-crossover
Paylaşılan bir sunucunun tek çekirdeğinde, $s = 32$ ile okul yöntemi 128 basamakta, Karatsuba yöntemi ise 256 basamaktan itibaren kazandı. $n = 256$'da Karatsuba yöntemi yaklaşık 76, okul yöntemi yaklaşık 110 mikrosaniye sürdü; $n = 4096$'da bu süreler 12-14 ve 24-26 milisaniyeydi. $s = 1$ ile Karatsuba yöntemi $n = 4096$'da hâlâ okul yönteminin yaklaşık 4 katı süre alıyordu. Oran $n = 512$'de yaklaşık 7'den $n = 4096$'da 3.8'e düştü, bu yüzden bu eğilime göre $s = 1$ ancak yaklaşık $10^5$ basamaktan sonra kazanırdı. Her çağrı dilimler için bellek ayırır ve toplamalar yapar. $s = 1$ ile $3^k$ çağrının çoğu bir ya da iki basamak üzerinde çalışır ve bu yükün maliyeti tek bir çarpımdan çok daha fazladır. Sayılar makineden makineye değişir.
:::
