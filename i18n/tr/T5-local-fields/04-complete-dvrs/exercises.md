---
title: "Alıştırmalar"
source: content/T5-local-fields/04-complete-dvrs/exercises.md
source_hash: "34674f24"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lcdv-teichmuller-seven {level=1}
$\mathbb{Z}_7$'de $7^3$ modülünde $[3]$ Teichmüller temsilcisini ve onun ilk üç basamağını hesaplayın. $[3]^3$ nedir?
:::

::: exercise exr:lcdv-ten {level=1}
Her $n \geq 0$ için $10^{3^n} - 1$'deki $3$'ün üssü nedir? Bu, $\frac1{3^{n + 2}}$'nin on tabanındaki basamakları hakkında ne söyler?
:::

::: exercise exr:lcdv-squares-five {level=1}
$\mathbb{Q}_5^\times$'in kareler modülündeki temsilcilerini bulun. $-1$, $3$, $30$ ve $\frac{4}{45}$ hangi sınıflardadır?
:::

::: exercise exr:lcdv-cubes-seven {level=1}
Küplerin $\mathbb{Q}_7^\times$'teki indeksi nedir? Bütün sınıfların temsilcilerini verin.
:::

::: exercise exr:lcdv-log-two {level=2}
1. $\mathbb{Q}_2$'nin logaritmasının $1 + 4\mathbb{Z}_2$'yi $4\mathbb{Z}_2$'ye birebir örten olarak götürdüğünü gösterin.
2. $1 + 2\mathbb{Z}_2$'nin görüntüsü nedir ve bir noktanın ters görüntüsünün kaç elemanı vardır?
:::

::: exercise exr:lcdv-exp-p {level=2}
Her $p \geq 5$ asalı için $\exp(p) \equiv 1 + p + \frac{p^2}2 \pmod{p^3}$ olduğunu gösterin. $\mathbb{Q}_3$'te $27$ modülünde $\exp(3)$ nedir?
:::

::: exercise exr:lcdv-roots-of-unity {level=2}
$\mathbb{Q}_2$'deki ve $\mathbb{Q}_3$'teki bütün birim kökleri bulun. Hangi $p$ ve $l$ asalları için $\mathbb{Q}_p$, $\mathbb{Q}_p^\times$'te mertebesi $l$ olan bir eleman içerir?
:::

::: exercise exr:lcdv-teichmuller-sum {level=2}
$K$, $p$ tek sayı olmak üzere, karakteristiği $0$ olan bir yerel cisim olsun. $a, b \in k$ için $a$, $b$ ve $a + b$'nin hiçbiri $0$ olmasın.

1. $[-a] = -[a]$ olduğunu ve $\mathbb{Z}_5$'te $[1] + [2] \neq [3]$ olduğunu gösterin.
2. $\mathbb{Z}_7$'de $[1] + [2] = [3]$ olduğunu gösterin.
3. $[a] + [b] = [a + b]$ eşitliğinin ancak ve ancak $b/a$'nın $k^\times$'teki mertebesi $3$ ise geçerli olduğunu gösterin. Karmaşık mutlak değerleri karşılaştırın.
:::

::: exercise exr:lcdv-binomial {level=2}
$k$'nin karakteristiği $p$ olmak üzere $u \in U_K^{(1)}$ ve $a \in \mathbb{Z}_p$ olsun. $\binom an = \frac{a(a - 1) \cdots (a - n + 1)}{n!}$ koyun.

1. $\binom an \in \mathbb{Z}_p$ ve $u^a = \sum_{n \geq 0} \binom an(u - 1)^n$ olduğunu gösterin.
2. Bu seriyle $\mathbb{Z}_5$'te $125$ modülünde $6^{1/2}$'yi hesaplayın ve sonucu test edin.
:::

::: exercise exr:lcdv-finite-index {level=2}
$K$, karakteristiği $0$ olan bir yerel cisim olsun. $U_K$'nin sonlu indeksli her alt grubunun açık olduğunu ve aynısının $K^\times$ için geçerli olduğunu gösterin.
:::

::: exercise exr:lcdv-finite-index-p {level=3}
$K = \mathbb{F}_q((t))$ olsun. $U_K^{(1)}$'in, indeksi $p$ olan ve açık olmayan bir alt grubu olduğunu gösterin. $p$-inci kuvvetlere göre bölüm grubu için $\mathbb{F}_p$ üzerinde doğrusal cebir kullanın.
:::

::: exercise exr:lcdv-iwasawa-log {level=3}
$K$, karakteristiği $0$ olan bir yerel cisim ve $\lambda \in K$ olsun.

1. $U_K^{(1)}$ üzerinde logaritma olan ve $\log_\lambda(p) = \lambda$ olan tam olarak bir $\log_\lambda: K^\times \to K$ homomorfizması olduğunu gösterin.
2. $\log_0$'ın çekirdeğini bulun.
3. $\mathbb{Q}_5$'te $25$ modülünde $\log_0(10)$'u hesaplayın.
:::

::: exercise exr:lcdv-degree-p {level=3}
$p$, tek sayı olan bir asal olsun ve $\alpha$ ile $\beta$, $\mathbb{Q}_p$'nin bir genişlemesinin $\alpha^p = 1 + p$ ve $\beta^p = p$ olan elemanları olsun.

1. $\mathbb{Q}_p(\alpha)$ ve $\mathbb{Q}_p(\beta)$'nın $\mathbb{Q}_p$ üzerindeki derecelerinin $p$ olduğunu gösterin.
2. Bu cisimlerin $\mathbb{Q}_p$ üzerinde izomorf olmadığını gösterin. $p$-inci birim kökleri ekleyin, Kummer teorisini kullanın ve bir norm alın.
:::

::: exercise exr:lcdv-gaussian-units {level=3}
$K = \mathbb{Q}_2(i)$, yerel üreteci $\pi = 1 + i$ olmak üzere verilsin.

1. $U_K = U_K^{(1)} \cong \mathbb{Z}/4 \times \mathbb{Z}_2^2$ olduğunu gösterin.
2. Birimlerin karelerinin $U_K$'deki indeksinin $8$ olduğunu ve $U_K^{(5)}$'in karelerden oluştuğunu gösterin.
3. Her birimin, tam olarak bir $a \in \mathbb{Z}/4$ ve tam olarak bir $b, c \in \mathbb{Z}_2$ çiftiyle $i^a(2 + i)^b5^c$ olduğunu gösterin.
:::

::: exercise exr:lcdv-other-coefficient-field {level=3}
1. $s$ bir belirsiz olmak üzere $k = \mathbb{Q}(s)$ olsun. $k[[t]]$'nin, sabit serilerin cismi olmayan bir katsayı cismini bulun.
2. $k$, $\mathbb{Q}$ üzerinde cebirsel olsun. $k[[t]]$'nin yalnız bir katsayı cismi olduğunu gösterin.
:::

::: exercise exr:lcdv-leopoldt {level=4 source=washington1997}
$F$ bir gerçek kuadratik sayı cismi, $E$ onun tam sayılar halkasının birimler grubu ve $p$ bir asal olsun. $E_1 \subseteq E$, $F$'nin $p$'nin üstündeki her $v$ yeri için $U_v^{(1)} = U_{F_v}^{(1)}$'de olan birimlerin alt grubu olsun. $F$ ve $p$ için Leopoldt sanısı, $E_1$'in, bir $\mathbb{Z}_p$-modül olan $\prod_{v \mid p} U_v^{(1)}$'deki kapanışının $\mathbb{Z}_p$ üzerindeki rankının, $E$'nin $\mathbb{Z}$ üzerindeki rankıyla aynı olduğunu söyler.

1. $E_1$'in $E$'deki indeksinin sonlu olduğunu gösterin.
2. $\varepsilon \neq \pm1$ olmak üzere $\varepsilon \in E_1$ olsun. $F_v$'de $\log\varepsilon \neq 0$ olduğunu gösterin ve sanıyı bu durumda ispatlayın.
3. $E$'nin rankı $2$ olan bir sayı cismi için $\varepsilon_1, \varepsilon_2 \in E_1$ üzerine hangi ifadeyi ispatlamanız gerekirdi? 2. maddenin akıl yürütmesi onu neden vermez?
:::

::: exercise exr:lcdv-compute-index {level=2 compute=true}
$m = 2, \dots, 6$ ve şu on cisim için $m$-inci kuvvetlerin $K^\times$'teki indeksinin bir tablosunu yapın:
$$ \mathbb{Q}_2 , \; \mathbb{Q}_3 , \; \mathbb{Q}_5 , \; \mathbb{Q}_7 , \; \mathbb{Q}_2(i) , \; \mathbb{Q}_2(\sqrt5) , \; \mathbb{Q}_3(\sqrt{-3}) , \; \mathbb{Q}_3(\sqrt3) , \; \mathbb{F}_4((t)) , \; \mathbb{F}_9((t)) . $$
$K$'nin hangi verilerine gereksiniminiz var? $\mathbb{Q}_p$'lerin satırlarını, kuvvetlerin $p^N$ modülünde bir sayımıyla test edin. $N$ ne kadar büyük olmalıdır?
:::

::: exercise exr:lcdv-lean-dvr {level=2 lean=true}
Mathlib ile Lean'de, sıfırdan farklı her `x : ℤ_[p]`'nin bir `u` birimiyle `u * p ^ n` biçiminde olduğunu ispatlayın ve `ℤ_[p]`'nin bir ayrık değerleme halkası olduğu sonucuna varın. `PadicInt.unitCoeff_spec` ve `IsDiscreteValuationRing.ofHasUnitMulPowIrreducibleFactorization` kullanın.
:::

::: lean exr:lcdv-lean-dvr
:::

## Konuşalım

- $\mathbb{Q}_2$'de $\log(-1) = 0$'ın neden sıradan kesirler hakkında bir ifade verdiğini bir arkadaşınıza açıklayın. Bunu ilk on kısmi toplam için test edin.
- $\mathbb{Q}_p$ ve $\mathbb{F}_p((t))$ cisimlerinin disk ağaçları aynıdır. Birimler grubunda görebildiğiniz üç fark söyleyin.
- $\mathbb{Z}_p$'nin hangi basamaklarını bir bilgisayar için, hangilerini bir ispat için seçerdiniz? Her seçim neyi kolaylaştırır?
- Proje: $p = 2, 3, 5$ için, $\mathbb{Z}_p$'nin $p^4$ modülündeki birimleri üzerinde $u \mapsto u^p$ dönüşümünü oklu bir çizge olarak çizin. Birim kökleri, düzeyleri ve $p$-inci kuvvetlerin indeksini nerede görüyorsunuz?
