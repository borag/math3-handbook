---
title: Doğrulamalı şifreleme
source: content/C9-cryptography/04-hash-functions/08-hmsg-authenticated.md
source_hash: "246fb78d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 3.5, her değiştirilmiş şifreli metin için bir bit sızdıran bir alıcıyı ve bu bitlerden mesajın tamamını okuyan dolgu kâhini saldırısını (@alg:symc-padding-oracle) gösterdi. Bunun çaresi, değiştirilmiş her şifreli metni, içeriğine bakmadan önce reddetmektir. Bir kod bu kontrolü sağlar. Bu kısım bir şifre ile bir kodu bir araya getirir, sonucun seçilmiş şifreli metinler altında güvenli olduğunu (@def:symc-cca) ispatlar ve bugün çoğu protokolün kullandığı iki şemayı (@fig:hmsg-aead) betimler.

::: definition def:hmsg-authenticated (Doğrulamalı şifreleme)
$(\mathrm{Gen}, \mathrm{Enc}, \mathrm{Dec})$, $\mathrm{Dec}$ algoritması $\bot$ işaretini döndürebilen bir şifre olsun. Taklit şifreli metinler oyunu şöyle ilerler.

1. $\mathcal{C}$, $k \leftarrow \mathrm{Gen}(1^\lambda)$ çeker.
2. $\mathcal{A}$, $1^\lambda$ alır. Birbiri ardına $m$ mesajları gönderir ve her biri için $\mathrm{Enc}(k, m)$ alır. Aldığı şifreli metinlerin kümesi $Q$ olsun.
3. $\mathcal{A}$ bir $c^*$ kelimesi döndürür. $c^* \notin Q$ ve $\mathrm{Dec}(k, c^*) \ne \bot$ ise kazanır.

Her verimli $\mathcal{A}$ ihmal edilebilir olasılıkla kazanıyorsa şifrenin şifreli metinleri taklit edilemezdir. Seçilmiş açık metin güvenliği (@def:symc-cpa) olan ve şifreli metinleri taklit edilemeyen bir şifre **doğrulamalı şifreleme** (authenticated encryption) verir.
:::

İkinci özellik, alıcının, gönderenin üretmediği her şifreli metin için $\bot$ aldığını söyler. Birincisi, gönderenin şifreli metinlerinin mesajları gizlediğini söyler.

## Önce şifreleyin, sonra etiketleyin

Bir şifre ile bir kodu bir araya getirmenin üç yolu vardır. $k_E$ şifrenin, $k_M$ kodun bir anahtarı olsun ve bunlar bağımsız olarak çekilsin. Önce şifrele sonra etiketle yönteminde gönderen şunları hesaplar:
$$ c \leftarrow \mathrm{Enc}(k_E, m), \qquad t = \mathrm{Mac}_{k_M}(c) , $$ {#eq:hmsg-etm-scheme}
ve $(c, t)$ gönderir. Alıcı, $\mathrm{Vrfy}_{k_M}(c, t) = 0$ ise $\bot$, aksi hâlde $\mathrm{Dec}(k_E, c)$ döndürür. Demek ki etiket şifreli metni korur ve alıcı şifreyi ancak kontrolden sonra çözer. Şifrele ve etiketle yönteminde gönderen $\mathrm{Enc}(k_E, m)$ ve $\mathrm{Mac}_{k_M}(m)$ gönderir. Önce etiketle sonra şifrele yönteminde $\mathrm{Enc}(k_E, m \,\|\, \mathrm{Mac}_{k_M}(m))$ gönderir. Seçilmiş açık metin güvenliği olan her şifre ve güçlü biçimde taklit edilemez her kod için yalnızca birinci sıra işler.

::: theorem thm:hmsg-encrypt-then-mac (Önce şifrele sonra etiketle)
Seçilmiş açık metin güvenliği olan ve bütün anahtarlar ve mesajlar için $\mathrm{Dec}(k_E, \mathrm{Enc}(k_E, m)) = m$ eşitliğini sağlayan bir şifre verilsin. Mesajları bu şifreli metinler olan, güçlü biçimde taklit edilemez bir kod verilsin. O zaman bağımsız anahtarlarla önce şifrele sonra etiketle yöntemi doğrulamalı şifreleme verir ve seçilmiş şifreli metin güvenliğine sahiptir.

Ayrıntılı olarak: $\mathcal{A}$, seçilmiş şifreli metinli oyunda $q_d$ şifre çözme sorgusu yapan bir saldırgan olsun. O zaman seçilmiş açık metinli oyunda şifreye karşı bir $\mathcal{B}$ saldırganı ve @def:hmsg-unforgeable içindeki güçlü oyunda bir $\mathcal{F}$ taklitçisi vardır; her birinin süresi yaklaşık $\mathcal{A}$'nınki kadardır ve şu sağlanır:
$$ \mathrm{Adv}(\mathcal{A}) \le \mathrm{Adv}(\mathcal{B}) + q_d \Pr[\mathcal{F} \text{ kazanır}] . $$ {#eq:hmsg-etm-bound}
Taklit şifreli metinler oyunundaki her $\mathcal{A}'$ saldırganı için, güçlü oyunda $\Pr[\mathcal{A}' \text{ kazanır}] \le \Pr[\mathcal{F}' \text{ kazanır}]$ olan bir $\mathcal{F}'$ taklitçisi vardır.
:::

::: proof
Önce taklit şifreli metinler. $\mathcal{F}'$, $k_E$'yi kendisi çeker ve $\mathcal{A}'$'yü çalıştırır. Bir $m$ sorgusu için $c \leftarrow \mathrm{Enc}(k_E, m)$ hesaplar, kendi kâhinine $t = \mathrm{Mac}_{k_M}(c)$'yi sorar ve $(c, t)$ cevabını verir. Demek ki $\mathcal{F}'$'nün sorup aldığı ikililer, tam olarak $\mathcal{A}'$'nün aldığı şifreli metinlerdir. $\mathcal{A}'$ bir $(c^*, t^*)$ döndürdüğünde $\mathcal{F}'$ de aynı ikiliyi döndürür. $\mathcal{A}'$ kazanırsa $(c^*, t^*)$ bu ikililerden biri değildir ve $\mathrm{Vrfy}_{k_M}(c^*, t^*) = 1$'dir, bu yüzden $\mathcal{F}'$ güçlü oyunu kazanır.

Şimdi seçilmiş şifreli metinli oyun. Oyun 0, önce şifrele sonra etiketle yöntemi için bu oyun olsun. $\mathcal{A}$, daha önceki bir şifreleme sorgusunun cevabı olarak $(c, t)$'yi almadıysa bir $(c, t)$ şifre çözme sorgusuna yeni deyin. Oyun 1 tek bir kuralda farklıdır. Yeni olmayan bir sorgu, önceki şifreleme sorgusunun mesajıyla, her yeni sorgu ise $\bot$ ile cevaplanır. $F$, $\mathcal{A}$'nın $\mathrm{Vrfy}_{k_M}(c, t) = 1$ olan yeni bir $(c, t)$ sorgusu göndermesi olayı olsun.

İki oyun, $F$ gerçekleşmediği sürece aynı cevapları verir. Yeni olmayan bir sorgu, $\mathrm{Dec}$ üzerindeki koşul gereğince Oyun 0'da doğru çözülür. Etiketi geçersiz olan yeni bir sorgu iki oyunda da $\bot$ alır. Demek ki $F$ gerçekleşene kadar iki oyun aynı biçimde ilerler ve $F$'nin olasılığı ikisinde de aynıdır. @lem:secd-difference gereğince şu geçerlidir:
$$ \bigl\lvert \Pr\nolimits_0[b' = b] - \Pr\nolimits_1[b' = b] \bigr\rvert \le \Pr\nolimits_1[F] . $$

$\Pr_1[F]$'yi sınırlamak için $\mathcal{F}$ taklitçisi $k_E$ ve $b$'yi kendisi çeker, $\{1, \ldots, q_d\}$ kümesinden düzgün dağılımla bir $i$ çeker ve $\mathcal{A}$'yı çalıştırır. Şifreleme sorgularını ve meydan okumayı $\mathcal{F}'$'nün yaptığı gibi, şifre çözme sorgularını ise kodun hiçbir anahtarını gerektirmeyen Oyun 1 kurallarıyla cevaplar. $i$ numaralı şifre çözme sorgusu $(c, t)$'de durur ve bu ikiliyi döndürür. $\mathcal{A}$'nın gördükleri Oyun 1'dekilerdir. $F$ gerçekleşirse yeni ve geçerli olan ilk şifre çözme sorgusunun numarası $j$ olsun. $1/q_d$ olasılıkla $i = j$ olur. O zaman $(c, t)$, $\mathcal{F}$'nin sorup aldığı ikililer arasında değildir ve $\mathcal{F}$ güçlü oyunu kazanır. Bu yüzden $\Pr_1[F] \le q_d \Pr[\mathcal{F} \text{ kazanır}]$ olur.

Oyun 1'de şifre çözme cevapları hiçbir anahtar gerektirmez. Bu yüzden $\mathcal{B}$, $k_M$'yi kendisi çeker ve $\mathcal{A}$'yı çalıştırır. Bir $m$ şifreleme sorgusu için kendi kâhinine $c = \mathrm{Enc}(k_E, m)$'yi sorar ve $(c, \mathrm{Mac}_{k_M}(c))$ cevabını verir. Meydan okumanın mesaj ikilisini kendi meydan okuyanına gönderir ve gelen cevaba aynı yolla bir etiket ekler. Şifre çözme sorgularını Oyun 1'in kurallarıyla cevaplar ve sonunda $\mathcal{A}$'nın $b'$ bitini döndürür. Bu tam olarak Oyun 1'dir, bu yüzden $\Pr_1[b' = b] = \Pr[\mathcal{B} \text{ kazanır}]$ olur. Hepsi birlikte şunu verir:
$$ \Bigl\lvert \Pr\nolimits_0[b' = b] - \tfrac12 \Bigr\rvert \le \Bigl\lvert \Pr\nolimits_1[b' = b] - \tfrac12 \Bigr\rvert + \Pr\nolimits_1[F] \le \mathrm{Adv}(\mathcal{B}) + q_d \Pr[\mathcal{F} \text{ kazanır}] . $$
Saldırgan hiç şifre çözme sorgusu göndermeyebileceği için seçilmiş şifreli metin güvenliği seçilmiş açık metin güvenliğini içerir. Demek ki şema doğrulamalı şifreleme verir.
:::

İspat her varsayımı bir kez kullanır. Güçlü biçim gereklidir: $(c, t)$ meydan okuması için $t' \ne t$ olan bir $(c, t')$ geçerli olsaydı $\mathcal{A}$, $(c, t')$'nün çözülmesini isteyip $m_b$'yi okuyabilirdi. Anahtarlar bağımsız olmalıdır, çünkü $\mathcal{B}$, $k_M$'yi, $\mathcal{F}$ ise $k_E$'yi çeker. Boneh ve Shoup, ortak tek bir anahtar altında birlikte başarısız olan iyi bir şifre ile iyi bir kod örneği verir [@bonehshoup2023, Alıştırma 9.8]. Aynı teoremi, ortada doğrulamalı şifreleme olacak biçimde iki adımda ispatlarlar [@bonehshoup2023, Teorem 9.1 ve 9.2].

Diğer iki sıra genel olarak başarısız olur. Kod deterministikse şifrele ve etiketle yönteminin $\mathrm{Mac}_{k_M}(m)$ etiketi iki mesajın eşit olup olmadığını gösterir ve şifre seçilmiş açık metin güvenliğini yitirir (@exr:hmsg-encrypt-and-mac). Önce etiketle sonra şifrele yönteminde alıcı, kontrol edebilmek için önce şifreyi çözmek zorundadır; CBC kipi ve dolguyla bir dolgu kâhini mesajları yine okur (@exr:hmsg-mac-then-encrypt). Şifre olarak sayaç kipi alındığında önce etiketle sonra şifrele yöntemi güvenlidir [@bonehshoup2023, Kısım 9.4], ama bu her şifre için ayrı bir ispat gerektirir.

## Nonce'lar ve başlıklar

Kullanımdaki şemalar iki şey ekler. Birincisi, $\mathrm{Enc}$, kendi rastgele seçimleri yerine gönderenden bir $N$ nonce'u, yani bir anahtar altında hiçbir zaman iki kez kullanılmayan bir değer alır. Kayıtların bir sayacı iyi bir nonce'tur [@rfc8439, Kısım 2.6] ve alıcı sonraki değeri bilir. İkincisi, birçok protokol bir adres ya da bir kayıt numarası gibi, açık olarak giden ama değiştirilmemesi gereken bir $A$ başlığı da gönderir. Böylece algoritmalar $\mathrm{Enc}(k, N, A, m)$ ve $\mathrm{Dec}(k, N, A, c)$ olur ve $c$ etiketi içerir. Oyunlar da aynı biçimde değişir: saldırgan sorgularında $N$ ve $A$'yı seçer ve şifreleme sorgularında bir nonce'u yineleyemez. Taklit, cevap olarak almadığı geçerli bir $(N, A, c)$ üçlüsüdür [@bonehshoup2023, Kısım 9.5].

Önce şifrele sonra etiketle yöntemi böyle bir şema verir. $m$'yi $N$ nonce'uyla sayaç kipinde şifreleyin ve etiketi $N$, $A$ ve $c$ üzerinden hesaplayın. Kodun girdisi $A$'nın nerede bittiğini ve $c$'nin nerede başladığını göstermelidir. Aksi hâlde saldırgan sınırı kaydırır ve etiket geçerli kalır. Aşağıdaki iki şema da, Kısım 4.2'deki uzunluk bloğunun yaptığı gibi, $A$ ve $c$'nin uzunluklarını son bir bloğa koyar. TLS 1.3'te her kaydın nonce'u 64 bitlik bir sıra numarasından gelir [@bonehshoup2023, Kısım 9.8]. Numara gönderilmez, çünkü alıcı kayıtları kendisi sayar. İkinci kez gelen bir kayıt sonraki nonce ile kontrol edilir ve etiketi yanlış çıkar. Bu, @pit:hmsg-replay sorununun çaresidir.

## GCM

NIST'in Galois sayaç kipi, kısaca GCM, şifre olarak sayaç kipi ve kod olarak bir polinom kodu kullanan önce şifrele sonra etiketle yöntemidir [@bonehshoup2023, Kısım 9.7]. İkisi de blokları 128 bitlik tek bir $E_K$ blok şifresini kullanır. Cismi $\mathbb{F}_{2^{128}}$'dir; elemanları 128 bitlik bloklar, toplaması ise xor'dur. İki bloğun çarpımı $u^{128} + u^7 + u^2 + u + 1$ polinomuyla tanımlanır ve bir bloğun $i$ numaralı biti $u^i$'nin katsayısıdır; 0 numaralı bit soldadır [@dworkin2007, Kısım 6.3].

::: algorithm alg:hmsg-gcm (96 bitlik bir nonce ile GCM)
Girdi: blok şifrenin bir $K$ anahtarı, 96 bitlik bir $N$ nonce'u, bir $A$ başlığı ve bir $m$ mesajı. Çıktı: $c$ şifreli metni ve $T$ etiketi.

1. $H = E_K(0^{128})$ noktasını hesaplayın.
2. $J_0 = N \,\|\, 0^{31} \,\|\, 1$ olsun.
3. $m$'yi, $J_0 + 1, J_0 + 2, \ldots$ sayaç bloklarıyla sayaç kipinde şifreleyin; burada $+$, son 32 bite $2^{32}$ modülüne göre ekler. Anahtar akışının son bloğu, $m$'nin son bloğunun uzunluğuna kesilir. Sonuca $c$ deyin.
4. $A$ ve $c$'yi tam bloklara kadar sıfır bitleriyle doldurun. $X = X_1 \,\|\, \cdots \,\|\, X_r$, önce doldurulmuş $A$, sonra doldurulmuş $c$, sonra da $A$ ve $c$'nin bit cinsinden, her biri 64 bitle yazılmış uzunluklarını tutan bir blok olsun.
5. $\mathbb{F}_{2^{128}}$ içinde $S = X_1 H^r + X_2 H^{r-1} + \cdots + X_r H$ toplamını Horner kuralıyla hesaplayın: $Y_0 = 0^{128}$ ve $Y_i = (Y_{i-1} \oplus X_i) \cdot H$, böylece $S = Y_r$ olur.
6. $c$ ve $T = E_K(J_0) \oplus S$ döndürün.

$\mathrm{Dec}$, $T$'yi $N$, $A$ ve $c$'den yeniden hesaplar. Sonuç, aldığı etiketten farklıysa $\bot$ döndürür. Aksi hâlde $c$'nin şifresini sayaç kipinde çözer.
:::

Algoritma, standardın 96 bitlik nonce'lar için Algoritma 4'üdür [@dworkin2007, Kısım 6.4, 6.5 ve 7.1]. Standart ayrıca 120, 112, 104 ya da 96 bite kesilmiş etiketlere ve bazı uygulamalar için daha kısa olanlara izin verir [@dworkin2007, Kısım 5.2.1.2]. Aşağıdaki program algoritmayı izler ve testleri onu 1000 rastgele girdide Go kütüphanesinin GCM'siyle karşılaştırır. Başlıkta, şifreli metinde ya da etikette tek bir bitin değişmesinin reddedildiğini de kontrol ederler.

```go file=examples/C9/hashing/gcm.go region=gcm
// ghash evaluates the polynomial code at the point h: with the blocks
// X_1, ..., X_m of the input it returns X_1 h^m + ... + X_m h.
func ghash(h [16]byte, in []byte) [16]byte {
    var y, x [16]byte
    for i := 0; i < len(in); i += 16 {
        copy(x[:], in[i:i+16])
        for j := range y {
            y[j] ^= x[j]
        }
        y = gfMul(y, h)
    }
    return y
}

// GCMSeal encrypts m with AES in counter mode and computes the tag over the
// header and the ciphertext. The nonce has 12 bytes.
func GCMSeal(key, nonce, header, m []byte) (c []byte, tag [16]byte) {
    block, err := aes.NewCipher(key)
    if err != nil {
        panic(err)
    }
    var h, j0, pad [16]byte
    block.Encrypt(h[:], h[:]) // H = E_K(0^128), the point
    copy(j0[:], nonce)
    j0[15] = 1 // J_0 = N || 0^31 || 1
    c = make([]byte, len(m))
    ctr := j0
    for i := 0; i < len(m); i += 16 {
        inc32(&ctr)
        block.Encrypt(pad[:], ctr[:])
        for j := i; j < len(m) && j < i+16; j++ {
            c[j] = m[j] ^ pad[j-i]
        }
    }
    s := ghash(h, gcmInput(header, c))
    block.Encrypt(pad[:], j0[:]) // E_K(J_0), the pad of the tag
    for j := range tag {
        tag[j] = s[j] ^ pad[j]
    }
    return c, tag
}
```

Adım 5, uzunluk bloğunun yerinde uzunluklar bloğu olmak üzere, Kısım 4.2'dekine benzer bir mesaj polinomunun $H$ noktasındaki değerini alır; adım 6 ise $E_K(J_0)$ maskesini ekler. Bu, Wegman ve Carter'ın nonce'lu kodudur: nokta bir anahtar altındaki bütün mesajlar için aynı kalır, maske ise her nonce için yenidir. Adım 3'ün sayaç blokları $J_0 + 1$'den başlar. Bu yüzden standardın izin verdiği mesaj uzunluklarında mesajı şifreleyen bloklar $J_0$'dan ve $0^{128}$'den, yani maskeyi ve noktayı veren girdilerden farklıdır [@bonehshoup2023, Kısım 9.7].

::: example ex:hmsg-gcm-zero (Sıfır anahtarıyla GCM)
$K = 0^{128}$ anahtarıyla AES-128'i ve $N = 0^{96}$ nonce'unu alın; başlık olmasın. Program $H = E_K(0^{128}) = \texttt{66e94bd4ef8a2c3b884cfa59ca342b2e}$ ve $E_K(J_0) = \texttt{58e2fccefa7e3061367f1d57a4e7455a}$ verir.

Boş mesaj için $X$ sıfırlardan oluşan bir bloktur, çünkü iki uzunluk da 0'dır. Bu yüzden $S = 0$'dır ve etiket $E_K(J_0)$'ın kendisidir: maske açık olarak görünür. Bunun zararı yoktur, çünkü maske yalnızca tek bir nonce içindir.

Bir sıfır bloğundan oluşan mesaj için $c = E_K(J_0 + 1) = \texttt{0388dace60b6a392f328c2b971b2fe78}$'dir. O zaman $X_1 = c$ ve $X_2$, $0^{64} \,\|\, [128]_{64}$ uzunluk bloğudur, bu yüzden $S = c H^2 + X_2 H = \texttt{f38cbb1ad69223dcc3457ae5b6b0f885}$ olur. Etiket $T = E_K(J_0) \oplus S = \texttt{ab6e47d42cec13bdf53a67b21257bddf}$'dir. $c$'nin bir bitini değiştirin; $S$, bu bit çarpı $H^2$ kadar değişir ve bu sıfır değildir. Alıcı başka bir $T$ bulur ve $\bot$ döndürür.
:::

Bir nonce hiçbir zaman tekrarlanmamalıdır. Nonce'u aynı olan iki mesaj sayaç kipinin anahtar akışını paylaşır, bu yüzden iki şifreli metnin xor'u mesajların xor'udur. Etiketin $E_K(J_0)$ maskesini de paylaşırlar. O zaman iki etiketin toplamı, bilinen bir polinomun $H$'deki değeridir; bu yüzden $H$, @prop:hmsg-nonce-reuse içindeki gibi, bu polinoma etiketlerin toplamı eklenince elde edilen polinomun bir köküdür. Saldırgan $H$ ile, geçerli bir şifreli metnini gördüğü her nonce'un maskesini bulur ve bu nonce'lar için etiketleri taklit eder [@bonehshoup2023, Kısım 9.7]. Bu nedenle standart, bir anahtar altında tekrarlanan bir nonce olasılığının en çok $2^{-32}$ olmasını ister [@dworkin2007, Kısım 8].

## ChaCha20-Poly1305

İkinci şema, 256 bitlik bir anahtar ve 96 bitlik bir nonce ile @alg:symc-chacha20 içindeki ChaCha20 akış şifresini kullanır. Kodu Poly1305, $p = 2^{130} - 5$ asalı modülüne göre bir polinom kodudur [@rfc8439, Kısım 2.5]. Şema her mesaj için üç şey yapar [@rfc8439, Kısım 2.6 ve 2.8].

- ChaCha20'nin sayacı 0 olan bloğu, kod için 32 baytlık bir anahtar verir. İlk 16 baytı, $r$'nin sabit 22 biti sıfır yapıldıktan sonra, $r$ noktasıdır. Diğer 16 bayt $s$ maskesidir.
- Sayaçları $1, 2, \ldots$ olan bloklar mesajı $c$'ye şifreler.
- Kodun girdisi, sıfır baytlarıyla 16 baytın bir katına doldurulmuş $A$, sonra aynı biçimde doldurulmuş $c$'dir. Ardından $A$ ve $c$'nin bayt cinsinden uzunlukları, her biri 8 baytla gelir.

Poly1305 girdisini 16 baytlık bloklara keser, sonuncusu daha kısa olabilir. Her bloğu, en düşük anlamlı bayt başta olacak biçimde bir sayı olarak okur ve en yüksek baytın hemen üstüne bir bit ekler. Bu $n_1, \ldots, n_q$ sayılarını verir. Etiket şudur:
$$ T = \Bigl( \bigl( n_1 r^q + n_2 r^{q-1} + \cdots + n_q r \bigr) \bmod p \; + \; s \Bigr) \bmod 2^{128} , $$ {#eq:hmsg-poly1305}
ve 16 baytla yazılır. Eklenen bit, Kısım 4.2'deki uzunluk bloğunun görevini yapar: sıfır baytlarıyla biten bir blok ile daha kısa bir blok farklı sayılar verir. Burada $r$ noktası da $s$ maskesi de her nonce için yenidir. Demek ki kodun her anahtarı yalnızca tek bir mesaj içindir ve @thm:hmsg-carter-wegman teoreminin ispatı iki değişiklikle uygulanır. 22 sabit bit, $r$ için $2^{106}$ değer bırakır. Son toplam $2^{128}$ modülüne göredir, bu yüzden iki etiketin verilen bir farkı, $p$ modülüne göre en çok 8 farktan gelir. En çok $l$ blokluk girdiler için bir taklit en çok $8l / 2^{106}$ olasılıkla başarılı olur. GCM noktasını anahtarın ömrü boyunca korur, ChaCha20-Poly1305 ise korumaz.

::: check chk:hmsg-authenticated
1. Bir saldırgan, önce şifrele sonra etiketle yöntemiyle gönderilen bir banka emrindeki tutarın bir bitini değiştiriyor. Alıcı ne döndürür ve saldırgan bundan ne öğrenir?
2. @thm:hmsg-encrypt-then-mac teoreminin ispatında $\mathcal{B}$, $\mathcal{A}$'nın şifre çözme sorgularını $k_E$ anahtarı olmadan neden cevaplayabilir?
3. Bir gönderen AES-GCM kullanıyor ve her biri tek bloklu iki mesajı aynı nonce ile gönderiyor. Saldırgan iki şifreli metinden ve etiketlerden hangi iki olguyu öğrenir?
:::
