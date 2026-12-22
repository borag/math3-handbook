---
title: Uygulamalı türetimler
source: content/F2-logic/06-first-order-deduction/04-fnd-practice.md
source_hash: "7326ed1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:pnd-and-implies kısmındaki gibi, bir türetimi aşağıdan yukarıya doğru arama yöntemi niceleyicilere de uzanır. $\forall x \, \varphi$ türetmek için, $x$'in serbest olduğu hiçbir açık varsayım kullanmadan $\varphi$ türetin; gerekirse önce $x$'i yeniden adlandırın. $\exists x \, \varphi$ türetmek için bir $t$ tanığı bulun ve $\varphi[t/x]$ türetin. Bir $\exists x \, \varphi$ varsayımını en iyisi erken, ${\exists}\mathrm{E}$ ile kullanmaktır; böylece tanığı türetimin geri kalanında elde bulunur. Bir $\forall x \, \varphi$ varsayımı geç kullanılır, ${\forall}\mathrm{E}$ ile ve hedefin ihtiyaç duyduğu terimlerle.

## Değilleme yasaları

F1, bir niceleyicinin önündeki değilleme için yasaları niceleyicilerin anlamından yararlanarak ispatladı (@prop:negate-forall, @prop:negate-exists). Burada bunlar türetilebilir formüllerdir.

::: proposition prop:fnd-quantifier-negation (Niceleyicilerin değillemesi)
Her $\varphi$ formülü ve her $x$ değişkeni için:

1. $\neg \forall x \, \varphi \vdash \exists x \, \neg \varphi$;
2. $\exists x \, \neg \varphi \vdash \neg \forall x \, \varphi$;
3. $\neg \exists x \, \varphi \vdash \forall x \, \neg \varphi$;
4. $\forall x \, \neg \varphi \vdash \neg \exists x \, \varphi$.

Madde 2, 3 ve 4'ün RAA kullanmayan türetimleri vardır.
:::

::: proof
Madde 3 için 1 etiketiyle $\varphi$'yi varsayın. O zaman $x$ terimiyle ${\exists}\mathrm{I}$, $\exists x \, \varphi$ verir ve bu, $\neg \exists x \, \varphi$ ile çelişir:
$$ \dfrac{\dfrac{\dfrac{\neg \exists x \, \varphi \qquad \dfrac{[\varphi]^1}{\exists x \, \varphi}\ {\exists}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\neg \varphi}\ {\to}\mathrm{I}^1}{\forall x \, \neg \varphi}\ {\forall}\mathrm{I} $$
${\forall}\mathrm{I}$ adımında açık varsayım $\neg \exists x \, \varphi$'dir ve bunda $x$ bağlıdır. Madde 1 aynı fikri RAA'yı iki kez kullanarak uygular. 2 etiketiyle $\neg \exists x \, \neg \varphi$'yi varsayın ve 1 etiketiyle $\neg \varphi$ varsayımından RAA ile $\varphi$'yi türetin:
$$ \dfrac{\dfrac{\neg \forall x \, \varphi \qquad \dfrac{\dfrac{\dfrac{[\neg \exists x \, \neg \varphi]^2 \qquad \dfrac{[\neg \varphi]^1}{\exists x \, \neg \varphi}\ {\exists}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\varphi}\ \mathrm{RAA}^1}{\forall x \, \varphi}\ {\forall}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\exists x \, \neg \varphi}\ \mathrm{RAA}^2 $$
${\forall}\mathrm{I}$ adımında öncülün açık varsayımları, sonradan $\mathrm{RAA}^2$ ile kapatılan $\neg \exists x \, \neg \varphi$'dir ve başka hiçbiri yoktur, çünkü $\mathrm{RAA}^1$ $\neg \varphi$'yi kapatmıştır. $x$ değişkeni $\neg \exists x \, \neg \varphi$ içinde bağlıdır. Madde 2 ve 4, @exr:fnd-negation-laws alıştırmasında ispatlanır.
:::

::: lean prop:fnd-quantifier-negation
:::

## Niceleyicilerin yer değiştirmesi

::: proposition prop:fnd-exchange (Niceleyicilerin yer değiştirmesi)
Her $\varphi$ formülü ve bütün $x$ ve $y$ değişkenleri için $\exists x \, \forall y \, \varphi \vdash \forall y \, \exists x \, \varphi$.
:::

::: proof
Varsayımı erken kullanın, ${\exists}\mathrm{E}$ ile ve özdeğişken $x$ ile:
$$ \dfrac{\dfrac{\exists x \, \forall y \, \varphi \qquad \dfrac{\dfrac{[\forall y \, \varphi]^1}{\varphi}\ {\forall}\mathrm{E}}{\exists x \, \varphi}\ {\exists}\mathrm{I}}{\exists x \, \varphi}\ {\exists}\mathrm{E}^1}{\forall y \, \exists x \, \varphi} \ {\forall}\mathrm{I} $$
${\forall}\mathrm{E}$ ve ${\exists}\mathrm{I}$ adımları $y$ ve $x$ terimlerini kullanır. ${\exists}\mathrm{E}$ adımında $x$, $\exists x \, \varphi$ sonucunda bağlıdır ve yan türetimin başka açık varsayımı yoktur. ${\forall}\mathrm{I}$ adımında $y$, açık varsayım $\exists x \, \forall y \, \varphi$ içinde bağlıdır.
:::

::: lean prop:fnd-exchange
:::

Öbür yöndeki $\forall y \, \exists x \, \varphi \vdash \exists x \, \forall y \, \varphi$, $\varphi = R(x, y)$ için doğru değildir. Türetmeyi deneyin. Varsayımdan, $y$ ile ${\forall}\mathrm{E}$, $\exists x \, R(x, y)$ verir ve ${\exists}\mathrm{E}$, $R(x, y)$ varsayımını verir. $\forall y \, R(x, y)$'ye ulaşmak için $y$ üzerindeki ${\forall}\mathrm{I}$ adımı, $y$'nin serbest olmadığı bir varsayım isterdi ve $R(x, y)$ böyle değildir. $x$ tanığı $y$'ye bağlıdır. Başarısız bir arama hiçbir şey ispatlamaz, ama @fig:fnd-exchange içindeki resimde verilen yapı ispatlar: @sec:fnd-soundness kısmındaki sağlamlık teoremi gereğince hiçbir türetim yoktur.

::: figure fig:fnd-exchange {fig=f2-fnd-exchange width=0.8}
$a$ ve $b$ adlı iki elemanlı bir yapı. Burada $R$ eşitliktir: her elemandan kendisine bir ok vardır, öbürüne yoktur. Her $y$ için $R(x, y)$ olan bir $x$ vardır, yani $x = y$. Bu yüzden $\forall y \, \exists x \, R(x, y)$ doğrudur. $R(x, y)$'yi $y$'nin iki değeri için birden sağlayan bir $x$ yoktur, bu yüzden $\exists x \, \forall y \, R(x, y)$ yanlıştır.
:::

## İçici formülü

::: proposition prop:fnd-drinker (İçici formülü)
Her tekli $D$ bağıntı sembolü için $\vdash \exists x \, (D(x) \to \forall y \, D(y))$.
:::

$D(x)$'i “$x$ içiyor” diye okuyun; evren bir barın içindeki insanlardır. Formül şunu söyler: öyle bir kişi vardır ki bu kişi içiyorsa herkes içiyordur. Yanlış gibi gelir ama geçerlidir ve türetim nedenini gösterir.

::: proof
Üçüncü hâlin olmazlığı ile (@prop:pnd-excluded-middle) $\vdash \forall y \, D(y) \vee \neg \forall y \, D(y)$ elde edilir ve ${\vee}\mathrm{E}$ ispatı @fig:fnd-drinker içindeki iki duruma böler. $\forall y \, D(y)$ doğruysa her kişi bir tanıktır: ${\to}\mathrm{I}$ hiçbir varsayımı kapatmadan $D(x) \to \forall y \, D(y)$ verir ve ${\exists}\mathrm{I}$ $x$ terimini kullanır. $\neg \forall y \, D(y)$ doğruysa @prop:fnd-quantifier-negation önermesinin 1. maddesi $\exists y \, \neg D(y)$ verir ve ${\exists}\mathrm{E}$ içmeyen bir $y$ kişisi alır. Bu $y$ için $D(y)$ varsayımı $\bot$ verir, sonra ${\bot}\mathrm{E}$ ile $\forall y \, D(y)$ elde edilir. Böylece ${\to}\mathrm{I}$, $D(y) \to \forall y \, D(y)$ verir ve ${\exists}\mathrm{I}$ $y$ terimini kullanır. ${\exists}\mathrm{E}$ adımında $y$ sonuçta bağlıdır ve yan türetimin öbür tek açık varsayımı ${\to}\mathrm{I}$ ile kapatılır.
:::

::: lean prop:fnd-drinker
:::

::: figure fig:fnd-drinker {fig=f2-fnd-drinker width=0.95}
İçici türetiminin iki durumu. Solda: herkes içiyorsa herhangi bir $x$ alın. Sağda: herkesin içtiği doğru değilse içmeyen bir $y$ alın; o zaman $D(y)$ yanlıştır ve koşullu önerme doğrudur. (1) ile işaretli adım, @prop:fnd-quantifier-negation önermesinin 1. maddesidir. Aşağıdaki ${\vee}\mathrm{E}$ adımı, $\forall y \, D(y)$ için üçüncü hâlin olmazlığı ile iki ağacı birleştirir.
:::

Türetim bir içici adı vermez. Tanık bir durumda $x$, öbür durumda $y$'dir ve hangi durumun söz konusu olduğunu söyleyemeyiz. Bu ispat RAA'yı iki kez kullanır: biri üçüncü hâlin olmazlığının içinde, biri de @prop:fnd-quantifier-negation önermesinin 1. maddesinin içinde. @exr:fnd-drinker-intuitionistic alıştırması hiçbir türetimin RAA olmadan yapamayacağını gösterir. Evren boş olmadığı için ilk durumda alınacak bir eleman vardır.

## Grup aksiyomlarından bir türetim

Bir türetim aksiyomları açık varsayım olarak kullanabilir. İkili bir fonksiyon sembolü ve bir sabit sembolü olan $\{\cdot, e\}$ dilini ve grup aksiyomlarını alın:

- (G1) $\forall x \, \forall y \, \forall z \, ((x \cdot y) \cdot z = x \cdot (y \cdot z))$;
- (G2) $\forall x \, (x \cdot e = x \wedge e \cdot x = x)$;
- (G3) $\forall x \, \exists y \, (x \cdot y = e \wedge y \cdot x = e)$.

::: proposition prop:fnd-group-identity (Birim eleman tektir)
$\mathrm{G2} \vdash \forall y \, (\forall x \, (y \cdot x = x) \to y = e)$.
:::

::: proof
F1'de ispat tek satırdır: $y = y \cdot e = e$. Bir türetim olarak:
$$ \dfrac{\dfrac{\dfrac{\dfrac{\dfrac{\mathrm{G2}}{y \cdot e = y \wedge e \cdot y = y}\ {\forall}\mathrm{E}}{y \cdot e = y}\ {\wedge}\mathrm{E} \qquad \dfrac{[\forall x \, (y \cdot x = x)]^1}{y \cdot e = e}\ {\forall}\mathrm{E}}{y = e}\ {=}\mathrm{E}}{\forall x \, (y \cdot x = x) \to y = e}\ {\to}\mathrm{I}^1}{\forall y \, (\forall x \, (y \cdot x = x) \to y = e)}\ {\forall}\mathrm{I} $$
İki ${\forall}\mathrm{E}$ adımı $y$ ve $e$ terimlerini kullanır. ${=}\mathrm{E}$ adımında $t = y \cdot e$, $u = y$ ve $\varphi$, $x = e$ formülüdür; böylece $\varphi[t/x]$ formülü $y \cdot e = e$, $\varphi[u/x]$ formülü $y = e$ olur. ${\forall}\mathrm{I}$ adımında açık varsayım G2 cümlesidir.
:::

::: lean prop:fnd-group-identity
:::

Türetim yalnızca G2'yi kullanır, G2'nin de yalnızca $x \cdot e = x$ parçasını. Bir türetim, bir ispatın tam olarak hangi aksiyomlara ihtiyacı olduğunu gösterir. @exr:fnd-inverse-unique alıştırmasında aynı yolla tersin tek olduğu türetilir.

## Yeniden adlandırma

Bağlı bir değişkenin adı önemli değildir ve kurallar bunu gösterebilir.

::: proposition prop:fnd-renaming (Bağlı değişkenleri yeniden adlandırma)
$y$, $\varphi$ içinde geçmeyen bir değişken olsun. O zaman $\forall x \, \varphi \vdash \forall y \, \varphi[y/x]$ ve $\forall y \, \varphi[y/x] \vdash \forall x \, \varphi$ doğrudur; aynısı $\exists$ için de doğrudur.
:::

Örneğin $\forall x \, P(x) \vdash \forall y \, P(y)$, $y$ terimiyle ${\forall}\mathrm{E}$ ve sonra $y$ üzerinde ${\forall}\mathrm{I}$ ile elde edilir. Genel durumun ispatı @exr:fnd-renaming alıştırmasındadır. @prop:fnd-renaming ve @prop:pnd-move-assumption ile bir formülün içinde bağlı bir değişken yeniden adlandırılabilir. Böylece ${\forall}\mathrm{E}$, ${\exists}\mathrm{I}$ ve ${=}\mathrm{E}$ için “yerine konabilir” koşulları hiçbir şeye mal olmaz: önce yeniden adlandırın, sonra yerine koyun.

::: check chk:fnd-practice
1. $\forall x \, \forall y \, R(x, y) \vdash \forall x \, R(x, x)$ ve $\exists x \, R(x, x) \vdash \exists x \, \exists y \, R(x, y)$ türetin.
2. @prop:fnd-quantifier-negation önermesinin 1. maddesinin türetiminde $[\neg \varphi]^1$ varsayımında $x$ serbesttir. ${\forall}\mathrm{I}$ adımı koşulunu neden sağlar?
3. G2 yerine $\forall x \, (x \cdot e = x)$ alınsaydı @prop:fnd-group-identity önermesinin türetiminde hangi aksiyom ve hangi adım değişirdi?
:::
