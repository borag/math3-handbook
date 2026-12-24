---
title: "Özyineleyiciler ve korumalı sabit noktalar"
source: content/F7-type-theory/09-inductive-constructions/04-cic-recursion.md
source_hash: "1c910cdc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean ve Coq, tek bir soruya iki cevap verir: çekirdek hangi özyinelemeli tanımları kabul edebilir? Lean'in çekirdeği yalnızca özyineleyicileri tanır ve ön yüz her tanımı bunlara derler (@prop:indt-compile). Coq'un çekirdeğinde genel bir sabit nokta `fix` ve bir örüntü eşleme `match` vardır. Çekirdek, bir sabit noktayı, özyinelemeli çağrıları sözdizimsel bir testten geçtiğinde kabul eder. İkinci argüman üzerinde özyinelemeli olan toplama, Coq'ta şöyle yazılır:

```text
fix add (n m : nat) {struct m} : nat := match m with O => n | S k => S (add n k) end
```

Buradaki `add n k` çağrısı, `m`'nin bir parçası olan `k` üzerindedir.

::: definition def:cic-guard (Koruma koşulu) {lean="none: the terms in Lean have no fixpoints and no match"}
$\mathrm{fix}\,f\,(x_1 : A_1) \cdots (x_k : A_k) : B := t$ sabit noktasını ve özyinelemeli argüman $x_i$'yi alın; burada $A_i$, $T\,\vec{p}$ biçiminde bir tümevarımsal tiptir. $x_i$ üzerindeki ya da $x_i$'den yapısal olarak daha küçük bir terim üzerindeki bir `match`'in bir dalını alın. Bu dalda bir özyinelemeli argümana bağlanan bir değişken $x_i$'den yapısal olarak daha küçüktür; böyle bir değişkenin argümanlara uygulanmış hâli de öyledir. $t$ içindeki $f$'nin her geçişi en az $i$ argümana uygulanmışsa ve $i$. argümanı $x_i$'den yapısal olarak daha küçükse, sabit nokta **koruma koşulu**nu (guard condition) sağlar. Sabit nokta, yalnızca $i$. argümanı argümanlara uygulanmış bir kurucu olduğunda, $f$ yerine sabit noktanın konduğu gövdesine adım atar.
:::

Her an açılabilen bir sabit nokta, korumalı olsa bile, sonsuza dek açılırdı. Bu kısıtlamayla her açılımı bir kurucu üzerinde bir `match` izler ve sonuçtaki özyinelemeli çağrılar o kurucunun parçaları üzerindedir. @fig:cic-guard içinde testi geçen bir sabit nokta ile geçemeyen bir sabit nokta görülür.

::: figure fig:cic-guard {fig=f7-cic-guard width=1.0}
`nat` üzerinde iki sabit nokta. Üstte `add`, kendini `k` üzerinde çağırır; `k`, `m` üzerindeki `match` tarafından `S k` dalında bağlanır, bu yüzden çağrı korumayı geçer. Altta `f`, kendini `S k` üzerinde çağırır; bu `m`'nin bir parçası değildir ve çekirdek onu reddeder. Koruma olmasaydı `f 1` sonsuza dek açılırdı.
:::

::: proposition prop:cic-recursor-guard (Özyineleyiciler ve korumalı sabit noktalar) {lean="none: the terms in Lean have no fixpoints and no match"}
1. İndisi olmayan her kabul edilebilir $T$ tümevarımsal tipi için, $T.\mathrm{rec}$ korumalı bir sabit nokta ve bir `match` ile tanımlanabilir ve onun ι-kuralları çevrimle geçerlidir.
2. Tersine, Giménez'in koruma koşulunu sağlayan her sabit nokta özyineleyicilerle yazılabilir [@gimenez1995].
:::

::: proof
Madde 1. Şunu alalım:
$$ R = \lambda \vec{p}\,M\,\vec{f}.\,\mathrm{fix}\,r\,(t : T\,\vec{p}) : M\,t := \mathrm{match}\,t\,\mathrm{with}\,\big(c_j\,\vec{a} \Rightarrow f_j\,\vec{a}\,h_{l_1} \cdots h_{l_q}\big)_j, \qquad h_l = \lambda \vec{y}.\,r\,(a_l\,\vec{y}). $$
Her özyinelemeli çağrı $a_l\,\vec{y}$ üzerindedir. Bu, $t$ üzerindeki `match`'in bir dalında bir özyinelemeli argümana bağlanan ve argümanlara uygulanan bir değişkendir, bu yüzden sabit nokta korumalıdır. $c_j\,\vec{a}$ üzerinde sabit nokta gövdesine adım atar ve `match` $c_j$'nin dalını seçer. Bu, $h_l = \lambda \vec{y}.\,R\,\vec{p}\,M\,\vec{f}\,(a_l\,\vec{y})$ ile $f_j\,\vec{a}\,h_{l_1} \cdots h_{l_q}$ ifadesini verir. Bu ifade, @def:indt-recursor içindeki ι-kuralının sağ tarafıdır. Madde 2, [@gimenez1995] içindeki teoremdir; burada ispatsız ifade edilmiştir. Çevirisi, @prop:indt-compile içinde `brecOn`'un yaptığı gibi, argümanın bütün parçalarındaki değerlerin bir tablosunu kurar ve her özyinelemeli çağrıyı bu tablodan okur.
:::

Giménez ayrıca, Martin-Löf'ün tip teorisi için önerilen koruma koşullarının yapılar hesabı için yeterli olmadığını gösterdi ve onları değiştirdi [@gimenez1995]. İki yaklaşım da normalleşmeyi korur, ama farklı nedenlerle. Özyineleyici, sabit ι-kuralları olan bir sabittir, bu yüzden normalleşme ispatı Werner'in teoreminde olduğu gibi onu bir kez ele alır. Sabit nokta ise her seferinde yeni bir terimdir ve koruma, sözdizimi üzerinde bir testtir; bu yüzden bir biçimde geçen bir tanım, çevrimle eşit olan başka bir biçimde başarısız olabilir. Sabit noktalar iç içe örüntülere ve iç içe bir tip üzerinde `List.map` gibi başka fonksiyonlar üzerinden yapılan çağrılara izin verir. Özyineleyiciler çekirdeği küçük tutar ve ön yüzün `brecOn` ya da `WellFounded.fix` terimleri üretmesi gerekir. Lean, güvenilecek kısa bir kural listesi için bu seçimi yapar.
