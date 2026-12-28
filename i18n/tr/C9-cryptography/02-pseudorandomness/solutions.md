---
title: Çözümler
source: content/C9-cryptography/02-pseudorandomness/solutions.md
source_hash: "194e748e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:owfn-opening
1. $z_{k+3} = c_0 z_k + c_1 z_{k+1} + c_2 z_{k+2}$ ile $001011$ bitleri $c_2 = 0$, $c_1 = 1$ ve $c_0 + c_2 = 1$ verir. Demek ki $c = (1, 1, 0)$ ve $z_{k+3} = z_k + z_{k+1}$'dir. Sonraki iki bit $z_6 = z_3 + z_4 = 1$ ve $z_7 = z_4 + z_5 = 0$'dır.
2. @eq:owfn-far gereğince $\Delta(G(s), u) \ge 1 - 2^{\lambda - \lambda - 10} = 1 - 2^{-10}$'dur.
3. Tanım her verimli ayırt ediciyi hesaba katar, yüz sabit test ise yalnızca yüz ayırt edicidir. @ex:owfn-register içindeki yazmaç birçok sayımdan geçer ve bir doğrusal cebir testinde başarısız olur.
:::

::: answer chk:owfn-one-way
1. Hayır. Saldırgan, uzunluğu $1^\lambda$'dan okuduğu $\lambda$ olan herhangi bir kelime döndürür. Böyle her kelime $0^\lambda$'nın bir ters görüntüsüdür, bu yüzden her zaman kazanır.
2. Kökler 7 modülünde $\pm 2$ ve 11 modülünde $\pm 2$'dir. Çin kalan teoremi $2$, $75$, $9$ ve $68$'i verir. Yalnızca $9 = 3^2$ bir karedir. Diğerleri 7 modülünde ya da 11 modülünde kare değildir, çünkü $-2 \equiv 5$, 7 modülünde ve $2$, 11 modülünde kare değildir.
3. Hayır. $2^{-20}$ sabiti ihmal edilebilir değildir, çünkü büyük $\lambda$ için $\lambda^{-21}$'in altında değildir.
:::

::: answer chk:owfn-hard-core
1. Düzgün dağılımlı $x$ için $x_\lambda$ biti $f(x) = x_1 \cdots x_{\lambda - 1}$'den bağımsızdır. Bu yüzden her saldırgan $x_\lambda$'yı tam $\frac12$ olasılıkla döndürür ve avantajı 0'dır. Ama $f$ tek yönlü değildir: $y\,0$ kelimesi $y$'nin bir ters görüntüsüdür. Bir çekirdek bit, bir fonksiyonu tek yönlü yapmaz.
2. $\ell = \lceil \log_2(2 \cdot 256/0.0001 + 1) \rceil = \lceil \log_2 5\,120\,001 \rceil = 23$'tür, çünkü $2^{22} = 4\,194\,304$ ve $2^{23} = 8\,388\,608$'dir. Her bit $2^{23} - 1 = 8\,388\,607$ oy alır.
3. Bağımsız değildirler: üçüncü kelimeyi ilk ikisi belirler. İkişerli bağımsızdırlar: herhangi ikisi, bağımsız ve düzgün dağılımlı iki kelimedir; @thm:owfn-goldreich-levin ispatı bunu $J = \{1\}$, $J' = \{1, 2\}$ ile gösterir, diğer ikililer için de aynı yolla.
:::

::: answer chk:owfn-generators
1. $f(s) \,\|\, u$'nun $\{0, 1\}^{\lambda + 1}$ üzerinde düzgün dağılımlı olduğunu söyleyen adımda. Birebir örten bir dönüşüm düzgün dağılımı düzgün dağılıma gönderir.
2. Çıktı $\ell + \lambda = 3\lambda$ bittir, bu yüzden zincirin $\ell = 2\lambda$ adımı vardır. Kayıp $2\lambda$'dır.
3. Evet. Her biti tersine çevirmek verimli ve birebir örten bir dönüşümdür ve düzgün dağılımı düzgün dağılıma gönderir. @prop:secd-indist-equivalence içindeki kural 2 uygulanır. Kesin biçimiyle, yeni fonksiyona karşı bir ayırt edici, girdisinin bitlerini tersine çevirir ve $G$'ye karşı bir ayırt ediciyi, aynı avantajla, çalıştırır.
:::

::: answer chk:owfn-next-bit
1. Öngörücü $\ell(\lambda)$ yerini söyler ve gördüğü $z_1, \ldots, z_{\ell - 1}$ bitlerinin xor'unu döndürür.
2. @thm:owfn-next-bit içindeki madde 2 gereğince avantajı $2^{-10}/2^{20} = 2^{-30}$'dur.
3. $s_0 = 9$, $s_1 = 81 - 77 = 4$, $s_2 = 16$, $s_3 = 256 - 231 = 25$ ve $s_4 = 625 - 616 = 9$. $i = 0, 1, 2, 3$ için $z_i = s_i \bmod 2$ bitleri $1, 0, 0, 1$'dir. Durumlar 4 periyoduyla tekrarlanır, bu yüzden oyuncak modül işe yaramaz.
:::

::: answer chk:owfn-functions
1. Her anahtar için $F_k(0^\lambda) \oplus F_k(1^\lambda) = k \oplus k \oplus 1^\lambda = 1^\lambda$ olur. Saldırgan, iki cevabın xor'u $1^\lambda$ ise 1 döndürür. Rastgele bir fonksiyon, bağımsız ve düzgün dağılımlı iki cevap verir ve bunların xor'u $2^{-\lambda}$ olasılıkla $1^\lambda$'dır. Avantaj $1 - 2^{-\lambda}$'dır.
2. $011$'in yolu sola $\mathtt{68}$'e, sağa $\mathtt{a9}$'a ve sağa $\mathtt{8e}$'ye gider, bu yüzden $F_k(011) = \mathtt{8e}$'dir. $110$'un yolu sağa $\mathtt{48}$'e, sağa $\mathtt{bd}$'ye ve sola $\mathtt{68}$'e gider, bu yüzden $F_k(110) = \mathtt{68}$'dir.
3. Her iç düğüm, iki çocuğunu birden veren bir çağrı gerektirir. $1 + 2 + \cdots + 2^{n-1} = 2^n - 1$ iç düğüm vardır.
:::

::: answer chk:owfn-permutations
1. $4! = 24$ permütasyon ve $4^4 = 256$ fonksiyon vardır.
2. $\Phi_0(L, R) = (R, L)$ yarıların yerlerini değiştirir. Böyle iki tur birim dönüşümü verir.
3. Sınır $q(q-1)/2^{129}$'dur; bu, $q^2 \approx 2^{80}$ için, yani $q \approx 2^{40}$ için yaklaşık $2^{-49}$'dur.
:::

::: answer chk:owfn-luby-rackoff
1. Bütün sorgular farklıdır. $R_i = R_j$ ise $L_i \ne L_j$ ve $X_i \oplus X_j = L_i \oplus L_j \oplus f_1(R_i) \oplus f_1(R_j) = L_i \oplus L_j \ne 0$ olur.
2. Bloğun yarısı $n = 128$ bittir ve $q(q-1)/2^{128} \approx 2^{80 - 128} = 2^{-48}$ olur.
3. Beşi de. Güvenli bir üreteç tek yönlü bir fonksiyon verir (@exr:owfn-generator-one-way), sözde rastgele bir fonksiyon bir üreteç verir ve sözde rastgele bir permütasyon sözde rastgele bir fonksiyon verir. Tek yönlü bir permütasyon tek yönlü bir fonksiyondur.
:::

## Alıştırmalar

::: solution exr:owfn-taps
Bitler $z_0, \ldots, z_7 = 1, 0, 0, 0, 1, 1, 1, 1$'dir. $k = 0, 1, 2, 3$ için @eq:owfn-recurrence ile verilen dört denklem $c_0 = 1$, $c_3 = 1$, $c_2 + c_3 = 1$ ve $c_1 + c_2 + c_3 = 1$'dir. Demek ki $c = (1, 0, 0, 1)$ ve $z_{k+4} = z_k + z_{k+3}$ olur. Geri besleme polinomu $x^4 + x^3 + 1$'dir.

Sonraki bitler $z_8 = z_4 + z_7 = 0$, $z_9 = z_5 + z_8 = 1$, $z_{10} = z_6 + z_9 = 0$ ve $z_{11} = z_7 + z_{10} = 1$, yani $0101$'dir. Dört adım daha $z_{12}, \ldots, z_{15} = 1, 0, 0, 1$ verir, sonra $z_{15}, \ldots, z_{18} = 1, 0, 0, 0$, yani yine başlangıç durumu gelir. $(z_{15}, \ldots, z_{18})$ durumu $(z_0, \ldots, z_3)$ durumudur, bu yüzden periyot 15'i böler. 1 ya da 3 değildir, çünkü $z_3 \ne z_0$'dır; 5 de değildir, çünkü $z_6 \ne z_1$'dir. Demek ki periyot 15'tir.
:::

::: solution exr:owfn-integer-square
$0 \le x < 2^\lambda$ ile $y = x^2$ olsun. Ters çevirici $x$'in bitlerini en yüksekten en düşüğe doğru bulur. $a = 0$ ile başlar. $i = \lambda - 1, \ldots, 0$ için, $(a + 2^i)^2 \le y$ ise $a \gets a + 2^i$ yapar. Her adım şu özelliği korur: $a$, şimdiye kadar bulunan bitlerle yazılan ve $a^2 \le y$ olan en büyük sayıdır. Sonunda $a$, $y$'nin tam sayı kareköküdür, bu da $x$'tir. Bu, $2^\lambda$'dan küçük sayıların $\lambda$ kez karesini almayı gerektirir.

Ters çevirici tam sayıların sırasını kullanır: $x, z \ge 0$ için $x \le z$ ancak ve ancak $x^2 \le z^2$ ise geçerlidir. $N$ modülünde indirgeme bu sırayı bozar. $x^2 \bmod N$'nin büyüklüğü $x$'in büyüklüğü hakkında hiçbir şey söylemez ve $\{1, \ldots, N - 1\}$ içindeki dört sayının karesi aynıdır. Metnin söylediği gibi, $N$ modülünde karekökler, $N$'nin çarpanları kadar zordur.
:::

::: solution exr:owfn-feistel-numbers
$g_1(11) = 34 \equiv 2$'dir, bu yüzden birinci tur $(11, 6 \oplus 2) = (11, 4)$ verir. $g_2(4) = 21 \equiv 5$'tir, bu yüzden ikinci tur $(4, 11 \oplus 5) = (4, 14)$ verir.

@eq:owfn-feistel-inverse ile geriye doğru, $(4, 14)$ önce $(14 \oplus g_2(4), 4) = (14 \oplus 5, 4) = (11, 4)$'e, sonra $(4 \oplus g_1(11), 11) = (4 \oplus 2, 11) = (6, 11)$'e gider.

$g_2$ dönüşümü birebir örten değildir: $g_2(r) = g_2(16 - r)$'dir, örneğin $g_2(1) = g_2(15) = 6$. @prop:owfn-feistel gereğince ağ yine de birebir örtendir.
:::

::: solution exr:owfn-feistel
$(A, B) = \Phi_f(L, R) = (R, L \oplus f(R))$ için @eq:owfn-feistel-inverse dönüşümü $(B \oplus f(A), A) = (L \oplus f(R) \oplus f(R), R) = (L, R)$ verir. Öbür sırada, herhangi bir $(A, B)$ için $(L, R) = (B \oplus f(A), A)$ bloğu $\Phi_f(L, R) = (A, B \oplus f(A) \oplus f(A)) = (A, B)$ eşitliğini sağlar. Demek ki iki dönüşüm birbirinin tersidir ve $\Phi_f$ birebir örtendir. Birebir örten dönüşümlerin bileşkesi birebir örtendir ve $(\Phi_{f_r} \circ \cdots \circ \Phi_{f_1})^{-1} = \Phi_{f_1}^{-1} \circ \cdots \circ \Phi_{f_r}^{-1}$ olur.

Şimdi $\tau\, \Phi_f\, \tau (A, B) = \tau\, \Phi_f(B, A) = \tau(A, B \oplus f(A)) = (B \oplus f(A), A) = \Phi_f^{-1}(A, B)$ olur. $\tau \tau$ birim dönüşüm olduğundan şu geçerlidir:
$$ \Phi_{f_1}^{-1} \circ \cdots \circ \Phi_{f_r}^{-1} = \tau \Phi_{f_1} \tau \circ \tau \Phi_{f_2} \tau \circ \cdots \circ \tau \Phi_{f_r} \tau = \tau\, \Phi_{f_1} \circ \cdots \circ \Phi_{f_r}\, \tau . $$
:::

::: solution exr:owfn-two-rounds
*Madde 1.* Saldırgan herhangi bir $(L, R)$ bloğunu sorar ve cevabın sol yarısı $R$ ise 1 döndürür. Bir tur $(R, L \oplus f(R))$ cevabını verir, bu yüzden saldırgan her zaman 1 döndürür. Düzgün dağılımlı bir permütasyon düzgün dağılımlı bir blokla cevap verir ve $2^{2n}$ bloğun $2^n$ tanesinin sol yarısı $R$'dir. Bu yüzden saldırgan $2^{-n}$ olasılıkla 1 döndürür ve avantaj $1 - 2^{-n}$'dir.

*Madde 2.* İki turdan sonra $(L, R)$ bloğu, $A = L \oplus f_1(R)$ olmak üzere $(A, B)$'ye gider. $(L', R)$ için sol yarı $A' = L' \oplus f_1(R)$'dir, bu yüzden bütün tur fonksiyonları için $A \oplus A' = L \oplus L'$ olur. Saldırgan bu geçerliyse 1 döndürür, bu yüzden ağ için her zaman 1 döndürür.

Düzgün dağılımlı bir $P$ permütasyonu için birinci cevabı, $P(L, R) = (A, B)$'yi sabit tutalım. İkinci cevap, diğer $2^{2n} - 1$ blok arasında düzgün dağılımlıdır. Test ancak ve ancak onun sol yarısı $A \oplus L \oplus L'$ ise geçilir. Bu yarı $A$'dan farklıdır, bu yüzden sol yarısı bu olan $2^n$ bloğun hepsi diğer blokların arasındadır. Test tam $2^n/(2^{2n} - 1)$ olasılıkla geçilir, bu da @eq:owfn-two-rounds değerini verir. $n = 4$ için bu $16/255$'tir.
:::

::: solution exr:owfn-switching
Tekrarlanan bir sorgu iki dünyada da eski cevabı alır. $\mathcal{D}'$, $\mathcal{D}$'yi çalıştırsın ve tekrarlanan bir sorguyu kendi tablosundan cevaplasın. O zaman $\mathcal{D}'$ yalnızca farklı sorgular sorar, bunların sayısı en çok $q$'dur ve iki dünyada da $\mathcal{D}$ ile aynı olasılıklarla 1 döndürür. Demek ki bütün sorguların farklı olduğunu varsayabiliriz.

İki oyun da aynı rastgele seçimlerle çalışır: $\mathcal{D}$'nin seçimleri, düzgün dağılımlı $y_1, \ldots, y_q \in S$ kelimeleri ve $\mathsf{P}$ oyunu gerektirdiğinde yeni düzgün dağılımlı çekilişler. $i$ numaralı sorgu şöyle cevaplanır.

- $\mathsf{R}$ oyununda cevap $y_i$'dir.
- $\mathsf{P}$ oyununda, $y_i$ daha önceki bütün cevaplardan farklıysa cevap $y_i$'dir. Aksi hâlde cevap, henüz cevap olmamış değerler arasından düzgün dağılımlı yeni bir elemandır.

$\mathsf{R}$ oyununda farklı sorguların cevapları bağımsız ve düzgün dağılımlıdır, bu yüzden bu, $R$'nin dünyasıdır. $\mathsf{P}$ oyununda, önce gelen her şey verildiğinde, $i$ numaralı cevap kullanılmamış $N - i + 1$ değer üzerinde düzgün dağılımlıdır. $y_i$ kullanılmamışsa bu değerler üzerinde düzgün dağılımlıdır, aksi hâlde yeni çekiliş öyledir. Bunlar, düzgün dağılımlı bir permütasyonun farklı noktalardaki cevaplarıdır, bu yüzden $\mathsf{P}$ oyunu $P$'nin dünyasıdır.

$F$, bir $y_i$'nin $j < i$ olan bir $y_j$'ye eşit olması olayı olsun. $F$ gerçekleşene kadar iki oyun da $y_i$ kelimeleriyle cevap verir, bu yüzden $\mathcal{D}$ ikisinde de aynı sorguları sorar. $F$ dışında iki oyun aynı çalıştırmadır ve $\mathcal{D}$ ikisinde de aynı biti döndürür. @lem:secd-difference gereğince iki olasılığın farkı en çok $\Pr[F]$'dir. $y_i$ kelimesi düzgün dağılımlıdır ve $y_1, \ldots, y_{i-1}$'den bağımsızdır, bu yüzden $\Pr[y_i \in \{y_1, \ldots, y_{i-1}\}] \le (i-1)/N$ olur. Birleşim sınırı şunu verir:
$$ \Pr[F] \le \sum_{i=1}^{q} \frac{i - 1}{N} = \frac{q(q-1)}{2N} . $$
:::

::: solution exr:owfn-copy-bit
Ayırt edici, $w$ $\ell(\lambda)$ bitlik bir kelime ve $c$ bir bit daha olmak üzere, bir $w\,c$ kelimesi alır. $c = w_1$ ise 1 döndürür. $G'(s)$ üzerinde her zaman 1 döndürür. $\ell + 1$ bitlik düzgün dağılımlı bir kelimede $c$ biti $w$'den bağımsızdır, bu yüzden $\frac12$ olasılıkla 1 döndürür. Avantaj $\frac12$'dir.

$G'(s) = G(s) \,\|\, \beta(G(s))$ için ayırt edici, $c = \beta(w)$ ise 1 döndürür. $\beta$ polinom zamanda çalıştığı için o da polinom zamanda çalışır. Aynı sayım, ihmal edilebilir olmayan $\frac12$ avantajını verir. Demek ki ilk $\ell$ biti sözde rastgele olduğu hâlde $G'$ güvenli değildir. Görünen bitlerin bir fonksiyonu olan bir bit hiçbir zaman rastgele değildir.
:::

::: solution exr:owfn-generator-one-way
$G$ polinom zamanda hesaplanır. $\mathcal{A}$, $G$ için bir ters çevirici olsun. $\mathcal{D}$ ayırt edicisi $1^\lambda$'yı ve $2\lambda$ bitlik $w$'yi alır. $x' = \mathcal{A}(1^\lambda, w)$'yi hesaplar ve $G(x') = w$ ise 1 döndürür.

Düzgün dağılımlı bir $s$ için $w = G(s)$ üzerinde bu, ters çevirme oyunudur, bu yüzden $\mathcal{D}$, $\Pr[\mathcal{A} \text{ kazanır}]$ olasılıkla 1 döndürür. Düzgün dağılımlı bir $w$ üzerinde ise yalnızca $w$, $G$'nin $\lambda$ bitlik bir kelimedeki değeriyse 1 döndürür. Başka uzunluktaki kelimelerin değerlerinin uzunluğu da başkadır. $2^{2\lambda}$ kelime arasında böyle en çok $2^\lambda$ değer vardır, bu yüzden bunun olasılığı en çok $2^{-\lambda}$'dır. Dolayısıyla şu geçerlidir:
$$ \mathrm{Adv}(\mathcal{D}) \ge \Pr[\mathcal{A} \text{ kazanır}] - 2^{-\lambda} . $$
$\mathcal{D}$, $\mathcal{A}$'yı bir kez ve $G$'yi bir kez çalıştırır. $\mathcal{A}$ verimliyse $\mathcal{D}$ de verimlidir ve avantajı ihmal edilebilirdir. Demek ki $\Pr[\mathcal{A} \text{ kazanır}]$ da ihmal edilebilirdir.
:::

::: solution exr:owfn-prefix
*Madde 1.* $n \ge 2$ olsun. Saldırgan $0$ ve $00$'ı sorar ve $a$ ile $b$'yi alır. $b = G_0(a)$ ise 1 döndürür. $F_k$ için bu her zaman geçerlidir, çünkü $F_k(00) = G_0(G_0(k)) = G_0(F_k(0))$'dır. Rastgele bir fonksiyon için $b$ düzgün dağılımlıdır ve $a$'dan bağımsızdır, bu yüzden bu $2^{-\lambda}$ olasılıkla geçerlidir. Avantaj $1 - 2^{-\lambda}$'dır.

*Madde 2.* $K_j$ dünyası $j$ derinliğindeki düğümlere düzgün dağılımlı etiketler verir ve yalnızca onların altındaki etiketleri hesaplar. $\lvert x \rvert < j$ olan bir $x$ sorgusu, $j$ derinliğinin üstünde bir etiket sorar ve $K_j$'nin buna bir cevabı yoktur. $K_j$ böyle bir sorguyu düzgün dağılımlı yeni bir kelimeyle cevaplasın. O zaman $K_n$ rastgele bir fonksiyonun dünyasıdır, ama $K_{j,0}$ artık $K_{j-1}$'in cevaplarını vermez. $K_{j-1}$'de uzunluğu $j - 1$ olan bir sorgunun cevabı bir $s$ etiketidir ve çocuklarının etiketleri $G_0(s)$ ve $G_1(s)$'dir. $K_{j,0}$'da ise cevap, onlarla hiçbir ilişkisi olmayan yeni bir kelimedir. Madde 1'in saldırganı tam da bu farkı görür. İspat, her sorgunun $n$ derinliğinde bir yaprak olmasını gerektirir.

*Madde 3.* $e(x)$ kelimesi tam $n$ bittir ve bir 1 ile onun ardından gelen sıfırlarla biter. Sondaki sıfırları, sonra da son 1'i silin; geriye $x$ kalır. Demek ki $e$ birebirdir. $\mathcal{D}$, $n$'den az bitli kelimeler üzerinde $x \mapsto F_k(e(x))$'e saldırsın. $n$ bitlik kelimeler üzerinde $F$'ye karşı olan $\mathcal{D}'$ saldırganı $\mathcal{D}$'yi çalıştırır ve her $x$ sorgusunu kendi kâhininin $e(x)$'teki değeriyle cevaplar. Kâhin $F_k$ olduğunda $\mathcal{D}$, $F_k(e(x))$'i görür. Rastgele bir $R$ fonksiyonuyla $R(e(x))$'i görür. Farklı $x$'ler farklı $e(x)$ noktaları verir, bu yüzden bunlar bağımsız ve düzgün dağılımlı kelimelerdir: kısa kelimeler üzerinde rastgele bir fonksiyonun cevapları. Demek ki sorgu sayısı aynı kalarak $\mathrm{Adv}(\mathcal{D}') = \mathrm{Adv}(\mathcal{D})$ olur ve @thm:owfn-ggm uygulanır.
:::

::: solution exr:owfn-affine
*Madde 1.* Blokları $\mathbb{F}_2^{2n}$ içinde $z = (L, R)$ vektörleri olarak yazın. O zaman $A_i(L, R) = (R, L \oplus M_i R)$ doğrusal dönüşümü ve $d_i = (0, c_i)$ ile $\Phi_{f_i}(z) = A_i z \oplus d_i$ olur. Afin dönüşümlerin bileşkesi afindir, bu yüzden ağ, doğrusal bir $B$ ve $d = P(0)$ ile $P(z) = B z \oplus d$'dir. O zaman şu geçerlidir:
$$ P(x \oplus y) = Bx \oplus By \oplus d = (Bx \oplus d) \oplus (By \oplus d) \oplus d = P(x) \oplus P(y) \oplus P(0) . $$

*Madde 2.* Sıfırdan farklı iki farklı $u$ ve $v$ bloğu alın. Saldırgan dört farklı blok olan $0$, $u$, $v$ ve $u \oplus v$'yi sorar ve $P(u \oplus v) = P(u) \oplus P(v) \oplus P(0)$ ise 1 döndürür. Madde 1 gereğince her ağ için 1 döndürür. Düzgün dağılımlı bir permütasyon için $P(0)$, $P(u)$ ve $P(v)$ değerleri farklıdır. $t = P(u) \oplus P(v) \oplus P(0)$ hedefi bunların hiçbiri değildir: $t = P(0)$, $P(u) = P(v)$ verirdi; $t = P(u)$, $P(v) = P(0)$ verirdi; $t = P(v)$ de aynı biçimde. İlk üç cevap verildiğinde $P(u \oplus v)$ diğer $2^{2n} - 3$ blok üzerinde düzgün dağılımlıdır, bu yüzden tam $1/(2^{2n} - 3)$ olasılıkla $t$'ye eşittir. Avantaj $1 - 1/(2^{2n} - 3)$'tür.

*Madde 3.* @thm:owfn-luby-rackoff tur fonksiyonlarının sözde rastgele olduğunu varsayar. Afin fonksiyonlar öyle değildir: $f$'ye sorulan $0$, $u$, $v$ ve $u \oplus v$ sorguları, rastgele bir fonksiyonun $2^{-n}$ olasılıkla sağladığı $f(u \oplus v) = f(u) \oplus f(v) \oplus f(0)$ eşitliğini gösterir. Çok sayıda tur zayıf bir tur fonksiyonunu onarmaz.
:::

::: solution exr:owfn-stretch
$0 \le i \le \ell$ için $H_i$, $u_1 \cdots u_i\, z_{i+1} \cdots z_\ell \,\|\, s_\ell$ kelimesi olsun; burada $u_1, \ldots, u_i$ hilesiz bitlerdir, $s_i$ düzgün dağılımlı bir durumdur ve $j > i$ için $z_{j}$ ve $s_j$, $s_i$'den zincirle elde edilir. Çekilen bütün bu bitler ve bu durum bağımsızdır. O zaman $H_0 = G^\ell(s)$ olur ve $H_\ell$, $\ell + \lambda$ bitlik düzgün dağılımlı bir kelimedir.

$\mathcal{B}$ ayırt edicisi $\lambda + 1$ bitlik bir $w = s' \,\|\, c$ kelimesi alır. $I$'yı $\{1, \ldots, \ell\}$ kümesinden düzgün dağılımla ve hilesiz $u_1, \ldots, u_{I-1}$ bitlerini çeker. $z_I = c$ ve $s_I = s'$ koyar ve $z_{I+1}, \ldots, z_\ell$ ile $s_\ell$'yi, $G$'nin $\ell - I \le \ell - 1$ çalıştırmasıyla $s_I$'dan hesaplar. $\mathcal{D}$'nin şunun üzerindeki bitini döndürür:
$$ u_1 \cdots u_{I-1}\, z_I\, z_{I+1} \cdots z_\ell \,\|\, s_\ell . $$

$I = i$ değerini sabit tutalım. Düzgün dağılımlı bir $s$ için $w = G(s)$ ise, $s$ düzgün dağılımlı bir $s_{i-1}$ durumunun rolünü oynar ve kelimenin dağılımı $H_{i-1}$'dir. $w$ düzgün dağılımlıysa, $z_i$ hilesiz bir bit ve $s_i$ düzgün dağılımlı bir durumdur, birbirinden bağımsızdırlar ve kelimenin dağılımı $H_i$'dir. $\pi_i = \Pr[\mathcal{D}(H_i) = 1]$ olsun. O zaman şu geçerlidir:
$$ \Pr[\mathcal{B}(G(s)) = 1] - \Pr[\mathcal{B}(u) = 1] = \frac1\ell \sum_{i=1}^{\ell} (\pi_{i-1} - \pi_i) = \frac{\pi_0 - \pi_\ell}{\ell} . $$
Mutlak değer tam olarak $\mathrm{Adv}(\mathcal{D})/\ell$'dir. $\mathcal{D}$ verimliyse $\mathcal{B}$ de verimlidir ve $\mathrm{Adv}(\mathcal{D}) = \ell\, \mathrm{Adv}(\mathcal{B})$ ihmal edilebilirdir.
:::

::: solution exr:owfn-first-bit
*Madde 1.* $2m$ bitlik, $m$ bitlik $x_1, x_2$ yarılarından oluşan girdiler alın. Uzunluğu tek sayı olan girdilerin birinci parçası bir bit daha kısadır ve argüman aynıdır. $\mathcal{A}$, $f$'nin tersini $\delta$ olasılıkla bulsun. $h$ için bir ters çevirici $y = h(x_2)$'yi alır, $x_1$'i çeker ve $\mathcal{A}$'yı $(x_1, y)$ üzerinde çalıştırır. Bu girdinin dağılımı $f(x_1, x_2)$'nin dağılımıdır. $\mathcal{A}$, $f(x_1', x_2') = (x_1, y)$ olan $(x_1', x_2')$'yü döndürürse $h(x_2') = y$ olur. Demek ki $h$ için ters çevirici $\delta$ olasılıkla kazanır ve $\delta$ her verimli $\mathcal{A}$ için ihmal edilebilirdir. Girdinin ilk biti değerin ilk bitidir, bu yüzden bir saldırgan onu döndürür ve $\frac12$ avantajla her zaman kazanır.

*Madde 2.* $\mathcal{A}$, $f$'nin tersini $\delta$ olasılıkla bulsun. $g$ için bir $\mathcal{B}$ ters çeviricisi $y = g(x)$'i alır, $a$'yı $\{1, \ldots, n\}$ kümesinden düzgün dağılımla ve hilesiz bir $c$ biti çeker ve $\mathcal{A}$'yı $(y, a, c)$ üzerinde çalıştırır. $\mathcal{A}$, $f(x', a') = (y, a, c)$ olan $(x', a')$'yü döndürürse $\mathcal{B}$, $x'$'yü döndürür ve $g(x') = y$ olur. $c$ biti, $x$ ve $a$'dan bağımsız olarak, $\frac12$ olasılıkla $x_a$'ya eşittir. $c = x_a$ verildiğinde $\mathcal{A}$'nın girdisinin dağılımı $f(x, a)$'nın dağılımıdır. Demek ki $\Pr[\mathcal{B} \text{ kazanır}] \ge \frac12 \delta$ olur ve $f$ tek yönlüdür.

$i$'yi sabit tutalım. Saldırgan $(y, a, c)$'yi görür. $a = i$ ise $c = x_i$'yi, aksi hâlde hilesiz bir bit döndürür. $\frac1n \cdot 1 + (1 - \frac1n) \cdot \frac12 = \frac12 + \frac{1}{2n}$ olasılıkla haklıdır. Demek ki $n$, $\lambda$'nın bir polinomu olduğunda, hiçbir sabit $x_i$ biti $f$'nin çekirdek biti değildir.
:::

::: solution exr:owfn-inner-loop
*Madde 1.* $r$ ve $r \oplus e_i$ kelimelerinin ikisi de düzgün dağılımlıdır. Her cevap en çok $0.1$ olasılıkla yanlıştır, bu yüzden birleşim sınırı gereğince ikisi birden en az $0.8$ olasılıkla doğrudur. O zaman @eq:owfn-linear gereğince xor $\langle x, r \rangle \oplus \langle x, r \oplus e_i \rangle = x_i$'dir.

*Madde 2.* Bir oy yeni bir $r$ çeker ve iki soru sorar. Farklı oylar bağımsızdır ve her biri en az $\frac12 + 0.3$ olasılıkla doğrudur. @thm:secd-amplify gereğince $k$ oyun çoğunluğu en çok $e^{-2 \cdot 0.09\, k} = e^{-0.18k}$ olasılıkla yanlıştır. Birleşim sınırı gereğince bütün $n$ bit en az $1 - n e^{-0.18k}$ olasılıkla doğrudur. Bu, $k \ge \ln(10n)/0.18$ olduğunda en az $0.9$'dur. $n = 128$ için $\ln 1280/0.18 = 39.75$'tir, bu yüzden $k = 40$ alınır ve $128\, e^{-7.2} = 0.096$ olur. Döngü $2kn = 10\,240$ soru sorar.

*Madde 3.* Her iki cevap birden en az $1 - 2(\frac12 - \varepsilon) = 2\varepsilon$ olasılıkla doğrudur ve $2\varepsilon \le \frac12$'dir. Bu sınır, oyu yanlıştan daha sık doğru yapmaz ve bazı kâhinler bu sınıra ulaşır. Örneğin kâhin $\langle x, r \rangle$ cevabını, $r_i = 0$ olduğunda ve ayrıca $r_i = 1$ olan kelimelerin, bütün kelimelerin $\varepsilon$ oranındaki bir kısmını oluşturan bir kümesi için versin. Diğer kelimeler için yanlış cevap versin. Kelimelerin $\frac12 + \varepsilon$ kadarı için haklıdır. Bir oy $r$ ve $r \oplus e_i$ çiftini kullanır; bunlardan birinde $r_i = 0$, birinde $r_i = 1$'dir. Xor ancak ve ancak ikinci kelime kümedeyse, yani $2\varepsilon$ olasılıkla doğrudur. $\varepsilon < \frac14$ için çoğunluk yanlış bite yönelir, $\varepsilon = \frac14$ için ise hiçbir şey söylemez.
:::

::: solution exr:owfn-three-rounds
*Madde 1.* @eq:owfn-three-rounds ile $X_1 = L_1 \oplus f_1(R)$ ve $X_2 = L_2 \oplus f_1(R)$'dir, bu yüzden $X_1 \oplus X_2 = L_1 \oplus L_2$ olur. Üç turun tersi $(Y', Z')$'yü $X' = Z' \oplus f_3(Y')$, $R' = Y' \oplus f_2(X')$ ve $L' = X' \oplus f_1(R')$'ye götürür ve $(L', R')$'yü döndürür. $(Y', Z') = (Y_2, Z_2 \oplus L_1 \oplus L_2)$ için şunu elde ederiz:
$$ X' = Z_2 \oplus f_3(Y_2) \oplus L_1 \oplus L_2 = X_2 \oplus L_1 \oplus L_2 = X_1 , $$
$Y_1 = R \oplus f_2(X_1)$ olduğundan, sonra $R' = Y_2 \oplus f_2(X_1) = Y_2 \oplus Y_1 \oplus R$ olur.

*Madde 2.* Saldırgan, üçüncü cevabın sağ yarısı $R \oplus Y_1 \oplus Y_2$ ise 1 döndürür. $P$ düzgün dağılımlı bir permütasyon ve $c = (Y_2, Z_2 \oplus L_1 \oplus L_2)$ olsun. $L_1 \ne L_2$ olduğundan $c$ ikinci cevap değildir. En çok $1/(2^{2n} - 1)$ olasılıkla birinci cevaptır, çünkü birinci cevap, ikincisinin dışındaki bloklar üzerinde düzgün dağılımlıdır. Aksi hâlde $P^{-1}(c)$, iki sorgunun dışındaki $2^{2n} - 2$ blok üzerinde düzgün dağılımlıdır ve bunların en çok $2^n$ tanesinin sağ yarısı $R \oplus Y_1 \oplus Y_2$'dir. Demek ki test en çok şu olasılıkla geçilir:
$$ \frac{1}{2^{2n} - 1} + \frac{2^n}{2^{2n} - 2} \le 2^{-n} + \frac{2^n}{2^{2n-1}} = 3 \cdot 2^{-n} , $$
çünkü $n \ge 1$ için $2^{2n} - 1 \ge 2^n$ ve $2^{2n} - 2 \ge 2^{2n-1}$'dir. Ağ testi her zaman geçer. Avantaj en az $1 - 3 \cdot 2^{-n}$'dir ve bu ihmal edilebilir değildir. Demek ki tur fonksiyonları ne olursa olsun, üç tur güçlü bir sözde rastgele permütasyon değildir.

*Madde 3.* Dört turla, bir $(Z', W')$ ters sorgusu önce $Y' = W' \oplus f_4(Z')$'yü hesaplar. Saldırı, $Y' = Y_2$ olmasını ve onunla birlikte üçüncü girdinin bilinen bir değişimini gerektirir. $Z' = Z_2$ ise $W'$'nün her değişimi $Y'$'yü değiştirir ve $f_3(Y')$ yeni bir rastgele değerdir, bu yüzden $X'$ bilinmez. $Z' \ne Z_2$ ise $f_4(Z')$ yeni bir rastgele değerdir ve $Y'$ bilinmez. İki durumda da bilinen hiçbir fark $X'$'ye ulaşmaz.
:::

::: solution exr:owfn-discrete-log
*Madde 1.* @thm:qres-euler-criterion gereğince $y$, $p$ modülünde ancak ve ancak $y^{(p-1)/2} \equiv 1$ ise karedir. Burada $g^{(p-1)/2} \equiv -1$'dir, çünkü $g$'nin mertebesi $p - 1$'dir ve bu elemanın karesi 1'dir. Demek ki $y^{(p-1)/2} = (g^{(p-1)/2})^x \equiv (-1)^x$ olur. $x$'in son biti ancak ve ancak $y^{(p-1)/2} \equiv 1$ ise 0'dır ve bunu bir kuvvet hesaplar.

*Madde 2.* $(g^t)^2 = g^{2t} = y$'dir ve $g^{t + (p-1)/2} = -g^t$'nin karesi aynıdır. İkisi farklıdır, çünkü $g^{(p-1)/2} \ne 1$'dir ve bir asal modülünde $y$'nin en çok iki karekökü vardır. Üsler $t < (p-1)/2$ ve $t + (p-1)/2 \le p - 2$'dir; ikisi de $x$'in aralığındadır. Demek ki $h$ birinci kökte 0, ikincisinde 1'dir.

*Madde 3.* $y = g^x$ olsun. $y = 1$ olana kadar şu adımları tekrarlayın.

1. Üssün son $b$ bitini madde 1 ile bulun ve kaydedin. $b = 1$ ise $y$'nin yerine $y g^{-1}$ koyun. Şimdi üs, $t = \lfloor x/2 \rfloor < (p-1)/2$ ile $x - b = 2t$'dir.
2. $y$'nin bir $r$ karekökünü, karesel kalan olmayan eleman olarak $g$ ile, @alg:qres-sqrt ile hesaplayın. Öbür kök $p - r$'dir.
3. Kâhine $h$'nin $r$'deki değerini sorun. Cevap 0 ise $r$'nin üssü $t$'dir; aksi hâlde $p - r$'nin üssü $t$'dir. $y$'nin yerine üssü $t$ olan kökü koyun.

Her tur üssün son bitini siler ve kaydedilen bitler, en düşükten en yükseğe doğru, $x$'in bitleridir. En çok $\lceil \log_2(p - 1) \rceil$ turdan sonra üs 0'dır. Demek ki algoritma yaklaşık $\log_2 p$ soru sorar ve her turun maliyeti $p$ modülünde birkaç kuvvettir.

*Madde 4.* Tersinir elemanların $\frac12 + \varepsilon$ kadarı için haklı olan bir kâhin, madde 3'ün sorduğu köklerin hepsinde yanılabilir. Düzgün dağılımlı bir $c$ için $y g^c$ sorusunun üssü $p - 1$ modülünde $x + c$'dir; bu, düzgün dağılımlıdır ve $x$'ten bağımsızdır. Demek ki $x$ ne olursa olsun, böyle her soru en az $\frac12 + \varepsilon$ olasılıkla doğru cevap alır ve yeni $c$ değerleri bağımsız sorular verir. O zaman @thm:secd-amplify içindeki gibi bir çoğunluk oyunun hatası küçüktür. Güçlük şudur: kâhin $h(x)$'i değil $h(x + c \bmod (p - 1))$'i söyler ve $x + c$, $(p - 1)/2$'yi ya da $p - 1$'i geçtiğinde bu ikisi farklıdır. Blum ve Micali bu geçişleri denetim altında tutar ve ayrık logaritma için, zamanı $\log p$ ve $1/\varepsilon$ cinsinden polinom olan bir algoritma elde eder [@blummicali1984].
:::

::: solution exr:owfn-weak-strong
$x \in \{0, 1\}^\lambda$ ve bir $i$ yeri için $s_i(x)$, $\mathcal{A}$'nın, $i$ yerinde $f(x)$, $j \ne i$ yerlerinde düzgün dağılımlı $x_j$'ler için $f(x_j)$ bulunan sıralı $t$-linin tersini bulma olasılığı olsun. $\alpha = 1/(2t\,q(\lambda))$ diyelim. Bir $x$ kelimesi, bir $i$ için $s_i(x) \ge \alpha$ ise iyi, değilse kötüdür.

*Madde 1.* $\mathcal{I}$ ters çeviricisi $y = f(x)$'i alır. Her $i$ yeri için $T = \lceil 2t\,q(\lambda)\,\lambda \rceil$ deneme yapar. Bir denemede $j \ne i$ için yeni $x_j$ kelimeleri çeker, $\mathcal{A}$'yı $i$ yerinde $y$ bulunan sıralı $t$-li üzerinde çalıştırır ve $f(x_i') = y$ ise cevabın $x_i'$ parçasıyla durur. $\mathcal{A}$'yı en çok $tT$ kez çalıştırır; bu polinom bir sayıdır. $x$, $i$ yeriyle iyiyse, $i$'deki her deneme, bağımsız olarak, en az $\alpha$ olasılıkla kazanır. Hepsinin başarısız olma olasılığı en çok $(1 - \alpha)^T \le e^{-\alpha T} \le e^{-\lambda}$'dır.

*Madde 2.* $x_i = x$ verildiğinde $\mathcal{A}$'nın girdisinin diğer parçaları düzgün dağılımlı girdilerden gelir, bu yüzden $\Pr[\mathcal{A} \text{ kazanır} \mid x_i = x] = s_i(x)$ olur. $B$ kötü kelimelerin kümesi olsun. O zaman
$$ \Pr[\mathcal{A} \text{ kazanır}] \le \sum_{i=1}^{t} \Pr[\mathcal{A} \text{ kazanır ve } x_i \in B] + \Pr[\text{bütün } x_i \notin B] \le t \alpha + (1 - \Pr[B])^t , $$
çünkü $\Pr[\mathcal{A} \text{ kazanır ve } x_i \in B] = 2^{-\lambda} \sum_{x \in B} s_i(x) \le \alpha$'dır. Burada $t \alpha = 1/(2q(\lambda))$'dır. $\delta \ge 1/q(\lambda)$ olan $\lambda$'lardan biri için $\Pr[B] > 1/(2p(\lambda))$ olduğunu varsayalım. O zaman
$$ \frac{1}{q(\lambda)} \le \delta \le \frac{1}{2q(\lambda)} + \Bigl(1 - \frac{1}{2p(\lambda)}\Bigr)^{\lambda p(\lambda)} \le \frac{1}{2q(\lambda)} + e^{-\lambda/2} , $$
yani $1/(2q(\lambda)) \le e^{-\lambda/2}$ olur. $q$ bir polinom olduğundan bu, bütün büyük $\lambda$'lar için yanlıştır. Demek ki bunların arasındaki büyük $\lambda$'lar için $\Pr[B] \le 1/(2p(\lambda))$'dır.

*Madde 3.* Bu $\lambda$'lar için madde 1'in ters çeviricisi, $e^{-\lambda} < 1/(2p(\lambda))$ olur olmaz, en az şu olasılıkla başarılı olur:
$$ \Bigl(1 - \frac{1}{2p(\lambda)}\Bigr)(1 - e^{-\lambda}) \ge 1 - \frac{1}{2p(\lambda)} - e^{-\lambda} > 1 - \frac{1}{p(\lambda)} , $$
Bu, sonsuz çoklukta $\lambda$ için olur ve $\mathcal{I}$ verimlidir. Bu, $f$ hakkındaki varsayımla çelişir. Demek ki her verimli $\mathcal{A}$, $g$'nin tersini ihmal edilebilir olasılıkla bulur ve polinom zamanda hesaplanan $g$ tek yönlüdür.
:::

::: solution exr:owfn-compute
`StatePeriod` ve `BitPeriod` kullanan kısa bir program şunu verir.

| Tohum | Durumların periyodu | Bitlerin periyodu | Bir periyottaki birler |
| --- | --- | --- | --- |
| 2024 | 25 908 | 25 908 | 12 948 |

2'den 1000'e kadar olan tohumlardan 991'i 25 908 periyodunu, 8'i 508 periyodunu verir. Bu 8 tohum 264, 371, 412, 513, 518, 619, 660 ve 767'dir. `examples/C9/prng` içindeki `TestBBSSeeds` testi bu sayıları kontrol eder.

@prop:owfn-squares gereğince $s_0$ durumu $Q_N$ içindedir. $1019$ modülünde kareler mertebesi $509$ olan devirli bir grup, $1031$ modülünde kareler ise mertebesi $515 = 5 \cdot 103$ olan devirli bir grup oluşturur. Bu yüzden $s_0$'ın $d$ mertebesi $509 \cdot 515 = 262\,135 = 5 \cdot 103 \cdot 509$'u böler. @ex:owfn-bbs içindeki gibi, periyot 2'nin $d$ modülündeki mertebesidir. Farklı asalların bir $d$ çarpımı için bu, 2'nin bu asallar modülündeki mertebelerinin en küçük ortak katıdır. Bunlar 5, 103 ve 509 için 4, 51 ve 508'dir. Demek ki her periyot $\mathrm{lcm}(4, 51, 508) = 25\,908$'i böler ve periyot ancak ve ancak $103 \cdot 509$, $d$'yi bölüyorsa 25 908'dir.

8 tohum için $s_0$'ın mertebesi $5 \cdot 509 = 2545$'tir: 103 çarpanı eksiktir ve periyot $\mathrm{lcm}(4, 508) = 508$'dir. 103 çarpanı yalnızca $1031$ modülünde $s_0$'a bağlıdır. Bu yüzden 1031 modülünde kareleri aynı olan $x$ ve $1031 - x$ tohumlarının ya ikisi de onu verir ya da ikisinde de eksiktir. 8 tohum, her birinin toplamı 1031 olan $264 + 767$, $371 + 660$, $412 + 619$ ve $513 + 518$ çiftlerini oluşturur. Düzgün dağılımlı bir karede 103 çarpanı $1/103$ olasılıkla eksiktir ve yaklaşık $999/103 \approx 9.7$ tohum beklenirdi.
:::

::: solution exr:owfn-lean
```lean
example {n : ℕ} (f : (Fin n → Bool) → (Fin n → Bool)) :
    Function.Involutive (fun p : (Fin n → Bool) × (Fin n → Bool) =>
      ((fun i => xor (p.1 i) (f p.2 i)), p.2)) := by
  intro p
  ext i <;> simp

example {n : ℕ} (f : (Fin n → Bool) → (Fin n → Bool)) :
    Function.Bijective (fun p : (Fin n → Bool) × (Fin n → Bool) =>
      (p.2, (fun i => xor (p.1 i) (f p.2 i)))) := by
  have h : Function.Involutive (fun p : (Fin n → Bool) × (Fin n → Bool) =>
      ((fun i => xor (p.1 i) (f p.2 i)), p.2)) := by
    intro p
    ext i <;> simp
  exact Prod.swap_bijective.comp h.bijective
```
İnvolüsyon için `ext i`, ikililerin eşitliğini iki yarıya, her yarıyı da bitlerine ayırır. Sol yarı $(a \oplus b) \oplus b = a$'yı gerektirir ve `simp` onu `xor` üzerine lemmalarıyla ispatlar. Sağ yarı $R = R$'dir. Bir involüsyon kendisinin tersidir, bu yüzden birebir örtendir. Tur, bu dönüşümden sonra gelen `Prod.swap` yer değiştirmesidir ve birebir örten dönüşümlerin bileşkesi birebir örtendir. İspat, `f`'nin hiçbir özelliğini kullanmaz.
:::
