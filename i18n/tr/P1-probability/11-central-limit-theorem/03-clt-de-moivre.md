---
title: de Moivre ve Laplace teoremi
source: content/P1-probability/11-central-limit-theorem/03-clt-de-moivre.md
source_hash: "af9609c7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Merkezî limit teoreminin ilk durumu binom dağılımıydı. 1733'te Abraham de Moivre, $p = \frac12$ için binom olasılıklarının limiti olarak normal eğriyi buldu ve sonucu kitabının ikinci baskısında yayımladı [@demoivre1738]. Laplace bunu 1812'de her $p$ için genişletti [@laplace1812]. İspat yeni araç gerektirmez: Stirling formülü (@thm:stirling) ve logaritmanın Taylor açılımı yeterlidir. İspat, genel teoremden fazlasını da verir, çünkü her bir $\mathbb{P}(S_n = k)$ olasılığını betimler.

$0 < p < 1$ sabit olsun ve $q = 1 - p$ olsun. $S_n$, $n$ ve $p$ parametreli binom dağılımlı bir değişken olsun (@def:binomial); ortalaması $np$, varyansı $npq$'dur. Standart normal yoğunluk için $\varphi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2}$ yazın ve $k$'nin standartlaştırılmış değeri için şu gösterimi kullanın:
$$ x_k = \frac{k - np}{\sqrt{npq}} $$
Komşu $x_k$ ve $x_{k+1}$ değerlerinin arasındaki uzaklık $h = \frac{1}{\sqrt{npq}}$'dir.

::: theorem thm:de-moivre-laplace (de Moivre ve Laplace)
$S_n$, $n$ ve $p \in (0, 1)$ parametreli binom dağılımlı bir değişken olsun, $q = 1 - p$ olsun ve $Z_n = \frac{S_n - np}{\sqrt{npq}}$ olsun.

1. Yerel biçim. Her $A > 0$ için,
$$ \max_{k \,:\, |x_k| \le A} \Big| \frac{\sqrt{npq} \; \mathbb{P}(S_n = k)}{\varphi(x_k)} - 1 \Big| \to 0 \quad \text{şu durumda: } n \to \infty . $$ {#eq:clt-local}
2. İntegral biçim. Her $a < b$ için $\mathbb{P}(a \le Z_n \le b) \to \Phi(b) - \Phi(a)$. Her gerçek $x$ için $\mathbb{P}(Z_n \le x) \to \Phi(x)$.
:::

::: lean thm:de-moivre-laplace
:::

Yerel biçim şunu söyler: $\mathbb{P}(S_n = k) \approx \frac{1}{\sqrt{npq}} \varphi(x_k)$. Yani $k$ noktasındaki çubuk, ortalaması $np$ ve varyansı $npq$ olan normal yoğunluğun yüksekliğine çok yakındır. İkisinin oranı, ortalamadan en çok $A$ standart sapma uzaktaki bütün $k$ değerleri için düzgün biçimde 1'e yakınsar.

::: proof
Yerel biçim. Bu ispatta $o(1)$, $n \to \infty$ iken $|x_k| \le A$ olan bütün $k$ için düzgün biçimde 0'a giden bir niceliktir. $x = x_k$ olsun. O zaman $k = np + x\sqrt{npq}$ ve $n - k = nq - x\sqrt{npq}$ olur. $|x| \le A$ olduğu için $\frac kn \to p$ ve $\frac{n - k}{n} \to q$ düzgün biçimde gerçekleşir. Özellikle $k$ ve $n - k$ sonsuza gider.

Stirling formülü, $m \to \infty$ iken $m! = \sqrt{2\pi m} \, (m/e)^m (1 + o(1))$ verir. Bunu $\mathbb{P}(S_n = k) = \frac{n!}{k! \, (n-k)!} p^k q^{n-k}$ içindeki $n!$, $k!$ ve $(n - k)!$ için uygulayın. $k + (n - k) = n$ olduğundan $e$'nin kuvvetleri birbirini götürür ve şu eşitlik bulunur:
$$ \mathbb{P}(S_n = k) = \sqrt{\frac{n}{2\pi k (n - k)}} \; \Big(\frac{np}{k}\Big)^k \Big(\frac{nq}{n - k}\Big)^{n-k} (1 + o(1)) . $$
$\frac{k(n - k)}{n^2} \to pq$ düzgün biçimde gerçekleştiği için karekök $\frac{1}{\sqrt{2\pi npq}} (1 + o(1))$ olur.

İki kuvvet için $k = np(1 + u)$ ve $n - k = nq(1 + v)$ yazın. Burada $u$ ile $v$ şöyledir:
$$ u = x \sqrt{\frac{q}{np}} , \qquad v = -x \sqrt{\frac{p}{nq}} . $$
$|u|$ ve $|v|$ değerlerinin ikisi de, $A$, $p$ ve $q$'ya bağlı bir $c$ sabitiyle $\frac{c}{\sqrt n}$'den büyük değildir. Kuvvetlerin logaritması şudur:
$$ L = -np(1 + u) \ln(1 + u) - nq(1 + v) \ln(1 + v) . $$
$g(u) = (1 + u)\ln(1 + u)$ fonksiyonu için $g(0) = 0$, $g'(0) = 1$, $g''(0) = 1$ değerleri vardır ve üçüncü türevi $[-\frac12, \frac12]$ üzerinde sınırlıdır. Lagrange kalanlı Taylor teoremiyle (@thm:taylor-lagrange), $|u| \le \frac12$ için $g(u) = u + \frac{u^2}{2} + r(u)$ ve $|r(u)| \le C|u|^3$ olur. Şimdi terimleri toplayalım:

1. Doğrusal terimler birbirini götürür: $np \, u + nq \, v = x\sqrt{npq} - x\sqrt{npq} = 0$.
2. İkinci dereceden terimler $\frac12 (np \, u^2 + nq \, v^2) = \frac12 (x^2 q + x^2 p) = \frac{x^2}{2}$ verir.
3. Kalanlar en çok $C(np|u|^3 + nq|v|^3) \le \frac{2Cc^3}{\sqrt n}$ kadardır.

Böylece $L = -\frac{x^2}{2} + o(1)$ ve $e^L = e^{-x^2/2}(1 + o(1))$ olur. Karekökle birlikte $\mathbb{P}(S_n = k) = \frac{1}{\sqrt{npq}} \varphi(x_k) (1 + o(1))$ bulunur. Bu da @eq:clt-local ifadesidir.

İntegral biçim. $a \le Z_n \le b$ olayı, $a \le x_k \le b$ olan bir $k$ için $S_n = k$ olayıdır. $A = \max(|a|, |b|)$ alın. Yerel biçim gereğince şu eşitlik vardır:
$$ \mathbb{P}(a \le Z_n \le b) = \sum_{a \le x_k \le b} h \, \varphi(x_k) \, (1 + o(1)) . $$
$[a, b]$ içindeki $x_k$ noktaları, adımı $h \to 0$ olan bir ızgara oluşturur. Bu yüzden $\sum h\varphi(x_k)$, $\int_a^b \varphi$ için bir Riemann toplamıdır ve $\Phi(b) - \Phi(a)$ değerine yakınsar. $1 + o(1)$ çarpanı toplamı en çok, sınırlı bir niceliğin $o(1)$ katı kadar değiştirir.

$\mathbb{P}(Z_n \le x)$ için $A > |x|$ alın. Chebyshev eşitsizliği (@thm:chebyshev-inequality) $\mathbb{P}(Z_n < -A) \le \frac{1}{A^2}$ verir ve aynı nedenle $\Phi(-A) \le \frac{1}{A^2}$ olur. Böylece şu eşitsizlik bulunur:
$$ |\mathbb{P}(Z_n \le x) - \Phi(x)| \le |\mathbb{P}(-A \le Z_n \le x) - (\Phi(x) - \Phi(-A))| + \frac{2}{A^2} . $$
İlk terim 0'a gider, bu yüzden sol tarafın üst limiti en çok $\frac{2}{A^2}$'dir. $A$ keyfî olduğundan sol taraf 0'a gider.
:::

İspat hatanın büyüklüğünü de gösterir. 3. adımdaki kalan, $\frac{|x|^3}{\sqrt n}$ mertebesindedir. İşareti $x^3(q - p)$ işaretini izler ve $p = \frac12$ olduğunda kalan bu mertebede 0'dır. Bu yüzden yaklaşım simetrik paralarda daha iyidir ve ortalama yakınında kuyruklardakinden daha iyidir. @fig:clt-de-moivre içindeki resim, $p = 0.3$ için ikisini karşılaştırır.

::: figure fig:clt-de-moivre {fig=p1-de-moivre width=1}
$p = 0.3$ için $\mathbb{P}(S = k)$ binom olasılıkları çubuklar olarak ve ortalaması $np$, varyansı $np(1 - p)$ olan normal yoğunluk. Sol: $n = 10$; bir çubuk ile eğri arasındaki en büyük fark $0.0168$'dir ve ortalamada çubuğun eğriye oranı $0.969$'dur. Sağ: $n = 100$; fark $0.0018$, oran $0.997$'dir. $n = 10$ çubukları sağa çarpıktır; $n = 100$'de çarpıklık küçüktür.
:::

::: example ex:clt-tosses (On bin atış)
Hilesiz bir madenî parayı 10 000 kez atın. Tura sayısı $S$'nin ortalaması 5000, standart sapması $\sqrt{10000 \cdot \frac14} = 50$'dir. İntegral biçim şunu verir:
$$ \mathbb{P}(4950 \le S \le 5050) = \mathbb{P}(-1 \le Z \le 1) \approx \Phi(1) - \Phi(-1) \approx 0.6827 . $$
Kesin değer $0.6875$'tir. Fark, 4950 ve 5050 uç değerlerinden gelir: her birinin olasılığı $\frac{1}{50}\varphi(1) \approx 0.0048$'dir ve integral her birinin yalnızca yarısını sayar. @sec:clt-uses bunu süreklilik düzeltmesiyle giderir. @ex:lln-poll örneğinde zayıf yasa kaba bir sınır için binlerce atış gerektirmişti. Burada $\Phi$'nin tek bir değeri üç doğru basamak verir.
:::

## Galton tahtası

1889'da Francis Galton, teoremi gösteren bir makineyi anlattı [@galton1889]. Toplar, çivilerden oluşan bir üçgenin içinden düşer. Her çivide bir top $\frac12$ olasılıkla sola ya da sağa gider ve $n$ sıradan sonra $n + 1$ gözden birine düşer. Bir top $k$ kez sağa giderse $k$ numaralı göze düşer, yani gözü $n$ ve $\frac12$ parametreli binom dağılımlıdır. Gözlerdeki yığınların yükseklikleri, yerel biçimin eğrisini izler. Böyle bir makineye ya da onun simülasyonuna **Galton tahtası** (Galton board) denir.

::: algorithm alg:galton-board (Galton tahtası)
Girdi: $n$ sıra sayısı ve $m$ top sayısı. Çıktı: gözlerin $c_0, \ldots, c_n$ sayıları.
1. $k = 0, \ldots, n$ için $c_k = 0$ olsun
2. $b = 1, \ldots, m$ için:
3. | $k = 0$ olsun
4. | $r = 1, \ldots, n$ için: $\frac12$ olasılıkla $k = k + 1$ olsun
5. | $c_k = c_k + 1$ olsun
6. $c_0, \ldots, c_n$ değerlerini döndürün
:::

::: lean alg:galton-board
:::

`examples/P1/galton` içindeki Go fonksiyonu `Board` bu algoritmadır. `rng.IntN(2)` çağrısı hilesiz bir paradır.

```go file=examples/P1/galton/galton.go region=board
counts := make([]int, rows+1)
for b := 0; b < balls; b++ {
    k := 0 // the number of steps to the right
    for r := 0; r < rows; r++ {
        if rng.IntN(2) == 1 {
            k++
        }
    }
    counts[k]++
}
return counts
```

Her $c_k$ sayısı, $m$ ve $\binom{n}{k}2^{-n}$ parametreli binom dağılımlıdır, bu yüzden beklenen değeri $m\binom nk 2^{-n}$'dir. @fig:clt-galton-board, 12 sıralı ve 1000 toplu bir tahtayı gösterir. Paketin testi 12 sıradan 10 000 top düşürür ve sayıları beklenen değerleriyle $\sum_k \frac{(c_k - e_k)^2}{e_k}$ ki-kare istatistiğiyle karşılaştırır. Değer $14.68$'dir; doğru çalışan bir tahtanın $0.001$ olasılıkla aştığı düzey olan $32.9$'un çok altındadır.

::: figure fig:clt-galton-board {fig=p1-galton-board width=1}
(a) 12 sıra çivili bir Galton tahtası. Çizilen yol 5 kez sağa gider ve 5 numaralı göze düşer. (b) Simüle edilen 1000 topun sayıları çubuklar olarak, beklenen sayılar $1000 \binom{12}{k} 2^{-12}$ noktalar olarak ve ortalaması 6, varyansı 3 olan normal yoğunluğun 1000 katı. 6 numaralı gözde beklenen $225.6$ yerine 231 top, 5 numaralı gözde beklenen $193.4$ yerine 203 top vardır.
:::

::: pitfall pit:clt-small-p (Küçük bir p büyük bir n ister)
$np$ ya da $nq$ küçükse, $n$ büyük olsa bile yaklaşım zayıftır. $n = 1000$ ve $p = 0.002$ olsun; ortalama 2, standart sapma $1.413$'tür. Normal eğri 0'ın altına büyük bir kütle koyar, oysa binom dağılımının orada hiç kütlesi yoktur. Normal yaklaşım $\mathbb{P}(S \ge 8) \approx 4.95 \cdot 10^{-5}$ verir ama kesin değer $0.00108$'dir, yani yaklaşımın 22 katıdır. Ortalaması 2 olan Poisson dağılımı (@thm:poisson-limit) $0.00110$ verir. Yaygın bir kural, binom dağılımı için normal eğriyi kullanmadan önce $npq \ge 10$ olmasını ister.
:::

::: check chk:clt-de-moivre
1. Hilesiz bir parayla 100 atışta tam 50 tura gelme olasılığını yerel biçimle yaklaşık olarak hesaplayın.
2. İspatın 3. adımındaki kalan hangi $p$ için $\frac{1}{\sqrt n}$ mertebesinde sıfırlanır ve neden?
3. Bir Galton tahtasında 20 sıra var. Topların yaklaşık $\%95$'i hangi iki göz arasına düşer?
:::
