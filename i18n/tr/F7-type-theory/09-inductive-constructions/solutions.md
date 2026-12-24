---
title: Çözümler
source: content/F7-type-theory/09-inductive-constructions/solutions.md
source_hash: "97f72ec5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cic-rules
1. $\mathrm{Prop}$'un tipi $\mathrm{Sort}\,1$'dir ve $A : \mathrm{Prop}$ için sıra $\mathrm{Sort}\,0$'dır. Bu yüzden $\Pi A{:}\mathrm{Prop}.\,A$ ifadesinin sırası $\mathrm{Sort}\,(\mathrm{imax}(1, 0)) = \mathrm{Prop}$'tur. $\mathrm{Type}$'ın tipi $\mathrm{Sort}\,2$'dir ve $A : \mathrm{Type}$ için sıra $\mathrm{Sort}\,1$'dir. Bu yüzden $\Pi A{:}\mathrm{Type}.\,A$ ifadesinin sırası $\mathrm{Sort}\,(\mathrm{imax}(2, 1)) = \mathrm{Type}\,1$'dir.
2. Bir δ-adımı $\mathrm{add}$'i açar, iki β-adımı $\mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,2\,(\lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih})\,0$ ifadesini verir ve bir ι-adımı $2$'yi verir.
:::

::: answer chk:cic-inductives
1. Evet. $W\,\alpha : \mathrm{Type}\,1 = \mathrm{Sort}\,2$, yani $\ell = 2$. $\alpha \to \mathrm{Type}$ argüman tipinin sırası $\mathrm{Sort}\,(\mathrm{imax}(1, 2)) = \mathrm{Sort}\,2$'dir ve $2 \le 2$ olduğundan 5. koşul sağlanır. $W$ argümanda geçmediği için diğer koşullar da sağlanır.
2. `RoseList.nil : RoseList` ve `RoseList.cons : Rose → RoseList → RoseList`. Bunlar, parametresi `Rose` yapılmış ve `List Rose` yerine `RoseList` konmuş `List` kurucularıdır.
:::

::: answer chk:cic-kernel
1. `δ double, β, δ Nat.add, β, β, ι Nat.rec, β, β, ι Nat.rec, β, β, ι Nat.rec`. Bir δ-adımı ve bir β-adımı `Nat.add 2 2` ifadesini verir. `4` bir kurucu olduğu için çekirdek `Nat.add`'i açar ve üç tur β, β ve ι, özyineleyiciyi $2 = \mathrm{Nat.succ}\,(\mathrm{Nat.succ}\,0)$ üzerinden yürütür. Son ι-adımı, argümanların iç karşılaştırmasında olur.
2. Çevrilebilir argümanlar, hiç açmadan iki tarafı çevrilebilir yapar ve bu test çoğu zaman hesaplamadan çok daha kısadır. Test başarısız olursa çekirdek yine de açar, bu yüzden hiçbir cevap kaybolmaz.
:::

## Çözümler

::: solution exr:cic-which-rule
1. const kuralı $\mathrm{Nat.succ} : \mathrm{Nat} \to \mathrm{Nat}$ ve $\mathrm{Nat.zero} : \mathrm{Nat}$ verir. Kökteki app kuralı $\mathrm{Nat.succ}\,\mathrm{Nat.zero} : \mathrm{Nat}$ verir.
2. var kuralı, $x : \mathrm{Nat}$ bağlamında $x : \mathrm{Nat}$ verir. λ'nın ikinci öncülü için, `Nat` üzerinde iki kez const'a uygulanan Π kuralı, $\mathrm{imax}(1, 1) = 1$ düzeyiyle $\mathrm{Nat} \to \mathrm{Nat} : \mathrm{Type}$ verir. Kökteki λ kuralı $\lambda x{:}\mathrm{Nat}.\,x : \mathrm{Nat} \to \mathrm{Nat}$ verir.
3. sort kuralı $\mathrm{Prop} : \mathrm{Sort}\,1$ verir ve var kuralı, $A : \mathrm{Prop}$ bağlamında $A : \mathrm{Prop}$ verir. Kökteki Π kuralı $\mathrm{imax}(1, 0) = 0$ düzeyini verir, yani tip $\mathrm{Prop}$'tur.
:::

::: solution exr:cic-delta-step
δ-adımı $\mathrm{double} \to_\delta \lambda (n : \mathrm{Nat}).\,\mathrm{Nat.add}\,n\,n$ biçimindedir. Sonra $\mathrm{double}\,1$, δ ve β ile $\mathrm{Nat.add}\,1\,1$'e gider. δ ve iki β-adımıyla, $M = \lambda \_.\,\mathrm{Nat}$ ve $S = \lambda (k\,\mathit{ih} : \mathrm{Nat}).\,\mathrm{Nat.succ}\,\mathit{ih}$ olmak üzere $\mathrm{Nat.rec}\,M\,1\,S\,1$'e gider. Bir ι-adımıyla $S\,0\,(\mathrm{Nat.rec}\,M\,1\,S\,0)$'a ve iki β-adımıyla
$$ \mathrm{Nat.succ}\,(\mathrm{Nat.rec}\,M\,1\,S\,0), $$
ifadesine gider. Başı bir kurucu olduğu için bu, zayıf baş normal biçimdir. İçeride bir ι-adımı daha atılırsa $\mathrm{Nat.succ}\,1 = 2$ elde edilir. `cic -conv 'double 1' -with 2` komutu `true` yazar ve `δ double, β, δ Nat.add, β, β, ι Nat.rec, β, β, ι Nat.rec` adımlarını gösterir: test $\mathrm{Nat.succ}\,(\ldots)$ ile $\mathrm{Nat.succ}\,1$'i argümanlarına göre karşılaştırır ve son adım argümanı indirger.
:::

::: solution exr:cic-is-nested
1. İç içedir, çünkü `List Tm` ifadesinde `Tm`, `List`'in parametresidir. Kabul edilebilir: çeviri `List Tm`'yi `nil` ve `cons : Tm → L → L` kurucularına sahip bir tiple değiştirir ve iki tip de kesin pozitiftir.
2. İç içe değildir. Sade bir bildirimdir ve `T`, `Nat → T` içinde kesin pozitiftir.
3. İç içe değildir, çünkü `List Nat` içinde `T` yoktur. Sade bir bildirimdir.
4. `Option T` ile iç içedir. Kabul edilebilir, çünkü `Option` parametresini yalnızca `some`'ın argümanında kullanır.
5. @def:cic-nested gereğince iç içedir, çünkü argüman tipi `List T` içerir. Kabul edilebilir değildir: çeviriden sonra `mk`'nin argümanı `L → Nat` olur ve burada `L` bir okun solunda geçer, bu yüzden karşılıklı bildirim 4. koşulu sağlamaz.
:::

::: solution exr:cic-universe-check
1. Evet. $\mathrm{Box} : \mathrm{Type}\,1 = \mathrm{Sort}\,2$ ve `Type` argüman tipinin sırası $\mathrm{Sort}\,2$'dir.
2. Evet. $P$, 5. koşulun uygulanmadığı `Prop` içindedir. O zaman `P.rec` yalnızca `Prop` içine giden bir motife sahiptir.
3. Hayır. $S : \mathrm{Type} = \mathrm{Sort}\,1$ ve $\alpha$'nın `Type` argüman tipinin sırası $\mathrm{Sort}\,2$'dir. $\alpha$ tipindeki ikinci argümanın sırası $\mathrm{Sort}\,1$'dir ve sorun o değildir.
4. Evet. Parametre denetlenmez ve $\alpha$ argüman tipinin sırası $\mathrm{Type}\,1 = \mathrm{Sort}\,2 \le 2$'dir.
:::

::: solution exr:cic-even-odd
Lean 4.36.0'da:

```lean
inductive EO : Bool → Nat → Prop
  | zero : EO true 0
  | esucc : (n : Nat) → EO false n → EO true (n + 1)
  | osucc : (n : Nat) → EO true n → EO false (n + 1)

def Ev (n : Nat) : Prop := EO true n
def Od (n : Nat) : Prop := EO false n
example : Ev 2 := EO.esucc 1 (EO.osucc 0 EO.zero)
```

`#check @EO.rec` şunu yazar:

```text
@EO.rec : ∀ {motive : (a : Bool) → (a_1 : Nat) → EO a a_1 → Prop},
  motive true 0 EO.zero →
    (∀ (n : Nat) (a : EO false n), motive false n a → motive true (n + 1) ⋯) →
      (∀ (n : Nat) (a : EO true n), motive true n a → motive false (n + 1) ⋯) →
        ∀ {a : Bool} {a_1 : Nat} (t : EO a a_1), motive a a_1 t
```

Tek motif, önce Boolean indisini alır. `true` için değeri `Even.rec`'in `motive_1`'i, `false` için değeri `motive_2`'dir. @prop:cic-mutual ispatında olduğu gibi, `EO` ailesinin özyineleyicisinin motifi, bu iki motiften, birinci indis üzerinde `Bool.rec` kullanılarak tanımlanır.
:::

::: solution exr:cic-rose-rec
Küçük öncüller Lean'in yazdığı sırayla:

```lean
noncomputable def Rose.size : Rose → Nat :=
  @Rose.rec (fun _ => Nat) (fun _ => Nat) (fun _ s => s + 1) 0 (fun _ _ a b => a + b)

example : Rose.size (Rose.node [Rose.node [], Rose.node []]) = 3 := rfl
```

`Rose` üzerindeki özyineleyiciye $R_1$, `List Rose` üzerindeki eşine $R_2$ diyelim. O zaman $R_1\,(\mathrm{node}\,l) \to_\iota R_2\,l + 1$, $R_2\,[\,] \to_\iota 0$ ve $R_2\,(h :: t) \to_\iota R_1\,h + R_2\,t$ olur. Dolayısıyla $R_1\,(\mathrm{node}\,[\,]) \to 0 + 1 = 1$ ve
$$ R_1\,(\mathrm{node}\,[a, b]) \to R_2\,[a, b] + 1 \to R_1\,a + R_2\,[b] + 1 \to 1 + (1 + 0) + 1 = 3. $$
Lean 4.36.0 ispatı `rfl` ile kabul eder. Lean'in derleyicisi özyineleyicileri derlemediği için tanım `noncomputable`'dır.
:::

::: solution exr:cic-four-reductions
const ve app kuralları $\mathrm{Eq.refl}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ} : \mathrm{Eq}\,(\mathrm{Nat} \to \mathrm{Nat})\,\mathrm{Nat.succ}\,\mathrm{Nat.succ}$ verir. Çevrim kuralı son argümanı değiştirir. $M$ ve $S$'yi @exr:cic-delta-step içindeki gibi yazalım. O zaman:

1. η: $\mathrm{Nat.succ} \equiv \lambda x{:}\mathrm{Nat}.\,\mathrm{Nat.succ}\,x$, yani bir $x$ değişkeni için $\mathrm{Nat.succ}\,x \equiv \mathrm{Nat.add}\,x\,1$ göstermek yeter;
2. δ: $\mathrm{Nat.add}\,x\,1 \to_\delta (\lambda (n\,m : \mathrm{Nat}).\,\ldots)\,x\,1$;
3. β, β: sonuç $\mathrm{Nat.rec}\,M\,x\,S\,1$ olur;
4. ι: $\mathrm{Nat.rec}\,M\,x\,S\,(\mathrm{Nat.succ}\,0) \to_\iota S\,0\,(\mathrm{Nat.rec}\,M\,x\,S\,0)$;
5. β, β: sonuç $\mathrm{Nat.succ}\,(\mathrm{Nat.rec}\,M\,x\,S\,0)$ olur;
6. ι, argüman üzerinde: $\mathrm{Nat.rec}\,M\,x\,S\,0 \to_\iota x$.

Dört türün hepsi görülür. @alg:cic-defeq önce, bir λ-terimiyle `Nat.succ`'ı karşılaştırırken η'yı kullanır, sonra `Nat.add`'i açar ve hesaplar. Çekirdek `η, δ Nat.add, β, β, ι Nat.rec, β, β, ι Nat.rec` yazar.
:::

::: solution exr:cic-guard-fail
1. Geçer. `S (S k)` örüntüsü, `n` üzerinde bir `match` ve sonra onun bir parçası üzerinde bir `match`'tir. `k`, ikincisinin özyinelemeli argümanına bağlanır, dolayısıyla yapısal olarak `n`'den küçüktür.
2. Geçmez: çağrının `pred (S k)` argümanı, bir dalda bağlanmış bir değişken değil, `pred`'in bir uygulamasıdır. Oysa $\mathrm{pred}\,(S\,k) \twoheadrightarrow k$ ve `f n`, her girdide $n$ çağrıdan sonra 0 değeriyle biter. @def:cic-guard içindeki koruma sözdizimi üzerinde bir testtir, bu yüzden bu sabit noktayı reddeder. Aynı fonksiyon `f k` ile yazılırsa kabul eder.
3. Geçer. Özyinelemeli argüman `{struct n}` ile birincidir ve `g k (S m)` çağrısı, `n` üzerindeki `match`'in `S k` dalında bağlanan `k`'yı taşır. İkinci argüman büyüyebilir.
4. Geçmez: çağrının argümanı bir parçası değil, `n`'nin kendisidir. Sabit nokta bitmezdi.
:::

::: solution exr:cic-imax
1. $\mathrm{Type} : \mathrm{Sort}\,2$ ve $A \to A : \mathrm{Sort}\,(\mathrm{imax}(1, 1)) = \mathrm{Sort}\,1$, yani sıra $\mathrm{Sort}\,(\mathrm{imax}(2, 1)) = \mathrm{Type}\,1$'dir.
2. $\mathrm{Prop} : \mathrm{Sort}\,1$ ve $P \to P : \mathrm{Sort}\,(\mathrm{imax}(0, 0)) = \mathrm{Prop}$, yani sıra $\mathrm{Sort}\,(\mathrm{imax}(1, 0)) = \mathrm{Prop}$'tur.
3. $\mathrm{Nat} : \mathrm{Sort}\,1$ ve gövde bir önermedir, yani sıra $\mathrm{Sort}\,(\mathrm{imax}(1, 0)) = \mathrm{Prop}$'tur.
4. $\mathrm{Nat} : \mathrm{Sort}\,1$ ve $\mathrm{Prop} : \mathrm{Sort}\,1$, yani sıra $\mathrm{Sort}\,1 = \mathrm{Type}$'tır.
5. $\mathrm{Type}\,1 : \mathrm{Sort}\,3$ ve $\alpha \to \mathrm{Prop} : \mathrm{Sort}\,(\mathrm{imax}(2, 1)) = \mathrm{Sort}\,2$, yani sıra $\mathrm{Sort}\,3 = \mathrm{Type}\,2$'dir.

$\max$ ile 2. ve 3. maddeler değişir: sıraları $\mathrm{Sort}\,1 = \mathrm{Type}$ olur ve `Prop` artık impredikatif olmaz. 1., 4. ve 5. maddelerin gövdesi 0'ın üstünde bir düzeydedir ve orada $\mathrm{imax}$ ile $\max$ aynıdır.
:::

::: solution exr:cic-lazy-delta
`Nat.add`'in yüksekliği 1, `double`'ın yüksekliği, değeri `Nat.add`'i kullandığı için 2, `quad`'ın yüksekliği 3'tür. $\mathrm{quad}\,1 \equiv \mathrm{double}\,(\mathrm{double}\,1)$ ifadesinde başlar farklı tanımlardır ve `quad` daha yüksektir. Çekirdek onu açar ve bir β-adımı atar, sonra iki taraf eşit olur. Adımlar `δ quad, β` olur. $\mathrm{double}\,(\mathrm{double}\,1) \equiv \mathrm{Nat.add}\,(\mathrm{double}\,1)\,(\mathrm{double}\,1)$ ifadesinde çekirdek, sol tarafın başındaki yüksekliği 2 olan `double`'ı açar ve bir β-adımı atar, bu da sağ tarafı verir: `δ double, β`. `quad` eklenmiş bölüm çekirdeği bu adımları yazar.

$\mathrm{quad}\,1 \equiv 4$ ifadesinde sağ taraf bir kurucudur, bu yüzden çekirdek sol tarafı hesaplamak zorundadır ve karşılaştırılacak, bir tanımın iki uygulaması yoktur.
:::

::: solution exr:cic-compute
`Vec` ve `TF`'yi Lean'de bölümün kurucularıyla bildirin. Lean 4.36.0, `cic -env` özyineleyicilerinden şu noktalarda ayrılır:

1. Lean'de bir evren değişkeni vardır: `Nat.rec.{u}` özyineleyicisinin motifi `Sort u` içine gider. Bölümün çekirdeği ise tek bir düzey yazar: `Nat.rec.{1}`, motifi `Type` içine gider. Lean'de `List`, `α : Type u` alır.
2. Lean parametreleri, motifi ve indisleri örtük yapar ve her küçük öncülü kurucusunun adıyla adlandırır, örneğin `(zero : motive Nat.zero)`.
3. Çekirdeğin `0` ve `Nat.succ n` yazdığı yerde Lean `Nat.zero` ve `n.succ` yazar, `List.nil α` yerine de `[]` yazar.
4. Lean'in `Eq.rec.{u, u_1}` özyineleyicisi `α : Sort u_1` alır ve motifi `Sort u` içine iner: `Eq` her sıraya elenir ve `#print` onun K benzeri indirgemeyi desteklediğini söyler. Bölümün çekirdeği `Eq.rec`'e yalnızca `Prop` içine giden bir motif verir.

Reddedilen bildirimlerden Lean, `D`'yi `D.lam` içinde pozitif olmayan bir geçiş olduğu iletisiyle, `Big`'i @sec:cic-inductives içindeki evren iletisiyle ve `V`'yi `α` parametresi sabit olmadığı için reddeder. `Rose`'u @thm:cic-nested-reduction çevirisiyle kabul eder.
:::

::: solution exr:cic-lean
`#print Nat.rec` şunu verir: `recursor Nat.rec.{u} {motive : Nat → Sort u} (zero : motive Nat.zero) (succ : (n : Nat) → motive n → motive n.succ) (t : Nat) : motive t`. Kurallar `Nat.rec zero succ Nat.zero ==> zero` ve `Nat.rec zero succ n.succ ==> succ n (Nat.rec zero succ n)` biçimindedir. `#check @Nat.add` ise `Nat.add : Nat → Nat → Nat` verir.

```lean
example (n : Nat) : Nat.add n 0 = n := rfl

theorem zero_add2 (n : Nat) : Nat.add 0 n = n :=
  Nat.rec (motive := fun m => Nat.add 0 m = m) rfl (fun _ ih => congrArg Nat.succ ih) n
```

`Nat.add` ikinci argümanı üzerinde özyineler. Orada `0` varsa özyineleyici bir kurucuyla karşılaşır ve hesaplar, bu yüzden iki taraf da `n`'ye indirgenir. Orada `n` değişkeni varsa özyineleyici, @prop:cic-nat-add içindeki gibi, takılıp kalır ve iki taraf farklı normal biçimlerdedir. `Nat.succ k` durumu geçerlidir, çünkü `Nat.add 0 (Nat.succ k)`, `Nat.succ (Nat.add 0 k)`'ya indirgenir.
:::

::: solution exr:cic-vec-iota
Motife $M$ diyelim; tipi $\Pi (a : \mathrm{Nat}).\,\mathrm{Vec}\,\alpha\,a \to \mathrm{Type}$ olsun. Ayrıca $z : M\,0\,(\mathrm{Vec.nil}\,\alpha)$ ve şu olsun:
$$ s : \Pi (a : \alpha).\,\Pi (n : \mathrm{Nat}).\,\Pi (v : \mathrm{Vec}\,\alpha\,n).\,M\,n\,v \to M\,(\mathrm{Nat.succ}\,n)\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v). $$
$i : \mathrm{Nat}$ indis argümanı olsun ve $\mathrm{Vec.cons}\,\alpha\,a\,n\,v : \mathrm{Vec}\,\alpha\,i$ olsun. Üretim $\mathrm{Vec}\,\alpha\,(\mathrm{Nat.succ}\,n) \equiv \mathrm{Vec}\,\alpha\,i$ verir, dolayısıyla @thm:cic-confluence teoreminin 1. maddesi gereğince $i \equiv \mathrm{Nat.succ}\,n$ olur. Sol taraf $\mathrm{Vec.rec}\,\alpha\,M\,z\,s\,i\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v)$ ifadesinin tipi $M\,i\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v)$'dir. ι-adımı şunu verir:
$$ s\,a\,n\,v\,(\mathrm{Vec.rec}\,\alpha\,M\,z\,s\,n\,v). $$
Burada $\mathrm{Vec.rec}\,\alpha\,M\,z\,s\,n\,v : M\,n\,v$ olur ve bu, $s$'nin dördüncü argümanının tipidir, dolayısıyla sağ tarafın tipi $M\,(\mathrm{Nat.succ}\,n)\,(\mathrm{Vec.cons}\,\alpha\,a\,n\,v)$'dir. $i \equiv \mathrm{Nat.succ}\,n$ olduğundan, kongrüans onu sol tarafın tipiyle çevrilebilir yapar.
:::

::: solution exr:cic-defeq-ends
$\succ^+$, $\succ$'nin geçişken kapanışı olsun. İkilileri şöyle sıralayalım: $a \succ^+ a'$ ya da $a = a'$ ise, $b \succ^+ b'$ ya da $b = b'$ ise ve ikililer farklıysa $(a, b) > (a', b')$ olsun. $a$ ve $b$ güçlü normalleşen olduğundan onların indirgenmiş terimleri ve parçaları da öyledir. $(a, b)$'den inen bir zincir, $a$'dan ya da $b$'den inen bir zincir verir, dolayısıyla sonludur. @alg:cic-defeq algoritmasının $(a, b)$ üzerindeki her çağrısının sonlu sayıda çağrı ve döngü yaptığını, her birinin daha küçük bir ikili üzerinde olduğunu gösteririz. Bu da çağrının bu sıra üzerinde tümevarımla bittiğini ispatlar.

Adım 2 biter, çünkü güçlü normalleşen bir terimden $\to$ adımları atar. 3. adımın, bir tanımı açan her turu $a$'yı, ya da $b$'yi, ya da ikisini birden $\to$ bağıntısının bir ya da daha çok adımıyla ulaşılan, daha küçük bir terimle değiştirir. Başlar aynı tanım olduğunda argüman testi, algoritmayı $a$ ve $b$'nin, daha küçük olan öz parçaları ikilileri üzerinde çağırır ve bunlar sonlu sayıdadır. 4. adım, $a \twoheadrightarrow a^*$ ve $b \twoheadrightarrow b^*$ olmak üzere $a^*$ ve $b^*$ zayıf baş normal biçimlerinin parçalarını karşılaştırır. $a^*$'ın bir parçası $a$'dan küçüktür, çünkü $a \twoheadrightarrow a^*$ olur ve sonra bir öz parça gelir. λ-terimlerinin ve Π-tiplerinin gövdeleri, bağlı değişken yeniden adlandırıldıktan sonra karşılaştırılır. Bu, güçlü normalleşmeyi ve sırayı korur. η olmadığı için başka çağrı doğmaz.
:::

::: solution exr:cic-nested-twice
Karşılıklı bildirim şudur:
```text
T'  | node' : L2 → T'
L1  | nil1 : L1 | cons1 : T' → L1 → L1
L2  | nil2 : L2 | cons2 : L1 → L2 → L2
```
ve üç tip birbirinin içinde geçer, dolayısıyla tek bir karşılıklı blok oluşturur. $\varphi_1$ ve $\varphi_2$'yi karşılıklı özyineleyiciyle, tersleri de `List.rec` ile tanımlayın:
$$ \varphi_1\,\mathrm{nil1} = [\,], \quad \varphi_1\,(\mathrm{cons1}\,t\,l) = t :: \varphi_1\,l, \qquad \varphi_2\,\mathrm{nil2} = [\,], \quad \varphi_2\,(\mathrm{cons2}\,l\,r) = \varphi_1\,l :: \varphi_2\,r, $$
$$ \psi_1\,[\,] = \mathrm{nil1}, \quad \psi_1\,(t :: l) = \mathrm{cons1}\,t\,(\psi_1\,l), \qquad \psi_2\,[\,] = \mathrm{nil2}, \quad \psi_2\,(l :: r) = \mathrm{cons2}\,(\psi_1\,l)\,(\psi_2\,r). $$
$\psi_2\,(\varphi_2\,x) = x$ için, `Prop` içine giden karşılıklı özyineleyiciyi kullanın. Motifler `L1`'de $\lambda l.\,\psi_1\,(\varphi_1\,l) = l$, `L2`'de $\lambda r.\,\psi_2\,(\varphi_2\,r) = r$ ve `T'`'de doğru önermedir. `nil1` ve `nil2` durumları çevrimle geçerlidir. `cons1 t l` durumunda ι-adımları $\psi_1\,(\varphi_1\,(\mathrm{cons1}\,t\,l)) \equiv \mathrm{cons1}\,t\,(\psi_1\,(\varphi_1\,l))$ verir ve $l$ üzerindeki hipotez $\mathrm{cons1}\,t\,l$ verir. `cons2 l r` durumunda $\psi_2\,(\varphi_2\,(\mathrm{cons2}\,l\,r)) \equiv \mathrm{cons2}\,(\psi_1\,(\varphi_1\,l))\,(\psi_2\,(\varphi_2\,r))$ olur ve $l$ ile $r$ üzerindeki hipotezler $\mathrm{cons2}\,l\,r$ verir. `L2` üzerindeki eşitlik, `L1` üzerindekine ihtiyaç duyar. İç içeliğin iki düzeyinin birlikte ispatlanmasının nedeni budur. Sonra `node : List (List T') → T'`, önce $\psi_2$'nin, ardından `node'` kurucusunun uygulanmasıdır.
:::

::: solution exr:cic-kernel-complete
`Nat` ve $\to$ ile kurulan tiplere basit diyelim. Basit bir tipte redeks yoktur ve `Nat` dışında sabit yoktur. Dolayısıyla @thm:cic-confluence teoreminin 1. maddesi gereğince iki basit tip ancak ve ancak eşitse çevrilebilirdir ve @alg:cic-defeq algoritmasının 1. adımı bunlarda evet cevabı verir. $\Gamma$ değişkenlerine basit tipler versin.

$t$ üzerinde tümevarımla gösteririz: $t$'nin $\Gamma$ içinde bir tipi varsa çekirdek, $\mathcal{E}; \Gamma \vdash t : A'$ olacak şekilde basit bir $A'$ tipi döndürür. Bir değişken tipini $\Gamma$'dan alır, `Nat.zero` `Nat` tipini alır ve `Nat.succ`, $\mathrm{Nat} \to \mathrm{Nat}$ alır. $\lambda x{:}A_0.b$ için çekirdek $A_0$'ın sırasını const ve Π ile, $b$'nin basit bir $B$ tipini tümevarım hipoteziyle bulur ve $\Pi x{:}A_0.B$ döndürür. $B$'de değişken olmadığı için bu, $A_0 \to B$'dir. $f\,a$ için tümevarım hipotezi, $f$'nin basit $T_f$ tipini ve $a$'nın basit $A_2$ tipini verir. Üretim, $f$'nin $a : A_1$ olan bir $\Pi x{:}A_1.B_1$ tipini verir. @prop:cic-unique-type gereğince $T_f \equiv \Pi x{:}A_1.B_1$ olur, dolayısıyla $T_f$ bir $A_3 \to B_3$ okudur ve Π-birebirliğiyle $A_3 \equiv A_1$ olur. O zaman $A_2 \equiv A_1 \equiv A_3$, yani $A_2 = A_3$ olur ve 5. adımdaki test, @alg:cic-defeq algoritmasının 1. adımında evet cevabı verir. Çekirdek $B_3$ döndürür. Her çağrı bir öz parça üzerindedir, bu yüzden çekirdek biter. Son olarak $A$ basit olmak üzere $\mathcal{E}; \Gamma \vdash t : A$ ise @prop:cic-unique-type gereğince $A \equiv A'$, yani $A = A'$ olur ve son test 1. adımda evet cevabı verir.

$\mathrm{Nat.rec}.\{1\}$ ile ortaya çıkan tipler, terimlere uygulanmış motifi içerir, örneğin $(\lambda \_.\,\mathrm{Nat})\,n$. Bu yüzden artık normal değildirler ve çevrim testi hesaplamak zorundadır. O zaman ispat, @alg:cic-whnf ve @alg:cic-defeq algoritmalarının bu tiplerde bittiğini gerektirir. Motif sabit olduğunda bu, T sisteminin normalleşmesinden (@thm:indt-system-t-sn) çıkar.
:::

::: solution exr:cic-coquand1990
(1) $0 = \lambda X\,z\,s.\,z$ ve $S = \lambda n\,X\,z\,s.\,s\,(n\,X\,z\,s)$ olsun. $A \times A$ çiftleri $*$ içinde kodlanarak $\lambda \langle x, y \rangle.\,\langle y, S\,y \rangle$ fonksiyonunu $\langle 0, 0 \rangle$'dan başlayarak yineleyin ve ilk parçayı alın: $\mathrm{pred}\,n = \pi_1\,(n\,(N \times N)\,\langle 0, 0 \rangle\,(\lambda p.\,\langle \pi_2\,p, S\,(\pi_2\,p) \rangle))$. $n$ sayı terimi üzerinde adım fonksiyonu $n$ kez uygulanır ve en soldaki indirgeme bu $n$ redeksin her birini daraltır, yani en az $n$ β-adımı atar. `Nat.rec` ile $\mathrm{pred} = \mathrm{Nat.rec}\,(\lambda \_.\,\mathrm{Nat})\,0\,(\lambda k\,\_.\,k)$ olur ve $\mathrm{pred}\,(\mathrm{Nat.succ}\,k)$, $k$ ne olursa olsun bir ι-adımı ve iki β-adımı atar.

(2) $P = \mathrm{Nat.rec}.\{1\}\,(\lambda \_.\,\mathrm{Prop})\,\mathrm{True}\,(\lambda \_\,\_.\,\mathrm{False})$ olsun, böylece ι-adımlarıyla $P\,0 \equiv \mathrm{True}$ ve $P\,1 \equiv \mathrm{False}$ olur. $h : \mathrm{Eq}\,\mathrm{Nat}\,0\,1$ verildiğinde, $\lambda m\,\_.\,P\,m$ motifli `Eq.rec`, `True` ispatını $P\,1 \equiv \mathrm{False}$ ispatına gönderir. Lean 4.36.0'da:

```lean
theorem zero_ne_one2 : (0 : Nat) = 1 → False := fun h =>
  @Eq.rec Nat 0 (fun m _ => Nat.rec (motive := fun _ => Prop) True (fun _ _ => False) m) True.intro 1 h
```

$P$'nin $\lambda \_.\,\mathrm{Prop}$ motifi `Type` içine iner. Büyük eleme budur.

(3) $*$'ı $\{\emptyset, \{\emptyset\}\}$ kümesi olarak ve $A : *$ tipini bu iki kümeden biri olarak yorumlayın. Tipi $*$ içindeki her terimi, $\{\emptyset\}$'in tek elemanı olan $\emptyset$ olarak yorumlayın. $\square$ sırasını ve onun tiplerini olağan biçimde kümeler kümesi olarak yorumlayın. O zaman $B : *$ olmak üzere $\Pi x{:}A.B$, her $x$ için $B$ $\{\emptyset\}$ ise $\{\emptyset\}$'dir, değilse $\emptyset$'dir. Kurallar bu model için sağlamdır ve ispatların bilgi taşımadığı bu türden bir model, yapılar hesabının tutarlılığını ispatlar. Burada $N : *$ tipinin elemanı vardır, dolayısıyla $0$ ve $1$ ikisi de $\emptyset$'dir ve $\mathrm{Eq}\,N\,0\,1 = \Pi P{:}N \to *.\,P\,0 \to P\,1$, $\{\emptyset\}$'dir. Böylece $\neg(\mathrm{Eq}\,N\,0\,1)$ boş kümedir ve hiçbir kapalı terim bu tipe sahip olamaz. Tümevarımsal `Nat`, $*$ dışında, `Type` içinde yaşar ve onun büyük elemesi modeli bozar.
:::

::: solution exr:cic-werner1994
(1) $\mathrm{El} = \mathrm{U.rec}\,(\lambda \_.\,\mathrm{Prop})\,(\lambda A.\,A)$ olsun. $\lambda \_.\,\mathrm{Prop}$ motifinin tipi $U \to \mathrm{Type}$'tır ve ι-kuralı $\mathrm{El}\,(\mathrm{mk}\,A) \to_\iota (\lambda A.\,A)\,A \to_\beta A$ verir.

(2) $\mathrm{mk}\,\mathrm{True}$ ve $\mathrm{mk}\,\mathrm{False}$ terimleri `U` önermesinin ispatlarıdır, dolayısıyla tanım gereği eşittirler ve kongrüans gereğince şu geçerlidir:
$$ \mathrm{True} \equiv \mathrm{El}\,(\mathrm{mk}\,\mathrm{True}) \equiv \mathrm{El}\,(\mathrm{mk}\,\mathrm{False}) \equiv \mathrm{False}. $$
O zaman çevrim kuralı $\mathrm{True.intro} : \mathrm{False}$ verir.

(3) `mk` kurucusu `Prop` tipinde bir argüman alır. Bu, yapılar hesabının $*$ sırasıdır ve $\square$ içinde bir tiptir. Dolayısıyla `U` küçük değildir ve @thm:cic-sn ona $\square$ içine giden bir özyineleyici vermez. Lean 4.36.0, `U.rec`'e `U → Prop` motifini verir. Bir önerme, ancak en çok bir kurucusu varsa ve o kurucunun her argümanı ya bir ispatsa ya da sonucun indislerinde geçiyorsa her sıraya elenir. `A : Prop` argümanı bunların ikisi de değildir.
:::
