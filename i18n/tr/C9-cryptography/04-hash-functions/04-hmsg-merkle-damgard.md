---
title: Merkle-Damgård yapısı
source: content/C9-cryptography/04-hash-functions/04-hmsg-merkle-damgard.md
source_hash: "6dc1af6a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir sıkıştırma fonksiyonu, sabit tek bir uzunluktaki girdilerin daha kısa çıktılar olan özetlerini alır. 1989'da Merkle ve Damgård, birbirinden bağımsız olarak, böyle bir fonksiyonla herhangi uzunluktaki metinlerin özetinin çakışma direnci korunacak biçimde nasıl alınacağını gösterdiler [@merkle1989; @damgard1989]. MD5, SHA-1 ve SHA-256'nın hepsi bu yolla kurulmuştur. Yapıyı ifade etmek kolaydır ve ispatı kısadır. Her kullanıcının bilmesi gereken bir zayıflığı da vardır: uzunluk uzatma.

$(\mathrm{Gen}, h)$ bir sıkıştırma fonksiyonu olsun: bir $s$ anahtarı için $h^s$ fonksiyonu $n + b$ biti $n$ bite gönderir. Girdisini, $n$ bitlik bir zincir değeri ve ardından $b$ bitlik bir blok olarak okuruz. $h$ için çakışma direnci, girdileri $n + b$ bite kısıtlanmış hâliyle @def:hmsg-collision-resistant anlamına gelir.

::: definition def:hmsg-merkle-damgard (Merkle-Damgård yapısı)
$h^s : \{0,1\}^{n+b} \to \{0,1\}^n$, anahtarı $s$ olan bir sıkıştırma fonksiyonu ve $\mathrm{IV}$, $n$ bitlik sabit bir kelime olsun. $L < 2^b$ bitlik bir $x$ girdisi için, uzunluğu $b$'nin bir katı yapan en az sayıda sıfır bitini sona ekleyin ve sonucu $b$ bitlik $x_1, \ldots, x_B$ bloklarına ayırın. $x_{B+1}$, $b$ bitle yazılmış $L$ sayısı olsun. $z_0 = \mathrm{IV}$ alın ve şunu tanımlayın:
$$ z_i = h^s(z_{i-1} \,\|\, x_i) \qquad \text{şu değerler için: } i = 1, \ldots, B+1 . $$ {#eq:hmsg-chain}
Çıktı $H^s(x) = z_{B+1}$'dir. $H$ fonksiyonuna, $h$'den elde edilen **Merkle-Damgård yapısı** (Merkle-Damgård construction) denir; $z_0, \ldots, z_{B+1}$ değerleri onun zincir değerleri, $x_{B+1}$ ise uzunluk bloğudur.
:::

Uzunluk bloğu, Kısım 4.2'deki polinom kodlarında uzunluğu tutan blokla aynı görevi yapar: farklı uzunluktaki girdilerin bilinen bir yerde farklı olmasını sağlar.

::: theorem thm:hmsg-merkle-damgard (Merkle ve Damgård)
$(\mathrm{Gen}, h)$ sıkıştırma fonksiyonu çakışmaya dirençliyse, $(\mathrm{Gen}, H)$ Merkle-Damgård yapısı $2^b$ bitten kısa girdiler üzerinde çakışmaya dirençlidir. Kesin biçimiyle, $H^s$'nin $B + 1$ ve $B' + 1$ zincir adımlı bir çakışması, $h^s$'nin en çok $B + B' + 2$ hesaplamasıyla $h^s$'nin bir çakışmasını verir.
:::

::: proof
$\mathcal{A}$, $H$'ye karşı verimli bir saldırgan olsun. $h$'ye karşı saldırgan olan $\mathcal{B}$, $s$'yi alır, $\mathcal{A}$'yı $s$ üzerinde çalıştırır ve iki kelime, $x$ ve $x'$ alır. Bunların $H^s$'nin bir çakışması olduğunu varsayalım. O zaman $\mathcal{B}$, @eq:hmsg-chain ile verilen iki zinciri hesaplar; $x$ için $L$, $B$, $x_i$ ve $z_i$, $x'$ için $L'$, $B'$, $x'_i$ ve $z'_i$ yazılsın. Adımların girdileri için $I_i = z_{i-1} \| x_i$ ve $I'_i = z'_{i-1} \| x'_i$ yazın. Bu girdilerden ikisinin $h^s$'nin bir çakışması olduğunu gösteriyoruz.

$L \ne L'$ ise $x_{B+1}$ ve $x'_{B'+1}$ uzunluk blokları farklıdır, bu yüzden $I_{B+1} \ne I'_{B'+1}$ olur. Ama $h^s(I_{B+1}) = H^s(x) = H^s(x') = h^s(I'_{B'+1})$'dir, demek ki bu, $h^s$'nin bir çakışmasıdır.

$L = L'$ ise $B = B'$'dür ve dolgulu girdilerin uzunluğu aynıdır. $x \ne x'$ olduğu için en az bir bitte farklıdırlar, bu yüzden bir $i \le B$ için $x_i \ne x'_i$, dolayısıyla $I_i \ne I'_i$ olur. $j$, $1, \ldots, B + 1$ içinde $I_j \ne I'_j$ olan en büyük indis olsun. $j = B + 1$ ise $h^s(I_j) = H^s(x) = H^s(x') = h^s(I'_j)$ olur. $j \le B$ ise $I_{j+1} = I'_{j+1}$'dir. Bu girdilerin ilk $n$ biti $z_j$ ve $z'_j$'dür, bu yüzden $h^s(I_j) = z_j = z'_j = h^s(I'_j)$ olur. İki durumda da $I_j$ ve $I'_j$, $h^s$'nin bir çakışmasıdır.

Demek ki $\mathcal{A}$ her kazandığında $\mathcal{B}$ de kazanır. $\mathcal{A}$ verimli olduğu için $x$ ve $x'$'nün uzunlukları $\lambda$ cinsinden polinomdur, bu yüzden $\mathcal{B}$ de verimlidir: $h^s$'nin $B + B' + 2$ hesaplamasını ve biraz kayıt tutma işini ekler. $\mathcal{A}$ ihmal edilebilir olmayan bir olasılıkla kazansaydı $\mathcal{B}$ de öyle kazanırdı ve $h$ çakışmaya dirençli olmazdı.
:::

@fig:hmsg-merkle-damgard, ispattaki $j \le B$ durumunu üçer blokluk iki girdi için gösterir. Arama, sondan geriye doğru, girdileri farklı olan son adıma gider ve $h^s$'nin çakışmasını orada bulur.

::: figure fig:hmsg-merkle-damgard {fig=c9-hmsg-merkle-damgard width=0.95}
Her biri üç bloklu ve uzunlukları aynı $L$ olan $x$ ve $x'$ girdilerinin zincirleri. Üçüncü adımlar farklı girdiler alır ama aynı $z_3 = z'_3$ zincir değerini verir, bu yüzden son adımlar aynı girdiyi alır ve $H(x) = H(x')$ olur. @thm:hmsg-merkle-damgard teoreminin ispatı, sondan geriye doğru, girdileri farklı olan son adıma, burada boyalı üçüncü adıma yürür ve $h$'nin bir çakışmasını orada bulur.
:::

$L \ne L'$ durumu uzunluk bloğunu gerektirir. O olmasaydı, birinin $h^s(\mathrm{IV} \| u) = \mathrm{IV}$ olan bir $u$ bloğu bildiğini varsayalım. O zaman tam bloklardan oluşan her $x$ girdisinin değeri $u \| x$'inkiyle aynıdır, ama $H^s$'nin bu çakışmasının $h^s$'nin bir çakışmasından gelmesi gerekmez. @exr:hmsg-suffix-free, ispatın, hiçbir dolgulu girdinin bir başkasının son parçası olmadığı her dolgu için işlediğini gösterir.

## SHA-256

FIPS 180-4'ün SHA-256'sı, $n = 256$ ve $b = 512$ olan anahtarsız bir Merkle-Damgård fonksiyonudur [@fips180, Kısım 5 ve 6.2]. Dolgusu, yer olduğunda uzunluğu son bloğa koyar. $L < 2^{64}$ bitlik bir mesajın sonuna 1 bitini, sonra $L + 1 + k \equiv 448 \pmod{512}$ olan en küçük $k \ge 0$ sayısı kadar sıfır bitini, sonra da 64 bitle yazılmış $L$'yi ekler. @thm:hmsg-merkle-damgard teoreminin ispatı bu dolgu için de işler. $L \ne L'$ ise son blokların son 64 biti farklıdır. $L = L'$ ise iki dolgulu mesajın uzunluğu aynıdır ve en az bir blokta farklıdırlar.

::: example ex:hmsg-sha256-padding (Kısa bir metnin dolgusu)
`abc` metninin baytları onaltılık düzende `61 62 63`'tür, bu yüzden $L = 24$ olur. Dolgu, 1 bitini ve yedi sıfır bitini tutan `80` baytını, sonra 52 sıfır baytını, sonra da $24$'ü `00 00 00 00 00 00 00 18` sekiz baytı olarak ekler. Sonuç 64 baytlık tek bir bloktur, bu yüzden SHA-256 sıkıştırma fonksiyonunu $\mathrm{IV}$'den başlayarak bir kez çağırır. Değer şu 256 bittir:
$$ \mathtt{ba7816bf\ 8f01cfea\ 414140de\ 5dae2223\ b00361a3\ 96177a9c\ b410ff61\ f20015ad} . $$
55 baytlık bir metin hâlâ tek bir bloğa sığar, ama 56 baytlık bir metin iki blok gerektirir, çünkü $56 + 1 + 8 > 64$'tür.
:::

Sıkıştırma fonksiyonu 32 bitlik sekiz kelime üzerinde çalışır. @alg:hmsg-sha256 içinde $+$ işareti $2^{32}$ modülüne göre toplamadır, $\mathrm{ROTR}^r$ bir kelimeyi $r$ yer sağa döndürür, $\mathrm{SHR}^r$ ise onu, soldan sıfırlar girecek biçimde $r$ yer sağa kaydırır. $h$ harfi burada sıkıştırma fonksiyonu değil, sekiz çalışma kelimesinden biridir.

::: algorithm alg:hmsg-sha256 (SHA-256)
1. $L < 2^{64}$ bitlik bir mesaj verilsin; ona yukarıdaki gibi dolgu ekleyin ve onu 512 bitlik $M^{(1)}, \ldots, M^{(N)}$ bloklarına ayırın; $(H_0, \ldots, H_7)$ zincir değeri olarak $\mathrm{IV}$'nin sekiz kelimesini alın
2. sırayla her blok için: bloğu $W_0, \ldots, W_{15}$ kelimelerine ayırın ve $t = 16, \ldots, 63$ için $W_t = \sigma_1(W_{t-2}) + W_{t-7} + \sigma_0(W_{t-15}) + W_{t-16}$ olsun
3. $(a, b, c, d, e, f, g, h) = (H_0, \ldots, H_7)$ alın
4. $t = 0, \ldots, 63$ için: $T_1 = h + \Sigma_1(e) + \mathrm{Ch}(e, f, g) + K_t + W_t$ ve $T_2 = \Sigma_0(a) + \mathrm{Maj}(a, b, c)$ olsun ve $(a, b, c, d, e, f, g, h)$ yerine $(T_1 + T_2, a, b, c, d + T_1, e, f, g)$ koyun
5. $a, b, \ldots, h$'yi kelime kelime $H_0, H_1, \ldots, H_7$'ye ekleyin ve sonraki blokla adım 2'ye gidin
6. $H_0 \| H_1 \| \cdots \| H_7$ döndürün
:::

Turların fonksiyonları kelimelere bit bit etki eder [@fips180, Kısım 4.1.2]:
$$ \begin{aligned} \mathrm{Ch}(e, f, g) &= (e \wedge f) \oplus (\neg e \wedge g), \\ \mathrm{Maj}(a, b, c) &= (a \wedge b) \oplus (a \wedge c) \oplus (b \wedge c), \\ \Sigma_0(a) &= \mathrm{ROTR}^{2}(a) \oplus \mathrm{ROTR}^{13}(a) \oplus \mathrm{ROTR}^{22}(a), \\ \Sigma_1(e) &= \mathrm{ROTR}^{6}(e) \oplus \mathrm{ROTR}^{11}(e) \oplus \mathrm{ROTR}^{25}(e), \\ \sigma_0(x) &= \mathrm{ROTR}^{7}(x) \oplus \mathrm{ROTR}^{18}(x) \oplus \mathrm{SHR}^{3}(x), \\ \sigma_1(x) &= \mathrm{ROTR}^{17}(x) \oplus \mathrm{ROTR}^{19}(x) \oplus \mathrm{SHR}^{10}(x) . \end{aligned} $$
Her bit için $\mathrm{Ch}$, $e$'nin 1 olduğu yerde $f$'nin bitini, $e$'nin 0 olduğu yerde $g$'nin bitini alır; $\mathrm{Maj}$ ise üç bitin çoğunluğunu alır. $\mathrm{IV}$'nin kelimeleri, ilk sekiz asalın kareköklerinin kesirli kısımlarının ilk 32 bitidir. $K_0, \ldots, K_{63}$ sabitleri aynı yolla ilk 64 asalın küpköklerinden gelir [@fips180, Kısım 4.2.2 ve 5.3.3]. Böyle sabitleri herkes kontrol edebilir, demek ki tasarımcıların onları seçme özgürlüğü azdı.

Adım 2-5 sıkıştırma fonksiyonudur. Turları, anahtarı mesaj bloğundan gelen ve açık metni zincir değeri olan bir blok şifre gibi davranır. Adım 5 eski zincir değerini sonuca ekler; böylece kimse turları geriye doğru çalıştırarak sıkıştırma fonksiyonunun tersini alamaz. Bir blok şifreden kurulan bu biçimdeki bir sıkıştırma fonksiyonu Davies-Meyer yapısıdır [@katzlindell2020, Bölüm 7]. `examples/C9/hashing` paketinin `Compress` fonksiyonu adım 2-5'i yürütür. Pakette dolgu ve fonksiyonun tamamı da vardır; testleri onu 1000 rastgele metinde Go'nun `crypto/sha256` paketiyle karşılaştırır.

```go file=examples/C9/hashing/sha256.go region=sha256
// Compress is the compression function of SHA-256: it mixes one block of 64
// bytes into the chain value h with 64 rounds, and adds the old value.
func Compress(h *[8]uint32, block []byte) {
    var w [64]uint32
    for t := 0; t < 16; t++ {
        w[t] = binary.BigEndian.Uint32(block[4*t:])
    }
    for t := 16; t < 64; t++ {
        s0 := bits.RotateLeft32(w[t-15], -7) ^ bits.RotateLeft32(w[t-15], -18) ^ w[t-15]>>3
        s1 := bits.RotateLeft32(w[t-2], -17) ^ bits.RotateLeft32(w[t-2], -19) ^ w[t-2]>>10
        w[t] = s1 + w[t-7] + s0 + w[t-16]
    }
    a, b, c, d, e, f, g, hh := h[0], h[1], h[2], h[3], h[4], h[5], h[6], h[7]
    for t := 0; t < 64; t++ {
        S1 := bits.RotateLeft32(e, -6) ^ bits.RotateLeft32(e, -11) ^ bits.RotateLeft32(e, -25)
        ch := e&f ^ ^e&g
        t1 := hh + S1 + ch + k[t] + w[t]
        S0 := bits.RotateLeft32(a, -2) ^ bits.RotateLeft32(a, -13) ^ bits.RotateLeft32(a, -22)
        maj := a&b ^ a&c ^ b&c
        t2 := S0 + maj
        a, b, c, d, e, f, g, hh = t1+t2, a, b, c, d+t1, e, f, g
    }
    h[0] += a
    h[1] += b
    h[2] += c
    h[3] += d
    h[4] += e
    h[5] += f
    h[6] += g
    h[7] += hh
}
```

## Uzunluk uzatma

Bir Merkle-Damgård fonksiyonunun çıktısı son zincir değeridir ve zincir oradan devam edebilir. Bu yüzden $H^s(x)$'i ve $x$'in uzunluğunu bilen herkes, $x$ ile başlayan daha uzun girdilerin özetini $x$'i bilmeden alabilir. $L$ bitlik bir $x$ girdisi için, @def:hmsg-merkle-damgard tanımının $x$'in sonuna eklediği sıfır bitlerini ve uzunluk bloğunu $\mathrm{pad}(L)$ ile gösterin. O zaman $x \| \mathrm{pad}(L)$, $x_1, \ldots, x_{B+1}$ bloklarının oluşturduğu kelimedir.

::: proposition prop:hmsg-length-extension (Uzunluk uzatma)
$H$, $h$'den elde edilen Merkle-Damgård yapısı olsun. $s$'yi, $H^s(x)$ değerini, $x$'in $L$ uzunluğunu ve bir $y$ kelimesini alan ve, bu girdi $2^b$ bitten kısa olduğu sürece, $H^s(x \,\|\, \mathrm{pad}(L) \,\|\, y)$ değerini veren verimli bir algoritma vardır. Algoritma $x$'i kullanmaz.
:::

::: proof
$x' = x \| \mathrm{pad}(L) \| y$ olsun. $x$'in bloklarının $B$ sayısı $L$'den bulunur ve $x'$ kelimesi $L' = (B + 1)b + \lvert y \rvert$ bitliktir. $(B + 1)b$, $b$'nin bir katı olduğu için $x'$'nün ilk $B + 1$ bloğu $x_1, \ldots, x_{B+1}$'dir. Diğer bloklar, sıfırlarla doldurulmuş $y$'nin $y_1, \ldots, y_C$ blokları ve sonra $L'$'nün uzunluk bloğudur. $x'$'nün zincirinin ilk $B + 1$ adımı $x$'inkilerdir, bu yüzden bunlardan sonraki zincir değeri $z_{B+1} = H^s(x)$'tir. Algoritma bu değerden başlar ve @eq:hmsg-chain zincirinin kalan $C + 1$ adımını hesaplar; bu adımlar yalnızca $s$, $y$ ve $L'$'yü kullanır.
:::

Bunun kodlara karşı kullanılmasına **uzunluk uzatma saldırısı** (length extension attack) denir; aşağıdaki uyarı bunu gösterir.

::: pitfall pit:hmsg-secret-prefix (Gizli bir önek kod değildir)
Bir blokluk bir $k$ anahtarı ve bir $H$ Merkle-Damgård fonksiyonu için $\mathrm{Mac}_k(m) = H(k \| m)$ olsun. Bir saldırgan tek bir $m$ mesajının $t$ etiketini sorar ve herhangi bir $y$ kelimesi seçer. $m' = m \| \mathrm{pad}(b + \lvert m \rvert) \| y$ mesajını ve @prop:hmsg-length-extension algoritmasının $t$'den hesapladığı etiketi verir. $k \| m' = (k \| m) \| \mathrm{pad}(b + \lvert m \rvert) \| y$ olduğu için bu, $m'$'nün doğru etiketidir ve $m'$, $m$ değildir. Demek ki $h$ ne kadar güçlü olursa olsun kod varoluşsal olarak taklit edilemez değildir (@def:hmsg-unforgeable): tek bir sorgu yeter ve taklit her zaman başarılı olur. SHA-256 ve MD5'te bu zayıflık vardır. FIPS 180-4'ün SHA-512/256 fonksiyonundaki gibi kısaltılmış bir çıktı, son zincir değerinin bir kısmını gizler ve o zaman uzatma, eksik bitleri tahmin etmek zorundadır.
:::

$H(m \| k)$ sırası bu saldırıyı durdurur, ama başka bir kusuru vardır. Kısım 4.3'teki doğum günü saldırısı, $u \mapsto h(\mathrm{IV} \| u)$ dönüşümüne uygulandığında, bir adımdan sonra zincir değerleri aynı olan iki $m \ne m'$ bloğunu yaklaşık $2^{n/2}$ hesaplamayla ve anahtar olmadan bulur. O zaman $m \| k$ ve $m' \| k$ zincirlerinin geri kalanı aynıdır, bu yüzden her $k$ anahtarı için $H(m \| k) = H(m' \| k)$ olur ve $m$'nin etiketi $m'$'nün de etiketidir. Demek ki bu kodun en çok $n/2$ bit güvenliği vardır, MD5 için ise hiç güvenliği yoktur. Kısım 4.5'teki HMAC, türetilmiş iki anahtarla iki kez özet alır ve iki kusurdan da kaçınır. @exr:hmsg-length-extension uzatmayı SHA-256'nın kendisi için gerçekleştirir.

Bütün sayıların küçük olduğu oyuncak bir özette saldırıyı izlemek kolaydır.

::: example ex:hmsg-length-extension (Oyuncak bir özette uzunluk uzatma)
Oyuncak özetin blokları ve zincir değerleri $\mathbb{Z}_{1019}$ içindedir, sıkıştırma fonksiyonu $h(z, x) = (z + x)^3 + z \bmod 1019$, başlangıç değeri $\mathrm{IV} = 1$ ve uzunluk bloğu blokların sayısıdır. Bilerek kırık yapılmıştır. $3$, $1018$ ile aralarında asal olduğu için küp alma $\mathbb{Z}_{1019}$'un birebir örten bir dönüşümüdür; bu yüzden bütün $z$, $x$ ve $z'$ için $(z' + x')^3 = (z + x)^3 + z - z'$ denkleminin bir $x'$ çözümü vardır ve $h$'nin çakışmalarını bulmak kolaydır. $k = 345$ anahtarı ve $m = (3, 141)$ mesajı ile $H(k \| m)$ kodunu alın. $345, 3, 141$ bloklarının ve $3$ uzunluk bloğunun zinciri şudur:
$$ z_1 = h(1, 345) = 406, \quad z_2 = h(406, 3) = 637, \quad z_3 = h(637, 141) = 100, \quad z_4 = h(100, 3) = 459 , $$
bu yüzden $m$'nin etiketi $459$'dur. Saldırgan $m$'yi ve $459$'u görür ama $k$'yi görmez. $500$ bloğunu ekler. $m' = (3, 141, 3, 500)$ mesajı, önünde anahtarla birlikte $345, 3, 141, 3, 500$ beş bloğunu verir; bu yüzden $k \| m'$ zinciri dört adımdan sonra $459$'dan geçer ve $5$ uzunluk bloğuyla biter. Etiketi şudur:
$$ h(h(459, 500), 5) = h(487, 5) = 350 . $$
Anahtarla yapılan doğrudan bir hesap da aynı $350$ değerini verir. @fig:hmsg-length-extension iki zinciri tek bir zincir olarak gösterir.
:::

::: figure fig:hmsg-length-extension {fig=c9-hmsg-length-extension width=0.95}
@ex:hmsg-length-extension içindeki $H(k \| m)$ kodu için oyuncak özetin zinciri. Anahtarın sahibi, 1 başlangıç değerinden 459 etiketine kadar ilk dört adımı hesaplar. Saldırgan $k$'yi bilmez. 459'dan başlar, 500 bloğu ve 5 uzunluk bloğuyla boyalı iki adımı hesaplar ve $(3, 141, 3, 500)$ mesajının 350 etiketini elde eder.
:::

Zincirin başka zayıflıkları da vardır. Joux, ortak bir değere sahip $2^r$ girdinin $h$'ye yapılan yalnızca $r$ doğum günü saldırısına, yani yaklaşık $r \cdot 2^{n/2}$ hesaplamaya mal olduğunu gösterdi; bu, rastgele bir fonksiyon için gerekenden çok daha azdır [@joux2004b]. @exr:hmsg-joux bunu ayrıntısıyla işler ve bir sonuç çıkarır: böyle iki fonksiyonun çıktılarını yan yana koymak, ikisinden güçlü olanın gücünden pek fazlasını vermez.

::: check chk:hmsg-merkle-damgard
1. SHA-256, 100 baytlık bir metinde sıkıştırma fonksiyonunu kaç kez çağırır?
2. @thm:hmsg-merkle-damgard teoreminin ispatında, $I_{j+1} = I'_{j+1}$ olduğunda $z_j$ ve $z'_j$ zincir değerleri neden aynıdır?
3. @ex:hmsg-length-extension içinde, elinizdeki tek veri $459$ etiketi iken $(3, 141, 3, 500, 7)$ mesajının etiketini hesaplayın.
:::
