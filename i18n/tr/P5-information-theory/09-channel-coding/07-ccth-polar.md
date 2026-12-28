---
title: Kurulabilen bir kod
source: content/P5-information-theory/09-channel-coding/07-ccth-polar.md
source_hash: "0c5e0fcb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Erdal Arıkan 2009'da, kapasiteye ulaştıkları ispatlanmış, hızlı bir kodlayıcısı ve çözücüsü olan kodlar yayımladı [@arikan2009]. Bunu, her adımın kısa bir hesap olduğu ikili silinti kanalı için ispatlıyoruz. Kanal bir biti $\alpha$ olasılıkla kaybeder ve alıcı hangi bitlerin kaybolduğunu görür.

## Bir adım

Bir biti $z$ olasılıkla kaybeden bir silinti kanalının iki kullanımını alın. $u_1, u_2$ bitlerini doğrudan göndermeyin. Şunu gönderin:
$$ x_1 = u_1 + u_2 , \qquad x_2 = u_2 \qquad (\text{mod } 2) . $$ {#eq:ccth-polar-step}
Alıcı önce $u_1$'i, sonra $u_2$'yi bulur.

- $u_1 = x_1 + x_2$'yi bilmek için iki bitin de ulaşması gerekir. Demek ki $u_1$, $1 - (1 - z)^2 = 2z - z^2$ olasılıkla kaybolur. Bu, $z$'den kötüdür.
- $u_1$'in bilindiğini varsayalım. O zaman $u_2 = x_2 = x_1 + u_1$'dir, bu yüzden iki bitten biri yeterlidir. Demek ki $u_2$, $z^2$ olasılıkla kaybolur. Bu, $z$'den iyidir.

İki olasılığın ortalaması $\frac12 (2z - z^2 + z^2) = z$'dir. Ortalamada ne bir şey kazanılır ne de kaybedilir, ama @fig:ccth-polar-step ile görüldüğü gibi iki yeni kanal farklıdır. Adımı tekrarlarsak sayılar, neredeyse hepsi 0'a ya da 1'e yakın olana kadar birbirinden uzaklaşır. Buna **kanal kutuplaşması** (channel polarization) denir. Sonra veriyi iyi kanallardan, sabit 0 bitini kötü kanallardan göndeririz.

::: figure fig:ccth-polar-step {fig=p5-ccth-polar-step width=1.0 panels=2}
Sol: iki bit, kanalın iki kopyasına girmeden önce birleştirilir. Sağ: $z = 0.5$ için iki yeni kanal. Birinci bit 0.75 olasılıkla, birincisi biliniyorsa ikinci bit 0.25 olasılıkla kaybolur.
:::

## Bütün dönüşüm

$N = 2^n$ olsun. $T_n$ dönüşümü $N$ bitlik bir $u$ kelimesini $N$ bitlik bir $x$ kelimesine çevirir. $T_0$ hiçbir şeyi değiştirmez. $n \ge 1$ için $\frac N2$ bitlik iki kelime oluşturun,
$$ a_j = u_{2j - 1} + u_{2j} , \qquad b_j = u_{2j} , \qquad 1 \le j \le \tfrac N2 , $$ {#eq:ccth-polar-halves}
ve $T_n(u)$, $T_{n-1}(a)$ kelimesi ile onu izleyen $T_{n-1}(b)$ kelimesi olsun. $(a, b)$'den $u$'ya geri dönebiliriz, bu yüzden $T_n$ birebir ve örtendir. $Z_n(i)$ sayıları ona aittir. $Z_0(1) = \alpha$ olsun ve
$$ Z_n(2j - 1) = 2z - z^2 , \qquad Z_n(2j) = z^2 , \qquad \text{burada } z = Z_{n-1}(j) . $$ {#eq:ccth-polar-z}

::: lemma lem:ccth-polar-channels (Her yer bir silinti kanalıdır) {lean="none: not in Mathlib"}
$U$, $N = 2^n$ bitlik düzgün dağılan bir kelime, $Y$ de $T_n(U)$ silinti kanalından geçtiğinde elde edilen çıktı olsun. Kaybolan yerlerin $E$ kümesini ve bir $i$ sayısını sabitleyin. O zaman iki durumdan biri geçerlidir ve hangisinin geçerli olduğunu $E$ ile $i$ belirler.

- *Bilinen.* $U_i$, $Y$'nin ve $U_1, \ldots, U_{i-1}$'in bir fonksiyonudur.
- *Kayıp.* $Y$ ve $U_1, \ldots, U_{i-1}$ verildiğinde $U_i$ biti hilesiz bir bittir.

Kanaldan gelen rastgele bir $E$ kümesi için ikinci durumun olasılığı $Z_n(i)$'dir.
:::

::: proof
$n$ üzerinden tümevarım kullanıyoruz. $n = 0$ için $U_1$ biti ulaşırsa bilinir, kaybolursa hilesizdir. $n \ge 1$ olsun ve $A, B$, $U$ için @eq:ccth-polar-halves içindeki iki kelime olsun. Bunlar bağımsızdır ve düzgün dağılır. Çıktının ilk yarısı $Y'$, $T_{n-1}(A)$'dan, ikinci yarısı $Y''$, $T_{n-1}(B)$'den gelir. Demek ki $(A, Y')$ ile $(B, Y'')$ bağımsızdır. $U_1, \ldots, U_{2j - 2}$'yi bilmek, $A_1, \ldots, A_{j-1}$ ile $B_1, \ldots, B_{j-1}$'i bilmekle aynıdır. Buna $Y$ ile birlikte geçmiş deyin. Tümevarım varsayımı gereğince $A_j$ ya bilinir ya da kayıptır, $B_j$ de öyledir ve geçmiş verildiğinde ikisi bağımsızdır.

*$2j - 1$ yeri.* Burada $U_{2j - 1} = A_j + B_j$'dir. İki bit de biliniyorsa bu bilinir. En az biri kayıpsa hilesiz bir bit ile ondan bağımsız bir bitin toplamı hilesizdir, bu yüzden $U_{2j - 1}$ kayıptır. İki yarının kayıpları bağımsızdır, bu yüzden bunun olasılığı, $z = Z_{n-1}(j)$ olmak üzere $1 - (1 - z)^2$'dir.

*$2j$ yeri.* Burada $U_{2j} = B_j$'dir ve $A_j + B_j$ artık geçmişe aittir. $B_j$ ya da $A_j$ biliniyorsa $U_{2j}$ bilinir. İkisi de kayıpsa $(A_j, B_j)$ çifti dört değer üzerinde düzgün dağılır. Toplamı verildiğinde $B_j$ hâlâ hilesizdir. Bunun olasılığı $z^2$'dir.
:::

## Kod

$K$ yerden oluşan bir $S$ kümesi seçin. $K$ mesaj biti $S$'deki yerlere gider. Bütün öteki yerlere 0 biti konur ve alıcı bunu bilir. Dönüşüm, $N$ uzunluğundaki kod kelimesini verir.

Çözücü $u_1, u_2, \ldots, u_N$'yi bu sırayla bulur. $S$'nin dışındaki $i$ için $u_i = 0$ alır. $S$'deki $i$ için bu yer biliniyorsa $u_i$'yi hesaplar, bilinmiyorsa durur ve “çözemiyorum” cevabını verir.

::: proposition prop:ccth-polar-code (Kodun hatası) {lean="none: not in Mathlib"}
$S$ kümeli kodun $2^K$ mesajı vardır ve en büyük hatası en çok $\sum_{i \in S} Z_n(i)$'dir. Kodlayıcı $\frac n2 N$ bit toplaması gerektirir, çözücü ise en çok, büyüklüğü sabit olan $\frac32 n N$ adım gerektirir.
:::

::: proof
*Hata.* Bilinen bir yer için kural, her $u$ kelimesi için, dolayısıyla $S$'nin dışında sıfırları olan kelimeler için de doğru biti veren bir fonksiyondur. Demek ki $S$'deki bütün yerler biliniyorsa çözücü bütün kelimeyi bulur. Bir yerin bilinip bilinmediği yalnızca kaybolan yerlere bağlıdır, mesaja bağlı değildir. Birleşim sınırı gereğince her mesajın hatası en çok $\sum_{i \in S} Z_n(i)$'dir.

*Kodlayıcı.* $c_n$ toplama sayısı olsun. @eq:ccth-polar-halves adımı bunlardan $\frac N2$ tane gerektirir, bu yüzden $c_n = 2 c_{n-1} + \frac N2$ ve $c_0 = 0$'dır. Çözüm $c_n = \frac n2 N$'dir.

*Çözücü.* Uzunluğu yarısı kadar olan iki çözücü çalıştırır: biri $a$, öteki $b$ için. Bunlar her $j$ için $a_j$'yi ve $b_j$'yi, her birini bir bit ya da “kayıp” olarak bildirir. Çözücü $u_{2j - 1}$'i, sonra $u_{2j}$'yi hesaplar ve küçük çözücülere gerçek $a_j = u_{2j - 1} + u_{2j}$ ve $b_j = u_{2j}$ değerlerini söyler. Bunlar her $j$ için 3 adımdır. Demek ki $d_n = 2 d_{n-1} + \frac32 N$ ve $d_0 = 0$'dır; bu $d_n = \frac32 n N$ verir.
:::

::: example ex:ccth-polar-eight (Sekiz kanal)
$\alpha = \frac12$ olsun. Bir adım 0.75 ve 0.25 verir. İki adım 0.9375, 0.5625, 0.4375 ve 0.0625 verir. Üç adım şunu verir:

| $i$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $Z_3(i)$ | 0.9961 | 0.8789 | 0.8086 | 0.3164 | 0.6836 | 0.1914 | 0.1211 | 0.0039 |

En iyi dört yer 8, 7, 6 ve 4'tür. Kod bunlarla 8 kullanımda 4 bit gönderir ve hatası en çok 0.633'tür. Bu zayıf bir koddur. $N = 1024$ için durum daha iyidir: en iyi 309 yerin toplamı 0.00092'dir. Demek ki 309 bit 0.001'in altında bir hatayla geçer. Kodlayıcı 5120 toplama, çözücü en çok 15 360 adım gerektirir.
:::

@fig:ccth-polar sayıların 0'a ve 1'e doğru nasıl ilerlediğini gösteriyor.

::: figure fig:ccth-polar {fig=p5-ccth-polar width=1.0 panels=3}
$\alpha = \frac12$ için, büyüklüğe göre sıralanmış $Z_n(i)$ sayıları; $n = 4$, $n = 8$ ve $n = 12$. Yatay eksen yerlerin payıdır. 0 ile 1 arasındaki orta kısım daralır. Kesikli çizgi $1 - \alpha$ payındadır.
:::

## Kapasiteye ulaştığının ispatı

::: theorem thm:ccth-polar-bec (Silinti kanalı için kutupsal kodlar) {lean="none: not in Mathlib"}
$0 < \alpha < 1$ ve $0 \le R < 1 - \alpha$ olsun. Her $n \ge 1$ için $S_n$, $N = 2^n$ olmak üzere, $Z_n(i)$ sayıları en küçük olan $\lceil RN \rceil$ yerden oluşan bir küme olsun. O zaman $n \to \infty$ için $\sum_{i \in S_n} Z_n(i) \to 0$ olur. Demek ki bu kodların uzunluğu $N$, oranı en az $R$'dir ve en büyük hataları 0'a yakınsar.
:::

$\alpha = 0$ için bütün sayılar 0'dır, $\alpha = 1$ için ise kapasite 0'dır.

::: proof
$N$ yerin her biri aynı olasılıkta olmak üzere rastgele bir $i$ yeri seçin ve $Z_n$ onun sayısı olsun. @eq:ccth-polar-z gereğince $Z_n$'yi şu yolla da elde ederiz: $Z_0 = \alpha$ ile başlayın ve hilesiz bir parayı $n$ kez atın. Her atış $z$'yi $2z - z^2$'ye ya da $z^2$'ye dönüştürür. Demek ki yerlerin payı hakkındaki bir önerme, bir olasılık hakkındaki bir önermedir.

*Adım 1: ortalama değişmez.* $2z - z^2$ ile $z^2$'nin ortalaması $z$'dir. Demek ki her $n$ için $\mathbb{E}(Z_n) = \alpha$'dır.

*Adım 2: orta kısım yok olur.* $f(z) = \sqrt{z (1 - z)}$ olsun. Bu, ortada büyük ve iki uçta 0'dır. Şunlar geçerlidir:
$$ f(z^2) = f(z) \sqrt{z + z^2} , \qquad f(2z - z^2) = f(z) \sqrt{(1 - z) + (1 - z)^2} . $$ {#eq:ccth-polar-f}
$g(u) = \sqrt{u + u^2}$ olsun. $u > 0$ için ikinci türevi $- \frac1{4 g(u)^3} < 0$'dır, bu yüzden $g$, $[0, 1]$ üzerinde konkavdır. Buradan $\frac12 (g(z) + g(1 - z)) \le g(\frac12) = \frac{\sqrt3}2$ olur. Demek ki bir para atışı $f$'yi ortalamada en çok $\frac{\sqrt3}2$ ile çarpar ve $f(\alpha) \le \frac12$ ile
$$ \mathbb{E} f(Z_n) \le \tfrac12 \Big( \frac{\sqrt3}2 \Big)^n . $$ {#eq:ccth-polar-mean}

*Adım 3: sayıların çoğu uçlara yakındır.* $n \ge 11$, $m = \lfloor \frac n{11} \rfloor$ ve $n_0 = n - m$ olsun. O zaman $n_0 \ge 10 m$ ve $n_0 \ge 10$ olur. @thm:markov-inequality gereğince
$$ \mathbb{P}\big( f(Z_{n_0}) \ge 0.9^{n_0} \big) \le \tfrac12 \Big( \frac{\sqrt3}{1.8} \Big)^{n_0} \le \tfrac12 \cdot 0.9623^{n_0} . $$
Aksi durumda $Z_{n_0} (1 - Z_{n_0}) < 0.81^{n_0}$ olur. İki çarpandan biri en az $\frac12$'dir, bu yüzden öteki $\eta = 2 \cdot 0.81^{n_0}$'dan küçüktür. Demek ki $Z_{n_0}$ ya *alttaki grupta*, yani $\eta$'nın altında ya da *üstteki grupta*, yani $1 - \eta$'nın üstündedir. Burada $\eta < 0.25$'tir. Adım 1 gereğince $\alpha \ge (1 - \eta) \, \mathbb{P}(\text{üstteki grup})$ olur. Dolayısıyla
$$ \mathbb{P}(\text{alttaki grup}) \ge 1 - \frac\alpha{1 - \eta} - \tfrac12 \cdot 0.9623^{n_0} , $$ {#eq:ccth-polar-lower}
ve sağ taraf $1 - \alpha$'ya yakınsar.

*Adım 4: son $m$ adım.* $Z_{n_0}$'ın alttaki grupta olduğunu varsayalım. $L = - \log Z$ olsun. $z^2$'ye giden bir adım $L$'yi iki katına çıkarır. $2z - z^2 \le 2z$'ye giden bir adım $L$'yi en çok 1 azaltır. $L_0$, $n_0$ adımdan sonraki değer olsun. $\ell$ kayıplı ve $d$ iki katına çıkmalı ek adımlardan sonra $L \ge (L_0 - \ell) \, 2^d$ olur. Bu tümevarımla çıkar: iki katına çıkma açıktır, bir kayıp için ise $(L_0 - \ell) 2^d - 1 \ge (L_0 - \ell - 1) 2^d$ olur. Demek ki en kötü durum bütün kayıpların önce gelmesidir. Şimdi
$$ L_0 > - \log \eta = n_0 \log \tfrac1{0.81} - 1 \ge 10 m \cdot 0.304 - 1 = 3.04 m - 1 . $$
Demek ki $d$ iki katına çıkmalı $m$ adımdan sonra, $m \ge 1$ olduğundan, $L \ge (L_0 - m) \, 2^d \ge (2.04 m - 1) \, 2^d \ge m \, 2^d$ olur.

$d$ sayısı, $Z_{n_0}$'dan bağımsız $m$ atıştaki turaları sayar. @thm:hoeffding gereğince $\mathbb{P}(d < \frac m3) \le e^{-2 m / 36} = e^{-m/18}$ olur. Demek ki
$$ \mathbb{P}\big( Z_n \le 2^{-m \, 2^{m/3}} \big) \ge \mathbb{P}(\text{alttaki grup}) - e^{-m/18} . $$ {#eq:ccth-polar-good}

*Son.* @eq:ccth-polar-good eşitsizliğinin sağ tarafı $1 - \alpha > R$'ye yakınsar. Demek ki büyük $n$ için en az $\lceil RN \rceil$ yerde $Z_n(i) \le 2^{-m \, 2^{m/3}}$ olur ve $S_n$'deki yerler de bu özelliğe sahiptir. $n \le 11 m + 10$'dan şunu elde ederiz:
$$ \sum_{i \in S_n} Z_n(i) \le N \cdot 2^{-m \, 2^{m/3}} \le 2^{11 m + 10 - m \, 2^{m/3}} \to 0 . $$
Gerisi @prop:ccth-polar-code sonucudur.
:::

İspatın sabitleri cömerttir. $n = 121$ için $e^{-m/18}$ terimi hâlâ 0.54'tür, demek ki sınır gerçekten kullanılan uzunluklar için hiçbir şey söylemez. Bunun yerine kesin sayıları hesaplamak kolaydır ve onlar çok daha iyidir.

::: example ex:ccth-polar-speed (Ne kadar hızlı?)
$\alpha = \frac12$ olsun ve $\sum Z \le 0.001$ toplamına izin verin. Tablo, yerlerin en büyük payını, yani oranı gösteriyor.

| $n$ | 10 | 12 | 14 | 16 | 18 | 20 |
| --- | --- | --- | --- | --- | --- | --- |
| $N$ | 1024 | 4096 | 16 384 | 65 536 | 262 144 | 1 048 576 |
| oran | 0.302 | 0.352 | 0.390 | 0.420 | 0.442 | 0.458 |

Kapasite 0.5'tir. $N = 1024$'te @thm:ccth-one-shot sınırı, aynı hata için 461 bitli, yani oranı 0.450 olan bir kod vaat eder. Demek ki basit çözücünün bir bedeli vardır: bu kodlar en iyi kodlardan daha büyük bir uzunluk gerektirir. @exr:ccth-polar-gap hız için bir sınır ispatlar.
:::

## Başka neler bilinir

Bazı sonuçları ispatsız ifade ediyoruz. Arıkan kutuplaşmayı iki girdi harfi olan her ayrık belleksiz kanal için ispatladı. Biz simetrik olanları alıyoruz. Bunlar için basit çözücülü kodların blok hatası, kapasitenin altındaki her oranda 0'a yakınsar [@arikan2009]. Arıkan ve Emre Telatar, her $\beta < \frac12$ ve böyle her oran için hatanın büyük $N$'de en çok $2^{-N^\beta}$ olduğunu gösterdi [@arikantelatar2009]. Emmanuel Abbe ve Colin Sandon 2023'te, benzer bir matrisi olan eski bir aile olan Reed-Muller kodlarının da bu kanalların kapasitesine ulaştığını ispatladı [@abbesandon2023]. Kutupsal kodlar kullanımdadır: cep telefonlarının beşinci kuşak standardı onları denetim mesajları için kullanır [@etsi2018]. P19 (Modern Kodlama Teorisi) buradan devam eder.

::: check chk:ccth-polar
1. $u = (u_1, u_2, u_3, u_4)$ için $T_2(u)$ kelimesini hesaplayın.
2. Hangi $z$ için $2z - z^2 = z$'dir? Bu, yerinden oynamayan sayılar hakkında ne söyler?
3. Çözücü neden $u_1$'i $u_2$'den önce bulmalıdır?
4. Adım 4'te $L_0 = 10$ ile başlayın. Bir kaybı ve ardından iki kez iki katına çıkmayı, iki kez iki katına çıkma ve ardından bir kayıpla karşılaştırın.
:::
