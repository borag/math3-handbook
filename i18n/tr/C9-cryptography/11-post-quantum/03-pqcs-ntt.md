---
title: Hızlı çarpmalar
source: content/C9-cryptography/11-post-quantum/03-pqcs-ntt.md
source_hash: "1468542e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

FIPS 203 ve FIPS 204'ün şemaları, $n = 256$ ile, @def:pqcs-ring tanımındaki $R_q = \mathbb{Z}_q[X]/(X^n + 1)$ halkasında birçok çarpım hesaplar. @eq:pqcs-negacyclic kuralı bir çarpanın her katsayısını diğerinin her katsayısıyla çarpar, bu yüzden $\mathbb{Z}_q$'da $n^2 = 65\,536$ çarpıma mal olur. $q$, $q \equiv 1 \pmod{2n}$ olan bir asal olduğunda bir dönüşüm, $R_q$'daki çarpımı $\mathbb{Z}_q$'da $n$ ayrı çarpıma çevirir ve dönüşümün kendisi $(n/2) \log_2 n = 1024$ çarpıma mal olur.

## $X^n + 1$'in kökleri

$n$, 2'nin bir kuvveti, $q$ da $q \equiv 1 \pmod{2n}$ olan bir asal olsun. $\mathbb{Z}_q^\times$ grubu $q - 1$ mertebeli devirli bir gruptur (@prop:fab-field-cyclic). $g$ onu üretiyorsa $\psi = g^{(q-1)/(2n)}$'nin mertebesi $2n$'dir. O zaman $\psi^n$'nin mertebesi 2'dir ve bir cisimde mertebesi 2 olan tek eleman $-1$'dir, çünkü $x^2 = 1$, $(x - 1)(x + 1) = 0$ demektir. Demek ki $\psi^n = -1$'dir ve her $i$ için şu geçerlidir:
$$ (\psi^{2i+1})^n = (\psi^n)^{2i+1} = (-1)^{2i+1} = -1 . $$
$\psi$'nin mertebesi $2n$ olduğundan $\psi, \psi^3, \dots, \psi^{2n-1}$ sayılarının $n$ tanesi de birbirinden farklıdır ve her biri $X^n + 1$'in bir köküdür. Derecesi $n$ olan bir polinomun en çok $n$ kökü vardır, bu yüzden şu geçerlidir:
$$ X^n + 1 = \prod_{i=0}^{n-1} (X - \psi^{2i+1}) \quad \text{halka: } \mathbb{Z}_q[X] . $$ {#eq:pqcs-linear-split}
Bu, @thm:cycl-mod-q ile uyuşur. $X^n + 1$ polinomu $\Phi_{2n}$ siklotomik polinomudur ve $q$ modülünde ancak ve ancak $q \equiv 1 \pmod{2n}$ ise doğrusal çarpanlara ayrılır.

::: theorem thm:pqcs-ntt (Sayı teorik dönüşüm)
$n$, 2'nin bir kuvveti, $q$, $q \equiv 1 \pmod{2n}$ olan bir asal olsun ve $\psi \in \mathbb{Z}_q$'nun mertebesi $2n$ olsun. $a \in R_q$ için şunu koyun:
$$ \mathrm{NTT}(a) = \big( a(\psi), a(\psi^3), \dots, a(\psi^{2n-1}) \big) \in \mathbb{Z}_q^n . $$
O zaman $\mathrm{NTT}$, $R_q$'dan, çarpımı koordinat koordinat olan $\mathbb{Z}_q^n$ üzerine bir halka izomorfizmasıdır. Tersi, $(\hat a_0, \dots, \hat a_{n-1})$'i katsayıları şunlar olan polinoma gönderir:
$$ a_j = n^{-1} \psi^{-j} \sum_{i=0}^{n-1} \hat a_i \, \psi^{-2ij} \qquad (0 \le j < n) . $$ {#eq:pqcs-intt}
Demek ki bütün $a, b \in R_q$ için $ab = \mathrm{NTT}^{-1}\big(\mathrm{NTT}(a) \odot \mathrm{NTT}(b)\big)$ olur; burada $\odot$ koordinat koordinat çarpımdır.
:::

::: proof
Dönüşüm iyi tanımlıdır. $a' = a + (X^n + 1) h$ ise $a'$ ve $a$, $X^n + 1$'in her kökünde aynı değeri alır. Bir noktada değer alma, $\mathbb{Z}_q[X]$'ten $\mathbb{Z}_q$'ya bir halka homomorfizmasıdır, bu yüzden $\mathrm{NTT}$ bir halka homomorfizmasıdır.

$\omega = \psi^2$ olsun; bu, mertebesi $n$ olan bir elemandır. Bir $k$ tam sayısı için $S_k = \sum_{i=0}^{n-1} \omega^{ik}$ koyun. O zaman $\omega^k S_k = S_k$'dir, çünkü $\omega^k$ ile çarpma terimleri yalnızca bir döngü boyunca kaydırır. Demek ki $\omega^k \ne 1$ ise $S_k = 0$, $n \mid k$ ise $S_k = n$ olur. Şimdi $\hat a = \mathrm{NTT}(a)$ olsun, yani $\hat a_i = \sum_{l} a_l \psi^{(2i+1)l}$. $0 \le j < n$ için şu geçerlidir:
$$ \sum_{i=0}^{n-1} \hat a_i \psi^{-2ij} = \sum_{l=0}^{n-1} a_l \psi^l \sum_{i=0}^{n-1} \omega^{i(l - j)} = \sum_{l=0}^{n-1} a_l \psi^l S_{l-j} = n \, a_j \psi^j , $$
çünkü $|l - j| < n$'dir, bu yüzden $n \mid l - j$ yalnızca $l = j$ için olur. Burada $q > 2n$ olduğundan $n$, $\mathbb{Z}_q$'da tersinirdir. Demek ki @eq:pqcs-intt dönüşümü $\mathrm{NTT}$'yi geri alır. Böylece $\mathrm{NTT}$ birebirdir ve iki kümenin de $q^n$ elemanı vardır, bu yüzden tersi bu olan birebir örten bir dönüşümdür. $\mathrm{NTT}$ çarpımları koruduğu için son iddia da geçerlidir.
:::

$S_k$ toplamları, $e^{2\pi i/n}$'nin yerinde $\mathbb{Z}_q$'daki bir birim kökle, @prop:cip-dft-unitary önermesindeki Fourier tabanının ortogonalliğidir. Her elemandaki ek $\psi^{(2i+1)l} = \psi^l \omega^{il}$ çarpanı, $R_q$'da başa dönüşteki işareti verir. İkinci bir ispat, @eq:pqcs-linear-split çarpanları için Çin kalan teoremini kullanır; bu, @exr:pqcs-ntt-crt alıştırmasıdır. $\mathrm{NTT}$ dönüşümüne **sayı teorik dönüşüm** (number-theoretic transform) denir.

::: example ex:pqcs-ntt-small (n = 4 ve q = 17 için dönüşüm)
Burada $17 \equiv 1 \pmod 8$'dir. $\psi = 2$'nin 17 modülündeki kuvvetleri $2, 4, 8, 16, 15, 13, 9, 1$'dir, bu yüzden $\psi$'nin mertebesi 8'dir ve $\psi^4 = 16 = -1$'dir. $X^4 + 1$'in kökleri $\psi = 2$, $\psi^3 = 8$, $\psi^5 = 15$ ve $\psi^7 = 9$'dur.

$a = 1 + 2X$ ve $b = 3 + X^3$ alın. @eq:pqcs-negacyclic kuralı gereğince, $X^4 = -1$ olduğundan, $ab = 3 + 6X + X^3 + 2X^4 = 1 + 6X + X^3$ olur. Şimdi dönüşüme bakalım. $a$'nın $2, 8, 15, 9$'daki değerleri $5, 0, 14, 2$, $b$'ninkiler $11, 5, 12, 1$'dir. Koordinat koordinat çarpımlar $55, 0, 168, 2$, yani 17 modülünde $4, 0, 15, 2$'dir. $1 + 6X + X^3$'ün dört kökteki değerleri $21, 561, 3466, 784$'tür ve teoremin dediği gibi 17 modülünde $4, 0, 15, 2$'dir.

@eq:pqcs-intt katsayıları geri getirir. Burada $n^{-1} = 4^{-1} = 13$, $\psi^{-1} = 9$ ve $\psi^{-2} = 13$'tür. $j = 0$ için toplam $4 + 0 + 15 + 2 = 21$'dir ve $13 \cdot 21 = 273 \equiv 1$ olur. $j = 1$ için toplam $4 \cdot 1 + 0 \cdot 13 + 15 \cdot 16 + 2 \cdot 4 = 252 \equiv 14$'tür ve $13 \cdot 9 \cdot 14 = 1638 \equiv 6$ olur. Bunlar $ab$'nin ilk iki katsayısıdır.
:::

## Kelebek

Teorem ancak dönüşüm hızlıysa hızlı bir çarpma verir. $n$ noktada doğrudan değer hesaplamak yine $n^2$ çarpıma mal olur. Hızlı yöntem $X^n + 1$'i tekrar tekrar ikiye böler. Herhangi $s$ ve $m$ için şu geçerlidir:
$$ X^{2m} - s^2 = (X^m - s)(X^m + s) . $$ {#eq:pqcs-halves}
$r = r_{\mathrm{lo}} + X^m r_{\mathrm{hi}}$'nin derecesi $2m$'den küçük olsun; $r_{\mathrm{lo}}$ ve $r_{\mathrm{hi}}$'nin dereceleri $m$'den küçüktür. $X^m - s$ modülünde $X^m \equiv s$ ve $X^m + s$ modülünde $X^m \equiv -s$ olduğundan şu geçerlidir:
$$ r \bmod (X^m - s) = r_{\mathrm{lo}} + s \, r_{\mathrm{hi}}, \qquad r \bmod (X^m + s) = r_{\mathrm{lo}} - s \, r_{\mathrm{hi}} . $$ {#eq:pqcs-butterfly}
İki kalan da $s$'nin $r_{\mathrm{hi}}$'nin katsayılarıyla $m$ çarpımından gelir. $u$ ve $v$'den $u + s v$ ile $u - s v$'yi yapan çizgi çifti bir kelebektir. $L = \log_2 n$ olsun; $\mathrm{BitRev}_L(k)$, $L$ ikili basamağı $k$'ninkilerin ters sırada yazılmışı olan sayı olsun.

::: algorithm alg:pqcs-ntt (Kelebeklerle dönüşüm)
Girdi: $a \in R_q$'nun $a_0, \dots, a_{n-1} \in \mathbb{Z}_q$ katsayıları ve mertebesi $2n$ olan $\psi$. Çıktı: $0 \le i < n$ için, $a_i$'nin yerinde, $\hat a_i = a(\psi^{2 \, \mathrm{BitRev}_L(i) + 1})$.

1. $k \gets 1$ ve $m \gets n/2$ alın.
2. $m \ge 1$ olduğu sürece:
3. $\quad$ $\mathit{start} = 0, 2m, 4m, \dots, n - 2m$ için:
4. $\qquad$ $s \gets \psi^{\mathrm{BitRev}_L(k)}$ ve $k \gets k + 1$ alın;
5. $\qquad$ $j = \mathit{start}, \dots, \mathit{start} + m - 1$ için: $t \gets s \, a_{j+m}$, sonra $a_{j+m} \gets a_j - t$ ve $a_j \gets a_j + t$ alın.
6. $\quad$ $m \gets m/2$ alın.
7. $a_0, \dots, a_{n-1}$ döndürün.
:::

Neden işe yarar: $X^n + 1$'in çarpanlarını bir ikili ağaç olarak düşünün. $0 \le b < 2^\ell$ için $\ell$ derinliğinde ve $b$ yerindeki düğüm şudur:
$$ X^{n/2^\ell} - \psi^{e(\ell, b)}, \qquad e(\ell, b) = \frac{n \, (2 \, \mathrm{BitRev}_\ell(b) + 1)}{2^\ell} . $$
Kök $X^n - \psi^n = X^n + 1$'dir. $\ell < L$ için $e = e(\ell, b)$ üssü çift sayıdır. $\ell + 1$ basamağı ters çevirmek $\mathrm{BitRev}_{\ell+1}(2b) = \mathrm{BitRev}_\ell(b)$ ve $\mathrm{BitRev}_{\ell+1}(2b+1) = 2^\ell + \mathrm{BitRev}_\ell(b)$ verir. Demek ki iki çocuğun üsleri $e/2$ ve $e/2 + n$'dir. $\psi^{e/2 + n} = -\psi^{e/2}$ olduğundan, $s = \psi^{e/2}$ ile @eq:pqcs-halves gereğince düğüm iki çocuğunun çarpımıdır. Aynı basamak sayımı $e/2 = \mathrm{BitRev}_L(2^\ell + b)$ olduğunu gösterir. Adım 4, $(\ell, b)$ düğümüyle $k = 2^\ell + b$ iken karşılaşır, bu yüzden bu $s$'yi kullanır. $\ell$ üzerinde tümevarımla ve @eq:pqcs-butterfly gereğince, blok uzunluğu $m = n/2^{\ell+1}$ olan geçişten sonra $b$ bloğu, $a$'nın $(\ell + 1, b)$ düğümü modülündeki kalanını tutar. $L$ derinliğinde düğüm $X - \psi^{2 \, \mathrm{BitRev}_L(b) + 1}$'dir ve $a$'nın $X - x$ modülündeki kalanı $a(x)$'tir.

Her geçiş, her kelebek için bir tane olmak üzere, $n/2$ çarpıma mal olur ve $L$ geçiş vardır. Demek ki dönüşüm $\mathbb{Z}_q$'da $(n/2) \log_2 n$ çarpıma mal olur. Ters dönüşüm geçişleri ters sırada yürütür. $u = r_{\mathrm{lo}} + s r_{\mathrm{hi}}$ ve $v = r_{\mathrm{lo}} - s r_{\mathrm{hi}}$'den $u + v = 2 r_{\mathrm{lo}}$ ve $s^{-1}(u - v) = 2 r_{\mathrm{hi}}$ hesaplar ve sonunda her katsayıyı $2^{-L} = n^{-1}$ ile çarpar. O zaman $R_q$'daki bir çarpım iki dönüşüme, $n$ koordinat çarpımına ve bir ters dönüşüme, yani yaklaşık $3 (n/2) \log_2 n + 2n$ çarpıma mal olur: $n = 256$ için, 65 536'ya karşılık 3584. @fig:pqcs-ntt, $n = 8$ için üç geçişi gösterir.

::: figure fig:pqcs-ntt {fig=c9-pqcs-ntt width=1.0}
$n = 8$, $q = 17$ ve mertebesi 16 olan $\psi = 3$ için, $1, 2, \dots, 8$ katsayıları üzerinde @alg:pqcs-ntt. Her geçiş, aralarındaki uzaklık $m = 4$, 2 ve 1 olan satırları eşler. Renkli çizgiler, alttaki değerin, ortaya yazılmış olan bloğun $s$ sabitiyle çarpımını taşır. Sağ sütun, $a$'nın $\psi^{2\,\mathrm{BitRev}_3(i) + 1}$'deki değerlerini bit tersleme sırasıyla tutar. 12 çarpım, $(8/2) \log_2 8$'dir.
:::

## Standartların iki asalı

FIPS 203, $n = 256$ ve $q = 3329$ kullanır [@fips203]. Burada $q - 1 = 3328 = 2^8 \cdot 13$'tür, bu yüzden $2n = 512$, $q - 1$'i bölmez ve @alg:pqcs-ntt ağacın dibine ulaşamaz.

::: proposition prop:pqcs-kyber-split (3329 modülünde çarpanlara ayrılma)
$q = 3329$ olsun. O zaman $\mathbb{Z}_q^\times$ içinde 17'nin mertebesi 256'dır ve $\mathbb{Z}_q^\times$'in hiçbir elemanının mertebesi 512 değildir. $\mathbb{Z}_q[X]$ içinde şu geçerlidir:
$$ X^{256} + 1 = \prod_{i=0}^{127} \big( X^2 - 17^{2 \, \mathrm{BitRev}_7(i) + 1} \big) , $$ {#eq:pqcs-kyber-split}
ve 128 çarpan birbirinden farklı ve indirgenemezdir.
:::

İspat @exr:pqcs-kyber-split alıştırmasıdır. Çarpanlar, $17^{\mathrm{BitRev}_7(k)}$ sabitleriyle, @alg:pqcs-ntt algoritmasının ikiye bölme adımlarından gelir. Ağaç 7 derinliğinde durur; orada çarpanlar, $e$ tek sayı olmak üzere, $X^2 - 17^e$'dir. $17^e$'nin bir karekökünün mertebesi 512 olurdu ve 3329'un bu mertebede bir elemanı yoktur. 17'nin 3329 modülünde art arda alınan kareleri şunlardır:
$$ 17, \ 289, \ 296, \ 1062, \ 2642, \ 2580, \ 1729, \ 3328 , $$
bu yüzden $17^{128} = 3328 = -1$ ve $17^{256} = 1$'dir. 17'nin mertebesi 256'yı böler ve 128'i bölmez, bu yüzden 256'dır. @thm:cycl-mod-q çarpanların sayısını hemen öngörür. $X^{256} + 1$, $\Phi_{512}$'dir, $3329 \equiv 257 \pmod{512}$ ve $257^2 = 66\,049 = 129 \cdot 512 + 1$'dir. Demek ki 3329'un 512 modülündeki mertebesi 2'dir ve $\Phi_{512}$, derecesi 2 olan $256/2 = 128$ indirgenemez çarpanın çarpımıdır. @fig:pqcs-splitting ağacı gösterir.

::: figure fig:pqcs-splitting {fig=c9-pqcs-splitting width=1.0}
@eq:pqcs-halves ile $X^{256} + 1$'in 3329 modülündeki çarpanları. Her düğüm, iki çocuğu olan $X^m - s$ ile $X^m + s$'nin çarpımıdır. Sol sütun dereceyi verir. 128 yaprağın derecesi 2'dir ve hiçbiri çarpanlara ayrılmaz, çünkü 3329 modülünde mertebesi 512 olan bir birim kök yoktur.
:::

Demek ki FIPS 203, $k = 1, \dots, 127$ için $17^{\mathrm{BitRev}_7(k)}$ sabitleriyle (ilkleri $1729, 2580, 3289, 2642$) @alg:pqcs-ntt algoritmasının yedi geçişini yürütür. Sonuç, derecesi en çok 1 olan 128 kalanı tutar [@fips203]. Böyle iki kalan $X^2 - \gamma$ modülünde, $\mathbb{Z}_q$'da beş çarpımla çarpılır, çünkü $(a_0 + a_1 X)(b_0 + b_1 X) \equiv (a_0 b_0 + \gamma a_1 b_1) + (a_0 b_1 + a_1 b_0) X$'tir. Ters dönüşüm, 3329 modülünde $3303 = 128^{-1}$ ile çarpar.

FIPS 204, $n = 256$ ve $q = 8\,380\,417$ kullanır [@fips204]. Burada $q - 1 = 2^{13} \cdot 1023$'tür, bu yüzden 512, $q - 1$'i böler. Standart $\zeta = 1753$ alır ve $q$ modülünde $1753^{256} \equiv -1$'dir, bu yüzden 1753'ün mertebesi 512'dir. $X^{256} + 1$'in bütün çarpanları doğrusaldır ve @alg:pqcs-ntt sekiz geçişin hepsini yürütür.

::: check chk:pqcs-ntt
1. $X^{64} + 1$, 17, 97, 193 ve 257 asallarından hangileri için doğrusal çarpanlara ayrılır?
2. @alg:pqcs-ntt, $n = 1024$ için $\mathbb{Z}_q$'da kaç çarpıma mal olur?
3. @ex:pqcs-ntt-small içinde, $ab$'nin $a_3$ katsayısını @eq:pqcs-intt ile hesaplayın.
:::
