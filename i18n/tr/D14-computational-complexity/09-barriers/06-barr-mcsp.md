---
title: En küçük devrenin büyüklüğü
source: content/D14-computational-complexity/09-barriers/06-barr-mcsp.md
source_hash: "858f3d7b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:barr-natural kısmındaki sayma özelliği, bir fonksiyonun çok kapı gerektirip gerektirmediğini sorar. Bu, kendi başına bir hesaplama problemidir.

::: definition def:barr-mcsp (En küçük devre büyüklüğü problemi) {lean="none: Mathlib has no Boolean circuits"}
$\langle T, s \rangle$ ikililerinden oluşan $\mathrm{MCSP}$ kümesine [[circuit-minimization-problem|**en küçük devre büyüklüğü problemi**]] (minimum circuit size problem) denir. Burada $T$, $n \geq 1$ olmak üzere $2^n$ uzunluğunda bir kelimedir ve $s \geq 0$ ikili yazılışla verilen bir sayıdır. Doğruluk tablosu $T$ olan fonksiyonun büyüklüğü en çok $s$ ise ikili $\mathrm{MCSP}$ içindedir.
:::

Girdinin uzunluğu en az $N = 2^n$'dir, çünkü tablo onun bir parçasıdır. Bir devre bir sertifikadır ve kısadır: @prop:ckts-upper gereğince her fonksiyonun büyüklüğü en çok $13 \cdot 2^n / n$'dir. Demek ki $\mathrm{MCSP} \in \mathrm{NP}$ olur: bir makine en çok $\min(s, 13 \cdot 2^n / n)$ kapılı bir devre tahmin eder ve onun $2^n$ kelimenin hepsindeki değerlerini tabloyla karşılaştırır. Tablonun yerine bir devre konsaydı soru, girdisi çok daha kısa olan başka bir soru olurdu.

::: example ex:barr-table (Uzunluğu 16 olan bir tablo)
$T = 0001\,0001\,0001\,1110$ olsun, dolayısıyla $n = 4$'tür. Tablo $x_1 x_2 \oplus x_3 x_4$'e aittir: dört bloku $(x_1, x_2)$'nin değerleridir ve yalnızca $x_1 x_2 = 1$ olan son blok değillenmiştir. Üç kapı yeterlidir. İki kapı yetmez, çünkü fonksiyon dört değişkenin hepsine bağlıdır (@exr:ckts-all-variables). Demek ki $\langle T, 3 \rangle \in \mathrm{MCSP}$ ve $\langle T, 2 \rangle \notin \mathrm{MCSP}$ olur.
:::

Bir program bütün devreleri deneyebilir. Aşağıdaki fonksiyon `f` tablosunu, kapıların `s` sayısını ve o ana kadar elde edilmiş bütün tabloların `known` listesini alır. Başlangıçta bu listede $0$ ve $1$ sabitleri ile değişkenler vardır. Yardımcı `gate(t, g, h, one)` fonksiyonu, tipi `t` olan kapıyı iki tabloya uygular; burada `one`, $1$ sabitinin tablosudur.

```go file=examples/D14/barriers/size.go region=fits
// Fits reports if at most s further gates compute f from the tables in known.
func Fits(f Table, s int, known []Table) bool {
    if slices.Contains(known, f) {
        return true
    }
    if s == 0 {
        return false
    }
    seen := slices.Clone(known)
    for i, g := range known {
        for _, h := range known[:i] {
            for t := range 16 {
                k := gate(t, g, h, known[1])
                if slices.Contains(seen, k) {
                    continue
                }
                seen = append(seen, k)
                if Fits(f, s-1, append(known, k)) {
                    return true
                }
            }
        }
    }
    return false
}
```

İki düğümü eşit olan kapılar denenmez, çünkü bir sabitle olan bir kapı aynı işi yapar. `Size` fonksiyonu, `Fits` evet cevabını verene kadar `s`'yi $0$'dan başlayarak artırır. $n = 3$ için program yine $5, 33, 114, 80, 24$ sayılarını verir. $\langle T, s \rangle$ ikilileri bu listeyi $s$'de keser (@fig:barr-mcsp). Bu arama uzun tablolar için çok yavaştır.

::: figure fig:barr-mcsp {fig=d14-barr-mcsp width=0.75}
Üç değişkenli $256$ fonksiyon, büyüklüklerine göre. $s = 2$ için $\mathrm{MCSP}$ probleminin cevabı, kesimin solundaki $152$ fonksiyon için evet, sağındaki $104$ fonksiyon için hayırdır.
:::

::: corollary cor:barr-mcsp (Kolay bir MCSP sözde rastgele fonksiyonları kırar) {lean="none: Mathlib has no Boolean circuits"}
$\mathrm{MCSP} \in \mathrm{P}$ ise hiçbir $\varepsilon > 0$ için $\mathrm{P/poly}$ içinde, büyüklüğü $2^{k^\varepsilon}$ olan devrelere karşı sözde rastgele bir aile yoktur.
:::

::: proof
$\mathcal{H}$ sayma özelliği büyük ve yararlıdır (@sec:barr-natural). $f$'nin $T$ tablosu için $f \in \mathcal{H}_n$ olması, ancak ve ancak $\langle T, \lfloor 2^n / (2n) \rfloor \rangle \notin \mathrm{MCSP}$ ise doğrudur. $\mathrm{MCSP} \in \mathrm{P}$ ise bir makine buna $2^{O(n)}$ zamanda karar verir. Demek ki $\mathcal{H}$ doğal ve yararlıdır ve @thm:barr-razborov-rudich iddiayı verir.
:::

V. Kabanets ve J.-Y. Cai problemi 2000'de bu açıdan inceledi [@kabanetscai2000]. $\mathrm{MCSP} \in \mathrm{P}$ olmasının başka sonuçlarını da verirler. Ayrıca $\mathrm{MCSP}$'nin NP-tam olduğunun bir ispatının devreler için güçlü alt sınırlar vereceğini savunurlar. Bu kitap $\mathrm{MCSP}$'nin ne NP-tam olduğunu ne de olmadığını ispatlar.

Kısmi bir biçim için bir teorem vardır. Bir *kısmi fonksiyonun* $0$, $1$ ve $*$ harfleriyle bir tablosu vardır. Girdi böyle bir tablo ve bir $s$ sayısıdır. Soru, en çok $s$ kapılı bir devrenin $0$ ya da $1$ olan bütün yerlerde doğru olup olmadığıdır. *Rastgele indirgeme*, her girdide en çok $\frac13$ olasılıkla yanılabilen olasılıksal bir makineyle yapılan bir indirgemedir.

::: theorem thm:barr-hirahara (Hirahara) {lean="none: stated only; Mathlib has no Boolean circuits"}
Kısmi fonksiyonlar için en küçük devre büyüklüğü problemi, polinom zamanda rastgele indirgemeler altında NP-zordur.
:::

Bunu S. Hirahara 2022'de ispatladı [@hirahara2022]. Makale, programları öğrenme üzerine olan ana sonucunun ispatlanabilir biçimde görelileşmediğini söyler.

::: check chk:barr-mcsp
1. $\langle 0110, 0 \rangle \in \mathrm{MCSP}$ midir? Peki $\langle 0110, 1 \rangle$?
2. Uzunluğu $8$ olan her $T$ tablosu için $\langle T, s \rangle \in \mathrm{MCSP}$ olması hangi $s$ değerleri için doğrudur?
3. @cor:barr-mcsp ispatı neden $\lfloor 2^n/(2n) \rfloor$ yerine $s = n^2$ gibi bir sınır kullanmaz? İşe yarar mıydı?
:::
