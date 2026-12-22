---
title: Formüller, serbest ve bağlı değişkenler
source: content/F2-logic/05-first-order-languages/03-fol-formulas.md
source_hash: "c33b3d25"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Terimler nesneleri adlandırır. Formüller ise onlar hakkında önermelerde bulunur. En basit formüller, iki terimin eşit olduğunu ya da terimler arasında bir bağıntının var olduğunu söyler. Bölüm 1'deki bağlaçlar ve iki niceleyici geri kalan formülleri kurar. Bu kısım formülleri tanımlar, her formülün yalnızca tek bir biçimde okunabileceğini ispatlar ve bir formülün değişkenlerini serbest olanlar ve bağlı olanlar diye ayırır.

## Formüller

::: definition def:fol-formula (Birinci mertebeden formül)
$\mathcal{L}$ bir dil olsun. $\mathcal{L}$'nin bir *atomik formülü*, şu biçimlerden birindeki bir dizgidir:

1. $\bot$;
2. $\mathcal{L}$'nin $t_1$ ve $t_2$ terimleri için $= t_1 t_2$;
3. $\mathcal{L}$'nin $n$-li bir $R$ bağıntı sembolü ve $\mathcal{L}$'nin $t_1, \dots, t_n$ terimleri için $R t_1 \cdots t_n$.

Her $\sigma_k$ dizgisi atomik ya da $i, j < k$ olmak üzere $\neg \sigma_i$, ikili bir $\circ$ bağlacı için $(\sigma_i \circ \sigma_j)$, $\forall x \, \sigma_i$ ya da $\exists x \, \sigma_i$ olan sonlu bir $\sigma_1, \dots, \sigma_m$ dizgi dizisine *formül kuruluş dizisi* denir. Bir formül kuruluş dizisinin son dizgisine $\mathcal{L}$'nin bir **birinci mertebeden formül**ü (first-order formula), kısaca bir formülü denir.
:::

::: lean def:fol-formula
:::

Demek ki formüller, @def:plf-formula tanımındaki önerme formülleri gibi kurulur, iki farkla. Atomik formüller artık önerme değişkenleri yerine, önünde bir bağıntı sembolü ya da $=$ bulunan terim dizgileridir. Ayrıca iki yeni kural vardır: $\varphi$ bir formül ve $x$ bir değişken ise $\forall x \, \varphi$ ve $\exists x \, \varphi$ birer formüldür. $\forall x$ niceleyicisi “her $x$ için” diye, $\exists x$ niceleyicisi “öyle bir $x$ vardır ki” diye okunur. Bu, F1'deki gibidir (@def:universal-quantifier, @def:existential-quantifier). Dikkat edin: $x$, $\varphi$ içinde hiç bulunmasa da her $\varphi$ için $\forall x \, \varphi$ bir formüldür.

Terimlerde olduğu gibi atomik formülleri alışılmış gösterimle yazarız: $= t_1 t_2$ için $t_1 = t_2$, $R t_1 \cdots t_n$ için $R(t_1, \dots, t_n)$, harf olmayan ikili bir bağıntı sembolü için $t_1 < t_2$. Bölüm 1'deki gibi en dıştaki parantezleri yazmayız. Alışılmış gösterimdeki bir atomik formülü, $\neg$ ya da bir niceleyiciden sonra parantez içine alırız ve $\neg (x = y)$ ile $\forall x \, (x < y)$ yazarız. Böylece okuyucu atomik formülün nerede bittiğini görür.

::: example ex:fol-formulas (Aritmetiğin formülleri)
$\mathcal{L}_{\mathrm{ar}}$ içinde resmî $\forall x \, \exists y \, {<} x y$ dizgisi bir formüldür. Kuruluş dizisi ${<} x y$, $\exists y \, {<} x y$, $\forall x \, \exists y \, {<} x y$ şeklindedir. Alışılmış gösterimle bu $\forall x \, \exists y \, (x < y)$ olur. Şu formül
$$
\forall x \, \forall y \, (x \cdot y = 0 \to (x = 0 \vee y = 0))
$$
bir çarpımın ancak çarpanlarından en az biri $0$ olduğunda $0$ olabileceğini söyler. $x + y$, $\forall x$, $\exists 0 \, (0 = 0)$ ve $S(x < y)$ dizgileri formül değildir. Birincisi bir terimdir, ikincisinin gövdesi yoktur, üçüncüsü bir sabit sembolünü niceler, dördüncüsü ise bir fonksiyon sembolünü bir formüle uygular.
:::

## Formüllerin tek türlü okunabilirliği

Sonraki kısımlardaki özyinelemeli tanımların anlamlı olması için bir formül yalnızca tek bir biçimde okunabilmelidir. İspat, atomik formüller için terimlerin tek türlü okunabilirliğini, geri kalanı için doğrudan bir tümevarımı kullanır.

::: proposition prop:fol-formula-readability (Formüllerin tek türlü okunabilirliği)
1. Bir formül başka bir formülün başlangıç dilimiyse iki formül eşittir.
2. Her formül şu biçimlerden tek birindedir: atomik, $\neg \psi$, $(\psi \circ \chi)$, $\forall x \, \psi$ ya da $\exists x \, \psi$. $\psi$ ve $\chi$ formülleri, $\circ$ bağlacı ve $x$ değişkeni formül tarafından belirlenir. Bir atomik formülün terimleri ve sembolü de öyledir.
:::

::: proof
1. $\varphi$, $\psi$'nin bir başlangıç dilimi olsun. Kısa dizgi olan $\varphi$'nin uzunluğu üzerinde güçlü tümevarım kullanırız. İki dizgi aynı sembolle başlar ve tanıma göre ilk sembol biçimi belirler.

   - İlk sembol $\bot$ ise $\varphi = \psi = \bot$.
   - İlk sembol bir $R$ bağıntı sembolü ise $\varphi = R t_1 \cdots t_n$ ve $\psi = R u_1 \cdots u_n$ olur ve $t_1$ ile $u_1$'den biri ötekinin başlangıç dilimidir. Bu yüzden @cor:fol-term-no-prefix gereğince $t_1 = u_1$ olur; aynı biçimde $t_2 = u_2$, böyle $t_n = u_n$'ye kadar. Böylece $\varphi = \psi$. $=$ sembolü $n = 2$ durumudur.
   - İlk sembol $\neg$ ise $\varphi = \neg \varphi'$ ve $\psi = \neg \psi'$ olur, $\varphi'$ da $\psi'$'nin başlangıç dilimidir ve $\varphi$'den kısadır. Tümevarım hipotezine göre $\varphi' = \psi'$.
   - İlk sembol bir niceleyici ise iki dizgide de ikinci sembol aynı $x$ değişkenidir ve iddia $\neg$ için olduğu gibi gösterilir.
   - İlk sembol $($ ise $\varphi = (\varphi_1 \circ \varphi_2)$ ve $\psi = (\psi_1 \circ' \psi_2)$ olur. $\varphi_1$ ile $\psi_1$'den biri ötekinin başlangıç dilimidir ve kısa olan, $\varphi$'den kısadır. Kısa olana uygulanan tümevarım hipotezine göre $\varphi_1 = \psi_1$. Böylece $\circ = \circ'$ olur ve $\varphi_2 )$, $\psi_2 )$'nin bir başlangıç dilimidir. O zaman $\varphi_2$ ile $\psi_2$'den biri ötekinin başlangıç dilimidir ve daha önce olduğu gibi $\varphi_2 = \psi_2$.

2. İlk sembol biçimi belirler. Parçalar, madde 1'deki adımlarla belirlenir. $(\varphi_1 \circ \varphi_2) = (\psi_1 \circ' \psi_2)$ ise $\varphi_1$ ile $\psi_1$'den biri ötekinin başlangıç dilimidir, dolayısıyla madde 1 gereğince eşittirler ve gerisi bundan çıkar.
:::

Böylece her formülün tek bir oluşum ağacı vardır ve formüller üzerinde özyinelemeli tanımlar, @thm:plf-recursion-formulas teoreminin ispatıyla çalışır. Bir formülün alt formülleri @def:plf-subformula tanımındaki gibi tanımlanır; yeni madde $\operatorname{Sub}(\forall x \, \psi) = \{\forall x \, \psi\} \cup \operatorname{Sub}(\psi)$ olur ve $\exists$ için de aynısı geçerlidir. *Niceleyici derinliği* $\operatorname{qd}(\varphi)$, atomik bir formül için $0$'dır. $\forall x \, \psi$ ve $\exists x \, \psi$ için $\operatorname{qd}(\psi) + 1$'dir. Bağlaçlar onu değiştirmez: $\operatorname{qd}(\neg \psi) = \operatorname{qd}(\psi)$ ve $\operatorname{qd}((\psi \circ \chi)) = \max(\operatorname{qd}(\psi), \operatorname{qd}(\chi))$. Formüller üzerinde tümevarım, bütün formüller hakkındaki bir iddiayı atomik durumdan ve her bağlaç ile her niceleyici için birer adımdan ispatlar.

## Serbest ve bağlı bulunuşlar

$\forall x \, (x < y)$ formülünde $x$ ve $y$ değişkenleri farklı roller oynar. Formül $y$ hakkında bir şey söyler: her eleman $y$'nin altındadır. Belirli bir $x$ hakkında hiçbir şey söylemez ve $\forall z \, (z < y)$ de aynı şeyi söyler. F1 burada $x$'e [[bound-variable|bağlı değişken]] demişti. Bir formülde bir değişken birçok kez bulunabilir ve aynı değişken bir yerde bağlı, başka bir yerde bağlı olmayabilir. Bu yüzden değişkenleri değil, bulunuşları sınıflandırırız.

::: definition def:fol-free-occurrence (Serbest ve bağlı bulunuşlar)
Bir $\varphi$ formülündeki bir $\forall x$ ya da $\exists x$ niceleyicisinin bulunuşu, $\varphi$'nin bir $\forall x \, \psi$ ya da $\exists x \, \psi$ alt formülünü başlatır ve $\psi$ bu bulunuşun *kapsamı*dır. $\varphi$ içindeki bir $x$ değişkeninin bulunuşu, $\varphi$'nin aynı $x$ değişkenli bir $\forall x \, \psi$ ya da $\exists x \, \psi$ alt formülünün içindeyse *bağlı*dır. Aksi hâlde bir **serbest bulunuş**tur (free occurrence). $\operatorname{FV}(\varphi)$ kümesi, $\varphi$ içinde serbest bir bulunuşu olan değişkenlerin kümesidir.
:::

Bu tanıma göre $\forall$'nin hemen ardından gelen $x$ de bağlıdır. Bir $t$ teriminin içindeki $x$'in bir bulunuşu, $t$'yi içeren atomik formüllerde serbesttir, çünkü atomik formülde niceleyici yoktur. $\operatorname{FV}$ kümesinin, ispatların ve programların kullandığı bir özyinelemesi vardır.

::: lemma lem:fol-free-variables (Serbest değişkenler özyinelemeyle)
Atomik formüller için $\operatorname{FV}(\bot) = \varnothing$, $\operatorname{FV}(t_1 = t_2) = \operatorname{var}(t_1) \cup \operatorname{var}(t_2)$ ve $\operatorname{FV}(R(t_1, \dots, t_n)) = \operatorname{var}(t_1) \cup \dots \cup \operatorname{var}(t_n)$. Diğer biçimler için,
$$
\operatorname{FV}(\neg \psi) = \operatorname{FV}(\psi), \quad \operatorname{FV}((\psi \circ \chi)) = \operatorname{FV}(\psi) \cup \operatorname{FV}(\chi), \quad \operatorname{FV}(\forall x \, \psi) = \operatorname{FV}(\exists x \, \psi) = \operatorname{FV}(\psi) \setminus \{x\} .
$$
:::

::: proof
Atomik bir formülde niceleyici yoktur, bu yüzden içindeki her değişken bulunuşu serbesttir. $\neg \psi$'nin, $\neg \psi$ dışındaki alt formülleri $\psi$'nin alt formülleridir ve $\neg \psi$ bir niceleyiciyle başlamaz. Bu yüzden $\psi$ içindeki bir bulunuş $\neg \psi$ içinde ancak ve ancak $\psi$ içinde serbestse serbesttir. Aynısı $(\psi \circ \chi)$ için de geçerlidir. $\forall x \, \psi$ içinde $x$'in her bulunuşu $\forall x \, \psi$ alt formülünün içindedir, dolayısıyla bağlıdır. $y \neq x$ olan bir $y$ değişkeninin bir bulunuşu, ancak ve ancak $\psi$'nin böyle bir alt formülünün içindeyse $\forall x \, \psi$'nin bir $\forall y \, \theta$ alt formülünün içindedir.
:::

::: definition def:fol-sentence (Cümle)
Hiçbir değişkenin serbest bulunuşu olmayan bir formüle, yani $\operatorname{FV}(\sigma) = \varnothing$ olan bir $\sigma$ formülüne **cümle** (sentence) denir.
:::

::: lean def:fol-sentence
:::

$\forall x \, \exists y \, (x < y)$ cümlesi bir yapı hakkında doğru ya da yanlış bir iddiada bulunur. $\exists y \, (x < y)$ formülü bir $x$ elemanı hakkında iddiada bulunur ve bazı elemanlar için doğru, bazıları için yanlıştır. Böylece serbest değişkenleri olan bir formül F1'deki bir yüklem gibi, bir cümle ise bir önerme gibi davranır.

::: example ex:fol-free-bound (Hem serbest hem bağlı bir değişken)
$\varphi$, $\{c, f, R\}$ dilinde $\forall x \, R(x, y) \to \exists y \, R(x, y)$ olsun. İlk kısımda $\forall$'den sonraki $x$ ve $R(x, y)$ içindeki $x$ bağlıdır. İlk kısımdaki $y$ serbesttir. İkinci kısımda $\exists$'den sonraki $y$ ve $R(x, y)$ içindeki $y$ bağlıdır, $x$ ise serbesttir. Böylece $\operatorname{FV}(\varphi) = \{x, y\}$ olur ve iki değişkenin de bağlı bulunuşları vardır. @fig:fol-free-bound içindeki resim her bulunuşu işaretler.
:::

::: figure fig:fol-free-bound {fig=f2-fol-free-bound width=0.9}
$\forall x \, R(x, y) \to \exists y \, R(x, y)$ formülü ve değişkenlerinin bulunuşları. Her bağlı bulunuşu, onu bağlayan niceleyiciye bir yay birleştirir. Serbest bulunuşların, yani ilk kısımdaki $y$ ve ikinci kısımdaki $x$'in yayı yoktur.
:::

@ex:fol-free-bound örneğindeki gibi bir formül kurala uygundur ama okunması zordur. Formül yazarken her değişkeni ya serbest ya bağlı olarak kullanmaya ve her değişkeni bir kez bağlamaya çalışırız. @prop:fol-renaming bir bağlı değişkenin her zaman yeniden adlandırılabileceğini gösterir, bu yüzden bunun bir maliyeti yoktur.

$\varphi$ formülü için $\varphi(x_1, \dots, x_n)$ yazarak, birbirinden farklı $x_1, \dots, x_n$ değişkenleriyle $\operatorname{FV}(\varphi) \subseteq \{x_1, \dots, x_n\}$ olduğunu gösteririz. Bu gösterim, her $x_i$'nin $\varphi$ içinde serbest bulunduğunu iddia etmez. examples/F2/fol paketinde `FreeVars` fonksiyonu $\operatorname{FV}(\varphi)$'yi @lem:fol-free-variables özyinelemesiyle hesaplar ve @ex:fol-free-bound örneğindeki formül için, ilk serbest bulunuşların sırasıyla, $y, x$ listesini döndürür.

::: check chk:fol-formulas
1. $\forall x \, (R(x, c) \to \exists y \, \neg R(f(y), x))$ formülünü resmî biçimde yazın ve alt formüllerini listeleyin.
2. $\exists x \, (x < y) \wedge \forall y \, (y < x)$ formülünün $\operatorname{FV}$ kümesini bulun ve $x$ ile $y$'nin her bulunuşunu serbest ya da bağlı olarak işaretleyin.
3. Şunlardan hangileri cümledir: $\forall x \, (x = x)$, $\forall x \, (x = y)$, $\exists y \, \forall x \, (x = y)$, $0 < S(0)$?
:::
