---
title: Kesikli bir rastgele değişkenin beklenen değeri
source: content/P1-probability/04-expectation/01-exp-discrete.md
source_hash: "2b7b6854"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hilesiz bir parayı ilk turaya kadar atın ve $N$ atış sayısı olsun. O zaman $n = 1, 2, 3, \ldots$ için $\mathbb{P}(N = n) = 2^{-n}$ olur. Ortalama kaç atışa ihtiyacınız var? Açılıştaki zarın altı değeri vardı ve biz $\sum x \, p(x)$ ağırlıklı ortalamasını aldık. Burada aynı tarif bir seri verir,
$$ 1 \cdot \tfrac12 + 2 \cdot \tfrac14 + 3 \cdot \tfrac18 + 4 \cdot \tfrac{1}{16} + \cdots , $$
ve şunu sormamız gerekir: bu seri yakınsar mı ve toplamı terimlerin sırasına bağlı mıdır?

## Tanım

$X$, $p_X$ olasılık kütle fonksiyonuna sahip bir kesikli rastgele değişken olsun (@def:pmf). Yani $X$ değerlerini sayılabilir bir $S$ kümesinden alır ve $x \in S$ için $p_X(x) = \mathbb{P}(X = x)$ olur. $S$ içindeki değerlerin genel olarak doğal bir sırası yoktur: $S$ tam sayılar da olabilir, rasyonel sayılar da. Bu yüzden sıraya bağlı olmayan bir toplam isteriz ve @prop:ser-rearrange-absolute gereğince mutlak yakınsaklık böyle bir toplam verir.

::: definition def:expectation-discrete (Kesikli bir rastgele değişkenin beklenen değeri)
$X$, değerlerini sayılabilir bir $S$ kümesinden alan ve $p_X$ olasılık kütle fonksiyonuna sahip bir kesikli rastgele değişken olsun. Şu koşul sağlansın:
$$ \sum_{x \in S} |x| \, p_X(x) < \infty , $$
o zaman $X$'in bir **beklenen değer**i (expectation) vardır; buna ortalama da denir. Beklenen değer şu sayıdır:
$$ \mathbb{E}[X] = \sum_{x \in S} x \, p_X(x) . $$
$|x| \, p_X(x)$ toplamı sonsuzsa $X$'in beklenen değeri yoktur.
:::

::: lean def:expectation-discrete
:::

$S$ sonluysa koşul sağlanır ve $\mathbb{E}[X]$, zarda olduğu gibi sonlu bir ağırlıklı ortalamadır. $S$ sonsuzsa onu $x_1, x_2, \ldots$ diye listeleyin. Koşul, $\sum_k x_k \, p_X(x_k)$ serisinin mutlak yakınsak olduğunu söyler. O zaman her listeleme, @prop:ser-rearrange-absolute gereğince aynı toplamı verir ve $\mathbb{E}[X]$ iyi tanımlıdır.

$X \ge 0$ olan bir rastgele değişkende terimler negatif değildir ve $\sum_x x \, p_X(x)$ toplamının $[0, \infty]$ içinde her zaman bir değeri vardır. Toplam ıraksıyorsa $\mathbb{E}[X] = \infty$ yazarız. Bu kullanışlı bir konuşma biçimidir ama böyle bir $X$'in, @def:expectation-discrete anlamında bir beklenen değeri yoktur.

## Örnekler

::: example ex:exp-discrete-examples (Kesikli rastgele değişkenlerin beklenen değerleri)
1. Hilesiz bir zar: $\mathbb{E}[X] = \frac16 (1 + 2 + \cdots + 6) = \frac{21}{6} = 3.5$.
2. Bir sabit: her sonuçta $X = c$ ise $\mathbb{E}[X] = c \cdot 1 = c$.
3. Bir gösterge: $A$ olayı için $\mathbf{1}_A$, $A$ üzerinde 1, $A$ dışında 0 olsun. O zaman $\mathbb{E}[\mathbf{1}_A] = 0 \cdot \mathbb{P}(A^c) + 1 \cdot \mathbb{P}(A) = \mathbb{P}(A)$. Tura olasılığı $p$ olan ve turaya 1 puan veren bir paranın ortalaması $p$'dir.
4. İlk tura: $\mathbb{E}[N] = \sum_{n \ge 1} n \, 2^{-n}$. Terimler negatif değildir ve oran testi (@thm:ratio-test) serinin yakınsadığını gösterir. Toplamını aşağıda bulacağız.
:::

İlk tura serisini toplamak için tura olasılığı $q \in (0, 1]$ olan bir para alın; böylece $\mathbb{P}(N = n) = (1 - q)^{n - 1} q$ olur. $r = 1 - q$ koyun. $0 \le r < 1$ için $\sum_{n \ge 0} r^n = \frac{1}{1 - r}$ geometrik serisi mutlak yakınsaktır, bu yüzden kendisiyle Cauchy çarpımı $\frac{1}{(1 - r)^2}$ değerine yakınsar (@thm:cauchy-product). Çarpımın $n$'inci terimi $\sum_{k=0}^{n} r^k r^{n-k} = (n + 1) r^n$ olur. Böylece şu eşitlikler bulunur:
$$ \sum_{n=1}^{\infty} n r^{n-1} = \sum_{n=0}^{\infty} (n + 1) r^n = \frac{1}{(1 - r)^2} , \qquad \mathbb{E}[N] = q \sum_{n=1}^{\infty} n (1 - q)^{n-1} = \frac{q}{q^2} = \frac{1}{q} . $$
Hilesiz bir para ortalama 2 atış ister, bir zar da ilk altı için ortalama 6 atış ister. @sec:exp-tail, Cauchy çarpımı olmadan ikinci bir ispat verir.

## Örnek olmayan durumlar

Bir rastgele değişkenin olasılıkları toplamı 1 olabilir ve yine de beklenen değeri olmayabilir. Olasılıkların 0'a gitmesi gerekir ama ağırlıklı toplam için fazla yavaş gidebilirler.

::: example ex:exp-no-mean-discrete (Beklenen değer yok)
1. $n = 1, 2, 3, \ldots$ için $\mathbb{P}(X = n) = \frac{1}{n(n + 1)}$ olsun. Toplam teleskopik olduğundan bu sayıların toplamı 1'dir. Ama şu bulunur:
$$ \sum_{n=1}^{\infty} n \cdot \frac{1}{n(n + 1)} = \sum_{n=1}^{\infty} \frac{1}{n + 1} = \infty $$
Bu ıraksama @prop:harmonic-diverges önermesinden gelir. Yani $\mathbb{E}[X] = \infty$.
2. $X$, 1. maddedeki gibi olsun ve $X = n$ olduğunda $Y = (-1)^n n$ olsun. $\sum_n (-1)^n n \cdot \frac{1}{n(n+1)} = \sum_n \frac{(-1)^n}{n + 1}$ serisi alterne seri testiyle yakınsar ama mutlak yakınsamaz. @thm:riemann-rearrangement gereğince değerlerin yeni bir sırası herhangi bir toplamı verebilir. Bu yüzden hiçbir toplam doğru toplam değildir ve $Y$'nin beklenen değeri yoktur.
:::

## Sonuçlar üzerinden toplam olarak beklenen değer

Kesikli bir olasılık uzayında (@def:discrete-probability-space) sonuçlar üzerinden de toplayabiliriz. Bu biçim, $X$ sonucun karmaşık bir fonksiyonu olduğunda işe yarar.

::: proposition prop:exp-outcome-sum (Sonuçlar üzerinden toplam)
$(\Omega, \mathcal{P}(\Omega), \mathbb{P})$, $p$ ağırlıklarına sahip kesikli bir olasılık uzayı olsun ve $X : \Omega \to \mathbb{R}$ olsun. O zaman $X$'in beklenen değeri ancak ve ancak $\sum_{\omega \in \Omega} |X(\omega)| \, p(\omega) < \infty$ ise vardır ve bu durumda şu eşitlik geçerlidir:
$$ \mathbb{E}[X] = \sum_{\omega \in \Omega} X(\omega) \, p(\omega) . $$
:::

::: proof
$X$'in değerleri sayılabilir bir $S$ kümesi oluşturur ve $x \in S$ için $\{X = x\}$ olayları $\Omega$'yı ayrık parçalara böler. Sayılabilir bir küme üzerinde negatif olmayan terimlerin toplamı, terimleri gruplasak da değişmez, çünkü iki taraf da aynı sonlu toplamların supremumudur; bunu @sec:ps-discrete kısmında gördük. Böylece şu bulunur:
$$ \sum_{\omega \in \Omega} |X(\omega)| \, p(\omega) = \sum_{x \in S} \sum_{\omega : X(\omega) = x} |x| \, p(\omega) = \sum_{x \in S} |x| \, p_X(x) . $$
Bu, ilk iddiayı ispatlar. Toplam sonlu olduğunda aynı gruplama, $X$'in pozitif değerleri için ve negatif değerleri için ayrı ayrı çalışır, çünkü iki toplam da sonludur. İki sonucu birbirinden çıkarın.
:::

::: lean prop:exp-outcome-sum
:::

::: example ex:exp-two-dice (Çözümlü bir örnek: iki zardan büyük olanı)
İki hilesiz zar atın ve $M$, iki sayıdan büyük olanı olsun. $\mathbb{E}[M]$ değerini bulun.

Önce değerlerle. $M \le m$, iki zarın da en çok $m$ göstermesi demektir, bu yüzden $\mathbb{P}(M \le m) = \frac{m^2}{36}$. Buradan $\mathbb{P}(M = m) = \frac{m^2 - (m-1)^2}{36} = \frac{2m - 1}{36}$ olur ve şu bulunur:
$$ \mathbb{E}[M] = \frac{1}{36} \sum_{m=1}^{6} m (2m - 1) = \frac{1 + 6 + 15 + 28 + 45 + 66}{36} = \frac{161}{36} \approx 4.47 . $$
@prop:exp-outcome-sum ile 36 tane $(a, b)$ ikilisi üzerinden $\max(a, b)$ değerlerini toplayıp 36'ya da bölebiliriz. $a = 6$ satırı $6 \cdot 6 = 36$, $a = 5$ satırı $5 \cdot 5 + 6 = 31$ verir ve böyle devam eder. Toplam $36 + 31 + 27 + 24 + 22 + 21 = 161$ olur, yukarıdaki gibi.
:::

::: pitfall pit:exp-not-a-value (Ortalama bir değer olmak zorunda değildir)
Bir zarın ortalaması 3.5'tir ve hiçbir zar 3.5 göstermez. Ortalama en olası değer de değildir: iki zardan büyük olanın ortalaması 4.47'dir ve en olası değeri 6'dır. Ortalama, @fig:exp-balance içindeki gibi bir denge noktasıdır. Uzakta olan ve olasılığı küçük olan bir değer onu çok uzağa kaydırabilir.
:::

::: check chk:exp-discrete
1. Bir rastgele değişken $-1$, $0$, $2$ değerlerini sırasıyla $0.3$, $0.5$, $0.2$ olasılıklarıyla alıyor. Beklenen değerini bulun.
2. Bir piyangoda bir bilet 2 avro. $0.001$ olasılıkla 1000 avro kazandırıyor, aksi hâlde hiçbir şey kazandırmıyor. Bir biletin beklenen kazancını bulun.
3. $n = 1, 2, \ldots$ için $\mathbb{P}(X = n) = \frac{6}{\pi^2 n^2}$ olsun. $X$'in beklenen değeri var mı?
:::
