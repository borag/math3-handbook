---
title: Rastgele kâhin olmadan seçilmiş şifreli metinler altında güvenlik
source: content/C9-cryptography/06-discrete-logarithms/05-dlgc-cramer-shoup.md
source_hash: "3176861b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:dlgc-elgamal kısmının gösterdiği gibi, ElGamal şifrelemesi biçimlendirilebilirdir, bu yüzden seçilmiş şifreli metinler altında başarısız olur. Rastgele kâhinli özetli ElGamal onarıma doğru bir adımdır, ama rastgele kâhinli bir ispat gerçek bir özet fonksiyonu hakkında hiçbir şey söylemez. Cramer ve Shoup 1998'de, yalnızca karar varsayımı ve çakışmaya dirençli bir özet fonksiyonuyla seçilmiş şifreli metinler altında güvenli olan ilk pratik şemayı verdi [@cramershoup1998]. Bu şemaya **Cramer-Shoup kriptosistemi** (Cramer-Shoup cryptosystem) denir. Bu kısım, şemalarının hafif bir biçiminin meydan okumadan önceki şifre çözme sorgularına karşı güvenliğini ispatlar ve tam şemanın sonucunu ifade eder.

## Yalnızca anahtar sahibinin kontrol edebildiği bir ispat

ElGamal'daki sorun, herkesin eski bir şifreli metinden, içinde ne olduğunu bilmeden, geçerli bir şifreli metin yapabilmesidir. Cramer ve Shoup'un düşüncesi, her şifreli metne, gönderenin onu dürüst yolla yaptığının bir ispatını eklemektir. Dürüst gönderen iki $g_1, g_2$ üreteci kullanır ve aynı $r$ üssüyle $u_1 = g_1^r$ ve $u_2 = g_2^r$ gönderir. Alıcı bunu, gönderenin bilmediği bir sırla kontrol edebilir. $x_1, x_2$ üslerini saklar ve $c = g_1^{x_1} g_2^{x_2}$ değerini yayımlar. Gönderen $v = c^r$ ekler, alıcı da $v = u_1^{x_1} u_2^{x_2}$ olup olmadığını test eder. Dürüst bir ikili testten geçer, çünkü $u_1^{x_1} u_2^{x_2} = (g_1^{x_1} g_2^{x_2})^r = c^r$ olur.

Bu testi yalnızca anahtar sahibi yapabilir ve aşağıdaki ispat, iki farklı üssü olan dürüst olmayan bir ikilinin testten yalnızca $1/q$ olasılıkla geçtiğini gösterir. Bu yüzden şifre çözme isteyen bir saldırgan, cevaplardan kendisinin hesaplayamayacağı hiçbir şey öğrenmez. Aynı iki üreteçli hile mesajı da gizler: $u_1^{z_1} u_2^{z_2}$ maskesi dürüst bir ikili için $r$'nin bilinen bir fonksiyonudur, ama dürüst olmayan bir ikili için düzgün dağılır.

## Hafif şema

::: definition def:dlgc-cramer-shoup (Cramer ve Shoup'un hafif şeması)
$\mathrm{Gen}_{\mathbb{G}}$ bir grup üretme algoritması olsun. Cramer ve Shoup'un hafif şeması şu şemadır.

- $\mathrm{Gen}(1^\lambda)$, $(\mathbb{G}, q, g)$'yi elde etmek için $\mathrm{Gen}_{\mathbb{G}}(1^\lambda)$ algoritmasını çalıştırır, $g_1 = g$ koyar, $g_2 \leftarrow \mathbb{G}$ ve $x_1, x_2, z_1, z_2 \leftarrow \mathbb{Z}/q\mathbb{Z}$ çeker ve $c = g_1^{x_1} g_2^{x_2}$ ile $h = g_1^{z_1} g_2^{z_2}$ hesaplar. Açık anahtar $pk = (\mathbb{G}, q, g_1, g_2, c, h)$'dir ve $sk = (x_1, x_2, z_1, z_2)$'dir. Mesajlar $\mathbb{G}$'nin elemanlarıdır.
- $\mathrm{Enc}(pk, m)$, $r \leftarrow \mathbb{Z}/q\mathbb{Z}$ çeker ve $(u_1, u_2, e, v) = (g_1^r, g_2^r, h^r m, c^r)$ döndürür.
- $\mathrm{Dec}(sk, (u_1, u_2, e, v))$, dört parçadan biri $\mathbb{G}$ içinde değilse ya da $v \ne u_1^{x_1} u_2^{x_2}$ ise $\bot$ döndürür. Aksi hâlde $e (u_1^{z_1} u_2^{z_2})^{-1}$ döndürür.
:::

Şema doğrudur. Yukarıda gösterildiği gibi dürüst bir şifreli metin testten geçer ve $u_1^{z_1} u_2^{z_2} = (g_1^{z_1} g_2^{z_2})^r = h^r$ olur, bu yüzden sonuç $m$'dir. $z_2 = 0$ ise $(u_1, e)$ parçaları, $h = g_1^{z_1}$ anahtarı altında bir ElGamal şifreli metni oluşturur. Bir şifreli metnin dört elemanı vardır ve şifreleme dört kuvvete mal olur.

::: algorithm alg:dlgc-cramer-shoup (Cramer ve Shoup'un hafif şeması)
1. anahtar üretimi: $(\mathbb{G}, q, g) \leftarrow \mathrm{Gen}_{\mathbb{G}}(1^\lambda)$; $g_1 := g$; $g_2 \leftarrow \mathbb{G}$; $x_1, x_2, z_1, z_2 \leftarrow \mathbb{Z}/q\mathbb{Z}$
2. $\quad$ $c := g_1^{x_1} g_2^{x_2}$ ve $h := g_1^{z_1} g_2^{z_2}$ değerlerini yayımlayın; $(x_1, x_2, z_1, z_2)$'yi saklayın
3. $m \in \mathbb{G}$ mesajının şifrelenmesi: $r \leftarrow \mathbb{Z}/q\mathbb{Z}$; $(g_1^r, g_2^r, h^r m, c^r)$ döndürün
4. $(u_1, u_2, e, v)$'nin şifresinin çözülmesi: bir parça $\mathbb{G}$ içinde değilse $\bot$ döndürün
5. $\quad$ $v \ne u_1^{x_1} u_2^{x_2}$ ise $\bot$ döndürün
6. $\quad$ $e \, (u_1^{z_1} u_2^{z_2})^{-1}$ döndürün
:::

Programda hafif şema ve aşağıdaki @prop:dlgc-cramer-shoup-full önermesinin tam şeması vardır. `full` bayrağı bunlar arasında seçim yapar.

```go file=examples/C9/dlog/dlog.go region=cramer-shoup
// CSPublic is a public key of Cramer and Shoup. D and S are used only by the
// full scheme: S is the public key of the hash.
type CSPublic struct {
    G1, G2, C, D, H *big.Int
    S               []byte
}

// CSSecret is the matching secret key.
type CSSecret struct {
    X1, X2, Y1, Y2, Z1, Z2 *big.Int
}

// CSCiphertext is (u1, u2, e, v).
type CSCiphertext struct {
    U1, U2, E, V *big.Int
}

// CSKey makes the public key from the secret exponents: c = g1^x1 g2^x2,
// d = g1^y1 g2^y2 and h = g1^z1 g2^z2.
func CSKey(gr Group, g2 *big.Int, sk CSSecret, s []byte) CSPublic {
    two := func(a, b *big.Int) *big.Int { return gr.Mul(gr.Exp(gr.G, a), gr.Exp(g2, b)) }
    return CSPublic{gr.G, g2, two(sk.X1, sk.X2), two(sk.Y1, sk.Y2), two(sk.Z1, sk.Z2), s}
}

// csHash is H^s(u1, u2, e) as a number modulo Q: SHA-256 of the key s and the
// three elements in decimal, reduced modulo Q.
func csHash(gr Group, s []byte, u1, u2, e *big.Int) *big.Int {
    h := sha256.New()
    h.Write(s)
    for _, x := range []*big.Int{u1, u2, e} {
        h.Write([]byte(x.String()))
        h.Write([]byte{0})
    }
    a := new(big.Int).SetBytes(h.Sum(nil))
    return a.Mod(a, gr.Q)
}

// CSEncrypt encrypts the group element m with the exponent r. With full false
// it is the light scheme, with v = c^r; with full true, v = c^r d^(r alpha).
func CSEncrypt(gr Group, pk CSPublic, m, r *big.Int, full bool) CSCiphertext {
    u1, u2 := gr.Exp(pk.G1, r), gr.Exp(pk.G2, r)
    e := gr.Mul(gr.Exp(pk.H, r), m)
    v := gr.Exp(pk.C, r)
    if full {
        ra := new(big.Int).Mul(r, csHash(gr, pk.S, u1, u2, e))
        v = gr.Mul(v, gr.Exp(pk.D, ra))
    }
    return CSCiphertext{u1, u2, e, v}
}

// CSDecrypt checks that the four parts are in the group and that v is right,
// and returns m and true, or nil and false (the symbol bot) when a check fails.
func CSDecrypt(gr Group, pk CSPublic, sk CSSecret, ct CSCiphertext, full bool) (*big.Int, bool) {
    for _, x := range []*big.Int{ct.U1, ct.U2, ct.E, ct.V} {
        if !gr.In(x) {
            return nil, false
        }
    }
    a1, a2 := new(big.Int).Set(sk.X1), new(big.Int).Set(sk.X2)
    if full {
        alpha := csHash(gr, pk.S, ct.U1, ct.U2, ct.E)
        a1.Add(a1, new(big.Int).Mul(sk.Y1, alpha))
        a2.Add(a2, new(big.Int).Mul(sk.Y2, alpha))
    }
    if gr.Mul(gr.Exp(ct.U1, a1), gr.Exp(ct.U2, a2)).Cmp(ct.V) != 0 {
        return nil, false
    }
    mask := gr.Mul(gr.Exp(ct.U1, sk.Z1), gr.Exp(ct.U2, sk.Z2))
    return gr.Mul(ct.E, gr.Inv(mask)), true
}
```

::: example ex:dlgc-cramer-shoup (Örnek grupta hafif şema)
Örnek grupta $g_1 = 4$ ve $g_2 = 4^5 \bmod 2039 = 1024$ ile $x_1 = 11$, $x_2 = 22$, $z_1 = 33$, $z_2 = 44$ gizli anahtarını alın. O zaman $c = 4^{11} \cdot 1024^{22} \bmod 2039 = 1565$ ve $h = 4^{33} \cdot 1024^{44} \bmod 2039 = 681$ olur. $m = 530$ ve $r = 456$ için gönderen şunları hesaplar:
$$ u_1 = 4^{456} \bmod 2039 = 1777, \quad u_2 = 1024^{456} \bmod 2039 = 386, $$
$$ e = 681^{456} \cdot 530 \bmod 2039 = 1969 \cdot 530 \bmod 2039 = 1641, \quad v = 1565^{456} \bmod 2039 = 1016 . $$
Alıcı $1777^{11} \cdot 386^{22} \bmod 2039 = 1016 = v$ bulur, bu yüzden şifreli metin testten geçer. Maske $1777^{33} \cdot 386^{44} \bmod 2039 = 1969$'dur ve $1641 \cdot 1969^{-1} \bmod 2039 = 530$ olur. Bir saldırgan $u_2$'yi $4$ ile çarparsa test $v = 485$ ister ve şifreli metni reddeder. $e$'yi $4$ ile çarparsa $(1777, 386, 447, 1016)$ şifreli metni testten geçer ve çözümü $81 = 4 \cdot 530$ olur. Programın testi bu sayıları kontrol eder.
:::

Örneğin son satırı, hafif şemanın hâlâ biçimlendirilebilir olduğunu gösterir: test $u_1$, $u_2$ ve $v$'ye bakar, $e$'ye bakmaz. Bu yüzden hafif şema, meydan okumadan sonraki sorgulara izin veren @def:rsac-pke-security anlamında seçilmiş şifreli metinler altında güvenli değildir (@exr:dlgc-light-fails). Yalnızca meydan okumadan önce sorgu yapılan daha zayıf bir anlamda güvenlidir.

::: definition def:dlgc-cca1 (Meydan okumadan önceki sorgulara karşı güvenlik)
Her verimli saldırganın aşağıdaki oyundaki avantajı ihmal edilebilirse bir açık anahtarlı şifreleme şeması, meydan okumadan önceki sorgulara karşı güvenlidir. Bu oyun, @def:rsac-pke-security içindeki seçilmiş şifreli metinli oyundur; tek fark, $\mathcal{A}$'nın yalnızca $m_0, m_1$'i göndermeden önce şifre çözme isteyebilmesidir.
:::

Bu daha zayıf kavram, bir süre soruları cevaplayan ve sonra duran bir alıcıyı modeller. Hafif şema buna ulaşır.

::: theorem thm:dlgc-cramer-shoup (Hafif şema, meydan okumadan önceki sorgulara karşı güvenlidir)
$\mathcal{A}$, Cramer ve Shoup'un hafif şeması için @def:dlgc-cca1 oyununda, $t$ sürede çalışan ve en çok $Q$ şifre çözme sorgusu yapan bir saldırgan olsun. O zaman aynı grup üretme algoritmasının karar problemi için, $t$ artı $O(Q)$ kuvvet sürede çalışan ve şunu sağlayan bir $\mathcal{B}$ ayırt edicisi vardır:
$$ \mathrm{Adv}(\mathcal{A}) \le \mathrm{Adv}_{\mathrm{DDH}}(\mathcal{B}) + \frac{Q + 1}{q} . $$ {#eq:dlgc-cramer-shoup}
Demek ki $\mathrm{Gen}_{\mathbb{G}}$ için karar Diffie-Hellman varsayımı geçerliyse hafif şema, meydan okumadan önceki sorgulara karşı güvenlidir.
:::

::: proof
İspatın planı üç adımdan oluşur.

1. $\mathcal{B}$, açık anahtarı kendi üçlüsünden kurar, gizli anahtarın tamamını elinde tutar ve üçlüyü meydan okumaya koyar. Üçlü bir Diffie-Hellman üçlüsü olduğunda $\mathcal{A}$ gerçek oyunu oynar.
2. Üçlü rastgele olduğunda meydan okuma, dürüst olmayan bir şifreli metindir. Dürüst olmayan bir ikili içeren bir şifre çözme sorgusu testten yalnızca $1/q$ olasılıkla geçer.
3. Dürüst olmayan hiçbir sorgu geçmezse meydan okuma $b$'yi tamamen gizler.

Adım 1. $\mathcal{B}$ ayırt edicisi $(\mathbb{G}, q, g)$ ile bir $(X, Y, Z) = (g^w, g^r, Z)$ üçlüsü alır; burada birinci dünyada $Z = g^{wr}$, ikinci dünyada $c'$ düzgün dağılımlı olmak üzere $Z = g^{c'}$ olur. $g_1 = g$ ve $g_2 = X$ koyar, $x_1, x_2, z_1, z_2 \leftarrow \mathbb{Z}/q\mathbb{Z}$'yi kendisi çeker ve $\mathcal{A}$'ya, $c = g_1^{x_1} g_2^{x_2}$ ve $h = g_1^{z_1} g_2^{z_2}$ olmak üzere $(\mathbb{G}, q, g_1, g_2, c, h)$ açık anahtarını gönderir. Gizli anahtarın tamamını bilir, bu yüzden her şifre çözme sorgusunu $\mathrm{Dec}$ kuralıyla cevaplar. $\mathcal{A}$, $m_0, m_1$'i gönderdiğinde ayırt edici $b \leftarrow \{0, 1\}$ çeker ve şu meydan okumayı gönderir:
$$ (u_1, u_2, e, v) = (Y, \; Z, \; Y^{z_1} Z^{z_2} m_b, \; Y^{x_1} Z^{x_2}) . $$
$\mathcal{A}$, $b' = b$ döndürürse 1, döndürmezse 0 döndürür. Ek iş, anahtar için dört kuvvet, meydan okuma için dört kuvvet ve her sorgu için dört kuvvettir; yani toplam $O(Q)$ kuvvettir.

$P_0$ ve $P_1$, $\mathcal{B}$'nin iki dünyada 1 döndürme olasılıkları olsun; o zaman $\mathrm{Adv}_{\mathrm{DDH}}(\mathcal{B}) = \lvert P_0 - P_1 \rvert$ olur. Birinci dünyada $g_2 = g^w$, $\mathbb{G}$ üzerinde düzgün dağılır ve $Z = g_2^r$ olur; bu yüzden meydan okuma, $r$ düzgün dağılımlı olmak üzere $(g_1^r, g_2^r, h^r m_b, c^r)$'dir: $m_b$'nin dürüst bir şifrelemesi. Anahtarın ve cevapların dağılımı da gerçek oyundakiyle aynıdır. Bu yüzden $P_0$, gerçek oyunda $b' = b$ olması olasılığıdır ve $\mathrm{Adv}(\mathcal{A}) = \lvert P_0 - \frac12 \rvert$ olur. Şu eşitsizlik geçerli olduğundan
$$ \Bigl\lvert P_0 - \tfrac12 \Bigr\rvert \le \lvert P_0 - P_1 \rvert + \Bigl\lvert P_1 - \tfrac12 \Bigr\rvert , $$
geriye $\lvert P_1 - \frac12 \rvert \le (Q + 1)/q$ olduğunu göstermek kalır.

Adım 2. Bundan sonra ikinci dünyadayız. $\mathbb{G}$'nin her elemanını $g_1$'in bir kuvveti olarak yazın. O zaman $g_2 = g_1^w$, $\log c = x_1 + w x_2$ ve $\log h = z_1 + w z_2$ olur; burada bütün logaritmalar $g_1$ tabanına göredir ve bütün eşitlikler $q$ modülündedir. Dört parçası da $\mathbb{G}$ içinde olan bir $(u_1, u_2, e, v)$ sorgusuna, $\log u_2 = w \log u_1$ ise dürüst, değilse dürüst olmayan sorgu deyin. $\log u_1 = s$ olan dürüst bir sorgu için
$$ u_1^{x_1} u_2^{x_2} = g_1^{s(x_1 + w x_2)} = c^s, \qquad u_1^{z_1} u_2^{z_2} = g_1^{s(z_1 + w z_2)} = h^s . $$
Demek ki dürüst bir sorgunun cevabı gizli anahtara yalnızca $c$ ve $h$ üzerinden bağlıdır.

Oyun 1, $\mathcal{A}$'nın ikinci dünyada oynadığı oyun olsun; Oyun 2 de aynı oyun olsun, yalnız dürüst olmayan her sorgu $\bot$ cevabını alsın. Oyun 2 hızlı çalıştırılamaz, çünkü test $w$'yi gerektirir; ama bunun önemi yoktur, çünkü yalnızca olasılıkları karşılaştırırız. $F$, dürüst olmayan bir sorgunun $v = u_1^{x_1} u_2^{x_2}$ testinden geçmesi olayı olsun. İki oyun $F$ gerçekleşene kadar aynı cevapları verir; bu yüzden @lem:secd-difference gereğince iki oyunda $b' = b$ olması olasılıkları en çok $\Pr[F]$ kadar farklıdır ve $F$'nin olasılığı iki oyunda aynıdır.

$\Pr[F]$'yi Oyun 2'de sınırlayalım. Bütün sorgular meydan okumadan önce gelir ve $\mathcal{B}$, $Y$ ile $Z$'yi yalnızca meydan okumada kullanır. Oyun 2'de, bir parçası $\mathbb{G}$ dışında olan bir sorgu da dürüst olmayan bir sorgu da $\bot$ alır; dürüst bir sorgu ise yalnızca $c$ ve $h$'ye bağlı bir cevap alır. Bu yüzden herhangi bir sorguya kadar $\mathcal{A}$'nın görünümü $(x_1, x_2)$'ye yalnızca $\gamma = x_1 + w x_2$ üzerinden bağlıdır. Bu görünüm verildiğinde $(x_1, x_2)$ ikilisi, $x_1 + w x_2 = \gamma$ denkleminin $q$ çözümü üzerinde düzgün dağılır. Şimdi $\log u_1 = s$ ve $\log u_2 = s_2 \ne w s$ olan, dürüst olmayan bir sorgu alın. Bu sorgu testten ancak ve ancak $s x_1 + s_2 x_2 = \log v$ ise geçer. Şu doğrusal sistemin
$$ x_1 + w x_2 = \gamma, \qquad s x_1 + s_2 x_2 = \log v $$
determinantı $s_2 - w s \ne 0$'dır, bu yüzden birinci denklemin $q$ çözümünden tek bir tanesi ikinciyi de sağlar. Sorgu $1/q$ olasılıkla geçer. En çok $Q$ sorgu vardır, bu yüzden birleşim sınırı gereğince $\Pr[F] \le Q/q$ olur.

Adım 3. Şimdi Oyun 2'deki meydan okumaya bakalım. İkinci dünyada $Y = g_1^r$ ve $Z = g_1^{c'}$ olur; burada $c'$ düzgün dağılır ve $w$ ile $r$'den bağımsızdır. $E$, $c' = w r$ olayı olsun; o zaman $\Pr[E] = 1/q$ olur. $E$'nin gerçekleşmediğini varsayalım. Adım 2'deki argüman gereğince, meydan okumadan önce $\mathcal{A}$'nın görünümü $(z_1, z_2)$'ye yalnızca $\eta = z_1 + w z_2$ üzerinden bağlıdır. Bu görünüm verildiğinde $(z_1, z_2)$, $z_1 + w z_2 = \eta$ denkleminin $q$ çözümü üzerinde düzgün dağılır ve $(x_1, x_2)$'den bağımsızdır. Meydan okumada
$$ e = g_1^{r z_1 + c' z_2} \, m_b, \qquad v = g_1^{r x_1 + c' x_2} . $$
$z_1 + w z_2 = \eta$, $r z_1 + c' z_2 = k$ sisteminin determinantı $c' - w r \ne 0$'dır. Bu yüzden $(z_1, z_2)$ birinci denklemin çözümlerini tararken $r z_1 + c' z_2$, $\mathbb{Z}/q\mathbb{Z}$ içindeki her $k$ değerini tam olarak bir kez alır. Dolayısıyla $g_1^{r z_1 + c' z_2}$, $\mathbb{G}$ üzerinde düzgün dağılır ve görünümden, $v$'den ve $b$'den bağımsızdır. O zaman $e$, $b = 0$ için de $b = 1$ için de düzgün dağılır ve meydan okumadan sonra sorgu yoktur. Demek ki $\mathcal{A}$'nın görünümünün tamamı $b$'den bağımsızdır ve Oyun 2'de $\Pr[b' = b \mid E \text{ değil}] = \frac12$ olur.

Şimdi adımları birleştirelim. $p_1$ ve $p_2$, sırasıyla Oyun 1 ve Oyun 2'de $b' = b$ olması olasılıkları olsun. O zaman $p_1 = P_1$ olur ve
$$ \Bigl\lvert p_2 - \tfrac12 \Bigr\rvert = \Pr[E] \, \Bigl\lvert \Pr[b' = b \mid E] - \tfrac12 \Bigr\rvert \le \frac{1}{2q} . $$
Adım 2 ile
$$ \Bigl\lvert P_1 - \tfrac12 \Bigr\rvert \le \lvert p_1 - p_2 \rvert + \Bigl\lvert p_2 - \tfrac12 \Bigr\rvert \le \frac{Q}{q} + \frac{1}{2q} \le \frac{Q + 1}{q} . $$
Adım 1 ile bu, @eq:dlgc-cramer-shoup eşitsizliğini verir. Varsayım geçerliyse birinci terim ihmal edilebilirdir; $Q$, $\lambda$ cinsinden polinom olduğundan ve $q \ge 2^{\lambda - 1}$ olduğundan $(Q + 1)/q$ da ihmal edilebilirdir.
:::

İspat, $\mathcal{B}$'den hiçbir zaman cevaplayamayacağı bir sorguyu cevaplamasını istemez, çünkü gizli anahtarın tamamı $\mathcal{B}$'dedir. Yöntemdeki yeni nokta budur. ElGamal ispatında indirgeme hiçbir gizli anahtar bilmez, bu yüzden şifre çözemez. Burada çözebilir ve karar varsayımı yalnızca meydan okuma için kullanılır. Bunun bedeli, ikinci dünyada meydan okumanın dürüst bir şifreli metin olmamasıdır ve Adım 2, bu şifreli metnin $\mathcal{A}$'ya yardım etmediğini göstermelidir. Meydan okumadan sonra sorgu varsa Adım 2 çalışmaz: $\mathcal{A}$, @ex:dlgc-cramer-shoup içindeki değiştirilmiş meydan okumayı gönderebilir; bunda meydan okumanın dürüst olmayan ikilisi vardır ve testten geçer.

## Tam şema

Tam şema bu açığı kapatır. Teste, $u_1$, $u_2$ ve $e$'nin hepsine bağlı bir değer ekler; böylece değiştirilmiş bir şifreli metin yeni bir test değeri gerektirir. $(\mathrm{Gen}_H, H)$, değerleri $\mathbb{Z}/q\mathbb{Z}$ içinde olan ve @def:hmsg-collision-resistant anlamında çakışmaya dirençli, anahtarlı bir özet ailesi olsun. Anahtar üretimi ayrıca $y_1, y_2 \leftarrow \mathbb{Z}/q\mathbb{Z}$ ile bir $s \leftarrow \mathrm{Gen}_H(1^\lambda)$ özet anahtarı çeker ve $d = g_1^{y_1} g_2^{y_2}$ ile $s$'yi yayımlar. Şifreleme $u_1, u_2, e$'yi önceki gibi, sonra $\alpha = H^s(u_1, u_2, e)$ ile şunu hesaplar:
$$ v = c^r d^{r \alpha} . $$ {#eq:dlgc-cramer-shoup-full}
Şifre çözme $\alpha$'yı aynı yolla hesaplar ve aynı gruba ait olma testleriyle birlikte $v = u_1^{x_1 + y_1 \alpha} u_2^{x_2 + y_2 \alpha}$ olup olmadığını test eder. Dürüst bir şifreli metin testten geçer, çünkü $u_1^{x_1 + y_1 \alpha} u_2^{x_2 + y_2 \alpha} = c^r d^{r \alpha}$ olur.

::: proposition prop:dlgc-cramer-shoup-full (Tam şema, seçilmiş şifreli metinler altında güvenlidir)
$\mathrm{Gen}_{\mathbb{G}}$ için karar Diffie-Hellman varsayımı geçerliyse ve özet ailesi çakışmaya dirençliyse Cramer ve Shoup'un tam şeması, @def:rsac-pke-security anlamında seçilmiş şifreli metinler altında güvenlidir.
:::

Bunu burada ispatlamıyoruz; ispat @exr:dlgc-cramer-shoup-full alıştırmasıdır, özgün ispat ise [@cramershoup1998, Teorem 1] içindedir. O makale, özet fonksiyonunun çakışma direncinden daha zayıf bir özelliğini gerektirir. İspat yukarıdaki üç adımı izler. Yeni durum, meydan okumadan sonra gelen ve meydan okumadan farklı olan bir sorgudur. $(u_1, u_2, e)$'si aynıysa doğru $v$, meydan okumadakiyle aynıdır. Bu yüzden farklı bir $v$ reddedilir, aynı $v$ ise yasak sorguyu verir. Başka bir $(u_1, u_2, e)$ için $\alpha$'sı aynıysa $H^s$'nin bir çakışmasını verir. Kalan durumda, dürüst olmayan bir sorgunun testi dört $x_1, x_2, y_1, y_2$ üssünü içerir. $\mathcal{A}$'nın artık meydan okumayı da içeren görünümü, bunların yalnızca üç doğrusal formunu belirler ve sorgu dördüncü, bağımsız bir form ekler. Bu yüzden, küçük olasılıklı olaylar dışında, sorgu yine $1/q$'ya yakın bir olasılıkla geçer. Program bu son durumu bir örnekte kontrol eder: hafif şemanın kabul ettiği, $e g_1$'li değiştirilmiş şifreli metni tam şema reddeder, çünkü $\alpha$'sı farklıdır.

Şemanın bir maliyeti vardır: bir şifreli metnin iki yerine dört elemanı vardır ve şifre çözme, gruba ait olma testleri sayılmazsa, bir yerine dört kuvvet gerektirir. Uygulamada açık anahtarla şifreleme yalnızca kısa bir anahtar taşır, bu yüzden bu maliyet her mesaj için bir kez ödenir.

::: check chk:dlgc-cramer-shoup
@ex:dlgc-cramer-shoup içinde alıcı, $u_2$ yerine $4 u_2$ konan şifreli metni neden reddeder de $e$ yerine $4 e$ konan şifreli metni kabul eder? @thm:dlgc-cramer-shoup teoreminin ispatında bu iki şifreli metinden hangisi dürüst değildir?
:::
