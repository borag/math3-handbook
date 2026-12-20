---
title: Stratejiler
source: content/F7-type-theory/01-untyped-lambda/07-ulc-strategies.md
source_hash: "804cd3d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir terimde birçok redeks olabilir. Bir strateji, sonraki adımın redeksini seçer. @thm:ulc-church-rosser gereğince, normal biçime ulaşan iki strateji aynı normal biçime ulaşır. Ama bir strateji ona ulaşırken başka bir strateji sonsuza kadar çalışabilir. Bu kısımda iki ana stratejiyi karşılaştırıyoruz ve bunlardan birinin, normal biçim varsa onu her zaman bulduğunu söyleyen teoremi veriyoruz.

## Normal sıra ve uygulamalı sıra

Bir terimin redeksleri, ilk sembollerinin yerine göre soldan sağa sıralanır, tıpkı `Redexes` içinde olduğu gibi. Başka hiçbir redeks bir redeksi içermiyorsa o redeks en dıştadır. Başka hiçbir redeksi içermiyorsa en içtedir.

::: algorithm alg:ulc-reduce (Normal sıra ve uygulamalı sıra)
Girdi: bir $M$ terimi, bir strateji ve adım sayısı için bir $n$ sınırı. Çıktı: indirgemenin terimleri ve sonuncusunun normal biçimde olup olmadığı.

1. $M$'nin redeksi yoksa durun: $M$ normal biçimdedir.
2. Normal sırada en soldaki redeksi seçin. Bu redeks en dıştadır, çünkü başka bir redeksi içeren redeks onun solunda başlar. Uygulamalı sırada en soldaki en iç redeksi seçin.
3. Seçilen redeksi indirgeyin ve $n$ adım tamamlanmadıysa yeni terimle 1. adıma gidin.
:::

```go file=examples/F7/ulc/reduce.go region=reduce
// Reduce runs the strategy on m for at most limit steps. It gives the terms
// of the reduction, m first, and says whether the last one is in normal form.
func Reduce(s Strategy, m *Term, limit int) ([]*Term, bool) {
    trace := []*Term{m}
    for len(trace) <= limit {
        p, ok := Choose(s, m)
        if !ok {
            return trace, true
        }
        m = Contract(m, p)
        trace = append(trace, m)
    }
    return trace, Normal(m)
}

```

`ExampleReduce`, iki stratejiyi @fig:ulc-opening içindeki terim üzerinde çalıştırır. Normal sıra önce kökteki redeksi indirger ve argümanı kopyalar, bu yüzden üç adım gerekir. Uygulamalı sıra önce argümanı indirger, bu yüzden iki adım gerekir:

```text
0  (λx.xx)((λy.y)z)
1  (λy.y)z((λy.y)z)
2  z((λy.y)z)
3  zz
normal: true
0  (λx.xx)((λy.y)z)
1  (λx.xx)z
2  zz
normal: true
```

Ama normal sıranın durduğu yerde uygulamalı sıra sonsuza kadar da çalışabilir. $(\lambda x.y)\,\Omega$ teriminde en soldaki redeks terimin tamamıdır, en soldaki en iç redeks ise $\Omega$'dır. Bu yüzden `ExampleReduce_strategies`, en çok üç adımla şunu verir:

```text
0  (λx.y)((λx.xx)(λx.xx))
1  y
normal: true
0  (λx.y)((λx.xx)(λx.xx))
1  (λx.y)((λx.xx)(λx.xx))
2  (λx.y)((λx.xx)(λx.xx))
3  (λx.y)((λx.xx)(λx.xx))
normal: false
```

@fig:ulc-strategies iki örneği de indirgeme çizgelerinde gösteriyor.

::: figure fig:ulc-strategies {fig=f7-ulc-strategies width=1.0}
İki indirgeme çizgesinde iki strateji. Solda $(\lambda x.x x)((\lambda y.y)z)$ çizgesi: normal sıra $z z$'ye üç adımda gider (düz çizgi), uygulamalı sıra ise iki adımda gider (kesikli çizgi). Sağda $(\lambda x.y)\,\Omega$: normal sıra $y$'ye bir adımda ulaşır, uygulamalı sıra ise sonsuza kadar $(\lambda x.y)\,\Omega$ üzerindeki döngüde kalır.
:::

Uygulamalı sıra $(\lambda x.y)\,\Omega$ üzerinde başarısız olur, çünkü fonksiyonun sonra sileceği bir argümanı indirger. Normal sıra bunu hiç yapmaz: bir redeksi yalnızca solundaki hiçbir redeks onu silemiyorsa ve kopyalayamıyorsa indirger. Sonraki teoremin fikri budur.

::: theorem thm:ulc-normalization (Normalleşme)
$M$'nin bir $N$ normal biçimi varsa, $M$'nin normal sıradaki indirgemesi sonludur ve $N$'de biter.
:::

Bu teoremi burada ispatlamıyoruz. Olağan ispat, Curry'nin standartlaştırma teoreminden geçer [@curry1958]: $M \twoheadrightarrow_\beta N$ ise $M$'den $N$'ye soldan sağa çalışan bir indirgeme vardır. Bu indirgemede her adımdan sonra, hiçbir sonraki adım, o adımın redeksinin solunda bulunan bir redeksin kopyasını indirgemez. Takahashi, paralel indirgemeyle her iki teoremin de kısa bir ispatını verir [@takahashi1995]. Barendregt ise klasik ispatları verir [@barendregt1984, Bölüm 11 ve 13]. @prop:ulc-unique-normal-form gereğince, indirgemenin sonu $M$'nin $N$ normal biçimidir. Teorem buna, normal sıranın ona ulaştığını ekler.

## Yirmi terim

`ExampleReduce_twenty`, iki stratejiyi yirmi terim üzerinde en çok $50$ adımla çalıştırır. Tablo, normal sıranın (NO) ve uygulamalı sıranın (AO) adım sayısını ve normal biçimi verir. $50$ adım içinde normal biçim yoksa çizgi konur. Burada $B = \lambda x.\lambda y.\lambda z.x(y z)$ ve $Y = \lambda f.(\lambda x.f(x x))(\lambda x.f(x x))$ ve $I$, $K$, $S$ terimleri @sec:ulc-beta-eta içindeki gibidir.

| | Terim | NO | AO | Normal biçim |
|---|---|---|---|---|
| 1 | $(\lambda x.x x)((\lambda y.y)z)$ | 3 | 2 | $z z$ |
| 2 | $(\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$ | 4 | 3 | $w w$ |
| 3 | $(\lambda x.y)\,\Omega$ | 1 | - | $y$ |
| 4 | $\Omega$ | - | - | - |
| 5 | $S K K$ | 4 | 4 | $\lambda z.z$ |
| 6 | $K I \Omega$ | 2 | - | $\lambda x.x$ |
| 7 | $(\lambda x.\lambda y.x)a b$ | 2 | 2 | $a$ |
| 8 | $\lambda x.(\lambda y.y)x$ | 1 | 1 | $\lambda x.x$ |
| 9 | $(\lambda f.\lambda x.f(f x))(\lambda f.\lambda x.f(f x))$ | 6 | 5 | $\lambda x.\lambda x'.x(x(x(x x')))$ |
| 10 | $(\lambda x.x x x)(\lambda x.x x x)$ | - | - | - |
| 11 | $\lambda z.(\lambda x.\lambda y.x)z$ | 1 | 1 | $\lambda z.\lambda y.z$ |
| 12 | $(\lambda x.\lambda y.x y)y$ | 1 | 1 | $\lambda y'.y y'$ |
| 13 | $(\lambda x.x x)(\lambda y.(\lambda z.z)y)$ | 4 | 3 | $\lambda y.y$ |
| 14 | $S I I a$ | 5 | 5 | $a a$ |
| 15 | $B f g x$ | 3 | 3 | $f(g x)$ |
| 16 | $Y f$ | - | - | - |
| 17 | $(\lambda x.\lambda y.y x)a(\lambda z.z)$ | 3 | 3 | $a$ |
| 18 | $(\lambda x.\lambda y.y)\,\Omega$ | 1 | - | $\lambda y.y$ |
| 19 | $(\lambda n.\lambda f.\lambda x.f(n f x))(\lambda f.\lambda x.f x)$ | 3 | 3 | $\lambda f.\lambda x.f(f x)$ |
| 20 | $(\lambda x.x x)(\lambda x.\lambda y.y)$ | 2 | 2 | $\lambda y.y$ |

Tabloda üç örüntü görülür. İki strateji de durduğunda aynı normal biçimi verir, nitekim @prop:ulc-unique-normal-form bunu söyler. Uygulamalı sıra durduğunda normal sıra da durur, nitekim @thm:ulc-normalization bunu söyler. Normal sıra daha çok adım isteyebilir (1, 2, 9 ve 13. satırlar), çünkü henüz indirgenmemiş argümanları kopyalar. 3, 6 ve 18. satırlarda ise uygulamalı sıra, fonksiyonun sildiği bir argüman üzerinde sonsuza kadar çalışır. 12. satır bir yeniden adlandırmayı gösterir: argümandaki serbest $y$, $\lambda y$ altına girer, bu yüzden yerine koyma bağlı değişkeni $y'$ olarak yeniden adlandırır. @exr:ulc-twenty bu sayımların bazılarını elle bulmanızı ister.

## Programlama dillerinde stratejiler

Bir programlama dili bir strateji belirler ve bir $\lambda$'nın altını indirgemez: fonksiyon bir değerdir ve gövdesi ancak fonksiyon çağrıldığında çalışır. Değerle çağırma, argümanı çağrıdan önce bir değere indirger, tıpkı uygulamalı sıra gibi. Çoğu dil böyle çalışır, Lean'in derlediği kod da öyle. İsimle çağırma, argümanı indirgenmemiş olarak geçirir, tıpkı normal sıra gibi. Haskell ihtiyaçla çağırmayı kullanır. Bu, bir argümanın kopyalarının tek bir indirgemeyi paylaştığı isimle çağırmadır, böylece argüman en çok bir kez indirgenir.

Lean'in çekirdeği ve taktikleri de terimleri indirger. Bir terim, bir λ-soyutlaması ise ya da bir $x$ değişkeni ve $n \ge 0$ ile $x M_1 \dots M_n$ biçimindeyse zayıf baş normal biçimdedir (weak head normal form). Lean'in `whnf` fonksiyonu böyle bir terimde durur ve bir λ'nın ya da argümanların içini indirgemez. `#reduce` komutu tam normal biçime kadar indirger.

```lean
import Lean
#reduce fun (f : Nat → Nat) (x : Nat) => (fun (g : Nat → Nat) => g (g x)) f

open Lean Elab Term Meta in
#eval show TermElabM Unit from do
  let e ← elabTerm (← `(fun (f : Nat → Nat) => (fun (g : Nat → Nat) (x : Nat) => g (g x)) f)) none
  let e ← instantiateMVars e
  logInfo m!"whnf: {← whnf e}"
  logInfo m!"reduce: {← reduce e}"
  let a ← elabTerm (← `((fun (g : Nat → Nat) (x : Nat) => g (g x)) (fun n => n + 1))) none
  let a ← instantiateMVars a
  logInfo m!"whnf: {← whnf a}"
```

```text
fun f x => f (f x)
whnf: fun f => (fun g x => g (g x)) f
reduce: fun f x => f (f x)
whnf: fun x => (fun n => n + 1) ((fun n => n + 1) x)
```

İlk `whnf` hiçbir şeyi değiştirmez, çünkü terim zaten bir λ-soyutlamasıdır. İkincisi baştaki redeksi indirger, bir λ-soyutlaması elde eder ve durur. İçeride iki redeks kalır.

::: check chk:ulc-strategies
1. $K I \Omega$ terimini normal sırada indirgeyin ve uygulamalı sıranın ne yaptığını söyleyin.
2. $(\lambda x.x((\lambda y.y)x))((\lambda z.z)w)$ üzerinde normal sıranın dört adımını yazın.
3. $\lambda x.(\lambda y.y)x$ zayıf baş normal biçimde midir? $(\lambda y.y)(\lambda x.x)$ terimi zayıf baş normal biçimde midir?
:::
