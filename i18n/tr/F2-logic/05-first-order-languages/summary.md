---
title: Özet
source: content/F2-logic/05-first-order-languages/summary.md
source_hash: "e1c82347"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Birinci mertebeden dil, sabit, fonksiyon ve bağıntı sembollerinden oluşan bir kümedir. Her fonksiyon ve bağıntı sembolünün bir argüman sayısı vardır (@def:fol-language). Değişkenler, bağlaçlar, $\forall$, $\exists$ ve $=$ her dilde aynıdır.
- Terimler, değişkenlerden ve sabit sembollerinden fonksiyon sembolleriyle, Polonya biçiminde kurulur (@def:fol-term). Ağırlıkların sayımı, bir terimin tek bir okunuşu olduğunu gösterir (@thm:fol-unique-readability).
- Formüller, atomik formüllerden bağlaçlar ve niceleyicilerle kurulur (@def:fol-formula) ve onların da tek bir okunuşu vardır (@prop:fol-formula-readability). $\forall x \, \psi$ ya da $\exists x \, \psi$ alt formülünün içindeki $x$ bulunuşu bağlıdır, diğerleri serbesttir (@def:fol-free-occurrence). Bir cümlede serbest bulunuş yoktur (@def:fol-sentence).
- Bir yapının boş olmayan bir evreni ve her sembolün bir yorumu vardır (@def:fol-structure). Tablolar sonlu yapıları verir ve tek bir ikili bağıntı sembolü için bir yapı, yönlü bir çizgedir.
- Tarski'nin özyinelemesi $\mathfrak{A} \models \varphi[s]$ ifadesini tanımlar ve bir niceleyicide her $a$ için $s(x \mid a)$ kullanılır (@def:fol-satisfaction). Yalnızca serbest değişkenler önemlidir (@thm:fol-coincidence), bu yüzden bir cümle bir yapıda doğru ya da yanlıştır. Sonlu bir yapıda @alg:fol-eval sağlamaya karar verir.
- Bir cümleler kümesinin modeli, bu cümlelerin her birini sağlar (@def:fol-model). $\Gamma$'yı sağlayan her yapı ve atama $\varphi$'yi de sağlıyorsa $\Gamma \models \varphi$ olur ve geçerli bir formül her yapıda her atama altında doğrudur (@def:fol-consequence). Cümleler “en az $n$ eleman” ve “tam $n$ eleman” diyebilir (@prop:fol-at-least-n).
- $\varphi[t/x]$ yerine koyması, $x$'in serbest bulunuşlarını değiştirir (@def:fol-term-substitution). $t$'nin hiçbir değişkeni yakalanmıyorsa (@def:fol-substitutable), $\varphi[t/x]$, $t$'nin değeri için $\varphi$'nin $x$ için söylediğini söyler (@thm:fol-substitution). Önce bağlı değişkenleri yeniden adlandırmak (@prop:fol-renaming) her yerine koymayı güvenli yapar.
- Alt yapılar niceleyicisiz formülleri korur (@prop:fol-substructure-qf) ve izomorfizmalar bütün formülleri korur (@thm:fol-isomorphism-invariance). Bu yüzden tek bir cümle iki yapının izomorf olmadığını gösterebilir. Yoğunluk, $(\mathbb{Z}, <)$ ile $(\mathbb{Q}, <)$ için bunu yapar.
- Her formül, bütün niceleyicileri başta olan bir formüle mantıksal olarak denktir (@thm:fol-prenex).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $c^{\mathfrak{A}}$ | bir sembolün $\mathfrak{A}$ yapısındaki yorumu; $f^{\mathfrak{A}}$ ve $R^{\mathfrak{A}}$ de aynı biçimde | @sec:fol-structures |
| $\operatorname{FV}(\varphi)$ | bir formülde serbest bulunuşu olan değişkenlerin kümesi | @sec:fol-formulas |
| $t^{\mathfrak{A}}[s]$ | bir terimin, bir değişken ataması altında bir yapıdaki değeri | @sec:fol-satisfaction |
| $\mathfrak{A} \models \varphi[s]$ | yapı, formülü değişken ataması altında sağlar | @sec:fol-satisfaction |
| $\Gamma \models \varphi$ | $\varphi$, birinci mertebeden mantıkta $\Gamma$'nın bir sonucudur | @sec:fol-models |
| $\varphi[t/x]$ | $x$'in her serbest bulunuşu $t$ terimiyle değiştirilmiş $\varphi$ formülü | @sec:fol-substitution |
| $\mathfrak{A} \cong \mathfrak{B}$ | yapılar izomorftur | @sec:fol-isomorphism |
