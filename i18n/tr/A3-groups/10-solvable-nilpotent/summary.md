---
title: Özet
source: content/A3-groups/10-solvable-nilpotent/summary.md
source_hash: "b263e9cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir grubun değişmeli çarpanlı bir alt normal serisi varsa grup çözülebilirdir (@def:solv-solvable). $G^{(i+1)} = (G^{(i)})'$ ile tanımlanan türetilmiş seri (@def:solv-derived-series) normal alt gruplardan oluşur (@lem:solv-derived-normal) ve $G$ ancak ve ancak bu seri $\{e\}$'ye ulaşıyorsa çözülebilirdir (@prop:solv-derived-criterion). Sonlu bir grup ancak ve ancak bileşim çarpanlarının mertebesi asalsa çözülebilirdir (@prop:solv-composition).
- $S_n$ ancak ve ancak $n \leq 4$ ise çözülebilirdir. $n \geq 5$ için türetilmiş seri $A_n$'de durur (@thm:solv-sn). @alg:solv-derived-series, bir permütasyon grubunun türetilmiş serisini üreteçlerinden hesaplar ve küp grubu çözülebilir değildir.
- Çözülebilir grupların alt grupları ve bölüm grupları çözülebilirdir. Çözülebilir bir grubun çözülebilir bir grup tarafından genişlemesi de çözülebilirdir (@thm:solv-closure). Mertebesi $pq$ ve $p^2 q$ olan gruplar çözülebilirdir (@cor:solv-pq).
- Bir polinom ancak ve ancak Galois grubu çözülebilirse köklerle çözülebilirdir. $x^5 - 4x + 2$ beşinci dereceden polinomunun Galois grubu $S_5$'tir ve köklerle yazılabilen bir formülü yoktur (@sec:solv-galois).
- Bir grubun merkezî serisi varsa grup nilpotenttir (@def:solv-central-series, @def:solv-nilpotent). Alt merkezî seri aşağı iner, üst merkezî seri yukarı çıkar (@def:solv-lower-central, @def:solv-upper-central). İkisi de uçlarına aynı sayıda adımda ulaşır ve bu sayıya sınıf denir (@prop:solv-lower-upper, @def:solv-class). Nilpotent gruplar çözülebilirdir (@prop:solv-nilpotent-solvable) ve $S_3$ bunun karşıtının doğru olmadığını gösterir.
- $Q_8$, $D_4$ ve Heisenberg gruplarının sınıfı 2'dir, $D_{2^k}$ grubunun sınıfı $k$'dir. $D_n$ ancak ve ancak $n$ ikinin bir kuvvetiyse nilpotenttir (@ex:solv-dihedral). Her sonlu $p$-grubu nilpotenttir (@prop:solv-p-group-nilpotent).
- Nilpotent bir grupta her has alt grup, kendi normalleyeninden küçüktür (@prop:solv-normalizers-grow). Sonlu bir grup ancak ve ancak Sylow alt gruplarının direkt çarpımıysa nilpotenttir (@thm:solv-finite-nilpotent).
- Burnside teoremi, mertebesi $p^a q^b$ olan grupların çözülebilir olduğunu söyler (@thm:solv-burnside). Feit-Thompson teoremi ise mertebesi tek sayı olan grupların çözülebilir olduğunu söyler (@thm:solv-feit-thompson). Çözülebilir bir basit grubun mertebesi asaldır (@lem:solv-simple).
