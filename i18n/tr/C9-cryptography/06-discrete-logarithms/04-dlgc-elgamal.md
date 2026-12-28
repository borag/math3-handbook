---
title: ElGamal şifrelemesi
source: content/C9-cryptography/06-discrete-logarithms/04-dlgc-elgamal.md
source_hash: "1214a19e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:dlgc-opening kısmındaki değişim iki tarafa ortak bir eleman verir. ElGamal onu 1985'te bir açık anahtarlı şifreleme şemasına dönüştürdü [@elgamal1985]. Alıcı, bir değişimin kendi yarısı olan $h = g^x$'i bir kez ve temelli yayımlar. Gönderen, her mesaj için yeni bir $g^r$ yarısı yapar, ortak $h^r$ elemanını hesaplar ve onu grupta bir tek kullanımlık anahtar olarak kullanır. Bu kısım, şemanın ancak ve ancak karar varsayımı geçerli ise seçilmiş açık metinler altında güvenli olduğunu ve seçilmiş şifreli metinler altında güvenli olmadığını gösterir. Özet fonksiyonlu bir varyantı, rastgele kâhin modelinde yalnızca hesaplamalı varsayımı gerektirir.

## Şema

Açık anahtarlı şifreleme ve onun iki oyunu için @def:rsac-public-key-encryption ve @def:rsac-pke-security tanımlarının sözcüklerini kullanıyoruz.

::: definition def:dlgc-elgamal (ElGamal şifrelemesi)
$\mathrm{Gen}_{\mathbb{G}}$ bir grup üretme algoritması olsun. Aşağıdaki şemaya **ElGamal şifrelemesi** (ElGamal encryption) denir.

- $\mathrm{Gen}(1^\lambda)$, $(\mathbb{G}, q, g)$'yi elde etmek için $\mathrm{Gen}_{\mathbb{G}}(1^\lambda)$ algoritmasını çalıştırır, $x \leftarrow \mathbb{Z}/q\mathbb{Z}$ çeker ve $h = g^x$ olmak üzere $pk = (\mathbb{G}, q, g, h)$ ile $sk = x$ döndürür. Mesajlar $\mathbb{G}$'nin elemanlarıdır.
- $\mathrm{Enc}(pk, m)$, $r \leftarrow \mathbb{Z}/q\mathbb{Z}$ çeker ve $(c_1, c_2) = (g^r, m h^r)$ döndürür.
- $\mathrm{Dec}(sk, (c_1, c_2))$, $c_1$ ya da $c_2$, $\mathbb{G}$ içinde değilse $\bot$, aksi hâlde $c_2 c_1^{-x}$ döndürür.
:::

Şema doğrudur: $c_2 c_1^{-x} = m h^r g^{-rx} = m g^{xr} g^{-rx} = m$. Şifreleme, @prop:rsac-deterministic gereğince yapmak zorunda olduğu gibi, rastgele bir seçim yapar ve bir şifreli metin, mesajın iki katı uzunluğundadır. Gruba ait olma testi bir kuvvete mal olur ve @sec:dlgc-cramer-shoup kısmındaki ispat bu testi gerektirir, çünkü orada bir şifreli metnin her parçası $\mathbb{G}$ içinde olmalıdır. Bir $p = 2q + 1$ güvenli asalı modülündeki kareler için test, Euler ölçütü (@thm:qres-euler-criterion) gereğince, $1 \le c < p$ ve $c^q \equiv 1$ koşuludur.

::: algorithm alg:dlgc-elgamal (ElGamal şifrelemesi)
1. anahtar üretimi: $(\mathbb{G}, q, g) \leftarrow \mathrm{Gen}_{\mathbb{G}}(1^\lambda)$; $x \leftarrow \mathbb{Z}/q\mathbb{Z}$; $h := g^x$ değerini yayımlayın ve $x$'i saklayın
2. $m \in \mathbb{G}$ mesajının şifrelenmesi: $r \leftarrow \mathbb{Z}/q\mathbb{Z}$; $(g^r, m h^r)$ döndürün
3. $(c_1, c_2)$'nin şifresinin çözülmesi: $c_1 \notin \mathbb{G}$ ya da $c_2 \notin \mathbb{G}$ ise $\bot$ döndürün
4. $\quad$ $s := c_1^x$; $c_2 s^{-1}$ döndürün
:::

::: example ex:dlgc-elgamal (Örnek grupta ElGamal)
Örnek grupta $x = 123$ alın; o zaman $h = 4^{123} \bmod 2039 = 572$ olur. $530^{1019} \equiv 1$ olduğundan $m = 530$ mesajı 2039 modülünde bir karedir, dolayısıyla gruptadır. Gönderen, $r = 456$ ile $c_1 = 4^{456} \bmod 2039 = 1777$, $h^r = 572^{456} \bmod 2039 = 348$ ve $c_2 = 530 \cdot 348 \bmod 2039 = 930$ hesaplar. Şifreli metin $(1777, 930)$'dur. Alıcı $1777^{123} \bmod 2039 = 348$'i, onun tersi olan $1623$'ü ve $930 \cdot 1623 \bmod 2039 = 530$'u hesaplar. Sayılar, @sec:dlgc-opening kısmındaki değişimin sayılarıdır: $c_1$ ikinci tarafın açık değeridir, $h^r$ ise ortak değerdir.
:::

Programda şemanın iki yarısı vardır. Şifre çözme, $\bot$ yerine `false` döndürür. Test $(1777, 930)$'un şifresini 530 olarak çözer, 7 sayısı 2039 modülünde bir kare olmadığı için $(1777, 7)$'yi reddeder ve 256 bitlik grupta bir gidiş dönüş yapar.

```go file=examples/C9/dlog/dlog.go region=elgamal
// ElGamalEncrypt returns the ciphertext (g^r, m h^r) of the group element m
// under the public key h, with the exponent r.
func ElGamalEncrypt(gr Group, h, m, r *big.Int) (c1, c2 *big.Int) {
    return gr.Exp(gr.G, r), gr.Mul(m, gr.Exp(h, r))
}

// ElGamalDecrypt returns c2 / c1^x and true, or nil and false (the symbol
// bot) when c1 or c2 is not in the group.
func ElGamalDecrypt(gr Group, x, c1, c2 *big.Int) (*big.Int, bool) {
    if !gr.In(c1) || !gr.In(c2) {
        return nil, false
    }
    return gr.Mul(c2, gr.Inv(gr.Exp(c1, x))), true
}
```

## Seçilmiş açık metinler altında güvenlik

::: theorem thm:dlgc-elgamal (ElGamal ve karar problemi)
$\mathrm{Gen}_{\mathbb{G}}$ bir grup üretme algoritması olsun ve onun üzerindeki ElGamal şifrelemesini ele alın.

1. Seçilmiş açık metinli oyundaki her $\mathcal{A}$ saldırganı için, karar problemine yönelik, süresi $\mathcal{A}$'nınki artı bir çarpma ve bir rastgele bit olan ve $\mathrm{Adv}_{\mathrm{DDH}}(\mathcal{D}) = \mathrm{Adv}(\mathcal{A})$ eşitliğini sağlayan bir $\mathcal{D}$ ayırt edicisi vardır.
2. Her $\mathcal{D}$ ayırt edicisi için, süresi $\mathcal{D}$'ninki artı düzgün dağılımlı bir elemanın seçimi olan ve $\mathrm{Adv}(\mathcal{A}) = \frac12 \mathrm{Adv}_{\mathrm{DDH}}(\mathcal{D})$ eşitliğini sağlayan bir $\mathcal{A}$ saldırganı vardır.

Demek ki $\mathrm{Gen}_{\mathbb{G}}$ üzerindeki ElGamal şifrelemesi, ancak ve ancak $\mathrm{Gen}_{\mathbb{G}}$ için karar Diffie-Hellman varsayımı geçerli ise seçilmiş açık metinler altında güvenlidir.
:::

İspatın planı iki adımdan oluşur.

1. Madde 1'in ayırt edicisi, $(X, Y, Z)$ üçlüsünü bir açık anahtar ve bir şifreli metin olarak kullanır. Gerçek dünyada oyunu $\mathcal{A}$ ile aynen oynar, rastgele dünyada ise meydan okuma $b$'yi tamamen gizler (@fig:dlgc-elgamal).
2. Madde 2'nin saldırganı $1$ mesajını ve düzgün dağılımlı bir elemanı gönderir. Birincisi bir Diffie-Hellman üçlüsü, ikincisi düzgün dağılımlı bir üçlü verir; bu yüzden bir ayırt edici iki mesajı birbirinden ayırır.

::: proof
Adım 1. $\mathcal{D}$ ayırt edicisi $(\mathbb{G}, q, g)$ ile bir $(X, Y, Z)$ üçlüsü alır. $\mathcal{A}$'ya $pk = (\mathbb{G}, q, g, X)$ gönderir ve iki $m_0, m_1$ mesajı alır. $b \leftarrow \{0, 1\}$ çeker, $c^* = (Y, m_b Z)$ gönderir, $b'$ tahminini alır ve $b' = b$ ise 1, aksi hâlde 0 döndürür.

Gerçek dünyada $u, v$ bağımsız ve düzgün dağılımlı olmak üzere $X = g^u$, $Y = g^v$ ve $Z = g^{uv}$ olur. O zaman $X$'in dağılımı $\mathrm{Gen}$'in bir açık anahtarının dağılımıdır ve $c^* = (g^v, m_b X^v)$, $m_b$'nin düzgün dağılımlı $v$ üssüyle şifrelenmiş hâlidir. Demek ki $\mathcal{A}$, seçilmiş açık metinli oyunun aynısını görür ve $\Pr[\mathcal{D} = 1] = \Pr[b' = b]$ olur.

Rastgele dünyada $Z$, $\mathbb{G}$ üzerinde düzgün dağılır ve $X$, $Y$, $b$ ile $\mathcal{A}$'nın rastgele seçimlerinden bağımsızdır; dolayısıyla yalnızca $X$'e ve o seçimlere bağlı olan $m_0$ ve $m_1$'den de bağımsızdır. Sabit bir $m$ elemanı için $Z \mapsto mZ$ dönüşümü $\mathbb{G}$'nin birebir örten bir dönüşümüdür, bu yüzden $m_b Z$ düzgün dağılır ve $b$'den bağımsızdır. O zaman $\mathcal{A}$'nın görünümünün tamamı $b$'den bağımsızdır, $b'$ de öyledir. Bu yüzden $\Pr[\mathcal{D} = 1] = \Pr[b' = b] = \frac12$ olur. İki olasılığın farkı şudur:
$$ \mathrm{Adv}_{\mathrm{DDH}}(\mathcal{D}) = \bigl\lvert \Pr[b' = b] - \tfrac12 \bigr\rvert = \mathrm{Adv}(\mathcal{A}) , $$
burada $\Pr[b' = b]$, seçilmiş açık metinli oyunda alınır.

Adım 2. $\mathcal{A}$ saldırganı, $X = g^u$ olmak üzere $pk = (\mathbb{G}, q, g, X)$ alır. $\mathbb{G}$ üzerinde düzgün dağılımlı bir $m_1$ çeker, $m_0 = 1$ ile $m_1$'i gönderir ve $c^* = (c_1, c_2)$ alır. $\mathcal{D}$'yi $(X, c_1, c_2)$ üzerinde çalıştırır ve $\mathcal{D}$ 1 döndürürse $b' = 0$, aksi hâlde $b' = 1$ döndürür.

$b = 0$ ise $u, v$ düzgün dağılımlı olmak üzere $(X, c_1, c_2) = (g^u, g^v, g^{uv})$ olur: bu, düzgün dağılımlı bir Diffie-Hellman üçlüsüdür. $b = 1$ ise $c_2 = m_1 g^{uv}$ olur; $m_1$ düzgün dağılır ve $u$ ile $v$'den bağımsızdır, bu yüzden $c_2$ düzgün dağılır ve $X$ ile $c_1$'den bağımsızdır: bu, düzgün dağılımlı bir üçlüdür. $p_1$ ve $p_0$, $\mathcal{D}$'nin sırasıyla gerçek ve rastgele dünyada 1 döndürme olasılıkları olsun. O zaman
$$ \Pr[b' = b] = \tfrac12 p_1 + \tfrac12 (1 - p_0) = \tfrac12 + \tfrac12 (p_1 - p_0) , $$
dolayısıyla $\mathrm{Adv}(\mathcal{A}) = \frac12 \lvert p_1 - p_0 \rvert = \frac12 \mathrm{Adv}_{\mathrm{DDH}}(\mathcal{D})$ olur.

İki mesajın uzunluğu aynıdır, çünkü $\mathbb{G}$'nin bütün elemanlarının kodlama uzunluğu aynıdır. Karar varsayımı geçerliyse madde 1, her verimli $\mathcal{A}$'nın avantajını ihmal edilebilir yapar. Şema güvenliyse madde 2, her verimli $\mathcal{D}$'nin avantajını en çok ihmal edilebilir bir fonksiyonun iki katı yapar.
:::

::: figure fig:dlgc-elgamal {fig=c9-dlgc-elgamal width=1.0}
@thm:dlgc-elgamal teoreminin 1. maddesindeki ayırt edici, iki dünyasında. Gerçek dünyada üçlü, bir açık anahtara ve bir ElGamal şifreli metnine dönüşür ve $\mathcal{D}$, ancak ve ancak $\mathcal{A}$ kazanırsa kazanır. Rastgele dünyada $b$ ne olursa olsun meydan okumanın ikinci parçası düzgün dağılımlı bir elemandır ve hiçbir saldırgan $b$'yi $\frac12$'den farklı bir olasılıkla tahmin edemez.
:::

Teorem karar varsayımını gerektirir ve @prop:dlgc-ddh-fails bunun nedenini gösterir. $(\mathbb{Z}/p\mathbb{Z})^\times$ grubunun tamamında $m h^r$'nin Legendre sembolü, $m$ ve $h^r$'nin sembollerinin çarpımıdır; $h$ ve $g^r$'nin sembolleri de $h^r$'nin sembolünü verir. Bu yüzden şifreli metin $m$'nin sembolünü söyler, bu da mesajın bir bitidir (@exr:dlgc-elgamal-bit). Asal mertebeli bir grupta karar varsayımı geçerli olabilir; o zaman hiçbir bit sızmaz.

## Seçilmiş şifreli metinler altında güvenli değil

Bir ElGamal şifreli metni, ilişkili bir mesajın şifreli metnine dönüştürülebilir. $(c_1, c_2)$, $m$'yi şifreliyorsa her $u \in \mathbb{G}$ için
$$ (c_1, u c_2) = (g^r, (um) h^r) $$
ifadesi $um$'yi şifreler. Bu, @prop:symc-malleable önermesindeki özelliktir ve seçilmiş şifreli metinli oyunu kırar. Saldırgan herhangi iki farklı $m_0, m_1$ mesajını gönderir ve $c^* = (c_1, c_2)$ alır. $(c_1, g c_2)$'nin şifresinin çözülmesini ister; bu farklı bir şifreli metindir, dolayısıyla izin verilen bir sorgudur. Cevap $g m_b$'dir. Saldırgan $g$'ye böler, $m_0$ ve $m_1$ ile karşılaştırır ve $\frac12$ avantajla her zaman kazanır. Örnek grupta $(1777, 930 \cdot 4 \bmod 2039) = (1777, 1681)$ şifreli metninin çözümü $81 = 4 \cdot 530 \bmod 2039$'dur ve program bunu kontrol eder.

Eksiklik ispatın bir kusuru değildir. Şifreli metinleri denetimli bir biçimde değiştirilebilen bir şema, seçilmiş şifreli metinler altında hiçbir zaman güvenli olamaz. @sec:dlgc-cramer-shoup, değiştirilmiş şifreli metinleri geçersiz kılan bir kontrol ekler.

## Özet fonksiyonlu bir varyant

ElGamal grup elemanlarını şifreler, oysa mesajlar bit dizgileridir; ayrıca karar varsayımını gerektirir, oysa bazı yararlı gruplar yalnızca hesaplamalı varsayımı sağlıyor gibi görünür. Bir özet fonksiyonu iki sorunu da çözer. $H$, grup elemanlarını $\ell$ bitlik dizgilere göndersin. Özetli ElGamal'da açık ve gizli anahtarlar önceki gibidir, mesajlar $m \in \{0,1\}^\ell$ dizgileridir ve şu geçerlidir:
$$ \mathrm{Enc}(pk, m) = \bigl( g^r, H(h^r) \oplus m \bigr), \qquad \mathrm{Dec}(sk, (c_1, c_2)) = H(c_1^x) \oplus c_2 , $$ {#eq:dlgc-hashed-elgamal}
$c_1 \notin \mathbb{G}$ olduğunda sonuç $\bot$'tur. Ortak eleman şimdi bir tek kullanımlık anahtar için $H(h^r)$ anahtarını verir.

::: proposition prop:dlgc-hashed-elgamal (Hesaplamalı problemden özetli ElGamal)
$H$, çıktıları $\ell(\lambda)$ bitlik olan bir rastgele kâhin olsun (@def:hmsg-random-oracle). $\mathcal{A}$, @eq:dlgc-hashed-elgamal şemasına karşı seçilmiş açık metinli oyunda $H$'ye en çok $Q$ sorgu yapan bir saldırgan olsun. O zaman hesaplamalı problem için, süresi yaklaşık olarak $\mathcal{A}$'nınki kadar olan öyle bir $\mathcal{B}$ saldırganı vardır ki
$$ \mathrm{Adv}(\mathcal{A}) \le Q \cdot \mathrm{Adv}_{\mathrm{CDH}}(\mathcal{B}) . $$
Demek ki hesaplamalı Diffie-Hellman varsayımı geçerliyse özetli ElGamal, rastgele kâhin modelinde seçilmiş açık metinler altında güvenlidir.
:::

İspatın düşüncesi, @def:hmsg-random-oracle içindeki kâhin hakkında iki olgu kullanır: kimsenin sormadığı bir değer bilinmez ve indirgeme sorguları görür. $Z^* = g^{xr}$ meydan okumanın ortak elemanı, $E$ de $\mathcal{A}$'nın $H$'ye $Z^*$'ı sorması olayı olsun. $E$ gerçekleşene kadar $H(Z^*)$ tek kullanımlık anahtarı, $\mathcal{A}$'nın hiç görmediği düzgün dağılımlı bir dizgidir, bu yüzden meydan okuma $b$'yi tamamen gizler. Meydan okumanın yeni ve düzgün dağılımlı bir tek kullanımlık anahtar kullandığı $G_1$ oyunu, $E$'ye kadar gerçek $G_0$ oyunuyla aynıdır. Fark lemması (@lem:secd-difference) gereğince $\lvert \Pr[b' = b \text{, oyun: } G_0] - \frac12 \rvert \le \Pr[E \text{, oyun: } G_1]$ olur. $\mathcal{B}$ saldırganı $(g^x, g^r)$ alır, $\mathcal{A}$ için $pk = g^x$ ve $c_1 = g^r$ ile $G_1$'i çalıştırır, sorguları bir tabloyla cevaplar ve sonunda en çok $Q$ sorgudan düzgün rastgele seçilen birini döndürür. En az $\Pr[E]/Q$ olasılıkla haklı çıkar. Ayrıntıları @exr:dlgc-hashed-elgamal ister. Özetli ElGamal da yalın ElGamal gibi değiştirilebilir: $c_2$'nin bir bitini ters çevirmek, $m$'nin aynı bitini ters çevirir. Bu yüzden o da seçilmiş şifreli metinler altında güvenli değildir.

::: check chk:dlgc-elgamal
Örnek grupta $pk = 572$ ile $(4, 1144)$ ikilisi bir ElGamal şifreli metnidir. Hangi $r$ üssü kullanılmıştır ve mesaj nedir? Gönderen neden her mesaj için yeni bir $r$ çekmelidir?
:::
