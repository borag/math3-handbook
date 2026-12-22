---
title: Tümel evetleme ve koşullu önerme
source: content/F2-logic/03-propositional-deduction/03-pnd-and-implies.md
source_hash: "f61c5ccd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:pnd-rule-chart içindeki her kural, F1'deki bir ispatın belirli biçimdeki bir önermeyi nasıl kullandığını ya da ürettiğini söyler. Sonucunda bir bağlaç bulunan ve bu bağlaçlı formülü parçalarından kuran kural, o bağlaç için bir **giriş kuralı** (introduction rule) olur. Bağlacı bir öncülde, yani ana öncülde taşıyan ve ondan bir sonuç çıkaran kural ise bir **eleme kuralı** (elimination rule) olur. Bu kısım $\wedge$ ve $\to$ bağlaçlarını ele alır.

## Tümel evetleme

“$A$ ve $B$” önermesini ispatlamak için $A$'yı ispatlayın ve $B$'yi ispatlayın. “$A$ ve $B$” önermesinden $A$'yı kullanabiliriz, $B$'yi de kullanabiliriz. $\wedge$ için üç kural şunlardır:
$$ \dfrac{\varphi \quad \psi}{\varphi \wedge \psi}\ {\wedge}\mathrm{I} \qquad \dfrac{\varphi \wedge \psi}{\varphi}\ {\wedge}\mathrm{E} \qquad \dfrac{\varphi \wedge \psi}{\psi}\ {\wedge}\mathrm{E} $$
Bunların hiçbiri bir varsayımı kapatmaz.

::: example ex:pnd-and-commute (Tümel evetleme değişmelidir)
Tek bir $p \wedge q$ varsayımından $q \wedge p$ türetiriz:
$$ \dfrac{\dfrac{p \wedge q}{q}\ {\wedge}\mathrm{E} \qquad \dfrac{p \wedge q}{p}\ {\wedge}\mathrm{E}}{q \wedge p}\ {\wedge}\mathrm{I} $$
$p \wedge q$ varsayımı iki yaprak olarak iki kez geçer ve ikisi de 0 etiketiyle açıktır. Yani $p \wedge q \vdash q \wedge p$.
:::

## Koşullu önerme

F1'de “$A$ ise $B$” önermesini ispatlamak için $A$'yı varsayarız ve $B$'yi ispatlarız. Bundan sonra $A$ varsayımı artık geçerli değildir. ${\to}\mathrm{I}$ kuralı da aynısını yapar ve etiket, kuralın hangi varsayımı kaldırdığını gösterir. “$A$ ise $B$” önermesini kullanmak için $A$'yı ispatlarız ve $B$'yi sonuç olarak çıkarırız. Bu, F1'in modus ponens kuralıdır ([[modus-ponens]]), yani ${\to}\mathrm{E}$ kuralıdır.
$$ \dfrac{\begin{matrix} [\varphi]^{n} \\ \vdots \\ \psi \end{matrix}}{\varphi \to \psi}\ {\to}\mathrm{I}^{n} \qquad \dfrac{\varphi \to \psi \quad \varphi}{\psi}\ {\to}\mathrm{E} $$
${\to}\mathrm{I}$ kuralında noktalar $\psi$'nin bir türetimini gösterir ve kural, $n$ etiketini taşıyan her açık $\varphi$ varsayımını kapatır. ${\to}\mathrm{I}$ kuralının öncülünde başka açık varsayımlar da olabilir ve onlar açık kalır.

::: example ex:pnd-h1 (Birinci Hilbert aksiyomu)
Her $\varphi$ ve $\psi$ formülü için $\vdash \varphi \to (\psi \to \varphi)$:
$$ \dfrac{\dfrac{[\varphi]^1}{\psi \to \varphi}\ {\to}\mathrm{I}^2}{\varphi \to (\psi \to \varphi)}\ {\to}\mathrm{I}^1 $$
${\to}\mathrm{I}^2$ kuralı hiçbir $\psi$ varsayımını kapatmaz, çünkü hiçbiri açık değildir. Bu, @fig:pnd-discharge içindeki sağ ağaçtır ve $p$ ile $q$ yerine $\varphi$ ile $\psi$ yazılmıştır. Ağaç şu akıl yürütmeyle uyuşur: $\varphi$'yi varsayın. O zaman $\varphi$, sonradan yapılacak her $\psi$ varsayımı altında da geçerlidir.
:::

::: example ex:pnd-h2 (İkinci Hilbert aksiyomu)
Her $\varphi$, $\psi$ ve $\chi$ formülü için $\vdash (\varphi \to (\psi \to \chi)) \to ((\varphi \to \psi) \to (\varphi \to \chi))$. $\varphi \to (\psi \to \chi)$ varsayımını 1 etiketiyle, $\varphi \to \psi$ varsayımını 2 etiketiyle ve $\varphi$ varsayımını 3 etiketiyle yapın. ${\to}\mathrm{E}$ kuralının üç adımı $\chi$'yi verir:
$$ \dfrac{\dfrac{[\varphi \to (\psi \to \chi)]^1 \quad [\varphi]^3}{\psi \to \chi}\ {\to}\mathrm{E} \qquad \dfrac{[\varphi \to \psi]^2 \quad [\varphi]^3}{\psi}\ {\to}\mathrm{E}}{\chi}\ {\to}\mathrm{E} $$
Sonra ${\to}\mathrm{I}^3$ kuralı $\varphi \to \chi$'yi, ${\to}\mathrm{I}^2$ kuralı $(\varphi \to \psi) \to (\varphi \to \chi)$'yi, ${\to}\mathrm{I}^1$ kuralı da formülün kendisini verir. $\varphi$ varsayımı aynı etiketli iki yaprak olarak iki kez kullanılır ve ${\to}\mathrm{I}^3$ kuralı ikisini de kapatır. @sec:pnd-checking kısmındaki @fig:pnd-checker bütün ağacı çizer.
:::

@ex:pnd-h1 ve @ex:pnd-h2 örneklerindeki iki formül, @sec:pnd-hilbert kısmındaki Hilbert sisteminin ilk iki aksiyomudur. Doğal çıkarımda bunlar aksiyom değil, kısa türetimleri olan türetilebilir formüllerdir.

## Tümel evetleme ve koşullu önerme birlikte

::: example ex:pnd-curry (İki öncül ya da tek bir tümel evetleme)
Her $\varphi$, $\psi$ ve $\chi$ için $\varphi \to (\psi \to \chi) \vdash (\varphi \wedge \psi) \to \chi$:
$$ \dfrac{\dfrac{\dfrac{\varphi \to (\psi \to \chi) \quad \dfrac{[\varphi \wedge \psi]^1}{\varphi}\ {\wedge}\mathrm{E}}{\psi \to \chi}\ {\to}\mathrm{E} \qquad \dfrac{[\varphi \wedge \psi]^1}{\psi}\ {\wedge}\mathrm{E}}{\chi}\ {\to}\mathrm{E}}{(\varphi \wedge \psi) \to \chi}\ {\to}\mathrm{I}^1 $$
Karşıtı olan $(\varphi \wedge \psi) \to \chi \vdash \varphi \to (\psi \to \chi)$, @chk:pnd-and-implies sorusudur. Bir programda, bir biçimden diğerine geçişe körileme (currying) denir.
:::

Böyle bir türetimi nasıl buluruz? Aşağıdan yukarıya doğru çalışın. Bir $\alpha \to \beta$ koşullu önermesini türetmek için yeni bir etiketle $\alpha$'yı varsayın ve $\beta$'yı türetin. Bir tümel evetlemeyi türetmek için iki parçasını da türetin. Hedef bir atom ya da $\bot$ olduğunda varsayımlara bakın ve onlardan birine bir eleme kuralı uygulayın. @ex:pnd-curry örneğinde $(\varphi \wedge \psi) \to \chi$ hedefi bir koşullu önermedir, bu yüzden $\varphi \wedge \psi$'yi varsayarız. $\chi$ hedefi, $\varphi \to (\psi \to \chi)$ varsayımının sonundadır, bu yüzden iki kez eleme yaparız ve $\varphi$ ile $\psi$ öncülleri ${\wedge}\mathrm{E}$ ile $\varphi \wedge \psi$'den gelir.

Bir giriş kuralının hemen ardından aynı bağlacın bir eleme kuralının gelmesi bir dolambaçtır. Örneğin $\varphi$ ve $\psi$ türetimlerine uygulanan ${\wedge}\mathrm{I}$ kuralını, $\varphi$ sonucuna giden ${\wedge}\mathrm{E}$ kuralı izlerse, başladığımız $\varphi$ türetimini geri alırız. Her eleme kuralı, giriş kuralının bir formüle koyduğunu o formülden geri alır, ne fazla ne eksik. Dolambaçsız türetimler ispat teorisinde (F13) incelenir ve @sec:pnd-hilbert kısmındaki sekans hesabının başlangıç noktasıdır.

::: check chk:pnd-and-implies
1. $(\varphi \wedge \psi) \to \chi \vdash \varphi \to (\psi \to \chi)$ türetimini yapın.
2. $\vdash (\varphi \wedge \psi) \to \varphi$ ve $\vdash \varphi \to (\varphi \wedge \varphi)$ türetimlerini yapın.
3. @fig:pnd-rule-chart içindeki kurallardan hangileri eleme kurallarıdır ve her birinin ana öncülü nedir?
:::
