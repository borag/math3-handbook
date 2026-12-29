---
title: Güçlü yasanın kullanımları
source: content/P3-probability-theory/04-strong-law/07-slaw-uses.md
source_hash: "e5e29073"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Güçlü yasa, tek bir deneyin uzun bir tekrarını sabit bir sayıya çevirir. Bu kısım, bu sayının cevap olduğu dört yeri gösterir. Bunlar bir olay akışının hızı, bir dağılımın biçimi, bir kaynaktaki bilgi ve bir rastgele yürüyüşün salınımlarının büyüklüğüdür.

## Yenileme sayıları

::: example ex:slaw-renewal-gamma (Yedek parçalı bir makine)
Bir parça rastgele bir süre sonra bozulur ve hemen yenisiyle değiştirilir. $T_1, T_2, \ldots$ ömürleri bağımsız ve aynı dağılımlı olsun ve dağılımları, şekli $2$ ve ortalaması $\mu = 2$ olan gama dağılımı olsun. Bu dağılım, ortalaması $1$ olan iki üstel sürenin toplamıdır. $N_t$, $t$ anına kadar yapılan değiştirme sayısı olsun. $10$ tohumuyla program şunu yazdırır:

| $t$ | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ |
| --- | --- | --- | --- | --- | --- |
| $N_t / t$ | $0.4000$ | $0.4500$ | $0.5230$ | $0.5020$ | $0.4989$ |

Hız $1/\mu = 0.5$ değerine yakınsar. Ortalaması $1$ olan üstel ömürlerle ve $21$ tohumuyla hızlar $1.0000$, $0.8000$, $0.9460$, $0.9812$ ve $0.9979$ olur ve $1$'e yakınsar. @fig:slaw-renewal, gama ömürleri için $N_t / t$ değerini çizer.
:::

::: figure fig:slaw-renewal {fig=p3-slaw-renewal width=1.0 panels=2}
Şekli $2$ ve ortalaması $2$ olan gama ömürleriyle yenileme sayıları. (a) $t \le 20$ için $N_t$ sayısı merdiven biçiminde; her değiştirme anında bir çentik vardır. (b) Beş tohumlu yol için $N_t / t$ hızı $\log_{10} t$'ye karşı, $1/\mu = 0.5$ doğrusuyla (kesikli).
:::

::: proposition prop:slaw-renewal (Yenileme sayıları)
$T_1, T_2, \ldots$ bağımsız, aynı dağılımlı ve pozitif olsun ve ortalamaları sonlu bir $\mu$ olsun. $S_n = T_1 + \cdots + T_n$ ve $N_t = \max\{n \ge 0 : S_n \le t\}$ olsun; burada $S_0 = 0$'dır. O zaman şu geçerlidir:
$$ \frac{N_t}{t} \to \frac{1}{\mu} \quad \text{hemen hemen kesin olarak, şu limitte: } t \to \infty . $$
:::

::: proof
@prop:slaw-iid-truncation gereğince, olasılığı $1$ olan bir $E$ olayı üzerinde $S_n / n \to \mu$ olur. $E$'nin bir noktasını sabitleyin. $\mu > 0$ olduğundan $S_n \to \infty$ olur, bu yüzden $N_t$ sonludur. Her $S_n$ sonludur, bu yüzden $t \ge S_n$ olunca $N_t \ge n$ olur ve $N_t \to \infty$ olur. $N_t$'nin tanımına göre şu geçerlidir:
$$ S_{N_t} \le t < S_{N_t + 1} , \quad \text{yani} \quad \frac{S_{N_t}}{N_t} \le \frac{t}{N_t} < \frac{S_{N_t + 1}}{N_t + 1} \cdot \frac{N_t + 1}{N_t} $$
Bu eşitsizlikler $N_t \ge 1$ için geçerlidir. $N_t$ doğal sayılar üzerinden sonsuza ıraksadığı için iki uç da $\mu$'ye yakınsar. Böylece $t / N_t \to \mu$ olur.
:::

::: lean prop:slaw-renewal
:::

$1/\mu$ hızı, $T_1$'in dağılımının başka hiçbir özelliğini gerektirmez. $N_t$'nin hızının ötesindeki incelemesi yenileme teorisidir ve P4 bunu geliştirir.

## Ampirik dağılım fonksiyonu

$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun ve dağılım fonksiyonu $F$ olsun. İlk $n$ değerin ampirik dağılım fonksiyonu şudur:
$$ F_n(x) = \frac1n \, \#\{k \le n : X_k \le x\} . $$
Her sabit $x$ için $\mathbf{1}\{X_k \le x\}$ göstergeleri bağımsız ve aynı dağılımlıdır ve ortalamaları $F(x)$'tir, bu yüzden hemen hemen kesin olarak $F_n(x) \to F(x)$ olur. Aşağıdaki teorem bunu $x$'e göre düzgün hâle getirir.

::: example ex:slaw-glivenko-uniform (Düzgün örneklemler)
$[0, 1]$ üzerinde $F(x) = x$ alın ve $D_n = \sup_x |F_n(x) - F(x)|$ olsun. $6$ tohumuyla program şunu verir:

| $n$ | $10$ | $10^2$ | $10^3$ | $10^4$ |
| --- | --- | --- | --- | --- |
| $D_n$ | $0.1860$ | $0.0608$ | $0.0186$ | $0.0084$ |
| $\sqrt{n} \, D_n$ | $0.588$ | $0.608$ | $0.587$ | $0.841$ |

Uzaklık $0$'a yakınsar ve $\sqrt{n} \, D_n$ $1$ mertebesinde kalır. Demek ki $D_n$, $1/\sqrt{n}$ mertebesindedir. @fig:slaw-glivenko, üç $n$ değeri için $F_n$ ve $F$ fonksiyonlarını çizer.
:::

::: figure fig:slaw-glivenko {fig=p3-slaw-glivenko width=1.0 panels=3}
Düzgün örneklemlerin ampirik dağılım fonksiyonları $F_n$ (basamaklar), $F(x) = x$ (kesikli) karşısında. (a), (b) ve (c) panelleri sırasıyla $n = 10$, $100$ ve $1000$ içindir. Dikey bir çubuk $\lvert F_n - F \rvert$ değerinin en büyük olduğu noktayı işaretler ve panel başlığı bu en büyük farkı, yani $D_n$ değerini verir.
:::

::: proposition prop:slaw-glivenko-cantelli (Glivenko-Cantelli)
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun ve dağılım fonksiyonu $F$ olsun. O zaman şu geçerlidir:
$$ D_n = \sup_{x \in \mathbb{R}} |F_n(x) - F(x)| \to 0 \quad \text{hemen hemen kesin olarak.} $$
:::

::: proof
$F(x-) = \mathbb{P}(X_1 < x)$ yazın ve $F_n(x-)$, $X_k < x$ olan $X_k$ değerlerinin oranı olsun. Her sabit $x$ için, $\mathbf{1}\{X_k \le x\}$ ve $\mathbf{1}\{X_k < x\}$ göstergelerine uygulanan güçlü yasa (@prop:slaw-iid-truncation), hemen hemen kesin olarak $F_n(x) \to F(x)$ ve $F_n(x-) \to F(x-)$ sonucunu verir.

$m \ge 2$ doğal sayısını sabitleyin. $j = 1, \ldots, m - 1$ için $x_j = \inf\{x : F(x) \ge j/m\}$ olsun ve $x_0 = -\infty$, $x_m = \infty$ koyun. $-\infty$'da $F_n$ ve $F$ değeri $0$'dır ve $F_n(\infty-) = F(\infty-) = 1$'dir. $F$ uçlarda $0$'a ve $1$'e yakınsadığı için $1 \le j \le m - 1$ olan her $x_j$ bir gerçek sayıdır. $F$ sağdan sürekli olduğu için $F(x_j) \ge j/m$ olur. $x < x_{j+1}$ için $F(x) < (j+1)/m$ olur, bu yüzden $F(x_{j+1}-) \le (j+1)/m$ olur. Dolayısıyla şu geçerlidir:
$$ F(x_{j+1}-) - F(x_j) \le \frac1m \quad \text{şu değerler için: } j = 0, \ldots, m - 1 . $$
$x_j \le x < x_{j+1}$ olsun. $F_n$ ve $F$ artandır, bu yüzden şunlar geçerlidir:
$$ F_n(x) - F(x) \le F_n(x_{j+1}-) - F(x_j) \le F_n(x_{j+1}-) - F(x_{j+1}-) + \frac1m , $$
$$ F_n(x) - F(x) \ge F_n(x_j) - F(x_{j+1}-) \ge F_n(x_j) - F(x_j) - \frac1m . $$
Böylece $D_n \le R_{n,m} + 1/m$ olur. Burada $R_{n,m}$, $1 \le j \le m - 1$ için $|F_n(x_j) - F(x_j)|$ ve $|F_n(x_j-) - F(x_j-)|$ sayılarının en büyüğüdür. $j = 0$ ve $j = m$ uçları bir şey eklemez, çünkü orada $F_n$ ve $F$ aynıdır. Bunlar sonlu sayıda noktadır, bu yüzden hemen hemen kesin olarak $R_{n,m} \to 0$ olur ve hemen hemen kesin olarak $\limsup_n D_n \le 1/m$ olur. $m = 2, 3, \ldots$ için olayların kesişimini alın.
:::

::: lean prop:slaw-glivenko-cantelli
:::

$D_n$ içindeki supremum bütün gerçek $x$ değerleri üzerindendir, ama hesaplaması kolaydır. Sürekli bir $F$ ve sıralanmış $X_{(1)} \le \cdots \le X_{(n)}$ değerleri için fark, $F_n$'nin bir sıçramasında ya da hemen öncesinde en büyüktür. Böylece şu geçerlidir:
$$ D_n = \max_{1 \le i \le n} \max\Big( \frac{i}{n} - F(X_{(i)}), \; F(X_{(i)}) - \frac{i-1}{n} \Big) . $$
@alg:slaw-glivenko bunu hesaplar.

::: algorithm alg:slaw-glivenko (Bir ampirik dağılımın sup uzaklığı) {lean="none: checked by the Go tests"}
Örneklemi sıralayın, sonra her sıçramadan önceki ve sonraki en büyük farkı alın.

```go file=examples/P3/series/series.go region=glivenko
ys := append([]float64(nil), xs...)
sort.Float64s(ys)
n := float64(len(ys))
d := 0.0
for i, y := range ys {
    f := F(y)
    d = max(d, float64(i+1)/n-f, f-float64(i)/n) // after and before the jump
}
return d
```
:::

## Bir kaynağın entropisi

::: example ex:slaw-entropy (Yanlı bir bit kaynağı)
Bir kaynak bağımsız bitler gönderir ve her bit $p = 0.2$ olasılıkla $1$'dir. $k$ tane $1$ içeren bir $x_1 \cdots x_n$ iletisinin olasılığı $p(x_1 \cdots x_n) = 0.2^k \, 0.8^{n-k}$ olur. Bit başına bilgisi şudur:
$$ -\frac1n \log_2 p(X_1 \cdots X_n) = -\frac1n \sum_{i \le n} \log_2 p(X_i) , $$
bu, ortalaması şu olan bağımsız ve aynı dağılımlı terimlerin bir ortalamasıdır:
$$ H = -0.2 \log_2 0.2 - 0.8 \log_2 0.8 = 0.7219 . $$
$20$ tohumuyla program, $n = 10, 10^2, \ldots, 10^6$ için $1.3219$, $0.7019$, $0.7519$, $0.7273$, $0.7236$ ve $0.7216$ ortalamalarını yazdırır. Güçlü yasa gereğince bunlar hemen hemen kesin olarak $H$'ye yakınsar.
:::

$H$ sayısı kaynağın entropisidir. Örneğin iletiler için bir sonucu vardır. $\delta > 0$ sabitleyin ve bit başına bilgisi $H$'den en çok $\delta$ uzakta olan bir iletiye tipik deyin. Her tipik iletinin olasılığı $2^{-n(H + \delta)}$ ile $2^{-n(H - \delta)}$ arasındadır. Güçlü yasa, hatta zayıf yasa bile, uzun bir iletinin $1$'e yakın bir olasılıkla tipik olduğunu verir. Tipik iletilerin olasılıklarının toplamı en çok $1$ olduğu için bunlardan en çok $2^{n(H + \delta)}$ tane vardır. Böylece uzun bir iletiyi adlandırmak için $n$ bit değil, yaklaşık $nH$ bit yeter. $p = 0.2$ için bu, bitlerin dörtte birinden fazlasını kazandırır. Bu, Shannon'ın kodlama teorisinin başlangıcıdır.

## Güçlü yasanın hızı

Hilesiz işaretler için güçlü yasa $S_n / n \to 0$ der. $S_n$'nin kendisi ne kadar büyüktür? Her sabit $n$ için Chebyshev eşitsizliği, yüksek bir olasılıkla $|S_n|$'i $\sqrt{n}$ mertebesinde yapar. Bütün $n$ değerlerine birden bakıldığında yol daha büyük değerlere dönmeye devam eder ve bu salınımların büyüklüğü $\sqrt{n}$'den biraz daha büyüktür.

::: example ex:slaw-lil-ratios (Bir rastgele yürüyüşün salınımları)
Hilesiz işaretler için program, $n = 10^2, 10^3, \ldots, 10^7$ noktalarında $S_n / \sqrt{2 n \log \log n}$ değerlerini yazdırır:

| tohum | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ | $10^7$ |
| --- | --- | --- | --- | --- | --- | --- |
| $11$ | $-0.916$ | $0.129$ | $-0.778$ | $-0.383$ | $0.014$ | $-0.002$ |
| $12$ | $-0.801$ | $0.064$ | $-0.427$ | $-1.047$ | $0.571$ | $0.775$ |
| $13$ | $-0.229$ | $-0.354$ | $-0.351$ | $0.037$ | $0.175$ | $0.286$ |

Oranlar yaklaşık $-1$ ile $1$ arasında kalır. Bir değer, $-1.047$, biraz dışarıdadır. Aşağıdaki teorem buna izin verir: her $\varepsilon > 0$ için yalnızca büyüklüğü $1 + \varepsilon$'u aşan değerlerin sonlu bir süre sonra durması gerekir. @fig:slaw-lil, oranın on yolunu çizer.
:::

::: figure fig:slaw-lil {fig=p3-slaw-lil width=1.0}
Hilesiz işaretlerin on tohumlu yolu için $S_n / \sqrt{2 n \log \log n}$ oranı, $n$ $10^2$'den $10^6$'ya kadar olmak üzere $\log_{10} n$'ye karşı, $\pm 1$ doğrularıyla (kesikli). Yollar çoğu zaman bandın içinde kalır. Birkaçı bir süre $\pm 1$'i aşar ve teorem sonlu $n$ için buna izin verir.
:::

::: proposition prop:slaw-lil (Yinelenmiş logaritma yasası) {lean="none: the book states the law here without a proof, and Mathlib does not have it"}
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun, ortalaması $0$ ve varyansı $\sigma^2 \in (0, \infty)$ olsun. O zaman hemen hemen kesin olarak şunlar geçerlidir:
$$ \limsup_{n \to \infty} \frac{S_n}{\sqrt{2 \sigma^2 n \log \log n}} = 1 , \qquad \liminf_{n \to \infty} \frac{S_n}{\sqrt{2 \sigma^2 n \log \log n}} = -1 . $$
:::

Bu sonuca **yinelenmiş logaritma yasası** (law of the iterated logarithm) denir. Khinchin bunu 1924'te hilesiz işaretler için, Hartman ve Wintner 1941'de sonlu varyanslı bütün bağımsız ve aynı dağılımlı diziler için ispatladı. Biz bunu ispatsız veriyoruz. İspat, @sec:slaw-maximal kısmındaki maksimal eşitsizliği $S_n$'nin kuyrukları için keskin sınırlarla birleştirir ve P4 bunu Brown hareketi yoluyla verir. Güçlü yasanın diliyle bu yasa, $S_n / n$ değerinin en iyi zamanlar boyunca $\sqrt{2 \sigma^2 \log \log n / n}$ büyüklüğünde olduğunu ve daha büyük olmadığını söyler.

$\log \log n$ çarpanı o kadar yavaş büyür ki bir simülasyon onu göremez: $n = 10^7$ için $\log \log n = 2.78$ olur. @ex:slaw-lil-ratios örneğindeki oranlar teoremle uyumludur ama onu doğrulayamaz. Teorem bütün ölçeklerle birden ilgilidir ve bir bilgisayar yalnızca birkaçını görür.

## İstatistikte ampirik dağılım {#sec:slaw-link-p2 link=P2}

P2'de [[empirical-distribution-function|ampirik dağılım fonksiyonu]], bilinmeyen bir dağılımın ilk kestirimidir ve [[glivenko-cantelli-theorem|Glivenko-Cantelli teoremi]], büyük örneklemlerde bu fonksiyonun dağılıma düzgün biçimde yakın olduğunu söyler. @prop:slaw-glivenko-cantelli bu teoremi güçlü yasadan ispatlar. @ex:slaw-glivenko-uniform örneğindeki $1/\sqrt{n}$ büyüklüğü bir sonraki sorudur. Kolmogorov, büyük $n$ için $\sqrt{n} \, D_n$ değerinin dağılımını buldu ve P2 bunu bir uyum testi için kullanır.

[[consistent-estimator|Tutarlı kestirici]], gerçek değere yakınsayan bir kestiricidir. Hemen hemen kesin olarak yakınsadığında nedeni çoğu zaman güçlü yasadır. Örneklem ortalaması bağımsız ve aynı dağılımlı terimlerin bir ortalamasıdır, örneklem ikinci momenti de öyledir. Örneklem varyansı bu ikisinin sürekli bir fonksiyonudur, bu yüzden $\mathbb{E}[X_1^2] < \infty$ olduğu her durumda hemen hemen kesin olarak $\sigma^2$'ye yakınsar. P2'nin momentler yöntemi de aynı nedenle bu anlamda tutarlıdır.

::: check chk:slaw-uses
1. Bir otobüs her $T_k$ dakikada bir gelir ve $T_k$ değerleri $[5, 15]$ üzerinde düzgün, bağımsız ve aynı dağılımlıdır. $1000$ saatte yaklaşık kaç otobüs gelir?
2. $0$ noktasında bir atomu olan bir dağılımdan alınan örneklem için, @prop:slaw-glivenko-cantelli ispatında $F_n(0-) \to F(0-)$ gerekli midir, yoksa $F_n(0) \to F(0)$ yeter mi?
3. Bir kaynak $a$, $b$ ve $c$ harflerini bağımsız olarak $\frac12$, $\frac14$ ve $\frac14$ olasılıklarla gönderir. Harf başına bit cinsinden entropisi $H$ kaçtır?
:::
