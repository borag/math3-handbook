---
title: Sınırlı tümevarım
source: content/F13-proof-theory/09-bounded-arithmetic/02-barm-parikh.md
source_hash: "e400b1fc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yalnızca $+$ ve $\cdot$ sembolleri olan ve tümevarımlarında yalnızca sınırlı formüller bulunan teoriyle başlıyoruz. $2^x$'in var olduğunu ispatlamadığını göstermek istiyoruz. İlk fikir, olanaklı ispatlara birer birer bakmaktır. Bu yürümez, çünkü çok fazla ispat vardır. Bunun yerine, bu teorinin bütün ispatları hakkında bir teorem bulacağız: Var olduğunu ispatladıkları şey ne olursa olsun, bir terimin değerinden büyük değildir.

## $\mathsf{I}\Delta_0$ teorisi

F2'den hatırlayın: $0, S, +, \cdot, <$ dilindeki bir formüle, niceleyicilerinin her biri, $t$ bir terim olmak üzere, $\forall y < t$ ya da $\exists y < t$ biçimindeyse *sınırlı* ya da $\Delta_0$ denir (@def:pa-delta-zero). Bölüm 8'deki gibi $x \le t$, $x < S(t)$ demektir, bu yüzden bir sınırda $\le$ de kullanabiliriz. $\mathsf{I}\Delta_0$ teorisinde, @def:pa-robinson tanımının Q1-Q8 temel aksiyomları ve parametreli bütün sınırlı formüller için tümevarım vardır. Bu, @def:frag-sigma-induction tanımının $\mathsf{I}\Sigma_0$ teorisidir. Aynı teorinin iki adı vardır ve sınırlı aritmetik üzerine çalışmalarda birincisi yaygındır.

Sınırlı bir formülle ne söyleyebiliriz? Örneğin $y$'nin ikinin bir kuvveti olduğunu: $y$'nin 1 dışındaki her böleni çift sayıdır. Sembollerle bu şudur:
$$ y \ne 0 \; \wedge \; \forall d \le y \, \forall e \le y \; \bigl( d \cdot e = y \wedge d \ne \bar{1} \rightarrow \exists f \le d \;\; f + f = d \bigr) . $$ {#eq:barm-power-of-two}
$y$'nin *hangi* kuvvet olduğunu söylemek daha zordur.

Sınırlı bir formül yalnızca sınırlarının değerlerinin altındaki sayılardan söz eder. Bu yüzden daha büyük bütün sayıları kesip atarsak bunu fark etmez. İspatın ana aracı bu olacaktır.

## Parikh teoremi

::: theorem thm:barm-parikh (Parikh) {lean="none: Mathlib has no theory with induction for bounded formulas"}
$\theta(\vec{x}, y)$, $\vec{x}$ ve $y$ dışında serbest değişkeni olmayan sınırlı bir formül olsun. $\mathsf{I}\Delta_0 \vdash \forall \vec{x} \, \exists y \; \theta(\vec{x}, y)$ ise şunu sağlayan bir $t(\vec{x})$ terimi vardır:
$$ \mathsf{I}\Delta_0 \vdash \forall \vec{x} \, \exists y \le t(\vec{x}) \;\; \theta(\vec{x}, y) . $$
:::

Terimler $\vec{x}$'ten $0, S, +$ ve $\cdot$ ile yapılır. Demek ki **Parikh teoremi** (Parikh's theorem) şunu söyler: Bir ispat bir şeyin var olduğunu gösteriyorsa, o şey $\vec{x}$'in bir polinomunun altında bulunabilir. Büyük sayılardan geçen hiçbir dolaylı yol işe yaramaz.

İspat çelişkiyle yapılır ve dört adımı vardır. Hiçbir terimin iyi bir sınır olmadığını varsayalım.

1. Öyle $\vec{c}$ elemanları olan bir model bulun ki hiçbir terimin $\vec{c}$'deki değerinin altındaki hiçbir $y$, $\theta(\vec{c}, y)$'yi sağlamasın.
2. Modeli kesin: Yalnızca terimlerin değerlerinin altındaki elemanları tutun.
3. Kalan parçanın yine $\mathsf{I}\Delta_0$'ın bir modeli olduğunu gösterin.
4. Bu parçada $\vec{c}$ için hiçbir $y$ yoktur. Demek ki $\mathsf{I}\Delta_0$ bir tane olduğunu ispatlamaz.

@fig:barm-parikh kesimi gösterir.

::: figure fig:barm-parikh {fig=f13-barm-parikh width=0.95}
Bir doğru olarak $M$ modeli, soldaki küçük elemanlardan sağdaki büyüklere doğru. $I$ parçası, $c$'yi ve bir terimin $c$'deki değerinin altındaki bütün elemanları içerir. $\theta(c, y)$ özelliğini taşıyan bütün $y$ elemanları $I$'nın sağındadır.
:::

::: proof
Hiçbir $t$ terimi için $\forall \vec{x} \, \exists y \le t(\vec{x}) \, \theta(\vec{x}, y)$ cümlesinin $\mathsf{I}\Delta_0$ içinde ispatlanabilir olmadığını varsayalım.

*Adım 1. Model.* Dile yeni $\vec{c}$ sabitlerini ekleyin ve $T$, $\mathsf{I}\Delta_0$ teorisine şu aksiyomlar eklenerek elde edilen teori olsun:
$$ \forall y \le t(\vec{c}) \;\; \neg \theta(\vec{c}, y) \qquad \text{her terim için: } t(\vec{x}) . $$ {#eq:barm-parikh-axioms}
$T$'nin her sonlu parçasının bir modeli vardır. Gerçekten $t_1, \dots, t_r$ bu parçanın yeni aksiyomlarındaki terimler, $t$ de $t_1 + \dots + t_r$ terimi olsun. Varsayımımız gereğince $\mathsf{I}\Delta_0$'ın bir modeli ve onda, bütün $y \le t(\vec{c})$ için $\neg \theta(\vec{c}, y)$ olan $\vec{c}$ elemanları vardır. Her $t_i(\vec{c})$ en çok $t(\vec{c})$'dir, dolayısıyla parçanın bütün aksiyomları sağlanır. Kompaktlık gereğince (@thm:lsk-compactness) $T$'nin bir $M$ modeli vardır.

*Adım 2. Kesim.* $I$, $M$'de, en az bir $t(\vec{x})$ terimi için $a \le t(\vec{c})$ olan bütün $a$'ların kümesi olsun. O zaman $\vec{c}$ elemanları $I$'dadır ve $a$ ile birlikte ondan küçük bütün elemanlar da $I$'dadır. $a \le t(\vec{c})$ ve $b \le s(\vec{c})$ ise $S(a)$, $a + b$ ve $a \cdot b$ en çok sırasıyla $S(t)$, $t + s$ ve $t \cdot s$'nin değerleri kadardır. Demek ki $I$ işlemler altında kapalıdır ve dilimiz için bir yapıdır.

*Adım 3. Sınırlı formüller $I$'da ve $M$'de aynı anlama gelir.* $\varphi(\vec{v})$ sınırlı bir formül, $\vec{a}$ da $I$'da olsun. İddiamız şudur: $\varphi(\vec{a})$ ancak ve ancak $M$'de sağlanıyorsa $I$'da sağlanır. $\varphi$ üzerinde tümevarım kullanırız. Niceleyicisiz formüller için iddia doğrudur, çünkü $I$'nın işlemleri ve sıralaması $M$'ninkilerdir. Bağlaçlar için açıktır. Şimdi $\varphi$, $\exists v < s \; \psi(v)$ olsun. $s$'nin değeri $I$'dadır ve altındaki bütün elemanlar da $I$'dadır. Demek ki $v$, $I$'da ve $M$'de aynı elemanları dolaşır ve bunların her biri için $\psi(v)$, tümevarım hipotezi gereğince aynı anlama gelir. $\forall v < s$ durumu aynıdır.

*$I$, $\mathsf{I}\Delta_0$'ın bir modelidir.* Sekiz temel aksiyomun altısı bütün elemanlar için eşitlikler ya da koşullu önermelerdir ve daha az eleman için de doğru kalırlar. Öbür ikisi bir eleman ister: Q3, her $x \ne 0$ için $x = S(y)$ olan bir $y$ bulunduğunu, Q8 ise ancak ve ancak $x + S(z) = y$ olan bir $z$ varsa $x < y$ olduğunu söyler. Bu elemanlar için $M$'de $y < x$ ve $z < y$'dir, dolayısıyla $I$'dadırlar.

Tümevarım için $\varphi(x)$, parametreleri $I$'da olan sınırlı bir formül olsun. $I$'da $\varphi(0)$'ın ve bütün $x$'ler için $\varphi(x) \rightarrow \varphi(S(x))$'in sağlandığını varsayalım. $a$, $I$'da olsun. $M$'de $x \le a \rightarrow \varphi(x)$ formülüne bakın. Bu formül sınırlıdır ve $x = 0$ için doğrudur. $x$ için doğruysa $S(x)$ için de doğrudur: $S(x) \le a$ ise iki sayı da $I$'dadır ve orada varsayımımızı kullanabiliriz, çünkü $\varphi$, $I$'da ve $M$'de aynı anlama gelir. $M$'deki tümevarım gereğince $x = a$ için doğrudur. Demek ki $\varphi(a)$, $M$'de ve dolayısıyla $I$'da sağlanır.

*Adım 4. Çelişki.* Adım 3 gereğince $\mathsf{I}\Delta_0$'ın ispatladığı her şey $I$'da doğrudur. Demek ki $I$'nın öyle bir $d$ elemanı vardır ki $\theta(\vec{c}, d)$, $I$'da ve adım 3 gereğince $M$'de de doğrudur. Ama en az bir $t$ terimi için $d \le t(\vec{c})$'dir. Bu, @eq:barm-parikh-axioms ile çelişir.
:::

Teori hakkında üç olgu kullandık: sonlu sayıda terim bir terimin altındadır, terimler argümanlarıyla birlikte büyür ve bütün aksiyomlar sınırlı formüllerle ilgilidir. Bu olgular doğru kaldığı sürece, daha çok sembolü olan bir teori için de aynı teorem geçerlidir.

İspat bize bir $t$ teriminin var olduğunu söyler, ama onun $\theta$'nın bir ispatından nasıl bulunacağını söylemez. @exr:barm-parikh-cuts, kesme elemesiyle ikinci bir ispat verir ve terim orada okunabilir.

## $2^x$ sayısı erişim dışındadır

::: corollary cor:barm-no-exponential ($2^x$'in var olduğunun ispatı yoktur) {lean="none: Mathlib has no theory with induction for bounded formulas"}
$\psi(x, y)$ öyle bir $\Sigma_1$ formülü olsun ki bütün $a$ ve $b$ doğal sayıları için $\psi(a, b)$ ancak ve ancak $b = 2^a$ ise doğru olsun. O zaman $\mathsf{I}\Delta_0$, $\forall x \, \exists y \; \psi(x, y)$'yi ispatlamaz.
:::

::: proof
$\psi$ formülü, $\theta$ sınırlı olmak üzere, $\exists z_1 \cdots \exists z_k \, \theta(x, y, \vec{z})$ biçimindedir. $\mathsf{I}\Delta_0$'ın $\forall x \, \exists y \, \psi(x, y)$'yi ispatladığını varsayalım. $y$ ve $\vec{z}$ varsa, en az hepsi kadar büyük olan bir $w$ sayısı da vardır, örneğin toplamları. Demek ki $\mathsf{I}\Delta_0$ şunu ispatlar:
$$ \forall x \, \exists w \;\; \exists y \le w \, \exists z_1 \le w \cdots \exists z_k \le w \;\; \theta(x, y, \vec{z}) . $$
$\exists w$'den sonraki formül sınırlıdır. @thm:barm-parikh gereğince $w$'yi sınırlayan bir $t(x)$ terimi vardır. Doğal sayılar $\mathsf{I}\Delta_0$'ın bir modelidir, dolayısıyla bu onlar için geçerlidir: Her $a$ için $\theta(a, b, \vec{z})$'yi sağlayan bir $b \le t(a)$ ve $\vec{z}$ vardır. O zaman $b = 2^a$'dır ve dolayısıyla bütün $a$'lar için $2^a \le t(a)$'dır.

Ama terimler bu kadar hızlı büyümez. Her $t(x)$ terimi için, bütün $a$'larda $t(a) \le (a + 2)^k$ olan bir $k$ vardır. Bu, $0$ ve $x$ için geçerlidir. $t$ ve $s$ için $k$ ve $l$ ile geçerliyse, $S(t)$ bunu $k + 1$ ile, $t + s$ bunu $k + l + 1$ ile, $t \cdot s$ de $k + l$ ile sağlar. Büyük $a$'lar için ise $2^a$ sayısı $(a + 2)^k$'den büyüktür. Bu bir çelişkidir.
:::

Sonuç, $2^x$'i tanımlayan her $\Sigma_1$ formülünden söz eder. Demek ki fonksiyonun nasıl yazıldığı önemli değildir: başka hiçbir tanım cevabı değiştirmez. @thm:frag-strict teoreminin ispatının $n = 0$ için gerektirdiği de budur. $\mathsf{I}\Sigma_1$, $2^x$'in var olduğunu ispatlar, $\mathsf{I}\Delta_0$ ispatlamaz.

Yine de $\mathsf{I}\Delta_0$, $2^x$'ten söz edebilir. Ancak ve ancak $y = 2^x$ ise doğru olan *sınırlı* bir formül bile vardır ve $\mathsf{I}\Delta_0$ onun için, kuvvetlerin var olduğu yerlerde, $2^{x + 1} = 2^x + 2^x$ gibi alışılmış yasaları ispatlar. Bu, J. Bennett'in 1962 tarihli çalışmasına, $\mathsf{I}\Delta_0$'daki ispatlar için de H. Gaifman ve C. Dimitracopoulos'a dayanır [@buss1998fragments, Kısım 1.3.1]. Bu olguya ihtiyacımız yoktur.

::: example ex:barm-parikh-models (Bir model ne söyler)
$\mathsf{I}\Delta_0$'ın, $2^x$'in her zaman var olmadığı bir modeli neye benzer? $\mathsf{PA}$'nın, bütün doğal sayılardan büyük bir $c$ elemanı olan bir $M$ modelini alın. İspattaki gibi, $I$, en az bir $k$ doğal sayısı için $a \le (c + 2)^k$ olan bütün $a$'ların kümesi olsun. Adım 3 gereğince $I$, $\mathsf{I}\Delta_0$'ın bir modelidir. $M$'de bir $2^c$ elemanı vardır ve bu eleman her $k$ için $(c + 2)^k$'den büyüktür. Dolayısıyla $I$'da değildir. Ama $I$'da ikinin birçok kuvveti vardır: $n$, $c$'nin uzunluğuysa $2^n, 2^{2n}, 2^{3n}, \dots$ onun içindedir. Hangileri eksiktir? Her $k$ doğal sayısı için $e > k \cdot n$ olan bütün $2^e$ kuvvetleri.

$2^{n \cdot n}$ elemanı da eksiktir. Bu bir rastlantı gibi görünür, ama sonraki kısımda önemli olacaktır.
:::

::: check chk:barm-parikh

1. İspatın 3. adımında $M$'deki tümevarımı $x \le a \rightarrow \varphi(x)$ formülü için kullanıyoruz. Neden $\varphi(x)$'in kendisi için değil?
2. $\mathsf{I}\Delta_0$, her $x$ için $y \cdot y \le x < (y + 1) \cdot (y + 1)$ olan bir $y$ bulunduğunu ispatlar. $y$'yi hangi terim sınırlar?
3. $\mathsf{I}\Delta_0$, her $x$ için ikinin $x$'ten büyük bir kuvvetinin var olduğunu ispatlar mı? Bunun ne kadar büyük olabileceğini söylemek için teoremi kullanın.
:::
