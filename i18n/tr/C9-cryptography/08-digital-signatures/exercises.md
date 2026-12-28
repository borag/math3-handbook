---
title: Alıştırmalar
source: content/C9-cryptography/08-digital-signatures/exercises.md
source_hash: "e27b7d7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dsig-rsa-running {level=1}
$N = 1\,032\,247$, $e = 3$ ve $d = 171\,703$ örnek anahtarıyla ders kitabı RSA'sını kullanın. Saldırgan yalnızca $2$ ve $3$ için imza isteyebilir; $\sigma_2 = 147\,521$ ve $\sigma_3 = 377\,886$ alır.

1. Bu ikisinden $6$, $12$ ve $18$ için imzaları hesaplayın ve birini açık anahtarla doğrulayın.
2. $8$ ve $1000$ için imzayı hiç sorgu yapmadan ve $d$ üslü hiçbir kuvvet almadan bulun. $N$'den küçük hangi mesajların, herkesin hemen yazabileceği bir imzası vardır?
:::

::: exercise exr:dsig-lamport-three {level=1}
$f(x) = 4^x \bmod 2039$ ile @ex:dsig-lamport-three içindeki anahtarları alın.

1. $110$ için imzayı yazın.
2. Son değerini açık anahtarla kontrol edin: $4^{130} \bmod 2039$ değerini ardışık kare almayla hesaplayın ve kullandığınız kareleri listeleyin.
:::

::: exercise exr:dsig-check-692 {level=1}
@ex:dsig-two-runs içinde ispatlayıcı $5$ meydan okumasına $692$ cevabını verir. $4^{692} \equiv 360 \cdot 572^5 \pmod{2039}$ olduğunu elle kontrol edin. $692$'yi 2 tabanında yazın, $i \le 9$ için $4^{2^i} \bmod 2039$ değerlerini hesaplayın ve bitlerin seçtiği kareleri çarpın. Ardından $572^5$'i $572^2$ ve $572^4$'ten hesaplayın.
:::

::: exercise exr:dsig-lamport-two {level=2}
Lamport şemasının bir anahtarı $\ell$ bitlik iki $m \ne m'$ mesajını imzalasın ve $D$, bunların farklı olduğu yerlerin kümesi olsun.

1. İki imzadan herkesin, $i \notin D$ için $m''_i = m_i$ olan her $m''$ mesajı için geçerli bir imza hesaplayabildiğini gösterin. $m$ ve $m'$ dışında böyle kaç mesaj vardır?
2. $|D| \ge 2$ olduğunda bir taklidin elde edildiği, $|D| = 1$ olduğunda bu yolla hiçbir taklidin elde edilmediği sonucuna varın.
3. İki sorgu yapan ve her $\ell \ge 2$ için @def:dsig-unforgeable içindeki oyunu 1 olasılıkla kazanan bir saldırgan verin.
4. @ex:dsig-lamport-three içindeki anahtarlarla ve $101$ ile $010$ için imzalarla $111$'i imzalayın.
:::

::: exercise exr:dsig-winternitz {level=2}
@alg:dsig-winternitz içindeki gösterimi kullanın.

1. $C$ sağlama toplamının $0 \le C \le L_1 (w - 1) < w^{L_2}$ koşulunu sağladığını, dolayısıyla $L_2$ basamağa sığdığını gösterin.
2. @prop:dsig-winternitz önermesini ispatlayın.
3. Sağlama toplamının bunun yerine $C' = \sum_{i=1}^{L_1} a_i$ olduğunu varsayalım. Her $i$ için $v(a')_i \ge v(a)_i$ olan iki $a \ne a'$ basamak vektörü verin.
:::

::: exercise exr:dsig-textbook-rsa {level=2}
@prop:dsig-textbook-rsa önermesini ispatlayın. Madde 2'de, $m$ hedefi $N$ modülünde tersinir olduğunda saldırganın $m_1$ ve $m_2$'yi nasıl bulduğunu gösterin ve $m$'nin tersinir olmadığı durumun nasıl ele alınacağını söyleyin.
:::

::: exercise exr:dsig-linear-nonces {level=2}
Schnorr imzaları atan bir imzalayan ilk $k_1$ nonce'unu iyi çekiyor, ama sonra açık $a$ ve $b$ sabitleri için $k_2 = a k_1 + b \bmod q$ alıyor.

1. $(R_1, s_1)$ ve $(R_2, s_2)$, meydan okumaları $e_1$ ve $e_2$ olan iki imza olsun. $\mathbb{Z}/q\mathbb{Z}$ içinde $e_2 \ne a e_1$ olduğunda $x = (s_2 - a s_1 - b)(e_2 - a e_1)^{-1} \bmod q$ olduğunu gösterin.
2. Örnek grupta $x$ bilinmiyor, $k_1 = 77$, $a = 2$ ve $b = 1$. İki meydan okuma $e_1 = 5$ ve $e_2 = 9$, cevaplar $s_1 = 692$ ve $s_2 = 243$'tür. $x$'i bulun. $R_2 = 4^{155} \bmod 2039 = 494$ değerinin uyduğunu kontrol edin.
3. Aynısını ECDSA için yapın: $h_1$ için $(r_1, s_1)$ ve $h_2$ için $(r_2, s_2)$ olmak üzere $k_2 = a k_1 + b$ olan iki imza. $d$ anahtarını bir oran olarak yazın ve ne zaman var olduğunu söyleyin.
:::

::: exercise exr:dsig-aggregate {level=2}
@prop:dsig-aggregate önermesini ispatlayın. Sonra $\sigma_1, \sigma_2$, $m_1, m_2$ için $pk_1, pk_2$ altında geçerli imzalar olsun ve $u \ne 1$, $\mathbb{G}$'nin bir elemanı olsun. İki bileşeninden hiçbiri geçerli bir imza olmadığı hâlde $(\sigma_1 u, \sigma_2 u^{-1})$ ikilisinin birleştirilmiş imzasının aynı olduğunu gösterin. Birleştirilmiş bir imza neyi ispatlar, neyi ispatlamaz?
:::

::: exercise exr:dsig-hash-collision {level=2}
1. @thm:dsig-hash-and-sign içinde bir saldırganın $H^s(m) = H^s(m')$ olan iki $m \ne m'$ mesajını bildiğini varsayalım. $\Pi'$'ye karşı bir sorgu yapan ve 1 olasılıkla kazanan bir saldırgan verin. Demek ki @eq:dsig-hash-and-sign içindeki çakışma terimi atılamaz.
2. @ex:dsig-bls-toy içindeki oyuncak özetin değerleri $h(m) \in \{0, \ldots, 16\}$'dır. Herhangi 18 mesaj arasında her anahtar altında aynı imzaya sahip iki mesajın neden bulunduğunu açıklayın. Bu neden @thm:dsig-bls ile çelişmez?
:::

::: exercise exr:dsig-message-nonce {level=2}
Schnorr imzaları atan bir imzalayanın rastgele bit kaynağı yoktur. $k = G(m)$ nonce'unu alır; burada $G$, $\mathbb{Z}/q\mathbb{Z}$'ye giden açık bir özet fonksiyonudur.

1. $e = H(R, m) \ne 0$ olan bir $m$ mesajı için tek bir $(R, s)$ imzasından herkesin $x$'i elde ettiğini gösterin.
2. Örnek grupta $G(m) = 77$, $e = 5$ ve $s = 692$'dir. $x$'i bulun.
3. @prop:dsig-deterministic önermesinin hangi varsayımı burada sağlanmaz?
:::

::: exercise exr:dsig-stateless {level=3}
@thm:dsig-merkle-many içindeki gibi bir ağaç şemasının $N = 2^h$ tek seferlik anahtarı vardır ve sayacı yoktur. Her imza için düzgün dağılımla ve bağımsız olarak bir yaprak seçer. $p(n)$, $n$ imzanın bir yaprağı iki kez kullanması olasılığı olsun.

1. $p(n) \le n(n-1)/(2N)$ olduğunu gösterin.
2. $p(n) \ge 1 - \exp(-n(n-1)/(2N))$ olduğunu gösterin. $1 - t \le e^{-t}$ eşitsizliğini kullanın.
3. Bir program, $h = 20$ için $p(n) \ge 1/2$ eşitsizliğinin ilk kez 1206 imzada sağlandığını buluyor. İki sınırla karşılaştırın. Sınırlar bu sayının büyüklük mertebesi hakkında ne söyler?
4. Lamport anahtarlarından oluşan bir yaprak iki kez kullanıldığında güvenliğe ne olur (@exr:dsig-lamport-two)? Madde 1'deki sınırın $p(2^{30}) \le 2^{-30}$ vermesi için $h$ ne kadar büyük olmalıdır?
:::

::: exercise exr:dsig-forking-one {level=3}
@lem:dsig-forking lemmasını $Q = 1$ için doğrudan ispatlayın: $\mathrm{frk} \ge \mathrm{acc} (\mathrm{acc} - 1/h)$ olduğunu gösterin. Sonra $S \subseteq \mathcal{C}$ kümesinin $\varepsilon h$ elemanı olsun ve $\mathcal{A}$, $h_1 \in S$ ise $J = 1$, aksi hâlde $J = 0$ döndürsün. Bu $\mathcal{A}$ için sınırın eşitlikle sağlandığını gösterin.
:::

::: exercise exr:dsig-listener {level=3}
Gruptaki ayrık logaritmalar zor olduğunda, $h \le q$ olan Schnorr protokolünün bir dinleyiciye karşı güvenli olduğunu ispatlayın. Daha kesin olarak: $\mathcal{A}$, $n$ konuşma kaydı görsün ve ardından doğrulamadan $\varepsilon$ olasılıkla geçsin. Süresi $\mathcal{A}$'nınkinin yaklaşık iki katı olan ve $y$'den $x$'i en az $\varepsilon (\varepsilon - 1/h)$ olasılıkla bulan bir $\mathcal{B}$ algoritması kurun. Sonra $1/h$ ihmal edilebilirse ve $\varepsilon$ ihmal edilebilir değilse $\varepsilon(\varepsilon - 1/h)$'nin de ihmal edilebilir olmadığını gösterin.
:::

::: exercise exr:dsig-rogue-key {level=3}
1. @ex:dsig-bls-toy içindeki grupta $pk_A = 3P_0 = (672, 683)$ olsun. Saldırgan $t = 5$ alıyor. $pk_E = tP_0 - pk_A$ hileli anahtarını $P_0$'ın bir katı olarak, ayrıca $h(\texttt{buy}) = 7$ olmak üzere $\texttt{buy}$ mesajı için sahte birleştirilmiş imzayı hesaplayın. @eq:dsig-aggregate eşitliğini $z = \hat e(P_0, P_0)$'ın kuvvetleriyle kontrol edin. Bir program $2P_0 = (48, 155)$ verir.
2. Şimdi her anahtar, $\hat e(\pi, g) = \hat e(H'(pk), pk)$ ile doğrulanan bir $\pi = H'(pk)^x$ sahiplik ispatıyla gelmek zorunda olsun; burada $H'$, $\mathbb{G}$'ye giden ikinci bir özet fonksiyonudur. $E$, $pk_E = g^t pk_A^{-1}$ anahtarını geçerli bir $\pi_E$ ispatıyla yayımlasın. $E$'nin o zaman $A$'nın, $H'$ özetiyle, $pk_E$ mesajı için bir BLS imzasını hesaplayabildiğini gösterin. $pk_E \ne pk_A$ ise bu neden @def:dsig-unforgeable anlamında bir taklittir? $pk_E = pk_A$ ise $E$ neyi bilir?
3. $H'$ neden mesajların $H$ özetinden farklı olmalıdır? $H' = H$ olduğunda ve bir imzalayan başkalarının seçtiği mesajları imzaladığında bir saldırı bulun.
:::

::: exercise exr:dsig-fdh-coron {level=4 source=coron2000}
@thm:dsig-fdh teoreminin kaybını Coron'un yaptığı gibi iyileştirin. Bir $\rho \in [0, 1)$ değerini sabit tutun. $\mathcal{B}$ algoritması $(N, e, y)$ alır ve @thm:dsig-fdh ispatındaki $\mathcal{A}'$'nü çalıştırır. Her $m_i$ özet sorgusu için düzgün dağılımlı bir tersinir $r_i$ ve $\Pr[c_i = 1] = \rho$ olan bir $c_i$ biti çeker. $c_i = 1$ ise $r_i^e$, $c_i = 0$ ise $y \, r_i^e$ cevabını verir.

1. Bütün özet değerlerinin bağımsız ve düzgün dağılımlı tersinir elemanlar olduğunu ve $\mathcal{B}$ durana kadar $c_i$ bitlerinin $\mathcal{A}'$'nün görünümünden bağımsız olduğunu gösterin.
2. $\mathcal{B}$'nin imzalama sorgularını nasıl cevapladığını, ne zaman durduğunu ve $c_i = 0$ olan bir mesaj için yapılan bir taklitten $y$'nin bir kökünü nasıl bulduğunu söyleyin.
3. $\mathcal{B}$'nin en az $\rho^{q_S} (1 - \rho) \Pr_{G_1}[\mathcal{A}' \text{ kazanır}]$ olasılıkla başarılı olduğunu gösterin.
4. $\rho = q_S/(q_S + 1)$ değerinin $\rho^{q_S}(1 - \rho) \ge 1/(\mathrm{e}(q_S + 1))$ verdiğini gösterin; burada $\mathrm{e}$, doğal logaritmanın tabanıdır. Şu sonuca varın:
$$ \mathrm{Adv}_{\mathrm{FDH}}(\mathcal{A}) \le \mathrm{e}\,(q_S + 1) \, \mathrm{Adv}_{\mathrm{RSA}}(\mathcal{B}) + \frac{Q\,(p + q - 1)}{N} , $$
böylece kayıp $3(q_S + 1)$'den küçüktür ve artık $q_H$'ye bağlı değildir.
:::

::: exercise exr:dsig-forking-general {level=4 source=bellareneven2006}
Bellare ve Neven, @lem:dsig-forking lemmasını rastgele değerlerden oluşan bir liste alan her algoritma için ifade eder. Bu alıştırma, sınırın gerçeğe yakın olduğunu gösterir.

1. Çatallanma algoritması ikinci çalıştırmada yalnızca $h'_J$ için yeni bir değer çeksin ve $h_{J+1}, \ldots, h_Q$ değerlerini korusun. @eq:dsig-forking eşitsizliğinin yine sağlandığını gösterin.
2. $S \subseteq \mathcal{C}$ kümesinin, $0 < p < 1$ olmak üzere, $p h$ elemanı olsun. $\mathcal{A}$, $h_j \in S$ olan ilk $j$'yi $J$ olarak, böyle bir $j$ yoksa $J = 0$ döndürsün. Metindeki çatallanma algoritması için $\mathrm{acc} = 1 - (1 - p)^Q$ ve $\mathrm{frk} = \mathrm{acc}\,(p - 1/h)$ olduğunu gösterin.
3. $\mathrm{acc} \ge Q p \,(1 - (Q - 1)p/2)$ olduğunu gösterin. $Q p \le 1/5$ olduğunda bu $\mathcal{A}$ için $\mathrm{frk} \le \mathrm{acc}^2 / (0.9\, Q)$ olduğu sonucuna varın. Demek ki @eq:dsig-forking içindeki $1/Q$ çarpanının yerine $1/Q$'dan çok daha büyük bir çarpan konamaz.
:::

::: exercise exr:dsig-compute {level=2 compute=true}
`signatures` paketini kullanın.

1. @ex:dsig-two-runs içindeki $(5, 692)$ ve $(9, 165)$ çalıştırmalarından $x$'i `Running.Extract` ile elde edin.
2. @ex:dsig-ecdsa-nonce içinde imzalayan, $1021$ noktalı eğri üzerinde, $h_1 = 100$ için $(r, s_1) = (252, 32)$ ve $h_2 = 200$ için $(r, s_2) = (252, 505)$ imzalarında tek bir nonce kullandı. $k$ ve $d$'yi `math/big` ile elde edin. `Q` değeri 1021 olan bir `Group` üzerinde, özetlerle cevapların rolleri değiştirilerek çağrılan `Extract` fonksiyonunun $k$ verdiğini gösterin.
:::

::: exercise exr:dsig-lean {level=2 lean=true}
@eq:dsig-extract eşitliğini Lean'de ispatlayın: aynı nonce'lu iki cevap anahtarı verir. `field_simp` taktiği, $e - e' \ne 0$ olduğunu bildiğinde paydayı yok eder.

```lean
example (p : ℕ) [Fact p.Prime] (k x e e' s s' : ZMod p)
    (hs : s = k + e * x) (hs' : s' = k + e' * x) (he : e ≠ e') :
    x = (s - s') / (e - e') := by
  sorry
```
:::
