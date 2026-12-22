---
title: Özet
source: content/A3-groups/12-small-groups/summary.md
source_hash: "c6e04841"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sonlu bir grubun mertebe profili, her $d$ için mertebesi $d$ olan elemanlarının sayısını listeler (@def:cls-order-profile). Profil izomorfizmanın bir değişmezidir ve @alg:cls-order-profile onu bir tablodan hesaplar. Lagrange, Cauchy ve Sylow ile birlikte profil, bölümün ana aracıdır.
- Mertebesi asal $p$ olan bir grup devirlidir (@prop:cls-prime). Mertebesi $p^2$ olan bir grup $\mathbb{Z}/p^2$ ya da $\mathbb{Z}/p \times \mathbb{Z}/p$ grubudur (@prop:cls-p-squared).
- Tek sayı olan bir $p$ asalı için mertebesi $2p$ olan bir grup $\mathbb{Z}/2p$ ya da $D_p$ grubudur (@prop:cls-2p). $p < q$ olan asallar için mertebesi $pq$ olan bir grup, $p \nmid q - 1$ ise devirlidir. $p \mid q - 1$ ise bir grup daha vardır: $\mathbb{Z}/q \rtimes \mathbb{Z}/p$ (@thm:cls-pq).
- Mertebesi 8 olan beş grup vardır: $\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$, $(\mathbb{Z}/2)^3$, $D_4$ ve kuaterniyon grubu $Q_8$ (@thm:cls-order-eight).
- Mertebesi 12 olan beş grup vardır: $\mathbb{Z}/12$, $\mathbb{Z}/2 \times \mathbb{Z}/6$, $A_4$, $D_6$ ve disiklik grup $\mathrm{Dic}_3 = \mathbb{Z}/3 \rtimes \mathbb{Z}/4$ (@def:cls-dicyclic, @thm:cls-order-twelve). Sylow 3-alt gruplarının sayısı $n_3$ bu grupları ayırır: $n_3 = 4$ yalnızca $A_4$ için olur ve $A_4$, $S_4$ içindeki mertebesi 12 olan tek alt gruptur (@lem:cls-s4-twelve).
- Mertebesi en çok 15 olan 28 grup vardır (@thm:cls-table). Mertebesi aynı $n \leq 15$ olan iki grup, ancak ve ancak profilleri aynıysa izomorftur (@prop:cls-profiles-differ). @fig:cls-decision ise mertebesi 8 ya da 12 olan bir grubu en çok iki soruyla belirler. @alg:cls-isomorphic, iki küçük grubun izomorf olup olmadığını üreteçlerin görüntüleri üzerinde yapılan bir aramayla test eder.
- Her $p$ asalı için mertebesi $p^3$ olan beş grup (@prop:cls-p-cubed) ve mertebesi 16 olan on dört grup vardır. Mertebe 16'da profil artık belirleyici değildir: $\mathbb{Z}/4 \rtimes \mathbb{Z}/4$ ve $\mathbb{Z}/4 \times \mathbb{Z}/4$ aynı profile sahiptir (@ex:cls-sixteen). Sayılar 2'nin kuvvetlerinde hızla büyür ve mertebesi 2000'e kadar olan gruplar bilgisayarla listelenmiştir.
