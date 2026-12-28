---
title: Kullanımdaki eğriler
source: content/C9-cryptography/07-elliptic-curves/01-eccp-opening.md
source_hash: "b006403a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

T4, sonlu bir cisim üzerindeki her eliptik eğride noktaların nasıl toplanacağını ve Diffie ve Hellman'ın değişiminin noktalar grubu üzerinde nasıl kurulacağını gösterdi (@def:eccr-ecdh). Miller ve Koblitz bu grupları kriptografi için birbirinden bağımsız olarak önerdi [@miller1986; @koblitz1987]. Ama formüller her eğri üzerinde çalışır ve her eğrinin güvenli olduğu doğru değildir. Hangi eğrileri kullanıyoruz ve neden onları? Bu bölüm soruyu iki yönde cevaplar. Bazı eğrilerin ayrık logaritmayı kolaylaştıran gizli bir yapısı vardır ve iyi bir eğri bundan kaçınmalıdır. İyi bir eğri iyi programlar da gerektirir: istisnası olan bir formül süreyi sızdırır, girdisini kontrol etmeyen bir alıcı da anahtarını sızdırır. Bu kısım kullanımdaki eğrilerin adlarını verir, boyutlarını açıklar ve ikinci tehlikeyi küçük bir eğri üzerinde gösterir.

## Kullanımdaki üç eğri

Bu bölümde standartlardan üç eğri örnek olarak kullanılır. Aşağıdaki parametreleri standartlardan kopyalanmıştır.

| eğri | cisim | denklem | eş çarpan | kaynak |
| --- | --- | --- | --- | --- |
| P-256 | $p = 2^{256} - 2^{224} + 2^{192} + 2^{96} - 1$ | $y^2 = x^3 - 3x + b$ | 1 | [@sp800186, Kısım 3.2.1.3] |
| Curve25519 | $p = 2^{255} - 19$ | $v^2 = u^3 + 486662u^2 + u$ | 8 | [@sp800186, Kısım 3.2.2.1] |
| secp256k1 | $p = 2^{256} - 2^{32} - 977$ | $y^2 = x^3 + 7$ | 1 | [@secg2010, Kısım 2.4.1] |

P-256 için $b$ katsayısı `0x5ac635d8 aa3a93e7 b3ebbd55 769886bc 651d06b0 cc53b0f6 3bce3c3e 27d2604b`'dir ve noktalar grubunun mertebesi asal $n$ = `0xffffffff 00000000 ffffffff ffffffff bce6faad a7179e84 f3b9cac2 fc632551` sayısıdır. Curve25519'un grubunun mertebesi, $n = 2^{252} + 27\,742\,317\,777\,372\,353\,535\,851\,937\,790\,883\,648\,493$ asalı ile $8n$'dir. secp256k1 grubunun mertebesi asal `0xffffffff ffffffff ffffffff fffffffe baaedce6 af48a03b bfd25e8c d0364141` sayısıdır. Üçünde de taban noktanın mertebesi yaklaşık 256 bitlik bir asaldır ve bir program üç $n$ değerinin asal olduğunu doğrulamıştır. P-256, NIST standardının bir eğrisidir. Curve25519, @alg:eccr-ladder içindeki merdivenle birlikte, Bernstein'ın Montgomery biçimindeki eğrisidir [@bernstein2006] ve @sec:eccp-edwards onunla Edwards biçiminde yeniden karşılaşır. secp256k1 eğrisinin, katları daha hızlı hesaplatan bir endomorfizması vardır; bu, @sec:eccp-endomorphisms kısmının konusudur.

## Neden 256 bit

Bu eğriler üzerinde ayrık logaritma için bilinen en iyi algoritmalar, Bölüm 6'nın genel algoritmalarıdır. Rho yaklaşık $\sqrt{\pi n/2}$ adım gerektirir (@thm:eccr-rho-bound); Shoup sınırı da genel bir algoritmanın $\frac12$ olasılıkla başarılı olması için yaklaşık $\sqrt{n}$ işlem gerektiğini söyler (@thm:dlgc-generic-bound). $n \approx 2^{256}$ için bu, yaklaşık $2^{128}$ işlemdir. SP 800-186 kuralı şöyle ifade eder: “bir eliptik eğrinin mertebesi n olan bir taban noktası varsa güvenlik gücü, n'nin bit uzunluğunun yaklaşık yarısı olacaktır” [@sp800186, Kısım 3.1.2]. Bu eğriler için daha hızlı bir algoritmanın var olmadığı bir teorem değildir. Bu bir varsayımdır ve 2026 itibarıyla verimli bir algoritma bilinmemektedir.

RSA farklıdır. Sayı cismi eleği bir $N$ modülünü alt üstel sürede çarpanlarına ayırır (@eq:rsac-nfs-cost), bu yüzden modül, güvenlik gücünden çok daha hızlı büyümelidir. NIST SP 800-57 ikisini eşleştirir: 128 bitlik bir güç için 3072 bitlik RSA modüllerini ve 256 ile 383 bit arasındaki eğri gruplarını verir [@barker2020, Tablo 2]. @fig:eccp-sizes onun tablosunu gösterir. SEC 2, secp256k1 için aynı eşleştirmeyi yapar [@secg2010, Tablo 1]. Curve25519'un bir açık anahtarı 32 bayt uzunluğundadır [@bernstein2006]; 3072 bitlik bir modül ise 384 bayttır.

::: figure fig:eccp-sizes {fig=c9-eccp-sizes width=0.75}
Aynı güvenlik gücü için anahtar boyutları, NIST SP 800-57 Kesim 1, Revizyon 5 (2020), Tablo 2'ye göre. Siyah çizgi RSA modülünün boyutudur. Renkli çizgi, bir eğri grubunun mertebesinin en küçük boyutudur, yani gücün iki katıdır; üzerindeki çubuk da tablonun verdiği aralıktır. Ölçek logaritmiktir. RSA boyutları daha hızlı büyür, çünkü sayı cismi eleği alt üsteldir, oysa eğriler üzerindeki genel yöntemler yaklaşık $\sqrt{n}$ adım gerektirir.
:::

## Örnek eğriler

$\mathbb{F}_{1019}$ üzerindeki üç eğri bölüm boyunca örnek olarak kullanılır. Her biri bir eğri türünü temsil eder ve noktalarını bir program saymıştır.

| eğri | denklem | noktalar | rol |
| --- | --- | --- | --- |
| asal eğri | $y^2 = x^3 - 3x + 41$ | 1021, bir asal | P-256 gibi bir eğri |
| süpertekil eğri | $y^2 = x^3 + x$ | $1020 = 2^2 \cdot 3 \cdot 5 \cdot 17$ | eşleşmesi olan bir eğri |
| anormal eğri | $y^2 = x^3 + 5x + 33$ | $1019 = p$ | logaritması kolay bir eğri |

Asal eğride P-256'daki gibi $a = -3$'tür ve nokta sayısı asaldır, bu yüzden her $G \ne O$ noktası grubun tamamını üretir. $2G = (974, 532)$ olan $G = (2, 166)$ noktasını kullanıyoruz. @fig:eccp-running onun noktalarını gösterir. Süpertekil eğri @sec:eccp-mov ve @sec:eccp-pairings kısımlarında, anormal eğri @sec:eccp-anomalous kısmında geri döner.

## Eğri üzerinde olmayan bir nokta

Grup işleminin formülleri $b$ katsayısını içermez. Aldığı bir $Q$ noktası için kontrol yapmadan $kQ$'yu hesaplayan bir alıcı, $Q$ hangi eğri üzerindeyse o eğri üzerinde hesap yapar.

::: proposition prop:eccp-invalid-curve (Eğrinin dışındaki bir nokta)
$p > 3$ bir asal, $E : y^2 = x^3 + ax + b$, $\mathbb{F}_p$ üzerinde bir eğri ve $k$ bir tam sayı olsun.

1. $b' \in \mathbb{F}_p$ için $4a^3 + 27b'^2 \ne 0$ ve $E' : y^2 = x^3 + ax + b'$ olsun. $E$ için olan formüllerle ikiye katla ve topla yöntemi (@alg:eccr-double-add), bir $Q \in E'(\mathbb{F}_p)$ noktasında çalıştırıldığında $E'(\mathbb{F}_p)$ grubundaki $kQ$ katını döndürür.
2. Her $(x_0, y_0) \in \mathbb{F}_p^2$ ikilisi, $b' = y_0^2 - x_0^3 - ax_0$ olmak üzere $y^2 = x^3 + ax + b'$ eğrisi üzerindedir.
3. $0 \le k < n$ olsun. $Q_1, \dots, Q_r$, böyle eğriler üzerinde mertebeleri $\ell_1, \dots, \ell_r$ olan noktalar olsun; burada $\ell_i$ sayıları ikişer ikişer aralarında asaldır ve $\ell_1 \cdots \ell_r \ge n$'dir. O zaman $kQ_1, \dots, kQ_r$ noktaları $k$'yi belirler ve $k$, onlardan en çok $\ell_1 + \dots + \ell_r$ nokta toplamasıyla bulunabilir.
4. $\#E(\mathbb{F}_p) = n$ asal olsun. Alıcı $O$'yu ve $E$'nin denklemini sağlamayan her ikiliyi reddederse kabul ettiği her noktanın mertebesi $n$'dir.
:::

::: proof
1. Formüller, eğimi $(y_2 - y_1)/(x_2 - x_1)$ ya da $(3x_1^2 + a)/(2y_1)$ olan @eq:glaw-short-add ile $O$ ve $P_2 = -P_1$ için kurallardır. Hiçbiri $b$'yi içermez. @prop:glaw-formulas önermesinin $E'$ için yapılan türetimi aynı formülleri verir ve @thm:glaw-group-law gereğince bunlar $E'(\mathbb{F}_p)$'nin grup işlemidir. Bu yüzden algoritmanın her ikiye katlaması ve her toplaması, $E'(\mathbb{F}_p)$ içinde bir ikiye katlama ya da toplamadır ve çıktı oradaki $kQ$'dur.
2. $y_0^2 = x_0^3 + ax_0 + b'$ denklemini $b'$ için çözün.
3. $r_i = k \bmod \ell_i$ olsun. $Q_i$'nin mertebesi $\ell_i$ olduğundan $kQ_i = r_iQ_i$ olur ve $O, Q_i, 2Q_i, \dots, (\ell_i - 1)Q_i$ katları birbirinden farklıdır. Demek ki $r_i$, $jQ_i = kQ_i$ olan tek $j < \ell_i$'dir ve $Q_i, 2Q_i, \dots$ listesi onu $\ell_i$'den az toplamadan sonra bulur. Çin kalan teoremi gereğince $r_i$ kalanları $k$'yi $\ell_1 \cdots \ell_r$ modülünde belirler ve $0 \le k < n \le \ell_1 \cdots \ell_r$ olduğundan $k$'yi belirler.
4. Kabul edilen bir $Q \ne O$ noktası $E(\mathbb{F}_p)$ içindedir. Lagrange teoremi gereğince mertebesi $n$ asalını böler ve 1 değildir, bu yüzden $n$'dir.
:::

1, 2 ve 3. maddeleri kullanan bir saldırıya **geçersiz eğri saldırısı** (invalid curve attack) denir. Biehl, Meyer ve Müller eğriler üzerindeki böyle saldırılara dikkat çekti [@biehl2000]; bundan önce Lim ve Lee aynı düşünceyi $p$ modülündeki sayı grupları için betimlemişti [@limlee1997]. Tarihçesi [@bernstein2006, Kısım 3] içindedir. Saldırgana en yalın erişimi, $kQ$ noktasının kendisini veriyoruz. $kQ$'yu yalnızca bir anahtar olarak kullanan bir alıcı daha az şey verir, ama saldırgan $kQ$'nun her defasında bir tahminini test edebiliyorsa $\ell$ tahmin yine $k \bmod \ell$ değerini verir.

::: algorithm alg:eccp-invalid-curve (Küçük gruplardan anahtar)
Girdi: mertebesi asal $n$ olan bir $G$ noktasıyla $\mathbb{F}_p$ üzerinde bir $E : y^2 = x^3 + ax + b$ eğrisi ve bir $K = kG$ açık anahtarı. Ayrıca çarpımları en az $n$ olan farklı $\ell_1, \dots, \ell_r$ asalları ve aldığı her $Q$ noktası için $kQ$ döndüren bir alıcı.

1. Her $i$ için, $4a^3 + 27b'^2 \ne 0$ olan ve $\ell_i$'nin $E' : y^2 = x^3 + ax + b'$ eğrisinin nokta sayısını böldüğü bir $b' \ne b$ ile mertebesi $\ell_i$ olan bir $Q_i \in E'(\mathbb{F}_p)$ noktası bulun.
2. $Q_i$'yi gönderin ve $R_i = kQ_i$ alın.
3. $E'$ üzerinde $Q_i, 2Q_i, \dots$ noktalarını hesaplayarak $r_iQ_i = R_i$ olan $r_i < \ell_i$ sayısını bulun.
4. Bütün $i$ için $k_0 \equiv r_i \pmod{\ell_i}$ olan, $\ell_1 \cdots \ell_r$ modülündeki $k_0$'ı bulun.
5. $0 \le k < n$ ve $kG = K$ olan $k \equiv k_0$ değerini döndürün.
:::

Adım 1 işe yarar, çünkü $b'$ değiştikçe $E'$'nün nokta sayısı Hasse aralığında dolaşır. Asal eğri için, $4a^3 + 27b'^2 \ne 0$ olan 1017 $b'$ değerinden 917'si, nokta sayısının en çok 11 olan bir asal çarpanı bulunan bir eğri verir. @prop:eccp-invalid-curve gereğince adım 5'in cevabı doğrudur.

```go file=examples/C9/curves/invalid.go region=invalid
// Receiver holds a secret k and answers each point Q with kQ, computed by
// the formulas of Curve.Add, which use A but not B. With Check set it first
// rejects O and every point that is not on E, as in the partial public key
// validation of SP 800-186, Appendix D.1.1.1.
type Receiver struct {
    E     Curve
    k     int64
    Check bool
}

// Answer returns kQ and true, or O and false when the check rejects Q.
func (r Receiver) Answer(Q Point) (Point, bool) {
    if r.Check && (Q.Inf || !r.E.On(Q)) {
        return O, false
    }
    R, _ := r.E.Mul(r.k, Q)
    return R, true
}

// SmallPoint returns the least b' != E.B with 4A^3 + 27b'^2 != 0 for which
// y^2 = x^3 + Ax + b' has a number of points divisible by the prime l, and
// the point of order l with the least x, and of the two with this x the one
// with the least y.
func (E Curve) SmallPoint(l int64) (int64, Point) {
    p := E.M
    for b := int64(0); b < p; b++ {
        if b == E.B || Mod(4*E.A*E.A%p*E.A+27*b*b, p) == 0 {
            continue
        }
        F := Curve{E.A, b, p}
        if F.Count()%l != 0 {
            continue
        }
        for _, Q := range F.Points() {
            if R, _ := F.Mul(l, Q); R.Inf {
                if 2*Q.Y > p {
                    Q = F.Neg(Q)
                }
                return b, Q
            }
        }
    }
    return 0, O
}

// InvalidCurveAttack finds the secret of r from points of the prime orders
// ls, whose product must be at least the order n of G. For each l it sends
// one point Q of order l and finds k mod l by a search among 0, Q, 2Q, ...
// It joins the residues by the Chinese remainder theorem and checks the
// result against the public key K = kG. It returns the key, the number of
// points sent, and false if the receiver rejected a point.
func InvalidCurveAttack(r Receiver, n int64, G, K Point, ls []int64) (int64, int, bool) {
    F := Curve{r.E.A, 0, r.E.M}
    x, m := int64(0), int64(1) // k = x mod m
    for i, l := range ls {
        b, Q := r.E.SmallPoint(l)
        F.B = b
        R, ok := r.Answer(Q)
        if !ok {
            return 0, i + 1, false
        }
        j, S := int64(0), O
        for S != R {
            S, _ = F.Add(S, Q)
            j++
        }
        // Join x mod m with j mod l.
        for x%l != j%l {
            x += m
        }
        m *= l
    }
    for k := x; k < n; k += m {
        if P, _ := r.E.Mul(k, G); P == K {
            return k, len(ls), true
        }
    }
    return 0, len(ls), false
}
```

::: example ex:eccp-invalid-curve (Asal eğriye saldırı)
Alıcı, asal eğri üzerinde $k = 437$'yi tutar; açık anahtarı $K = 437G = (678, 407)$'dir. Çarpımları $2310 \ge 1021$ olan $2, 3, 5, 7, 11$ asallarını alın. $y^2 = x^3 - 3x$ eğrisinin ($b' = 0$) $1020 = 2^2 \cdot 3 \cdot 5 \cdot 17$ noktası, $y^2 = x^3 - 3x + 11$ eğrisinin $1001 = 7 \cdot 11 \cdot 13$ noktası vardır. Program bunların üzerinde aşağıdaki noktaları seçer, gönderir ve cevapları okur.

| $\ell$ | $b'$ | $Q$ | $kQ$ cevabı | $k \bmod \ell$ |
| --- | --- | --- | --- | --- |
| 2 | 0 | $(0, 0)$ | $(0, 0)$ | 1 |
| 3 | 0 | $(581, 315)$ | $(581, 704)$ | 2 |
| 5 | 0 | $(612, 34)$ | $(869, 846)$ | 2 |
| 7 | 11 | $(78, 268)$ | $(800, 737)$ | 3 |
| 11 | 11 | $(83, 396)$ | $(475, 862)$ | 8 |

$\ell = 3$ için cevap $-Q$'dur, bu yüzden $k \equiv 2 \pmod 3$ olur. Çin kalan teoremi $k \equiv 437 \pmod{2310}$ verir ve $437G = K$ bunu doğrular (@fig:eccp-invalid). Beş nokta yetti ve aramalar $2 + 3 + 5 + 7 + 11 = 28$'den az toplama gerektirdi. Tek bir nokta da yeter: $y^2 = x^3 - 3x + 11$ üzerindeki $Q = (0, 101)$ noktasının mertebesi 1001'dir, alıcı $kQ = (61, 893)$ cevabını verir ve Pohlig ve Hellman (@prop:eccr-pohlig-hellman) $k \bmod 1001 = 437$ verir. Program saldırıyı 1'den 1020'ye kadar her anahtar için çalıştırdı ve hepsini buldu.
:::

::: figure fig:eccp-invalid {fig=c9-eccp-invalid width=0.9}
@ex:eccp-invalid-curve içindeki beş küçük grup. Her çember, bir $y^2 = x^3 - 3x + b'$ eğrisi üzerindeki, mertebesi asal $\ell$ olan bir $Q$ noktasının $jQ$ katlarını taşır; $O$ en üsttedir ve $Q$, saat yönünde sonraki noktadır. Dolu nokta, alıcının $kQ = (k \bmod \ell)Q$ cevabıdır. Beş kalan $k = 437$ verir.
:::

Savunma, @prop:eccp-invalid-curve önermesinin 4. maddesidir. SP 800-186 buna kısmi açık anahtar doğrulaması der: $O$'yu reddedin, $[0, p - 1]$ dışındaki koordinatları reddedin ve $y^2 = x^3 + ax + b$ denklemini kontrol edin [@sp800186, Ek D.1.1.1]. Tam doğrulama ayrıca $nQ = O$ olduğunu kontrol eder [@sp800186, Ek D.1.1.2]. P-256 gibi asal mertebeli bir eğri için, madde 4 gereğince, ikisi aynıdır. Bu kontrolü yapan bir program saldırıya hiçbir şey vermez: Go paketinin alıcısı ilk noktayı reddeder.

Yalnızca $x$ kullanan bir merdiven başka bir argüman gerektirir. Her $x \in \mathbb{F}_p$, eğrinin ya da onun kuadratik burgusunun bir noktasının $x$ koordinatıdır; bu yüzden $x$ üzerinde çalışan ve kontrol yapmayan bir merdiven, iki gruptan birinde hesap yapar. Curve25519 bunun zararsız olacağı biçimde seçilmiştir. Grubunun mertebesi $8n$, burgusunun mertebesi ise $n_1$ asal olmak üzere $4n_1$'dir [@sp800186, Kısım 3.2.2.1]. Gizli anahtarları tanım gereği 8'in katlarıdır, bu yüzden mertebesi 1, 2, 4 ya da 8 olan, var olan tek küçük parçalar $k \bmod 8 = 0$ verir [@bernstein2006, Kısım 3]. Bir eğri ancak onu kullanan programlarla birlikte güvenli olabilir.

::: check chk:eccp-opening
1. $(2, 166)$'nın $\mathbb{F}_{1019}$ üzerindeki asal eğri üzerinde olduğunu kontrol edin.
2. @ex:eccp-invalid-curve içinde $\ell = 2$ için cevap $Q$'nun kendisidir. Çift bir anahtar için ne olurdu?
3. Denklemin kontrolü, eş çarpanı 4 olan bir eğriyi neden korumaz ve alıcı başka neyi test etmelidir?
:::
