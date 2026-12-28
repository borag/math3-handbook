---
title: Normal hatalar olmadan F testi
source: content/P7-mathematical-statistics/06-delta-method/09-dlth-f-test.md
source_hash: "4933aaa4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

P2'nin $F$ testi normal hatalar için kesindir. Başka hatalar için, hiçbir gözlem tek başına uyumu büyük ölçüde etkilemiyorsa limitte doğrudur. Bu, tasarım üzerinde bir koşuldur.

Her $n$ için, rankı $p$ olan $n \times p$ boyutlu sabit bir $X$ matrisiyle $y = X \beta + e$ olsun. $\mathcal{H} = X (X^{\mathsf T} X)^{-1} X^{\mathsf T}$ şapka matrisi, $h_{ii}$'ler de köşegen elemanları olsun. Hipotez, rankı $q$ olan $q \times p$ boyutlu bir $C$ matrisiyle $C \beta = 0$'dır ve $F$, @eq:nlm-f istatistiğidir. $p$ ve $q$ sayıları $n$'ye bağlı değildir, ama $X$ ve $C$ bağlı olabilir.

::: theorem thm:dlth-f-test (Büyük örneklemlerde F testi) {lean="none: not in Mathlib"}
$e_i$ hataları bağımsız ve aynı dağılımlı, ortalamaları $0$ ve varyansları $\sigma^2 \in (0, \infty)$ olsun. Hipotez doğru olsun ve $n \to \infty$ iken $\max_i h_{ii} \to 0$ olsun. O zaman $q F \Rightarrow \chi^2_q$ olur.
:::

::: proof
*Payda.* Burada $\operatorname{RSS} = \sum_i e_i^2 - e^{\mathsf T} \mathcal{H} e$'dir ve $e^{\mathsf T} \mathcal{H} e \ge 0$'ın ortalaması $\sigma^2 \operatorname{tr} \mathcal{H} = p \sigma^2$'dir. Demek ki Markov eşitsizliği gereğince $O_P(1)$'dir. $e_i^2$ için büyük sayılar yasası, olasılıkta $\operatorname{RSS}/(n - p) \to \sigma^2$ verir.

*Pay.* $\mathcal{H}_0$, $X$'in sütun uzayının $p - q$ boyutlu bir alt uzayı olan $\{ X \beta : C \beta = 0 \}$ üzerine ortogonal izdüşüm olsun. Hipotez altında $\operatorname{RSS}_0 - \operatorname{RSS} = e^{\mathsf T} (\mathcal{H} - \mathcal{H}_0) e$'dir. $\mathcal{H} - \mathcal{H}_0$ matrisi, rankı $q$ olan bir izdüşümdür. Demek ki $U^{\mathsf T} U = \mathbf{1}_q$ olan $n \times q$ boyutlu bir $U$ matrisiyle $U U^{\mathsf T}$'dir ve $S_n = U^{\mathsf T} e$ ile $\operatorname{RSS}_0 - \operatorname{RSS} = \lvert S_n \rvert^2$ olur. $u_i$, $U$'nun $i$ numaralı satırı olsun. O zaman $\lvert u_i \rvert^2 = (\mathcal{H} - \mathcal{H}_0)_{ii} \le h_{ii}$'dir.

*$S_n$'nin limiti.* $\lvert t \rvert = 1$ olan bir $t \in \mathbb{R}^q$ alalım. O zaman $a_i = t^{\mathsf T} u_i$, $\sum_i a_i^2 = 1$ ve $a_i^2 \le m_n = \max_i h_{ii}$ olmak üzere $t^{\mathsf T} S_n = \sum_i a_i e_i$'dir. $a_i e_i / \sigma$ için Lindeberg toplamı en çok $\sigma^{-2} E e_1^2 \mathbf{1} \{ m_n e_1^2 > \varepsilon^2 \sigma^2 \} \to 0$'dır. Demek ki @thm:lind-lindeberg-feller $t^{\mathsf T} S_n \Rightarrow N(0, \sigma^2)$, @thm:chf-cramer-wold ise $S_n \Rightarrow N(0, \sigma^2 \mathbf{1}_q)$ verir. Dolayısıyla $\lvert S_n \rvert^2 / \sigma^2 \Rightarrow \chi^2_q$ olur ve $q F$, bunun $1$'e yakınsayan bir değişkene bölümüdür.
:::

Bu, @prop:nlm-large-sample önermesini ispatlar. $F(q, n - p)$'nin kritik değerinin $q$ katı $\chi^2_q$'nunkine yakınsar, dolayısıyla olağan $F$ testinin düzeyi limitte doğrudur.

::: example ex:dlth-signs (Artı bir ve eksi bir olan hatalar)
Her biri $\frac12$ olasılıklı $\pm 1$ hatalarıyla $10$'ar kişilik iki grubu karşılaştırın. Bütün $h_{ii}$'ler $\frac1{10}$'dur. Bütün sonuçlar üzerinden toplam $P(F > 3.841) = 0.052$ verir. $F(1, 18)$'in $4.414$ kritik değeriyle büyüklük $0.042$'dir.

Şimdi birinci grubun bir, ikincisinin $n - 1$ üyesi olsun. Birinci gözlem için her $n$'de $h_{11} = 1$'dir. Limitte $F$, tek bir hatanın, $e_1 / \sigma$'nın, karesidir. $\pm 1$ hataları için olasılıkta $F \to 1$ elde ederiz ve test hiçbir zaman reddetmez. Hatalar $0.1$ olasılıkla $3$ ve $0.9$ olasılıkla $-\frac13$ olsun; ortalamaları $0$ ve varyansları $1$'dir. O zaman $F$, $0.1$ olasılıkla $9$'a, diğer durumlarda $\frac19$'a yakındır. Test limitte $0.05$ değil, $0.1$ olasılıkla reddeder.
:::

::: check chk:dlth-f-test
1. Büyüklükleri $n_1, \ldots, n_a$ olan $a$ grup için $h_{ii}$'leri hesaplayın. En büyüğü ne zaman $0$'a gider?
2. Neden $\sum_i h_{ii} = p$'dir? $\max_i h_{ii} \to 0$, $p/n$ hakkında ne söyler?
3. İspat, bütün hataların varyansının aynı olduğunu nerede kullanır?
:::
