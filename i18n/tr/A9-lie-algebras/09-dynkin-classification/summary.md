---
title: "Özet"
source: content/A9-lie-algebras/09-dynkin-classification/summary.md
source_hash: "6aa488c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir tabanın Cartan matrisinin elemanları $c_{ij} = \langle\alpha_i, \alpha_j\rangle$'dir (@def:dynk-cartan-matrix). Matris, kök sistemini izomorfizma farkıyla belirler (@thm:dynk-cartan-determines) ve esas minörleri pozitiftir (@prop:dynk-det).
- Coxeter çizgesinin $i$ ile $j$ arasında $c_{ij}c_{ji}$ ayrıtı vardır. Dynkin diyagramı daha kısa köklere doğru oklar ekler ve matrisle aynı bilgiyi içerir (@def:dynk-diagram). Ancak ve ancak kök sistemi indirgenemezse bağlantılıdır (@prop:dynk-connected).
- Bir tabanın birim vektörleri kabul edilebilir bir küme oluşturur. Çizgesinde döngü yoktur, bir köşede en çok üç ayrıt vardır ve zincirler büzülebilir (@lem:dynk-admissible-rules).
- Bağlantılı Dynkin diyagramları $A_n$, $B_n$, $C_n$, $D_n$, $E_6$, $E_7$, $E_8$, $F_4$ ve $G_2$'dir (@thm:dynk-diagrams). Üç kollu ağaçlar $1/p + 1/q + 1/r > 1$ eşitsizliğini sağlar.
- Bunların her biri, izomorfizma farkıyla tek bir indirgenemez kök sistemine aittir (@thm:dynk-root-systems). $F_4$, $E_8$, $E_7$ ve $E_6$'nın $48$, $240$, $126$ ve $72$ kökü vardır (@prop:dynk-exceptional-roots).
- İndirgenemez bir kök sisteminin yalnızca bir en yüksek kökü vardır ve ona her pozitif kökten, basit kökler ekleyerek ulaşırız (@prop:dynk-highest).
- Serre bağıntıları her yarı basit Lie cebirinde geçerlidir (@prop:dynk-serre-hold). İspatsız ifade edilen Serre teoremi, bunların, kök sistemi verilen kök sistemi olan yarı basit bir cebir tanımladığını söyler (@thm:dynk-serre).
- Kök sistemleri izomorf olan yarı basit cebirler izomorftur (@thm:dynk-isomorphism).
- $\mathbb{C}$ üzerindeki basit Lie cebirleri, dört klasik seri ile boyutları $14$, $52$, $78$, $133$ ve $248$ olan beş istisnai cebirdir (@thm:dynk-classification).
- A, D ve E diyagramları, sonlu sayıda ayrışmaz temsili olan sadakları da sınıflandırır (@prop:dynk-gabriel) ve katlama öteki tipleri verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $C = (c_{ij})$ | $(i, j)$ yerinde $\alpha_i$ ile $\alpha_j$'nin eşleme sayısı bulunan Cartan matrisi | @sec:dynk-cartan-matrix |
| $T_{p,q,r}$ | bir köşeyi paylaşan, $p$, $q$ ve $r$ köşeli üç kolu olan ağaç | @sec:dynk-classification-diagrams |
| $E_6$, $E_7$, $E_8$, $F_4$ | $G_2$ dışındaki istisnai kök sistemleri ve diyagramları | @sec:dynk-construction |
| $\theta$ | en yüksek kök | @sec:dynk-construction |
| $e_i$, $f_i$, $h_i$ | $\alpha_i$ basit köküne ait üreteçler | @sec:dynk-isomorphism |
| $L(C)$ | $C$'nin Serre bağıntılarıyla verilen Lie cebiri | @sec:dynk-isomorphism |
| $\mathfrak{e}_6$, $\mathfrak{e}_7$, $\mathfrak{e}_8$, $\mathfrak{f}_4$, $\mathfrak{g}_2$ | istisnai Lie cebirleri | @sec:dynk-classification |
| $N$ | pozitif köklerin sayısı | @sec:dynk-classification |
| $q(d)$ | bir sadağın kuadratik formu | @sec:dynk-ade |
