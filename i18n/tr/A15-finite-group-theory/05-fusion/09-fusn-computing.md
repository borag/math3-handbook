---
title: "Füzyonu hesaplama"
source: content/A15-finite-group-theory/05-fusion/09-fusn-computing.md
source_hash: "d44751c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M_{11}$'in Sylow 2-alt grubunun mertebesi 16'dır ve $M_{11}$'in 7920 elemanı vardır. Alperin teoremi gereğince bir programın füzyonu betimlemesi için yalnızca birkaç normalleyen gerekir. Önce füzyonu doğrudan tanımdan, $G$ üzerinde bir aramayla hesaplayacağız. Sonra arama bize hangi normalleyenlerin önemli olduğunu söyleyecek.

## Algoritma

::: algorithm alg:fusn-classes (Bir Sylow alt grubunda füzyon) {lean="none: checked by the Go tests"}
Girdi: bir $G$ permütasyon grubunun üreteçleri ve bir $p$ asalı. Çıktı: bir $P$ Sylow $p$-alt grubu, elemanlarının füzyon sınıfları, odak alt grubu ve esas alt gruplar.

1. *Listeler.* $G$'nin elemanlarını listeleyin. Bir $P$ Sylow $p$-alt grubu bulun ve onu listeleyin. Her $g \in G$ ve $x \in P$ için $gxg^{-1}$'in $P$ listesindeki yerini, $P$'nin içinde değilse bir işaret saklayın.
2. *Sınıflar.* Hiçbir sınıfta olmayan ilk $x \in P$'yi alın. Sınıfı, $P$'nin içinde olan bütün $gxg^{-1}$'lerden oluşur.
3. $P$'nin her elemanı bir sınıfta olana kadar 2. adımı yineleyin.
4. *Odak alt grubu.* Her sınıftan bir $x$ elemanı seçin. $y$, $x$'in sınıfında olmak üzere $x^{-1}y$ elemanları $\operatorname{Foc}_G(P)$'yi üretir.
5. *Esas alt gruplar.* $P$'nin bütün $Q$ alt gruplarını listeleyin. Her $Q$ için $N = N_G(Q)$, $S = N_P(Q)$ ve $C_P(Q)$'yu hesaplayın. $Q = S$ ise, $C_P(Q) \not\le Q$ ise ya da $|S|$, $|N|$'deki tam $p$ kuvveti değilse $Q$'yu eleyin. Değilse $K$, $C_G(Q)$'nun ve $|S \cap hSh^{-1}| > |Q|$ olan bütün $h \in N$'lerin ürettiği alt grup olsun. O zaman $Q$, ancak ve ancak $K \ne N$ ise esastır.
:::

4\. adım her sınıftan bir eleman kullanır, çünkü $y^{-1}z = (x^{-1}y)^{-1}(x^{-1}z)$'dir. 5. adım için $C = QC_G(Q)$ olsun. @thm:fusn-essential teoreminin ispatı iki olgu gösterir. $C_P(Q) \le Q$ ise $S \cap C = Q$'dur, dolayısıyla $|S \cap hSh^{-1}| > |Q|$, $\bar S$ ile $\bar h\bar S\bar h^{-1}$'in 1'den fazlasında kesişmesini gerektirir. Tersine, bu iki grup 1'den fazlasında kesişiyorsa $Ch$'nin en az bir elemanı eşitsizliği sağlar. Demek ki $K/C$, $N/C$ için @lem:fusn-embedded lemmasındaki gruptur ve test doğrudur.

Go'da füzyon sınıfları iki döngü gerektirir. Burada $P$'nin elemanlarından oluşan bir küme, bitleri yerleri gösteren bir sayıdır ve `f.Act[g][x]`, 1. adımın tablosudur.

```go file=examples/A15/fusion/fusion.go region=classes
var out []Set
var done Set
for x := range f.P {
    if done.Has(x) {
        continue
    }
    var c Set // the elements g x g^-1 that lie in P
    for _, a := range f.Act {
        if a[x] >= 0 {
            c |= 1 << a[x]
        }
    }
    out = append(out, c)
    done |= c
}
return out
```

Esas alt grupların araması 5. adımı satır satır izler. `generate` fonksiyonu, bir permütasyon listesinin ürettiği grubun mertebesini döndürür.

```go file=examples/A15/fusion/fusion.go region=essential
s, c := f.InP(q)        // N_P(Q) and C_P(Q)
norm := f.Normalizer(q) // N_G(Q)
if !c.In(q) || s == q || s.Len() != part(len(norm), f.Prime) {
    return false
}
var gens []perm.Perm
for _, h := range norm {
    meet := 0 // the order of S and h^-1 S h together
    for _, x := range s.List() {
        if y := f.Act[h][x]; y >= 0 && s.Has(y) {
            meet++
        }
    }
    if meet > q.Len() || f.Centralizes(h, q) {
        gens = append(gens, f.G[h])
    }
}
return generate(gens) < len(norm)
```

1\. adımın tablosunun $|G|\,|P|$ elemanı vardır. Bu, on bin dolayında elemanı olan gruplar için sorun değildir. Büyük bir grup için $G$ listelenmez. Programlar merkezleyenleri ve normalleyenleri sabitleyen zincirleriyle hesaplar, $P$'nin her sınıfından bir eleman seçer ve ikililerin $G$ içinde eşlenik olup olmadığını test eder.

## Sonuçlar

Program Kısım 5.1'deki tabloyu verir. İşte $p = 2$ için birkaç grup daha. Son sütun esas alt grupları, $P$ içindeki her eşlenik sınıfı için bir tane olmak üzere listeler.

| Grup | $\lvert P \rvert$ | İnvolüsyon sınıfları | $\operatorname{Foc}_G(P)$'nin mertebesi | Esas alt gruplar |
| --- | --- | --- | --- | --- |
| $\mathrm{GL}_3(2)$ | 8 | 5 | 8 | $V_4$, $V_4$ |
| $A_7$ | 8 | 5 | 8 | $V_4$, $V_4$ |
| $\mathrm{SL}_2(3)$ | 8 | 1 | 8 | yok |
| $S_6$ | 16 | 3, 3, 5 | 8 | mertebesi 8 olan iki alt grup |
| $M_{11}$ | 16 | 5 | 16 | $V_4$, $Q_8$ |

::: example ex:fusn-m11 ($M_{11}$ grubu)
$M_{11}$'in Sylow 2-alt grubu $SD_{16}$'dır. Beş involüsyonu ve mertebesi 4 olan altı elemanı vardır ve merkezî involüsyon $SD_{16}$ içinde tek başına bir sınıftır. $M_{11}$ içinde bütün involüsyonlar kaynaşıktır, mertebesi 4 olan bütün elemanlar da öyledir. Mertebesi 8 olan dört eleman iki sınıfta kalır. $Q_8$ esas alt grubunun normalleyeninin mertebesi 48'dir. Bu normalleyen, $Q_8$'in mertebesi 4 olan üç devirli alt grubunu permüte eder. $V_4$ esas alt gruplarının normalleyenlerinin mertebesi 24'tür ve bunlar merkezî involüsyonu ötekilerle kaynaştırır. Odak alt grubu $P$'dir, dolayısıyla $M_{11}$'in indeksi 2 olan hiçbir normal alt grubu yoktur. Kısım 4.9'un tablosu aynısını transferle gösterdi.
:::

$\mathrm{SL}_2(3)$'te hiçbir esas alt grup yoktur ve bütün füzyon $N_G(P) = G$'den gelir. Program bu bölümün teoremlerini de test eder. Her biri bir asalla birlikte küçük bir grup olan yüzden fazla durum için $\operatorname{Foc}_G(P)$'yi, $G'$'nin komütatörlerden hesaplandığı $P \cap G'$ ile karşılaştırır. $P$'nin ve esas alt grupların normalleyenlerinden gelen dönüşümlerin bütün dönüşümleri ürettiğini kontrol eder. @thm:fusn-frobenius teoreminin beş koşulunu da karşılaştırır. $p = 3$ için, @thm:fusn-thompson teoreminin koşullarını sağlayan ve normal 3-tümleyeni olmayan hiçbir grup bulmaz; $p = 2$ için ise $S_4$'ü bulur.

::: check chk:fusn-computing
1. Tabloda $S_6$'nın odak alt grubunun mertebesi 8'dir. Bu alt grup $S_6$'nın hangi normal alt grubuna aittir?
2. $Q = S$ ise 5. adım $Q$'yu neden eleyebilir?
3. Tablo, $A_7$'nin normal 2-tümleyeni olmadığını nasıl gösterir?
:::
