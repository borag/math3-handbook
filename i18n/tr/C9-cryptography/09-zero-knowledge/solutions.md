---
title: Çözümler
source: content/C9-cryptography/09-zero-knowledge/solutions.md
source_hash: "4694651f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:zkpf-opening
1. $H$ kopyası iki çizgeye de izomorftur, bu yüzden dürüst ispatlayıcı adım 2 gereğince 0 cevabını verir. O zaman $\mathcal{V}$ ancak ve ancak $b = 0$ ise, yani yarı yarıya kabul eder. @prop:zkpf-non-isomorphism gereğince hiçbir başka kural daha iyisini yapmaz.
2. $k$ turdan sonra hata $2^{-k}$'dir. $2^{-19} \approx 1.9 \cdot 10^{-6}$ ve $2^{-20} \approx 9.5 \cdot 10^{-7}$ olduğundan 20 tur gerekir.
3. Sağlamlık. Hileci bir ispatlayıcı aldığı biti geri gönderir ve $\mathcal{V}$, izomorf olsun olmasın, her çizge çiftini kabul eder.
:::

::: answer chk:zkpf-simulator
1. $c'$'yü düzgün dağılımla tahmin eder ve $c' = 0$ olduğunda denemeyi tutar. Demek ki bir deneme $1/2$ olasılıkla tutulur ve bir tur ortalama 2 deneme gerektirir.
2. Simülatör, $\mathcal{V}^*$'ı yeniden başlatabildiği için $H$'yi $c$'yi öğrendikten sonra seçer. Gerçek bir ispatlayıcı önce $H$'yi göndermelidir ve meydan okuma o zaman onun için yenidir.
3. Bir tur $2^{-40}$ olasılıkla 40 denemeden sonra başarısız olur. Birleşim sınırı gereğince 100 tur, gerçek görünümden en çok $100 \cdot 2^{-40} \approx 9.1 \cdot 10^{-11}$ olasılıkla farklıdır ve bu, toplam varyasyon uzaklığını sınırlar.
:::

::: answer chk:zkpf-commitments
1. $m' = 5$ mesajın kendisi olduğundan onu $r' = 77$ açar. $h$ elemanının mertebesi $q$'dur, bu yüzden $h^{r'} = C g^{-5}$, $r'$'yü $q$ modülünde belirler ve başka hiçbir $r'$ işe yaramaz.
2. Gizleyicilik bozulur. Kutu $g^m h^r = g^m$'dir ve $r$'ye bağlı değildir. Bir saldırgan $g^{m_0}$'ı hesaplar, kutuyla karşılaştırır ve $b$'yi 1 olasılıkla bulur.
3. İki bite de açılış $\rho = G(s) \oplus G(s')$ verir. Böyle en çok $2^{2n}$ kelime vardır. $\rho$'nun $2^{3n}$ değeri arasında bunların olasılığı en çok $2^{-n}$'dir. $2n$ bitle sınır $2^{2n}/2^{2n} = 1$ olurdu ve bu hiçbir şey söylemez.
:::

::: answer chk:zkpf-coloring
1. Sabit bir $\tau$ ile açılan her kenar $\tau(\chi(u))$ ve $\tau(\chi(v))$ renklerini gösterir. Yeterince turdan sonra doğrulayıcı her köşeyi görmüştür ve $\tau \circ \chi$'nin kendisi 3 renkle bir boyamadır. Demek ki bir tanık öğrenir. Yeni bir $\tau$, açılan her ikiliyi birbirinden farklı iki rengin düzgün dağılımlı bir ikilisi yapar.
2. Bir turun kötü bir kenarı yakalayamama olasılığı en çok $2/3$'tür. $(2/3)^{17} \approx 1.01 \cdot 10^{-3} > 2^{-10} \approx 9.77 \cdot 10^{-4}$ ve $(2/3)^{18} \approx 6.8 \cdot 10^{-4}$ olduğundan 18 tur gerekir.
3. Hileci, boyama olmayan bir dönüşüm için taahhütte bulunur. Doğrulayıcı renkleri eşit olan bir kenar sorduğunda iki kutudan birini başka bir renge açar. Sağlamlık ispatı kutulardan bir $\chi'$ boyaması okur ve bunun için her kutunun tek bir açılışı olması gerekir.
:::

::: answer chk:zkpf-sigma
1. $a = 4^{10} \cdot 572^{-2} \bmod 2039 = 74$. Gerçekten $4^{10} \bmod 2039 = 530 = 74 \cdot 572^2 \bmod 2039$ olur. Nonce $k = \log_4 74 = 783$'tür, çünkü $783 + 2 \cdot 123 = 1029 \equiv 10 \pmod{1019}$.
2. @eq:zkpf-rewind gereğince en az $\varepsilon(\varepsilon - 1/N) = \frac12 \cdot \frac38 = \frac{3}{16}$.
3. İki simülatörü de kendi seçtiği $e_0$ ve $e_1$ meydan okumalarıyla çalıştırır. İki konuşma kaydı da kabul edilir ve hiçbir zaman bir tanığa ihtiyaç duymaz.
:::

::: answer chk:zkpf-fiat-shamir
1. @thm:zkpf-fiat-shamir gereğince en çok $(2^{60} + 1)/2^{128}$, yani yaklaşık $2^{-68}$.
2. O zaman yanlış önerme özetten önce sabitlenir. Özel sağlamlık gereğince her $(a_1, a_2)$ ikilisinin en çok bir meydan okuma için cevabı vardır. @thm:zkpf-fiat-shamir ispatındaki gibi, her $H(a_1, a_2)$ sorgusu onu $1/1019$ olasılıkla tutturur. Saldırı yalnızca $A$ ve $B$, $e$'den sonra geldiği için işler.
3. Evet. Özetin girdisi yalnızca $h$'yi, kutuyu ve ilk mesajları içerir, bu yüzden kopya geçerli bir oydur. Seçmenin adı özetin girdisinin bir parçasıysa kopyalanan ispat ikinci seçmen için başarısız olur. Kopyalanan kutu için yeni bir ispat, ikinci seçmenin bilmediği $r$'yi gerektirir.
:::

::: answer chk:zkpf-short
1. @lem:zkpf-schwartz-zippel gereğince en çok $10/101$.
2. $x$ bilindiğinde ispatlayıcı herhangi $\mathbf{a}', \mathbf{b}'$ seçer ve $P' = \mathbf{g}'^{\mathbf{a}'} \mathbf{h}'^{\mathbf{b}'} u^{\langle \mathbf{a}', \mathbf{b}' \rangle}$ hesaplar. Herhangi bir $R$ seçer ve $L^{x^2} P R^{x^{-2}} = P'$ denklemini $L$ için çözer. Sonra, $P$ ne olursa olsun, geri kalanı dürüst olarak geçer. $L$ ve $R$ önce geldiğinde @thm:zkpf-inner-product ispatı uygulanır.
3. $2 \log_2 1024 = 20$ grup elemanı ve 2 sayı; buna karşılık $2 \cdot 1024 = 2048$ sayı.
:::

::: answer chk:zkpf-kzg
1. $y = f(1) = 6$ ve $f - 6 = X^2 + 3X - 4 = (X - 1)(X + 4)$ olur, bu yüzden $q = X + 4$ ve $\pi = q(6)P = 10P$'dir. Sol üs $5 - 6 \equiv 16$, sağ üs $10 \cdot (6 - 1) = 50 \equiv 16 \pmod{17}$'dir.
2. İspatlayıcı $\pi' = \frac{f(s) - 0}{s - 4} P = 5 \cdot 2^{-1} P = 5 \cdot 9 P = 11P$ gönderir. O zaman sol üs $5 - 0 = 5$, sağ üs $11 \cdot 2 = 22 \equiv 5 \pmod{17}$'dir.
3. Taahhüt için bir, $y$ değeriyle birlikte ispat için bir grup elemanı; buna karşılık 1001 katsayı.
:::

## Alıştırmalar

::: solution exr:zkpf-hand-run
$G_0$'ın kenarları $01, 12, 23$'tür, bu yüzden $G_1$'in kenarları $\{2, 0\}, \{0, 3\}, \{3, 1\}$'dir. $H = \pi(G_0)$ kopyasının kenarları $\{3, 1\}, \{1, 0\}, \{0, 2\}$'dir. $c = 0$ için ispatlayıcı $\pi$'yi gönderir ve kuruluş gereği $\pi(G_0) = H$'dir. $c = 1$ için $\psi = \pi \circ \sigma^{-1}$ gönderir. Burada $\sigma^{-1}$, $0, 1, 2, 3$'ü $1, 3, 0, 2$'ye gönderir, bu yüzden $\psi = (\pi(1), \pi(3), \pi(0), \pi(2)) = (1, 2, 3, 0)$'dır. O zaman $\psi$, $G_1$'in kenarlarını $\{3, 1\}, \{1, 0\}, \{0, 2\}$'ye gönderir; bunlar $H$'nin kenarlarıdır.
:::

::: solution exr:zkpf-pedersen-open
2039 modülünde $\mathrm{Com}(3; 10) = 4^3 \cdot 9^{10} = 107$, $\mathrm{Com}(4; 20) = 843$ ve $\mathrm{Com}(7; 30) = 485$. Ayrıca $107 \cdot 843 \equiv 485$. Genel olarak $g^m h^r \cdot g^{m'} h^{r'} = g^{m + m'} h^{r + r'}$ olur, bu yüzden iki kutunun çarpımı, rastgele sayıların toplamıyla, mesajların toplamının bir kutusudur.
:::

::: solution exr:zkpf-rounds
$(14/15)^k < 2^{-20}$, yani $k > 20 / \log_2(15/14) \approx 200.9$ gerekir. Demek ki 201 tur gerekir. $2^{-40}$ için sınır yaklaşık 401.9'dur ve 402 tur gerekir; bu, yuvarlama dışında tur sayısının iki katıdır.
:::

::: solution exr:zkpf-leak
1. Dürüst ispatlayıcı, $H$'nin $G_{b'}$'ye izomorf olduğu $b'$ cevabını verir. Demek ki $\mathcal{V}^*$, $H$'nin iki çizgeden hangisine izomorf olduğunu öğrenir.
2. Gerçek görünüm bu cevabı içerir ve cevap 1 olasılıkla doğrudur. $\mathcal{S}$, gerçek görünüme toplam varyasyon uzaklığı en çok $\nu(\lvert x \rvert)$ olan simülatör olsun. Algoritma $\mathcal{S}(x, H)$'yi çalıştırır ve simüle edilen görünümdeki cevabı döndürür. Cevabı en çok $\nu(\lvert x \rvert)$ olasılıkla yanlıştır, çünkü “cevap yanlıştır” olayının olasılığı gerçek görünüm için 0'dır. $\mathcal{S}$ gibi, beklenen polinom zamanda çalışır.
:::

::: solution exr:zkpf-parallel
$G_0$ ve $G_1$ izomorf olmasın ve bir ispatlayıcının gönderdiği $H_1, \dots, H_k$ kopyalarını sabit tutun. Her $H_i$, $G_0$ ve $G_1$'den en çok birine izomorftur. Demek ki her $i$ için en çok bir $c_i$ değerinin doğru bir cevabı vardır ve en çok bir $c \in \{0, 1\}^k$'nin bütün kopyalarda doğru cevapları vardır. Meydan okuma düzgün dağılır ve kopyalardan bağımsızdır, bu yüzden ispatlayıcı en çok $2^{-k}$ olasılıkla geçer.
:::

::: solution exr:zkpf-not-both
$pk$'yi sabit tutun. Gizleyicilik mükemmel, $c = \mathrm{Com}_{pk}(m; r)$ ve $m'$ herhangi bir mesaj olsun. Düzgün dağılımlı bir $r'$ için $\mathrm{Com}_{pk}(m'; r')$'nün dağılımı $\mathrm{Com}_{pk}(m; r)$'nin dağılımına eşittir ve ikincisinde $c$'nin olasılığı pozitiftir. Demek ki bir $r'$ için $c = \mathrm{Com}_{pk}(m'; r')$ olur. Saldırgan $m \ne m'$ ve $r$ seçer ve $R_{pk}$ içinde $r'$'yü arar. $(m, r, m', r')$ döndürür ve 1 olasılıkla kazanır.

Bağlayıcılık mükemmel olsun. Saldırgan $m_0 \ne m_1$ mesajlarını belirtir ve $c$'yi alır. Bütün $(m, r)$ ikilileri arasında $c$'nin bir açılışını arar. Tek bir $m$ mesajının açılışı vardır ve bu $m_b$'dir. Demek ki 1 olasılıkla doğru $b$'yi döndürür ve avantajı, mümkün olan en büyük değer olan $1/2$'dir.
:::

::: solution exr:zkpf-elgamal-commitment
1. $g$'nin mertebesi $q$ olduğundan bir $(A, B)$ kutusu $A = g^r$ ile $r$'yi, ardından $g^m = B h^{-r}$ ile $q$ modülünde $m$'yi verir. Demek ki her kutunun yalnızca tek bir mesaja açılışları vardır.
2. $\mathcal{D}$ ayırt edicisi $(X, Y, Z)$'yi alır. $\mathcal{A}$'ya $h = X$ verir, $m_0, m_1$'i alır, $b$'yi çeker ve $(Y, g^{m_b} Z)$ kutusunu gönderir. $\mathcal{A}$, $b$'yi döndürürse 1 döndürür. $X = g^u$, $Y = g^v$ için $Z = g^{uv}$ ise bu, $r = v$ olan gizleyicilik oyunudur. Demek ki $\Pr[\mathcal{D} = 1] = \Pr[b' = b]$ olur. $Z$ düzgün dağılıyorsa $g^{m_b} Z$ de düzgün dağılır ve $b$'den bağımsızdır, bu yüzden $\Pr[\mathcal{D} = 1] = 1/2$ olur. $\mathcal{D}$'nin avantajı $\lvert \Pr[b' = b] - \frac12 \rvert = \delta$'dır.
:::

::: solution exr:zkpf-dleq
Tamlık: $g^z = g^{k + ew} = a_1 A^e$ ve $h^z = h^{k + ew} = a_2 B^e$.

Özel sağlamlık: $e \ne e'$ olan $(a, e, z)$ ve $(a, e', z')$ için kontrolleri taraf tarafa bölün: $g^{z - z'} = A^{e - e'}$ ve $h^{z - z'} = B^{e - e'}$. $w = (z - z')(e - e')^{-1} \bmod q$ alın. O zaman $A = g^w$ ve $B = h^w$ olur.

Simülatör: $e$ verildiğinde düzgün dağılımlı bir $z$ çekin ve $a_1 = g^z A^{-e}$ ve $a_2 = h^z B^{-e}$ alın. Meydan okuması $e$ olan dürüst bir çalıştırmada, $k$ düzgün dağıldığı için $z = k + ew$ de düzgün dağılır ve kontroller gereğince $a$, $(e, z)$'nin aynı fonksiyonudur. Demek ki iki dağılım eşittir. $a_1$ ve $a_2$'nin bu seçimi iki kontrolü de sağlar, bu yüzden üçlü her $(h, A, B)$ için, iki logaritma farklı olduğunda da kabul edilir.
:::

::: solution exr:zkpf-or
Tamlık: simüle edilen taraf, @def:zkpf-sigma içindeki üçüncü özellik gereğince, önermesi yanlış olduğunda da kabul edilir. Dürüst taraf $e_b$ meydan okuması için kabul edilir ve kuruluş gereği $e_0 + e_1 = e$'dir.

Özel sağlamlık: $(a_0, a_1)$'in, $e \ne e'$ meydan okumaları için, parçaları $e_0, e_1$ ve $e_0', e_1'$ olan, kabul edilen iki cevabı olsun. $e_0 + e_1 \ne e_0' + e_1'$ olduğundan bir $i$ tarafında $e_i \ne e_i'$ olur. O tarafta ilk mesajı aynı olan, kabul edilen iki konuşma kaydı vardır ve $i$ tarafının çıkarıcısı $x_i$ için bir tanık verir.

Simülatör: $e$ verildiğinde düzgün dağılımlı bir $e_0$ çekin, $e_1 = e - e_0$ alın ve iki tarafın simülatörlerini $e_0$ ve $e_1$ üzerinde çalıştırın. Her taraftaki üçüncü özellik gereğince iki parça da her $(x_0, x_1)$ için kabul edilir ve $e_0 + e_1 = e$'dir. Demek ki çıktı her zaman kabul edilir.

İki $b$ için aynı dağılım: $e$'yi sabit tutun. $b$ tarafıyla yapılan dürüst bir çalıştırmada $e_{1-b}$ meydan okuması düzgün dağılır, bu yüzden $e_b = e - e_{1-b}$ de düzgün dağılır. $1 - b$ tarafı, simülatörünün $e_{1-b}$ üzerindeki çıktısıdır. $b$ tarafı, meydan okuması $e_b$ olan dürüst bir çalıştırmadır ve dağılımı, $b$ tarafının simülatörünün $e_b$ üzerindeki dağılımıdır. Demek ki konuşma kaydının dağılımı yukarıdaki simülatörün dağılımıdır ve bu dağılım $b$'ye bağlı değildir.
:::

::: solution exr:zkpf-schwartz-zippel
$m = 1$ için, derecesi en çok $d$ olan, sıfırdan farklı bir polinomun en çok $d$ kökü vardır (@prop:idom-roots), bu yüzden düzgün dağılımlı bir $r \in S$ en çok $d / \lvert S \rvert$ olasılıkla bir köktür. $m > 1$ olsun ve $f_i$'ler ilk $m - 1$ değişkenin polinomları ve $f_k \ne 0$ olmak üzere $f = \sum_{i=0}^{k} f_i X_m^i$ yazın. O zaman $f_k$'nin derecesi en çok $d - k$'dir. $r = (r', r_m)$ düzgün dağılsın. Tümevarım gereğince en çok $(d - k)/\lvert S \rvert$ olasılıkla $f_k(r') = 0$ olur. $f_k(r') \ne 0$ ise $f(r', X_m)$, tek değişkenli, sıfırdan farklı ve derecesi $k$ olan bir polinomdur ve $r_m$, $r'$'den bağımsızdır. Demek ki bu durumda en çok $k / \lvert S \rvert$ olasılıkla $f(r) = 0$ olur. İkisi birlikte $\Pr[f(r) = 0] \le (d - k)/\lvert S \rvert + k/\lvert S \rvert = d/\lvert S \rvert$ verir.
:::

::: solution exr:zkpf-compute
Her deneme $c'$'yü düzgün dağılımla ve $H$'den bağımsız olarak tahmin eder, bu yüzden $\mathcal{V}^*$ ne sorarsa sorsun $1/2$ olasılıkla tutulur. Bir turdaki deneme sayısının dağılımı, ortalaması 2 ve varyansı 2 olan geometrik dağılımdır. Demek ki 10 000 tur yaklaşık 20 000 deneme gerektirir; sapma yaklaşık $\sqrt{20\,000} \approx 141$'dir. Yolun 12 kopyası vardır ve tutulan $H$ bunlar arasında düzgün dağılır. Her kopya yaklaşık $10\,000/12 \approx 833$ kez gelir; sapma yaklaşık $\sqrt{10\,000 \cdot \frac{1}{12} \cdot \frac{11}{12}} \approx 28$'dir. 12 kopyanın altısı $01$ kenarını içerir, bu yüzden doğrulayıcı turların yaklaşık yarısında $c = 1$ sorar.
:::

::: solution exr:zkpf-squares
1. Burada $x = 100 \bmod 77 = 23$ ve $a = 16$'dır. Cevap $z = 4 \cdot 10 = 40$'tır. Kontrol: $40^2 = 1600 \equiv 60$ ve $16 \cdot 23 = 368 \equiv 60 \pmod{77}$.
2. Doğrulayıcı, tersinir olmayan bir $a$ ilk mesajını reddeder. $(a, 0, z_0)$ ve $(a, 1, z_1)$'den $z_0^2 = a$ ve $z_1^2 = a x$ elde ederiz. O zaman $z_0$ tersinirdir ve $(z_1 z_0^{-1})^2 = x$ olur. Simülatör $c'$'yü tahmin eder, düzgün dağılımlı, tersinir bir $z$ çeker ve $a = z^2 x^{-c'}$ alır. $\mathcal{V}^*$'ı $a$ üzerinde çalıştırır ve cevap $c'$ ise denemeyi tutar. Kare alma, tersinir elemanları kareler üzerine dörde bir gönderir, bu yüzden $z^2$ düzgün dağılımlı bir karedir. $x^{-c'}$ karesiyle çarpma kareleri kendi aralarında permüte eder, bu yüzden $c'$ ne olursa olsun $a$ düzgün dağılımlı bir karedir. Demek ki bir deneme $1/2$ olasılıkla tutulur. $a$ ve $c$ verildiğinde, $k$ sayısı $a$'nın kökleri arasında düzgün dağıldığı için dürüst $z = k w^c$, $a x^c$'nin dört karekökü arasında düzgün dağılır. Simüle edilen $z$'nin dağılımı da aynıdır.
3. $x$ tersinir değilse doğrulayıcı reddeder. $x$ tersinirse ve kare değilse madde 2 gereğince her $a$'nın en çok bir $c$ için cevabı vardır. Demek ki, Kısım 9.1'deki gibi, bir tur en çok $1/2$, $k$ tur ise en çok $2^{-k}$ olasılıkla geçilir. Sıfır bilgi, @thm:zkpf-graph-isomorphism ispatındaki gibi, tur tur çıkar.
:::

::: solution exr:zkpf-weak-fs
1. $A = (g^z a_1^{-1})^{e^{-1}} = g^{(z - k_1)/e}$ ve $B = (h^z a_2^{-1})^{e^{-1}} = h^{(z - k_2)/e}$ alın. O zaman $a_1 A^e = g^{k_1} g^{z - k_1} = g^z$ ve aynı biçimde $a_2 B^e = h^z$ olur. Demek ki kontrol başarılı olur. $k_1 \ne k_2$ olduğundan $(z - k_1)/e$ ve $(z - k_2)/e$ logaritmaları $q$ modülünde farklıdır. $h \ne 1$ ile $\log_g A = \log_h B$ önermesi yanlıştır.
2. İspat, sabit bir yanlış $x$ ve sabit bir $a$ için tek bir $H(x, a)$ değerinin düzgün dağıldığını ve tek bir iyi meydan okumayı tutturmak zorunda olduğunu kullanır. $e = H(a)$ ile kâhinin tek bir değeri her önermeye hizmet eder. Madde 1 gereğince her $e \ne 0$, $e$ öğrenildikten sonra seçilen yanlış bir önerme için iyi bir meydan okumadır. Demek ki sorgular üzerindeki birleşim sınırı artık uygulanmaz.
:::

::: solution exr:zkpf-vote
1. 2039 modülünde kutular $(522, 701)$, $(1458, 1734)$ ve $(1297, 1020)$'dir. Çarpımları $(1009, 145)$'tir. Bu, $r = 300 + 17 + 600 = 917$ ile $v = 2$'nin kutusudur.
2. $D = 1009^{456} \bmod 2039 = 1156$ ve $C_2 D^{-1} = 145 \cdot 1156^{-1} \bmod 2039 = 16 = 4^2$. $4^0, 4^1, 4^2, 4^3$ arasında arama 2 toplamını bulur.
3. Otorite, $\log_g h = \log_{C_1} D$ olduğunu ispatlar; bu, üreteçleri $g$ ve $C_1$, tanığı $x$ olan bir eşit logaritmalar önermesidir. @eq:zkpf-dleq protokolü, Kısım 9.6'nın dönüşümüyle tek mesajlık bir ispat verir. @thm:zkpf-fiat-shamir gereğince bu ispat önermeden simüle edilebilir, bu yüzden $x$ hakkında önermenin ötesinde hiçbir şey göstermez. İspat geçerse $D = C_1^x$ olur ve $C_2 D^{-1} = g^{\text{toplam}}$ doğru şifre çözmedir.
:::

::: solution exr:zkpf-naor
Bağlayıcılık: tek bir taahhüdün iki bite de açılışları, bazı $s, s'$ tohumları için $G(s) = G(s') \oplus \rho$, yani $\rho \in \{G(s) \oplus G(s') : s, s'\}$ demektir. Bu kümenin en çok $2^{2n}$ elemanı vardır. $3n$ bitlik düzgün dağılımlı bir $\rho$ en çok $2^{2n} / 2^{3n} = 2^{-n}$ olasılıkla onun içindedir.

Gizleyicilik: $\mathcal{A}$'nın gizleyicilik oyunundaki avantajı $\delta$ olsun. $\mathcal{D}$ ayırt edicisi $y \in \{0, 1\}^{3n}$ alır. $\rho$'yu çeker ve $\mathcal{A}$'ya verir. $m_0, m_1$'i alır, $b$'yi çeker ve $m_b = 0$ ise $y$, $m_b = 1$ ise $y \oplus \rho$ gönderir. $\mathcal{A}$, $b$'yi döndürürse 1 döndürür. Düzgün dağılımlı bir $s$ için $y = G(s)$ ise bu, gizleyicilik oyunudur ve $\Pr[\mathcal{D} = 1] = \Pr[b' = b]$ olur. $y$ düzgün dağılıyorsa taahhüt de düzgün dağılır ve $b$'den bağımsızdır, bu yüzden $\Pr[\mathcal{D} = 1] = 1/2$ olur. Demek ki $\mathcal{D}$'nin avantajı $\delta$'dır ve $G$ güvenliyse $\delta$ ihmal edilebilirdir.
:::

::: solution exr:zkpf-gmw-parallel
1. Kutular, doğrulayıcının kabul ettiği her anahtar için mükemmel bağlayıcıdır, bu yüzden $i$'inci kopya, @thm:zkpf-coloring ispatındaki gibi, köşelerden renklere giden bir $\chi_i'$ dönüşümünü belirler. Çizgenin 3 renkle bir boyaması yoksa her $\chi_i'$'nün kötü bir kenarı vardır. Doğrulayıcının $k$ kenarı düzgün dağılır ve kutulardan bağımsızdır. Demek ki $k$ kopyanın hepsi en çok $(1 - 1/\lvert E \rvert)^k$ olasılıkla geçer.
2. Dürüst doğrulayıcının simülatörü önce $k$ kenarı çeker. $i$'inci kopyada yeni bir anahtar çeker, $i$'inci kenarın iki ucuna birbirinden farklı, düzgün dağılımlı iki renk, diğer bütün köşelere 1 rengini verir. Sonra kutuları yapar ve sorulan uçları açar. Gerçek bir çalıştırmada da, yeni $\tau$ nedeniyle, her kopyada açılan ikili birbirinden farklı renklerin düzgün dağılımlı bir ikilisidir. İki görünüm yalnızca açılmayan $k(n - 2)$ kutuda farklıdır. Bu kutular üzerinde bir hibrit argüman, @thm:zkpf-coloring ispatındaki gibi, avantajı $\Delta$ olan bir ayırt ediciyi, tek bir kutu için gizleyicilik oyunundaki bir saldırgana dönüştürür. Bu saldırganın tavsiyesi $(x, w)$, avantajı ise en az $\Delta / (2k(n - 2))$'dir.
3. Kenarlarını kutulardan hesaplayan bir doğrulayıcı, simülatörün kutuları yapmadan önce bilemeyeceği kenarları sorar. Simülatör $k$ kenarın hepsini bir kerede tahmin etmelidir. Gizleyicilik gereğince kutuları tahminlerini göstermez, bu yüzden $k$ tahminin hepsi yaklaşık $\lvert E \rvert^{-k}$ olasılıkla doğrudur. Demek ki yaklaşık $\lvert E \rvert^k$ deneme gerektirir ve $k$, $\lvert x \rvert$ ile büyüdüğünde bu polinom değildir.
:::

::: solution exr:zkpf-bulletproofs
1. Basamakları $a_i \in \{0, 1\}$ olan $v = \sum_{i=0}^{n-1} a_i 2^i$ için $v = \langle \mathbf{a}, \mathbf{2}^n \rangle$ olur ve $a_i$, 0 ya da 1 olduğundan $a_i(a_i - 1) = 0$'dır. Tersine, $\mathbb{Z}/q\mathbb{Z}$ içinde her $a_i (a_i - 1) = 0$ ise her $a_i$, 0 ya da 1'dir ve $2^n < q$ için $v < 2^n$ olur.
2. $c_i = a_i (a_i - 1)$ alın. O zaman $p(Y) = \sum_{i=0}^{n-1} c_i Y^i$, derecesi en çok $n - 1$ olan, sıfırdan farklı bir polinomdur. @prop:idom-roots gereğince en çok $n - 1$ kökü vardır, bu yüzden düzgün dağılımlı bir $y$ için en çok $(n - 1)/q < n/q$ olasılıkla $p(y) = 0$ olur. Demek ki $n$ koşul, tek bir iç çarpımın ifade edebileceği tek bir koşula dönüşür.
3. $n$ uzunluğundaki vektörler üzerindeki argüman $\log_2 n$ turun her birinde $L$ ve $R$ gönderir, bu yüzden aralık ispatı $2 \log_2 n$ grup elemanı ve bunlara ek olarak sabit sayıda eleman gönderir. Pedersen kutularıyla, @alg:zkpf-or ile verilen $n$ ispat, her basamak için onun $C_i$ kutusunu ve $C_i$ ile $C_i g^{-1}$'in $h$ tabanındaki logaritmaları için iki elemanlı bir ilk mesaj gönderir. Bu $3n$ grup elemanıdır. $n = 64$ için bu 192'dir; buna karşılık diğeri 12 ve sabit bir sayıdır.
:::

::: solution exr:zkpf-lean
```lean
example {F : Type*} [Field F] [Fintype F] [DecidableEq F]
    (p : Polynomial F) (hp : p ≠ 0) :
    (Finset.univ.filter (fun x => p.eval x = 0)).card ≤ p.natDegree := by
  calc (Finset.univ.filter (fun x => p.eval x = 0)).card
      ≤ p.roots.toFinset.card := by
        apply Finset.card_le_card
        intro x hx
        rw [Finset.mem_filter] at hx
        rw [Multiset.mem_toFinset, Polynomial.mem_roots hp]
        exact hx.2
    _ ≤ Multiset.card p.roots := Multiset.toFinset_card_le _
    _ ≤ p.natDegree := Polynomial.card_roots' p
```
$p$'nin her sıfırı bir köktür, bu yüzden sıfırların kümesi, köklerin çoklu kümesinin tekrarsız hâli olan kökler kümesinin içindedir. O kümenin en çok çoklu küme kadar elemanı vardır ve `Polynomial.card_roots'` çoklu kümeyi derece ile sınırlar. $p \ne 0$ hipotezi `Polynomial.mem_roots` için gereklidir: Mathlib'de sıfır polinomunun köklerinin çoklu kümesi boştur, ama her nokta bir sıfırdır.
:::
