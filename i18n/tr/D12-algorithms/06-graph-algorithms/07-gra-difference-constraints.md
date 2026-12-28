---
title: Fark kısıtları
source: content/D12-algorithms/06-graph-algorithms/07-gra-difference-constraints.md
source_hash: "48713a1d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir görev planı, “2. görev 1. görevden en çok 3 saat sonra başlar” ve “4. görev 2. görevden en az 3 saat önce başlar” gibi kurallar koyar. $x_i$, $i$ numaralı görevin başlangıcı olsun. Bu kurallar $x_2 - x_1 \le 3$ ve $x_4 - x_2 \le -3$ biçiminde yazılır. **Fark kısıtları sistemi** (system of difference constraints), $x_1, \dots, x_n$ bilinmeyenlerinde, $b$ gerçek sayılar olmak üzere $x_j - x_i \le b$ biçimindeki eşitsizliklerden oluşan sonlu bir kümedir. $x$ bir çözümse, her $c$ sabiti için $x + c$ de çözümdür, çünkü farklar değişmez.

Kısıt çizgesinde her bilinmeyen için bir $v_i$ köşesi vardır. Her $x_j - x_i \le b$ kısıtı için ağırlığı $b$ olan bir $(v_i, v_j)$ yayı vardır. Ayrıca fazladan bir $v_0$ köşesi vardır ve bu köşeden her $v_i$ köşesine ağırlığı 0 olan bir $(v_0, v_i)$ yayı gider. $x_j \le x_i + b$ eşitsizliği, $\delta(v_0, v_j) \le \delta(v_0, v_i) + w(v_i, v_j)$ üçgen eşitsizliğinin biçimindedir ve bütün fikir budur.

::: proposition prop:gra-difference-constraints (Fark kısıtları ve negatif döngüler) {lean="none: this library has only one direction, that a solution rules out a negative cycle, not the converse"}
Bir fark kısıtları sisteminin ancak ve ancak kısıt çizgesinde negatif döngü yoksa bir çözümü vardır. Bu durumda $x_i = \delta(v_0, v_i)$ bir çözümdür. $v_0$ köşesinden başlayan Bellman-Ford algoritması bu çözümü bulur ya da çözüm olmadığını bildirir. $m$ kısıt için bu işlem $O(n(n + m))$ adımda biter.
:::

::: proof
Negatif döngü olmasın. $v_0$ köşesi her köşeye ulaşır, bu yüzden her $\delta(v_0, v_i)$ sonludur. Her $x_j - x_i \le b$ kısıtı için, $v_i$ köşesine giden en kısa yolun ardından $(v_i, v_j)$ yayı gelirse $v_j$ köşesine giden bir yürüyüş elde ederiz. Bu yüzden $\delta(v_0, v_j) \le \delta(v_0, v_i) + b$ olur. Böylece $x_i = \delta(v_0, v_i)$ her kısıtı sağlar.

$C = (v_{i_0}, v_{i_1}, \dots, v_{i_k} = v_{i_0})$ negatif bir döngü olsun. Hiçbir yay $v_0$ köşesine girmediği için döngü $v_0$ köşesinden geçmez. Yaylarının her biri bir $x_{i_t} - x_{i_{t-1}} \le b_t$ kısıtıdır. Herhangi bir $x$ için bu $k$ eşitsizliği toplayın. Sol taraflar toplamı 0 eder, sağ taraflar toplamı $w(C) < 0$ eder. Demek ki hiçbir $x$ hepsini birden sağlamaz. Kısıt çizgesinin $n + 1$ köşesi ve $m + n$ yayı vardır, bu yüzden sınırı @thm:gra-bellman-ford verir.
:::

@fig:gra-difference-constraints, dört bilinmeyenli beş kısıtı gösteriyor. Bellman-Ford algoritması $x = (-3, 0, -2, -3)$ sonucunu verir ve her kısıt sağlanır, bunlardan dördü eşitlikle sağlanır. Son sınır olan $-3$ değeri $-4$ yapılırsa $v_1, v_2, v_4, v_1$ döngüsünün ağırlığı $3 - 4 + 0 = -1$ olur. Gerçekten de $x_2 - x_1 \le 3$, $x_4 - x_2 \le -4$ ve $x_1 - x_4 \le 0$ eşitsizliklerinin toplamı $0 \le -1$ verir, bu yüzden o sistemin çözümü yoktur. Go paketindeki `SolveDifference` fonksiyonu çizgeyi kurar ve `BellmanFord` fonksiyonunu çalıştırır. Testi, çözümün her kısıtını kontrol eder ve rastgele sistemlerde kararı Floyd-Warshall ile karşılaştırır.

::: figure fig:gra-difference-constraints {fig=d12-gra-difference-constraints width=0.9}
Solda: $x_2 - x_1 \le 3$, $x_3 - x_2 \le -2$, $x_4 - x_3 \le 1$, $x_1 - x_4 \le 0$ ve $x_4 - x_2 \le -3$ kısıtları. Sağda: fazladan $v_0$ köşesi ve ağırlığı 0 olan kesikli yaylarıyla kısıt çizgesi. Her $v_i$ köşesi $\delta(v_0, v_i)$ değerini taşır, yani $x = (-3, 0, -2, -3)$ çözümünü.
:::

$x_i \le b$ ya da $x_i \ge b$ biçimindeki kısıtlar da uyar: bunlar bir $x_0$ bilinmeyeni daha eklenerek $x_i - x_0 \le b$ ve $x_0 - x_i \le -b$ olur ve çözüm $x_0 = 0$ olacak şekilde kaydırılır. Doğrusal bir program genel doğrusal eşitsizliklere izin verir. Fark sistemleri, en kısa yolların çözdüğü özel durumdur ve genel durumu C7 ele alır.

::: check chk:gra-difference-constraints
1. $x_2 - x_1 \le 1$, $x_3 - x_2 \le 1$, $x_1 - x_3 \le -3$ kısıtlarının kısıt çizgesini yazın. Sistemin çözümü var mı?
2. @fig:gra-difference-constraints içindeki sistemin hangi çözümünde $x_2 = 10$ olur?
:::
