---
title: Sağlamlık
source: content/F2-logic/06-first-order-deduction/05-fnd-soundness.md
source_hash: "334cfc2d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün kuralları doğruluğu koruyacak biçimde seçildi. Bu kısım bunu ispatlar. İspat, doğruluk atamaları yerine yapılar ve atamalarla yazılmış @thm:psc-soundness ispatıdır; buna her yeni kural için bir durum eklenir. ${\forall}\mathrm{I}$ ve ${\exists}\mathrm{E}$ durumları, özdeğişken koşulunun ne işe yaradığını gösterir.

::: theorem thm:fnd-soundness (Birinci mertebeden mantık için sağlamlık)
Birinci mertebeden bir dilin her $\Gamma$ formül kümesi ve her $\varphi$ formülü için: $\Gamma \vdash \varphi$ ise $\Gamma \models \varphi$.
:::

Bu teoreme **birinci mertebeden mantık için sağlamlık teoremi** (soundness theorem for first-order logic) denir. $\models$ bağıntısı @def:fol-consequence tanımındaki bağıntıdır: $\Gamma$'nın bütün formüllerini sağlayan her yapı ve her atama $\varphi$'yi de sağlar. Bir $T$ cümle kümesi ve bir $\sigma$ cümlesi için teorem, $T \vdash \sigma$ ise $T$'nin her modelinin $\sigma$'nın da modeli olduğunu söyler.

::: proof
Bir $D$ türetimi için $\mathrm{Open}(D)$, onun açık varsayımlarının kümesi olsun. Daha güçlü bir iddiayı, sonucu $\varphi$ olan her birinci mertebeden $D$ türetimi için $\mathrm{Open}(D) \models \varphi$ olduğunu, türetimler üzerinde tümevarımla (@lem:pnd-induction-derivations) ispatlarız. O zaman $\Gamma \vdash \varphi$, $\mathrm{Open}(D) \subseteq \Gamma$ olan bir türetim verir ve $\Gamma \models \varphi$ sonucu çıkar.

$\mathrm{Open}(D)$'nin her formülünü sağlayan bir $\mathfrak{A}$ yapısı ve bir $s$ ataması seçin. Bir $\varphi$ varsayımı $D$ içinde açık olduğundan sağlanır. Bölüm 3'ün kuralları için durumlar, “$v$ altındaki değer $1$'dir” yerine “$\mathfrak{A}$ ve $s$ sağlar” yazılarak @thm:psc-soundness ispatındaki durumlardır. Yeni durumlar şunlardır.

${\forall}\mathrm{E}$ ve ${\exists}\mathrm{I}$. Bu kurallar, kural olarak okunan @cor:fol-instance sonucunun iki parçasıdır. ${\forall}\mathrm{E}$ için tümevarım hipotezi $\mathfrak{A} \models \forall x \, \varphi [s]$ verir ve birinci parça $\mathfrak{A} \models \varphi[t/x] [s]$ verir. ${\exists}\mathrm{I}$ durumu ikinci parçayı aynı biçimde kullanır.

${\forall}\mathrm{I}$. $D$, $\varphi$'nin bir $D'$ türetiminden ${\forall}\mathrm{I}$ ile bitsin, böylece $\mathrm{Open}(D) = \mathrm{Open}(D')$ olur. $a \in A$ olsun. Özdeğişken koşulu gereğince $x$, hiçbir $\gamma \in \mathrm{Open}(D')$ içinde serbest değildir, bu yüzden $s$ ve $s(x \mid a)$, $\operatorname{FV}(\gamma)$ üzerinde aynıdır ve @thm:fol-coincidence $\mathfrak{A} \models \gamma [s(x \mid a)]$ verir. $D'$ için tümevarım hipotezi, $s(x \mid a)$ atamasıyla $\mathfrak{A} \models \varphi [s(x \mid a)]$ verir. Bu her $a$ için doğrudur, dolayısıyla $\mathfrak{A} \models \forall x \, \varphi [s]$. @fig:fnd-soundness-step içindeki resim bu adımı gösterir.

${\exists}\mathrm{E}$. $D$, $\exists x \, \varphi$'nin bir $D_1$ türetiminden ve adımın $\varphi$'yi kapattığı, $\psi$'nin bir $D_2$ türetiminden ${\exists}\mathrm{E}$ ile bitsin. $D_1$ için tümevarım hipotezine göre $\mathfrak{A} \models \exists x \, \varphi [s]$, dolayısıyla bir $a \in A$ için $\mathfrak{A} \models \varphi [s(x \mid a)]$. $D_2$'nin öbür her $\gamma$ açık varsayımı $D$ içinde de açıktır ve $x$ onda serbest değildir, bu yüzden @thm:fol-coincidence $\mathfrak{A} \models \gamma [s(x \mid a)]$ verir. $D_2$ için tümevarım hipotezi, $s(x \mid a)$ atamasıyla $\mathfrak{A} \models \psi [s(x \mid a)]$ verir. $x$, $\psi$ içinde serbest olmadığından @thm:fol-coincidence $\mathfrak{A} \models \psi [s]$ verir.

${=}\mathrm{I}$. $t^{\mathfrak{A}}[s] = t^{\mathfrak{A}}[s]$, dolayısıyla $\mathfrak{A} \models t = t \, [s]$.

${=}\mathrm{E}$. Tümevarım hipotezi $\mathfrak{A} \models t = u \, [s]$ ve $\mathfrak{A} \models \varphi[t/x] [s]$ verir. $b = t^{\mathfrak{A}}[s]$ olsun, bu aynı zamanda $u^{\mathfrak{A}}[s]$ değeridir. @thm:fol-substitution iki kez kullanılarak
$$ \mathfrak{A} \models \varphi[t/x] [s] \iff \mathfrak{A} \models \varphi [s(x \mid b)] \iff \mathfrak{A} \models \varphi[u/x] [s] . $$
Böylece $\mathfrak{A} \models \varphi[u/x] [s]$ olur.
:::

::: lean thm:fnd-soundness
:::

::: figure fig:fnd-soundness-step {fig=f2-fnd-soundness-step width=0.9}
@thm:fnd-soundness ispatında ${\forall}\mathrm{I}$ durumu. Solda: $\Gamma$ açık varsayımlarıyla $\varphi$'den $\forall x \, \varphi$'ye geçen adım ve altında özdeğişken koşulu. Sağda: $s$ ataması $\Gamma$'yı sağlar. $x$, $\Gamma$ içinde serbest olmadığından $s(x \mid a)$ da sağlar (çakışma). Tümevarım hipotezi her $a$ için $\varphi$'yi $s(x \mid a)$ altında verir ve $\forall$ için olan madde $\forall x \, \varphi$'yi $s$ altında verir.
:::

Özdeğişkenli iki durum koşul olmadan bozulur. Olması gereken de budur, çünkü @fig:fnd-faulty-forall içindeki resim ve @ex:fnd-exists-faulty örneği yanlış sonuçlar verir. ${\forall}\mathrm{I}$ durumunda, $x$'in serbest olduğu açık bir $\gamma$ varsayımı $s$ altında doğru, $s(x \mid a)$ altında yanlış olabilir. O zaman tümevarım hipotezi $s(x \mid a)$ hakkında hiçbir şey söylemez. ${\exists}\mathrm{E}$ durumunda $\psi$ sonucu, tek bir $a$ tanığı için $s(x \mid a)$ altında doğrudur. $x$, $\psi$ içinde serbestse bu, $s$ hakkında hiçbir şey söylemez.

## Bir türetimin olmadığının ispatları

Sağlamlık, bütün türetimler hakkındaki bir soruyu tek bir yapı hakkındaki bir soruya çevirir.

::: corollary cor:fnd-countermodel (Karşı modeller)
Bir $\mathfrak{A}$ yapısı ve bir $s$ ataması $\Gamma$'nın her formülünü sağlıyor ve $\varphi$'yi sağlamıyorsa $\Gamma \nvdash \varphi$. Özel olarak $\nvdash \bot$.
:::

::: proof
$\Gamma \vdash \varphi$ olsaydı @thm:fnd-soundness gereğince $\Gamma \models \varphi$ olurdu ve $\mathfrak{A}$ ile $s$, $\varphi$'yi sağlardı. $\nvdash \bot$ için herhangi bir yapıyı ve herhangi bir atamayı alın.
:::

::: lean cor:fnd-countermodel
:::

Bu bölümün örnekleri üç kullanım verir. Birincisi, $P(x) \nvdash \forall x \, P(x)$: @fig:fnd-faulty-forall içindeki resimde verilen yapıda $s(x) = 0$ ile varsayım doğru, sonuç yanlıştır. İkincisi, $\exists x \, P(x) \wedge \exists x \, Q(x) \nvdash \exists x \, (P(x) \wedge Q(x))$; bunu @sec:fnd-exists kısmındaki $P = \{0\}$ ve $Q = \{1\}$ yapısı gösterir. Üçüncüsü, $\forall y \, \exists x \, R(x, y) \nvdash \exists x \, \forall y \, R(x, y)$; bunu @fig:fnd-exchange içindeki resim gösterir. Her durumda, bir türetim aramanın sonuçsuz kalması yalnızca bir ipucudur, ispat ise karşı modeldir.

@thm:fnd-soundness teoreminin karşıtı, Bölüm 7'nin konusu olan Gödel'in tamlık teoremidir: $\Gamma \models \varphi$ ise $\Gamma \vdash \varphi$. Bununla, bir formülün ya bir türetimi ya da bir karşı modeli vardır. Önerme mantığındaki durumun aksine, hangisinin olduğuna karar veren bir algoritma yoktur ve yalnızca türetimler bir program tarafından listelenebilir.

::: check chk:fnd-soundness
1. @ex:fnd-exists-faulty örneğindeki ağaç için ${\exists}\mathrm{E}$ durumunun hangi adımı bozulur?
2. $\exists x \, P(x) \nvdash P(x)$ olduğunu gösteren bir yapı ve bir atama verin.
3. ${=}\mathrm{E}$ durumunda $t$ ve $u$ neden $\varphi$ içinde $x$ için yerine konabilir olmalıdır?
:::
