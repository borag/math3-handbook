---
title: Çözümler
source: content/P5-information-theory/06-universal-coding/solutions.md
source_hash: "c16af22f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:lziv-opening
1. Olasılıklar $\frac12$, $\frac14$, $\frac12$ ve $\frac58$, çarpım $\frac5{128}$'dir. 0010 ve 1000 için olanla aynıdır, çünkü üç metinde de üç sıfır ve bir tane bir vardır.
2. Sayım $k = 0$'dır ve bu 10 bit gerektirir. Hiç bir içermeyen yalnızca bir kelime vardır, bu yüzden ikinci parçanın $\lceil \log 1 \rceil = 0$ biti vardır. Toplam 10 bittir.
3. Okuyucu aynı olasılıkları hesaplamalıdır ve yalnızca şimdiki bitten önceki bitleri bilir.
:::

::: answer chk:lziv-redundancy
1. Dağılım $q^* = \frac1{3 \cdot 2} = \frac16$ verir. En iyi para $\theta = \frac12$'dir ve $\frac14$ verir. Pişmanlık $\log \frac64 = 0.585$'tir.
2. Düzgün dağılımın kendisi. Pişmanlığı her kelime için 0'dır. Başka herhangi bir dağılım için bir kelimenin olasılığı $2^{-n}$'den küçüktür, bu yüzden o kelimede pişmanlığı pozitiftir.
3. Her kelime ve $\mathcal{P}$'deki her $p$ dağılımı için $q(x^n) \ge \frac1M p(x^n)$'dir. Demek ki $\log \frac{p(x^n)}{q(x^n)} \le \log M$ olur.
:::

::: answer chk:lziv-kt
1. Tahmin edici $\frac{1/2}6 = \frac1{12}$ verir. 1 ekleyen kural $\frac17$ verir.
2. $\kappa(2, 2) = \frac{(\frac12 \cdot \frac32)^2}{4!} = \frac3{128}$'dir. Böyle altı metin vardır ve birlikte $\frac{18}{128} = \frac9{64}$ alırlar.
3. Bitlerin yarısı 1'dir. Demek ki bağlam olmadan maliyet, $1000$ bit ile yaklaşık 5.3 bitlik bir pişmanlığın toplamı, yani yaklaşık 1005 bittir. $k = 1$ ile ilk bit 1 bit tutar. Bir 0'dan sonra 500 kez hep 1, bir 1'den sonra 499 kez hep 0 gelir. @eq:lziv-kt-zeros gereğince iki listenin her biri yaklaşık $\frac12 \log (500 \pi) = 5.3$ bit tutar. Toplam yaklaşık 12 bittir.
:::

::: answer chk:lziv-price
1. $n = 1$ için $K$ sayımı bitin kendisidir, bu yüzden fazlalık $\log 2 - h(\theta) = 1 - h(\theta)$'dır. En büyük değeri $\theta = 0$ ve $\theta = 1$ içindir ve orada 1 bittir.
2. Fazlalık bütün paralar için bir $r$ sayısının altında olsaydı ortalama da $r$'nin altında olurdu.
3. $q$ dağılımı iki dağılımın her birinin en az yarısı kadardır. Demek ki $\theta = 0.3$'te en çok 1 bit, başka her parada en çok $\frac12 \log n + 2$ bit öder.
:::

::: answer chk:lziv-parsing
1. Öbekler $0 \mid 01 \mid 011 \mid 1 \mid 010$, çiftler $(0, 0), (1, 1), (2, 1), (0, 1), (2, 0)$'dır.
2. İşaretçinin $\lceil \log 200 \rceil = 8$ biti, harfin $\lceil \log 26 \rceil = 5$ biti vardır, toplam 13 bit.
3. Yeni bir öbek, kendisinden önceki bir öbekten bir harf uzundur. Demek ki $j$ numaralı öbeğin en çok $j$ harfi vardır ve bu, eski olan bir son öbek için de geçerlidir. Bu, $n \le 1 + 2 + \cdots + c = \frac{c (c + 1)}2 < \frac{(c + 1)^2}2$ verir.
:::

::: answer chk:lziv-optimal
1. $k = 0$ için bütün öbeklerin durumu aynı boş kelimedir ve yedisi de yenidir. İki öbeğin uzunluğu 1, dört öbeğinki 2, birininki 3'tür. Toplam $2 \log 2 + 4 \log 4 + 0 = 10$'dur.
2. İlk adımda. $k + 1$ harfli her kelimenin sıklığı olasılığına yakınsamalıdır.
3. $Q(0) = 1$ olan model. Önerme $c \log c \le n \eta_0(n)$ der. Sol taraf yaklaşık $\sqrt{2n} \log \sqrt{2n}$'dir ve bu, büyük $n$ için $n \eta_0(n)$'den çok daha küçüktür.
:::

::: answer chk:lziv-recurrence
1. Kac lemması gereğince $\frac1{0.01} = 100$'dür.
2. $E(1) = 1$, $E(2) = 0100$, $E(3) = 0101$ ve $E(4) = 01100$'dır.
3. $R = 1$'dir. Okuyucu bir yer geride duran harfi kopyalar. İlk kopyadan sonra bu, bir adım önce yazdığı harftir, bu yüzden devam edebilir.
:::

## Alıştırmalar

::: solution exr:lziv-cut
Öbekler $0 \mid 00 \mid 1 \mid 10 \mid 100 \mid 1$'dir ve sonuncusu eskidir. Çiftler şunlardır:
$$ (0, 0), (1, 0), (0, 1), (3, 0), (4, 0), (3, \cdot) . $$
İşaretçilerin 0, 1, 2, 2, 3 ve 3 biti vardır. Kod kelimesi, virgüller olmadan, 0, 10, 001, 110, 1000, 011'dir. $11 + 5 = 16$ biti vardır.
:::

::: solution exr:lziv-decode
1. Öbekler $a$, $ab$, $b$, $aba$, $abab$, $b$'dir, bu yüzden metin $aabbabaababb$'dir.
2. Birinci öbek 1 harfidir. Sonraki işaretçinin bir biti vardır: 1. Harf ise 0'dır. Bu 10 verir. Sonra 01 işaretçisi ve 1 harfi, yani 11 gelir. Sonra 00 işaretçisi ve 0 harfi, yani 0 gelir. Şimdi 6 harf vardır. 011 işaretçisi 11 demektir ve 1 harfi 111 verir. Metin 110110111'dir ve 9 biti vardır.
:::

::: solution exr:lziv-by-hand
001 için olasılıklar $\frac12$, $\frac34$ ve $\frac{1/2}3 = \frac16$'dır. 010 için $\frac12$, $\frac14$ ve $\frac{3/2}3 = \frac12$'dir. 100 için $\frac12$, $\frac14$ ve $\frac12$'dir. Her çarpım $\frac1{16}$'dır.

En iyi paranın 1 gösterme olasılığı $\frac13$'tür. Pişmanlık $4 - 3 h(\frac13) = 4 - 2.755 = 1.245$'tir. Sınır $\frac12 \log 3 + 1 = 1.792$'dir.
:::

::: solution exr:lziv-zeros
$\kappa(n, 0)^2 = \prod_{i=1}^n \frac{(2i - 1)^2}{(2i)^2}$'dir.

Alt sınır için, $i \ge 2$ iken $(2i - 1)^2 = 4i(i - 1) + 1 \ge 4 i (i - 1)$ olduğunu kullanın. Bu çarpanlar en az $\frac{i - 1}i$, çarpımları en az $\frac1n$'dir. $i = 1$ için çarpan $\frac14$'tür.

Üst sınır için $(2i)^2 \ge (2i - 1)(2i + 1)$ olduğunu kullanın. Her çarpan en çok $\frac{2i - 1}{2i + 1}$'dir ve bu sayıların çarpımı $\frac1{2n + 1}$'dir.

Metin için en iyi para ona 1 olasılığını verir, bu yüzden pişmanlık $-\log \kappa(n, 0)$'dır. $\frac12 \log (2n + 1)$ ile $\frac12 \log (4n) = \frac12 \log n + 1$ arasındadır.
:::

::: solution exr:lziv-round
1. Logaritma konkavdır, bu yüzden @thm:jensen gereğince
$$ D(p \,\Vert\, q) \le \log \Big( \frac{t^2}\theta + \frac{(1 - t)^2}{1 - \theta} \Big) = \log \Big( 1 + \frac{(t - \theta)^2}{\theta (1 - \theta)} \Big) , $$
olur ve $\log(1 + z) \le z \log e$'dir.

2. $t = \frac kn$ olsun. $\theta_j$ parası için kod, en iyi paradan $n D(p \,\Vert\, q)$ bit fazla öder. $[0, 1]$'deki her $t$ için $\lvert t - \theta_j \rvert \le \frac1{2M} \le \frac1{2 \sqrt n}$ olan bir $\theta_j$ vardır. Demek ki yuvarlamanın maliyeti en çok $n \log e \cdot \frac1{4n} \cdot \frac1{\theta_j (1 - \theta_j)}$'dir.

$n = 1000$ için $M = 32$'dir ve $j$ numarası 5 bit gerektirir. 0.1'e en yakın değer $\theta_4 = \frac{3.5}{32} = 0.109$'dur. Yuvarlamanın maliyeti $1000 \cdot D = 0.67$ bit, sınır 3.70'tir. Demek ki fazladan maliyet 5.67 bittir. 0 ile 1 arasındaki sabit bir $t$ için bütün bedel, $\log M = \frac12 \log n$ ile sınırlı bir sayının toplamıdır.

3. En yakın değer $\theta_1 = \frac1{2M}$'dir. Metin $n \log \frac1{1 - 1/(2M)}$ bit, yani yaklaşık $\frac{\sqrt n}2 \log e$ bit tutar. $n = 1000$ için bu 22.7 bittir. Izgara uçların yakınında fazla kabadır. Orada daha ince olan bir ızgara, örneğin $\theta_j = \sin^2 \frac{\pi (j - 1/2)}{2M}$, bunu düzeltir.
:::

::: solution exr:lziv-letters
1. Kaynağın olasılıkları $p_1, \ldots, p_m$ olsun. Soru $i$, harf $1, \ldots, i - 1$'den biri değilken sorulur ve cevabı kaynak altında $r_i = \frac{p_i}{p_i + \cdots + p_m}$ olasılıkla evettir. (Payda 0 ise ve kaynak metne pozitif bir olasılık veriyorsa soru hiçbir zaman sorulmaz.) Bir harfin olasılığı, cevaplarının olasılıklarının çarpımıdır. Demek ki metnin kaynak altındaki maliyeti, soru $i$'nin cevaplarının $r_i$ parası için maliyetlerinin $i$ üzerinden toplamıdır.

Soru $i$, $n_i \le n$ kez sorulsun. $n_i \ge 1$ ise @thm:lziv-kt gereğince sorunun tahmin edicisi $r_i$ parasından en çok $\frac12 \log n_i + 1$ bit fazla öder. $n_i = 0$ ise maliyet yoktur. $m - 1$ soru vardır, bu yüzden toplam en çok $(m - 1)(\frac12 \log n + 1)$'dir.

2. $n$ harflik bir metin için paydalar, her sırada, $\frac m2, 1 + \frac m2, \ldots, n - 1 + \frac m2$'dir. $a$ harfinin payları, $n_a$ harfin metindeki sayımı olmak üzere, bu sırayla $\frac12, \frac32, \ldots, n_a - \frac12$'dir. Demek ki çarpım yalnızca sayımlara bağlıdır.
:::

::: solution exr:lziv-rule-one
1. En iyi para metne 1 olasılığını verir. Tahmin edicinin pişmanlığı $-\log \kappa(n, 0)$, yani yaklaşık $\frac12 \log (\pi n)$'dir. Öteki kural $\frac1{n + 1}$ verir, bu yüzden pişmanlığı $\log (n + 1)$'dir ve neredeyse iki katıdır.

2. $a$ ve $b$ sayımlar olsun. $\frac12 \cdot \frac32 \cdots (a - \frac12) = \frac{(2a)!}{4^a a!}$'dir. $q^*$'ın @eq:lziv-uniform-mixture içindeki değeriyle
$$ \frac{\kappa(a, b)}{q^*} = \frac{(2a)! \, (2b)!}{4^n a! \, b! \, n!} \cdot \frac{(n + 1)!}{a! \, b!} = (n + 1) \, \binom{2a}a 4^{-a} \, \binom{2b}b 4^{-b} . $$
olur. @thm:stirling gereğince $a \to \infty$ için $\binom{2a}a 4^{-a} \sim \frac1{\sqrt{\pi a}}$'dır. Demek ki bölüm $\frac1{\pi \sqrt{t (1 - t)}}$'ye yakınsar. Bölüm 1'in altındaysa, yani $t (1 - t) > \frac1{\pi^2}$ ise 1 ekleyen kural daha iyidir. $t (1 - t) = \frac1{\pi^2}$ denkleminin kökleri 0.114 ve 0.886'dır. Demek ki 1 ekleyen kural bunların arasında kazanır. @sec:lziv-opening kısmındaki metin için $t = 0.1$'dir; bu, aralığın biraz dışındadır ve orada tahmin edici 0.08 bitle kazanır.
:::

::: solution exr:lziv-one-letter
1. Sıfırların öbeklerinin $1, 2, 3, \ldots$ harfi vardır ve sonuncusu daha kısa ve eski olabilir. Demek ki $c$, $1 + 2 + \cdots + c \ge n$ olan en küçük sayıdır. Bu, $c^2 + c \ge 2n$ der, bu yüzden $c \ge \frac{\sqrt{8n + 1} - 1}2$ olur. Herhangi bir metinde, @sec:lziv-parsing kısmının üçüncü cevabı gereğince, $j$ numaralı öbeğin en çok $j$ harfi vardır. Demek ki $\frac{c (c + 1)}2 \ge n$ her metin için geçerlidir.

2. $\sqrt{8n + 1} \le \sqrt{8n} + 1$ olduğundan $c < \sqrt{2n} + 1$'dir. Alfabede iki harf varken @eq:lziv-length, harf başına en çok $\frac{\sqrt{2n} + 1}n \big( \log (\sqrt{2n} + 1) + 2 \big)$ maliyet verir ve bu 0'a yakınsar.
:::

::: solution exr:lziv-period
1. Her uzunluk için metinde yalnızca iki farklı kelime vardır: biri 0 ile, öteki 1 ile başlar. $c'$, eskiyse sonuncusu olmadan, öbeklerin sayısı olsun. Bu kelimeler farklıdır, bu yüzden uzunluklarının toplamı en az $c'$ terimli $1 + 1 + 2 + 2 + \cdots$ toplamıdır. $c' = 2j$ için toplam $j (j + 1)$, $c' = 2j + 1$ için $(j + 1)^2$'dir. İkisi de $\frac{c'^2}4$'ten büyüktür. Demek ki $c' < 2 \sqrt n$ ve $c < 2 \sqrt n + 1$ olur. @eq:lziv-length gereğince harf başına maliyet 0'a yakınsar. $H(X^n) = 1$ olduğundan entropi oranı da 0'dır.

2. Birlerin sayısı $\frac n2$ ya da $\frac{n \pm 1}2$'dir. Pişmanlık en az 0'dır, bu yüzden maliyet en az $n \, h(\frac kn)$'dir ve bu $n (1 - o(1))$'dir. Harf başına yaklaşık 1 bittir.
:::

::: solution exr:lziv-clock
1. Düzgün dağılım durağandır: her saate iki komşusundan $p$ ve $1 - p$ olasılıklarıyla ulaşılır. Zincir indirgenemezdir, bu yüzden bu başlangıçla ergodik bir kaynaktır (@prop:aepr-chains-ergodic). @thm:lziv-kac gereğince ortalama süre, $p$ ne olursa olsun, her saat için 12'dir. Yürüyen, başlangıcından önceki zamanı unutur, bu yüzden sabit bir başlangıçtan ortalama da 12'dir.

2. Bir 0'dan sonra sonraki harf 0.9 olasılıkla 0'dır. Yoksa zincir 1 durumunda bekler ve $r \ge 2$ için $\mathbb{P}(R = r \mid X_1 = 0) = 0.1 \cdot 0.6^{r - 2} \cdot 0.4$ olur. Ortalama $0.9 + 0.1 \cdot (1 + \frac1{0.4}) = 1.25$'tir. Kac lemması $\frac1{0.8} = 1.25$ verir.
:::

::: solution exr:lziv-integers
1. Okuyucu $d$'yi okur ve o zaman ardından gelen basamakların $d - 1$ sayısını bilir. $d = \lfloor \log k \rfloor + 1 \le 1 + \log k$ ve $d$ için @eq:lziv-integers ile uzunluk en çok şudur:
$$ \log k + \log (1 + \log k) + 2 \log \big( 1 + \log (1 + \log k) \big) + 1 . $$

2. @thm:srcd-mcmillan gereğince tek türlü çözülebilen bir kod için $\sum_k 2^{-\ell(k)} \le 1$'dir. $\ell(k) \le \log k + c$ ise $2^{-\ell(k)} \ge 2^{-c} \cdot \frac1k$ olur. $\frac1k$ sayılarının toplamı sonsuzdur (@prop:harmonic-diverges).

3. Şimdi $k \ge 2$ için $2^{-\ell(k)} \ge 2^{-c} \cdot \frac1{k \log k}$'dir. $\frac1{k \log k}$ sayıları azalır. @prop:ser-condensation gereğince toplamları, ancak ve ancak $2^j \cdot \frac1{2^j j} = \frac1j$'nin $j \ge 1$ üzerinden toplamı sonluysa sonludur ve bu toplam sonlu değildir.
:::

::: solution exr:lziv-betting
1. $q_i(x_i)$, paranın gelen bitin üzerindeki kısmı olsun. Para $2 q_i(x_i)$ ile çarpılır. $n$ bitten sonra $2^n \prod_i q_i(x_i)$'dir. Kısımlar önceki bitlere bağlı olabilir ve her bitten önce toplamları 1'dir. Demek ki çarpımları $\{0, 1\}^n$ üzerinde bir $q$ dağılımıdır; bunu görmek için önce son bit üzerinden toplayın. Paranın logaritması $n - \log \frac1{q(x^n)}$'dir.

2. Metnin maliyeti 474.31 bittir, bu yüzden logaritma 525.69'dur. Para sonuçta 525.69 kez iki katına çıkar. 0.1 olasılığını baştan bilen bir oyuncunun parası 531.00 kez iki katına çıkar.
:::

::: solution exr:lziv-orders
1. $q(x^n) \ge 2^{-j-1} q_j(x^n)$'dir. İki tarafın da çarpmaya göre tersinin logaritmasını alın.

2. Kaynak durağan ve $k \ge 0$ olsun; $Q(\cdot \mid s)$, $X^k = s$ verildiğinde $X_{k+1}$'in koşullu dağılımı olsun. Madde 1 ve @prop:lziv-contexts gereğince $q$ altındaki maliyet en çok
$$ \sum_{i=k+1}^n \log \frac1{Q(X_i \mid X_{i-k} \ldots X_{i-1})} + 2k + 1 + 2^k \Big( \frac12 \log n + 1 \Big) . $$
olur. Kaynak durağandır, bu yüzden toplamın her teriminin beklenen değeri $H(X_{k+1} \mid X^k)$'dir. Aritmetik kod en çok 2 bit ekler. $n$'ye bölün. Harf başına ortalama maliyetin üst limiti en çok $H(X_{k+1} \mid X^k)$'dir. Bu her $k$ için geçerlidir ve @thm:aepr-rate-exists gereğince bu sayılar $\overline H$'ye düşer. @def:lziv-universal tanımından sonra gördüğümüz gibi, $\overline H$ alt sınırı her kod için geçerlidir.

3. $x^i$ bitlerinden sonra sonraki bit
$$ \frac{\sum_j 2^{-j-1} q_j(x^i 1)}{\sum_j 2^{-j-1} q_j(x^i)} . $$
olasılıkla 1'dir. Bu, tahmin edicilerin verdiği olasılıkların, $2^{-j-1} q_j(x^i)$ ağırlıklı bir ortalamasıdır. Şimdiye kadar iyi tahmin eden bir mertebe büyük bir ağırlık alır. Toplam sonuçta sonludur: bütün $j > i$ mertebeleri her bite $\frac12$ olasılığını vermiştir ve sonrakine de bunu verir, bu yüzden ağırlığı $2^{-i-1} \cdot 2^{-i}$ olan tek bir terim oluştururlar.
:::

::: solution exr:lziv-return
1. $1, 2, \ldots$ yerlerindeki $n$ harflik bloklar durağan bir kaynaktır ve $R_n$, ilk blok geri gelene kadar geçen süredir. @thm:lziv-kac gereğince $\mathbb{E}(R_n \mid X^n = w) \le \frac1{p(w)}$'dir. Markov eşitsizliği (@thm:markov-inequality) her $w$ için
$$ \mathbb{P}\Big( R_n > \frac{2^{n \varepsilon}}{p(w)} \,\Big|\, X^n = w \Big) \le 2^{-n \varepsilon} $$
verir. $w$ üzerinden ortalama alın.

2. Olay, $i = 1, \ldots, n$ için $X_{r + i} = X_i$ olduğunu söyler. $X_{r+1}, X_{r+2}, \ldots, X_{r+n}$ harflerini bu sırayla gözden geçirin. $X_{r+i}$'den önceki bütün harfler bilinince $X_i$ bilinir ve $X_{r+i}$ onlardan bağımsızdır. Demek ki en çok $\lambda$ olasılıkla $X_i$'ye eşittir. Böyle $n$ çarpanın çarpımı en çok $\lambda^n$'dir. $H > 0$ olduğundan en az iki harfin olasılığı pozitiftir ve $\lambda < 1$'dir. Bu, bütün $r \ge 1$ için işe yarar.

3. *Üst taraf.* @thm:aepr-iid gereğince $\frac1n \log \frac1{p(X^n)} \to H$ yakınsaması olasılıkta geçerlidir. Madde 1 ile, $\frac1n \log R_n > H + 2 \varepsilon$ olasılığı 0'a yakınsar.

*Alt taraf.* $0 < 2 \varepsilon < H$ olsun ve $G_n$, $p(X^n) \le 2^{-n (H - \varepsilon)}$ olayı olsun. Olasılığı 1'e yakınsar. $r \ge n$ için $r + 1$ yerindeki blok $X^n$'den bağımsızdır, bu yüzden
$$ \mathbb{P}\big( G_n, \ X_{r+1} \ldots X_{r+n} = X^n \big) = \sum_w p(w)^2 \le 2^{-n (H - \varepsilon)} , $$
olur; burada toplam $p(w) \le 2^{-n(H - \varepsilon)}$ olan kelimeler üzerindendir. Bunu $n$'den $2^{n (H - 2 \varepsilon)}$'a kadar $r$ sayıları üzerinden toplayın ve $r < n$ için madde 2'yi kullanın. Buradan şu çıkar:
$$ \mathbb{P}\big( G_n, \ R_n \le 2^{n (H - 2 \varepsilon)} \big) \le n \lambda^n + 2^{-n \varepsilon} \to 0 . $$
:::

::: solution exr:lziv-long
1. Listedeki bir $w$ kelimesinin başında, daha kısa bütün kelimeler öbek olarak gelmiştir, $w$ ise gelmemiştir. Demek ki orada başlayan en kısa yeni kelime $w$'dir. $j$ bitlik $2^j$ kelime vardır, bu yüzden şu geçerlidir:
$$ c = \sum_{j=1}^k 2^j = 2^{k+1} - 2 , \qquad n = \sum_{j=1}^k j \, 2^j = (k - 1) \, 2^{k+1} + 2 . $$

2. $\log c = k + 1 + \log (1 - 2^{-k})$'dir. $0 \le z \le \frac12$ için konkav $\log (1 - z)$ fonksiyonu en az $-2z$'dir. Demek ki $c \log c \ge c (k + 1) - c \, 2^{1 - k} > c (k + 1) - 4$ olur. O zaman
$$ c \log c - n > (k + 1) 2^{k+1} - 2 (k + 1) - 4 - (k - 1) 2^{k+1} - 2 = 2^{k+2} - 2k - 8 . $$
olur. $k = 2$ için bu 4'tür ve $k$ ile büyür. Örneğin $k = 2$ için $n = 10$, $c = 6$ ve $c \log c = 15.5$'tir. $c (k + 1) \ge c \log c > n$ ve $\frac{c (k + 1)}n \to 1$ olduğundan $\frac{c \log c}n \to 1$ da olur.

3. Olasılıkları $\frac12, \frac12$ olan 0 mertebeli modelin maliyeti her metinde $n$'dir. Demek ki $\eta_0(n)$'nin yerine konan her sayı en az şudur:
$$ \frac{c \log c - n}n > \frac{2^{k+2} - 2k - 8}{(k - 1) 2^{k+1} + 2} . $$
$k + 1 + \log(k - 1)$'e, 0'a yakınsayan bir terim farkıyla eşit olan $\log n$ ile çarpın. Çarpım $k \to \infty$ için 2'ye yakınsar. Demek ki sonsuz sayıda $n$ için $2 - \varepsilon$'dan büyüktür.
:::

::: solution exr:lziv-best-law
1. @eq:lziv-best-coin gereğince en iyi para, $k$ tane bir içeren $x^n$ kelimesine $2^{-n h(k/n)}$ olasılığını verir. Bu sayıların bütün kelimeler üzerinden toplamı $S_n$'dir. Demek ki $q(x^n) = \frac{2^{-n h(k/n)}}{S_n}$ bir dağılımdır ve pişmanlığı her kelime için $\log S_n$'dir. Başka herhangi bir dağılımın bir kelimedeki değeri $q$'nunkinden küçüktür ve orada pişmanlığı $\log S_n$'den büyüktür.

2. $j \ge 1$ için $j! = s_j \sqrt{2 \pi j} \, (\frac je)^j$ yazın. @thm:stirling gereğince $s_j \to 1$'dir. $1 \le k \le n - 1$ için kuvvetler birbirini götürür ve
$$ \binom nk 2^{-n h(k/n)} = \frac{s_n}{s_k s_{n-k}} \, \sqrt{\frac n{2 \pi k (n - k)}} = \frac{s_n}{s_k s_{n-k}} \cdot \frac1{\sqrt{2 \pi n}} \, f\Big( \frac kn \Big) , \qquad f(t) = \frac1{\sqrt{t (1 - t)}} . $$

olur. Önce $s$ sayılarını dışarıda bırakıyoruz. $f$ fonksiyonu $(0, \frac12]$ üzerinde azalır, $[\frac12, 1)$ üzerinde artar. Demek ki $\frac1n \sum_{k=1}^{n-1} f(\frac kn)$ toplamını integralle aralık aralık karşılaştırabiliriz. Toplam en çok $\int_0^1 f$'dir. En az ise, $\int_{1/n}^{1 - 1/n} f$'den $\frac12$'nin yanındaki aralıklar üzerindeki $\frac1n \max(f)$ terimi çıkarılınca kalan sayı kadardır ve bu terim 0'a yakınsar. Demek ki toplam, değeri @prop:lziv-kt-product önermesinin ispatından gelen $\int_0^1 f(t) \, dt = \pi$'ye yakınsar. Buradan şu çıkar:
$$ \frac1{\sqrt{2 \pi n}} \sum_{k=1}^{n-1} f\Big( \frac kn \Big) \sim \frac{\pi n}{\sqrt{2 \pi n}} = \sqrt{\frac{\pi n}2} . $$

Şimdi $\varepsilon > 0$ olsun. $K \le k \le n - K$ olan bütün $n$ ve $k$ için $\frac{s_n}{s_k s_{n-k}}$'nin $1 - \varepsilon$ ile $1 + \varepsilon$ arasında olduğu bir $K$ sayısı vardır. $S_n$'nin öteki terimleri en çok $2K$ tanedir. Her biri bir sayımın olasılığıdır, bu yüzden en çok 1'dir. $s$ sayıları olmadan aynı terimler de sınırlıdır. Demek ki toplamı sınırlı bir sayı kadar değiştirirler, oysa $\sqrt{\pi n/2} \to \infty$'dur. Bu, $S_n \sim \sqrt{\pi n/2}$ verir ve logaritması iddiadır.

3. $S_2 = 1 + 2 \cdot \frac14 + 1 = \frac52$'dir, bu yüzden en iyi en büyük pişmanlık $\log \frac52 = 1.322$'dir. Tahmin edici için $\kappa(2, 0) = \frac38$ ve $\kappa(1, 1) = \frac18$'dir. Pişmanlıkları $\log \frac83 = 1.415$ ve $\log 8 - 2 = 1$'dir, bu yüzden en büyük pişmanlığı 1.415'tir.

$n = 1000$ için $\log S_n = 5.333$ elde ederiz ve $\frac12 \log (500 \pi) = 5.309$'dur. Bu dağılım iyidir, ama $n$ ve $n + 1$ uzunluğundaki metinler için değerleri birbirine uymaz, bu yüzden $n$ bilinmiyorken harf harf kullanılamaz. Xie ve Barron böyle dağılımları ayrıntılı olarak inceler [@xiebarron2000].
:::

::: solution exr:lziv-files
`examples/P5/universal/` içindeki `Parse`, `CodeLength` ve `Cost` fonksiyonlarını, ikinci dosya için de `Chain(1, 100000)`'i kullandık. Tablo bayt başına biti verir. 0 ile 3 arasındaki sütunlar, başlangıç değeri $\frac12$ olan tahmin edicilerdir.

| Dosya | Bayt | Öbek | Lempel-Ziv | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| sayılar | 108 894 | 20 036 | 3.931 | 3.357 | 3.241 | 3.629 | 4.940 |
| zincir | 100 000 | 5622 | 1.099 | 0.735 | 0.591 | 0.609 | 0.638 |
| çarpımlar | 144 696 | 22 317 | 3.321 | 3.525 | 2.833 | 2.768 | 3.396 |

$\frac1{32}$ başlangıç değeriyle tahmin ediciler şunları verir:

| Dosya | 0 | 1 | 2 | 3 |
| --- | --- | --- | --- | --- |
| sayılar | 3.346 | 3.161 | 3.200 | 3.900 |
| zincir | 0.722 | 0.569 | 0.571 | 0.575 |
| çarpımlar | 3.517 | 2.756 | 2.402 | 2.441 |

Her tahmin edici, 256 baytın çoğunun gelmediğini öğrenmelidir. $\frac12$ başlangıç değeriyle, hiç gelmeyen baytlar her bağlamın başında birlikte 121 ile 127 arasında sayım tutar ve uzun bağlamlar bu bedeli birçok kez tekrarlar. $\frac1{32}$ değeri onu küçültür. Zincir için doğru mertebe 1'dir ve $\frac1{32}$ ile 0.569 oranına ulaşır. Lempel-Ziv kodu her yeni harf için 8 bit öder ve burada daha çok kaybeder. 1'den 20 000'e kadar bütün sayıların, sırayla, kısa bir betimlemesi vardır, ama tablodaki hiçbir kod onu bulmaz, çünkü hiçbiri sayı sayamaz.
:::

::: solution exr:lziv-lean-order
Birinden ötekine komşuların yer değiştirmeleriyle ulaşabiliyorsak iki metin birbirinin permütasyonudur. `List.Perm` tipinde her adım türü için bir durum vardır. Farklı iki bitin yer değiştirmesi için iki çarpım da aynı üç çarpanı içerir ve `ring` bunları karşılaştırır. $a$ ve $b$ sayımları tümevarımda serbest olmalıdır, çünkü bir bit okununca değişirler.

```lean
import Mathlib.Data.List.Perm.Basic
import Mathlib.Tactic

def kt : ℕ → ℕ → List Bool → ℚ
  | _, _, [] => 1
  | a, b, false :: x => (a + 1 / 2) / (a + b + 1) * kt (a + 1) b x
  | a, b, true :: x => (b + 1 / 2) / (a + b + 1) * kt a (b + 1) x

theorem kt_perm {x y : List Bool} (h : x.Perm y) (a b : ℕ) :
    kt a b x = kt a b y := by
  induction h generalizing a b with
  | nil => rfl
  | cons c _ ih => cases c <;> simp only [kt, ih]
  | swap c d x =>
    cases c <;> cases d <;> simp only [kt] <;> push_cast <;> ring
  | trans _ _ ih₁ ih₂ => rw [ih₁, ih₂]

example : kt 0 0 [false, false, true, false] = 5 / 128 := by norm_num [kt]
```
:::
