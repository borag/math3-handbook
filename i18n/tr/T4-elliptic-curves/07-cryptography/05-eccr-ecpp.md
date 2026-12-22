---
title: Eğrilerle asallığı ispatlamak
source: content/T4-elliptic-curves/07-cryptography/05-eccr-ecpp.md
source_hash: "98a0c1b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Miller-Rabin gibi bir olası asal testi, $N$'nin yüksek güvenle asal olduğunu söyler ama bir ispat vermez. Pocklington testi (@thm:prt-pocklington), $N - 1$'in büyük bir çarpanlanmış kısmı olduğunda bir ispat verir: $N - 1 = FR$ olmalı, $F \geq \sqrt{N}$ olmalı ve $F$'nin asal çarpanları bilinmelidir. Büyük $N$'lerin çoğunda kimse $N - 1$'i bu kadar çarpanlarına ayıramaz. $(\mathbb{Z}/N\mathbb{Z})^\times$ grubunun yalnızca bir mertebesi vardır: $N - 1$. Eğriler ise yine birçok mertebe sunar.

## Ölçüt

Eğrilerdeki benzeri, $N - 1$ yerine bir noktanın mertebesinin bir $m$ katını kullanır. Bu ölçüt @sec:eccr-ecm kısmındaki mod $N$ aritmetiğini kullanır.

::: theorem thm:eccr-ecpp (Goldwasser-Kilian ölçütü)
$\gcd(N, 6) = 1$ olan $N > 1$ verilsin. $E : y^2 = x^3 + ax + b$ eğrisi için $\gcd(4a^3 + 27b^2, N) = 1$ olsun ve $P$, $E$'nin mod $N$ bir noktası olsun. $m \geq 1$ olsun ve $q$, $m$'nin $q > (N^{1/4} + 1)^2$ olan bir asal çarpanı olsun. $P' = (m/q)P$ hesabının mod $N$ bir afin nokta verdiğini, $qP'$ hesabının $O$ verdiğini ve her iki hesaptaki bütün terslerin var olduğunu varsayın. O zaman $N$ asaldır.
:::

::: proof
$N$'nin bileşik olduğunu varsayalım ve $p$ onun en küçük asal çarpanı olsun, yani $p \leq \sqrt{N}$. O zaman $p > 3$ ve $p \nmid 4a^3 + 27b^2$ olur, dolayısıyla $E$ mod $p$ bir eliptik eğridir. Bütün tersler var olduğu için @sec:eccr-ecm gereğince hesaplar mod $p$ indirgenince $E(\mathbb{F}_p)$ grubunun işlemine iner.

$P'$ afin bir noktadır, yani $P' \bmod p \neq O$, ama $q(P' \bmod p) = O$. $q$ asal olduğundan $P' \bmod p$ noktasının mertebesi $q$'dur ve $q \leq \#E(\mathbb{F}_p)$ olur. Hasse sınırı (@thm:ecff-hasse) $\#E(\mathbb{F}_p) \leq p + 1 + 2\sqrt{p} = (\sqrt{p} + 1)^2$ verir. $\sqrt{p} \leq N^{1/4}$ ile bu, $q \leq (N^{1/4} + 1)^2$ sonucunu verir. Bu bir çelişkidir.
:::

Teorem, Pocklington testinin biçimindedir. $q$ asalı, çarpanlanmış $F$ kısmının rolünü oynar ve yaklaşık $\sqrt{N}$ olan $(N^{1/4} + 1)^2$ sınırı da aynı büyüklüktedir. Ama $q$'nun kendisinin de asal olduğu ispatlanmalıdır. $q$, $N$'den küçüktür, bu yüzden ispat özyinelemeli olabilir.

## Sertifikalar

Goldwasser ve Kilian teoremi bir algoritmaya dönüştürdü [@goldwasser1999]. Olası bir asal olan $N$ ile başlayın.

1. Rastgele bir eğri seçin ve $\#E(\mathbb{F}_N)$ değerini, $\log N$ cinsinden polinom zamanda çalışan Schoof algoritmasıyla sayın.
2. $\#E(\mathbb{F}_N) = kq$ olana kadar tekrarlayın. Burada $k$ küçüktür ve $q$, $(N^{1/4} + 1)^2$'nin üstünde olası bir asaldır.
3. $kP \neq O$ olan bir $P$ noktası bulun. O zaman $q(kP) = O$ olur. Bir hesap başarısız olursa $N$ bileşiktir.
4. $q$'nun asal olduğunu aynı yolla ispatlayın.

2\. adım kaç eğri ister? Mertebeler, @thm:ecff-hasse aralığına yayılır. $k$, mertebenin küçük bir sınırın altındaki asallardan oluşan kısmı olsun, böylece $q$, $N/k$'ya yakın olur. [[prime-number-theorem|Asal sayı teoremi]] gereğince bu büyüklükte rastgele bir sayı yaklaşık $1/\ln N$ olasılıkla asaldır. Küçük çarpanları atıldıktan sonra bu olasılık daha da artar. Yani arama $\ln N$ mertebesinde eğri dener ve her eğrinin noktaları ayrıca sayılır.

Her adım sayıyı kabaca $k$'ya böler, bu yüzden zincirin yaklaşık $\log N$ halkası vardır. Zincir, deneme bölmesiyle işlenecek kadar küçük bir asalda biter. Halkaların eğrilerle ve noktalarla birlikte listesi bir **eliptik eğri asallık ispatı** (elliptic curve primality proving) sertifikasıdır. Herkes onu halka başına birkaç katla kontrol edebilir. Bu, sertifikanın bulunmasından çok daha hızlıdır.

::: example ex:eccr-ecpp-chain ($10^9 + 7$'den bir zincir)
$N = 1000000007$, $y^2 = x^3 + 3x + 1$ eğrisi ve $P = (0, 1)$ olsun. @alg:ecff-order algoritmasının 1'den 6'ya kadar adımları, $mP = O$ olan $m = 1000037829$ değerini bulur. $P$'nin mertebesi $7q$'dur ve $4\sqrt{N}$'nin çok üstündedir, bu yüzden @prop:ecff-bsgs-order gereğince $m = \#E(\mathbb{F}_N)$ olur. Burada $m = 21q$ ve $q = 47620849$ asaldır. $q$, $(N^{1/4} + 1)^2 \approx 31979$ değerinin üstündedir. $21P$ noktası afindir ve $q \cdot 21P = O$ olur. Yani $q$ asal olduğunda $N$ de asaldır.

Zincir, $a$'nın başka değerleri için $y^2 = x^3 + ax + 1$ eğrileri ve $P = (0, 1)$ ile 37'ye kadar sürer (@fig:eccr-ecpp).
:::

Bir halkayı aramak yavaştır ama kontrol etmek hızlıdır. Sonraki örnek son halkayı elle kontrol eder.

::: example ex:eccr-ecpp-check (Son halkanın kontrolü)
@fig:eccr-ecpp içindeki son halka, 197'nin asallığını 37'den ispatlar. Eğri mod 197 olarak $y^2 = x^3 + x + 1$'dir, $P = (0, 1)$ ve $k = 6$'dır. $P$'yi ikiye katlamak $1/2 \equiv 99$ eğimini kullanır ve $2P = (148, 122)$ verir. Sonra $3P = (72, 20)$ olur ve $P' = 6P = (90, 83)$ afindir. $37 = 100101_2$ basamaklarını izleyen ikiye katla ve topla yöntemi $36P' = (90, 114)$ verir. $83 + 114 = 197$ olduğundan bu nokta $-P'$'dür, yani $37P' = O$ olur.

Yol boyunca her ters vardı. Sınır $(197^{1/4} + 1)^2 \approx 22.5 < 37$'dir. Yani @thm:eccr-ecpp, 37 asal olduğunda 197'nin asal olduğunu ispatlar ve 37 deneme bölmesiyle asaldır.
:::

::: figure fig:eccr-ecpp {fig=t4-eccr-ecpp width=0.95}
@thm:eccr-ecpp ile $10^9 + 7$ için bir sertifika. $N$'den $q$'ya giden her ok, $a$ ile verilen $y^2 = x^3 + ax + 1$ eğrisini, $P = (0, 1)$ noktasını ve $k = m/q$ çarpanını taşır. Yedi asal $1000000007$, $47620849$, $2380373$, $1189703$, $10631$, $197$ ve $37$'dir ve sonuncusu deneme bölmesiyle asaldır.
:::

Goldwasser ve Kilian, yöntemlerinin asalların yok olacak kadar küçük bir oranı dışında hepsi için beklenen polinom zamanda çalıştığını ispatladı. Maliyetli adım nokta sayımıdır. Atkin ve Morain bundan kaçınır [@atkin1993]. Küçük bir $D < 0$ diskriminantı için $4N = t^2 + |D|s^2$ yazarlar, sonra $\mathbb{F}_N$ üzerinde tam olarak $N + 1 - t$ noktası olan bir eğri kurarlar. Eğrinin, diskriminantı $D$ olan bir düzenle karmaşık çarpımı vardır ve eğrinin kuruluşu Bölüm 10'daki sınıf polinomlarını kullanır.

::: check chk:eccr-ecpp
1. @fig:eccr-ecpp içindeki 10631'den 197'ye giden halka için @thm:eccr-ecpp sınırını kontrol edin.
2. @thm:eccr-ecpp içinde $q$ neden asal olmalıdır? İspatın aksi hâlde başarısız olan adımını söyleyin.
3. @ex:eccr-ecpp-chain içinde $m$, $N$'nin asal olduğu varsayılarak bulundu. Bu neden ispatı zayıflatmaz?
:::
