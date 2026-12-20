---
title: Tikel evetleme, yanlış sembolü ve değilleme
source: content/F2-logic/03-propositional-deduction/04-pnd-or-negation.md
source_hash: "2692bbf8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tikel evetleme

“$A$ ya da $B$” önermesini ispatlamak için ikisinden birini ispatlamak yeter. “$A$ ya da $B$” önermesini bir $C$ hedefi için kullanmak istediğimizde $C$'yi iki kez ispatlarız: bir kez $A$ varsayımı altında, bir kez de $B$ varsayımı altında. Bu, F1'deki [[proof-by-cases|durumlara ayırarak ispat]] yöntemidir. ${\vee}\mathrm{E}$ kuralının üç öncülü vardır: tikel evetleme, birinci durumdan $\chi$'nin bir türetimi ve ikinci durumdan $\chi$'nin bir türetimi. Kural iki durumu iki etiketle kapatır.
$$ \dfrac{\varphi}{\varphi \vee \psi}\ {\vee}\mathrm{I} \qquad \dfrac{\psi}{\varphi \vee \psi}\ {\vee}\mathrm{I} \qquad \dfrac{\varphi \vee \psi \quad \begin{matrix} [\varphi]^{m} \\ \vdots \\ \chi \end{matrix} \quad \begin{matrix} [\psi]^{n} \\ \vdots \\ \chi \end{matrix}}{\chi}\ {\vee}\mathrm{E}^{m, n} $$
$m$ etiketi $\varphi$'yi yalnızca ikinci öncülde, $n$ etiketi $\psi$'yi yalnızca üçüncü öncülde kapatır. Birinci öncüldeki bir $\varphi$ varsayımı bu adımla kapatılmaz.

::: example ex:pnd-or-cases (Durumlara ayırarak bir ispat)
@fig:pnd-or-elim, $(p \wedge q) \vee (p \wedge r)$ formülünden $p$'yi türetir. Her durumda ${\wedge}\mathrm{E}$ kuralı $p$'yi verir ve ${\vee}\mathrm{E}^{1, 2}$ iki durumu birleştirir. Açık varsayımlar $\{((p \wedge q) \vee (p \wedge r), 0)\}$ kümesidir.
:::

::: figure fig:pnd-or-elim {fig=f2-pnd-or-elim width=0.7}
Durumlara ayırarak bir ispat. Tikel evetleme solda durur. Her durumun kendi varsayımı ve etiketi olan ayrı bir dalı vardır ve her dal aynı $p$ formülüyle biter. ${\vee}\mathrm{E}^{1, 2}$ kuralı birinci dalda $[p \wedge q]^1$'i, ikinci dalda $[p \wedge r]^2$'yi kapatır.
:::

::: example ex:pnd-or-commute (Tikel evetleme değişmelidir)
$$ \dfrac{p \vee q \quad \dfrac{[p]^1}{q \vee p}\ {\vee}\mathrm{I} \quad \dfrac{[q]^2}{q \vee p}\ {\vee}\mathrm{I}}{q \vee p}\ {\vee}\mathrm{E}^{1, 2} $$
Demek ki $p \vee q \vdash q \vee p$. İkinci ${\vee}\mathrm{I}$ kuralın sol biçimini, birinci ${\vee}\mathrm{I}$ ise sağ biçimini kullanır.
:::

## Yanlış sembolü

$\bot$ formülü her atamada yanlıştır ve onu getiren hiçbir kural yoktur. $\bot$'ye eleme kurallarıyla ulaşırız. Bu çoğunlukla $\varphi$ ve $\varphi \to \bot$ üzerinden ${\to}\mathrm{E}$ ile olur. $\bot$'yi kullanmak için herhangi bir formülü sonuç olarak çıkarabiliriz:
$$ \dfrac{\bot}{\varphi}\ {\bot}\mathrm{E} $$
Bu kurala ex falso denir: bir çelişkiden her şey çıkar. Kural sağlamdır, çünkü hiçbir atama öncülü doğru yapmaz.

## Değilleme ve denklik

$\neg \varphi$ formülünü $\varphi \to \bot$ olarak okuruz. O zaman değilleme için yeni kurallara gerek kalmaz. $\neg \varphi$'yi ispatlamak için $\varphi$'yi varsayar ve $\bot$'yi türetiriz: bu ${\to}\mathrm{I}$ kuralıdır ve bazı kitaplar ona ${\neg}\mathrm{I}$ der. $\neg \varphi$ ve $\varphi$ formüllerinden ${\to}\mathrm{E}$ ile $\bot$'yi elde ederiz, bu kurala da ${\neg}\mathrm{E}$ denir. Bu okuma tablolarla uyumludur, çünkü $\varphi \to \bot$ ile $\neg \varphi$ her atamada aynı değeri alır. Aynı biçimde $\varphi \leftrightarrow \psi$ formülü $(\varphi \to \psi) \wedge (\psi \to \varphi)$ yerine geçer, bu yüzden onun kuralları $\wedge$ ve $\to$ kurallarıdır.

::: example ex:pnd-negation (Değilleme içeren üç türetim)
1. $\vdash \varphi \to \neg \neg \varphi$. $[\varphi]^1$ ve $[\neg \varphi]^2$ varsayımlarını yapın. ${\to}\mathrm{E}$ kuralı $\bot$'yi verir. ${\to}\mathrm{I}^2$ kuralı $\neg \neg \varphi$'yi, ${\to}\mathrm{I}^1$ kuralı formülün kendisini verir.
2. $\neg \varphi \vdash \varphi \to \psi$. $[\varphi]^1$ ve $\neg \varphi$ formüllerinden ${\to}\mathrm{E}$ ile $\bot$'yi, sonra ${\bot}\mathrm{E}$ ile $\psi$'yi, sonra ${\to}\mathrm{I}^1$ ile $\varphi \to \psi$'yi elde edin.
3. $\vdash \neg (\varphi \wedge \neg \varphi)$. $[\varphi \wedge \neg \varphi]^1$ formülünden ${\wedge}\mathrm{E}$ ile $\varphi$ ve $\neg \varphi$'yi, sonra ${\to}\mathrm{E}$ ile $\bot$'yi, sonra ${\to}\mathrm{I}^1$ ile formülü elde edin.
:::

@fig:pnd-opening içindeki türetim, bu türden değilleme içeren bir türetimdir: $p \to q$ ve $\neg q$ formüllerinden, $p$ varsayımı ve iki ${\to}\mathrm{E}$ adımıyla $\neg p$'yi türetir. Bu, F1'deki karşıt tersin (@prop:contrapositive) bir yönüdür.

::: example ex:pnd-de-morgan-or (Bir De Morgan yasası)
$\neg (\varphi \vee \psi) \vdash \neg \varphi \wedge \neg \psi$. $\neg \varphi$ için: $[\varphi]^1$ formülünden ${\vee}\mathrm{I}$ ile $\varphi \vee \psi$'yi, sonra $\neg (\varphi \vee \psi)$ ile birlikte ${\to}\mathrm{E}$ kullanarak $\bot$'yi, sonra ${\to}\mathrm{I}^1$ ile $\neg \varphi$'yi elde edin. Aynı biçimde $\neg \psi$'yi elde ederiz ve ${\wedge}\mathrm{I}$ ikisini birleştirir:
$$ \dfrac{\dfrac{\dfrac{\neg (\varphi \vee \psi) \quad \dfrac{[\varphi]^1}{\varphi \vee \psi}\ {\vee}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\neg \varphi}\ {\to}\mathrm{I}^1 \qquad \dfrac{\dfrac{\neg (\varphi \vee \psi) \quad \dfrac{[\psi]^2}{\varphi \vee \psi}\ {\vee}\mathrm{I}}{\bot}\ {\to}\mathrm{E}}{\neg \psi}\ {\to}\mathrm{I}^2}{\neg \varphi \wedge \neg \psi}\ {\wedge}\mathrm{I} $$
De Morgan'ın diğer üç yasası @prop:pnd-de-morgan önermesindedir. Bunlardan biri @sec:pnd-classical kısmındaki kurala ihtiyaç duyar.
:::

::: check chk:pnd-or-negation
1. $p \vdash \neg \neg (p \vee q)$ türetimini yapın.
2. $\varphi \vee \psi, \neg \varphi \vdash \psi$ türetimini yapın. $\varphi$ durumunu hangi kural ele alır?
3. ${\vee}\mathrm{E}^{1, 1}$ kuralında iki durum da 1 etiketini kullanır. @def:pnd-derivation buna izin veriyor mu?
:::
