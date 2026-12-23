---
title: Ön demetlerle hesaplama
source: content/F6-category-theory/04-yoneda/07-yon-compute.md
source_hash: "63e15884"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu bir kategoride bu bölümün sonuçları sonlu önermelerdir ve bir program onları test edebilir. `yoneda` paketi, sonlu bir $\mathcal{C}$ kategorisi üzerindeki bir $F$ ön demetini tablolar olarak saklar. $F(x)$ kümesi $\{0, \dots, n_x - 1\}$ kümesidir ve her $f \colon x \to y$ morfizması için $F(f)$ tablosu, $F(y)$ kümesinin her elemanının $F(x)$ içindeki görüntüsünü listeler. Kategoriler, Bölüm 1'deki `fincat` paketinden gelir.

## Ön demetler ve doğal dönüşümler

`Check` fonksiyonu, @def:yon-presheaf tanımındaki kuralları tablolar üzerinde test eder. Bileşke ters çevrilir: $F(g \circ f)$, $F(f) \circ F(g)$ ile eşit olmalıdır.

::: algorithm alg:yon-presheaves (Bir ön demeti kontrol edin)
1. her $f \colon x \to y$ morfizması için
2. | $F(f)$ tablosunda $F(y)$'nin her elemanı için bir eleman olduğunu ve değerlerin $F(x)$ içinde olduğunu kontrol edin
3. her $x$ nesnesi için $F(1_x)$ fonksiyonunun birim fonksiyon olduğunu kontrol edin
4. bileşkesi alınabilen her $f$, $g$ ikilisi için her $i$ değerinde $F(g \circ f)(i) = F(f)(F(g)(i))$ eşitliğini kontrol edin
:::

::: lean alg:yon-presheaves
:::

```go file=examples/F6/yoneda/yoneda.go region=presheaf
for f := range C.Src { // F(f) goes from F(y) to F(x) for f: x → y
    x, y := C.Src[f], C.Tgt[f]
    if len(F.Map[f]) != F.Size[y] {
        return fmt.Errorf("yoneda: F(%s) does not start at F(%d)", C.Name(f), y)
    }
    for _, v := range F.Map[f] {
        if v < 0 || v >= F.Size[x] {
            return fmt.Errorf("yoneda: F(%s) does not land in F(%d)", C.Name(f), x)
        }
    }
}
for x := 0; x < C.Objects; x++ { // F(1_x) is the identity of F(x)
    for i, v := range F.Map[C.Id[x]] {
        if v != i {
            return fmt.Errorf("yoneda: F sends the identity of %d to a map that is not the identity", x)
        }
    }
}
for g := range C.Src { // F(g ∘ f) = F(f) ∘ F(g), in the reversed order
    for f := range C.Src {
        gf := C.Comp[g][f]
        if gf == fincat.None {
            continue
        }
        for i := range F.Map[g] {
            if F.Map[gf][i] != F.Map[f][F.Map[g][i]] {
                return fmt.Errorf("yoneda: F(%s ∘ %s) is not F(%s) ∘ F(%s)", C.Name(g), C.Name(f), C.Name(f), C.Name(g))
            }
        }
    }
}
```

`Representable` fonksiyonu $\operatorname{Hom}(-, x)$ ön demetini kurar. $y$'deki elemanları $y \to x$ morfizmalarıdır ve $\operatorname{Hom}(f, x)$, $h$ morfizmasını $h \circ f$ morfizmasına gönderir. `Nats` fonksiyonu, $F$ ön demetinden $G$ ön demetine giden doğal dönüşümleri bir aramayla listeler: $F(x) \to G(x)$ biçimindeki her fonksiyon ailesini dener ve kareleri değişmeli olan aileleri tutar. Arama yavaştır ama Yoneda lemmasını kullanmaz, bu yüzden lemmayı test edebilir.

## Yoneda lemması

`Yoneda` fonksiyonu, bir $e \in F(x)$ elemanından @thm:yon-lemma teoremindeki $\alpha^e$ dönüşümünü kurar. `Evaluate` ise $\alpha_x(1_x)$ değerini geri okur.

::: algorithm alg:yon-nat (Bir elemanın dönüşümü)
1. her $y$ nesnesi için
2. | her $h \colon y \to x$ morfizması için
3. | | $h$ morfizmasını $F(h)(e)$ elemanına gönderin
:::

::: lean alg:yon-nat
:::

```go file=examples/F6/yoneda/yoneda.go region=yoneda
for y := 0; y < C.Objects; y++ {
    alpha[y] = []int{}
    for _, h := range C.Hom(y, x) {
        alpha[y] = append(alpha[y], F.Map[h][e]) // h ↦ F(h)(e)
    }
}
```

`TestYonedaRandom` testi, paralel çift üzerinde ön demet olarak $200$ rastgele çizge alır. $x = 0$ ve $x = 1$ için `Nats` ile $\operatorname{Hom}(-, x) \Rightarrow F$ biçimindeki bütün dönüşümleri listeler ve iki şeyi kontrol eder: bunlardan $|F(x)|$ tane vardır ve her biri, kendi $e = \alpha_x(1_x)$ değeri için $\alpha^e$ dönüşümüdür. Bu, lemmayı bilmeyen bir aramayla bulunan, lemmadaki birebir örten fonksiyondur. `TestCountsOnTwo` testi $\mathsf{2}$ üzerindeki bir ön demet için sayıyı, `TestGraph` testi ise iki köşeli ve $0 \to 1$, $1 \to 0$, $1 \to 1$ ayrıtlı çizge için sayıyı kontrol eder.

## Elemanlar kategorisi

`Elements` fonksiyonu, @def:yon-elements tanımındaki kategoriyi kurar. $\mathcal{C}$ kategorisinin her $f \colon y \to x$ morfizması ve her $i \in F(x)$ elemanı, bir $(y, F(f)(i)) \to (x, i)$ morfizması verir. Bu tür iki morfizmanın bileşkesi, $\mathcal{C}$ içindeki morfizmalarının bileşkesi gibi alınır.

::: algorithm alg:yon-elements (Elemanlar kategorisi)
1. $i \in F(x)$ olan $(x, i)$ ikililerini numaralandırın; bunlar nesnelerdir
2. her $(x, i)$ nesnesi ve $\mathcal{C}$ kategorisinin her $f \colon y \to x$ morfizması için
3. | $f$ üzerinde bir $(y, F(f)(i)) \to (x, i)$ morfizması ekleyin
4. $g$ ve $f$ üzerindeki morfizmaların bileşkesi, hedefi $g$ morfizmasının hedefi olan ve $g \circ f$ üzerindeki morfizmadır
:::

::: lean alg:yon-elements
:::

```go file=examples/F6/yoneda/yoneda.go region=elements
var objs [][2]int
at := map[[2]int]int{} // the object (x, i) of the category of elements
for x := 0; x < C.Objects; x++ {
    for i := 0; i < F.Size[x]; i++ {
        at[[2]int{x, i}] = len(objs)
        objs = append(objs, [2]int{x, i})
    }
}
E := &fincat.Cat{Objects: len(objs), Id: make([]int, len(objs))}
mor := map[[2]int]int{} // the morphism over f with the target t
var over []int          // the morphism of C under each morphism of E
for t, o := range objs {
    for f := range C.Src {
        if C.Tgt[f] == o[0] { // f: y → x gives (y, F(f)(i)) → (x, i)
            mor[[2]int{f, t}] = len(E.Src)
            E.Src = append(E.Src, at[[2]int{C.Src[f], F.Map[f][o[1]]}])
            E.Tgt = append(E.Tgt, t)
            E.Names = append(E.Names, C.Name(f))
            over = append(over, f)
        }
    }
    E.Id[t] = mor[[2]int{C.Id[o[0]], t}]
}
m := len(E.Src)
E.Comp = make([][]int, m)
for g := 0; g < m; g++ {
    E.Comp[g] = make([]int, m)
    for f := 0; f < m; f++ {
        E.Comp[g][f] = fincat.None
        if E.Tgt[f] == E.Src[g] {
            E.Comp[g][f] = mor[[2]int{C.Comp[over[g]][over[f]], E.Tgt[g]}]
        }
    }
}
```

Sonuç bir `fincat.Cat` yapısıdır, bu yüzden kuralları Bölüm 1'deki `Check` ile kontrol edilir. `Terminal` fonksiyonu bu kategorinin son nesnelerini listeler. `Universal` fonksiyonu ise $F$ ön demetinin evrensel elemanlarını, her nesnede $\alpha^e$ dönüşümü birebir örten olan $e$ elemanları olarak listeler. `TestElements` testi, @thm:yon-elements teoremini $200$ rastgele çizge ve iki temsil edilebilir çizge üzerinde kontrol eder: her biri için iki liste aynıdır. `TestActionGroupoid` testi @fig:yon-elements içindeki resmi kurar. $S_3$ grubunun üç nokta üzerindeki etkisi için her birinin tersi olan $18$ morfizma bulur ve hiç son nesne bulmaz. $S_3$ grubunun kendi üzerindeki etkisi için ise $36$ morfizma ve altı son nesne bulur.

::: check chk:yon-compute
1. `Elements`, paralel çift üzerinde $\operatorname{Hom}(-, 1)$ için kaç morfizma kurar?
2. Paralel çift üzerinde $|F(0)| = m$ ve $|F(1)| = n$ olan bir $F$ ön demeti için `Nats(F, F)` kaç fonksiyon ailesi dener?
:::
