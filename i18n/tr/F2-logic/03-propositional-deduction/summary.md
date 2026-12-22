---
title: Özet
source: content/F2-logic/03-propositional-deduction/summary.md
source_hash: "1a1fded4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir ispat sistemi, bir algoritmanın denetleyebileceği sonlu ispatlara sahiptir ve sağlam ve tam olmalıdır (@sec:pnd-why). Bir tablonun $2^n$ satırı vardır ve niceleyiciler için bir biçimi yoktur, bir ispat ise kısa olabilir.
- Bir türetim, çıkarım kurallarıyla kurulan bir formül ağacıdır (@def:pnd-rule, @def:pnd-derivation). Etiketler, bir kuralın hangi varsayımları kapattığını kaydeder ve açık varsayımlar diğerleridir (@def:pnd-open-assumption). $\Gamma \vdash \varphi$, $\varphi$ için bir türetimin bütün açık varsayımlarının $\Gamma$ içinde olduğu anlamına gelir (@def:pnd-derivable).
- Her bağlacın giriş ve eleme kuralları vardır (@fig:pnd-rule-chart). ${\to}\mathrm{I}$ bir varsayımı kapatır, ${\to}\mathrm{E}$ modus ponens'tir, ${\vee}\mathrm{E}$ durumlara ayırarak ispattır ve ${\bot}\mathrm{E}$, $\bot$ formülünden herhangi bir formülü sonuç olarak çıkarır. $\neg \varphi$, $\varphi \to \bot$ yerine kullanılır ve $\varphi \leftrightarrow \psi$, iki koşullu önermenin tümel evetlemesi yerine kullanılır.
- RAA kuralı, $\neg \varphi$ varsayımından $\bot$ türeten bir türetimden $\varphi$ sonucunu çıkarır. Onunla $\varphi \vee \neg \varphi$, $\neg \neg \varphi \to \varphi$ ve Peirce yasasını türetiriz (@prop:pnd-excluded-middle, @prop:pnd-double-negation, @prop:pnd-peirce). Onsuz sezgici mantığı elde ederiz (@def:pnd-intuitionistic). Bu mantık $\neg \neg (p \vee \neg p)$ formülünü türetir ama $p \vee \neg p$ formülünü türetmez.
- Türetimler hakkındaki teoremler türetimler üzerinde tümevarımla ispatlanır (@lem:pnd-induction-derivations): zayıflatma, kullanılan varsayımların sonluluğu, kesme ve $\Gamma \cup \{\varphi\} \vdash \psi \iff \Gamma \vdash \varphi \to \psi$ (@prop:pnd-weakening, @prop:pnd-finite-assumptions, @prop:pnd-cut, @prop:pnd-move-assumption). Modus tollens ve De Morgan yasaları (@prop:pnd-de-morgan) gibi türetilmiş kurallar, türetimlerin kısaltmalarıdır.
- Bir Hilbert sistemi, üç aksiyom şemasına ve modus ponens'e sahiptir (@def:pnd-hilbert-system). Çıkarım teoremi (@thm:pnd-deduction) tam da H1 ile H2'ye ihtiyaç duyar. Sistem, yalnızca $\to$ ve $\bot$ ile kurulan formüllerde doğal çıkarımla aynı formülleri türetir (@thm:pnd-hilbert-equivalent, @alg:pnd-hilbert-to-nd).
- @alg:pnd-check, bir türetimi kökten yukarı doğru, bir etiket kapsamıyla ve doğrusal zamanda denetler (@prop:pnd-check). Kutulu, numaralı satırlardan oluşan düzen, ağaçla aynı bilgiyi taşır.
- Lean'de kurallar terimlerdir: ${\to}\mathrm{I}$ `fun`, ${\to}\mathrm{E}$ uygulama ve RAA `Classical.byContradiction` olur (@sec:pnd-lean).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Gamma \vdash \varphi$ | $\varphi$, doğal çıkarımda $\Gamma$ kümesinden türetilebilir | @sec:pnd-trees |
| $\vdash \varphi$ | $\varphi$, hiçbir varsayım olmadan türetilebilir | @sec:pnd-trees |
| $\Gamma \vdash_{\mathrm{i}} \varphi$ | $\varphi$, RAA olmadan $\Gamma$ kümesinden türetilebilir | @sec:pnd-classical |
| $\Gamma \vdash_{\mathrm{H}} \varphi$ | $\varphi$, Hilbert sisteminde $\Gamma$ kümesinden türetilebilir | @sec:pnd-hilbert |
