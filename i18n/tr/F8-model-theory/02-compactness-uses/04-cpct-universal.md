---
title: Alt yapılar ve evrensel cümleler
source: content/F8-model-theory/02-compactness-uses/04-cpct-universal.md
source_hash: "78487138"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tam sayılar rasyonel sayılar cisminin içindedir. Bir cisim değildirler, çünkü $2$'nin tersi yoktur. Ama her cisimde olduğu gibi, $0$'dan farklı iki tam sayının çarpımı $0$ değildir. Bir yapının hangi özellikleri alt yapılarına geçer?

## Bir alt yapı neyi korur

Bir evrensel cümle, $x$ boş da olabilen bir değişkenler sıralısı ve $\theta$ niceleyicisiz olmak üzere $\forall x \, \theta(x)$ biçimindedir. $\mathfrak{N}$ içinde doğruysa ve $\mathfrak{M} \subseteq \mathfrak{N}$ ise $\mathfrak{M}$ içinde de doğrudur (@exr:fol-universal-substructure). Bir $\varphi(x) = \forall y \, \theta(x, y)$ *evrensel formülü* aynı biçimde davranır: $\mathfrak{M} \subseteq \mathfrak{N}$, $a$ sıralısı $M$ içinde ve $\mathfrak{N} \models \varphi(a)$ ise $\mathfrak{M} \models \varphi(a)$ olur. Onu $\mathfrak{M}$ içinde çürüten bir eleman $\mathfrak{N}$ içinde de bulunur. Bir elemanın varlığını isteyen bir cümle ise, @fig:cpct-universal içinde görüldüğü gibi, alt yapıda yanlış olabilir.

::: figure fig:cpct-universal {fig=f8-cpct-universal width=0.9}
$(\mathbb{Q}, +, -, 0)$'ın bir alt yapısı olarak tam sayılar. Üç tam sayı ve aralarındaki $1 + 2 = 3$ bağıntısı iki yapıda da aynıdır. $y + y = 1$'in $\frac{1}{2}$ çözümü $\mathbb{Z}$'nin dışındadır. Resim, sonsuz sayıdaki noktanın birkaçını gösterir.
:::

::: definition def:cpct-universal-theory (Evrensel teori)
Modelleri en az bir evrensel cümleler kümesinin modelleriyle aynı olan bir teoriye **evrensel teori** (universal theory) denir. Bir $T$ teorisi için $T_\forall$, $T \models \sigma$ olan bütün $\sigma$ evrensel cümlelerinin kümesi olsun.
:::

Örneğin doğrusal sıralamaların teorisi evrenseldir, $\operatorname{DLO}$ ise değildir, çünkü sıralamasıyla $\mathbb{Z}$, $\mathbb{Q}$'nun bir alt yapısıdır. İki evrensel cümle birlikte tek bir evrensel cümleye denktir: değişkenleri yeniden adlandırın ve bütün niceleyicileri başa yazın.

::: theorem thm:cpct-universal-part (Evrensel kısmın modelleri)
$T$ bir $\mathcal{L}$-teorisi olsun. Bir $\mathfrak{M}$ $\mathcal{L}$-yapısı ancak ve ancak $T$'nin bir modelinin bir alt yapısıysa $T_\forall$'un bir modelidir.
:::

::: proof
$T$'nin bir modelinin bir alt yapısı, $T$'den çıkan bütün evrensel cümleleri sağlar. Tersine, $\mathfrak{M}$, $T_\forall$'un bir modeli olsun.

*Adım 1, yeni semboller.* Her $m \in M$ için bir $c_m$ sabiti alın.

*Adım 2, cümleler.* @def:mstr-diagrams tanımındaki atomik diyagramla $\Sigma = T \cup \operatorname{Diag}(\mathfrak{M})$ olsun.

*Adım 3, sonlu bir parça.* Diyagramdan gelen sonlu sayıda cümlenin tümel evetlemesi, $m$, $M$'nin farklı elemanlarının bir sıralısı ve $\theta(x)$ niceleyicisiz olmak üzere $\theta(c_m)$ biçimindedir. $\mathfrak{M} \models \theta(m)$ olur.

*Adım 4, sonlu parçanın bir modeli.* $T \cup \{\theta(c_m)\}$'nin bir modeli olduğunu öne sürüyoruz. Olmasaydı $T \models \neg \theta(c_m)$, dolayısıyla @lem:mstr-new-constants gereğince $T \models \forall x \, \neg \theta(x)$ olurdu. Bu cümle $T_\forall$ içindedir. Demek ki $\mathfrak{M}$ içinde doğrudur; bu $\mathfrak{M} \models \theta(m)$ ile çelişir.

Kompaktlık gereğince $\Sigma$'nın bir modeli vardır. @prop:mstr-diagram gereğince bunun $\mathcal{L}$'ye indirgemesi, elemanlar yeniden adlandırıldıktan sonra, $\mathfrak{M}$'nin bir genişlemesidir ve $T$'nin bir modelidir.
:::

::: example ex:cpct-domains (Tamlık bölgeleri ve cisimler)
$\{+, -, \cdot, 0, 1\}$ dilini ve cisimlerin $T$ teorisini alın. $\forall x \, \exists y \, (x = 0 \vee x \cdot y = 1)$ aksiyomu evrensel değildir. Bir cismin bir alt yapısı $0$ ve $1$'i içerir ve $+$, $-$ ve $\cdot$ altında kapalıdır; demek ki bir alt halkadır ve bir tamlık bölgesidir. Her tamlık bölgesi, kesirler cisminin bir alt halkasıdır (@thm:idom-fraction-field). Demek ki $T_\forall$'un modelleri tamlık bölgeleridir. Değişmeli halkaların aksiyomları, $0 \neq 1$ ve $\forall x \, \forall y \, (x \cdot y = 0 \to x = 0 \vee y = 0)$ evrenseldir ve modelleri aynıdır. Dolayısıyla bütün cisimlerde doğru olan bir evrensel cümle bölme kullanılmadan ispatlanabilir. Bu aksiyomlardan çıkar.
:::

::: example ex:cpct-substructures-q (Rasyonel sayıların alt yapıları)
$\{+, -, 0\}$ dilinde $(\mathbb{Q}, +, -, 0)$'ın alt yapıları alt gruplardır. $-$ sembolü olmasaydı $\mathbb{N}$ de bir alt yapı olurdu. $\mathbb{Z}$ ve $\{k / 2^n : k \in \mathbb{Z}, n \in \mathbb{N}\}$ alt grupları, $\mathbb{Q}$ içinde doğru olan $\forall x \, \exists y \, (y + y + y = x)$ cümlesini sağlamaz. Demek ki $(\mathbb{Q}, +, -, 0)$'ın $T$ teorisi evrensel değildir. Hangi gruplar $T_\forall$'u sağlar?

*$T_\forall$'un modelleri tam olarak burulmasız değişmeli gruplardır.* Değişmeli grupların aksiyomları ve $n \geq 1$ için $\forall x \, (nx = 0 \to x = 0)$ cümleleri evrenseldir ve $\mathbb{Q}$ içinde doğrudur. Tersine, $A$ burulmasız değişmeli bir grup ve $\forall x \, \theta(x)$, $A$ içinde yanlış olan bir evrensel cümle olsun; diyelim $A \models \neg \theta(a)$. Bu cümle, $a$'nın elemanlarının ürettiği $H$ alt grubunda da yanlıştır. @cor:fab-torsion-free gereğince $H$, bir $n$ için $\mathbb{Z}^n$'ye izomorftur ve $\mathbb{Z}^n \subseteq \mathbb{Q}^{n + 1}$. Demek ki cümle $\mathbb{Q}^{n + 1}$ içinde yanlıştır. $\mathbb{Q}$ üzerinde $0$'dan farklı vektör uzayları aynı cümleleri sağlar (@prop:mstr-spectra). Demek ki $\mathbb{Q}$ içinde yanlıştır ve $T_\forall$ içinde değildir.
:::

## Karşıtı

Evrensel bir teorinin alt yapılara geçtiğini biliyoruz. Şimdi bu özelliğin aksiyomların biçimini belirlediğini gösteriyoruz.

::: theorem thm:cpct-los-tarski (Łoś ve Tarski)
$T$ bir $\mathcal{L}$-teorisi olsun.

1. $T$ ancak ve ancak $T$'nin her modelinin her alt yapısı $T$'nin bir modeliyse evrenseldir.
2. $\varphi(x)$ bir $\mathcal{L}$-formülü olsun. Şunlar denktir. (a) $\mathfrak{M} \subseteq \mathfrak{N}$, $T$'nin modelleri ve $a$, $M$ içinde $\mathfrak{N} \models \varphi(a)$ olan bir sıralıysa $\mathfrak{M} \models \varphi(a)$ olur. (b) $T \models \forall x \, (\varphi(x) \leftrightarrow \psi(x))$ olan bir $\psi(x)$ evrensel formülü vardır.
:::

::: proof
1. Bir yön biliniyor. $T$'nin modelleri alt yapılar altında kapalı olsun. $T_\forall$'un her modeli, @thm:cpct-universal-part gereğince $T$'nin bir modelinin bir alt yapısıdır, dolayısıyla $T$'nin bir modelidir. $T$'nin her modeli $T_\forall$'un bir modelidir. Demek ki $T$'nin modelleri $T_\forall$'unkilerle aynıdır.
2. (b)'den (a) çıkar, çünkü denklik iki modelde de geçerlidir. (a)'yı varsayalım. $c$, $x$ için yeni sabitlerin bir sıralısı olsun. $\Gamma$, $T \models \forall x \, (\varphi(x) \to \psi(x))$ olan evrensel $\psi(x)$ $\mathcal{L}$-formülleri için $\psi(c)$ cümlelerinin kümesi olsun. @lem:mstr-new-constants gereğince $\Gamma$, $c$'nin bulunduğu dildeki $T \cup \{\varphi(c)\}$ teorisinin evrensel kısmıdır.

   $T \cup \Gamma \models \varphi(c)$ olduğunu öne sürüyoruz. $\mathfrak{M}$, $T$'nin bir modeli olsun ve $a$, $M$ içinde, $c$'nin değeri $a$ iken $\Gamma$ doğru olacak biçimde bir sıralı olsun. @thm:cpct-universal-part gereğince $T$'nin bir modeli olan ve $\mathfrak{N} \models \varphi(a)$ koşulunu sağlayan bir $\mathfrak{N} \supseteq \mathfrak{M}$ genişlemesi vardır. O zaman (a), $\mathfrak{M} \models \varphi(a)$ verir.

   Kompaktlık gereğince (@cor:lsk-compactness-consequence) $\Gamma$ içinde, $T$ ile birlikte $\varphi(c)$'yi gerektiren $\psi_1(c), \dots, \psi_r(c)$ vardır. $\psi$, $\psi_1 \wedge \dots \wedge \psi_r$'ye denk olan bir evrensel formül olsun. $r = 0$ için $\psi$, $\forall y \, (y = y)$ olsun. O zaman $T \models \varphi(c) \leftrightarrow \psi(c)$ olur ve @lem:mstr-new-constants sabitleri kaldırır.
:::

Teorem her seferinde tek bir $T$ teorisinden söz eder. $T = \emptyset$ için şunu söyler: her yapıdan bütün alt yapılarına geçen bir cümle bir evrensel cümleye mantıksal olarak denktir.

Bunun bir dual biçimi vardır. Bir $\varphi$ formülü ancak ve ancak $T$'nin her modelinden $T$'nin daha büyük bütün modellerine geçiyorsa $T$'ye göre bir varlıksal formüle denktir. Bunu görmek için 2. maddeyi $\neg \varphi$'ye uygulayın.

::: check chk:cpct-universal

1. Grupların teorisi $\{\cdot, {}^{-1}, 1\}$ dilinde evrensel midir? Ya $\{\cdot\}$ dilinde?
2. $T$ sonsuz kümelerin teorisiyse $T_\forall$'un modelleri nelerdir?
3. $T$ tam olsun ve $\mathfrak{M}$, $T$'nin bir modeli olsun. $T_\forall$'un her modeli $\mathfrak{M}$'nin bir elemanter genişlemesine gömülebilir mi?
:::
