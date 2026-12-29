---
title: Alıştırmalar
source: content/F13-proof-theory/02-cuts-and-herbrand/exercises.md
source_hash: "338a7edd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:focl-normal-forms {level=1}
Bu formülleri değilleme normal biçiminde yazın ve ranklarını verin. $\to$'yu @sec:focl-calculus kısmındaki gibi okuyun.

1. $\neg (P(x) \wedge (Q(x) \to P(y)))$
2. $\neg \forall x \, \exists y \, (R(x, y) \to P(x))$
3. $\exists x \, P(x) \to \forall y \, P(y)$
:::

::: exercise exr:focl-excluded-middle {level=1}
$A = \forall x \, (P(x) \wedge Q(x))$ olsun. $A \vee \neg A$'yı kesmesiz türetin. Yüksekliği @lem:focl-identity lemmasının sınırıyla karşılaştırın.
:::

::: exercise exr:focl-read-height {level=1}
$\exists x \, \neg P(x), \ P(c) \wedge P(d)$'nin bir türetimi, $\forall x \, P(x)$ üzerinde bir kesmeyle sona eriyor. $\forall x \, P(x)$ içeren öncül, öbür formül zayıflatmayla eklenerek, @lem:focl-identity içindeki gibi türetilmiştir. $\exists x \, \neg P(x)$ içeren öncül, @ex:focl-one-cut içindeki gibi, $P(c), \neg P(c)$ ve $P(d), \neg P(d)$ aksiyomlarından türetilmiştir. Türetimin tamamının yüksekliğini, kesme rankını ve sekuentlerinin sayısını bulun. Kesmeye gerek var mıdır?
:::

::: exercise exr:focl-herbrand-form {level=1}
$\exists x \, \forall y \, R(x, y)$ ve $\forall y \, \exists x \, R(x, y)$'nin Herbrand normal biçimlerini verin. @thm:focl-herbrand-general ile iki cümlenin de geçerli olmadığını gösterin.
:::

::: exercise exr:focl-invert-forall {level=2}
@lem:focl-inversion lemmasının 4. maddesinin ispatını eksiksiz yazın. Özdeğişkenin sonuçta serbest olmamasına nerede ihtiyaç duyarsınız? Son kuralın $\forall x \, A$'yı yaptığı durumda yüksekliğin neden artmadığını açıklayın.
:::

::: exercise exr:focl-drinker {level=2}
$c$ sabiti olan bir dilde $\exists x \, \forall y \, (D(x) \to D(y))$'yi kesmesiz türetin. $\exists$ adımları hangi terimleri kullanır? Yükseklik nedir?
:::

::: exercise exr:focl-two-needed {level=2}
$S$, @exr:focl-drinker içindeki cümle olsun. $S$'nin her kesmesiz türetiminde $\exists$ adımlarının en az iki farklı terim kullandığını gösterin. (@lem:focl-instances lemmasını ve özdeğişken koşulunu kullanın.)
:::

::: exercise exr:focl-no-herbrand {level=2}
$A(x)$ bir formül olsun. $A$'sı niceleyicisiz $\exists x \, A(x)$ için @thm:focl-herbrand, kapalı terimlerle geçerli bir $A(t_1) \vee \dots \vee A(t_m)$ tikel evetlemesi verir. Bunun $A(x) = \forall y \, (D(x) \to D(y))$ için başarısız olduğunu gösterin: Dilin fonksiyon sembolleri ne olursa olsun, bu biçimdeki hiçbir tikel evetleme geçerli değildir. Bu neden @thm:focl-herbrand-general ile çelişmez?
:::

::: exercise exr:focl-dense-orders {level=2}
$T$'nin aksiyomları $\forall x \, \neg (x < x)$, $\forall x \, \forall y \, \forall z \, (x < y \wedge y < z \to x < z)$ ve $\forall x \, \forall y \, \exists z \, (x < y \to x < z \wedge z < y)$ olsun.

1. Üçüncü aksiyomun yerine, yeni bir $b$ fonksiyon sembolüyle evrensel bir aksiyom koyun. Yeni teori neden yalnızca $<$ hakkında olan yeni bir cümle ispatlamaz?
2. $c$ ve $d$ sabitlerini ve $c < d$ aksiyomunu ekleyin. $\exists x \, \exists y \, (c < x \wedge x < y \wedge y < d)$ için kapalı $t_1$ ve $t_2$ terimlerini ve aksiyomların gerekli örneklerini bulun.
:::

::: exercise exr:focl-interpolant {level=2}
$A = \forall x \, (P(x) \wedge Q(x))$ ve $B = \forall y \, (P(y) \vee U(y))$ olsun. $\neg A, B$'yi kesmesiz türetin ve ara formülü, @lem:focl-maehara ispatıyla, aksiyomdan aşağıya doğru hesaplayın.
:::

::: exercise exr:focl-interpolation-equality {level=2}
$A$ ve $B$, bağıntı sembolleri ve eşitlik bulunan bir dilin, $A \to B$ geçerli olacak biçimde formülleri olsun. Bir $A$ formülü için $E_A$ şu cümlelerin tümel evetlemesi olsun: $=$ bir denklik bağıntısıdır ve $A$'daki her $P$ bağıntı sembolü için $\forall \vec x \, \forall \vec y \, (x_1 = y_1 \wedge \dots \wedge x_n = y_n \wedge P(\vec x) \to P(\vec y))$.

1. $=$'i sıradan bir bağıntı sembolü olarak ele alın. $E_A \wedge A \to (E_B \to B)$'nin hâlâ geçerli olduğunu gösterin.
2. $=$ dışındaki bağıntı sembolleri $A$ ve $B$'de ortak olan ve $A \to C$ ile $C \to B$'yi eşitlikle geçerli kılan bir $C$ formülü bulun.
:::

::: exercise exr:focl-short-three {level=2}
@ex:focl-short içindeki akıl yürütmeyi, $A_3(0)$ lemmasıyla $k = 3$ için yazın. Sonra @thm:focl-lower-bound ispatındaki $p_i$, $e_i$ ve $d_i$ yüksekliklerini $k = 3$ için hesaplayın ve türetimin tamamının yüksekliğinin 33 olduğunu kontrol edin.
:::

::: exercise exr:focl-fewest {level=2 compute=true}
Her cümle için, matrisinin birlikte geçerli olan kapalı örneklerinin en küçük sayısını bulun. `examples/F13/herbrand` içindeki `Fewest` fonksiyonunu ya da kendi yazdığınız bir programı kullanın. Sonra sayılardan ikisini açıklayın. Dilde, cümlede görülen sabitler ve fonksiyon sembolleri vardır.

1. $\exists x \, (P(x) \to P(a))$
2. $\exists x \, (P(f(x)) \to P(x))$, $a$ sabitiyle
3. $\exists x \, (P(x) \to P(a) \wedge P(b) \wedge P(d))$
4. $\exists x \, (\neg P(a) \vee (P(x) \wedge \neg P(f(x))) \vee P(f(f(f(f(a))))))$
5. $\exists x \, (f(f(f(x))) \neq x \vee f(f(f(f(f(x))))) \neq x \vee f(x) = x)$, $a$ sabitiyle
:::

::: exercise exr:focl-lean-reduction {level=2 lean=true}
@lem:focl-reduction lemmasını, niceleyicisiz hesap için Lean'de ispatlayın. Formülleri literallerden (bir işaret ve bir sayı), tümel evetlemeden ve tikel evetlemeden, değilleme ve rank birer fonksiyon olacak biçimde tanımlayın. Sekuent olarak formül kümelerini ve “$G$'nin, yüksekliği en çok $h$ olan ve kesme formüllerinin rankı $r$'nin altında olan bir türetimi vardır” için tümevarımsal bir $D\ r\ h\ G$ yüklemi alın. Her kural esas formülünü korusun. Önce zayıflatmayı ve terslenmeyi ispatlayın.
:::

::: exercise exr:focl-beth {level=3}
$A(P)$, fonksiyon sembolü, sabit ve eşitlik bulunmayan bir dilde, $n$ yerli bir $P$ bağıntı sembolü ve başka bağıntı sembolleri içeren bir cümle olsun. $P'$, $n$ yerli yeni bir sembol olsun.
$$ A(P) \wedge A(P') \to \forall \vec x \, (P(\vec x) \leftrightarrow P'(\vec x)) $$
formülünün geçerli olduğunu varsayın. Demek ki $A$ cümlesi $P$'yi *belirler*. $A(P) \to \forall \vec x \, (P(\vec x) \leftrightarrow C(\vec x))$ geçerli olacak biçimde, $P$ içermeyen bir $C(\vec x)$ formülünün bulunduğunu gösterin. Bu, Beth'in tanımlar üzerine teoremidir [@beth1953].
:::

::: exercise exr:focl-complete {level=3}
$\Gamma$, $=$ sembolü içermeyen bir sekuent olsun. Geçerliyse $\Gamma$'nın kesmesiz bir türetiminin bulunduğunu, kesme elemesi olmadan, doğrudan ispatlayın.

1. $\Gamma$'dan yukarıya doğru bir ağaç kuran bir arama betimleyin. Her kural esas formülünü korur. Bir daldaki her formül yeniden yeniden ele alınır. $\vee$ için iki parça da eklenir, $\wedge$ için iki dal vardır. $\forall$ için yeni bir değişken kullanılır, $\exists$ için her terime sıra gelir.
2. Arama sona ermiyorsa @thm:psc-konig ile sonsuz bir dal bulun.
3. Terimlerden, bu daldaki her formülün yanlış olduğu bir yapı kurun.
:::

::: exercise exr:focl-permute {level=3}
Kesmesiz bir türetimde iki niceleyici adımı birbirini izliyor.

1. Üstteki adım $A[t/x]$'ten $\exists x \, A$'yı, alttaki $B[u/y]$'den $\exists y \, B$'yi çıkarsın ve $\exists x \, A$, $B[u/y]$ formülü olmasın. İki adımın sıralarını değiştirebileceğini gösterin.
2. Bir $\exists$ adımının bir $\forall$ adımının üstünde durduğu, esas formülleri birbirinin parçası olmayan ve iki adımın sıralarını değiştiremediği bir türetim verin.
3. Madde 2, @thm:focl-midsequent ispatındaki adımların sırası hakkında ne söyler?
:::

::: exercise exr:focl-monadic {level=4 source=lowenheim1915}
Bir formülde yalnızca bir yerli bağıntı sembolleri varsa, fonksiyon sembolü, sabit ve eşitlik yoksa formüle *tekli* denir. Löwenheim 1915'te, tekli cümlelerden hangilerinin geçerli olduğuna karar verilebileceğini ispatladı. Bunu Herbrand teoremiyle ispatlayın.

1. Her tekli formülün, niceleyicisiz formüllerden ve $\forall x \, M$ ile $\exists x \, M$ cümlelerinden $\wedge$ ve $\vee$ ile kurulan bir formüle denk olduğunu gösterin. Burada $M$'nin niceleyicisi yoktur ve tek değişkeni $x$'tir.
2. Her tekli cümlenin, $M$'si niceleyicisiz bir $\forall y_1 \dots \forall y_m \, \exists x_1 \dots \exists x_n \, M$ cümlesine denk olduğu sonucunu çıkarın.
3. Bu cümlenin Herbrand normal biçimi nedir? Kaç kapalı terim vardır?
4. Karar yöntemini betimleyin.
:::
