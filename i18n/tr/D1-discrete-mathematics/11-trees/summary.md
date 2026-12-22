---
title: Özet
source: content/D1-discrete-mathematics/11-trees/summary.md
source_hash: "a1c8b0ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Ağaç, döngüsü olmayan bağlantılı bir çizgedir; orman ise döngüsü olmayan bir çizgedir (@def:tree, @def:forest). $n$ köşeli ve $c$ bileşenli bir ormanın $n - c$ ayrıtı vardır.
- Bir ağacın altı betimlemesi birbiriyle uyuşur: bağlantılı ve döngüsüz; herhangi iki köşe arasında tek bir yol; bağlantılı ve $n - 1$ ayrıtlı; döngüsüz ve $n - 1$ ayrıtlı; bağlantılı ve her ayrıtı bir köprü; döngüsüz ve eklenen her yeni ayrıtı bir döngü kapatan (@thm:tree-characterizations).
- En az 2 köşeli bir ağacın en az 2 yaprağı vardır (@def:leaf, @prop:tree-two-leaves). Bir yaprağı silince geriye bir ağaç kalır ve ağaçlar üzerindeki tümevarımın adımı budur.
- Her bağlantılı çizgenin bir kapsayan ağacı vardır (@def:spanning-tree, @thm:spanning-tree-exists). Kapsayan ağacın dışındaki bir ayrıt tek bir döngü kapatır ve bu döngünün herhangi bir ayrıtı karşılığında çıkarılabilir.
- Bir kesimin en hafif ayrıtı, bir en küçük kapsayan ağaçta yer alır (@def:minimum-spanning-tree, @thm:cut-property). Kruskal algoritması ayrıtları en hafiften başlayarak alır ve döngü kapatmayanları tutar (@thm:kruskal-correct). Büyüklüğe göre birleştirme ve yol sıkıştırma ile birleştir-bul yapısı, sınamayı hızlı yapar (@alg:union-find). Prim algoritması bir yığın ile tek bir ağaç büyütür (@alg:prim).
- Köklü ağaçta kök dışındaki her köşenin bir ebeveyni vardır (@def:rooted-tree). $n$ köşeli ikili ağaçlar $C_n$ Catalan sayısı ile sayılır ve $n$ köşeli bir ikili ağacın yüksekliği en az $\log_2(n + 1) - 1$'dir.
- Prüfer kodu, uzunluğu $n - 2$ olan ve her $v$ köşesinin $\deg v - 1$ kez geçtiği bir kelimedir (@def:pruefer-code, @prop:tree-code-degree). Bu kod bir birebir eşlemedir, bu yüzden $n$ etiketli köşe üzerinde $n^{n-2}$ ağaç vardır (@thm:cayley-formula).
- Matris-ağaç teoremi, herhangi bir çizgenin kapsayan ağaçlarını, Laplace matrisinin bir determinantı ile sayar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\tau(G)$ | $G$ çizgesinin kapsayan ağaç sayısı | @sec:spanning-trees |
