---
title: Özet
source: content/D7-extremal-combinatorics/06-set-systems/summary.md
source_hash: "da87b109"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathcal{P}([n])$ içindeki bir Sperner ailesi $\sum_F 1/\binom{n}{\lvert F \rvert} \le 1$ eşitsizliğini sağlar (@thm:sset-lym). Bu yüzden en çok $\binom{n}{\lfloor n/2 \rfloor}$ üyesi vardır ve eşitlik yalnızca en büyük büyüklükteki bir düzey için geçerlidir (@thm:sset-sperner).
- $\mathcal{P}([n])$, $\binom{n}{\lfloor n/2 \rfloor}$ simetrik zincire ayrılır (@thm:sset-symmetric-chains). Aynı tümevarım, uzunluğu en az 1 olan $n$ vektörün toplamlarından en çok bu sayıda toplamın, çapı 1 olan bir açık yuvarda bulunduğunu gösterir (@thm:sset-littlewood-offord).
- $n \ge 2k$ için $k$-kümelerden oluşan kesişen bir ailenin en çok $\binom{n-1}{k-1}$ üyesi vardır ve $n > 2k$ için bu sayıya yalnızca yıldızlar ulaşır (@thm:sset-ekr). İspat, bir çember üzerindeki yaylara bakar.
- Ortak bir eleman yoksa $n > 2k$ için sınır $\binom{n-1}{k-1} - \binom{n-k-1}{k-1} + 1$ olur (@thm:sset-hilton-milner). İspat, kaydırmaları (@def:sset-shift) ve $k$ üzerinde tümevarımı kullanır.
- Herhangi iki üyesinin en az $t$ ortak elemanı olan aileler için cevap, $\mathcal{F}_r$ ailelerinin en iyisidir (@thm:sset-ahlswede-khachatrian, ispatsız).
- Her $m \ge 1$ sayısının tek bir $\binom{a_k}{k} + \dots + \binom{a_s}{s}$ kaskadı vardır (@prop:sset-cascade). Kolleksikografik sıralamada $k$ büyüklüğündeki ilk $m$ kümenin gölgesinde $\partial_k(m)$ küme vardır (@prop:sset-first-sets) ve $m$ kümeden oluşan hiçbir ailenin gölgesi daha küçük değildir (@thm:sset-kruskal-katona).
- $x \ge k$ gerçek sayısı için $m = \binom{x}{k}$ ise gölgede en az $\binom{x}{k-1}$ küme vardır (@cor:sset-lovasz-form). Bu, kesişen aileler için olan sınırın ikinci bir ispatını verir.
- $[n]$ kümesinin alt kümelerinden oluşan bir aile, en az üye sayısı kadar küme parçalar. $\sum_{i<d} \binom{n}{i}$ sayısından fazla üye, $d$ elemanlı bir parçalanan kümenin varlığını zorunlu kılar (@thm:sset-sauer-shelah).
- Küpün köşelerinden oluşan, boş olmayan bir $\mathcal{A}$ kümesinin içinde en çok $\frac{1}{2} \lvert \mathcal{A} \rvert \log_2 \lvert \mathcal{A} \rvert$ ayrıt vardır (@thm:sset-edge-isoperimetry). Alt küpler bu sınıra ulaşır.
- Bitler üzerinde birkaç işlem, kolleksikografik sıralamada bir sonraki kümeyi verir (@alg:sset-colex).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[n]$ | $\{1, 2, \dots, n\}$ kümesi | @sec:sset-opening |
| $\binom{[n]}{k}$ | $[n]$ içindeki bütün $k$-kümelerin ailesi | @sec:sset-opening |
| $S_{ij}(\mathcal{F})$ | $\mathcal{F}$ ailesinin, $j$ yerine $i$ koyan kaydırması | @sec:sset-intersecting |
| $\partial \mathcal{F}$ | $k$-kümelerden oluşan bir ailenin gölgesi | @sec:sset-shadows |
| $\partial_k(m)$ | $k$ büyüklüğündeki ilk $m$ kümenin gölgesinin büyüklüğü | @sec:sset-shadows |
| $D_x(\mathcal{F})$ | $\mathcal{F}$ ailesinin $x$ elemanındaki aşağı kaydırması | @sec:sset-traces |
| $e(\mathcal{A})$ | küpün, her iki ucu $\mathcal{A}$ içinde olan ayrıtlarının sayısı | @sec:sset-traces |
| $N(\mathcal{A})$ | üyelerinin bütün komşularıyla birlikte $\mathcal{A}$ kümesi | @sec:sset-traces |
