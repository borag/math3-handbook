---
title: Çözümler
source: content/D1-discrete-mathematics/16-asymptotics/solutions.md
source_hash: "5fd3b43a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:asy-cost
1. En iyi durumda bir karşılaştırma gerekir: $x = a_0$ olduğunda. $x$ listedeyse en kötü durum $n$ karşılaştırmadır: $x$ yalnızca son konumda bulunduğunda.
2. 40 sayısını 29 (konum 8), 50 (konum 12), 41 (konum 10) ve 37 (konum 9) ile karşılaştırır. Sonra $\mathit{lo} = \mathit{hi} = 10$ olur ve 4 turdan sonra “bulunamadı” döndürür.
3. Sağ parçanın uzunluğu $L - \lfloor L/2 \rfloor - 1 = \lceil L/2 \rceil - 1$ olur. Bu da en çok $\lfloor L/2 \rfloor$ olur, çünkü $\lceil L/2 \rceil \le \lfloor L/2 \rfloor + 1$.
:::

::: answer chk:asy-big-o
1. $n \ge 1$ için $2n^3 + 10 n^2 \le 2n^3 + 10 n^3 = 12 n^3$ olur, yani $C = 12$ ve $n_0 = 1$ işe yarar. $C = 5/2$ ile $10 n^2 \le \frac{1}{2} n^3$ olmalıdır ve bu $n \ge 20$ için doğrudur.
2. Evet: $2^{n+1} = 2 \cdot 2^n$ olduğundan $C = 2$ işe yarar. Hayır: $2^{2n} \le C \, 2^n$ olsaydı bütün büyük $n$ için $2^n \le C$ olurdu, bu da yanlıştır.
3. $n \ge n_0$ için $c \, |g(n)| \le |f(n)| \le C \, |g(n)|$ ise $n \ge n_0$ için $\frac{1}{C} |f(n)| \le |g(n)| \le \frac{1}{c} |f(n)|$ olur. Yani $g(n) = \Theta(f(n))$ olur. Karşıt yön, $f$ ile $g$'nin yerleri değiştirilerek aynı biçimde gösterilir.
:::

::: answer chk:asy-growth
1. $\log_2 n$, $\sqrt{n}$, $n^2$, $n^{100}$, $(1.01)^n$, $n!$. @prop:growth-hierarchy önermesinin 1. maddesi $c = 1.01$ ile $n^{100}$'ü $(1.01)^n$'den önce koyar; oysa 2'den yaklaşık $10^5$'e kadar bütün $n$ için $(1.01)^n$ daha küçüktür.
2. Bir saniye $10^9$ adımdır. Yani $n^2 \le 10^9$ koşulu $n \le 31\,622$ verir, $2^n \le 10^9$ koşulu ise $n \le 29$ verir.
3. $n = 1$ için: $0.693 \le 1 \le 1$. $n = 2$ için: $1.099 \le 1.5 \le 1.693$. $n = 3$ için: $1.386 \le 1.833 \le 2.099$.
:::

::: answer chk:asy-sorting
1. İnversiyonlar $(3, 1)$, $(3, 2)$ ve $(5, 4)$ çiftleridir, yani $I = 3$. Eklemeli sıralama $1 + 2 + 1 + 2 = 6$ karşılaştırma yapar; bu sayı $I = 3$ ile $I + n - 1 = 7$ arasındadır.
2. Sıralı listelerde, yani $a_0 \le a_1 \le \dots \le a_{n-1}$ olan listelerde; çünkü inversiyonu olmayan listeler bunlardır. Her geçiş bir karşılaştırma yapar, yani $n - 1$ karşılaştırma vardır.
3. Sonuç $1, 2, 3, 4, 9, 10, 12$ olur. Karşılaştırmalar $1 : 2$, $4 : 2$, $4 : 3$, $4 : 10$ ve $9 : 10$'dur, yani 5 karşılaştırma. Sonra ilk liste tükenir ve $10, 12$ karşılaştırma yapılmadan eklenir.
:::

::: answer chk:asy-master
1. $a = 4 = 2^2$: $\Theta(n^2 \log n)$. $a = 8 > 2^2$: $\Theta(n^{\log_2 8}) = \Theta(n^3)$. $a = 1 < 2^1$: $\Theta(n)$.
2. En derin düzeyler. Düzey $j$'nin işi olan $c \, n^d r^j$, $j$ ile birlikte büyür. Bu yüzden iç düzeyler arasında en çok işi $k - 1$ düzeyi yapar ve $a^k$ yaprak da aynı mertebede iş yapar.
3. $T(n) = 9 T(n/3) + c n^2$ için $a = 9 = 3^2 = b^d$ olur, yani çalışma süresi $\Theta(n^2 \log n)$'dir.
:::

::: answer chk:asy-dijkstra
1. $b$'nin bitirilmesi artık $D(c) = 1 + 4 = 5$ yapar. Algoritma $s$ (0), $b$ (1), $a$ (3), $c$ (5), $d$ (7), $t$ (10) köşelerini, öncekiyle aynı sırayla bitirir. $c$, $d$ ve $t$ köşelerinin uzaklıkları 3 azalır, $D(a) = 3$ ise değişmez.
2. Satır 4 yalnızca $v \notin F$ olan $uv$ ayrıtlarına bakar. @thm:dijkstra-correct gereğince değer zaten doğrudur, bu yüzden daha küçük bir değer olamaz.
3. $s$'den uzaklık sırasına göre, genişlik öncelikli aramada olduğu gibi düzey düzey. Bir düzey içindeki sıra, eşitlik durumunda algoritmanın nasıl seçim yaptığına bağlıdır.
:::

::: answer chk:asy-beyond
1. $6! = 720$ ve $2^9 = 512 < 720 \le 1024 = 2^{10}$, yani sınır 10'dur. Birleştirmeli sıralama en çok $6 \cdot 3 - 8 + 1 = 11$ karşılaştırma yapar, bu da sınırdan bir fazladır. Ford ve Johnson yöntemi 10 karşılaştırma ister.
2. Birleştirmeli sıralama ikinci ve üçüncü elemanı karşılaştırır, sonra ilk elemanı sıralı çiftle 1 ya da 2 karşılaştırmayla birleştirir. Ağacın yüksekliği 3'tür ve 6 yaprak 2 ve 3 derinliklerindedir.
3. P sınıfındadır: @prop:tree-forest-edges gereğince bir çizgenin ancak ve ancak $m > n - c$ ise bir döngüsü vardır ve genişlik öncelikli arama bileşen sayısı $c$'yi $O(n + m)$ adımda bulur. Bu yüzden NP sınıfındadır da. Sertifika bir döngüdür: köşelerinin farklı olduğunu ve ardışık köşelerin komşu olduğunu kontrol edin.
:::

## Alıştırmalar

::: solution exr:asy-order
Sıra şöyledir:
$$ (\log_2 n)^{10}, \quad 10^6 n, \quad n \log_2 n, \quad n^{3/2}, \quad \frac{n^2}{\log_2 n}, \quad 2^{n/2}, \quad 3^n, \quad n! . $$
Her fonksiyonun bir sonrakine oranı 0'a yakınsar. Önce, @prop:growth-hierarchy önermesinin 3. maddesi gereğince $(\log_2 n)^{10}/(10^6 n) \to 0$. Sonra $10^6 n / (n \log_2 n) = 10^6 / \log_2 n \to 0$. $n \log_2 n / n^{3/2}$ ve $n^{3/2} / (n^2 / \log_2 n)$ oranlarının ikisi de $\log_2 n / \sqrt{n}$'ye eşittir ve bu, @prop:growth-hierarchy sonrasındaki açıklamaya göre $\varepsilon = 1/2$ ile 0'a yakınsar. Sonra madde 1'den $c = \sqrt{2}$ ile $(n^2/\log_2 n) / 2^{n/2} \le n^2 / (\sqrt{2})^n \to 0$ olur. Sonra $2^{n/2} / 3^n = (\sqrt{2}/3)^n \le 2^{-n} \to 0$. Son olarak madde 2 gereğince $3^n / n! \to 0$. $10^6$ sabiti $10^6 n$'nin yerini değiştirmez (@thm:big-o-rules teoreminin kural 1'i), ama $n = 2^{10^6}$'ya kadar $10^6 n$, $n \log_2 n$'den büyüktür.
:::

::: solution exr:asy-constants
1. $n \ge 1$ için $|5n^3 - 2n^2 + 100| \le 5n^3 + 2n^3 + 100 n^3 = 107 n^3$ olur, yani $C = 107$ ve $n_0 = 1$.
2. $n \ge 20$ için $10 n \le n^2/2$ olur, yani $n^2 - 10 n \ge n^2/2$. $c = 1/2$ ve $n_0 = 20$ alın.
3. $4^j \le n < 4^{j+1}$ ve $j \ge 3$ olsun. O zaman $\log_2 n < 2j + 2$ ve $\sqrt{n} \ge 2^j$ olur. $j \ge 3$ için $2j + 2 \le 2^j$ olduğu $j$ üzerinde tümevarımla gösterilir: $j = 3$ için doğrudur ($8 \le 8$) ve $2j + 2 \le 2^j$ eşitsizliğinden $2(j+1) + 2 \le 2^j + 2 \le 2^{j+1}$ çıkar. Yani $n \ge 64$ için $\log_2 n \le \sqrt{n}$. Sonra $\sqrt{n} + \log_2 n \le 2 \sqrt{n}$ olur, yani $C = 2$ ve $n_0 = 64$.
4. $n \ge 1$ için $n^5 \le (n + 1)^5 \le (2n)^5 = 32 n^5$. $c = 1$, $C = 32$ ve $n_0 = 1$ alın.
5. $2^{n+10} = 1024 \cdot 2^n$ olduğundan $C = 1024$. $n \ge n_0$ için $4^n \le C \, 2^n$ olsaydı bu $n$'lerin hepsi için $2^n \le C$ olurdu, bu da yanlıştır.
:::

::: solution exr:asy-count-loops
(a) Sayım $\sum_{i=1}^{n} \sum_{j=1}^{i} j = \sum_{i=1}^{n} \frac{i(i+1)}{2} = \frac{n(n+1)(n+2)}{6}$ olur, yani @cor:asy-polynomial sonucuna göre $\Theta(n^3)$. Son eşitlik $n$ üzerinde tümevarımla çıkar.

(b) $t$ geçişten sonra $m = \lfloor n / 2^t \rfloor$ olur, çünkü yarıya bölüp aşağı yuvarlamayı iki kez yapmak, 4'e bölüp aşağı yuvarlamakla aynıdır. Döngü, $\lfloor n / 2^t \rfloor \le 1$ olan ilk $t$'de, yani $n < 2^{t+1}$ olduğunda durur. $n \ge 1$ için bu $t = \lfloor \log_2 n \rfloor$ demektir. Yani sayım $\lfloor \log_2 n \rfloor = \Theta(\log n)$ olur.

(c) Sabit bir $i$ için $t$ geçişten sonra $j = 2^t$ olur ve döngü $2^t \ge i$ olan ilk $t$'de durur. Yani iç sayım $\lceil \log_2 i \rceil$, toplam da $\sum_{i=1}^{n} \lceil \log_2 i \rceil$ olur. Her terim en çok $\log_2 n + 1$ olduğundan toplam en çok $n (\log_2 n + 1) = O(n \log n)$ olur. Alt sınır için $i \ge n/2$ olan terimleri tutun: bunlardan en az $n/2$ tane vardır ve her biri en az $\log_2 (n/2) = \log_2 n - 1$ kadardır. Yani toplam en az $\frac{n}{2} (\log_2 n - 1) \ge \frac{n}{4} \log_2 n$ olur ($n \ge 4$ için).
:::

::: solution exr:asy-dijkstra-run
Başlangıçta $D(s) = 0$. $s$ bitirilince $D(a) = 7$, $D(b) = 2$, $D(c) = 6$ olur ve hepsinde $P = s$. $b$ (2) bitirilince $D(a)$, $P(a) = b$ ile $2 + 3 = 5$'e düşer; $c$ için $2 + 4 = 6$ daha küçük olmadığından $D(c) = 6$ kalır. $a$ (5) bitirilince $P(d) = a$ ile $D(d) = 5 + 2 = 7$ olur. $c$ (6) bitirilince $6 + 5 = 11$ olduğundan $D(d) = 7$ kalır. En son $d$, 7 ile bitirilir.

| köşe | $s$ | $b$ | $a$ | $c$ | $d$ |
| --- | --- | --- | --- | --- | --- |
| $D$ | 0 | 2 | 5 | 6 | 7 |
| $P$ | | $s$ | $b$ | $s$ | $a$ |

En kısa yolların ağacının ayrıtları $sb$, $ba$, $sc$ ve $ad$'dir.
:::

::: solution exr:asy-big-o-rules
$n \ge n_1$ için $|f_1(n)| \le C_1 |g_1(n)|$ ve $n \ge n_2$ için $|f_2(n)| \le C_2 |g_2(n)|$ olsun. $N = \max(n_1, n_2)$ olsun.

1. $n \ge n_1$ için $|a f_1(n)| \le (|a| + 1) C_1 |g_1(n)|$. Sabit pozitif olmak zorunda olduğundan $|a|$ yerine $|a| + 1$ kullanırız.
2. Üçgen eşitsizliğine göre $n \ge N$ için $|f_1(n) + f_2(n)| \le C_1 |g_1(n)| + C_2 |g_2(n)| \le \max(C_1, C_2) (|g_1(n)| + |g_2(n)|)$. Ayrıca $|g_1(n)| \le |g_2(n)|$ ise sağ taraf en çok $2 \max(C_1, C_2) |g_2(n)|$ olur.
3. $n \ge N$ için $|f_1(n) f_2(n)| \le C_1 C_2 |g_1(n) g_2(n)|$.
4. $n \ge n_3$ için $|g_1(n)| \le C_3 |h(n)|$ olsun. O zaman $n \ge \max(n_1, n_3)$ için $|f_1(n)| \le C_1 C_3 |h(n)|$ olur.
5. Her $n \ge 1$ için $\bigl| \sum_{k=1}^{n} u(k) \bigr| \le \sum_{k=1}^{n} |u(k)| \le C \sum_{k=1}^{n} v(k)$ olur ve sağ taraf negatif değildir.
:::

::: solution exr:asy-binary-cost
1. $x < a_0$ ise her turda $a_{\mathit{mid}} > x$ olur, yani tur $\mathit{hi} = \mathit{mid}$ atamasını yapar ve yeni uzunluk sol parçanın uzunluğu $\lfloor L/2 \rfloor$ olur. Yani uzunluklar $n, \lfloor n/2 \rfloor, \lfloor n/4 \rfloor, \dots$ olur ve $t + 1$. tur ancak ve ancak $\lfloor n / 2^t \rfloor \ge 1$, yani $2^t \le n$ ise yapılır. Bunlar $t = 0, 1, \dots, \lfloor \log_2 n \rfloor$ için olan turlardır, yani $\lfloor \log_2 n \rfloor + 1$ tur vardır. @prop:asy-binary-search ile $R(n) = \lfloor \log_2 n \rfloor + 1$ olur.
2. $j \ge 1$ için $L = 2^j - 1$ ise $h = \lfloor L/2 \rfloor = 2^{j-1} - 1$ olur ve sağ parçanın uzunluğu $L - h - 1 = 2^{j-1} - 1$ olur. Listede olmayan bir sayı için yapılan arama hiçbir zaman erken dönmez. Yani uzunluklar $2^k - 1, 2^{k-1} - 1, \dots, 1, 0$ olur ve arama tam olarak $k$ tur sürer.
3. Uzunluklar $16, 7, 3, 1, 0$ olur, yani 4 tur; bu, $x < a_0$ durumundan bir eksiktir. Çift bir $L$ uzunluğunda sağ parçanın uzunluğu $L/2 - 1$ olur, yani sol parçadan bir eksik olur, çünkü orta eleman merkezin sağında seçilir.
:::

::: solution exr:asy-insertion-invariant
İlk testten önce $j = i$, birinci parça $a_0, \dots, a_{i-1} = b_0, \dots, b_{i-1}$ ve ikinci parça boştur. Değişmezin doğru olduğunu ve testin başarılı olduğunu varsayın; yani $j > 0$ ve $a_{j-1} = b_{j-1} > x$. Satır 4, $b_{j-1}$'i $j$ konumuna yazar ve $j$'yi 1 azaltır. Yeni değer $j' = j - 1$ ile $0, \dots, j' - 1$ konumları değişmez ve $b_0, \dots, b_{j'-1}$ değerlerini taşır. $j' + 1, \dots, i$ konumları $b_{j'}, b_{j'+1}, \dots, b_{i-1}$ değerlerini taşır ve teste göre $b_{j'} > x$ olur, yani değişmez yine doğrudur.

Döngü durur, çünkü $j$ her geçişte 1 azalır ve test $j = 0$ için başarısız olur. Döngü durduğunda $j = 0$ ya da $a_{j-1} = b_{j-1} \le x$ olur. İkinci durumda, $b$'ler sıralı olduğundan $b_0 \le \dots \le b_{j-1}$ değerlerinin hepsi en çok $x$'tir. Satır 5, $x$'i $j$ konumuna koyar, böylece $a_0, \dots, a_i$ listesi $b_0, \dots, b_{j-1}, x, b_j, \dots, b_{i-1}$ olur. Bu liste sıralıdır, çünkü $b_{j-1} \le x < b_j$; ayrıca eski elemanları ve $x$'i içerir.
:::

::: solution exr:asy-merge-proof
Döngünün değişmezi şudur: çıktı $x_0, \dots, x_{i-1}$ ve $y_0, \dots, y_{j-1}$ elemanlarından oluşur, sıralıdır ve son elemanı en çok $x_i$ (eğer $i < p$ ise) ve en çok $y_j$ (eğer $j < q$ ise) kadardır. Değişmez başlangıçta, boş çıktıyla doğrudur. $x_i \le y_j$ olsun, yani algoritma $x_i$'yi ekler. Çıktı sıralı kalır, çünkü son elemanı en çok $x_i$ idi. Yeni son eleman $x_i$, $x$ sıralı olduğundan en çok $x_{i+1}$ ve en çok $y_j$ olur. $x_i > y_j$ durumu, rollerin değiştirilmesiyle aynıdır. Döngü durduğunda bir liste tükenmiştir; öbür listenin kalanı sıralıdır ve son çıktı elemanından küçük olmayan bir elemanla başlar. Yani son çıktı sıralıdır ve $p + q$ elemanın hepsini içerir.

Her karşılaştırma bir eleman ekler ve son eleman her zaman karşılaştırma yapılmadan eklenir. Yani en çok $p + q - 1$ karşılaştırma vardır.
:::

::: solution exr:asy-merge-count
1. Döngünün her turu bir karşılaştırma yapar ve bir eleman ekler. Döngü yalnızca bir liste tükendiğinde durur, yani o listenin bütün elemanları döngü turlarında eklenmiştir ve en az $\min(p, q)$ tur vardır. $p \le q$ ise ve $x$'in her elemanı $y$'nin her elemanından küçükse döngü $x_0, \dots, x_{p-1}$ elemanlarını $p$ karşılaştırmayla alır ve durur.
2. $n = 2^k$ için ağacın $j$ düzeyi, alttan sayılarak $j = 1, \dots, k$, uzunluğu $2^{j-1}$ olan listelerin $n/2^j$ çiftini birleştirir. Her birleştirme en az $2^{j-1}$ karşılaştırma yapar, yani düzey en az $n/2$ karşılaştırma yapar. $k = \log_2 n$ düzey vardır, yani en az $\frac{n}{2} \log_2 n$ karşılaştırma. @prop:asy-merge-cost ile sayı her girdi için $\Theta(n \log n)$ olur.
3. $1, 3, 2, 4$ üzerinde yarılar birer karşılaştırma ister, $1, 3$ ile $2, 4$'ü birleştirmek 3 ister: toplam 5. $1, 2, 3, 4$ üzerinde $1, 2$ ile $3, 4$'ü birleştirmek yalnızca 2 ister: toplam 4.
:::

::: solution exr:asy-harmonic
1. $H_{2n} - H_n = \frac{1}{n+1} + \dots + \frac{1}{2n}$ toplamında $n$ terim vardır ve her biri $\frac{1}{2n}$ ile $\frac{1}{n}$ arasındadır. Yani toplam $\frac12$ ile 1 arasındadır.
2. $n \ge 22\,026$ ise $n + 1 > e^{10}$ ve $H_n \ge \ln(n + 1) > 10$ olur. $n \le 8103$ ise $n < e^9$ ve $H_n \le 1 + \ln n < 10$ olur.
3. Sabit bir $k$ için iç döngü $k$'nin $n$'ye kadar olan $k, 2k, \dots$ katlarını dolaşır ve bunlardan $\lfloor n/k \rfloor$ tane vardır. $n/k - 1 < \lfloor n/k \rfloor \le n/k$ olduğundan sayım $n H_n - n$ ile $n H_n$ arasındadır. @prop:harmonic-log ile $n \ln(n+1) - n \le \text{sayım} \le n + n \ln n$ olur, yani sayım $\Theta(n \log n)$'dir. (Alt sınır $n \ln(n+1) - n \ge \frac{1}{2} n \ln n$, $n \ge e^2$ için, yani $n \ge 8$ için geçerlidir.)
:::

::: solution exr:asy-master-apply
1. $a = 3 = 3^1$: $\Theta(n \log n)$.
2. $a = 2 > 4^0 = 1$: $\Theta(n^{\log_4 2}) = \Theta(\sqrt{n})$.
3. $b^d = 4^{1/2} = 2 = a$: $\Theta(\sqrt{n} \log n)$. İspat yalnızca $b^{dk} = (b^k)^d$ eşitliğini ve $r = a/b^d$ ile geometrik toplamı kullanır; bunlar gerçek bir $d \ge 0$ için de geçerlidir.
4. $a = 16 > 4^1$: $\Theta(n^{\log_4 16}) = \Theta(n^2)$.
5. $a = 2 < 2^3$: $\Theta(n^3)$.
6. Teorem uygulanmaz: girdi bir $b$ çarpanıyla değil, 1 azalarak küçülür. Açınca $T(n) = T(1) + 2 + 3 + \dots + n = T(1) + \frac{n(n+1)}{2} - 1 = \Theta(n^2)$ bulunur.
:::

::: solution exr:asy-dijkstra-negative
1. Yeni ağırlıklar $w(sa) = 4$, $w(sb) = 5$ ve $w(ab) = 0$ olur. En kısa yollar, uzunluğu 4 olan $s, a$ ve uzunluğu 4 olan $s, a, b$ yollarıdır. Eski çizgedeki yollar arasında, uzunluğu 1 olan $s, b, a$ yolu, uzunluğu 2 olan $s, a$ yolundan daha kısadır. Yani $a$'ya giden en kısa yol değişir.
2. $w(st) = 3$, $w(sx) = 1$ ve $w(xt) = 1$ olsun. $s$'den $t$'ye en kısa yol, uzunluğu 2 olan $s, x, t$ yoludur. Her ağırlığa 2 ekleyin: şimdi $s, t$ yolunun uzunluğu 5, $s, x, t$ yolunun uzunluğu 6 olur. Bir sabit eklemek, az ayrıtlı yolları kayırır.
3. $u$ bitirildiğinde, satır 3 gereğince bitirilmemiş bütün $v$ köşeleri için $D(u) \le D(v)$ olur. Satır 5, $D(u) + w(uv) \ge D(u)$ olan yeni değerleri atar. Yani turdan sonra bitirilmemiş bütün köşelerin $D$ değeri hâlâ $D(u)$'dan küçük değildir ve bir sonra bitirilen köşenin değeri en az $D(u)$ kadardır. Tümevarımla, bitirilen değerler hiçbir zaman azalmaz ve @thm:dijkstra-correct gereğince bunlar uzaklıklardır.
:::

::: solution exr:asy-growth-proof
1. $c = 1 + h$ yazın, $h > 0$. Binom teoremine göre (@prop:bin-expansion) $(1 + h)^n$ açılımının bütün terimleri negatif değildir, yani $n \ge k + 1$ için $c^n \ge \binom{n}{k+1} h^{k+1}$ olur. $n \ge 2k + 2$ için $\binom{n}{k+1} = \frac{n (n-1) \cdots (n-k)}{(k+1)!}$ ifadesinin $n, n - 1, \dots, n - k$ çarpanlarının her biri en az $n/2$ kadardır. Böylece
$$ \frac{n^k}{c^n} \le \frac{n^k \, (k+1)! \, 2^{k+1}}{n^{k+1} \, h^{k+1}} = \frac{D}{n} , \qquad D = \frac{(k+1)! \, 2^{k+1}}{h^{k+1}} . $$
$\delta > 0$ verilsin; $n > D/\delta$ için $D/n < \delta$ olur. Yani $n^k / c^n \to 0$.
2. $m$, $m \ge 2c$ olan bir tam sayı olsun. $n > m$ için şu doğrudur:
$$ \frac{c^n}{n!} = \frac{c^m}{m!} \cdot \frac{c}{m+1} \cdot \frac{c}{m+2} \cdots \frac{c}{n} \le \frac{c^m}{m!} \Bigl(\frac{1}{2}\Bigr)^{n-m} , $$
ve sağ taraf 0'a yakınsar. Sonra, ilkinden sonraki her çarpan en çok 1 olduğundan $\frac{n!}{n^n} = \frac{1}{n} \cdot \frac{2}{n} \cdots \frac{n}{n} \le \frac{1}{n}$.
3. $m = \lfloor \log_2 n \rfloor$ olsun; böylece $2^m \le n$ ve $\log_2 n < m + 1$. O zaman $(\log_2 n)^k / n < (m+1)^k / 2^m$ olur. $c = 2$ ile madde 1 gereğince ve $m \ge 1$ için $(m+1)^k \le 2^k m^k$ olduğundan, sağ taraf $m$ büyüdükçe 0'a yakınsar ve $m$ da $n$ ile birlikte büyür.

Liste için: $\log_2 n / n \to 0$, $k = 1$ ile madde 3'tür. Sonra $n / (n \log_2 n) = 1/\log_2 n \to 0$, çünkü $n > 2^{1/\delta}$ için $\log_2 n > 1/\delta$. Sonra yine madde 3'ten $n \log_2 n / n^2 = \log_2 n / n \to 0$ ve $n^2 / n^3 = 1/n \to 0$. $c = 2$ ile madde 1, $n^3$'ü $2^n$'den önce koyar. $(2/3)^n \le n / (3/2)^n$ olduğundan $c = 3/2$ ile madde 1, $2^n$'yi $3^n$'den önce koyar. $c = 3$ ile madde 2, $3^n$'yi $n!$'den önce koyar ve $n!/n^n \to 0$ listeyi bitirir.
:::

::: solution exr:asy-master-all-n
$g$ sonucun fonksiyonu olsun: $n^d$, ya da $n^d \log_b n$, ya da $a^{\log_b n}$. Bunların her biri azalmayandır ve $n$'yi $b$ ile çarpmak $g(n)$'yi en çok bir $M$ sabitiyle çarpar: $b^d$ ile, $n \ge b$ için en çok $2 b^d$ ile ya da $a$ ile. $k \ge 1$ olmak üzere $b^k \le n < b^{k+1}$ olsun. Teorem, bütün $j \ge 1$ için $c_1 g(b^j) \le T(b^j) \le C_1 g(b^j)$ olacak biçimde $c_1$ ve $C_1$ verir. O zaman şu doğrudur:
$$ T(n) \le T(b^{k+1}) \le C_1 \, g(b^{k+1}) \le C_1 M \, g(b^k) \le C_1 M \, g(n) , $$
ve aynı biçimde $T(n) \ge T(b^k) \ge c_1 g(b^k) \ge (c_1/M) \, g(b^{k+1}) \ge (c_1/M) \, g(n)$.
:::

::: solution exr:asy-dijkstra-invariant
Şimdi (I3) değişmezinin turdan sonra da doğru olduğunu gösterelim. $v \notin F \cup \{u\}$ olsun ve $W$, $s$'den $v$'ye giden en kısa $(F \cup \{u\})$-yürüyüşü olsun. $W$, $u$'dan geçmiyorsa bir $F$-yürüyüşüdür ve uzunluğu en az eski $D(v)$ kadardır. $W$ üzerinde $v$'den önceki köşe $u$ ise uzunluğu en az $d_w(s, u) + w(uv) = D(u) + w(uv)$ kadardır. $W$ daha önce $u$'dan geçiyorsa $v$'den önceki $x$ köşesi $F$ içindedir. $W$'nin $x$'e kadar olan kısmını, $s$'den $x$'e giden en kısa bir yolla değiştirin. $x$ bitirildiğinde uygulanan (I1) ve (I2) gereğince böyle bir yol, $x$'ten önce bitirilmiş köşelerin içinde $P$ boyunca uzanır. Yeni yürüyüş daha uzun değildir ve $u$'dan geçmez, yani uzunluğu yine en az eski $D(v)$ kadardır. Böylece $v$'ye giden bir $(F \cup \{u\})$-yürüyüşünün en küçük uzunluğu, eski $D(v)$ ile $D(u) + w(uv)$ değerlerinin en küçüğüdür ve satır 4 ile 5'ten sonra yeni $D(v)$ budur. Satır 5 ayrıca (I1) değişmezini korur.

Döngü her köşe için en çok bir kez çalışır, yani durur. O zaman (I2) gereğince $v \in F$ için $D(v) = d_w(s, v)$ olur. $v \notin F$ olsun. O zaman satır 2'nin koşulu gereğince $D(v) = \infty$ olur. $s$'den $v$'ye giden bir yürüyüş olsaydı, (I3) gereğince $F$ dışındaki ilk köşesi $y$ için $D(y) < \infty$ olurdu ve döngü durmazdı. Yani $d_w(s, v) = \infty = D(v)$. Son olarak, (I1) gereğince $D(P(v)), D(P(P(v))), \dots$ değerleri azalır ya da ağırlığı 0 olan ayrıtlar boyunca aynı kalır ve her $P$ adımı daha önce bitirilmiş bir köşeye gider. Yani $P$ boyunca geri yürüyüş, bir köşeyi tekrarlamadan $s$'ye ulaşır. Uzunluğu $D(v) = d_w(s, v)$ olduğundan bu bir en kısa yoldur.
:::

::: solution exr:asy-timing
Sayılar bilgisayara bağlıdır. Sunucumuz @fig:timing-plot içindeki süreleri verdi.

1. Uydurulan üsler 2 ve 1'e yakın olmalıdır. Kısa çalıştırmalar en çok bozulur, bu yüzden eğimleri $n$'nin en büyük değerleri belirler.
2. $n = 128\,000$ için 3.89 saniyeden hareketle $n^2$ büyümesi $3.89 \cdot (10^6 / 128\,000)^2 \approx 237$ saniye, yani yaklaşık 4 dakika öngörür. Biz 414 saniye ölçtük. Bir milyon sayı 8 megabayt tutar; bu, işlemcinin hızlı önbelleğinden çoktur, bu yüzden her adım daha yavaş bellekten okur; başka programlar da makineyi kullanır. Adım sayısı doğrudur ama adım başına süre sabit değildir.
3. Sıralı bir listede eklemeli sıralama $n - 1$ karşılaştırma yapar ve hiç kaydırma yapmaz, yani birleştirmeli sıralamadan hızlıdır. Azalan sıradaki bir listede $\binom{n}{2}$ karşılaştırma yapar; bu, rastgele bir listedeki $n^2/4$'ün yaklaşık iki katıdır ve yaklaşık iki kat uzun sürer. Birleştirmeli sıralama pek değişmez: iki listede de her birleştirme $\min(p, q)$ karşılaştırmadan sonra durur; bu, rastgele bir listedeki sayısının yaklaşık yarısıdır.
:::

::: solution exr:asy-lean
İki kütüphane olgusu iki kısmı verir:

```lean
example (l : List ℕ) :
    (l.mergeSort fun x y => decide (x ≤ y)).SortedLE ∧
    (l.mergeSort fun x y => decide (x ≤ y)).Perm l :=
  ⟨List.sortedLE_mergeSort, List.mergeSort_perm l _⟩
```

Değerlendirme `[1, 2, 3, 4, 5, 6]` verir. `List.sortedLE_mergeSort` sonucun sıralı olduğunu, `List.mergeSort_perm` ise sonucun `l` listesinin bir permütasyonu olduğunu, yani her elemanı `l` içindeki kadar sık içerdiğini söyler. İkisi birlikte, doğal sayı listeleri için @thm:merge-sort-correct teoremidir.
:::

::: hint exr:asy-master-general
$T_1$ ve $T_2$ aynı $T(1)$ başlangıç değerine ve sırasıyla $c_1 n^d$ ile $c_2 n^d$ içeren indirgeme bağıntılarına sahip olsun. $a \ge 1$ olduğunu kullanarak $k$ üzerinden tümevarımla $T_1(b^k) \le T(b^k) \le T_2(b^k)$ olduğunu gösterin. Sonra @thm:master-theorem teoremini $T_1$ ve $T_2$'ye uygulayın; ispat, @exr:asy-master-apply alıştırmasında olduğu gibi gerçek bir $d \ge 0$ için de işe yarar. İkisi de aynı büyüme mertebesini verir; demek ki $T$'nin büyüme mertebesi de budur.
:::

::: hint exr:asy-sorting-average
1. Tek bir köşe için $N = 1$ ve $S = 0$ olur. Kökün bir çocuğu varsa çocuğun alt ağacının yaprakları aynıdır, her biri bir düzey yukarıdadır ve köşe sayısı daha azdır. Aksi hâlde $S = S_1 + S_2 + N \ge N_1 \log_2 N_1 + N_2 \log_2 N_2 + N \ge N \log_2 (N/2) + N = N \log_2 N$.
2. Farklı girdi sıraları farklı yapraklara ulaşır. Hiçbir girdinin ulaşmadığı yaprakları silin ve bir çocuğu olan her köşeyi çocuğuyla değiştirin; bu, geriye kalan $n!$ yaprağın derinliklerini artırmaz. Ortalama karşılaştırma sayısı $S / n! \ge \log_2 n!$ olur.
3. İki sıra 2 karşılaştırma, dört sıra 3 karşılaştırma ister, yani ortalama $16/6 = 8/3 \approx 2.67$ olur.
:::

::: hint exr:asy-akra-bazzi
1. $a \, b^{-p} = 1$ koşulu $p = \log_b a$ verir. $u^{d - p - 1}$ fonksiyonunun 1'den $n$'ye integrali, $d < p$ ise sınırlıdır, $d = p$ ise $\ln n$'dir ve $d > p$ ise $\Theta(n^{d-p})$'dir.
2. $\frac13 + \frac23 = 1$ olduğundan $p = 1$ olur ve $\int_1^n u / u^2 \, du = \ln n$. Yani $T(n) = \Theta(n (1 + \ln n)) = \Theta(n \log n)$.
3. $T(1), \dots, T(7)$ değerleri $1, 1, 5, 10, 16, 17, 24$'tür ve $2 \le n \le 7$ için $C = 3$ işe yarar. $n \ge 8$ için $m = \lfloor n/3 \rfloor$ olsun. $\log_2 m$ ve $\log_2(n - m)$ değerlerinin ikisi de en çok $\log_2 n - \log_2 \frac43$ olur, yani $T(n) \le C n \log_2 n - C n \log_2 \frac43 + n$ olur. $C \log_2 \frac43 \ge 1$, yani $C \ge 2.41$ olduğunda bu sayı en çok $C n \log_2 n$.
4. Bir düzeydeki büyüklüklerin toplamı en çok $n$'dir. En kısa dal yaklaşık $\log_3 n$ düzeyden sonra, en uzun dal yaklaşık $\log_{3/2} n$ düzeyden sonra biter. Yani toplam, yaklaşık $n \log_3 n$ ile $n \log_{3/2} n$ arasındadır.
:::
