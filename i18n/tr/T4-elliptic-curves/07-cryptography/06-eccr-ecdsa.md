---
title: İmzalar
source: content/T4-elliptic-curves/07-cryptography/06-eccr-ecdsa.md
source_hash: "34df0e36"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir imza, herkesin bir iletinin bir sırrın sahibinden geldiğini, sırrı öğrenmeden kontrol etmesini sağlar. Eğriler üzerinde yaygın olarak kullanılan şema, ElGamal imzasının bir çeşididir ve NIST tarafından standartlaştırılmıştır [@fips1864].

## Algoritma

$\mathbb{F}_p$ üzerinde bir $E$ eğrisi ve mertebesi $N$ asal olan bir $G$ noktası seçin. Bir ileti önce $N$ modülünde bir $h$ tam sayısına özetlenir. Go'daki oyuncak gruplarda $h$, iletinin SHA-256 özetinin $N$ modülünde indirgenmiş hâlidir. Bir $R$ noktası için $x(R)$ değerini $[0, p - 1]$ aralığında bir tam sayı olarak okuyun.

::: definition def:eccr-ecdsa (ECDSA)
Aşağıdaki imza yöntemine **eliptik eğri dijital imza algoritması** (elliptic curve digital signature algorithm) denir. Bu yöntemde gizli anahtar $1 \leq d < N$ olan bir $d$ tam sayısı, açık anahtar ise $Q = dG$ noktasıdır.

1. $h$ değerini imzalamak için $1 \leq k < N$ olacak şekilde rastgele bir $k$ nonce'u seçin. $r = x(kG) \bmod N$ ve $s = k^{-1}(h + rd) \bmod N$ alın. $r = 0$ ya da $s = 0$ ise yeni bir $k$ seçin. İmza $(r, s)$ çiftidir.
2. $h$ üzerindeki $(r, s)$ imzasını doğrulamak için $1 \leq r, s < N$ olduğunu kontrol edin. $w = s^{-1} \bmod N$, $u_1 = hw \bmod N$ ve $u_2 = rw \bmod N$ alın. $X = u_1 G + u_2 Q$ afin olduğunda ve $x(X) \bmod N = r$ olduğunda imzayı kabul edin.
:::

::: proposition prop:eccr-ecdsa-correct (İmzalar doğrulanır)
@def:eccr-ecdsa ile $d$ gizli anahtarı kullanılarak yapılan bir $(r, s)$ imzası, $Q = dG$ açık anahtarıyla doğrulamadan geçer.
:::

İspat @exr:eccr-ecdsa-proof alıştırmasındadır. Bilinenlere göre $s$ değerini yalnızca $d$'nin sahibi üretebilir: ayrık logaritmayı çözmekten daha hızlı bilinen bir sahtecilik yöntemi yoktur.

::: example ex:eccr-ecdsa-small ($\mathbb{F}_{97}$ üzerinde bir imza)
$\mathbb{F}_{97}$ üzerinde $y^2 = x^3 + x + 4$ eğrisini alın. Eğrinin 89 noktası vardır ve 89 asaldır, bu yüzden $G = (0, 2)$ noktasının mertebesi $N = 89$'dur. $d = 13$ olsun, böylece $Q = 13G = (41, 75)$ olur.

$h = 50$ değerini $k = 20$ ile imzalayalım: $kG = (61, 58)$, yani $r = 61$. Sonra $k^{-1} = 49$, çünkü $20 \cdot 49 = 980 = 11 \cdot 89 + 1$. Böylece $s = 49(50 + 61 \cdot 13) = 49 \cdot 843 \equiv 49 \cdot 42 = 2058 \equiv 11 \pmod{89}$. İmza $(61, 11)$ olur.

Doğrulamak için: $w = 11^{-1} = 81$, çünkü $11 \cdot 81 = 891 = 10 \cdot 89 + 1$. Sonra $u_1 = 50 \cdot 81 \bmod 89 = 45$ ve $u_2 = 61 \cdot 81 \bmod 89 = 46$. Şimdi $45G = (4, 13)$ ve $46Q = (38, 20)$ olur, toplamları da $(61, 58)$'dir. Bunun $x$ koordinatı $61 = r$'dir, yani imza doğrulamadan geçer.
:::

## Nonce

$k$ nonce'u gizli, rastgele ve her imza için yeni olmalıdır. Sızarsa $N$ modülünde $d = (sk - h)/r$ olur. Tekrarlanırsa sızar.

::: proposition prop:eccr-nonce-reuse (Tekrarlanan bir nonce anahtarı verir)
$(r, s_1)$ ve $(r, s_2)$, sırasıyla $h_1$ ve $h_2$ üzerinde, aynı $d$ gizli anahtarı ve aynı $k$ nonce'u ile yapılmış imzalar olsun ve $h_1 \not\equiv h_2 \pmod{N}$ olsun. O zaman $s_1 \not\equiv s_2$ olur ve
$$ k \equiv \frac{h_1 - h_2}{s_1 - s_2}, \qquad d \equiv \frac{s_1 k - h_1}{r} \pmod{N}. $$ {#eq:eccr-nonce}
:::

::: proof
Aynı $k$ aynı $r$ değerini verir. Tanım gereği $N$ modülünde $s_1 k \equiv h_1 + rd$ ve $s_2 k \equiv h_2 + rd$ olur. Çıkaralım: $(s_1 - s_2)k \equiv h_1 - h_2 \not\equiv 0$. Yani $s_1 \not\equiv s_2$ olur ve $N$ asal olduğu için bölebiliriz, bu da $k$'yi verir. Sonra $rd \equiv s_1 k - h_1$ olur ve $r \not\equiv 0$ olduğundan $d$ bulunur.
:::

Bu uzak bir tehlike değildir: her imza için aynı $k$'yi kullanan yazılımlardan imza anahtarları pratikte ele geçirilmiştir. Birçok uygulama artık $k$'yi $d$ ve $h$'den bir özet fonksiyonuyla türetir. Böylece $k$ her ileti için sabittir ama tahmin edilemez.

## Kullanılan eğriler

Bugün eliptik eğri trafiğinin büyük bölümünü iki eğri taşır.

NIST'in P-256 eğrisi, $\mathbb{F}_p$ üzerinde $y^2 = x^3 - 3x + b$ eğrisidir; burada
$$ p = 2^{256} - 2^{224} + 2^{192} + 2^{96} - 1, $$ {#eq:eccr-p256}
ve $b$, 256 bitlik sabit bir sayıdır [@fips1864]. $E(\mathbb{F}_p)$ grubunun mertebesi asal bir $N$'dir, yani kofaktör 1'dir. $a = -3$ seçimi, @eq:eccr-jacobian-double ile verilen ikiye katlama formülünde bir çarpmadan tasarruf sağlar. $p$'nin özel biçimi, $p$ modülünde indirgemeyi ucuz kılar.

Bernstein'ın Curve25519 eğrisi, $\mathbb{F}_p$ üzerinde $p = 2^{255} - 19$ ile $y^2 = x^3 + 486662x^2 + x$ eğrisidir [@bernstein2006]. Montgomery biçimindedir ve yalnızca $x$ koordinatlarıyla @sec:eccr-scalar kısmındaki merdiven için yapılmıştır. Grubunun $8\ell$ noktası vardır; burada
$$ \ell = 2^{252} + 27742317777372353535851937790883648493 $$ {#eq:eccr-25519}
asaldır, taban noktasının $x$ değeri 9'dur ve mertebesi $\ell$'dir. Sabitleri herkesin bildiği bir kuralla, gereken özelliklere sahip en küçük $A$ olarak seçilmiştir. Bu, sabitleri açıklanmamış bir tohumdan gelen eğriler üzerinde duran şüpheye bir cevaptır.

Bir noktanın tamamıyla gönderilmesi gerekmez. $x$ verildiğinde denklem, $c = x^3 + ax + b$ olmak üzere $y^2 = c$ değerini belirler, yani $y$ iki karekökten biridir. Bunlar $y$ ve $p - y$'dir; biri çift sayı, öbürü tek sayıdır. Böylece $x$ ve $y$'nin paritesi, 64 bayt yerine 32 bayt ve bir bitle noktayı belirler. P-256 için $p \equiv 3 \pmod 4$ olur ve alıcı bir kökü şöyle bulur:
$$ z = c^{(p + 1)/4} \bmod p . $$ {#eq:eccr-sqrt}
Gerçekten de $c$ bir kare olduğundan [[euler-criterion|Euler ölçütü]] (@thm:qres-euler-criterion) gereğince $c^{(p - 1)/2} = 1$ olur ve $z^2 = c \cdot c^{(p - 1)/2} = c$ çıkar. Alıcı, $z$ ile $p - z$ arasından gönderilen pariteye sahip olanı tutar. P-256'nın taban noktası için $z$ kökü $y$'nin kendisidir ve tek sayıdır.

İşte Go'daki oyuncak sürüm. Grubu, 61 bitlik $2^{61} - 1$ asalı üzerinde, asal sayıda noktası olan bir eğridir.

```go file=examples/T4/ecc/toy.go region=ecdsa
// Sign signs the hash h with the secret d and the nonce k, which must be
// random in [1, N - 1] and never used twice: r = x(kG) mod N and
// s = (h + rd)/k mod N.
func (g Group) Sign(d, h, k *big.Int) (Signature, error) {
    r := new(big.Int).Mod(g.Mul(k, g.G).X, g.N)
    s := new(big.Int).Mul(r, d)
    s.Add(s, h).Mul(s, new(big.Int).ModInverse(k, g.N)).Mod(s, g.N)
    if r.Sign() == 0 || s.Sign() == 0 {
        return Signature{}, ErrBadNonce
    }
    return Signature{r, s}, nil
}

// Verify checks a signature of h for the public key Q: with w = 1/s,
// the point (hw)G + (rw)Q must have x-coordinate r modulo N.
func (g Group) Verify(Q Point, h *big.Int, sig Signature) bool {
    if sig.R.Sign() <= 0 || sig.R.Cmp(g.N) >= 0 || sig.S.Sign() <= 0 || sig.S.Cmp(g.N) >= 0 {
        return false
    }
    w := new(big.Int).ModInverse(sig.S, g.N)
    u1 := new(big.Int).Mul(h, w)
    u2 := new(big.Int).Mul(sig.R, w)
    X, err := g.E.Add(g.Mul(u1, g.G), g.Mul(u2, Q))
    if err != nil || X.Inf {
        return false
    }
    return new(big.Int).Mod(X.X, g.N).Cmp(sig.R) == 0
}
```

::: pitfall pit:eccr-toy-not-secure (Oyuncak kod güvenli değildir)
Go'daki oyuncak grup GÜVENLİ DEĞİLDİR. Mertebesi $2^{61}$ civarındadır, bu yüzden @sec:eccr-attacks kısmındaki rho yöntemi bir anahtarı yaklaşık $2^{31}$ adımda bulur; bu, bir dizüstü bilgisayarda birkaç dakika eder. Kod ayrıca zamanlama bilgisi sızdırır ve nonce'u çağıran taraftan alır. Kodu formülleri kontrol etmek için kullanın, hiçbir şeyi imzalamak için kullanmayın.
:::

::: check chk:eccr-ecdsa
1. @ex:eccr-ecdsa-small örneğinde, $k^{-1} = 49$, $h = 50$, $r = 61$ ve $d = 13$ değerlerinden $s = 11$ çıktığını kontrol edin.
2. Doğrulama neden $s = 0$ değerini reddeder ve $w$ ne olurdu?
3. Aynı açık anahtar altında aynı $r$ değerine sahip iki imza ortaya çıkıyor. Neyden şüphelenmelisiniz?
:::
