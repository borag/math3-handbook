---
title: Alıştırmalar
source: content/F7-type-theory/06-girard-normalization/exercises.md
source_hash: "01c4f990"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:girsn-sets {level=1}
Bu kümelerden hangileri adaydır? Aday olmayan her biri için sağlanmayan koşulu ve koşulun sağlanmadığı bir terim söyleyin.

1. SN içindeki normal biçimdeki terimlerin kümesi.
2. SN içindeki nötr terimlerin kümesi.
3. Normal biçimi $\lambda x.\lambda y.y$ olmayan SN terimlerinin kümesi.
4. $\nu(M) \le 3$ olan $M \in \mathrm{SN}$ terimlerinin kümesi.
:::

::: exercise exr:girsn-universe {level=1}
`girsn -least` programını $(\lambda x.x\,x)\,(\lambda y.y)$ üzerinde, $(\lambda x.\lambda y.y)\,((\lambda z.z)\,w)$ üzerinde ve $x\,((\lambda y.y)\,z)$ üzerinde çalıştırın. Her evrenin her terimi için, terimin neden $\mathrm{N}_0$ içinde olduğunu ya da olmadığını söyleyin.
:::

::: exercise exr:girsn-arrow-example {level=1}
$\lambda x.x\,x$ teriminin $\mathrm{N}_0 \to \mathrm{N}_0$ içinde olduğunu ve $\mathrm{SN} \to \mathrm{SN}$ içinde olmadığını gösterin.
:::

::: exercise exr:girsn-church-steps {level=1}
Church biçiminde F sistemi için, üç adımlı bir indirgemesi olan ve silinmiş hâlinin indirgemesi tek adım olan bir $M$ terimi verin. İndirgemenin hangi adımları @lem:girsn-erasure içindeki $\Lambda(M)$ sayısını azaltır?
:::

::: exercise exr:girsn-k {level=1}
@thm:girsn-adequacy kullanmadan $\lambda x.\lambda y.x$ teriminin $[\![\forall X.\forall Y.X \to Y \to X]\!]\rho$ içinde olduğunu ve $\lambda x.\lambda y.y$ teriminin içinde olmadığını gösterin.
:::

::: exercise exr:girsn-neutral {level=1}
$x$, $\lambda x.x$, $x\,(\lambda y.y)$, $(\lambda x.\lambda y.y)\,z$, $(\lambda x.x\,x)\,y$ ve $\lambda x.(\lambda y.y)\,x$ terimlerinden hangileri nötrdür? Hangileri $\mathrm{N}_0$ içindedir?
:::

::: exercise exr:girsn-cr-graph {level=1}
$M = (\lambda x.x\,y)\,((\lambda z.z)\,((\lambda u.u)\,w))$ teriminin indirgeme çizgesini çizin ve her terimi için $\nu$ değerini verin. Sonra @fig:girsn-conditions içindeki gibi yalnızca CR3 kullanarak $M$'nin her adayda olduğunu gösterin. CR3 terimleri hangi sırayla içeri alır?
:::

::: exercise exr:girsn-tait-agree {level=2}
Basit tipli λ-hesabının atomlarını tip değişkenleri olarak okuyun. Her $X$ için $\rho X = \mathrm{SN}$ olsun. Her basit tip $A$ için $[\![A]\!]\rho = \mathrm{Red}_A$ olduğunu gösterin; burada $\mathrm{Red}_A$, @def:stlc-reducible içindeki kümedir. @thm:girsn-girard ispatının hangi adımları bu durumda @thm:stlc-tait ispatına dönüşür?
:::

::: exercise exr:girsn-reach {level=2}
$E$ bir soyutlama kümesi olsun ve $R_E$, hiçbir indirgemesi $E$ içindeki bir terimde bitmeyen $M \in \mathrm{SN}$ terimlerinin kümesi olsun.

1. $R_E$ kümesinin bir aday olduğunu gösterin.
2. $E$ bütün soyutlamaların kümesiyken $R_E = \mathrm{N}_0$ olduğunu, $E$ boşken $R_E = \mathrm{SN}$ olduğunu gösterin.
3. $R_E$ ile $R_{E'}$ kümelerinin hiçbiri ötekini kapsamayacak şekilde iki soyutlama kümesi $E$ ve $E'$ bulun.
:::

::: exercise exr:girsn-nu {level=2}
$\nu((\lambda x.x\,x)\,((\lambda y.y)\,z))$ değerini elle hesaplayın ve bu uzunlukta bir indirgeme verin. Sonra silinmiş $\overline{2}\,\overline{0}$ teriminin en uzun indirgemesini yazın ve normal sıranın neden daha kısa olduğunu söyleyin. İki değeri de `girsn -nu` ile kontrol edin.
:::

::: exercise exr:girsn-ack-steps {level=2}
`ExampleAckF`, $n \le 3$ için $\mathrm{ack}\,\overline{3}\,\overline{n}$ adımlarını verir. `girsn -ack` ile $\mathrm{ack}\,\overline{3}\,\overline{4}$ ve $\mathrm{ack}\,\overline{4}\,\overline{0}$ için adımları bulun. $m = 3$ satırı boyunca adım sayısının değere oranını karşılaştırın ve $\mathrm{ack}\,\overline{4}\,\overline{1}$ hesabının neden erişilemez olduğunu açıklayın.
:::

::: exercise exr:girsn-ack-stlc {level=2}
@prop:girsn-ackermann içindeki $G$ terimini, Bölüm 2'deki $N_A = (A \to A) \to A \to A$ sayı terimleri için $f : N_A \to N_A$ alarak basit tipli λ-hesabında tiplemeyi deneyin. $G$ teriminin, $B = N_A \to N_A$ olmak üzere $B \to B$ tipinde olamayacağını gösterin; böylece $m\,G\,\mathrm{succ}$ yinelemesinin bu biçimde bir basit tipi yoktur. $\mathrm{ack}$ içinde hangi örnek impredikatifliği kullanır?
:::

::: exercise exr:girsn-lean-cr2 {level=2}
@sec:girsn-lean içindeki Lean koduna bir `App : T → T → T` fonksiyonu ve `Step m m'` önermesinden `Step (App m n) (App m' n)` çıkarılabileceği varsayımını ekleyin. @sec:girsn-candidates içindeki `Arrow R S` okunu tanımlayın ve `S` bir aday olduğunda bunun için CR2'yi ispatlayın. Bunu kendi bilgisayarınızda `lake env lean` ile derleyin.
:::

::: exercise exr:girsn-closed {level=2}
Bu alıştırma, bir adayın neden değişkenleri içermesi gerektiğini gösterir.

1. $S_c$, SN içindeki kapalı terimlerin kümesi olsun. $S_c$ kümesinin CR1 ve CR2'yi sağladığını, CR3'ü sağlamadığını gösterin.
2. Boş kümenin CR1 ve CR2'yi sağladığını, $\emptyset \to \mathrm{SN}$ kümesinin ise CR1'i sağlamadığını gösterin.
3. Bu bölümün ispatlarında bir adayın içinde bir değişken kullanan iki adımı belirtin.
:::

::: exercise exr:girsn-adequacy-trace {level=2}
$\vdash \lambda f.\lambda x.f\,(f\,x) : \mathrm{Nat}$ için Curry biçiminde bir türetim verin. Sonra @fig:girsn-adequacy içinde $\lambda x.x$ için yapıldığı gibi, @thm:girsn-adequacy ispatını bunun üzerinde izleyin: her yargı için ispatın hangi durumunun geçerli olduğunu ve hangi olguyu verdiğini söyleyin.
:::

::: exercise exr:girsn-predicative {level=3}
F$_0$ sistemi, ${\forall}\mathrm{E}$ kuralı yalnızca $\forall$ içermeyen $C$ tipleriyle sınırlanmış F sistemi olsun. Saf terimlerin $\mathrm{Red}_A$ kümelerini, $A$ içindeki $\forall$ sembollerinin sayısı üzerinde, sonra $A$ üzerinde özyineleme ile tanımlayın. $\mathrm{Red}_X = \mathrm{SN}$, $\mathrm{Red}_{A \to B} = \mathrm{Red}_A \to \mathrm{Red}_B$ olsun ve $\mathrm{Red}_{\forall X.A}$, $\forall$ içermeyen her $C$ tipi için $\mathrm{Red}_{A[X := C]}$ içinde olan terimlerin kümesi olsun. Bu kümelerle, F$_0$ sisteminde tiplenebilen her terimin güçlü normalleşen olduğunu ispatlayın. Tanımın neden bütün adaylar üzerinde bir niceleyiciye ihtiyaç duymadığını açıklayın.
:::

::: exercise exr:girsn-monotone {level=3}
Bir tipte $X$'in serbest bulunuşlarının bir işareti vardır. $X$ tipindeki $X$ bulunuşu pozitiftir. $A \to B$ içinde pozitif bulunuşlar, $A$'nın negatif olanları ile $B$'nin pozitif olanlarıdır; negatif bulunuşlar ise $A$'nın pozitif olanları ile $B$'nin negatif olanlarıdır. $Y \ne X$ olmak üzere $\forall Y.A$ içinde bulunuşlar $A$'nınkilerle aynıdır. $\rho$ ve $\rho'$, $X$ dışında aynı olan ve $\rho X \subseteq \rho' X$ sağlayan değerlemeler olsun.

1. $A$ içinde $X$'in negatif serbest bulunuşu yoksa $[\![A]\!]\rho \subseteq [\![A]\!]\rho'$ olduğunu, pozitif serbest bulunuşu yoksa $[\![A]\!]\rho' \subseteq [\![A]\!]\rho$ olduğunu gösterin.
2. $[\![\forall Y.(X \to Y) \to Y]\!]\rho$ kümesinin $\rho X$ ile birlikte büyüdüğünü çıkarın.
3. $\rho X = \mathrm{N}_0$ ve $\rho' X = \mathrm{SN}$ için $[\![X \to X]\!]\rho$ ile $[\![X \to X]\!]\rho'$ kümelerinden hiçbirinin ötekini kapsamadığını gösterin.
:::

::: exercise exr:girsn-gallier1990 {level=4 source=gallier1990}
Bir $S$ terim kümesi şu koşulları sağlıyorsa doymuştur: $S \subseteq \mathrm{SN}$ olmalı; her $x$ değişkeni ve tüm $N_1, \dots, N_k \in \mathrm{SN}$ için $x\,N_1 \cdots N_k \in S$ olmalı; ve $P[x := N]\,N_1 \cdots N_k \in S$ ile $N \in \mathrm{SN}$ olduğunda $(\lambda x.P)\,N\,N_1 \cdots N_k \in S$ olmalı. SN kümesinin doymuş olduğunu, doymuş kümelerin @sec:girsn-candidates içindeki ok altında ve boş olmayan kesişimler altında kapalı olduğunu ve @lem:girsn-abstraction lemmasının doymuş kümeler için geçerli olduğunu gösterin. @thm:girsn-girard ispatının, adayların yerine doymuş kümelerle de işlediği sonucuna varın. Her aday doymuş mudur?
:::
