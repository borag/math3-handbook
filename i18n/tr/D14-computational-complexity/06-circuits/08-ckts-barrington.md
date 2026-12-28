---
title: Beş durum yeter
source: content/D14-computational-complexity/06-circuits/08-ckts-barrington.md
source_hash: "8ed74054"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir makine $x$'in harflerini sabit bir sırayla okur, bazılarını birçok kez. İki okuma arasında yalnızca az bir bilgi tutar: $w$ durumdan birini. Sabit bir $w$ için ne kadar hesap yapabilir? $w = 2$ ile pariteyi bulur. Çoğunluk ise bir sayaç, dolayısıyla yaklaşık $\log n$ bit ister gibi görünür.

::: definition def:ckts-branching (Dallanma programı) {lean="none: Mathlib has no branching programs"}
$n$ girdili, *genişliği* $w$ ve *uzunluğu* $\ell$ olan bir **dallanma programı** (branching program), $\ell$ tane $(v_t, g_t, h_t)$ *komutunun* bir listesi ile bir $F \subseteq \{1, \dots, w\}$ kümesidir. Burada $v_t$, $x_1, \dots, x_n$ girdilerinden biri ya da bir sabittir, $g_t$ ve $h_t$ ise $\{1, \dots, w\}$'den kendisine giden fonksiyonlardır. Program $1$ durumunda başlar. $t$ adımında $a$ durumunu, $v_t = 1$ ise $g_t(a)$'ya, $v_t = 0$ ise $h_t(a)$'ya değiştirir. Son adımdan sonra durum $F$ içindeyse $x$'i *kabul eder*.
:::

Parite için $w = 2$, her girdiye bir komut, $g_t$ için $1$ ile $2$'nin yer değiştirmesi, $h_t$ için birim fonksiyon ve $F = \{2\}$ alın.

## “Ve”yi hatırlayan bir çarpım

Şimdi bütün $g_t$ ve $h_t$'ler $\{1, 2, 3, 4, 5\}$'in permütasyonları olsun. Permütasyonların bir çarpımını soldan sağa yazarız: $pq$, önce $p$ sonra $q$ demektir. Bu, programın çalıştığı sıradır. Sabit $x$ için program, permütasyonların bir çarpımıdır. Birim permütasyon için $e$, $1 \to 2 \to 3 \to 4 \to 5 \to 1$ gönderen *5-devir* için $(1\,2\,3\,4\,5)$ yazarız.

::: definition def:ckts-computes (Bir devirle hesaplamak) {lean="none: Mathlib has no branching programs"}
$\sigma$ bir 5-devir olsun. Permütasyonlu bir komut listesinin çarpımı, $f(x) = 1$ olan her $x$ için $\sigma$ ve $f(x) = 0$ olan her $x$ için $e$ ise, liste *bir $f$ Boole fonksiyonunu $\sigma$ ile hesaplar*.
:::

$P$, $f$'yi $p$ ile ve $Q$, $g$'yi $q$ ile hesaplasın. $P'$ ve $Q'$ aynı fonksiyonları $p^{-1}$ ve $q^{-1}$ ile hesaplasın. O zaman $P \, Q \, P' \, Q'$ listesinin çarpımı şudur:
$$ p \, q \, p^{-1} q^{-1} \text{, eğer } f(x) = g(x) = 1 , \qquad \text{ve } e \text{, aksi hâlde} , $$ {#eq:ckts-and}
çünkü $p p^{-1} = q q^{-1} = e$'dir. Demek ki $p \, q \, p^{-1} q^{-1}$ *komütatörü* yine bir 5-devirse liste $f \wedge g$'yi hesaplar.

::: lemma lem:ckts-commutator (Her 5-devir, 5-devirlerin bir komütatörüdür) {lean="none: a finite check, done by the program"}
$\alpha = (1\,2\,3\,4\,5)$ ve $\beta = (1\,3\,5\,4\,2)$ olsun. O zaman $\alpha \beta \alpha^{-1} \beta^{-1} = (1\,3\,2\,5\,4)$ olur. Her $\sigma$ 5-devri için $p \, q \, p^{-1} q^{-1} = \sigma$ olan $p$ ve $q$ 5-devirleri vardır.
:::

::: proof
Noktaları $\alpha$, $\beta$, $\alpha^{-1}$ ve $\beta^{-1}$ boyunca izleriz:
$$ 1 \to 2 \to 1 \to 5 \to 3 , \qquad 3 \to 4 \to 2 \to 1 \to 2 , \qquad 2 \to 3 \to 5 \to 4 \to 5 , $$
$$ 5 \to 1 \to 3 \to 2 \to 4 , \qquad 4 \to 5 \to 4 \to 3 \to 1 . $$
Demek ki çarpım $\gamma = (1\,3\,2\,5\,4)$'tür. $\sigma = (s_1\,s_2\,s_3\,s_4\,s_5)$ olsun ve $\theta$; $1 \to s_1$, $3 \to s_2$, $2 \to s_3$, $5 \to s_4$, $4 \to s_5$ gönderen permütasyon olsun. O zaman $\theta^{-1} \gamma \theta = \sigma$ olur. $p = \theta^{-1} \alpha \theta$ ve $q = \theta^{-1} \beta \theta$ koyun. Bunlar yine 5-devirdir; her noktanın adı $\theta$ ile değiştirilmiştir. $p \, q \, p^{-1} q^{-1}$ içinde içteki bütün $\theta \theta^{-1}$ çarpanları birbirini götürür ve geriye $\theta^{-1} \gamma \theta = \sigma$ kalır.
:::

Bir 5-devir bir çift permütasyondur. Demek ki $p$, $q$ ve bütün çarpımlar, $60$ çift permütasyondan oluşan $A_5$ *alterne grubundadır*. $\theta$ permütasyonunun paritesi tek olabilir, ama $\theta$ programda ortaya çıkmaz.

## Barrington teoremi

::: theorem thm:ckts-barrington (Barrington) {lean="none: Mathlib has no branching programs"}
$C$, hiçbir kapısının tipi $\oplus$ ya da $\leftrightarrow$ olmayan, derinliği $D$ olan bir devre olsun. Her $\sigma$ 5-devri için, permütasyonları $A_5$ içinde olan ve $C$'yi $\sigma$ ile hesaplayan en çok $4^D$ komutluk bir liste vardır. Özel olarak $C$'nin genişliği $5$ ve uzunluğu en çok $4^D$ olan bir dallanma programı vardır.
:::

Buna **Barrington teoremi** (Barrington's theorem) denir [@barrington1989]. Genişlik devreye bağlı değildir.

::: proof
$D$ üzerinden tümevarımla iddiayı, derinliği en çok $D$ olan bir düğüm için, bütün $\sigma$ 5-devirleri için aynı anda ispatlarız.

*Derinlik $0$.* Düğüm bir girdi ya da bir sabittir; ona $v$ diyelim. Tek bir $(v, \sigma, e)$ komutu onu hesaplar.

*Değilleme.* Bir liste $f$'yi $\sigma^{-1}$ ile hesaplasın. Son $(v, g, h)$ komutunda $g$ yerine $g \sigma$, $h$ yerine $h \sigma$ koyun. $\sigma^{-1}$ çarpımı $e$ olur ve $e$ çarpımı $\sigma$ olur. Demek ki yeni liste $\neg f$'yi $\sigma$ ile hesaplar ve uzunluğu aynıdır.

*Derinliği $D \geq 1$ olan bir kapı.* Kapı iki düğümünün ikisine birden bağlı değilse bir sabittir ya da bir düğümün değeri veya değillemesidir. O zaman iddia önceki durumlardan çıkar. Aksi hâlde tipi, $a' \wedge b'$ ve $\neg (a' \wedge b')$ biçimindeki $8$ fonksiyondan biridir; burada $a'$, $a$ ya da $\neg a$ ve $b'$, $b$ ya da $\neg b$'dir. Her iki bite bağlı olan öbür iki fonksiyon $\oplus$ ve $\leftrightarrow$'dir ve onları dışarıda bıraktık. $p$ ve $q$'yu @lem:ckts-commutator lemmasından alın. Tümevarım varsayımı ve değilleme adımı gereğince $a'$ ve $b'$, $p$, $q$, $p^{-1}$ ve $q^{-1}$ ile, uzunluğu en çok $4^{D-1}$ olan listelerle hesaplanır. @eq:ckts-and gereğince dört liste birlikte $a' \wedge b'$'yi $\sigma$ ile, en çok $4 \cdot 4^{D-1} = 4^D$ komutla hesaplar. $\neg (a' \wedge b')$ için bunu $\sigma^{-1}$ için yapın ve değilleyin.

*Dallanma programı.* Sondaki durum $1$ değilse kabul eder. Bu doğrudur, çünkü $\sigma$, $1$ noktasını yerinden oynatır, $e$ ise oynatmaz.
:::

Bir $\oplus$ ya da $\leftrightarrow$ kapısı, başka üç kapıyla derinliği $2$ olan bir devredir; örneğin $a \oplus b = (a \wedge \neg b) \vee (\neg a \wedge b)$. Demek ki her tipten kapısı olan, derinliği $D$ olan bir devrenin, uzunluğu en çok $4^{2D} = 16^D$ olan bir programı vardır.

Koddaki `Program` fonksiyonu ispatı izler. Bir kapı, düğümlerinin numaraları ve tablosuyla verilir; `both` dört listeyi birleştirir.

```go file=examples/D14/circuits/barrington.go region=program
// Program returns instructions whose product is s if the wire w is 1, and One if w is 0. Here s
// is a 5-cycle. No gate may be Xor or Iff.
func (c *Circuit) Program(w int, s Perm) []Step {
    if w < 2+c.N { // a constant or an input
        return []Step{{w, s, One}}
    }
    g := c.Gates[w-2-c.N]
    for i := range 4 {
        a, b := i >= 2, i%2 == 1 // the place i of the table of the gate
        switch g.Op {
        case 1 << i: // 1 only at (a, b)
            return c.both(g, a, b, s)
        case 15 ^ 1<<i: // 0 only at (a, b)
            return negate(c.both(g, a, b, s.Inverse()), s)
        }
    }
    switch g.Op { // the function depends on at most one of its bits
    case 0, 15:
        return c.Program(int(g.Op&1), s)
    case 0b1100, 0b0011:
        return c.literal(g.A, g.Op == 0b1100, s)
    case 0b1010, 0b0101:
        return c.literal(g.B, g.Op == 0b1010, s)
    }
    panic("circuits: replace the gates Xor and Iff first")
}

// both gives s if the wires of g have the values a and b, and One if not.
func (c *Circuit) both(g Gate, a, b bool, s Perm) []Step {
    t := Conjugator(Gamma, s)
    p, q := Alpha.Conjugate(t), Beta.Conjugate(t) // the commutator of p and q is s
    return slices.Concat(c.literal(g.A, a, p), c.literal(g.B, b, q),
        c.literal(g.A, a, p.Inverse()), c.literal(g.B, b, q.Inverse()))
}
```

::: example ex:ckts-barrington (“Ve” için dört komut)
$\sigma = (1\,3\,2\,5\,4)$ ile $x \wedge y$ kapısı şu programı verir:
$$ (x, \alpha, e) , \quad (y, \beta, e) , \quad (x, \alpha^{-1}, e) , \quad (y, \beta^{-1}, e) . $$
@fig:ckts-barrington beş pulu izler. $x = y = 1$ için $1$ pulu $3$'te biter. $x = 1$ ve $y = 0$ için yalnızca $\alpha$ ve $\alpha^{-1}$ etki eder ve her pul geri gelir.

$\oplus$ ve $\leftrightarrow$ kapısı olmayan, derinliği $6$ olan bir devre en çok $4^6 = 4096$ komut verir. $\wedge$ ve $\vee$ kapılı, derinliği $6$ olan tam ağaç için kuruluş tam olarak bu sayıyı verir. Genişliği $2^{6}$ olan bir program daha çoğunu saklayabilirdi, ama burada $5$ durum yeter.
:::

::: figure fig:ckts-barrington {fig=d14-ckts-barrington width=0.95}
$x \wedge y$ için program. Solda $x = y = 1$'dir ve pullar $(1\,3\,2\,5\,4)$ devrinin sırasında biter. Sağda $x = 1$ ve $y = 0$'dır ve bütün pullar geri döner.
:::

::: corollary cor:ckts-width-five (Sabit genişlik ve küçük derinlik) {lean="none: Mathlib has no branching programs"}
Bir $A \subseteq \{0, 1\}^*$ kümesi için şunlar denktir.

1. $A$'ya, derinliği $O(\log n)$ olan bir devre ailesi karar verir.
2. $A$'ya, her $n$ için bir tane olmak üzere, genişliği $5$ ve uzunluğu polinom olan dallanma programları karar verir.
3. En az bir $w$ için $A$'ya, her $n$ için bir tane olmak üzere, genişliği $w$ ve uzunluğu polinom olan dallanma programları karar verir.
:::

::: proof
1'den 2'ye: derinlik $D \leq c \log n + c$ ise, $n \geq 1$ için uzunluk en çok $16^D \leq 16^c n^{4c}$ olur. 2'den 3'e ispatlanacak bir şey yoktur. 3'ten 1'e: $\{1, \dots, w\}$'den kendisine giden bir fonksiyonu $w^2$ bitle kodlayın. Bir komutun fonksiyonu bir bite bağlıdır. İki fonksiyonun bileşkesi sabit büyüklükte bir devredir ve dengeli bir ağaç, $\ell$ fonksiyonun bileşkesini $O(1 + \log \ell)$ derinliğinde alır.
:::

Demek ki $n$ bitin çoğunluğunun da genişliği $5$ ve uzunluğu polinom olan bir programı vardır. $O(\log n)$ derinliğin yettiğini görmek için birleri sayın. Sabit derinlikli bir blok, üç sayıyı toplamı aynı olan iki sayıya çevirir: $a \oplus b \oplus c$'nin basamakları ve eldeler. Böyle bloklardan oluşan $O(\log n)$ katmandan sonra $O(\log n)$ basamaklı iki sayı kalır. Bunlar $O(\log n)$ derinlikte toplanabilir ve toplam $\frac n2$ ile karşılaştırılabilir. Programın bir sayaca ihtiyacı yoktur. Bilgi, uzun bir çarpıma yayılmıştır.

::: check chk:ckts-barrington
1. Hangi liste $x \vee y$'yi $\sigma = (1\,3\,2\,5\,4)$ ile hesaplar? Uzunluğu nedir?
2. $\beta \alpha \beta^{-1} \alpha^{-1}$'i hesaplayın. $\gamma$ ile ilişkisi nedir?
3. İspat, iddianın bütün $\sigma$ 5-devirleri için aynı anda ispatlanmasını nerede kullanır?
:::
