---
title: Sonlu araçlar
source: content/F13-proof-theory/01-hilberts-program/03-hilp-pra.md
source_hash: "b44ef1e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi yöntemler sonludur? Hilbert örnekler verdi, ama bir tanım vermedi. Sembol dizgileriyle hesap yaptı, özyinelemeyle fonksiyonlar tanımladı ve her durumda kontrol edilebilen önermeler için tümevarım kullandı. @prop:hilp-toy-consistent ispatı da aynısını yaptı: $S$ sembollerinin sayısını terimler üzerinde özyinelemeyle tanımladı ve iki sayı arasındaki bir eşitlik için tümevarım kullandı. Bu kısımda bu yöntemleri tek bir teoride topluyoruz.

## Teori

Önce fonksiyonlar gelir. İlkel özyinelemeli bir fonksiyon, birkaç başlangıç fonksiyonundan bileşkeyle ve $h(x, 0) = f(x)$, $h(x, y + 1) = g(x, y, h(x, y))$ özyinelemesiyle kurulur (@def:prec-primitive-recursive). Fonksiyonun kuruluş adımları sonlu bir terim oluşturur ve bu terime fonksiyonun bir *tanımı* deriz. Bir fonksiyonun birçok tanımı vardır. Teoride her tanım için bir fonksiyon sembolü bulunur.

::: definition def:hilp-pra (İlkel özyinelemeli aritmetik) {lean="none: Mathlib has no theory PRA"}
$\mathsf{PRA}$'nın dilinde $=$ sembolü, $0$ sabiti, tekli $S$ fonksiyon sembolü ve ilkel özyinelemeli bir fonksiyonun her tanımı için, aynı sayıda argümanlı bir fonksiyon sembolü vardır. Klasik birinci mertebeden mantıkta şu aksiyomlara sahip $\mathsf{PRA}$ teorisine **ilkel özyinelemeli aritmetik** (primitive recursive arithmetic) denir.

1. $S(x) \ne 0$ ve $S(x) = S(y) \rightarrow x = y$.
2. Her fonksiyon sembolünün *tanımlayıcı eşitlikleri*. Başlangıç fonksiyonları için bunlar $\operatorname{zero}(x) = 0$, $\operatorname{succ}(x) = S(x)$ ve $\operatorname{proj}^k_i(x_1, \dots, x_k) = x_i$ eşitlikleridir. $g$'nin $f_1, \dots, f_l$ ile $h$ bileşkesi için eşitlik $h(\vec{x}) = g(f_1(\vec{x}), \dots, f_l(\vec{x}))$ olur. $f$ ve $g$'den özyinelemeyle elde edilen $h$ için iki eşitlik vardır: $h(\vec{x}, 0) = f(\vec{x})$ ve $h(\vec{x}, S(y)) = g(\vec{x}, y, h(\vec{x}, y))$. Özyineleme bir $a$ sayısıyla başlıyorsa bunlar $h(0) = \bar{a}$ ve $h(S(y)) = g(y, h(y))$ eşitlikleridir.
3. Niceleyicisiz formüller için *tümevarım*: başka değişkenler de içerebilen her niceleyicisiz $A(x)$ formülü için
$$ A(0) \wedge \forall x \, \bigl( A(x) \rightarrow A(S(x)) \bigr) \rightarrow \forall x \, A(x) . $$ {#eq:hilp-pra-induction}
:::

Bir aksiyomdaki serbest değişkenler bütün sayıların yerine geçer, bu yüzden her aksiyomun önünde evrensel niceleyiciler olduğunu düşünün. $f$'nin bir tanımının sembolü için $f$ yazarız ve tanıdık fonksiyonlar olağan gösterimlerini korur. Dolayısıyla $\mathsf{PRA}$'daki $x + y$, @prop:prec-arithmetic içindeki $\operatorname{Rec}(\operatorname{proj}^1_1, \operatorname{succ} \circ \operatorname{proj}^3_3)$ tanımının sembolüdür. Tanımlayıcı eşitlikleri, parçalarının tanımlayıcı eşitlikleriyle birlikte
$$ x + 0 = x, \qquad x + S(y) = S(x + y) , $$ {#eq:hilp-pra-sum}
eşitliklerini verir. Bunlar @sec:hilp-opening kısmındaki son iki kuraldır. Aynı yolla $x \cdot 0 = 0$ ve $x \cdot S(y) = x \cdot y + x$ eşitlikleri ile kuvvetler, önceki sayı fonksiyonu ve 0'da duran $x \mathbin{\dot -} y$ farkı için eşitlikler elde edilir.

@fig:hilp-pra üç katmanı gösterir. Birincisi yukarı doğru büyür: Yeni bir fonksiyon, daha eski fonksiyonlardan tanımlanır. İkinci katman her yeni fonksiyonun eşitliklerini ekler. Üçüncü katman tek bir ilkedir, tümevarımdır ve $A(x)$ formülünün niceleyicisi olmadığı için tek tek durumlar düzeyinde kalır.

::: figure fig:hilp-pra {fig=f13-hilp-pra width=0.95}
$\mathsf{PRA}$'nın üç katmanı. En alttaki katmanda her biri daha öncekilerden tanımlanan fonksiyon sembolleri vardır: toplama ardıldan, çarpma toplamadan, kuvvet çarpmadan. Orta katmanda her birinin iki eşitliği vardır. En üst katmanda hepsi için tek bir kural vardır: niceleyicisiz bir $A$ formülü için, $A(0)$'dan ve $A(x)$'ten $A(S(x))$'e giden adımdan, her $x$ için $A(x)$'e geçer.
:::

Bunu $\mathsf{PA}$ (@def:pa-peano-arithmetic) ile karşılaştırın. $\mathsf{PA}$'da yalnızca $S$, $+$ ve $\cdot$ fonksiyon sembolleri ve bütün formüller için tümevarım vardır. $\forall y \, \exists z \, B(x, y, z)$ gibi niceleyicili bir formül, tümevarımın her adımında sonsuz sayıda sayıdan söz eder. $\mathsf{PRA}$ bunu yasaklar ve karşılığında daha çok fonksiyona sahiptir.

Tümevarım kullanmasa da, $\mathsf{PRA}$'nın mantığında bizim biçimimizde niceleyiciler vardır. Bu elverişlidir, çünkü “bir ispat vardır” önermesini $\mathsf{PRA}$'nın bir formülü olarak yazmak isteriz. Hilbert, Bernays ve Skolem [@skolem1923; @hilbertbernays1968] niceleyicisiz bir hesabı yeğledi. Orada tümevarım, niceleyicisiz formüller için bir kuraldır. İki biçim aynı niceleyicisiz formülleri ispatlar. Bunun nedeni Kısım 2.4'teki Herbrand teoremidir ve bu olguyu kullanmıyoruz.

## Üç ispat

Toplamanın değişmeli olduğunu ispatlıyoruz. Her tümevarım bir eşitlik içindir ve öbür değişkenler sabit kalır.

::: example ex:hilp-commutative (Toplama $\mathsf{PRA}$'da değişmelidir)
*Birinci tümevarım:* $0 + x = x$. $x = 0$ için bu $0 + 0 = 0$ eşitliğidir ve @eq:hilp-pra-sum eşitliklerinin bir örneğidir. $0 + x = x$ olduğunu varsayalım. O zaman $0 + S(x) = S(0 + x) = S(x)$.

*İkinci tümevarım, $y$ sabitken $x$ üzerinde:* $S(y) + x = S(y + x)$. $x = 0$ için iki yan da $S(y)$'dir. Eşitliği $x$ için varsayalım. O zaman
$$ S(y) + S(x) = S(S(y) + x) = S(S(y + x)) = S(y + S(x)) . $$
İlk ve son adım @eq:hilp-pra-sum eşitliklerini, ortadaki adım hipotezi kullanır.

*Üçüncü tümevarım, $y$ sabitken $x$ üzerinde:* $y + x = x + y$. $x = 0$ için birinci tümevarımdan $y + 0 = y = 0 + y$ elde ederiz. $y + x = x + y$ olduğunu varsayalım. O zaman
$$ y + S(x) = S(y + x) = S(x + y) = S(x) + y , $$
Burada son adım, harfleri yer değiştirmiş ikinci tümevarımdır.
:::

F2 aynı yasayı $\mathsf{PA}$'da ispatlar (@prop:pa-add-commutative). Orada $\forall y$ niceleyicisi tümevarım formülünün içine konabilir. Burada buna izin yoktur ve gerek de yoktur. Böyle bir niceleyici kullanan bazı ispatların değişmesi gerekir. $x$'ten $S(x)$'e giden adım hipoteze $y$'nin başka bir değeri için ihtiyaç duyuyorsa, tümevarım formülünün önünde $\forall y$ bulunmalıdır ve $\mathsf{PRA}$'nın yeni bir fikre ihtiyacı vardır. @exr:hilp-trichotomy, iyi seçilmiş bir eşitliğin bunu onardığı bir durum içerir.

Sıralama yeni bir sembol istemez: $x < y$, $y \mathbin{\dot -} x \ne 0$ için, $x \le y$ ise $x \mathbin{\dot -} y = 0$ için bir kısaltmadır. @exr:hilp-trichotomy gereğince $\mathsf{PRA}$, $x < y$, $x = y$ ve $y < x$ bağıntılarından tam olarak birinin sağlandığını ve $x \le y$'nin, $x < y$ ya da $x = y$ demek olduğunu ispatlar. Olağan yasalar benzer tümevarımlarla çıkar ve bundan sonra onları kullanırız.

## Niceleyicisiz formüller eşitliktir

Niceleyicisiz bir formül, birkaç eşitlik, “ve”, “veya” ve “değil” içererek uzun olabilir. Doğruluk değerinin tamamını bir fonksiyon taşıyabilir.

::: lemma lem:hilp-indicator (Niceleyicisiz formüller) {lean="none: Mathlib has no theory PRA"}
$\mathsf{PRA}$'nın her niceleyicisiz $A(\vec{x})$ formülü için öyle bir $\chi_A$ fonksiyon sembolü vardır ki $\mathsf{PRA}$ şunları ispatlar:
$$ \chi_A(\vec{x}) = 0 \vee \chi_A(\vec{x}) = \bar{1} \qquad \text{ve} \qquad A(\vec{x}) \leftrightarrow \chi_A(\vec{x}) = \bar{1} . $$
:::

::: proof
$n(z) = 1 \mathbin{\dot -} z$ olsun. $\mathsf{PRA}$, tümevarımla, $z = 0$ ya da $z = S(\operatorname{pred}(z))$ olduğunu ispatlar. Birinci durumda $n(z) = \bar{1}$, ikincisinde $n(z) = 0$. Dolayısıyla $n(z) = \bar{1}$, $z = 0$'a denktir.

Bir $t = u$ eşitliği için $\chi_A = n\bigl( (t \mathbin{\dot -} u) + (u \mathbin{\dot -} t) \bigr)$ olsun. Bir toplam yalnızca iki parçası da 0 ise 0'dır, çünkü $S(z)$ hiçbir zaman 0 değildir. @exr:hilp-trichotomy gereğince iki fark ancak ve ancak $t = u$ ise 0'dır. $\neg A$ için $n(\chi_A)$, $A \wedge B$ için $\chi_A \cdot \chi_B$ alın. Öbür bağlaçlar bu ikisiyle yazılabilir. Denklikler, $\chi_A$ ve $\chi_B$'nin alabileceği iki değerden çıkar.
:::

Demek ki niceleyicisiz bir formül, bir eşitlik kadar iyidir. Aynısı sınırlı niceleyiciler için de geçerlidir: Bütün $y < z$ değerlerini dolaşan bir fonksiyon $\forall y < z \, A(\vec{x}, y)$ formülüne karar verir ve $\mathsf{PRA}$ onun bunu yaptığını ispatlar (@exr:hilp-least-number). Tümevarımlarda böyle niceleyicileri de kullanabiliriz. Bu, adımın önermeyi bütün daha küçük sayılar için kullandığı güçlü tümevarım biçimini verir. $\mathsf{PRA}$'da bir $\Sigma_1$ formülü, niceleyicisiz bir $A$ ile $\exists \vec{y} \, A$ formülüdür, bir $\Pi_1$ formülü de bu türden bir $\forall \vec{y} \, A$ formülüdür. Bir gerçek önerme, böyle bir $\Pi_1$ cümlesi olarak yazılabilir.

## Tait tezi

Niceleyicisiz $\mathsf{PRA}$'nın yöntemleri @sec:hilp-program kısmındaki anlamda sonlucudur. Fonksiyonlar, uzunluğu önceden bilinen döngülerle hesaplanır ve tümevarım, kontrol edilebilen önermeler içindir. Karşıtı da doğru mudur? Tait, doğru olduğuna ilişkin gerekçeler verdi [@tait1981]: Bir fonksiyon ancak ve ancak ilkel özyinelemeliyse sonlucudur ve sonlucu bir ispat, $\mathsf{PRA}$'da yazılabilen bir ispattır. Buna *Tait tezi* denir.

Bu bir tezdir, teorem değildir. Nedeni, Church-Turing tezindekiyle (@def:murec-church-turing) aynıdır. Bir yanı, hiçbir zaman kesin olarak tanımlanmamış bir fikirdir, bu yüzden ispatlanacak bir şey yoktur. Tanım yalnızca örneklerle karşılaştırılabilir. Örneklerin bazıları tezin aleyhinedir. Hilbert ve öğrencileri ilkel özyinelemeli olmayan özyinelemeler de kullandı ve Zach'ın derleme makalesi bu tartışmayı aktarır [@zach2007]. Bu kitapta “sonlucu”, yalnızca güdüleme için kullanılan bir sözcüktür. Her teorem $\mathsf{PRA}$ der ve @def:hilp-pra tanımındaki teoriyi kasteder.

::: pitfall pit:hilp-pra-functions (Bir fonksiyon için bir adın olması ve onun tam olduğunu ispatlamak)
Ackermann fonksiyonu hesaplanabilirdir ve ilkel özyinelemeli değildir (@thm:prec-ackermann-not-pr). Bu yüzden $\mathsf{PRA}$'nın onun için bir sembolü yoktur. Bu, $\mathsf{PRA}$'nın ondan söz edemediği anlamına gelmez: “$z$, $x, y$'deki değerin bir hesabını kodlar” formülünde niceleyici yoktur. $\mathsf{PRA}$'nın ispatlayamadığı şey, bütün $x$ ve $y$ değerleri için böyle bir $z$'nin var olduğudur. Bölüm 5 ve Bölüm 8 bunu kesinleştirir.
:::

::: check chk:hilp-pra

1. $x \cdot y$'nin sembolü, başlangıç fonksiyonları dışında bütün parçalarınınkileri de sayarsanız, hangi tanımlayıcı eşitliklere ihtiyaç duyar?
2. $\forall y < x \; \neg (y \cdot y = \bar{2})$ bir tümevarım formülü olarak kullanılabilir mi?
3. Bir fonksiyonun $\mathsf{PRA}$'da neden birden çok sembolü vardır?
:::
