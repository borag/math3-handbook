---
title: Tek yönlü fonksiyonlardan imzalar
source: content/C9-cryptography/08-digital-signatures/02-dsig-one-time.md
source_hash: "d1d9b671"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kullanımdaki imza şemalarının çoğu cebirin ya da sayı teorisinin zor bir problemine dayanır: çarpanlara ayırma, ayrık logaritmalar ya da kafesler üzerindeki bir problem. Lamport 1979'da bir imzanın çok daha azını gerektirdiğini gösterdi [@lamport1979]. Tek yönlü bir fonksiyon yeter ve SHA-256 gibi bir özet fonksiyonunun böyle olduğuna inanılır. Bedeli boyuttur ve ilk aşamada yalnızca tek bir mesaj imzalayan bir anahtardır.

## Lamport şeması

Tek bir mesaj imzalayan bir şema, @def:dsig-unforgeable içindeki oyuna en çok bir sorguyla direnmelidir. Böyle bir şemaya tek seferlik taklit edilemez deriz.

::: definition def:dsig-lamport (Lamport imzası)
$f$, $n = n(\lambda)$ olmak üzere $\{0,1\}^n$ üzerinde bir fonksiyon, $\ell$ de mesajların uzunluğu olsun. **Lamport imzası** (Lamport signature) şeması şöyledir.

1. $\mathrm{Gen}(1^\lambda)$, $1 \le i \le \ell$ ve $b \in \{0,1\}$ için $2\ell$ tane bağımsız ve düzgün dağılımlı $x_{i,b} \in \{0,1\}^n$ kelimesi çeker. $y_{i,b} = f(x_{i,b})$ değerlerini hesaplar ve $pk = (y_{i,b})_{i,b}$ ile $sk = (x_{i,b})_{i,b}$ döndürür.
2. $\mathrm{Sign}_{sk}(m)$, $m = m_1 \cdots m_\ell \in \{0,1\}^\ell$ için $\sigma = (x_{1, m_1}, \dots, x_{\ell, m_\ell})$ döndürür.
3. $\mathrm{Vrfy}_{pk}(m, \sigma)$, her $i$ için $f(\sigma_i) = y_{i, m_i}$ ise 1 döndürür.
:::

Anahtarlar, iki satırı ve $\ell$ sütunu olan bir ızgara oluşturur. İmza her sütunda bir değeri açar: mesaj bitinin satırındaki değeri. @fig:dsig-lamport bunu üç bit için gösterir.

::: figure fig:dsig-lamport {fig=c9-dsig-lamport width=0.86}
$\ell = 3$ ve $f(x) = 4^x \bmod 2039$ için Lamport şemasının anahtarları. Her kutuda gizli bir $x_{i,b}$ ve altında açık $y_{i,b}$ değeri bulunur. $101$ mesajı boyalı kutuları açar. $i$ numaralı bitte farklı olan ikinci bir mesaj, $i$ sütununun diğer kutusunu gerektirirdi.
:::

::: example ex:dsig-lamport-three (Üç bitin bir Lamport imzası)
$0, \dots, 1018$ üsleri üzerinde $f(x) = 4^x \bmod 2039$ alın. 1019 elemanlı bir grup için bu fonksiyonun tersini bulmak kolaydır, ama sayılar elle kontrol edilebilir. Gizli anahtar şudur:
$$ (x_{1,0}, x_{1,1}) = (233, 380), \quad (x_{2,0}, x_{2,1}) = (986, 385), \quad (x_{3,0}, x_{3,1}) = (130, 198), $$
açık anahtar da şudur:
$$ (y_{1,0}, y_{1,1}) = (1788, 858), \quad (y_{2,0}, y_{2,1}) = (1771, 1822), \quad (y_{3,0}, y_{3,1}) = (404, 636). $$
$m = 101$ için imza $\sigma = (x_{1,1}, x_{2,0}, x_{3,1}) = (380, 986, 198)$'dir. Doğrulama $4^{380} \bmod 2039 = 858 = y_{1,1}$, $4^{986} \bmod 2039 = 1771 = y_{2,0}$ ve $4^{198} \bmod 2039 = 636 = y_{3,1}$ değerlerini hesaplar.
:::

::: theorem thm:dsig-lamport (Lamport şeması tek seferlik taklit edilemezdir)
$\mathcal{A}$, Lamport şemasına karşı en çok bir sorgu yapan bir saldırgan olsun. Süresi yaklaşık $\mathcal{A}$'nınki kadar olan öyle bir $\mathcal{B}$ algoritması vardır ki düzgün dağılımlı bir $x \in \{0,1\}^n$ için $y = f(x)$ alır ve en az $\mathrm{Adv}(\mathcal{A})/(2\ell)$ olasılıkla $f(x') = y$ olan bir $x'$ döndürür. Demek ki $f$ tek yönlüyse şema tek seferlik taklit edilemezdir.
:::

::: proof
$\mathcal{B}$ algoritması $y$'yi alır. Izgaranın $2\ell$ yerinden düzgün dağılımla bir $(i^*, b^*)$ yeri çeker. Diğer her yer için, $\mathrm{Gen}$ gibi, $x_{i,b}$ çeker ve $y_{i,b} = f(x_{i,b})$ hesaplar; ayrıca $y_{i^*, b^*} = y$ alır. Bu açık anahtarı $\mathcal{A}$'ya verir. $y$ değeri, diğer bütün $y_{i,b}$ değerleri gibi, düzgün dağılımlı bir kelimenin $f$ altındaki değeridir. Bu yüzden açık anahtarın dağılımı tam olarak gerçek oyundaki dağılımdır ve $(i^*, b^*)$ hakkında hiçbir şey söylemez.

$\mathcal{A}$, $m$ için bir imza isterse, $m_{i^*} = b^*$ olmadıkça $\mathcal{B}$ gereken bütün değerleri bilir. $m_{i^*} = b^*$ durumunda $\mathcal{B}$ durur ve başarısız olur. Aksi hâlde imzalayanın vereceği cevabı verir. $\mathcal{A}$, $(m^*, \sigma^*)$ döndürdüğünde $\mathcal{B}$ algoritması $\sigma^*_{i^*}$ döndürür.

Başarı olasılığını sınırlamak için, aynı rastgele seçimlerle oynanan gerçek oyunla karşılaştırın. $W$, $\mathcal{A}$'nın kazanması olayı olsun. $W$ üzerinde $m^* \ne m$'dir, bu yüzden $m^*_j \ne m_j$ olan bir ilk $j$ yeri vardır; sorgu yoksa $j = 1$ olsun. $(j, m^*_j)$ ikilisi, $\mathcal{A}$'nın gerçek oyundaki görünümünün bir fonksiyonudur ve o görünüm $(i^*, b^*)$ ikilisinden bağımsızdır. $W$'nin gerçekleştiğini, $i^* = j$ ve $b^* = m^*_j$ olduğunu varsayalım. O zaman $m_{i^*} \ne b^*$'dır, bu yüzden $\mathcal{B}$ durmaz ve $\mathcal{A}$ tam olarak gerçek oyunu görür. Çıktısı geçerlidir, bu yüzden $f(\sigma^*_{j}) = y_{j, m^*_j} = y$ olur ve $\mathcal{B}$ başarılı olur. Buradan şu çıkar:
$$ \Pr[\mathcal{B} \text{ başarılı olur}] \ge \Pr[W \wedge i^* = j \wedge b^* = m^*_j] = \Pr[W] \cdot \frac{1}{2\ell} . $$
$\sigma^*_{j}$ çıktısının, meydan okumanın elde edildiği $x$ kelimesi olması gerekmez; her ters görüntü sayılır.
:::

256 bitlik bir özet fonksiyonuyla, @thm:dsig-hash-and-sign içindeki gibi önce mesajın $\ell = 256$ bitlik özeti alınır ve $f$, 32 baytı 32 bayta gönderir. O zaman bir açık anahtar $2 \cdot 256 \cdot 32 = 16\,384$ bayt, bir imza $256 \cdot 32 = 8192$ bayttır. Gizli anahtar kısa olabilir: $x_{i,b}$ değerleri, anahtarı kısa bir tohum olan bir sözde rastgele fonksiyondan (@def:owfn-prf) gelebilir.

Bir anahtar yalnızca tek bir mesajı imzalamalıdır. İkinci bir imza, iki mesajın farklı olduğu her sütunda ikinci bir kutuyu açar ve o zaman saldırgan iki imzayı karıştırabilir (@exr:dsig-lamport-two).

## Winternitz zincirleri

Winternitz, bugün **Winternitz imzası** (Winternitz signature) denen yöntemle, birkaç biti tek bir gizli değerle imzalamayı önerdi. Bir $w$ tabanını sabit tutun; genellikle $w = 16$'dır. Gizli bir $x$ değeri bir $x, f(x), f^2(x), \dots, f^{w-1}(x)$ zincirinin başıdır ve zincirin sonu herkese açıktır. Bir $a \in \{0, \dots, w - 1\}$ basamağı $f^{a}(x)$ noktasıyla imzalanır; doğrulayıcı $f$'yi $w - 1 - a$ kez daha uygular ve sonucu zincirin sonuyla karşılaştırır. Bir zincirde herkes ileri gidebilir, bu yüzden böyle imzalanan bir $a$ basamağı, daha büyük her basamak için de bir imza verir. Bunu bir sağlama toplamı engeller.

::: algorithm alg:dsig-winternitz (Winternitz imzası)
1. parametreler: bir $w$ tabanı, $n$ baytlık bir özet uzunluğu, $L_1 = \lceil 8n / \log_2 w \rceil$ ve $L_2 = \lfloor \log_2 (L_1 (w - 1)) / \log_2 w \rfloor + 1$, $L = L_1 + L_2$
2. anahtar: düzgün dağılımlı $L$ tane $x_1, \dots, x_L$ kelimesi çekin; açık anahtar, $1 \le i \le L$ için $y_i = f^{w-1}(x_i)$ değerlerinden oluşur
3. $m$'nin basamakları: $m$'nin özetini $w$ tabanında $L_1$ tane $a_1, \dots, a_{L_1}$ basamağıyla yazın
4. $\quad$ $C = \sum_{i=1}^{L_1} (w - 1 - a_i)$ sağlama toplamını hesaplayın ve $w$ tabanında $L_2$ tane $a_{L_1 + 1}, \dots, a_L$ basamağıyla yazın
5. imzalama: $1 \le i \le L$ için $\sigma_i = f^{a_i}(x_i)$ değerlerini döndürün
6. doğrulama: $1 \le i \le L$ için $f^{w - 1 - a_i}(\sigma_i) = y_i$ ise 1 döndürün
:::

Sağlama toplamı en çok $L_1 (w - 1)$'dir, bu yüzden $L_2$ basamağa sığar. $n = 32$ ve $w = 16$ için özet $L_1 = 64$ basamak verir, sağlama toplamı en çok $960$'tır ve $L_2 = 3$ basamak gerektirir; toplam $67$ zincir vardır. Bir imza $67 \cdot 32 = 2144$ bayttır; bu, Lamport şemasındaki boyutun yaklaşık dörtte biridir. Açık anahtarın yerine özeti konabilir. Bedeli süredir. Anahtar üretimi $f$'nin $67 \cdot 15 = 1005$ kez hesaplanmasına mal olur; imzalama ile doğrulama birlikte aynı maliyettedir, çünkü bir $a$ basamağı imzalamada $a$, doğrulamada $w - 1 - a$ adım gerektirir.

`signatures` paketi algoritmayı $w = 16$, $n = 32$ ve $f$ adımı olarak SHA-256 ile gerçekleştirir. @fig:dsig-winternitz zincirleri küçük bir taban için gösterir. Paketin testleri 67 zinciri ve 2144 baytlık boyutu kontrol eder. Ayrıca @prop:dsig-winternitz önermesini, birbirinden farklı iki özetten oluşan ve ikincisinin hiçbir basamağı birincisininkinden küçük olmayan 9800'den fazla çift üzerinde kontrol eder.

```go file=examples/C9/signatures/winternitz.go region=winternitz
// The parameters of the text: base w = 16 and hashes of n = 32 bytes, so
// the hash of a message has 64 digits and the checksum, at most 64*15 = 960,
// has 3 digits.
const (
    WotsW    = 16
    WotsN    = 32
    WotsLen1 = 64
    WotsLen2 = 3
    WotsLen  = WotsLen1 + WotsLen2
)

// Chain applies the step f = SHA-256 to x, steps times. Real schemes use a
// different step in each place of each chain; one hash keeps the lesson short.
func Chain(x [WotsN]byte, steps int) [WotsN]byte {
    for i := 0; i < steps; i++ {
        x = sha256.Sum256(x[:])
    }
    return x
}

// WotsDigits returns the digits that the hash h opens: its 64 digits in base
// 16, then the 3 digits of the checksum C = sum of (15 - a_i).
func WotsDigits(h [WotsN]byte) []int {
    d := make([]int, 0, WotsLen)
    for _, b := range h {
        d = append(d, int(b>>4), int(b&15))
    }
    c := 0
    for _, a := range d {
        c += WotsW - 1 - a
    }
    for i := WotsLen2 - 1; i >= 0; i-- {
        d = append(d, (c>>(4*i))&15)
    }
    return d
}

// WotsKey is a key pair: the starts and the ends of the 67 chains.
type WotsKey struct {
    Secret [WotsLen][WotsN]byte
    Public [WotsLen][WotsN]byte
}

// WotsKeyGen reads the starts of the chains from r and walks each chain to
// its end.
func WotsKeyGen(r io.Reader) (*WotsKey, error) {
    k := new(WotsKey)
    for i := range k.Secret {
        if _, err := io.ReadFull(r, k.Secret[i][:]); err != nil {
            return nil, err
        }
        k.Public[i] = Chain(k.Secret[i], WotsW-1)
    }
    return k, nil
}

// Sign opens the point f^a(x_i) in chain i for each digit a. A key may sign
// one message only.
func (k *WotsKey) Sign(msg []byte) [WotsLen][WotsN]byte {
    var sig [WotsLen][WotsN]byte
    for i, a := range WotsDigits(sha256.Sum256(msg)) {
        sig[i] = Chain(k.Secret[i], a)
    }
    return sig
}

// WotsVerify walks each opened point the remaining 15 - a steps and
// compares with the end of the chain.
func WotsVerify(pub *[WotsLen][WotsN]byte, msg []byte, sig *[WotsLen][WotsN]byte) bool {
    for i, a := range WotsDigits(sha256.Sum256(msg)) {
        if Chain(sig[i], WotsW-1-a) != pub[i] {
            return false
        }
    }
    return true
}
```

::: figure fig:dsig-winternitz {fig=c9-dsig-winternitz width=0.86}
$w = 4$, üç mesaj basamağı ve iki sağlama basamağı için Winternitz zincirleri. Her satır, soldaki gizli değerden sağdaki açık sona giden bir zincirdir. $(2, 0, 3)$ basamaklarının sağlama toplamı $1 + 3 + 0 = 4$'tür, 4 tabanında $(1, 0)$ yazılır ve imza işaretli noktaları açar. Program 64 mesajın hepsini kontrol eder: birbirinden farklı iki mesaj için, ikincinin bir satırındaki işaret, birincinin işaretinin solundadır.
:::

::: proposition prop:dsig-winternitz (Hiçbir mesaj bir başkasına baskın değildir)
Basamakları $a = (a_1, \dots, a_{L_1})$ olan bir mesaj özeti için $v(a) = (a_1, \dots, a_L)$, @alg:dsig-winternitz içindeki gibi, bu basamaklarla sağlama toplamının basamaklarının birlikte oluşturduğu vektör olsun. $a \ne a'$ ise bir $i$ için $v(a')_i < v(a)_i$ olur.
:::

İspat @exr:dsig-winternitz alıştırmasıdır. Her $i \le L_1$ için $a'_i \ge a_i$ ve $a' \ne a$ ise $a'$'nün sağlama toplamı $a$'nınkinden küçüktür ve daha küçük bir sayının bir yerde daha küçük bir basamağı vardır. Demek ki $a$ için bir imza, yalnızca ileri adımlarla hiçbir zaman $a'$ için bir imza vermez. Taklitçi, bir $i$ zincirinde $f^{a'_i}(x_i)$ noktasına gerek duyar ve bu nokta, gördüğü $f^{a_i}(x_i)$ noktasından önce gelir.

Burada güvenlik ispatı $f$'den, tek yönlü olmasından fazlasını ister. Taklitçi bir zincirde geri gitmelidir, ama düzgün dağılımlı bir $x$ için $f(x)$'ten başlamaz. $a_i$ adım sonraki bir noktadan, $f^{a_i}(x_i)$'den başlar ve böyle bir noktanın dağılımı düzgün dağılımdan uzak olabilir. Tek yönlü bir fonksiyonun, ikinci yinelemesinin değerleri üzerinde tersini bulmak kolay olabilir [@bonehshoup2023, Alıştırma 14.16]. Bu yüzden ispat, $f$'nin yinelemeleri üzerinde tek yönlü olmasını ister: $1 \le j \le w - 1$ olan her $j$ için, düzgün dağılımlı bir $x$ için $f^j(x)$'in bir ters görüntüsünü bulmak zor olmalıdır. İkinci bir sorun, taklitçinin eski zincir üzerinde bir nokta bulmasının hiç gerekmemesidir. $f^{w - 1 - a'_i}(z) = y_i$ olan herhangi bir $z$ verebilir; bu, eskisiyle bir yerde buluşan yeni bir zincirdir. İki zincirin ilk buluştuğu yerde $f$'nin iki girdisinin değeri aynıdır. Buluşma noktası imzanın gösterdiği noktadan sonraysa taklitçi iki girdiyi de bilir ve $f$'nin bir çakışmasını bulmuş olur. Demek ki argümanımız $f$'nin çakışmalarını bulmanın zor olduğunu da kullanır. Boneh ve Shoup, yinelemeli tek yönlülük özelliğini tanımlar, teoremi ifade eder ve ispatının fikrini verir [@bonehshoup2023, Kısım 14.3]. Kullanımdaki şemalar bir zincirin her adımını farklı bir fonksiyon yapar: özet, zinciri ve adımı belirten açık bir değerle birlikte uygulanır.

## Bir anahtar ağacıyla birçok mesaj

Tek mesajlık bir anahtar pek işe yaramaz. Merkle'nin 1989'daki çözümü bir ağaçtı [@merkle1989b]. Tek seferlik bir şemanın $2^h$ tane $(pk_1, sk_1), \dots, (pk_{2^h}, sk_{2^h})$ anahtar çiftini üretin ve açık anahtarların özetlerini bir Merkle ağacında (@def:hmsg-merkle-tree) toplayın. Yeni açık anahtar, özet fonksiyonunun $s$ anahtarıyla birlikte köktür. İmzalayan, gizli anahtarında bir $j$ sayacı tutar. $j$'inci $m$ mesajı $j$'inci anahtarla imzalanır ve imza şudur:
$$ \sigma = (j, \; pk_j, \; \sigma_j, \; \pi_j) , $$
burada $\sigma_j = \mathrm{Sign}_{sk_j}(m)$'dir ve $\pi_j$, $pk_j$'nin ağacın $j$ yaprağı olduğunun ispatıdır. Doğrulayıcı $\sigma_j$'yi $pk_j$ altında, $\pi_j$ ispatını da köke karşı test eder. Ardından imzalayan $j$'yi bir artırır.

Bu şema durumludur: imzalayan her imzadan sonra gizli anahtarını değiştirmelidir. @def:dsig-scheme içindeki algoritmalar bunu yapmaz. @def:dsig-unforgeable içindeki oyunu, sorgular arasında sayacını koruyan bir imzalayanla ve en çok $2^h$ sorguyla okuyun.

::: example ex:dsig-merkle-eight (Sekiz anahtarlı bir ağaç)
$h = 3$ alın; böylece $1, \dots, 8$ yapraklarında sekiz tek seferlik anahtar olur. Altıncı mesaj $sk_6$ ile imzalanır. İspatında üç özet vardır: 5 yaprağı, 7 ve 8 yapraklarının üstündeki düğüm ve 1-4 yapraklarının üstündeki düğüm. Doğrulayıcı bunlarla, @fig:dsig-merkle içindeki gibi, önce 5 ve 6'nın üstündeki düğümü, sonra 5-8 yapraklarının üstündeki düğümü, sonra kökü hesaplar. $h = 20$ ile ağaç $2^{20} = 1\,048\,576$ mesajı kapsar ve ispatta 20 özet, 32 baytlık özetler için 640 bayt bulunur. O zaman anahtar üretimi $2^{20}$ tek seferlik anahtar üretir, ama imzalayan bunları gerektiğinde bir tohumdan yeniden hesaplayabilir.
:::

::: figure fig:dsig-merkle {fig=c9-dsig-merkle width=0.86}
Sekiz tek seferlik açık anahtar üzerinde bir Merkle ağacı. 6 numaralı anahtarla atılan imza $pk_6$'yı, onun altındaki bir tek seferlik imzayı ve üç boyalı özeti taşır. Doğrulayıcı, açık anahtar olan köke kadar, işaretli yol üzerindeki düğümleri hesaplar.
:::

::: theorem thm:dsig-merkle-many (Tek seferlik anahtarlardan bir ağaç)
$\Pi_1$ tek seferlik bir imza şeması, $(\mathrm{Gen}_H, H)$ bir özet fonksiyonu ve $\Pi$ yukarıdaki $2^h$ yapraklı ağaç şeması olsun. $\mathcal{A}$, $\Pi$'ye karşı en çok $2^h$ sorgu yapan bir saldırgan olsun. O zaman $\Pi_1$'e karşı en çok bir sorgu yapan bir $\mathcal{B}_1$ saldırganı ve özet fonksiyonuna karşı bir $\mathcal{B}_2$ saldırganı vardır; her birinin süresi yaklaşık olarak $\mathcal{A}$'nın süresi artı ağacın üretilmesidir ve şu sağlanır:
$$ \mathrm{Adv}_{\Pi}(\mathcal{A}) \le 2^h \, \mathrm{Adv}_{\Pi_1}(\mathcal{B}_1) + \Pr[\mathcal{B}_2 \text{ bir çakışma bulur}] . $$
:::

::: proof
$\mathcal{A}$'nın çıktısı $m^*$ ve $\sigma^* = (j^*, pk^*, \sigma_1^*, \pi^*)$ olsun, $W$ de kazanması olayı olsun. $W$'yi $pk^* = pk_{j^*}$ olup olmamasına göre ayırın.

$pk^* \ne pk_{j^*}$ ise $\pi^*$ ispatı, $j^*$ yaprağında oradaki yaprak olmayan bir değer gösterir ve doğrulayıcı onu kabul eder. @thm:hmsg-merkle-tree gereğince iki yol $H^s$'nin bir çakışmasını verir. Demek ki $\mathcal{B}_2$, $s$'yi alır, $2^h$ anahtar çiftinin hepsini kendisi üretir, $\mathcal{A}$'yı imzalayanın yapacağı gibi çalıştırır ve çakışmayı yollardan okur. Bu, $\Pr[W \wedge pk^* \ne pk_{j^*}]$ olasılığını onun başarı olasılığıyla sınırlar.

$pk^* = pk_{j^*}$ ise $\sigma_1^*$, $m^*$ için $pk_{j^*}$ altında geçerli bir imzadır. $j^*$ anahtarı en çok bir mesaj imzalamıştır ve o mesaj $m^*$ değildir, çünkü $\mathcal{A}$ hiçbir zaman $m^*$ için imza istememiştir. $\mathcal{B}_1$ saldırganı, $\Pi_1$'in bir $pk$ açık anahtarını alır. $1, \dots, 2^h$ arasından düzgün dağılımla bir $j_0$ çeker, $pk$'yi $j_0$ yaprağına koyar, diğer anahtar çiftlerini ve $s$'yi kendisi üretir ve ağacı kurar. $j_0$ numaralı sorguyu kendi kâhinine yaptığı tek sorguyla, diğerlerini kendi anahtarlarıyla cevaplar. Sonunda $(m^*, \sigma_1^*)$ döndürür. $\mathcal{A}$'nın görünümü gerçek oyundaki görünümdür ve $j_0$'a bağlı değildir. Demek ki $2^{-h}$ olasılıkla ve olaydan bağımsız olarak $j^* = j_0$ olur ve o zaman $\mathcal{B}_1$ kazanır. Dolayısıyla $\Pr[W \wedge pk^* = pk_{j^*}] \le 2^h \, \mathrm{Adv}_{\Pi_1}(\mathcal{B}_1)$ olur ve iki durumun toplamı sınırı verir.
:::

Lamport şemasıyla ya da bir özet fonksiyonu üzerindeki Winternitz zincirleriyle şemanın tamamı yalnızca özet fonksiyonlarının özelliklerine dayanır. Böyle şemalar, bilindiği kadarıyla, bir kuantum bilgisayara direnir ve Bölüm 11 onlara geri döner. Zayıf noktaları sayaçtır: anahtarının eski bir kopyasını geri yükleyen bir imzalayan, tek bir anahtarla iki mesaj imzalar. Yaprağı rastgele seçilen bir tek seferlik anahtar ağacı sayaç gerektirmez, ama o zaman doğum günü sınırına göre iki mesaj aynı yaprağa düşer (@exr:dsig-stateless).

::: check chk:dsig-one-time
1. @ex:dsig-lamport-three içinde $010$ için imzayı hangi değerler oluşturur?
2. $w = 16$ ve $n = 32$ için en büyük sağlama toplamı nedir? 64 basamağının hepsi $15$ olan bir özet hangi noktaları açar?
3. Bir ağaç şemasında $h = 10$'dur. Kaç mesaj imzalayabilir ve bir ispatta kaç özet bulunur?
:::
