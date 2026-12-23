---
title: Çözümler
source: content/F7-type-theory/04-cut-elimination/solutions.md
source_hash: "8159276b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cutel-sequents
1. Aksiyomun üzerinde iki kez $\mathrm{R}{\to}$: $p, q \Rightarrow p$ sekuenti $\mathrm{Ax}$ ile gelir, sonra $p \Rightarrow q \to p$ ve $\Rightarrow p \to (q \to p)$ sekuentleri $\mathrm{R}{\to}$ ile elde edilir.
2. $p \vee q$ üzerinde $\mathrm{L}{\vee}$, $\mathrm{R}{\vee}_1$ ve $\mathrm{R}{\vee}_2$. Yalnızca $\mathrm{L}{\vee}$ bir türetime götürür: öncülleri $p \Rightarrow q \vee p$ ve $q \Rightarrow q \vee p$, aksiyomların üzerinde sırasıyla $\mathrm{R}{\vee}_2$ ve $\mathrm{R}{\vee}_1$ ile elde edilir. $\mathrm{R}{\vee}_1$ kuralının $p \vee q \Rightarrow q$ öncülü türetilemez, çünkü onun tek kuralı $\mathrm{L}{\vee}$, $p \Rightarrow q$ ister. $p \vee q \Rightarrow p$ de aynı biçimde başarısız olur.
3. Hayır: sol taraflar farklı çoklu kümelerdir, birinde $p$'nin iki kopyası vardır. İkisi de türetilemez, çünkü her biri solda yalnızca $p$ kopyaları varken $\Rightarrow q$ ister ve hiçbir kural $p, \ldots, p \Rightarrow q$ ile bitmez.
:::

::: answer chk:cutel-structural
1. Türetimin her sekuentinin soluna $r$ eklenir. Kurallar ve yükseklik aynı kalır: $p \wedge q, r \Rightarrow q \wedge p$ sekuenti, $p, q, r \Rightarrow q \wedge p$ sekuentinden $\mathrm{L}{\wedge}$ ile, o da $p, q, r \Rightarrow q$ ve $p, q, r \Rightarrow p$ aksiyomlarından $\mathrm{R}{\wedge}$ ile gelir.
2. Türetim, $p \to q$ üzerinde $\mathrm{L}{\to}$ kuralıdır ve öncülleri $p \to q, p \Rightarrow p$ ile $p, q \Rightarrow q$ aksiyomlarıdır. 3. madde $p \to q$ yerine $q$ koyar ve sağ öncül olan $p, q \Rightarrow q$ sekuentini verir.
3. Daraltmanın $A = B \to D$ durumunda, sağ öncül $\Gamma, A, D \Rightarrow C$ içinde $D$ ile değiştirilmesi gereken bir $A$ kopyası vardır ve 3. madde bunu yapar. Sol öncül $A$'nın her iki kopyasını da korur, bu yüzden tümevarım hipotezi ona doğrudan uygulanır. Sol öncül için 3. maddenin bir biçimi, $\Gamma, A \to B \Rightarrow C$ sekuentinden $\Gamma, A \to B \Rightarrow A$ sekuentinin geldiğini söylerdi ve bu yanlıştır: $p \to q \Rightarrow p \to q$ türetilebilir, $p \to q \Rightarrow p$ ise türetilemez.
:::

::: answer chk:cutel-translation
1. Hiç kesme yapmaz. Terimdeki her eleme kuralının ana kısmı bir değişkendir: $x z$ içinde $x$ ve $y (x z)$ içinde $y$. $x z$ argümanı bir ana kısım değildir.
2. $x_1$ üzerinde $\mathrm{L}{\wedge}$; öncül terimi $\langle x_3, x_2 \rangle$, bağlamı $x_2 : p, x_3 : q$ ve $x_2$ yerine $\operatorname{fst} x_1$, $x_3$ yerine $\operatorname{snd} x_1$ konur: terim $\langle \operatorname{snd} x_1, \operatorname{fst} x_1 \rangle$ olur.
3. Sol öncülün kapalı terimi $N$, sağ öncülün $x : p \to p$ bağlamındaki terimi $P$ ise redeks $(\lambda x{:}p \to p.P) N$ olur.
:::

::: answer chk:cutel-hauptsatz
1. Durum 1, çünkü $d_1$ bir aksiyomla biter. O zaman kesme formülü $p$, $\Gamma$ içindedir ve kesme, sağ öncülde $p$'nin daraltılmasına dönüşür.
2. $\mathrm{R}{\vee}_2$ kuralının $\Gamma \Rightarrow q$ öncülü ile $\mathrm{L}{\vee}$ kuralının $\Gamma, q \Rightarrow C$ sağ öncülü arasında $q$ üzerinde bir kesme.
3. $10 \cdot 2^{11} - 9 = 20471$; `seq -growth 11` komutunun yazdırdığı değer budur.
:::

::: answer chk:cutel-consequences
1. Son kuralı, $\Rightarrow p$ ya da $\Rightarrow q$ öncüllü, $\vee$ için bir sağ kural olurdu. İkisi de türetilemez: sol taraf boştur, sağ taraf bir atomdur ve LJ'nin hiçbir kuralının böyle bir sonucu yoktur.
2. $q$. Sol parça $\mathrm{L}{\wedge}$ ile $q$ verir ve $q \Rightarrow q \vee r$ sekuenti $\mathrm{R}{\vee}_1$ ile gelir. $p \wedge q$ ile $q \vee r$ için ortak olan tek atom $q$'dur. Program da aynısını verir.
3. Alt formüller $p \to p$ ve $p$'dir, yani $s = 2$ ve sınır $2 \cdot 2^2 = 8$'dir. En düşük yüksekliğe sahip türetimin yüksekliği $2$'dir.
:::

::: answer chk:cutel-g4ip
1. $\mathrm{L}{\wedge}{\to}$; öncülü $p \to (q \to r), p, q \Rightarrow r$. Sonra iki kez $\mathrm{L}0{\to}$ ve bir aksiyom türetimi tamamlar.
2. $w((p \vee q) \to r) = (1 + 1 + 1) + 1 + 1 = 5$ ve $w(p \to r) = w(q \to r) = 3$. İkisi de $5$'ten küçüktür.
3. Her öncülün ağırlığı, $\prec$ sıralamasında sonucunkinden küçüktür ve $\prec$ kesin bir sıralamadır, bu yüzden bir dal üzerindeki ağırlıklar kesin olarak azalır. Eşit iki sekuentin ağırlığı aynıdır.
:::

::: answer chk:cutel-lk
1. $\mathrm{R}{\vee}$ kuralı $\Rightarrow p, \neg p$ verir, $\mathrm{R}{\to}$ kuralı $p \Rightarrow p, \bot$ verir ve bu bir aksiyomdur.
2. $p = 1$ ve $q = 0$. Arama $(p \to q) \to p$ üzerine $\mathrm{L}{\to}$ uygular: sol öncül $\Rightarrow q, p \to q$, $\mathrm{R}{\to}$ ile $p \Rightarrow q, q$ olur. Bu, aksiyomu olmayan bir atom sekuentidir ve atama $p$'yi doğru, $q$'yu yanlış yapar.
3. İspat, her kuralın tersinir olmasını ister; böylece bir öncülün çürütülmesi sonucun çürütülmesi olur ve başarısız bir arama çürüten bir atama verir. LJ'de $\mathrm{R}{\vee}_1$, $\mathrm{R}{\vee}_2$ kuralları ve $\mathrm{L}{\to}$ kuralının sol öncülü tersinir değildir. Bir sekuent her atamada sağlanıp yine de türetilemeyebilir; $\Rightarrow p \vee \neg p$ böyledir. LJ'de başarısız bir arama çürüten bir atama vermez. LJ için karşı modeller Bölüm 3'teki Kripke modelleridir.
:::

## Alıştırmalar

::: solution exr:cutel-swap
Son kural $(p \vee q) \wedge r$ üzerinde $\mathrm{L}{\wedge}$ ya da $\mathrm{R}{\wedge}$ olabilir. İkisi de türetimlere götürür. `seq -prove "(p ∨ q) ∧ r ⇒ r ∧ (q ∨ p)"` komutunun yazdırdığı türetim önce $\mathrm{L}{\wedge}$ kullanır:

```text
L∧   (p ∨ q) ∧ r ⇒ r ∧ (q ∨ p)
  L∨   p ∨ q, r ⇒ r ∧ (q ∨ p)
    R∧   r, p ⇒ r ∧ (q ∨ p)
      Ax   r, p ⇒ r
      R∨2  r, p ⇒ q ∨ p
        Ax   r, p ⇒ p
    R∧   r, q ⇒ r ∧ (q ∨ p)
      Ax   r, q ⇒ r
      R∨1  r, q ⇒ q ∨ p
        Ax   r, q ⇒ q
rules 10, sequents tried 11
```

$\mathrm{R}{\wedge}$ ile biten bir türetimin öncülleri şunlardır: bir aksiyomun üzerinde $\mathrm{L}{\wedge}$ ile gelen $(p \vee q) \wedge r \Rightarrow r$ ve yukarıdaki gibi $\mathrm{L}{\wedge}$ ve $\mathrm{L}{\vee}$ ile gelen $(p \vee q) \wedge r \Rightarrow q \vee p$.
:::

::: solution exr:cutel-last-rule
1. $p \wedge q$ üzerinde $\mathrm{L}{\wedge}$, $\mathrm{R}{\vee}_1$ ve $\mathrm{R}{\vee}_2$. Üçü de bir türetimi bitirebilir: örneğin $p, q \Rightarrow p$ aksiyomunun üzerinde $\mathrm{L}{\wedge}$, onun üzerinde $\mathrm{R}{\vee}_1$.
2. Yalnızca $p \to q$ üzerinde $\mathrm{L}{\to}$. Aksiyom solda $q$ ister. Bir türetimi bitirir; öncülleri $p \to q, p \Rightarrow p$ ve $p, q \Rightarrow q$ aksiyomlarıdır.
3. $\mathrm{L}{\bot}$ ve $\mathrm{R}{\wedge}$. İkisi de türetimi bitirir: $\mathrm{L}{\bot}$ hemen, $\mathrm{R}{\wedge}$ ise her öncül için $\mathrm{L}{\bot}$ ile.
:::

::: solution exr:cutel-cut-formula
Terim, fonksiyonu $\lambda x{:}p \to p.x$ bir değişken olmayan bir uygulamadır. Bu yüzden çeviri önce fonksiyonun tipini ispatlar ve onu kesmeyle ekler. Kesme formülü bu tiptir: $(p \to p) \to p \to p$. Türetimde $13$ kural vardır. Kesmenin kaldırılması $(\lambda x{:}p \to p.x)(\lambda y{:}p.y) \to_\beta \lambda y{:}p.y$ adımına karşılık gelir. Program `cut on (p → p) → p → p: premises of 5 and 7 rules, 13 steps, 2 rules after` çıktısını verir ve kesmesiz türetimin terimi $\lambda x_1{:}p.x_1$ olur; bu, değişkenin adı farkıyla indirgenmiş terimdir.
:::

::: solution exr:cutel-translate
İki soyutlama iki kez $\mathrm{R}{\to}$ verir. $x\,(\operatorname{snd} y)$ uygulamasının ana kısmı $x$ değişkenidir, bu yüzden $q \to r$ üzerinde $\mathrm{L}{\to}$ olur. Sol öncülü $\operatorname{snd} y$ argümanını ispatlar; onun ana kısmı $y$ değişkenidir, bu yüzden bir aksiyomun üzerinde, $p \wedge q$ formülünde işleyen $\mathrm{L}{\wedge}$ olur. Kesme yoktur. `seq -cut` şunu yazdırır:

```text
R→   ⇒ (q → r) → p ∧ q → r
  R→   q → r ⇒ p ∧ q → r
    L→   q → r, p ∧ q ⇒ r
      L∧   q → r, p ∧ q ⇒ q
        Ax   q → r, p, q ⇒ q
      Ax   p ∧ q, r ⇒ r
rules 6, cuts 0
```

ve $\lambda x_1{:}q \to r.\lambda x_2{:}p \wedge q.x_1\,(\operatorname{snd} x_2)$ terimini geri okur; bu, değişken adları farkıyla aynı terimdir.
:::

::: solution exr:cutel-eliminate-hand
Adım 1: sol öncül $\mathrm{R}{\wedge}$ ile, sağ öncül $p \wedge p$ üzerinde $\mathrm{L}{\wedge}$ ile biter, bu yüzden Durum 3 uygulanır. Kesme, $p, p \Rightarrow p$ ($\mathrm{R}{\wedge}$ kuralının $p$ ile zayıflatılmış ilk öncülü) ile $\mathrm{L}{\wedge}$ kuralının $p, p, p \Rightarrow p$ öncülü arasında $p$ üzerinde bir kesmeye, sonra $\mathrm{R}{\wedge}$ kuralının ikinci öncülü $p \Rightarrow p$ ile sonuç arasında $p$ üzerinde bir kesmeye dönüşür.

Adım 2: ilk yeni kesmenin solunda bir aksiyom vardır, Durum 1. Bu, $p, p, p \Rightarrow p$ içinde $p$'nin daraltılmasına dönüşür ve $p, p \Rightarrow p$ aksiyomunu verir.

Adım 3: ikinci kesmenin solunda $p \Rightarrow p$ aksiyomu vardır, yine Durum 1, ve daraltma $p \Rightarrow p$ aksiyomunu verir.

Üç adım geriye tek kural bırakır. Altındaki $\mathrm{R}{\to}$ ile birlikte türetim, $p \Rightarrow p$ aksiyomunun üzerinde $\mathrm{R}{\to}$ olur ve terimi $\lambda x_1{:}p.x_1$'dir. Program `cut on p ∧ p: premises of 3 and 2 rules, 3 steps, 1 rules after` yazdırır.
:::

::: solution exr:cutel-not-invertible
1. $(p \to q) \to r \Rightarrow (p \to q) \to r$ sekuentini alın. G4ip'te türetilebilir. `seq -prove` şunu verir:

```text
R→   (p → q) → r ⇒ (p → q) → r
  L→→  (p → q) → r, p → q ⇒ r
    R→   p → q, q → r ⇒ p → q
      L0→  p → q, q → r, p ⇒ q
        Ax   q → r, p, q ⇒ q
    Ax   p → q, r ⇒ r
rules 6, sequents tried 6
```

$\mathrm{L}{\to}{\to}$ kuralı, $(p \to q) \to r$ üzerinde sonuç sekuentinin kendisine uygulanabilir; sol öncülü $q \to r \Rightarrow p \to q$ olur. `seq -prove "q → r ⇒ p → q"` türetim bulamaz ve başarısız dal $q \to r \Rightarrow p \to q$, $q \to r, p \Rightarrow q$ olur.

2. Algoritma $\mathrm{R}{\to}$ kuralını $\mathrm{L}{\to}{\to}$ kuralından önce uygular, çünkü $\mathrm{R}{\to}$ tersinirdir. Ondan sonra $p \to q$ solda olur ve $\mathrm{L}{\to}{\to}$ kuralının sol öncülü türetilebilir.
:::

::: solution exr:cutel-interpolant
1. $q$. Sol parça $p$ ve $p \to q$ verir, yani $q$ verir. $q$ ile sağ parça $r \wedge s$ verir ve böylece $r$ verir. $p \wedge (p \to q)$ ile $q \to r \wedge s$, $r$ için ortak atomlar yalnızca $q$'dur.
2. @chk:cutel-consequences içindeki gibi $q$.
3. Sekuent türetilebilirdir, bu yüzden teorem bir ara formül verir. Atomları hem $p$ içinde hem de $q \to q$ içinde bulunmalıdır ve böyle bir atom yoktur. $\top$ formülü bir ara formüldür: $p \Rightarrow \top$ ve $\top \Rightarrow q \to q$ türetilebilirdir.
:::

::: solution exr:cutel-de-morgan
İspatlayıcı ilk üçünü sırasıyla $9$, $8$ ve $10$ kuralla türetir ve $\neg(p \wedge q) \to \neg p \vee \neg q$ üzerinde başarısız olur:

```text
no derivation, 8 sequents tried; a failed branch:
0  ⇒ ¬(p ∧ q) → ¬p ∨ ¬q
1  ¬(p ∧ q) ⇒ ¬p ∨ ¬q
2  p → ¬q ⇒ ¬p ∨ ¬q
3  p → ¬q ⇒ ¬p
4  p → ¬q, p ⇒ ⊥
5  p, ¬q ⇒ ⊥
```

$\mathrm{L}{\wedge}{\to}$ kuralı $\neg(p \wedge q)$ formülünü $p \to \neg q$ yapar, sonra arama tikel evetlemenin bir tarafını seçmek zorundadır. $\neg p$ dalı, $p$ ve $\neg q$ içinden $\bot$ ister ve bu $q$ olmadan mümkün değildir. $\neg q$ dalı da aynı biçimde başarısız olur. Başarısızlık disjonksiyon özelliğini yansıtır: bir ispat, yalnızca $\neg(p \wedge q)$ elindeyken $\neg p$ ile $\neg q$ içinden hangisinin geçerli olduğuna karar vermek zorunda kalırdı. Kökünde hiçbir şeyin geçerli olmadığı ve üstünde biri $p$'li, biri $q$'lu iki dünya bulunan Bölüm 3'teki bir Kripke modeli yasayı çürütür. LK'de `seq -lk` bunu türetir:

```text
R→   ⇒ ¬(p ∧ q) → ¬p ∨ ¬q
  L→   ¬(p ∧ q) ⇒ ¬p ∨ ¬q
    R∨   ⇒ ¬p ∨ ¬q, p ∧ q
      R∧   ⇒ p ∧ q, ¬p, ¬q
        R→   ⇒ ¬p, ¬q, p
          Ax   p ⇒ ¬q, p, ⊥
        R→   ⇒ ¬p, ¬q, q
          R→   p ⇒ ¬q, q, ⊥
            Ax   p, q ⇒ q, ⊥, ⊥
    L⊥   ⊥ ⇒ ¬p ∨ ¬q
```

Her satır, kendi kuralının sonucunu gösterir; formüller programın tuttuğu sırayla yazılmıştır.
:::

::: solution exr:cutel-growth-g4ip
`seq -growth 12` şu sütunu verir: $1$, $9$, $27$, $75$, $195$, $483$, $1155$, $2691$, $6147$, $13827$, $30723$, $67587$, $147459$. $(g_n - 3)/2^n = 3n$ bölümleri şunu düşündürür:
$$ g_n = 3n \cdot 2^n + 3 \qquad (n \geq 1), $$
ve bu, $1$'den $12$'ye kadar her $n$ için geçerlidir: örneğin $g_{12} = 36 \cdot 4096 + 3 = 147459$. Türetimin tek bir aksiyom olduğu $n = 0$ için geçerli değildir. $g_n / (10 \cdot 2^n - 9)$ oranı $3n/10$ gibi sonsuza ıraksar. Yani ispatlayıcının türetimleri, @prop:cutel-growth içindeki kesmesiz türetimlerden $n$ ile büyüyen bir çarpanla daha büyüktür. Bu, tek bir ispatlayıcının tek bir ailedeki ölçümüdür. Formülü ispatlamıyoruz.
:::

::: solution exr:cutel-lean-term
```lean
import Mathlib.Tactic.ITauto

theorem f16 (A : Prop) : ¬¬(¬¬A → A) := by itauto
#print axioms f16  -- does not depend on any axioms

theorem f16term (A : Prop) : ¬¬(¬¬A → A) :=
  fun h => h (fun nna => (nna (fun a => h (fun _ => a))).elim)
#print axioms f16term  -- does not depend on any axioms
```

Terimde $h$, $\neg\neg A \to A$ önermesini çürütür. $\bot$'ye ulaşmak için $h$'yi, $nna : \neg\neg A$ alıp $A$'nın bir ispatını veren bir fonksiyona uygularız. Bu ispat $nna$'yı $A$'nın bir çürütmesine uygular: $a : A$ verildiğinde, $a$'ya giden sabit fonksiyon $\neg\neg A \to A$ önermesinin bir ispatıdır ve $h$ onu çürütür. Sonuç $\bot$'nin bir ispatıdır ve `.elim` onu $A$'nın bir ispatına çevirir.

20\. formülde `itauto`, `itauto failed` iletisi ve `h0 : (A → B) → B, h1 : B → A ⊢ A` hedefiyle başarısız olur. Formülün sezgici bir ispatı yoktur: bunu @sec:cutel-g4ip kısmındaki tabloyla birlikte @prop:cutel-g4ip-equivalent ya da Bölüm 3'teki bir Kripke karşı modeli gösterir. Formül klasik bir totolojidir ve `seq -lk` onu türetir.
:::

::: solution exr:cutel-lk-tautology
1. $\mathrm{R}{\vee}$ kuralı $\Rightarrow p \to q, q \to p$ verir. $p \to q$ üzerinde $\mathrm{R}{\to}$ kuralı $p \Rightarrow q, q \to p$ verir ve $q \to p$ üzerinde $\mathrm{R}{\to}$ kuralı bir aksiyom olan $p, q \Rightarrow q, p$ verir. `seq -lk` aynı dört kuralı yazdırır.
2. LJ, $\Rightarrow (p \to q) \vee (q \to p)$ sekuentini türetseydi, @prop:cutel-disjunction gereğince $\Rightarrow p \to q$ ya da $\Rightarrow q \to p$ sekuentini türetirdi. $p = 1$, $q = 0$ ataması birincisini, $p = 0$, $q = 1$ ataması ikincisini çürütür. Ama LJ yalnızca her atamada sağlanan sekuentleri türetir, çünkü LJ'nin her kuralı, bir atamada sağlanan öncüllerden o atamada sağlanan bir sonuç çıkarır. Yani LJ formülü türetmez. `seq -prove` onun üzerinde $\Rightarrow (p \to q) \vee (q \to p)$, $\Rightarrow p \to q$, $p \Rightarrow q$ dalıyla başarısız olur.
:::

::: solution exr:cutel-admissible-proof
1. Her madde, 1. maddedeki gibi, verilen $d$ türetiminin $h$ yüksekliği üzerinden tümevarımla yapılır. $d$'nin son kuralı söz konusu formül üzerinde işlemiyorsa, her öncül onu aynı yerde içerir (bir sol kural yalnızca esas formülünü kaldırır ve $\mathrm{L}{\to}$ kuralının sol öncülü hiçbir şey kaldırmaz; bir sağ kural sol tarafı korur). Bu yüzden tümevarım hipotezi öncüllere uygulanır ve aynı kural işi bitirir. Atomu ya da $\bot$'si söz konusu formül olmayan bir aksiyom ya da $\mathrm{L}{\bot}$, aksiyom ya da $\mathrm{L}{\bot}$ olarak kalır. Yeni durumlar:

   - 2\. madde: son kural $A \vee B$ üzerinde $\mathrm{L}{\vee}$ ise, öncülleri istenen iki sekuenttir.
   - 3\. madde: son kural $A \to B$ üzerinde $\mathrm{L}{\to}$ ise, sağ öncülü $\Gamma, B \Rightarrow C$ olur.
   - 4\. madde: son kural $\mathrm{R}{\to}$ ise, öncülü $\Gamma, A \Rightarrow B$ olur. Bir sol kural ise, tümevarım hipotezini sağında $A \to B$ bulunan öncüllere uygulayın. $\mathrm{L}{\to}$ kuralının sol öncülü için bunun yerine onu $A$ ile zayıflatın (@lem:cutel-weaken). Son kural bir aksiyom olamaz; $\mathrm{L}{\bot}$ ise yeni sekuentle $\mathrm{L}{\bot}$ alın.
   - 5\. madde: son kural $\mathrm{R}{\wedge}$ ise, öncülleri iki sekuenttir. Bir sol kural 4. maddedeki gibi gider, zayıflatma gerekmez. Son kural bir aksiyom olamaz; $\mathrm{L}{\bot}$ ise yeni sağ tarafla $\mathrm{L}{\bot}$ alın.

   Her durumda yeni türetim $d$'den yüksek değildir.
2. Son kural, $\Gamma = \Gamma', E \to F$ olmak üzere $\Gamma$ içindeki bir $E \to F$ formülü üzerinde $\mathrm{L}{\to}$ ise, öncülleri $\Gamma, A, A \Rightarrow E$ ve $\Gamma', F, A, A \Rightarrow C$ olur ve ikisinin de yüksekliği $h$'den küçüktür. Tümevarım hipotezi $\Gamma, A \Rightarrow E$ ve $\Gamma', F, A \Rightarrow C$ verir ve $\mathrm{L}{\to}$ kuralı $\Gamma, A \Rightarrow C$ verir. Son kural, $C = E \to F$ iken $\mathrm{R}{\to}$ ise, öncülü $\Gamma, A, A, E \Rightarrow F$ olur. Tümevarım hipotezi $\Gamma, A, E \Rightarrow F$ verir ve $\mathrm{R}{\to}$ kuralı $\Gamma, A \Rightarrow C$ verir.
3. LJ'de bir sekuentin sağ tarafı tek bir formüldür. Sağda zayıflatma iki formül yapardı ve sağda bir daraltmanın daraltılacak iki kopyası yoktur.
:::

::: solution exr:cutel-hauptsatz-cases
1. $d_1$, $\Gamma = \Gamma', A \to B$ olmak üzere $A \to B$ üzerinde $\mathrm{L}{\to}$ ile biter; öncülleri $\Gamma \Rightarrow A$ ve $\Gamma', B \Rightarrow D$ sekuentlerini türetir. @prop:cutel-inversion içindeki 3. madde, $\Gamma', A \to B, D \Rightarrow C$ sekuentinin türetimi olan $d_2$'yi, $\Gamma', B, D \Rightarrow C$ sekuentinin daha yüksek olmayan bir $d_2'$ türetimine çevirir. $d_1$'in sağ öncülü ile $d_2'$ arasında $D$ üzerinde bir kesme $\Gamma', B \Rightarrow C$ verir. Kesme formülü aynıdır ve yüksekliklerin toplamı daha küçüktür, çünkü öncül $d_1$'den alçaktır ve $d_2'$, $d_2$'den yüksek değildir. Sonra $d_1$'in değiştirilmemiş sol öncülü $\Gamma \Rightarrow A$ ile $\mathrm{L}{\to}$ kuralı $\Gamma \Rightarrow C$ verir.
2. $d_1$, $D$ için bir sağ kuralla biter ve $d_2$, $\Gamma = \Gamma', E \to F$ içindeki $E \to F$ üzerinde $\mathrm{L}{\to}$ ile biter. Öncülleri $\Gamma, D \Rightarrow E$ ve $\Gamma', F, D \Rightarrow C$ sekuentlerini türetir. $d_1$ ile birincisi arasında $D$ üzerinde bir kesme $\Gamma \Rightarrow E$ verir. @prop:cutel-inversion içindeki 3. madde $d_1$'i, daha yüksek olmayan bir $\Gamma', F \Rightarrow D$ türetimine çevirir ve ikinci öncülle $D$ üzerinde bir kesme $\Gamma', F \Rightarrow C$ verir. Her iki kesmede de formül $D$'dir ve sağ öncül $d_2$'den alçaktır. Sonra $E \to F$ üzerinde $\mathrm{L}{\to}$ kuralı $\Gamma \Rightarrow C$ verir.
3. $d_1$, $\Gamma \Rightarrow A$ ya da $\Gamma \Rightarrow B$ sekuentinden $\mathrm{R}{\vee}_1$ ya da $\mathrm{R}{\vee}_2$ ile biter ve $d_2$, $A \vee B$ üzerinde $\mathrm{L}{\vee}$ ile biter; öncülleri $\Gamma, A \Rightarrow C$ ve $\Gamma, B \Rightarrow C$'dir. $\mathrm{R}{\vee}_1$ için, $\Gamma \Rightarrow A$ ile $\Gamma, A \Rightarrow C$ arasında $A$ üzerinde bir kesme $\Gamma \Rightarrow C$ verir ve $|A| < |A \vee B|$ olur. $\Gamma, B \Rightarrow C$ öncülü kullanılmaz. $\mathrm{R}{\vee}_2$ aynıdır, yalnızca $B$ ile.
:::

::: solution exr:cutel-interpolation-proof
1. 2\. parçada $A \vee B$ üzerinde $\mathrm{L}{\vee}$: öncüller, 2. parçada $A$ ve $B$ ile, $I_1$ ve $I_2$ verir; $I_1$'in atomları hem $\Gamma_1$ hem de $\Gamma_2', A, C$ içinde, $I_2$'nin atomları ise hem $\Gamma_1$ hem de $\Gamma_2', B, C$ içinde bulunur. Böylece $I_1 \wedge I_2$ formülünün atomları $\Gamma_1$ ve $\Gamma_2', A \vee B, C$ içinde bulunur. 2. parçada $A \to B$ üzerinde $\mathrm{L}{\to}$: $J$ formülünün atomları $\Gamma_1$ ve $\Gamma_2, A$ içindedir ve $A$, $\Gamma_2$ içindeki $A \to B$ içinde bulunur. $K$ formülünün atomları $\Gamma_1$ ve $\Gamma_2', B, C$ içindedir ve $B$, $A \to B$ içinde bulunur. Böylece $J \wedge K$ formülünün atomları $\Gamma_1$ ve $\Gamma_2, C$ içinde bulunur.
2. Aynı bölmeyle, sol öncül $\Gamma_1 \Rightarrow J$ ve $\Gamma_2, J \Rightarrow A$ olacak biçimde bir $J$ verirdi. $J$'nin atomları $\Gamma_2, A$ içinde bulunurdu, ama $A$ 1. parçadan geldiği için $J$, $\Gamma_2, C$ içinde olmayan atomlara sahip olabilirdi. Ayrıca $A \to B$ formülü 1. parçadadır, bu yüzden $\Gamma_2, J \Rightarrow A$ sekuenti 2. parça tarafında işe yaramaz; 2. parça $A \to B$ üzerine $\mathrm{L}{\to}$ uygulayamaz.
3. $I$, $A \mid \; \Rightarrow B$ için bir ara formül olsun. Atomu yoktur. $I$ üzerinde tümevarımla, $\bot$'den $\wedge$, $\vee$ ve $\to$ ile kurulan her formül LJ'de $\bot$'ye ya da $\top$'a denktir: örneğin $\top \to \bot$, $\bot$'ye ve $\bot \to D$, $\top$'a denktir. $I$, $\bot$'ye denkse, $A \Rightarrow I$ ve bir kesme $A \Rightarrow \bot$ verir. $I$, $\top$'a denkse, $\Rightarrow I$ ve $I \Rightarrow B$ ile bir kesme $\Rightarrow B$ verir. @thm:cutel-hauptsatz gereğince kesmeler kaldırılabilir.
:::

::: solution exr:cutel-g4ip-terminates
1. $\mathrm{L}{\wedge}{\to}$. Yeni ağırlıkla $w((A \wedge B) \to E) = w(A) + w(B) + w(E) + 2 = w(A \to (B \to E))$ olur, yani öncülün ağırlığı sonucunkiyle aynıdır. Diğer kurallar hâlâ azalandır.
2. $\mathrm{L}{\vee}{\to}$ altında toplam $w(A) + w(B) + w(E) + 2$ değerinden $w(A) + w(B) + 2w(E) + 2$ değerine geçer ve $w(E) \geq 1$ olduğundan bu daha büyüktür. Yani toplam azalan bir ölçü değildir, ama her yeni formül kaldırılandan daha hafiftir ve çoklu küme sıralaması bunu görür.
3. $(p \to q) \to p$ üzerinde $\mathrm{L}{\to}$ kuralı, aynı sekuente uygulandığında $(p \to q) \to p \Rightarrow p \to q$ sol öncülüne sahiptir; bu yüzden öncül ile sonuç eşittir ve ağırlıkları da eşittir.
:::

::: solution exr:cutel-gentzen1935
1. $d_2$, $\Gamma, D, D \Rightarrow C$ sekuentinden $\Gamma, D \Rightarrow C$ sekuentine bir daraltmayla bitsin. Kesmeyi yukarı itmek için $d_1$'i ($D$ ile zayıflatılmış olarak) öncülle kesin. Bu, daha alçak bir sağ öncülle $\Gamma, D \Rightarrow C$ verir. Ama $D$'nin bir kopyası hâlâ oradadır ve $d_1$ ile bu sonuç arasında ikinci bir kesme gerekir. Onun sağ öncülü, ilk kesme elemesinin çıktısıdır ve bu çıktının yüksekliği $d_2$'ninkiyle sınırlı değildir. Bu yüzden $(|D|, h(d_1) + h(d_2))$ ikilisi azalmak zorunda değildir.
2. Bir mix, sağ öncülden $D$'nin bütün kopyalarını bir kerede kaldırır. $d_1$ ile $\Gamma, D, D \Rightarrow C$ arasındaki bir mix, $d_1$ ile $\Gamma, D \Rightarrow C$ arasındaki bir mix ile aynı sonucu verir ve sağ öncül daha alçaktır. İkinci bir adım gerekmez.
3. Bir kesme, bir mix ve ardından gelen zayıflatmalardır: zayıflatmalar, mix'in kaldırdığı $D$ kopyalarından kesmenin kaldırdığı tek kopyanın dışındakileri geri koyar. Bir mix ise $D$ kopyalarını bire indiren bir daraltma dizisi ve ardından bir kesmedir.
4. Yüksekliği koruyan daraltma, @thm:cutel-admissible. Bizim LJ'mizde daraltma kuralı yoktur, bu yüzden 1. maddenin durumu ortaya çıkmaz. @lem:cutel-cut ispatı $D$'nin iki kopyasıyla karşılaştığında, aksiyomlu Durum 1'de, bu kopyaları teorem aracılığıyla daraltır.
:::

::: solution exr:cutel-dyckhoff1992
1. Bir sekuentin bağlaçlarını, her iki tarafta, sayın. LJ$^-$ kurallarının her birinin öncüllerinde sonuçtakinden daha az bağlaç vardır. Sağ kurallar ile $\mathrm{L}{\wedge}$, $\mathrm{L}{\vee}$ bir bağlaç kaldırır; yeni kural ise sol öncülde $A \to B$ ile $C$ yerine $A$ koyar ve sağ öncülde $A \to B$ yerine $B$ koyar. Böylece her dalın uzunluğu en çok son sekuentin bağlaç sayısı kadardır ve arama durur.
2. $\Rightarrow \neg\neg(p \vee \neg p)$ türetimi, sol taraf boş olduğu için $\mathrm{R}{\to}$ ile bitmelidir; yani $\neg(p \vee \neg p) \Rightarrow \bot$ gerekir. Bunun tek kuralı, $(p \vee \neg p) \to \bot$ üzerindeki yeni kuraldır ve sol öncülü $\Rightarrow p \vee \neg p$ olur. Bu da hiçbir kuralın vermediği $\Rightarrow p$ ya da onun için $p \Rightarrow \bot$ isteyen $\Rightarrow \neg p$ ister; $p \Rightarrow \bot$ sekuentini de hiçbir kural vermez. Yani LJ$^-$ bu sekuenti türetmez. LJ türetir, çünkü formülün Bölüm 3'te kapalı bir terimi vardır ve @thm:cutel-translation uygulanır.
3. `seq -prove "¬¬(p ∨ ¬p)"` şunu verir:

```text
R→   ⇒ ¬¬(p ∨ ¬p)
  L∨→  ¬(p ∨ ¬p) ⇒ ⊥
    L→→  ¬p, ¬¬p ⇒ ⊥
      R→   ¬p, ⊥ → ⊥ ⇒ ¬p
        L0→  ¬p, ⊥ → ⊥, p ⇒ ⊥
          L⊥   ⊥ → ⊥, p, ⊥ ⇒ ⊥
      L⊥   ¬p, ⊥ ⇒ ⊥
rules 7, sequents tried 7
```

LJ'de ispat $\neg(p \vee \neg p)$ formülünü iki kez kullanır: bir kez $\neg p$'yi çürütmek için, bir kez de içeride, $p$ üzerinde. G4ip'te $\mathrm{L}{\vee}{\to}$ kuralı $\neg(p \vee \neg p)$ formülünü $\neg p$ ve $\neg\neg p$ olarak böler ve her biri bir kez kullanılır: $\mathrm{L}{\to}{\to}$ kuralı $\neg\neg p$'yi, $\mathrm{L}0{\to}$ kuralı ise $p$ üzerinde $\neg p$'yi kullanır. Yani $\mathrm{L}{\vee}{\to}$, ikinci kullanımın işini yapar.
:::
