---
title: Çözümler
source: content/C9-cryptography/08-digital-signatures/solutions.md
source_hash: "32453b6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dsig-opening
1. Olağan biçimde kazanmaz, çünkü $m$ bir sorguydu. Güçlü biçimde kazanır, çünkü $(m, \sigma')$ ikilisi cevaplardan biri değildir.
2. $2^3 = 8$ mesajı. Bir $\sigma$ değeri, ancak ve ancak $\sigma^3 \equiv m \pmod N$ ise $m$'nin imzasıdır.
3. Bir kodun etiketi gizli anahtarla kontrol edilir, bu yüzden bir saldırgan tahminlerini test edemez ve tek mesajlık bir kod, her tahminin doğru olma olasılığını eşit yapabilir. Bir imza ise açık anahtarla doğrulanır. Süresi sınırlı olmayan bir saldırgan, doğrulama başarılı olana kadar bütün $\sigma$ kelimelerini dener.
:::

::: answer chk:dsig-one-time
1. $(x_{1,0}, x_{2,1}, x_{3,0}) = (233, 385, 130)$.
2. En büyük sağlama toplamı $64 \cdot 15 = 960$'tır. Bütün basamakları $15$ olan bir özetin sağlama toplamı, basamakları $(0, 0, 0)$ olan $0$'dır. Demek ki $i \le 64$ için açık sonları, yani $f^{15}(x_i) = y_i$ noktalarını ve $x_{65}, x_{66}, x_{67}$ başlarını açar.
3. $2^{10} = 1024$ mesaj imzalar ve bir ispatta $10$ özet bulunur.
:::

::: answer chk:dsig-fdh
1. $m^*$, $m_1, m_2, \ldots$ sorgularından biri olsun diye. İndirgeme $y$'yi yalnızca bir özet sorgusuna koyar. $H(m^*)$ taklitten sonra çekilseydi hiçbir $j$ tahmini onu tutturamazdı.
2. Burada $Q = 2^{40} + 2^{20} + 1$'dir, bu yüzden $\mathrm{Adv}_{\mathrm{RSA}}(\mathcal{B}) \ge \frac{1}{2Q}$, yani yaklaşık $2^{-41}$ olur.
3. $2^{256}$'dan küçük değerler $\mathbb{Z}/N$'nin en çok $2^{256}/2^{2047} = 2^{-1791}$ kadarlık bir kısmını oluşturur. İndirgeme bir sorguyu düzgün dağılımlı bir tersinir eleman olan $y$ ile, diğer sorguları da düzgün dağılımlı tersinir $r_i^e$ elemanlarıyla cevaplamalıdır. Bu değerler neredeyse hiçbir zaman $2^{256}$'dan küçük değildir, bu yüzden cevapların dağılımı gerçek özetin dağılımı değildir ve saldırgan gerçek oyundaki gibi davranmak zorunda değildir.
:::

::: answer chk:dsig-schnorr
1. $s = 77 + 123 = 200$. Doğrulama: $360 \cdot 572 = 205\,920 = 100 \cdot 2039 + 2020$ ve $4^{200} \bmod 2039 = 2020$.
2. $x = (s_3 - s_2)/(3 - 2) = s_3 - s_2 \bmod q$. $k = 77$ ile cevaplar $323$ ve $446$'dır ve $446 - 323 = 123$ olur.
3. Gerçek doğrulayıcı $e$'yi $R$'yi aldıktan sonra çeker. @eq:dsig-simulate kullanan bir hileci $e$'yi $R$'den önce sabitlemelidir ve yalnızca doğrulayıcı aynı $e$'yi çekerse, yani $1/h$ olasılıkla geçer.
:::

::: answer chk:dsig-forking
1. $(R, s)$, $m$ için imza olsun. $g^s = R \, y^{H(R)}$ doğrulaması mesajı içermez, bu yüzden $(R, s)$ her $m'$ mesajı için geçerlidir.
2. $0.5\,(0.5/10 - 1/1019) = 0.5\,(0.05 - 0.00098) \approx 0.0245$.
3. $x$ olmadan, @eq:dsig-simulate ile, yalnızca $R$'den önce seçtiği bir $e$ meydan okuması için geçerli bir $(R, s)$ ikilisi üretebilir. Gerçek bir kâhin $(R, m)$'de başka bir değer verirdi. Bu yüzden simülatör $H(R, m) = e$ değerini kendisi koymalıdır.
:::

::: answer chk:dsig-dsa
1. $(r, -s \bmod N)$. Bu, $-k$ nonce'lu imzadır: $-kG$ noktasının birinci koordinatı $kG$'ninkiyle aynıdır ve $(-k)^{-1}(h + r d) = -s$ olur.
2. $678 \cdot 32 = 21\,696 = 21 \cdot 1021 + 255$ ve $100 + 252 \cdot 345 = 87\,040 = 85 \cdot 1021 + 255$.
3. İki imza eşittir. Gözlemci mesajın iki kez imzalandığını öğrenir, başka bir şey öğrenmez: $k$ ve anahtar cinsinden iki lineer denklem aynı denklemdir.
:::

::: answer chk:dsig-bls
1. $\sigma_1 = 4P_0$, bu yüzden $\hat e(\sigma_1, P_0) = z^4$ olur. Ayrıca $H(\texttt{buy}) = 7P_0$ ve $pk_1 = 3P_0$'dır, bu yüzden $21 \equiv 4 \pmod{17}$ olduğundan $\hat e(H(\texttt{buy}), pk_1) = z^{21} = z^4$ olur.
2. $u \mapsto \hat e(u, g)$ birebir olduğu için imzalar tektir. Bu yüzden eski bir mesaj için yeni bir geçerli imza yoktur ve güçlü biçimdeki her taklit, olağan biçimde de bir taklittir.
3. $\sigma = h(m) \, pk_1$. Bu, $h(m)\,x_1 P_0 = x_1 H(m)$'ye, yani imzaya eşittir.
:::

::: answer chk:dsig-certificates
1. Üç imza. $\mathit{cert}_1$'i imzalayan kök anahtarı bilmelidir.
2. $E$, $g^a$ ve $g^b$'yi değiştirmez, bu yüzden edilgen bir gözlemci gibi yalnızca bu iki değeri görür. $K = H(g^{ab})$'yi öğrenmek için $g^{ab}$'yi hesaplamalıdır; bu, @def:dlgc-cdh içindeki hesaplamalı problemdir.
3. Hayır. Oturum anahtarları uzun süreli anahtar altında şifrelenir. RSA gizli anahtarını sonradan ele geçiren kişi, kaydedilmiş oturum anahtarlarının şifresini çözer.
:::

## Alıştırmalar

::: solution exr:dsig-rsa-running
1. $6 = 2 \cdot 3$, $12 = 2^2 \cdot 3$ ve $18 = 2 \cdot 3^2$ olduğundan @prop:dsig-textbook-rsa içindeki madde 2 şunu verir:
$$ \sigma_6 = \sigma_2 \sigma_3 \bmod N = 653618, \quad \sigma_{12} = \sigma_2^2 \sigma_3 \bmod N = 188708, \quad \sigma_{18} = \sigma_2 \sigma_3^2 \bmod N = 126129 . $$
Örneğin $147\,521 \cdot 377\,886 = 55\,746\,120\,606 = 54\,004 \cdot 1\,032\,247 + 653\,618$ olur. Bir program $653\,618^3 \equiv 6$, $188\,708^3 \equiv 12$ ve $126\,129^3 \equiv 18 \pmod N$ olduğunu ve bunların $N$ modülünde $6^d$, $12^d$ ve $18^d$ olduğunu doğrular.

2. $2^3 = 8$ ve $10^3 = 1000$'dir, bu yüzden $2$, $8$ için ve $10$, $1000$ için geçerlidir. $\sigma \mapsto \sigma^3$, $\mathbb{Z}/N$'nin bir permütasyonu olduğundan bir mesajın imzası tektir; demek ki bunlar $8^d$ ve $1000^d$ imzalarıdır. Genel olarak $c^3 < N$ olduğunda $c$, $c^3$'ün imzasıdır. $101^3 = 1\,030\,301 < N < 102^3$ olduğundan, $0 \le c \le 101$ olan $c^3$ küplerinin imzası $c$'dir.
:::

::: solution exr:dsig-lamport-three
1. $1, 1, 0$ bitleri $x_{1,1}, x_{2,1}, x_{3,0}$ değerlerini açar, bu yüzden $\sigma = (380, 385, 130)$ olur.

2. $130 = 2^7 + 2^1$. 2039 modülünde kareler $4^{1} = 4$, $4^2 = 16$, $4^4 = 256$, $4^8 = 288$, $4^{16} = 1384$, $4^{32} = 835$, $4^{64} = 1926$, $4^{128} = 535$'tir. Örneğin $256^2 = 65\,536 = 32 \cdot 2039 + 288$ olur. O zaman $4^{130} = 4^{128} \cdot 4^2 = 535 \cdot 16 = 8560 = 4 \cdot 2039 + 404$ olur. Bu, $y_{3,0} = 404$'tür.
:::

::: solution exr:dsig-check-692
$692 = 2^9 + 2^7 + 2^5 + 2^4 + 2^2$, 2 tabanında $1010110100$. $i = 0, \ldots, 9$ için $4^{2^i} \bmod 2039$ kareleri şunlardır:
$$ 4, \ 16, \ 256, \ 288, \ 1384, \ 835, \ 1926, \ 535, \ 765, \ 32 . $$
Seçilen karelerin çarpımları önce $256$, sonra $256 \cdot 1384 \equiv 1557$, $1557 \cdot 835 \equiv 1252$, $1252 \cdot 535 \equiv 1028$ ve $1028 \cdot 32 = 32\,896 = 16 \cdot 2039 + 272$'dir. Demek ki $4^{692} \equiv 272$ olur.

Sağda $572^2 = 327\,184 \equiv 944$, $944^2 = 891\,136 \equiv 93$ ve $572^5 = 93 \cdot 572 = 53\,196 \equiv 182$ olur. O zaman $360 \cdot 182 = 65\,520 = 32 \cdot 2039 + 272$'dir. İki taraf da $272$'dir.
:::

::: solution exr:dsig-lamport-two
1. $i \notin D$ için iki imza da $x_{i, m_i}$ değerini içerir. $i \in D$ için birincisi $x_{i, m_i}$, ikincisi $x_{i, m'_i}$ değerini, yani $i$ sütununun iki değerini içerir. Demek ki $D$ dışında $m$ ile aynı olan her $m''$ için $x_{i, m''_i}$ değeri her $i$ için bilinir ve $(x_{1, m''_1}, \ldots, x_{\ell, m''_\ell})$, $m''$ için geçerli bir imzadır. Böyle $2^{|D|}$ mesaj vardır ve bunların $2^{|D|} - 2$ tanesi $m$ ve $m'$'nden farklıdır.

2. $|D| \ge 2$ ise $2^{|D|} - 2 \ge 2$'dir ve bu mesajların her biri, imzasıyla birlikte bir taklittir, çünkü mesaj bir sorgu değildi. $|D| = 1$ ise bu biçimdeki mesajlar yalnızca $m$ ve $m'$'dür. O zaman değer çiftleri üçüncü bir mesajı açmaz.

3. $0^\ell$ ve $1^\ell$ için imza isteyin. Bunlar $\ell$ yerin hepsinde farklıdır, bu yüzden saldırgan gizli anahtarın tamamını bilir. $\ell \ge 2$ olduğunda iki sorgudan hiçbiri olmayan $1 0^{\ell - 1}$ için imzayı döndürür.

4. İki mesaj üç yerin hepsinde farklıdır. $111$ için imza $(x_{1,1}, x_{2,1}, x_{3,1}) = (380, 385, 198)$'dir: birinci ve üçüncü değer $101$ için imzadan, ikinci değer $010$ için imzadan gelir.
:::

::: solution exr:dsig-winternitz
1. Her $w - 1 - a_i$ terimi $0$ ile $w - 1$ arasındadır, bu yüzden $0 \le C \le L_1 (w - 1)$ olur. $u = \log_2 (L_1 (w-1)) / \log_2 w$ alın; böylece $w^u = L_1 (w - 1)$ olur. O zaman $L_2 = \lfloor u \rfloor + 1 > u$'dur, bu yüzden $w^{L_2} > L_1 (w - 1) \ge C$ olur ve $C$'nin $w$ tabanında en çok $L_2$ basamağı vardır.

2. $a \ne a'$ olsun ve her $i \le L$ için $v(a')_i \ge v(a)_i$ olduğunu varsayalım. O zaman $i \le L_1$ için $a'_i \ge a_i$ olur ve $a' \ne a$ olduğundan en az bir $i$ için $a'_i > a_i$'dir. Buradan şu çıkar:
$$ C(a') = \sum_{i=1}^{L_1} (w - 1 - a'_i) < \sum_{i=1}^{L_1} (w - 1 - a_i) = C(a) . $$
Öte yandan sağlama basamakları $j = 1, \ldots, L_2$ için $c'_j \ge c_j$ koşulunu sağlar, bu yüzden $C(a') = \sum_j c'_j w^{L_2 - j} \ge \sum_j c_j w^{L_2 - j} = C(a)$ olur. Bu bir çelişkidir. Demek ki bir $i$ için $v(a')_i < v(a)_i$ olur.

3. $a = (0, 0, \ldots, 0)$ ve $a' = (1, 0, \ldots, 0)$ alın. O zaman $C'(a) = 0$ ve $C'(a') = 1$ olur. $v(a')$'nün her basamağı, $v(a)$'nın aynı yerdeki basamağından küçük değildir, bu yüzden $a$ için bir imza, ileri adımlarla $a'$ için bir imza verir.
:::

::: solution exr:dsig-textbook-rsa
1. $m = \sigma^e \bmod N$ olsun. O zaman $\sigma^e \equiv m$ olur, bu yüzden $\mathrm{Vrfy}$, $(m, \sigma)$'yı kabul eder. Saldırgan hiç sorgu yapmamıştır, bu yüzden $m$ yenidir ve saldırgan 1 olasılıkla kazanır.

2. $\sigma_1^e \equiv m_1$ ve $\sigma_2^e \equiv m_2$ ise $(\sigma_1 \sigma_2)^e = \sigma_1^e \sigma_2^e \equiv m_1 m_2$ olur, bu yüzden $\sigma_1 \sigma_2$, $m_1 m_2$ için geçerlidir. $m$ hedefi tersinir olsun. Tersinir bir $r \notin \{1, m\}$ alın; böyle bir eleman vardır, çünkü $(\mathbb{Z}/N)^\times$ grubunun $\varphi(N) \ge 3$ elemanı vardır. $m_1 = r$ ve $m_2 = m r^{-1}$ alın. O zaman $m_1 \ne m$ ve $r \ne 1$ olduğundan $m_2 \ne m$ olur. Saldırgan ikisi için de imza ister, imzaları çarpar ve 1 olasılıkla kazanır.

$m$ tersinir değilse $\gcd(m, N)$; $p$, $q$ ya da $N$'dir. $N$ ise $m = 0$'dır ve $\sigma = 0$ sorgusuz geçerlidir. Aksi hâlde saldırgan $p$ ve $q$'yu Öklid algoritmasıyla bulur, $\lambda_C(N)$ ve $d$'yi hesaplar ve $m$'yi kendisi imzalar.
:::

::: solution exr:dsig-linear-nonces
1. $\mathbb{Z}/q\mathbb{Z}$ içinde cevaplar $s_1 = k_1 + e_1 x$ ve $s_2 = a k_1 + b + e_2 x$'tir. O zaman $s_2 - a s_1 = b + (e_2 - a e_1) x$ olur ve $e_2 - a e_1 \ne 0$ ise $x = (s_2 - a s_1 - b)(e_2 - a e_1)^{-1}$'dir.

2. $s_2 - 2 s_1 - 1 = 243 - 1384 - 1 = -1142$ ve $e_2 - 2 e_1 = -1$'dir. Demek ki $x \equiv 1142 \equiv 123 \pmod{1019}$ olur. Nonce $k_2 = 2 \cdot 77 + 1 = 155$'tir ve gerçekten $s_2 = 155 + 9 \cdot 123 = 1262 \equiv 243$ olur. Bir program $4^{155} \bmod 2039 = 494$ verir.

3. $s_i k_i = h_i + r_i d$'den, $N$ mertebesi modülünde $k_i = s_i^{-1}(h_i + r_i d)$ elde ederiz. Bunu $k_2 = a k_1 + b$ içine koyun:
$$ d \left( r_2 s_2^{-1} - a r_1 s_1^{-1} \right) = a h_1 s_1^{-1} + b - h_2 s_2^{-1} . $$
Demek ki $\mathbb{Z}/N$ içinde $r_2 s_2^{-1} \ne a r_1 s_1^{-1}$ olduğunda $d = (a h_1 s_1^{-1} + b - h_2 s_2^{-1})(r_2 s_2^{-1} - a r_1 s_1^{-1})^{-1}$ olur.
:::

::: solution exr:dsig-aggregate
Önce, bütün $u, v, w$ için $\hat e(uv, w) = \hat e(u, w)\,\hat e(v, w)$'dir. $u = g^\alpha$, $v = g^\beta$ ve $w = g^\gamma$ yazın; $g$, $\mathbb{G}$'yi ürettiğinden bu mümkündür. Çift doğrusallık gereğince $\hat e(g^{\alpha + \beta}, g^\gamma) = \hat e(g, g)^{(\alpha + \beta)\gamma} = \hat e(g, g)^{\alpha\gamma}\,\hat e(g, g)^{\beta\gamma} = \hat e(u, w)\,\hat e(v, w)$ olur. $n$ üzerinde tümevarımla şu elde edilir:
$$ \hat e(\sigma_1 \cdots \sigma_n, g) = \prod_{i=1}^n \hat e(\sigma_i, g) = \prod_{i=1}^n \hat e(H(m_i), pk_i) , $$
burada son adım, geçerli her $\sigma_i$'nin doğrulamasıdır. Bu, @eq:dsig-aggregate eşitliğidir. $\sigma'$ de onu sağlıyorsa $\hat e(\sigma' \sigma^{-1}, g) = \hat e(\sigma', g)\,\hat e(\sigma, g)^{-1} = 1$ olur. $u \mapsto \hat e(u, g)$ dönüşümü birebirdir, bu yüzden $\sigma' \sigma^{-1} = 1$ ve $\sigma' = \sigma$ olur.

Grup değişmelidir, bu yüzden $(\sigma_1 u)(\sigma_2 u^{-1}) = \sigma_1 \sigma_2$ olur. Ama $\hat e(\sigma_1 u, g) = \hat e(H(m_1), pk_1)\,\hat e(u, g)$'dir ve $u \ne 1$ olduğu için $\hat e(u, g) \ne 1$'dir. Demek ki $\sigma_1 u$, $m_1$ için geçerli bir imza değildir; aynı biçimde $\sigma_2 u^{-1}$ de $m_2$ için geçerli değildir. Birleştirilmiş imza, parçaların çarpımının doğru olduğunu gösterir. Hangi parçaların verildiğini göstermez ve hiç kimse onu yeniden tek tek imzalara ayıramaz. İmzalayanlar hakkında ispatladığı şey, @exr:dsig-rogue-key alıştırmasının gösterdiği gibi, şemanın taklit edilemezliğine ve dürüst anahtarlara dayanır.
:::

::: solution exr:dsig-hash-collision
1. Saldırgan $\sigma = \mathrm{Sign}'_{sk'}(m) = \mathrm{Sign}_{sk}(H^s(m))$ ister ve $(m', \sigma)$ döndürür. O zaman $\Pi$'nin doğruluğu gereğince $\mathrm{Vrfy}'_{pk'}(m', \sigma) = \mathrm{Vrfy}_{pk}(H^s(m'), \sigma) = \mathrm{Vrfy}_{pk}(H^s(m), \sigma) = 1$ olur ve $m'$ bir sorgu değildi. Demek ki taklit edilemez olabilecek bir $\Pi$ şeması için $\Pi'$'ye karşı avantaj 1 olabilir ve bunu yalnızca çakışma açıklar.

2. $h$'nin 17 değeri vardır, bu yüzden güvercin yuvası ilkesi gereğince 18 mesajdan ikisi için $m \ne m'$ ve $h(m) = h(m')$ olur. O zaman $H(m) = H(m')$ ve her $x$ anahtarı için $H(m)^x = H(m')^x$ olur. $m$ için bir imza $m'$ için de bir imzadır. Çelişki yoktur: @thm:dsig-bls, mertebesi $\lambda$ ile büyüyen gruplardan söz eder. 17 mertebeli bir grupta bir algoritma, 17 üssün hepsini deneyerek $g^{ab}$'yi bulur, bu yüzden $\mathrm{Adv}_{\mathrm{CDH}} = 1$ olur ve sınır hiçbir şey söylemez.
:::

::: solution exr:dsig-message-nonce
1. $m$ mesajı ve $G$ fonksiyonu herkese açıktır, bu yüzden herkes önce $k = G(m)$'yi, sonra $x = (s - k) e^{-1} \bmod q$'yu hesaplar.

2. $5 \cdot 123 = 615$ olduğundan $x = (692 - 77) \cdot 5^{-1} = 615 \cdot 5^{-1} \equiv 123 \pmod{1019}$ olur.

3. Önerme nonce'u, düzgün dağılımlı gizli bir $k'$ anahtarıyla $F_{k'}$'den çeker. Burada gizli anahtar yoktur, bu yüzden bir saldırgan nonce'ları kendisi hesaplar ve $G$ sözde rastgele değildir: bir ayırt edici, kâhininin cevaplarını $G$ ile karşılaştırır.
:::

::: solution exr:dsig-stateless
1. $i < j$ için $i$ ve $j$ numaralı imzalar aynı yaprağı $1/N$ olasılıkla kullanır. $n(n-1)/2$ çift vardır, bu yüzden birleşim sınırı (@thm:union-bound) $p(n) \le n(n-1)/(2N)$ verir.

2. İlk $i$ imzanın yaprakları bir olasılıkla birbirinden farklıdır ve bu verildiğinde $i + 1$ numaralı yaprak $1 - i/N$ olasılıkla yenidir. Buradan şu çıkar:
$$ 1 - p(n) = \prod_{i=1}^{n-1} \left( 1 - \frac{i}{N} \right) \le \prod_{i=1}^{n-1} e^{-i/N} = \exp\!\left( -\frac{n(n-1)}{2N} \right) . $$

3. $N = 2^{20}$ için üst sınır $p(1024) \le 1024 \cdot 1023 / 2^{21} < 1/2$ verir. Alt sınır, $n(n-1) \ge 2 \ln 2 \cdot N \approx 1\,453\,635$ olur olmaz $p(n) \ge 1/2$ verir; bu ilk kez $n = 1207$ için sağlanır. Demek ki $p(n) \ge 1/2$ olan ilk $n$, 1025 ile 1207 arasındadır ve program 1206 bulur. İki sınır da $\sqrt{N} = 2^{h/2}$ mertebesindedir: durumsuz şema $2^h$ değil, yaklaşık $2^{h/2}$ imzaya dayanır.

4. Aynı yapraklı iki imza, tek seferlik tek bir anahtar altında iki mesajdır. Lamport anahtarları için, iki özet iki yerde farklı olur olmaz @exr:dsig-lamport-two bir taklit verir. Madde 1'deki sınır $2^{30}(2^{30} - 1)/2^{h+1}$'dir. $h = 89$ için $2^{60}/2^{90} = 2^{-30}$'dan küçüktür, $h = 88$ için $2^{-30}$'dan büyüktür. Demek ki $h$ en az 89 olmalıdır; bu, bir kerede kurulamayacak kadar büyük bir ağaçtır. Boneh ve Shoup böyle bir ağacı bir sözde rastgele fonksiyondan, iç düğümlerinde çok kez imzalayan anahtarlarla düzey düzey kurar ve aynı doğum günü terimini içeren bir sınır ispatlar [@bonehshoup2023, Kısım 14.6.3].
:::

::: solution exr:dsig-forking-one
$X = (\mathit{in}, \rho)$ ve $a(X) = \Pr[J = 1 \mid X]$ olsun; böylece $\mathbb{E}[a(X)] = \mathrm{acc}$ olur. $X$ verildiğinde iki çalıştırma bağımsız ve düzgün dağılımlı $h_1$ ve $h'_1$ değerlerini kullanır, bu yüzden $\Pr[J = J' = 1 \mid X] = a(X)^2$ olur. Ayrıca $h'_1$ düzgün dağılır ve birinci çalıştırmadan bağımsızdır, bu yüzden $\Pr[J = 1, \, h'_1 = h_1 \mid X] = a(X)/h$ olur. Buradan şu çıkar:
$$ \mathrm{frk} = \mathbb{E}\left[ a(X)^2 - \frac{a(X)}{h} \right] \ge \mathbb{E}[a(X)]^2 - \frac{\mathrm{acc}}{h} = \mathrm{acc}\left( \mathrm{acc} - \frac{1}{h} \right) , $$
burada eşitsizlik Jensen eşitsizliğidir (@thm:jensen). Birinci eşitlik şu nedenle doğrudur: $X$ verildiğinde $J = J' = 1$ olayı, $F_{\mathcal{A}}$'nın başarısı ile $J = 1, \, h'_1 = h_1$ olayının ayrık birleşimidir; ikinci olayda $J' = 1$ kendiliğinden sağlanır.

$S$ kümeli algoritmada her $X$ için $a(X) = \varepsilon$'dur, bu yüzden Jensen eşitsizliği bir eşitliktir. Doğrudan: $\mathrm{frk} = \Pr[h_1 \in S, \, h'_1 \in S \setminus \{h_1\}] = \varepsilon \cdot (\varepsilon h - 1)/h = \varepsilon(\varepsilon - 1/h)$.
:::

::: solution exr:dsig-listener
$\mathcal{B}$ algoritması $y$'yi alır. @eq:dsig-simulate ile $n$ konuşma kaydı üretir: $e_t \in \mathcal{C}$ ve $s_t \in \mathbb{Z}/q\mathbb{Z}$ çeker ve $R_t = g^{s_t} y^{-e_t}$ alır. Kısım 8.4, bu konuşma kayıtlarının dağılımının tam olarak dürüst kayıtların dağılımı olduğunu gösterdi. Bunları $\mathcal{A}$'ya verir ve $\mathcal{A}$ ardından bir $R$ taahhüdü gönderir.

Şimdi @exr:dsig-forking-one alıştırmasını ya da $Q = 1$ ile @lem:dsig-forking lemmasını uygulayın. Lemmanın $\mathcal{A}^*$ algoritmasının girdisi $\mathit{in} = y$'dir. $\rho$ rastgele seçimleri, $\mathcal{A}$'nın ve simülasyonun rastgele seçimleridir. Meydan okuma olarak tek bir $h_1 = e \in \mathcal{C}$ değeri alır; doğrulayıcı kabul ederse $J = 1$ ve $\mathit{out} = (R, e, s)$, aksi hâlde $J = 0$ döndürür. $\mathcal{A}$'nın görünümünün dağılımı gerçek oyundaki dağılımdır, bu yüzden $\mathrm{acc} = \varepsilon$ olur. Çatallanma algoritması $\mathcal{A}^*$'ı aynı rastgele seçimlerle iki kez çalıştırır. $R$ meydan okumadan önce geldiği için iki çalıştırma da aynı $R$'yi gönderir. En az $\varepsilon(\varepsilon - 1/h)$ olasılıkla iki çalıştırma da $e \ne e'$ meydan okumalarıyla geçer. Bunlar $h \le q$'dan küçük, birbirinden farklı tam sayılardır, bu yüzden $e - e' \not\equiv 0 \pmod q$ olur ve @eq:dsig-extract $x$'i verir. $\mathcal{B}$'nin süresi, $\mathcal{A}$'nın iki çalıştırmasının süresi artı konuşma kayıtları için $2n$ kuvvettir.

$\varepsilon$'un ihmal edilebilir olmadığını varsayalım. O zaman sonsuz sayıda $\lambda$ için $\varepsilon(\lambda) \ge \lambda^{-c}$ olan bir $c$ vardır. $1/h$ ihmal edilebilir olduğundan, yeterince büyük her $\lambda$ için $1/h \le \lambda^{-c}/2$ olur. $\varepsilon \ge \lambda^{-c}$ olan sonsuz sayıdaki büyük $\lambda$ için $\varepsilon(\varepsilon - 1/h) \ge \varepsilon \cdot \varepsilon/2 \ge \lambda^{-2c}/2$ elde ederiz. Demek ki $\mathcal{B}$, ayrık logaritmaları ihmal edilebilir olmayan bir olasılıkla bulur. Ayrık logaritmalar zorsa her verimli dinleyici ihmal edilebilir olasılıkla geçer.
:::

::: solution exr:dsig-rogue-key
1. $pk_E = 5P_0 - 3P_0 = 2P_0 = (48, 155)$. $35 \equiv 1 \pmod{17}$ olduğundan sahte birleştirilmiş imza $\sigma = t \, H(\texttt{buy}) = 35 P_0 = P_0 = (568, 136)$'dır. Doğrulama: $\hat e(\sigma, P_0) = z$ ve $\hat e(H(\texttt{buy}), pk_A + pk_E) = \hat e(7P_0, 5P_0) = z^{35} = z$. `signatures` paketinin testleri bu noktaları ve birleştirilmiş imzanın doğrulamasını kontrol eder.

2. $\pi_E$ ispatı geçerlidir, bu yüzden şu sağlanır:
$$ \hat e(\pi_E, g) = \hat e(H'(pk_E), g^t pk_A^{-1}) = \hat e(H'(pk_E)^t, g) \, \hat e(H'(pk_E), pk_A)^{-1} . $$
$\sigma' = H'(pk_E)^t \, \pi_E^{-1}$ alın. O zaman $\hat e(\sigma', g) = \hat e(H'(pk_E), pk_A)$ olur, bu yüzden $\sigma'$, $A$'nın, $H'$ özetiyle, $pk_E$ mesajı için BLS imzasıdır ve $E$ onu $t$ ve $\pi_E$'den hesaplar. $H'$ özetiyle $A$ imzalayanı, sahiplik ispatında, yalnızca kendi $pk_A$ anahtarını imzalar. Demek ki $pk_E \ne pk_A$ ise $(pk_E, \sigma')$, $H'$ özetli BLS'ye karşı bir taklittir ve $A$'nın $H$ altındaki imzaları yardım etmez. @thm:dsig-bls ispatında $\mathcal{B}$, $H$'ye yapılan her sorguyu, bilinen bir $r$ için $g^r$ ile cevaplayabilir ve $(g^a)^r$ olarak imzalayabilir. Demek ki o teorem gereğince, hesaplamalı Diffie-Hellman problemi zor olduğunda $E$ küçük olasılıkla başarılı olur. $pk_E = pk_A$ ise $g^t = pk_A^2$'dir, bu yüzden $E$, $A$'nın $t/2 \bmod q$ gizli anahtarını bilir: bir ayrık logaritma bulmuştur.

3. $H' = H$ ise $H(pk)^x$ sahiplik ispatı, $pk$ mesajının imzasıdır. $A$'nın başkalarının seçtiği mesajları imzaladığını varsayalım. O zaman $E$, $A$'dan $pk_E$ kelimesini imzalamasını ister ve $H(pk_E)^a$ alır. $\pi_E = H(pk_E)^t \, (H(pk_E)^a)^{-1}$ alır ve madde 2'deki hesap, $\pi_E$'nin $pk_E = g^t pk_A^{-1}$ için geçerli bir ispat olduğunu gösterir. Hileli anahtar kabul edilir ve kısımdaki saldırı yeniden işler. Bu, @pit:hmsg-domains içindeki kuraldır: anahtarın iki kullanımı, ayrı tanım kümeleri üzerinde özetler gerektirir.
:::

::: solution exr:dsig-fdh-coron
1. Her sorgu için $r_i$ düzgün dağılımlı bir tersinir elemandır ve @lem:rsac-carmichael gereğince $x \mapsto x^e$ tersinir elemanların bir permütasyonudur, bu yüzden $r_i^e$ düzgün dağılımlı bir tersinir elemandır. Tersinir $y$ elemanı ile düzgün dağılımlı bir tersinir elemanın çarpımı da düzgün dağılımlı bir tersinir elemandır. Demek ki $c_i$'nin iki değeri için de özet değeri, $c_i$'den ve diğer değerlerden bağımsız, düzgün dağılımlı bir tersinir elemandır. Bir $r_i$ imzalama cevabı, özet değerinin yegâne $e$'inci köküdür, bu yüzden özet değerinin bir fonksiyonudur. Dolayısıyla $\mathcal{A}'$'nün $\mathcal{B}$ durana kadarki görünümünün dağılımı, @thm:dsig-fdh ispatındaki $G_1$ oyununun dağılımıdır ve $c_i$ bitlerine bağlı değildir.

2. $m_i$ için bir imzalama sorgusunda $\mathcal{B}$, $c_i = 1$ ise $r_i$ cevabını verir, $c_i = 0$ ise durur. $\mathcal{A}'$, $c_I = 0$ olan bir $(m_I, \sigma^*)$ taklidi döndürürse $(\sigma^*)^e \equiv y \, r_I^e$ olur, bu yüzden $(\sigma^* r_I^{-1})^e \equiv y$'dir ve $\mathcal{B}$, $\sigma^* r_I^{-1} \bmod N$ döndürür. $c_I = 1$ ise başarısız olur.

3. $G_1$'i $d$'yi bilen bir imzalayanla oynayın ve $c_i$ bitlerini ayrıca çekin; madde 1 gereğince görünümden bağımsızdırlar. $W$, $\mathcal{A}'$'nün kazanması olayı, $E$ ise imzalanan her mesaj için $c_i = 1$ ve taklit edilen mesaj için $c_I = 0$ olması olayı olsun. $W \cap E$ üzerinde $\mathcal{B}$ algoritması hiç durmaz, $\mathcal{A}'$ aynı değerleri görür ve $\mathcal{B}$ başarılı olur. Görünüm, imzalanan mesajların en çok $q_S$ elemanlı kümesini belirler ve $W$ üzerinde bu küme $m_I$'yı içermez. Demek ki $W$ üzerinde $\Pr[E \mid \text{görünüm}] \ge \rho^{q_S}(1 - \rho)$ ve $\Pr[\mathcal{B} \text{ başarılı olur}] \ge \Pr[W \cap E] \ge \rho^{q_S}(1 - \rho) \Pr_{G_1}[W]$ olur.

4. $\rho = q_S/(q_S + 1)$ ile şu elde edilir:
$$ \rho^{q_S}(1 - \rho) = \frac{1}{q_S + 1} \left( 1 + \frac{1}{q_S} \right)^{-q_S} \ge \frac{1}{\mathrm{e}\,(q_S + 1)} , $$
çünkü $\ln(1 + t) \le t$ eşitsizliği $(1 + 1/q_S)^{q_S} \le \mathrm{e}$ verir. $q_S = 0$ için $\rho = 0$ alın; değer $1$'dir. @thm:dsig-fdh ispatındaki $\Pr_{G_1}[W]$ sınırıyla şu elde edilir:
$$ \mathrm{Adv}_{\mathrm{RSA}}(\mathcal{B}) \ge \frac{1}{\mathrm{e}\,(q_S + 1)} \left( \mathrm{Adv}_{\mathrm{FDH}}(\mathcal{A}) - \frac{Q\,(p + q - 1)}{N} \right) , $$
bu da iddiadır. $\mathrm{e} < 3$ olduğundan kayıp $3(q_S + 1)$'den küçüktür. $q_S = 2^{30}$ için, saldırgan $2^{60}$ özet sorgusu yaptığında kayıp $2^{60}$'tan büyük bir değerden $2^{32}$'den küçük bir değere iner.
:::

::: solution exr:dsig-forking-general
1. $j$'yi sabit tutun; $X = (\mathit{in}, \rho, h_1, \ldots, h_{j-1})$ ve $T = (h_{j+1}, \ldots, h_Q)$ olsun. $(X, T)$ verildiğinde $J = j$ olayı yalnızca $h_j$'ye bağlıdır. $b(X, T)$, bunun $h_j$ üzerinden olasılığı olsun. $(X, T)$ verildiğinde iki çalıştırma bağımsız ve düzgün dağılımlı $h_j$ ve $h'_j$ değerlerini kullanır, bu yüzden $\Pr[J = J' = j \mid X, T] = b(X, T)^2$ olur. Önceki gibi, $J = j$ ve $h'_j = h_j$ olmasının ortak olasılığı $b(X, T)/h$'dir. Jensen eşitsizliği gereğince, $a_j = \Pr[J = j]$ olmak üzere, $\mathbb{E}[b(X, T)^2] \ge \mathbb{E}[b(X, T)]^2 = a_j^2$ olur. @lem:dsig-forking ispatının geri kalanı değişmez.

2. Ancak ve ancak hiçbir $h_j$, $S$ içinde değilse $J = 0$ olur; bunun olasılığı $(1 - p)^Q$'dur. Birinci çalıştırmada $J = j$ olduğunu varsayalım: o zaman $h_1, \ldots, h_{j-1} \notin S$ ve $h_j \in S$'dir. İkinci çalıştırma $h_1, \ldots, h_{j-1}$ değerlerini korur, bu yüzden ancak ve ancak $h'_j \in S$ ise $J' = j$ olur. Çatallanma, $h'_j \in S \setminus \{h_j\}$ olduğunda, yani birinci çalıştırmadan bağımsız olarak $(p h - 1)/h = p - 1/h$ olasılıkla başarılı olur. Demek ki $\mathrm{frk} = \mathrm{acc}\,(p - 1/h)$ olur.

3. $[0, 1]$ üzerinde $f(t) = 1 - Qt + \binom{Q}{2} t^2 - (1 - t)^Q$ olsun. O zaman $f(0) = f'(0) = 0$ ve $f''(t) = Q(Q-1)\big(1 - (1-t)^{Q-2}\big) \ge 0$ olur, bu yüzden $f \ge 0$'dır. Dolayısıyla $\mathrm{acc} = 1 - (1-p)^Q \ge Qp - \binom{Q}{2} p^2 = Qp\,(1 - (Q-1)p/2)$ olur. $Qp \le 1/5$ ise $(Q - 1)p/2 \le 1/10$ ve $\mathrm{acc} \ge 0.9\,Qp$ olur, bu yüzden $p \le \mathrm{acc}/(0.9\,Q)$'dur. Madde 2 ile şu elde edilir:
$$ \mathrm{frk} \le \mathrm{acc} \cdot p \le \frac{\mathrm{acc}^2}{0.9\,Q} . $$
$\mathrm{frk} \ge c \cdot \mathrm{acc}^2/Q - \mathrm{acc}/h$ biçimindeki bir lemma bu $\mathcal{A}$ için her $h$ değerinde sağlanmalıdır, bu yüzden $c \le 1/0.9$ olur.
:::

::: solution exr:dsig-compute
Paketin testlerinden alınan aşağıdaki örnek `x = 123` ve `k = 678  d = 345` yazdırır; `go test` bu çıktıyı kontrol eder.

```go file=examples/C9/signatures/example_test.go region=compute
// The compute exercise: the key from two runs with one commitment, and the
// nonce and the key of an ECDSA signer who used one nonce two times.
func Example_compute() {
    x := signatures.Running.Extract(big.NewInt(5), big.NewInt(692), big.NewInt(9), big.NewInt(165))
    fmt.Println("x =", x)

    // (h1 - h2)/(s1 - s2) mod 1021 is Extract with the roles of the hashes
    // and the answers exchanged.
    n := big.NewInt(1021)
    mod := signatures.Group{P: n, Q: n, G: big.NewInt(1)}
    k := mod.Extract(big.NewInt(32), big.NewInt(100), big.NewInt(505), big.NewInt(200))
    d := new(big.Int).Mul(big.NewInt(32), k)
    d.Sub(d, big.NewInt(100))
    d.Mul(d, new(big.Int).ModInverse(big.NewInt(252), n))
    d.Mod(d, n)
    fmt.Println("k =", k, " d =", d)
    // Output:
    // x = 123
    // k = 678  d = 345
}
```

`Extract(e1, s1, e2, s2)`, $(s_1 - s_2)(e_1 - e_2)^{-1} \bmod Q$ döndürür. Meydan okumaların yerine cevaplarla çağrıldığında $(h_1 - h_2)(s_1 - s_2)^{-1} \bmod 1021$ döndürür. Bu $k$'dir, çünkü iki imza da $k$'yi ve aynı $r$'yi kullandığında $s_1 k - s_2 k = h_1 - h_2$ olur. O zaman $d = (s_1 k - h_1) r^{-1}$ olur.
:::

::: solution exr:dsig-lean
```lean
example (p : ℕ) [Fact p.Prime] (k x e e' s s' : ZMod p)
    (hs : s = k + e * x) (hs' : s' = k + e' * x) (he : e ≠ e') :
    x = (s - s') / (e - e') := by
  have h : e - e' ≠ 0 := sub_ne_zero.mpr he
  rw [hs, hs']
  field_simp
  ring
```
`h` hipotezi, `field_simp` taktiğinin paydayı çarparak yok etmesi için gereken şeydir. `rw` sonrasında hedef $x = (k + ex - (k + e'x))/(e - e')$ olur; `field_simp` onu bölmesiz bir denkleme dönüştürür ve `ring` bu denklemi kapatır. `Fact p.Prime` örneği `ZMod p`'yi bir cisim yapar.
:::
