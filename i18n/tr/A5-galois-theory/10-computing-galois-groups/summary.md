---
title: Özet
source: content/A5-galois-theory/10-computing-galois-groups/summary.md
source_hash: "f1a3d0cb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $f = a\prod(x - \alpha_i)$ polinomunun diskriminantı $\Delta = a^{2n-2}\delta^2$ ifadesidir ve $\delta = \prod_{i<j}(\alpha_i - \alpha_j)$ olur (@def:cgal-discriminant). Diskriminant $K$ içindedir ve kökler kullanılmadan $f$ ile $f'$ polinomlarının resültantından elde edilir (@prop:cgal-cubic-formula, @alg:cgal-discriminant). $x^3 + px + q$ için diskriminant $-4p^3 - 27q^2$'dir.
- Köklerin bir $\sigma$ permütasyonu $\delta$'yı $\operatorname{sgn}(\sigma)\delta$'ya gönderir. Bu yüzden $f$'nin grubu, ancak ve ancak $\Delta$, $K$ içinde bir kare ise $A_n$ içinde yer alır (@thm:cgal-discriminant-square).
- İndirgenemez bir kübiğin grubu, $\Delta$ bir kare ise $A_3$, değilse $S_3$'tür (@thm:cgal-cubic). Kübik indirgenemez olmalıdır (@pit:cgal-cubic-reducible).
- $S_4$'ün geçişli alt grupları $S_4$, $A_4$, $D_4$, $C_4$ ve $V_4$'tür (@prop:cgal-transitive-s4). Kübik rezolvent, kökleri $\alpha_1\alpha_2 + \alpha_3\alpha_4$ ve bunun iki eşleniği olan kübiktir (@def:cgal-resolvent-cubic). Rasyonel kökleri ve $\Delta$, beş grubu birbirinden ayırır (@thm:cgal-quartic, @prop:cgal-c4-d4, @alg:cgal-quartic, @ex:cgal-quartic-groups).
- Dedekind teoremi: $p \nmid \Delta(f)$ ise $f$'nin $p$ modülündeki çarpanlarının dereceleri, grubun bir elemanının devir uzunluklarıdır (@thm:cgal-dedekind). Bu örüntüler grup için alt sınırlar verir ve iki örüntü çoğu zaman $S_n$'yi zorunlu kılar (@ex:cgal-quintic-s5). $x^4 + 1$ polinomu her asal modülünde indirgenebilirdir (@prop:cgal-x4-plus-1).
- Chebotarev teoremi: Frobenius sınıfı $C$ olan asalların yoğunluğu $\lvert C\rvert/\lvert G\rvert$'dir (@thm:cgal-chebotarev). Bu yüzden her devir tipi, $G$ içindeki payı kadar yoğunlukla bir örüntü olarak ortaya çıkar (@cor:cgal-frobenius-density). Örüntüleri birçok asal modülünde saymak, grup için bir tahmin verir.
- $f$'nin $n$ değişkenli bir $F$ polinomu için rezolventi, kökleri $F$'nin permüte edilmiş köklerdeki değerleri olan polinomdur. Her kök, $H$ sabitleyeninin bir yan kümesine karşılık gelir (@def:cgal-resolvent). Basit bir rasyonel kök, grubu $H$'nin bir eşleniğinin içine yerleştirir (@prop:cgal-resolvent-root). Rasyonel kökü basitse, altıncı dereceden rezolvent indirgenemez, beşinci dereceden bir polinomun çözülebilir olup olmadığına, yani grubunun $F_{20}$'nin bir eşleniği içinde yer alıp almadığına karar verir (@prop:cgal-quintic-f20, @prop:cgal-sextic-resolvent, @ex:cgal-sextic-four).
- Her sonlu değişmeli grup, bir siklotomik cismin bir alt cisminin Galois grubudur (@thm:cgal-abelian-inverse). Hilbert indirgenemezlik teoremi her $n$ için $S_n$'yi verir (@prop:cgal-hilbert-irreducibility). Her sonlu grubun $\mathbb{Q}$ üzerinde ortaya çıkıp çıkmadığı, açık olan ters Galois problemidir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\Delta(f)$, $\Delta$ | $f$'nin diskriminantı | @sec:cgal-discriminant |
| $\delta$ | $i < j$ için $\alpha_i - \alpha_j$ farklarının çarpımı | @sec:cgal-discriminant |
| $\theta_1, \theta_2, \theta_3$ | kübik rezolventin kökleri $\alpha_1\alpha_2 + \alpha_3\alpha_4$, $\alpha_1\alpha_3 + \alpha_2\alpha_4$, $\alpha_1\alpha_4 + \alpha_2\alpha_3$ | @sec:cgal-quartics |
| $R$ | dördüncü dereceden bir polinomun kübik rezolventi | @sec:cgal-quartics |
| $\tau F$ | değişkenleri $\tau$ ile permüte edilmiş $F$ polinomu | @sec:cgal-resolvents |
| $R_F$ | $f$'nin $F$ için rezolventi | @sec:cgal-resolvents |
| $F_{20}$ | $\mathbb{Z}/5$ üzerindeki $k \mapsto ak + b$ dönüşümlerinin grubu | @sec:cgal-resolvents |
