---
title: PRA ve kodlar
source: content/F13-proof-theory/03-ordinal-notations/06-onot-arithmetic.md
source_hash: "22077ca9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kod sonlu bir nesnedir, bu yüzden bir numarası olabilir ve sayılar hakkındaki bir teori ondan söz edebilir. Bu kısımda $\mathsf{PRA}$ sıralamayı ve işlemleri öğrenir. Şimdiye kadar kullandığımız bütün yasaları ispatlar. Sıralamanın bir iyi sıralama olduğunu ispatlamaz; bunu aritmetikte söylemenin iki yolunu yazarız.

## Kodların numaraları

F5 sonlu bir diziyi bir sayıyla kodlar: $\operatorname{code}() = 0$ ve $\operatorname{code}(a_1, \dots, a_k) = \operatorname{cons}(a_1, \operatorname{code}(a_2, \dots, a_k))$; burada $\operatorname{cons}(a, z) = 1 + \pi(a, z)$'dir ve $\pi$, @eq:rgm-pairing içindeki eşleme fonksiyonudur. Bir ifade, üslerinin listesidir, bu yüzden bu kodlamayı içeriden dışarıya doğru tekrar tekrar kullanırız. Bir ifadenin *numarası* şudur:
$$ \# 0 = 0, \qquad \#(\omega^{a_1} + \dots + \omega^{a_k}) = \operatorname{code}(\# a_1, \dots, \# a_k) . $$ {#eq:onot-number}
Demek ki $\operatorname{cons}(a, u)$, önünde $\omega^a$ bulunan ve sonra $u$'nun terimleri gelen ifadenin numarasıdır. Her $x \ge 1$ sayısı tam olarak bir ikili için $\operatorname{cons}(a, u)$'dur ve $a$ ile $u$, $x$'ten küçüktür (@eq:rgm-pairing ve @prop:prec-coding ispatı). Dolayısıyla her sayı tam olarak bir ifadenin numarasıdır. İlkleri şunlardır:

| Numara | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| İfade | $0$ | $1$ | $\omega$ | $2$ | $\omega^\omega$ | $\omega + 1$ | $1 + \omega$ | $\omega^2$ | $\omega^\omega + 1$ | $\omega \cdot 2$ | $3$ | $\omega^{\omega^\omega}$ |

6 numarası hiçbir koda ait değildir, çünkü $1 + \omega$'nın üsleri artar. $\operatorname{Code}(x)$, $x$'in bir kodun numarası olduğunu söylesin.

## PRA neyi ispatlar?

::: proposition prop:onot-arithmetization ($\mathsf{PRA}$ içinde kodlar) {lean="none: Mathlib has no theory PRA"}
Hepsi kodların numaraları için olmak üzere $\operatorname{Code}(x)$ ve $x \prec y$ bağıntıları, $N(x)$ normu, $x \oplus y$ ve $x \mathbin{\hat{+}} y$ toplamları, $\hat\omega^x$ kuvveti ve $x[n]$ elemanı ilkel özyinelemelidir. Bunların uygun tanımları için $\mathsf{PRA}$ şunları ispatlar:

1. bütün $x$ ve $y$ için $x \prec y$, $x = y$ ve $y \prec x$'ten tam olarak biri geçerlidir; $x \prec y$ ve $y \prec z$ ise $x \prec z$ olur; ve hiçbir zaman $x \prec 0$ olmaz;
2. bütün $x, y, z$ kodları için: $x \oplus y$ bir koddur, $x \oplus y = y \oplus x$, $(x \oplus y) \oplus z = x \oplus (y \oplus z)$, $x \oplus 0 = x$ ve $y \prec z$ ise $x \oplus y \prec x \oplus z$ olur;
3. bütün $x, y, z$ kodları ve bütün $n$ için şu yasalar. Önce, $\hat\omega^x$, $x \mathbin{\hat{+}} y$ ve $x[n]$ koddur. Kuvvet için $x \prec \hat\omega^x$ ve $x \prec y$ ise $\hat\omega^x \prec \hat\omega^y$ olur. Olağan toplam için $(x \mathbin{\hat{+}} y) \mathbin{\hat{+}} z = x \mathbin{\hat{+}} (y \mathbin{\hat{+}} z)$ ve $y \prec z$ ise $x \mathbin{\hat{+}} y \prec x \mathbin{\hat{+}} z$ olur. $x, y \prec \hat\omega^z$ ise $x \oplus y \prec \hat\omega^z$ olur. $x \ne 0$ ise $x[n] \prec x$ olur. $x$ bir limitse, $y \prec x$ ve $N(y) \le n$ ise $y \prec x[n]$ olur.
:::

Birinci maddede $x$ ve $y$ herhangi sayılardır. Şapkalar yalnızca kodlar üzerindeki işlemleri sayıların toplamından ayırır ve bu kısımdan sonra onları yazmayız.

::: proof
*Tanımlar.* Her fonksiyon, daha küçük sayılardan özyinelemeyle tanımlanır. Sıralamanın denklemleri şunlardır:
$$ \begin{aligned} & \text{geçersiz: } x \prec 0, \qquad 0 \prec \operatorname{cons}(b, v), \\ & \operatorname{cons}(a, u) \prec \operatorname{cons}(b, v) \; \leftrightarrow \; a \prec b \, \vee \, (a = b \wedge u \prec v) . \end{aligned} $$ {#eq:onot-order-pra}
Bu, @def:onot-code içindeki sıralamadır: Birinci üsler farklıysa onlar karar verir, aynıysa geri kalan karar verir. Sağ yan $(a, b)$ ve $(u, v)$ ikililerini sorar. İkisinin de bileşenleri soldaki ikilinin bileşenlerinden küçüktür ve $\pi$ her argümanında kesin artar. Bu yüzden $\pi(x, y)$'deki doğruluk değeri, daha küçük sayılardaki doğruluk değerlerinden hesaplanır. Bu bir değerler geçmişi özyinelemesidir ve ilkel özyinelemeli kalır (@prop:prec-course-of-values). Geçmişi olağan bir özyinelemeyle kurulur ve $\mathsf{PRA}$, geçmişin uzunluğu üzerinde tümevarımla her bileşenin doğru olduğunu ispatlar. Demek ki $\mathsf{PRA}$, @eq:onot-order-pra denklemlerini ispatlar.

Öbür tanımlar da aynı biçimdedir. $\operatorname{Code}(0)$ geçerlidir ve $\operatorname{Code}(\operatorname{cons}(a, u))$, $a$ ve $u$'nun kod olduğunu, ayrıca $u = 0$ olduğunu ya da $u$'nun birinci bileşeninin $a$'nın üstünde olmadığını söyler. Ayrıca $\hat\omega^x = \operatorname{cons}(x, 0)$, $x \oplus 0 = 0 \oplus x = x$ ve
$$ \operatorname{cons}(a, u) \oplus \operatorname{cons}(b, v) = \begin{cases} \operatorname{cons}(b, \operatorname{cons}(a, u) \oplus v) & \text{eğer } a \prec b, \\ \operatorname{cons}(a, u \oplus \operatorname{cons}(b, v)) & \text{aksi hâlde.} \end{cases} $$ {#eq:onot-merge}
Norm için $N(\operatorname{cons}(a, u)) = 1 + N(a) + N(u)$ olur. Olağan toplam, $x$ üzerinde özyinelemeyle @eq:onot-ordinary-sum eşitliğini izler; $x[n]$ ise $n$ sabitken $x$ üzerinde özyinelemeyle @def:onot-fundamental-sequence tanımını izler.

*Sıralama.* $\mathsf{PRA}$ içinde, sınırlı niceleyicili formüller için tümevarımı, güçlü biçimiyle de kullanabiliriz (@lem:hilp-indicator ve ondan sonraki metin). $A(k)$, bütün $x, y \le k$ için $x \prec y$, $x = y$, $y \prec x$'ten tam olarak birinin geçerli olduğunu söylesin. Bütün $j < k$ için $A(j)$'den $A(k)$'yi ispatlarız. $x = 0$ ya da $y = 0$ ise @eq:onot-order-pra içindeki birinci satırı kullanın. $x = \operatorname{cons}(a, u)$ ve $y = \operatorname{cons}(b, v)$ olsun. Dört parçanın hepsi $k$'nin altındadır. Hipotez gereğince $a \prec b$, $a = b$, $b \prec a$'dan tam olarak biri geçerlidir. Birinci durumda yalnızca $x \prec y$, üçüncü durumda yalnızca $y \prec x$ geçerlidir. İkinci durumda $u \prec v$, $u = v$, $v \prec u$'dan tam olarak biri geçerlidir ve $x$ ile $y$ arasındaki ilişki, $u$ ile $v$ arasındakinin aynısıdır.

$B(k)$, bütün $x, y, z \le k$ için, $x \prec y$ ve $y \prec z$ ise $x \prec z$ olduğunu söylesin. Burada $y$ ve $z$, $0$ değildir ve $x = 0$ için iddia açıktır. $x, y, z$'nin birinci bileşenleri $a, b, c$, geri kalanları $u, v, w$ olsun. O zaman $a \prec b$ ya da $a = b$, ayrıca $b \prec c$ ya da $b = c$ olur. En az bir $\prec$ varsa hipotez $a \prec c$ verir ve $x \prec z$ olur. $a = b = c$ ise $u \prec v$ ve $v \prec w$ olur. Hipotez $u \prec w$ verir ve yine $x \prec z$ olur.

*Doğal toplam.* @sec:onot-natural-sum kısmını izleriz. $m(x, e)$, $x$ içinde $e$'ye eşit olan bileşenlerin sayısı olsun: $m(0, e) = 0$'dır ve $m(\operatorname{cons}(a, u), e)$, $a = e$ ise $m(u, e) + 1$, değilse $m(u, e)$'dir. $x$ ve $y$ sayılarının toplamı için bir sınır üzerinde tümevarımla @eq:onot-merge şunu verir:
$$ m(x \oplus y, e) = m(x, e) + m(y, e) . $$ {#eq:onot-count-pra}
Aynı tümevarım, $x$ ve $y$ kodsa $x \oplus y$'nin de kod olduğunu gösterir: $x \oplus y$'nin birinci bileşeni, iki birinci bileşenden biridir ve öbürünün altında değildir. Sonra, $x = \operatorname{cons}(a, u)$ bir kodsa ve $a \prec f$ ise $m(x, f) = 0$ olur. Bu, $x$ üzerinde bir tümevarımdır, çünkü ya $u = 0$'dır ya da $u$'nun birinci bileşeni $a$'nın üstünde değildir, dolayısıyla $f$'nin altındadır.

Şimdi @lem:onot-count. $x$ ve $y$ kodları için $E(x, y)$, $m(x, e) < m(y, e)$ olan ve $e \prec f$ koşulunu sağlayan bütün $f \le x + y$ için $m(x, f) = m(y, f)$ olan bir $e \le y$ bulunduğunu söylesin. $f$ için konan sınır hiçbir şey kaybettirmez, çünkü $x$'in bir bileşeni $x$'ten küçüktür. $x \prec y$ ise $E(x, y)$ olduğunu iddia ediyoruz. Tümevarım, $x$ ve $y$ için bir sınır üzerindedir. $x = 0$ için $e$ olarak $y$'nin birinci bileşenini alın. $a \prec b$ olmak üzere $x = \operatorname{cons}(a, u)$ ve $y = \operatorname{cons}(b, v)$ için $e = b$ alın: Ne $b$ ne de $b$'nin üstündeki herhangi bir $f$, $x$ içinde geçer ve $b$'nin üstündeki hiçbir $f$, $y$ içinde geçmez. $a = b$ ve $u \prec v$ için $u$ ile $v$'nin $e$'sini alın. İki yanda bir $a$ bileşeni daha olması hiçbir şeyi değiştirmez.

Tersine, $E(x, y)$ ise $x \prec y$ olur. Önermenin birinci maddesi gereğince $x = y$ ve $y \prec x$ durumlarını elemek yeterlidir. $x = y$ ise bütün sayılar eşittir. $y \prec x$ ise $E(y, x)$, en az bir $e'$ ile geçerlidir. $e = e'$ ise iki sayının her biri öbüründen küçüktür. $e \prec e'$ ise $e'$'deki sayılar $E(x, y)$ gereğince eşit, $E(y, x)$ gereğince farklıdır. $e' \prec e$ durumu da aynıdır.

Demek ki sayıları eşit olan iki kod eşittir, çünkü aksi hâlde biri daha küçük olur ve bir sayı farklı olur. @prop:onot-natural-sum ispatındaki gibi, @eq:onot-count-pra ile madde 2'deki yasalar sayıların yasalarından çıkar.

*Öbür işlemler.* Bunlar aynı türden kısa tümevarımlardır. $x \prec \hat\omega^x$ için $x = \operatorname{cons}(a, u)$ olsun. Hipotez gereğince $a \prec \operatorname{cons}(a, 0)$ olur ve $\operatorname{cons}(a, 0)$, $x$'tir ya da $x$'in altındadır. Demek ki $a \prec x$ ve buradan $\operatorname{cons}(a, u) \prec \operatorname{cons}(x, 0)$. $\hat\omega^x \prec \hat\omega^y$ yasası @eq:onot-order-pra denklemlerinin bir durumudur. Aynı denklemler, bir kodun ancak ve ancak $0$ ise ya da birinci bileşeni $z$'nin altındaysa $\hat\omega^z$'nin altında olduğunu gösterir ve bu, $x, y \prec \hat\omega^z$ için yasayı verir. $\hat{+}$ yasaları, @eq:onot-ordinary-sum içindeki durumlarla $x$ üzerinde tümevarımlardır. Son iddialar olan $x[n] \prec x$ ve @lem:onot-norm-step içindeki madde 2 için, @sec:onot-fundamental kısmındaki ispatlar $n$ sabitken tümevarımlardır ve bunlardaki bütün kodlar $x$ ve $y$ ile sınırlıdır. Bu yüzden $\mathsf{PRA}$ onları yürütebilir.
:::

Verilen iki kod için daha fazlası vardır: $a < b$ doğruysa $\mathsf{PRA}$, @lem:hilp-computes gereğince $\overline{\# a} \prec \overline{\# b}$ kapalı formülünü ispatlar. Önerme ise bütün kodlardan aynı anda söz eder.

@lem:onot-norm-step içindeki madde 3 bu listede yoktur. İspatımız, kodların iyi sıralı olduğunu kullandı. Sabit bir $n$ sayısıyla yapılan bir yürüyüş için buna gerek yoktur. Her kodda $\omega$'yı $n + 2$ sayısı olarak okuyun. O zaman her kodun değeri bir sayıdır ve $n$ sayısıyla her adım bu değeri küçültür. $\mathsf{PRA}$ bunu yürütebilir. Bu yöntem bütün azalan kod dizileri için işlemez, örneğin sayı her adımda değişebiliyorsa işlemez.

## Sıralamanın bir iyi sıralama olduğunu söylemek

Bir iyi sıralama, bütün alt kümelerle tanımlanır. Aritmetiğin hiçbir formülünde alt kümeler üzerinde bir niceleyici yoktur, bu yüzden sayılar hakkındaki bir teori yalnızca daha zayıf bir şey söyleyebilir. Yaygın iki yol vardır. Birincisi, her seferinde bir formül için, sıralama boyunca tümevarımdır.

::: definition def:onot-ti-schema (Formüller için sonlu ötesi tümevarım) {lean="none: Mathlib has no theory PRA"}
$T$, $\mathsf{PRA}$'yı içeren bir teori ve $A(x)$, $T$'nin belki başka serbest değişkenleri de olan bir formülü olsun. Bu tanımda $\forall x$ ve $\forall y$ niceleyicileri kodlar üzerindedir ve $\mathsf{PRA}$'nın bir formülü, onun $T$'ye çevirisini temsil eder. Şöyle yazarız:
$$ \begin{aligned} \mathrm{Prog}(A) \; &= \; \forall x \, \bigl( \forall y \, (y \prec x \rightarrow A(y)) \rightarrow A(x) \bigr) , \\ \mathrm{TI}(\alpha, A) \; &= \; \mathrm{Prog}(A) \rightarrow \forall x \, (x \prec \alpha \rightarrow A(x)) . \end{aligned} $$ {#eq:onot-ti}
Sözle söylersek $\mathrm{Prog}(A)$, $A$'nın *ilerleyici* olduğunu söyler: $A$, bir koddan küçük bütün kodlar için geçerliyse o kod için de geçerlidir. $\alpha = \varepsilon_0$ için $x \prec \alpha$ koşulunu yazmayın. $T$ içinde $\alpha$'ya kadar **sonlu ötesi tümevarım şeması** (schema of transfinite induction), $T$'nin her $A$ formülü için bir tane olmak üzere bütün $\mathrm{TI}(\alpha, A)$ formüllerinin kümesidir.
:::

Bu cümlelerin her biri doğal sayılar için doğrudur. $A$ ilerleyiciyse ve en az bir kod için geçerli değilse, geçerli olmadığı en küçük kodu alın (@thm:onot-order-type). $A$ bütün küçük kodlar için geçerlidir ve bu bir çelişkidir. Soru, bir teorinin bu cümlelerden hangilerini ispatladığıdır.

::: example ex:onot-ti-omega ($\omega$'ya kadar sonlu ötesi tümevarım)
$\mathsf{PRA}$, niceleyicisiz her $A$ formülü için $\mathrm{TI}(\omega, A)$'yı ispatlar. $c(0) = 0$ ve $c(i + 1) = \operatorname{cons}(0, c(i))$ olsun. Demek ki $c(i)$, $i$ kodunun numarasıdır ve $\mathsf{PRA}$, $x \prec \omega$ olan kodların $c(i)$ değerleri olduğunu ve $c(j) \prec c(i)$'nin $j < i$'ye denk olduğunu ispatlar. $\mathrm{Prog}(A)$'yı varsayalım. $B(i)$, $\forall j < i \; A(c(j))$ formülü olsun. Bunun yalnızca sınırlı bir niceleyicisi vardır. $B(0)$ geçerlidir. $B(i)$ geçerliyse $A$, $c(i)$'nin altındaki bütün kodlar için geçerlidir; bu yüzden $A(c(i))$ ve dolayısıyla $B(i + 1)$ de geçerlidir. Tümevarımla $B(i)$ bütün $i$ için geçerlidir. $\mathsf{PA}$ içinde aynı ispat her $A$ formülü için işler, çünkü $\mathsf{PA}$'da $B$ için tümevarım vardır.
:::

İkinci yol dizilerden söz eder. Bir fonksiyon sembolüyle verilen dizilere bakar.

::: definition def:onot-descent (İniş ilkesi) {lean="none: Mathlib has no theory PRA"}
$f(\vec z, i)$, $\mathsf{PRA}$'nın bir fonksiyon sembolü olsun. $f$ için *iniş ilkesi* şu cümledir:
$$ \forall \vec z \; \exists i \; \neg \bigl( \operatorname{Code}(f(\vec z, i)) \wedge \operatorname{Code}(f(\vec z, i + 1)) \wedge f(\vec z, i + 1) \prec f(\vec z, i) \bigr) . $$ {#eq:onot-descent}
:::

Demek ki hiçbir $f(\vec z, 0), f(\vec z, 1), \dots$ dizisi, sonsuza kadar azalan bir kod dizisi değildir. Bu cümleler de doğrudur. Birinci yol ikincisini gerektirir.

::: lemma lem:onot-ti-descent (Tümevarım inişi verir) {lean="none: Mathlib has no theory PRA"}
$T$, $\mathsf{PRA}$'yı içersin. Her $f$ için öyle bir $D(x)$ formülü vardır ki $\mathrm{TI}(\varepsilon_0, D)$ aksiyomuyla birlikte $T$, $f$ için iniş ilkesini ispatlar.
:::

::: proof
$f(\vec z, i)$ için $f(i)$ yazın ve $G(j)$, @eq:onot-descent içinde $\exists i$'den sonraki formülün $i$ yerine $j$ konmuş hâli olsun: Dizi $j$'de azalmaz. $D(x)$, $\forall i \, ( f(i) = x \rightarrow \exists j \ge i \; G(j) )$ olsun. $D$'nin ilerleyici olduğunu gösteririz. $x$ bir kod olsun, bütün $y \prec x$ için $D(y)$ geçerli olsun ve $f(i) = x$ olsun. $G(i)$ geçerliyse $j = i$ alın. Değilse $f(i + 1)$, $x$'in altında bir koddur. Bu yüzden $D(f(i + 1))$ geçerlidir ve $G(j)$'yi sağlayan bir $j \ge i + 1$ verir. $\mathrm{TI}(\varepsilon_0, D)$ gereğince $D$ formülü bütün kodlar için geçerlidir. $f(0)$ bir kodsa $D(f(0))$, $G(j)$'yi sağlayan bir $j$ verir. $f(0)$ kod değilse $G(0)$ geçerlidir.
:::

Şimdi kodlar hakkında üç önerme var ve bunlar birbirine karıştırılmamalıdır.

- *Sıralama bir iyi sıralamadır.* Bu, @thm:onot-order-type teoremidir. Bütün kod kümelerinden söz eder ve kümeler teorisinin bir teoremidir.
- *$T$'nin formülleri için sonlu ötesi tümevarım.* Bu bir şemadır. Bir teori onun bazı örneklerini ispatlayıp bazılarını ispatlamayabilir.
- *İniş ilkesi.* Yalnızca ilkel özyinelemeli bir tanımı olan dizilerden söz eder; her $f$ için bir cümledir.

Bölüm 4 bunlar hakkında iki olgu ispatlar. Peano aritmetiği, her $\alpha$ kodu ve her $A$ formülü için $\mathrm{TI}(\alpha, A)$'yı ispatlar. Tutarlıysa $\mathrm{TI}(\varepsilon_0, A)$ cümlelerinin en az birini ispatlamaz. Ayrıca şu özelliği taşıyan bir $f$ fonksiyonu vardır: $f$ için iniş ilkesiyle birlikte $\mathsf{PRA}$, $\mathsf{PA}$'nın tutarlı olduğunu ispatlar. Demek ki @thm:hilp-second gereğince tutarlı bir $\mathsf{PA}$ bu iniş ilkesini ispatlamaz; $\mathsf{PRA}$ da ispatlamaz.

::: check chk:onot-arithmetic

1. $12 = 1 + \pi(3, 1)$ ise 12 numarası hangi ifadenindir? Tabloyu kullanın.
2. $B(k)$ formülünün sınırlı niceleyicileri hangileridir ve $\mathsf{PRA}$ bunlara neden izin verir?
3. @lem:onot-ti-descent ispatındaki $D(x)$ formülü $\mathsf{PRA}$'nın tümevarımında kullanılabilir mi?
4. $\mathsf{PA}$'nın her $\alpha < \varepsilon_0$ için $\mathrm{TI}(\alpha, A)$'yı ispatladığını varsayın. Buradan neden $\mathrm{TI}(\varepsilon_0, A)$'yı ispatladığı çıkmaz?
:::
