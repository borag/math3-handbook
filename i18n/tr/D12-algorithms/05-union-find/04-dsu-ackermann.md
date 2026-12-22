---
title: Ackermann fonksiyonu
source: content/D12-algorithms/05-union-find/04-dsu-ackermann.md
source_hash: "331239ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$t(j)$ kulesi, $x \mapsto 2^x$ dönüşümünün yinelenmesinden gelir. @sec:dsu-alpha içindeki daha iyi sınır, bu tür yinelemelerin her sonlu yığınından daha hızlı büyüyen bir fonksiyona ihtiyaç duyar. Ackermann fonksiyonu, her fonksiyonun bir öncekini yinelediği bir fonksiyon dizisi kurar.

::: definition def:dsu-ackermann (Ackermann fonksiyonu)
$k \geq 0$ ve $j \geq 0$ tam sayıları için **Ackermann fonksiyonu** (Ackermann's function) şöyledir:
$$ A_0(j) = j + 1, \qquad A_k(j) = A_{k-1}^{(j+1)}(j) \quad (k \geq 1) , $$
Burada $f^{(i)}$, $f$'nin $i$ kez uygulanmasıdır ve $f^{(0)}$ birim fonksiyondur.
:::

::: lean def:dsu-ackermann
:::

Yani $A_k$, $A_{k-1}$'i $j$'ye tam $j + 1$ kez uygular. $k$ düzeyi, yinelemenin kaç kez iç içe geçtiğini söyler. Bu biçim [@cormen2022, Kısım 19.4] içindeki biçimdir. Başka kitaplar aynı büyümeye sahip başka biçimler kullanır ve @sec:dsu-lean kısmı Mathlib'in biçimini gösterir.

::: proposition prop:dsu-ackermann-values (Ackermann fonksiyonunun değerleri)
Her $k \geq 0$ ve $j \geq 0$ için:

1. $A_k(j) > j$ ve $A_k$, $j$'ye göre kesin artandır;
2. $k \geq 1$ için $A_k(j) \geq A_{k-1}(j)$ olur ve eşitlik yalnızca $A_k(0) = 1$ olan $j = 0$ için geçerlidir;
3. $A_1(j) = 2j + 1$ ve $A_2(j) = 2^{j+1}(j + 1) - 1$ olur;
4. $A_3(1) = 2047$ ve $A_4(1) > 2^{2048}$ olur.
:::

::: proof
Özellik 1 için $k$ üzerinden tümevarım kullanın. $A_0$ iki özelliğe de sahiptir. $A_{k-1}$ bunlara sahipse, $A_{k-1}$'in her uygulanışı bir sayıyı büyütür, dolayısıyla $A_k(j) > j$ olur. $j < j'$ için $A_{k-1}^{(j+1)}$ yinelemesi artandır, bu yüzden $A_{k-1}^{(j+1)}(j) < A_{k-1}^{(j+1)}(j') \le A_{k-1}^{(j'+1)}(j')$ olur. Son adım geçerlidir, çünkü bir uygulama daha bir sayıyı büyütür.

Özellik 2 için şuna bakın: $A_k(j) = A_{k-1}^{(j+1)}(j)$, $A_{k-1}$'i en az bir kez uygular. Her ek uygulama sayıyı büyütür, bu yüzden $A_k(j) \ge A_{k-1}(j)$ olur ve eşitlik ancak ve ancak $j + 1 = 1$ ise vardır. O zaman $A_k(0) = A_{k-1}(0) = \dots = A_0(0) = 1$ olur.

Özellik 3 için şuna bakın: $A_0^{(i)}(j) = j + i$, dolayısıyla $A_1(j) = j + (j + 1) = 2j + 1$ olur. $i$ üzerinden tümevarımla $A_1^{(i)}(j) = 2^i (j + 1) - 1$ bulunur, çünkü $2(2^i(j + 1) - 1) + 1 = 2^{i+1}(j + 1) - 1$. $i = j + 1$ yazın.

Özellik 4 için şuna bakın: $A_3(1) = A_2(A_2(1)) = A_2(7) = 2^8 \cdot 8 - 1 = 2047$ olur. Sonra $A_4(1) = A_3(A_3(1)) = A_3(2047)$ olur. Özellik 2 gereğince bu sayı en az $A_2(2047) = 2^{2048} \cdot 2048 - 1 > 2^{2048}$ kadardır.
:::

::: lean prop:dsu-ackermann-values
:::

$A_4(1)$ için verilen sınır zayıftır. $A_3(2047)$, $A_2$'yi 2047'ye tam 2048 kez uygular ve her uygulama kabaca 2'nin o sayıncı kuvvetini alır. Yani $A_4(1)$, yaklaşık 2048 tane ikiden oluşan bir kuledir. @fig:dsu-ackermann içindeki resim değerleri, bir kulenin yüksekliğini sayan yinelenen logaritma ölçeğinde ölçer. $A_0$, $A_1$ ve $A_2$ değerleri tabana yakın kalır. $A_3(j)$, $j$'nin her adımında yaklaşık bir adım yükselir ve $A_4(1)$ resmin çok üstündedir.

::: figure fig:dsu-ackermann {fig=d12-dsu-ackermann width=0.9}
$k \le 3$ ve $j \le 6$ için $A_k(j)$ değerleri, $\log^{*}$ fonksiyonunun pürüzsüz bir biçimi ölçeğinde. Bu biçim, $0 < x \le 1$ için $x - 1$, $x > 1$ için ise $\log_2 x$ noktasındaki değerinin 1 fazlasıdır. Bu yüzden $t(j)$ kulesinde değeri $j$ olur. Ok, bu ölçekte 2052 civarındaki $A_4(1)$ değerini gösterir.
:::

## Ters fonksiyon

::: definition def:dsu-inverse-ackermann (Ters Ackermann fonksiyonu)
$n \geq 1$ tam sayısı için **ters Ackermann fonksiyonu** (inverse Ackermann function) şöyledir:
$$ \alpha(n) = \min \{ k \geq 0 : A_k(1) \geq n \} . $$
:::

::: lean def:dsu-inverse-ackermann
:::

$A_k(1)$ değerleri $k = 0, 1, 2, 3$ için 2, 3, 7, 2047'dir ve $A_4(1)$, $2^{2048}$'den büyüktür. Böylece $n \le 2$ için $\alpha(n) = 0$, $\alpha(3) = 1$, $4 \le n \le 7$ için $\alpha(n) = 2$ ve $8 \le n \le 2047$ için $\alpha(n) = 3$ olur. $\alpha$ fonksiyonu azalmaz ve sınırlı değildir: her $k$ için $\alpha(A_k(1) + 1) > k$.

::: proposition prop:dsu-alpha-small (Ters fonksiyon küçüktür)
$n \le 2^{2048}$ olan her $n$ için $\alpha(n) \le 4$ olur. Özellikle $n \le 10^{616}$ olan her $n$ için $\alpha(n) \le 4$ olur.
:::

::: proof
@prop:dsu-ackermann-values gereğince $A_4(1) > 2^{2048}$ olur, bu yüzden $n \le 2^{2048}$ olan her $n$ için $k = 4$, @def:dsu-inverse-ackermann içindeki kümededir. Ayrıca $10^{616} < 2^{2048}$ olur, çünkü $2^{2048}$ sayısının onluk tabanda 617 basamağı vardır.
:::

::: lean prop:dsu-alpha-small
:::

$10^{80}$ bitlik bir bilgisayar $10^{80}$'den çok eleman tutamaz, bu yüzden her gerçek kullanımda $\alpha(n) \le 4$ olur. Fonksiyon $\log^{*}$'dan daha yavaş büyür. $n \geq 2$ için $\alpha(n) \le \log^{*} n + 1$ olur, çünkü $k \geq 2$ için $A_k(1) \geq t(k - 1)$ olur (@exr:dsu-alpha-small).

## 1928 tarihli Ackermann fonksiyonu

W. Ackermann 1928'de üç argümanlı bir fonksiyon tanımladı [@ackermann1928]. Bu fonksiyon, bir programın hesaplayabildiği ama ilkel özyinelemeli olmayan bir fonksiyonun ilk örneğiydi. Kabaca, ilkel özyinelemeli fonksiyonlar, programların her döngü başlamadan önce tur sayısı belirlenmiş döngülerle hesapladığı fonksiyonlardır. Bunların her biri, sabit bir $k$ için $n \mapsto A_k(n)$ fonksiyonundan daha yavaş büyür, dolayısıyla $n \mapsto A_n(n)$ köşegeni bunlardan biri değildir. F5 ilkel özyinelemeyi ele alır ve @sec:dsu-lean kısmı bu önermenin Mathlib'deki ifadesini gösterir.

::: check chk:dsu-ackermann
1. $A_1(3)$, $A_2(2)$ ve $A_2(3)$ değerlerini hesaplayın.
2. $\alpha(5)$, $\alpha(100)$ ve $\alpha(10^6)$ değerlerini hesaplayın.
3. $A_3(0)$, $A_2(0)$'dan büyük müdür?
:::
