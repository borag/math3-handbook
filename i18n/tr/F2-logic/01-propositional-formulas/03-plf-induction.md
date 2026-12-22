---
title: Formüller üzerinde tümevarım ve özyineleme
source: content/F2-logic/01-propositional-formulas/03-plf-induction.md
source_hash: "92455878"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımdaki ispatların hepsi aynı yoldan gitti: atomik formülleri kontrol edin, sonra iddianın $\psi$'den $\neg \psi$'ye ve $\psi$ ile $\chi$'den $(\psi \circ \chi)$'ye geçtiğini gösterin. Bu kısım bu örüntüyü bir ispat ilkesi hâline getiriyor. Onun eşi bir tanım ilkesidir. Tüm formüller üzerinde bir fonksiyon tanımlamak için fonksiyonun atomik formüllerdeki değerini verin ve $\neg \psi$ ile $(\psi \circ \chi)$ değerlerinin parçaların değerlerinden nasıl geldiğini söyleyin. Bir formülün @sec:plf-valuations kısmındaki doğruluk değeri, bu yolla tanımladığımız ilk fonksiyondur.

## Formüller üzerinde tümevarım

::: theorem thm:plf-induction-formulas (Formüller üzerinde tümevarım)
$P$, formüllerin bir özelliği olsun. Şunları varsayın:

1. $P(\alpha)$, her atomik formül $\alpha$ için geçerlidir;
2. her $\psi$ formülü için, $P(\psi)$ ise $P(\neg \psi)$ geçerlidir;
3. tüm $\psi$ ve $\chi$ formülleri ile her ikili bağlaç $\circ$ için, $P(\psi)$ ve $P(\chi)$ ise $P((\psi \circ \chi))$ geçerlidir.

O zaman $P(\varphi)$ her $\varphi$ formülü için geçerlidir.
:::

::: proof
$Q(n)$, uzunluğu $n$ olan her $\varphi$ formülü için $P(\varphi)$'nin geçerli olduğunu söylesin. $Q(n)$'yi tüm $n \geq 1$ için güçlü tümevarımla (@thm:strong-induction) ispatlarız. $\varphi$'nin uzunluğu $n$ olsun ve tüm $m < n$ için $Q(m)$'yi varsayın. @lem:plf-forms gereğince $\varphi$ ya atomiktir, ya $\neg \psi$'dir ya da $(\psi \circ \chi)$'dir. Burada $\psi$ ve $\chi$, $\varphi$'den kısadır. İlk durumda 1. varsayım $P(\varphi)$'yi verir. Diğer durumlarda tümevarım hipotezi $P(\psi)$ ve $P(\chi)$'yi verir, 2. ya da 3. varsayım da $P(\varphi)$'yi verir.
:::

::: lean thm:plf-induction-formulas
:::

Bu teoremi kullanan bir ispat, **formüller üzerinde tümevarım** (induction on formulas) ile yapılan bir ispattır. 1. varsayım başlangıç adımıdır, 2. ve 3. varsayımlar ise tümevarım adımlarıdır; bir formülün kurulabileceği her yol için bir adım vardır. @lem:plf-parenthesis-count ispatı bunlardan biriydi ve uzunluk üzerinde tümevarım olarak yazılmıştı.

::: example ex:plf-length (Bir formülün uzunluğu)
$\varphi$ formülünde ikili bağlaçlar $b$ kez, $\neg$ ise $m$ kez geçsin. $\varphi$'nin $b + 1$ atomik formül bulunuşu ve $4b + m + 1$ uzunluğu olduğunu ispatlarız.

Başlangıç adımı. Bir atomik formülde $b = m = 0$'dır, tek bir atomik formül bulunuşu vardır ve uzunluk 1'dir.

$\neg$ için adım. $\psi$'de $b$ ikili bağlaç ve $m$ değilleme varsa, $\neg \psi$'de $b$ ve $m + 1$ vardır. Atomik formül bulunuşları $\psi$'dekilerle aynıdır, yani $b + 1$ tanedir ve uzunluğu $(4b + m + 1) + 1 = 4b + (m + 1) + 1$'dir.

$\circ$ için adım. $\psi$'de $b_1$ ve $m_1$, $\chi$'de $b_2$ ve $m_2$ olsun. O zaman $(\psi \circ \chi)$'de $b = b_1 + b_2 + 1$ ve $m = m_1 + m_2$ vardır. Atomik formül bulunuşlarının sayısı $(b_1 + 1) + (b_2 + 1) = b + 1$'dir ve uzunluğu $(4b_1 + m_1 + 1) + (4b_2 + m_2 + 1) + 3 = 4b + m + 1$'dir.
:::

## Formüller üzerinde özyineleme

Formüller üzerinde bir özyinelemeli tanım, her atomik formüle bir değer ve her bağlaç için bir kural verir. F1'deki özyineleme teoremi (@thm:recursion-theorem) aynı işi, 0'dan tek bir işlemle, yani ardılla kurulan doğal sayılar için yapar. Formüller ise çok sayıda atomik formülden beş işlemle kurulur: biri tek argümanlı, dördü iki argümanlı.

::: theorem thm:plf-recursion-formulas (Formüller üzerinde özyineleme)
$X$ bir küme olsun. $a$, atomik formüllerden $X$'e bir fonksiyon olsun, $g_\neg \colon X \to X$ olsun ve her ikili bağlaç $\circ$ için $g_\circ \colon X \times X \to X$ olsun. O zaman formüllerden $X$'e giden ve tüm $\psi$, $\chi$ formülleri ve her $\circ$ ikili bağlacı için şu koşulu sağlayan tek bir $F$ fonksiyonu vardır:
$$ F(\alpha) = a(\alpha) \text{ eğer } \alpha \text{ atomikse}, \qquad F(\neg \psi) = g_\neg(F(\psi)), \qquad F((\psi \circ \chi)) = g_\circ(F(\psi), F(\chi)) . $$ {#eq:plf-recursion}
:::

::: proof
Teklik. $F$ ve $F'$ fonksiyonlarının ikisi de @eq:plf-recursion eşitliklerini sağlasın. Formüller üzerinde tümevarımla her $\varphi$ için $F(\varphi) = F'(\varphi)$ olur. İkisi de atomik formüllerde $a$ ile uyuşur. $\psi$ ve $\chi$ üzerinde uyuşuyorlarsa, denklemler $\neg \psi$ ve $(\psi \circ \chi)$ için aynı değeri verir.

Varlık. Her $n \geq 1$ için, uzunluğu en çok $n$ olan formüller üzerinde tanımlı, bu formüller için @eq:plf-recursion eşitliklerini sağlayan ve $F_{n-1}$'i genişleten bir $F_n$ fonksiyonu tanımlarız. $F_1 = a$ olsun, çünkü uzunluğu 1 olan formüller atomik formüllerdir. $F_{n-1}$ verilmişken, $\varphi$'nin uzunluğu $n \geq 2$ olsun. @thm:plf-unique-readability gereğince $\varphi$, ya tek bir $\psi$ için $\neg \psi$'dir ya da tek bir $\psi$, $\circ$, $\chi$ üçlüsü için $(\psi \circ \chi)$'dir ve bu parçalar $\varphi$'den kısadır. Bu yüzden ilk durumda $F_n(\varphi) = g_\neg(F_{n-1}(\psi))$, ikinci durumda $F_n(\varphi) = g_\circ(F_{n-1}(\psi), F_{n-1}(\chi))$ koyabiliriz. Daha kısa formüllerde $F_n = F_{n-1}$ olsun. Şimdi $n$, $\varphi$'nin uzunluğu olmak üzere $F(\varphi) = F_n(\varphi)$ tanımlayın. $F_n$'ler birbirini genişlettiği için $F$, @eq:plf-recursion eşitliklerini sağlar.
:::

::: lean thm:plf-recursion-formulas
:::

Tek türlü okunabilirlik ispatta yalnızca bir kez, varlık kısmında kullanıldı ve tüm mesele budur. $\varphi$'nin parçaları tek olmalıdır, yoksa “parçaların değeri” bir anlam taşımaz. Sonraki örnek, bu olmadan neyin bozulduğunu gösteriyor.

::: example ex:plf-recursion-fails (Başarısız olan bir özyineleme)
Parantezsiz dizgiler kurun: her değişken bir dizgidir ve $\sigma$ ile $\tau$ böyle dizgilerse $\sigma \wedge \tau$ ve $\sigma \vee \tau$ da öyledir. Bir $F$ değerini $F(p) = 1$, $F(q) = 1$, $F(r) = 0$, $F(\sigma \wedge \tau) = \min(F(\sigma), F(\tau))$ ve $F(\sigma \vee \tau) = \max(F(\sigma), F(\tau))$ ile tanımlamayı deneyin. $p \vee q \wedge r$ dizgisi, $\sigma = p$ ve $\tau = q \wedge r$ olan $\sigma \vee \tau$'dur, bu yüzden $F$ ona $\max(1, 0) = 1$ vermelidir. Aynı dizgi, $\sigma = p \vee q$ ve $\tau = r$ olan $\sigma \wedge \tau$'dur, bu yüzden $F$ ona $\min(1, 0) = 0$ vermelidir. Hiçbir fonksiyon iki denklemi birden sağlamaz.
:::

Bu türden bir tanım, *formüller üzerinde özyineleme* ile yapılan bir tanımdır. Kitap boyunca kullandığımız üç tanesi şunlardır.

::: definition def:plf-subformula (Alt formül, uzunluk, derinlik, değişkenler)
$\varphi$'nin **alt formül**lerinin (subformula) $\operatorname{Sub}(\varphi)$ kümesi özyineleme ile tanımlanır:
$$ \operatorname{Sub}(\alpha) = \{\alpha\}, \quad \operatorname{Sub}(\neg \psi) = \{\neg \psi\} \cup \operatorname{Sub}(\psi), \quad \operatorname{Sub}((\psi \circ \chi)) = \{(\psi \circ \chi)\} \cup \operatorname{Sub}(\psi) \cup \operatorname{Sub}(\chi) . $$
*Derinlik* $d(\varphi)$, $d(\alpha) = 0$, $d(\neg \psi) = d(\psi) + 1$ ve $d((\psi \circ \chi)) = \max(d(\psi), d(\chi)) + 1$ ile tanımlanır. $\varphi$'nin değişkenlerinin $\operatorname{var}(\varphi)$ kümesi, $\operatorname{var}(p) = \{p\}$, $\operatorname{var}(\bot) = \varnothing$, $\operatorname{var}(\neg \psi) = \operatorname{var}(\psi)$ ve $\operatorname{var}((\psi \circ \chi)) = \operatorname{var}(\psi) \cup \operatorname{var}(\chi)$ ile tanımlanır.
:::

::: lean def:plf-subformula
:::

Bunların her biri, @thm:plf-recursion-formulas teoreminin özel bir durumudur. $\operatorname{Sub}$ için $X$ kümesi, formüllerin tüm sonlu kümelerinin kümesidir ve $g_\circ(A, B) = \{(\psi \circ \chi)\} \cup A \cup B$'dir. Bu $g_\circ$ aynı zamanda $\psi$ ve $\chi$'ye de bağlıdır ve değerleri ikililer olan biçimiyle teorem bu durumu kapsar (@exr:plf-recursion-parts). Ağaçta $\varphi$'nin alt formülleri, her düğüm için bir tane olmak üzere alt ağaçların dizgileridir ve derinlik, kökten bir yaprağa giden en uzun yolun uzunluğudur. Uzunluk, daha önce olduğu gibi sembol sayısıdır; @ex:plf-length örneğinde görüldüğü gibi uzunluk bir özyinelemeyle de verilir.

::: example ex:plf-subformulas (Bir formülün alt formülleri)
$\varphi = (\neg (p \wedge q) \leftrightarrow (\neg p \vee \neg q))$ olsun. @fig:plf-subformulas içindeki ağacın 10 düğümü vardır ve her düğüm bir alt formül verir. $p$ ve $q$ değişkenlerinin her biri iki yaprağı etiketler, bu yüzden $\varphi$'nin 8 alt formülü vardır:
$$ \varphi, \quad \neg (p \wedge q), \quad (p \wedge q), \quad (\neg p \vee \neg q), \quad \neg p, \quad \neg q, \quad p, \quad q . $$
Derinlik 3'tür, uzunluk 16'dır ve $\operatorname{var}(\varphi) = \{p, q\}$'dur.
:::

::: figure fig:plf-subformulas {fig=f2-plf-subformulas width=0.9}
$(\neg (p \wedge q) \leftrightarrow (\neg p \vee \neg q))$ formülünün ağacı. Her düğüm, alt ağacının verdiği alt formülle etiketlenmiştir. Gölgeli alt ağaç, $\neg (p \wedge q)$ alt formülüdür. $p$ ve $q$ yaprakları ikişer kez görünür, bu yüzden 10 düğüm 8 alt formül verir.
:::

Tanımlanmış fonksiyonlar hakkındaki ispatlar formüller üzerinde tümevarımla yapılır. Örneğin $\psi \in \operatorname{Sub}(\varphi)$ ise $\operatorname{Sub}(\psi) \subseteq \operatorname{Sub}(\varphi)$ olur. $\psi$'yi sabitleyin ve “$\psi \in \operatorname{Sub}(\varphi)$ ise $\operatorname{Sub}(\psi) \subseteq \operatorname{Sub}(\varphi)$” iddiasını $\varphi$ üzerinde tümevarımla ispatlayın. Atomik $\varphi$ için $\psi = \varphi$'dir. $\varphi = \neg \varphi_1$ için ya $\psi = \varphi$'dir ya da $\psi \in \operatorname{Sub}(\varphi_1)$'dir. İkinci durumda tümevarım hipotezi $\operatorname{Sub}(\psi) \subseteq \operatorname{Sub}(\varphi_1) \subseteq \operatorname{Sub}(\varphi)$ verir. İkili durum da aynıdır.

Lean'de, F4'ün açıkladığı gibi, @eq:plf-recursion denklemleri tümevarımsal bir tip için tanım gereğince geçerlidir. Dizgiler için bu denklemleri geçerli kılan, yukarıdaki teoremdir.

::: check chk:plf-induction
1. $((p \to q) \to (\neg p \vee r))$ formülünün alt formüllerini listeleyin ve derinliğini ve uzunluğunu verin.
2. @ex:plf-length sonucunu $(\neg (p \vee q) \leftrightarrow (\neg p \wedge \neg q))$ üzerinde kontrol edin.
3. $\varphi$ içindeki $\neg$ bulunuşlarının $n(\varphi)$ sayısını özyineleme ile tanımlayın.
:::
