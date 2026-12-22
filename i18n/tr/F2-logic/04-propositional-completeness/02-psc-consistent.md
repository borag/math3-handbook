---
title: Tutarlı kümeler
source: content/F2-logic/04-propositional-completeness/02-psc-consistent.md
source_hash: "1bb23db3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tamlık şunu söyler: $\Gamma \models \varphi$ ise $\Gamma \vdash \varphi$. Biz bunun karşıt tersini ispatlarız. $\Gamma \nvdash \varphi$ ise $\Gamma$'yı sağlayan ama $\varphi$'yi sağlamayan bir atama bulmalıyız, yani $\Gamma \cup \{\neg \varphi\}$ kümesini sağlayan bir atama. Bu kısım, $\Gamma \nvdash \varphi$ hipotezini $\Gamma \cup \{\neg \varphi\}$ kümesinin bir özelliğine, yani tutarlı olma özelliğine dönüştürür.

## Tutarlılık

::: definition def:psc-consistent (Tutarlı küme)
$\Gamma \nvdash \bot$ olan $\Gamma$ formül kümesine **tutarlı küme** (consistent set) denir. $\Gamma \vdash \bot$ olan bir $\Gamma$ kümesi tutarsızdır.
:::

::: lean def:psc-consistent
:::

Tutarlılık türetimlerin bir özelliğidir, sağlanabilirlik (@def:plf-satisfiable) ise atamaların bir özelliğidir. $\{p, p \to q, \neg q\}$ kümesi tutarsızdır: ${\to}\mathrm{E}$ ilk iki formülden $q$ verir ve ${\to}\mathrm{E}$, $\neg q = q \to \bot$ ile birlikte $\bot$ verir. Boş küme tutarlıdır, çünkü $\bot$ her atama altında $0$ değerini alır ve sağlamlık $\nvdash \bot$ sonucunu verir. Sıradaki önerme, tutarlılığı türetilebilirlikle bağlayan olguları bir araya getirir.

::: proposition prop:psc-consistent-iff (Tutarlılık ve türetilebilirlik)
Her $\Gamma$ formül kümesi ve her $\varphi$ formülü için:

1. ancak ve ancak her $\psi$ formülü için $\Gamma \vdash \psi$ ise $\Gamma$ tutarsızdır;
2. ancak ve ancak $\Gamma \cup \{\neg \varphi\}$ tutarlı ise $\Gamma \nvdash \varphi$ olur;
3. ancak ve ancak $\Gamma \vdash \neg \varphi$ ise $\Gamma \cup \{\varphi\}$ tutarsızdır;
4. ancak ve ancak $\Gamma$'nın her sonlu alt kümesi tutarlı ise $\Gamma$ tutarlıdır.
:::

::: proof
1. $\Gamma \vdash \bot$ ise ${\bot}\mathrm{E}$ her $\psi$ için $\Gamma \vdash \psi$ verir. Karşıtı $\psi = \bot$ durumudur.
2. $\Gamma \cup \{\neg \varphi\} \vdash \bot$ olsun. @prop:pnd-move-assumption ispatındaki gibi, açık $\neg \varphi$ yapraklarına yeni bir $n$ etiketi verin ve $\mathrm{RAA}^n$ uygulayın: bu, $\Gamma \vdash \varphi$ verir. Tersine, $\Gamma \vdash \varphi$ olsun. $\varphi$'nin bir türetiminden ve $\varphi \to \bot$ olan $\neg \varphi$ yaprağından ${\to}\mathrm{E}$ kuralı $\bot$ verir. Yani $\Gamma \cup \{\neg \varphi\} \vdash \bot$.
3. @prop:pnd-move-assumption gereğince, ancak ve ancak $\Gamma \vdash \varphi \to \bot$ ise $\Gamma \cup \{\varphi\} \vdash \bot$ olur ve $\varphi \to \bot$ formülü $\neg \varphi$'dir.
4. $\Gamma \vdash \bot$ ise @prop:pnd-finite-assumptions gereğince sonlu bir $\Gamma_0 \subseteq \Gamma$ için $\Gamma_0 \vdash \bot$ olur. Tersine, sonlu bir alt küme $\bot$ türetirse zayıflatma (@prop:pnd-weakening) ile $\Gamma$ da türetir.
:::

::: lean prop:psc-consistent-iff
:::

2\. madde, tamlık ispatında RAA kuralının devreye girdiği tek yerdir. Bu kural çelişkiyle ispatın biçimsel hâlidir: $\varphi$'yi türetmek için $\neg \varphi$'nin $\bot$'a götürdüğünü gösterin. RAA olmadan 2. madde çöker ve $0$ ile $1$ değerleri için tamlık da çöker. @prop:psc-peirce-not-intuitionistic gereğince $p \vee \neg p$ totolojisinin sezgici bir türetimi yoktur.

## Sağlanabilir ve tutarlı

::: corollary cor:psc-satisfiable-consistent (Sağlanabilir kümeler tutarlıdır)
Sağlanabilir her formül kümesi tutarlıdır.
:::

::: proof
$v$, $\Gamma$'yı sağlasın. $\Gamma \vdash \bot$ ise @thm:psc-soundness gereğince $\Gamma \models \bot$ olur, yani $\overline{v}(\bot) = 1$. Oysa $\overline{v}(\bot) = 0$.
:::

::: lean cor:psc-satisfiable-consistent
:::

Buna göre $\{p_n \to p_{n + 1} : n \in \mathbb{N}\}$ kümesi tutarlıdır: her değişkene $1$ değerini veren atama onu sağlar. Burada sonsuz küme bir sorun çıkarmaz, çünkü tek bir atama bütün formüllerini halleder. @cor:psc-satisfiable-consistent sonucunun karşıtı zor yöndür ve tamlığın özüdür.

::: proposition prop:psc-completeness-form (Tamlığın iki biçimi)
Her tutarlı formül kümesinin sağlanabilir olduğunu varsayalım. O zaman her $\Gamma$ kümesi ve her $\varphi$ formülü için $\Gamma \models \varphi$ ise $\Gamma \vdash \varphi$ olur.
:::

::: proof
$\Gamma \nvdash \varphi$ olsun. @prop:psc-consistent-iff önermesinin 2. maddesi gereğince $\Gamma \cup \{\neg \varphi\}$ tutarlıdır, dolayısıyla hipotez gereğince bir $v$ onu sağlar. Bu $v$, $\Gamma$'yı sağlar ve $\varphi$'ye $0$ değerini verir, yani $\Gamma \not\models \varphi$.
:::

::: lean prop:psc-completeness-form
:::

Tamlık ispatının geri kalanı, tutarlı bir $\Gamma$ kümesi için onu sağlayan bir atama kurar. Bir atama her değişkene karar verir, dolayısıyla her formüle de karar verir: her $\varphi$ için $\varphi$'yi ya da $\neg \varphi$'yi doğru yapar. Tutarlı bir küme hiçbir şeye karar vermek zorunda değildir. $\{p \vee q\}$ kümesi tutarlıdır ama ne $p$ ne de $\neg p$ içerir ve bunlardan hiçbirini türetmez. Sıradaki kısım, tutarlı bir kümeyi her formüle karar verene kadar genişletir ve atama bundan sonra okunabilir.

::: check chk:psc-consistent
1. $\{p \to q, q \to r, p, \neg r\}$ kümesi tutarlı mıdır? Bir türetim ya da bir atama verin.
2. $\Gamma$ tutarlı olduğunda $\Gamma \cup \{\varphi\}$ ve $\Gamma \cup \{\neg \varphi\}$ kümelerinin ikisinin birden tutarsız olamayacağını gösterin.
3. $\Gamma = \{p_0\} \cup \{p_n \to p_{n + 1} : n \in \mathbb{N}\}$ olsun. $\Gamma$'nın hangi sonlu alt kümesi $p_3$'ü türetir?
:::
