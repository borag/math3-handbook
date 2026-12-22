---
title: Çözülebilir ve nilpotent gruplar
source: content/A3-groups/10-solvable-nilpotent/index.md
source_hash: "4f285e45"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S_4$ grubunu bir soğan gibi soyun. Komütatör alt grubu $A_4$'tür, $A_4$'ün komütatör alt grubu Klein grubu $V$'dir ve $V$ değişmelidir. Her adımda soyulan katman değişmeli bir gruptur: önce $\mathbb{Z}/2$, sonra $\mathbb{Z}/3$, sonra $V$. @fig:solv-opening katmanları, $S_4$'ün 24 elemanı nokta olarak çizilmiş biçimde gösterir.

::: figure fig:solv-opening {fig=a3-solv-opening width=0.85}
Katmanlar hâlinde $S_4$ grubu. Şeklin ortası birim elemandır, iç disk $V$'dir, orta disk $A_4$'tür ve dış disk $S_4$'tür. Noktalar her halkadaki elemanları sayar: 1, 3, 8 ve 12. Her halka, türetilmiş serinin iki terimi arasındaki farktır ve sağdaki bölüm grupları değişmelidir.
:::

Bu biçimde birim elemana kadar soyulabilen bir grup çözülebilirdir ve $S_5$ için soyma erken durur. Bu bölümde çözülebilir grupları, onlarla yakından ilişkili nilpotent grupları ve adın nedenini inceliyoruz: Galois, bir denklemin ancak ve ancak grubu çözülebilir ise köklerle çözülebildiğini gösterdi. Permütasyon gruplarının katmanlarını, $S_4$'ten Rubik küpüne kadar, programla hesaplıyoruz ve sonlu nilpotent grupların tam olarak mertebesi bir asal kuvveti olan grupların direkt çarpımları olduğunu buluyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir grubun çözülebilir olup olmadığına, çarpanları değişmeli bir seriden ya da türetilmiş serisinden karar vermek;
- bir permütasyon grubunun türetilmiş serisini elle ve programla hesaplamak;
- çözülebilir grupların alt gruplarının, bölüm gruplarının ve genişlemelerinin çözülebilir olduğunu, mertebesi $pq$ ve $p^2 q$ olan grupların da çözülebilir olduğunu ispatlamak;
- $S_5$'in neden çözülebilir olmadığını ve bunun beşinci dereceden denklem için ne anlama geldiğini açıklamak;
- bir grubun alt merkezî serisini, üst merkezî serisini ve nilpotentlik sınıfını bulmak;
- sonlu $p$-gruplarının nilpotent olduğunu ve sonlu bir grubun ancak ve ancak Sylow alt gruplarının çarpımı ise nilpotent olduğunu ispatlamak;
- Burnside teoremini ve Feit-Thompson teoremini ifade etmek ve bir grubun çözülebilir olduğunu göstermek için kullanmak.

## Ön koşullar

Bölüm 3'ten [[commutator|komütatör]]ler ve [[commutator-subgroup|komütatör alt grubu]] (@def:hom-commutator-subgroup, @prop:hom-abelianization), izomorfizma teoremleri (@thm:hom-first-isomorphism, @thm:hom-third-isomorphism) ve [[center-of-group|merkez]] gerekir. Bölüm 4 ve 5'ten bir $p$-grubunun merkezi (@prop:act-p-group-center), [[normalizer|normalleyen]]ler ve Sylow teoremleri (@thm:syl-third, @prop:syl-normalizer-self) gerekir. Bölüm 6'dan $A_n$'nin basitliği (@thm:alt-an-simple) ve Schreier-Sims algoritması (@alg:alt-schreier-sims) gerekir. Bölüm 9'dan alt normal seriler ve bileşim çarpanları (@def:jh-composition-series, @thm:jh-jordan-holder) gerekir.
