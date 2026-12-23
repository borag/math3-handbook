---
title: Merkez ve yayılım
source: content/P2-statistics/01-descriptive-statistics/02-desc-summaries.md
source_hash: "285a70fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir merkez özeti, bütün veriyi temsil eden tek bir sayıdır. S22 bunlardan ikisini, ortalamayı ve ortancayı verdi ve ortancanın aşırı değerlere direndiğini, ortalamanın ise direnmediğini söyledi. Bu kısım her birinin en iyi neyi yaptığını söylüyor, ikisinin arasında kalan bir özet ekliyor ve aynısını yayılım için yapıyor. Sıralanmış veriyi $x_{(1)} \le x_{(2)} \le \cdots \le x_{(n)}$ diye yazarız; Kısım 3 bunları rastgele değişkenler olarak inceler.

## Ortalama ve ortanca

Verinin ortalaması $\bar{x} = \frac1n \sum_{i=1}^n x_i$ sayısıdır. Verinin ortancası, $n$ tek olduğunda ortadaki $x_{((n+1)/2)}$ değeridir; $n$ çift olduğunda ortadaki iki değerin ortalaması $\frac12 (x_{(n/2)} + x_{(n/2+1)})$ sayısıdır. Her biri, kendi uzaklık ölçüsü için en iyi merkezdir.

::: proposition prop:desc-mean-minimizes (Ortalama kare sapmaları en küçük yapar)
Tüm $x_1, \ldots, x_n$ ve $c$ gerçek sayıları için
$$ \sum_{i=1}^n (x_i - c)^2 = \sum_{i=1}^n (x_i - \bar{x})^2 + n (\bar{x} - c)^2 . $$
Böylece $c$'ye göre kare sapmaların toplamı en küçük değerini $c = \bar{x}$ noktasında alır, yalnızca orada.
:::

::: proof
$x_i - c = (x_i - \bar{x}) + (\bar{x} - c)$ yazın ve kareyi açın. Çapraz terimlerin toplamı $2 (\bar{x} - c) \sum_i (x_i - \bar{x})$ olur ve $\sum_i (x_i - \bar{x}) = n\bar{x} - n\bar{x} = 0$ eder. Son terim $n (\bar{x} - c)^2$, $c = \bar{x}$ olmadıkça pozitiftir.
:::

::: lean prop:desc-mean-minimizes
:::

::: proposition prop:desc-median-minimizes (Bir ortanca mutlak sapmaları en küçük yapar)
$g(c) = \sum_{i=1}^n \lvert x_i - c \rvert$ olsun. $n$ tek sayıysa $g$ en küçük değerini yalnızca $x_{((n+1)/2)}$ ortancasında alır. $n$ çiftse $g$ en küçük değerini $[x_{(n/2)}, x_{(n/2+1)}]$ aralığının her noktasında alır, dolayısıyla ortancada da alır.
:::

::: proof
Her $\lvert x_i - c \rvert$ terimi, $c < x_i$ için eğimi $-1$, $c > x_i$ için eğimi $+1$ olan, $c$'nin sürekli bir fonksiyonudur. Bu yüzden $g$ sürekli ve parça parça doğrusaldır. Bir veri değeri olmayan $c$ noktasında eğimi $L(c) - R(c)$ olur; burada $L(c)$, $c$'nin altındaki değerlerin sayısı, $R(c) = n - L(c)$ ise üstündekilerin sayısıdır. $c$'nin altında $\frac{n}{2}$'den az değer varken eğim negatiftir, $\frac{n}{2}$'den fazla değer olunca pozitiftir. $n$ tek sayıysa eğim $x_{((n+1)/2)}$ noktasında işaret değiştirir, bu yüzden $g$ bu noktaya kadar azalır ve ondan sonra artar. $n$ çiftse eğim $x_{(n/2)}$ ile $x_{(n/2+1)}$ arasında 0'dır, bu yüzden $g$ orada sabittir. Bu aralıktan önce azalır, sonra artar.
:::

::: lean prop:desc-median-minimizes
:::

@fig:desc-mean-median içindeki resim, uyku verileri için iki fonksiyonu gösteriyor. Kareler toplamı, tepe noktası $\bar{x} = 1.58$ olan bir paraboldür. Mutlak değerler toplamı, en küçük değerini $[1.3, 1.3]$ üzerinde, yani tek bir 1.3 noktasında alan kırık bir çizgidir, çünkü ortadaki iki değer eşittir.

::: figure fig:desc-mean-median {fig=p2-desc-mean-median width=1}
Uyku verileri. (a) Kare sapmaların toplamı $\sum_i (x_i - c)^2$, en küçük değerini $1.58$ ortalamasında alan bir parabol. (b) Mutlak sapmaların toplamı $\sum_i \lvert x_i - c \rvert$, her veri değerinde bir köşesi olan ve en küçük değerini $1.3$ ortancasında alan kırık bir çizgi.
:::

## Kırpılmış ortalama

Ortalama bütün değerleri eşit ağırlıkla kullanır, ortanca ise yalnızca ortadaki bir ya da iki değeri. Kırpılmış ortalama, her iki uçtan değerlerin sabit bir payını çıkarır ve kalanların ortalamasını alır.

::: definition def:desc-trimmed-mean (Kırpılmış ortalama)
$0 \le \alpha < \frac12$ ve $g = \lfloor \alpha n \rfloor$ olsun. Şu sayıya verinin $\alpha$ düzeyindeki **kırpılmış ortalama** (trimmed mean) denir:
$$ \bar{x}_\alpha = \frac{1}{n - 2g} \sum_{i = g + 1}^{n - g} x_{(i)} , $$
yani en küçük $g$ ve en büyük $g$ değer çıkarıldıktan sonra kalan değerlerin ortalaması.
:::

::: lean def:desc-trimmed-mean
:::

$\alpha = 0$ için kırpılmış ortalama, ortalamanın kendisidir. $\alpha$, $\frac12$'ye yakın olduğunda yalnızca ortadaki bir ya da iki değeri tutar, yani ortanca olur. $\alpha = 0.1$ ve $\alpha = 0.2$ düzeyleri yaygındır. Atlama ve artistik paten hakemleri en yüksek ve en düşük puanları atarken aynı fikri kullanır. Kod veriyi sıralar ve ortadaki kısmı toplar:

```go file=examples/P2/describe/describe.go region=trimmed
g := int(math.Floor(alpha * float64(len(s)))) // removed at each end
sum := 0.0
for _, x := range s[g : len(s)-g] {
    sum += x
}
return sum / float64(len(s)-2*g)
```

Çok uzaktaki birkaç değer bir özeti fazla oynatamıyorsa, bu özet aşırı değerlere direnir. S22'deki adı dirençli istatistiktir. Bunu ölçmenin bir yolu, özeti istediğimiz kadar uzağa götürmek için değiştirmemiz gereken değerlerin en küçük payıdır. Ortalama için bu pay $\frac1n$'dir: bir değeri $10^9$'a taşımak ortalamayı yaklaşık $\frac{10^9}{n}$ kadar oynatır. $\alpha$ düzeyindeki kırpılmış ortalama için pay $\frac{g + 1}{n}$'dir, yani yaklaşık $\alpha$. Ortanca için yaklaşık $\frac12$'dir. @fig:desc-trimmed içindeki resim, en büyük uyku farkını 4.6'dan 20'ye taşıyor ve üç özeti izliyor.

::: figure fig:desc-trimmed {fig=p2-desc-trimmed width=1}
En büyük değeri $x_{(10)}$ 4.6'dan 20'ye taşınmış uyku verileri. Ortalama, eğimi $\frac{1}{10}$ olan bir doğru boyunca 1.58'den 3.12'ye çıkar. $\alpha = 0.1$ düzeyindeki kırpılmış ortalama 1.4'te kalır, ortanca da 1.3'te kalır.
:::

## Örneklem varyansı

Verinin ortalama çevresindeki yayılımı, kare sapmaların ortalamasıyla ölçülür. Bir örneklem için iki biçimi vardır: böleni $n$ olan ve böleni $n - 1$ olan.

::: definition def:desc-sample-variance (Örneklem varyansı)
$X_1, \ldots, X_n$, $n \ge 2$ olan bir örneklem olsun. Şu ifadeye **örneklem varyansı** (sample variance) denir:
$$ S_n^2 = \frac{1}{n - 1} \sum_{i=1}^n (X_i - \overline{X}_n)^2 , $$
karekökü $S_n$ ise örneklem standart sapmasıdır. Aynı toplamın $n$'ye bölünmüş hâli $\hat{\sigma}_n^2$ diye yazılır, yani $\hat{\sigma}_n^2 = \frac{n - 1}{n} S_n^2$.
:::

::: lean def:desc-sample-variance
:::

Veri üzerinde $s^2$ ve $s$, $S_n^2$ ile $S_n$'nin değerleridir; $s$, S22'deki örneklem standart sapmasıdır. $n - 1$ böleninin bir nedeni vardır ve sonraki önerme bu nedeni verir.

::: proposition prop:desc-variance-identity (Varyans özdeşliği)
Tüm $x_1, \ldots, x_n$ gerçek sayıları için
$$ \sum_{i=1}^n (x_i - \bar{x})^2 = \sum_{i=1}^n x_i^2 - n \bar{x}^2 . $$
$X_1, \ldots, X_n$, varyansı $\sigma^2 < \infty$ olan bir dağılımdan alınmış b.a.d. örneklem ise $\mathbb{E}[S_n^2] = \sigma^2$ ve $\mathbb{E}[\hat{\sigma}_n^2] = \frac{n - 1}{n} \sigma^2$ olur.
:::

::: proof
İlk iddia, @prop:desc-mean-minimizes önermesinin $c = 0$ durumudur. İkincisi için $\mu$ dağılımın ortalaması olsun ve @prop:desc-mean-minimizes önermesini $c = \mu$ ile kullanın:
$$ \sum_{i=1}^n (X_i - \mu)^2 = \sum_{i=1}^n (X_i - \overline{X}_n)^2 + n (\overline{X}_n - \mu)^2 . $$
Beklenen değerleri alın. Sol tarafın beklenen değeri $n \sigma^2$'dir. @thm:variance-of-sum gereğince $\overline{X}_n$ ortalamasının varyansı $\frac{\sigma^2}{n}$'dir, bu yüzden son terimin beklenen değeri $\sigma^2$'dir. Böylece ortadaki toplamın beklenen değeri $(n - 1) \sigma^2$ olur ve $n - 1$'e bölmek $\mathbb{E}[S_n^2] = \sigma^2$ verir.
:::

::: lean prop:desc-variance-identity
:::

## Varyansı hesaplamak

$\sum (x_i - \bar{x})^2 = \sum x_i^2 - n\bar{x}^2$ özdeşliği, veriyi bir kez okuyup değerleri ve karelerini toplayan bir program önerir. Bu, birçok eski hesap makinesinin formülüdür:

```go file=examples/P2/describe/describe.go region=onepass
for _, x := range xs {
    s += x
    s2 += x * x
}
mean = s / n
variance = (s2 - n*mean*mean) / (n - 1)
```

Kesin aritmetikte doğrudur. Kayan noktalı aritmetikte bozulabilir. $10^9 + 4$, $10^9 + 7$, $10^9 + 13$ ve $10^9 + 16$ değerlerini alın; bu dört değerin örneklem varyansı $\frac{36 + 9 + 9 + 36}{3} = 30$'dur. Kareler toplamı $4 \cdot 10^{18}$ civarındadır ve $4 \cdot 10^{18}$ civarında ardışık iki float64 sayısı arasındaki uzaklık 512'dir. İki büyük sayının farkı doğru basamaklardan hiçbirini korumaz ve program $-170.67$ yazdırır, yani negatif bir varyans.

İki geçişli yöntem önce $\bar{x}$'yi, sonra $\sum (x_i - \bar{x})^2$ toplamını hesaplar. Duyarlıdır, ama veriyi iki kez okur ve saklanmayan bir değer akışı üzerinde çalışamaz. B. P. Welford, değerler geldikçe ortalamayı ve kare sapmaların toplamını tutan bir güncelleme verdi [@welford1962].

::: algorithm alg:desc-welford (Welford yöntemi)
Girdi: $x_1, x_2, \ldots$ değerleri, birer birer. Çıktı: $k$ değerden sonra, ortalamaları $m_k$ ve $M_k = \sum_{i \le k} (x_i - m_k)^2$.

1. $k = 0$, $m_0 = 0$ ve $M_0 = 0$ ile başlayın.
2. Her yeni $x$ değeri için $k$'yi 1 artırın ve $d = x - m_{k-1}$ olsun.
3. $m_k = m_{k-1} + \frac{d}{k}$ olsun.
4. $M_k = M_{k-1} + d \, (x - m_k)$ olsun.
5. İlk $k$ değerin örneklem varyansı, $k \ge 2$ için $\frac{M_k}{k - 1}$'dir.
:::

```go file=examples/P2/describe/describe.go region=welford
w.n++
d := x - w.mean            // the distance to the old mean
w.mean += d / float64(w.n) // the new mean
w.m2 += d * (x - w.mean)   // old distance times new distance
```

Yöntem hiçbir zaman büyük bir kare oluşturmaz. Güncel ortalamaya olan $d$ uzaklıklarıyla çalışır; bunlar yayılım büyüklüğündedir. $10^9$ civarındaki dört değerde 30 verir. Paketin testleri ayrıca $Z$ standart normal olmak üzere $10^5$ tane $10^9 + Z$ değeri çeker. Orada Welford yöntemi gerçek varyansla 6 basamağa kadar uyuşur, tek geçişli formül ise gerçek değerden $10^4$'ten büyük bir çarpanla sapar.

## Ortanca mutlak sapma

Örneklem standart sapması kareleri kullanır, bu yüzden tek bir aşırı değer onu istediğimiz kadar büyütebilir. S13'teki $Q_3 - Q_1$ [[interquartile-range|çeyrekler açıklığı]] böyle değerlere direnir. İkinci bir dirençli ölçü, ortancayı iki kez kullanır.

::: definition def:desc-mad (Ortanca mutlak sapma)
$m$, $x_1, \ldots, x_n$ verisinin ortancası olsun. $\lvert x_1 - m \rvert, \ldots, \lvert x_n - m \rvert$ uzaklıklarının ortancasına **ortanca mutlak sapma** (median absolute deviation) denir. Bunu $\operatorname{MAD}$ diye yazarız.
:::

::: lean def:desc-mad
:::

Normal veri için MAD, standart sapmadan küçüktür. $X$, ortalaması $\mu$ ve standart sapması $\sigma$ olan normal bir değişkense $\lvert X - \mu \rvert$'nun ortancası $\sigma \, \Phi^{-1}(\frac34) \approx 0.6745 \, \sigma$ olur. Böylece normal veri için $1.4826 \cdot \operatorname{MAD}$, $\sigma$'yı kestirir ve paket bu çarpanı `MADNormal` sabiti olarak tutar.

::: example ex:desc-sleep-summaries (Uyku verilerinin özetleri)
Sıralanmış farklar 0.0, 0.8, 1.0, 1.2, 1.3, 1.3, 1.4, 1.8, 2.4, 4.6'dır. Toplamları 15.8'dir, yani $\bar{x} = 1.58$ ve ortadaki iki değer $1.3$ ortancasını verir. $\alpha = 0.1$ düzeyindeki kırpılmış ortalama için $g = 1$: 0.0 ve 4.6'yı çıkarırız ve $\frac{11.2}{8} = 1.4$ buluruz.

1.58'e göre kare sapmaların toplamı 13.616'dır, yani $s^2 = \frac{13.616}{9} = 1.513$ ve $s = 1.230$. 1.3 ortancasına uzaklıklar, sıralı olarak, 0, 0, 0.1, 0.1, 0.3, 0.5, 0.5, 1.1, 1.3, 3.3'tür. Ortancaları $\operatorname{MAD} = 0.4$'tür ve $1.4826 \cdot 0.4 = 0.59$. S13'teki çeyrekler $Q_1 = 1.0$ ve $Q_3 = 1.8$'dir, yani çeyrekler açıklığı 0.8'dir.

Dirençli yayılım ölçüleri, 0.59 ve $\frac{0.8}{1.349} = 0.59$, birbiriyle uyuşur ve $s = 1.23$'ün yarısıdır. 4.6 değeri, kareler toplamındaki 13.616'nın 9.1'ini oluşturur.
:::

$1.349$ çarpanı, standart normal dağılımın çeyrekler açıklığı olan $2 \, \Phi^{-1}(\frac34)$ sayısıdır.

::: pitfall pit:desc-two-mads (MAD denen iki özet)
S13, ortalamadan uzaklıkların ortalaması olan ortalama mutlak sapmayı tanımlar. Bu kısım, ortancadan uzaklıkların ortancası olan ortanca mutlak sapmayı tanımlar. İkisine de bazı kitaplarda ve programlarda MAD denir. Uyku verileri için birincisi 0.81, ikincisi 0.4'tür. Hangisini kullandığınızı söyleyin.
:::

::: check chk:desc-summaries
1. 2, 3, 3, 4, 5, 6, 30 verisinin ortalamasını, ortancasını ve $\alpha = 0.2$ düzeyindeki kırpılmış ortalamasını bulun.
2. Aynı veri için $s^2$ ve MAD değerlerini bulun.
3. Her değere aynı $b$ sayısını eklemenin ortalamayı, ortancayı ve kırpılmış ortalamayı $b$ kadar oynattığını, $s^2$ ve MAD değerlerini değiştirmediğini gösterin.
:::
