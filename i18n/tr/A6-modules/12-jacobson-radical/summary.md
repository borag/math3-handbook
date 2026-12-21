---
title: Özet
source: content/A6-modules/12-jacobson-radical/summary.md
source_hash: "eedecf1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $J(R)$ Jacobson radikali, maksimal sol ideallerin kesişimidir (@def:jrad-jacobson-radical). Bu, her basit modülü sıfırlayan $x$ elemanlarının kümesidir. Ayrıca her $r$ için $1 - rx$ tersinir olacak şekildeki $x$ elemanlarının kümesidir. Bu küme iki yanlı bir idealdir ve maksimal sağ ideallerle de aynı küme elde edilir (@thm:jrad-characterizations). Örneğin $J(\mathbb{Z}/72) = (6)$ ve $J(\mathbb{Z}) = 0$.
- $x$ nilpotent ise $1 - x$ tersinirdir. Bir $u$ elemanı, ancak ve ancak $R/J(R)$ içindeki görüntüsü tersinir ise tersinirdir (@prop:jrad-unit-criterion). $J(R/J(R)) = 0$ olur (@prop:jrad-quotient).
- Bir nil ideal $J(R)$ içindedir (@def:jrad-nil-ideal, @prop:jrad-nil-in-radical). $J(T_n(k))$, kesin üst üçgensel matrislerden oluşur (@prop:jrad-triangular). $n = qm$ olsun; burada $q$, $p = \operatorname{char} k$ sayısının bir kuvveti ve $p \nmid m$ olsun. Bu durumda $J(k[C_n]) = (t^m - 1)$ olur (@prop:jrad-group-algebra).
- Nakayama lemması: $J(R)M = M$ olan sonlu üreteçli bir $M$ modülü $0$'dır (@thm:jrad-nakayama). $M/J(R)M$ modülünün üreteçleri, $M$ modülünün üreteçlerine kaldırılır (@cor:jrad-lift-generators). Yerel bir halka üzerinde minimal üreteç kümeleri, $M/\mathfrak{m}M$ modülünün tabanlarının kaldırmalarıdır (@prop:jrad-minimal-generators). Sonlu üreteçli projektif modüller serbesttir (@prop:jrad-local-free).
- Sol Artin halkasında $J(R)$ nilpotenttir (@thm:jrad-artinian-nilpotent) ve $R/J(R)$ yarı basit halkadır (@thm:jrad-semisimple-quotient). Sonlu boyutlu bir cebirde ancak ve ancak her $ax$ nilpotent ise $x \in J(A)$ olur. Karakteristik $0$ durumunda iz testi $J(A)$ idealini bulur (@prop:jrad-finite-dimensional, @alg:jrad-radical).
- Basit modüllerin bir toplamı ancak ve ancak sonlu ise Artin'dir ve ancak ve ancak sonlu ise Noether'dir (@lem:jrad-semisimple-chains). Bu yüzden sol Artin halkası üzerinde bir modül, ancak ve ancak Noether ise Artin'dir ve bu durumda sonlu uzunluklu olur. Özellikle halka sol Noether halkasıdır (@thm:jrad-hopkins-levitzki).
- İdempotentler, $a \mapsto 3a^2 - 2a^3$ adımıyla bir nil ideal modülünde kaldırılır (@thm:jrad-lifting-idempotents, @alg:jrad-lift). Tam ortogonal kümeler de aynı şekilde kaldırılır (@prop:jrad-lift-orthogonal). Sol Artin halkasında $P \mapsto P/J(R)P$ eşlemesi, esas ayrışmaz modülleri basit modüllerle eşleştirir (@def:jrad-principal-indecomposable, @prop:jrad-pim-simple).
