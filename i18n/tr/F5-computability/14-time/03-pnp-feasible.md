---
title: Karar verilebilir ama uygulanabilir değil
source: content/F5-computability/14-time/03-pnp-feasible.md
source_hash: "7adb8ead"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Durma çalışmalarının süresini sınırlayan hesaplanabilir bir fonksiyon yoktur (@prop:halt-time-bound). Girdide bir sınır verilirse durma problemi karar verilebilir olur ve yalnızca sınır birli yazılmışsa uygulanabilir olur.

Bir Turing makinesi $M$'yi, satırlarını listeleyen $\{ 0, 1 \}$ üzerindeki bir $\langle M \rangle$ kelimesiyle kodlarız. Hiç ulaşılmayan durumların satırları hiçbir şeyi değiştirmez, bu yüzden her makinenin istenildiği kadar uzun kodları vardır. $\{ 0, 1, \# \}$ üzerindeki kelimeler her simge için iki bitle kodlanır. Bu, süreleri yalnızca sabit bir çarpanla değiştirir. $\mathrm{bin}(t)$, $t$'nin ikili yazılışıdır.

::: definition def:pnp-bounded-halting (Sınırlı durma) {lean="none: the definition uses a coding of machines as words, which this library has not stated yet"}
Şu kümeye **sınırlı durma problemi** (bounded halting problem) denir:
$$ \mathrm{BH} = \{ \langle M \rangle \# w \# 1^t : M \text{ makinesi } w \text{ üzerinde } t \text{ adım içinde durur} \} . $$
$\mathrm{BH}_2$, $1^t$ yerine $\mathrm{bin}(t)$ yazılmış aynı kümedir.
:::

::: proposition prop:pnp-bounded-halting-decidable (Sınırlı durma) {lean="none: the proof needs bounded halting, which this library has not stated yet"}
$m$, girdinin uzunluğu olsun.

1. Üç şeritli bir makine $\mathrm{BH}$ kümesine $O(m^2)$ adımda karar verir, dolayısıyla $\mathrm{BH} \in \mathrm{P}$.
2. $\mathrm{BH}_2$ karar verilebilirdir, ama $\mathrm{BH}_2 \notin \mathrm{P}$.
:::

::: proof
1. Makine $w$'yi, $M$'nin şeridi görevini yapan 2. şeride kopyalar, $M$'nin durumunu 3. şeritte tutar ve 1. şeritte $1^t$ üzerinde bir işaretçi ilerletir. $M$'nin her adımı için $\langle M \rangle$ içindeki satırı $O(m)$ adımda bulur, onu 2. ve 3. şeritlerde uygular ve işaretçiyi ilerletir. İşaretçi bloğu terk etmeden $M$ durursa $1$, aksi hâlde $0$ cevabını verir. Simüle edilecek en çok $t \le m$ adım vardır.
2. İşaretçi yerine ikili bir sayaç kullanmak $\mathrm{BH}_2$'ye karar verir. Bir $D$ makinesinin bir $q$ polinomu için $\mathrm{BH}_2$'ye $q(m)$ sürede karar verdiğini varsayalım. $z(u) = u \# u \# 1 0^{|u|}$ olsun. Bu girdi, $u$ ile kodlanan makinenin $u$ üzerinde $2^{|u|}$ adım içinde durup durmadığını sorar. $N$ makinesi $u$ üzerinde uzunluğu $3|u| + 3$ olan $z(u)$'yu yazsın ve $D$'yi onun üzerinde çalıştırsın. $D$ $1$ cevabı verirse $N$ sonsuza dek çalışsın, $0$ cevabı verirse dursun. Böylece $N$ durduğunda bir $p$ polinomu için en çok $p(|u|)$ adım alır. $N$'nin $p(|u|) < 2^{|u|}$ koşulunu sağlayan bir $u$ kodunu alalım. $D$, $z(u)$ üzerinde $1$ cevabı verirse $z(u) \in \mathrm{BH}_2$ olur ve $N$, $u$ üzerinde durur, oysa $N$ sonsuza dek çalışır. $D$ $0$ cevabı verirse $N$, $u$ üzerinde $p(|u|) < 2^{|u|}$ adım içinde durur, dolayısıyla $z(u) \in \mathrm{BH}_2$ olur. İki durum da olanaksızdır.
:::

İspat, @thm:halt-halting teoremindeki köşegen yönteminin bir saatle yapılmış hâlidir (@fig:pnp-hierarchy). Hartmanis ve Stearns, kendi adımlarını sayan makinelerle bunu D14'teki zaman hiyerarşisi teoremine dönüştürdü [@hartmanis1965].

::: figure fig:pnp-hierarchy {fig=f5-pnp-hierarchy width=1.0}
$\mathrm{BH}_2 \notin \mathrm{P}$ ispatındaki $N$ makinesi, @fig:halt-diagonal gibi çizilmiştir. $D$'nin $z(u)$ üzerindeki iki cevabı da $N$'nin $u$ kodunda yanlıştır.
:::

P'nin dışındaki bir küme yapay görünmek zorunda değildir. Presburger aritmetiği karar verilebilirdir (@thm:pa-presburger-complete), ama ona karar veren her yöntem yavaştır.

::: theorem thm:pnp-fischer-rabin (Fischer ve Rabin, ispatsız) {lean="none: the book states this result without a proof"}
Şu koşulu sağlayan bir $c > 0$ vardır: $\mathcal{L}_+$ dilinin (@def:pa-presburger) $\sigma$ cümleleri için $\mathfrak{N}_+ \models \sigma$ önermesine karar veren her Turing makinesi, yeterince büyük her $n$ için uzunluğu $n$ olan bir cümlede $2^{2^{c n}}$ adımdan fazla zaman alır [@fischer1974].
:::

## Tahmin etmek

Bir h.s. küme, karar verilebilir bir bağıntıda bir $y$ bulunmasını ister (@thm:cenum-equivalent-forms, 4. biçim). NP ise kısa bir $y$ ve hızlı bir kontrol ister.

::: definition def:pnp-np (NP)
$A \subseteq \{ 0, 1 \}^*$ için bir *doğrulayıcı* (verifier), bir $p$ polinomuyla birlikte bir $V$ makinesidir. $V$, $x \# y$ biçimindeki kelimelerden oluşan bir kümeye polinom zamanda karar verir. $x \in A$ ancak ve ancak $|y| \le p(|x|)$ olan bir $y \in \{ 0, 1 \}^*$ için $V$, $x \# y$ üzerinde $1$ cevabını veriyorsa geçerlidir. NP, bir doğrulayıcısı olan kümelerin sınıfıdır, coNP ise onların tümleyenlerinin sınıfıdır. Polinom zamanda hesaplanabilen ve ancak ve ancak $x \in A$ ise $f(x) \in B$ olan bir $f$ fonksiyonu varsa $A \le_p B$ yazarız. $B \in \mathrm{NP}$ kümesi, her $A \in \mathrm{NP}$ için $A \le_p B$ ise *NP-tam*dır. coNP-tam kümeler de aynı biçimde tanımlanır.
:::

::: lean def:pnp-np
:::

::: proposition prop:pnp-np-sigma-one (NP, sınırlı $\Sigma_1$'dir) {lean="none: the proof is long and is left to a later pass"}
$A \subseteq \{ 0, 1 \}^*$ için aşağıdakiler denktir.

1. $A \in \mathrm{NP}$.
2. Şu koşulu sağlayan tek şeritli bir $M$ makinesi ve bir $p$ polinomu vardır: $x \in A$ ancak ve ancak $|y| = p(|x|)$ olan bir $y$ için $M$, $x \# y$ üzerinde $p(|x|)$ adım içinde duruyorsa geçerlidir.
:::

::: proof
(1 ⇒ 2) $V$ ve $p_0$, $A$ için bir doğrulayıcı olsun. Bir $y = b_1 \cdots b_k$ sertifikasını, $1 b_1 \cdots 1 b_k\,0 0$ ile başlayan ve sonrasında, sabit bir $p(|x|) \ge 2 p_0(|x|) + 2$ uzunluğuna kadar $0$'lar bulunan $y'$ kelimesiyle kodlayalım. $M$, $x \# y'$ üzerinde $y'$ içinden en çok $p_0(|x|) + 1$ çift okur. Bu çiftler bir $y$'nin kodunu taşıyorsa $V$'yi $x \# y$ üzerinde çalıştırır ve $V$ $1$ cevabı verirse durur. Aksi hâlde ya da $V$ $0$ cevabı verirse sonsuza dek çalışır. $M$, $y'$ içinde $2 p_0(|x|) + 2$ numaralı hücrenin ötesini hiç okumaz, bu yüzden @thm:pnp-multitape gereğince yeterince büyük bir $p$ polinomu onun tek şeritteki adımlarını sınırlar.

(2 ⇒ 1) $|y| \ne p(|x|)$ ise $V(x, y)$ $0$ cevabını verir. Aksi hâlde $M$'yi $x \# y$ üzerinde, $p(|x|)$ adım için bir sayaçla çalıştırır ve $M$ durmuşsa $1$ cevabını verir.
:::

::: check chk:pnp-feasible
1. $1^t \mapsto \mathrm{bin}(t)$ dönüşümü neden polinom zamanda hesaplanabilir, ters dönüşüm ise neden değildir?
2. $\mathrm{BH}_2 \notin \mathrm{P}$ ispatında istenildiği kadar uzun kodlar nerede kullanılır?
3. Madde 2'nin ispatı durma probleminin karar verilemez olduğunu gösterir mi?
:::
