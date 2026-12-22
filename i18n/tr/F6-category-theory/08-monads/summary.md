---
title: "Özet"
source: content/F6-category-theory/08-monads/summary.md
source_hash: "faf3c9a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathsf{Set}$ üzerindeki liste, belki, kuvvet kümesi ve etki monadlarının her birinin, bir birim yasasını ve bir birleşme yasasını sağlayan bir $\eta$ birimi ve bir $\mu$ çarpması vardır (@sec:mnd-examples, @def:mnd-monad). Komonad bunun dualidir.
- Bir kısmi sıralı küme üzerinde bir monad bir kapanış operatörüdür, dolayısıyla bir uzayın Kuratowski kapanışı bir monaddır (@prop:mnd-closure-operator). Her $F \dashv G$ eşlenikliği $G F$ monadını ve $F G$ komonadını verir (@thm:mnd-from-adjunction).
- $T$'nin bir cebiri, $a \circ \eta = 1$ ve $a \circ \mu = a \circ T(a)$ olan bir $a \colon T(X) \to X$ dönüşümüdür (@def:mnd-algebra). Liste cebirleri monoidlerdir (@thm:mnd-list-monoids), kuvvet kümesi cebirleri tam kafeslerdir (@prop:mnd-power-set-algebras).
- Kleisli kategorisinin morfizmaları $X \to T(Y)$ morfizmalarıdır (@def:mnd-kleisli). Belki monadı için bu, kısmi fonksiyonların kategorisidir (@prop:mnd-maybe-partial), kuvvet kümesi monadı için bağıntıların kategorisidir.
- Her monad, Eilenberg-Moore eşlenikliğinden ve Kleisli eşlenikliğinden gelir (@thm:mnd-eilenberg-moore). Monadı $T$ olan eşleniklikler arasında, karşılaştırma funktörleri gereğince, Kleisli eşlenikliği başlangıç, Eilenberg-Moore eşlenikliği son nesnedir (@thm:mnd-initial-terminal).
- Bir parçalanan koeşitleyiciyi her funktör korur (@def:mnd-split-coequalizer). Beck teoremi: bir sağ eşlenik, ancak ve ancak parçalanan koeşitleyicilere gönderdiği çiftlerin koeşitleyicilerini yaratıyorsa monadiktir (@thm:mnd-beck). Gruplar, değişmeli halkalar ve modüller $\mathsf{Set}$ üzerinde monadiktir (@prop:mnd-grp-monadic), uzaylar değildir (@prop:mnd-top-not-monadic).
- Ultrafiltreler $\mathsf{Set}$ üzerinde bir $\beta$ monadı oluşturur ve sonlu $X$ için $\beta X = X$'tir. Cebirleri kompakt Hausdorff uzaylarıdır (@thm:mnd-manes).
- Yan etkili bir program bir Kleisli morfizmasıdır ve bind, Kleisli bileşkesidir (@sec:mnd-programs). Durum monadı üstel eşleniklikten gelir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{C}_T$ | bir $\mathcal{C}$ kategorisi üzerindeki bir $T$ monadının Kleisli kategorisi | @sec:mnd-kleisli |
| $\mathcal{C}^T$ | bir $\mathcal{C}$ kategorisi üzerindeki bir $T$ monadının cebirlerinin Eilenberg-Moore kategorisi | @sec:mnd-kleisli |
