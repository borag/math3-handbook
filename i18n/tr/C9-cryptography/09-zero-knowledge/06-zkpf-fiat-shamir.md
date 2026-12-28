---
title: Konuşmasız ispatlar
source: content/C9-cryptography/09-zero-knowledge/06-zkpf-fiat-shamir.md
source_hash: "1f85ad1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önceki kısımlardaki bir ispat bir konuşmadır ve yalnızca ona katılan doğrulayıcıyı ikna eder. Bir dinleyici meydan okumaların rastgele mi olduğunu, yoksa önceden mi kararlaştırıldığını söyleyemez. Çoğu zaman herkesin sonradan kontrol edebileceği bir ispat isteriz, örneğin bir oya eklenmiş bir ispat. Fiat ve Shamir [@fiatshamir1987] doğrulayıcının yerine bir özet fonksiyonu koydular. Bu kısım, bu fikrin rastgele kâhin modelinde işlediğini ispatlar ve özete neyin girmesi gerektiğini gösterir.

## Dönüşüm

$(\mathcal{P}, \mathcal{V})$, bir $R$ bağıntısı için bir Sigma protokolü ve $H$, değerleri meydan okumalar olan bir özet fonksiyonu olsun. Bir $\pi = (a, z)$ ispatını tek hamlede yapan dönüşüme **Fiat-Shamir dönüşümü** (Fiat-Shamir transform) denir. İspatlayıcı ilk mesajı $a$'yı hesaplar, şunu alır:
$$ e = H(x, a) , $$ {#eq:zkpf-fiat-shamir}
ve $e$'nin $z$ cevabını hesaplar. Doğrulayıcı $e$'yi @eq:zkpf-fiat-shamir ile hesaplar ve $(a, e, z)$ konuşma kaydını kontrol eder. Özet, dürüst doğrulayıcıyı oynar: değeri rastgele görünür ve ispatlayıcı onu ancak $a$ sabitlendikten sonra sorabilir. Schnorr imzası (@def:dsig-schnorr), özetinde $m$ mesajı bulunan bu dönüşümdür: $e = H(R, m)$. Anahtarla birlikte sabit olan $y$ önermesini dışarıda bırakır.

Herhangi bir şey ispatlamak için Bölüm 4'ün rastgele kâhin modelini (@def:hmsg-random-oracle) kullanırız. Bütün taraflar tek bir $H$ rastgele kâhinini sorgulayabilir ve bir indirgeme sorguları gözlemleyip cevapları programlayabilir. $L$, tanığı olan $x$ önermelerinin kümesi olsun.

::: definition def:zkpf-nizk (Etkileşimsiz sıfır bilgi ispatı)
Rastgele kâhin modelinde $R$ için bir etkileşimsiz sıfır bilgi ispatı, $H$'ye erişimi olan bir verimli algoritma çiftidir. $\mathrm{Prove}^H(x, w)$ bir $\pi$ kelimesi, $\mathrm{Verify}^H(x, \pi)$ ise kabul ya da ret döndürür. Üç özelliği vardır.

1. Tamlık: $(x, w) \in R$ için $\mathrm{Verify}^H(x, \mathrm{Prove}^H(x, w))$ kabul eder.
2. $\varepsilon(Q)$ hatalı sağlamlık: $H$'ye en çok $Q$ sorgu yapan ve süresi üzerinde hiçbir sınır olmayan her algoritma, $x \notin L$ ve $\mathrm{Verify}^H(x, \pi) = \text{kabul}$ olan bir $(x, \pi)$ ikilisini en çok $\varepsilon(Q)$ olasılıkla döndürür.
3. Sıfır bilgi: $H$'ye yapılan sorguları ve ispat isteklerini cevaplayan ve bir durum saklayan, simülatör denen verimli bir $\mathcal{S}$ algoritması vardır. $\mathcal{D}$ verimli olsun. Gerçek dünyada $\mathcal{D}$ gerçek $H$'yi sorgular ve her $(x, w) \in R$ isteği $\mathrm{Prove}^H(x, w)$ alır. Simüle edilen dünyada iki tür sorguyu da $\mathcal{S}$ cevaplar ve her istekten yalnızca $x$'i alır. $\mathcal{D}$'nin 1 döndürmesinin iki olasılığı arasındaki fark ihmal edilebilirdir.
:::

Özet sorgularını simülatör cevaplar, bu yüzden $H$'yi programlayabilir. Geri sarmanın yerini alan güç budur. Bu, sağlamlığı bozmaz, çünkü sağlamlık gerçek kâhinden söz eder ve bir ispatlayıcı onu programlayamaz.

## Sağlamlık ve simülasyon

::: theorem thm:zkpf-fiat-shamir (Fiat-Shamir dönüşümü)
$(\mathcal{P}, \mathcal{V})$, $R$ için meydan okuma kümesi $\mathcal{C} = \{0, 1\}^\ell$ olan bir Sigma protokolü olsun. Dürüst ispatlayıcının her ilk mesajının her değeri en çok $2^{-\beta}$ olasılıkla aldığını varsayalım. $H$, çıktıları $\ell$ bitlik bir rastgele kâhin olsun. O zaman protokolün Fiat-Shamir dönüşümünün üç özelliği vardır.

1. Tamdır.
2. $\varepsilon(Q) = (Q + 1)/2^\ell$ hatasıyla sağlamdır.
3. Öyle bir simülatör vardır ki $H$'ye $Q$ sorgu yapan ve $Q_P$ istekte bulunan bir ayırt edicinin avantajı en çok $Q_P (Q + Q_P)/2^\beta$ olur.
:::

$\ell$ ve $\beta$, $\lambda$ ile lineer olarak büyüdüğünde ve $\mathcal{D}$ verimli olduğunda iki sınır da ihmal edilebilirdir. Demek ki dönüşüm bir etkileşimsiz sıfır bilgi ispatı verir. Schnorr'un protokolü için $a = g^k$ grupta düzgün dağılır, bu yüzden $2^\beta = q$'dur ve $\ell$ bitlik meydan okumalar $2^\ell \le q$ gerektirir.

::: proof
Tamlık sağlanır, çünkü dürüst bir konuşma kaydı her meydan okuma için kabul edilir.

Sağlamlık için $x \notin L$'yi ve bir $a$ ilk mesajını sabit tutun. En çok bir $e \in \mathcal{C}$ için, $(a, e, z)$'nin kabul edildiği bir $z$ cevabı vardır. Böyle iki meydan okuma, özel sağlamlık gereğince $x$ için bir tanık verirdi, oysa $x$'in tanığı yoktur. $\mathcal{A}$ en çok $Q$ sorgu yapsın ve $(x, (a, z))$ döndürsün. Onu, daha önce sorgulamadıysa, çıktı vermeden önce $H(x, a)$'yı sorgulayacak biçimde değiştirin. Bu en çok bir sorgu ekler. Şimdi $\mathcal{A}$ yalnızca $x \notin L$ olan bir $(x, a)$ sorgusu, varsa, $(x, a)$'nın tek iyi meydan okumasını alırsa kazanır. Yeni bir sorgunun cevabı $\mathcal{C}$ içinde düzgün dağılır ve sorgudan bağımsızdır, bu yüzden bunun olasılığı her sorgu için en çok $2^{-\ell}$'dir. $Q + 1$ sorgu üzerinde birleşim sınırı (@thm:union-bound) iddiayı verir.

Sıfır bilgi için $\mathcal{S}$, $H$ için verdiği değerlerin bir tablosunu tutar. $H$'nin bir sorgusu, tablodaki değeri ya da tabloya hemen konan yeni ve düzgün dağılımlı bir değeri alır. Bir $x$ isteği şöyle cevaplanır: düzgün dağılımlı bir $e \in \mathcal{C}$ çekin ve Sigma protokolünün simülatörünü $(x, e)$ üzerinde çalıştırıp $(a, z)$ elde edin. $(x, a)$ tablodaysa durun ve “başarısız” döndürün. Değilse tabloya $H(x, a) := e$ koyun ve $(a, z)$ cevabını verin.

Bir ara dünyayla karşılaştırın. Bu, bir $(x, w)$ isteğini dürüst ispatlayıcının şöyle cevaplaması dışında gerçek dünyadır. $a$'yı hesaplar ve düzgün dağılımlı bir $e$ çeker. $(x, a)$ tablodaysa “başarısız” ile durur, değilse $H(x, a) := e$ koyar ve bu $e$ için $(a, z)$ cevabını verir. Bir başarısızlığa kadar ara dünyanın dağılımı gerçek dünyanın dağılımıdır. Gerçek dünyada, $(x, a)$'nın henüz bir değeri yoksa $e = H(x, a)$ yeni ve düzgün dağılımlı bir değerdir. Demek ki iki dünya yalnızca “başarısız” olayında farklıdır. Her istek tabloda en çok $Q + Q_P$ kayıt bulur ve $a$ her değeri en çok $2^{-\beta}$ olasılıkla alır. Bu yüzden her istek en çok $(Q + Q_P) 2^{-\beta}$ olasılıkla, isteklerden en az biri de en çok $Q_P (Q + Q_P) 2^{-\beta}$ olasılıkla başarısız olur.

Ara dünya ile simüle edilen dünyanın dağılımı aynıdır. İkisinde de $e$ düzgün dağılır ve @def:zkpf-sigma içindeki üçüncü özellik gereğince, $e$ verildiğinde $(a, z)$ ikilisinin dağılımı, meydan okuması $e$ olan dürüst bir çalıştırmanın dağılımıdır. “Başarısız” olayı yalnızca $(x, a)$'ya ve tabloya bağlıdır, bu yüzden onun da dağılımı aynıdır. Demek ki $\mathcal{D}$'nin avantajı en çok $Q_P (Q + Q_P)/2^\beta$'dır.
:::

## Özete ne girer

$x$ önermesi, @eq:zkpf-fiat-shamir içinde $H$'nin girdisinin bir parçasıdır. Zayıf bir biçim yalnızca ilk mesajın özetini alır: $e = H(a)$. O zaman sağlamlık ispatı geçersizdir: bir hileci $x$'i $e$'yi öğrendikten sonra seçebilir. Bernhard, Pereira ve Warinschi [@bernhard2012] zayıf biçimin uygulamada geçtiğini ve oylama şemalarının güvenlik argümanını bozduğunu gösterdiler. Sonraki örnek, @eq:zkpf-dleq eşit logaritmalar ispatına yapılan saldırıyı gösterir.

::: example ex:zkpf-weak-fs (Zayıf özetle yanlış bir önerme)
Örnek grubu ve $h = 4^{700} \bmod 2039 = 854$ elemanını alın. Bir hileci $k_1 = 10$, $k_2 = 20$ ve $z = 30$ seçer ve $a_1 = 4^{10} \bmod 2039 = 530$ ve $a_2 = 854^{20} \bmod 2039 = 1049$ gönderir. Programın zayıf özeti $e = H(530, 1049) = 393$ verir. Hileci önermeyi ancak şimdi seçer:
$$ A = (g^z a_1^{-1})^{e^{-1}} = 949 , \qquad B = (h^z a_2^{-1})^{e^{-1}} = 1171 , $$
burada $e^{-1}$, 1019 modülünde alınır. @eq:zkpf-dleq kontrollerinin ikisi de sağlanır: hepsi 2039 modülünde $4^{30} = 1454 = 530 \cdot 949^{393}$ ve $854^{30} = 819 = 1049 \cdot 1171^{393}$. Ama $\log_4 A = 892$ ve $\log_h B = 446$'dır, bu yüzden önerme yanlıştır. Önerme özetteyken $e = H(g, h, A, B, a_1, a_2) = 851$ olur ve kontrol başarısız olur.
:::

Kural, grup, üreteçler ve her açık değerle birlikte önermenin tamamının ve ilk mesajın özetini almaktır. Tek bir özetin farklı kullanımları, @pit:hmsg-domains içindeki gibi, farklı önekler gerektirir.

## Kendini ispatlayan bir oy

Bu bölümün parçaları artık basit bir oylama verir. Bir otorite bir $h = g^x$ ElGamal anahtarı yayımlar (@def:dlgc-elgamal). Oyu $v \in \{0, 1\}$ olan bir seçmen düzgün dağılımlı bir $r$ çeker ve şu kutuyu yayımlar:
$$ (C_1, C_2) = (g^r, g^v h^r) , $$ {#eq:zkpf-vote}
bu, $g^v$'nin bir ElGamal şifrelemesidir. $\mathbb{G}^2$'deki her ikili, $q$ modülünde tek bir $r$ ve tek bir $v$ üssü için bu biçimdedir. Bir seçmen $v = 5$ yayımlayabilir ve kutudaki hiçbir şey bunu göstermez. Bu yüzden seçmen, $v = 0$ ya da $v = 1$ olduğunun bir ispatını ekler. $s$ tarafı, $v = s$ olduğunda tanığı $r$ olan $(h, C_1, C_2 g^{-s})$ eşit logaritmalar önermesidir. İspat iki tarafı @alg:zkpf-or ile birleştirir ve dönüşüm, $e = H(h, C_1, C_2, a_0, a_1)$ ile, onu tek bir mesaj yapar.

```go file=examples/C9/zkproofs/sigma.go region=or
// CastVote encrypts v with the key h and proves that v is 0 or 1. The true
// side v runs the proof of equal logarithms with a fresh k. The other side
// is simulated: its challenge and answer are drawn first, and its first
// message is computed from them. The challenge of the true side is what
// is left of the hashed challenge e, so that E0 + E1 = e modulo Q.
func CastVote(h, v, r int64, rnd *rand.Rand) Vote {
    t := Vote{C1: Exp(G, r), C2: Mul(Exp(G, v), Exp(h, r))}
    o := 1 - int(v)
    k := rnd.Int64N(Q)
    eo, zo := rnd.Int64N(Q), rnd.Int64N(Q)
    bo := side(t.C2, o)
    fake1 := Mul(Exp(G, zo), Inv(Exp(t.C1, eo), P))
    fake2 := Mul(Exp(h, zo), Inv(Exp(bo, eo), P))
    if v == 0 {
        t.A1, t.A2, t.B1, t.B2 = Exp(G, k), Exp(h, k), fake1, fake2
    } else {
        t.A1, t.A2, t.B1, t.B2 = fake1, fake2, Exp(G, k), Exp(h, k)
    }
    e := Hash(h, t.C1, t.C2, t.A1, t.A2, t.B1, t.B2)
    ev := Mod(e-eo, Q)
    zv := Mod(k+ev*r, Q)
    if v == 0 {
        t.E0, t.Z0, t.E1, t.Z1 = ev, zv, eo, zo
    } else {
        t.E0, t.Z0, t.E1, t.Z1 = eo, zo, ev, zv
    }
    return t
}

// CheckVote checks that the two challenges add up to the hashed challenge
// and that both sides are accepted conversations.
func CheckVote(h int64, t Vote) bool {
    e := Hash(h, t.C1, t.C2, t.A1, t.A2, t.B1, t.B2)
    return Mod(t.E0+t.E1, Q) == e &&
        EqCheck(G, h, t.C1, side(t.C2, 0), t.A1, t.A2, t.E0, t.Z0) &&
        EqCheck(G, h, t.C1, side(t.C2, 1), t.B1, t.B2, t.E1, t.Z1)
}
```

::: proposition prop:zkpf-vote (Bir oyun ispatı)
$H$'yi, değerleri $\mathbb{Z}/q\mathbb{Z}$ içinde düzgün dağılan bir rastgele kâhin olarak modelleyin. O zaman dürüst bir oy `CheckVote` kontrolünden geçer. $v \notin \{0, 1\}$ olan bir kutu, $Q$ sorgu yapan bir hileci için en çok $(Q + 1)/q$ olasılıkla geçer. İspatlar, en çok $Q_P (Q + Q_P)/q$ avantajla, kutulardan simüle edilebilir.
:::

::: proof
@exr:zkpf-dleq ve @prop:zkpf-or gereğince iki tarafın protokolü, meydan okuma kümesi $\mathbb{Z}/q\mathbb{Z}$ olan bir Sigma protokolüdür. Dürüst ilk mesajı, $k$ düzgün dağılımlı olmak üzere $(g^k, h^k)$'yi içerir, bu yüzden her değeri en çok $1/q$ olasılıkla alır. @thm:zkpf-fiat-shamir ispatı yalnızca $H$'nin değerlerinin meydan okuma kümesinde düzgün dağıldığını kullanır. Demek ki $2^\ell$ ve $2^\beta$ yerine $q$ konarak uygulanır. $v \notin \{0, 1\}$ olan bir kutu iki taraf için de, dolayısıyla birleştirilmiş protokol için de yanlış bir önermedir.
:::

Demek ki kutu yalnızca $v$'nin 0 ya da 1 olduğunu gösterir. Karar Diffie-Hellman problemi zor olduğunda kutu $v$'yi gizler (@thm:dlgc-elgamal) ve ispat kutudan yapılabilir. Bütün kutuların çarpımı, oyların toplamının bir kutusudur ve otorite yalnızca bu çarpımı açar. @exr:zkpf-vote sayımı tamamlar.

::: example ex:zkpf-vote (Örnek grupta bir oy)
Otoritenin anahtarı $h = 4^{456} \bmod 2039 = 1777$'dir. $v = 1$ ve $r = 300$ olan bir seçmen $(C_1, C_2) = (4^{300}, 4 \cdot 1777^{300}) = (522, 701)$ yayımlar. Taraf 0 yanlıştır ve seçmen onu $e_0 = 128$ ve $z_0 = 344$ ile simüle eder. Bu $a_0 = (1913, 1054)$ verir ve gerçekten $4^{344} = 740 = 1913 \cdot 522^{128}$ ve $1777^{344} = 1281 = 1054 \cdot 701^{128}$ olur. $C_2 / 4 = 685$ olan taraf 1 için seçmen $k = 441$ çeker ve $a_1 = (4^{441}, 1777^{441}) = (1225, 178)$ gönderir. Özet $e = 840$ verir. Demek ki $e_1 = 840 - 128 = 712$ ve $z_1 = 441 + 712 \cdot 300 \bmod 1019 = 51$ olur. Taraf 1'in kontrolleri $4^{51} = 313 = 1225 \cdot 522^{712}$ ve $1777^{51} = 60 = 178 \cdot 685^{712}$'dir. Bütün sayılar 2039 modülündedir. @fig:zkpf-or bölünmeyi gösterir.
:::

::: check chk:zkpf-fiat-shamir
1. Bir Fiat-Shamir ispatı 128 bitlik meydan okumalar kullanıyor. Bir hileci $2^{60}$ sorgu yapıyor. Yanlış bir önermeyi ispatlama olasılığını sınırlayın.
2. @ex:zkpf-weak-fs içinde hileci neden önce $A$ ve $B$'yi, sonra $a_1$ ve $a_2$'yi seçemez?
3. İkinci bir seçmen, birinci seçmenin kutusunu ve ispatını kopyalıyor. Kopya `CheckVote` kontrolünden geçer mi? Bunu engellemek için özetin girdisine ne eklenebilir?
:::
