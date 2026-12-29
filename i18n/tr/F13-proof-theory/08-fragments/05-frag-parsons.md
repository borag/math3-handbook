---
title: Parsons, Mints ve Takeuti teoremi
source: content/F13-proof-theory/08-fragments/05-frag-parsons.md
source_hash: "1e629cbb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{I}\Sigma_1$'deki bir ispat, her $x$ için, bir makinenin kontrol edebileceği bir özelliği olan bir $y$ bulunduğunu gösterir. $y$ nasıl bulunabilir? Bu kısımda ispattan bir fonksiyon okuyoruz. İspat ne yaparsa yapsın bu fonksiyon ilkel özyinelemeli çıkar. Bu, birinci düzey için Bölüm 5'in verdiği sözdür ve Ackermann fonksiyonunun durumunu kapatır.

## Bir ispatı program olarak okumak

Bir tek ispatla başlıyoruz. Sembollü dilde $y = 2^x$ için kısa bir formüle ihtiyacımız vardır. $y$ sayısını alın ve $x$ kez yarıya bölün; burada tek sayı olan bir sayının yarısı 0 sayılır. $P(x, y)$, sonucun 1 olduğunu söylesin. Bu, $\mathsf{PRA}$'nın bir eşitliğidir. Örneğin $P(5, 32)$ doğrudur, çünkü 32, 16, 8, 4, 2, 1 elde ederiz. $\mathsf{PRA}$, $P(0, 1)$ ve $P(x, y) \rightarrow P(S(x), y + y)$ olgularını ispatlar.

::: example ex:frag-witness-power ($2^x$ için tanık fonksiyonu)
$2^x$'in var olduğunun ispatı, $\mathsf{I}\Sigma_1$'in hesabında bir türetim olarak şöyledir.

| | Sekuent | Kural | $\exists w$ için fonksiyon |
| --- | --- | --- | --- |
| 1 | $\neg P(y, v), \; P(S(y), v + v)$ | $\mathsf{PRA}$'da ispatlanabilir | |
| 2 | $\neg P(y, v), \; \exists w \, P(S(y), w)$ | 1'den $\exists$ | $v + v$ |
| 3 | $\forall v \, \neg P(y, v), \; \exists w \, P(S(y), w)$ | 2'den $\forall$ | $g(y, v) = v + v$ |
| 4 | $\forall v \, \neg P(0, v), \; \exists w \, P(x, w)$ | 3'ten tümevarım | $h(x, v)$ |
| 5 | $P(0, 1)$ | $\mathsf{PRA}$'da ispatlanabilir | |
| 6 | $\exists w \, P(0, w)$ | 5'ten $\exists$ | 1 |
| 7 | $\exists w \, P(x, w)$ | 6 ile 4'ün kesmesi | $h(x, 1)$ |

Son sütunda her sekuent için bir tanık bulan bir fonksiyon vardır. Satır 3'te $\forall v \, \neg P(y, v)$ formülü içeri bir $v$ sayısı alır: $P(y, v)$ bu $v$ için sağlanıyorsa $g(y, v)$, $S(y)$ için bir tanıktır. Tümevarım bu adımı tekrarlar. Demek ki onun fonksiyonu bir özyinelemeyle yapılır:
$$ h(0, v) = v , \qquad h(S(y), v) = g(y, h(y, v)) = h(y, v) + h(y, v) . $$ {#eq:frag-witness-power}
Kesmede satır 6, 1 sayısını verir, satır 4 de onu içeri alır. $x = 5$ için $h(0, 1), \dots, h(5, 1)$ değerleri 1, 2, 4, 8, 16, 32'dir. Demek ki $h(x, 1) = 2^x$.
:::

Son üç kurala bakın. Bir kesme fonksiyonların bir bileşkesi, bir tümevarım da bir ilkel özyineleme olur. Bunlar yeni ilkel özyinelemeli fonksiyonlar yapmanın iki yoludur. Bir türetimi yukarıdan aşağıya doğru izlemeye ve her sekuentin tanıklarını bulan bir fonksiyon taşımaya **tanık yöntemi** (witnessing method) denir. @fig:frag-witness örneğimizde akan sayıları gösterir.

::: figure fig:frag-witness {fig=f13-frag-witness width=1.0}
Bir sayı akışı olarak @ex:frag-witness-power içindeki türetim. Her kutu bir sekuenttir. Sayılar bir kutuya soldan, onun $\forall$'li formülü için girer ve sağdan tanık olarak çıkar. Tümevarımın kutusu adım kutusunu içerir ve onu tekrar tekrar kullanır.
:::

## Tanık lemması

Her birinde bir niceleyici olan formüllere ihtiyacımız vardır. @prop:frag-signs gereğince aynı türden niceleyicilerin bir listesi bir tek niceleyicide birleştirilebilir. Demek ki $\mathsf{I}\Sigma_1$'i, $B$ niceleyicisiz olmak üzere, yalnızca $\exists v \, B$ ve $B$ formülleri için tümevarımla alabiliriz. $\Phi$, şu formüllerin hepsinin kümesi olsun:
$$ B , \qquad \exists v \, B , \qquad \forall u \, B \qquad (B \text{ niceleyicisiz ve değilleme normal biçiminde}). $$ {#eq:frag-simple-class}
Bu küme @def:frag-free-cut tanımına uyar. Bir türetimin sonu $\Phi$'deyse @thm:frag-free-cut gereğince bütün formüllerin $\Phi$'de olduğunu varsayabiliriz. Demek ki her sekuent şu biçimdedir:
$$ \forall u \, A_1(u), \dots, \forall u \, A_p(u), \; \exists v \, B_1(v), \dots, \exists v \, B_q(v), \; D $$ {#eq:frag-witness-sequent}
burada $D$ niceleyicisiz formüllerin yerini tutar. Bütün bu formüller serbest değişken içerebilir. $\vec{z}$ onların bir listesi olsun.

Bu sekuentin tanığını vermek ne demektir? $\forall$'li formüllerin her biri içeri bir sayı alır; bunlara $u_1, \dots, u_p$ diyelim. Bütün $A_i(u_i)$ formülleri yanlışsa ve $D$ yanlışsa $\exists$'li formüllerden en az biri doğru olmalıdır ve bir tanık bilmek isteriz.

::: lemma lem:frag-witnessing (Tanıklar) {lean="none: Mathlib has no fragments of arithmetic and no theory PRA"}
$\mathsf{I}\Sigma_1$'in hesabında, bütün formülleri $\Phi$'de olan her türetim için $\mathsf{PRA}$'nın öyle $f_1, \dots, f_q$ fonksiyon sembolleri vardır ki, son sekuent @eq:frag-witness-sequent içindeki gibi yazılınca,
$$ \mathsf{PRA} \; \vdash \; \bigvee_i A_i(u_i) \; \vee \; \bigvee_j B_j\bigl(f_j(\vec{z}, \vec{u})\bigr) \; \vee \; D . $$ {#eq:frag-witness-disjunction}
:::

İspat türetimin tepesinden sonuna doğru, her kural için bir durumla ilerler. Okumadan önce kesmeyi ve tümevarımı, aklınızda @ex:frag-witness-power ile, kendiniz deneyin.

::: proof
Türetimin yüksekliği üzerinde tümevarım kullanırız. Tümevarım $\mathsf{PRA}$'nın dışındadır: her türetim için sembolleri ve $\mathsf{PRA}$'da bir ispat kurarız. Bazı şeyler bütün durumlarda ortaktır.

- *Testler.* @lem:hilp-indicator gereğince her niceleyicisiz formülün, doğru olup olmadığını söyleyen bir fonksiyon sembolü vardır. Demek ki “$B(a)$ doğruysa $a$'yı, değilse $b$'yi al” ilkel özyinelemelidir.
- *İki kopya.* Bir sekuent bir kümedir, dolayısıyla bir kural zaten orada olan bir formülü yapabilir. Aynı $\exists v \, B$ formülü için elimizde iki fonksiyon, $f$ ve $f'$ varsa, $B(f)$ doğruysa $f$'yi, değilse $f'$'yi alın. $\forall u \, A$'nın iki kopyası için aynı $u$ sayısını kullanın.
- *Kaybolan değişkenler.* Bir öncülün serbest bir değişkeni sonuçta geçmiyorsa onun yerine 0 koyun.

Her durumda sonucun tikel evetlemesinin bazı değerler için yanlış olduğunu varsayar ve bir çelişki ararız. Akıl yürütme yalnızca öncüllerin tikel evetlemelerini, mantığı ve son durumda niceleyicisiz bir tümevarımı kullanır. Demek ki $\mathsf{PRA}$'da bir ispattır.

*Aksiyom.* Bir aksiyomun literalleri $D$'dedir ve $\mathsf{PRA}$, $D$'yi ispatlar. Bütün $f_j$'ler 0 olsun.

*$\vee$ ve $\wedge$ kuralları.* Esas formülde niceleyici yoktur, çünkü bu formül $\Phi$'dedir. $\vee$ için öncülün fonksiyonlarını tutun. $\wedge$ için $g_j$ ve $g_j'$, $D_1$'li ve $D_2$'li öncüllerin fonksiyonları olsun. $B_j(g_j)$ doğruysa $g_j$'yi, değilse $g_j'$'yi alın. Sonuç yanlışsa hiçbir $g_j$ ve hiçbir $g_j'$ tanık değildir. Demek ki birinci öncül $D_1$'i, ikincisi $D_2$'yi verir. O zaman $D_1 \wedge D_2$ doğrudur; bu bir çelişkidir.

*$\forall$ kuralı.* Öncülde bir $y$ özdeğişkeniyle $A(y)$, sonuçta $\forall u \, A(u)$ vardır. Öncülün fonksiyonlarında $y$ yerine yeni $u$ sayısı konur.

*$\exists$ kuralı.* Öncülde $B(t)$, sonuçta $\exists v \, B(v)$ vardır. Bu formülün fonksiyonu $t$'dir ve öbür fonksiyonlar kalır.

*Kesme.* Kesme formülünde niceleyici yoksa $\wedge$ için yaptığınızı yapın. Varsa öncüller $\Gamma, \exists v \, B(v)$ ve $\Gamma, \forall v \, \neg B(v)$'dir. $g_j$ ve $g$, $g$ kesme formülü için olmak üzere, birinci öncülün fonksiyonları olsun. $h_j(\dots, v)$, $v$ kesme formülünün sayısı olmak üzere, ikinci öncülün fonksiyonları olsun. Şunu alın:
$$ f_j = \begin{cases} g_j & \text{eğer } B_j(g_j) \text{ doğruysa,} \\ h_j(\dots, g) & \text{aksi hâlde.} \end{cases} $$ {#eq:frag-witness-cut}
Sonucun yanlış olduğunu varsayalım. O zaman hiçbir $g_j$ tanık değildir, dolayısıyla birinci öncül $B(g)$'yi verir. Şimdi ikinci öncülü $v = g$ ile kullanın. $\neg B(g)$ formülü yanlıştır, dolayısıyla bir $h_j(\dots, g)$ tanıktır. Ama bu, $f_j$'dir; bu bir çelişkidir.

*Tümevarım kuralı.* Tümevarım formülü $\exists v \, B(y, v)$ olsun. Öncül $\Gamma, \; \forall v \, \neg B(y, v), \; \exists v \, B(S(y), v)$'dir. Fonksiyonları, $v$ ikinci formülün sayısı olmak üzere, son formül için $g(y, v)$ ve yan formüller için $g_j(y, v)$'dir. Öbür $\vec{z}$ ve $\vec{u}$ argümanlarını yazmıyoruz. Sonuç $\Gamma, \; \forall v \, \neg B(0, v), \; \exists v \, B(t, v)$'dir. Şöyle tanımlayın:
$$ h(0, v) = v , \qquad h(S(y), v) = g(y, h(y, v)) . $$ {#eq:frag-witness-recursion}
$\exists v \, B(t, v)$ için fonksiyon $h(t, v)$'dir. Bir $\exists v \, B_j$ yan formülü için, bir yan formülün tanığını aldığı bir adım ararız. $m$, $g_i(y, h(y, v))$ bir $\exists v \, B_i$ yan formülü için tanık olacak biçimdeki en küçük $y < t$ olsun; böyle bir $y$ yoksa $m = 0$ olsun. $f_j = g_j(m, h(m, v))$ alın.

Sonucun yanlış olduğunu varsayalım. O zaman $\neg B(0, v)$ yanlıştır, dolayısıyla $B(0, v)$ doğrudur. Hiçbir yan formülün $m$'de tanığı yoktur, dolayısıyla $m$'nin seçilişi gereğince hiçbirinin herhangi bir $y < t$'de tanığı yoktur. Demek ki her $y < t$ için öncül, $v$ sayısı yerine $h(y, v)$ ile, şunu verir:
$$ B\bigl(y, h(y, v)\bigr) \rightarrow B\bigl(S(y), h(S(y), v)\bigr) . $$
Niceleyicisi olmayan $y \le t \rightarrow B(y, h(y, v))$ formülü için $y$ üzerinde tümevarımla $B(t, h(t, v))$'yi elde ederiz. Bu bir çelişkidir. Tümevarım formülünde niceleyici yoksa $h$'yi ve $v$ sayılarını atın ve aynı biçimde akıl yürütün.
:::

Bir yan formül tanığını bir tümevarımın ortasında alırsa ne olur? O zaman tümevarım kırılmış olurdu: adımın artık $B(S(y), \dots)$'yi vermesi gerekmez. İspat onu onarmaya çalışmaz. Yan formülün tanığını, bunun olduğu ilk yerden geri verir. Bunun için bütün formüller test edilebilir olmalıdır, bu yüzden $B$'de niceleyici olmaması önemlidir. Yöntem bu biçimiyle $\mathsf{I}\Sigma_2$ için burada durur.

## Teorem

::: theorem thm:frag-parsons (Parsons, Mints, Takeuti) {lean="none: Mathlib has no fragments of arithmetic and no theory PRA"}
$\theta(\vec{x}, \vec{y})$, $\mathsf{PRA}$'nın dilinde niceleyicisiz bir formül olsun. $\mathsf{I}\Sigma_1 \vdash \forall \vec{x} \, \exists \vec{y} \, \theta(\vec{x}, \vec{y})$ ise şunu sağlayan $\vec{f}$ fonksiyon sembolleri vardır:
$$ \mathsf{PRA} \vdash \theta\bigl(\vec{x}, \vec{f}(\vec{x})\bigr) . $$
Demek ki $\mathsf{I}\Sigma_1$ ve $\mathsf{PRA}$ aynı $\Pi_2$ cümlelerini ispatlar.
:::

::: proof
$\mathsf{I}\Sigma_1$, $\vec{x}$ serbest değişkenleriyle $\exists \vec{y} \, \theta(\vec{x}, \vec{y})$'yi de ispatlar. $\vec{y}$ listesini bir tek değişkende birleştirin. O zaman son sekuent $\Phi$'dedir ve @thm:frag-free-cut teoreminin 1. maddesi gereğince, bütün formülleri $\Phi$'de olan bir türetim vardır. Ona @lem:frag-witnessing lemmasını uygulayın. Son sekuentte $\forall$'li bir formül de $D$ de yoktur. Demek ki tikel evetleme $\theta(\vec{x}, f(\vec{x}))$'tir; burada $f(\vec{x})$ sayısının parçaları $\vec{y}$ için değerlerdir.

Son iddia için $\mathsf{I}\Sigma_1$ bir $\Pi_2$ cümlesini ispatlasın. Birinci parça ve $\exists$ kuralı gereğince $\mathsf{PRA}$ onu ispatlar. Öbür yön, $\mathsf{I}\Sigma_1$, $\mathsf{PRA}$'yı içerdiği için geçerlidir.
:::

$\mathsf{PRA}$'nın bir $\Pi_2$ cümlesini ispatlaması ne demektir? Bu ciltte $\mathsf{PRA}$'da birinci mertebeden mantığın tamamı vardır, dolayısıyla cümle onun formüllerinden biridir (@def:hilp-pra). $\mathsf{PRA}$'nın niceleyicisiz bir biçiminde bu cümle yazılamaz. Ama o zaman da teorem bir şey söyler: $\theta(\vec{x}, \vec{f}(\vec{x}))$ formülünde niceleyici yoktur.

Teorem bütün cümleler hakkında değil, $\Pi_2$ cümleleri hakkındadır. $\mathsf{PRA}$, $\mathsf{I}\Sigma_1$'in en az bir aksiyomunu ispatlamaz. @exr:frag-pra-no-induction sizi bunun bir ispatına götürür.

$\mathcal{L}_A$'nın, içinde sınırlı niceleyiciler bulunan bir cümlesi de kapsanır. @prop:frag-signs gereğince onun sınırlı parçası niceleyicisiz yazılabilir.

## $\mathsf{I}\Sigma_1$'in hesaplayamadığı

::: corollary cor:frag-primitive-recursive ($\mathsf{I}\Sigma_1$'in ispatlanabilir biçimde tam fonksiyonları) {lean="none: Mathlib has no fragments of arithmetic and no theory PRA"}
Bir $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonu için aşağıdakiler denktir.

1. $f$ ilkel özyinelemelidir.
2. $f$, $\mathsf{PRA}$'da ispatlanabilir biçimde tamdır.
3. $f$, $\mathsf{I}\Sigma_1$'de ispatlanabilir biçimde tamdır.

Aynısı daha çok argümanı olan fonksiyonlar için de geçerlidir.
:::

::: proof
*1'den 2'ye.* $f$ için $\mathsf{PRA}$'nın güvendiği bir programa ihtiyacımız vardır. $y = f(x)$ formülü ve $u(x, y) = y$ çıktısı için @lem:ptot-search lemmasındaki arama programını alın. $\mathsf{PRA}$, $\exists y \; y = f(x)$'i, dolayısıyla lemma gereğince $\mathrm{Tot}(\bar{e})$'yi ispatlar. Lemmanın 2. maddesi gereğince çıktı $f(x)$'tir.

*2'den 3'e.* $\mathsf{I}\Sigma_1$, $\mathsf{PRA}$'yı içerir.

*3'ten 1'e.* $e$, $f$'yi hesaplasın ve $\mathsf{I}\Sigma_1$, $\forall x \, \exists s \, \mathrm{Run}(\bar{e}, x, s)$'yi ispatlasın. @thm:frag-parsons gereğince, $\mathsf{PRA}$ $\mathrm{Run}(\bar{e}, x, g(x))$'i ispatlayacak biçimde ilkel özyinelemeli bir $g$ vardır. $\mathsf{PRA}$'nın teoremleri doğrudur. Demek ki $f(x) = U(g(x))$ ve $f$ ilkel özyinelemelidir.
:::

::: example ex:frag-ackermann ($\mathsf{I}\Sigma_2$'de Ackermann fonksiyonu)
*Grafik için bir formül.* $(a, b, c)$ üçlülerinin sonlu bir $w$ listesindeki her üçlü şu türlerden birindeyse listeye *iyi* deyin.

- $a = 0$ ve $c = S(b)$.
- $a = S(a')$ ve $b = 0$'dır ve $(a', 1, c)$ listede daha öndedir.
- $a = S(a')$ ve $b = S(b')$'dür ve bir $d$ için $(a, b', d)$ ve $(a', d, c)$ üçlüleri daha öndedir.

Bir liste bir sayıyla kodlanabilir ve “$w$ iyidir” ilkel özyinelemeli bir koşuldur. $G(x, y, z)$, “$(x, y, z)$'yi içeren iyi bir liste vardır” diyen $\Sigma_1$ formülü olsun. İki liste iyiyse birincisinin arkasına ikincisi eklenince elde edilen liste de iyidir. Demek ki $\mathsf{PRA}$ şunu ispatlar:
$$ G(0, y, S(y)) , \quad G(x, 1, z) \rightarrow G(S(x), 0, z) , \quad G(S(x), y, d) \wedge G(x, d, z) \rightarrow G(S(x), S(y), z) . $$

*İki tümevarım.* @ex:frag-four-proofs içindeki gibi $\mathsf{I}\Sigma_2$'de akıl yürütürüz. Dıştaki tümevarım $x$ üzerindedir ve $\forall y \, \exists z \, G(x, y, z)$ formülü içindir. Bu formül $\Pi_2$'dir ve @thm:frag-induction-least gereğince $\mathsf{I}\Sigma_2$'de onun için tümevarım vardır. İçteki tümevarım $y$ üzerindedir ve $\Sigma_1$ formülü $\exists z \, G(S(x), y, z)$ içindir. Demek ki $\mathsf{I}\Sigma_2$, $\forall x \, \forall y \, \exists z \, G(x, y, z)$'yi ispatlar. @lem:ptot-search gereğince, iyi bir liste arayan program ispatlanabilir biçimde tamdır.

*$\mathsf{I}\Sigma_1$'in yetmediği yer.* İçteki tümevarım $\mathsf{I}\Sigma_1$'in bir tümevarımıdır, ondan önceki her şey de öyledir. Yalnızca dıştaki tümevarım değildir. Sabit bir $m$ sayısı için $\mathsf{I}\Sigma_1$, birbiri ardına $m$ tane iç tümevarımla $\forall y \, \exists z \, G(\bar{m}, y, z)$'yi ispatlar. İfadeyi bütün $x$'ler için birden ispatlamaz ve bu bir beceri eksikliği değildir. Ackermann fonksiyonu ilkel özyinelemeli değildir (@thm:prec-ackermann-not-pr). Demek ki @cor:frag-primitive-recursive gereğince onun için hiçbir program $\mathsf{I}\Sigma_1$'de ispatlanabilir biçimde tam değildir.
:::

Bu, @sec:frag-opening kısmının bütün ispatlar hakkındaki iddiasıdır: $A(x, y)$'nin, herhangi bir programla, her zaman bir değeri olduğunun her ispatı, $\Sigma_1$ olmayan bir formül için tümevarım kullanır.

::: check chk:frag-parsons

1. @ex:frag-witness-power içinde $P(0, 5)$ formülü yanlıştır. $h(3, 5)$'i hesaplayın. Bu neden lemmayla çelişmez?
2. Kesme durumunda neden önce $B_j(g_j)$'yi test ederiz? Her zaman $h_j(\dots, g)$'yi alabilir miydik?
3. Lemmanın ispatı bir durumda $\mathsf{PRA}$ içinde tümevarım kullanır. Hangi formül için?
4. @lem:frag-witnessing ispatı bir $\exists v \, \forall w \, B(y, v, w)$ tümevarım formülü için nerede bozulur?
:::
