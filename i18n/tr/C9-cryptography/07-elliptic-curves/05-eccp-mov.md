---
title: Gömme derecesi ve MOV saldırısı
source: content/C9-cryptography/07-elliptic-curves/05-eccp-mov.md
source_hash: "ec0bada0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Anormal eğrilere saldırı, ayrık logaritmayı $\mathbb{F}_p$'nin toplamsal grubuna taşıdı. T4'ün Weil eşleşmesi onu çarpımsal bir gruba, bir genişleme cisminin birim köklerine taşır. Orada indis hesabı uygulanır (@sec:dlgc-index-calculus) ve alt üstel sürede çalışır. Genişleme çok büyük olabilir ve o zaman taşıma hiçbir şey kazandırmaz. Belirleyici olan onun derecesi, yani gömme derecesidir. Bu kısım onu tanımlar, aktarımı ispatlar ve örnek eğriler için dereceyi hesaplar. T4 saldırıyı bir paragrafta betimler (@sec:eccr-attacks); burada ispatı verilir.

## Gömme derecesi

::: definition def:eccp-embedding-degree (Gömme derecesi)
$E$, $\mathbb{F}_p$ üzerinde bir eliptik eğri olsun ve $n \ne p$, $\#E(\mathbb{F}_p)$'yi bölen bir asal olsun. $n \mid p^k - 1$ olan en küçük $k \ge 1$ tam sayısına, yani $p$'nin $(\mathbb{Z}/n)^\times$ içindeki mertebesine, $E$'nin $n$'ye göre **gömme derecesi** (embedding degree) denir.
:::

Derece $n - 1$'i böler ve eğrilerin çoğu için $n$ büyüklüğündedir. $n = 1021$ olan $y^2 = x^3 - 3x + 41$ asal eğrisi için 340'tır; bu yüzden aktarım $\mathbb{F}_{1019^{340}}$ içine, yani 10 bitlik bir grup için 3398 bitlik bir cisme varır. @fig:eccp-degrees, $\mathbb{F}_{1019}$ üzerindeki bir eğrinin alabileceği bütün asal mertebeleri gösterir. Bir program, $\mathbb{F}_{1019}$ üzerindeki 1 037 342 tane $y^2 = x^3 + ax + b$ eğrisinin hepsinin noktalarını saydı ve bu asalların her biri ortaya çıkar. En küçük derece, $y^2 = x^3 + x + 20$'nin mertebesi olan $n = 1033$ için 12'dir.

::: figure fig:eccp-degrees {fig=c9-eccp-degrees width=0.9}
$p = 1019$'un $957 \le n \le 1083$ Hasse aralığındaki her $n \ne 1019$ asalının $k$ gömme derecesi, logaritmik ölçekte. 17 asaldan altısının derecesi, olabilecek en büyük değer olan $n - 1$'dir. $n = 1021$ olan asal eğri için $k = 340$'tır. Yalnızca $n = 1033$ ve $n = 1051$'in dereceleri 100'ün altındadır; bunlar sırasıyla 12 ve 35'tir.
:::

Süpertekil eğriler farklıdır. @def:ecff-supersingular gereğince $\mathbb{F}_p$ üzerindeki süpertekil bir eğrinin izi $p$'nin bir katıdır.

::: proposition prop:eccp-supersingular-degree (Süpertekil bir eğrinin derecesi)
$p \ge 5$ olsun ve $E$, $\mathbb{F}_p$ üzerinde süpertekil bir eliptik eğri olsun. O zaman $\#E(\mathbb{F}_p) = p + 1$ olur ve $p + 1$'i bölen her $n > 2$ asalının gömme derecesi 2'dir.
:::

@exr:eccp-supersingular-proof, Hasse sınırından yapılan ispatı ister. 1020 noktalı süpertekil örnek eğri $y^2 = x^3 + x$ için, $P = (568, 136)$'nın ürettiği 17 mertebeli alt grubun derecesi 2'dir: gerçekten $1019 \equiv -1 \pmod{17}$'dir.

## Aktarım

Araç, @def:isog-weil-pairing ile verilen $e_n$ Weil eşleşmesidir. Onun @thm:isog-weil-properties içindeki özelliklerini kullanıyoruz: çift doğrusaldır, $e_n(P, P) = 1$'dir, dejenere değildir ve $\overline{\mathbb{F}}_p$'nin her otomorfizmasıyla değişmelidir. Değerleri 1'in $n$. dereceden kökleridir. Ayrıca @def:ecff-frobenius ile verilen $\varphi(x, y) = (x^p, y^p)$ Frobenius endomorfizmasını kullanıyoruz. Bu bir homomorfizmadır ve bir nokta, ancak ve ancak $\varphi^j$ onu sabit bırakıyorsa $E(\mathbb{F}_{p^j})$ içindedir (@prop:ecff-frobenius-hom).

::: theorem thm:eccp-mov (Menezes, Okamoto ve Vanstone'un aktarımı)
$E$, $p > 3$ olmak üzere $\mathbb{F}_p$ üzerinde bir eliptik eğri olsun. $P \in E(\mathbb{F}_p)$'nin mertebesi, $n \ne p$ ve $n \nmid p - 1$ olan bir $n$ asalı olsun ve $k$ gömme derecesi olsun.

1. $E[n] \cap E(\mathbb{F}_p) = \langle P \rangle$.
2. $j \ge 1$ için, ancak ve ancak $k \mid j$ ise $E[n] \subseteq E(\mathbb{F}_{p^j})$ olur.
3. Her $T \in E[n] \setminus \langle P \rangle$ için $R \mapsto e_n(R, T)$ dönüşümü, $\langle P \rangle$'den 1'in $n$. dereceden köklerinin $\mu_n$ grubuna birebir bir homomorfizmadır ve $\mu_n \subseteq \mathbb{F}_{p^k}^\times$ olur.
:::

::: proof
$n \ne p$ olduğundan @prop:isog-deg-n gereğince $E[n] \cong \mathbb{Z}/n \times \mathbb{Z}/n$ olur. Madde 1. $E[n] \subseteq E(\mathbb{F}_p)$ olsaydı @prop:isog-roots-of-unity gereğince, varsayıma aykırı olarak, $n \mid p - 1$ olurdu. Demek ki $E[n] \cap E(\mathbb{F}_p)$, $n^2$ mertebeli bir grubun öz alt grubudur ve $n$ mertebeli $\langle P \rangle$'yi içerir. Lagrange gereğince bu alt grup $\langle P \rangle$'dir.

Şimdi $T \in E[n] \setminus \langle P \rangle$'yi sabit tutalım. O zaman $P$ ve $T$, $E[n]$'yi üretir, çünkü ürettikleri grubun $n$'den fazla elemanı vardır ve mertebesi $n^2$'yi böler. $\zeta = e_n(P, T)$ koyun. Bir $0 < a < n$ için $\zeta^a = 1$ olsaydı $e_n(aP, T) = \zeta^a = 1$ ve $e_n(aP, P) = e_n(P, P)^a = 1$ olurdu; bu yüzden $e_n(aP, \cdot)$, $E[n]$'nin tamamında 1 olurdu ve dejenere olmama özelliği gereğince $aP = O$ olurdu. Bu yanlıştır. Demek ki $\zeta$'nın mertebesi tam olarak $n$'dir.

Madde 2. $\sigma : z \mapsto z^p$ dönüşümü $\overline{\mathbb{F}}_p$'nin bir otomorfizmasıdır ve $\varphi$ onu her koordinata uygular. $E$'nin katsayıları $\mathbb{F}_p$ içindedir, bu yüzden @thm:isog-weil-properties teoreminin 4. maddesi $e_n(\varphi R, \varphi S) = e_n(R, S)^p$ verir. $\varphi$ homomorfizması $E[n]$'yi kendisine götürür; $\varphi T = cP + dT$ yazın. O zaman $\varphi P = P$ olur ve
$$ \zeta^p = e_n(\varphi P, \varphi T) = e_n(P, cP + dT) = e_n(P, P)^c \, e_n(P, T)^d = \zeta^d , $$
dolayısıyla $d \equiv p \pmod n$ olur. $n \nmid p - 1$ olduğundan $s(p - 1) \equiv c \pmod n$ olan bir $s$ tam sayısı vardır. $T' = T + sP$ koyun. O zaman
$$ \varphi T' = cP + pT + sP = pT' + (c + s - ps)P = pT' . $$
Demek ki $\varphi$, $P$'yi sabit bırakır ve $T'$'yü $p$ ile çarpar; $\varphi^j(aP + bT') = aP + p^j b\, T'$ olur. Dolayısıyla $\varphi^j$, ancak ve ancak $p^j \equiv 1 \pmod n$, yani $k \mid j$ ise $E[n]$'nin her noktasını sabit bırakır. @prop:ecff-frobenius-hom gereğince iddia budur.

Madde 3. Çift doğrusallık gereğince $R \mapsto e_n(R, T)$ bir homomorfizmadır ve $aP$'yi $\zeta^a$'ya götürür. $\zeta$'nın mertebesi $n$ olduğundan çekirdeği aşikârdır. $\mathbb{F}_{p^k}^\times$ grubu $p^k - 1$ mertebeli devirli bir gruptur (@prop:ffld-generators) ve $n \mid p^k - 1$'dir, bu yüzden $z^n = 1$'in $n$ kökünü içerir. Bunlar $\overline{\mathbb{F}}_p$ içindeki bütün köklerdir, bu yüzden $\mu_n \subseteq \mathbb{F}_{p^k}^\times$ olur.
:::

Demek ki $\langle P \rangle$ içindeki bir logaritma, $\mathbb{F}_{p^k}^\times$'ın bir alt grubundaki bir logaritmaya dönüşür: $Q = mP$ ise $e_n(Q, T) = \zeta^m$ olur. Eşleşmeyi hesaplamak için T4'ün Miller fonksiyonları $n - 1$ adım gerektirir (@alg:isog-miller); bu, gerçek bir $n$ için çok fazladır. Miller'ın kendi algoritması $n$'nin ikili basamaklarını izler [@miller2004]. Her adım şu kuralı kullanır:
$$ f_{i+j,P} = f_{i,P}\, f_{j,P}\, \frac{\ell_{iP,jP}}{v_{(i+j)P}} , $$ {#eq:eccp-miller-step}
bu kural şu nedenle geçerlidir. T4 gereğince $f_{i,P}$'nin böleni $i(P) - (iP) - (i - 1)(O)$'dur; doğru ve düşey doğru da $(iP) + (jP) - ((i+j)P) - (O)$ ekler. Bu yüzden iki tarafın da böleni $(i+j)(P) - ((i+j)P) - (i+j-1)(O)$'dur. İkisi de $y - \lambda x - c$ doğrularının ve $x - x_R$ düşey doğrularının çarpımlarıdır, bu yüzden $O$'daki baş katsayıları aynıdır. Dolayısıyla bölümleri, sıfırı ve kutbu olmayan ve $O$'da 1 olan bir fonksiyondur, yani 1 sabitidir. Demek ki $f_{n,P}(Q)$, ikiye katla ve topla yöntemindeki gibi en çok $2\log_2 n$ adıma mal olur. Program, iki yöntemin aşağıdaki örnekte aynı değerleri verdiğini kontrol eder.

```go file=examples/C9/curves/pairing.go region=miller
// line is the value at Q of the line through R and S, the tangent if
// R = S, written y - lambda x - c; it is x - x(R) when the line is vertical.
func (E Curve2) line(R, S, Q Point2) F2 {
    F := E.F
    if E.opposite(R, S) {
        return F.Sub(Q.X, R.X)
    }
    l := E.slope(R, S)
    return F.Sub(F.Sub(Q.Y, R.Y), F.Mul(l, F.Sub(Q.X, R.X)))
}

// vert is x - x(R) at Q, and 1 for R = O.
func (E Curve2) vert(R, Q Point2) F2 {
    if R.Inf {
        return One
    }
    return E.F.Sub(Q.X, R.X)
}

// Miller returns f_{n,P}(Q) for P of order n. It follows the binary digits
// of n with f_{i+j,P} = f_{i,P} f_{j,P} l_{iP,jP} / v_{(i+j)P}, so it takes
// at most 2 log2(n) steps. It returns ok = false if Q is a zero or a pole
// of a factor, which happens only when Q lies in the group of P.
func (E Curve2) Miller(n int64, P, Q Point2) (f F2, ok bool) {
    F := E.F
    L := 0
    for n>>uint(L+1) > 0 {
        L++
    }
    f, T := One, P
    step := func(S Point2) bool { // multiply f by l_{T,S}/v_{T+S} at Q
        U := E.Add(T, S)
        num, den := E.line(T, S, Q), E.vert(U, Q)
        if num == (F2{}) || den == (F2{}) {
            return false
        }
        f, T = F.Mul(f, F.Mul(num, F.Inv(den))), U
        return true
    }
    for i := L - 1; i >= 0; i-- {
        f = F.Mul(f, f)
        if !step(T) {
            return F2{}, false
        }
        if n>>uint(i)&1 == 1 && !step(P) {
            return F2{}, false
        }
    }
    return f, T.Inf
}

// Weil returns e_n(P, Q) = (-1)^n f_{n,P}(Q) / f_{n,Q}(P), for P and Q of
// order n with Q not in the group of P.
func (E Curve2) Weil(n int64, P, Q Point2) (F2, bool) {
    a, ok1 := E.Miller(n, P, Q)
    b, ok2 := E.Miller(n, Q, P)
    if !ok1 || !ok2 {
        return F2{}, false
    }
    e := E.F.Mul(a, E.F.Inv(b))
    if n%2 == 1 {
        e = E.F.Neg(e)
    }
    return e, true
}
```

## Saldırı

::: algorithm alg:eccp-mov (MOV saldırısı)
Girdi: $\mathbb{F}_p$ üzerinde $E$, mertebesi bir $n$ asalı olan bir $P \in E(\mathbb{F}_p)$ noktası ve $Q = mP$; burada $n \ne p$, $n \nmid p - 1$'dir ve $k$ gömme derecesi küçüktür.

1. @thm:ecff-extension-count ile $N = \#E(\mathbb{F}_{p^k})$'yi hesaplayın ve $n \nmid h$ olmak üzere $N = n^v h$ yazın.
2. Rastgele bir $R \in E(\mathbb{F}_{p^k})$ noktası seçin ve $T = hR$ koyun. $T = O$ ise bu adımı tekrarlayın. $nT \ne O$ olduğu sürece $T$ yerine $nT$ koyun.
3. $T \in E(\mathbb{F}_p)$ ise adım 2'ye dönün.
4. $\mathbb{F}_{p^k}$ içinde Miller algoritmasıyla $\zeta = e_n(P, T)$ ve $\eta = e_n(Q, T)$ hesaplayın.
5. $\mathbb{F}_{p^k}^\times$ içinde $\zeta^m = \eta$'yı indis hesabıyla çözün ve $m$ döndürün.
:::

Adım 1 yalnızca $\#E(\mathbb{F}_p)$'yi gerektirir. $E(\mathbb{F}_{p^k})$ grubunun mertebesi $n^v h$ olduğundan adım 2'de $T$ noktasının mertebesi $n$'dir. @thm:eccp-mov teoreminin 1. maddesi gereğince adım 3'teki test tam olarak $T \notin \langle P \rangle$ noktalarını kabul eder; o zaman madde 3, $\zeta$'nın mertebesinin $n$ olduğunu ve $\eta = \zeta^m$'nin $m$'yi belirlediğini söyler. 2-4. adımlardan her geçiş, $\mathbb{F}_{p^k}$ içinde, cismin bit olarak boyutu olan $k \log_2 p$ cinsinden polinom sayıda işleme mal olur. Aşağıdaki örnekte bir geçiş $1/17$ olasılıkla başarısız olur. Demek ki her şey adım 5'e dayanır. $\mathbb{F}_p$ üzerindeki süpertekil bir eğri için $k \le 2$'dir ve saldırı logaritmayı alt üstel sürede çözer [@mov1993]. Bu saldırıya, üç yazarın adından dolayı **MOV saldırısı** (MOV attack) denir.

::: example ex:eccp-mov ($\mathbb{F}_{1019^2}$ içine bir aktarım)
$\mathbb{F}_{1019}$ üzerinde $E : y^2 = x^3 + x$, mertebesi $n = 17$ olan $P = (568, 136)$ ve $Q = (824, 157)$ alın. Burada $k = 2$'dir ve $-1$, $1019 \equiv 3 \pmod 4$ modülünde bir kare olmadığından, $i^2 = -1$ olmak üzere $\mathbb{F}_{1019^2} = \mathbb{F}_{1019}(i)$ olur. İz 0'dır, bu yüzden @thm:ecff-extension-count $N = 1019^2 + 1 - (0 - 2 \cdot 1019) = 1020^2$ verir ve $17^2 \parallel N$ olur. $E(\mathbb{F}_{1019^2})$'nin 17-kısmı @thm:eccp-mov gereğince $E[17]$'yi içerir ve mertebesi $17^2$'dir, bu yüzden $E[17]$'dir. $h = 3600$ ile çarpma öteki kısmı yok eder ve $E[17]$ üzerinde birebir örtendir, bu yüzden $T = 3600R$, $E[17]$ üzerinde düzgün dağılır. $17/289 = 1/17$ olasılıkla $O$ ya da $\langle P \rangle$'nin bir noktasıdır ve o zaman algoritma yeniden çeker. Adım 2'nin döndürebileceği bir nokta
$$ T = (-568, 136i) = (451, 136i) , $$
noktasıdır; bu nokta $E$ üzerindedir, çünkü $(136i)^2 = -136^2 = (-568)^3 + (-568)$'dir. Nereden geldiğini @sec:eccp-pairings açıklar. Miller algoritması, $17 = 10001_2$ için 4 ikiye katlama ve 1 toplamayla şunları verir:
$$ \zeta = e_{17}(P, T) = 498 + 885i , \qquad \eta = e_{17}(Q, T) = 297 + 266i . $$
$\zeta$'nın 17 kuvveti arasında bir arama $\zeta^{11} = \eta$ bulur, bu yüzden $Q = 11P$'dir ve gerçekten $11 \cdot (568, 136) = (824, 157)$ olur.
:::

`MOV` programı bu adımları çalıştırır ve $\zeta$'nın kuvvetlerini tarar; buna yalnızca oyuncak bir $n$ izin verir. $P$'nin grubundaki 17 logaritmanın hepsini çözdü. $m = 0$ durumu nokta gerektirmez; diğer 16'sı için toplam 17 rastgele nokta çekti.

```go file=examples/C9/curves/pairing.go region=mov
// MOV finds m with Q = mP for a point P of E(F_p) of prime order n, when
// n divides p + 1 and not p - 1, so that the embedding degree is 2. It
// moves the problem into F_{p^2} with the Weil pairing and solves it there
// by search, which only a toy n allows. It also returns the number of
// random points that it tried.
func MOV(E Curve, P, Q Point, n int64, rng *rand.Rand) (m int64, tries int) {
    if Q.Inf {
        return 0, 0
    }
    p, E2 := E.M, Over2(E)
    a := p + 1 - E.Count()
    N := p*p + 1 - (a*a - 2*p) // #E(F_{p^2}), by alpha^2 + conj(alpha)^2 = a^2 - 2p
    h := N
    for h%n == 0 {
        h /= n
    }
    for {
        tries++
        T := E2.Mul(h, E2.Random(rng)) // a point of order a power of n
        if T.Inf {
            continue
        }
        for U := E2.Mul(n, T); !U.Inf; U = E2.Mul(n, T) {
            T = U
        }
        if T.X.B == 0 && T.Y.B == 0 {
            continue // T lies in E(F_p), so in the group of P
        }
        zeta, _ := E2.Weil(n, Lift(P), T) // a primitive n-th root of 1
        eta, _ := E2.Weil(n, Lift(Q), T)  // eta = zeta^m
        z := One
        for m = 0; m < n; m++ {
            if z == eta {
                return m, tries
            }
            z = E2.F.Mul(z, zeta)
        }
        panic("no logarithm: the input is not as required")
    }
}
```

## Saldırının eğri seçimi için anlamı

Ayrık logaritmalar için bir eğri, büyük bir gömme derecesi gerektirir. SP 800-186, $k \ge 2^{10}$ olmasını şart koşar ve belirttiği eğrilerin derecelerinin $n$'ye yakın olduğunu, bunun da “eliptik eğriler için tipik” olduğunu not eder [@sp800186, Ek C.1]. Küçük bir derece enderdir, çünkü $p^k - 1$'in az sayıda büyük asal çarpanı vardır: $p^k - 1 < p^k$ olduğundan, $b$ bit ya da daha uzun en çok $k\log_2 p / (b - 1)$ asal çarpanı vardır. @exr:eccp-degree-count bunu $k \le 6$ için kesinleştirir. Süpertekil bir eğride @prop:eccp-supersingular-degree gereğince $k \le 2$'dir, bu yüzden ayrık logaritmalar için standartlar onu dışarıda bırakır.

Aynı olgunun ikinci bir yanı vardır. Küçük $k$ ile $\mathbb{F}_{p^k}$ içine bir eşleşme yalnızca bir zayıflık değil, bir araçtır. Noktalar grubunda karar Diffie-Hellman problemini çözer (@sec:eccp-pairings). Ayrıca üç taraf arasında tek turda anahtar değişimi ve açık anahtarın bir kimlik olduğu şifreleme gibi yeni protokoller verir (@sec:eccp-ibe). Bu protokoller $k$'yi bilerek seçer: $\mathbb{F}_{p^k}$ içinde indis hesabını çok yavaş yapacak kadar büyük, eşleşmeyi ucuz tutacak kadar küçük.

::: check chk:eccp-mov
1. $\mathbb{F}_{13}$ üzerinde 14 noktalı bir eğri için $n = 7$'nin, $\mathbb{F}_{11}$ üzerinde 10 noktalı bir eğri için $n = 5$'in gömme derecesini hesaplayın. @thm:eccp-mov ikisine de uygulanır mı?
2. @thm:eccp-mov teoreminin ispatında $n \nmid p - 1$ varsayımı nerede kullanılır? Madde 1'in sağlanmadığı bir eğri ve bir $n \mid p - 1$ verin.
3. @ex:eccp-mov içinde neden $\zeta^{1019} = \zeta^{-1}$'dir ve bu, $498 + 885i$ ve $498 + 134i$ sayılarında nasıl görünür?
:::
