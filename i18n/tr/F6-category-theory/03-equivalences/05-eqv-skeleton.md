---
title: İskeletler
source: content/F6-category-theory/03-equivalences/05-eqv-skeleton.md
source_hash: "c667066d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımdaki örnekler, bir kategorinin yerine, izomorf nesnelerin her sınıfından tek bir nesne içeren daha küçük bir kategori koydu. Bu, her kategori için işe yarar.

## İskeletsel kategoriler ve iskeletler

::: definition def:eqv-skeleton (İskeletsel kategori, iskelet)
Herhangi iki izomorf nesnesi eşit olan bir kategoriye **iskeletsel kategori** (skeletal category) denir. Bir $\mathcal{C}$ kategorisinin **iskelet**i (skeleton), $\mathcal{C}$'nin iskeletsel olan ve $\mathcal{C}$'nin her nesnesine izomorf bir nesne içeren bir tam alt kategorisi $\mathcal{S}$'dir.
:::

::: lean def:eqv-skeleton
:::

Yani bir iskelet, $\mathcal{C}$'nin izomorf nesnelerinin her sınıfından tek bir nesne içerir ve $\mathcal{C}$'nin bu nesneler arasındaki bütün morfizmalarını içerir.

::: example ex:eqv-skeletons (İskeletler)
1. *Kümeler.* $\mathsf{FinSet}$'in, $n \ge 0$ için $\{0, 1, \dots, n - 1\}$ kümeleri üzerindeki tam alt kategorisi bir iskelettir. İki sonlu küme, ancak ve ancak aynı sayıda elemana sahip olduklarında izomorftur.
2. *Uzaylar.* $\mathsf{FinVect}_K$'nin $K^n$ uzayları üzerindeki tam alt kategorisi, boyut sayesinde bir iskelettir. @thm:eqv-mat-vect içindeki $M$ funktörü, $\mathrm{Mat}_K$'nin nesnelerinden bu alt kategorinin nesnelerine birebir örten bir fonksiyondur ve tam sadıktır. Bu yüzden bu iskelet, @prop:eqv-iso-bijective gereğince $\mathrm{Mat}_K$'ye izomorftur.
3. *Sıralamalar.* Bir kısmi sıralama, @prop:cat-poset-iso gereğince iskeletseldir. Bir $P$ ön sıralaması için, sınıfların bir temsilciler kümesi, $P$'nin sıralamasıyla birlikte bir iskelettir ve @ex:eqv-preorder içindeki $P/{\sim}$ kısmi sıralı kümesine izomorftur.
4. *Grupoitler.* $\mathcal{B}_n$'nin tek $[n]$ kümesi üzerindeki tam alt kategorisi, $\mathcal{B}_n$'nin bir iskeletidir. Bu, $\mathsf{B}S_n$ kategorisidir.
:::

## Her kategori bir iskelete denktir

::: theorem thm:eqv-skeleton (İskelet teoremi)
Her $\mathcal{C}$ kategorisinin bir iskeleti vardır ve bir $\mathcal{S}$ iskeletinin $\mathcal{C}$ içindeki içerme funktörü bir kategorilerin denkliğidir. $\mathcal{C}$'nin herhangi iki iskeleti izomorftur.
:::

::: proof
Nesnelerin izomorfluğu, @prop:cat-iso-compose gereğince bir denklik bağıntısıdır. Her sınıftan bir nesne seçin. Büyük bir $\mathcal{C}$ için bu, bir sınıf üzerinde yapılan bir seçimdir (@sec:eqv-equivalence). $\mathcal{S}$, seçilen nesneler üzerindeki tam alt kategori olsun. Seçilen iki farklı nesne farklı sınıflarda yer alır, bu yüzden $\mathcal{S}$ iskeletseldir. $\mathcal{C}$'nin her nesnesi de kendi sınıfının seçilen nesnesine izomorftur. Böylece $\mathcal{S}$ bir iskelettir.

$\mathcal{S}$ herhangi bir iskelet olsun. $\mathcal{S}$ bir tam alt kategori olduğundan, $I$ içerme funktörü tam sadıktır ve $\mathcal{C}$'nin her nesnesi $\mathcal{S}$'nin bir nesnesine izomorftur. @thm:eqv-criterion gereğince $I$ bir denkliktir.

$\mathcal{S}'$, içerme funktörü $I'$ olan ikinci bir iskelet olsun. @prop:eqv-inverse ve @prop:eqv-compose gereğince, $I$ ile $I'$'nün bir ters denkliğinin bileşkesi olan bir $F \colon \mathcal{S} \to \mathcal{S}'$ denkliği vardır. @thm:eqv-criterion gereğince $F$ tam sadıktır ve $\mathcal{S}'$'nün her nesnesi bir $F(X)$'e izomorftur. $\mathcal{S}'$ iskeletsel olduğundan bu nesne $F(X)$'e eşittir. Yani $F$ nesneler üzerinde örtendir. $F(X) = F(X')$ ise @lem:eqv-reflect gereğince $X \cong X'$ olur. $\mathcal{S}$ iskeletsel olduğundan $X = X'$ bulunur. Yani $F$ nesneler üzerinde birebir örtendir ve @prop:eqv-iso-bijective gereğince bir izomorfizmadır.
:::

::: lean thm:eqv-skeleton
:::

Aynı sav genel bir olguyu ispatlar: iki iskeletsel kategori arasındaki bir denklik bir izomorfizmadır. O zaman @exr:eqv-skeletons-iso, iki kategorinin ancak ve ancak iskeletleri izomorf olduğunda denk olduğunu gösterir. Yani denklik farkıyla bir kategori bir iskeletiyle belirlenir ve bir iskelet de izomorfizma farkıyla belirlenir. @fig:eqv-skeleton sonlu kümelerin bir iskeletini gösteriyor.

::: figure fig:eqv-skeleton {fig=f6-eqv-skeleton width=0.85}
Sonlu kümelerin en çok üç elemanlı kümeler için çizilmiş bir iskeleti. Solda: eleman sayılarına göre gruplanmış bazı sonlu kümeler. Sağda: her $n$ için bir $\{0, \dots, n - 1\}$ kümesi içeren ve $m$'den $n$'ye giden dönüşümlerin sayısı olan $n^m$ ile etiketlenmiş iskelet. Program, $n \le 4$ için $\{0, \dots, n - 1\}$ kümeleri arasındaki bütün dönüşümleri kurar, $m$'den $n$'ye $n^m$ tane ve toplam $499$ tane olduğunu kontrol eder ve bu kümelerden hiçbir ikisinin izomorf olmadığını kontrol eder.
:::

Bir iskelet kategoriden küçüktür ve çoğu zaman çok daha küçüktür. $\mathsf{FinSet}$'in nesneleri bir öz sınıf oluşturur, iskeletinin ise her doğal sayı için tek bir nesnesi vardır. İskelet sayma işini de mümkün kılar. $\mathsf{FinSet}$'in iskeletinde $m$'den $n$'ye $n^m$ morfizma vardır. Boş dönüşüm için $0^0 = 1$ alınır.

İskeletin bir bedeli vardır. Her sınıfta bir seçim gerekir ve bu seçim doğal değildir. Küçük bir kategori için bu, seçim aksiyomudur. Mathlib'de `Skeleton` nesneleri, izomorf nesnelerin sınıflarıdır ve `Quotient.out` morfizmalar için her sınıftan bir üye seçer. Bir ön sıralama için `ThinSkeleton`, sınıfların kısmi sıralı kümesidir ve seçim gerektirmez.

## Bir iskeleti hesaplamak

Sonlu bir kategori için @thm:eqv-skeleton bir algoritmadır. `Classes` fonksiyonu, tersi olan bir morfizma arayarak nesneleri izomorf nesne sınıflarına ayırır. Sonra `Skeleton`, her sınıfın ilk nesnesini ve tutulan nesneler arasındaki bütün morfizmaları tutar ve bunları yeniden numaralandırır.

::: algorithm alg:eqv-skeleton (Sonlu bir kategorinin iskeleti)
1. nesneleri izomorf nesne sınıflarına ayırın ve her sınıfın ilk nesnesini tutun
2. $\mathcal{C}$'nin her $f$ morfizması için
3. | kaynağı ve hedefi tutulmuşsa $f$'yi tutun ve ona yeni bir numara verin
4. tutulan nesnelerin birim morfizmalarını tutulan morfizmalar olarak alın
5. iki tutulan morfizmanın bileşkesi olarak, $\mathcal{C}$ içindeki bileşkelerinin yeni numarasını alın
:::

::: lean alg:eqv-skeleton
:::

```go file=examples/F6/equiv/equiv.go region=skeleton
var reps []int // the chosen object of each class
for _, cl := range Classes(c) {
    reps = append(reps, cl[0])
}
where := map[int]int{} // object of c -> object of the skeleton
for i, x := range reps {
    where[x] = i
}
s := &fincat.Cat{Objects: len(reps), Id: make([]int, len(reps))}
var keep []int         // morphism of the skeleton -> morphism of c
index := map[int]int{} // morphism of c -> morphism of the skeleton
for f := 0; f < c.Morphisms(); f++ {
    x, okx := where[c.Src[f]]
    y, oky := where[c.Tgt[f]]
    if okx && oky { // full: every morphism between chosen objects
        index[f] = len(keep)
        keep = append(keep, f)
        s.Src = append(s.Src, x)
        s.Tgt = append(s.Tgt, y)
        s.Names = append(s.Names, c.Name(f))
    }
}
for i, x := range reps {
    s.Id[i] = index[c.Id[x]]
}
s.Comp = make([][]int, len(keep))
for g := range keep {
    s.Comp[g] = make([]int, len(keep))
    for f := range keep {
        s.Comp[g][f] = fincat.None
        if s.Tgt[f] == s.Src[g] {
            s.Comp[g][f] = index[c.Comp[keep[g]][keep[f]]]
        }
    }
}
```

İki tutulan morfizmanın bileşkesinin kaynağı ve hedefi tutulmuştur, bu yüzden bileşke de tutulur ve alt kategori bileşke altında kapalıdır. `TestGroupoidWithTwoClasses` testi, $x$ ve $y$ ikisi de $3$'ten küçük ya da ikisi de en az $3$ olduğunda $x \le y$ olan, altı nesneli ön sıralamayı alır. Bu ön sıralamanın iki sınıfı vardır. İskeletin iki nesnesi ve iki morfizması, yani birim morfizmaları vardır. `IsEquivalence` de içerme funktörünün bir denklik olduğunu doğrular. `TestDivisorsOfTwelveAreSkeletal` testi, $12$'nin bölenlerinin kısmi sıralı kümesinin kendi iskeleti olduğunu kontrol eder.

::: check chk:eqv-skeleton
1. Mertebesi en çok $4$ olan sonlu grupların ve bütün homomorfizmaların kategorisinin bir iskeletini tanımlayın. İskeletin kaç nesnesi vardır?
2. Bir $M$ monoidinin $\mathsf{B}M$ kategorisi iskeletsel midir?
3. $\mathcal{C}$, iki nesnesi $a$, $b$ olan ve herhangi iki nesne arasında tek bir morfizması bulunan kategori olsun. $\mathcal{C}$'nin bir iskeleti nedir?
:::
