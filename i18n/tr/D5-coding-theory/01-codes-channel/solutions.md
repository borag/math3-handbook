---
title: "Çözümler"
source: content/D5-coding-theory/01-codes-channel/solutions.md
source_hash: "49791f3e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:chan-opening
1. $110$, $000$, $101$ ve $111$ gruplarının çoğunlukları 1, 0, 1 ve 1'dir, dolayısıyla alıcı $1011$ döndürür.
2. $0000000$ ile $1110000$ üç yerde, $0000000$ ile $1101001$ dört yerde farklıdır.
3. Kümenin her kelimesine sabit bir $a$ kelimesi ekleyin. $u + a$ ile $v + a$ kelimeleri tam olarak $u$ ile $v$'nin farklı olduğu yerlerde farklıdır. $a$, kümenin bir kelimesine eşit alınırsa o kelime $000000$ olur ve yeni kümenin büyüklüğü ve uzaklıkları aynıdır.
:::

::: answer chk:chan-distance
1. $1101001 + 0101010 = 1000011$'in ağırlığı 3'tür ve iki kelime 1, 6 ve 7. konumlarda farklıdır. Demek ki @prop:chan-weight-distance önermesinin söylediği gibi iki sayı da 3'tür.
2. $00$, $10$, $20$, $01$ ve $02$. Formül $1 + \binom{2}{1} \cdot 2 = 5$ verir.
3. $n = 1$, $x = z = 0$ ve $y = 1$ alın. O zaman $D(x, z)$ boştur ve $D(x, y) \cup D(y, z) = \{1\}$'dir.
:::

::: answer chk:chan-codes
1. $R = (\log_2 8)/6 = 1/2$, $d = 3$ ve $\delta = 1/2$.
2. $2t + e \le 6$ gerekir: $e \le 4$ ile $t = 1$, $e \le 2$ ile $t = 2$ ve $e = 0$ ile $t = 3$.
3. $c$ ile $c'$ dört yerde farklı olsun. $c$'de bunların ikisindeki harfleri $c'$'nün harfleriyle değiştirin. Elde edilen $y$ kelimesinin ikisine de uzaklığı 2'dir, dolayısıyla $c$'den iki hata, $c$'ye ne kadar yakınsa $c'$'ye de o kadar yakın olan bir kelime verir.
:::

::: answer chk:chan-channel
1. $d(x, y) = 2$'dir, dolayısıyla $\mathbb{P}(y \mid x) = 0.2^2 \cdot 0.8^3 = 0.02048$.
2. $10110$ kelimesinde üç tane 1 vardır. $p = 0.1$ için en yakın kod kelimesi $11111$'dir, dolayısıyla çözücü 1 döndürür. $p = 0.9$ için en olası kod kelimesi en uzak olan $00000$'dır, dolayısıyla çözücü 0 döndürür.
3. İki hatayla $d(y, c) = 2$ olur. 16 kod kelimesinin etrafındaki 1 yarıçaplı yuvarlar 128 kelimenin hepsini içerir, dolayısıyla $y$'nin bir kod kelimesine uzaklığı en çok 1'dir ve o kod kelimesi $c$ değildir. Çözücü onu döndürür.
:::

::: answer chk:chan-entropy
1. $h(1/4) = 0.811$ ve $h_3(1/3) = \frac{1}{3} \log_3 2 + \frac{1}{3} \log_3 3 + \frac{2}{3} \log_3 \frac{3}{2} = 0.790$.
2. Burada $x = 1/2$ ve $h(1/2) = 1$'dir, dolayısıyla sınırlar $16/5 = 3.2$ ve $16$'dır; $V_2(4, 2) = 1 + 4 + 6 = 11$ bunların arasındadır.
3. $x/((q - 1)(1 - x)) \le 1$ gerekir; böylece $i$ büyüdükçe bu sayının kuvvetleri küçülür. Bu koşul olmadan sınır bozulur: $q = 2$ ve $r = n$ için yuvarda $2^n$ kelime vardır, ama $2^{h(1) n} = 1$'dir.
:::

::: answer chk:chan-shannon
1. $1 - h(0.05) = 0.714$. $0.8$ oranı bunun üstündedir. @prop:chan-shannon-converse gereğince başarısızlık olasılığı en az $1 - 0.714/0.8 - 1/(0.8 n)$'dir ve bu $0.11$'e yakınsar; demek ki cevap hayırdır.
2. Son adım kelimelerin en çok yarısını siler. $2^{k+1}$ kelimeyle başlamak geriye $2^k$ kelime bırakır, böylece oran en az $R$ kalır.
3. @thm:chan-ball-entropy teoremini $q = 2$ ile uygulamak için ve $h$'nin $[0, 1/2]$ üzerinde artmasını kullanıp $h(r/n) \le h(p + \gamma)$ elde etmek için $r/n \le 1/2$ gerekir.
:::

::: answer chk:chan-limits
1. $(0.67, 0.67)$'deki parite kodu ve $(1, 1/n)$'deki tekrar kodları $R = 1 - \delta$ doğrusunun yukarısındadır. $(6, 8, 3)$ kodu ve uzunluğu 7 olan Hamming kodu tam doğrunun üzerindedir. Uzunluğu $2^r - 1$ olan Hamming kodu için $R - (1 - \delta) = (3 - r)/n$'dir, dolayısıyla $r \ge 4$ için kod doğrunun aşağısındadır.
2. $d \ge 2 \cdot 10 + 1 = 21$.
3. $Hr$ sendromu, hatanın konumunun ikilik tabanda yazılışıdır. Onu hesaplamak 21 bit çarpımı ister, 16 kod kelimesinin hepsiyle bir karşılaştırma istemez.
:::

## Alıştırmalar

::: solution exr:chan-distances-five
$a = 10110$, $b = 01101$, $c = 11000$ ve $e = 00011$ yazın. O zaman $d(a, b) = 4$, $d(a, c) = 3$, $d(a, e) = 3$, $d(b, c) = 3$, $d(b, e) = 3$ ve $d(c, e) = 4$ olur. Ağırlıklar 3, 3, 2 ve 2'dir. Demek ki $d(C) = 3$, $R = (\log_2 4)/5 = 0.4$ ve $\delta = 0.6$'dır; $C$, @thm:chan-correct-detect gereğince bir hatayı düzeltir. Bir $(5, 5, 3)$ kodu, her biri $V_2(5, 1) = 6$ kelimelik 5 ayrık yuvara, yani 32 kelimenin 30'una ihtiyaç duyar ve sayım buna izin verir. Arama, bu türden en büyük kodun 4 kelimesi olduğunu gösterir; demek ki sayım her zaman keskin değildir.
:::

::: solution exr:chan-ball-small
$B(0000000, 1)$, $0000000$'ı ve bir tek 1 içeren 7 kelimeyi içerir. $B(0000, 1)$, $0000$'ı ve bir harfi 1 ya da 2, üç harfi 0 olan 8 kelimeyi içerir. Formül $1 + 7 = 8$, $1 + 4 \cdot 2 = 9$ ve $1 + 10 + 45 = 56$ verir. O zaman $16 \cdot 8 = 128 = 2^7$ ve $9 \cdot 9 = 81 = 3^4$ olur. Bölüm 3, iki çarpımın da mükemmel kodları betimlediğini gösterir.
:::

::: solution exr:chan-six
@thm:chan-correct-detect gereğince kod $s = 5$ hatayı saptar ve $t = 2$ hatayı düzeltir, çünkü $6 \ge 5 + 1$ ve $6 \ge 2 \cdot 2 + 1$'dir. En çok 2 hata olursa $d(y, c) \le 2$'dir ve başka her $c'$ kod kelimesi için $d(y, c') \ge 6 - 2 = 4$ olur, dolayısıyla çözücü $c$'yi döndürür. Tam olarak 3 hata olursa $d(y, c) = 3$'tür ve her $c' \ne c$ için $d(y, c') \ge 6 - 3 = 3$ olur. Demek ki $y$'ye uzaklığı en çok 2 olan hiçbir kod kelimesi yoktur ve çözücü bir hata bildirir.
:::

::: solution exr:chan-entropy-values
$h(0.01) = 0.081$, $h(0.1) = 0.469$ ve $h(0.25) = 0.811$'dir, dolayısıyla $1 - h(0.01) = 0.919$ ve $1 - h(0.1) = 0.531$ olur. $h(1 - x)$'in iki terimi, $h(x)$'in iki teriminin öteki sırayla yazılmış hâlidir. $h$, $[0, 1/2]$ üzerinde arttığı için ikiye bölme yöntemi $h(p) = 1/2$ olan tek $p$'yi bulur: $p = 0.11$, çünkü $h(0.11) = 0.4999$'dur.
:::

::: solution exr:chan-metric-equality
Her $i$ için $y_i \in \{x_i, z_i\}$ olduğunu varsayın. $D(x, y) \cap D(y, z)$'deki bir konumda $y_i \ne x_i$ ve $y_i \ne z_i$ olurdu, dolayısıyla iki küme ayrıktır. $i \in D(x, y)$ ise $y_i = z_i$'dir, dolayısıyla $x_i \ne z_i$ ve $i \in D(x, z)$ olur. Aynı biçimde $D(y, z) \subseteq D(x, z)$'dir. @prop:chan-metric önermesinin ispatındaki kapsamayla birlikte $D(x, z)$, $D(x, y)$ ile $D(y, z)$'nin ayrık birleşimidir ve bu eşitliği verir. Tersine, eşitlik sağlanıyorsa o ispattaki iki eşitsizlik de eşitliktir, dolayısıyla $D(x, y)$ ile $D(y, z)$ ayrıktır ve hiçbir $i$ için $y_i \notin \{x_i, z_i\}$ olmaz. Sayım için: $x_i = z_i$ olan yerlerde $y_i = x_i$ zorunludur ve öteki $d(x, z)$ konumun her birinde $y_i$ için 2 seçenek vardır. $Q_n$'de bu $y$'ler, $x$'ten $z$'ye giden en kısa yollar üzerindeki köşelerdir: böyle bir yol $D(x, z)$'nin konumlarını, bir sırayla, birer kez çevirir.
:::

::: solution exr:chan-ml-qary
$y_i = x_i$ olan bir konumun olasılığı $1 - p$, $y_i \ne x_i$ olan bir konumun olasılığı $p/(q - 1)$'dir. Demek ki
$$ \mathbb{P}(y \mid x) = (1 - p)^{n - d} \Bigl( \frac{p}{q - 1} \Bigr)^{d} = (1 - p)^n \lambda^d , \quad \lambda = \frac{p}{(q - 1)(1 - p)} , $$
burada $d = d(x, y)$'dir. $0 < p < 1$ için $\lambda > 0$'dır ve ancak ve ancak $p < (q - 1)(1 - p)$, yani $p < 1 - 1/q$ ise $\lambda < 1$ olur. Demek ki @prop:chan-ml-nearest önermesinin ispatı burada da geçerlidir. $p = 1 - 1/q$ için, girdi ne olursa olsun, her çıktı harfinin olasılığı $1/q$'dur. Çıktı düzgün dağılımlıdır ve girdi hakkında hiçbir şey söylemez.
:::

::: solution exr:chan-correct-sharp
$c$'yi, $c'$'den farklı olduğu $d$ konumda değiştirmek $c'$'yü verir. Bu $d$ hata bir kod kelimesi üretir, dolayısıyla saptanmaz. İkinci iddia için $y$, bu konumların $\lceil d/2 \rceil$ tanesindeki harfleri $c'$'nün harfleriyle değiştirilmiş $c$ olsun. O zaman $d(y, c) = \lceil d/2 \rceil \le t$ ve $d(y, c') = \lfloor d/2 \rfloor \le d(y, c)$ olur. Demek ki $c'$, $y$'ye en az $c$ kadar yakındır.
:::

::: solution exr:chan-hamming-fail
Olasılık $p = 0.01$ için $0.002031$, $p = 0.001$ için $0.0000209$'dur. Başarısızlık, en az 2 hata olması olayıdır, dolayısıyla olasılığı $\sum_{i \ge 2} \binom{7}{i} p^i (1 - p)^{7 - i} = 21 p^2 (1 - p)^5 + O(p^3) = 21 p^2 + O(p^3)$ olur. $21 = \binom{7}{2}$ sayısı, ikisi birden çevrilebilen konum ikililerini sayar. Kod kullanılmazsa 4 bit $0.0394$ ve $0.0040$ olasılıkla başarısız olur. Kod, başarısızlığı yaklaşık $4/(21 p)$'ye böler; bu sayı $p = 0.01$ için 19, $p = 0.001$ için 190'dır.
:::

::: solution exr:chan-weight-parity
$x_i$ ile $y_i$'den tam olarak biri 1 olduğunda bir konum $\operatorname{wt}(x + y)$'ye 1 katar. Konum $\operatorname{wt}(x) + \operatorname{wt}(y)$'ye bu durumda 1, ikisi de 1 olduğunda 2 katar; $2 \operatorname{wt}(x \wedge y)$'nin çıkardığı da bu 2'dir. Demek ki $d(x, y) = \operatorname{wt}(x + y)$'nin paritesi, $\operatorname{wt}(x) + \operatorname{wt}(y)$'nin paritesidir; iki ağırlık da çift sayı olduğunda bu toplam çift sayıdır. Uzunluğu 8 olan yeni kodda bütün ağırlıklar çift sayıdır, dolayısıyla bütün uzaklıklar çift sayıdır. Bir bit eklemek bir uzaklığı küçültmez, dolayısıyla bütün uzaklıklar en az 3, buradan da en az 4'tür. $0000000$ ve $1110000$ kod kelimeleri, aralarındaki uzaklık 4 olan $00000000$ ve $11100001$ olur. Demek ki kod bir $(8, 16, 4)$ kodudur.
:::

::: solution exr:chan-repetition-bound
$P_5 = 10 p^3 (1 - p)^2 + 5 p^4 (1 - p) + p^5 = 0.0081 + 0.00045 + 0.00001 = 0.00856$'dır ve sınır $0.1 \cdot 0.36^2 = 0.01296$'dır. Bilgisayar $P_{21} = 1.35 \cdot 10^{-6}$ ve $P_{23} = 4.7 \cdot 10^{-7}$ verir; demek ki $n = 23$'tür ve oran $1/23 = 0.043$ olur.
:::

::: solution exr:chan-compute-bsc
Tohum 1 ile sayılar aşağıdadır; parantez içinde öngörü ve onun $\sqrt{10^5 P (1 - P)}$ standart sapması (ss) vardır. $p = 0.01$ için: tekrar 107 (119.1, ss 10.9), Hamming 212 (203.1, ss 14.2). $p = 0.05$ için: tekrar 2799 (2868.6, ss 52.8), Hamming 4399 (4438.1, ss 65.1). $p = 0.2$ için: tekrar 35471 (35548.6, ss 151.4), Hamming 42402 (42328.3, ss 156.2). Bütün sayılar öngörüden en çok 1.4 standart sapma uzaktadır.

Son sorunun cevabı hayırdır. Tekrar düzeni $(1 - 3p^2 + 2p^3)^4 = (1 - p)^8 (1 + 2p)^4$ olasılıkla, Hamming düzeni $(1 - p)^7 + 7p(1 - p)^6 = (1 - p)^6 (1 + 6p)$ olasılıkla başarılı olur. İkisini de $(1 - p)^6$'ya bölün ve çıkarın:
$$ (1 - p)^2 (1 + 2p)^4 - (1 + 6p) = p^2 (9 - 8p - 24p^2 + 16p^4) . $$
Parantez içindeki çarpanın türevi $[0, 1/2]$ üzerinde $-8 - 48p + 64p^3 < 0$'dır ve çarpan $p = 1/2$'de 0'dır. Demek ki $0 < p < 1/2$ için pozitiftir ve orada tekrar düzeni daha seyrek başarısız olur. $p = 1/2$'de ikisi de $15/16$ olasılıkla başarısız olur. Tekrar düzeni bunun bedelini 7 yerine 12 bitle öder.
:::

::: solution exr:chan-lean-triangle
```lean
import Mathlib.Data.ZMod.Defs
import Mathlib.InformationTheory.Hamming

/-- The Hamming distance is symmetric. -/
example {n : ℕ} (x y : Fin n → ZMod 2) : hammingDist x y = hammingDist y x :=
  hammingDist_comm x y

/-- The triangle inequality of the Hamming distance. -/
example {n : ℕ} (x y z : Fin n → ZMod 2) :
    hammingDist x z ≤ hammingDist x y + hammingDist y z :=
  hammingDist_triangle x y z

/-- The distance is the weight of the difference. -/
example {n : ℕ} (x y : Fin n → ZMod 2) : hammingDist x y = hammingNorm (x - y) := by
  rw [hammingDist_comm, hammingDist_eq_hammingNorm, neg_add_eq_sub]

/-- The distance is zero exactly for equal words. -/
example {n : ℕ} (x y : Fin n → ZMod 2) : hammingDist x y = 0 ↔ x = y :=
  hammingDist_eq_zero

/-- The words 10110 and 00101 differ in three places. -/
example : hammingDist (![1, 0, 1, 1, 0] : Fin 5 → ZMod 2) ![0, 0, 1, 0, 1] = 3 := by
  decide
```
:::

::: solution exr:chan-ball-entropy-limit
$r = \lfloor xn \rfloor$ ve $x_n = r/n$ olsun. O zaman $x_n \le x \le 1 - 1/q$'dur, dolayısıyla @thm:chan-ball-entropy $x_n$ ile uygulanabilir ve şunu verir:
$$ h_q(x_n) - \frac{\log_q (n + 1)}{n} \le \frac{1}{n} \log_q V_q(n, r) \le h_q(x_n) . $$
$x - 1/n < x_n \le x$ olduğu için $x_n \to x$ olur ve $h_q$ sürekli olduğu için $h_q(x_n) \to h_q(x)$ olur. Ayrıca $\log_q(n + 1)/n \to 0$'dır. İki yan da $h_q(x)$'e yakınsar. $x > 1 - 1/q$ için $\lfloor xn \rfloor$ yarıçaplı yuvar, $\lfloor (1 - 1/q) n \rfloor$ yarıçaplı yuvarı içerir ve $A^n$'nin içindedir. Demek ki bu nicelik, $h_q(1 - 1/q) = 1$'e yakınsayan, $1 - 1/q$ için olan değer ile $\frac{1}{n} \log_q q^n = 1$ arasındadır.
:::

::: hint exr:chan-shannon-bec
@thm:chan-shannon-bsc teoreminin ispatını izleyin. $\eta = 1 - p - \gamma - R > 0$ olan bir $\gamma > 0$ seçin. Chebyshev eşitsizliği gereğince silintilerin sayısı en çok $p(1 - p)/(\gamma^2 n)$ olasılıkla $(p + \gamma) n$'yi aşar. Aşmazsa en az $(1 - p - \gamma) n$ bit ulaşır ve düzgün dağılımlı bir $x_j$ kelimesi bu bitlerde $x_i$ ile en çok $2^{-(1 - p - \gamma) n}$ olasılıkla uyuşur. $2^{k+1}$ kelime arasında böyle $j$'lerin beklenen sayısı en çok $4 \cdot 2^{-\eta n}$'dir. Sonra kötü yarıyı silin.
:::

::: solution exr:chan-bec-linear
$\bar{E}$, $E$'nin tümleyeni olsun; $H_E$ ve $H_{\bar{E}}$, $H$'nin indisi sırasıyla $E$'de ve $\bar{E}$'de olan sütunlarının matrisleri olsun. $i \in \bar{E}$ için $c_i = y_i$ olan bir $c$ kelimesi, $H c = H_E c_E + H_{\bar{E}} y_{\bar{E}} = 0$ olduğunda, yani $\mathbb{F}_2$ üzerinde $H_E c_E = H_{\bar{E}} y_{\bar{E}}$ olduğunda $C$'dedir. Gönderilen kod kelimesi bir çözüm verir, dolayısıyla çözümler, bu çözüm artı $H_E$'nin sıfır uzayıdır. Ancak ve ancak bu sıfır uzayı $\{0\}$ ise, yani $H_E$'nin sütunları doğrusal bağımsızsa tek bir çözüm vardır. Hamming matrisinin sütunları $\mathbb{F}_2^3$'ün sıfırdan farklı 7 vektörüdür. Bunların herhangi ikisi bağımsızdır, çünkü birbirinden ve sıfırdan farklıdırlar; dolayısıyla her 2 silinti düzeltilir. 1, 2 ve 3. sütunlar bağımlıdır, çünkü $001 + 010 = 011$'dir; dolayısıyla $E = \{1, 2, 3\}$ düzeltilmez. 1, 2 ve 4. sütunlar $001$, $010$ ve $100$'dür ve bunlar bağımsızdır; dolayısıyla $E = \{1, 2, 4\}$ düzeltilir.
:::

::: hint exr:chan-shannon-words
1. Shannon, alınan bit bilindiğinde gönderilen bit hakkında kalan belirsizliği çıkarır. 100 bitten biri yanlış olduğunda bu, gönderilen her bit için $h(0.01) = 0.081$ bittir, dolayısıyla saniyede 81 bittir ve $1000 - 81 = 919$ olur.
2. İspatın son adımındaki gibi, düzgün dağılımlı bir indis üzerinde Markov eşitsizliğini kullanın. Tersine, kod kelimelerinin her biri $\varepsilon$'dan küçük bir olasılıkla başarısız olan bir kodun ortalama başarısızlığı $\varepsilon$'dan küçüktür.
3. $0.9$ oranı $0.919$'un altındadır. @thm:chan-shannon-bsc teoreminin kodunu $R = 0.9$, $\varepsilon = 10^{-9}$ ve büyük bir $n$ uzunluğuyla alın. Kaynağın $\lceil 0.9 n \rceil$ bitini toplayın, onları $n$ bitlik bir tek kod kelimesi olarak $n/1000$ saniyede gönderin ve çözün. Gecikme yaklaşık $n/1000$ saniyedir.
:::
