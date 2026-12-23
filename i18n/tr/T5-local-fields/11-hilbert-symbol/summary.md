---
title: "Özet"
source: content/T5-local-fields/11-hilbert-symbol/summary.md
source_hash: "e6e87153"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Dejenere olmayan ve bir sıfırı olan bir formdan $H$ hiperbolik formu ayrılır ve form evrenseldir (@prop:lqfm-isotropic). Ortak bir kısım sadeleştirilebilir (@thm:lqfm-cancellation) ve her form, biricik bir $Q_0$ anizotrop kısmıyla $H^m \perp Q_0$'dır (@thm:lqfm-decomposition).
- Eleman sayısı tek sayı olan sonlu bir cisim üzerinde rank ve diskriminant sınıfı belirler ve rankı $3$ olan her formun bir sıfırı vardır (@prop:lqfm-finite). Kalan sınıfı cisminin karakteristiği tek sayıysa, kalan sınıfı cismi üzerindeki iki birim form, bir formun bir sıfırı olup olmadığını belirler (@cor:lqfm-two-parts).
- $(a, b)$ Hilbert sembolü, $z^2 = ax^2 + by^2$'nin aşikâr olmayan bir çözümü varsa $1$'dir ve bu, $b$'nin $K(\sqrt a)$'dan bir norm olması demektir (@prop:lqfm-norm). Bir yerel cisim üzerinde çift çarpımsaldır ve dejenere değildir (@thm:lqfm-symbol); tek sayı olan $q$ için ve $\mathbb{Q}_2$ için kısa formülleri vardır (@thm:lqfm-formulas).
- Hasse değişmezi, $i < j$ olan $(a_i, a_j)$ sembollerinin çarpımıdır. Yalnızca formun sınıfına bağlıdır (@thm:lqfm-hasse-invariant).
- Rank, $d$ ve $\varepsilon$ bir formun bir sıfırı olup olmadığını belirler (@thm:lqfm-isotropy). Rank $5$'ten itibaren her zaman bir sıfır vardır. Aynı üç değişmez sınıfı belirler (@thm:lqfm-classification).
- Bir yerel cisim üzerinde bölme cebiri olan tam olarak bir $D$ kuaterniyon cebiri vardır ve normu, rankı $4$ olan biricik anizotrop formdur (@thm:lqfm-quaternion).
- Köşegen bir formun bütün elemanlarının değerlemesi $0$ ya da $1$ olsun. O zaman $p^3$ modülünde ya da $p = 2$ için $2^5$ modülünde, bir koordinatı birim olan bir sıfır, $\mathbb{Q}_p$'de bir sıfır verir (@prop:lqfm-lifting).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\langle a_1, \dots, a_n \rangle$ | $a_1x_1^2 + \dots + a_nx_n^2$ köşegen formu | @sec:lqfm-forms |
| $d(Q)$ | diskriminant, $K^\times/K^{\times 2}$'de bir sınıf | @sec:lqfm-forms |
| $Q \perp Q'$ | ortogonal toplam | @sec:lqfm-forms |
| $H$ | $xy$ hiperbolik formu; $H^m$ formu $m$ kopyanın ortogonal toplamıdır | @sec:lqfm-forms |
| $(a, b)$ | $a, b \in K^\times$'in Hilbert sembolü | @sec:lqfm-symbol |
| $(a, b)_v$ | bir $v$ asalı ya da $v = \infty$ için $\mathbb{Q}_v$'deki Hilbert sembolü | @sec:lqfm-symbol |
| $N_a$ | $K(\sqrt a)$'dan gelen normların grubu | @sec:lqfm-symbol |
| $e(u)$ | $u \in \mathbb{Z}_2^\times$ için $\frac{u - 1}2$'nin $2$ modülündeki sınıfı | @sec:lqfm-formulas |
| $o(u)$ | $u \in \mathbb{Z}_2^\times$ için $\frac{u^2 - 1}8$'in $2$ modülündeki sınıfı | @sec:lqfm-formulas |
| $\varepsilon(Q)$ | Hasse değişmezi | @sec:lqfm-hasse |
| $\mathsf A_{a, b}$ | $i^2 = a$ ve $j^2 = b$ olan kuaterniyon cebiri | @sec:lqfm-quaternion |

## Bir formun ne zaman bir sıfırı vardır?

| Rank | Ancak ve ancak şu durumda sıfır vardır | Ancak ve ancak şu durumda $a$'yı temsil eder | Sınıf sayısı |
| --- | --- | --- | --- |
| rank $1$ | hiçbir zaman | $a = d$ | $N$ |
| rank $2$ | $d = -1$ | $(a, -d) = \varepsilon$ | $2N - 1$ |
| rank $3$ | $\varepsilon = (-1, -d)$ | $a \neq -d$ ya da $\varepsilon = (-1, -d)$ | $2N$ |
| rank $4$ | $d \neq 1$ ya da $\varepsilon = (-1, -1)$ | her zaman | $2N$ |
| rank $5$ ya da daha büyük | her zaman | her zaman | $2N$ |

Burada $N$, $K$'nin kare sınıflarının sayısıdır. Kalan sınıfı cisminin karakteristiği tek sayıysa $4$, $\mathbb{Q}_2$'nin derecesi $d$ olan bir genişlemesi için $2^{d + 2}$'dir.
