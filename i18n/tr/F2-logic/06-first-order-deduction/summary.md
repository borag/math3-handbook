---
title: Özet
source: content/F2-logic/06-first-order-deduction/summary.md
source_hash: "a18f400f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- ${\forall}\mathrm{E}$ kuralı $\forall x \, \varphi$ formülünden $\varphi[t/x]$ formülünü çıkarır, ${\forall}\mathrm{I}$ kuralı ise $\varphi$ formülünden $\forall x \, \varphi$ formülünü çıkarır (@def:fnd-forall-rules). Terimler yerine konabilir olmalıdır.
- ${\forall}\mathrm{I}$ kuralının özdeğişken koşulu, $x$'in öncülün hiçbir açık varsayımında serbest olmadığını söyler (@def:fnd-eigenvariable). Bu koşul, “$x$ keyfî olsun” sözünün biçimsel hâlidir. Koşul olmazsa kurallar yanlış cümleler türetir (@fig:fnd-faulty-forall).
- ${\exists}\mathrm{I}$ kuralı, bir $\varphi[t/x]$ örneğinden $\exists x \, \varphi$ formülünü çıkarır. ${\exists}\mathrm{E}$ kuralı, $\exists x \, \varphi$ formülünden ve $\varphi$'den $\psi$'ye varan bir türetimden $\psi$ formülünü türetir; bunun için $x$, $\psi$ içinde ve öbür açık varsayımlarda serbest olmamalıdır (@def:fnd-exists-rules). Bu kural, “$x$, ... olan bir eleman olsun” sözünün biçimsel hâlidir.
- Eşitlik kuralları, $t = t$ ve $t = u$ eşitliğinden $t$ yerine $u$ konmasıdır (@def:fnd-equality-rules). Simetri, geçişkenlik ve kongrüans bunlardan çıkar (@prop:fnd-equality-derived).
- Birinci mertebeden türetimler bu kuralları ve Bölüm 3'ün kurallarını kullanır (@def:fnd-derivable). Bu türetimler niceleyicilerin değilleme yasalarını (@prop:fnd-quantifier-negation), $\exists x \, \forall y \, \varphi \vdash \forall y \, \exists x \, \varphi$ yer değiştirmesini (@prop:fnd-exchange), içici formülünü (@prop:fnd-drinker) ve grupların aksiyomlarından gruplarla ilgili olguları (@prop:fnd-group-identity) türetir.
- Sağlamlık: $\Gamma \vdash \varphi$ ise $\Gamma \models \varphi$ olur (@thm:fnd-soundness). ${\forall}\mathrm{I}$ ve ${\exists}\mathrm{E}$ durumları çakışma lemmasını kullanır ve özdeğişken koşuluna gerek duyulan yer tam olarak burasıdır. Bir karşı model, hiçbir türetimin bulunmadığını ispatlar (@cor:fnd-countermodel).
- Bir teori bir cümle kümesidir; $\bot$ türetmiyorsa tutarlıdır (@def:fnd-consistent-theory). Modeli olan bir teori tutarlıdır (@cor:fnd-consistent-if-model). Çıkarım teoremi cümleler için doğrudur (@thm:fnd-deduction).
- Bir denetleyici, özdeğişken koşullarını kurallarla aynı yürüyüş içinde sınar ve yürürlükteki koşulların bir yığınını tutar (@alg:fnd-eigenvariable). Maliyeti, bir yol üzerindeki niceleyici adımlarının sayısıyla artar (@prop:fnd-check).
