---
title: En kötü durum, ortalama durum ve analiz araçları
source: content/D12-algorithms/01-ram-amortized/03-amz-analysis.md
source_hash: "7cff8178"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir listedeki 10 farklı sayı arasında $x$'i, onu sırayla her sayıyla karşılaştırarak arayın. $x$ ilk sayıysa bir karşılaştırma onu bulur. Son sayıysa ya da listede yoksa on karşılaştırma gerekir. $x$ listede rastgele bir yerdeyse her yerin olasılığı $1/10$'dur ve karşılaştırmaların ortalama sayısı $(1 + 2 + \dots + 10)/10 = 5.5$ olur. Bir algoritmanın birkaç maliyeti vardır ve bu kısım onları adlandırır. Sonra bu maliyetleri hesaplayan araçları verir: integrallerle sınırlanan toplamlar, $n!$'in büyüklüğü ve tahminle çözülen indirgeme bağıntıları.

## En kötü durum ve ortalama durum

::: definition def:amz-worst-case (En kötü durum maliyeti)
$c(I)$, bir algoritmanın $I$ girdisi üzerindeki adım sayısı olsun. Algoritmanın **en kötü durum maliyeti** (worst-case cost) şu fonksiyondur:
$$ T(n) = \max \{\, c(I) : I \text{ girdisinin büyüklüğü } n \,\} . $$
:::

::: lean def:amz-worst-case
:::

Bu, D1'deki çalışma süresidir. Bir güvencedir: büyüklüğü $n$ olan hiçbir girdinin maliyeti $T(n)$'den fazla değildir. Bu kitap başka söz eklemeden “maliyet” dediğinde en kötü durum maliyetini kasteder.

::: definition def:amz-average-case (Ortalama durum maliyeti)
Her $n$ için büyüklüğü $n$ olan girdiler üzerinde bir olasılık dağılımı sabitleyin ve $I_n$ bu dağılıma sahip rastgele bir girdi olsun. Algoritmanın **ortalama durum maliyeti** (average-case cost) şu beklenen değerdir:
$$ A(n) = \mathbb{E}[c(I_n)] = \sum_{I} \Pr[I_n = I] \, c(I) . $$
:::

::: lean def:amz-average-case
:::

Bir ortalama en büyük değerden fazla olamayacağı için ortalama durum maliyeti en kötü durum maliyetinden fazla değildir. Maliyet dağılıma bağlıdır ve dağılım algoritmanın kullanımına uymalıdır.

::: example ex:amz-search-average (Doğrusal aramada ortalama durum)
$x$, listedeki $n$ sayıdan biri olsun ve $\{1, \dots, n\}$ üzerinde düzgün dağılmış bir $K$ yerinde bulunsun. Doğrusal arama $K$ karşılaştırma yapar, bu yüzden ortalama durum maliyeti $\mathbb{E}[K] = (1 + 2 + \dots + n)/n = (n+1)/2$'dir. En kötü durum maliyeti $n$'dir. İkisi de $\Theta(n)$'dir. $x$, $1/2$ olasılıkla 1. yerdeyse ve değilse öbür yerlerde düzgün dağılıyorsa ortalama $1/2 + (n+2)/4$ olur. Bu daha küçüktür ama yine $\Theta(n)$'dir.
:::

## Küçük o ve küçük omega

D1, $f(n)/g(n) \to 0$ olduğunda $g$'nin $f$'den daha hızlı büyüdüğünü söylemişti. Bunu $f(n) = o(g(n))$ diye yazarız. $g(n) = o(f(n))$ olduğunda da $f(n) = \omega(g(n))$ yazarız. Böylece @prop:growth-hierarchy gereğince $n = o(n \log n)$, $\log n = o(\sqrt{n})$ ve $n^2 = \omega(n \log n)$ olur. $f(n) = o(g(n))$ ise $f(n) = O(g(n))$ olur ama $f(n)$, $\Omega(g(n))$ değildir. Küçük o büyümeleri karşılaştırır, büyük O ise onları sabit bir çarpan farkıyla sınırlar.

## Toplamlar ve integraller

Maliyetler çoğunlukla toplamdır. Örneğin $k$. turunun maliyeti $\log_2 k$ olan bir döngü için $\sum_{k=1}^{n} \log_2 k$ toplamı böyledir. Bir integral böyle bir toplamı iki yandan sınırlar.

::: proposition prop:amz-sum-integral (İntegrallerle sınırlanan toplamlar)
$a < b$ tam sayılar olsun ve $f$, $[a, b]$ üzerinde azalmayan bir fonksiyon olsun. O zaman
$$ \sum_{k=a}^{b-1} f(k) \le \int_a^b f(x)\,dx \le \sum_{k=a+1}^{b} f(k) . $$
$f$, $[a, b]$ üzerinde artmayan bir fonksiyonsa iki eşitsizlik de ters döner.
:::

::: proof
$k \le x \le k + 1$ için $f(k) \le f(x) \le f(k+1)$ olur. $[k, k+1]$ üzerinde integral alın: $f(k) \le \int_k^{k+1} f(x)\,dx \le f(k+1)$. Bu eşitsizlikleri $k = a, \dots, b - 1$ için toplayın. Artmayan bir $f$ için bütün eşitsizlikler ters döner.
:::

::: lean prop:amz-sum-integral
:::

$f(x) = 1/x$ fonksiyonunu $[1, n+1]$ ve $[1, n]$ üzerinde alırsak, @prop:harmonic-log içindeki gibi, $H_n = 1 + 1/2 + \dots + 1/n$ harmonik sayısı için $\ln(n+1) \le H_n \le 1 + \ln n$ elde ederiz. @fig:amz-sum-integral, $f(x) = \log_2 x$ durumunu gösteriyor. $\ln x$ fonksiyonunun ters türevi $x \ln x - x$ olduğundan, $\log_2 x$ fonksiyonunun ters türevi $x \log_2 x - x \log_2 e$ olur.

::: figure fig:amz-sum-integral {fig=d12-amz-sum-integral width=0.8}
$\log_2 2 + \dots + \log_2 8 = \log_2 8!$ toplamı, yedi dikdörtgenin alanı olarak. $[k, k+1]$ üzerindeki dikdörtgenin yüksekliği $\log_2 k$'dir, bu yüzden $\log_2 x$ eğrisinin altında ve $\log_2(x - 1)$ eğrisinin üstünde kalır. 15.30 olan alan, $\log_2 x$ fonksiyonunun 1'den 8'e integrali olan 13.90 ile 1'den 9'a integrali olan 16.99 arasındadır.
:::

## $n!$'in büyüklüğü

$n!$ sayısı, $n$ öğenin sıralanış sayısıdır ve Bölüm 2, karşılaştırmayla sıralamanın $\log_2 n!$ karşılaştırma gerektirdiğini gösterir. İlk kestirim basittir. $n!$'in $n$ çarpanının her biri en çok $n$'dir, bu yüzden $n! \le n^n$ olur. $k \geq n/2$ olan $k$ çarpanları en az $n/2$'dir ve bunlardan en az $n/2$ tane vardır, bu yüzden $n! \geq (n/2)^{n/2}$ olur. Logaritma alın: $\frac{n}{2} \log_2 \frac{n}{2} \le \log_2 n! \le n \log_2 n$, dolayısıyla $\log_2 n! = \Theta(n \log n)$ olur. İntegraller ikinci terimi de verir.

::: proposition prop:amz-log-factorial ($n!$'in logaritması)
$n \geq 2$ için
$$ n \log_2 n - (n - 1) \log_2 e \;\le\; \log_2 n! \;\le\; n \log_2 n - n \log_2 e + \log_2 n + 2 \log_2 e . $$
Böylece $\log_2 n! = n \log_2 n - n \log_2 e + O(\log n)$ olur.
:::

::: proof
$\log_2 n! = \sum_{k=2}^{n} \log_2 k$ olur ve $\log_2 x$ artandır. @prop:amz-sum-integral, $[1, n]$ üzerinde alt sınırı verir:
$$ \log_2 n! \geq \int_1^n \log_2 x\,dx = n \log_2 n - n \log_2 e + \log_2 e . $$
$[1, n+1]$ üzerinde $\log_2 n! \le (n+1) \log_2 (n+1) - n \log_2 e$ elde edilir. $\ln(1 + y) \le y$ olduğundan $\log_2(n+1) = \log_2 n + \log_2(1 + 1/n) \le \log_2 n + (\log_2 e)/n$ olur. Böylece $(n+1)/n \le 2$ kullanarak $(n+1) \log_2(n+1) \le n \log_2 n + \log_2 n + 2 \log_2 e$ buluruz. Bu, üst sınırı verir.
:::

::: lean prop:amz-log-factorial
:::

$n = 8$ için sınırlar $13.90 \le 15.30 \le 18.34$'tür ve $[1, 9]$ üzerindeki integral tek başına 16.99 verir.

## İndirgeme bağıntıları: tahmin edin ve ispatlayın

D1, böl ve yönet yönteminin indirgeme bağıntılarını ana teoremle çözmüştü (@thm:master-theorem). Büyüklükler 2'nin kuvveti olmadığında ya da indirgeme bağıntısı başka bir biçimde olduğunda basit bir yöntem yine işe yarar: cevabı tahmin edin, sonra güçlü tümevarımla ispatlayın.

::: example ex:amz-guess (Herhangi bir $n$ için birleştirmeli sıralama)
Birleştirmeli sıralama en çok $T(n)$ karşılaştırma yapar. Burada $T(1) = 0$ ve $n \geq 2$ için $T(n) = T(\lceil n/2 \rceil) + T(\lfloor n/2 \rfloor) + n - 1$'dir. Küçük değerler $T(n) \le n \lceil \log_2 n \rceil$ tahminini düşündürür. Bu tahmin $n = 1$ için doğrudur. $n \geq 2$ olsun ve $k = \lceil \log_2 n \rceil$ alın. Böylece $n \le 2^k$ ve $\lceil n/2 \rceil \le 2^{k-1}$ olur. Bu yüzden $m = \lceil n/2 \rceil$ ve $m = \lfloor n/2 \rfloor$ olan iki yarı için de $\lceil \log_2 m \rceil \le k - 1$ olur ve tümevarım varsayımı şunu verir:
$$ T(n) \le \lceil n/2 \rceil (k - 1) + \lfloor n/2 \rfloor (k - 1) + n - 1 = nk - 1 < nk . $$
:::

::: pitfall pit:amz-guess-constant (Sabit büyümemelidir)
İşte $T(n) = 2T(\lfloor n/2 \rfloor) + n$ indirgeme bağıntısının $T(n) = O(n)$ verdiğini “ispatlayan” yanlış bir ispat. “$m < n$ için $T(m) \le cm$ olduğunu varsayın. O zaman $T(n) \le 2c \lfloor n/2 \rfloor + n \le (c + 1) n = O(n)$.” Hata şudur: iddia aynı $c$ ile $T(n) \le cn$ idi ve $(c+1)n$ değeri en çok $cn$ değildir. Gerçekte $T(n) = \Theta(n \log n)$'dir. Tümevarım, $O$ içeren bir ifadeyi değil, tek bir kesin eşitsizliği ispatlar.
:::

::: check chk:amz-analysis
1. Bir liste $x$'i $1/2$ olasılıkla düzgün dağılmış bir yerde tutuyor, aksi hâlde tutmuyor. Doğrusal aramanın ortalama durum maliyeti nedir?
2. @prop:amz-sum-integral ile $\sum_{k=1}^{n} \sqrt{k}$ toplamını iki yandan sınırlayın.
3. $2^n = o(3^n)$ doğru mu? $\log_2 n! = o(n \log n)$ doğru mu?
:::
