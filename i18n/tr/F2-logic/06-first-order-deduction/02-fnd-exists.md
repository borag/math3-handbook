---
title: Varlıksal niceleyici için kurallar
source: content/F2-logic/06-first-order-deduction/02-fnd-exists.md
source_hash: "d513cfac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

“$P(x)$ özelliğini sağlayan bir $x$ vardır” önermesini ispatlamak için F1 bir nesne verir ve bu nesnenin özelliği sağladığını gösterir. Böyle bir önermeyi kullanmak için F1 “$P(c)$ özelliğini sağlayan bir $c$ elemanı olsun” der, $c$ hakkında akıl yürütür ve $c$'den söz etmeyen bir sonuca varır. ${\exists}\mathrm{I}$ kuralı ilk adımdır, ${\exists}\mathrm{E}$ kuralı ise ikinci adımdır.

::: definition def:fnd-exists-rules (Varlıksal niceleyici için kurallar)
$\varphi$ ve $\psi$ formül, $x$ bir değişken ve $t$ bir terim olsun.

1. ${\exists}\mathrm{I}$ kuralı, $\varphi$ içinde $x$ için yerine konabilir her $t$ terimi için $\varphi[t/x]$ formülünden $\exists x \, \varphi$ formülünü çıkarır.
2. ${\exists}\mathrm{E}$ kuralının iki öncülü $\exists x \, \varphi$ ve $\psi$, sonucu ise $\psi$'dir. İkinci öncülün türetiminde $n$ etiketli açık $\varphi$ varsayımlarını kapatır. Özdeğişkeni $x$'tir ve özdeğişken koşulu, $x$'in $\psi$'de ve $\psi$'nin türetiminin öbür hiçbir açık varsayımında serbest olmadığını söyler.

$$ \dfrac{\varphi[t/x]}{\exists x \, \varphi}\ {\exists}\mathrm{I} \qquad \dfrac{\exists x \, \varphi \quad \begin{matrix} [\varphi]^{n} \\ \vdots \\ \psi \end{matrix}}{\psi}\ {\exists}\mathrm{E}^{n} $$
:::

::: lean def:fnd-exists-rules
:::

${\exists}\mathrm{I}$ kuralı, @cor:fol-instance sonucundaki ikinci formülün bir kural olarak okunmuş hâlidir. $t$ terimi tanıktır. ${\exists}\mathrm{E}$ kuralında $x$ özdeğişkeni, F1'in $c$ adının rolünü oynar. $\varphi$ varsayımı $x$'in bir tanık olduğunu söyler. Koşul ise adın yeni olduğunu söyler: başka hiçbir açık varsayım $x$'ten söz etmez ve $\psi$ sonucu da ondan söz etmez. İlk öncül $\exists x \, \varphi$ ana öncüldür; bu öncülün türetiminde $x$'in serbest olduğu açık varsayımlar bulunabilir, koşul bunlara bakmaz.

@fig:fnd-exists-elim içindeki resim kuralı, ikinci öncülün türetiminin çevresinde bir kutuyla çizer. Kutunun içinde $x$ tanıktır ve $\varphi$'yi istediğimiz kadar kullanabiliriz. Kutunun dışında hiçbir şey $x$'in seçimine bağlı olamaz. Bu, @sec:pnd-checking kısmındaki satırlı düzenin kutusudur; özdeğişken kutunun üstüne yazılır.

::: figure fig:fnd-exists-elim {fig=f2-fnd-exists-elim width=0.95}
${\exists}\mathrm{E}$ kuralı, “$x$ bir tanık olsun” biçiminde. Üstte: @ex:fnd-exists-and örneğindeki türetim, ikinci öncülün türetiminin çevresinde bir kutuyla; $x$ özdeğişkeni yalnızca kutunun içinde, yani $[P(x) \wedge Q(x)]^1$ varsayımının yürürlükte olduğu yerde serbest olabilir. Altta: aynı ispat satırlarla; kutu “$x$, ... olan bir eleman olsun” ile açılır ve satır 6'dan önce kapanır.
:::

::: example ex:fnd-exists-and (İki kez kullanılan bir tanık)
$\exists x \, (P(x) \wedge Q(x)) \vdash \exists x \, P(x) \wedge \exists x \, Q(x)$:
$$ \dfrac{\exists x \, (P(x) \wedge Q(x)) \qquad \dfrac{\dfrac{\dfrac{[P(x) \wedge Q(x)]^1}{P(x)}\ {\wedge}\mathrm{E}}{\exists x \, P(x)}\ {\exists}\mathrm{I} \quad \dfrac{\dfrac{[P(x) \wedge Q(x)]^1}{Q(x)}\ {\wedge}\mathrm{E}}{\exists x \, Q(x)}\ {\exists}\mathrm{I}}{\exists x \, P(x) \wedge \exists x \, Q(x)}\ {\wedge}\mathrm{I}}{\exists x \, P(x) \wedge \exists x \, Q(x)}\ {\exists}\mathrm{E}^1 $$
${\exists}\mathrm{I}$ kuralının iki adımı da $x$ tanığını kullanır. ${\exists}\mathrm{E}$ kuralının koşulu sağlanır: $x$ sonuçta bağlıdır ve $P(x) \wedge Q(x)$ yapraklarının ikisi de kuralın kapattığı varsayımlardır.
:::

Karşıtı doğru değildir. $\exists x \, P(x)$ ve $\exists x \, Q(x)$ önermelerinden her biri için bir tanık alabiliriz, ama iki tanığın adları farklı olmalıdır. İkisi için de $x$ üzerinde ${\exists}\mathrm{E}$ kullanırsak, iç adımın türetiminde dış adımın açık $P(x)$ varsayımı bulunur ve iç adımın koşulu sağlanmaz. Evreni $\{0, 1\}$, $P = \{0\}$ ve $Q = \{1\}$ olan yapı, hiçbir türetimin var olamayacağını gösterir: bu yapı $\exists x \, P(x) \wedge \exists x \, Q(x)$ cümlesini sağlar, $\exists x \, (P(x) \wedge Q(x))$ cümlesini sağlamaz.

::: example ex:fnd-exists-faulty (Tanık dışarı kaçamaz)
$$ \dfrac{\exists x \, P(x) \qquad [P(x)]^1}{P(x)}\ {\exists}\mathrm{E}^1 $$
ağacı bir türetim değildir, çünkü $x$ sonuçta serbesttir. Türetim olsaydı, $x$ açık $\exists x \, P(x)$ varsayımında serbest olmadığı için ${\forall}\mathrm{I}$ kuralı $\exists x \, P(x) \vdash \forall x \, P(x)$ sonucunu verirdi. $\{0, 1\}$ evrenli ve $P = \{0\}$ olan yapıda bu, doğru bir cümleden yanlış bir cümle çıkarmak olurdu.
:::

Bir yapının evreni boş değildir ve kurallar bununla uyumludur. $\forall x \, P(x)$ önermesinden, $x$ terimiyle ${\forall}\mathrm{E}$ kuralı $P(x)$ verir ve $x$ terimiyle ${\exists}\mathrm{I}$ kuralı $\exists x \, P(x)$ verir. Böylece $\forall x \, P(x) \vdash \exists x \, P(x)$ olur ve türetim $x$ değişkenini bir eleman olarak kullanır. Bölüm 5'in dışarıda bıraktığı boş evrende varsayım doğru, sonuç yanlış olurdu.

::: check chk:fnd-exists
1. $R(c, c) \vdash \exists x \, R(x, c)$ ve $R(c, c) \vdash \exists x \, R(x, x)$ türetimlerini yapın. ${\exists}\mathrm{I}$ kuralının her adımı için $\varphi$ formülünü ve $t$ terimini verin.
2. $\exists x \, \forall y \, R(x, y) \vdash \exists x \, R(x, x)$ türetimini yapın ve ${\exists}\mathrm{E}$ kuralının koşulunu kontrol edin.
3. @ex:fnd-exists-and örneğinde, kapatılan iki varsayımda ve ${\exists}\mathrm{I}$ adımlarının üstündeki formüllerde $x$ yerine $z$ yazın. Sonuç bir türetim midir?
:::
