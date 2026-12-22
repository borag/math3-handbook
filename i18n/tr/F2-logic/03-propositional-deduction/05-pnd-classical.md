---
title: Klasik akıl yürütme
source: content/F2-logic/03-propositional-deduction/05-pnd-classical.md
source_hash: "1c4ec5e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:pnd-and-implies ve @sec:pnd-or-negation kurallarıyla her totoloji türetilemez. Göreceğimiz gibi bu kurallar $\neg \neg (p \vee \neg p)$ ifadesini verir, ama $p \vee \neg p$ ifadesini vermez. Eksik olan kural, F1'deki [[proof-by-contradiction|çelişkiyle ispat]] kuralıdır: $A$'yı ispatlamak için “$A$ değil” diye varsayın ve bir çelişki türetin.

## RAA kuralı

Kısaca RAA denen **reductio ad absurdum** kuralı, $\neg \varphi$ varsayımından $\bot$ türeten bir türetimden $\varphi$'yi türetir ve bu varsayımı kapatır:
$$ \dfrac{\begin{matrix} [\neg \varphi]^{n} \\ \vdots \\ \bot \end{matrix}}{\varphi}\ \mathrm{RAA}^{n} $$
Bunu aynı öncüle uygulanan ${\to}\mathrm{I}$ ile karşılaştırın: o kural $\neg \varphi \to \bot$ verir, bu da $\neg \neg \varphi$'dir. RAA bir adım daha ileri gider, $\neg \neg \varphi$'den $\varphi$'ye geçer. ${\bot}\mathrm{E}$ kuralı, RAA'nın hiçbir şeyi kapatmayan özel durumudur. @fig:pnd-rule-chart RAA'yı $\bot$ satırına koyar, ama RAA hiçbir bağlacın giriş kuralı değildir.

::: proposition prop:pnd-excluded-middle (Üçüncü hâlin olmazlığı)
Her $\varphi$ formülü için $\vdash \varphi \vee \neg \varphi$.
:::

::: proof
$[\neg (\varphi \vee \neg \varphi)]^1$ varsayımını yapın. $[\varphi]^2$'den ${\vee}\mathrm{I}$ ile $\varphi \vee \neg \varphi$'yi, 1 numaralı varsayımla birlikte ${\to}\mathrm{E}$ ile $\bot$'yi elde edin. Böylece ${\to}\mathrm{I}^2$ ile $\neg \varphi$, ${\vee}\mathrm{I}$ ile $\varphi \vee \neg \varphi$ bulunur. 1 numaralı varsayımla yeniden $\bot$ elde ederiz ve $\mathrm{RAA}^1$ bize $\varphi \vee \neg \varphi$'yi verir. @fig:pnd-raa içindeki sol ağaç, $\varphi = p$ için bu türetimdir.
:::

::: lean prop:pnd-excluded-middle
:::

::: figure fig:pnd-raa {fig=f2-pnd-raa width=0.95}
Üst kısmı aynı olan iki ağaç. Bu üst kısım, $\neg (p \vee \neg p)$ varsayımından $\bot$ türetir. Solda: RAA ağacı $p \vee \neg p$ ile bitirir. Sağda: ${\to}\mathrm{I}$ ağacı $\neg \neg (p \vee \neg p)$ ile bitirir. Sağdaki ağaç RAA kullanmaz.
:::

::: proposition prop:pnd-double-negation (Çift değilleme)
Her $\varphi$ formülü için $\vdash \neg \neg \varphi \to \varphi$.
:::

::: proof
$$ \dfrac{\dfrac{\dfrac{[\neg \neg \varphi]^1 \quad [\neg \varphi]^2}{\bot}\ {\to}\mathrm{E}}{\varphi}\ \mathrm{RAA}^2}{\neg \neg \varphi \to \varphi}\ {\to}\mathrm{I}^1 $$
:::

::: lean prop:pnd-double-negation
:::

::: proposition prop:pnd-peirce (Peirce yasası)
Her $\varphi$ ve $\psi$ formülü için $\vdash ((\varphi \to \psi) \to \varphi) \to \varphi$.
:::

::: proof
$[(\varphi \to \psi) \to \varphi]^1$ ve $[\neg \varphi]^2$ varsayımlarını yapın. $[\varphi]^3$ ve $[\neg \varphi]^2$'den $\bot$'yi, sonra ${\bot}\mathrm{E}$ ile $\psi$'yi, sonra ${\to}\mathrm{I}^3$ ile $\varphi \to \psi$'yi elde edin. 1 numaralı varsayımla ${\to}\mathrm{E}$ bize $\varphi$'yi, 2 numaralı varsayımla $\bot$'yi verir. Sonra $\mathrm{RAA}^2$ ile $\varphi$ bulunur ve ${\to}\mathrm{I}^1$ formülü verir:
$$ \dfrac{\dfrac{\dfrac{[\neg \varphi]^2 \quad \dfrac{[(\varphi \to \psi) \to \varphi]^1 \quad \dfrac{\dfrac{\dfrac{[\neg \varphi]^2 \quad [\varphi]^3}{\bot}\ {\to}\mathrm{E}}{\psi}\ {\bot}\mathrm{E}}{\varphi \to \psi}\ {\to}\mathrm{I}^3}{\varphi}\ {\to}\mathrm{E}}{\bot}\ {\to}\mathrm{E}}{\varphi}\ \mathrm{RAA}^2}{((\varphi \to \psi) \to \varphi) \to \varphi}\ {\to}\mathrm{I}^1 $$
:::

::: lean prop:pnd-peirce
:::

Peirce yasasında yalnızca $\to$ bağlacı vardır, buna rağmen türetim $\bot$'ye ve RAA'ya ihtiyaç duyar. Bölüm 4, bu formülün her türetiminin RAA kullandığını gösterir.

## Sezgici mantık

::: definition def:pnd-intuitionistic (Sezgici türetim)
RAA kuralını kullanmayan bir türetim sezgicidir. Açık varsayımlarının formülleri $\Gamma$ içinde olan, $\varphi$'nin sezgici bir türetimi varsa $\Gamma \vdash_{\mathrm{i}} \varphi$ yazarız. RAA dışındaki dokuz kuraldan oluşan sisteme **sezgici mantık** (intuitionistic logic) denir. RAA'lı sistem klasik mantıktır.
:::

::: lean def:pnd-intuitionistic
:::

Her sezgici türetim bir türetimdir, bu yüzden $\Gamma \vdash_{\mathrm{i}} \varphi$ ise $\Gamma \vdash \varphi$ olur. @sec:pnd-and-implies ve @sec:pnd-or-negation kısımlarındaki türetimler sezgicidir. @fig:pnd-raa içindeki sağ ağaç da sezgicidir: $\vdash_{\mathrm{i}} \neg \neg (p \vee \neg p)$. Karşıtı geçerli değildir: $\nvdash_{\mathrm{i}} p \vee \neg p$ ve $\nvdash_{\mathrm{i}} \neg \neg p \to p$. Bunlar bütün sezgici türetimler hakkında olgulardır ve Bölüm 4 bunları iki yerine üç doğruluk değerli bir tabloyla ispatlar.

Neden biri RAA'dan vazgeçsin? Bir türetimi bir yapı olarak okuyun. Açık varsayımı olmayan, $\varphi \vee \psi$'nin sezgici bir türetimi, $\varphi$'nin ya da $\psi$'nin bir türetimine dönüştürülebilir ve hangisinin olduğunu gösterir. Bölüm 6'daki mantıkta $\exists x\, P(x)$'in bir türetimi de aynı biçimde $P(x)$'i sağlayan bir $x$ verir. RAA bunu bozar. @fig:pnd-raa içindeki $p \vee \neg p$ türetimi hangi tarafın geçerli olduğunu söylemez, yalnızca $\neg (p \vee \neg p)$'nin $\bot$'ye götürdüğünü gösterir. Matematikte, bir nesnenin var olduğunu çelişkiyle ispatlayan bir ispat, onu bulmanın hiçbir yolunu vermeyebilir.

Bu fark Lean'de (F4) önemlidir. Lean'in kendi mantığı, `Classical.choice` aksiyomu olmadan, sezgicidir. `Classical.em : p ∨ ¬p` teoremi bu aksiyomu kullanır ve Lean ona bağlı her teoremi işaretler. @sec:pnd-lean bu bölümün kurallarını Lean terimleri olarak gösterir. Lean'in `Classical.not_not` teoremi $\neg \neg p$ ile $p$'nin denk olduğunu söyler, bu da @prop:pnd-double-negation önermesinin karşılığıdır. Ama ikisi farklı önermelerdir: Lean'in teoremleri Lean'in önermeleri hakkındadır, bu bölümdeki önermeler ise formüllerin türetimleri hakkındadır.

::: check chk:pnd-classical
1. $\vdash \neg \neg \neg \varphi \to \neg \varphi$ formülünü RAA kullanmadan türetin.
2. $\neg \varphi \to \psi \vdash \neg \psi \to \varphi$ türetimini yapın. Hangi adım RAA ister?
3. Bir türetim ${\bot}\mathrm{E}$ kullanıyor ama RAA kullanmıyor. Bu türetim sezgici midir?
:::
