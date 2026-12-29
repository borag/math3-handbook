---
title: Çözümler
source: content/F13-proof-theory/02-cuts-and-herbrand/solutions.md
source_hash: "bf867cdb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:focl-opening
1. Durumlar, $c = \sqrt 2^{\sqrt 2}$'nin rasyonel olması ve $c$'nin irrasyonel olmasıdır. Formül $Q(p(s, s))$'dir.
2. $c, f(c)$ listesi yeter: $P(c) \to P(f(c))$ yanlışsa $P(f(c))$ yanlıştır ve $P(f(c)) \to P(f(f(c)))$ doğrudur. Tek bir $t$ terimi yetmez, çünkü $P$, $t$ için sağlanıp $f(t)$ için sağlanmayabilir.
3. İki elemanlı bir yapı alın. $c$ ve $f$'nin bütün değerleri birinci eleman olsun ve $P$ yalnızca ikincisi için sağlansın. Her kapalı terimin değeri birinci elemandır.
:::

::: answer chk:focl-calculus
1. Rankı 3 olan $\forall x \, \exists y \, (\neg R(x, y) \wedge P(y))$.
2. Birincisi bir aksiyomdur: $c \neq d$'den $c \sim d$ elde ederiz ve o zaman $P(c)$ ile $\neg P(d)$, @lem:focl-axioms lemmasının 3. maddesindeki gibi bir çifttir. İkincisi değildir: $P$'nin $c$ için sağlanmadığı, $d$ için sağlandığı bir yapı alın.
3. Öncül, öbür formüller değişmezken $y$'nin her değeri için geçerli olmalıdır. Koşul olmasaydı $\neg P(y), P(y)$ aksiyomu $\neg P(y), \forall x \, P(x)$'i verirdi. Bu ise $P$ yalnızca $y$'nin değeri için sağlanıyorsa yanlıştır.
4. $A \vee B$ sekuenti, parçalardan birinin doğru olduğunu söyler, hangisinin olduğunu söylemez. Örneğin $P \vee \neg P$ türetilebilir, ama ne $P$ ne $\neg P$ türetilebilir.
:::

::: answer chk:focl-elimination
1. Kesme rankı 3'tür, dolayısıyla sınır $2_3(3)$'tür. Bu, $2$'nin $2^{2^3} = 256$ kuvveti, yani $2^{256}$'dır.
2. Kesme formülünün rankı $\rho$'dan küçüktür ve önerme böyle kesmelere izin verir.
3. O yanda kesme formülünün bir adımı bir parçayı ya da bir terimi adlandırır ve öbür yan ona uyan öncülü terslenmeyle verebilir. Öbür yanda adım bir parçayı ya da bir özdeğişkeni adlandırırdı, ama $\exists$ yanının terslenmesi yoktur.
4. İçinde bir kesme vardır. @cor:focl-subformula gereğince, niceleyicisiz bir sekuentin kesmesiz bir türetiminde niceleyici yoktur ve $Q$ da orada geçmezdi.
:::

::: answer chk:focl-herbrand
1. $(P(c) \to P(c) \wedge P(d)) \vee (P(d) \to P(c) \wedge P(d))$. İki üye de yanlış olsaydı $P(c)$ ve $P(d)$, dolayısıyla $P(c) \wedge P(d)$ doğru olurdu. İki üyeye ihtiyacı vardır: Yalnızca $c$ terimi için, $P$ $c$'de sağlansın, $d$'de sağlanmasın. Yalnızca $d$ için ikisinin yerlerini değiştirin.
2. @lem:focl-instances kesmelerle yanlıştır. $A(\vec t\,)$ formülü niceleyicili bir lemmadan ispatlanabilir ve o zaman yardımcı formüller yetmez.
3. Serbest değişkenlerin yerine bir sabit koyar ve hiç örneği yoksa $A$'nın bir örneğini ekler.
4. Aksiyomun $R(c, f(c))$ örneğiyle $f(c)$ terimini.
:::

::: answer chk:focl-skolem
1. Yeni bir $a$ sabiti ve yeni bir $f$ sembolüyle $\exists y \, \exists w \, R(a, y, f(y), w)$.
2. $a$'nın adımı önce gelirdi, oysa o sırada $a$ değişkeni $D(a) \to D(b)$'de serbesttir. Özdeğişken koşulu sağlanmaz.
3. Skolem aksiyomu bir koşullu önermedir ve o zaman sol yanı yanlıştır.
4. Aksiyomları prenex olan teoriler ve $\psi$ prenex cümleleri için, ikisi de $=$ içermiyorsa ve aksiyomların yerini Skolem biçimleri alıyorsa böyle bir ispat vardır.
:::

::: answer chk:focl-midsequent
1. $D(c) \to D(a), \ D(a) \to D(b)$.
2. $F_i$ formülü daha sonraki bir adımın yardımcı formülü olur, bu yüzden o adımdan önce orada bulunmalıdır. $S_i$'nin özdeğişkeni için koşul, daha sonraki hiçbir adımın $S_i$'nin üstünde durmamasını gerektirir.
3. Evet, $\Gamma$'nın niceleyicisiz her formülünü.
:::

::: answer chk:focl-interpolation
1. $\neg A, B$, $\exists x \, \neg P(x), \ \exists x \, P(x) \vee R$'dir. Sondan yukarı doğru: solda $a$ ile vardır, veya, sağda $a$ ile vardır, $\neg P(a) \mid P(a)$ aksiyomu. Aksiyomdan aşağı doğru $C$ önce $P(a)$, sonra, $a$ sağda yok olduğundan, $\exists x \, P(x)$'tir. Ara formül $\exists x \, P(x)$'tir. İki $\exists$ adımının öbür sırasında $\forall x \, P(x)$ olur.
2. Yalnızca $\top$ ve $\bot$'den kurulan, bağıntı sembolü içermeyen formülleri. Böyle bir formül $\top$'ye ya da $\bot$'ye denktir. Birinci durumda $B$, ikinci durumda $\neg A$ türetilebilir.
3. $\exists$ durumu. $f$, $\Delta$'da olmadığı hâlde $f(z')$ terimi $C_0$'da bulunabilir. $z'$ için bir niceleyici $f$'yi kaldırmaz.
:::

::: answer chk:focl-lower-bound
1. $z_2 = 2^0 = 1$, $z_1 = 2^1 = 2$ and $z_0 = 2^2 = 4$.
2. O zaman $T$ ne olursa olsun $C_k$'nin doğru sayılı bütün örnekleri doğru olurdu ve $T$ hakkında hiçbir şey öğrenmezdik. Koşulla birlikte $C_k$'nin doğruluğu $2_k$'nin altındaki bütün noktaları ister.
3. Rank 14'tür, dolayısıyla kesme rankı 15, sınır da $2_{15}(33)$'tür. Program 104 yüksekliğini buldu.
:::

::: answer chk:focl-computing
1. Örneğin `Weaken(e.Prem[0], s.Plus(b, nc))` ifadesinde. Öncül `nc` esas formülünü içerebilir ya da içermeyebilir ve `b` zaten `s` içinde olabilir. Bir küme için `Plus` bütün bu durumlarda doğru sekuenti verir.
2. İkinci adımda her zaman yeni $f(f(\dots c))$ terimleri vardır. Yöntem yalnızca geçerli bir liste arar, hiçbir zaman listenin bulunmamasının bir nedenini aramaz.
3. @lem:focl-reduction. İspatı bir tümevarımdır, dolayısıyla `Reduce` sona erer ve `Lower` fonksiyonunun her çağrısında en büyük rank azalır.
:::

## Alıştırmalar

::: solution exr:focl-normal-forms
1. $\neg P(x) \vee (Q(x) \wedge \neg P(y))$, rankı 2.
2. $\exists x \, \forall y \, (R(x, y) \wedge \neg P(x))$, rankı 3.
3. $\forall x \, \neg P(x) \vee \forall y \, P(y)$, rankı 2.
:::

::: solution exr:focl-excluded-middle
Burada $\neg A = \exists x \, (\neg P(x) \vee \neg Q(x))$. Sondan yukarı doğru:

| Sekuent | Onu çıkaran kural | Yükseklik |
| --- | --- | --- |
| $A \vee \neg A$ | veya | 6 |
| $A \vee \neg A, \ A$ | veya, ikinci parça | 5 |
| $A, \ \neg A$ | her, $y$ ile | 4 |
| $P(y) \wedge Q(y), \ \neg A$ | vardır, $y$ ile | 3 |
| $P(y) \wedge Q(y), \ \neg P(y) \vee \neg Q(y)$ | ve | 2 |
| $P(y), \ \neg P(y) \vee \neg Q(y)$ ve $Q(y), \ \neg P(y) \vee \neg Q(y)$ | veya | 1 |
| $P(y), \neg P(y)$ ve $Q(y), \neg Q(y)$ | aksiyom | 0 |

$A$ formülünün rankı 2'dir, dolayısıyla @lem:focl-identity $A, \neg A$'yı buradaki gibi 4 yükseklikle verir. İki adım daha parçaları birleştirir.
:::

::: solution exr:focl-read-height
Sol öncül bir aksiyom, bir $\exists$ adımı ve bir $\forall$ adımı ister. Yüksekliği 2'dir ve 3 sekuenti vardır. Sağ öncülün iki aksiyomu, iki $\exists$ adımı ve bir $\wedge$ adımı vardır. Yüksekliği 2'dir ve 5 sekuenti vardır. Kesmeyle birlikte yükseklik 3'tür ve $3 + 5 + 1 = 9$ sekuent vardır. Kesme formülünün rankı 1'dir, dolayısıyla kesme rankı 2'dir. Kesmeye gerek yoktur: Sağ öncül $\exists x \, \neg P(x), P(c) \wedge P(d)$ kümesidir ve bu zaten son sekuenttir.
:::

::: solution exr:focl-herbrand-form
Birinci biçim $\exists x \, R(x, f(x))$, ikincisi yeni bir $a$ sabitiyle $\exists x \, R(x, a)$'dır. Bütün kapalı örnekler değillemesiz atomlardır. Bu türden atomların bir kümesinde $L, \neg L$ çifti yoktur, dolayısıyla küme geçerli değildir. @thm:focl-herbrand-general gereğince cümleler türetilebilir değildir ve @cor:focl-complete gereğince geçerli değildir.
:::

::: solution exr:focl-invert-forall
$a$ üzerinde tümevarımla, bütün $\Gamma$'lar için şunu gösteririz: $\vdash^{a}_{\rho} \Gamma, \forall x \, A$ ise $\vdash^{a}_{\rho} \Gamma, A[t/x]$. $\forall x \, A$, $\Gamma$'daysa zayıflatma yeter. Bu yüzden $\Gamma$'da olmasın.

Sekuent bir aksiyomsa literalleri $\Gamma$'dadır ve $\Gamma, A[t/x]$ bir aksiyomdur.

$\forall x \, A$, $y$ özdeğişkeniyle esas formül olsun. Öncül $\Gamma, \forall x \, A, A[y/x]$'in içindedir, dolayısıyla $\vdash^{a-1}_{\rho} \Gamma, \forall x \, A, A[y/x]$. $y$'nin yerine $t$ koyun. $y$ değişkeni $\Gamma, \forall x \, A$'da serbest değildir, dolayısıyla bu formüller değişmez ve koşula burada ihtiyaç vardır. $\vdash^{a-1}_{\rho} \Gamma, A[t/x], \forall x \, A$ elde ederiz. $\Gamma, A[t/x]$ bağlamı için tümevarım hipotezi $\vdash^{a-1}_{\rho} \Gamma, A[t/x]$ verir. Yükseklik artmaz, çünkü $\forall$ adımı dışarıda bırakılır ve yerine koyma yüksekliği değiştirmez.

Son kural, öncülü $\Gamma, \forall x \, A, M$'nin içinde olan başka bir kural olsun. Bir $\forall$ adımıysa özdeğişkenini, öncülde yerine koymayla, $\Gamma, A[t/x]$'te serbest olmayacak biçimde seçin. $\Gamma, M$ bağlamı için tümevarım hipotezi gereğince $\vdash^{a-1}_{\rho} \Gamma, M, A[t/x]$. Aynı kural $\Gamma, A[t/x]$'i en çok $a$ yükseklikle çıkarır.
:::

::: solution exr:focl-drinker
$S$ bu cümle olsun. Sondan yukarı doğru:

| Sekuent | Onu çıkaran kural | Yükseklik |
| --- | --- | --- |
| $S$ | vardır, $c$ ile | 6 |
| $S, \ \forall y \, (\neg D(c) \vee D(y))$ | her, $a$ ile | 5 |
| $S, \ \neg D(c) \vee D(a)$ | veya, ikinci parça | 4 |
| $S, \ D(a)$ | vardır, $a$ ile | 3 |
| $D(a), \ \forall y \, (\neg D(a) \vee D(y))$ | her, $b$ ile | 2 |
| $D(a), \ \neg D(a) \vee D(b)$ | veya, birinci parça | 1 |
| $D(a), \ \neg D(a)$ | aksiyom | 0 |

Terimler $c$ ve $a$ değişkenidir, yükseklik 6'dır. Sözle: Herhangi bir $c$ kişisi alın. $c$ doğru kişi değilse bir $a$ kişisi içmiyordur ve $a$ doğru kişidir.
:::

::: solution exr:focl-two-needed
Bütün $\exists$ adımlarının aynı $t$ terimini kullandığını varsayalım. Esas formülleri $S$'dir. Her $\forall$ adımının esas formülü $\forall y \, (\neg D(t) \vee D(y))$'dir. $y_1, \dots, y_n$ özdeğişkenler olsun. Niceleyicisiz yardımcı formüller $\neg D(t) \vee D(y_i)$'dir ve @lem:focl-instances gereğince birlikte geçerlidir. Dolayısıyla $\neg D(t), D(y_1), \dots, D(y_n)$ literalleri birlikte geçerlidir ve @lem:focl-axioms lemmasının (c) sonucu gereğince bir $i$ için $y_i = t$. Ama $y_i$, adımının esas formülünde serbest değildir ve o formül $t$'yi içerir. Bu bir çelişkidir.
:::

::: solution exr:focl-no-herbrand
Kapalı $t_1, \dots, t_m$ terimleri verilsin. Bütün sabitlerin ve fonksiyonların bütün değerlerinin birinci eleman olduğu iki elemanlı bir yapı alın. $D$ yalnızca birinci eleman için sağlansın. Her $t_i$'nin değeri birinci elemandır, dolayısıyla $D(t_i)$ doğrudur ve $\forall y \, (D(t_i) \to D(y))$ yanlıştır. Demek ki tikel evetleme yanlıştır. @thm:focl-herbrand-general teoreminde örnekler $\exists x \, (D(x) \to D(f(x)))$ Herbrand normal biçimine aittir, örneğin $D(c) \to D(f(c))$. Böyle bir örnek rakibin tek bir $f(c)$ cevabından söz eder. $\forall y \, (D(c) \to D(y))$ formülü ise bütün cevaplardan birden söz eder ve daha fazlasını söyler.
:::

::: solution exr:focl-dense-orders
1. Yeni aksiyom $\forall x \, \forall y \, (x < y \to x < b(x, y) \wedge b(x, y) < y)$'dir. Eskisinin Skolem biçimidir. $x < y$ olduğunda $x$ ile $y$ arasında bir $b(x, y)$ değeri, öbür durumlarda herhangi bir değer seçersek $T$'nin her modeli yeni teorinin bir modeli olur. @thm:focl-skolem-conservative ispatındaki gibi, yeni teorinin $b$ içermeyen yeni bir cümle ispatlamadığı çıkar.
2. $t_2 = b(c, d)$ ve $t_1 = b(c, t_2)$ alın. Yeni aksiyomun $c, d$ için örneği ve $c < d$ aksiyomu $c < t_2$ ve $t_2 < d$ verir. $c, t_2$ için örnek $c < t_1$ ve $t_1 < t_2$ verir. İlk iki aksiyoma gerek yoktur.
:::

::: solution exr:focl-interpolant
$\neg A = \exists x \, (\neg P(x) \vee \neg Q(x))$'tir. Sondan yukarı doğru sekuentler ve her biri için $C$:

| Sekuent, sol parça ve sağ parça | Onu çıkaran kural | $C$ |
| --- | --- | --- |
| $\neg A \ \mid\ B$ | her, $b$ ile | $\forall z \, P(z)$ |
| $\neg A \ \mid\ P(b) \vee U(b)$ | vardır, $b$ ile | $\forall z \, P(z)$ |
| $\neg P(b) \vee \neg Q(b) \ \mid\ P(b) \vee U(b)$ | veya, solda | $P(b)$ |
| $\neg P(b) \ \mid\ P(b) \vee U(b)$ | veya, sağda | $P(b)$ |
| $\neg P(b) \ \mid\ P(b)$ | aksiyom | $P(b)$ |

$\exists$ adımında $b$ değişkeni $P(b)$'de serbesttir ve solda yok olur, dolayısıyla $C$, $\forall z$ alır. Ara formül $\forall z \, P(z)$'dir.
:::

::: solution exr:focl-interpolation-equality
1. $=$'in bir $E$ bağıntısı olarak okunduğu bir yapı alın ve $E_A$, $A$ ve $E_B$'nin doğru olduğunu varsayın. O zaman $E$ bir denklik bağıntısıdır ve $A$ ile $B$'nin bütün bağıntı sembolleriyle uyumludur. Elemanları $E$'nin sınıfları olan ve sınıflar üzerinde aynı bağıntıları alan yapıda $=$ gerçek eşitliktir. Formüller üzerinde bir tümevarım, bu sembollerle yazılan her formülün iki yapıda da aynı doğruluk değerini aldığını gösterir. Dolayısıyla $A$ ikinci yapıda doğrudur, $A \to B$ eşitlikle geçerli olduğundan $B$ orada doğrudur ve $B$ birinci yapıda da doğrudur.
2. $=$'in bir bağıntı sembolü olduğu dil için @thm:focl-interpolation gereğince, $E_A \wedge A \to C$ ve $C \to (E_B \to B)$ türetilebilecek biçimde bir $C$ vardır ve $=$ dışındaki bağıntı sembolleri $A$ ve $B$'de ortaktır. Eşitliğin gerçek eşitlik olduğu yapılarda $E_A$ ve $E_B$ doğrudur. Dolayısıyla $A \to C$ ve $C \to B$ eşitlikle geçerlidir. $=$ sembolü, $A$ ve $B$'den yalnızca birinde bulunsa bile $C$'de geçebilir.
:::

::: solution exr:focl-short-three
$A_3(0)$, $A_2(0)$, $A_1(0)$ ve $A_0(0)$'ı varsayın. $0$ noktasında $A_3(0)$ ve $A_2(0)$'dan $A_2(z_3)$ ve $R(0, 0, z_3)$ olan bir $z_3$ elde ederiz. $0$'da $A_2(z_3)$ ve $A_1(0)$'dan $A_1(z_2)$ ve $R(0, z_3, z_2)$ olan bir $z_2$ elde ederiz. $0$'da $A_1(z_2)$ ve $A_0(0)$'dan $A_0(z_1)$ ve $R(0, z_2, z_1)$ olan bir $z_1$ elde ederiz. $0$'da $A_0(z_1)$'den $R(0, z_1, z_0)$ olan bir $z_0$ elde ederiz. Bu, $C_3$'tür.

Yükseklikler $p_0 = 12$, $p_1 = 21$, $p_2 = 27$'dir. Dolayısıyla $e_0 = 3$, $e_1 = 17$, $e_2 = 26$, $e_3 = 32$. Ayrıca $d_0 = 2 \cdot 3 + 3 = 9$, $d_1 = \max(3, 12) + 2 = 14$, $d_2 = \max(17, 17) + 2 = 19$ ve $d_3 = \max(26, 22) + 2 = 28$. Kesme $\max(32, 28) + 1 = 33$ verir.
:::

::: solution exr:focl-fewest
Sayılar 1, 2, 3, 4 ve 1'dir.

1. $a$ için örnek $P(a) \to P(a)$'dır.
2. $a$ ve $f(a)$ terimleri yeter: $P(f(a)) \to P(a)$ yanlışsa $P(f(a))$ doğrudur ve $P(f(f(a))) \to P(f(a))$ doğrudur. Tek bir $t$ terimi yetmez, çünkü $P$, $f(t)$ için sağlanıp $t$ için sağlanmayabilir.
3. $a$, $b$ ve $d$ terimlerinin hepsine ihtiyaç vardır. $a$ için örnek eksikse $P$, $a$ dışındaki bütün elemanlar için sağlansın. O zaman öbür örnekler yanlıştır.
4. $a, f(a), f(f(a)), f(f(f(a)))$ için bütün örnekler yanlışsa $P(a)$ doğrudur ve $P$ bu terimlerin her birinden sonrakine geçer, dolayısıyla $P(f(f(f(f(a)))))$ doğrudur ve bu bir çelişkidir. Dördünden biri eksikse $P$ bu terime kadar sağlansın, ondan sonra sağlanmasın.
5. $a$ için örnek geçerlidir. $f^3(a) = a$ ve $f^5(a) = a$ ise $a = f^6(a) = f(f^5(a)) = f(a)$. Burada $f^n$, $f$'nin $n$ kez uygulandığını gösterir. Program bunu @lem:focl-axioms ile bulur.
:::

::: solution exr:focl-lean-reduction
Aşağıdaki dosya Lean 4 ve Mathlib ile denetlenmiştir ve içinde `sorry` yoktur. `D` yüklemi yüksekliği, kesin olması gerekmeyen bir sayı olarak alır. Bu yüzden `D.higher`, “en çok” sözünün yerini alır. `reduceConj` teoremi, ispatımızın $\rho > 0$ durumudur. Bir literal için ispat metindekinden kısadır, çünkü eşitlik olmadan bir aksiyom bir $L, \neg L$ çiftidir. O zaman iki türetimden biri son sekuenti zaten içerir.

```lean
import Mathlib.Data.Set.Insert

/-- Formulas: a literal is an atom with a sign, and negation is an operation. -/
inductive Form where
  | lit : Bool → Nat → Form
  | conj : Form → Form → Form
  | disj : Form → Form → Form

namespace Form

def neg : Form → Form
  | lit b n => lit (!b) n
  | conj a b => disj a.neg b.neg
  | disj a b => conj a.neg b.neg

def rk : Form → Nat
  | lit _ _ => 0
  | conj a b => max a.rk b.rk + 1
  | disj a b => max a.rk b.rk + 1

theorem neg_neg (a : Form) : a.neg.neg = a := by
  induction a <;> simp_all [neg]

theorem rk_neg (a : Form) : a.neg.rk = a.rk := by
  induction a <;> simp_all [neg, rk]

/-- `D r h G`: the set `G` has a derivation of height at most `h` whose cut formulas have a rank below `r`. -/
inductive D (r : Nat) : Nat → Set Form → Prop
  | ax {h G n} : lit true n ∈ G → lit false n ∈ G → D r h G
  | conj {h G a b} : conj a b ∈ G → D r h (insert a G) → D r h (insert b G) → D r (h + 1) G
  | inl {h G a b} : disj a b ∈ G → D r h (insert a G) → D r (h + 1) G
  | inr {h G a b} : disj a b ∈ G → D r h (insert b G) → D r (h + 1) G
  | cut {h G c} : c.rk < r → D r h (insert c G) → D r h (insert c.neg G) → D r (h + 1) G

variable {r h p q : Nat} {G H : Set Form} {a b c f x : Form}

theorem D.higher (d : D r h G) (g : h ≤ q) : D r q G := by
  induction d generalizing q with
  | ax m n => exact .ax m n
  | conj m _ _ i j => cases q with
    | zero => omega
    | succ q => exact .conj m (i (by omega)) (j (by omega))
  | inl m _ i => cases q with
    | zero => omega
    | succ q => exact .inl m (i (by omega))
  | inr m _ i => cases q with
    | zero => omega
    | succ q => exact .inr m (i (by omega))
  | cut l _ _ i j => cases q with
    | zero => omega
    | succ q => exact .cut l (i (by omega)) (j (by omega))

theorem D.weaken (d : D r h G) (s : G ⊆ H) : D r h H := by
  induction d generalizing H with
  | ax m n => exact .ax (s m) (s n)
  | conj m _ _ i j => exact .conj (s m) (i (Set.insert_subset_insert s)) (j (Set.insert_subset_insert s))
  | inl m _ i => exact .inl (s m) (i (Set.insert_subset_insert s))
  | inr m _ i => exact .inr (s m) (i (Set.insert_subset_insert s))
  | cut l _ _ i j => exact .cut l (i (Set.insert_subset_insert s)) (j (Set.insert_subset_insert s))

theorem up (s : G ⊆ insert f H) : insert x G ⊆ insert f (insert x H) := by
  rw [Set.insert_comm]
  exact Set.insert_subset_insert s

/-- Inversion: `conj a b` can go if one of its parts is in the set. -/
theorem D.invert (d : D r h G) (s : G ⊆ insert (.conj a b) H) (m : a ∈ H ∨ b ∈ H) : D r h H := by
  induction d generalizing H with
  | ax n k => exact .ax ((s n).resolve_left nofun) ((s k).resolve_left nofun)
  | conj n _ _ i j =>
    rcases s n with e | n
    · cases e
      rcases m with m | m
      · exact (i (Set.insert_subset (.inr m) s) (.inl m)).higher (by omega)
      · exact (j (Set.insert_subset (.inr m) s) (.inr m)).higher (by omega)
    · exact .conj n (i (up s) (m.imp .inr .inr)) (j (up s) (m.imp .inr .inr))
  | inl n _ i => exact .inl ((s n).resolve_left nofun) (i (up s) (m.imp .inr .inr))
  | inr n _ i => exact .inr ((s n).resolve_left nofun) (i (up s) (m.imp .inr .inr))
  | cut l _ _ i j => exact .cut l (i (up s) (m.imp .inr .inr)) (j (up s) (m.imp .inr .inr))

/-- The case of a literal. We go up in the first derivation. -/
theorem reduceLit {t : Bool} {n : Nat} (d : D r p G) (s : G ⊆ insert (lit t n) H)
    (e : D r q (insert (lit (!t) n) H)) : D r (p + q) H := by
  induction d generalizing H with
  | @ax h G k m m' =>
    rcases s m with u | u
    · cases u
      have v := (s m').resolve_left nofun
      exact (e.weaken (Set.insert_subset v subset_rfl)).higher (by omega)
    · rcases s m' with v | v
      · cases v
        exact (e.weaken (Set.insert_subset u subset_rfl)).higher (by omega)
      · exact .ax u v
  | conj m _ _ i j =>
    have w := fun x => e.weaken (Set.insert_subset_insert (Set.subset_insert x H))
    exact (D.conj ((s m).resolve_left nofun) (i (up s) (w _)) (j (up s) (w _))).higher (by omega)
  | inl m _ i =>
    have w := fun x => e.weaken (Set.insert_subset_insert (Set.subset_insert x H))
    exact (D.inl ((s m).resolve_left nofun) (i (up s) (w _))).higher (by omega)
  | inr m _ i =>
    have w := fun x => e.weaken (Set.insert_subset_insert (Set.subset_insert x H))
    exact (D.inr ((s m).resolve_left nofun) (i (up s) (w _))).higher (by omega)
  | cut l _ _ i j =>
    have w := fun x => e.weaken (Set.insert_subset_insert (Set.subset_insert x H))
    exact (D.cut l (i (up s) (w _)) (j (up s) (w _))).higher (by omega)

/-- The case of a conjunction. We go up in the derivation with the disjunction. -/
theorem reduceConj (l : (conj a b).rk ≤ r) (d : D r q G) (s : G ⊆ insert (disj a.neg b.neg) H)
    (e : D r p (insert (conj a b) H)) : D r (p + q) H := by
  have w {H : Set Form} (e : D r p (insert (conj a b) H)) (x : Form) :=
    e.weaken (Set.insert_subset_insert (Set.subset_insert x H))
  simp only [rk] at l
  induction d generalizing H with
  | ax m n => exact .ax ((s m).resolve_left nofun) ((s n).resolve_left nofun)
  | conj m _ _ i j => exact .conj ((s m).resolve_left nofun) (i (up s) (w e _)) (j (up s) (w e _))
  | inl m _ i =>
    rcases s m with u | u
    · cases u
      have k := (w e a).invert subset_rfl (.inl (.inl rfl))
      exact .cut (c := a) (by omega) (k.higher (Nat.le_add_right ..)) (i (up s) (w e _))
    · exact .inl u (i (up s) (w e _))
  | inr m _ i =>
    rcases s m with u | u
    · cases u
      have k := (w e b).invert subset_rfl (.inr (.inl rfl))
      exact .cut (c := b) (by omega) (k.higher (Nat.le_add_right ..)) (i (up s) (w e _))
    · exact .inr u (i (up s) (w e _))
  | cut l' _ _ i j => exact .cut l' (i (up s) (w e _)) (j (up s) (w e _))

/-- The reduction lemma. -/
theorem reduction (l : c.rk = r) (d : D r p (insert c G)) (e : D r q (insert c.neg G)) : D r (p + q) G := by
  cases c with
  | lit t n => exact reduceLit d subset_rfl e
  | conj a b => exact reduceConj l.le e subset_rfl d
  | disj a b =>
    rw [Nat.add_comm]
    refine reduceConj (a := a.neg) (b := b.neg) ?_ d ?_ e
    · simpa [rk, rk_neg] using l.le
    · rw [neg_neg, neg_neg]

end Form
```
:::

::: solution exr:focl-beth
$\vec x$ serbest değişkenler olmak üzere
$$ (A(P) \wedge P(\vec x)) \to (A(P') \to P'(\vec x)) $$
formülü geçerlidir. Sol yan $P'$ içermez, sağ yan $P$ içermez. @cor:focl-complete gereğince koşullu önerme türetilebilir. @thm:focl-interpolation, $P$ ve $P'$ içermeyen, serbest değişkenleri $\vec x$ arasında olan ve $A(P) \wedge P(\vec x) \to C$ ile $C \to (A(P') \to P'(\vec x))$'i türetilebilir kılan bir $C$ formülü verir. İkincisinde $P'$ yerine $P$ yazın. O zaman $A(P) \wedge C \to P(\vec x)$ türetilebilir. İkisi birlikte, $A(P) \to (P(\vec x) \leftrightarrow C)$ geçerlidir ve $\vec x$, $A(P)$'de serbest olmadığından sağ yanın önüne $\forall \vec x$ koyabiliriz.
:::

::: solution exr:focl-complete
1. $\Gamma$'nın fonksiyon sembolleri ve sonsuz sayıda değişken üzerindeki bütün $t_0, t_1, \dots$ terimlerini listeleyin. Arama turlar hâlinde çalışır. $n$ numaralı turda, aksiyom olmayan her yaprağı alın ve sekuentinin formüllerini birbiri ardına ele alın. $A \vee B$ için iki adımla $A$ ve $B$'yi ekleyin. $A \wedge B$ için, biri $A$, öbürü $B$ ile iki dal yapın. $\forall x \, A$ için, sekuentte serbest olmayan bir değişkenle $A[y/x]$'i ekleyin. $\exists x \, A$ için $A[t_0/x], \dots, A[t_n/x]$'i ekleyin. Bütün formüller korunur. Bir turdan sonra bütün yapraklar aksiyomsa ağaç kesmesiz bir türetimdir.
2. Bunun hiç olmadığını varsayalım. $\Gamma$'da yalnızca literaller varsa hiçbir adım uygulanmaz. $\Gamma$ bir aksiyom değildir, dolayısıyla aksiyomun tanımı gereğince geçerli değildir. Değilse $\Gamma$'da literal olmayan bir formül vardır. Bütün formüller korunur, dolayısıyla her tur aksiyom olmayan her yaprağın üstüne yeni adımlar koyar ve ağaç sonsuzdur. Her sekuentin üstünde en çok iki sekuent vardır. Bir sekuenti, altındaki her adım için bir basamak içeren bir dizgiyle adlandırın: bir $\wedge$ adımının iki öncülü için 0 ya da 1, öbür her adımın öncülü için 0. Bu, ikili dizgilerin sonsuz bir ağacıdır ve @thm:psc-konig gereğince sonsuz bir dalı vardır.
3. $B$, daldaki bütün formüllerin kümesi olsun. Dalın hiçbir sekuenti aksiyom değildir ve sekuentler büyüdüğünden $B$, $\top$'yi ve hiçbir $L, \neg L$ çiftini içermez. Evren olarak terimleri alın, her fonksiyon sembolü terimler üzerinde yazıldığı gibi etki etsin ve $P(\vec t\,)$ ancak ve ancak $\neg P(\vec t\,)$, $B$'deyse doğru olsun. Her değişkenin değeri kendisidir. Rank üzerinde tümevarımla $B$'deki her formülün yanlış olduğunu gösteririz. Literaller için bu, $P$'nin seçimidir. $A \vee C$, $B$'deyse $A$ ve $C$ de oradadır ve ikisi de yanlıştır. $A \wedge C$, $B$'deyse $A$ ve $C$'den biri oradadır. $\forall x \, A$, $B$'deyse bir $y$ için $A[y/x]$ oradadır ve yanlıştır. $\exists x \, A$, $B$'deyse sonraki her turda ele alınır, dolayısıyla bütün $t$ terimleri için $A[t/x]$, $B$'dedir ve hepsi yanlıştır. $\Gamma \subseteq B$ olduğundan bu yapıda ve atamada $\Gamma$'nın bütün formülleri yanlıştır ve $\Gamma$ geçerli değildir.
:::

::: solution exr:focl-permute
1. Üç sekuent, yukarıdan başlayarak, $\Gamma, A[t/x], B[u/y]$, sonra $\Gamma, \exists x \, A, B[u/y]$ ve $\Gamma, \exists x \, A, \exists y \, B$'dir. Birincisinden $u$ terimiyle $\Gamma, A[t/x], \exists y \, B$'yi, sonra $t$ terimiyle $\Gamma, \exists x \, A, \exists y \, B$'yi çıkarın. $\exists$ kuralının koşulu yoktur. Bir esas formül korunduysa bağlamda kalır.
2. $\forall x \, P(x), \ \exists x \, \neg P(x)$'i alın. $P(a), \neg P(a)$ aksiyomundan $\exists$ adımı $P(a), \exists x \, \neg P(x)$'i, $\forall$ adımı da son sekuenti verir. Öbür sırada $\forall$ adımı aksiyomdan $\forall x \, P(x), \neg P(a)$'yı çıkarırdı, ama $a$, $\neg P(a)$'da serbesttir.
3. Adımlar istenen her sırada yapılamaz. İspat, verilen türetimin sırasını korur: Bir adım, altındaki bütün adımlardan önce gelir.
:::

::: solution exr:focl-monadic
1. Formül üzerinde tümevarım kullanırız. Yalnızca niceleyiciler iş ister ve $\forall$, $\neg \exists \neg$ olduğundan $\exists x \, N$'yi ele alırız. Tümevarım hipotezi gereğince $N$, niceleyicisiz formüllerden ve iki türden cümlelerden $\wedge$ ve $\vee$ ile kurulur. $N$'yi, literallerin ve böyle cümlelerin tümel evetlemelerinin bir tikel evetlemesi olarak yazın. O zaman $\exists x \, N$, bu $K$ tümel evetlemeleri için $\exists x \, K$ formüllerinin tikel evetlemesidir. $K$'nin $x$ değişkeni içermeyen parçaları $\exists x$'in etki alanının dışına çıkar. Geriye kalan, $P(x)$ ve $\neg P(x)$ literallerinin bir $M$ tümel evetlemesidir ve $\exists x \, M$ istenen türden bir cümledir. Hiçbir şey kalmazsa niceleyici gidebilir.
2. Bir tekli cümle, $\forall x \, M$ ve $\exists x \, M$ cümlelerinden $\wedge$ ve $\vee$ ile kurulan bir cümleye denktir. Niceleyicisiz parçalarda değişken yoktur, dolayısıyla bunlar $\top$ ya da $\bot$'dir. Her niceleyiciye kendi değişkenini verin. Hiçbir niceleyici bir başkasının etki alanında durmaz. Dolayısıyla niceleyiciler her sırada başa alınabilir ve önce bütün $\forall$'leri alırız.
3. $y_j$ değişkenlerinden önce $\exists$ niceleyicisi yoktur, dolayısıyla Herbrand fonksiyonları $a_1, \dots, a_m$ sabitleridir. Biçim $\exists \vec x \, M(a_1, \dots, a_m, \vec x)$'tir. $m = 0$ ise bir sabit ekleyin. Argümanlı fonksiyon sembolü bulunmadığından $\max(m, 1)$ kapalı terim vardır, daha fazlası yoktur.
4. Biçimi hesaplayın. $M$'nin, kapalı terimlerin sonlu sayıdaki demeti için bütün örneklerini alın ve birlikte geçerli olup olmadıklarını @lem:focl-quantifier-free ile test edin. @thm:focl-herbrand-general gereğince cümle ancak ve ancak onlar birlikte geçerliyse geçerlidir.
:::
