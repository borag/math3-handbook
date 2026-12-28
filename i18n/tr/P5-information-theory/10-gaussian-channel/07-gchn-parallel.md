---
title: Birkaç kanal ve bir bant
source: content/P5-information-theory/10-gaussian-channel/07-gchn-parallel.md
source_hash: "cf943108"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bakır bir tel için bir modem, bandını birçok dar kanala böler. Bunların bazıları sessizdir, ötekileri bir radyo istasyonu bozar. Modemin hepsi için tek bir güç bütçesi vardır. Kötü kanalları ek güçle onarmalı mı, yoksa iyi olanları mı beslemelidir?

## Su doldurma

Gürültü güçleri $N_1, \ldots, N_k > 0$ olan $k$ bağımsız Gauss kanalı alın. Her kullanımda gönderici her kanala bir sayı koyar. Uzunluğu $n$ olan bir kod, her mesaja, $i$ kullanımı ve $j$ kanalı için $\sum_{i,j} x_{ij}^2 \le nP$ olan $x_{ij}$ sayılarını verir. Güç sınırı bütün kanallar için ortak tek bir bütçedir.

$j$ kanalı $P_j$ payını alırsa @thm:gchn-coding ona $C_j = \frac12 \log(1 + \frac{P_j}{N_j})$'nin altındaki bütün oranları verir. Bu sayıların toplamı hangi paylar için en büyüktür? Tabanının $j$ yerindeki yüksekliği $N_j$ olan bir tank düşünün. İçine $P$ miktarında su dökün. Su bir $\nu$ düzeyinde durulur ve $\nu$'den yüksek olan bir yer kuru kalır. @fig:gchn-water bunu 1, 2 ve 5 gürültü güçleri ve 4 bütçesi için gösteriyor.

::: figure fig:gchn-water {fig=p5-gchn-water width=0.8}
Gürültü güçleri 1, 2 ve 5, bütçesi 4 olan üç kanal. Boyalı sütunlar gürültüdür. Üstlerindeki suyun miktarı 4, düzeyi 3.5'tir. Üçüncü kanal kuru kalır.
:::

::: theorem thm:gchn-water-filling (Su doldurma) {lean="none: not in Mathlib"}
$N_1, \ldots, N_k > 0$ ve $P > 0$ olsun.

1. $\sum_j \max(\nu - N_j, 0) = P$ olan tam olarak bir $\nu$ vardır.
2. $P_j = \max(\nu - N_j, 0)$ olsun. $\sum_j P'_j \le P$ olan bütün $P'_j \ge 0$ payları arasında $\sum_j \frac12 \log(1 + \frac{P'_j}{N_j})$ toplamını en büyük yapanlar yalnızca bu paylardır.
3. $C$ bu en büyük toplam olsun. $C$'nin altındaki her oran $P$ bütçesiyle ulaşılabilirdir, $C$'nin üstündeki hiçbir oran ulaşılabilir değildir.
:::

::: proof
*Düzey.* Madde 1'deki toplam $\nu$'nün sürekli bir fonksiyonudur. En küçük $N_j$'ye kadar 0'dır, oradan sonra kesin artandır ve sınırsızdır. Demek ki @thm:intermediate-value gereğince $P$ değerini tam olarak bir kez alır. Özellikle $\nu > 0$'dır.

*Paylar.* $\ln t \le t - 1$ olduğundan ve eşitlik yalnızca $t = 1$ için geçerli olduğundan
$$ \ln \Big( 1 + \frac{P'_j}{N_j} \Big) - \ln \Big( 1 + \frac{P_j}{N_j} \Big) = \ln \frac{N_j + P'_j}{N_j + P_j} \le \frac{P'_j - P_j}{N_j + P_j} \le \frac{P'_j - P_j}\nu . $$ {#eq:gchn-water}
$P_j > 0$ için son adım bir eşitliktir, çünkü $N_j + P_j = \nu$'dür. $P_j = 0$ için $N_j \ge \nu$ ve $P'_j \ge 0$'dır, bu yüzden adım yine geçerlidir. $j$ üzerinden toplam en çok $\frac1\nu (\sum_j P'_j - P) \le 0$'dır. Toplam 0 ise birinci eşitsizlik her $j$ için bir eşitliktir, dolayısıyla $P'_j = P_j$ olur.

*$C$'nin altındaki oranlar.* $0 \le R < C$ ve $R_j = \frac RC \, C_j$ olsun. $P_j > 0$ olan her kanal için @thm:gchn-coding teoreminin, oranı $R_j < C_j$ ve gücü $P_j$ olan kodlarını alın. Öteki kanallar her zaman 0 gönderir. Bir mesaj, her kanal için bir parçası olan bir sıralı çokludur. En az $2^{n \sum_j R_j} = 2^{nR}$ sıralı çoklu vardır ve her birinin gücü en çok $\sum_j n P_j = nP$'dir. Alıcı kanal kanal çözer. Birleşim sınırı (@thm:union-bound) gereğince en büyük hata en çok, sayısı $k$'yi aşmayan hataların toplamıdır ve bunların her biri 0'a yakınsar.

*$C$'nin üstündeki oranlar.* $M \ge 2$ mesajı ve $e$ ortalama hatası olan bir kod alın. @lem:gchn-product-bound sonucunu kodun $nk$ yeri için, $j$ kanalında $Q = \mathcal{N}(0, N_j + P_j)$ ile kullanıyoruz. Bir mesaj sabitleyin ve $a_j = \sum_i x_{ij}^2$ olsun. @eq:gchn-normal-divergence gereğince $j$ kanalındaki ıraksamaların toplamı $nC_j + \frac{\log e}2 \cdot \frac{a_j - nP_j}{N_j + P_j}$'dir. @eq:gchn-water içindeki gibi bu en çok $nC_j + \frac{\log e}{2\nu} (a_j - nP_j)$'dir. $\sum_j a_j \le nP$ olduğundan $j$ üzerinden toplam en çok $nC$'dir. Demek ki $(1 - e) \log M - 1 \le nC$ olur. $R > C$ oranı için bu $e \ge 1 - \frac CR - \frac1{nR}$ verir ve $e$, 0'a yakınsayamaz.
:::

::: example ex:gchn-water (Üç kanal)
Gürültü güçleri 1, 2 ve 5 ve $P = 4$ olsun. Yalnızca ilk iki kanal ıslaksa $(\nu - 1) + (\nu - 2) = 4$, demek ki $\nu = 3.5$'tir. Bu, olması gerektiği gibi 5'in altındadır. Paylar 2.5, 1.5 ve 0'dır ve toplam kullanım başına $\frac12 \log 3.5 + \frac12 \log 1.75 = 1.307$ bittir. $\frac43$'lük eşit paylar yalnızca 1.150 verir.
:::

Demek ki modem önce iyi kanalları besler. Gürültüsü çok olan kanallar, düzey onlara ulaşana kadar hiçbir şey almaz. $P$ büyükse bütün kanallar ıslaktır ve payların farkları yalnızca gürültülerin farkları kadardır (@exr:gchn-large-power).

## Bir banttan sayılara

Zamana bağlı bir sinyal, sayıların bir listesi değil, bir $f(t)$ fonksiyonudur. $W > 0$ olsun. $f$ sürekli ve karesi integrallenebilir ise ve Fourier dönüşümü $W$'nin üstündeki ve $-W$'nin altındaki bütün frekanslar için 0 ise $f$, $W$ *bandındadır* deriz. Örnekleme teoremi N8 Fourier Analizi'nde, Poisson toplamı bölümünde ispatlanır. Böyle bir $f$'nin, $\frac n{2W}$ zamanlarındaki değerlerinden tamamen bilindiğini söyler:
$$ f(t) = \sum_{n \in \mathbb{Z}} f\Big( \frac n{2W} \Big) \operatorname{sinc}(2Wt - n) , \qquad \int f(t)^2 \, dt = \frac1{2W} \sum_{n \in \mathbb{Z}} f\Big( \frac n{2W} \Big)^2 , $$ {#eq:gchn-sampling}
burada $\operatorname{sinc}(u) = \frac{\sin \pi u}{\pi u}$ ve $\operatorname{sinc}(0) = 1$'dir. Öteki yönde, sonlu sayıda örneğin her seçimi, ötekiler 0 alınarak, bantta bir sinyal verir. Bir telefon hattınınki gibi başka bir frekansta başlayan, $W$ genişliğinde bir bant 0'a kaydırılabilir ve örnek sayısı aynı kalır [@shannon1949b].

Demek ki banttaki bir gönderici her saniyede $2W$ gerçek sayı seçer. İkinci formül gereğince örnekler için en çok $P$ olan bir kareler ortalaması, sinyal için en çok $P$ olan bir ortalama güçtür. Bir nokta dikkat gerektirir. Bantta olan ve belli bir zamandan önce ve belli bir zamandan sonra 0 olan bir sinyal her yerde 0'dır. Demek ki $2WT$ serbest örneği olan bir sinyal tam $T$ saniyeye sığmaz. Dışarıda küçük kuyrukları vardır. Bu soruyu daha ileri götürmüyoruz ve sonucu örnekler için ifade ediyoruz.

*Model.* Gönderici her saniyede $2W$ sayı seçer. $T$ saniyede bunlar $n = 2WT$ sayıdır ve hepsinin birlikte kareler ortalaması en çok $P$'dir. Her örneğin gürültüsünün dağılımı $\mathcal{N}(0, N_0 W)$'dir ve gürültünün örnekleri bağımsızdır. $N_0$ sayısı, 1 Hz'lik bir banttaki gürültünün gücüdür. Demek ki gürültü bantla birlikte büyür, ama sinyalin gücü büyümez.

::: corollary cor:gchn-band (Bir saniyedeki bitler) {lean="none: not in Mathlib"}
Bir saniyede $2W$ örnek olan modelde şöyle olsun:
$$ C_W = W \log \Big( 1 + \frac P{N_0 W} \Big) . $$ {#eq:gchn-band}

1. $n = 2WT$ bir doğal sayı olsun ve $T$ saniyede $rT$ bit gönderin. $r < C_W$ ise en büyük hatası $T \to \infty$ için 0'a yakınsayan böyle kodlar vardır. $r > C_W$ ise bütün böyle kodların ortalama hatası 1'e yakınsar.
2. $C_W$, $W$'ye göre kesin artandır ve $W \to \infty$ için $C_W \to \frac P{N_0} \log e$ olur.
3. $r > 0$ olsun ve $E_b = \frac Pr$ bir bit için enerji olsun. $r$ oranı için kodların hatası 0'a yakınsıyorsa $\frac{E_b}{N_0} > \ln 2 = 0.693$ olur.
:::

::: proof
*Madde 1.* Örnek başına oran $\frac{rT}n = \frac r{2W}$'dir. Bir örnek için sınır $\frac1{2W} C_W = \frac12 \log(1 + \frac P{N_0 W})$'dir. Demek ki iki yarıyı @thm:gchn-coding ve @thm:gchn-strong-converse verir.

*Madde 2.* $t = \frac P{N_0 W}$ olsun. O zaman $C_W = \frac P{N_0} \log e \cdot \frac{\ln(1 + t)}t$ ve $\frac{\ln(1 + t)}t = \int_0^1 \frac{ds}{1 + st}$ olur. Bu integral $t$'ye göre kesin azalandır ve $t \to 0$ için 1'e yakınsar. $W$ büyürken $t$ de 0'a düşer.

*Madde 3.* Madde 1 gereğince $r \le C_W$'dir ve bu, $\frac P{N_0} \log e$'den küçüktür. Demek ki $\frac{E_b}{N_0} = \frac P{r N_0} > \frac1{\log e} = \ln 2$ olur.
:::

Desibel cinsinden $\ln 2$, $-1.59$ dB'dir. Bu modelde hiçbir radyo bağlantısı, bandı ne kadar geniş olursa olsun, bir bit için daha az enerjiyle çalışamaz. @fig:gchn-band $C_W$'yi gösteriyor.

::: figure fig:gchn-band {fig=p5-gchn-band width=0.8}
$\frac P{N_0} = 1$ için bandın $W$ genişliğine göre $C_W$ sayısı. Küçük $W$ için eğri diktir. Büyük $W$ için kesikli çizgi olan $\log e = 1.443$ limitine yaklaşır.
:::

::: example ex:gchn-telephone (Telefon hattı)
$W = 3100$ ve $\frac P{N_0 W} = 1000$ olsun. O zaman, @sec:gchn-opening kısmının vaat ettiği gibi, bir saniyede $C_W = 3100 \log 1001 = 30\,898$ bittir. İki kat güç 33 996 verir, yalnızca 3098 fazla. Aynı güçle iki kat bant, her örneğin gürültüsü artık iki katı olduğu hâlde 55 606 verir. Sonsuz geniş bir bantla limit bir saniyede $3\,100\,000 \cdot \log e = 4\,472\,355$ bittir.
:::

::: check chk:gchn-parallel
1. İki kanalın gürültüsü 1 ve 4, bütçe 2'dir. $\nu$'yü ve payları bulun. İkinci kanal hangi bütçeden sonra güç alır?
2. @thm:gchn-water-filling içindeki bütçe için neden en küçük $N_j$'nin altında bir düzeyle çözüm yoktur?
3. Bir bağlantı için $\frac{E_b}{N_0} = 0.5$'tir. @cor:gchn-band onun hakkında ne söyler?
4. Bir bant iki kat genişliyor ve güç de iki katına çıkıyor. $C_W$'ye ne olur?
:::
