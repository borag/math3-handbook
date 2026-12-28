---
title: Web'in imzaları
source: content/C9-cryptography/08-digital-signatures/06-dsig-dsa.md
source_hash: "4e928abb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Amerika Birleşik Devletleri'nin dijital imza standardı olan 2023 tarihli FIPS 186-5 üç aileyi onaylar: RSA, ECDSA ve EdDSA. Daha eski olan DSA artık yalnızca geçmişte atılmış imzaları doğrulamak için kullanılabilir [@fips1865]. Bu kısım gruplar üzerindeki iki aileye bakar. İkisi de Schnorr imzalarının akrabasıdır ve ikisi de onların zayıf noktasını, nonce'u paylaşır.

## DSA ve ECDSA

1991'de Schnorr'un şeması patent altındaydı ve Amerikan standardı kendine ait bir şema aldı: DSA [@bonehshoup2023, Kısım 19.3]. Şema, bir $p$ asalı modülündeki tersinir elemanların $g$ ile üretilen, mertebesi bir $q$ asalı olan bir alt grubunda, $y = g^x$ anahtarıyla çalışır. Özeti $h$ olan bir mesajı imzalamak için bir $k$ nonce'u çekin ve şunları alın:
$$ r = (g^k \bmod p) \bmod q , \qquad s = k^{-1} (h + x r) \bmod q . $$
ECDSA, bir eliptik eğri üzerinde aynı şemadır; $r$, $kG$'nin birinci koordinatının $N$ mertebesi modülündeki değeridir (@def:eccr-ecdsa). Doğrulama $g^k$'yi $g^{h/s} y^{r/s}$ olarak yeniden kurar ve indirgenmişini $r$ ile karşılaştırır.

Schnorr imzalarıyla karşılaştırın. Orada $e = H(R, m)$ olmak üzere $s = k + e x$'tir. Burada $s k = h + r x$'tir. İkisinde de cevap, nonce ve anahtar cinsinden bir lineer denklemdir. Ama DSA'da $r$ değeri $g^k$'den özet alınmadan gelir ve mesaj yalnızca $h$ aracılığıyla girer. Kısım 8.5'in çatallanma argümanı uygulanamaz. ECDSA için güvenlik ispatları yalnızca, grubun kendisinin ideal olduğu genel grup modelinde bilinir [@bonehshoup2023, Kısım 19.3]. ECDSA, @def:dsig-unforgeable içindeki güçlü anlamda taklit edilemezlik özelliğini de taşımaz: $(r, s)$, $m$ için bir imzaysa $(r, -s)$ de öyledir, çünkü $kG$ ve $-kG$ noktalarının birinci koordinatı aynıdır.

$s k = h + r x$ denklemi, bir nonce iki kez kullanıldığında ne olduğunu hemen gösterir: $k$ ve $x$ bilinmeyenleriyle iki denklem (@prop:eccr-nonce-reuse).

::: example ex:dsig-ecdsa-nonce (Nonce'u yineleyen bir imzalayanın anahtarı)
$\mathbb{F}_{1019}$ üzerinde $y^2 = x^3 - 3x + 41$ eğrisini alın. Eğrinin $N = 1021$ noktası vardır, bu sayı asaldır ve $G = (2, 166)$ eğriyi üretir. @def:eccr-ecdsa tanımının harfleriyle imzalayanın anahtarı $d = 345$'tir, bu yüzden $Q = 345\, G = (302, 962)$ olur. $h_1 = 100$ ve $h_2 = 200$ özetlerini, ikisini de $k = 678$ nonce'uyla imzalar. O zaman $kG = (252, 873)$'tür, bu yüzden iki imzada da $r = 252$ olur ve şunlar elde edilir:
$$ s_1 = 678^{-1} (100 + 252 \cdot 345) \bmod 1021 = 32 , \qquad s_2 = 678^{-1} (200 + 252 \cdot 345) \bmod 1021 = 505 . $$
İki imza da doğrulamadan geçer. Onları gören herkes $r$'lerin eşit olduğunu fark eder. Şimdi 1021 modülünde $h_1 - h_2 \equiv 921$ ve $s_1 - s_2 \equiv 548$, ayrıca $548^{-1} \equiv 177$ olur; bu yüzden @eq:eccr-nonce gereğince şu elde edilir:
$$ k \equiv 921 \cdot 177 \equiv 678 , \qquad d \equiv (32 \cdot 678 - 100) \cdot 252^{-1} \equiv 345 \pmod{1021} . $$
:::

## Mesajdan ve anahtardan nonce'lar

İyi bir rastgele bit kaynağı olmayan bir imzalayan her imzada tehlikededir. Çare, nonce'u mesajdan ve ikinci bir gizli anahtardan hesaplamaktır. Bunun için bir sözde rastgele fonksiyona (@def:owfn-prf) ihtiyacımız var. Anahtarlı bir $F$ fonksiyonu, bir $k'$ anahtarı ile bir $m$ girdisini bir $F_{k'}(m)$ değerine gönderir ve verimli bir algoritmayla hesaplanır. Bir $\mathcal{D}$ ayırt edicisi bir kâhine $m$ sorguları sorar. Bir dünyada kâhin, başta düzgün dağılımla çekilen bir $k'$ anahtarı için $F_{k'}(m)$ ile cevap verir. Diğer dünyada, aynı kümeler üzerindeki bütün fonksiyonlar arasından düzgün dağılımla çekilen bir $f$ fonksiyonu için $f(m)$ ile cevap verir. Şöyle tanımlayalım:
$$ \mathrm{Adv}_F(\mathcal{D}) = \big| \Pr[\mathcal{D} \text{ çıktısı } 1 \text{, kâhin } F_{k'}] - \Pr[\mathcal{D} \text{ çıktısı } 1 \text{, kâhin } f] \big| . $$
Bu avantaj her verimli $\mathcal{D}$ için ihmal edilebilirse $F$ fonksiyonu sözde rastgeledir.

::: proposition prop:dsig-deterministic (Deterministik nonce'lar)
$\Pi$, imzalama algoritmasının tek rastgele seçimi bir $\mathcal{K}$ kümesinde düzgün dağılan bir $k$ nonce'u olan bir imza şeması olsun; Schnorr imzaları, DSA ve ECDSA bu türdendir. $F$, değerleri $\mathcal{K}$ içinde olan anahtarlı bir fonksiyon olsun. $\Pi_{\mathrm{det}}$, gizli anahtarı, $k'$, $F$'nin düzgün dağılımlı bir anahtarı olmak üzere, $(sk, k')$ olan ve $m$'yi $k = F_{k'}(m)$ nonce'uyla imzalayan şema olsun. $\Pi_{\mathrm{det}}$'e karşı her $\mathcal{A}$ saldırganı için, $\Pi$'ye karşı bir $\mathcal{B}$ saldırganı ve $F$'ye karşı bir $\mathcal{D}$ ayırt edicisi vardır; her birinin süresi yaklaşık $\mathcal{A}$'nınki kadardır ve şu sağlanır:
$$ \mathrm{Adv}_{\Pi_{\mathrm{det}}}(\mathcal{A}) \le \mathrm{Adv}_{\Pi}(\mathcal{B}) + \mathrm{Adv}_F(\mathcal{D}) . $$
:::

::: proof
$W_0$, $\mathcal{A}$'nın $\Pi_{\mathrm{det}}$ oyununu kazanması olayı olsun. $W_1$, $F_{k'}$ yerine düzgün dağılımlı bir $f$ fonksiyonuyla oynanan aynı oyunu kazanması olayı olsun.

$\mathcal{D}$ ayırt edicisi, $\Pi$'nin $(pk, sk)$ anahtar çiftini kendisi üretir ve $\mathcal{A}$'yı $pk$ üzerinde çalıştırır. Bir $m$ imzalama sorgusu için kâhininden $k$ nonce'unu ister ve $m$'yi $sk$ ve $k$ ile imzalar. Sonunda $\mathcal{A}$ kazandıysa 1 döndürür; bunu $pk$ ile test edebilir. $F_{k'}$ kâhiniyle bu $W_0$'ın oyunudur, $f$ ile $W_1$'in oyunudur. Demek ki $|\Pr[W_0] - \Pr[W_1]| \le \mathrm{Adv}_F(\mathcal{D})$ olur.

$\mathcal{B}$ saldırganı $pk$'yi ve $\Pi$'nin bir imzalama kâhinini alır ve $\mathcal{A}$'yı $pk$ üzerinde çalıştırır. Yeni bir $m$ mesajı için kâhinine sorar, cevabı saklar ve iletir. Daha önce gördüğü bir mesaj için saklanan cevabı iletir. Sonunda $\mathcal{A}$'nın taklidini döndürür. $f$ ile, farklı mesajların nonce'ları bağımsızdır ve $\mathcal{K}$ içinde düzgün dağılır; yinelenen bir mesaj aynı nonce'u ve dolayısıyla aynı imzayı alır. $\Pi$'nin kâhini her sorgu için yeni ve düzgün dağılımlı bir nonce çeker. Demek ki $\mathcal{A}$ tam olarak $W_1$'in oyununu görür. $\mathcal{A}$'nın taklidi, sormadığı bir mesaj içindir ve $\mathcal{B}$ kâhinine $\mathcal{A}$ ile aynı mesajları sormuştur. Dolayısıyla $\mathcal{A}$ kazandığında $\mathcal{B}$ de kazanır, $\Pr[W_1] \le \mathrm{Adv}_{\Pi}(\mathcal{B})$ olur ve iki sınırın toplamı sonucu verir.
:::

DSA ve ECDSA için $\mathcal{K}$ kümesi $\{1, \ldots, q - 1\}$'dir. RFC 6979 böyle bir nonce'u HMAC ile hesaplar: anahtardan ve özetten $q$ uzunluğunda adaylar üretir ve $\mathcal{K}$ içinde olan ilk adayı alır [@rfc6979, Kısım 3.2]. Adaylar düzgün dağılımlı kelimeler gibi davranıyorsa nonce $\mathcal{K}$ içinde düzgün dağılır. FIPS 186-5, bu nonce'larla ECDSA'yı onaylar [@fips1865]. Aynı fikir EdDSA'nın içine yerleştirilmiştir.

## EdDSA

Bir Edwards eğrisi üzerinde bir Schnorr imzası olan şemaya **EdDSA** denir. Eğrisi Ed25519, $p = 2^{255} - 19$ ve $d = -121\,665/121\,666$ olmak üzere $\mathbb{F}_p$ üzerinde $-x^2 + y^2 = 1 + d x^2 y^2$'dir [@rfc8032, Kısım 5.1]. Bu, tam olarak @def:eccp-edwards içindeki biçim değildir, ama $p \equiv 1 \pmod 4$'tür, bu yüzden bir $i \in \mathbb{F}_p$ için $-1 = i^2$ olur. $(x, y) \mapsto (i x, y)$ dönüşümü eğriyi $X^2 + y^2 = 1 - d X^2 y^2$ eğrisine gönderir. Bir program $d$'nin, dolayısıyla $-d$'nin de, $p$ modülünde bir kare olmadığını kontrol eder. Dolayısıyla @thm:eccp-edwards-complete, $d$ yerine $-d$ ile uygulanır. Dönüşümle geri taşındığında @eq:eccp-edwards-add şu hâle gelir:
$$ (x_1, y_1) + (x_2, y_2) = \left( \frac{x_1 y_2 + y_1 x_2}{1 + t}, \; \frac{y_1 y_2 + x_1 x_2}{1 - t} \right) , \qquad t = d x_1 x_2 y_1 y_2 , $$
burada ikinci kesrin payında artı işareti vardır, çünkü $(i x_1)(i x_2) = -x_1 x_2$ olur. Bütün nokta çiftlerini tek bir formül toplar, bu yüzden kodda anahtara bağlı hiçbir durum ayrımı yoktur. $B$ taban noktasının mertebesi $L = 2^{252} + 27\,742\,317\,777\,372\,353\,535\,851\,937\,790\,883\,648\,493$ asalıdır ve noktalar grubunun $8L$ elemanı vardır.

::: algorithm alg:dsig-eddsa (Ed25519)
1. anahtar: düzgün dağılımlı 32 baytlık bir $k$ kelimesi; $a$ ve $\mathit{prefix}$, $\mathrm{SHA512}(k)$'nin iki yarısıdır
2. $\quad$ $a$ içinde en düşük üç biti ve en yüksek biti sıfırlayın, ikinci en yüksek biti 1 yapın; $a$'yı küçük uçlu sırayla bir $s$ tam sayısı olarak okuyun
3. $\quad$ açık anahtar, $A = [s] B$'nin 32 baytlık kodlamasıdır: $y$ ve $x$'in en düşük biti
4. $M$'yi imzalama: $r := \mathrm{SHA512}(\mathit{prefix} \,\|\, M) \bmod L$ ve $R := [r] B$
5. $\quad$ $e := \mathrm{SHA512}(R \,\|\, A \,\|\, M) \bmod L$ ve $S := (r + e s) \bmod L$; $(R, S)$'yi 64 bayt olarak döndürün
6. $M$ için $(R, S)$'yi doğrulama: $R$ ya da $A$ bir noktanın kodu değilse ya da $S \ge L$ ise reddedin
7. $\quad$ $e := \mathrm{SHA512}(R \,\|\, A \,\|\, M) \bmod L$; $[8][S] B = [8] R + [8][e] A$ ise kabul edin
:::

Satır 4, $F$ fonksiyonu olarak gizli önekle anahtarlanan SHA-512'nin kullanıldığı, @prop:dsig-deterministic içindeki deterministik nonce'tur. $L$ modülüne indirgenen 512 bitlik bir değerin düzgün dağılıma istatistiksel uzaklığı $L/2^{512} < 2^{-259}$'dan küçüktür. Satır 5, özette $A$ açık anahtarı da bulunan bir Schnorr cevabıdır. Grubun $8L$ noktası vardır, bu yüzden $R$ ve $A$'nın mertebesi 8'i bölen bir parçası olabilir ve satır 7'deki 8 çarpanı onu yok eder. Algoritma RFC 8032'yi izler [@rfc8032, Kısım 5.1.5-5.1.7]. `signatures` paketi onu büyük tam sayılar ve afin noktalarla gerçekleştirir. Testleri RFC'nin ilk test vektörünü kontrol eder ve 100 rastgele anahtar ve mesaj üzerinde anahtarları ve imzaları Go kütüphanesi `crypto/ed25519` ile karşılaştırır.

İmzalama ve doğrulama kodu aşağıdaki gibidir; cisim aritmetiği ile noktaların kodlanması ve kodlarının çözülmesi aynı dosyadadır.

```go file=examples/C9/signatures/eddsa.go region=eddsa
// edExpand hashes the 32-byte private key: the pruned first half is the
// secret scalar s, and the second half is the prefix for the nonces.
func edExpand(priv []byte) (s *big.Int, prefix []byte) {
    h := sha512.Sum512(priv)
    a := h[:32]
    a[0] &= 248
    a[31] &= 127
    a[31] |= 64
    return leInt(a), h[32:]
}

// EdPublic returns the encoding of A = [s]B.
func EdPublic(priv []byte) []byte {
    s, _ := edExpand(priv)
    return EdEncode(EdMul(s, edB))
}

// edHash returns SHA-512 of the parts, read little-endian, modulo L.
func edHash(parts ...[]byte) *big.Int {
    h := sha512.New()
    for _, b := range parts {
        h.Write(b)
    }
    return new(big.Int).Mod(leInt(h.Sum(nil)), edL)
}

// EdSign returns the 64-byte signature R || S on msg. The nonce
// r = H(prefix || M) depends on the message and a secret, not on a
// random source.
func EdSign(priv, msg []byte) []byte {
    s, prefix := edExpand(priv)
    A := EdEncode(EdMul(s, edB))
    r := edHash(prefix, msg)
    R := EdEncode(EdMul(r, edB))
    k := edHash(R, A, msg)
    S := new(big.Int).Mul(k, s)
    S.Add(S, r).Mod(S, edL)
    return append(R, leBytes(S)...)
}

// EdVerify checks [8][S]B = [8]R + [8][k]A with k = H(R || A || M).
func EdVerify(pub, msg, sig []byte) bool {
    if len(sig) != 64 {
        return false
    }
    A, ok1 := EdDecode(pub)
    R, ok2 := EdDecode(sig[:32])
    S := leInt(sig[32:])
    if !ok1 || !ok2 || S.Cmp(edL) >= 0 {
        return false
    }
    k := edHash(sig[:32], pub, msg)
    eight := big.NewInt(8)
    left := EdMul(eight, EdMul(S, edB))
    right := EdMul(eight, EdAdd(R, EdMul(k, A)))
    return left.equal(right)
}
```

::: check chk:dsig-dsa
1. $m$ için bir $(r, s)$ ECDSA imzası verildiğinde, $m$ için anahtar olmadan ikinci bir imza verin.
2. @ex:dsig-ecdsa-nonce içinde $678 \cdot 32 \equiv 100 + 252 \cdot 345 \pmod{1021}$ olduğunu kontrol edin.
3. Bir imzalayan deterministik nonce'lar kullanıyor ve aynı mesajı iki kez imzalıyor. Bir gözlemci ne öğrenir?
:::
