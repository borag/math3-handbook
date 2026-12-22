---
title: Evrensel niceleyici için kurallar
source: content/F2-logic/06-first-order-deduction/01-fnd-forall.md
source_hash: "f4f8ddd0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de “her $x$ için $P(x)$” önermesini bir nesneye uygulayarak kullanırız: bütün sayıların bir özelliği varsa $7$'nin de o özelliği vardır. Böyle bir önermeyi, keyfî bir $x$ alıp onun için $P(x)$'i ispatlayarak ispatlarız. Bu kısım iki hamleyi kurallara dönüştürür. Kurallardaki formüller, Bölüm 5'teki gibi, birinci mertebeden bir $\mathcal{L}$ dilinin formülleridir ve Bölüm 3'ün kuralları olduğu gibi kalır.

::: definition def:fnd-forall-rules (Evrensel niceleyici için kurallar)
$\varphi$ bir formül, $x$ bir değişken ve $t$ bir terim olsun.

1. ${\forall}\mathrm{E}$ kuralı, $\varphi$ içinde $x$ için yerine konabilir her $t$ terimi için $\forall x \, \varphi$ formülünden $\varphi[t/x]$ sonucunu çıkarır.
2. ${\forall}\mathrm{I}$ kuralı, $\varphi$ öncülünün türetiminin açık varsayımlarından hiçbirinde $x$ serbest değilse, $\varphi$ formülünden $\forall x \, \varphi$ sonucunu çıkarır.

$$ \dfrac{\forall x \, \varphi}{\varphi[t/x]}\ {\forall}\mathrm{E} \qquad \dfrac{\varphi}{\forall x \, \varphi}\ {\forall}\mathrm{I} $$
Bu iki kuralın hiçbiri bir varsayımı kapatmaz.
:::

::: lean def:fnd-forall-rules
:::

${\forall}\mathrm{E}$ kuralı, @cor:fol-instance sonucundaki ilk formülün bir kural olarak okunmasıdır. Koşulu gereklidir. $\{<\}$ dilinde $y$ terimi, $\exists y \, (x < y)$ içinde $x$ için yerine konabilir değildir. Dikkatsiz bir yerine koymanın vereceği $(\exists y \, (x < y))[y/x]$ formülü $\exists y \, (y < y)$ olurdu. Doğal sayılar hakkındaki doğru $\forall x \, \exists y \, (x < y)$ cümlesinden yanlış $\exists y \, (y < y)$ cümlesini çıkarmış olurduk. ${\forall}\mathrm{E}$ kuralını böyle bir terimle kullanmak için önce bağlı değişkeni yeniden adlandırın: $\forall x \, \exists z \, (x < z)$, $\forall x \, \exists y \, (x < y)$ formülünden türetilebilir (@prop:fnd-renaming) ve $y$ bunda $x$ için yerine konabilir.

${\forall}\mathrm{I}$ kuralı yeni türden bir koşul ister: adımın üstündeki türetimin tamamına ilişkin bir koşul.

::: definition def:fnd-eigenvariable (Özdeğişken koşulu)
$\varphi$ formülünden $\forall x \, \varphi$ formülüne giden bir ${\forall}\mathrm{I}$ adımında $x$ değişkeni, adımın *özdeğişken*idir. Adımın **özdeğişken koşulu** (eigenvariable condition), $\varphi$'nin türetiminin açık varsayımlarından hiçbirinde $x$'in serbest olmadığını söyler. @sec:fnd-exists kısmındaki ${\exists}\mathrm{E}$ kuralının da aynı türden bir koşulu vardır ve ona da özdeğişken koşulu denir.
:::

::: lean def:fnd-eigenvariable
:::

Koşul, “keyfî” sözcüğünün biçimsel hâlidir. $x$'in serbest olduğu bir açık varsayım $x$ hakkında bir şey söyler. Bu yüzden varsayım yürürlükteyken $x$ keyfî değildir. Koşul yalnızca öncülün türetiminde açık olan varsayımlara bakar. Adımın üstündeki bir kuralın kapattığı varsayım sayılmaz, adımın altındaki bir kuralın kapattığı varsayım ise sayılır.

::: example ex:fnd-forall-and (Niceleyicinin altında bir tümel evetleme)
@fig:fnd-opening içindeki resim $\vdash \forall x \, (P(x) \wedge Q(x)) \to \forall x \, P(x)$'yi türetir. ${\forall}\mathrm{E}$ adımı $x$ terimini kullanır ve $\varphi[x/x] = \varphi$ olur. ${\forall}\mathrm{I}$ adımında tek açık varsayım $\forall x \, (P(x) \wedge Q(x))$ formülüdür ve $x$ bunda bağlıdır. Bu yüzden, aşağıdaki ${\to}\mathrm{I}^1$ kuralı bu varsayımı sonradan kapatsa da koşul sağlanır.
:::

::: example ex:fnd-swap (İki evrensel niceleyici yer değiştirir)
$\forall x \, \forall y \, R(x, y) \vdash \forall y \, \forall x \, R(x, y)$:
$$ \dfrac{\dfrac{\dfrac{\dfrac{\forall x \, \forall y \, R(x, y)}{\forall y \, R(x, y)}\ {\forall}\mathrm{E}}{R(x, y)}\ {\forall}\mathrm{E}}{\forall x \, R(x, y)}\ {\forall}\mathrm{I}}{\forall y \, \forall x \, R(x, y)}\ {\forall}\mathrm{I} $$
İki ${\forall}\mathrm{E}$ adımı $x$ ve $y$ terimlerini kullanır. Açık varsayım bir cümledir, bu yüzden iki ${\forall}\mathrm{I}$ adımı da koşulunu sağlar.
:::

## Hatalı bir türetim

@fig:fnd-faulty-forall içindeki resim, koşul olmadan neyin ters gittiğini gösterir. İlk ${\forall}\mathrm{I}$ adımı, $P(x)$ açık bir varsayımken $P(x)$'ten $\forall x \, P(x)$ sonucunu çıkarır. Bu, “$x$'in $P$ özelliği olduğunu varsayın; $x$ keyfî olduğu için her elemanın $P$ özelliği vardır” akıl yürütmesidir. Ağacın geri kalanı doğrudur ve $\forall x \, (P(x) \to \forall x \, P(x))$ cümlesiyle biter. Bu cümle, evreni $\{0, 1\}$ ve $P = \{0\}$ olan yapıda yanlıştır: $x = 0$ için $P(0)$ kısmı doğru, $\forall x \, P(x)$ yanlıştır.

::: figure fig:fnd-faulty-forall {fig=f2-fnd-faulty-forall width=0.95}
Solda: özdeğişken koşulunu bozan bir ağaç. Renkli ${\forall}\mathrm{I}$ adımında $P(x)$ varsayımı açıktır ve $x$ onda serbesttir. En alttaki ikinci ${\forall}\mathrm{I}$ adımı doğrudur, çünkü orada hiçbir varsayım açık değildir. Sağda: sonucun yanlış olduğu, iki elemanlı bir yapı. Dolu eleman $P$ içindedir.
:::

Demek ki koşulsuz bir hesap, bir yapının yanlış yaptığı bir cümleyi türetirdi. @sec:fnd-soundness kısmındaki sağlamlık teoremi, koşullu hesabın böyle bir cümle türetmediğini gösterir. Bir türetimdeki serbest değişken, bir ispattaki bir ad gibi, sabit ama bilinmeyen tek bir elemanın yerine geçer. İddianın bütün elemanlar için doğru olduğu sonucuna yalnızca hiçbir açık varsayım ondan söz etmiyorsa varabiliriz.

Bir ${\forall}\mathrm{I}$ adımı, öncülde serbest olmayan bir değişkeni de niceleyebilir. $P(c)$ formülünden kural $\forall x \, P(c)$ sonucunu verir ve bu sonuç her yapıda $P(c)$ ile aynı şeyi söyler. $x$ açık varsayımlarda serbest olmadığı sürece koşul sağlanır ve burada $x$ hiçbir formülde bulunmayabilir.

::: check chk:fnd-forall
1. $\vdash \forall x \, P(x) \to P(f(c))$ formülünü türetin ve ${\forall}\mathrm{E}$ kuralının hangi terimi kullandığını söyleyin.
2. Bu ağaç bir türetim mi ve hangi varsayımlardan? $\dfrac{\dfrac{\forall x \, R(x, x)}{R(y, y)}\ {\forall}\mathrm{E}}{\forall y \, R(y, y)}\ {\forall}\mathrm{I}$
3. ${\forall}\mathrm{E}$ kuralı neden $\forall x \, \exists y \, R(x, y)$ formülünden $\exists y \, R(y, y)$ sonucunu vermez?
:::
