---
title: Yansıma ilkesi
source: content/F3-set-theory/10-cumulative-hierarchy/06-cum-reflection.md
source_hash: "42cd513a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 10.5'teki argüman gereğince ZFC, tutarsız olmadıkça, bir $V_\alpha$ aşamasının ZFC'nin tamamının bir modeli olduğunu ispatlayamaz. Ama $V$ içinde doğru olan her bir önerme birçok aşamada doğrudur. Buna **yansıma ilkesi** (reflection principle) denir ve şimdi onu kesin hâle getiriyoruz.

::: definition def:cum-reflects (Bir sınıf bir formülü yansıtır)
$M$ bir sınıf ve $\varphi(x_1, \dots, x_n)$ bir formül olsun. Her $a_1, \dots, a_n \in M$ için
$$
\varphi^M(a_1, \dots, a_n) \iff \varphi(a_1, \dots, a_n) .
$$ {#eq:cum-reflects}
ise $M$ sınıfı $\varphi$ formülünü *yansıtır*.
:::

Demek ki $M$, parametrelerin $M$ içindeki her seçimi için $\varphi$ formülünün $M$ içindeki doğruluk değeri $V$ içindekiyle aynı olduğunda $\varphi$ formülünü yansıtır. Geçişken bir sınıf, bütün niceleyicileri $\exists y \in x$ gibi sınırlı olan her formülü yansıtır. Örneğin her $V_\alpha$, “$x \subseteq y$” ve “$x$ geçişkendir” formüllerini yansıtır. $V_{\omega + 1}$ aşaması “$x$ kümesinin kuvvet kümesi vardır” formülünü yansıtmaz: bu formül $V$ içinde $\omega$ için doğrudur, ama $\mathcal{P}(\omega)$ kümesi $V_{\omega + 1}$ içinde değildir.

::: theorem thm:cum-reflection (Yansıma ilkesi)
$\varphi_1, \dots, \varphi_k$ formüller olsun. Her $\beta$ ordinali için, $V_\alpha$ aşamasının her $\varphi_i$ formülünü yansıttığı bir $\alpha > \beta$ limit ordinali vardır.
:::

Bu bir şemadır: formüllerin her sonlu listesi için ZF'nin bir teoremi. Bütün formüller hakkında tek bir önerme değildir ve @cor:cum-not-finite bunun tek bir önerme olamayacağını gösterir.

::: proof
Listeye $\varphi_i$ formüllerinin bütün alt formüllerini ekleyebiliriz ve $\forall$ niceleyicisini $\neg \exists \neg$ olarak yazabiliriz. Böylece liste alt formüller altında kapalıdır ve tek niceleyicisi $\exists$ olur.

Listedeki her $\exists y\, \psi(\bar x, y)$ formülü ve her $\bar x$ demeti için $f_\psi(\bar x)$, şu özelliğe sahip en küçük $\gamma$ ordinali olsun: bir $y$ için $\psi(\bar x, y)$ doğruysa, $V_\gamma$ içinde de böyle bir $y$ vardır. Bu ordinal @thm:cum-foundation-hierarchy gereğince vardır. Bir $\delta$ ordinali için $g(\delta)$, $\delta$'dan büyük olan ve listedeki her $\psi$ ile $V_\delta$ içindeki her $\bar x$ demeti için $f_\psi(\bar x)$'ten de büyük olan en küçük ordinal olsun. $V_\delta$ bir küme olduğu için bu ordinal değiştirme gereğince vardır. $\beta_0 = \beta$ ve $\beta_{m+1} = g(\beta_m)$ olsun, $\alpha = \sup_m \beta_m$ alalım. O zaman $\alpha > \beta$ bir limit ordinaldir.

$V_\alpha$ aşaması şu kapanma özelliğine sahiptir: $\bar x \in V_\alpha$ ise ve bir $y$ için $\psi(\bar x, y)$ doğruysa, $V_\alpha$ içinde de böyle bir $y$ vardır. Gerçekten de $\bar x$ bir $V_{\beta_m}$ içindedir ve bir tanık $V_{\beta_{m+1}} \subseteq V_\alpha$ içindedir.

Şimdi @eq:cum-reflects eşdeğerliğini listenin formülleri üzerinde tümevarımla ispatlayalım. Atomik formüller $V_\alpha$ içinde ve $V$ içinde aynı anlama gelir. $\neg$ ve $\wedge$ adımları doğrudan çıkar. $\varphi = \exists y\, \psi$ olsun ve $\bar x \in V_\alpha$ alalım. $\varphi^{V_\alpha}(\bar x)$ doğruysa, bir $y \in V_\alpha$ için $\psi^{V_\alpha}(\bar x, y)$ doğrudur. Tümevarımla $\psi(\bar x, y)$ ve dolayısıyla $\varphi(\bar x)$ doğrudur. $\varphi(\bar x)$ doğruysa, kapanma özelliği gereğince bir $y \in V_\alpha$ için $\psi(\bar x, y)$ doğrudur. Tümevarımla $\psi^{V_\alpha}(\bar x, y)$ ve dolayısıyla $\varphi^{V_\alpha}(\bar x)$ doğrudur.
:::

İspat birden çok $\alpha$ verir. Her $\delta < \alpha$ için $g(\delta) < \alpha$ olan her limit $\alpha$ kapanma özelliğine sahiptir. Bu $\alpha$ ordinalleri, Bölüm 9'daki club'lar gibi, ordinaller içinde kapalı ve sınırsız bir sınıf oluşturur. @fig:cum-reflection böyle bir aşamalar club'ını gösteriyor.

::: figure fig:cum-reflection {fig=f3-cum-reflection width=0.85}
Bir aşamalar club'ında yansıtılan bir $\varphi$ formülü. Ordinaller sağa doğru ilerler. İspattaki her $\beta_0 < \beta_1 < \beta_2 < \dots$ dizisi renkli gösterilen bir $\alpha$ limitine tırmanır ve $V_\alpha$, $\varphi$ formülünü yansıtır. Bu tür aşamaların limitleri de $\varphi$ formülünü yansıtır.
:::

::: corollary cor:cum-not-finite (ZFC'nin sonlu aksiyom kümesi yoktur)
ZFC tutarlıysa, ZFC'nin teoremlerinden oluşan hiçbir sonlu liste ZFC'nin bütün aksiyomlarını ispatlamaz.
:::

::: proof
$\sigma$, ZFC'nin teoremlerinden oluşan sonlu bir listenin tümel evetlemesi olsun ve $\sigma$ ZFC'nin her aksiyomunu ispatlasın. @thm:cum-reflection teoremini $\sigma$ için uygulayalım: ZFC, bir $V_\alpha$ aşamasının $\sigma$ formülünü yansıttığını ispatlar. $\sigma$ doğru olduğu için ZFC, $\sigma$ formülünün $V_\alpha$ içinde doğru olduğunu ispatlar. $\sigma$ için bir model ZFC için de bir modeldir ve ZFC bu olguyu ispatlar. Demek ki ZFC, $V_\alpha$ kümesinin ZFC'nin bir modeli olduğunu ve dolayısıyla ZFC'nin tutarlı olduğunu ispatlar. @thm:inc-second gereğince ZFC tutarsızdır.
:::

Demek ki ayırma ve değiştirme aksiyom şemaları, kendi örneklerinden sonlu sayıda olanlarla değiştirilemez.

::: check chk:cum-reflection
1. $V_\omega$ aşaması “$x$ kümesinin bir elemanı vardır” formülünü yansıtır mı? “Bir sonsuz küme vardır” formülünü yansıtır mı?
2. $\varphi$, “her $x$ için $x$ kümesinin kuvvet kümesi vardır” olsun. $\varphi$, $V_{\omega + \omega}$ içinde doğru mudur? $V_{\omega + \omega}$ aşaması $\varphi$ formülünü yansıtır mı?
3. @cor:cum-not-finite sonucunun ispatı, ZFC'nin ZFC'nin tutarlılığını ispatladığını neden göstermez?
:::
