---
title: "Birimlerin filtrasyonu"
source: content/T5-local-fields/04-complete-dvrs/05-lcdv-filtration.md
source_hash: "9b822030"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:lcmp-units gereğince $U_K$'yi biliyorsak $K^\times$'i biliriz. Bölüm 2, $U_K^{(n)} = 1 + \pi^n\mathcal{O}_K$ alt gruplarını tanımladı. $n \geq 1$ için $U_K^{(n)}$'ye $K$'nin $n$-inci **yüksek birim grubu** (higher unit group) deriz. $U_K^{(1)}$'in elemanlarına *esas birimler* denir. $u \neq 1$ olan bir $u \in U_K$'nin düzeyi $v_K(u - 1)$, yani $u \in U_K^{(n)}$ olan en büyük $n$'dir.

::: proposition prop:lcdv-filtration (Filtrasyonun bölüm grupları) {lean="none: this library has stated only part 1, on the first quotient"}
1. İndirgeme bir $U_K/U_K^{(1)} \cong k^\times$ izomorfizması verir.
2. $n \geq 1$ için $1 + \pi^nx \mapsto \bar x$ dönüşümü, $U_K^{(n)}/U_K^{(n + 1)}$ ile toplamsal $k$ grubu arasında bir izomorfizma verir.
3. $k$'nin $q$ elemanı varsa $n \geq 1$ için $U_K^{(n)}$'nin $U_K$'deki indeksi $(q - 1)q^{n - 1}$'dir.
4. $n_j \to \infty$ olmak üzere $u_j \in U_K^{(n_j)}$ ise $\prod_j u_j$ çarpımı $U_K$'de yakınsar.
5. $k$ mükemmel ve karakteristiği $p$ ise $U_K$, $a \in k^\times$ olan bütün $[a]$'ların grubu ile $U_K^{(1)}$'in çarpımıdır.
:::

::: proof
1. $\mathcal{O}_K \to k$ indirgemesi birimleri $k^\times$'in üzerine gönderir ve çekirdek $U_K^{(1)}$'dir.

2. Dönüşüm $k$ üzerine örtendir ve tam olarak $U_K^{(n + 1)}$'in elemanları için $1 + \pi^nx \mapsto 0$'dır. Bir homomorfizmadır, çünkü şu geçerlidir:
$$ (1 + \pi^nx)(1 + \pi^ny) = 1 + \pi^n(x + y + \pi^nxy) . $$ {#eq:lcdv-product-level}

3. Bölüm gruplarının mertebelerini çarpın.

4. $P_j$ kısmi çarpımlar olsun. Bunlar birimdir, dolayısıyla $\lvert P_{j + 1} - P_j \rvert = \lvert u_{j + 1} - 1 \rvert \to 0$ olur. Tamlık gereğince yakınsarlar ve $U_K$ kapalı olduğundan limit bir birimdir.

5. Madde 1 gereğince $a$ sınıfındaki her $u$ birimi, $u' \in U_K^{(1)}$ ile $[a] \cdot u'$ biçimindedir ve $[a] \in U_K^{(1)}$ yalnızca $a = 1$ için geçerli olduğundan bu biricik yoldur.
:::

2\. maddedeki izomorfizma $\pi$'ye bağlıdır. Başka bir $\varepsilon\pi$ yerel üreteci için değer $\bar\varepsilon^{-n}$ ile çarpılır. @fig:lcdv-filtration grupların zincirini gösterir.

::: figure fig:lcdv-filtration {fig=t5-lcdv-filtration width=0.95}
$U_K \supset U_K^{(1)} \supset U_K^{(2)} \supset \cdots$ zinciri, bölüm gruplarıyla birlikte. İlk bölüm grubu çarpımsal $k^\times$ grubudur, ötekilerin hepsi toplamsal $k$ grubudur. $q = 5$ için $U_K$'deki indeksler $4$, $20$, $100$ ve $500$'dür.
:::

## $p$-inci kuvvet

$k$'nin karakteristiği $p$ olsun. $U_K^{(1)}$'in yüksek birim gruplarına göre bütün bölüm grupları, $p$'nin $0$ olduğu $k$'nin kopyalarından kurulur. Demek ki $u \mapsto u^p$ her esas birimin düzeyini yükseltmek zorundadır. Ne kadar?

::: lemma lem:lcdv-p-power (Düzeyler üzerinde $p$-inci kuvvet) {lean="none: the proof is long and is left to a later pass"}
$k$'nin karakteristiği $p > 0$, $e = e_K$ ve $n \geq 1$ bir tam sayı olsun.

1. $u \in U_K$'nin düzeyi $n$ ise $v_K(u^p - 1) \geq \min(pn, n + e)$'dir ve $pn \neq n + e$ ise eşitlik geçerlidir.
2. $K$'nin karakteristiği $0$ ve $n > \frac e{p - 1}$ olsun. O zaman $u \mapsto u^p$, bir $U_K^{(n)} \to U_K^{(n + e)}$ izomorfizmasıdır.
3. $K$'nin karakteristiği $0$ olsun ve $n = \frac e{p - 1}$ bir tam sayı olsun. $c \in k^\times$, $p/\pi^e$'nin sınıfı olsun. O zaman $u \mapsto u^p$, $U_K^{(n)}$'yi $U_K^{(n + e)}$'ye götürür. @prop:lcdv-filtration önermesinin 2. maddesi gereğince, $U_K^{(n)}$ ve $U_K^{(n + e)}$'nin sonraki gruplara göre bölüm grupları üzerinde şu dönüşümü verir:
$$ k \to k , \qquad a \mapsto a^p + ca . $$ {#eq:lcdv-critical-level}
:::

::: proof
1. $v_K(x) = n$ ile $u = 1 + x$ olsun. O zaman şu geçerlidir:
$$ u^p - 1 = px + \sum_{i = 2}^{p - 1} \binom pi x^i + x^p . $$ {#eq:lcdv-p-power}
İlk terimin değerlemesi $n + e$, sonuncununki $pn$'dir. $e$ sonluysa ortadaki her terimin değerlemesi en az $e + 2n > n + e$'dir. $e = \infty$ ise bunlar $0$'dır. Demek ki toplamın değerlemesi en az minimumdur. $pn \neq n + e$ ise tam olarak bir terimin değerlemesi en küçüktür.

2. Koşul $n + e < pn$ olduğunu söyler ve bütün daha büyük $n$'ler için de geçerlidir. Madde 1 gereğince düzeyi $m$ olan her $u \in U_K^{(n)}$, $m + e$ düzeyine gider. Demek ki dönüşüm birebirdir. Bölüm grupları üzerinde dönüşüm şudur:
$$ U_K^{(m)}/U_K^{(m + 1)} \to U_K^{(m + e)}/U_K^{(m + e + 1)} , \qquad a \mapsto ca , $$
bu, @eq:lcdv-p-power içindeki ilk terimden çıkar ve her $m \geq n$ için birebir örten bir $k \to k$ dönüşümüdür. $w \in U_K^{(n + e)}$ olsun. $wu_0^{-p} \in U_K^{(n + e + 1)}$ olan bir $u_0 \in U_K^{(n)}$ vardır. Sonra $w(u_0u_1)^{-p} \in U_K^{(n + e + 2)}$ olan bir $u_1 \in U_K^{(n + 1)}$ vardır ve böyle devam eder. $u = u_0u_1u_2 \cdots$ çarpımı yakınsar ve $u^p = w$ olur.

3. Şimdi $pn = n + e$'dir. $x = \pi^ny$ için @eq:lcdv-p-power içindeki ilk ve son terim $\pi^{n + e}(p/\pi^e)y$ ve $\pi^{pn}y^p$'dir. Ötekiler $\pi^{n + e + 1}$'e bölünür.
:::

@fig:lcdv-p-power kuralı çizer. $e/(p - 1)$ kritik düzeyinin altında düzey, $p$ karakteristiğindeki gibi, $p$ ile çarpılır. Üstünde ise $e$ eklenir.

::: figure fig:lcdv-p-power {fig=t5-lcdv-p-power width=0.95}
$p = 3$ ve $e_K = 4$ için $u$'nun $n$ düzeyine karşı $u^p$'nin düzeyi. Noktalar $\min(3n, n + 4)$'tür. İki doğru $n = e_K/(p - 1) = 2$ kritik düzeyinde kesişir. Orada $u^3$'ün düzeyi $6$'dan büyük olabilir ve ok bunu gösterir.
:::

::: corollary cor:lcdv-p-roots (Mertebesi $p$ olan birim kökler) {lean="none: the proof needs the rule for the p-th power on the levels, which this library has not stated yet"}
$K$, $k$'nin karakteristiği $p$ olmak üzere, karma karakteristikli olsun ve $e = e_K$ olsun.

1. $K^\times$'te mertebesi $p$ olan bir $\zeta \in K$ elemanının düzeyi $\frac e{p - 1}$'dir. $n > \frac e{p - 1}$ için $U_K^{(n)}$ grubunun $1$'den başka sonlu mertebeli elemanı yoktur.
2. $K$, ancak ve ancak $p - 1$, $e$'yi bölüyorsa ve $c$, $p/\pi^e$'nin sınıfı olmak üzere, $-c$, $k$'de bir $(p - 1)$-inci kuvvetse mertebesi $p$ olan bir eleman içerir.
:::

::: proof
1. $\zeta$'nın $k$'deki sınıfı $x^p - 1 = (x - 1)^p$'nin bir köküdür, dolayısıyla $\zeta \in U_K^{(1)}$'dir. $n$ onun düzeyi olsun. $\zeta^p - 1 = 0$ olduğundan lemmanın 1. maddesi yalnızca $pn = n + e$'ye izin verir. $n > \frac{e}{p - 1}$ olmak üzere $u \in U_K^{(n)}$'nin mertebesi sonlu bir $m > 1$ olsun. $p$, $m$'yi bölüyorsa $u^{m/p}$, $U_K^{(n)}$'de mertebesi $p$ olan bir elemandır ve lemmanın 2. maddesi bunu olanaksız kılar. Demek ki $p$, $m$'yi bölmez ve $m$, $\mathcal{O}_K$'de bir birimdir. $u = 1 + x$ için $u^m - 1 = mx + \cdots$ sayısının değerlemesi $v_K(x) < \infty$'dur. Bu bir çelişkidir.

2. $\zeta$ varsa $n = \frac e{p - 1}$ bir tam sayıdır ve $(\zeta - 1)/\pi^n$'nin $a \neq 0$ sınıfı $a^p + ca = 0$ eşitliğini sağlar, dolayısıyla $a^{p - 1} = -c$ olur. Tersine, $n(p - 1) = e$ ve $a^{p - 1} = -c$ olsun. $a$ sınıfında bir $u \in U_K^{(n)}$ alın. O zaman lemmanın 3. maddesi gereğince $u^p \in U_K^{(n + e + 1)}$ olur. Madde 2 gereğince $w^p = u^p$ olan bir $w \in U_K^{(n + 1)}$ vardır. $u/w$ elemanının düzeyi $n$'dir ve $p$-inci kuvveti $1$'dir.
:::

::: example ex:lcdv-roots-of-order-p (Hangi cisimler $p$-inci birim kökler içerir?)
Tek sayı olan $p$ için $p - 1$ sayısı $e = 1$'i bölmez. Demek ki $\mathbb{Q}_p$'nin mertebesi $p$ olan hiçbir birim kökü yoktur. $p = 2$ için koşul $\pi = 2$, $c = 1$ ile sağlanır ve $-1$'i buluruz. $K$, $e_K = 2$ olmak üzere $\mathbb{Q}_3$'ü içersin ve $\pi^2 = 3\varepsilon$ olsun. O zaman $c = \bar\varepsilon^{-1}$'dir ve $K$'nin ancak ve ancak $-\bar\varepsilon$, $k$'de bir kareyse mertebesi $3$ olan bir elemanı vardır. $\mathbb{Q}_3(\sqrt{-3})$ için $\varepsilon = -1$ alabiliriz ve bu elemanlar vardır. $\mathbb{Q}_3(\sqrt3)$ için $\varepsilon = 1$'dir ve $-1$, $\mathbb{F}_3$'te bir kare değildir. Demek ki bu cisim mertebesi $3$ olan hiçbir eleman içermez.
:::

::: check chk:lcdv-filtration
1. $K = \mathbb{Q}_2$ için ve $K = \mathbb{Q}_2(i)$ için $U_K^{(3)}$'ün $U_K$'deki indeksi nedir?
2. $K = \mathbb{Q}_3(\sqrt3)$ ve $\pi = \sqrt3$ için $(1 + \pi)^3$ hangi düzeydedir?
3. Tek sayı olan $p$ için $1 + p^2\mathbb{Z}_p$'nin her elemanının $\mathbb{Q}_p$'de bir $p$-inci kuvvet olduğunu gösterin. $p = 2$ için ifade nedir?
:::
