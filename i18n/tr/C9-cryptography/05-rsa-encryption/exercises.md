---
title: Alıştırmalar
source: content/C9-cryptography/05-rsa-encryption/exercises.md
source_hash: "6f456edc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:rsac-running-key {level=1}
@eq:rsac-running-key ile verilen örnek anahtarı kullanın.

1. $m = 123\,456$'yı şifreleyin.
2. Şifreli metninizin şifresini @ex:rsac-crt-form içindeki Çin kalan biçimiyle çözün: $c \bmod p$, $c \bmod q$, $m_1$, $m_2$ ve $h$'yi hesaplayın.
3. Alıcı neden $d = 686\,811$'i de kullanabilir? İki üsten hangisi daha az çarpmaya mal olur?
:::

::: exercise exr:rsac-broadcast-numbers {level=1}
Bir gönderen tek bir mesajı $e = 3$ ile üç kullanıcı için şu modüllerle şifreliyor:
$$ N_1 = 1050589 = 1019 \cdot 1031, \qquad N_2 = 1112989 = 1049 \cdot 1061, \qquad N_3 = 1203373 = 1091 \cdot 1103 . $$
Şifreli metinler $c_1 = 221\,436$, $c_2 = 814\,763$ ve $c_3 = 229\,854$'tür. Mesajı @alg:zn-crt ve bir tam sayı küpköküyle, modüllerin çarpanları olmadan bulun. Üç şifreli metinden hangileri gerekliydi?
:::

::: exercise exr:rsac-roots-of-one {level=1}
$N = 1\,032\,247 = 1019 \cdot 1013$ modülünde 1'in dört karekökünü Çin kalan teoremiyle, @ex:rsac-crt-form içindeki $x = b + 1013 h$ biçiminde bulun. Her $x$ kökü için $\gcd(x - 1, N)$'yi hesaplayın ve @fig:rsac-square-roots ile karşılaştırın.
:::

::: exercise exr:rsac-oaep-invert {level=1}
$G : \{0,1\}^{k_0} \to \{0,1\}^{k - k_0}$ ve $H : \{0,1\}^{k - k_0} \to \{0,1\}^{k_0}$ herhangi iki fonksiyon olsun. $M \in \{0,1\}^{k - k_0}$ ve $r \in \{0,1\}^{k_0}$ için, $m \,\|\, 0^{k_1}$ yerine $M$ ile @eq:rsac-oaep içindeki gibi, $s = M \oplus G(r)$ ve $t = r \oplus H(s)$ alın.

1. $(M, r) \mapsto (s, t)$'nin birebir ve örten olduğunu ispatlayın ve tersini yazın.
2. $k = 10$, $k_0 = 4$ ve $k_1 = 2$ oyuncak boyutlarını alın. Kaç mesaj vardır? 10 bitlik kaç $s \,\|\, t$ kelimesi şifre çözmedeki sıfır kontrolünü geçer ve bu, bütün kelimelerin hangi oranıdır?
:::

::: exercise exr:rsac-one-message {level=2}
@prop:rsac-one-message önermesini ispatlayın. Üç noktaya dikkat edin. $\mathcal{A}$ saldırganı her ikiliyi, önceki ikililerin cevaplarını gördükten sonra seçer. $t$'den az ikili gönderebilir. Seçilmiş şifreli metinli oyunda $\mathcal{A}$'nın her sorgusu, $\mathcal{B}$ için izin verilen bir sorgu olmalıdır.
:::

::: exercise exr:rsac-broadcast-general {level=2}
1. $e \ge 2$ olsun, $N_1, \ldots, N_e$ ikişer ikişer aralarında asal olsun, $0 \le m < \min_i N_i$ ve $c_i = m^e \bmod N_i$ olsun. $M = N_1 \cdots N_e$ olmak üzere $m$'nin, $(N_i, c_i)$ ikililerinden $\log M$ ve $e$ cinsinden polinom zamanda hesaplanabildiğini ispatlayın.
2. Madde 1'in yöntemi için $e - 1$ modülün her zaman yetmediğini bir örnekle gösterin.
3. Yöntem $e = 65\,537$ için kaç kullanıcı gerektirir ve bu, @pit:rsac-small-e içindeki $e$ seçimi hakkında ne söyler?
:::

::: exercise exr:rsac-common-modulus {level=2}
İki kullanıcının aynı $N$ modülü ve aralarında asal $e_1$ ve $e_2$ üsleri vardır. Tersinir bir eleman olan tek bir $m$ mesajı ikisine de $c_1 = m^{e_1} \bmod N$ ve $c_2 = m^{e_2} \bmod N$ olarak gönderiliyor.

1. Herkesin $m$'yi $N$, $e_1$, $e_2$, $c_1$ ve $c_2$'den, hiçbir gizli anahtar olmadan hesaplayabildiğini gösterin.
2. $N = 1\,032\,247$, $e_1 = 3$, $e_2 = 5$, $c_1 = 461\,920$ ve $c_2 = 991\,695$ alın. $m$'yi bulun.
3. Saldırı $m$'nin tersinir olmasını gerektirir mi?
:::

::: exercise exr:rsac-multiplicative {level=2}
@prop:rsac-textbook-fails içindeki 3. maddenin saldırganı meydan okumayı herhangi bir $r^e$ ile çarpabilir.

1. Örnek anahtar altında meydan okuma $c^* = 777\,777$'dir. Saldırgan $c' = c^* \cdot 3^3 \bmod N$ sorgusunu yapıyor ve $819\,837$ cevabını alıyor. $c'$ değerini ve $m_b$ mesajını bulun.
2. $r$ düzgün dağılımlı tersinir bir eleman olsun. $c^* r^e \bmod N$'nin $c^*$'dan bağımsız, düzgün dağılımlı tersinir bir eleman olduğunu gösterin. Bir alıcı böyle bir sorguyu dürüst bir şifreli metinden neden ayırt edemez?
3. Bir alıcı, $\{0, \ldots, N - 1\}$ içindeki tam sayılar olarak yalnızca $c < N/2$ olan $c$ sorgularını cevaplıyor. Bu, saldırıyı durdurur mu?
:::

::: exercise exr:rsac-gm-xor {level=2}
$(N, z)$, @def:rsac-goldwasser-micali ile verilen Goldwasser-Micali şemasının bir açık anahtarı olsun.

1. $c_1$ ve $c_2$, $b_1$ ve $b_2$ bitlerinin bağımsız seçimlerle şifrelenmiş hâlleri olsun. $c_1 c_2 \bmod N$'nin, $b_1 \oplus b_2$'nin şifrelenmiş hâli olduğunu ve dağılımının yeni bir şifrelemeninki olduğunu gösterin.
2. Herkesin bir $c$ şifreli metnini, gizli anahtar olmadan, aynı bitin yeni bir şifreli metnine dönüştürebildiğini gösterin.
3. Madde 2'yi kullanarak seçilmiş şifreli metinli oyunda tek bir şifre çözme sorgusu olan ve avantajı $\frac12$ olan bir saldırgan verin.
4. $N = 1\,032\,247$ ve $z = 2$ ile $0$ biti ve $1$ biti @ex:rsac-gm içinde $1\,000\,000$ ve $967\,753$ olarak şifrelendi. $1\,000\,000 \cdot 967\,753 \bmod N$ hangi biti şifreler? Cevabınızı $1019$ modülünde Euler ölçütüyle kontrol edin.
:::

::: exercise exr:rsac-wiener-hand {level=2}
$(N, e) = (1\,300\,547, 826\,163)$ açık anahtarının sahibi, @thm:rsac-wiener içindeki gibi $e$'nin $\varphi(N)$ modülündeki bir tersi olan, küçük bir $d$ gizli üssü seçti. İki asal $q < p < 2q$'yu sağlar. Onları bilmiyorsunuz.

1. $e/N$'nin $a_0, \ldots, a_5$ kısmi bölümlerini Öklid algoritmasıyla, $i \le 5$ için $k_i/d_i$ yakınsayanlarını @thm:cfr-recurrence ile hesaplayın.
2. @alg:rsac-wiener algoritmasını bu yakınsayanlar üzerinde çalıştırın ve $d$, $p$ ve $q$'yu bulun. Çarpımlar ve tam sayı karekökler için hesap makinesi kullanabilirsiniz.
3. $d < N^{1/4}/3$ olduğunu kontrol edin. $kN - ed$ ve $|e/N - k/d|$'yi hesaplayın ve ikinci sayıyı @lem:rsac-legendre-rational içindeki $1/(2d^2)$ sınırıyla karşılaştırın.
:::

::: exercise exr:rsac-kem-plain-hash {level=2}
@sec:rsac-padding kısmındaki RSA mekanizmasında rastgele kâhinin yerine, $2 \le \ell$ ve $2^\ell < N$ olmak üzere sabit $H(x) = x \bmod 2^\ell$ fonksiyonunu koyun. $x^*$ meydan okumanın noktası olsun.

1. $c' = 2^e c^* \bmod N$ sorgusuna izin verildiğini ve cevabının $k' = (2x^* \bmod N) \bmod 2^\ell$ olduğunu gösterin. $x^* = 2024$ ve $\ell = 8$ olan örnek anahtar için $c'$ ve $k'$ değerlerini hesaplayın.
2. $k'$'nin $x^* \bmod 2^{\ell - 1}$'i nasıl verdiğini gösterin. İpucu: $2x^* \bmod N$, $2x^*$ ya da $2x^* - N$'dir ve $N$ tek sayıdır.
3. Tek bir sorgusu olan ve avantajı $\frac12 - 2^{-\ell}$ olan bir saldırgan kurun.
4. @thm:rsac-rsa-kem teoreminin ispatının hangi adımı bu $H$ için başarısız olur ve @sec:hmsg-random-oracle kısmındaki kâhin hakkında hangi olguyu gerektirir?
:::

::: exercise exr:rsac-rabin-redundancy {level=2}
Bir alıcı, @sec:rsac-rabin kısmındaki Rabin kriptosistemini $N = 1\,203\,373 = 1091 \cdot 1103$ ile kullanıyor. İki asal da $\equiv 3 \pmod 4$'tür. Bir mesaj, iki kez yazılan 10 bitlik bir $m_0$ bloğudur: $0 \le m_0 < 1024$ ile $m = 2^{10} m_0 + m_0 = 1025 m_0$. Demek ki $m$'nin 20 bitinin iki yarısı eşittir. Alıcı $c = 873\,854$ şifreli metnini alıyor.

1. $c \bmod 1091$ ve $c \bmod 1103$'ü ve @prop:qres-root-3-mod-4 ile her birinin bir karekökünü hesaplayın.
2. Kökleri @alg:zn-crt ile, $b = x \bmod 1103$ olmak üzere $x = b + 1103 h$ biçiminde, $c$'nin $N$ modülündeki dört kareköküne birleştirin.
3. Hangi kök bir mesaj biçimindedir ve $m_0$ nedir? $x$ bu kök olmak üzere, diğer her $z$ kökü için $\gcd(z - x, N)$'yi hesaplayın. Hangi kökler bir çarpan verir?
4. $\{0, \ldots, N - 1\}$ içindeki kaç sayı bir mesaj biçimindedir? Yanlış bir kök $N$ modülünde düzgün dağılımlı bir sayı olsaydı bu biçimde olması ne kadar olası olurdu? Bu neden sezgisel bir gerekçedir ve bir ispat değildir?
:::

::: exercise exr:rsac-phi-factoring {level=3}
Farklı asallarla $N = pq$ olsun.

1. $p$ ve $q$'nun, $N$ ve $\varphi(N)$'den birkaç çarpma ve bir tam sayı kareköküyle hesaplanabildiğini gösterin. Bunu $N = 1\,032\,247$ ve $\varphi(N) = 1\,030\,216$ için yapın.
2. $\mathrm{GenRSA}$'dan gelen modüller için $\varphi(N)$'yi $\varepsilon$ olasılıkla hesaplayan bir algoritmanın, onları $\varepsilon$ olasılıkla çarpanlara ayıran bir algoritma verdiği ve bunun tersinin de doğru olduğu sonucuna varın.
3. $\lambda_C(N)$'nin de çarpanları beklenen polinom zamanda verdiğini gösterin. Madde 1'in yöntemi neden ona doğrudan uygulanmaz?
:::

::: exercise exr:rsac-order-bound {level=3}
$N$, tam $k \ge 2$ farklı asal çarpanı olan bir tek sayı olsun.

1. $N$ modülünde düzgün dağılımlı tersinir bir $a$'nın @prop:rsac-order-factoring içinde en çok $2^{1-k}$ olasılıkla başarısız olduğunu ispatlayın.
2. $N$'nin her $p_i$ asal çarpanı için $p_i \equiv 3 \pmod 4$ ise ve $p_i$ birinci kuvvetle geçiyorsa sınırın kesin olduğunu gösterin.
3. $k = 1$ olan $N = p^2$ için ne olur?
:::

::: exercise exr:rsac-crt-fault {level=3}
Bir alıcı şifreyi @ex:rsac-crt-form içindeki Çin kalan biçimiyle çözüyor. Donanımdaki bir hata iki yarıdan birini yanlış yapıyor ve alıcı sonucu geri gönderiyor.

1. Örnek anahtar altında şifreli metin $c = 461\,920$'dir. $p$ modülündeki yarı doğrudur, $m_1 = 1005$'tir, ama $q$ modülündeki yarı $1011$ yerine $1010$ verir. Hatalı $m'$ sonucunu hesaplayın.
2. $\gcd(m'^3 - c, N) = 1019$ olduğunu gösterin. Genel olarak, $m' \equiv m \pmod p$ ve $m' \not\equiv m \pmod q$ ise $\gcd(m'^e - c \bmod N, N) = p$ olduğunu ve böylece saldırganın ne $m$'ye ne de $d$'ye gerek duyduğunu ispatlayın.
3. Cevaptan önce hangi kontrol bu saldırıyı durdurur ve maliyeti nedir?
:::

::: exercise exr:rsac-self-reduction {level=3}
$(N, e)$ bir RSA anahtarı olsun ve $G$, bir $\mathcal{A}$ algoritmasının $x^e = y$ olan $x$'i döndürdüğü tersinir $y$ elemanlarının kümesi olsun. $\varepsilon > 0$ ile $|G| \ge \varepsilon \varphi(N)$ olduğunu varsayalım.

1. Her tersinir $y$ için $\mathcal{A}$'yı $t$ kez çağıran ve en çok $(1 - \varepsilon)^t$ olasılık dışında $x^e = y$ olan $x$'i bulan bir algoritma verin. İpucu: düzgün dağılımlı tersinir bir $r$ için $y$'yi $r^e$ ile çarpın.
2. $\delta$'nın altında bir hata olasılığı için $t$ ne kadar büyük olmalıdır?
3. Bunun, sabit bir anahtar için RSA probleminin ya neredeyse bütün $y$'ler için zor ya da bütün $y$'ler için kolay olduğunu neden gösterdiğini açıklayın.
:::

::: exercise exr:rsac-sieve-step {level=3}
@alg:rsac-quadratic-sieve algoritmasının son adımlarını $N = 1\,607\,329$ üzerinde $B = 13$ ile çalıştırın; demek ki $s = \lfloor \sqrt N \rfloor = 1267$'dir.

1. Çarpan tabanını bulun.
2. $x = 1268, \ldots, 1327$ için bağıntılardan beşi şunlardır:
$$ \begin{aligned} Q(1268) &= 495, & Q(1273) &= 13200, & Q(1279) &= 28512, \\ Q(1313) &= 116640, & Q(1327) &= 153600 . \end{aligned} $$
Bu değerleri çarpan tabanı üzerinde çarpanlara ayırın ve 2 modülüne göre vektörlerini yazın.
3. Bu beş bağıntının, vektörlerinin toplamı sıfır olan boş olmayan bütün $S$ kümelerini $\mathbb{F}_2$ üzerinde Gauss yok etmesiyle bulun.
4. Her küme için adım 8'deki gibi $X$ ve $Y$'yi ve $\gcd(X - Y, N)$'yi hesaplayın. Hangi kümeler $N$'nin bir çarpanını verir?
5. Aynı aralıkta $Q(1295) = 69\,696 = 264^2$'dir. Bu bağıntı tek başına ne verir ve neden?
:::

::: exercise exr:rsac-partial-message {level=4 source=coppersmith1997}
$(N, e)$, $e = 3$ olan bir RSA anahtarı olsun ve @prop:rsac-coppersmith önermesini bir araç olarak kullanın.

1. Mesaj, $m_0$ bilinmek ve $0 \le x_0 < N^{1/3 - \epsilon}$ olmak üzere $m = m_0 + x_0$'dır. Saldırganın $x_0$'ı $c = m^3 \bmod N$'den, $\log N$ ve $1/\epsilon$ cinsinden polinom zamanda bulduğunu gösterin.
2. Şimdi bilinmeyen parça ortadadır: $A$ bilinmek ve $0 \le x_0 < N^{1/3 - \epsilon}$ olmak üzere $m = A + 2^j x_0$. Polinomu monik yapın ve saldırıyı tamamlayın.
3. Bu, altında $m$'yi $m^3$'ten bulmanın zor olduğu RSA varsayımıyla neden çelişmez?
4. $e = 65\,537$ ile aynı yöntem 2048 bitlik $N$ için kaç bilinmeyen bit bulur?
:::

::: exercise exr:rsac-bleichenbacher {level=4 source=bleichenbacher1998}
@alg:rsac-bleichenbacher saldırısı [@bleichenbacher1998], eksiksiz olarak. $N$, $k \ge 12$ baytlık olsun ve $B = 256^{k-2}$ olsun, böylece $N \ge 256 B$'dir. $c = m^e \bmod N$ şifreli metni dürüsttür, bu yüzden $2B \le m < 3B$ ve $s_0 = 1$'dir.

1. $2 \le s \le N/(3B)$ olan hiçbir $s$'nin $c\,s^e \bmod N$'yi uygun yapmadığını gösterin.
2. $m$'nin her $M_i$'nin bir aralığında bulunduğunu ve algoritmanın durursa $m$'yi döndürdüğünü ispatlayın.
3. $M_i$'nin her aralığının en çok $\lfloor (B-1)/s_i \rfloor + 1$ tam sayı içerdiğini ve adım 2c'nin $s_i \ge 2s_{i-1} - 1$ verdiğini gösterin. $t+1, \ldots, t+j$ adımlarının hepsinin adım 2c'yi kullandığını varsayalım. $M_{t+j}$'nin her aralığının tek bir sayı olması için $j$ ne kadar büyük olmalıdır?
4. $M_{i-1}$ tek bir $[a, b]$ aralığı olsun. Adım 3'te $r$'nin en çok $\lfloor (s_i (b - a) + B - 1)/N \rfloor + 1$ değeri olduğunu gösterin. Bu, $i = 1$ için ne verir?
5. Sezgisel modeli kullanın: $ms \bmod N$, $N$ modülünde düzgün dağılır ve penceredeki bir sayının son $k - 2$ baytı düzgün dağılır. Penceredeki bir sayının $p = (255/256)^8 (1 - (255/256)^{k-10})$ olasılıkla iyi biçimli bir blok olduğunu gösterin. $p$'yi $k = 32$ ve $k = 128$ için hesaplayın. $N/B = 53\,164$ ve $k = 32$ ise, ayrıca $N/B = 2^{16}$ ve $k = 128$ ise adım 2a ortalama kaç sorgu gerektirir? @ex:rsac-bleichenbacher çalıştırması $s_1$ için 61 047 sorgu gerektirdi. Bu şaşırtıcı mıdır?
:::

::: exercise exr:rsac-order-compute {level=2 compute=true}
`rsa` paketinin `Order` ve `FactorWithOrder` fonksiyonları @alg:rsac-order-factoring algoritmasına aittir. $N = 1\,032\,247$ için, @ex:rsac-order-factoring içindeki gibi, 2'nin mertebesini ve verdiği çarpanları bulun. Sonra aynısını $a = 3$ ve $a = 6$ için yapın. Her durumda $\gcd(a^{r/2} - 1, N)$'den hangi çarpan gelir ve her mertebe araması kaç çarpma yapar?
:::

::: exercise exr:rsac-lean {level=2 lean=true}
@lem:rsac-carmichael, bir asal modülündeki tek bir olguya dayanır: $ed = (p - 1)k + 1$ ise $\mathbb{Z}/p\mathbb{Z}$ içindeki her $x$ için $x^{ed} = x$'tir. Onu Lean'de, `ZMod p`'nin tersinir bir $a \ne 0$ elemanı için Fermat'nın küçük teoremi olan `ZMod.pow_card_sub_one_eq_one` ile ispatlayın. $x = 0$'ı ayrıca ele alın.

```lean
example (p : ℕ) [Fact p.Prime] (e d k : ℕ) (h : e * d = (p - 1) * k + 1) (x : ZMod p) :
    x ^ (e * d) = x := by
  sorry
```
:::
