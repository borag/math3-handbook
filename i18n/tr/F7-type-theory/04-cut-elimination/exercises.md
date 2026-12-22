---
title: Alıştırmalar
source: content/F7-type-theory/04-cut-elimination/exercises.md
source_hash: "b28b8102"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cutel-swap {level=1}
$(p \vee q) \wedge r \Rightarrow r \wedge (q \vee p)$ sekuentinin LJ içindeki bir türetimini elle bulun. Bu sekuentin bir türetiminin son kuralı hangi kurallar olabilir? Türetiminizi `seq -prove` ile kontrol edin.
:::

::: exercise exr:cutel-last-rule {level=1}
Her sekuent için, sonucu bu biçimde olan LJ kurallarını ve her birinin esas formülünü listeleyin. Bunlardan hangilerinin sekuentin bir türetimini bitirebileceğini söyleyin.

1. $p \wedge q \Rightarrow p \vee q$
2. $p \to q, p \Rightarrow q$
3. $\bot \Rightarrow p \wedge q$
:::

::: exercise exr:cutel-cut-formula {level=1}
`seq -cut "(λx:p → p.x) (λy:p.y)"` komutu bir kesme içeren bir türetim yazdırır. Komutu çalıştırmadan, @thm:cutel-translation ispatına göre kesme formülünün ne olduğunu ve nedenini söyleyin. Bu kesmenin kaldırılması Bölüm 2'deki hangi indirgeme adımına karşılık gelir?
:::

::: exercise exr:cutel-translate {level=2}
$\lambda x{:}q \to r.\lambda y{:}p \wedge q.x\,(\operatorname{snd} y)$ terimini @thm:cutel-translation ispatındaki yöntemle LJ içinde bir türetime çevirin. Kaç kesmesi var? Sonra terimi türetiminizden geri okuyun. İkisini de `seq -cut` ile kontrol edin.
:::

::: exercise exr:cutel-eliminate-hand {level=2}
$\lambda x{:}p.\operatorname{fst}\langle x, x \rangle$ terimi, $p \wedge p$ üzerinde bir kesmesi olan bir türetime çevrilir. Bu kesme, iki aksiyom üzerinde $\mathrm{R}{\wedge}$ ile elde edilen $p \Rightarrow p \wedge p$ türetimi ile $p, p, p \Rightarrow p$ aksiyomu üzerinde $\mathrm{L}{\wedge}$ ile elde edilen $p, p \wedge p \Rightarrow p$ türetimi arasındadır. Kesmeyi @lem:cutel-cut ispatındaki durumlarla elle kaldırın. Her adımın durumunu adlandırın, adımları sayın ve sonucu yazın. `seq -cut "λx:p.fst ⟨x, x⟩"` ile karşılaştırın.
:::

::: exercise exr:cutel-not-invertible {level=2}
1. G4ip içinde $\mathrm{L}{\to}{\to}$ kuralının sol öncülünün sonuç tarafından belirlenmediğini gösterin: G4ip'de türetilebilen ama sol öncülü $\Gamma, B \to E \Rightarrow A \to B$ türetilemeyen bir $\Gamma, (A \to B) \to E \Rightarrow C$ sekuenti bulun. İkisi için de `seq -prove` kullanın.
2. @alg:cutel-g4ip sizin sekuentiniz için neden yine de bir türetim bulur?
:::

::: exercise exr:cutel-interpolant {level=2}
Ara formülleri elle bulun ve `seq -interpolate` ile kontrol edin.

1. $p \wedge (p \to q) \mid q \to r \wedge s \Rightarrow r$.
2. $p \wedge q \mid \; \Rightarrow q \vee r$.
3. $p \Rightarrow q \to q$ sekuentinin bir ara formülü olduğunu ve her ara formülünün hiç atom içermediğini gösterin. Bir tane verin.
:::

::: exercise exr:cutel-de-morgan {level=2 compute=true}
De Morgan'ın dört yasası $\neg(p \vee q) \to \neg p \wedge \neg q$, $\neg p \wedge \neg q \to \neg(p \vee q)$, $\neg p \vee \neg q \to \neg(p \wedge q)$ ve $\neg(p \wedge q) \to \neg p \vee \neg q$ için `seq -prove` kullanın. Hangilerini türetiyor? Başarısız olan için başarısız dalı okuyun ve yasanın neden sezgici bir ispatı olmadığını açıklamakta kullanın. Sonra aynı yasayı `seq -lk` ile LK içinde türetin.
:::

::: exercise exr:cutel-growth-g4ip {level=2 compute=true}
@sec:cutel-hauptsatz kısmındaki tablonun son sütunu, G4ip'in $\Gamma_n \Rightarrow q_n$ için bulduğu türetimlerin $g_n$ boyutlarını verir. `seq -growth 12` komutunu çalıştırın, $n \geq 1$ için $g_n$'nin kapalı bir formülünü bulun ve bütün değerlerde kontrol edin. Büyümesini @prop:cutel-growth içindeki $10 \cdot 2^n - 9$ ile karşılaştırın.
:::

::: exercise exr:cutel-lean-term {level=2 lean=true}
Lean ve Mathlib içinde $\neg\neg(\neg\neg A \to A)$ önermesini (yirmi formülün 16. formülü) `itauto` ile ispatlayın ve aksiyomlarını yazdırın. Sonra elle bir ispat terimi yazın ve onu da `#print axioms` ile kontrol edin. 20. formül olan $((A \to B) \to B) \to (B \to A) \to A$ üzerinde `itauto` çalıştırın ve neden başarısız olduğunu söyleyin.
:::

::: lean exr:cutel-lean-term
:::

::: exercise exr:cutel-lk-tautology {level=2}
1. $(p \to q) \vee (q \to p)$ formülünü @alg:cutel-lk ile LK içinde elle türetin. `seq -lk` ile kontrol edin.
2. LJ'nin bunu türetemediğini `seq -prove` ve @prop:cutel-disjunction ile gösterin.
:::

::: exercise exr:cutel-admissible-proof {level=3}
1. @prop:cutel-inversion önermesinin 2'den 5'e kadar olan maddelerini ispatlayın.
2. @thm:cutel-admissible ispatında, son kuralı $A$'nın bir kopyası üzerinde işlemeyen durum tek cümleyle geçildi. Bu durumu, $\Gamma$ içindeki bir formül üzerinde işleyen $\mathrm{L}{\to}$ için ve $\mathrm{R}{\to}$ için ayrıntılı yazın.
3. Sağ taraftaki bir formülün zayıflatılması ve daraltılması LJ içinde anlamsızdır. Neden?
:::

::: exercise exr:cutel-hauptsatz-cases {level=3}
@lem:cutel-cut ispatında şu durumları tam olarak yazın ve her yeni kesmede $(|D|, h(d_1) + h(d_2))$ ikilisinin azaldığını kontrol edin.

1. $d_1$'in $\mathrm{L}{\to}$ ile bittiği Durum 1.
2. $d_2$'nin $\Gamma$ içindeki bir formül üzerinde $\mathrm{L}{\to}$ ile bittiği Durum 2.
3. $D = A \vee B$ olan Durum 3.
:::

::: exercise exr:cutel-interpolation-proof {level=3}
1. @thm:cutel-interpolation ispatında, 2. parçadaki formüller için $\mathrm{L}{\vee}$ ve $\mathrm{L}{\to}$ durumlarında $I$'nın atomlarına ilişkin koşulu kontrol edin.
2. 1\. parçadaki $A \to B$ üzerindeki $\mathrm{L}{\to}$ durumunda ispat, sol öncülü öbür yönde böler. Bölmeyi korursa ne ters gider?
3. Teoremi kullanarak şunu gösterin: $A \Rightarrow B$ LJ içinde türetilebiliyorsa ve $A$ ile $B$'nin ortak atomu yoksa, $A \Rightarrow \bot$ ya da $\Rightarrow B$ türetilebilir.
:::

::: exercise exr:cutel-g4ip-terminates {level=3}
1. $\wedge$'ye $w(A \wedge B) = w(A) + w(B) + 1$ ağırlığını verin. O zaman G4ip'in hangi kuralının öncülü sonucundan küçük değildir?
2. Bir sekuentin ağırlıkları toplamının $\mathrm{L}{\vee}{\to}$ altında artabildiğini gösterin. @thm:cutel-g4ip-terminates ispatı neden toplamları değil çoklu kümeleri kullanır?
3. LJ'nin $\mathrm{L}{\to}$ kuralının ağırlığı küçültmediğini, @fig:cutel-loop içindeki sekuentle gösterin.
:::

::: exercise exr:cutel-gentzen1935 {level=4 source=gentzen1935}
Gentzen'in LJ'sinde daraltma bir kuraldır. Kesmenin kabul edilebilirliğini doğrudan ispatlamadı, *mix* adını verdiği bir kuralınkini ispatladı. $D$, $\Delta$ içinde bulunuyorsa, $\Gamma \Rightarrow D$ ve $\Delta \Rightarrow C$ sekuentlerinden mix, $\Gamma, \Delta^* \Rightarrow C$ sonucunu verir. Burada $\Delta^*$, $\Delta$'dan $D$'nin her kopyası çıkarılarak elde edilir.

1. Daraltmanın bir kural olduğu bir hesapta, bir kesmenin sağ öncülü $D$'nin iki kopyasının daraltılmasıyla bitsin. Kesmeyi daraltmanın üstüne taşıyın ve @lem:cutel-cut içindeki ölçünün azalmadığını gösterin.
2. Mix'in böyle bir sorunu olmadığını gösterin: sağ öncülü $D$'nin daraltılmasıyla biten bir mix, sağ öncülü daha alçak olan bir mix'e dönüşür.
3. Zayıflatma ve daraltma varken kesme ile mix'in birbirini türettiğini gösterin.
4. Bizim LJ'mizde daraltma kuralı yoktur. @sec:cutel-structural kısmındaki hangi sonuç, ispatımızda mix'in yerini alır?
:::

::: exercise exr:cutel-dyckhoff1992 {level=4 source=dyckhoff1992}
LJ'nin $\mathrm{L}{\to}$ kuralı döngüye girer, çünkü sol öncülü $A \to B$'yi korur. LJ$^-$, LJ'de $\mathrm{L}{\to}$ yerine şu kuralın konmasıyla elde edilen hesap olsun:
$$ \dfrac{\Gamma \Rightarrow A \qquad \Gamma, B \Rightarrow C}{\Gamma, A \to B \Rightarrow C}. $$

1. LJ$^-$ içindeki her aramanın durduğunu gösterin.
2. LJ$^-$'nin, LJ'nin türettiği $\Rightarrow \neg\neg(p \vee \neg p)$ sekuentini türetemediğini gösterin.
3. $\Rightarrow \neg\neg(p \vee \neg p)$ sekuentini G4ip içinde elle türetin ve `seq -prove` ile karşılaştırın. LJ'de $\neg(p \vee \neg p)$'nin ikinci kullanımının yaptığı işi G4ip'in hangi kuralı yapar?
:::
