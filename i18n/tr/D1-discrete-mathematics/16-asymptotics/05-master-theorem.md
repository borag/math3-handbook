---
title: Böl ve yönet
source: content/D1-discrete-mathematics/16-asymptotics/05-master-theorem.md
source_hash: "e9036d51"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkili arama ve birleştirmeli sıralama, böl ve yönet denen aynı planı izler. Girdiyi aynı büyüklükte parçalara bölün, her parçayı aynı yöntemle çözün ve cevapları birleştirin. Büyüklüğü $n$ olan bir girdi, büyüklüğü $n/b$ olan girdiler üzerinde $a$ çağrı yapıyorsa ve bölme ile birleştirme $f(n)$ adım sürüyorsa, çalışma süresi şu bağıntıyı sağlar:
$$ T(n) = a \, T(n/b) + f(n) . $$ {#eq:asy-divide-conquer}
İkili aramada $a = 1$, $b = 2$ ve $f(n) = 1$ olur: bir karşılaştırma yapılır, sonra yarıya geçilir. Birleştirmeli sıralamada $a = 2$, $b = 2$ ve $f(n) = n$ olur. Bu kısım, Bölüm 6'nın önceden haber verdiği gibi, bu tür indirgeme bağıntılarını çözer.

## Üçüncü bir örnek

Her biri $n$ basamaklı iki sayı, okul yöntemiyle yaklaşık $n^2$ basamak çarpımıyla çarpılabilir. 1960'ta A. Karatsuba daha hızlı bir yol buldu [@karatsuba1962]. $n$ çift olsun ve $B = 10^{n/2}$ alın. Sayıları $x = x_1 B + x_0$ ve $y = y_1 B + y_0$ olarak yazın. Burada $x_0, x_1, y_0, y_1$ sayılarının her biri $n/2$ basamaklıdır. O zaman şu eşitlik doğrudur:
$$ x y = x_1 y_1 B^2 + (x_1 y_0 + x_0 y_1) B + x_0 y_0 , $$
ortadaki katsayı da şudur:
$$ x_1 y_0 + x_0 y_1 = (x_1 + x_0)(y_1 + y_0) - x_1 y_1 - x_0 y_0 . $$
Yani yaklaşık $n/2$ basamaklı sayıların üç çarpımı yeter: $x_1 y_1$, $x_0 y_0$ ve $(x_1 + x_0)(y_1 + y_0)$. Toplamalar ve $B$'nin kuvvetleri kadar kaydırmalar $c n$ adım sürer. Üç çarpımın her biri aynı yöntemle hesaplanırsa çalışma süresi $T(n) = 3 T(n/2) + c n$ bağıntısını sağlar. Bu, $n^2$'den daha iyi midir?

## Ana teorem

@eq:asy-divide-conquer bağıntısını, $f(n)$ bir sabit ile $n$'nin bir kuvvetinin çarpımı olduğunda çözeriz; önce bölmenin her zaman tam sayı verdiği $n = b^k$ büyüklükleri için. @fig:master-cases fikri gösteriyor. İndirgeme bağıntısını bir çağrı ağacına açın: kök $f(n)$ adım yapar, $a$ çocuğunun her biri $f(n/b)$ adım yapar, $a^2$ torunun her biri $f(n/b^2)$ adım yapar ve bu böyle sürer. Cevap, düzey başına işin kökten yapraklara doğru azalmasına, aynı kalmasına ya da artmasına bağlıdır.

::: figure fig:master-cases {fig=d1-master-cases width=1.0}
Ana teoremin üç durumu, çağrı ağaçları olarak. Her düzeyin sağındaki çubuk o düzeyin işini gösterir. (a) Düzeyler $1/2$ çarpanıyla küçülür ve kök baskındır. (b) Bütün düzeyler aynı $n$ işini yapar. (c) Düzeyler 2 çarpanıyla büyür ve yapraklar baskındır.
:::

::: theorem thm:master-theorem (Ana teorem, yalın biçim)
$a \ge 1$, $b \ge 2$ ve $d \ge 0$ tam sayı, $c > 0$ ve $c_0 \ge 0$ gerçek sayı olsun. $T(1) = c_0$ olsun ve şu bağıntı sağlansın:
$$ T(n) = a \, T(n/b) + c \, n^d \qquad \text{şu değerler için: } n = b, b^2, b^3, \dots $$
O zaman $n$, $b$'nin kuvvetlerini dolaşırken şu doğrudur:
$$ T(n) = \begin{cases} \Theta(n^d) & \text{eğer } a < b^d , \\ \Theta(n^d \log n) & \text{eğer } a = b^d , \\ \Theta(n^{\log_b a}) & \text{eğer } a > b^d . \end{cases} $$
Burada $n^{\log_b a}$, $n = b^k$ için $a^k$ demektir.
:::

::: proof
$k \ge 1$ olmak üzere $n = b^k$ olsun. İndirgeme bağıntısını $k$ kez uygulayın:
$$ T(b^k) = c \, b^{dk} + a \, T(b^{k-1}) = c \, b^{dk} + a c \, b^{d(k-1)} + a^2 \, T(b^{k-2}) = \dots = a^k c_0 + c \sum_{j=0}^{k-1} a^j \, b^{d(k-j)} . $$
$j$ indisli terim, ağacın $j$. düzeyinin işidir: büyüklüğü $b^{k-j}$ olan girdiler üzerinde $a^j$ çağrı. Bir düzeyden sonrakine geçiş çarpanı $r = a / b^d$ olsun. O zaman $a^j b^{d(k-j)} = b^{dk} r^j = n^d r^j$ olur ve şu elde edilir:
$$ T(n) = a^k c_0 + c \, n^d \sum_{j=0}^{k-1} r^j . $$ {#eq:asy-master-sum}
Toplam, bir geometrik toplamdır.

$r < 1$ ise toplam, ilk terimi olan 1 ile $1/(1 - r)$ arasında kalır. Ayrıca $a^k = r^k b^{dk} \le n^d$ olur. Böylece $c \, n^d \le T(n) \le (c_0 + c/(1 - r)) \, n^d$ ve $T(n) = \Theta(n^d)$ elde edilir.

$r = 1$ ise $a^k = b^{dk} = n^d$ olur ve toplamın $k$ teriminin her biri 1'dir. Böylece $k = \log_b n$ ile $T(n) = n^d (c_0 + c k)$ olur. $n \ge b$ için $k \ge 1$ olduğundan $c \, n^d \log_b n \le T(n) \le (c_0 + c) \, n^d \log_b n$ ve $T(n) = \Theta(n^d \log n)$ elde edilir.

$r > 1$ ise toplam $(r^k - 1)/(r - 1) \le r^k/(r - 1)$ olur ve $n^d r^k = b^{dk} r^k = a^k$ olur. Böylece $T(n) \le (c_0 + c/(r - 1)) \, a^k$ elde edilir. Alt sınır için toplamın $j = k - 1$ indisli son terimini tutun: $T(n) \ge c \, n^d r^{k-1} = (c/r) \, a^k$. Böylece $T(n) = \Theta(a^k)$ olur.
:::

::: lean thm:master-theorem
:::

İspat, teoremin söylediğinden çoksını gösterir. Birinci durumda kökteki iş olan $c n^d$ büyümeyi zaten verir. Üçüncü durumda ağacın $a^k$ yaprağı büyümeyi verir ve $\log_b n = k$ olduğundan $a^k = n^{\log_b a}$ olur. Ortadaki durumda bütün $k + 1$ düzey aynı işi yapar ve logaritma düzeyleri sayar.

::: example ex:asy-master-examples (Dört indirgeme bağıntısı)
- İkili arama: $a = 1$, $b = 2$, $d = 0$. Burada $a = b^d = 1$ olduğundan $T(n) = \Theta(\log n)$.
- Birleştirmeli sıralama: $a = 2$, $b = 2$, $d = 1$. Burada $a = b^d$ olduğundan, Kısım 4'ün bulduğu gibi $T(n) = \Theta(n \log n)$.
- Karatsuba: $a = 3$, $b = 2$, $d = 1$. Burada $a > b^d$ olduğundan $T(n) = \Theta(n^{\log_2 3})$ ve $\log_2 3 \approx 1.585$. Bu, büyük $n$ için $n^2$'den çok daha küçüktür.
- Strassen yöntemi, iki $n \times n$ matrisi 8 yerine, büyüklüğü $n/2$ olan matrislerin 7 çarpımıyla çarpar [@strassen1969]. Böylece $T(n) = 7 T(n/2) + c n^2$ olur ve $a = 7 > 4 = b^d$ olduğundan $T(n) = \Theta(n^{\log_2 7})$ elde edilir. Burada $\log_2 7 \approx 2.807$ ve bu, olağan yöntemin $n^3$ değerinden küçüktür.
:::

## Bütün büyüklükler

Teorem yalnızca $b$'nin kuvvetlerinden söz eder. Gerçek girdiler her büyüklükte olur ve indirgeme bağıntıları o zaman $\lfloor n/b \rfloor$ ve $\lceil n/b \rceil$ içerir. $T$ azalmayan olduğunda $b$'nin kuvvetleri yeter.

::: corollary cor:asy-master-all-n (Bütün büyüklükler için ana teorem)
$T(n)$ bütün $n \ge 1$ için tanımlı ve azalmayan olsun ve $b$'nin kuvvetleri için @thm:master-theorem teoreminin varsayımlarını sağlasın. O zaman teoremin sonucu bütün $n \ge b$ için geçerlidir. Burada $n^{\log_b a}$, $a^{\log_b n}$ demektir.
:::

::: proof
İspatı @exr:asy-master-all-n alıştırmasına bırakıyoruz.
:::

Uygulamada $T$'nin azalmayan olduğunu çoğu zaman doğrudan algoritmadan kontrol edersiniz. Örneğin ikili arama için daha büyük bir girdi, en kötü durumda hiçbir zaman daha az adım gerektirmez, çünkü daha uzun bir listenin aralığı hiçbir zaman daha kısa olmaz. Birleştirmeli sıralama için Kısım 4, bu sonucu kullanmadan bütün $n$ için bir sınır verdi.

::: pitfall pit:asy-master-not-all (Her indirgeme bağıntısı uymaz)
Teorem $f(n) = c n^d$ ister. $T(n) = 2 T(n/2) + n \log_2 n$ için $j$. düzeydeki iş $n (\log_2 n - j)$ olur; bu iş ne düzeyden düzeye sabit bir oranla değişir ne de sabittir. Düzeyleri toplamak $\Theta(n \log^2 n)$ verir; yalın biçim bu durumu kapsamaz. $T(n) = T(n/3) + T(2n/3) + n$ gibi, farklı büyüklükte parçaları olan indirgeme bağıntıları için Akra ve Bazzi teoremi gerekir (@exr:asy-akra-bazzi).
:::

::: check chk:asy-master
1. $T(n) = 4 T(n/2) + n^2$, $T(n) = 8 T(n/2) + n^2$ ve $T(n) = T(n/2) + n$ bağıntılarını ana teoremle çözün.
2. İspatta $r > 1$ iken ağacın hangi düzeyi en çok işi yapar?
3. Bir yöntem bir problemi, büyüklüğü üçte bir olan 9 parçaya böler ve parçaları $c n^2$ adımda birleştirir. Çalışma süresi nedir?
:::
