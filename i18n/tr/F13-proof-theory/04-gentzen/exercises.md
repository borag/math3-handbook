---
title: Alıştırmalar
source: content/F13-proof-theory/04-gentzen/exercises.md
source_hash: "bbe0681d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:gent-forall-exists {level=1}
$\forall x \, \exists y \, (y = S(x))$'in sonsuz dallı hesapta bir türetimini yazın. Yüksekliği nedir? Neden daha küçük yükseklikli kesmesiz bir türetim yoktur?
:::

::: exercise exr:gent-three-quantifiers {level=1}
$A$, $\forall x \, \exists y \, \forall z \, \bigl( \neg (z < x) \vee z < y \bigr)$ cümlesi olsun. @thm:gent-omega-complete teoreminin vaat ettiği yüksekliği verin ve türetimi betimleyin. $y$ için hangi sayıyı alırsınız?
:::

::: exercise exr:gent-omega-two {level=1}
Sayıları, bütün çift sayılar bütün tek sayılardan önce gelecek biçimde sıralayın ve iki çift ya da iki tek sayıyı bilinen biçimde karşılaştırın. Bu sıralama için bir $y \sqsubset x$ formülünü ve $\mathrm{Prog}_\sqsubset(X)$ cümlesini yazın. $|6|$ ve $|7|$ yerlerini ve sıralamanın tipini hesaplayın. @eq:gent-reach içindeki gösterimle $M_\omega$ içinde hangi sayılar vardır?
:::

::: exercise exr:gent-power-normal-form {level=1}
$2^{\omega \cdot 3 + 2}$'yi normal biçimde yazın. Bir türetimin yüksekliği $\omega \cdot 3 + 2$, kesme rankı 2'dir. @thm:gent-cut-elimination kesmesiz bir türetim için hangi yüksekliği verir?
:::

::: exercise exr:gent-inversion-proof {level=2}

1. @lem:gent-inversion içindeki madde 2 ve 4'ün ispatını ayrıntılı yazın.
2. $\exists$ için bir terslenme var mıdır? $\Gamma$, tek formülü $\neg X(0) \wedge \neg X(1)$ olan küme olsun. $\Gamma, \exists x \, X(x)$'in kesmesiz türetilebilir olduğunu, $\Gamma, X(n)$'nin ise hiçbir $n$ için türetilebilir olmadığını gösterin.
:::

::: exercise exr:gent-induction-rule {level=2}
$\mathcal{L}_A(X)$ dili için @def:focl-calculus içindeki hesabı alın ve $J$, $A(x)$ için @eq:gent-induction-nnf biçimindeki tümevarım aksiyomu olsun.

1. $J$'yi, @eq:gent-induction-rule tümevarım kuralıyla ve kesmesiz türetin.
2. $J$'nin bir öncül olarak kullanılabildiğini varsayın. O zaman tümevarım kuralının yerine tek kesmeli bir türetim konabileceğini gösterin.
3. Tümevarım kuralını bütün formüller için hesaba ekleyin. Bir $A$ cümlesinin, ancak ve ancak $\mathsf{Q}$'nun bazı $B_i$ aksiyomları için $\neg B_1, \dots, \neg B_k, A$ türetilebilirse $\mathsf{PA}(X)$'in bir teoremi olduğunu çıkarın.
:::

::: exercise exr:gent-ti-height {level=2}
$y \sqsubset x$, rankı $r$ olan, $\mathbb{N}$ üzerindeki bağıntısı iyi temelli, $X$'siz bir formül olsun. $P = \mathrm{Prog}_\sqsubset(X)$ ve $c = r + 4$ olsun.

1. $\neg P, X(n)$'nin yüksekliği $c \cdot (|n| + 1)$ olan kesmesiz bir türetimi olduğunu, $n$'nin yeri üzerinde tümevarımla gösterin.
2. $\sigma$, $\sqsubset$'nin tipi olsun. $\mathrm{TI}_\sqsubset(X)$'in yüksekliği $c \cdot \sigma + 3$ olan kesmesiz bir türetimi olduğunu gösterin.
3. Bunu, kodların sıralaması için @thm:gent-boundedness ile karşılaştırın. $\mathrm{TI}_{\prec_{\varepsilon_0}}(X)$ için kesmesiz hangi yükseklikler olanaklıdır?
:::

::: exercise exr:gent-no-free-variable {level=2}
Birisi şöyle yazıyor: “$A(x)$, $X$'siz bir formül olsun. $\neg \mathrm{Prog}_\sqsubset(A), A(n)$'nin yüksekliği $\alpha$ olan kesmesiz bir türetimi varsa $|n| < 2^\alpha$ olur.”

1. $\alpha = 0$ ve sonsuz bir $|n|$ yeri olan bir karşı örnek verin.
2. $X$'siz her $A$ ve iyi temelli bir bağıntıyı tanımlayan her $\sqsubset$ formülü için $\mathrm{TI}_\sqsubset(A)$ cümlesinin sonlu yükseklikli kesmesiz bir türetimi olduğunu gösterin.
3. $X$'in yerine $A$ konursa @thm:gent-boundedness ispatı nerede geçersiz olur?
:::

::: exercise exr:gent-pairs {level=2}
Sayı ikililerini birinci bileşene göre, birinci bileşenler eşitse ikinci bileşene göre karşılaştırın: $c < a$ ise ya da $c = a$ ve $d < b$ ise $(c, d) < (a, b)$'dir. Bu sıralamanın tipi $\omega^2$'dir. $A(x, y)$ bir formül olsun. $\mathsf{PA}(X)$ içinde, kod ve Gentzen sıçraması kullanmadan şunu ispatlayın:
$$ \forall a \, \forall b \, \bigl( \forall c \, \forall d \, ( (c, d) < (a, b) \rightarrow A(c, d) ) \rightarrow A(a, b) \bigr) \rightarrow \forall a \, \forall b \, A(a, b) . $$
Her tümevarımı ve formülünü belirtin. Aynı yöntem $k$ sayılık listeler için kaç tümevarım gerektirir?
:::

::: exercise exr:gent-jump-quantifiers {level=2}
Bir $\Pi_n$ formülü, birincisi $\forall$ olmak üzere, eşit niceleyicilerden oluşan $n$ blokla başlar ve sonrasında yalnızca sınırlı niceleyicileri vardır. $\Sigma_n$ için birinci blok $\exists$'dir. $\mathsf{PA}$'nın, $\zeta \prec \eta$'nın bir $\Sigma_1$ formülüne ve bir $\Pi_1$ formülüne denk olduğunu ispatladığını kullanabilirsiniz.

1. $A$, $n \ge 1$ olan bir $\Pi_n$ formülü olsun. $A'$ Gentzen sıçramasının $\mathsf{PA}$ içinde bir $\Pi_{n + 1}$ formülüne denk olduğunu gösterin.
2. $A$ bir $\Pi_1$ formülü olsun. @thm:gent-lower içindeki $\mathrm{TI}(e_k, A)$ ispatı hangi formüller için olağan tümevarımı kullanır? Yeterince büyük bir $\Pi_m$ sınıfı verin.
:::

::: exercise exr:gent-true-pi-one {level=2}
$B = \forall x \, C(x)$ aritmetiğin doğru bir cümlesi olsun; burada $C(x)$'te yalnızca sınırlı niceleyiciler vardır. $T$, $B$ aksiyomu eklenmiş $\mathsf{PA}(X)$ teorisi olsun.

1. $T$'nin her teoreminin, yüksekliği bir $\omega + m$ ve kesme rankı sonlu olan sonsuz dallı bir türetimi olduğunu gösterin.
2. @cor:gent-below-epsilon ve @thm:gent-ordinal üzerinden adım adım gidin ve $T$'nin ordinalinin $\varepsilon_0$ olduğunu gösterin.
3. $B$ olarak aritmetiğin dilindeki $\mathrm{Con}_{\mathsf{PA}}$ cümlesini alın. $T$, $\mathrm{TI}(\varepsilon_0, X)$'i ispatlar mı? Örnek, “ordinal bir teorinin gücünü ölçer” iddiası hakkında ne söyler?
:::

::: exercise exr:gent-true-any {level=2}
$T$, $\mathcal{L}_A$'nın *bütün* doğru cümleleri aksiyom olarak eklenmiş $\mathsf{PA}(X)$ teorisi olsun.

1. $T$'nin ordinalinin $\varepsilon_0$ olduğunu gösterin.
2. $T$'nin, $X$'siz ve başka serbest değişkeni olmayan her $A(x)$ formülü için $\mathrm{TI}(\varepsilon_0, A)$'yı ispatladığını gösterin.
3. @prop:gent-substitution gereğince $X$ hakkındaki bir teorem, her $A$ hakkında bir teorem verir. Madde 2'den $\mathrm{TI}(\varepsilon_0, X)$'e neden geri dönülemez?
:::

::: exercise exr:gent-next-epsilon {level=3}
$T$, $\mathcal{L}_A(X)$'in bütün $A(x)$ formülleri için, önlerine niceleyiciler konarak kapatılmış $\mathrm{TI}(\varepsilon_0, A)$ aksiyomları eklenmiş $\mathsf{PA}(X)$ olsun. $\varepsilon_1$, $\varepsilon_0 + 1, \; \omega^{\varepsilon_0 + 1}, \; \omega^{\omega^{\varepsilon_0 + 1}}, \dots$ ordinallerinin supremumu olsun. Bu, $\varepsilon_0$'dan sonra $\omega^\varepsilon = \varepsilon$ olan ilk ordinaldir.

1. @exr:gent-ti-height içinde $X$'in yerine bir $A(x)$ formülü koyun. Her yeni aksiyomun, $m$ bir doğal sayı olmak üzere yüksekliği $\varepsilon_0 + m$ olan kesmesiz bir türetimi olduğunu gösterin.
2. $T$'nin ordinalinin en çok $\varepsilon_1$ olduğunu gösterin. Kısım 4.5'in lemmaları bütün ordinaller için geçerlidir.
3. $\varepsilon_1$'in altındaki ordinaller için, $\varepsilon_0$ için yeni bir sembolle kodlar yapın ve $T$'nin ordinalinin $\varepsilon_1$ olduğunu gösterin. $\mathsf{PRA}$'nın onlar için @prop:onot-arithmetization içindeki yasaları ispatladığını kullanabilirsiniz.
:::

::: exercise exr:gent-other-bases {level=3}
@def:gent-names içinde $o(\mathsf{E} h) = \omega^{o(h)}$'dir.

1. Öyle bir $h$ adı bulun ki $o(\mathsf{E} h) = 2^{o(h)}$ alınsaydı @thm:gent-names içindeki madde 3 yanlış olsun.
2. $\alpha = \omega \cdot \beta + n$ için $3^\alpha = \omega^\beta \cdot 3^n$ olsun. Bunun ordinallerin kuvveti olduğunu ve $\alpha, \delta < \gamma$ olduğunda $3^\alpha \oplus 3^\delta < 3^\gamma$ olduğunu gösterin.
3. $o(\mathsf{E} h) = 3^{o(h)}$ ile @thm:gent-names teoreminin doğru kaldığını gösterin. O zaman @eq:gent-small-name içindeki $h$ adı için $\mathsf{E} h$ ve $\mathsf{E}\mathsf{E} h$'nin ordinalleri nedir?
:::

::: exercise exr:gent-pi-one-by-descent {level=3}
$d$, @thm:gent-consistency teoreminin fonksiyonu olsun.

1. $\theta(x)$, $\mathsf{PRA}$'nın niceleyicisiz bir formülü olsun ve $\mathsf{PA}$ onun $\theta^{\circ}(x)$ çevirisini ispatlasın. $\mathsf{PRA}$'nın, $d$ için iniş ilkesiyle birlikte $\theta(x)$'i ispatladığını gösterin. @exr:hilp-pi-one-reflection yardımcı olur.
2. $\mathsf{PRA}$'nın, $d$ için iniş ilkesini $\mathrm{Con}_{\mathsf{PA}}$'dan ispatladığını gösterin. Demek ki iki cümle $\mathsf{PRA}$ içinde denktir.
3. Madde 2, @thm:gent-consistency teoremini değersiz kılar mı? Teoremin bu denkliğe ne eklediğini söyleyin. @prop:onot-pathological ile karşılaştırın.
:::

::: exercise exr:gent-finite-derivations {level=4 source=takeuti1987}
Gentzen'in 1938 tarihli ispatında sonsuz dallı türetim yoktur. Her sonlu türetime bir ordinal verir. Bu alıştırma ona bir kılavuzdur. @def:focl-calculus içindeki hesabı @eq:gent-induction-rule tümevarım kuralıyla alıyoruz. Aksiyom olarak, değişkenlerinin yerine hangi sayılar konursa konsun doğru olan her literal sekuentine de izin veriyoruz. Bir kesmenin ya da bir tümevarımın *derecesi*, formülünün rankıdır. Bir satırın *düzeyi*, altındaki kesmelerin ve tümevarımların derecelerinin en büyüğüdür, altında hiç yoksa 0'dır. $0 = 1$ sekuentinin bir türetimi olduğunu varsayın. $0 = 1$'in $\mathsf{PA}$ içindeki bir ispatı böyle bir türetim verir: $\mathsf{PA}$ aksiyomlarını bu sekuentlerden ve tümevarım kuralından türetin ve onları kesin (@exr:gent-induction-rule ile karşılaştırın). $\mathsf{Q}$ aksiyomlarından yalnızca Q3 ve Q8 bu kurala ihtiyaç duyar.

1. *Bitiş kısmı*, son satıra yalnızca kesmelerden ve tümevarımlardan geçilerek inilen satırlardan oluşur. Bitiş kısmının, bir tümevarımın değişkeni olmayan serbest değişkenlerinin yerine 0 konabileceğini gösterin.
2. Bitiş kısmında bir tümevarım olduğunu varsayın ve en aşağıdakilerden birini alın. Onun $t$ terimi kapalıdır. Tümevarımın yerine, $t$'nin değerinin söylediği sayıda kesme koyun.
3. Bir aksiyom 1 ordinalini alır. $\wedge$, $\vee$, $\forall$ ya da $\exists$ için bir kural, öncüllerinin ordinallerinin doğal toplamına 1 ekler. Öncüllerinin düzeyi $l$, sonucunun düzeyi $k$ olan bir kesme, $l - k$ tane $\omega$ sembolüyle $\omega^{\cdot^{\cdot^{\omega^{\alpha \oplus \beta}}}}$ alır. Adım 2'nin, $t$'nin her değeri için ordinali küçültmesi için bir tümevarım hangi ordinali almalıdır?
4. Bitiş kısmında tümevarım olmadığını varsayın. Bitiş kısmında, iki kesme formülü de bitiş kısmının hemen üstündeki mantık kurallarından gelen bir kesme olduğunu ya da türetimin kısaltılabileceğini gösterin. Bu kesmenin yerine daha küçük bir formül üzerinde bir kesme koyun ve yeni kesme için düzeyin azaldığı yeri bulun.
5. Ordinalin azaldığını gösterin. İspatı hangi ilke tamamlar ve geri kalanını hangi teori ispatlar?
:::

::: exercise exr:gent-twenty {level=2 compute=true}
$C = \forall x \, X(x)$ olsun ve $h_n$, @eq:gent-small-name içindeki adın 3'ün yerine $n$ konmuş biçimi olsun. Programda bu ad `Small(n)`'dir.

1. $\mathsf{E}\mathsf{E} h_8$'den başlayan ve her kuralda birinci öncülü seçen yürüyüşü yazdırın. İlk yirmi adın ordinallerini verin.
2. $n = 1, \dots, 9$ için $\mathsf{E}\mathsf{E} h_n$'den başlayan yürüyüşte kaç ad vardır? Bir formül bulun ve onu @ex:gent-names ile açıklayın.
3. $\wedge$ adımlarının birinde ikinci öncülü seçin. Ne olur?
:::

::: exercise exr:gent-lean-induction {level=2 lean=true}
Lean'de niceleyicili bir formül, örnekleriyle, sayılardan formüllere bir fonksiyon olarak verilebilir.

```lean
inductive Fm
  | pos (n : ℕ) | neg (n : ℕ)
  | and (A B : Fm) | or (A B : Fm)
  | all (A : ℕ → Fm) | ex (A : ℕ → Fm)
```

`Fm.not` değillemesini tanımlayın ve kesmesiz sonsuz dallı hesabı, her kural için bir kurucusu olan tümevarımsal bir `Der : Set Fm → Prop` yüklemi olarak tanımlayın. ω-kuralının kurucusunun argümanı bir fonksiyondur. Zayıflatmayı ve @lem:gent-identity lemmasını ispatlayın. Sonra her `A : ℕ → Fm` için tümevarım aksiyomunun türetilebilir olduğunu ispatlayın.
:::
