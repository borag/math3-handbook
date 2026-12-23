---
title: Direkt toplamlar ve çarpımlar
source: content/A4-rings/08-modules/04-modh-direct-sums.md
source_hash: "2537d068"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Dış direkt toplamlar

::: definition def:modh-direct-sum (Modüllerin direkt toplamı)
$M_1, \dots, M_k$ birer $R$-modül olsun. $m_i \in M_i$ olmak üzere $(m_1, \dots, m_k)$ demetlerinin kümesine, toplama ve skalerle çarpma bileşen bileşen yapılmak üzere, **modüllerin direkt toplamı** (direct sum of modules) denir ve bu küme $M_1 \oplus \dots \oplus M_k$ ile gösterilir.
:::

::: lean def:modh-direct-sum
:::

Aksiyomlar bileşen bileşen geçerlidir. $R^n$ modülü, $R$'nin $n$ kopyasının direkt toplamıdır. İki modül için
$$ \iota_1(m) = (m, 0), \quad \iota_2(n) = (0, n), \quad p_1(m, n) = m, \quad p_2(m, n) = n $$
dönüşümleri birer homomorfizmadır ve $p_1 \iota_1 = \mathrm{id}$, $p_2 \iota_2 = \mathrm{id}$ ve $\iota_1 p_1 + \iota_2 p_2 = \mathrm{id}$ olur.

Sonsuz bir $(M_i)_{i \in I}$ ailesi için iki yapı vardır. *Direkt çarpım* $\prod_i M_i$, bütün $(m_i)_{i \in I}$ ailelerinin kümesidir. Direkt toplam $\bigoplus_i M_i$ ise yalnızca sonlu sayıda $m_i \neq 0$ olan ailelerden oluşan alt modüldür. Sonlu bir aile için ikisi aynıdır. $R[x]$ polinom modülü, $R$'nin sayılabilir sonsuz sayıdaki kopyasının direkt toplamıdır: $x$'in her kuvveti için bir kopya vardır. $R[[x]]$ kuvvet serileri modülü ise direkt çarpımdır.

## İç direkt toplamlar

Çoğu zaman bir modül, kendi iki alt modülünün direkt toplamıdır. Test, alt uzaylar için A2'deki testtir.

::: proposition prop:modh-internal (İç direkt toplamlar)
$N$ ve $K$, $M$'nin alt modülleri olsun ve $N + K = M$, $N \cap K = 0$ olsun. O zaman $\alpha: N \oplus K \to M$, $\alpha(n, k) = n + k$, bir izomorfizmadır. Her $m \in M$, $n \in N$ ve $k \in K$ olmak üzere tek bir $(n, k)$ ikilisi için $n + k$ biçimindedir.
:::

::: proof
$\alpha$ bir homomorfizmadır ve $N + K = M$ olduğu için örtendir. $\alpha(n, k) = 0$ ise $n = -k$ elemanı $N \cap K = 0$ içinde yer alır, yani $n = k = 0$ olur. Böylece $\alpha$ birebirdir (@prop:modh-kernel-image). Son cümle, $\alpha$'nın birebir örten olduğunu yeniden söyler.
:::

::: lean prop:modh-internal
:::

$N + K = M$ ve $N \cap K = 0$ olduğunda $M = N \oplus K$ yazarız ve buna iç direkt toplam deriz. O zaman $K$, $N$'nin bir *tümleyeni*dir ve $N$, $M$'nin bir *direkt toplam terimi*dir.

::: example ex:modh-z6 (6 modülünde tam sayılar)
$\mathbb{Z}/6$ içinde $N = \{0, 3\}$ ve $K = \{0, 2, 4\}$ olsun. Bunlar alt modüllerdir, $N \cap K = 0$ olur ve $N + K$ kümesinin $2 \cdot 3 = 6$ elemanı vardır, yani $N + K = \mathbb{Z}/6$. Böylece $\mathbb{Z}/6 = N \oplus K \cong \mathbb{Z}/2 \oplus \mathbb{Z}/3$ olur. @fig:modh-direct-sum içindeki resim, altı elemanı bir ızgaraya yerleştiriyor. Bu, Bölüm 7'deki Çin kalan teoreminin modül diliyle söylenişidir.
:::

::: figure fig:modh-direct-sum {fig=a4-modh-direct-sum width=0.55}
$\mathbb{Z}/6$ elemanları, iki satırlı ve üç sütunlu bir ızgarada. Her $x$ elemanı, $N = \{0, 3\}$ içindeki parçasının satırında ve $K = \{0, 2, 4\}$ içindeki parçasının sütununda durur. Böylece $x$, satır etiketi ile sütun etiketinin toplamıdır.
:::

## Direkt toplam terimleri

Bir cisim üzerinde her alt uzayın bir tümleyeni vardır (A2, Bölüm 4). Bir halka üzerinde bu geçerli değildir.

::: example ex:modh-not-summand (Tümleyeni olmayan alt modüller)
1. $\mathbb{Z}$'nin $2\mathbb{Z}$ alt modülünün tümleyeni yoktur. $2\mathbb{Z} \neq \mathbb{Z}$ olduğu için bir tümleyen $K$ sıfırdan farklı bir alt grup olurdu, yani $K = k\mathbb{Z}$ ve $k \neq 0$ olurdu. O zaman $2k \in 2\mathbb{Z} \cap K$ ve $2k \neq 0$ olur.
2. $\mathbb{Z}/4$'ün $\{0, 2\}$ alt modülünün tümleyeni yoktur. $\mathbb{Z}/4$'ün yalnızca üç alt modülü vardır: $0$, $\{0, 2\}$ ve $\mathbb{Z}/4$. Bunların hiçbiri $\{0, 2\}$ ile kesişimi $0$ olacak ve toplamı $\mathbb{Z}/4$ verecek biçimde değildir.
:::

Sıradaki önerme, bir direkt toplam terimini, kendi üzerine giden bir dönüşümle tanır.

::: proposition prop:modh-summand (Toplam terimleri ve izdüşümler)
$M$'nin bir $N$ alt modülü ancak ve ancak $p(n) = n$ eşitliğini her $n \in N$ için sağlayan bir $p: M \to N$ homomorfizması varsa $M$'nin bir direkt toplam terimidir. O zaman $M = N \oplus \ker p$ olur.
:::

::: proof
$M = N \oplus K$ ise $m = n + k$ yazın ve $p(m) = n$ alın. Bu, @prop:modh-internal gereğince iyi tanımlıdır, bir homomorfizmadır ve $n \in N$ için $p(n) = n$ olur. Tersine, $p$ verilsin ve $K = \ker p$ alın. Her $m$ elemanı $p(m) + (m - p(m))$ biçimindedir ve $p(m) \in N$, $p(m - p(m)) = p(m) - p(m) = 0$ olur. Böylece $N + K = M$ olur. $n \in N \cap K$ ise $n = p(n) = 0$ olur. Yani $M = N \oplus K$ olur.
:::

::: lean prop:modh-summand
:::

Bir direkt toplam, içine ve dışına giden dönüşümlerle de belirlenir. Bir $M \oplus N \to P$ homomorfizması, $M \to P$ ve $N \to P$ homomorfizmalarından oluşan bir ikilidir. Bir $P \to M \oplus N$ homomorfizması da $P \to M$ ve $P \to N$ ikilisidir. Sembollerle şöyle yazılır:
$$ \begin{gathered} \operatorname{Hom}_R(M \oplus N, P) \cong \operatorname{Hom}_R(M, P) \oplus \operatorname{Hom}_R(N, P), \\ \operatorname{Hom}_R(P, M \oplus N) \cong \operatorname{Hom}_R(P, M) \oplus \operatorname{Hom}_R(P, N) . \end{gathered} $$
Birinci dönüşüm $\varphi \mapsto (\varphi\iota_1, \varphi\iota_2)$, ikincisi $\psi \mapsto (p_1\psi, p_2\psi)$ biçimindedir.

::: check chk:modh-direct-sums
1. $\mathbb{Z}/10$'u, sıfırdan farklı iki alt modülün iç direkt toplamı olarak yazın.
2. $\{(a, a) : a \in \mathbb{Z}\}$ kümesi $\mathbb{Z}^2$'nin bir direkt toplam terimi midir? Bir tümleyen verin ya da hiç olmadığını gösterin.
3. $\mathbb{Z}/4 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/2$ doğru mudur?
:::
