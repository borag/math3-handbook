---
title: Bir niceleyici çok şeydir
source: content/F13-proof-theory/08-fragments/03-frag-isigma-one.md
source_hash: "43bec2f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{I}\Sigma_1$'in dilinde yalnızca $S$, $+$ ve $\cdot$ fonksiyon sembolleri vardır. Bu teori $2^x$'ten nasıl söz edebilir? Formül şunu söylemelidir: her sayının bir öncekinin iki katı olduğu bir $1, 2, 4, \dots$ dizisi vardır ve $x$ yerinde $y$ durur. Demek ki diziler için kodlara ihtiyacımız vardır. Onları Gödel buldu (@thm:inc-beta). Orada kodların var olduğunu olağan matematikle ispatladık. Şimdi bunu teorinin kendisi, yalnızca bir $\exists$ için tümevarımla ispatlamalıdır. Sonunda her ilkel özyinelemeli fonksiyonun $\mathsf{I}\Sigma_1$'de bir tanımı olur.

## Teorinin karar verdiği formüller

Bir formül $\mathsf{I}\Sigma_1$'de hem $\Sigma_1$ hem $\Pi_1$ ise *$\mathsf{I}\Sigma_1$'de $\Delta_1$'dir*. $\mathsf{I}\Sigma_1$, her $\vec{x}$ için $F(\vec{x}, y)$ olan tam olarak bir $y$ bulunduğunu ispatlıyorsa bir $\Sigma_1$ formülü olan $F(\vec{x}, y)$, $\mathsf{I}\Sigma_1$'de *bir fonksiyon tanımlar* deriz.

::: lemma lem:frag-delta-one ($\Delta_1$ formülleriyle çalışmak) {lean="none: Mathlib has no fragments of arithmetic"}

1. $\mathsf{I}\Sigma_1$'deki $\Delta_1$ formülleri bütün bağlaçlar ve sınırlı niceleyiciler altında kapalıdır.
2. $\mathsf{I}\Sigma_1$'de onlar için tümevarım ve en küçük sayı ilkesi vardır.
3. $F(\vec{x}, y)$, $\mathsf{I}\Sigma_1$'de bir fonksiyon tanımlıyorsa $F$ $\Delta_1$'dir. Ayrıca $B(y)$ $\Delta_1$ ise “$F$'nin $\vec{x}$'teki $y$ değeri $B$'yi sağlar” formülü de öyledir.
:::

::: proof

1. Bağlaçlar için @sec:frag-principles kısmına bakın; sınırlı niceleyiciler için @lem:frag-bounded lemmasını $m = 1$ ile kullanın. Lemma uygulanabilir, çünkü $\mathsf{I}\Sigma_1$, $\mathsf{B}\Sigma_1$'i ispatlar.
2. $\Sigma_1$'deki denk bir formül için ikisi de vardır.
3. $F(\vec{x}, y)$ formülü $\forall z \, ( F(\vec{x}, z) \rightarrow z = y )$'ye denktir ve bu $\Pi_1$'dir. İkinci formül $\exists y \, ( F(\vec{x}, y) \wedge B(y) )$ olarak da $\forall y \, ( F(\vec{x}, y) \rightarrow B(y) )$ olarak da yazılabilir.
:::

## Her kısa dizinin bir kodu vardır

$\beta(c, d, i)$'nin, $c$'nin $m_i = 1 + (i + 1) \cdot d$ sayısına bölümünden kalan olduğunu anımsayın (@def:inc-beta). $\beta(c, d, i) = y$ formülü sınırlıdır ve $\mathsf{I}\Sigma_0$ böyle tam olarak bir $y$ bulunduğunu ispatlar. $u$ ve $v$'nin $m$'ye bölümünden kalanlar aynıysa $u \equiv v \pmod m$ yazarız. $\mathsf{I}\Sigma_0$, kongrüansların bilinen yasalarını ispatlar.

::: lemma lem:frag-coding (Dizilerin kodları) {lean="none: Mathlib has no fragments of arithmetic"}
$F(x, y)$, başka serbest değişkenleri de olabilen bir $\Sigma_1$ formülü olsun. $\mathsf{I}\Sigma_1$ şunu ispatlar:
$$ \forall x \le n \; \exists y \, F(x, y) \rightarrow \exists c \, \exists d \; \forall x \le n \; F \bigl( x, \beta(c, d, x) \bigr) . $$
:::

F2'deki ispat, eşzamanlı kongrüanslar teoremini ve ortak bölenlerle ilgili olguları kullanır. Burada her adım, basit bir formül için bir tümevarım olmalıdır. Dört adım vardır:

1. bütün değerler için ortak bir $w$ sınırı;
2. bütün küçük sayıların böldüğü bir $d$ sayısı;
3. doğrudan bir hesapla, $m_i$'nin $m_j$ modülüne göre tersleri;
4. birbiri ardına her yer için $c$'yi düzelten bir tümevarım.

::: proof
$\mathsf{I}\Sigma_1$'de çalışın ve $\forall x \le n \, \exists y \, F(x, y)$'yi varsayın.

1. *Sınır.* $\Sigma_1$ için koleksiyon gereğince $\forall x \le n \, \exists y \le w \, F(x, y)$ olan bir $w$ vardır.

2. *$d$ sayısı.* Her $m$ için, $1 \le e \le m$ olan bütün $e$'lerin böldüğü bir $d \ne 0$ vardır. Bu bir $\Sigma_1$ formülüdür ve $m$ üzerinde tümevarım kullanırız. $m = 0$ için $d = 1$ alın. $d$ $m$ için iyiyse $d \cdot S(m)$, $S(m)$ için iyidir. $m$, $n$, $w$ ve 1 sayılarının en büyüğü olsun ve iyi bir $d$ sabitleyin. O zaman $w \le m \le d$'dir, dolayısıyla $w$ bütün $m_i$ sayılarından küçüktür.

3. *Tersler.* $s \cdot u \equiv 1 \pmod v$ olan bir $s < v$ varsa $u$'ya *$v$ modülüne göre tersinir* deriz. Bu, sınırlı bir formüldür. $u$ ve $u'$ $v$ modülüne göre tersinirse $u \cdot u'$ de öyledir: tersleri çarpın. $i \ne j$ ve $i, j \le n$ ise $m_i$'nin $m_j$ modülüne göre tersinir olduğunu iddia ediyoruz.
Önce $e \ge 1$ olmak üzere $i = j + e$ olsun. $e \le n$ olduğundan $d = e \cdot g$ olan bir $g$ vardır. $m_j$ modülüne göre $m_i = m_j + e \cdot d \equiv e \cdot d$'dir. Ayrıca $(j + 1) \cdot d + 1 \equiv 0$'dır, dolayısıyla $(j + 1) \cdot d$'nin karesi $\equiv 1$'dir. Birlikte
$$ (j + 1)^2 \cdot g \cdot m_i \; \equiv \; (j + 1)^2 \cdot g \cdot e \cdot d \; = \; \bigl( (j + 1) \cdot d \bigr)^2 \; \equiv \; 1 \pmod{m_j} . $$ {#eq:frag-inverse}
Şimdi $e \ge 1$ olmak üzere $j = i + e$ olsun. O zaman $m_i + e \cdot d = m_j \equiv 0$'dır, dolayısıyla aynı çarpım 1'in ters işaretlisidir. Onu bir kez daha, o da 1'in ters işaretlisi olan $m_j - 1$ ile çarpın.

4. *Tümevarım.* $E(k)$, şunları sağlayan $c$ ve $M$ sayılarının var olduğunu söylesin:

   - $k \le j \le n$ olan her $j$ için $M$, $m_j$ modülüne göre tersinirdir,
   - $i \le n$ olan her $i < k$ için $m_i$, $M$'yi böler,
   - $i \le n$ olan her $i < k$ için $F(i, \beta(c, d, i))$ sağlanır.

   İlk iki koşul sınırlı formüllerdir. Üçüncüsü, bir $\Sigma_1$ formülünün önünde sınırlı bir niceleyicidir. Demek ki @lem:frag-bounded gereğince $E(k)$ $\Sigma_1$'dir. $E(0)$, $c = 0$ ve $M = 1$ ile sağlanır. $E(k)$'nin $c$ ve $M$ ile sağlandığını varsayalım ve $k \le n$ olsun. $F(k, y)$ olan bir $y \le w$ ve $s \cdot M \equiv 1 \pmod{m_k}$ olan bir $s$ alın. $c$'ye $M$'nin bir katını ekleriz:
$$ c' = c + t \cdot M \qquad \text{burada} \qquad t = s \cdot \bigl( y + (m_k - 1) \cdot c \bigr) . $$ {#eq:frag-correct}
   $m_k$ modülüne göre $c' \equiv c + y + (m_k - 1) \cdot c \equiv y$ elde ederiz. $y \le w < m_k$ olduğundan kalan $y$'dir, dolayısıyla $F(k, \beta(c', d, k))$ sağlanır. $i < k$ için $m_i$ sayısı $M$'yi böler, bu yüzden $c'$ ve $c$'nin kalanları aynıdır ve önceki yerlerde hiçbir şey değişmez. Adım 3 gereğince, $M' = M \cdot m_k$ ile ilk iki koşul $S(k)$ için sağlanır. Demek ki $E(S(k))$ sağlanır. $k > n$ ise $E(k)$, aynı sayılarla $E(S(k))$'yi gerektirir. Tümevarımla $E(S(n))$'yi elde ederiz ve iddia budur.
:::

::: example ex:frag-powers-code (İkinin 32'ye kadar kuvvetleri)
$1, 2, 4, 8, 16, 32$'yi kodlarız. $d = 6$ sayısı yeterince büyüktür: $7, 13, 19, 25, 31, 37$ sayılarını verir, bunların herhangi ikisinin 1'den büyük bir ortak böleni yoktur ve her biri kendi değerinden büyüktür. Şimdi birbiri ardına her yeri, her seferinde en küçük $t$ ile düzeltin:

| Yer | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| $m_i$ böleni | 7 | 13 | 19 | 25 | 31 | 37 |
| $2^i$ değeri | 1 | 2 | 4 | 8 | 16 | 32 |
| $c$ sayısı | 1 | 15 | 1562 | 43 058 | 475 308 | 7 175 183 |

15 sayısının 7'ye bölümünden kalan 1, 13'e bölümünden kalan 2'dir. 1562'ye adım $17 \cdot 91$ ekler ve $91 = 7 \cdot 13$ olduğundan önceki iki kalan değişmez. $c = 7\,175\,183$, $d = 6$ ikilisi altı sayının hepsini kodlar. @fig:frag-sequence, bir formülün ondan $2^5 = 32$'yi nasıl okuduğunu gösterir.
:::

::: figure fig:frag-sequence {fig=f13-frag-sequence width=1.0}
Kodlanmış bir dizi olarak $2^5$'in hesaplanması. $c$ ve $d$ sayıları her yerde bir kalan verir. Formül başlangıçtaki 1'i kontrol eder, her değerin bir öncekinin iki katı olduğunu kontrol eder ve 5 yerindeki değeri okur.
:::

## Özyineleme

Bir özyineleme bir diziyi adım adım kurar. Bir formül şunu söyler: doğru başlayan, her adımı doğru olan ve sonunda $y$ bulunan bir dizinin bir kodu vardır.

::: lemma lem:frag-recursion (Özyinelemeyle tanım) {lean="none: Mathlib has no fragments of arithmetic"}
$G(\vec{x}, y)$ ve $H(\vec{x}, i, z, y)$, $\mathsf{I}\Sigma_1$'de $g$ ve $h$ fonksiyonlarını tanımlasın. $R(\vec{x}, n, y)$ şu formül olsun:
$$ \exists c \, \exists d \, \Bigl( G \bigl( \vec{x}, \beta(c, d, 0) \bigr) \wedge \forall i < n \; H \bigl( \vec{x}, i, \beta(c, d, i), \beta(c, d, S(i)) \bigr) \wedge \beta(c, d, n) = y \Bigr) . $$ {#eq:frag-recursion}
O zaman $R$, $\mathsf{I}\Sigma_1$'de $\Sigma_1$'dir, orada bir $f$ fonksiyonu tanımlar ve $\mathsf{I}\Sigma_1$, $f(\vec{x}, 0) = g(\vec{x})$ ile $f(\vec{x}, S(n)) = h(\vec{x}, n, f(\vec{x}, n))$'yi ispatlar.
:::

::: proof
$R$ $\Sigma_1$'dir, çünkü @lem:frag-bounded, bir $\Sigma_1$ formülünün önünde $\forall i < n$ niceleyicisine izin verir. $c, d$, $\vec{x}$ ve $n$ için $R$'nin ilk iki koşulunu sağlıyorsa *$n$'ye kadar bir çalışmayı kodladıklarını* söyleriz. O zaman daha küçük her sayıya kadar bir çalışmayı da kodlarlar.

*En çok bir değer.* $c, d$ ve $c', d'$, $n$'ye kadar çalışmaları kodlasın. O zaman sınırlı bir formül için $i$ üzerinde tümevarımla $i \le n \rightarrow \beta(c, d, i) = \beta(c', d', i)$ çıkar, çünkü $g$ ve $h$'nin yalnızca bir değeri vardır.

*Bir değer vardır.* $\Sigma_1$ formülü $\exists y \, R(\vec{x}, n, y)$ için $n$ üzerinde tümevarım kullanırız. $n = 0$ için @lem:frag-coding, bir tek $g(\vec{x})$ elemanı olan dizinin bir kodunu verir. $c, d$, $n$'ye kadar bir çalışmayı kodlasın. Bu koda yeni bir eleman ekleyemeyiz, çünkü yeni değer kendi yerindeki bölenden büyük olabilir. Bu yüzden yeni bir kod yaparız. $F(i, y)$ şu formül olsun:
$$ \bigl( i \le n \wedge y = \beta(c, d, i) \bigr) \; \vee \; \bigl( i = S(n) \wedge H(\vec{x}, n, \beta(c, d, n), y) \bigr) . $$
$\Sigma_1$'dir ve her $i \le S(n)$ için tam olarak bir $y$ vardır. @lem:frag-coding gereğince, bütün $i \le S(n)$'ler için $F(i, \beta(c', d', i))$ olan $c', d'$ vardır. Bunlar $S(n)$'ye kadar bir çalışmayı kodlar.

*Eşitlikler.* Birincisi başlangıç koşuludur. $S(n)$'ye kadar bir çalışmanın kodu, $n$'ye kadar bir çalışmanın da kodudur. Demek ki onun $n$ yerindeki elemanı $f(\vec{x}, n)$, bir sonraki de $h(\vec{x}, n, f(\vec{x}, n))$'dir.
:::

Bir $\Sigma_1$ formülü için olan iki tümevarıma bakın: biri bir dizinin içinde, $c$'yi düzeltmek içindir, biri de her seferinde yeni bir kodla dizinin uzunluğu boyuncadır. Koleksiyon ikisinde de kullanılır.

::: example ex:frag-power-formula ($2^x$ için formül)
Burada $g = 1$ ve $h(i, z) = z + z$'dir. $y = 2^x$ için formül şudur:
$$ P(x, y) = \exists c \, \exists d \, \bigl( \beta(c, d, 0) = 1 \wedge \forall i < x \; \beta(c, d, S(i)) = \beta(c, d, i) + \beta(c, d, i) \wedge \beta(c, d, x) = y \bigr) . $$ {#eq:frag-power}
$\exists c \, \exists d$'den sonraki her şey sınırlıdır. Lemma gereğince $\mathsf{I}\Sigma_1$, @ex:frag-four-proofs örneğinin gerektirdiği iki olguyu, $P(0, 1)$'i ve $P(x, y) \rightarrow P(S(x), y + y)$'yi ispatlar. $2^x$'in her $x$ için tam olarak bir değeri olduğunu da ispatlar. $x = 5$ ve $y = 32$ için $c = 7\,175\,183$ ve $d = 6$ sayıları tanıktır.
:::

## PRA'nın tamamı

İlkel özyinelemeli fonksiyonlar birkaç başlangıç fonksiyonundan bileşke ve özyinelemeyle elde edilir. Demek ki artık hepsini tanımlayabiliriz.

::: theorem thm:frag-pra-in-isigma ($\mathsf{I}\Sigma_1$'in içinde PRA) {lean="none: Mathlib has no fragments of arithmetic and no theory PRA"}

1. $\mathsf{PRA}$'nın her $f$ fonksiyon sembolü için, $\mathsf{I}\Sigma_1$'de bir fonksiyon tanımlayan bir $\Sigma_1$ formülü $G_f(\vec{x}, y)$ vardır; öyle ki $\mathsf{I}\Sigma_1$ bu fonksiyonların tanımlayıcı eşitliklerini ispatlar. Sayılar üzerinde $G_f$, $f$ fonksiyonunun kendisini tanımlar.
2. $\mathsf{I}\Sigma_1$, @def:hilp-contains-pra anlamında $\mathsf{PRA}$'yı içerir. $\mathcal{L}_A$ dilinde, $\mathsf{I}\Sigma_1$'in aksiyomlarını ispatlayan her teori de, özel olarak $n \ge 1$ için $\mathsf{I}\Sigma_n$ ve $\mathsf{PA}$ da onu içerir.
:::

::: proof

1. $f$'nin tanımını izleriz. Başlangıç fonksiyonları için $y = 0$, $y = S(x)$ ve $y = x_i$ alın. Bir bileşke için $\exists \vec{z} \, ( G_{f_1}(\vec{x}, z_1) \wedge \dots \wedge G_{f_l}(\vec{x}, z_l) \wedge G_g(\vec{z}, y) )$ alın. Bir özyineleme için @eq:frag-recursion formülünü alın. Toplam ve çarpımın yerini tutan iki sembol için $y = x_1 + x_2$ ve $y = x_1 \cdot x_2$ alın. Onların eşitlikleri $\mathsf{Q}$'nun aksiyomlarıdır.

2. *Çeviri.* Önce $\mathsf{PRA}$'nın her $t$ terimine, “$z$, $t$'nin değeridir” diyen bir $V_t(z)$ formülü verin. $t$'de yalnızca $0$, $S$, $+$ ve $\cdot$ sembolleri varsa bu $z = t$'dir. Değilse $t = f(s_1, \dots, s_k)$ ve $V_t(z)$, $\exists \vec{y} \, ( V_{s_1}(y_1) \wedge \dots \wedge V_{s_k}(y_k) \wedge G_f(\vec{y}, z) )$'dir. İki terimde de yalnızca $\mathcal{L}_A$'nın sembolleri varsa bir $s = t$ eşitliği olduğu gibi kalır. Değilse çevirisi $\exists z \, ( V_s(z) \wedge V_t(z) )$'dir. Bağlaçlar ve niceleyiciler değişmez.

   *Koşul 1.* $\bot$ ve $\rightarrow$ maddeleri tanım gereğince sağlanır. Bir sayı terimi $\mathcal{L}_A$'nın bir terimidir. Demek ki bir değişkenin yerine $\bar{n}$ koyarsak her terim kendi durumunda kalır ve $A(\bar{n})^{\circ}$, $A^{\circ}(\bar{n})$'dir. $A^\circ$'nin kodu $A$ boyunca bir özyinelemeyle hesaplanır ve $\mathsf{PRA}$ bu olguları bu özyineleme boyunca tümevarımla ispatlar.

   *Koşul 2.* $M$, $\mathsf{I}\Sigma_1$'in bir modeli olsun. Madde 1 gereğince her $G_f$ formülü $M$ üzerinde bir fonksiyon tanımlar. $f$ sembollerinin anlamı olarak bu fonksiyonları alın. O zaman $\mathsf{PRA}$'nın bir $A$ formülü $M$'de, $A^\circ$'nin doğru olduğu elemanlar için doğrudur. $S$ ile ilgili aksiyomlar ve tanımlayıcı eşitlikler $M$'de doğrudur. $A$ niceleyicisizse @lem:frag-delta-one gereğince $A^\circ$ $\Delta_1$'dir, dolayısıyla $A$ için tümevarım aksiyomu $M$'de doğrudur. Demek ki $\mathsf{PRA}$'nın her $A$ teoremi $M$'de doğrudur. O zaman $A^\circ$, $\mathsf{I}\Sigma_1$'in her modelinde doğrudur ve tamlık teoremi gereğince $\mathsf{I}\Sigma_1 \vdash A^\circ$.
:::

Bölüm 1 bu teoremi bir söz olarak aldı. Artık @sec:hilp-arithmetization kısmının tamamı $\mathsf{I}\Sigma_1$'den başlayarak her parçaya uygulanabilir, ikinci eksiklik teoremi de öyle. @thm:hilp-second gereğince $\mathsf{I}\Sigma_1$ kendi tutarlılığını ispatlamaz.

## Bütün fonksiyonlar için semboller

$G_f$ formülleri uzundur ve kimse onları bir ispatta görmek istemez. Bundan sonra semboller kullanırız. $\Sigma_n^+$ ve $\Pi_n^+$, @def:frag-classes tanımındaki gibi, ama $\mathsf{PRA}$'nın dilindeki formüller için ve “sınırlı” yerine “niceleyicisiz” konarak tanımlansın.

::: definition def:frag-signs (Sembollü parçalar) {lean="none: Mathlib has no fragments of arithmetic"}
$n \ge 1$ için $\mathsf{I}\Sigma_n^+$ teorisi, $\Sigma_n^+$'daki bütün formüller için tümevarım şeması eklenmiş $\mathsf{PRA}$'dır.
:::

::: proposition prop:frag-signs (Yeni bir şey yok) {lean="none: Mathlib has no fragments of arithmetic"}
$n \ge 1$ olsun.

1. $\mathcal{L}_A$'nın bir $A$ formülü için ancak ve ancak $\mathsf{I}\Sigma_n \vdash A$ ise $\mathsf{I}\Sigma_n^+ \vdash A$. $\mathsf{PRA}$'nın dilindeki her $A$ formülü için $\mathsf{I}\Sigma_n^+ \vdash A$, $\mathsf{I}\Sigma_n \vdash A^\circ$'yi gerektirir.
2. $\mathsf{PRA}$'da her sınırlı formül bir eşitliğe, her $\Sigma_n^+$ formülü de her değişken listesinin bir elemanı olan bir $\Sigma_n^+$ formülüne denktir.
:::

::: proof
Madde 2 ile başlarız. @exr:hilp-least-number sınırlı bir niceleyiciyi kaldırır ve @lem:hilp-indicator sonucu bir eşitliğe çevirir. İkinci iddia için, $(c)_0$ ve $(c)_1$ iki ters fonksiyonuyla birlikte bir $\langle a, b \rangle$ eşleme fonksiyonu kullanın. $\exists y_1 \, \exists y_2 \, B(y_1, y_2)$ formülü $\exists y \, B((y)_0, (y)_1)$'e denktir.

Madde 1, sağdan sola: $\mathsf{PRA}$, $\mathsf{Q}$'nun aksiyomlarını ispatlar. Madde 2 gereğince $\mathsf{I}\Sigma_n$'nin tümevarım aksiyomları, denklik dışında, $\mathsf{I}\Sigma_n^+$'nınkiler arasındadır. Soldan sağa, @thm:frag-pra-in-isigma için olduğu gibi, $\mathsf{I}\Sigma_n$'nin bir modeliyle akıl yürütürüz. Bir şey yenidir: $\Sigma_n^+$'daki bir $A = \exists \vec{y}_1 \, \forall \vec{y}_2 \cdots B$ formülü için tümevarım. Burada $B^\circ$ $\Delta_1$'dir. Son niceleyiciler $\exists$ ise $B^\circ$'yi bir $\Sigma_1$ formülü olarak, $\forall$ ise bir $\Pi_1$ formülü olarak yazın. Yeni niceleyiciler son listeye katılır. Demek ki $A^\circ$, $\mathsf{I}\Sigma_n$'de $\Sigma_n$'dir ve model onun için tümevarımı sağlar. $\mathcal{L}_A$'nın bir $A$ formülü kendi çevirisine denktir. İkisi yalnızca $x < y$'yi yazma biçiminde ayrılabilir: $\mathcal{L}_A$ bir farkın var olduğunu bir niceleyiciyle söyler, $\mathsf{PRA}$ ise $y \mathbin{\dot -} x \ne 0$ der. $\mathsf{I}\Sigma_1$ iki biçimin denk olduğunu ispatlar.
:::

Demek ki teoremler için semboller yalnızca bir rahatlık işidir. Doğruluk için yalnızca bu kadar değildir. Bir bilgisayar $\mathcal{L}_A$'nın sınırlı bir formülünü ilkel özyinelemeli bir yordamla değerlendirebilir. Bütün ilkel özyinelemeli sembolleri içeren formüller için bu olanaklı değildir. Hepsine karar veren bir tek yordam her ilkel özyinelemeli bağıntıya karar verirdi ve köşegen yöntemi gereğince kendisi ilkel özyinelemeli olmazdı. Kısım 8.4, 8.5 ve 8.7 sembollü dili kullanır ve orada artı işareti olmadan $\mathsf{I}\Sigma_n$, $\Sigma_n$ ve $\Pi_n$ yazarız. @sec:frag-consistency bir doğruluk tanımı gerektirir ve $\mathcal{L}_A$'ya geri döner.

::: check chk:frag-isigma-one

1. 0, 1 ve 2 yerlerinde 1562'nin kalanlarının doğru olduğunu bir hesap makinesiyle kontrol edin.
2. @lem:frag-coding ispatında $d$'nin küçük sayılarla bölünebilmesine nerede, $d$'nin büyük olmasına nerede ihtiyacımız vardır?
3. Dizi yalnızca bir yeni eleman aldığı hâlde @lem:frag-recursion ispatındaki adım neden yeni bir kod gerektirir?
:::
