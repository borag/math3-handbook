---
title: Alıştırmalar
source: content/F3-set-theory/05-ordinal-arithmetic/exercises.md
source_hash: "54effdf0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:oar-compute-sums {level=1}
Her ordinali hesaplayın ve Cantor normal biçiminde yazın.

1. $3 + \omega + 5$
2. $\omega + 3 + \omega^2$
3. $(\omega + 1) + (\omega + 1)$
4. $2 \cdot \omega \cdot 3$
5. $\omega \cdot 2 \cdot \omega$
6. $(\omega \cdot 2 + 1) \cdot 2$
7. $(\omega + 5) \cdot \omega$
8. $\omega \cdot (\omega + 5)$
:::

::: exercise exr:oar-normal-forms {level=1}
1. Cantor normal biçiminde yazın: $\omega \cdot 3 + \omega^2 \cdot 2 + \omega^3 + 4$; $(\omega^2 + \omega + 1) \cdot 3$; $(\omega + 2)^2$; $\omega^{1 + \omega} \cdot 2 + \omega^{\omega + 1}$.
2. $2^\omega = \omega$ alarak Cantor normal biçiminde yazın: $2^{\omega + 3}$ ve $2^{\omega \cdot 2 + 1}$.
3. $\omega + 5$ ordinalini $2$ tabanında normal biçimde yazın.
:::

::: exercise exr:oar-which-equalities {level=1}
Bunlardan hangileri her $\alpha$, $\beta$ ve $\gamma$ ordinali için geçerlidir? Bozulan her biri için, onu bozan ordinaller verin.

1. $\alpha + \beta = \beta + \alpha$
2. $(\alpha + \beta) \cdot \gamma = \alpha \cdot \gamma + \beta \cdot \gamma$
3. $\alpha \cdot (\beta + \gamma) = \alpha \cdot \beta + \alpha \cdot \gamma$
4. $(\alpha \cdot \beta)^\gamma = \alpha^\gamma \cdot \beta^\gamma$
5. $\alpha^{\beta + \gamma} = \alpha^\beta \cdot \alpha^\gamma$
6. $\beta + \alpha = \gamma + \alpha$ ise $\beta = \gamma$
7. $\alpha < \beta$ ise $\alpha + \gamma < \beta + \gamma$
8. $\alpha^2 = \alpha \cdot \alpha$
:::

::: exercise exr:oar-order-pictures {level=1}
Her iyi sıralamanın sıra tipini verin.

1. $\mathbb{N}$ ve ardından $\{0, 1, 2\}$ kümesinin bir kopyası.
2. $\{0, 1, 2\}$ ve ardından $\mathbb{N}$ kümesinin bir kopyası.
3. Önce birinci koordinata, sonra ikinci koordinata göre sıralanmış $\mathbb{N} \times \{0, 1, 2\}$; ve aynı küme, önce ikinci koordinata, sonra birinci koordinata göre sıralanmış olarak.
4. $\mathbb{Q}$ kümesinin olağan sıralamasıyla $\{m - \tfrac{1}{n} : m, n \ge 1\}$ kümesi.
5. Önce birinci koordinata, sonra ikinciye, sonra üçüncüye göre sıralanmış $\mathbb{N}^3$ kümesi.
6. $\mathbb{N}$ kümesinin sonlu alt kümeleri; $(A \setminus B) \cup (B \setminus A)$ simetrik farkının en büyük elemanı $B$ içindeyse $A < B$ olsun.
:::

::: exercise exr:oar-left-cancellation {level=2}
1. @prop:oar-add-laws içindeki madde 4'ü madde 3'ten, @prop:oar-mul-laws içindeki madde 5'i madde 4'ten ispatlayın.
2. $\xi + \omega = \omega$ olan bütün $\xi$ ordinallerini ve $\xi \cdot \omega = \omega$ olan bütün $\xi$ ordinallerini bulun.
3. Sağdan sadeleştirmenin iki işlem için de bozulduğu sonucuna varın.
:::

::: exercise exr:oar-omega-plus-one-squared {level=2}
1. $(\omega + 1)^2$ ordinalini Cantor normal biçiminde hesaplayın. Onu, doğal sayıların binom formülünün vereceği değer olan $\omega^2 + \omega \cdot 2 + 1$ ile karşılaştırın.
2. Her $n \ge 1$ doğal sayısı için $\omega^n \le (\omega + 1)^n < \omega^{n + 1}$ olduğunu gösterin ve $(\omega + 1)^\omega = \omega^\omega$ sonucuna varın.
3. $(\omega + 1)^{\omega + 1}$ ordinalini hesaplayın.
:::

::: exercise exr:oar-absorption {level=2}
1. $\alpha < \omega^\gamma \le \beta$ olsun. $\alpha + \beta = \beta$ olduğunu ispatlayın. İpucu: @thm:oar-division ile $\beta = \omega^\gamma + \delta$ yazın ve @lem:oar-absorb lemmasını kullanın.
2. $\alpha + \beta = \beta$ eşitliğinin ancak ve ancak $\alpha \cdot \omega \le \beta$ olduğunda geçerli olduğunu ispatlayın.
:::

::: exercise exr:oar-two-to-omega {level=2}
1. @def:oar-exponentiation tanımından $2^\omega = \omega$ olduğunu, sonra her $n \ge 2$ doğal sayısı için $n^\omega = \omega$ olduğunu ispatlayın.
2. $2^{\omega + 1}$, $2^{\omega \cdot 2}$ ve $4^\omega$ ordinallerini hesaplayın.
3. $(2^2)^\omega$ ordinalini $2^{2 \cdot \omega}$ ve $2^{\omega \cdot 2}$ ile karşılaştırın. @prop:oar-exp-laws içindeki madde 3 bunlardan hangisini verir?
:::

::: exercise exr:oar-no-right-division {level=2}
1. $\xi + \omega = \omega \cdot 2$ denkleminin $\xi$ çözümlerinin, $n \in \omega$ için $\omega + n$ ordinalleri olduğunu gösterin. Demek ki sağ fark, varsa, tek olmak zorunda değildir.
2. Her $\xi$ için $\xi \cdot \omega$ ordinalinin $0$ ya da $\omega$'nın bir kuvveti olduğunu gösterin. $\xi \cdot \omega = \omega \cdot 2$ denkleminin çözümü olmadığı sonucuna varın.
3. $\omega = q \cdot 2 + r$ olacak biçimde $q$ ve $r < 2$ ordinallerinin bulunmadığını gösterin. Demek ki bölenin sağda olduğu bölme bozulur.
:::

::: exercise exr:oar-compute-goodstein {level=2 compute=true}
`examples/F3/cnf` paketini ya da kendi programınızı kullanın.

1. $2$ ve $3$ sayılarının Goodstein dizilerini, her terimin $o_{k + 2}(g_k)$ ordinaliyle birlikte hesaplayın.
2. $4$ sayısının Goodstein dizisinin ilk 12 terimini ve $g_9$ ile $g_{10}$ terimlerinin ordinallerini hesaplayın. Son basamak hangi terimlerde $0$ olur?
3. $5$ sayısının dizisinin ilk 5 terimini ordinalleriyle birlikte hesaplayın.
:::

::: exercise exr:oar-division-least {level=3}
Bu alıştırma, @thm:oar-division içindeki madde 2'nin, supremum yerine en küçük eleman kullanan ikinci bir ispatını verir. $\beta > 0$ olsun.

1. $\alpha < \beta \cdot (\alpha + 1)$ olduğunu gösterin. Böylece $\alpha < \beta \cdot \xi$ olan en küçük bir $\xi$ vardır. Ona $\xi_0$ deyin.
2. $\xi_0$ ordinalinin $0$ olmadığını ve limit olmadığını gösterin. İpucu: @prop:oar-mul-laws içindeki madde 8'i kullanın.
3. $\xi_0 = q + 1$ yazın. $\beta \cdot q \le \alpha < \beta \cdot q + \beta$ olduğunu gösterin ve ispatı soldan çıkarma ile bitirin.
:::

::: exercise exr:oar-change-of-base {level=3}
1. $\alpha = 2^{\delta_1} + \dots + 2^{\delta_k}$, $\alpha$ ordinalinin $\delta_1 > \dots > \delta_k$ olan $2$ tabanındaki normal biçimi olsun. Her üssü $\omega$ ile bölün: $\delta_i = \omega \cdot \eta_i + n_i$, $n_i < \omega$. $2^{\delta_i} = \omega^{\eta_i} \cdot 2^{n_i}$ olduğunu gösterin.
2. $\eta_i$ değeri aynı olan terimleri gruplayın ve sonucun $\alpha$ ordinalinin Cantor normal biçimi olduğunu gösterin.
3. Bunu kullanarak $2^{\omega^2 + \omega \cdot 3 + 1} + 2^{\omega^2 + 4} + 2^{\omega + 2} + 2^{\omega}$ ordinalini Cantor normal biçiminde yazın.
4. @thm:oar-cantor-normal-form teoreminin $b = \omega$ için tekliğini, @prop:oar-normal-compare önermesinden ispatlayın.
:::

::: exercise exr:oar-weak-goodstein {level=3}
$n$ sayısının *zayıf Goodstein dizisi*, her terimi $b$ tabanında olağan biçimde yazar; üsleri $b$ tabanında yazmaz. Yani $h_0 = n$ ve $h_k$, $k + 2$ tabanında $\sum_i (k + 2)^{e_i} \cdot d_i$ ise, $h_k > 0$ olduğu sürece $h_{k + 1} = \sum_i (k + 3)^{e_i} \cdot d_i - 1$ olur.

1. $h_k$ terimine $\sum_i \omega^{e_i} \cdot d_i$ ordinalini karşılık getirin ve bu ordinallerin kesin olarak azaldığını gösterin. Her zayıf Goodstein dizisinin, $\omega^\omega$ altındaki ordinallerle $0$'a ulaştığı sonucuna varın.
2. $4$ sayısının zayıf Goodstein dizisini hesaplayın ve dizinin $h_{21}$ terimiyle $0$'a ulaştığını gösterin.
3. @thm:oar-goodstein teoreminin ispatının nerede $\varepsilon_0$'a kadar olan ordinallere ihtiyaç duyduğunu, bu ispatın ise yalnızca $\omega^\omega$ altındakilere ihtiyaç duyduğunu açıklayın.
:::

::: exercise exr:oar-epsilon-countable {level=3}
1. $\alpha$ ve $\beta$ sayılabilir olduğunda $\alpha + \beta$ ve $\alpha \cdot \beta$ ordinallerinin sayılabilir olduğunu gösterin. İpucu: @prop:oar-add-type ve @prop:oar-mul-type.
2. $\alpha$ ve $\beta$ sayılabilir olduğunda $\alpha^\beta$ ordinalinin sayılabilir olduğunu gösterin. İpucu: @prop:oar-finite-support.
3. @eq:oar-epsilon-zero içindeki her $e_n$ ordinalinin sayılabilir olduğu sonucuna varın.
4. $\varepsilon_0$ ordinalinin sayılabilir olduğunu seçim aksiyomunu hiç kullanmadan ispatlayın: $\varepsilon_0$ altındaki her ordinali ağacı yoluyla sonlu bir simge dizisi olarak yazın ve @thm:oar-cantor-normal-form teoremini kullanın.
:::

::: exercise exr:oar-normal-product {level=3}
$\alpha > 0$ ve $\alpha' > 0$ ordinallerinin baş üsleri $\beta_1$ ve $\beta'_1$ olsun.

1. @sec:oar-computing kısmındaki çarpım formülünün sağ tarafının, hiçbir terim soğurulmadan ya da kaynaşmadan, olduğu gibi bir Cantor normal biçimi olduğunu ve $\alpha \cdot \alpha'$ ordinalinin baş üssünün $\beta_1 + \beta'_1$ olduğunu gösterin.
2. Her $n \ge 1$ doğal sayısı için $\alpha^n$ ordinalinin baş üssünün $\beta_1 \cdot n$ olduğu sonucuna varın.
3. $\alpha \ge \omega$ olduğunda $\alpha^\omega = \omega^{\beta_1 \cdot \omega}$ olduğunu ispatlayın. $(\omega^2 + 1)^\omega$ ve $(\omega^\omega + \omega)^\omega$ ordinallerini bulun.
:::

::: exercise exr:oar-cantor-paper {level=4 source=cantor1897}
Cantor'un *Beiträge* eserinin [@cantor1897] ikinci kısmının 14-20 numaralı paragraflarını, Almanca olarak ya da Jourdain'in İngilizce çevirisinden okuyun. Cantor iki sıra tipinin toplamını ve çarpımını nasıl tanımlıyor ve çarpanı hangi tarafa koyuyor? 19. paragraftaki normal biçimini @thm:oar-cantor-normal-form teoremiyle, 20. paragraftaki epsilon sayılarını @def:oar-epsilon-number tanımıyla karşılaştırın. Onun teorisi hangi sayıları kapsıyor, bizimki hangilerini?
:::

::: exercise exr:oar-goodstein-paper {level=4 source=goodstein1944}
Goodstein'ın 1944 tarihli makalesini [@goodstein1944], Rathjen'in anlatımıyla [@rathjen2015] birlikte okuyun. Kısıtlı ordinal teoremi nedir ve Goodstein doğal sayılar hakkında hangi önermenin ona denk olduğunu ispatlıyor? @thm:oar-goodstein teoreminin ispatının bu denkliğin bir yönünü nasıl kullandığını açıklayın. Gentzen'in teoremi [@gentzen1936] 1944'te $\varepsilon_0$ altındaki ordinalleri neden ilgi çekici kıldı?
:::

::: exercise exr:oar-kirby-paris {level=4 source=kirby1982}
Kirby ve Paris'in makalesini [@kirby1982] okuyun. Goodstein dizileri hakkındaki sonuçlarını belirtin ve bu sonucun hangi teoride geçerli olduğunu söyleyin. Onların hidra oyununu ve $\varepsilon_0$ altındaki ordinallerin bu oyundaki rolünü anlatın. Bu sonuç @thm:oar-goodstein teoremiyle neden çelişmez?
:::
