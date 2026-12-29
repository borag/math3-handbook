---
title: "Çözümler"
source: content/N23-special-functions-asymptotics-approximation/03-summability/solutions.md
source_hash: "10b18a95"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:smby-opening
1. Toplam $S$ olsun. İlk terimi atılmış seri, serinin $-2$ katıdır, dolayısıyla $S - 1 = -2S$ ve $S = \frac13$'tür.
2. İlk terimi atılınca seri aynı seridir. Demek ki bir $S$ toplamı $S - 1 = S$'yi sağlardı.
3. Kısmi toplamlar $1, 0, 0, 1, 0, 0, \dots$'dır ve ortalamaları $\frac13$'e yakınsar. Demek ki başka yerlere konan sıfırlar üçüncü bir değer verir.
:::

::: answer chk:smby-matrix
1. Her $c$ için. Mutlak satır toplamları $|c| + |1 - c|$'dir, her sütunda 0 olmayan en çok iki eleman vardır ve satır toplamları 1'dir.
2. Koşul 1, $C = 2$ ile sağlanır. Koşul 2, 0 numaralı sütunda sağlanmaz ve sıfıra yakınsayan $1, 0, 0, \dots$ dizisi için $n \ge 1$ iken $t_n = 1$'dir. Koşul 3 sağlanmaz, çünkü satır toplamları 2'dir ve sabit $1$ dizisi için $t_n = 2$'dir.
3. İlk eşitsizlik $\frac{k_{j-1} + 1}{n_j + 1} \le \frac18$'dir. $k_j = n_j$ alırsak $j$ numaralı blok, kendisinden önceki bütün blokların toplamının en az 7 katı uzunluktadır. Üçüncü eşitsizlik $k_j + 1 \ge \frac78 (n_j + 1)$'e izin verir ve o zaman bu kat en az 6'dır.
:::

::: answer chk:smby-cesaro-order
1. Sayılar $1, \frac32, \frac{15}{8}, \frac{35}{16}$'dır. Evrişim için, $n = 0, 1, 2$ iken $A_n^{-1/2} = 1, \frac12, \frac38$'dir. Toplam $\frac38 + \frac12 \cdot \frac12 + \frac38 = 1 = A_2^0$'dır.
2. Seri aynı toplama $(C, 1)$ toplanabilirdir. Demek ki $a_n = o(n)$'dir.
3. $k > -1$ için bütün $A_n^k$'ler pozitiftir, dolayısıyla $w_n(x)$ ağırlıkları pozitiftir ve mutlak değerlerinin toplamı 1'dir. $(1 - x)^{k+1} \to 0$ ise $k + 1 > 0$'ı gerektirir. Her ağırlığın 0'a yakınsamasının nedeni budur.
:::

::: answer chk:smby-abel
1. Terimler $(-1)^{n-1} (3n - 2)$'dir. Toplam $3 \cdot \frac14 - 2 \cdot \frac12 = -\frac14$'tür.
2. $h_2(1) = 0$'dır. @eq:smby-abel-powers eşitliğinde bu $(2^3 - 1) \frac{B_3}{3} = 0$'dır.
3. $\operatorname{Re} s \le 0$ ve $x \ne 0$ için $h_0$'lı integral $t = 0$'da yakınsamaz, çünkü $h_0(x) \ne 0$'dır ve $t^{s-1}$ orada integrallenebilir değildir. $t^{s+m-1}$ çarpanı $\operatorname{Re} s + m > 0$ için integrallenebilirdir. $\operatorname{Re} s + m > 1$ alırız, çünkü o zaman integrali alınan fonksiyon da sınırlıdır.
:::

::: answer chk:smby-borel
1. Burada $a(t) = \sum \frac{(-t)^n}{n!} + \sum \frac{n (-t)^n}{n!} = (1 - t) e^{-t}$'dir. Borel toplamı $\int_0^\infty (1 - t) e^{-2t} \, dt = \frac12 - \frac14 = \frac14$'tür ve Abel toplamıyla aynıdır.
2. $\operatorname{Re} i = 0 < 1$'dir, dolayısıyla birinci serinin Borel toplamı $\frac{1}{1 - i} = \frac{1 + i}{2}$'dir. İkincisinde $\operatorname{Re} z = 1$'dir ve Borel toplamı yoktur.
3. @eq:smby-borel-forms gereğince $\sin(e^T) + I(T)$'dir. $I(T)$ integrali yakınsar ve $\sin(e^T)$'nin limiti yoktur, dolayısıyla ikisinin toplamının limiti yoktur.
:::

::: answer chk:smby-euler
1. Sıralar $0, 1, \frac12, \frac56$, sonra $\frac12, \frac34, \frac23$, sonra $\frac58, \frac{17}{24}$, sonra $\frac23$'tür. Sıraların ilk sayıları $E_0 = 0$, $E_1 = \frac12$, $E_2 = \frac58$ ve $E_3 = \frac23$'tür.
2. $|z + 1| < 2$ koşulu $-3 < z < 1$ demektir. Demek ki $\sum (-4)^n$, $(E, 1)$ toplanabilir değildir. $(E, 2)$ toplanabilirdir, çünkü $|-4 + 2| = 2 < 3$'tür.
3. $c_k = (-x)^k$ için terimler $b_m = \frac23 \big( \frac{1 - 2x}{3} \big)^m$'dir ve $1 - \frac{1 - 2x}{3} = \frac23 (1 + x)$'tir. Demek ki hata $\int_0^1 \frac{w(x)}{1 + x} \big( \frac{1 - 2x}{3} \big)^n \, dx$'tir. $[0, 1]$ üzerinde $|1 - 2x| \le 1$ olduğundan mutlak değeri en çok $3^{-n} a_0$'dır. Tek sayı olan $n$'ler için hata $\ge 0$ olmayabilir.
:::

::: answer chk:smby-kernel
1. $\cos t$ fonksiyonu $[0, \infty)$ üzerinde sınırlı değişimli değildir ve 0'a yakınsamaz. İkinci fonksiyon 0'da sürekli değildir. Her seriye $a_0$ toplamını verir.
2. Evet, 1'den 0'a azalır. Toplam $1 - 0.36788 + 0.01832 - 0.00012 = 0.650$'dir.
3. $\frac{1}{N + 1} \sum_{n=0}^{N} s_n$'dir, çünkü $a_n$; $s_n, \dots, s_N$ içinde, yani $N + 1 - n$ kez bulunur.
:::

::: answer chk:smby-norlund
1. $n \ge 1$ için bunlar komşuların $\frac{s_{n-1} + s_n}{2}$ ortalamalarıdır. $(C, 1)$'in verdiği ve @thm:smby-norlund-consistent teoreminin gerektirdiği gibi $\frac12$ verirler.
2. Hayır. $P_n = n! \big( 1 + \frac1n + \frac{1}{n(n-1)} + \cdots \big)$'dir ve $\frac{p_n}{P_n} \to 1$ olur.
3. $r_n = n + 1$ ve $R_n = \frac{(n + 1)(n + 2)}{2}$'dir. Bu, $(C, 2)$ yöntemidir.
:::

::: answer chk:smby-cutoff
1. Euler-Maclaurin formülü $N \int_0^\infty \eta \, dx - \frac12 + O(\frac1N)$ verir, çünkü toplam $n = 1$'de başlar ve $\eta(0) = 1$'in yarısı eksiktir. $\zeta(0)$ da $-\frac12$'dir.
2. Evet. $0 < x < 1$ için $\sum_{n \ge 0} a_n x^n - a_0 = x \sum_{n \ge 0} a_{n+1} x^n$'dir ve taraflardan biri ancak ve ancak öteki yakınsıyorsa yakınsar. $x \to 1-$ iken $x$ çarpanı 1'e yakınsar. Demek ki bir serinin Abel toplamı ancak ve ancak ötekininki $s - a_0$ ise $s$'dir.
3. İlk terimi atılınca seri $-2 + 3 - 4 + \cdots$ olur. İkisinin bir birleşimi, işaret farkıyla $1 - 1 + 1 - \cdots$ verir ve bu serinin toplamı $\frac12$'dir. Çelişki yoktur.
:::

::: answer chk:smby-link-ergodic
1. Yörünge $0, \frac13, \frac23, 0, \dots$, değerler $1, 1, 0, 1, \dots$'dir. Demek ki limit $\frac23$'tür ve $\int f = \frac12$'dir. $\frac13$ kadar dönme ergodik değildir.
2. Hayır. $b_n$, @exr:smby-doubling-blocks alıştırmasındaki dizi olsun ve $s_{2n} = b_n$, $s_{2n+1} = 1 - b_n$ olsun. O zaman $s_{2n} + s_{2n+1} = 1$'dir, dolayısıyla $(s_n)$'nin ortalamaları $\frac12$'ye yakınsar, ama $(b_n)$'nin ortalamalarının limiti yoktur.
:::

## Çözümler

::: solution exr:smby-odd-numbers
1. Seri $2x \cdot \sum_{n \ge 1} n (-1)^n x^{n-1} + \sum_{n \ge 0} (-x)^n = -\frac{2x}{(1 + x)^2} + \frac{1}{1 + x} = \frac{1 - x}{(1 + x)^2}$'dir. $x \to 1-$ iken limit 0'dır.
2. Tümevarımla $s_n = (-1)^n (n + 1)$'dir. Bunlar @ex:smby-alternating örneğindeki terimlerdir, dolayısıyla $s_0 + \dots + s_n$, çift sayı olan $n$ için $\frac n2 + 1$, tek sayı olan $n$ için $-\frac{n + 1}{2}$'dir. 1. mertebeden ortalamaların yığılma noktaları $\frac12$ ve $-\frac12$'dir. Seri $(C, 1)$ toplanabilir değildir. Bu, @prop:smby-cesaro-growth önermesinden de çıkar, çünkü $2n + 1$, $o(n)$ değildir.
:::

::: solution exr:smby-negative-entries
1. Elemanlar $k < n$ için $a_{nk} = \frac{2}{n + 1}$, $a_{nn} = \frac{2}{n + 1} - 1$ ve $k > n$ için $a_{nk} = 0$'dır. Mutlak satır toplamları en çok $2 + 1 = 3$'tür. Her sütun 0'a yakınsar. Satır toplamları $2 - 1 = 1$'dir. @thm:smby-silverman-toeplitz gereğince matris düzenlidir.
2. $s_0, \dots, s_n$ arasında ($n \ge 1$ için) en çok $\log_2 n + 1$ sayı 1'dir, dolayısıyla $\sigma_n \to 0$ olur. $n = 2^j$ için $t_n = 2 \sigma_n - 1 \to -1$ elde ederiz. $\sigma_n \ge 0$ ve $s_n \le 1$ olduğundan hiçbir $t_n$, $-1$'den küçük değildir. Demek ki $\liminf s_k = 0$ olduğu hâlde $\liminf t_n = -1$'dir. Köşegendeki elemanlar $n \ge 2$ için negatiftir.
:::

::: solution exr:smby-first-mean
1. $A_n^1 = n + 1$ ve $\frac{A_{n-j}^1}{A_n^1} = \frac{n + 1 - j}{n + 1}$'dir. Bu, birinci formüldür. $a_j$ terimi $s_j, \dots, s_n$ içinde bulunur ve bunlar $\sigma_0^0, \dots, \sigma_n^0$ kısmi toplamlarının $n + 1 - j$ tanesidir. Demek ki bu toplamların ortalamasının katsayıları aynıdır.
2. $\sigma_n^0 = 2 - 2^{-n}$ ve $\sigma_n^1 = \frac{1}{n + 1} \sum_{j \le n} (2 - 2^{-j}) = 2 - \frac{2 - 2^{-n}}{n + 1}$'dir. $n = 9$ için hatalar $2^{-9} = 0.00195$ ve $\frac{2 - 2^{-9}}{10} = 0.19980$'dir. Ortalama, ilk kısmi toplamları uzun süre hatırlar.
:::

::: solution exr:smby-product
1. $u = Bs$ ve $t = Au$ olsun. Bütün toplamlar sonludur, dolayısıyla $t_n = \sum_j a_{nj} \sum_k b_{jk} s_k = \sum_k \big( \sum_j a_{nj} b_{jk} \big) s_k$'dir. $AB$'nin $n$ numaralı satırı da sonludur, çünkü onda $B$'nin yalnızca sonlu sayıda satırı yer alır. $s_k \to s$ ise $u_j \to s$ ve $t_n \to s$ olur. Demek ki $AB$ düzenlidir.
2. $u = Bs$, $s$'ye yakınsıyorsa $Au$, $s$'ye yakınsar, çünkü $A$ düzenlidir.
3. $AB$, $\sigma_{2n} = \frac{n + 1}{2n + 1} \to \frac12$ ortalamalarını alır. $BA$, hepsi 1 olan $s_0, s_2, s_4, \dots$'ün ortalamalarını alır ve 1 verir. Demek ki sıra önemlidir.
:::

::: solution exr:smby-weighted-mean
1. $k \le n$ için $a_{nk} = \frac{p_k}{P_n}$ elemanları $\ge 0$'dır ve satır toplamları 1'dir. Demek ki yöntem ancak ve ancak her sütun 0'a yakınsıyorsa düzenlidir. 0 numaralı sütun, $p_0 > 0$ ile $\frac{p_0}{P_n}$'dir, dolayısıyla $P_n \to \infty$ gereklidir. $P_n \to \infty$ ise her $k$ için $\frac{p_k}{P_n} \to 0$ olur. $p_n = 2^n$ için ağırlıklı ortalamalar düzenlidir, Nörlund ortalamaları değildir. $p_n = 2^{-n}$ için durum tersinedir.
2. $s_k = (k + 1) \sigma_k - k \sigma_{k-1}$ yazın. O zaman şu elde edilir:
$$ \sum_{k=0}^{n} \frac{s_k}{k + 1} = \sum_{k=0}^{n} \sigma_k - \sum_{k=0}^{n-1} \frac{k + 1}{k + 2} \sigma_k = \sigma_n + \sum_{k=0}^{n-1} \frac{\sigma_k}{k + 2} . $$
$P_n$'ye bölündükten sonra bu, $\sigma_0, \dots, \sigma_n$'nin $\ge 0$ ağırlıklarla bir ortalamasıdır. Bütün $s_k = 1$ olan dizi, ağırlıkların toplamının 1 olduğunu gösterir. $P_n \to \infty$ olduğundan her sütun 0'a yakınsar. Demek ki matris düzenlidir ve ortalamalar $s$'ye yakınsar.
:::

::: solution exr:smby-cosines
1. $z = e^{i\theta} \ne 1$ olsun. $0 \le x < 1$ için $\sum z^n x^n = \frac{1}{1 - xz}$ toplamı $\frac{1}{1 - z}$'ye yakınsar. $\frac{1}{1 - z} = \frac{1 - \cos\theta + i \sin\theta}{2 - 2 \cos\theta} = \frac12 + \frac i2 \cot \frac\theta2$'dir. $n = 0$ terimi 1'dir. Demek ki Abel toplamları $\sum_{n \ge 1} \cos n\theta = -\frac12$ ve $\sum_{n \ge 1} \sin n\theta = \frac12 \cot \frac\theta2$'dir.
2. $s_n = \frac{1 - z^{n+1}}{1 - z}$'dir, dolayısıyla
$$ \sigma_n = \frac{1}{1 - z} - \frac{1}{n + 1} \cdot \frac{z + z^2 + \dots + z^{n+1}}{1 - z} = \frac{1}{1 - z} - \frac{z (1 - z^{n+1})}{(n + 1)(1 - z)^2} . $$
$|1 - z^{n+1}| \le 2$ olduğundan sınır çıkar.
3. $\theta = 0$ için kosinüs serisinin bütün terimleri 1'dir. Bu seri Abel yöntemiyle toplanabilir değildir, bakınız @pit:smby-abel-positive. Sinüs serisinin terimleri 0, toplamı 0'dır.
:::

::: solution exr:smby-doubling-blocks
1. $m$ numaralı blokta $2^m, \dots, 2^{m+1} - 1$ olmak üzere $2^m$ indis vardır. $m = 2j$ için $n = 2^{m+1} - 1$'e kadar $1 + 4 + \dots + 4^j = \frac{4^{j+1} - 1}{3}$ tane bir vardır, dolayısıyla $\sigma_n = \frac{4^{j+1} - 1}{3 \cdot 2 \cdot 4^j} \to \frac23$ olur. $m = 2j + 1$ için birlerin sayısı aynıdır ve $n + 1 = 4^{j+1}$'dir, dolayısıyla $\sigma_n \to \frac13$ olur.
2. Birlerden oluşan bir blokta ortalamalar artar, sıfırlardan oluşan bir blokta azalır ya da 0 kalır. Demek ki büyük $n$'ler için $\frac13$'e ve $\frac23$'e yakınsayan sayılar arasında bulunurlar ve başka hiçbir yığılma noktası olanaklı değildir. $|\sigma_n - \sigma_{n-1}| \le \frac{1}{n + 1}$ olduğundan adımlar 0'a yakınsar. Ortalamalar $\frac13$ yakınından $\frac23$ yakınına sonsuz kez gider, dolayısıyla aradaki her sayıya tekrar tekrar, istenildiği kadar yaklaşır.
3. $\frac{1}{k + 1}$'in $m$ numaralı blok üzerinden toplamı $\ln 2 + O(2^{-m})$'dir. Demek ki $M$ numaralı bloğun sonuna kadar $\sum \frac{s_k}{k + 1} = \frac M2 \ln 2 + O(1)$ ve $P_n = M \ln 2 + O(1)$'dir. Bir bloğun içinde iki toplam da en çok 1 değişir. Demek ki oran $\frac12$'ye yakınsar.
:::

::: solution exr:smby-abel-not-cesaro
1. Fonksiyon $\mathbb{C} \setminus \{-1\}$ üzerinde holomorftur, dolayısıyla kuvvet serisi $|x| < 1$ için yakınsar ve $x \to 1-$ iken $f(x) \to f(1) = e^{1/2}$ olur.
2. $A_n^K = \frac{(n + 1)(n + 2) \cdots (n + K)}{K!}$ olduğundan $(n + 1)^K \le K! \, A_n^K$'dir. Demek ki @eq:smby-generating, $|f(x)| \le \sum |a_n| |x|^n \le C K! \, (1 - |x|)^{-K-1}$ verir. $0 < \delta < 1$ olan $x = -1 + \delta$ için bu, $e^{1/\delta} \le C K! \, \delta^{-K-1}$ der. Bu, küçük $\delta$ için yanlıştır, çünkü üstel fonksiyon $\frac1\delta$'nın her kuvvetinden hızlı büyür.
3. $\sum a_n$, $(C, k)$ toplanabilirse @thm:smby-cesaro-inclusion gereğince her $K \ge \max(k, 0)$ tam sayısı için $(C, K)$ toplanabilirdir. O zaman @prop:smby-cesaro-growth gereğince $a_n = o(n^K)$ ve bir $C$ ile bütün $n$'ler için $|a_n| \le C (n + 1)^K$ olur. Madde 2 bunu olanaksız kılar.
:::

::: solution exr:smby-cauchy-product
1. $C_0 + \dots + C_n$ sayısı, biçimsel kuvvet serilerinin bir özdeşliği olarak, $\frac{1}{(1 - x)^2} \sum c_k x^k = \frac{\sum a_k x^k}{1 - x} \cdot \frac{\sum b_k x^k}{1 - x}$'te $x^n$'nin katsayısıdır. İki çarpanın katsayıları $A_j$ ve $B_j$'dir.
2. $\alpha_j \to 0$ ile $A_j = A + \alpha_j$ yazın ve $|B_j| \le H$ olsun. O zaman şu elde edilir:
$$ \frac{C_0 + \dots + C_n}{n + 1} = A \cdot \frac{B_0 + \dots + B_n}{n + 1} + \frac{1}{n + 1} \sum_{j=0}^{n} \alpha_j B_{n-j} . $$
Cesàro ortalamaları düzenli olduğundan birinci parça $AB$'ye yakınsar. İkinci parça en çok $\frac{H}{n + 1} \sum_{j \le n} |\alpha_j|$'dir ve bu aynı nedenle 0'a yakınsar. $\sum c_n$ yakınsıyorsa toplamı aynı zamanda $(C, 1)$ toplamıdır, dolayısıyla $AB$'dir.
3. Çarpan, @ex:smby-abel-half gereğince $\sum_{n \ge 1} (-1)^{n-1} n^{-1/2} = 0.6048986$'dır. Karesi $0.3659$'dur.
:::

::: solution exr:smby-lambert
1. $p_1, \dots, p_r$, $m$'yi bölen, birbirinden farklı asallar olsun; $r \ge 1$'dir. $\mu(d) \ne 0$ olan $d$ bölenleri bunların bazılarının çarpımlarıdır. $j$ asalın $\binom rj$ çarpımı vardır, dolayısıyla toplam $\sum_j \binom rj (-1)^j = (1 - 1)^r = 0$'dır.
2. $x = e^{-\varepsilon}$ ve $a_n = \frac{\mu(n)}{n}$ alın. $\varphi(t) = \frac{t}{e^t - 1}$ ile ortalama $\sum a_n \varphi(n \varepsilon) = \varepsilon \sum_{n \ge 1} \mu(n) \frac{x^n}{1 - x^n}$'dir. $\frac{x^n}{1 - x^n} = \sum_{j \ge 1} x^{nj}$ açılımını kullanırız. Çift seri mutlak yakınsar, çünkü $\sum_n \frac{x^n}{1 - x^n} \le \frac{1}{1 - x} \sum_n x^n < \infty$'dur. @eq:smby-lambert-series içindeki gibi $nj = m$ olan terimleri bir araya getiririz ve madde 1 yalnızca $m = 1$'i bırakır. Demek ki ortalama $\varepsilon x = \varepsilon e^{-\varepsilon}$'dur. 0'a yakınsar ve Lambert yöntemiyle toplam budur.
3. @thm:smby-cutoff-regular gereğince toplam 0 olurdu. Serinin yakınsaması asal sayı teoreminin bir biçimidir ve bu hesaptan çıkmaz.
:::

::: solution exr:smby-log-means
1. $n \le x \le n + 1$ için $|x^{-1+it} - n^{-1+it}| \le \int_n^{n+1} |{-1} + it| \, u^{-2} \, du \le |{-1} + it| \, n^{-2}$'dir. Demek ki $\sum_{n \le N} n^{-1+it}$ ile $\int_1^{N+1} x^{-1+it} \, dx = \frac{(N + 1)^{it} - 1}{it}$ arasındaki fark en çok $|{-1} + it| \sum n^{-2}$'dir. İntegralin mutlak değeri en çok $\frac{2}{|t|}$'dir. Demek ki toplamlar sınırlıdır.
2. Sınırlı bir sayının $\ln N$'ye oranı 0'a yakınsar.
3. $n \le x \le n + 1$ için $|x^{it} - n^{it}| \le \frac{|t|}{n}$'dir. Demek ki $N \ge 2$ için $\sum_{n \le N} n^{it}$, $\int_1^N x^{it} \, dx + O(\ln N) = \frac{N^{1+it}}{1 + it} + O(\ln N)$'dir. $N$'ye bölmek formülü verir. $N^{it} = e^{it \ln N}$ sayıları birim çember üzerindedir. $t \ln N$ açıları sınırsızdır ve adımları 0'a yakınsar, dolayısıyla çemberin her noktası bir yığılma noktasıdır. Ortalamaların limiti yoktur.
:::

::: hint exr:smby-euler-composition
İki tarafta $s_j$'nin katsayısını karşılaştırın ve $\binom nk \binom kj = \binom nj \binom{n - j}{k - j}$ eşitliğini kullanın.
:::

::: solution exr:smby-euler-composition
1. $(E, r)$ ortalamalarının $n$ indisli $(E, q)$ ortalamasında $s_j$'nin katsayısı şudur:
$$ \sum_{k=j}^{n} \frac{1}{(1 + q)^n} \binom nk q^{n-k} \frac{1}{(1 + r)^k} \binom kj r^{k-j} = \frac{\binom nj}{(1 + q)^n (1 + r)^j} \sum_{k=j}^{n} \binom{n-j}{k-j} q^{n-k} \Big( \frac{r}{1 + r} \Big)^{k-j} . $$
Son toplam binom teoremi gereğince $\big( q + \frac{r}{1 + r} \big)^{n-j} = \frac{(q + qr + r)^{n-j}}{(1 + r)^{n-j}}$'dir. $Q = q + r + qr$ ile $1 + Q = (1 + q)(1 + r)$ olur. Demek ki katsayı, istediğimiz gibi, $\frac{1}{(1 + Q)^n} \binom nj Q^{n-j}$'dir.
2. $p = \frac{r - q}{1 + q} > 0$ olsun. O zaman $p + q + pq = r$'dir. Demek ki $(E, r)$ ortalamaları, $(E, q)$ ortalamalarının $(E, p)$ ortalamalarıdır. $(E, p)$ yöntemi düzenlidir, dolayısıyla $(E, q)$ ortalamaları $s$'ye yakınsıyorsa $(E, r)$ ortalamaları da $s$'ye yakınsar.
3. $Q = 1 + 1 + 1 = 3$'tür. Geometrik seri için $(E, 1)$ ile bir adım $z^k$'yi $\big( \frac{z + 1}{2} \big)^n$'ye dönüştürür ve iki adım $\frac12 \big( \frac{z + 1}{2} + 1 \big) = \frac{z + 3}{4}$ verir. Koşul $|z + 3| < 4$, yani $(E, 3)$'ün diskidir.
:::

::: solution exr:smby-euler-borel
1. $t_k = (1 + q)^{-k} \sum_j \binom kj q^{k-j} s_j$'yi sağ tarafta yerine koyun. $s_j$'nin katsayısı $\binom nj \sum_{k=j}^{n} \binom{n-j}{k-j} (-q)^{n-k} q^{k-j} = \binom nj (q - q)^{n-j}$'dir. Bu, $j = n$ için 1, $j < n$ için 0'dır. Demek ki formül doğrudur. Ortalamalar yakınsar, dolayısıyla bütün $k$'ler için $|t_k| \le H$ ve $|s_n| \le H (1 + 2q)^n$'dir. O zaman $s_{-1} = 0$ ile $|a_n| \le |s_n| + |s_{n-1}| \le 2H (1 + 2q)^n$ olur. Demek ki $\sum \frac{|a_n| t^n}{n!} \le 2H e^{(1 + 2q) t} < \infty$'dur.
2. Madde 1'deki sınırlar gereğince bütün seriler mutlak yakınsar. İkisini @thm:cauchy-product ile çarparız:
$$ e^{qu} \sum_{n=0}^{\infty} \frac{s_n u^n}{n!} = \sum_{n=0}^{\infty} \frac{u^n}{n!} \sum_{k=0}^{n} \binom nk q^{n-k} s_k = \sum_{n=0}^{\infty} \frac{((1 + q) u)^n}{n!} t_n . $$
$e^{-(1+q) u}$ ile çarpın.
3. Madde 2'deki sağ taraf, $(t_n)$'nin $T = (1 + q) u$ parametreli Poisson ağırlıklarıyla ortalamasıdır. @thm:smby-borel-regular ispatında böyle ortalamaların $t_n \to s$ ise $s$'ye yakınsadığını gördük. Demek ki $e^{-u} S(u) \to s$ olur ve Borel yönteminin üstel biçimi $s$ toplamını verir. @eq:smby-borel-forms ardındaki ilk madde gereğince seri $s$'ye Borel toplanabilirdir.
4. Madde 1 gereğince, terimleri her $R^n$'den hızlı büyüyen bir seri $(E, q)$ toplanabilir değildir. $a(t) = e^{-t^2}$, yani $a_{2m} = (-1)^m \frac{(2m)!}{m!}$ ve $a_{2m+1} = 0$ alın. O zaman $\int_0^\infty e^{-t} e^{-t^2} \, dt$ yakınsar ve $|a_{2m}| \ge m!$'dir.
:::

::: solution exr:smby-holder-means
$S_n^1 = (n + 1) \sigma_n$ ve $S_n^2 = \sum_{m \le n} S_m^1 = \frac{(n + 1)(n + 2)}{2} \sigma_n^2$ olsun.

1. $D_m = \sigma_0 + \dots + \sigma_m = (m + 1) h_m$ olsun. Kısmi toplama şunu verir:
$$ S_n^2 = \sum_{m=0}^{n} (m + 1) (D_m - D_{m-1}) = (n + 1) D_n - \sum_{m=0}^{n-1} D_m , \qquad D_{-1} = 0 . $$
$\frac{(n + 1)(n + 2)}{2}$'ye bölün.
2. $S_{-1}^2 = 0$ ile $\sigma_m = \frac{S_m^2 - S_{m-1}^2}{m + 1}$'dir. Kısmi toplama şunu verir:
$$ (n + 1) h_n = \sum_{m=0}^{n} \sigma_m = \frac{S_n^2}{n + 1} + \sum_{m=0}^{n-1} S_m^2 \Big( \frac{1}{m + 1} - \frac{1}{m + 2} \Big) = \frac{n + 2}{2} \sigma_n^2 + \frac12 \sum_{m=0}^{n-1} \sigma_m^2 . $$
3. $\sigma_n^2 \to s$ olsun. Madde 2'de birinci parça $\frac s2$'ye yakınsar. İkinci parça, $\frac{n}{2(n + 1)}$ ile $\sigma_0^2, \dots, \sigma_{n-1}^2$'nin ortalamasının çarpımıdır, dolayısıyla o da $\frac s2$'ye yakınsar. Demek ki $h_n \to s$ olur. Şimdi $h_n \to s$ olsun. Madde 1'de birinci parça $2s$'ye yakınsar. $0 \le m \le n - 1$ için $m + 1$ sayılarının toplamı $\frac{n(n + 1)}{2}$'dir. Demek ki ikinci parça, $-\frac{n}{n + 2}$ ile $h_0, \dots, h_{n-1}$'in $m + 1$ ağırlıklı ortalamasının çarpımıdır. @exr:smby-weighted-mean gereğince $-s$'ye yakınsar. Demek ki $\sigma_n^2 \to 2s - s = s$ olur.
:::

::: solution exr:smby-tauberian-needed
1. $1$ ve $-1$ değerleri sonsuz kez alınır. $m$ sayısı, $m^2 \le n < (m + 1)^2$ olan $2m + 1$ indise karşılık gelir. $M = \lfloor \sqrt n \rfloor$ olsun. $M^2$'den önceki tam blokların toplamı $\sum_{m < M} (-1)^m (2m + 1) = (-1)^{M-1} M$'dir (@exr:smby-odd-numbers) ve son blok mutlak değerce en çok $2M + 1$ ekler. Demek ki $|s_0 + \dots + s_n| \le 3M + 1$ ve $n + 1 > M^2$'dir. Ortalamalar 0'a yakınsar.
2. $m \ge 1$ ile $n = m^2$ için işaret değişir, dolayısıyla $|a_n| = 2$ ve $n |a_n| = 2m^2$'dir.
:::

::: hint exr:smby-mazur-orlicz
Madde 2'de $n$ satırı $\kappa_j$'deki sıçramayı üç biçimden biriyle görür. Ağırlığı neredeyse bütünüyle $\kappa_j$'nin sağında ya da neredeyse bütünüyle solundadır ya da iki yana yayılmıştır. $\kappa_j$'leri birbirinden, her satırın ağırlığı en çok bir $j$ için iki yana yayılmış olacak kadar uzak seçin.
:::

::: solution exr:smby-mazur-orlicz
1. $A$, sınırlı ve ıraksak $(x_k')$ dizisini $s$'ye toplasın ve $x_k = x_k' - s$ olsun. Bu dizi sınırlı ve ıraksaktır. Satır toplamları 1'e yakınsadığından $z_n \to s - s \cdot 1 = 0$ olur. $(x_k)$ dizisi 0'a yakınsamaz. Demek ki sonsuz çoklukta $k$ için $|x_k| \ge \delta$ olan bir $\delta > 0$ vardır.
2. $\varepsilon' = \frac\varepsilon4$ olsun ve bir $m \ge \frac{2 C H}{\varepsilon}$ tam sayısı seçin. $k > \kappa$ için $x_k$, $k \le \kappa$ için 0 olan dizinin dönüşümü şudur:
$$ g_n(\kappa) = \sum_{k > \kappa} a_{nk} x_k = z_n - \sum_{k \le \kappa} a_{nk} x_k , \qquad \text{dolayısıyla} \quad \sum_{k=0}^{\infty} a_{nk} v_k x_k = \frac1m \sum_{j=1}^{m} g_n(\kappa_j) . $$
$\kappa_1 = K$ olsun. $\kappa_j$ seçilmişse, bütün $n > N_j$'ler için $|z_n| \le \varepsilon'$ ve $H \sum_{k \le \kappa_j} |a_{nk}| \le \varepsilon'$ olacak biçimde ($N_{j-1}$'den büyük) bir $N_j$ seçin. Her sütun 0'a yakınsadığından bu olanaklıdır. Ardından $\kappa_{j+1} > \kappa_j$'yi, sonlu sayıdaki $n \le N_j$ satırları için $H \sum_{k > \kappa_{j+1}} |a_{nk}| \le \varepsilon'$ olacak biçimde seçin.

    Bir $n$ satırını sabit tutun. $n > N_j$ ise $g_n$ için ikinci formül $|g_n(\kappa_j)| \le 2 \varepsilon'$ verir. $j \ge 2$ ve $n \le N_{j-1}$ ise birinci formül $|g_n(\kappa_j)| \le \varepsilon'$ verir. $N_j$'ler arttığından geriye en çok bir $j$ kalır: $N_{j-1} < n \le N_j$ (ya da $j = 1$ için $n \le N_1$) olan $j$. Onun için $|g_n(\kappa_j)| \le CH$'dir. Demek ki $j$ üzerinden ortalama en çok $\frac{CH}{m} + 2 \varepsilon' \le \frac\varepsilon2 + \frac\varepsilon2 = \varepsilon$'dur.
3. $K_i \ge i$'yi, $n \le i$ satırları için $\sum_{k > K_i} |a_{nk}| \le 2^{-i}$ olacak kadar büyük seçin ve $v^{(i)}$, $\varepsilon = 2^{-i}$ ve $K = K_i$ için madde 2'deki dizi olsun. Bu dizi $k \le K_i$ için 0'dır, $[0, 1]$ içindedir ve bütün büyük $k$'ler için 1'dir. Demek ki $u_k = \sum_i v_k^{(i)}$ her $k$ için sonlu bir toplamdır ve $u_k \to \infty$ olur. Sonsuz çoklukta $k$ için $|y_k| \ge \delta u_k$'dir, dolayısıyla $(y_k)$ sınırsızdır. Sabit $n$ için toplamlar üzerine Tonelli teoremini kullanırız:
$$ \sum_{k=0}^{\infty} |a_{nk}| u_k = \sum_{i=1}^{\infty} \sum_{k=0}^{\infty} |a_{nk}| v_k^{(i)} \le \sum_{i < n} C + \sum_{i \ge \max(n, 1)} 2^{-i} < \infty . $$
4. Son sınır gereğince toplamların sırasını değiştirebiliriz ve $G_n^{(i)} = \sum_k a_{nk} v_k^{(i)} x_k$ ile $\sum_k a_{nk} y_k = \sum_{i \ge 1} G_n^{(i)}$ olur. Madde 2 gereğince bütün $n$'ler için $|G_n^{(i)}| \le 2^{-i}$'dir. Sabit $i$ için $v^{(i)} x$ dizisi $x$'ten sonlu sayıda yerde farklıdır. Demek ki $G_n^{(i)} - z_n$ sonlu sayıda sütunun bir birleşimidir ve $n \to \infty$ iken $G_n^{(i)} \to 0$ olur. $i$ üzerinden seri $n$'ye göre düzgün yakınsar (@prop:nsp-m-test), dolayısıyla limiti terim terim alabiliriz ve $\sum_k a_{nk} y_k \to 0$ olur.
:::

::: solution exr:smby-zeta-3
1. $u = x^2$ ile $\frac12 \int_0^1 u (1 - u)^7 \, du = \frac12 \mathrm{B}(2, 8) = \frac12 \cdot \frac{1! \, 7!}{9!} = \frac{1}{144}$'tür.
2. $[0, N]$ üzerinde $f(x) = x^3 (1 - \frac{x^2}{N^2})^7$ fonksiyonu bir polinomdur: $f(x) = x^3 - \frac{7 x^5}{N^2} + \cdots$. Bu aralıkta Euler ve Maclaurin formülünü kullanırız. $x = N$'de 6. mertebeye kadar bütün türevler 0'dır. $x = 0$'da $f(0) = f'(0) = 0$, $f'''(0) = 6$ ve $f^{(5)}(0) = -\frac{840}{N^2}$'dir. Demek ki $B_4$'lü ve $B_6$'lı terimler şunlardır:
$$ -\frac{B_4}{4!} \cdot 6 = \frac{1}{120} , \qquad -\frac{B_6}{6!} \cdot \Big( -\frac{840}{N^2} \Big) = \frac{1}{42 \cdot 720} \cdot \frac{840}{N^2} = \frac{1}{36 N^2} . $$
$B_8$'li terim ve kalan, $f^{(7)}$'nin uçlardaki değerlerini ve $\int_0^N |f^{(8)}| \, dx$'i içerir. Sabit bir $g$ polinomuyla $f(x) = N^3 g(\frac xN)$ olduğundan ikisi de $O(N^{-4})$'tür. Sabit, @prop:gz-zeta-bernoulli içindeki $\zeta(-3) = -\frac{B_4}{4} = \frac{1}{120}$ ile aynı biçimde $B_4$'ten gelir.
3. Değerler $r_{10} = 0.0086562$, $r_{20} = 0.0084064$ ve $r_{40} = 0.0083509$'dur. Birleşimler, ilk ikisinden $0.0083231$ ve son ikisinden $0.0083324$'tür. $\frac{1}{120}$'nin değeri $0.0083333$'tür.
:::

::: solution exr:smby-lean
Mathlib'in teoremi $\frac1n \sum_{k < n} s_k$'nin limitini verir. Onu, sonsuza ıraksayan $n \mapsto n + 1$ dönüşümüyle birleştiririz.

```lean
import Mathlib.Analysis.Asymptotics.SpecificAsymptotics

open Filter Topology

theorem mean_tendsto (s : ℕ → ℝ) (l : ℝ) (h : Tendsto s atTop (𝓝 l)) :
    Tendsto (fun n : ℕ => 1 / ((n : ℝ) + 1) * ∑ k ∈ Finset.range (n + 1), s k)
      atTop (𝓝 l) := by
  have h1 := h.cesaro.comp (tendsto_add_atTop_nat 1)
  refine h1.congr fun n => ?_
  simp [one_div]
```
:::
