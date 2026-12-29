---
title: İki terimin oyunu
source: content/F13-proof-theory/07-dialectica/06-dial-interpretation.md
source_hash: "922a28c1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\neg A$ için delilde bir şey olmalıdır. $A$'nın yanlış olduğunu öne sürüyorsanız $A$'yı savunan her girişime cevap verebilmelisiniz. 1958'de Gödel, *Dialectica* dergisinde bunu yapan bir yorum yayımladı ve yorum adını bu dergiden aldı. Her formül iki hamleli bir oyun olur. Siz bir $u$ tanığı söylersiniz. Rakibiniz ona bakar ve bir $x$ itirazı söyler. Sonra bir hesaplama kimin kazandığına karar verir.

## Tanım

::: definition def:dial-dialectica (Dialectica yorumu) {lean="none: planned in math3-lean for propositions of Lean"}
$\mathsf{HA}^\omega$'nın her $A$ formülüne aşağıdaki $A^D = \exists u \, \forall x \, A_D(u, x)$ formülünü veren kurala **Dialectica yorumu** (Dialectica interpretation) denir. Burada $u$ ve $x$, boş olabilen değişken listeleridir ve $A_D$'de ne niceleyici ne $\vee$ vardır. $A$'nın serbest değişkenleri $A_D$'de de geçebilir. $A$ atomikse $A^D = A_D = A$'dır. $A^D = \exists u \, \forall x \, A_D(u, x)$ ve $B^D = \exists v \, \forall y \, B_D(v, y)$ için şunları koyarız:
$$ \begin{aligned} (A \wedge B)^D &= \exists u, v \; \forall x, y \; \bigl( A_D(u, x) \wedge B_D(v, y) \bigr) , \\ (A \vee B)^D &= \exists z, u, v \; \forall x, y \; \bigl( (z = 0 \rightarrow A_D(u, x)) \wedge (\neg \, z = 0 \rightarrow B_D(v, y)) \bigr) , \\ (A \rightarrow B)^D &= \exists V, X \; \forall u, y \; \bigl( A_D(u, X u y) \rightarrow B_D(V u, y) \bigr) , \\ (\forall z \, A(z))^D &= \exists U \; \forall z, x \; A_D(U z, x, z) , \\ (\exists z \, A(z))^D &= \exists z, u \; \forall x \; A_D(u, x, z) . \end{aligned} $$ {#eq:dial-clauses}
:::

$u$'ya $A$'nın *tanıkları*, $x$'e de $A$'nın *itirazları* deriz. Beş maddenin dördü şaşırtıcı değildir. $\wedge$ için iki oyun yan yana oynanır. $\vee$ için tanık tarafla başlar. $\forall z$ için $z$'yi rakip seçer ve tanık ona bağlı olabilir. $\exists z$ için tanık $z$'yi içerir. $P$'de ne niceleyici ne $\vee$ varsa bütün listeler boştur ve $P^D = P$'dir.

$\rightarrow$ maddesi bir açıklama gerektirir. $A \rightarrow B$'nin bir tanığından iki şey istenir. $V$ terimi, $A$'nın bir $u$ tanığını $B$'nin bir $V u$ tanığına çevirir. Bunu öbür okumalardan biliyoruz. $X$ terimi yenidir. Birinin $V u$ tanığına $y$ itirazıyla saldırdığını varsayalım. O zaman $X u y$, $u$'ya bir saldırıdır. $u$ bu tek saldırıdan sağ çıkarsa $V u$ da $y$'den sağ çıkar. Tersinden söylersek: $y$, $V u$'ya bir karşı örnekse $X u y$ de $u$'ya bir karşı örnektir. @fig:dial-game dört hamleyi gösterir.

::: figure fig:dial-game {fig=f13-dial-game width=0.95}
Bir oyun olarak koşullu önerme. Rakip $A$'yı öne sürer ve bir $u$ tanığı söyler. Siz $B$ için bir tanık olarak $V u$ ile cevap verirsiniz. Rakip ona $y$ ile saldırır. Siz saldırıyı $X u y$ olarak geri iletirsiniz. $u$, $X u y$'de başarısız olursa ya da $V u$, $y$'de sağlanırsa siz kazanırsınız.
:::

## Koşullu önermeye dört adım

Bu madde nasıl bulunur? $\exists u \, \forall x \, A_D(u, x) \rightarrow \exists v \, \forall y \, B_D(v, y)$ ile başlayın ve niceleyicileri birbiri ardına öne getirin. Her seferinde en az şey isteyen yolu seçin.

1. Öncülün $u$ tanığı bize verilmiştir. Demek ki formül, sezgici mantık gereğince, $\forall u \, \bigl( \forall x \, A_D(u, x) \rightarrow \exists v \, \forall y \, B_D(v, y) \bigr)$'ye denktir.
2. $\forall x \, A_D$'nin sağlanıp sağlanmadığını bilmeden önce $v$'yi söyleriz: $\forall u \, \exists v \, \bigl( \forall x \, A_D(u, x) \rightarrow \forall y \, B_D(v, y) \bigr)$. Bu adım *evrensel öncüllerden bağımsızlığı* kullanır. Sonra $\forall y$ mantıkla öne gelir: $\forall u \, \exists v \, \forall y \, \bigl( \forall x \, A_D(u, x) \rightarrow B_D(v, y) \bigr)$.
3. $\forall x \, A_D(u, x)$ öncülü yalnızca bir tek $x$ için kullanılır: $\forall u \, \exists v \, \forall y \, \exists x \, \bigl( A_D(u, x) \rightarrow B_D(v, y) \bigr)$. Bu adım Markov ilkesini kullanır. $B_D$ sağlanıyorsa herhangi bir $x$ iş görür. $B_D$ sağlanmıyorsa $x$'lerin hepsi $A_D$'yi sağlıyor değildir, dolayısıyla ilke gereğince $\neg A_D$ olan bir $x$ vardır.
4. Şimdi $v$, $u$'ya, $x$ de $u$ ve $y$'ye bağlıdır. Seçim aksiyomu $V$ ve $X$ fonksiyonlarını verir ve @eq:dial-clauses içindeki maddeye varırız.

Demek ki yorumun arkasında, bütün tipler için ve $P$, $B$ niceleyicisiz olmak üzere, üç ilke durur:
$$ \begin{aligned} \mathsf{MP}^\omega &: \ \neg \neg \exists x \, P(x) \rightarrow \exists x \, P(x) , \\ \mathsf{IP}_\forall &: \ \bigl( \forall x \, B(x) \rightarrow \exists y \, A(y) \bigr) \rightarrow \exists y \, \bigl( \forall x \, B(x) \rightarrow A(y) \bigr) , \\ \mathsf{AC} &: \ \forall x \, \exists y \, A(x, y) \rightarrow \exists Y \, \forall x \, A(x, Y x) . \end{aligned} $$ {#eq:dial-principles}
$\mathsf{IP}_\forall$'de $y$ değişkeni $B$'de serbest değildir. Bu üç aksiyomla her $A$ formülü $\mathsf{HA}^\omega$'da $A^D$'ye denktir. $\rightarrow$ için bunu gördük; öbür bağlaçlar için mantık ve $\mathsf{AC}$ yeter.

## Yanlış ve çifte değilleme

Değillemeyi okuyalım. $\bot$ formülünün listeleri boştur, dolayısıyla $V$ ve $y$ yok olur:
$$ (\neg A)^D = \exists X \, \forall u \; \neg A_D(u, X u) , \qquad (\neg \neg A)^D = \exists U \, \forall X \; \neg \neg A_D \bigl( U X, X (U X) \bigr) . $$ {#eq:dial-double-negation}
$\neg A$ için bir tanık, $A$'nın her $u$ tanığına bir karşı örnek bulan bir fonksiyondur. $\neg \neg A$ hakkındaki bir oyunda rakip böyle bir $X$ fonksiyonu getirir ve siz, $X$'in başarısız olduğu bir $u = U X$ tanığı bulmalısınız. Bu, $A$'nın bütün itirazlara karşı iyi olan bir $u$ tanığından daha zayıftır.

::: example ex:dial-bounded (Bir fonksiyon sınırlıdır)
$f$, $\mathbb{N} \to \mathbb{N}$ tipinde bir değişken ve $A$, $\exists b \, \forall x \, (f x \le b)$ formülü olsun. $b$ tanığı ve $x$ itirazıyla zaten doğru biçimdedir. Çifte değillemesi için @eq:dial-double-negation şunu verir:
$$ \exists B \, \forall X \; \bigl( f (X (B X)) \le B X \bigr) , $$
burada bir eşitliğin önündeki iki değillemeyi yazmadık. Burada $X$, $\mathbb{N} \to \mathbb{N}$ tipinde, $B$ ise düzeyi 2 olan $(\mathbb{N} \to \mathbb{N}) \to \mathbb{N}$ tipindedir. Bir $X$ fonksiyonu önerilen her $b$ sınırına şunu söyler: “$X(b)$ yerine bak”. Tanık, bu tek testi geçen bir $b$ vermelidir.

$f$'nin değerleri $0, 3, 1, 5, 2$ ve sonra yalnızca 0 ise 5 sayısı bütün testleri geçer. $X(b) = b + 1$ için $b = 1$ de yeterince iyidir, çünkü $f(2) = 1$'dir.
:::

::: example ex:dial-markov (Markov ilkesi bir terim kazanır)
$P(y)$, niceleyicisiz olsun ve $\vee$ içermesin. $\exists y \, P(y)$ formülünün tanığı $y$'dir ve itirazı yoktur. Demek ki $(\neg \exists y \, P)^D$, tanığı olmayan $\forall y \, \neg P(y)$'dir ve $(\neg \neg \exists y \, P)^D$, $\exists y \, \neg \neg P(y)$'dir. $y$ tanığı geri gelmiştir. Markov ilkesi için $\rightarrow$ maddesi şunu verir:
$$ \bigl( \neg \neg \exists y \, P(y) \rightarrow \exists y \, P(y) \bigr)^D = \exists Y \, \forall y \; \bigl( \neg \neg P(y) \rightarrow P(Y y) \bigr) . $$
$Y = \lambda y . \, y$ terimi bir tanıktır. Demek ki çifte değilleme ihtiyacımız olanı korumuştur ve Markov ilkesine yapacak bir şey kalmaz.
:::

Değiştirilmiş gerçeklenebilirlikte $\neg \neg \exists y \, P(y)$ öncülünün delili boştur ve $y$'nin hiçbir yerden gelmesi gerekirdi.

$E$ cümlemiz için yorum, @ex:dial-even-modified içindeki aynı üç fonksiyonu verir, çünkü $E$'de koşullu önerme yoktur. Bir $\forall x \, \exists y \, \forall z \, P(x, y, z)$ cümlesi $\exists Y \, \forall x, z \; P(x, Y x, z)$ olur. Demek ki burada $\mathsf{HA}$'nın bu biçimdeki bir teoremi, bütün $z$'ler için iyi olan bir $Y$ fonksiyonu verir. Negatif çeviriden sonra aynı cümle şu olur:
$$ \exists Y \, \forall x, Z \; P \bigl( x, Y x Z, Z (Y x Z) \bigr) , $$ {#eq:dial-three-quantifiers}
ve $\mathsf{PA}$ içindeki bir ispatın bize vereceği budur. @sec:dial-opening kısmında $Z$'nin rolünü $K$ fonksiyonu oynadı.

::: check chk:dial-interpretation

1. $A = \forall x \, (f x = 0) \rightarrow \forall y \, (g y = 0)$ için $A^D$'yi yazın. $X$ terimi ne yapar?
2. Adım 3'te öncül yalnızca bir tek $x$ için kullanılır. Bir ispat $\forall x \, A_D$'yi iki farklı $x$ için kullanabilir. Ne yapılabilir? Bunu bir sonraki kısım cevaplar.
3. $f$'nin değerlerinin en çok 7 olduğunu biliyorsanız @ex:dial-bounded içindeki gibi, her $X$ için işleyen bir $B$ verin.
:::
