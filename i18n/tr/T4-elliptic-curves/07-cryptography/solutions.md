---
title: Çözümler
source: content/T4-elliptic-curves/07-cryptography/solutions.md
source_hash: "9a64ec0c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:eccr-dlp
1. Eğim $(3 \cdot 0 + 1)/(2 \cdot 1) = 1/2 \equiv 51$'dir, çünkü $2 \cdot 51 = 102 \equiv 1$. Sonra $x = 51^2 = 2601 \equiv 76$ ve $y = 51(0 - 76) - 1 = -3877 \equiv 62$ bulunur. Yani $2(0, 1) = (76, 62)$ olur ve bu nokta $5G = 2 \cdot 55G$'dir.
2. Eve $E$, $G$, $A$ ve $B$'yi görür. $a$, $b$ ya da $K$'yi görmez.
3. Eve $K = bA = 11(11, 38)$ noktasını hesaplardı. Bu, Alice'in $6B$ olarak bulduğu $66G = (32, 28)$ noktasıyla aynıdır.
:::

::: answer chk:eccr-scalar
1. $13 = 1101_2$ olduğundan katlar 1, 2, 3, 6, 12, 13'tür. Bu, 3 ikiye katlama ve 2 toplama eder. @prop:eccr-double-add-cost, $L = 4$ ve $s = 3$ için aynı sonucu verir.
2. Afin nokta $(53/2^2, 62/2^3)$'tür. Burada mod 101'de $4^{-1} = 76$ ve $8^{-1} = 38$'dir, çünkü $304 = 3 \cdot 101 + 1$. Böylece $x = 53 \cdot 76 = 4028 \equiv 89$ ve $y = 62 \cdot 38 = 2356 \equiv 33$ bulunur.
3. $6 = 110_2$. Çiftler şöyledir: $(0, 1)$, sonra 1 basamağı için $(1, 2)$, 1 basamağı için $(3, 4)$ ve 0 basamağı için $(6, 7)$.
:::

::: answer chk:eccr-attacks
1. $m = 2^{80}$ ile yaklaşık $2^{80}$ nokta saklar ve en çok yaklaşık $2^{81}$ grup işlemi yapar.
2. Mertebesi 2 olan bir grupta 10 logaritma çözer, her biri $k \bmod 2^{10}$ sayısının ikili basamaklarından birine karşılık gelir. Bir de mertebesi $q$ olan grupta bir logaritma çözer.
3. $6k \equiv 72 \pmod{105}$ denkliği $k$'yi yalnızca mod 35 belirler, çünkü $\gcd(6, 105) = 3$. Üç adayı kontrol etmek doğru olanı seçer.
:::

::: answer chk:eccr-ecm
1. Mod 599'da $P$'nin mertebesi $640 = 2^7 \cdot 5$'tir. Ama $7! = 2^4 \cdot 3^2 \cdot 5 \cdot 7$ içinde yalnızca $2^4$ vardır, bu yüzden $640 \nmid 7!$ olur ve $7!P$, mod 599'da $O$ değildir.
2. O zaman payda iki asala da bölünürdü, yani $n$ ile EBOB'u $n$ olurdu. Yöntem bir şey kazanmaz ve sonraki eğriye geçer.
3. $(\ln \ln x)^0 = 1$ olduğundan $L_x[1, c] = \exp((c + o(1)) \ln x) = x^{c + o(1)}$ olur. Ayrıca $L_x[0, c] = \exp((c + o(1)) \ln \ln x) = (\ln x)^{c + o(1)}$ olur.
:::

::: answer chk:eccr-ecpp
1. $10631^{1/4} \approx 10.15$, yani $(10631^{1/4} + 1)^2 \approx 124.4$. 197 asalı bundan büyüktür, teoremin istediği gibi.
2. İspat, $P' \bmod p \neq O$ ve $q(P' \bmod p) = O$ olduğundan $P' \bmod p$'nin mertebesinin tam olarak $q$ olduğunu kullanır. Bileşik bir $q$ için mertebe, $q$'nun küçük bir has böleni olabilirdi.
3. Teorem, varsayımlarını herkesin yineleyebileceği mod $N$ hesaplarla kontrol eder. $m$'nin nasıl bulunduğunun ispatta hiçbir rolü yoktur.
:::

::: answer chk:eccr-ecdsa
1. $h + rd = 50 + 793 = 843 \equiv 42 \pmod{89}$. Sonra $49 \cdot 42 = 2058 = 23 \cdot 89 + 11$, yani $s = 11$.
2. $w = s^{-1}$ var olmazdı. Ayrıca $s = 0$, $h + rd \equiv 0$ demektir ve bu $d = -h/r$'yi ele verir, bu yüzden imzalayan bunu hiç göndermez.
3. Aynı $r$, $kG$'nin aynı $x$-koordinatına sahip olduğu anlamına gelir. Yani $k$ nonce'u, işaret farkıyla, iki kez kullanılmıştır. O zaman @prop:eccr-nonce-reuse gizli anahtarı verir. İkinci nonce $-k$ ise $s_2$ yerine $-s_2$ alınır.
:::

::: answer chk:eccr-link-d12
1. $u = \ln x$ olsun. O zaman $\ln L_x[1/2, c] = c\sqrt{u \ln u}$ olur. Sabit bir $k$ ve $\epsilon > 0$ için, $u \to \infty$ iken $c\sqrt{u \ln u}/(k \ln u) \to \infty$ ve $c\sqrt{u \ln u}/(\epsilon u) \to 0$ olur.
2. $\ell = \log_2 n$ için $n^{1/4} = 2^{\ell/4}$'tür, yani büyüklüğe göre üsteldir.
:::

## Alıştırmalar

::: solution exr:eccr-f5-five
$2P$ için eğim $(3 \cdot 0 + 1)/2 = 3$'tür, çünkü $2 \cdot 3 = 6 \equiv 1$. Sonra $x = 9 \equiv 4$ ve $y = 3(0 - 4) - 1 = -13 \equiv 2$, yani $2P = (4, 2)$. $4P$ için eğim $(3 \cdot 16 + 1)/4 = 49/4 \equiv 4/4 = 1$'dir. Sonra $x = 1 - 8 \equiv 3$ ve $y = 1 \cdot (4 - 3) - 2 \equiv 4$, yani $4P = (3, 4)$. $5P = 4P + P$ için eğim $(1 - 4)/(0 - 3) = 1$'dir. Sonra $x = 1 - 3 - 0 \equiv 3$ ve $y = 1 \cdot (3 - 3) - 4 \equiv 1$, yani $5P = (3, 1)$. Kontrol: $27 + 3 + 1 = 31 \equiv 1 = 1^2$.
:::

::: solution exr:eccr-binary-100
$100 = 1100100_2$. Baştaki basamaktan sonra $R = P$'dir. $1, 0, 0, 1, 0, 0$ basamakları sırasıyla $2P, 3P$, sonra $6P$, sonra $12P$, sonra $24P, 25P$, sonra $50P$, sonra $100P$ verir. Bu, 6 ikiye katlama ve 2 toplama eder. Burada $L = 7$ ve $s = 3$'tür, yani @prop:eccr-double-add-cost, $L - 1 = 6$ ve $s - 1 = 2$ verir.
:::

::: solution exr:eccr-toy-exchange
@exr:eccr-f5-five gereğince $A = 2G = (4, 2)$ ve $B = 4G = (3, 4)$. Alice $2B$'yi hesaplar: eğim $(3 \cdot 9 + 1)/8 = 28/8 \equiv 3/3 = 1$'dir, yani $x = 1 - 6 \equiv 0$ ve $y = 1 \cdot (3 - 0) - 4 \equiv 4$. Ortak nokta $(0, 4)$'tür. Bob $4A = 8G$'yi bulur ve $G$'nin mertebesi 9 olduğundan $8G = -G = (0, 4)$'tür.
:::

::: solution exr:eccr-jacobian
$X = 91$, $Y = 1$, $Z = 1$ ile: $S = 4 \cdot 91 = 364 \equiv 61$ ve $M = 3 \cdot 91^2 + 1 = 24844 \equiv 99$. Sonra $X' = 99^2 - 122 = 9679 \equiv 84$, $Y' = 99(61 - 84) - 8 = -2285 \equiv 38$ ve $Z' = 2$. Şimdi $2^{-1} = 51$, $51^2 \equiv 76$ ve $51^3 \equiv 38$. Böylece $x = 84 \cdot 76 = 6384 \equiv 21$ ve $y = 38 \cdot 38 = 1444 \equiv 30$. Bu, $4G = (21, 30)$'dur.
:::

::: solution exr:eccr-lean-gcd
`norm_num` taktiğinin, sayılar üzerinde `Nat.gcd` değerini hesaplayan bir uzantısı vardır.

```lean
import Mathlib.Tactic.NormNum.GCD

/-- The factor 599 of 455839 = 599 * 761, as a gcd. -/
example : Nat.gcd 455839 1198 = 599 := by norm_num
```

Burada $1198 = 2 \cdot 599$ ve $455839 = 599 \cdot 761$'dir, yani EBOB 599'dur ve bu, 455839'un 1'den ve kendisinden farklı bir bölenidir. @fig:eccr-ecm içinde 315074 paydası 1198'in rolünü oynar: $2 \cdot 263 \cdot 599$'dur ve $n$ ile EBOB'u 599'dur.
:::

::: solution exr:eccr-bsgs-101
$Q = (55, 65)$ bebek adımları arasında değildir. Dev adım $-11G = (93, 17)$'dir. Sonra $Q - 11G = (50, 35)$ saklı değildir ve $Q - 22G = (89, 33) = 3G$'dir. Yani $k = 2 \cdot 11 + 3 = 25$.
:::

::: solution exr:eccr-ecm-1715
$2P$ için: eğim $4/2$'dir ve $2^{-1} \equiv 858$, yani $\lambda = 2$ ve $2P = (4, 1706)$. $3(2P)$ için $2P$'yi ikiye katlayın: pay $3 \cdot 16 + 4 = 52$, payda $2 \cdot 1706 \equiv 1697$'dir ve tersi 1048'dir. Böylece $\lambda \equiv 1331$ ve $4P = (1673, 1210)$. $2P$'yi ekleyin: eğim $(1706 - 1210)/(4 - 1673) \equiv 496/46$'dır, $46^{-1} \equiv 261$ olduğundan $\lambda \equiv 831$ ve $6P = (1169, 869)$.

$4(6P)$ için iki kez ikiye katlayın. İlk ikiye katlamada pay 837, payda $1738 \equiv 23$'tür ve tersi 522'dir. Böylece $\lambda \equiv 1304$ ve $12P = (228, 1685)$. İkinci ikiye katlamada payda $2 \cdot 1685 \equiv 1655$'tir ve $\gcd(1655, 1715) = 5$. Yani $1715 = 5 \cdot 343$.

Mod 5'te eğrinin 8 noktası vardır ve $P$'nin mertebesi 8'dir, bu da $4! = 24$'ü böler. Mod 7'de $P$'nin mertebesi 5'tir ve bu 24'ü bölmez. Yani $24P$ mod 5'te $O$'dur ama mod 7'de değildir. Gerçekten de $1685 \equiv 0 \pmod 5$: mod 5'te $12P$, mertebesi 2 olan bir noktadır.
:::

::: solution exr:eccr-ladder-cost
Merdiven, 256 basamağın her biri için bir toplama ve bir ikiye katlama yapar, yani $n$ ne olursa olsun 512 işlem. İlk turda $R_0 = O$ ve basamak baştaki 1'dir, bu yüzden $R_0 + R_1 = P$ toplaması önemsizdir ama $2R_1 = 2P$ ikiye katlaması önemsiz değildir. Böylece merdiven 511 gerçek işlem yapar. İkiye katla ve topla yöntemi 255 ikiye katlama ve $s - 1$ toplama yapar. En iyi durumda $s = 1$'dir ve 255 işlem yapar. Ortalamada $s - 1 \approx 127.5$'tir, yani yaklaşık 383. En kötü durumda $s = 256$'dır ve 510 işlem yapar. İkiye katla ve topla yalnızca 1 basamaklarında toplar, bu yüzden süresi 1 basamaklarının sayısını ele verir ve her adımın zamanlaması basamakları ele verir. Merdiven her basamakta aynı işi yapar.
:::

::: solution exr:eccr-nonce-numbers
$h_2 + rd = 31 + 793 = 824 \equiv 23$ ve $49 \cdot 23 = 1127 \equiv 59$. Yani imza $(61, 59)$'dur. @eq:eccr-nonce gereğince $k \equiv (50 - 31)/(11 - 59) = 19/(-48) \equiv 19/41$. Burada $41^{-1} \equiv 76$'dır, çünkü $41 \cdot 76 = 3116 = 35 \cdot 89 + 1$, yani $k \equiv 19 \cdot 76 = 1444 \equiv 20$. Sonra $d \equiv (11 \cdot 20 - 50)/61 = 170/61 \equiv 81/61$. Burada $61^{-1} \equiv 54$'tür, yani $d \equiv 81 \cdot 54 = 4374 \equiv 13$.
:::

::: solution exr:eccr-pohlig-numbers
$n = 105 = 3 \cdot 5 \cdot 7$. $q = 3$ için: $35G = (28, 93)$ ve $35Q = (28, 8) = -35G = 2 \cdot 35G$, yani $k \equiv 2 \pmod 3$. $q = 5$ için: $21G = (46, 76)$, $2 \cdot 21G = (86, 34) = 21Q$, yani $k \equiv 2 \pmod 5$. $q = 7$ için: $15G = (57, 44)$ ve katları $(3, 43)$, $(72, 96)$, $(72, 5)$, $(3, 58)$'dir. Sonuncusu $5 \cdot 15G = 15Q$'dur, yani $k \equiv 5 \pmod 7$. Şimdi $k \equiv 2 \pmod{15}$ için 2, 17, 32, 47 bulunur ve $47 \equiv 5 \pmod 7$. Yani $k = 47$.
:::

::: solution exr:eccr-running-times
$u = \ln n$ ile $\log_2 L_n[1/3, c] = c\, u^{1/3} (\ln u)^{2/3} / \ln 2$ ve $c \approx 1.923$'tür. Bu, beş modül için yaklaşık 86.8, 116.9, 138.7, 203.0 ve 269.4 verir. Eğriler 80, 112, 128, 192 ve 256 verir. İki sütun aynı hızla büyür ve 5 ile 13 bit arasında farklıdır. Atılan $o(1)$ ve eleğin sabit çarpanları farkı açıklar, NIST tablosu ise eğri büyüklüklerine yuvarlar.
:::

::: solution exr:eccr-ecm-compute
`examples/T4/ecc` içindeki `TestECMTwelveDigits` bunu çalıştırır. $a = 1, \dots, 16$ eğrileri başarısız olur: her biri için $P$'nin mod $p$ ve mod $q$ mertebesinin $10^4$'ten büyük bir asal çarpanı vardır. $a = 17$ eğrisi $n$'yi $k = 6329$'da, 17 eğriden sonra parçalar ve $p$'yi verir. Mod $p$ için $P$'nin mertebesi şudur:
$$ 100000136674 = 2 \cdot 1399 \cdot 5647 \cdot 6329 , $$
bu sayı @thm:ecff-hasse aralığındadır, dolayısıyla $\#E(\mathbb{F}_p)$'dir. En büyük asalı 6329'dur, yani $6329!P$ mod $p$'de $O$'dur ama $6328!P$ değildir. Mod $q$'da $P$'nin mertebesi $2 \cdot 3 \cdot 13 \cdot 241 \cdot 26598541$'dir ve $10^4$'ten büyük bir asal içerir. Yani paydayı yalnızca $p$ böler.
:::

::: solution exr:eccr-ladder-proof
İlk turdan önce $(R_0, R_1) = (O, P) = (m_LP, (m_L + 1)P)$'dir. $d_i$ turundan önce $R_0 = m_{i+1}P$ ve $R_1 = (m_{i+1} + 1)P$ olsun ve $m_i = 2m_{i+1} + d_i$ olduğunu hatırlayın. $d_i = 0$ ise tur $2R_0 = 2m_{i+1}P = m_iP$ ve $R_0 + R_1 = (2m_{i+1} + 1)P = (m_i + 1)P$ verir. $d_i = 1$ ise $R_0 + R_1 = (2m_{i+1} + 1)P = m_iP$ ve $2R_1 = (2m_{i+1} + 2)P = (m_i + 1)P$ verir. Tümevarımla iddia her turdan sonra geçerlidir. Son turdan sonra $R_0 = m_0P = nP$'dir. $L$ turun her biri bir toplama ve bir ikiye katlama yapar.
:::

::: solution exr:eccr-pohlig-proof
$G$'nin mertebesi $n$'dir, yani $H = (n/q)G$'nin mertebesi $q$'dur. $K_j = k_0 + k_1q + \dots + k_{j-1}q^{j-1}$ olsun. $k \equiv K_e \pmod{q^e}$ ve $j + 1 \leq e$ olduğundan, bir $u$ tam sayısı için $k - K_j = k_jq^j + uq^{j+1}$ yazılır. O zaman şu eşitlik geçerlidir:
$$ \frac{n}{q^{j+1}}(Q - K_jG) = \frac{n}{q^{j+1}}(k - K_j)G = k_j \frac{n}{q}G + u\,nG = k_jH . $$
$0 \leq k_j < q$ ve $H$'nin mertebesi $q$ olduğundan, $k_jH$ noktası $k_j$'yi belirler. Böylece $k_0, k_1, \dots, k_{e-1}$ sırayla bulunur, her biri $\langle H \rangle$ içinde bir logaritmadan gelir ve bunlar $k \bmod q^e$'yi verir. $n$'yi bölen $q$ asalları için $q^e$ modülleri aralarında asaldır ve çarpımları $n$'dir. Yani Çin kalan teoremi $k \bmod n$'yi verir.
:::

::: solution exr:eccr-ecm-proof
Bir ters başarısız olursa $d$ paydası için $\gcd(d, n) > 1$ olur ve birinci durum geçerlidir. $k = B$'ye kadar her tersin var olduğunu ve $Q$'nun öncesinde mod $n$'de hiç $O$ olmadığını varsayın. $p \nmid 4a^3 + 27b^2$ olduğundan eğri mod $p$'de bir eliptik eğridir. @sec:eccr-ecm kısmındaki indirgeme argümanı gereğince her adım mod $p$'de $E(\mathbb{F}_p)$'nin grup işlemine indirgenir. Yani $k$ adımından sonra $Q$, $k!(P \bmod p)$'ye indirgenir. $k = B$'de bu $O$'dur, çünkü $P \bmod p$'nin mertebesi $B!$'i böler. Mod $n$'deki bir afin nokta mod $p$'de bir afin noktaya indirgenir. Yani $Q = O$ mod $n$'dir ve ikinci durum geçerlidir.
:::

::: solution exr:eccr-ecdsa-proof
$N$ asal ve $1 \leq s < N$ olduğundan $s$, mod $N$'de tersinirdir. $s \equiv k^{-1}(h + rd)$ eşitliğinden $k \equiv s^{-1}(h + rd) = wh + wrd \equiv u_1 + u_2d \pmod N$ bulunur. $G$'nin mertebesi $N$ olduğundan şu eşitlik geçerlidir:
$$ X = u_1G + u_2Q = u_1G + u_2dG = (u_1 + u_2d)G = kG . $$
$1 \leq k < N$ ve $N$, $G$'nin mertebesi olduğundan $X = kG \neq O$'dur ve $x(X) \bmod N = x(kG) \bmod N = r$'dir. Ayrıca imzalama adımından $1 \leq r, s < N$'dir. Yani imza doğrulamayı geçer.
:::

::: solution exr:eccr-supersingular
(a) $\mathbb{F}_q^\times$, mertebesi $q - 1 = 2^m - 1$ olan devirli bir gruptur. Tek sayı olan $m$ için $2^m \equiv 2 \pmod 3$'tür, yani $3 \nmid q - 1$. Bu yüzden küp alma $\mathbb{F}_q^\times$ üzerinde birebir örtendir ve 0'ı sabit bırakır.

(b) $y \mapsto y^2 + y$ dönüşümü $\mathbb{F}_2$ üzerinde toplamsaldır ve çekirdeği $\{0, 1\}$'dir. Yani görüntüsünün $q/2$ elemanı vardır ve görüntüdeki her değerin iki ters görüntüsü vardır. İz için $\operatorname{Tr}(y^2) = \operatorname{Tr}(y)$ olduğundan $\operatorname{Tr}(y^2 + y) = 0$ olur ve görüntü $\operatorname{Tr}$'nin çekirdeğindedir. İz, derecesi $2^{m-1} < q$ olan sıfırdan farklı bir polinomdur, yani özdeş olarak 0 değildir ve çekirdeğinin $q/2$ elemanı vardır. Dolayısıyla görüntü tam olarak çekirdektir.

(c) (b) gereğince $\operatorname{Tr}(x^3) = 0$ ise $x$ iki nokta verir, aksi hâlde hiç vermez. (a) gereğince $x$ gezdikçe $x^3$ de $\mathbb{F}_q$'yu gezer. Yani $2 \cdot q/2 = q$ afin nokta vardır ve $\#E(\mathbb{F}_q) = q + 1$'dir. Eğri tekil değildir, çünkü $y$'ye göre kısmi türev $2y + 1 = 1 \neq 0$'dır. Frobenius izi $q + 1 - \#E(\mathbb{F}_q) = 0$'dır ve $2 \mid 0$ olduğundan $E$ süpertekildir.

(d) Bir taban noktasının mertebesi $N$, $q + 1$'i böler ve $q + 1$ de $q^2 - 1$'i böler. Yani Weil eşleşmesi, $E(\mathbb{F}_q)$ içindeki logaritma problemini $\mathbb{F}_{q^2}^\times$ içine taşır [@washington2008, Bölüm 5]. Orada indeks hesabı alt üstel zamanda çalışır, bu yüzden bu eğri, büyüklüğünün düşündürdüğünden çok daha az güvenlik sağlar.
:::

::: solution exr:eccr-ecm-fixed-order
(a) @prop:ecff-x3-minus-x gereğince $\#E(\mathbb{F}_p) = p + 1$'dir. $P$'nin mod $p$ mertebesi grup mertebesini böler, yani $p + 1$'i ve dolayısıyla $B!$'i böler. Burada $4a^3 + 27b^2 = -4$'tür ve $p$ ile aralarında asaldır. Yani @thm:eccr-ecm-works uygulanır: 4. adım, $\gcd(d, n) > 1$ olan bir $d$ paydasıyla karşılaşır ya da mod $n$'de $Q = O$'ya ulaşır.

(b) Bu eğride $P$'nin mertebesi $p + 1$'i böler, yani yöntem $p$'yi yalnızca $p + 1$ yeterince pürüzsüzse bulur. Bu, $p$ üzerinde sabit bir koşuldur, Pollard yönteminde $p - 1$ üzerindeki koşul gibi, ve çoğu $p$ için sağlanmaz. Rastgele eğriler, @thm:ecff-hasse aralığına yayılmış mertebeler verir, yani her yeni eğri pürüzsüz bir mertebe için yeni bir şanstır.
:::
