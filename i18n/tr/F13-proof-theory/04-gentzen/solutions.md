---
title: Çözümler
source: content/F13-proof-theory/04-gentzen/solutions.md
source_hash: "ae15ef75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gent-opening

1. Kesmeler $0 + 0 = 0$ ve $0 + S(0) = S(0)$ üzerindedir. Satır 1'i, $y = 0$ ve $y = S(0)$ için satır 2 ile birleştirirler ve 2'nin sayı terimi için $0 + 2 = 2$'yi verirler. Satır 5'in kesmesi kalır ve artık yukarı taşınabilir.
2. Kapalı terimler için. Böyle bir $t$ teriminin bir $n$ değeri vardır ve $n$ kesme $A(\bar{n})$'ye götürür. $A(\bar{n})$'den $A(t)$'ye geçiş yalnızca kapalı terimler arasındaki denklemleri gerektirir. $t$ bir değişken içeriyorsa kaç kesme alınacağı bilinmez.
3. Hayır. Teorem, *aritmetiğin* hiçbir formülünün aritmetik cümlelerinin doğruluğunu tanımlamadığını söyler. Kümeler teorisi kendi dilinin bir formülünü kullanır.
:::

::: answer chk:gent-pax

1. Birinci formül saf mantığın bir teoremidir. İkincisi bir teorem değildir, çünkü $(\mathbb{N}, \emptyset)$'de yanlıştır.
2. Hayır. Her $x$ sayısının $S(x)$ önceli vardır, bu yüzden bağıntı iyi temelli değildir. $M = \emptyset$ için $\mathrm{Prog}_\sqsubset(X)$ formülü doğrudur: $x$'in önceli hiçbir zaman $M$ içinde değildir. Ama $\forall x \, X(x)$ yanlıştır.
3. Bütün sayılar. Hiçbir kod 0'ın altında değildir, bu yüzden hiçbir sayının önceli yoktur ve ilerleyici bir küme, önceli olmayan her sayıyı içerir.
:::

::: answer chk:gent-omega-rule

1. Her $n$ için $\bar{n} < \overline{n + 1}$ literali doğrudur, dolayısıyla bir aksiyomdur. Bir $\exists$ adımı, yüksekliği 1 olan $\exists y \, (n < y)$'yi verir ve ω-kuralı, yüksekliği 2 olan cümleyi verir.
2. Evet. $X(n), \neg X(n)$ bir aksiyomdur. Bir $\exists$ adımı, yüksekliği 1 olan $X(n), \exists x \, \neg X(x)$'i verir. ω-kuralı, yüksekliği 2 olan sekuenti verir.
3. $X(n)$ literali, bir $X(n), \neg X(n)$ aksiyomu için gerekli olabilir. Onsuz sekuent, $\neg X(n)$ gibi, türetilemez olabilir.
4. Bütün $n$'lerin üstündeki en küçük ordinal $\omega$'dır.
:::

::: answer chk:gent-embedding

1. Aksiyomların yükseklikleri $\omega + 5$ ve $\omega + 7$'dir. İki kesme $\omega + 9$ verir.
2. Öncüllerin yükseklikleri sonlu $2r + 2n$ sayılarıdır ve sonucun yüksekliği onların üstündeki en küçük ordinaldir. Bu, $\omega$'dır. Ordinal toplamı da aynısını verir, çünkü $2r + \omega = \omega$'dır.
3. $\forall$ kuralında. Farklı $n$ sayıları için öncüllerin yan formülleri olan $\Gamma\sigma$ aynı olmalıdır. $y$, $\Gamma$ içinde serbest olsaydı bunlar $n$'ye bağlı olurdu.
:::

::: answer chk:gent-elimination

1. $2_3(\omega + 1)$'i kullanırız. Adımlar $2^{\omega + 1} = \omega \cdot 2$, sonra $2^{\omega \cdot 2} = \omega^2$, sonra $2^{\omega^2} = 2^{\omega \cdot \omega} = \omega^\omega$'dır.
2. Sağ türetimin, yüksekliği $\beta' < \beta$ olan bir öncülü vardır, dolayısıyla $\beta \ne 0$'dır. Doğal toplam her argümanda kesin artar, bu yüzden $\alpha = \alpha \oplus 0 < \alpha \oplus \beta$ olur.
3. Esas formül $C$ ise ve roller değişirse $\alpha' < \alpha$ için $\alpha' + \beta < \alpha + \beta$ gerekir. Bu, olağan toplam için yanlıştır: $0 + \omega = 1 + \omega$.
4. @cor:gent-below-epsilon gereğince her adım $\varepsilon_0$'ın altındaki bir ordinalden yine $\varepsilon_0$'ın altındaki bir ordinale götürür ve yalnızca $\rho$ adım vardır.
:::

::: answer chk:gent-boundedness

1. 5'in önceli 3'tür, 3'ünki 1'dir. Demek ki $|5| = 2$'dir. Genel olarak $|2k| = |2k + 1| = k$'dir ve tip $\omega$'dır.
2. $\neg P$, $\neg X(x)$ literalini içerir ve pozitif değildir. Ayrıca teorem hiçbir şey söylemezdi. En az bir sayının yeri $\gamma$ olduğunda $\neg P$ formülü $(\mathbb{N}, M_\gamma)$'da doğrudur.
3. Önce $\beta$'nın kendisi, sonra $\beta' = \beta + 2^{\alpha'}$.
4. Sıralamanın tipi $\omega$'dır, dolayısıyla $\mathsf{PA}$'nın ordinali en az $\omega$'dır.
:::

::: answer chk:gent-jump

1. $A'(1)$: $A$ bir $\eta$ yerinin altında geçerliyse $\eta + \omega$'nın altında da geçerlidir. $\mathrm{TI}(1, A')$: $A'$ ilerleyiciyse $A'(0)$ geçerlidir. @lem:gent-jump gereğince ondan $\mathrm{TI}(\omega, A)$ çıkar.
2. Hepsi, çünkü $A(\zeta)$ bütün $\zeta$ için doğrudur.
3. Üç. $e_2 = \omega^{\omega^\omega} < \alpha < e_3$'tür.
4. $\delta \ne 0$ durumunda, $A$'nın $\eta + \omega^{\xi'} \cdot k$'nin altında geçerli olduğunu söyleyen $B(k)$ formülü için.
:::

::: answer chk:gent-names

1. Son kural, esas formülü $\forall x \, X(x)$ olan ω-kuralıdır. $n$ numaralı parça $\mathsf{E}\mathsf{E}\,\mathsf{Ex}^n(\mathsf{Id}(X(n)))$'dir. Formülün rankı 1'dir, bu yüzden $\mathsf{Id}$'nin ordinali 2'dir ve adınki $\omega^{\omega^2}$'dir.
2. O zaman $\neg C$ de bir literaldir ve hiçbir kuralın esas formülü bir literal değildir.
3. $B_j$ üzerindeki kesme, $\neg B_j$'yi son sekuentten kaldırır. Bütün kesmelerden sonra hiçbiri kalmaz ve $\mathsf{E}$ son sekuenti değiştirmez.
4. Bir kesmedeki yineleme. İki parçanın da ordinali $\omega$ ise $o(h) = \omega + 1$'dir, ama yeni parçanınki $\omega \oplus \omega = \omega \cdot 2$'dir ve bu daha büyüktür.
:::

::: answer chk:gent-computing

1. `case r.Kind == AxR:` ve `return h.Sub[0].Rule()` satırları; burada `r`, ikinci adın kuralıdır.
2. Yürüyüşteki her sekuentte yanlış $\bar{0} = \bar{1}$ literalinden başka formül yoktur ve bu bir aksiyom değildir. Ama yürüyüş bitmek zorundadır. Demek ki böyle bir ad yoktur.
3. `h1.Rule()`; burada `h1`, ifadenin bir parçası olan `h.Sub[1]`'dir.
:::

## Alıştırmalar

::: solution exr:gent-forall-exists
$\overline{n + 1} = \overline{n + 1}$ literali doğrudur. $n + 1$ sayısıyla bir $\exists$ adımı $\exists y \, (y = \overline{n + 1})$'i verir ve bu, ω-kuralının $n$ numaralı öncülüdür. Yükseklik 2'dir.

Son sekuentin tek bir formülü vardır ve bu bir literal değildir. Demek ki bir aksiyom değildir ve son kural ω-kuralıdır. $n$ numaralı öncül, $\forall x \, \exists y \, (y = S(x))$ ve $\exists y \, (y = \overline{n + 1})$ formüllerinden oluşan iki elemanlı kümenin bir alt kümesidir. Bu da bir aksiyom değildir, dolayısıyla yüksekliği en az 1'dir. Bu yüzden sonucun yüksekliği en az 2'dir.
:::

::: solution exr:gent-three-quantifiers
Rank 4'tür, dolayısıyla yükseklik 4'tür. $x = n$ için $y = n$ alın. Her $z = k$ için $\neg (\bar{k} < \bar{n})$ ve $\bar{k} < \bar{n}$ literallerinden biri doğrudur ve bir aksiyomdur. Bir $\vee$ adımı 1 yüksekliğini, $z$ için ω-kuralı 2'yi, $\exists$ adımı 3'ü ve $x$ için ω-kuralı 4'ü verir. Her $y \ge n$ sayısı da işe yarardı.
:::

::: solution exr:gent-omega-two
$G(x)$, $\exists z \, (x = z + z)$ formülü olsun. O zaman $y \sqsubset x$ şudur:
$$ \bigl( G(y) \wedge \neg G(x) \bigr) \vee \bigl( y < x \wedge ( G(y) \leftrightarrow G(x) ) \bigr) , $$
ve $\mathrm{Prog}_\sqsubset(X)$, $\forall x \, ( \forall y \, (y \sqsubset x \rightarrow X(y)) \rightarrow X(x) )$'tir. 6'nın öncelleri 0, 2 ve 4'tür, bu yüzden $|6| = 3$'tür. 7'nin öncelleri bütün çift sayılar ile 1, 3, 5'tir, bu yüzden $|7| = \omega + 3$'tür. Tip $\omega \cdot 2$'dir. $M_\omega$ kümesi çift sayılardan oluşur.
:::

::: solution exr:gent-power-normal-form
$2^{\omega \cdot 3 + 2} = (2^\omega)^3 \cdot 4 = \omega^3 \cdot 4$. İkinci adım $2^{\omega^3 \cdot 4} = (2^{\omega^3})^4$ verir. $\omega^3 = \omega \cdot \omega^2$ olduğundan $2^{\omega^3} = \omega^{\omega^2}$ olur. Demek ki yükseklik $\omega^{\omega^2 \cdot 4}$'tür.
:::

::: solution exr:gent-inversion-proof

1. *Madde 2.* $\alpha$ üzerinde tümevarım kullanır ve iddiayı $A$ için gösteririz. $\Gamma, A \wedge B$ bir aksiyomsa bunun için gereken literaller $\Gamma$ içindedir, dolayısıyla $\Gamma, A$ bir aksiyomdur. Esas formül $A \wedge B$ ise öncüllerden biri, zayıflatmadan sonra, yüksekliği bir $\alpha_0 < \alpha$ olan $\Gamma, A \wedge B, A$'dır. Hipotez, yüksekliği $\alpha_0$ olan $\Gamma, A$'yı, zayıflatma da $\alpha$ yüksekliğini verir. Değilse hipotezi her öncül için, sonra da aynı kuralı kullanın. *Madde 4.* $A \vee B$'nin yerine $A, B$ konmuş olarak aynısıdır. Esas formül $A \vee B$ ise öncül $\Gamma, A \vee B, A$ ya da $\Gamma, A \vee B, B$'dir. Hipotez iki durumda da $\Gamma, A, B$'yi verir.
2. $\neg X(0), X(0)$ bir aksiyomdur ve bir $\exists$ adımı $\neg X(0), \exists x \, X(x)$'i verir. Aynı biçimde $\neg X(1), \exists x \, X(x)$'i elde ederiz. $\wedge$ adımı $\Gamma, \exists x \, X(x)$'i verir. Şimdi $\Gamma, X(n)$'ye bakın. $n = 0$ için $M = \{1\}$, $n \ne 0$ için $M = \{0\}$ alın. $(\mathbb{N}, M)$'de $\Gamma$'nın formülü yanlıştır ve $X(n)$ yanlıştır. @prop:gent-omega-sound gereğince sekuent türetilebilir değildir. $\exists$ kuralı bir seçim yapar ve seçim farklı dallarda farklı olabilir.
:::

::: solution exr:gent-induction-rule
$E = \exists x \, (A(x) \wedge \neg A(S(x)))$ olsun.

1. $\Gamma = \neg A(0), E$ olsun. $\Gamma, A(0)$ sekuenti @lem:focl-identity gereğince türetilebilirdir. Aynı lemma $A(y), \neg A(y)$ ve $\neg A(S(y)), A(S(y))$'yi verir. Bir $\wedge$ adımı ve bir $\exists$ adımı $E, \neg A(y), A(S(y))$'yi verir. $y$ değişkeni $\Gamma$ içinde serbest değildir. Demek ki tümevarım kuralı, yeni bir $z$ değişkeniyle $\Gamma, A(z)$'yi, sonra $\Gamma, \forall x \, A(x)$'i verir. Dört $\vee$ adımı, @lem:gent-induction içindeki gibi, $J$'yi verir.
2. $\Gamma, A(0)$ ve $\Gamma, \neg A(y), A(S(y))$ verilmiş olsun. İkinci sekuentten iki $\vee$ adımıyla $\Gamma, \neg A(y) \vee A(S(y))$'yi, sonra $\Gamma, \forall x \, (\neg A(x) \vee A(S(x)))$'i elde ederiz. Birinci sekuentle birlikte bir $\wedge$ adımı $\Gamma, A(0) \wedge \forall x \, (\neg A(x) \vee A(S(x)))$'i verir. $A(t), \exists x \, \neg A(x)$ de türetilebilirdir. Bir $\wedge$ adımı daha $\Gamma, A(t), \neg J$'yi verir, çünkü $\neg J$ bu iki formülün tümel evetlemesidir. $J$ ile bir kesme $\Gamma, A(t)$'yi verir.
3. $A$ bir teorem olsun. @prop:gent-calculus gereğince, $B_i$'lerin bazılarının tümevarım aksiyomu olduğu bir $\neg B_1, \dots, \neg B_k, A$ sekuenti türetilebilirdir. Madde 1 gereğince bu $B_i$'ler, önlerindeki niceleyicilerle birlikte, kuralla türetilebilirdir. Kesmeler onları kaldırır. Tersine, kurallı bir türetim, madde 2 gereğince tümevarım aksiyomlarından bir türetime dönüşür. $J$'nin serbest değişkenleri için $J$'nin kapanışını kullanın. Demek ki türetilebilir her sekuent, $\mathsf{PA}(X)$ aksiyomlarının bir sonucudur.
:::

::: solution exr:gent-ti-height

1. İddia bütün $m \sqsubset n$ için geçerli olsun. Her $m$ için $\neg P, \neg (m \sqsubset n) \vee X(m)$'nin yüksekliği $c \cdot |n| + r + 1$ olan bir türetimi olduğunu gösteririz. $m \sqsubset n$ ise $\neg P, X(m)$'nin yüksekliği $c \cdot (|m| + 1) \le c \cdot |n|$'dir ve bir $\vee$ adımı kullanırız. Değilse $\neg (m \sqsubset n)$ doğrudur ve @thm:gent-omega-complete gereğince yüksekliği $r$'dir; yine bir $\vee$ adımı kullanırız. ω-kuralı, yüksekliği $c \cdot |n| + r + 2$ olan $\neg P, F(n)$'yi verir. $\neg X(n), X(n)$ sekuenti bir aksiyomdur. Bir $\wedge$ adımı ve esas formülü $\neg P$ olan bir $\exists$ adımı, yüksekliği $c \cdot |n| + r + 4 = c \cdot (|n| + 1)$ olan $\neg P, X(n)$'yi verir.
2. Her $n$ için $|n| + 1 \le \sigma$'dır, dolayısıyla bütün bu yükseklikler en çok $c \cdot \sigma$'dır. ω-kuralı, yüksekliği $c \cdot \sigma + 1$ olan $\neg P, \forall x \, X(x)$'i verir. İki $\vee$ adımı cümleyi verir.
3. $c \cdot \varepsilon_0 = \varepsilon_0$'dır ve $c \cdot (|n| + 1)$ yüksekliklerinin hepsi $\varepsilon_0$'ın altındadır. Demek ki ω-kuralı $\varepsilon_0$ yüksekliğini verir ve cümlenin yüksekliği $\varepsilon_0 + 2$'dir. Öbür yandan, yüksekliği $\alpha$ olan bir türetim bütün $n$ için $|n| < 2^\alpha$ verir. Demek ki $\varepsilon_0 \le 2^\alpha$ olur ve bu, $\alpha < \varepsilon_0$ için yanlıştır. $\varepsilon_0 + 2$'den başlayan yükseklikler olanaklıdır, $\varepsilon_0$'ın altındakiler değildir.

   Daha fazlası söylenebilir: En küçük yükseklik $\varepsilon_0 + 1$'dir. Cümle bir tikel evetlemedir, dolayısıyla son adım bir $\vee$ adımıdır. Terslenme gereğince öncülü, her $n$ için $\neg P, X(n)$'nin aynı yükseklikte bir türetimini verir. Demek ki öncülün yüksekliği en az $\varepsilon_0$'dır. $\varepsilon_0 + 1$'e ulaşmak için, $\neg P$ parçasıyla $\vee$ adımını ω-kuralının altında değil, her öncülünde yapın.
:::

::: solution exr:gent-no-free-variable

1. $A(x)$, $x = x$ olsun ve @exr:gent-omega-two içindeki sıralamayı ve $n = 1$'i alın. Sekuent $\bar{1} = \bar{1}$ doğru literalini içerir, dolayısıyla bir aksiyomdur. Ama $|1| = \omega$'dır.
2. Bağıntı iyi temellidir, dolayısıyla $\mathrm{TI}_\sqsubset(A)$, $X$'siz doğru bir cümledir. @thm:gent-omega-complete gereğince yükseklik olarak rankı yeter.
3. Esas formülün $\neg P$ olduğu durumda. Orada $F(s)$ doğrudur ve $X = M_\gamma$ için bu, $s$'nin bütün öncellerinin yerinin $\gamma$'nın altında olduğunu söyler. $X$'in yerinde $A$ varsa yalnızca $A$'nın $s$'nin öncelleri için geçerli olduğunu söyler. Bu, $|s|$ için bir sınır vermez. $A(n)$ olan $n$'lerin kümesi, $M_\gamma$ gibi yükseklikle büyümez.
:::

::: solution exr:gent-pairs
Koşullu önermenin öncülünü varsayalım ve ona ilerleyici diyelim. Dış tümevarım, $G(a) = \forall c < a \, \forall d \; A(c, d)$ formülü için $a$ üzerindedir. $G(0)$ geçerlidir. $G(a)$ geçerli olsun. İç tümevarım, $H(b) = \forall d < b \; A(a, d)$ formülü için $b$ üzerindedir. $H(0)$ geçerlidir. $H(b)$ geçerliyse $A(c, d)$, bütün $(c, d) < (a, b)$ için geçerlidir: $c < a$ için $G(a)$ gereğince, $c = a$ için $H(b)$ gereğince. Demek ki $A(a, b)$ geçerlidir ve bu, $H(b + 1)$'i verir. İç tümevarım $\forall b \, H(b)$'yi, dolayısıyla bütün $d$ için $A(a, d)$'yi verir ve bu, $G(a + 1)$'dir. Dış tümevarım, iddia olan $\forall a \, G(a)$'yı verir.

$k$ sayılık listeler için, her biri öbürünün içinde olan $k$ tümevarım gerekir. Bu, her $k$ için $\omega^k$'ye kadar sonlu ötesi tümevarımı ispatlar. $\omega^\omega$ için tümevarımların sayısı sabit olmazdı.
:::

::: solution exr:gent-jump-quantifiers

1. $A'(\xi)$, $\forall \eta \, \bigl( \exists \zeta \, (\zeta \prec \eta \wedge \neg A(\zeta)) \vee \forall \zeta \, (\zeta \prec \eta + \omega^\xi \rightarrow A(\zeta)) \bigr)$'ya denktir. Parantez içindeki birinci parça bir $\Sigma_n$ formülüne, ikincisi bir $\Pi_n$ formülüne denktir. İkisi de $\Pi_{n + 1}$ formüllerine denktir, tikel evetlemeleri de öyledir. Öndeki $\forall \eta$ niceleyicisi birinci bloka katılır.
2. Madde 1 gereğince $k$. Gentzen sıçraması olan $A^{(k)}$, bir $\Pi_{k + 1}$ formülüne denktir. $\mathrm{TI}(\omega, A^{(k)})$, “$A^{(k)}$, $n$'nin altında geçerlidir” için olağan tümevarımla ispatlanır. @lem:gent-jump, $j < k$ olmak üzere “$A^{(j)}$, $\eta + \omega^{\xi'} \cdot i$'nin altında geçerlidir” için olağan tümevarımı kullanır; burada değişken $i$'dir. Bunların hepsi $\Pi_{k + 1}$ formüllerine denktir. Demek ki $\Pi_{k + 1}$ formülleri için tümevarım yeterlidir.
:::

::: solution exr:gent-true-pi-one

1. $B$ doğrudur ve $X$'sizdir. @thm:gent-omega-complete gereğince sonlu yükseklikli kesmesiz bir türetimi vardır. @thm:gent-embedding ispatında $B$'yi $\mathsf{Q}$ aksiyomları gibi kesin. Yükseklik yine $\omega + m$'dir.
2. Kesmelerin elenmesi aksiyomlara bakmaz, dolayısıyla $T$'nin bir $A$ teoreminin, yüksekliği $\varepsilon_0$'ın altında olan kesmesiz bir türetimi vardır. $B$ doğrudur, dolayısıyla $T$'nin bütün teoremleri her $M$ için $(\mathbb{N}, M)$'de doğrudur. @thm:gent-ordinal ispatının geri kalanı değişmez. Demek ki ordinal en çok $\varepsilon_0$'dır. En az $\varepsilon_0$'dır, çünkü $T$, $\mathsf{PA}(X)$'i içerir.
3. Hayır. $\prec_{\varepsilon_0}$ sıralamasının tipi $\varepsilon_0$'dır ve madde 2 yalnızca daha küçük tiplere izin verir. Ama $T$, $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar, $\mathsf{PA}$ ise ispatlamaz. Demek ki ordinali aynı olan iki teorinin aritmetik teoremleri farklı olabilir. Ordinal, bir teorinin keyfî kümeler için hangi iyi sıralamaları ispatlayabildiğini ölçer.
:::

::: solution exr:gent-true-any

1. $T$ içindeki bir ispat sonlu sayıda doğru cümle kullanır. @thm:gent-omega-complete gereğince her birinin sonlu yükseklikli bir türetimi vardır. Demek ki @exr:gent-true-pi-one çözümü yine geçerlidir.
2. Kodlar @thm:onot-order-type gereğince iyi sıralıdır, dolayısıyla $\mathrm{TI}(\varepsilon_0, A)$ doğrudur. $X$'sizdir, dolayısıyla $T$'nin bir aksiyomudur.
3. Madde 2'de her $A$ formülünün kendi aksiyomu vardır ve aksiyom, $A$'nın tanımladığı tek kümeden söz eder. $\mathrm{TI}(\varepsilon_0, X)$ bütün sayı kümelerinden söz eder ve bunların çoğunu hiçbir formül tanımlamaz. Madde 1 ve $T$ için @thm:gent-ordinal gereğince onun bir ispatı yoktur.
:::

::: solution exr:gent-next-epsilon

1. $q$, $A$'nın rankı olsun. @exr:gent-ti-height çözümünde $X$ yerine $A$ koyun. Tek değişiklik $\neg X(n), X(n)$ aksiyomudur. Onun yerinde, yüksekliği $2q$ olan $\neg A(n), A(n)$ vardır. $c = r + 2q + 4$ ile aynı hesap, her $n$ kodu için, yüksekliği $c \cdot (|n| + 1) < \varepsilon_0$ olan $\neg \mathrm{Prog}(A), A(n)$'yi verir. Formülün $\operatorname{Code}(x)$ parçalarının bedeli sonlu sayıda adımdır ve daha büyük bir $c$ sayısı onları karşılar. ω-kuralı $\varepsilon_0$ yüksekliğini verir; $\vee$ adımları ve öndeki niceleyiciler için olan adımlar sonlu bir sayı ekler.
2. Madde 1 ve @thm:gent-embedding ispatı gereğince $T$'nin her teoreminin, yüksekliği bir $\varepsilon_0 + m$ ve kesme rankı bir $\rho$ olan bir türetimi vardır. Herhangi iki ordinalin doğal toplamı, $\omega$ tabanındaki normal biçimleriyle tanımlanır ve yasaları genel olarak geçerlidir. Demek ki @thm:gent-cut-elimination, yüksekliği $2_\rho(\varepsilon_0 + m)$ olan kesmesiz bir türetim verir. $\gamma < \varepsilon_1$ ise $2^\gamma \le \omega^\gamma < \varepsilon_1$ olur, çünkü $\varepsilon_1$, ikinci elemandan başlayarak her elemanı, $\omega$'nın kendinden önceki eleman kadar kuvveti olan bir dizinin supremumudur. $T$'nin bütün aksiyomları her $(\mathbb{N}, M)$'de doğrudur. Demek ki @thm:gent-boundedness, @thm:gent-ordinal içindeki gibi, $\varepsilon_1$'in altında tipler verir.
3. Kodlar $0$, yeni $e$ sembolü ve $\omega^a$ kuvvetleri ile $e$ sembollerinin artmayan toplamlarıdır. $e$ sembolü $\omega^e$ kuvveti gibi karşılaştırılır ve $\omega^e$ ifadesinin kendisine izin verilmez, çünkü $\omega^{\varepsilon_0} = \varepsilon_0$'dır. $e$'nin altındaki kodlar eski kodlardır. $T$ içinde $A$ ilerleyici olsun. $\mathrm{TI}(\varepsilon_0, A)$ aksiyomu bütün $\zeta \prec e$ için $A(\zeta)$'yı, dolayısıyla $A(e)$'yi verir. Bu, her $A$ için $\mathrm{TI}(\varepsilon_0 + 1, A)$'yı ispatlar. @lem:gent-jump yalnızca kodların yasalarını kullanır, dolayısıyla yeni kodlar için de geçerlidir. @thm:gent-lower içindeki gibi, $\varepsilon_1$'i tanımlayan dizideki her $\alpha$ için, sonra her $\alpha < \varepsilon_1$ için $\mathrm{TI}(\alpha, A)$'yı elde ederiz. @cor:gent-ordinal-of-pa içindeki gibi ordinal $\varepsilon_1$'dir.
:::

::: solution exr:gent-other-bases

1. $C = \forall x \, X(x)$ ve $h = \mathsf{K}_C(\mathsf{Id}(C), \mathsf{Id}(C))$ olsun. Parçaların ordinali 2'dir ve $o(h) = 3$'tür. $\mathsf{E} h$'nin parçası $\mathsf{R}_C(\mathsf{E} \, \mathsf{Id}(C), \mathsf{E} \, \mathsf{Id}(C))$'dir. 2'nin kuvvetleriyle ordinali $2^2 \oplus 2^2 = 8$, $\mathsf{E} h$'ninki de $2^3 = 8$ olurdu. Ordinal azalmazdı.
2. $3^\omega = \sup_n 3^n = \omega$'dır. Demek ki @prop:oar-exp-laws gereğince $3^{\omega \cdot \beta + n} = (3^\omega)^\beta \cdot 3^n = \omega^\beta \cdot 3^n$ olur. $\alpha \le \delta < \gamma$ ve $\delta = \omega \cdot \beta + n$ olsun. O zaman $3^\alpha \oplus 3^\delta \le 3^\delta \oplus 3^\delta = \omega^\beta \cdot (2 \cdot 3^n)$ olur. Bu, $\omega^\beta \cdot 3^{n + 1} = 3^{\delta + 1} \le 3^\gamma$'dan küçüktür.
3. @thm:gent-names ispatı, $o(\mathsf{E} h)$'deki kuvvet hakkında iki olgu kullanır: kesin monotondur ve daha küçük iki kuvvetin doğal toplamı büyük kuvvetin altındadır. Madde 2 ikisini de verir ve $\mathsf{PRA}$ onları kodların yasalarından ispatlayabilir. @eq:gent-small-name içindeki ad için $o(h) = \omega + 1$'dir. Demek ki $\mathsf{E} h$'nin ordinali $3^{\omega + 1} = \omega \cdot 3$, $\mathsf{E}\mathsf{E} h$'ninki $3^{\omega \cdot 3} = \omega^3$'tür.
:::

::: solution exr:gent-pi-one-by-descent

1. @thm:gent-consistency gereğince $\mathsf{PRA}$, ilkeyle birlikte $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlar. $\mathsf{PA} \vdash \theta^{\circ}(x)$ olduğundan, @exr:hilp-pi-one-reflection içindeki madde 3 gereğince $\mathsf{PRA} \vdash \mathrm{Con}_{\mathsf{PA}} \rightarrow \theta(x)$ olur.
2. $\mathrm{Con}_{\mathsf{PA}}$ geçerliyse hiçbir $p$, $0 = 1$'in bir ispatı değildir. Demek ki $d$'nin tanımı gereğince bütün $p$ ve $i$ için $d(p, i) = 0$'dır. O zaman $d(p, 1) \prec d(p, 0)$ yanlıştır ve $i = 0$, iniş ilkesi için bir tanıktır.
3. Cümle olarak ikisi $\mathsf{PRA}$ üzerinde aynı şeyi söyler. Teorem daha fazlasını gösterir: $0 = 1$'in bir ispatı, tek bir sabit sıralamada azalan bir dizi verirdi. Kodların sıralaması $\mathsf{PA}$ hiç düşünülmeden tanımlanmıştır ve onu kendi başına anlarız. @prop:onot-pathological içinde ise sıralama, tutarlılık önermesinden yapılmıştı ve ondan $\mathsf{PA}$ hakkında hiçbir şey öğrenilmez. *Bütün* fonksiyonlar için iniş ilkesi ya da $\mathrm{TI}(\varepsilon_0, A)$ şeması ispatlardan hiç söz etmez ve $d$ için ilkeyi gerektirir.
:::

::: solution exr:gent-finite-derivations
İpuçları. Tam ispat, iki yanlı sekuentler için, Takeuti'nin kitabının Kısım 12'sindedir [@takeuti1987].

1. Bitiş kısmında $\forall$ adımı yoktur, dolayısıyla orada, tümevarımlardakiler dışında, özdeğişken olarak hiçbir değişkene ihtiyaç yoktur.
2. Öncüller $\Gamma, A(0)$ ve $\Gamma, \neg A(y), A(S(y))$'dir. $n$, $t$'nin değeri olmak üzere, ikinci türetimin kopyalarında $y$ yerine $0, 1, \dots, n - 1$ koyun. Bu, ordinalleri değiştirmez. $A(\bar{n})$'den $A(t)$'ye geçiş, ordinali bir doğal sayı olan tümevarımsız sonlu bir türetimdir.
3. $\alpha$ ve $\beta$ öncüllerin ordinalleri, $\omega^\mu$ ise $\alpha \oplus \beta$'nın en büyük terimi olsun. $\alpha$'nın, $\beta$'nın sonlu sayıda kopyasının ve sonlu bir sayının doğal toplamı $\omega^{\mu + 1}$'in altındadır. Bu yüzden tümevarıma, $\alpha \oplus \beta$'nın yerine $\omega^{\mu + 1}$ konmuş olarak bir kesmenin alacağı ordinali verin.
4. Bitiş kısmındaki bir kesmenin bir formülü yalnızca aksiyomlardan geliyorsa kesmeyi kaldırın. Doğru kesmeyi bulmak için son satırdan yukarı çıkın. Her kesmede, bir mantık kuralından gelen bir formül içeren bir öncülü alın. $C_k$ üzerindeki yeni kesme için, eski kesmeden, düzeyi $C$'nin rankından küçük olan ilk satıra inin. Yeni kesmeyi, üstünde türetimin iki kopyasıyla, oraya koyun.
5. Her kopyada bir mantık kuralı eksiktir, bu yüzden iki kopyanın buluştuğu satırda kopyanın ordinali daha küçüktür. Orada düzey azalır, dolayısıyla önde yeni bir $\omega$ sembolü durur ve $\alpha', \alpha'' < \alpha$ için $\omega^{\alpha'} \oplus \omega^{\alpha''} < \omega^\alpha$ olur. Ordinallerin dizisi için iniş ilkesi ispatı tamamlar ve geri kalanını $\mathsf{PRA}$ ispatlar.
:::

::: solution exr:gent-twenty

1. İlk üç adın ordinalleri, @ex:gent-names içindeki gibi, $\omega^{\omega^{\omega + 1}}$, $\omega^{\omega^\omega + \omega}$ ve $\omega^{\omega^\omega + 1} + \omega^{\omega^\omega}$'dır. Sonra $\omega^{\omega^{16}}, \omega^{\omega^{15}}, \dots, \omega^{\omega^1}$ ve $\omega^{\omega^0} = \omega$ gelir. Bunlar 17 addır. Sonuncusu bir aksiyomdur, dolayısıyla yürüyüşte tam olarak 20 ad vardır.
2. Sayılar $6, 8, 10, \dots, 22$, yani $2n + 4$'tür. Üç yinelemeden sonra yürüyüş, yükseklikleri $2n, 2n - 1, \dots, 0$ olan $n$ numaralı dişten geçer. Bu, $3 + (2n + 1)$ ad verir.
3. Bir $\wedge$ adımının ikinci öncülü, altındaki $\exists$ adımının $i$ sayısı için $\neg X(i + 1), X(i + 1)$ aksiyomudur. Demek ki yürüyüş sonraki adda biter ve onun ordinali $\omega$'dır.
:::

::: solution exr:gent-lean-induction
Aşağıdaki dosya Lean 4 ve Mathlib ile kontrol edildi. İçinde `sorry` yoktur ve hiçbir aksiyom kullanmaz. Her kuralda esas formül son sekuentin bir elemanıdır ve öncüllerde kalır. `tooth` teoremi @lem:gent-induction lemmasının birinci iddiasıdır. Hesapta yükseklik yoktur.

```lean
import Mathlib.Data.Set.Insert

/-- Closed formulas. A quantifier has all its instances as an argument. -/
inductive Fm
  | pos (n : ℕ) | neg (n : ℕ)
  | and (A B : Fm) | or (A B : Fm)
  | all (A : ℕ → Fm) | ex (A : ℕ → Fm)

namespace Fm

/-- The negation: it exchanges the signs. -/
def not : Fm → Fm
  | pos n => neg n
  | neg n => pos n
  | and A B => or A.not B.not
  | or A B => and A.not B.not
  | all A => ex fun n => (A n).not
  | ex A => all fun n => (A n).not

end Fm

open Fm

/-- The infinite calculus without cuts. The main formula stays in the premises. -/
inductive Der : Set Fm → Prop
  | ax {Γ} (n : ℕ) : pos n ∈ Γ → neg n ∈ Γ → Der Γ
  | and {Γ A B} : Fm.and A B ∈ Γ → Der (insert A Γ) → Der (insert B Γ) → Der Γ
  | orl {Γ A B} : Fm.or A B ∈ Γ → Der (insert A Γ) → Der Γ
  | orr {Γ A B} : Fm.or A B ∈ Γ → Der (insert B Γ) → Der Γ
  | omega {Γ A} : all A ∈ Γ → (∀ n, Der (insert (A n) Γ)) → Der Γ
  | ex {Γ A} (n : ℕ) : ex A ∈ Γ → Der (insert (A n) Γ) → Der Γ

theorem Der.weaken {Γ : Set Fm} (h : Der Γ) : ∀ {Δ}, Γ ⊆ Δ → Der Δ := by
  induction h with
  | ax n hp hn => exact fun s => .ax n (s hp) (s hn)
  | and m _ _ iA iB =>
    exact fun s => .and (s m) (iA (Set.insert_subset_insert s)) (iB (Set.insert_subset_insert s))
  | orl m _ i => exact fun s => .orl (s m) (i (Set.insert_subset_insert s))
  | orr m _ i => exact fun s => .orr (s m) (i (Set.insert_subset_insert s))
  | omega m _ i => exact fun s => .omega (s m) fun n => i n (Set.insert_subset_insert s)
  | ex n m _ i => exact fun s => .ex n (s m) (i (Set.insert_subset_insert s))

/-- A sequent with `A` and its negation is derivable. -/
theorem Der.identity (A : Fm) : ∀ {Γ}, A ∈ Γ → A.not ∈ Γ → Der Γ := by
  induction A with
  | pos n => exact fun h g => .ax n h g
  | neg n => exact fun h g => .ax n g h
  | and A B iA iB =>
    exact fun h g => .and h (.orl (.inr g) (iA (.inr (.inl rfl)) (.inl rfl)))
      (.orr (.inr g) (iB (.inr (.inl rfl)) (.inl rfl)))
  | or A B iA iB =>
    exact fun h g => .and g (.orl (.inr h) (iA (.inl rfl) (.inr (.inl rfl))))
      (.orr (.inr h) (iB (.inl rfl) (.inr (.inl rfl))))
  | all A i => exact fun h g => .omega h fun n => .ex n (.inr g) (i n (.inr (.inl rfl)) (.inl rfl))
  | ex A i => exact fun h g => .omega g fun n => .ex n (.inr h) (i n (.inl rfl) (.inr (.inl rfl)))

/-- There is a step at which `A` gets lost. -/
def lost (A : ℕ → Fm) : Fm := ex fun n => and (A n) (A (n + 1)).not

/-- The tooth number `n` of the comb. -/
theorem tooth (A : ℕ → Fm) (n : ℕ) :
    ∀ {Γ}, (A 0).not ∈ Γ → lost A ∈ Γ → A n ∈ Γ → Der Γ := by
  induction n with
  | zero => exact fun h _ g => .identity _ g h
  | succ n i =>
    exact fun h e g => .ex n e (.and (.inl rfl) (i (.inr (.inr h)) (.inr (.inr e)) (.inl rfl))
      (.identity (A (n + 1)) (.inr (.inr g)) (.inl rfl)))

/-- The axiom of induction. -/
theorem induction_axiom (A : ℕ → Fm) : Der {or (or (A 0).not (lost A)) (all A)} :=
  .orl rfl <| .orl (.inl rfl) <| .orr (.inr (.inl rfl)) <| .orr (.inr (.inr (.inr rfl))) <|
    .omega (.inl rfl) fun n =>
      tooth A n (.inr (.inr (.inr (.inl rfl)))) (.inr (.inr (.inl rfl))) (.inl rfl)
```
:::
