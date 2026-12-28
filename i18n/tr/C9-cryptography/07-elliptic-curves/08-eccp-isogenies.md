---
title: İzojeniler
source: content/C9-cryptography/07-elliptic-curves/08-eccp-isogenies.md
source_hash: "6a88a694"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümün şimdiye kadarki her şeması, bir eğri üzerindeki bir ayrık logaritmaya dayanır. Büyük boyutlu bir kuantum bilgisayar buna son verirdi. Bu probleme dayanan şemaların, Shor algoritması nedeniyle, kuantum bilgisayarlara karşı güvenli olmadığı bilinmektedir [@nistir8545, Kısım 3.4]. @thm:dlgc-shor onun bir asal modülündeki biçimini ifade eder. Eğriler, bir logaritma sormayan ikinci bir tür problem verir. İki eğri verildiğinde, aralarında bir izojeni bulun. Bu kısım, bu problemin yaşadığı çizgeyi, onun üzerine kurulan bir özet fonksiyonunu ve onu kullanan şemaların başına gelenleri ele alır.

## Süpertekil eğrilerin çizgesi

$p > 3$, $p \equiv 3 \pmod 4$ olan bir asal ve $E_0$, $y^2 = x^3 - x$ olsun. @prop:ecff-x3-minus-x gereğince $\#E_0(\mathbb{F}_p) = p + 1$ olur, bu yüzden izi 0'dır, $E_0$ süpertekildir (@def:ecff-supersingular) ve $T^2 + p$'nin kökleri $\pm i\sqrt{p}$'dir. @thm:ecff-extension-count gereğince $\#E_0(\mathbb{F}_{p^2}) = p^2 + 1 + 2p = (p + 1)^2$ olur ve $\mathbb{F}_{p^2}$ üzerindeki iz $-2p$'dir.

$E$, $\mathbb{F}_{p^2}$ üzerinde, $E_0$'a $\mathbb{F}_{p^2}$ üzerindeki izojenilerin bir zinciriyle bağlanan bir eğri olsun. O zaman $E$'nin mertebesi 2 olan bütün noktaları $\mathbb{F}_{p^2}$ üzerindedir. Gerçekten @exr:isog-isogenous-count gereğince $\#E(\mathbb{F}_{p^2}) = (p + 1)^2$ olur, bu yüzden $E$'nin de $q = p^2$ üzerindeki izi $a = -2p$'dir. $E$'nin $\mathbb{F}_{p^2}$ üzerindeki $\varphi$ Frobenius endomorfizması için @lem:ecff-char-poly, $\deg(p + \varphi) = p^2 + ap + q = 0$ verir, bu yüzden $\varphi = [-p]$ olur. @prop:ecff-frobenius-hom (c) gereğince $E(\mathbb{F}_{p^2})$, $\varphi - 1 = [-(p + 1)]$'in çekirdeğidir; bu çekirdek $E[p + 1]$'dir ve $p + 1$ çift sayı olduğundan $E[2]$'yi içerir.

Demek ki böyle her $y^2 = x^3 + ax + b$ eğrisinin $\mathbb{F}_{p^2}$ üzerinde mertebesi 2 olan üç $(x_0, 0)$ noktası vardır. $\{O, (x_0, 0)\}$ çekirdeği için @thm:isog-velu içinde, $v = f'(x_0) = 3x_0^2 + a$, $u = 4f(x_0) = 0$ ve $w = x_0v$ olmak üzere, mertebesi 2 olan bir nokta vardır. Görüntü eğrisi ve dönüşüm şunlardır:
$$ E' : \ y^2 = x^3 + (a - 5v)x + (b - 7x_0v) , \qquad X = x + \frac{v}{x - x_0} . $$ {#eq:eccp-two-isogeny}
$\hat{\phi}$ dual izojenisi $E'$'den $E$'ye geri gider. Çekirdeği $\phi(E[2])$'dir: $\hat{\phi}\phi = [2]$ olduğundan bu küme $\ker \hat{\phi}$ içindedir ve $4/2 = 2$ elemanı, yani $\ker \hat{\phi}$ kadar elemanı vardır. Demek ki $x_1$ öteki iki kökten biriyse $(X(x_1), 0)$ noktası geri adımın çekirdeğini üretir. $x - X(x_1)$ ile bölme, $E'$'nin öteki iki kökü için ikinci dereceden bir polinom bırakır.

$\mathbb{F}_{p^2}$ üzerinde 2 dereceli **süpertekil izojeni çizgesi** (supersingular isogeny graph), her süpertekil $j$-değişmezi (@def:glaw-j-invariant) için bir köşesi olan çizgedir. Bir $E$ eğrisinin köşesinden, $E$'nin 2 mertebeli üç alt grubunun her biri için, görüntü eğrisinin $j$-değişmezine giden bir ayrıtı vardır. @thm:glaw-j-classifies gereğince bir köşe, $\overline{\mathbb{F}}_p$ üzerinde izomorfizma farkıyla bir eğriyi temsil eder. Bütün süpertekil $j$-değişmezleri $\mathbb{F}_{p^2}$ içindedir. Bunların sayısı $p \equiv 11 \pmod{12}$ için $\lfloor p/12 \rfloor + 2$, $p \equiv 7 \pmod{12}$ için $\lfloor p/12 \rfloor + 1$'dir. Çizge bağlantılıdır; asal bir $\ell \ne p$ dereceli izojeniler için $(\ell + 1)$-düzenlidir ve Ramanujan özelliğine sahiptir, bu yüzden üzerindeki rastgele yürüyüşler hızla yayılır [@defeo2017, Teorem 47].

Bu kısmın programı çizgede $E_0$'dan başlayarak genişlik öncelikli arama yapar. $p = 179$ için $16 = \lfloor 179/12 \rfloor + 2$ köşe bulur (@fig:eccp-isogeny-graph), $p = 1019$ için ise $86 = \lfloor 1019/12 \rfloor + 2$ köşe bulur; bunların 26'sı $\mathbb{F}_{1019}$ içindedir. Sayıyı altı asal için daha kontrol eder. Arama bütün süpertekil $j$-değişmezlerine ulaştığından çizge her durumda bağlantılıdır. $p = 179$ için $j = 0$'da üç ayrıtın hepsi aynı 121 köşesine gider, çünkü $j = 0$ olan eğrinin fazladan otomorfizmaları vardır. Bu yüzden 121'den 0'a gelen bir yürüyüş, eğriler üzerinde geri adımı atmadığı hâlde, yine 121'e gider.

::: figure fig:eccp-isogeny-graph {fig=c9-eccp-isogeny-graph width=0.95}
$\mathbb{F}_{179^2}$ üzerinde 2 dereceli süpertekil izojeni çizgesi; 16 köşesi, $j(E_0) = 1728 = 117$'ye uzaklıklarına göre sütunlara dizilmiştir. Her ayrıt bir kez çizilmiştir. Vurgu rengindeki yürüyüş, 010010 bitlerinin @alg:eccp-cgl ile özetidir ve 112'de biter. 101101 bitleri aynı köşeleri verir.
:::

## Charles, Goren ve Lauter'in özet fonksiyonu

Geri adımı hiç atmayan bir yürüyüş, bir bit dizgisini bir köşeye dönüştürür. Charles, Goren ve Lauter bu özet fonksiyonunu süpertekil çizge üzerinde önerdi. Her adımda bulunulan eğrinin, biri geriye giden üç ayrıtı vardır, bu yüzden öteki ikisi arasında bir bit seçim yapar. Seçim için sabit herhangi bir kural olur [@defeo2017, Kısım 13]. Program $\mathbb{F}_{p^2}$'yi, $A + Bi$'nin $(A, B)$ ikilisine göre sıralar.

::: algorithm alg:eccp-cgl (İzojeni çizgesinde yürüyüşle özet)
Girdi: $m_1, \dots, m_s$ bitleri; $\mathbb{F}_{p^2}$ üzerinde, kökleri programın sırasıyla $r_0 = 0$ ve $r_1, r_2 = 1, -1$ olan $E_0 : y^2 = x^3 - x$ eğrisi.
1. $E \gets E_0$
2. $k = 1, \dots, s$ için:
3. | $x_0 \gets r_{1 + m_k}$; $(E, X) \gets$ çekirdeği $\{O, (x_0, 0)\}$ olan @eq:eccp-two-isogeny ve $X$'in eski eğrinin sonraki kökündeki değeri
4. | $r_0 \gets X$; $r_1, r_2 \gets$ yeni eğrinin öteki kökleri, sırayla
5. $j(E)$ döndürün
:::

Başlangıçta geri adımın rolünü, çekirdeği $\{O, (0, 0)\}$ olan adım oynar. Bu, $[i](x, y) = (-x, iy)$ olmak üzere @thm:isog-endomorphism-classification içindeki $1 + [i]$ endomorfizmasıdır ve $j = 1728$'e geri götürür. `Step` fonksiyonu adım 3 ve 4'ü içerir.

```go file=examples/C9/curves/isogeny.go region=cgl
// IsoCurve is y^2 = x^3 + Ax + B over F_{p^2}, with the first coordinates
// R[0], R[1], R[2] of its three points of order 2. After a step, (R[0], 0)
// spans the kernel of the step back, and R[1] comes before R[2] in the
// order of less.
type IsoCurve struct {
    F    Field2
    A, B F2
    R    [3]F2
}

// less orders F_{p^2} by the pair (A, B).
func less(u, v F2) bool { return u.A < v.A || (u.A == v.A && u.B < v.B) }

// c is the integer n as an element of F_{p^2}.
func (E IsoCurve) c(n int64) F2 { return F2{A: Mod(n, E.F.P)} }

// J is the j-invariant 1728 * 4A^3 / (4A^3 + 27B^2).
func (E IsoCurve) J() F2 {
    F := E.F
    a3 := F.Mul(E.c(4), F.Mul(E.A, F.Mul(E.A, E.A)))
    d := F.Add(a3, F.Mul(E.c(27), F.Mul(E.B, E.B)))
    return F.Mul(F.Mul(E.c(1728), a3), F.Inv(d))
}

// Step is the 2-isogeny with kernel {O, (x0, 0)}, x0 = R[k], by the
// formulas of Velu: v = 3x0^2 + A, A' = A - 5v and B' = B - 7 x0 v. The
// point (R[i], 0) with i = k + 1 mod 3 goes to (X, 0), X = R[i] +
// v/(R[i] - x0), which spans the kernel of the dual isogeny. The other
// roots of x^3 + A'x + B' = (x - X)(x^2 + Xx + X^2 + A') are
// (-X + s)/2 and (-X - s)/2, with s^2 = -3X^2 - 4A'.
func (E IsoCurve) Step(k int) IsoCurve {
    F := E.F
    x0, ri := E.R[k], E.R[(k+1)%3]
    v := F.Add(F.Mul(E.c(3), F.Mul(x0, x0)), E.A)
    A := F.Sub(E.A, F.Mul(E.c(5), v))
    B := F.Sub(E.B, F.Mul(E.c(7), F.Mul(x0, v)))
    X := F.Add(ri, F.Mul(v, F.Inv(F.Sub(ri, x0))))
    s, ok := F.Sqrt(F.Neg(F.Add(F.Mul(E.c(3), F.Mul(X, X)), F.Mul(E.c(4), A))))
    if !ok {
        panic("the points of order 2 are not defined over F_{p^2}")
    }
    h := F.Inv(E.c(2))
    r1, r2 := F.Mul(F.Sub(s, X), h), F.Mul(F.Neg(F.Add(s, X)), h)
    if less(r2, r1) {
        r1, r2 = r2, r1
    }
    return IsoCurve{F: F, A: A, B: B, R: [3]F2{X, r1, r2}}
}

// Hash is the hash of Charles, Goren and Lauter on the bits m (each 0 or
// 1). For each bit b it takes the step with kernel (R[1 + b], 0), so it
// never takes the step back, and it returns the j-invariant at the end.
func (E IsoCurve) Hash(m []byte) F2 {
    for _, b := range m {
        E = E.Step(1 + int(b))
    }
    return E.J()
}
```

::: example ex:eccp-cgl ($\mathbb{F}_{1019^2}$ üzerinde özet)
$p = 1019$ için başlangıçta $j(E_0) = 1728 \equiv 709$'dur. Program $H(0) = H(1) = 138$ verir; bu, $j = 287\,496 = 66^3$'ün 1019 modülündeki değeridir. Ayrıca $H(10110010) = 348 + 660i$ verir. $H(011) = H(00110) = 731 + 514i$ de bulur. Burada böyle çakışmalar olmak zorundadır: çizgenin 86 köşesi vardır, 7 bitlik dizgilerin sayısı ise 128'dir.
:::

Oyuncak çizge fazlasıyla küçüktür, ama sonraki önermenin açıkladığı nesne çakışmadır. Birkaç yüz bitlik bir asalla çizgenin, kullanımdaki bir eğrinin grubu kadar çok köşesi olur.

::: proposition prop:eccp-cgl (Çakışmalar endomorfizma verir)
$E_0$, $p > 3$ olmak üzere $\mathbb{F}_{p^2}$ üzerinde, mertebesi 2 olan bütün noktaları $\mathbb{F}_{p^2}$ üzerinde olan süpertekil bir eğri olsun; 2-izojenilerin yürüyüşleri $E_0$'dan başlasın ve geri adımı hiç atmasın.

1. $s$ uzunluğunda bir yürüyüşün $\phi : E_0 \to E$ bileşkesinin çekirdeği $2^s$ mertebeli devirli bir gruptur. Farklı iki bit dizgisi farklı iki çekirdek verir.
2. $m$ ve $m'$ dizgileri, uzunlukları $s$ ve $t$ olan ve $j(E) = j(E')$ koşulunu sağlayan $\phi : E_0 \to E$ ve $\psi : E_0 \to E'$ yürüyüşlerini versin. O zaman bir $\iota : E \to E'$ izomorfizması vardır ve $\alpha = \hat{\psi}\iota\phi$, $E_0$'ın $2^{s + t}$ dereceli bir endomorfizmasıdır.
3. Ayrıca $m \ne m'$ ise $\alpha$ bir $[m_0]$ tam sayısı değildir.
:::

::: proof
1. $\phi = \phi_s \cdots \phi_1$ ve $\chi = \phi_{s - 1} \cdots \phi_1 : E_0 \to E_{s - 1}$ yazın. Her $\phi_k$ örtendir ve lifleri $\ker \phi_k$'nin yan kümeleridir (@thm:isog-kernel-degree), bu yüzden tümevarımla $\ker \phi = \chi^{-1}(\ker \phi_s)$'nin $2^{s - 1} \cdot 2 = 2^s$ noktası vardır. $s = 1$ için çekirdeğin mertebesi 2'dir, bu yüzden devirlidir. $s \ge 2$ olsun. Tümevarımla $\ker \chi$ devirlidir. $E_0[2^s] \cong (\mathbb{Z}/2^s)^2$'nin (@prop:isog-deg-n) bir alt grubu en çok iki devirli grubun çarpımıdır. Devirli değilse $E_0[2]$'nin dört noktasını içerir. $\ker \phi \supseteq E_0[2]$ olduğunu varsayalım. $\ker \chi$ devirli olduğundan mertebesi 2 olan tam olarak bir nokta içerir, bu yüzden $\chi(Q) \ne O$ olan bir $Q \in E_0[2]$ vardır. O zaman $Q' = \phi_{s - 2} \cdots \phi_1(Q) \in E_{s - 2}[2]$ ile $\chi(Q) = \phi_{s - 1}(Q')$ olur, bu yüzden, @fig:eccp-isogeny-graph şeklinden önce gösterildiği gibi, $\chi(Q)$, $\phi_{s - 1}(E_{s - 2}[2]) = \ker \hat{\phi}_{s - 1}$ içindedir. Ayrıca $\phi_s(\chi(Q)) = \phi(Q) = O$ olur. Demek ki $\phi_s$ ve $\hat{\phi}_{s - 1}$'in çekirdeklerinin ikisi de $\{O, \chi(Q)\}$ grubudur ve $s$. adım geri gider. Bu dışarıda bırakılmıştır, bu yüzden $\ker \phi$ devirlidir.

İkinci iddia için, farklı uzunluktaki dizgiler farklı mertebeli çekirdekler verir. $m$ ve $m'$ aynı uzunlukta olsun ve ilk kez $k$. bitte farklılaşsın. O zaman ilk $k - 1$ adım aynıdır ve ilk $k$ adımın bileşkelerinin çekirdekleri, $C$ $k$. adımın çekirdeğinin ters görüntüsü olduğundan, $2^k$ mertebeli $C \ne C'$ gruplarıdır. Devirli bir grupta her mertebeden yalnızca bir alt grup vardır. Demek ki $C$, $\ker \phi$'nin, $C'$ de $\ker \psi$'nin $2^k$ mertebeli alt grubudur ve $\ker \phi \ne \ker \psi$ olur.

2. $\iota$ izomorfizması @thm:glaw-j-classifies gereğince vardır. Derece çarpımsaldır (@lem:isog-field-degree), $\deg \iota = 1$ ve $\deg \hat{\psi} = \deg \psi$'dir (@thm:isog-dual), bu yüzden $\deg \alpha = 2^t \cdot 1 \cdot 2^s$ olur.

3. $\alpha = [m_0]$ olduğunu varsayalım. O zaman @prop:isog-deg-n gereğince $m_0^2 = \deg \alpha = 2^{s + t}$ olur, bu yüzden $s + t = 2h$ ve $m_0 = \pm 2^h$'dir. $\alpha$'nın çekirdeği $E_0[2^h] \cong (\mathbb{Z}/2^h)^2$'dir ve madde 1 gereğince $2^s$ mertebeli devirli bir grup olan $\ker \phi$'yi içerir. $E_0[2^h]$'nin her noktasının mertebesi en çok $2^h$'dir, bu yüzden $s \le h$ olur. @thm:isog-dual gereğince $\hat{\alpha} = \hat{\phi}\hat{\iota}\psi$ ve $\hat{\alpha} = \widehat{[m_0]} = [m_0]$ olur; burada $\hat{\iota}\iota = [1]$ olduğundan $\hat{\iota} = \iota^{-1}$'dir. Aynı argüman $t \le h$ verir, bu yüzden $s = t = h$ olur. Şimdi $\hat{\psi}\psi = [2^h]$'dir ve $\hat{\psi}$ bir homomorfizmadır, bu yüzden, $m_0 = \pm 2^h$ olan işaret için
$$ \hat{\psi}(\iota\phi \mp \psi) = [m_0] \mp [2^h] = 0 $$
olur. $\iota\phi \mp \psi$ 0 olmasaydı $\hat{\psi}$ ile bileşkesinin derecesi $2^h \deg(\iota\phi \mp \psi) > 0$ olurdu. Dolayısıyla $\iota\phi = \pm\psi$ ve $\ker \phi = \ker \psi$ olur. Madde 1 gereğince $m = m'$'dür.
:::

Demek ki özet fonksiyonunun bir çakışması, $E_0$'ın bir tam sayı olmayan bir endomorfizmasını verir. @thm:isog-endomorphism-classification teoreminin diliyle, $E_0$'ın böyle endomorfizmalarını bulmak zorsa özet fonksiyonu çakışmaya dirençlidir. Tersine, çakışma bulmak, başlangıç eğrisinin bir tam sayı olmayan bir endomorfizmasını hesaplamaya denktir [@defeo2017, Kısım 13]. Bizim başlangıcımız için bu kolaydır. $E_0$'ın $[i]$ otomorfizması $(1, 0)$'ı $(-1, 0)$'a götürür ve bir $0w$ dizgisinin yürüyüşünü, 1 bitiyle başlayan ve hiç geri gitmeyen bir yürüyüşe götürür. Demek ki $w$ kadar uzun bir $w'$ dizgisi için $H(0w) = H(1w')$ olur. Program bunu en çok 12 bitlik bütün $w$'ler için kontrol eder ve bu 8191 dizginin 7983'ü için $w'$, $w$'nin tümleyenidir (@exr:eccp-cgl-mirror). @fig:eccp-isogeny-graph içinde 010010 ve 101101 dizgileri bunu gösterir.

Demek ki başlangıç eğrisi, endomorfizma halkasını kimsenin bilmediği bir eğri olmalıdır ve böyle endomorfizmaları bulmanın zor olduğu iddiası bir varsayımdır. NIST'in ek imzalar sürecinin ikinci turu sırasında böyle varsayımlara karşı, klasik ya da kuantum, polinom süreli hiçbir saldırı bildirilmedi [@nistir8610, Kısım 3.3]. De Feo, özet fonksiyonunun, seçilen parametrelerde arka kapılara yol açabilecek zayıflıklarını bildirir [@defeo2017, Kısım 13].

## SIDH değişimi ve 2022 saldırısı

Jao ve De Feo'nun SIDH değişimi, iki tarafın aynı köşeler üzerindeki iki çizgede yürümesini sağlar [@defeo2017, Kısım 14]. Küçük $\ell_A \ne \ell_B$ asalları ve küçük bir $f$ eş çarpanıyla bir $p = \ell_A^{e_A}\ell_B^{e_B}f \mp 1$ asalı alın. $\mathbb{F}_{p^2}$ üzerinde $(p \pm 1)^2$ noktalı süpertekil bir $E$ eğrisi, $E[\ell_A^{e_A}]$'nın bir $P_A, Q_A$ tabanını ve $E[\ell_B^{e_B}]$'nin bir $P_B, Q_B$ tabanını alın. $A$ tarafı, mertebesi $\ell_A^{e_A}$ olan gizli bir $R_A = m_AP_A + n_AQ_A$ noktası seçer ve $\alpha : E \to E_A = E/\langle R_A \rangle$ izojenisini hesaplar. $E_A$'yı $\alpha(P_B)$ ve $\alpha(Q_B)$ ile birlikte yayımlar. $B$ tarafı aynısını $R_B$, $\beta : E \to E_B$, $\beta(P_A)$ ve $\beta(Q_A)$ ile yapar. Sonra $A$, $E_B/\langle m_A\beta(P_A) + n_A\beta(Q_A) \rangle$'yı, $B$ de kendi sırrıyla $E_A$ üzerindeki eğriyi hesaplar.

İkisi de aynı $j$-değişmezini elde eder. $\beta$ bir homomorfizma olduğundan $m_A\beta(P_A) + n_A\beta(Q_A) = \beta(R_A)$ olur. $E \to E_B \to E_B/\langle \beta(R_A) \rangle$ bileşkesinin çekirdeği $\beta^{-1}\langle \beta(R_A) \rangle = \langle R_A \rangle + \langle R_B \rangle$'dir. Aynısı $A$'nın tarafında da geçerlidir. Çekirdekleri aynı olan iki ayrılabilir izojeni, iki yönde @lem:isog-factor gereğince, görüntülerinin bir izomorfizmasıyla ayrılır, bu yüzden @thm:glaw-j-classifies tek bir $j$-değişmezi verir.

Fazladan $\alpha(P_B)$ ve $\alpha(Q_B)$ noktaları değişimin çalışmasını sağlar; onu ele veren de onlar oldu. $\alpha$'yı, mertebesi $\deg \alpha$ ile aralarında asal olan $E[\ell_B^{e_B}]$ grubunun tamamında belirlerler ve @exr:eccp-sidh-torsion bunun bir gözlemciye ne söylediğini gösterir. 2022'de Castryck ve Decru, gizli izojeninin açık verilerden verimli biçimde bulunabileceğini gösterdi [@castryckdecru2023] ve saldırılar burulma noktalarının bu görüntülerine dayanır [@nistir8545, Kısım 3.4]. SIDH üzerine kurulu SIKE şeması NIST sürecinin dördüncü turundaydı ve şemayı sunanlar onun güvenli olmadığını kabul etti [@nistir8545, Kısım 1]. NIST onu eledi [@nistir8545, Kısım 3.4]. İzojenilere dayanan başka şemalar bu fazladan noktaları kullanmaz [@nistir8545, Kısım 3.4]. @prop:eccp-cgl içindeki özet fonksiyonu bunlardan biridir, çünkü yalnızca eğriler yayımlar.

## CSIDH ve SQIsign

İki şema, burulma noktalarının hiçbir görüntüsünü yayımlamaz. CSIDH değişiminde eğriler büyük bir $\mathbb{F}_p$ asal cismi üzerinde süpertekildir ve değişmeli bir grup onlara etki eder. Böylece iki taraf, Diffie ve Hellman'ın değişimindeki gibi, sırlarını iki sıradan herhangi biriyle birleştirebilir [@castryck2018]. Grup, @def:cmul-class-number içindeki gibi, bir sanal kuadratik cisimdeki bir düzenin sınıf grubudur. $\mathbb{F}_p$ üzerindeki, $\mathbb{F}_p$ üzerinde tanımlı endomorfizmalarının halkası bu düzen olan süpertekil eğrilere serbest ve geçişli etki eder [@castryck2018, Kısım 3]. Couveignes'in ve Rostovtsev ile Stolbunov'un daha eski değişimi, aynı yapıya sahip sıradan eğriler kullanır [@defeo2017, Teorem 53]. Childs, Jao ve Soukharev, Kuperberg'in ve Regev'in sırrı alt üstel sürede bulan kuantum algoritmalarını bu değişime uyarladı [@defeo2017, Kısım 14.1]. CSIDH aynı değişmeli yapıya sahiptir ve yazarları onun güvenlik düzeyini, AES-128 düzeyinde 64 baytlık açık anahtarları, bir sanı olarak verir [@castryck2018].

SQIsign imza şeması, süpertekil eğriler arasında izojeni bulmanın ve onların endomorfizma halkalarını hesaplamanın varsayılan zorluğuna dayanır. Bir kimlik doğrulama protokolünü, Fiat ve Shamir'in dönüşümüyle imzalara dönüştürür. Turundaki adaylar arasında, anahtar ve imza boyutlarının toplamı en küçük olan odur [@nistir8610, Kısım 3.3]. SIKE'a yapılan saldırıların kullandığı burulma noktalarından kaçınır. NIST Mayıs 2026'da onu, ek imzalar sürecinin üçüncü turu için dokuz adaydan biri olarak seçti [@nistir8610]. NIST'in standart yaptığı şemalar, Bölüm 11'in, “Kuantum sonrası standartlar” bölümünün konusudur.

## Açık kalanlar

2026 itibarıyla üç soru açıktır. Verilen iki süpertekil eğri arasında bir izojeni bulmak ve bir eğrinin endomorfizma halkasını hesaplamak zor mudur? CSIDH'inki gibi değişmeli bir etki, kullanılan boyutlarda yeterince güçlü müdür? SQIsign'ın matematiksel olarak karmaşık olan imzalama işlemi tamamen sabit süreli yapılabilir mi [@nistir8610, Kısım 3.3]? 2022 saldırısı, @sec:eccp-opening kısmının geçersiz eğrileri gibi, bir hatırlatmadır. Zor bir problem yetmez; yayımlanan veriler cevaba daha kısa bir yol vermemelidir.

::: check chk:eccp-isogenies
1. @eq:eccp-two-isogeny formülünü $x_0 = 1$ ile $E_0 : y^2 = x^3 - x$'e uygulayın. Hangi eğriyi elde edersiniz ve onun $j$-değişmezi nedir?
2. @alg:eccp-cgl içinde bir adımın neden üç değil iki seçeneği vardır ve yeni eğrinin hangi noktası geri adımın çekirdeğini üretir?
3. @prop:eccp-cgl önermesinin 3. maddesinde, uzunlukları 3 ve 4 olan iki yürüyüşün, $\alpha$ bir tam sayı olacak biçimde çakışmasını, asıl argüman başlamadan hangi olgu dışlar?
:::
