---
title: Çözümler
source: content/F5-computability/14-time/solutions.md
source_hash: "67900ad4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pnp-time
1. $5 \cdot 6 / 2 + 1 = 16$, $0000$, $0110$, $1001$ ve $1111$ girdilerinde.
2. $x = 2^n - 1$ sayısının uzunluğu $n$'dir ve makine onda $2^n$ adım atar, bu yüzden süre $2^n$'dir.
3. $R_1$ üç kez anılır ve $\ell(12) = 4$ olduğundan $1 + 3 \cdot 4 = 13$ bulunur.
:::

::: answer chk:pnp-invariance
1. $O(t^2) = O(n^4)$, üs $4$'tür.
2. $i = j$ ya da $i = k$ ise $R_i$ yazmak, hâlâ okunmakta olan bir işlenenin üzerine yazar ve onu bozar.
3. $256$; birim maliyet $13$'tür.
:::

::: answer chk:pnp-feasible
1. İkili bir sayaç $1$'leri sayar. Ters dönüşüm, uzunluğu $k$ olan bir ikili yazılış için $t \ge 2^{k - 1}$ simge yazar.
2. $N$'nin $p(|u|) < 2^{|u|}$ olan bir $u$ kodunu bulmak için.
3. Yazıldığı gibi olmaz, çünkü $D$'nin zaman sınırını kullanır. Saatler olmadan @thm:halt-halting ispatına dönüşür.
:::

::: answer chk:pnp-cook-levin
1. Değişmezden dolayı her satırda tek bir kafa vardır, bu yüzden bu tür pencereler hiç oluşmaz ve $f$'nin onlarda tanımlı olması gerekmez.
2. $(2 + 1)^2 \cdot 12 = 108$.
3. $x \# y$'yi tutmak için $T \ge n + p(n)$ gerekir. O zaman $T$ adım içinde durmak, $p(n)$ adım içinde durmak demek olmalıdır.
:::

::: answer chk:pnp-relativize
1. Kâhinle, bir adımlık tek bir sorgu üyeliğe karar verir. Kâhin olmadan @prop:pnp-bounded-halting-decidable geçerlidir.
2. $i$. aşamada eklenen kelime, önceki makinelerin gördüğü cevapları değiştirmesin diye.
:::

## Alıştırmalar

::: solution exr:pnp-successor
@prop:turm-binary-successor gereğince ortalama $2n + 2 + 2^{-n}$'dir, oysa $t_{\mathrm{Succ}}(n) = 2n + 3$'tür.
:::

::: solution exr:pnp-polynomial
İlk iddia $O$'nun geçişkenliğidir. Tümleyen için sona $0$ ile $1$'in yerlerini değiştiren satırlar ekleyin, bu iki adım daha eder. Birleşim ve kesişim için iki şeritli bir makine, girdinin her kopyasında bir makineyi çalıştırır ve cevapları birleştirir. @thm:pnp-multitape tek şeritli makineyi verir.
:::

::: solution exr:pnp-bh
Pal, $0110$ palindromunda $16$ adım alır, bu yüzden ilk kelime $\mathrm{BH}$'de değildir, ikincisi ise oradadır.
:::

::: solution exr:pnp-pal-two-tapes
$p, (a, b) \mapsto (a', b'), D_1 D_2, p'$ biçimindeki bir satır iki şeride de etki eder. $\mathit{copy}$ durumunda $(x, \sqcup) \mapsto (x, x)$, RR ve $(\sqcup, \sqcup)$, LL ile $\mathit{rewind}$ durumuna geçilir: $n + 1$ adım. $\mathit{rewind}$ girdi üzerinde LS ile ilerler, sonra RS ile $\mathit{cmp}$ durumuna geçer: $n + 1$ adım. $\mathit{cmp}$ durumunda $(x, x) \mapsto (\sqcup, x)$, RL ve $x \ne y$ için $(x, y) \mapsto (\sqcup, y)$, RS ile $\mathit{rej}$ durumuna geçilir. $\mathit{rej}$ geri kalanı RS ile siler. Bu $n$ adımdır. $(\sqcup, y)$ üzerinde $\mathit{cmp}$ $1$ yazar, $\mathit{rej}$ $0$ yazar ve sola gidip $\mathit{fin}$ durumuna geçer. $\mathit{fin}$ sağa gider ve durur: $2$ adım. Toplam her kelimede $3n + 4$'tür.
:::

::: solution exr:pnp-simulation
$197 \cdot (128 + 392 + 4 + 5) + 131 = 104\,344$, yani $26\,467$'nin yaklaşık dört katı. Sınır, işaretçilerin her turda dışarı doğru hareket etmesine izin verir, oysa gerçekte etmezler.
:::

::: solution exr:pnp-np-sigma
$A \cup B$ için sertifika, bir doğrulayıcıyı adlandıran bir bit ve ardından onun sertifikasıdır. $A \cap B$ için sertifika bir ikilidir. $f$, $A$'yı $B$'ye $r(n)$ zamanda indirgiyorsa, $V_B(f(x), y)$, uzunluğu $p(r(|x|))$ olan sertifikalarla $A$ için bir doğrulayıcıdır.
:::

::: solution exr:pnp-two-step
$9 \cdot 67 + 3 + 2(126 + 270) + 1 = 1399$. Parity, $1$ girdisinde $2$ adım sonra durur, bu yüzden formül sağlanabilirdir.
:::

::: solution exr:pnp-unit-add
$\mathrm{inc}$ ve $\mathrm{add}$ en uzun yazmacı en çok bir basamak uzatır, diğerleri hiçbir yazmacı en uzun yazmaçtan daha uzun yapmaz. Bu yüzden her yazmacın en çok $n + U$ basamağı vardır ve her komut en çok $1 + 3(n + U)$ maliyetlidir.
:::

::: solution exr:pnp-bh-exp
İkili bir sayaçla, simüle edilen $t < 2^m$ adımın her biri $O(m)$ maliyetlidir. Üç şeritte bu $O(m 2^m)$, tek şeritte onun karesidir.
:::

::: solution exr:pnp-multitape-general
$n \le t$ ve $t + 1 \le 2t$ ile $(t + 1)(4t + 2k + 5) \le 8t^2 + (4k + 10)t \le (4k + 18) t^2$ ve $2t + 3 \le 5t^2$ olur. $t < n$ ise sınır en çok $(t + 1)(4n + 2k + 5) + 2n + 3 = O(n (t + 1))$'dir. Böylece süre her durumda $O((n + t)^2)$'dir.
:::

::: solution exr:pnp-register-div
Okulda öğretilen bölme yöntemi $R_j$'nin $b$ basamağının her biri için kaydırılmış $R_k$'yi bir kez karşılaştırır ve çıkarır, her biri $O(\lambda)$ adımdır. Bu yüzden $\mathrm{mul}$ gibi $O(\lambda^2)$ maliyetlidir ve $c(n + C)^2$ sınırı geçerli kalır.
:::

::: solution exr:pnp-two-way-tableau
$-T, \dots, T$ hücrelerini kullanın ve $0$ hücresindeki özel durum olmadan yerel kuralı uygulayın. @eq:pnp-tableau-count içinde (a) için $(T + 1)^2$ hücreyi $(T + 1)(2T + 1)$ ile, (b) için $T + 1$ tümceyi $2T + 1$ ile, (c) için $T - 1$ iç hücreyi $2T - 1$ ile değiştirin. Sayı hâlâ $O(T^2)$'dir.
:::

::: solution exr:pnp-conp
$A$, $A \in \mathrm{coNP}$ olan NP-tam bir küme olsun. $B \in \mathrm{NP}$ için $B \le_p A$, $\overline{B} \le_p \overline{A} \in \mathrm{NP}$ verir. Böylece @exr:pnp-np-sigma gereğince $\overline{B} \in \mathrm{NP}$ ve $B \in \mathrm{coNP}$ olur. Yani $\mathrm{NP} \subseteq \mathrm{coNP}$. $B \in \mathrm{coNP}$ ise $\overline{B} \in \mathrm{NP} \subseteq \mathrm{coNP}$, dolayısıyla $B \in \mathrm{NP}$.
:::

::: solution exr:pnp-bh-np-complete
Sertifika, $|y| = t$ olan $y$'dir ve @prop:pnp-bounded-halting-decidable içindeki gibi kontrol edilir. @prop:pnp-np-sigma-one içindeki $M$ ve $p$ ile $A \in \mathrm{NP}$ için $x \mapsto \langle M \rangle \# x \# 1^{p(|x|)}$, $A$'yı $\mathrm{BH}_N$'ye indirger.
:::

::: solution exr:pnp-cook1971
Yanlışlayan bir atama, bir formülün totoloji olmadığını doğrular. $A \in \mathrm{coNP}$ için $f$, $\overline{A}$'yı CNF-SAT'a indirgesin. O zaman $x \in A$ ancak ve ancak $\neg f(x)$ bir totoloji ise geçerlidir ve De Morgan kuralları $\neg f(x)$'i doğrusal zamanda DNF'ye çevirir.
:::

::: solution exr:pnp-baker1975
$n^i$ saatli kâhinli makineleri $M_1, M_2, \dots$ diye listeleyin, her makine sonsuz kez geçsin. $n_0 = 0$ ve $B_0 = \emptyset$ olsun. $i$. aşamada $n_i > n_{i - 1}^{i - 1}$ ve $n_i^i < 2^{n_i}$ olacak şekilde $n_i$ seçin. $M_i$, $1^{n_i}$ üzerinde en çok $n_i^i$ kelime sorgular ve hepsinin uzunluğu en çok $n_i^i < n_{i + 1}$'dir. $M_i$, $1$ cevabını verirse $B_i = B_{i - 1}$ olsun. Aksi hâlde sorgulamadığı, uzunluğu $n_i$ olan bir kelime ekleyin. $B = \bigcup B_i$, $M_i$'nin sorguladığı kelimelerde $B_{i - 1}$ ile uyuşur, bu yüzden $M_i^B$ $i$. aşamadaki gibi cevap verir ve $1^{n_i}$ üzerinde yanılır. Polinom zamanlı her makine bir $M_i$'dir, dolayısıyla $L_B \notin \mathrm{P}^B$.
:::

::: solution exr:pnp-compute
1. $8$, tek sayıda $1$ içeren kelimeler.
2. @eq:pnp-tableau-count eşitliğinin verdiği gibi $8449$, $12\,147$, $16\,519$, $21\,565$, $27\,285$ ve $33\,679$. $337 (T + 1)^2 - N = 683 T + 268$ olduğundan oran $337 = 67 + 270$ değerine yakınsar. Bu, bir hücrenin (a) tümceleri ile bir iç hücrenin (c) tümcelerinin toplamıdır.
:::

::: solution exr:pnp-lean
```lean
import Mathlib.Computability.TuringMachine.Computable

open Turing Computability

example : Nonempty (TM2ComputableInPolyTime encodeBool encodeBool (id : Bool → Bool)) :=
  ⟨idComputableInPolyTime encodeBool⟩

example : (idComputableInPolyTime encodeBool).time = 1 := rfl
```
:::
