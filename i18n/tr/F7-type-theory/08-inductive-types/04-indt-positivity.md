---
title: "Kesin pozitiflik"
source: content/F7-type-theory/08-inductive-types/04-indt-positivity.md
source_hash: "b9f0c299"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@def:indt-recursor tarifi her bildirim için bir özyineleyici verir, ama bazı bildirimlerde özyineleyici normalleşmeyi bozar ve `Prop` içinde `False` önermesini ispatlar. Hatanın kaynağı, bildirilen tipten bir fonksiyon alan bir kurucudur.

::: definition def:indt-positive (Kesin pozitiflik)
$T$ bildirilen tip olsun. $T$, $A$ içinde geçmiyorsa ya da $k \ge 0$ ve $\vec{p}$ parametreler olmak üzere $A = (y_1 : B_1) \to \cdots \to (y_k : B_k) \to T\,\vec{p}\,\vec{\imath}$ ise ve $T$ hiçbir $B_j$ içinde ve hiçbir $\vec{\imath}$ indisinde geçmiyorsa, $A$ tipine $T$ bakımından **kesin pozitif** (strictly positive) denir. Her kurucunun her argüman tipi $T$ bakımından kesin pozitifse ve her kurucu, içinde $T$ bulunmayan indislere uygulanmış $T\,\vec{p}$ döndürüyorsa, bildirim kesin pozitiftir.
:::

::: lean def:indt-positive
:::

Oku bir işaret değişimi olarak okuyun: solundaki yer negatif, sağındaki yer pozitiftir, bu yüzden $(T \to \mathrm{Bool}) \to \mathrm{Bool}$ içindeki $T$ yeniden pozitiftir. Kesin pozitiflik daha fazlasını ister: $T$ bir argümanın yalnızca son sonucu olarak yer alabilir, hiçbir zaman bir okun solunda olamaz ve `List T` örneğindeki gibi başka bir tipin argümanı içinde de olamaz. Lean, bu tür iç içe tipleri Bölüm 9'da anlatılan bir çeviriyle kabul eder.

## Negatif kurucusu olan bir tip

`inductive D | lam : (f : D → D) → D` bildirimini alın. Burada `D`, `D → D` içinde bir okun solundadır. Tarif yine de `(f : D → D) → ((a : D) → motive (f a)) → motive (D.lam f)` durumunu ve $D.\mathrm{rec}\,F\,(\mathrm{lam}\,f) \to F\,f\,(\lambda a.\,D.\mathrm{rec}\,F\,(f\,a))$ ι-kuralını verir. `D → D` tipinde bir fonksiyon `D` tipinde bir eleman verir ve özyineleyici fonksiyonu geri verir. Bu yüzden `D`, Bölüm 1'deki tipsiz λ-hesabını taşıyabilir ve Ω terimi geri gelir.

::: theorem thm:indt-negative (Negatif kurucular)
1. Basit tipli hesaba $D$ tipini, $\mathrm{lam} : (D \to D) \to D$ kurucusunu ve $\lambda \_.\,D \to D$ motifiyle @def:indt-recursor içindeki $D.\mathrm{rec}$ özyineleyicisini ekleyin. O zaman normal biçimi olmayan, $D$ tipinde kapalı bir terim vardır.
2. Lean'in mantığına, `mk : (Bad → False) → Bad` kurucusu olan bir `Bad` önermesini ve her `C` önermesi için `Bad.rec' : ((Bad → False) → C) → Bad → C` durum analizini ekleyin. O zaman `False` önermesinin bir ispatı vardır.
:::

::: proof
1. $F = \lambda f.\,\lambda h.\,f$ olsun. Bu terimin tipi $(D \to D) \to (D \to D \to D) \to D \to D$'dir ve $\lambda \_.\,D \to D$ motifi için $\mathrm{lam}$ durumudur. Şunları tanımlayın:
$$ \omega = \lambda x.\,D.\mathrm{rec}\,F\,x\,x : D \to D, \qquad \delta = \mathrm{lam}\,\omega : D, \qquad \Omega = \omega\,\delta : D. $$
$H = \lambda y.\,D.\mathrm{rec}\,F\,(\omega\,y)$ ile terim şöyle indirgenir:
$$ \omega\,\delta \to_\beta D.\mathrm{rec}\,F\,\delta\,\delta \to_\iota F\,\omega\,H\,\delta \to_\beta (\lambda h.\,\omega)\,H\,\delta \to_\beta \omega\,\delta. $$
$H$ içindeki redeksler $\omega\,y$ biçimindedir ve onu daraltmak $H' = \lambda y.\,D.\mathrm{rec}\,F\,(D.\mathrm{rec}\,F\,y\,y)$ terimini verir. $y$ bir değişken olduğu için $H'$ içinde redeks yoktur. $\omega$, $F$ ve $\delta$ terimlerinde redeks yoktur. Dolayısıyla, $H$'nin yerlerinde $H$ ya da $H'$ bulunabilen döngünün dört teriminden oluşan küme, herhangi bir yerde yapılan tek bir indirgeme adımı altında kapalıdır. Kümedeki her terimin başında bir redeks vardır, bu yüzden hiçbiri normal değildir. $\Omega$'nın bütün indirgenmişleri kümenin içindedir, bu yüzden $\Omega$'nın normal biçimi yoktur.
2. `notBad : Bad → False` terimi `fun b => Bad.rec' (fun f => f b) b` olsun, `C := False` ile: durum `f : Bad → False` alır ve onu `b`'ye uygular. O zaman `notBad (Bad.mk notBad) : False`.
:::

::: lean thm:indt-negative
:::

Her iki madde de yalnızca durum analizini kullanır, çünkü $F$ tümevarım hipotezini bırakır. Bu yüzden hata kurucudadır, özyineleyicinin gücünde değildir. @fig:indt-negative döngüyü çiziyor: $\delta$, $\omega$ fonksiyonunu tutar ve $\omega$, $\delta$'ya uygulanınca $\delta$'yı yeniden açar.

::: figure fig:indt-negative {fig=f7-indt-negative width=1.0}
$\mathrm{lam} : (D \to D) \to D$ negatif kurucusundan kurulan terim. Bir ι-adımı ve üç β-adımı $D.\mathrm{rec}\,F\,\delta\,\delta$ terimini kendisine geri getirir, bu yüzden terim hiçbir zaman normal biçime ulaşmaz.
:::

Lean her iki bildirimi de reddeder: `(kernel) arg #1 of 'D.lam' has a non positive occurrence of the datatypes being declared` hatasını verir, `Bad.mk` için de aynısını verir. Madde 2 yalnızca bildirimin yerine aksiyomlar konursa geçer:

```lean
axiom Bad : Prop
axiom Bad.mk : (Bad → False) → Bad
axiom Bad.rec' {C : Prop} : ((Bad → False) → C) → Bad → C
theorem notBad : Bad → False := fun b => Bad.rec' (fun f => f b) b
theorem oops : False := notBad (Bad.mk notBad)
#print axioms oops
```

Son satır `[Bad, Bad.mk, Bad.rec']` listesini verir. Bir bildirimin sessizce ekleyeceği üç aksiyom bunlardır.

## Pozitif ama kesin pozitif olmayan tip

`mk : ((P → Bool) → Bool) → P` kurucusu olan `P` tipinde `P` pozitif bir yerdedir ve Lean onu aynı iletiyle reddeder. F sisteminde, pozitif ama kesin pozitif olmayan tümevarımsal tipler terimleri güçlü normalleşen tutar [@mendler1991]. İmpredikatif bir `Prop` ile böyle bir tip tutarlılığı bozar: Coquand ve Paulin, $((A \to \mathrm{Prop}) \to \mathrm{Prop}) \to A$ tipinde bir kurucunun yapılar hesabında `False` önermesinin ispatını verdiğini gösterdi [@coquand1990]. Nedeni, $A \to \mathrm{Prop}$ tipinden $A$ tipine giden $X \mapsto \mathrm{mk}\,(\lambda p.\,p = X)$ dönüşümünün birebir olması ve Cantor'un yönteminin uygulanabilmesidir. Lean, Coq ve Agda'nın üçü de kesin pozitiflik ister.

## Denetim

Denetim @def:indt-positive tanımını izler. Her argüman tipini bağlayıcılarına ve sonucuna ayırır, bir bağlayıcıda $T$ görürse reddeder ve sonucun parametrelere uygulanmış $T$ olmasını ister. Bu son kısmı `self` yardımcısı denetler:

```go file=examples/F7/indt/positive.go region=indt-positivity
// Positive checks that d is strictly positive. The error names the first
// bad occurrence.
func Positive(d *Decl) error {
    for _, c := range d.Ctors {
        args, res := d.Args(c)
        if err := d.self(res); err != nil {
            return fmt.Errorf("%s.%s returns %s: %v", d.Name, c.Name, res, err)
        }
        for i, a := range args {
            if err := d.strict(a.Ty); err != nil {
                return fmt.Errorf("%s.%s, argument %d of type %s: %v", d.Name, c.Name, i+1, a.Ty, err)
            }
        }
    }
    return nil
}

// strict accepts a type in which T does not occur, and a type
// (y1 : B1) → ... → (yk : Bk) → T ... in which T occurs in no Bj.
func (d *Decl) strict(a *Ty) error {
    if !Occurs(d.Name, a) {
        return nil
    }
    bs, res := Spine(a)
    for _, b := range bs {
        if Occurs(d.Name, b.Ty) {
            return fmt.Errorf("%s occurs to the left of an arrow, in %s", d.Name, b.Ty)
        }
    }
    return d.self(res)
}
```

Denetim reddettiği dört bildirimde şunu yazdırır:

```text
D.lam, argument 1 of type D → D: D occurs to the left of an arrow, in D
Bad.mk, argument 1 of type Bad → False: Bad occurs to the left of an arrow, in Bad
P.mk, argument 1 of type (P → Bool) → Bool: P occurs to the left of an arrow, in P → Bool
Rose.node, argument 1 of type List Rose: Rose occurs inside an argument of List, in List Rose
```

Programın diğer on iki bildirimini ise kabul eder. Lean `Rose` bildirimini kabul eder, çünkü çekirdeği `List` içine bakar, diğer üçünü reddeder.
