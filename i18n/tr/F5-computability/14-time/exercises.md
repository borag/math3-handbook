---
title: Alıştırmalar
source: content/F5-computability/14-time/exercises.md
source_hash: "c8098c1c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pnp-successor {level=1}
Succ makinesinin $n \ge 1$ uzunluğundaki $2^n$ kelime üzerindeki ortalama adım sayısını bulun ve onu $t_{\mathrm{Succ}}(n)$ ile karşılaştırın.
:::

::: exercise exr:pnp-polynomial {level=1}
$t_1 = O(t_2)$ iken $\mathrm{TIME}(t_1) \subseteq \mathrm{TIME}(t_2)$ olduğunu ve P'nin birleşim, kesişim ve tümleyen altında kapalı olduğunu gösterin.
:::

::: exercise exr:pnp-bh {level=1}
$\langle \mathrm{Pal} \rangle \# 0110 \# 1^{10}$ kelimesi $\mathrm{BH}$ içinde midir? $1^{10}$ yerine $1^{16}$ alınırsa $\mathrm{BH}$ içinde midir?
:::

::: exercise exr:pnp-pal-two-tapes {level=2}
@sec:turm-variants kısmındaki Pal2 gibi çalışan iki şeritli bir makinenin tablosunu yazın ve makinenin $n$ uzunluğundaki her kelimede $3n + 4$ adım attığını gösterin.
:::

::: exercise exr:pnp-simulation {level=2}
@eq:turm-square-bound sınırını $t = 3n + 4$ ve $k = 2$ alarak Pal2 için $0^{64}$ üzerinde hesaplayın ve onu simülasyonun $26\,467$ adımıyla karşılaştırın.
:::

::: exercise exr:pnp-np-sigma {level=2}
NP'nin birleşim ve kesişim altında kapalı olduğunu ve $A \le_p B$ ile $B \in \mathrm{NP}$ iken $A \in \mathrm{NP}$ olduğunu gösterin.
:::

::: exercise exr:pnp-two-step {level=2}
Parity'nin $u = 1$, $m = 0$ ve $T = 2$ için tablosundaki tümceleri @eq:pnp-tableau-count ile sayın. Formül sağlanabilir mi?
:::

::: exercise exr:pnp-unit-add {level=2}
$P$, $\mathrm{mul}$ içermeyen ve ikili uzunluğu $n$ olan girdilerde $U$ birim maliyetiyle çalışan bir yazmaç programı olsun. Logaritmik maliyetinin en çok $U(1 + 3(n + U))$ olduğunu gösterin.
:::

::: exercise exr:pnp-bh-exp {level=2}
$\mathrm{BH}_2$ kümesine $2^{O(m)}$ zamanda karar verildiğini gösterin. Burada $m$ girdinin uzunluğudur.
:::

::: exercise exr:pnp-multitape-general {level=2}
$1 \le n \le t$ iken @thm:turm-multitape teoremindeki tek şeritli makinenin temizlikten önce en çok $(4k + 23) t^2$ adım attığını gösterin. $t < n$ olduğunda ne olur?
:::

::: exercise exr:pnp-register-div {level=3}
$R_k > 0$ için $R_i = \lfloor R_j / R_k \rfloor$ değerini atayan $\mathrm{div}(i, j, k)$ komutunu ekleyin. @thm:pnp-register-cost teoreminin 1. maddesini okulda öğretilen bölme yöntemiyle genişletin.
:::

::: exercise exr:pnp-two-way-tableau {level=3}
İki yönlü şeridi olan bir makine için sınırlı tabloyu, $-T, \dots, T$ hücreleriyle doğrudan yazın. Kaç tümcesi vardır?
:::

::: exercise exr:pnp-conp {level=3}
Bir NP-tam küme coNP içindeyse $\mathrm{NP} = \mathrm{coNP}$ olduğunu gösterin.
:::

::: exercise exr:pnp-bh-np-complete {level=3}
$|y| = t$ olan bir $y$ için $M$ makinesinin $x \# y$ üzerinde $t$ adım içinde durduğu $\langle M \rangle \# x \# 1^t$ kelimelerinin kümesi $\mathrm{BH}_N$ olsun. $\mathrm{BH}_N$ kümesinin NP-tam olduğunu gösterin.
:::

::: exercise exr:pnp-cook1971 {level=4 source=cook1971}
Cook, coNP adlandırılmadan önce, disjonktif normal biçimdeki totolojileri tanımanın sağlanabilirlik kadar zor olduğunu gösterdi. Bu totolojilerin coNP-tam bir küme oluşturduğunu @thm:ckl-cook-levin teoreminden ispatlayın.
:::

::: exercise exr:pnp-baker1975 {level=4 source=baker1975}
@sec:pnp-relativize kısmındaki $B$ inşasını yapın. Makinelerin hangi kelimeleri sorguladığını kesinleştirin ve $L_B \notin \mathrm{P}^B$ olduğunu gösterin.
:::

::: exercise exr:pnp-compute {level=2 compute=true}
`examples/F5/time` Go paketini kullanın.

1. $4$ uzunluğundaki her kelime için Parity tablosunu $T = 5$ ile kurun ve çözün. Kaçı sağlanabilirdir?
2. $m = 4$ serbest hücreli Parity'nin tümce sayısını $T = 5, \dots, 10$ için yazdırın ve @eq:pnp-tableau-count ile karşılaştırın. $N / (T + 1)^2$ neye yakınsar?
:::

::: exercise exr:pnp-lean {level=2 lean=true}
Mathlib'de, `Bool` üzerindeki birim fonksiyonun `Turing.idComputableInPolyTime` ile polinom zamanda hesaplanabilir olduğunu ve zaman sınırının sabit $1$ polinomu olduğunu gösterin.
:::

::: lean exr:pnp-lean
:::
