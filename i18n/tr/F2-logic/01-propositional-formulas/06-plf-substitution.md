---
title: Yerine koyma ve değiştirme
source: content/F2-logic/01-propositional-formulas/06-plf-substitution.md
source_hash: "9ca7ff03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1, $p$ ve $q$ harfleri için De Morgan yasasını $\neg (p \wedge q) \equiv \neg p \vee \neg q$ ispatladı (@prop:de-morgan-logic) ve sonra onu $p$ ile $q$ yerine herhangi iki önerme için kullandı. F1 ayrıca bir formülün bir parçasını ona denk bir parçayla yeniden yazdı ve sonucu başlangıca denk saydı. Bu kısım, bu iki adımın da doğru olduğunu ispatlar. Birincisi yerine koymadır, ikincisi değiştirmedir.

## Yerine koyma

::: definition def:plf-substitution (Yerine koyma)
$\psi$ bir formül ve $p$ bir değişken olsun. Her $\varphi$ formülü için $\varphi[\psi/p]$ formülü, $\varphi$ üzerinde özyineleme ile tanımlanır:
$$ p[\psi/p] = \psi, \qquad q[\psi/p] = q \text{, şu değişkenlerin her biri için: } q \neq p, \qquad \bot[\psi/p] = \bot, $$
$$ (\neg \theta)[\psi/p] = \neg \theta[\psi/p], \qquad (\theta \circ \chi)[\psi/p] = (\theta[\psi/p] \circ \chi[\psi/p]) . $$
:::

::: lean def:plf-substitution
:::

Sözle söylersek, $\varphi[\psi/p]$, $\varphi$ formülünde $p$'nin her bulunuşunun $\psi$ dizgisiyle değiştirilmiş hâlidir. Örneğin $(p \vee \neg p)[\psi/p]$ formülü $(\psi \vee \neg \psi)$ olur. Aynı biçimde $\varphi[\psi_1/p_1, \dots, \psi_n/p_n]$, birbirinden farklı $p_1, \dots, p_n$ değişkenleri için her $p_i$ yerine aynı anda $\psi_i$ koyar. Bu, art arda yapılan $n$ yerine koymayla aynı şey değildir: $(p \wedge q)[q/p, p/q]$ formülü $(q \wedge p)$ olur, $(p \wedge q)[q/p][p/q]$ formülü ise $(p \wedge p)$ olur.

$\varphi[\psi/p]$ formülünün $v$ altındaki değeri, $p$'ye $\psi$'nin değerini veren bir atama altında $\varphi$'nin değeridir.

::: lemma lem:plf-substitution-values (Bir yerine koymanın değerleri)
$v$ bir doğruluk ataması olsun ve $w$, $w(p) = \overline{v}(\psi)$ ve her $q \neq p$ değişkeni için $w(q) = v(q)$ olan atama olsun. O zaman her $\varphi$ formülü için $\overline{v}(\varphi[\psi/p]) = \overline{w}(\varphi)$ olur.
:::

::: proof
$\varphi$ üzerinde tümevarımla gösteririz. $\varphi = p$ ise iki taraf da $\overline{v}(\psi)$ olur. $\varphi$, $p$'den farklı bir $q$ değişkeni ise iki taraf da $v(q)$ olur. $\varphi = \bot$ ise ikisi de 0 olur. $\varphi = \neg \theta$ ise $\theta$ için tümevarım hipotezi gereğince $\overline{v}(\neg \theta[\psi/p]) = 1 - \overline{v}(\theta[\psi/p]) = 1 - \overline{w}(\theta) = \overline{w}(\neg \theta)$ olur. İkili durum, iki parçayla aynı biçimde gösterilir.
:::

::: lean lem:plf-substitution-values
:::

::: proposition prop:plf-substitution (Yerine koyma sonucu korur)
$\Gamma \models \varphi$ ise $\Gamma[\psi/p] \models \varphi[\psi/p]$ olur. Burada $\Gamma[\psi/p]$, $\gamma \in \Gamma$ için $\gamma[\psi/p]$ formüllerinin kümesidir. Özel olarak, $\varphi$ bir totoloji ise $\varphi[\psi/p]$ de totolojidir.
:::

::: proof
$v$, $\Gamma[\psi/p]$ kümesini sağlasın ve $w$'yi @lem:plf-substitution-values lemmasındaki gibi tanımlayalım. Her $\gamma \in \Gamma$ için lemma $\overline{w}(\gamma) = \overline{v}(\gamma[\psi/p]) = 1$ verir. Yani $w$, $\Gamma$'yı sağlar ve $\overline{w}(\varphi) = 1$ olur. Lemma bir kez daha uygulanırsa $\overline{v}(\varphi[\psi/p]) = \overline{w}(\varphi) = 1$ bulunur. İkinci iddia, $\Gamma = \varnothing$ durumudur.
:::

::: lean prop:plf-substitution
:::

Aynı ispat, $n$ formülün aynı anda yerine konması için de işler. Böylece F1'in harflerle ilgili her yasası bütün formüller için geçerlidir. $\models \neg (p \wedge q) \leftrightarrow (\neg p \vee \neg q)$ ifadesinden her $\varphi$ ve $\psi$ için $\models \neg (\varphi \wedge \psi) \leftrightarrow (\neg \varphi \vee \neg \psi)$ elde ederiz, dolayısıyla $\neg (\varphi \wedge \psi) \equiv \neg \varphi \vee \neg \psi$ olur. Harflerle yazılmış bir yasa bir şemadır: bir tabloyu kontrol etmek sonsuz sayıda totolojiyi ispatlar.

Karşıtı doğru değildir. $(p \to q)[p/q]$ formülü $(p \to p)$ olur ve bu bir totolojidir, oysa $p \to q$ totoloji değildir.

## Değiştirme

Değiştirme, bir formülün tek bir parçasını değiştirir. Bir $\varphi$ formülü ve ağacının bir düğümü alalım. Bu düğümün alt ağacı $\psi$ alt formülünü verir. Bu alt ağacın yerine, $\varphi$ içinde bulunmayan yeni bir $p$ değişkeni koyalım ve sonuca $\chi$ diyelim. O zaman $\varphi = \chi[\psi/p]$ olur, çünkü $p$, $\chi$ içinde yalnızca bir kez, tam o düğümde bulunur. $\psi$'nin bu bulunuşunu $\psi'$ ile değiştirmek, $\chi[\psi'/p]$ formülünü oluşturmaktır.

::: proposition prop:plf-replacement (Değiştirme)
$\chi$ bir formül ve $p$ bir değişken olsun. $\psi \equiv \psi'$ ise $\chi[\psi/p] \equiv \chi[\psi'/p]$ olur.
:::

::: proof
$v$ bir atama olsun. $\psi \equiv \psi'$ olduğundan $\overline{v}(\psi) = \overline{v}(\psi')$ olur. Bu yüzden @lem:plf-substitution-values lemmasında $\psi$'den ve $\psi'$'den kurulan iki atama aynı $w$ atamasıdır. Lemmaya göre $\overline{v}(\chi[\psi/p]) = \overline{w}(\chi) = \overline{v}(\chi[\psi'/p])$ olur. Bu, her $v$ için geçerlidir.
:::

::: lean prop:plf-replacement
:::

::: example ex:plf-replacement (De Morgan ile değiştirme)
$\varphi = \neg (p \wedge q) \to r$ olsun. Alt formülü $\neg (p \wedge q)$, $\neg p \vee \neg q$ formülüne denktir. Yeni bir $s$ değişkeniyle $\chi = s \to r$ alırsak $\varphi = \chi[\neg (p \wedge q)/s]$ olur ve @prop:plf-replacement önermesi bize $\varphi \equiv (\neg p \vee \neg q) \to r$ sonucunu verir. @fig:plf-replacement içindeki iki ağaç yalnızca gölgeli alt ağaçlarda birbirinden ayrılır.
:::

::: figure fig:plf-replacement {fig=f2-plf-replacement width=0.95}
Bir ağaçta değiştirme. $\varphi$ formülünün gölgeli alt ağacı $\psi = \neg (p \wedge q)$, ona denk olan $\psi' = \neg p \vee \neg q$ alt ağacıyla değiştirilir. Ağacın geri kalanı değişmez ve yeni $\varphi'$ formülü $\varphi$'ye denktir.
:::

## Denkliklerle hesap yapmak

Yerine koyma ve değiştirme birlikte, F1'in kullandığı formüller cebirini haklı çıkarır. Aşağıdaki zincirin her adımı, bir alt formülü ona denk bir alt formülle değiştirir. Kullanılan denklik, harflerin yerine formüller konmuş bir F1 yasasıdır (@prop:implication-as-or, @prop:stmt-laws, @prop:de-morgan-logic):
$$ p \to (q \to r) \ \equiv \ \neg p \vee (\neg q \vee r) \ \equiv \ (\neg p \vee \neg q) \vee r \ \equiv \ \neg (p \wedge q) \vee r \ \equiv \ (p \wedge q) \to r . $$
$\equiv$ formüller üzerinde bir denklik bağıntısı olduğundan (F1, Bölüm 6), ilk ve son formül birbirine denktir. İlk adım @prop:implication-as-or önermesini iki kez kullanır: bir kez bütün formül için, bir kez de içeride $q \to r$ parçası için. Bölüm 2 bu cebiri daha ileri götürür. Formüllerin denklik sınıflarını bir Boole cebirinin elemanları olarak ele alır.

::: check chk:plf-substitution
1. $((p \to q) \vee \neg p)[\neg q / p]$ ve $((p \to q) \vee \neg p)[q/p, p/q]$ formüllerini hesaplayın.
2. $(p \to q) \vee (q \to p)$ formülü bir totolojidir. $q$ yerine $\psi = (r \wedge s)$ konunca @prop:plf-substitution hangi totolojiyi verir?
3. Bir değiştirme zinciriyle $\neg (p \to q) \equiv p \wedge \neg q$ olduğunu gösterin.
:::
