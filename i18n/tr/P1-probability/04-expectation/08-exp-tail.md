---
title: Kuyruk formülü
source: content/P1-probability/04-expectation/08-exp-tail.md
source_hash: "09ad515f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$N$, hilesiz bir madenî paranın ilk turaya kadar atılış sayısı olsun. @sec:exp-discrete kısmında bir Cauchy çarpımıyla $\mathbb{E}[N] = 2$ bulmuştuk. İşte daha kısa bir yol. $N$'yi gösterge toplamı olarak yazın: $N = \sum_{n \ge 1} \mathbf{1}_{\{N \ge n\}}$, çünkü yalnızca $n = 1, \ldots, N$ olan göstergeler 1'dir. İlk $n - 1$ atış $2^{-(n-1)}$ olasılıkla yazıdır, dolayısıyla şu bulunur:
$$ \mathbb{E}[N] = \sum_{n=1}^{\infty} \mathbb{P}(N \ge n) = 1 + \tfrac12 + \tfrac14 + \cdots = 2 . $$
Gösterge toplamından olasılık toplamına geçen adım, sonsuz sayıda terim için doğrusallıktır ve bir ispat ister. Bu kısım bir ispat verir ve aynı formülü yoğunluğu olan değişkenler için de verir.

## Formül

::: proposition prop:tail-formula (Kuyruk formülü)
1. $N$, değerleri $\{0, 1, 2, \ldots\}$ içinde olan bir rastgele değişken olsun. O zaman $[0, \infty]$ içinde şu eşitlik geçerlidir:
$$ \mathbb{E}[N] = \sum_{n=1}^{\infty} \mathbb{P}(N \ge n) . $$
2. $X \ge 0$ parçalı sürekli bir $f$ yoğunluğuna ve $F$ dağılım fonksiyonuna sahip olsun. O zaman $[0, \infty]$ içinde şu eşitlikler geçerlidir:
$$ \mathbb{E}[X] = \int_0^\infty \big(1 - F(x)\big) \, dx = \int_0^\infty \mathbb{P}(X > x) \, dx . $$
:::

::: proof
Madde 1. $p(k) = \mathbb{P}(N = k)$ olsun. O zaman sayılabilir toplamsallıktan $\mathbb{P}(N \ge n) = \sum_{k \ge n} p(k)$ olur. $1 \le n \le k$ olan bütün $p(k)$ terimleri negatif değildir ve negatif olmayan terimlerin toplamı istenen biçimde gruplanabilir. Önce $n$'ye, sonra $k$'ye göre gruplayın:
$$ \sum_{n=1}^{\infty} \sum_{k=n}^{\infty} p(k) = \sum_{k=1}^{\infty} \sum_{n=1}^{k} p(k) = \sum_{k=1}^{\infty} k \, p(k) = \mathbb{E}[N] . $$

Madde 2. $F$ dağılım fonksiyonu süreklidir ve $f$'nin sürekli olduğu her noktada $F' = f$ olur (N1, Bölüm 11). $f$'nin sürekli olduğu her parçada $-x(1 - F(x))$ ifadesinin türevi $x f(x) - (1 - F(x))$ olur. $[0, M]$ aralığının parçaları üzerinde integral alın. $F$ sürekli olduğundan komşu parçaların sınır terimleri birbirini götürür ve şu bulunur:
$$ \int_0^M x f(x) \, dx = \int_0^M \big(1 - F(x)\big) \, dx - M \big(1 - F(M)\big) . $$
$\mathbb{E}[X] < \infty$ ise $M (1 - F(M)) = \int_M^\infty M f(x) \, dx \le \int_M^\infty x f(x) \, dx$ olur ve bu, $M \to \infty$ için 0'a gider. Böylece $[0, M]$ üzerindeki iki integralin limiti aynıdır. $\mathbb{E}[X] = \infty$ ise $\int_0^M (1 - F) \ge \int_0^M x f(x) \, dx \to \infty$ olur ve iki taraf da $\infty$'dur.
:::

::: lean prop:tail-formula
:::

Formül, $\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > x) \, dx$ olarak her $X \ge 0$ rastgele değişkeni için geçerlidir. Genel ispat N6'dadır. @fig:exp-tail-formula anlamı gösteriyor. $F$'nin grafiği ile $y = 1$ doğrusu arasında kalan alan, ortalamadır. Kesikli durumda bu alanı genişliği 1 olan sütunlara bölün: $[n - 1, n)$ üzerindeki sütunun yüksekliği $\mathbb{P}(N \ge n)$'dir. Bunun yerine satırlara bölün: $F$'nin $k$ noktasındaki sıçramasına ait satırın yüksekliği $p(k)$, uzunluğu $k$'dir. Alanı toplamanın bu iki yolu, madde 1'in ispatındaki eşitliğin iki tarafıdır.

::: figure fig:exp-tail-formula {fig=p1-tail-formula width=1}
Ortalama, dağılım fonksiyonunun üstünde ve 1'in altında kalan alan olarak. (a) Hilesiz bir madenî parayla ilk tura: boyalı alan $\sum_n \mathbb{P}(N \ge n) = 2$ olup sütunlara bölünmüştür. (b) Hızı 1 olan üstel dağılım: $F(x) = 1 - e^{-x}$ ile 1 arasındaki alan $\int_0^\infty e^{-x} \, dx = 1$'dir.
:::

## Örnekler

::: example ex:exp-tail-examples (Kuyruklardan ortalamalar)
1. Tura olasılığı $q$ iken ilk tura: $\mathbb{P}(N \ge n) = (1 - q)^{n - 1}$ olduğundan geometrik seriyle $\mathbb{E}[N] = \sum_{n \ge 1} (1 - q)^{n-1} = \frac1q$ olur. Bu, @sec:exp-discrete kısmındaki sonuçtur ve Cauchy çarpımı gerekmez.
2. Hızı $\lambda$ olan üstel dağılım: $\mathbb{P}(X > x) = e^{-\lambda x}$ olduğundan kısmi integrasyon olmadan $\mathbb{E}[X] = \int_0^\infty e^{-\lambda x} \, dx = \frac1\lambda$ olur.
3. İki zarın büyüğü $M$: $n = 1, \ldots, 6$ için $\mathbb{P}(M \ge n) = 1 - \frac{(n-1)^2}{36}$ olduğundan $\mathbb{E}[M] = 6 - \frac{0 + 1 + 4 + 9 + 16 + 25}{36} = \frac{161}{36}$ bulunur, tıpkı @ex:exp-two-dice örneğinde olduğu gibi.
:::

Her iki işaretten de değer alan bir değişken için formülü $X^+$ ve $X^-$'ye uygulayın. İki integral de sonluysa $\mathbb{E}[X] = \int_0^\infty (1 - F(x)) \, dx - \int_{-\infty}^0 F(x) \, dx$ elde edilir: sağda $F$'nin üstündeki alan eksi solda $F$'nin altındaki alan.

## St Petersburg oyunu

Bir kumarhane bir oyun sunuyor. Hilesiz bir madenî para ilk turaya kadar atılıyor. Tura $N$'inci atışta gelirse $Y = 2^N$ avro kazanıyorsunuz. Hangi fiyat adildir (@fig:exp-st-petersburg)? Daniel Bernoulli problemi 1738'de St Petersburg akademisinin yayınlarında yayımladı [@bernoulli1738]. $2^n$ kazancının olasılığı $2^{-n}$'dir, bu yüzden her atış ortalamaya 1 avro ekler:
$$ \mathbb{E}[Y] = \sum_{n=1}^{\infty} 2^n \cdot 2^{-n} = 1 + 1 + 1 + \cdots = \infty . $$
Kuyruk diliyle: $2^{k-1} < y \le 2^k$ için $Y \ge y$ olayı, olasılığı $2^{1-k}$ olan $N \ge k$ olayıdır. Böylece $\frac1y < \mathbb{P}(Y \ge y) \le \frac2y$ olur ve kuyruğun altındaki alan $\frac1y$ integrali gibi ıraksar.

::: figure fig:exp-st-petersburg {fig=p1-st-petersburg width=1}
St Petersburg oyunu. (a) $2^n$ kazançlarının $2^{-n}$ olasılıkları (çubuklar) ve bu kazançların ortalamaya $2^n \cdot 2^{-n} = 1$ katkıları (noktalar): ortalamanın kısmi toplamları sınırsız büyür. (b) Simüle edilen bir çalıştırmada ilk $n$ oyunun ortalama kazancı (renkli), $\log_2 n$ ile (gri) karşılaştırılıyor. Ortalama $n$ ile büyür ve her nadir büyük kazançta sıçrar.
:::

Dolayısıyla bu bölümün başındaki anlamda hiçbir sonlu fiyat adil değildir. Ama oynamak için 20 avro bile verecek kişi azdır. Bernoulli'nin yanıtı, parayı miktarıyla değil logaritmasıyla değerlemekti: $\log_2 Y = N$ değişkeninin ortalaması 2'dir, yani mütevazı bir sayıdır. İkinci bir yanıt kasaya bakar. $2^{30}$ avrosu, yani yaklaşık bir milyar avrosu olan bir kumarhane bundan fazlasını ödeyemez. $\min(2^N, 2^{30})$ kazancının ortalaması $\sum_{n=1}^{30} 1 + 2^{30} \cdot 2^{-30} = 31$ avrodur. William Feller'in 1945'teki üçüncü yanıtı [@feller1945], $n$ oyun için uzun vadede hangi fiyatın adil olduğunu sorar. Bu, @exr:exp-st-petersburg alıştırmasının gösterdiği gibi oyun başına yaklaşık $\log_2 n$ avrodur. @fig:exp-st-petersburg (b) ortalama kazancı $\log_2 n$ ile karşılaştırıyor.

::: pitfall pit:exp-tail-index (Kuyruk toplamı nereden başlar)
Madde 1'deki toplam $n = 1$'den, yani $\mathbb{P}(N \ge 1)$'den başlar. $n = 0$'dan başlayan bir toplam $\mathbb{P}(N \ge 0) = 1$ ekler ve $\mathbb{E}[N] + 1$ verir. Denk bir biçim $\mathbb{E}[N] = \sum_{n \ge 0} \mathbb{P}(N > n)$'dir. Ayrıca madde 1, değerleri $\{0, 1, 2, \ldots\}$ içinde olan değişkenler içindir: başka değerler için madde 2'yi ya da genel biçimi kullanın.
:::

::: check chk:exp-tail
1. Hilesiz bir zarın ortalamasını bulmak için kuyruk formülünü kullanın.
2. $X \ge 0$ için $x \ge 0$ olduğunda $\mathbb{P}(X > x) = (1 + x)^{-2}$ olsun. $\mathbb{E}[X]$'i bulun. Aynı formül 1 üssüyle sonlu bir ortalama verir mi?
3. En çok $2^{20}$ avro ödeyebilen bir kumarhanede oynanan St Petersburg oyununda oyuncunun ortalama kazancını bulun.
:::
