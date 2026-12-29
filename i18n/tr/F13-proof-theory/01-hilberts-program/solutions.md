---
title: Çözümler
source: content/F13-proof-theory/01-hilberts-program/solutions.md
source_hash: "6874aad7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:hilp-opening

1. $t + Su = S(t + u)$ kuralının her kullanımı sağdaki toplanandan bir $S$ sembolü alır. Sağdaki sayı teriminde bunlardan iki tane vardır, bu yüzden iki kullanımdan sonra $t + 0 = t$ kuralı toplamı bitirir.
2. Evet. İki yanda da iki $S$ sembolü vardır ve metin, böyle bir eşitliğin bir türetimi olduğunu gösterir.
3. Yeni kural için olan adım. Sol yandaki $t + u$'da $|t|_S + |u|_S$ tane $S$ sembolü, sağ yanda $|t|_S$ tane vardır. $u$'da bir $S$ sembolü varsa bu sayılar farklıdır.
:::

::: answer chk:hilp-program

1. Evet. Sınırsız niceleyicisi yoktur ve bir program ona karar verir. Tek bir durum vardır ve bu durumda olası bölenler sonlu bir kontrolden geçirilir.
2. Genel olarak hayır. Değilleme, bir $\Sigma_1$ cümlesi olan $\exists x_1 \cdots \exists x_k \, \neg \theta$'ya denktir. Bu cümle yanlışsa bunu hiçbir sonlu kontrol göstermez.
3. İspatın son cümlesinde. $T$, $\theta(\bar{n}_1, \dots, \bar{n}_k)$'yi ve onun değillemesini ispatlar ve yalnızca tutarlı bir teori bunu yapamaz.
:::

::: answer chk:hilp-pra

1. Çarpma için iki, toplama için iki eşitlik ve bunların içindeki bileşkelerin eşitlikleri: $\operatorname{succ} \circ \operatorname{proj}^3_3$ için bir ve $\operatorname{add} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1)$ adımı için bir tane. Demek ki altı tanedir.
2. Bu hâliyle niceleyicisi vardır, dolayısıyla @eq:hilp-pra-induction şemasının bir örneği değildir. Ama niceleyici sınırlıdır ve @exr:hilp-least-number gereğince bir fonksiyon formüle karar verir. $\mathsf{PRA}$, bu fonksiyonlu eşitlik için, dolayısıyla formül için de tümevarımı ispatlar.
3. Semboller tanımlara aittir ve bir fonksiyonun birçok tanımı vardır. Örneğin $x + y$ ve $y + x$ iki farklı terimden gelir.
:::

::: answer chk:hilp-arithmetization

1. Birincisi tek bir sabit sayının, içinde $x$ harfi bulunan $A(x)$ formülünün kodunun sayı terimidir. İkincisi serbest değişkeni $x$ olan bir terimdir. $x = n$ için değeri $A(\bar{n})$ cümlesinin kodudur.
2. Verilen bir $p_h(\vec{x}, y)$ sayısını denetlemenin değerinin 1 olduğunu söyler. İspatı $p_h$ fonksiyonu hesaplar, bu yüzden “bir ispat vardır” demeye gerek yoktur.
3. Üçüncü koşul teoreme ihtiyaç duyar, çünkü $\mathsf{PRA}$'nın içinde keyfî bir $p$'den söz eder. Birinci koşul, tek bir sabit $m$ sayısı için yalnızca lemmaya ihtiyaç duyar. İkincisi bunların hiçbirine ihtiyaç duymaz, yalnızca $\operatorname{mp}$ işlemine ihtiyaç duyar.
:::

::: answer chk:hilp-second

1. Yalnızca, $T$'nin $G^{\circ}$ ve $\neg G^{\circ}$'yi ispatladığı son adım. Ondan önceki her şey, öbür hipotezleri sağlayan her teori için geçerlidir.
2. Evet. Tutarlı olmasaydı $\mathsf{PA}$, @thm:hilp-second teoremine aykırı olarak $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlardı.
3. $0, \dots, k$ sayılarının hiçbirinin $0 = 1$'in bir ispatını kodlamadığını bilmek için $\mathsf{PA}$'nın tutarlı olduğunu kullanırız. Sabit $k$ sayısı için bu sonlu bir kontroldür ve $\mathsf{PRA}$ bunu yapabilir. $\mathsf{PA}$'nın ispatlamadığı, bütün sayılar için genel önermedir.
:::

::: answer chk:hilp-relative

1. Şuna dönüşür: $2 + x = 4$ olan bir $x$ çift sayısı vardır. Bu, $x = 2$ ile doğrudur.
2. Modellerle yapılan ispat sonsuz kümelerden ve bunlardaki doğruluktan söz eder ve tamlık teoremini kullanır. $\mathsf{PRA}$'nın dili yalnızca sayılardan, dolayısıyla sonlu nesnelerden söz eder.
3. $T$, $\bot$'yi ispatlıyorsa $S$ de $\bot$'yi ispatlar. Dolayısıyla $S$ tutarlıysa $T$ tutarlıdır.
:::

::: answer chk:hilp-speedup

1. Evet. O zaman $H(n, s)$'yi hiçbir $s$ sağlamaz, bu yüzden @eq:hilp-speedup-formula ifadesinin sağ yanı aşikâr bir nedenle doğrudur, $L(\bar{n})$ de öyle.
2. Teorem, $x$, $s$ ve $q$'nun değişken olduğu @eq:hilp-speedup-con için kullanılır. Bütün sayıların sabit olduğu son iki adımda lemma yeter.
3. Teorem yalnızca, $A$'nın $\mathsf{PA}$'daki her ispatının kodunun büyük olduğunu söyler. İspatının son adımı böyle bir ispat verir.
:::

::: answer chk:hilp-questions

1. O zaman $T$, $\mathrm{Con}_T$'yi ispatlar ve @thm:hilp-second gereğince $T$ tutarlı değildir. Demek ki tutarlı bir $T$ bu ilkeyi ispatlamaz.
2. Dördüncü satırda. $\mathrm{Con}_{\mathsf{PA}}$, $\mathsf{PA}$'nın ispatlamadığı doğru bir önermedir. Tablodaki cümleler ise ispatlardan değil sayılardan, ağaçlardan ve renklerden söz eden yeni örneklerdir.
:::

::: answer chk:hilp-computing

1. `Check` türetimi satır satır denetler. Türetimin nasıl bulunduğu önemli değildir.
2. Bütün terimlerinin en çok yedi sembolü olan hiçbir türetimin $0 = S0$'a ulaşmadığını ispatlar. Daha uzun terimli türetimler hakkında hiçbir şey söylemez.
3. Özyinelemeler 0'a birer adımla iner. $x \cdot y$ çarpımı $x$'i tam $y$ kez ekler ve bu toplamların her birinde $x$ adım vardır. Dolayısıyla $6 \cdot 7$'de $42$ toplama adımı vardır. $2^5$ kuvveti $1 \cdot 2$, $2 \cdot 2$, $4 \cdot 2$, $8 \cdot 2$ ve $16 \cdot 2$'yi hesaplar ve bu $2 \cdot (1 + 2 + 4 + 8 + 16) = 62$ toplama adımı alır.
:::

## Alıştırmalar

::: solution exr:hilp-one-plus-two

| Satır | Eşitlik | Gerekçe |
| --- | --- | --- |
| 1 | $S0 + SS0 = S(S0 + S0)$ | $S$ ile toplam |
| 2 | $S0 + S0 = S(S0 + 0)$ | $S$ ile toplam |
| 3 | $S0 + 0 = S0$ | $0$ ile toplam |
| 4 | $S(S0 + 0) = SS0$ | 3'ün iki yanına $S$ |
| 5 | $S0 + S0 = SS0$ | 2 ve 4'ün zinciri |
| 6 | $S(S0 + S0) = SSS0$ | 5'in iki yanına $S$ |
| 7 | $S0 + SS0 = SSS0$ | 1 ve 6'nın zinciri |
:::

::: solution exr:hilp-six-signs
$n + 1 \ge 2$ sembollü bir terim ya $n$ sembollü bir $t$ terimiyle $S(t)$'dir ya da $i + j = n$ olmak üzere $t$'de $i$, $u$'da $j$ sembol bulunan bir $(t + u)$'dur. Bir terim yalnızca bir biçimde okunabilir, dolayısıyla hiçbir şey iki kez sayılmaz. $n = 5$ için bu şunu verir:
$$ c_6 = c_5 + c_1 c_4 + c_2 c_3 + c_3 c_2 + c_4 c_1 = 9 + 4 + 2 + 2 + 4 = 21 . $$
:::

::: solution exr:hilp-which-pi-one

1. Evet. İki niceleyiciden sonraki parçada niceleyici yoktur.
2. Hayır, $\exists$ ile başlar. Ama $x \cdot x = \bar{2}$, $x \ge 2$ için yanlıştır. Bu yüzden cümle, yalnızca sınırlı bir niceleyicisi olan $\exists x < \bar{2} \; x \cdot x = \bar{2}$'ye denktir. Bu, önünde hiç niceleyici olmayan bir $\Pi_1$ cümlesidir ve yanlıştır.
3. Evet. $y$'nin niceleyicisi $S(x)$ terimiyle sınırlıdır.
4. Hayır, $y$'nin niceleyicisinin sınırı yoktur. Bertrand ve Chebyshev'in teoremi her $x \ge 1$ için $x < y \le 2x$ olan bir $y$ asalı verir. Dolayısıyla cümle, $y < S(S(S(x + x)))$ sınırlı olana denktir. İkisi de doğrudur.
5. Hayır, yazıldığı biçimde değildir. Ama “hiçbir $x$ ve $y$ yoktur ki” demek “bütün $x$ ve $y$ için değildir” demektir, dolayısıyla $\forall x \, \forall y \, \neg ( \bar{0} < y \wedge x \cdot x = \bar{2} \cdot (y \cdot y) )$ ona denktir. Bu, $\sqrt{2}$'nin bir kesir olmadığını söyler.
:::

::: solution exr:hilp-multiplication

1. $g = \operatorname{add} \circ (\operatorname{proj}^3_3, \operatorname{proj}^3_1)$ olsun. Eşitlikler, $\operatorname{add}$'in eşitlikleriyle birlikte $\operatorname{zero}(x) = 0$, $\operatorname{proj}^3_3(x, y, z) = z$, $\operatorname{proj}^3_1(x, y, z) = x$, $g(x, y, z) = \operatorname{add}(\operatorname{proj}^3_3(x, y, z), \operatorname{proj}^3_1(x, y, z))$, $x \cdot 0 = \operatorname{zero}(x)$ ve $x \cdot S(y) = g(x, y, x \cdot y)$'dir. Dolayısıyla $x \cdot 0 = 0$ ve $x \cdot S(y) = g(x, y, x \cdot y) = x \cdot y + x$.
2. $0 \cdot x = 0$ eşitliği için $x$ üzerinde tümevarım. $0 \cdot 0 = 0$ durumu madde 1'in bir örneğidir. $0 \cdot x = 0$ ise $0 \cdot S(x) = 0 \cdot x + 0 = 0 \cdot x = 0$.
:::

::: solution exr:hilp-new-rule

1. $0 + 0 = 0$ eşitliği, $0$ ile toplam kuralının bir örneğidir. İki yana $S$ koyunca $S(0 + 0) = S0$ elde ederiz. $S$ ile toplam kuralı $0 + S0 = S(0 + 0)$'ı, bir zincir de $0 + S0 = S0$'ı verir. Yeni kural, $t = 0$, $u = S0$ ve $v = S0$ ile $0 = S0$'ı verir.
2. $t + u = u + t$'nin iki yanında da $|t|_S + |u|_S$ tane $S$ sembolü vardır. Dolayısıyla yeni kural @prop:hilp-toy-consistent önermesindeki özelliği korur ve ispat yine geçerlidir. Yeni eşitlik yoktur: İki yanındaki $S$ sembollerinin sayısı aynı olan bir eşitliğin eski hesapta bir türetimi vardır.
:::

::: solution exr:hilp-associative
$x$ ve $y$ sabitken $(x + y) + z = x + (y + z)$ eşitliği için $z$ üzerinde tümevarım kullanın. $z = 0$ için @eq:hilp-pra-sum gereğince iki yan da $x + y$'dir. Eşitliği $z$ için varsayalım. O zaman
$$ (x + y) + S(z) = S((x + y) + z) = S(x + (y + z)) = x + S(y + z) = x + (y + S(z)) . $$
İkincisi dışında bütün adımlar @eq:hilp-pra-sum eşitliklerini kullanır.
:::

::: solution exr:hilp-trichotomy
@ex:hilp-commutative içindeki toplama yasalarını kullanırız.

1. $y$ üzerinde tümevarım. $y = 0$ için: $S(x) \mathbin{\dot -} S(0) = \operatorname{pred}(S(x)) = x = x \mathbin{\dot -} 0$. Adım, iki yana $\operatorname{pred}$ uygular. İkinci eşitlik için $u$ sabitken $x$ üzerinde tümevarım kullanın. $x = 0$ için $(0 + u) \mathbin{\dot -} 0 = u$ der. Adım için $(S(x) + u) \mathbin{\dot -} S(x) = S(x + u) \mathbin{\dot -} S(x) = (x + u) \mathbin{\dot -} x = u$.
2. $y$ üzerinde tümevarım. $y = 0$ için $0 + x = x$ elde ederiz. Adım: $x \mathbin{\dot -} y = 0$ ise $x \mathbin{\dot -} S(y) = \operatorname{pred}(0) = 0$. Değilse $y + (x \mathbin{\dot -} y) = x$ ve $w = \operatorname{pred}(x \mathbin{\dot -} y) = x \mathbin{\dot -} S(y)$ ile $x \mathbin{\dot -} y = S(w)$. Dolayısıyla $S(y) + w = S(y + w) = y + S(w) = x$.
3. $x$ sabitken $y$ üzerinde tümevarım. $y = 0$ için öncül $x = 0$'dır ve $0 = 0 + (0 \mathbin{\dot -} 0)$. Adım: $x \mathbin{\dot -} S(y) = 0$ olduğunu varsayalım. $x \mathbin{\dot -} y = 0$ ise hipotez gereğince $v = y \mathbin{\dot -} x$ ile $y = x + v$ olur. Dolayısıyla $S(y) = x + S(v)$ ve madde 1 gereğince $S(y) \mathbin{\dot -} x = S(v)$, bu da iddiayı verir. $x \mathbin{\dot -} y \ne 0$ ise bundan önceki sayı $x \mathbin{\dot -} S(y)$, $0$'dır, dolayısıyla $x \mathbin{\dot -} y = S(0)$. Madde 2 gereğince $x = y + S(0) = S(y)$. O zaman $u = 0$ ile madde 1 gereğince $S(y) \mathbin{\dot -} x = 0$ ve $S(y) = x + 0$.
4. İki fark da 0 ise madde 3 gereğince $y = x + 0 = x$. $x = y$ ise madde 1'i $u = 0$ ile kullanın.
5. Ne $x < y$ ne $y < x$ sağlanıyorsa iki fark da 0'dır ve $x = y$. $x = y$ ise iki fark da 0'dır, dolayısıyla $x < y$ ve $y < x$ yanlıştır. Geriye $x < y$ ve $y < x$'in birlikte sağlanmasını dışlamak kalır. $u$ üzerinde tümevarımla $y \mathbin{\dot -} (y + u) = 0$: Adım, $\operatorname{pred}$'i 0'a uygular. $y < x$ ise madde 2 gereğince $x = y + (x \mathbin{\dot -} y)$, dolayısıyla $y \mathbin{\dot -} x = 0$ ve $x < y$ yanlıştır. Son olarak $x \mathbin{\dot -} y = 0$, $y < x$'in yanlış olduğunu söyler ve bu, $x < y$ ya da $x = y$ demektir.
:::

::: solution exr:hilp-cases
$\operatorname{cond}$'u son argüman üzerinde özyinelemeyle tanımlayın: $\operatorname{cond}(u, v, 0) = v$ ve $\operatorname{cond}(u, v, S(z)) = u$. Şu fonksiyonu alın:
$$ h(\vec{x}) = \operatorname{cond} \bigl( f(\vec{x}), g(\vec{x}), \chi_A(\vec{x}) \bigr) $$
Burada $\chi_A$, @lem:hilp-indicator içindekidir. $A(\vec{x})$ sağlanıyorsa $\chi_A(\vec{x}) = S(0)$ ve $h(\vec{x}) = f(\vec{x})$. $\neg A(\vec{x})$ sağlanıyorsa $\chi_A(\vec{x})$, $S(0)$ değildir, dolayısıyla 0'dır ve $h(\vec{x}) = g(\vec{x})$.
:::

::: solution exr:hilp-twin-primes

1. $\forall x \, \exists y \, ( x < y \wedge \mathrm{Prime}(y) \wedge \mathrm{Prime}(S(S(y))) )$. $\exists y$ niceleyicisinin sınırı yoktur ve $\forall x$'in arkasında durur. Bu, sanıya denk hiçbir $\Pi_1$ cümlesi olmadığını göstermez. Yalnızca bu biçimin öyle bir cümle olmadığını söyler. Sanıya denk olduğu ispatlanabilen hiçbir $\Pi_1$ cümlesi bilinmemektedir.
2. $\forall x \, \exists y < S((x + \overline{10}) \cdot (x + \overline{10})) \, ( x < y \wedge \mathrm{Prime}(y) \wedge \mathrm{Prime}(S(S(y))) )$. Bu, sanıyı gerektirir ve daha fazlasını söyler.
3. Sanı bu biçimiyle bir $\Pi_1$ cümlesi değildir. Kümeler teorisi onu ispatlıyorsa, her $n$ sayısı için $n$'nin üstünde bir ikiz asal çiftinin var olduğunu ispatlar. Bu bir $\Sigma_1$ cümlesidir. Tutarlı bir teori yanlış bir $\Sigma_1$ cümlesi ispatlayabilir. Dolayısıyla kümeler teorisinin tutarlılığı, çiftlerin bir yerde sona ermesini dışlamaz.
:::

::: solution exr:hilp-from-lob
$\mathrm{Con}_T$, $\neg \Box_T \bot$, yani $\Box_T \bot \rightarrow \bot$'dir. Bu, $A = \bot$ cümlesi için Löb teoreminin öncülüdür. $T \vdash \mathrm{Con}_T$ ise $T \vdash \bot$ olur ve $T$ tutarlı değildir.
:::

::: solution exr:hilp-compose

1. $\iota$'nın formüllerini $\kappa$ ile çevirin. Tanım kümesi $\varepsilon(x) \wedge \delta^{\kappa}(x)$'tir, $R$ bağıntı sembolü $(R^{\iota})^{\kappa}$ formülünü, $f$ fonksiyon sembolü $(f^{\iota})^{\kappa}$'yı alır.
2. $T$, $S$'nin her $A$ aksiyomu için $A^{\iota}$'yı ispatlar. @thm:hilp-relative ispatı, $T$'deki bir ispatı $U$'daki bir ispata çevirir: Bir $B$ cümlesi için $T \vdash B$ ise $U \vdash B^{\kappa}$. Dolayısıyla $U \vdash (A^{\iota})^{\kappa}$. Bu formül, $A$'nın madde 1'deki çevirisine denktir. Tek fark niceleyicilerdedir. $\forall x \, (\delta(x) \rightarrow \dots)$, $\forall x \, (\varepsilon(x) \rightarrow (\delta^{\kappa}(x) \rightarrow \dots))$'a dönüşür ve iki öncül “ve” ile birleştirilebilir. $\exists$ durumu benzerdir. $U$, @def:hilp-theory-interpretation tanımının ilk iki koşulunu da aynı yolla ispatlar.
3. $\mathsf{PRA}$, $\mathrm{Con}_U \rightarrow \mathrm{Con}_T$ ve $\mathrm{Con}_T \rightarrow \mathrm{Con}_S$'yi, dolayısıyla $\mathrm{Con}_U \rightarrow \mathrm{Con}_S$'yi ispatlar.
:::

::: solution exr:hilp-finite-extension

1. $\neg A$ eklenmiş $T$'nin $\bot$'yi ispatladığını varsayalım. Klasik mantıkta $\neg$ kuralı gereğince $T$, $A$'yı ispatlar. Bu dışlanmıştır.
2. $T$, $A$'yı ispatlamaz, dolayısıyla madde 1 gereğince $\neg A$ eklenmiş $T$ tutarlıdır. $T$, $\neg A$'yı ispatlamaz, dolayısıyla $\neg \neg A$ eklenmiş $T$ tutarlıdır ve $\neg \neg A$, $A$'ya denktir.
3. $T = \mathsf{PA}$ ve $A = \mathrm{Con}_{\mathsf{PA}}$ alın. @thm:hilp-second ve madde 1 gereğince $\neg \mathrm{Con}_{\mathsf{PA}}$ eklenmiş $\mathsf{PA}$ tutarlıdır. Bu teori “$\bot$'nin $\mathsf{PA}$'da bir ispatı vardır” diyen $\Sigma_1$ cümlesini ispatlar ve bu cümle yanlıştır. Önerme $\Pi_1$ cümlelerinden söz eder. Yanlış bir $\Pi_1$ cümlesinin bir $\bar{n}$ karşı örneği vardır ve $\mathsf{Q}$ onu kontrol edebilir. Yanlış bir $\Sigma_1$ cümlesinin ise sağlanmayan sonsuz sayıda durumu vardır ve $\mathsf{Q}$ içindeki hiçbir sonlu kontrol bunları kapsamaz.
:::

::: solution exr:hilp-bare-interpretation

1. $\mathsf{PA}$'nın $n$ numaralı aksiyomunu $2n$ yerine, $\alpha_n$'yi $2n + 1$ yerine koyun. $\mathsf{PA}^{+}$'da bir ispatın denetlenmesi ilkel özyinelemelidir, dolayısıyla $\alpha_n$, $n$'nin ilkel özyinelemeli bir fonksiyonudur. Standart model $\mathsf{PA}$ ve $\mathrm{Con}_{\mathsf{PA}}$'yı sağlar, dolayısıyla $\mathsf{PA}^{+}$ tutarlıdır. Demek ki her $\alpha_n$ gerçekte $0 = 0$'dır ve $\mathsf{PA}$ onu ispatlar.
2. $\mathsf{PRA}$ içinde çalışın ve $q$'nun $0 = 1$'in $\mathsf{PA}^{+}$'da bir ispatı olduğunu varsayın. O zaman tanım gereğince $\alpha_q$, $0 = 1$'dir ve $S$'nin bir aksiyomudur. Dolayısıyla $S$, $0 = 1$'i ispatlar ve $\mathrm{Con}_S$ yanlıştır.
3. $\mathsf{PRA}$'nın $\mathrm{Con}_{\mathsf{PA}} \rightarrow \mathrm{Con}_S$'yi ispatladığını varsayalım. Madde 2 ile $\mathsf{PRA}$, $\mathrm{Con}_{\mathsf{PA}} \rightarrow \mathrm{Con}_{\mathsf{PA}^{+}}$'yı ispatlar. $\mathsf{PA}^{+}$ teorisi $\mathsf{PRA}$'yı içerir ve aksiyomları arasında $\mathrm{Con}_{\mathsf{PA}}$ vardır, dolayısıyla $\mathrm{Con}_{\mathsf{PA}^{+}}$'yı ispatlar. @thm:hilp-second gereğince tutarlı değildir. Bu yanlıştır. @thm:hilp-relative teoreminin ikinci koşulu sağlanmaz: Her $n$ için $\alpha_n$'nin $\mathsf{PA}$'da bir ispatı vardır, ama hiçbir ilkel özyinelemeli fonksiyon bu ispatları $\mathsf{PRA}$'nın bunu bileceği biçimde yazmaz.
:::

::: solution exr:hilp-strange-axioms

1. $\mathrm{Ax}^{*}(y)$ doğruysa $y = \alpha(n)$ bir aksiyomun kodudur. Tersine, $y = \alpha(n)$ olsun. $\mathsf{PA}$ tutarlıdır, dolayısıyla $0 = 1$'in hiçbir türetimi yalnızca $\alpha(0), \dots, \alpha(n)$'yi kullanmaz ve $\mathrm{Ax}^{*}(y)$ doğrudur.
2. $\mathsf{PA}$ içinde çalışın. $p$'nin $0 = 1$'in bir türetimi olduğunu ve bütün açık varsayımlarının $\mathrm{Ax}^{*}$'ı sağladığını varsayın. Kullanabileceğimiz olgu gereğince $p$'nin en az bir açık varsayımı vardır. Her $y$ açık varsayımı için $\mathrm{Ax}^{*}(y)$'deki gibi bir $n$ sayısı vardır. Türetimin sonlu sayıda açık varsayımı vardır, dolayısıyla her biri için bir $n$ seçebilir ve bunların en büyüğünü alabiliriz. Ona $m$ diyelim. $\mathsf{PA}$ bunu, varsayımların sayısı üzerinde tümevarımla yapabilir. $p$'nin bütün açık varsayımları $\alpha(0), \dots, \alpha(m)$ arasındadır. Demek ki $p$, $0 = 1$'in bu aksiyomlardan bir türetimidir. Ama $m$ varsayımlardan biri için seçilmiştir ve $\mathrm{Ax}^{*}$ böyle bir türetimin bulunmadığını söyler. Bu bir çelişkidir.
3. Teorem, bir ispatın denetlenebildiği, aksiyomların ilkel özyinelemeli bir listesinden kurulan $\mathrm{Con}_T$'den söz eder. $\mathrm{Ax}^{*}(y)$ formülü ise sonsuz sayıda türetim arasında bir şeyin *bulunmadığını* söyler. “$y$, $\alpha$ listesindedir” ile aynı sayılar için doğrudur ve $\mathsf{PA}$ bu denkliği ispatlamaz: İspatlasaydı $\mathsf{PA}$, $\mathrm{Con}^{*}$'dan $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlardı. Demek ki $\mathrm{Con}^{*}$ doğru ve ispatlanabilirdir ve $\mathrm{Con}_{\mathsf{PA}}$'dan daha azını söyler.
:::

::: solution exr:hilp-least-number

1. $c(0) = 0$ olsun. $b(z) = 1$ ve $A(z)$ ise $c(S(z)) = z$, aksi hâlde $c(S(z)) = c(z)$ olsun. @exr:hilp-cases gereğince $b$ ve $c$'nin $\mathsf{PRA}$'da sembolleri vardır. (İki değerin ikilisini tek bir özyinelemeyle tanımlayın ya da $c$'nin özyinelemesinde $b$'nin sembolünü kullanın.)
2. Formüle $E(z)$ deyin. Niceleyicisi yoktur. $b(0) = 1$ olduğundan $E(0)$ sağlanır. $E(z)$'yi varsayalım. $b(z) = 1$ ve $\neg A(z)$ ise $b(S(z)) = 1$. $b(z) = 1$ ve $A(z)$ ise $c(S(z)) = z$ olur ve $z < S(z)$, $A(z)$ ve $b(z) = 1$ sağlanır. $b(z) \ne 1$ ise $c(S(z)) = c(z)$ olur ve $E(z)$, $c(z) < z < S(z)$'yi ve öbür iki parçayı verir.
3. $v$ sabitken $z$ üzerinde tümevarım. Hiçbir $v$, 0'dan küçük değildir. İddiayı $z$ için varsayalım ve $b(S(z)) = 1$ ile $v < S(z)$ olsun. O zaman $b(z) = 1$ ve $\neg A(z)$. Ya $v < z$'dir ve hipotez $\neg A(v)$'yi verir ya da $v = z$'dir. Denklik için $\forall v < z \, \neg A(v)$'yi varsayalım. $b(z) \ne 1$ ise madde 2, $c(z) < z$ ve $A(c(z))$ verir ve bu bir çelişkidir. Dolayısıyla $b(z) = 1$. $A$'nın yerine $\neg A$ ile başlanırsa $b$ fonksiyonu $\forall v < z \, A(v)$'ye karar verir.
4. $A(z)$'yi varsayalım. O zaman $b(S(z)) = 0$. $y = c(S(z))$ olsun. Madde 2 gereğince $A(y)$ ve $b(y) = 1$ sağlanır ve madde 3 gereğince hiçbir $v < y$, $A(v)$'yi sağlamaz.
:::

::: solution exr:hilp-pi-one-reflection

1. @lem:hilp-operations lemmasının 2. maddesindeki $k = \operatorname{inst}_{\theta^{\circ}}$ fonksiyonunu alın.
2. $(\neg \theta)^{\circ}$, $\neg \theta^{\circ}$ olduğundan bu, $C(x) = \neg \theta(x)$ formülü için @eq:hilp-sigma-complete ifadesidir.
3. $\mathsf{PRA}$ içinde çalışın ve $\neg \theta(x)$'i varsayın. Madde 2 gereğince $T$'de $\neg \theta^{\circ}(\dot{x})$'in, yani $\theta^{\circ}(\dot{x}) \rightarrow \bot$'nin bir ispatı vardır. $\theta^{\circ}(\dot{x})$'in $k(x)$ ispatıyla $\operatorname{mp}$ işlemi, $T$'de $\bot$'nin bir ispatını verir. Dolayısıyla $\mathrm{Con}_T$ yanlıştır. Demek ki $\mathsf{PRA} \vdash \mathrm{Con}_T \rightarrow \theta(x)$. $\mathsf{PRA}$, $\mathrm{Con}_T$'yi ispatlasaydı $\theta(x)$'i hiçbir ideal yöntem olmadan ispatlardı.
4. @exr:hilp-finite-extension gereğince $T$ tutarlıdır, dolayısıyla $\mathrm{Con}_T$ doğrudur. $T$, $\Box_{\mathsf{PA}} \bot$ $\Sigma_1$ cümlesini ispatlar ve bu cümle yanlıştır. $\mathsf{PRA}$'nın aksiyomları ve $\mathrm{Con}_T$ doğal sayılarda doğrudur, dolayısıyla yanlış bir cümle ispatlamazlar.
:::

::: solution exr:hilp-seven-signs
Program, `examples/F13/checker` içindeki `Search` fonksiyonudur ve @sec:hilp-computing onu anlatır. Sonuçları tablodadır. Son iki sütun her durumda birbirine eşittir.

| En çok $n$ sembol | Terim | Eşitlik | $S$ sembollerinin sayısı aynı | Bulunan |
| --- | --- | --- | --- | --- |
| 5 | 17 | 289 | 83 | 83 |
| 6 | 38 | 1444 | 384 | 384 |
| 7 | 89 | 7921 | 2025 | 2025 |
:::

::: solution exr:hilp-lean-invariant

```lean
import Mathlib

/-- Closed terms from `0`, `S` and `+`. -/
inductive Tm
  | zero : Tm
  | succ : Tm → Tm
  | add : Tm → Tm → Tm

namespace Tm

/-- The number of signs `S` in a term. -/
def countS : Tm → ℕ
  | zero => 0
  | succ t => countS t + 1
  | add t u => countS t + countS u

/-- `Der t u`: the equation `t = u` has a derivation. -/
inductive Der : Tm → Tm → Prop
  | refl (t) : Der t t
  | sym {t u} : Der t u → Der u t
  | trans {t u v} : Der t u → Der u v → Der t v
  | succ {t u} : Der t u → Der (succ t) (succ u)
  | left {t u} (v) : Der t u → Der (add t v) (add u v)
  | right {t u} (v) : Der t u → Der (add v t) (add v u)
  | addZero (t) : Der (add t zero) t
  | addSucc (t u) : Der (add t (succ u)) (succ (add t u))

/-- Each rule keeps the number of signs `S`. -/
theorem Der.countS_eq {t u : Tm} (h : Der t u) : t.countS = u.countS := by
  induction h <;> (try simp only [countS]) <;> omega

/-- The calculus of sums is consistent. -/
theorem not_der_zero_one : ¬ Der zero (succ zero) := by
  intro h
  have h' := h.countS_eq
  simp [countS] at h'

end Tm
```

`induction h` taktiği her kural için bir hedef verir. `countS` tanımı her hedefi toplamlar arasında bir eşitliğe çevirir ve `omega` onu ispatlar.
:::
