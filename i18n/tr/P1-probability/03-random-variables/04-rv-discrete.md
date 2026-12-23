---
title: Kesikli rastgele değişkenler
source: content/P1-probability/03-random-variables/04-rv-discrete.md
source_hash: "9b140dca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç atışta gelen tura sayısı dört değer alır ve dağılımını dört sayı betimler. İlk turanın geldiği atış $T$ sonsuz sayıda değer alır: $1, 2, 3, \ldots$. Ancak bu değerler bir listeye dizilebilir ve $(1 - p)^{n-1} p$ olasılıklarının listesi $T$'nin dağılımını betimler. Her iki durumda da her $\mathbb{P}(X \in B)$ olasılığı, $B$ içindeki değerler üzerinden alınan bir toplamdır. Bu kısım, bu fikri kesin hâle getirir.

## Olasılık kütle fonksiyonları

::: definition def:rv-discrete (Kesikli rastgele değişken)
$\mathbb{P}(X \in S) = 1$ olacak şekilde sayılabilir bir $S \subseteq \mathbb{R}$ kümesi varsa, $X$ rastgele değişkenine **kesikli rastgele değişken** (discrete random variable) denir.
:::

::: lean def:rv-discrete
:::

$S$ kümesi sonlu ya da sayılabilir sonsuz olabilir. Sayılabilir bir küme Borel kümesidir, çünkü noktaların sayılabilir bir birleşimidir ve her $\{x\} = [x, x]$ noktası kapalı bir aralıktır. Böylece $\mathbb{P}(X \in S)$ ifadesinin bir anlamı vardır.

::: definition def:pmf (Olasılık kütle fonksiyonu)
$X$ rastgele değişkeninin **olasılık kütle fonksiyonu** (probability mass function, pmf), $p_X(x) = \mathbb{P}(X = x)$ olan $p_X : \mathbb{R} \to [0, 1]$ fonksiyonudur.
:::

::: lean def:pmf
:::

@thm:cdf-properties teoreminin 4. maddesine göre $p_X(x)$, $F_X$'in $x$ noktasındaki sıçramasıdır. Sonraki sonuç, kesikli bir rastgele değişken için pmf'nin bütün olasılıkları belirlediğini söyler.

::: proposition prop:pmf-sums-to-one (Bir pmf'nin toplamı birdir)
$X$, sayılabilir bir $S$ kümesi için $\mathbb{P}(X \in S) = 1$ olan kesikli bir rastgele değişken olsun. O zaman $x \notin S$ için $p_X(x) = 0$ olur ve şu eşitlikler geçerlidir:
$$ \sum_{x \in S} p_X(x) = 1, \qquad \text{ve} \qquad \mathbb{P}(X \in B) = \sum_{x \in B \cap S} p_X(x) \quad \text{şu Borel kümelerinin her biri için: } B . $$
Tersine, $S$ sayılabilir bir küme ve $p : S \to [0, 1]$, $\sum_{x \in S} p(x) = 1$ olan bir fonksiyon olsun. O zaman kesikli öyle bir rastgele değişken $X$ vardır ki her $x \in S$ için $p_X(x) = p(x)$ olur.
:::

::: proof
$x \notin S$ için $\{X = x\}$ olayı, olasılığı 0 olan $\{X \notin S\}$ olayının içinde kalır. Bu yüzden $p_X(x) = 0$ olur.

$B$ bir Borel kümesi olsun. $B \cap S$ kümesi sayılabilirdir ve $\{X \in B \cap S\}$ olayı, $x \in B \cap S$ için $\{X = x\}$ olaylarının ayrık birleşimidir. Sayılabilir toplamsallık $\mathbb{P}(X \in B \cap S) = \sum_{x \in B \cap S} p_X(x)$ eşitliğini verir. Terimler negatif değildir, bu yüzden toplam terimlerin sırasına bağlı değildir (N1, Bölüm 4). Ayrıca $\mathbb{P}(X \in B \setminus S) \le \mathbb{P}(X \notin S) = 0$ olduğundan $\mathbb{P}(X \in B) = \mathbb{P}(X \in B \cap S)$ olur. $B = \mathbb{R}$ alırsak $\sum_{x \in S} p_X(x) = \mathbb{P}(X \in S) = 1$ buluruz.

Karşıtı için, Bölüm 1'deki @def:discrete-probability-space tanımı, $\mathbb{P}(\{x\}) = p(x)$ olan bir $(S, \mathcal{P}(S), \mathbb{P})$ olasılık uzayı verir. Bu uzayda $X(\omega) = \omega$ olsun. Bütün alt kümelerin olay olduğu sayılabilir bir uzayda her fonksiyon bir rastgele değişkendir, $\mathbb{P}(X \in S) = 1$ olur ve $\mathbb{P}(X = x) = \mathbb{P}(\{x\}) = p(x)$ olur.
:::

::: lean prop:pmf-sums-to-one
:::

Kesikli bir rastgele değişkenin dağılım fonksiyonu, sıçramaların toplamıdır:
$$ F_X(x) = \sum_{s \in S, \, s \le x} p_X(s) . $$
Değerler, zarlarda olduğu gibi artan sırayla listelenebiliyorsa, @fig:rv-cdf-discrete içindeki gibi $F_X$ bir merdiven olur.

## Örnekler

Bu dersteki kesikli dağılımların çoğu madenî paralardan ve zarlardan gelir. Bölüm 5 bunları ayrıntılı inceler. Burada dört tanesini şimdiden adlandırıyoruz ve sık sık yeniden karşılaşacağız.

::: example ex:rv-pmf-examples (Dört kesikli dağılım)
1. Tura gelme olasılığı $p$ olan tek bir atış; tura için $X = 1$, yazı için $X = 0$ olsun: $p_X(1) = p$ ve $p_X(0) = 1 - p$. Bu, $p$ parametreli Bernoulli dağılımıdır.
2. Her birinde tura gelme olasılığı $p$ olan $n$ bağımsız atışta gelen tura sayısı $X$. $k$ turalı her dizinin olasılığı $p^k (1 - p)^{n-k}$'dir ve böyle $\binom{n}{k}$ dizi vardır. Bu yüzden şu bulunur:
$$ p_X(k) = \binom{n}{k} p^k (1 - p)^{n-k}, \qquad k = 0, 1, \ldots, n . $$
Binom teoremi $\sum_k p_X(k) = (p + (1 - p))^n = 1$ verir. Bu, binom dağılımıdır. @fig:rv-pmf-bars (a), $n = 4$ ve $p = \frac12$ için bu dağılımı gösterir.
3. İlk turanın geldiği atış $T$; $n \ge 1$ için $p_T(n) = (1 - p)^{n-1} p$. Geometrik seri $\sum_{n \ge 1} (1 - p)^{n-1} p = \frac{p}{1 - (1 - p)} = 1$ verir. Bu, geometrik dağılımdır. @fig:rv-pmf-bars (b), $p = \frac12$ için bu dağılımı gösterir.
4. $\lambda > 0$ için $\{0, 1, 2, \ldots\}$ kümesi üzerindeki $p(k) = e^{-\lambda} \frac{\lambda^k}{k!}$ fonksiyonu bir pmf'dir, çünkü $\sum_k \frac{\lambda^k}{k!} = e^{\lambda}$. Bu, Poisson dağılımıdır. Bir sayfadaki yazım hataları gibi nadir olayları sayar. Nedenini Bölüm 5 açıklar.
:::

::: figure fig:rv-pmf-bars {fig=p1-pmf-bars width=1.0}
Çubuklar olarak iki olasılık kütle fonksiyonu. (a) Hilesiz bir madenî paranın dört atışında gelen tura sayısı, $p(k) = \binom{4}{k} / 16$. (b) Hilesiz bir madenî parayla ilk turanın geldiği atış, $p(n) = 2^{-n}$: sonsuz sayıda çubuk var, her biri öncekinin yarısı kadar ve toplam yükseklik 1.
:::

Kesikli bir rastgele değişkenin değer kümesi yoğun olabilir. $[0, 1]$ aralığındaki rasyonel sayıları $q_1, q_2, q_3, \ldots$ diye listeleyin ve $X$, $q_n$ değerini $2^{-n}$ olasılıkla alsın. O zaman $X$ kesiklidir ve dağılım fonksiyonu $[0, 1]$ içindeki her rasyonel sayıda sıçrar. Bu yüzden $F_X$, $[0, 1]$ aralığının ne kadar kısa olursa olsun hiçbir alt aralığında sabit değildir. Demek ki “kesikli”, birbirinden uzak değerler demek değil, sayılabilir bir değer kümesi demektir.

$[0, 1]$ aralığındaki düzgün seçilmiş nokta kesikli değildir. Her değerin olasılığı 0'dır, bu yüzden sayılabilir her $S$ kümesi için sayılabilir toplamsallık $\mathbb{P}(X \in S) = \sum_{x \in S} 0 = 0$ verir, 1 değil. @sec:rv-distribution-functions kısmındaki trafik ışığı bekleme süresi $W$ de kesikli değildir: 0 değerini $\frac13$ olasılıkla alır ve olasılığının geri kalanı başka sıçrama olmadan $(0, 2]$ üzerine yayılır.

::: example ex:rv-two-dice-pmf (Çözümlü bir örnek: zarların fonksiyonları)
İki zar atın. $D = \lvert X_1 - X_2 \rvert$ farkının pmf'sini ve $D$'nin en az 3 olma olasılığını bulun.

$D = 0$ değeri, $(k, k)$ biçimindeki altı ikiliden gelir. $d = 1, \ldots, 5$ için $X_1 - X_2 = d$ olan ikililer $(d + 1, 1), \ldots, (6, 6 - d)$'dir, yani $6 - d$ ikilidir ve $X_2 - X_1 = d$ olan ikililer $6 - d$ ikili daha verir. Böylece şu bulunur:
$$ p_D(0) = \frac{6}{36}, \qquad p_D(d) = \frac{2(6 - d)}{36} \quad (d = 1, \ldots, 5) . $$
Toplam $\frac{6 + 10 + 8 + 6 + 4 + 2}{36} = 1$ olur. @prop:pmf-sums-to-one önermesine göre $\mathbb{P}(D \ge 3) = p_D(3) + p_D(4) + p_D(5) = \frac{6 + 4 + 2}{36} = \frac13$ olur.
:::

::: pitfall pit:rv-pmf-cdf (Bir pmf, dağılım fonksiyonu değildir)
$p_X(x) = \mathbb{P}(X = x)$ olan pmf ile $F_X(x) = \mathbb{P}(X \le x)$ olan dağılım fonksiyonu farklı fonksiyonlardır. Bir zarın pmf'si 1'den 6'ya kadar her değerde $\frac16$'dır ve $F_X(3) = \frac12$'dir, $\frac16$ değil. Ayrıca bir pmf, sayılabilir çoklukta nokta dışında her noktada sıfırdır. Düzgün seçilmiş nokta gibi kesikli olmayan bir rastgele değişken için pmf her yerde sıfırdır ve size hiçbir şey söylemez.
:::

::: check chk:rv-discrete
1. $k = 0, 1, 2, \ldots$ için $p(k) = c \cdot 3^{-k}$ fonksiyonunun pmf olduğu $c$ sabitini bulun ve bu pmf'ye sahip bir rastgele değişken için $\mathbb{P}(X \ge 2)$ değerini bulun.
2. Hilesiz bir madenî paranın dört atışında gelen tura sayısı $X$ için $\mathbb{P}(X \text{ çift})$ değerini bulun.
3. $X$, $[0, 1]$ aralığında düzgün ise $\max(X, \frac12)$ rastgele değişkeni kesikli midir? $\lfloor 10 X \rfloor$ kesikli midir?
:::
