---
title: Özet
source: content/F2-logic/01-propositional-formulas/summary.md
source_hash: "1e60156c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Semboller $p_0, p_1, \dots$ önerme değişkenleri, $\bot$ sabiti, $\neg, \wedge, \vee, \to, \leftrightarrow$ bağlaçları ve iki parantezdir (@def:plf-propositional-variable). Bir formül, bir kuruluş dizisinin son dizgisidir (@def:plf-formula). Her formül ya atomiktir, ya $\neg \psi$ biçimindedir, ya da daha kısa $\psi$ ve $\chi$ formülleriyle $(\psi \circ \chi)$ biçimindedir (@lem:plf-forms).
- Formüller nesne dilinin dizgileridir. Onlar hakkındaki, $\Rightarrow$, $\Leftrightarrow$ ve $\models$ ile yazılan ifadeler üst dildedir.
- Her formülde sol parantez sayısından sağ parantez sayısının çıkarılmasıyla elde edilen fark 0'dır. Boş olmayan ve yalnızca $\neg$ sembollerinden oluşmayan her öz başlangıç diliminde bu fark pozitiftir (@lem:plf-parenthesis-count). Bu yüzden bir formülün hiçbir öz başlangıç dilimi formül değildir (@cor:plf-no-prefix).
- Tek türlü okunabilirlik: bir formülün tek bir biçimi vardır ve parçaları tektir (@thm:plf-unique-readability); bu yüzden her formülün tek bir oluşum ağacı vardır. İspat, özyinelemeli iniş yöntemiyle çalışan @alg:plf-parse okuyucusudur. Polonya gösterimi parantezsiz de tek türlü okunabilir.
- Formüller üzerinde tümevarım, atomik durumdan ve her bağlaç için bir adımdan yola çıkarak bir özelliği bütün formüller için ispatlar (@thm:plf-induction-formulas). Formüller üzerinde özyineleme, bir fonksiyonu atomik formüllerdeki değeriyle ve her bağlaç için bir kuralla tanımlar (@thm:plf-recursion-formulas). Tek türlü okunabilirlik fonksiyonun iyi tanımlı olmasını sağlar. Alt formüller, derinlik ve değişkenler bu yolla tanımlanır (@def:plf-subformula).
- Bir $v$ doğruluk ataması, doğruluk tablolarına uyan ve bütün formüller üzerinde tanımlı tek bir $\overline{v}$ fonksiyonuna genişler (@thm:plf-valuation-extension). $\varphi$ formülünün değeri, yalnızca $v$'nin $\operatorname{var}(\varphi)$ üzerindeki değerlerine bağlıdır (@prop:plf-coincidence). @alg:plf-eval ve @alg:plf-truth-table değerleri ve tabloları hesaplar.
- $\Gamma$ kümesinin her formülünü sağlayan bir $v$ varsa $\Gamma$ sağlanabilirdir (@def:plf-satisfiable). $\Gamma$'yı sağlayan her $v$ aynı zamanda $\varphi$'yi sağlıyorsa $\Gamma \models \varphi$ yazılır (@def:plf-consequence). $\models \varphi$ ifadesi, $\varphi$'nin bir totoloji olduğunu söyler. Ancak ve ancak $\Gamma \cup \{\neg \varphi\}$ sağlanamazsa $\Gamma \models \varphi$ olur (@prop:plf-consequence-unsat); ancak ve ancak $\Gamma \models \varphi \to \psi$ ise $\Gamma \cup \{\varphi\} \models \psi$ olur (@prop:plf-semantic-deduction). F1'deki geçerli bir çıkarım, sonlu sayıda öncülü olan bir anlamsal sonuç bağıntısıdır.
- Yerine koyma, sonucu ve totolojileri korur (@prop:plf-substitution). Bu yüzden harflerle yazılmış bir yasa bütün formüller için geçerlidir. Bir alt formülü ona denk bir formülle değiştirmek, denk bir formül verir (@prop:plf-replacement).
- $n$ değişkenli $2^{2^n}$ doğruluk fonksiyonu vardır (@prop:plf-truth-function-count). $p$ ve $\wedge$ ile kurulan ve $n$ bağlaç içeren formüller Catalan sayılarıyla sayılır (@prop:plf-catalan). Bir doğruluk tablosu $2^n \ell$ mertebesinde zaman ister. Bu, çok değişkenli formüller için fazla büyüktür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\bot$ | falsum, değeri 0 olan sabit formül | @sec:plf-formulas |
| $\varphi \to \psi$ | bir formülün içindeki koşullu önerme bağlacı | @sec:plf-formulas |
| $\varphi \leftrightarrow \psi$ | bir formülün içindeki iki yönlü koşullu önerme bağlacı | @sec:plf-formulas |
| $\operatorname{Sub}(\varphi)$ | bir formülün alt formüllerinin kümesi | @sec:plf-induction |
| $\operatorname{var}(\varphi)$ | bir formülde geçen değişkenlerin kümesi | @sec:plf-induction |
| $\overline{v}$ | bir $v$ doğruluk atamasının bütün formüllere genişlemesi | @sec:plf-valuations |
| $\Gamma \models \varphi$ | $\varphi$, $\Gamma$'nın anlamsal sonucudur | @sec:plf-consequence |
| $\models \varphi$ | $\varphi$ bir totolojidir | @sec:plf-consequence |
| $\theta[\psi/p]$ | $\theta$ formülünde $p$'nin her bulunuşu yerine $\psi$ konularak elde edilen formül | @sec:plf-substitution |
