---
title: "Normalleşme ve kanoniklik"
source: content/F7-type-theory/13-strength/02-tstr-canonicity.md
source_hash: "5087dc13"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Normalleşme, tümevarımsal bir tipin kapalı teriminin ne olduğunu da söyler: argümanlara uygulanmış bir kurucu. `Nat` için bu, bir sayı terimidir. Bu kısım bunu Bölüm 9'daki hesap için ispatlıyor ve Lean'in aksiyomlarının bunu nasıl bozduğunu gösteriyor.

## Kanoniklik

İçinde $k$ tane $\mathrm{Nat.succ}$ bulunan $\mathrm{Nat.succ}\,(\cdots(\mathrm{Nat.succ}\,\mathrm{Nat.zero}))$ sayı terimine $\underline{k}$ deyin.

::: definition def:tstr-canonicity (Kanoniklik)
Her kapalı $t : \mathrm{Nat}$ terimi bir $\underline{k}$ sayı terimine tanımsal olarak eşitse, bir tip teorisinin `Nat` için **kanoniklik** (canonicity) özelliği vardır. Daha genel olarak, $T$ tipinde her kapalı terim, $T$'nin argümanlara uygulanmış bir kurucusuna tanımsal olarak eşitse, teorinin $T$ tümevarımsal tipi için kanoniklik özelliği vardır.
:::

::: lean def:tstr-canonicity
:::

Kanoniklik varsa $f : \mathrm{Nat} \to \mathrm{Nat}$ fonksiyonu bir programdır: indirgeme, $f\,\underline{k}$ teriminin sayı terimini bulur.

::: theorem thm:tstr-canonicity (Bölüm 9'daki hesabın kanonikliği) {lean="none: the proof needs the strong normalization of the calculus, which is not yet in Lean"}
@thm:cic-sn teoremindeki hesapta, ortamda hiçbir aksiyom yokken, her kapalı $t : \mathrm{Nat}$ terimi tek bir sayı terimine tanımsal olarak eşittir.
:::

::: proof
@thm:cic-sn gereğince $t$, kapalı olan bir $t'$ normal biçimine indirgenir. @thm:cic-subject-reduction gereğince $t' : \mathrm{Nat}$ olur. Şekil lemmasını gösterelim: tipi tümevarımsal bir $T$ tipi olan kapalı bir normal $u$ terimi, $T$'nin bir $c$ kurucusunun argümanlara uygulanmış hâlidir. İspat, $u$'nun boyutu üzerinde tümevarımla yapılır.

$u = h\,a_1 \cdots a_k$ yazın; burada $h$ bir uygulama değildir. $u$ kapalı olduğu için baş $h$ bir değişken değildir. Bir sıra ya da Π-tipi de değildir, çünkü bunların tipleri sıralardır. Tümevarımsal bir tip de değildir, çünkü o zaman $u$'nun tipi bir sıra ya da Π-tipi olur ve bu, @thm:cic-confluence teoreminin 1. maddesi gereğince $T$ ile çevrilemez. λ da değildir: $k > 0$ ise $u$ bir β-redeksidir, $k = 0$ ise $u$'nun tipi bir Π-tipidir ve bu, @thm:cic-confluence teoreminin 1. maddesi gereğince $T$ ile çevrilemez. Bir tanım da değildir, çünkü bir δ-adımı uygulanırdı. Bir aksiyom da değildir, çünkü hiç aksiyom yoktur. $h$ bir $T'.\mathrm{rec}$ özyineleyicisi ise, bütün argümanları verilene kadar tipi bir Π-tipidir. Bu yüzden ana öncül $a_j$ mevcuttur. O, tümevarımsal bir tipte kapalı bir normal terimdir ve $u$'dan küçüktür. Tümevarım gereğince o, argümanlara uygulanmış bir kurucudur. Bu durumda $u$'ya bir ι-adımı uygulanır ve bu, normalliğe aykırıdır. Demek ki $h$ bir kurucudur.

$T = \mathrm{Nat}$ için ya $t' = \mathrm{Nat.zero}$ ya da $t' = \mathrm{Nat.succ}\,a$ olur; burada $a$, `Nat` tipinde kapalı bir normal terimdir. Boyut üzerinde tümevarımla $t'$ bir sayı terimidir. İki farklı sayı terimi farklı normal biçimlerdir, bu yüzden @thm:cic-confluence gereğince tanımsal olarak eşit değildirler.
:::

Aynı ispat, Bölüm 3'te basit tipli hesap için bulunan kapalı ispat özelliklerini de verir (@prop:cuho-disjunction). $A \vee B$ için kapalı bir ispat, $\mathrm{Or.inl}\,a$ ya da $\mathrm{Or.inr}\,b$ biçimine normalleşir, bu yüzden $A$ ya da $B$ için kapalı bir ispat vardır. Bu, disjonksiyon özelliğidir. $\exists n : \mathrm{Nat},\ P\,n$ için kapalı bir ispat, $p : P\,m$ olmak üzere $\mathrm{Exists.intro}\,m\,p$ biçimine normalleşir ve kanoniklik gereğince $m$ bir $\underline{k}$ sayı terimidir. Bu, varlık özelliğidir: bir varlık önermesinin kapalı ispatı, bir hesaplamanın bulduğu bir tanık içerir.

## Lean'in aksiyomları

Lean çekirdeğine üç aksiyom ekler: `propext`, `Quot.sound` ve `Classical.choice` (@sec:lkern-axioms). Bir aksiyom, hiçbir indirgeme kuralı olmayan bir sabittir. Bu yüzden yukarıdaki ispat bir adımda bozulur: baş $h$ bir aksiyom olabilir. Başında aksiyom bulunan bir terim normaldir ve şekil lemması onun için geçerli değildir.

::: proposition prop:tstr-choice-breaks-canonicity (Lean'in aksiyomları kanonikliği bozar) {lean="none: the statement is about the definitional equality that Lean checks, which a statement in Lean cannot express"}
Lean'de, aksiyomlarıyla birlikte, `Nat` tipindeki şu kapalı terimler bir sayı terimine tanımsal olarak eşit değildir:

1. `Classical.choice ⟨0⟩`, burada `⟨0⟩ : Nonempty Nat`;
2. `@Eq.rec Prop (True ∧ True) (fun _ _ => Nat) 5 True h`, burada `h : (True ∧ True) = True`, `propext` ile kurulmuş bir ispattır.
:::

::: proof
Madde 1 için, terimin başı `Classical.choice` aksiyomudur ve bütün argümanlarına uygulanmıştır. Hiçbir indirgeme kuralının başında bu sabit yoktur, bu yüzden terimin her indirgenmiş hâli, argümanların indirgenmiş hâllerine uygulanmış `Classical.choice` terimidir. Bir sayı teriminin her indirgenmiş hâli o sayı teriminin kendisidir. Aksiyomlar kural eklemez, bu yüzden @thm:cic-confluence teoreminin 1. maddesi hâlâ geçerlidir ve terimin bir sayı terimiyle ortak indirgenmiş hâli yoktur. İspat ilgisizliği ve yapılar için η uygulanmaz, çünkü `Nat` ne bir önermedir ne de bir yapıdır. Bu yüzden terim bir sayı terimine tanımsal olarak eşit değildir.

Madde 2 için, `Eq.rec` üzerindeki bir ι-adımı, ana öncül `h`'nin `Eq.refl` terimine indirgenmesini ister. `h`'nin başı bir aksiyom olan `propext`'tir, bu yüzden indirgenmez. Lean, ana öncülün tipinin indisleri eşit olduğunda, yani `True ∧ True ≡ True` olduğunda da bir ι-adımı kabul eder. Bu iki terim, farklı başları `And` ve `True` olan normal terimlerdir, bu yüzden tanımsal olarak eşit değildirler. Böylece terim takılı kalır ve madde 1'deki gibi bir sayı terimi değildir.
:::

Lean 4.36.0'da, iki terime `c0` ve `e` adı verilince, `#reduce` komutu `Classical.choice c0._proof_1` ve `tt ▸ 5` çıktısını verir; burada `tt`, `propext` ile kurulan ispattır. `e = 5` için hem `rfl` hem `decide` başarısız olur. Önerme yine de doğrudur ve `simp [e]` onu ispatlar: sabit bir aileye yapılan tip dönüştürmesi değeri korur. Aksiyomlar kanonikliği bozar ama tutarlılığı bozmaz: @sec:tstr-set-model, üç aksiyomun da geçerli olduğu bir model verir. @fig:tstr-canonicity, hesaplanan bir terimi ve duran bir terimi gösteriyor.

::: figure fig:tstr-canonicity {fig=f7-tstr-canonicity width=1.0}
`choice` aksiyomlu Bölüm 9 çekirdeğinde `Nat` tipinde iki kapalı terim. Üstte, `double 2` zayıf baş normal biçiminin beş turunda $4$ sayı terimine indirgenir. Altta, $p$ ispatı `Nonempty.intro Nat 0` olmak üzere `Nat.add (choice Nat p) 1` bir `Nat.succ` verir. Bu `Nat.succ` teriminin argümanı, argümanlarına uygulanmış `choice` aksiyomudur ve hiçbir kural onu indirgemez.
:::

## Kapalı terimleri çalıştırmak

Sonraki algoritma, `Nat` tipindeki kapalı bir terimin sayı terimini okur ya da bir aksiyomun onu durdurduğu yeri bulur.

::: algorithm alg:tstr-canonical (Kapalı bir terimin sayı terimi)
Girdi: bir ortam ve kapalı bir $t : \mathrm{Nat}$ terimi. Çıktı: $t \equiv \underline{k}$ olan bir $\underline{k}$ sayı terimi ya da bulunan $\mathrm{Nat.succ}$ sayısı ve indirgenmeyen terim.

1. $k := 0$ olsun.
2. @alg:cic-whnf ile $t$'yi zayıf baş normal biçime getirin.
3. Sonuç $\mathrm{Nat.zero}$ ise $\underline{k}$ çıktısını verin.
4. Sonuç $\mathrm{Nat.succ}\,a$ ise $k := k + 1$ ve $t := a$ olsun, 2. adıma gidin.
5. Aksi hâlde $k$ ve sonucu çıktı olarak verin. Başı bir özyineleyiciyse, onu engelleyen sabit, ana öncülünün başıdır.
:::

::: lean alg:tstr-canonical
:::

```go file=examples/F7/tstr/canonical.go region=tstr-canonical
// Canonical evaluates a closed term of type Nat in the kernel k: it puts
// the term in weak head normal form, counts a Nat.succ and goes on with its
// argument, and ends at Nat.zero or at a head that is neither.
func Canonical(k *cic.Kernel, t cic.Term) Result {
    var r Result
    for round := 1; ; round++ {
        var steps []string
        w := k.Whnf(t, &steps)
        name, as := head(w)
        if len(steps) == 0 {
            steps = []string{"no step"}
        }
        shape := cic.Show(w)
        switch {
        case name == "Nat.zero" && len(as) == 0:
            r.Trace = append(r.Trace, fmt.Sprintf("%d  %s  ⇒  Nat.zero", round, strings.Join(steps, ", ")))
            r.Done = true
            return r
        case name == "Nat.succ" && len(as) == 1:
            r.Trace = append(r.Trace, fmt.Sprintf("%d  %s  ⇒  Nat.succ ·", round, strings.Join(steps, ", ")))
            r.N++
            t = as[0]
        default:
            r.Trace = append(r.Trace, fmt.Sprintf("%d  %s  ⇒  %s", round, strings.Join(steps, ", "), shape))
            r.Stuck, r.Blocked = w, blocker(k, w)
            return r
        }
    }
}
```

@thm:tstr-canonicity gereğince, aksiyomsuz bir ortamda döngü 3. adımda biter. Her tur bir $\mathrm{Nat.succ}$ kaldırır ve @thm:cic-sn her turun adımlarını sınırlar. `double` içeren Bölüm 9 ortamı, `Prop` içinde tümevarımsal bir `Nonempty` ve `choice : Π(α : Type). Nonempty α → α` aksiyomuyla genişletilince iki çalıştırma verir. `tstr -canon 'double 2'` komutu şunu yazdırır:

```text
1  δ double, β, δ Nat.add, β, β, ι Nat.rec, β, β  ⇒  Nat.succ ·
2  ι Nat.rec, β, β  ⇒  Nat.succ ·
3  ι Nat.rec  ⇒  Nat.succ ·
4  no step  ⇒  Nat.succ ·
5  no step  ⇒  Nat.zero
numeral 4
```

`Nat.add (choice Nat (Nonempty.intro Nat 0)) 1` için ise şunu yazdırır:

```text
1  δ Nat.add, β, β, ι Nat.rec, β, β  ⇒  Nat.succ ·
2  ι Nat.rec  ⇒  choice Nat (Nonempty.intro Nat 0)
stuck after 1 succ: choice blocks the reduction
```

`Nonempty` özyineleyicisi yalnızca `Prop` içine eleme yapar, bu yüzden aksiyomsuz hiçbir terim, `Nonempty.intro Nat 0` ispatından sayıyı çıkaramaz.

::: check chk:tstr-canonicity
1. @thm:tstr-canonicity ispatında, ortamda aksiyom olmadığı nerede kullanılıyor?
2. `(λ(x : Nat). 3) (choice Nat (Nonempty.intro Nat 0))` terimi `choice` aksiyomunu içerir. Bir sayı terimine tanımsal olarak eşit midir?
:::
