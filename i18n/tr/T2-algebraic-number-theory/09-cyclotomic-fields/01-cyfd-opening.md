---
title: "1847 ispatı"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/01-cyfd-opening.md
source_hash: "52a6ee82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Lamé'nin fikri iyiydi ve bu bölümün ispatı onun büyük kısmını korur. Bu kısımda fikri baştan sona izliyoruz ve Lamé'nin elindekinden daha fazlasını gerektirdiği yerleri tam olarak buluyoruz. Bu yerler bölümün planıdır.

## Çarpanlara ayrılış

$p$ tek sayı olan bir asal ve $\zeta = \zeta_p$ olsun. $T^p - 1$ polinomu, $0 \leq i < p$ için $T - \zeta^i$ çarpanlarının çarpımıdır. $y \neq 0$ için $T = -x/y$ koyun ve $-y^p$ ile çarpın. $p$ tek sayı olduğundan bu şunu verir:
$$ x^p + y^p = (x + y)(x + \zeta y)(x + \zeta^2 y) \cdots (x + \zeta^{p-1} y) , $$ {#eq:cyfd-factor}
$y = 0$ için de formül doğrudur. Bütün çarpanlar, $a_i$ tam sayılarıyla $a_0 + a_1\zeta + \dots + a_{p-2}\zeta^{p-2}$ toplamlarının $\mathbb{Z}[\zeta]$ halkasındadır.

::: definition def:cyfd-integer (Siklotomik tam sayı)
Bir $\mathbb{Z}[\zeta_n]$ halkasının bir elemanına, yani birim köklerin tam sayı katsayılı bir toplamına **siklotomik tam sayı** (cyclotomic integer) denir.
:::

::: lean def:cyfd-integer
:::

::: example ex:cyfd-factor-five (Beşinci kuvvetlerin iki toplamı)
$p = 5$ için, $i \neq 0$ olan çarpanların çarpımı şudur:
$$ \frac{x^5 + y^5}{x + y} = x^4 - x^3y + x^2y^2 - xy^3 + y^4 . $$
Bu, $x + \zeta y$'nin normudur. $x = 2$, $y = 1$ için $11$'dir, dolayısıyla $2 + \zeta$'nın normu $11$'dir ve $33 = 3 \cdot 11$ olur (@fig:cyfd-opening). $x = 3$, $y = 2$ için $55$'tir ve $275 = 5 \cdot 55$ olur. Burada ilk çarpan olan $5$ ile $55$ normunun $5$ ortak çarpanı vardır. Bunun ancak ve ancak $5 \mid x + y$ ise olduğunu göreceğiz.
:::

## Lamé'nin akıl yürütmesi

İkişer ikişer aralarında asal ve $0$'dan farklı $x, y, z$ tam sayılarıyla $x^p + y^p = z^p$ olduğunu varsayın. Lamé'nin akıl yürütmesinin üç adımı vardır.

1. $x + \zeta^i y$ çarpanları ikişer ikişer aralarında asaldır ya da bilinen bir ortak çarpanları vardır.
2. Çarpımları, bir $p$-inci kuvvet olan $z^p$'dir. Demek ki her biri, ortak çarpan farkıyla, bir $p$-inci kuvvettir.
3. $\mathbb{Z}[\zeta]$ içindeki bir $x + \zeta y = \alpha^p$ denklemi bir çelişkiye götürür.

$2$ üssü için aynı plan işler ve bu, yöntemin iyi bir testidir.

::: example ex:cyfd-pythagoras (Kareler için plan)
Aralarında asal $x$ ve $y$ ile ve tek sayı olan bir $z$ ile $x^2 + y^2 = z^2$ olsun. O zaman $\mathbb{Z}[i]$ içinde $(x + iy)(x - iy) = z^2$ olur. İki çarpanın ortak bir asal çarpanı $2x$'i ve $2y$'yi böler, dolayısıyla $2$'yi böler. $z$'yi de böler ve $z$ tek sayıdır, dolayısıyla böyle bir çarpan yoktur. $\mathbb{Z}[i]$ halkasında tek türlü çarpanlama geçerlidir, dolayısıyla bir $u$ birimiyle $x + iy = u(a + bi)^2$ olur. Birimler $\pm1$ ve $\pm i$'dir ve $-1 = i^2$ karenin içine girebilir. $u = 1$ için şunu elde ederiz:
$$ x = a^2 - b^2 , \quad y = 2ab , \quad z = \pm(a^2 + b^2) , $$
$u = i$ için ise $x$ ile $y$'nin rolleri, bir işaretle birlikte, yer değiştirir. Elemanları aralarında asal olan her Pisagor üçlüsü bu iki biçimden birindedir.
:::

Örnek, $\mathbb{Z}[i]$ hakkında iki olgu kullanır. Halkada tek türlü çarpanlama geçerlidir ve birimleri bilinir. İki olguya da ihtiyacımız vardır, çünkü 2. adımın doğru sonucu “her çarpan bir karedir” değildir. Doğru sonuç “her çarpan bir birim ile bir karenin çarpımıdır” sözüdür.

## Eksik olan neydi

*Tek türlü çarpanlama.* 2. adım, tek türlü çarpanlamanın geçerli olduğu bir halkada, birimlerle düzeltildikten sonra doğrudur. Bölüm 3'te bunun yanlış olduğu bir halka gördük (@sec:idfn-opening), Kısım 5'te ise $\mathbb{Z}[\zeta_{23}]$'te tek türlü çarpanlamanın geçerli olmadığını ispatlıyoruz. Demek ki $p = 23$ için 2. adımın bu türden bir ispatı yoktur. Çare @prop:idfn-product-power önermesidir. $(x + \zeta^i y)$ *idealleri* ikişer ikişer aralarında asalsa, ideallerin $p$-inci kuvvetleridir. Bu, her tam sayılar halkasında doğrudur. Bunun için $\mathbb{Z}[\zeta]$'nın bir tam sayılar halkası olduğunu bilmeliyiz; bu da Kısım 2'dir.

*İdeallerden sayılara dönüş.* $(x + \zeta y) = \mathfrak{a}^p$ ise $\mathfrak{a}$'nın esas olmasını isteriz. $\mathfrak{a}^p$'nin esas olduğunu biliyoruz, dolayısıyla $\mathfrak{a}$'nın sınıfının ideal sınıf grubundaki mertebesi $1$ ya da $p$'dir. $p$ mertebesi ortaya çıkmıyorsa $p$ asalına düzenli denir. Bu, Kısım 5'in konusudur.

*Birimler.* $\mathfrak{a} = (\alpha)$ ise, $\mathbb{Z}[\zeta]$'nın bir $\varepsilon$ birimiyle $x + \zeta y = \varepsilon\alpha^p$ olur. $p \geq 5$ için bu halkanın sonsuz sayıda birimi vardır. $p = 5$ için, Kısım 4'te göreceğimiz gibi, $1 + \zeta$'nın kuvvetleri birbirinden farklı birimlerdir. Demek ki birimlerin bir listesi olanaksızdır, ama Kummer bütün birimlerin yeterli olan bir özelliğini buldu.

*Son çelişki.* 3. adım $\mathbb{Z}[\zeta]$ içinde $p$ modülünde bir hesaptır. $p$, $xyz$'yi bölmüyorsa işler. Bu, teoremin birinci durumudur. $p$ üç sayıdan birini bölüyorsa çarpanların $1 - \zeta$ ortak çarpanı vardır ve bir iniş gerekir. $p = 3$ için bunu Kısım 7'de yapıyoruz. Genel bir düzenli $p$ için bu, Kummer'in ikinci durumudur ve Kısım 8 ana hatlarını verir.

::: remark rem:cyfd-what-fails
Tek türlü çarpanlamanın geçersiz olması, Fermat'nın teoreminin $23$ üssü için yanlış olduğunu söylemez. Yalnızca bu ispatın bu biçimde var olmadığını söyler. Gerçekte $23$ düzenli bir asaldır ve ideallerle yapılan ispat onun için işler.
:::

Üç boşluk farklı türdendir. Tam sayılar halkaları 1847'de bilinmiyordu, ama Kummer, $\mathbb{Z}[\zeta]$'nın sayılarının ideal çarpanlarının biricik olduğunu ispatlamıştı [@kummer1847]. Sınıf grubunun boşluğu bazı $p$'ler için kapatılamaz. Birimlerin boşluğu tek bir kısa lemma ile kapanır. Bölümün sonundaki notlar, Mart ve Mayıs 1847 arasında Paris'te ve Breslau'da neler olduğunu anlatır.

::: check chk:cyfd-opening
1. $x^3 + y^3$'ü $\mathbb{Z}[\zeta_3]$ içinde üç çarpanın çarpımı olarak yazın ve formülü $x = 2$, $y = 1$ için kontrol edin.
2. @eq:cyfd-factor eşitliğinin ispatı, $p$'nin tek sayı olduğunu nerede kullanır? $x^p - y^p$ için formülü verin.
3. $\mathbb{Z}$ içinde $(-4) \cdot (-9) = 6^2$'dir ve $-4$ ile $-9$ aralarında asaldır. $-4$ neden bir kare değildir ve doğru sonuç nedir?
:::
