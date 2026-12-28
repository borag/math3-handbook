---
title: "Çıkarım, indirgeme ve tanımsal eşitlik"
source: content/F7-type-theory/12-lean-kernel/03-lkern-checking.md
source_hash: "624ba6fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean'in çekirdeği birbirini çağıran üç fonksiyon içerir: biri bir ifadenin tipini çıkarır, biri bir ifadeyi zayıf baş normal biçime getirir, biri de tanımsal eşitliğe karar verir. Bunlar Bölüm 9'daki üç algoritmadır (@alg:cic-kernel, @alg:cic-whnf, @alg:cic-defeq). Burada daha fazla indirgeme, daha fazla eşitlik ve sayılar için bazı kısayollar vardır.

## Tip çıkarımı

Çıkarım, @def:lkern-expression içindeki kurucuları izler, tıpkı @alg:cic-kernel gibi. Bir sabitin tipi, bildiriminin tipidir ve düzey parametreleri `const` düğümünün düzeyleriyle değiştirilir. Bir bağlayıcı yeni bir serbest değişkenle açılır ve sonuç yeniden kapatılır. Bir `app f a` uygulaması için `f`'nin tipi zayıf baş normal biçimde gerekir ve bu tip bir Π-tipi $\Pi x{:}A.\,B$ olmalıdır. `a`'nın tipi de $A$'ya tanımsal olarak eşit olmalıdır. Bir `proj S i e` izdüşümü için `e`'nin tipi zayıf baş normal biçimde gerekir ve bu tip, `S` yapısının parametrelerine uygulanmış hâlidir. $i$ numaralı alanın tipi `S`'nin tek kurucusundan alınır. Her yerel tanım `letE x A v b`, `v : A` olduğunu denetler ve gövdeyle devam eder. Gövdede $x$, `v` değerini taşıyan yeni bir serbest değişkendir.

Tanımsal eşitlik testinin içinde çekirdeğin yalnızca bir tipe ihtiyacı vardır. Bu yüzden terimin iyi tiplenmiş olduğuna güvenir ve her argüman için testi atlar.

## Zayıf baş normal biçim

::: definition def:lkern-whnf (Lean'de zayıf baş normal biçim) {lean="none: the steps for recursors, projections and literals on Lean.Expr need the full kernel environment, which is long to write"}
Çekirdek bir $e$ ifadesini, uygulanabilen ilk adımı hiçbiri uygulanamayana kadar tekrarlayarak zayıf baş normal biçime getirir:

1. β: $(\lambda x{:}A.\,b)\,a\,\vec{c} \to b[x := a]\,\vec{c}$;
2. ζ: $(\mathrm{let}\ x : A := v;\ b)\,\vec{c} \to b[x := v]\,\vec{c}$;
3. ι: bir kurucuya uygulanmış bir özyineleyici, @def:indt-recursor içindeki gibi, ve `Quot.lift` ile `Quot.ind` için hesaplama kuralı (@def:lkern-quot);
4. izdüşüm: $\mathrm{proj}\,S\,i\,(S.\mathrm{mk}\,\vec{p}\,\vec{a}) \to a_i$, yani $i$ numaralı alan;
5. aritmetik: literallere uygulanmış `Nat.succ`, `Nat.add` ve @prop:lkern-nat-literals içindeki diğer işlemler, sonucun literaliyle değiştirilir;
6. δ: başta bulunan ve $c := t$ diye tanımlanmış, değeri olan bir $c$ sabiti, düzey parametreleri örneklenmiş $t$ ile değiştirilir.

Üstveri her adımda atılır. Çekirdeğin `whnf_core` fonksiyonu yalnızca 1, 2, 3 ve 4 numaralı adımları uygular. `whnf` fonksiyonu altısını da uygular.
:::

Adım 6'ya **δ-indirgeme** (δ-reduction), adım 2'ye ise **ζ-indirgeme** (ζ-reduction) denir. Bölüm 9'da β, δ ve ι vardı (@def:cic-judgement). Lean'de yeni olan ζ-adımı, $(\lambda x{:}A.\,b)\,v$ ifadesinin β-adımıdır, ama tiplemede bir fark vardır. Bir `let` gövdesinde $x$ değişkeni tanım gereği $v$'ye eşittir. Bu yüzden gövdenin iyi tiplenmiş olması için $x$'in değeri gerekebilir. Örneğin `let n := 2; (rfl : n = 2)` iyi tiplenmiştir ama `(fun n => (rfl : n = 2)) 2` değildir, çünkü λ-teriminde `n` değeri olmayan bir değişkendir.

Adım 3'te bir özyineleyicinin ana öncülü önce zayıf baş normal biçime getirilir. Oradaki bir literal bir kurucuya dönüşür: $0$, `Nat.zero` olur ve $n + 1$, $n$ literaline uygulanmış `Nat.succ` olur (@prop:lkern-nat-literals).

## Tanımsal eşitlik

::: definition def:lkern-defeq (Lean'in tanımsal eşitlik denetimi) {lean="none: this library has only seven examples of equations that hold by rfl, not the check itself"}
Çekirdek $t \equiv s$ ifadesine, bir cevap veren ilk adımla karar verir:

1. hızlı bir test: aynı ifade, ya da iki sıra, iki λ-terimi, iki Π-tipi veya iki literal, parça parça karşılaştırılır;
2. $s$ `Bool.true` ise ve $t$ serbest değişken içermiyorsa, $t$'nin zayıf baş normal biçimi `Bool.true` olduğunda evet cevabını verin, aksi hâlde devam edin;
3. iki tarafı da δ olmadan `whnf_core` ile indirgeyin ve hızlı testi tekrarlayın;
4. ispat ilgisizliği: $t$'nin tipi bir önermeyse, $t$ ile $s$'nin tiplerinin eşit olup olmadığını cevap olarak verin;
5. tembel δ: iki taraftaki tanımları, başlar uyuşana kadar @fig:lkern-lazy içindeki sırayla açın; literaller üzerindeki aritmetik önce denenir;
6. eşit düzeylerle aynı sabit, aynı serbest değişken ya da yapıları eşit olan, aynı alanın iki izdüşümü;
7. başları eşit ve argümanları eşit iki uygulama;
8. fonksiyonlar için η: $\lambda x{:}A.\,b$ ile $f$'yi, $b$ ile $f\,x$'i karşılaştırarak karşılaştırın;
9. yapılar için η (@prop:lkern-eta-structure);
10. bir dizgi literalini açın ve karşılaştırın;
11. $t$'nin tipi alanı olmayan bir yapıysa, tipler eşit olduğunda evet cevabını verin.
:::

Bunlar, Lean 4.36.0'ın `type_checker.cpp` dosyasındaki `is_def_eq_core` fonksiyonunun adımlarıdır ve sırası da aynıdır. Adım 2, `decide` yoludur: ispat terimi `Eq.refl true` ifadesine `decide p = true` tipini verir ve adım 2, `decide p` ifadesini sonuna kadar hesaplar. Adım 1, 3 ve 5-8, @alg:cic-defeq algoritmasının işini daha hızlı yapar. Adım 4, 9 ve 11 yenidir: bunlar hiçbir indirgemenin vermediği eşitliklerdir. Lean'de bunların hepsi `rfl` ile gösterilir:

```lean
example : (fun x : Nat => x) 3 = 3 := rfl                -- β
example : (let y := 5; y + y) = 10 := rfl              -- ζ, then arithmetic
example : 2 + 2 = 4 := by decide                       -- step 2
example (p : Nat × Nat) : p = (p.1, p.2) := rfl        -- η for structures
example (u v : Unit) : u = v := rfl                    -- a structure with no fields
example (f : Nat → Nat) : f = fun x => f x := rfl      -- η for functions
example (p : Prop) (h1 h2 : p) : h1 = h2 := rfl        -- proof irrelevance
```

Lean 4.36.0 her satırı kabul eder. @fig:lkern-defeq denetimi bir terim çifti üzerinde izler.

::: figure fig:lkern-defeq {fig=f7-lkern-defeq width=1.0}
`q` bir değişken olmak üzere `(fun p : Nat × Nat => (p.1, p.2)) q ≡ q` denetimi. β-adımı `(q.1, q.2)` verir, yani iki izdüşüme uygulanmış bir kurucu. `q` ise zayıf baş normal biçimdedir. Hiçbir δ-adımı uygulanmaz ve başlar farklıdır. Bu yüzden denetim yapılar için η'ya ulaşır ve `q.1` ile `q.1`'i, `q.2` ile `q.2`'yi karşılaştırır.
:::

::: proposition prop:lkern-eta-structure (Yapılar için η)
$S$ bir yapı olsun: tek kurucusu $S.\mathrm{mk}$ olan, indisi ve özyinelemeli argümanı olmayan, $n$ alanlı bir tümevarımsal tip. $t : S\,\vec{p}$ ise
$$ t \equiv S.\mathrm{mk}\,\vec{p}\,(\mathrm{proj}\,S\,0\,t) \dots (\mathrm{proj}\,S\,(n-1)\,t), $$ {#eq:lkern-eta-structure}
olur ve @def:lkern-defeq denetimi bunu ispatlar. $n = 0$ ise $S\,\vec{p}$ tipindeki herhangi iki terim tanımsal olarak eşittir.
:::

::: proof
Sağ tarafa $s$ deyin. $t$ zayıf baş normal biçimde olsun, başında tanım bulunmasın ve bir kurucu uygulaması olmasın; bir değişken böyledir. Diğer durumları @exr:lkern-eta-structure-proof ele alır. O zaman çekirdek $t$ ve $s$ üzerinde adım 9'a ulaşır: $s$, $n$ alana uygulanmış bir kurucudur, $t$ ise değildir ve önceki adımlar farklı olan başları karşılaştırır. Adım 9 şunları denetler: $s$ tüm parametrelerine ve alanlarına uygulanmış kurucudur, $S$'nin tek kurucusu vardır, indisi ve özyinelemeli alanı yoktur ve $t$ ile $s$'nin tipleri eşittir. İkisinin de tipi $S\,\vec{p}$'dir. Sonra $s$'nin $i$. alanını, yani $\mathrm{proj}\,S\,i\,t$ terimini, aynı ifade olan $\mathrm{proj}\,S\,i\,t$ ile karşılaştırır. Böylece tüm karşılaştırmalar başarılı olur. $n = 0$ ise adım 11, tipleri eşit olduğu için herhangi $t, t' : S\,\vec{p}$ için uygulanır.
:::

::: lean prop:lkern-eta-structure
:::

@eq:lkern-eta-structure eşitliğine **yapılar için η** (η for structures) kuralı denir. Bu bir indirgeme değildir: @def:lkern-whnf içindeki hiçbir adım $t$'yi $S.\mathrm{mk}\,\vec{p}\,\dots$ biçimine çevirmez, tersini de yapmaz. Lean önermenin koşullarını ister, çünkü iki kurucusu olan ya da indisleri olan bir tip için eşitlik yanlış olurdu: `b : Bool` terimi iki kurucudan hiçbirine eşit değildir.

::: proposition prop:lkern-proof-irrelevance (Çekirdekte ispat ilgisizliği)
1. $p$ bir önerme ve $h_1, h_2 : p$ ise @def:lkern-defeq denetimi, $h_1$ ve $h_2$'nin tiplerini çıkardıktan sonra ve ispatlara bakmadan adım 4'te $h_1 \equiv h_2$ cevabını verir.
2. $p \not\equiv q$ olmak üzere $h_1 : p$ ve $h_2 : q$ ise $h_1 \not\equiv h_2$ cevabını verir.
:::

::: proof
Adım 4, $h_1$'in $p$ tipini çıkarır ve $p$'nin bir önerme olup olmadığını sorar, yani $p$'nin tipinin `Sort 0`'a indirgenip indirgenmediğini. Öyleyse $h_2$'nin $q$ tipi için $p \equiv q$ sorusunu cevaplar ve bu testin cevabı $h_1 \equiv h_2$ için de cevaptır. Madde 1'de $q$ ile $p$ aynıdır ve hızlı test evet cevabını verir. Madde 2'de test hayır cevabını verir ve denetim bu cevapla durur. İki durumda da denetim $h_1$ ile $h_2$'yi karşılaştırmaz.
:::

::: lean prop:lkern-proof-irrelevance
:::

Madde 1, çekirdekten bakıldığında @prop:univ-irrelevance önermesidir. `Acc`'in büyük elemesiyle birlikte bu kural tanımsal eşitliği karar verilemez yapar [@carneiro2019]. Bu yüzden Lean'in denetimi sağlam ama tam değildir (@sec:cic-limits).

## Yüksekliğe göre tembel açma

Adım 5'te iki tarafın da başında bir tanım olduğunda çekirdek hangisini açacağını seçmelidir. @def:lkern-environment içindeki ipuçlarını okur. İkisi de düzenliyse yüksekliği büyük olanı önce açar. Yükseklikler eşitse ve iki tarafın başı aynıysa önce argümanları karşılaştırır ve ikisini birden ancak bu başarısız olursa açar. `abbrev` ipucuna sahip bir tanım düzenli olandan önce açılır. Her teoremi de kapsayan `opaque` ipucuna sahip tanım ise ondan sonra açılır. Bu, @alg:cic-defeq içindeki adım 3'ün kuralıdır.

Kural sezgisel bir yöntemdir: yüksekliği büyük bir tanım daha küçük yükseklikli tanımlardan kurulmuştur. Bu yüzden onu önce açmak iki tarafı birbirine daha çok benzetir (@fig:lkern-lazy). δ-adımları tanımsal eşitliği koruduğundan başka bir sıra da aynı cevabı verirdi ama çok daha fazla adım atabilirdi.

::: figure fig:lkern-lazy {fig=f7-lkern-lazy width=1.0}
`two := twice s z` olmak üzere iki denetimde yüksekliğe göre tembel açma. Solda `two ≡ s (s z)`: sağ tarafın başında tanım yoktur, bu yüzden çekirdek önce `two`'yu, sonra `twice`'ı açar ve iki β-adımı atar. Sağda `two ≡ twice s z`: sol tarafın yüksekliği büyüktür, bu yüzden önce `two` açılır. Sonra iki tarafın başı aynıdır (`twice`) ve argümanları eşittir. Bu yüzden `twice` hiç açılmaz.
:::

## Literaller ve aritmetik

::: proposition prop:lkern-nat-literals (Çekirdekte literaller ve aritmetik) {lean="none: the statement is about the checks of the kernel on literals, which a statement in Lean cannot express"}
`natVal n` literalini $\mathrm{Nat.succ}^n\,\mathrm{Nat.zero}$ olarak, `strVal s` literalini ise $s$'nin $c$ kod noktaları için `Char.ofNat c` listesinin `String.ofList`'i olarak okuyun. O zaman:

1. bir literalin tipi `Nat` ya da `String`'dir ve bir özyineleyici ya da bir izdüşüm bir kurucuya ihtiyaç duyduğunda çekirdek onu bu terime çevirir;
2. $a$ ve $b$ iki literal olduğunda çekirdek `Nat.add a b` ifadesini, ikili sayılar üzerinde hesaplanan sonucun literaliyle değiştirir. Aynısını `Nat.succ a` için ve `Nat.sub`, `Nat.mul`, `Nat.div`, `Nat.mod`, `Nat.gcd`, `Nat.beq`, `Nat.ble`, `Nat.land`, `Nat.lor`, `Nat.xor`, `Nat.shiftLeft`, `Nat.shiftRight` ve `Nat.pow` için de yapar;
3. madde 2'deki her değiştirme, değiştirmenin olmadığı kurallarla, değiştirdiği terime tanımsal olarak eşit bir terim verir.
:::

::: proof
Madde 1 ve 2, çekirdeğin `infer_lit`, `nat_lit_to_constructor`, `string_lit_to_constructor` ve `reduce_nat` fonksiyonlarını anlatır. Madde 3 için ikinci argümanı üzerinden özyinelemeyle tanımlanan `Nat.add`'i alın: $a + 0 = a$ ve $a + \mathrm{succ}\,b = \mathrm{succ}\,(a + b)$. $\mathrm{Nat.add}\,a\,b \equiv \mathrm{succ}^{a+b}\,\mathrm{zero}$ eşitliğini $b$ üzerinde tümevarımla gösteririz. Tanım `Nat`'in özyineleyicisine derlenir (@prop:indt-compile). $b = 0$ için δ-, β- ve ι-adımları $a$'yı verir. $b + 1$ için aynı adımlar $\mathrm{succ}\,(\mathrm{Nat.add}\,a\,b)$ verir ve tümevarım hipoteziyle bu $\mathrm{succ}\,(\mathrm{succ}^{a+b}\,\mathrm{zero})$ olur. `Nat.mul`, `Nat.pow` ve `Nat.beq` aynı biçimde yapısal özyinelemeyle tanımlanır ve aynı tümevarım uygulanır. `Nat.div` ve `Nat.mod`, bölünenden büyük bir yakıt argümanı üzerinden özyineleme yapar ve tümevarım yakıt üzerinde yürür. `Nat.gcd` iyi temelli özyinelemeyle tanımlanır ve tümevarım onun ölçüsü üzerinde yürür. δ-adımları, ana öncülü kapalı bir ispat olan `Acc.rec`'e ulaşır. Bu ispat, içindeki teoremler açıldığında `Acc.intro`'ya indirgenir. Çekirdek aynı değerleri ikili olarak hesaplar, bu yüzden her değiştirme indirgemeyle uyuşur.
:::

Madde 3, `Init` içindeki tanımlar hakkında bir teoremdir ve çekirdek onu denetlemez: `reduce_nat` kodunun, tanımların hesapladığını hesapladığına güvenilir. Kazanç büyüktür: 40 basamaklı bir sayının tekli terimi en az $10^{39}$ sembol içerir. `Nat.log2` gibi diğer işlemlerin kısayolu yoktur ve açılırlar.

::: check chk:lkern-checking
1. @def:lkern-defeq içindeki hangi adım `(fun x : Nat => x) 3 = 3` eşitliğini `rfl` ile ispatlar? Hangisi `p : Nat × Nat` için `(p.1, p.2) = p` eşitliğini ispatlar?
2. Çekirdek @prop:lkern-proof-irrelevance içindeki iki ispatı neden karşılaştırmaz?
:::
