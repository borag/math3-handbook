---
title: Cantor normal biçimi
source: content/F3-set-theory/05-ordinal-arithmetic/05-oar-cantor-normal-form.md
source_hash: "92f22db8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her doğal sayının 10 tabanında ve her $b \ge 2$ tabanında tek bir yazılışı vardır. Aynısı, $b \ge 2$ olan her ordinal taban için ordinallerde de geçerlidir. $\omega$ tabanında basamaklar doğal sayılardır ve bu yazılış Cantor normal biçimidir.

## Normal biçimler

::: definition def:oar-normal-form (Normal biçim)
$b \ge 2$ bir ordinal olsun. Bir $\alpha$ ordinalinin *$b$ tabanında normal biçimi*, şu biçimde bir ifadedir:

$$
\alpha = b^{\beta_1} \cdot \gamma_1 + b^{\beta_2} \cdot \gamma_2 + \dots + b^{\beta_k} \cdot \gamma_k
$$ {#eq:oar-normal-form}

Burada $k \ge 0$, üsler $\beta_1 > \beta_2 > \dots > \beta_k$ ve basamaklar $0 < \gamma_i < b$ olur. $k = 0$ için toplam boştur ve $\alpha = 0$ olur. $b = \omega$ için basamaklar $c_i > 0$ doğal sayılarıdır ve bu ifade $\alpha$'nın **Cantor normal biçimi** (Cantor normal form) olur:

$$
\alpha = \omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k .
$$
:::

::: lean def:oar-normal-form
:::

$b$ ve $\alpha$ doğal sayı olduğunda üsler de doğal sayıdır ve $b$ tabanında normal biçim, $0$ basamakları yazılmadan, $b$ tabanındaki olağan yazılıştır. Örneğin 2 tabanında $35 = 2^5 + 2^1 + 2^0$ olur.

İlk lemma, bir normal biçimi baş terimiyle sınırlar.

::: lemma lem:oar-normal-bound (Normal biçim, bir sonraki kuvvetinin altındadır)
$\beta_1 > \dots > \beta_k$ ve $0 < \gamma_i < b$ ise ve $k \ge 1$ ise

$$
b^{\beta_1} \le b^{\beta_1} \cdot \gamma_1 + \dots + b^{\beta_k} \cdot \gamma_k < b^{\beta_1} \cdot (\gamma_1 + 1) \le b^{\beta_1 + 1} .
$$
:::

::: proof
İlk eşitsizlik $\gamma_1 \ge 1$ olduğu için geçerlidir. Son eşitsizlik $\gamma_1 + 1 \le b$ olduğu için geçerlidir. Ortadaki için $k$ üzerinde tümevarım kullanırız. $k = 1$ için $b^{\beta_1} \cdot \gamma_1$ terimi $b^{\beta_1} \cdot \gamma_1 + b^{\beta_1} = b^{\beta_1} \cdot (\gamma_1 + 1)$ değerinden küçüktür. $k > 1$ için $b^{\beta_2} \cdot \gamma_2 + \dots$ kuyruğu, hipotez gereğince $b^{\beta_2 + 1} \le b^{\beta_1}$ değerinden küçüktür. Sola $b^{\beta_1} \cdot \gamma_1$ ekleyin ve @prop:oar-add-laws içindeki madde 3'ü kullanın.
:::

::: lean lem:oar-normal-bound
:::

## Varlık ve teklik

::: theorem thm:oar-cantor-normal-form (Cantor normal biçimi)
$b \ge 2$ olsun. Her $\alpha$ ordinalinin $b$ tabanında tek bir normal biçimi vardır. Özel olarak, $\alpha > 0$ olan her ordinal yalnızca tek bir biçimde

$$
\alpha = \omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_k} \cdot c_k
$$

olarak yazılabilir; burada $\beta_1 > \dots > \beta_k$ ve $c_i > 0$ doğal sayılardır.
:::

::: proof
*Varlık.* $\alpha$ üzerinde tümevarım kullanırız. $\alpha = 0$ için $k = 0$ alın. $\alpha > 0$ olsun ve $S = \{\beta : b^\beta \le \alpha\}$ olsun. $S$, $0$'ı içerir ve @prop:oar-exp-laws içindeki madde 6 gereğince her elemanı en çok $\alpha$'dır. $\beta_1 = \sup S$ olsun. @prop:oar-exp-laws içindeki madde 7 gereğince $b^{\beta_1} = \sup \{b^\beta : \beta \in S\} \le \alpha$ olur, yani $\beta_1$, $S$'nin en büyük elemanıdır. @thm:oar-division ile bölelim; şunu buluruz:

$$
\alpha = b^{\beta_1} \cdot \gamma_1 + \rho , \qquad \rho < b^{\beta_1} .
$$

Burada $\gamma_1 > 0$ olur, çünkü aksi hâlde $\alpha = \rho < b^{\beta_1}$ olurdu. Ayrıca $\gamma_1 < b$ olur, çünkü aksi hâlde $\alpha \ge b^{\beta_1} \cdot b = b^{\beta_1 + 1}$ olurdu ve $\beta_1 + 1 \in S$ çıkardı. Şimdi $\rho < b^{\beta_1} \le \alpha$ olduğundan hipotez gereğince $\rho$'nun bir normal biçimi vardır. $\rho > 0$ ise onun baş üssü $\beta_2$ için $b^{\beta_2} \le \rho < b^{\beta_1}$ olur, dolayısıyla @prop:oar-exp-laws içindeki madde 4 gereğince $\beta_2 < \beta_1$ olur. $b^{\beta_1} \cdot \gamma_1$ terimini $\rho$'nun normal biçiminin önüne koyun.

*Teklik.* Yine $\alpha$ üzerinde tümevarımla. $\alpha > 0$ ordinalinin bir normal biçimini @eq:oar-normal-form olarak alın. @lem:oar-normal-bound gereğince $b^{\beta_1} \le \alpha < b^{\beta_1 + 1}$ olur, yani $\beta_1$, $b^\beta \le \alpha$ koşulunu sağlayan en büyük $\beta$'dır. $\rho = b^{\beta_2} \cdot \gamma_2 + \dots$ kuyruğu $b^{\beta_2 + 1} \le b^{\beta_1}$ değerinden küçüktür. Bu yüzden $\alpha = b^{\beta_1} \cdot \gamma_1 + \rho$, $\alpha$'nın $b^{\beta_1}$ ile bir bölmesidir ve $\gamma_1$ ile $\rho$, @thm:oar-division içindeki bölüm ve kalandır. Dolayısıyla $\beta_1$, $\gamma_1$ ve $\rho$ yalnızca $\alpha$'ya bağlıdır. $\rho < \alpha$ olduğundan hipotez, $\rho$'nun yalnızca bir normal biçimi olduğunu söyler.
:::

::: lean thm:oar-cantor-normal-form
:::

İlgili ordinallerle hesap yapabiliyorsanız ispat bir algoritmadır: $\alpha$'dan büyük olmayan en büyük $b^{\beta_1}$ kuvvetini alın, bölün ve kalanla aynısını yineleyin. 10 tabanındaki doğal sayılar için basamakları bulmanın olağan yolu budur.

::: example ex:oar-normal-forms (Normal biçimler)
1. @sec:oar-multiplication gereğince $(\omega + 1) \cdot 2 = \omega \cdot 2 + 1 = \omega^1 \cdot 2 + \omega^0 \cdot 1$.
2. $\omega \cdot 3 + \omega^2 = \omega^2$: $\alpha = \omega \cdot 3 + \omega^2$ ordinalinin baş kuvveti $\omega^2$'dir, $\omega^2$'ye bölümü $1$'dir ve kalan $0$'dır. Soldaki küçük terim soğurulur.
3. $2^{\omega + 1} = 2^\omega \cdot 2 = \omega \cdot 2$. 2 tabanında bu ordinal tek terimli $2^{\omega + 1}$'dir, $\omega$ tabanında ise $\omega \cdot 2$'dir.
4. $\omega^{\omega + 1} \cdot 2 + \omega^3 + 5$ ordinali Cantor normal biçimindedir. Üsleri olan $\omega + 1$, $3$ ve $0$'ın da normal biçimleri vardır: $\omega + 1 = \omega^1 + \omega^0$, $3 = \omega^0 \cdot 3$ ve $\omega^1$ içindeki $1$ üssü $\omega^0$'dır.
:::

## Ağaç olarak normal biçimler

Örnekteki madde 4, üsleri de normal biçimde yazar, sonra onların üslerini ve böyle devam eder. Sonuç, @fig:oar-cnf-tree içinde çizilen bir ağaçtır. Her düğüm bir $\omega^\beta \cdot c$ terimidir; $c$ katsayısını taşır ve çocukları $\beta$'nın normal biçimindeki terimlerdir. Yapraklar $\omega^0 \cdot c = c$ terimleridir.

::: figure fig:oar-cnf-tree {fig=f3-oar-cnf-tree width=0.85}
$\omega^{\omega + 1} \cdot 2 + \omega^3 + 5$ ifadesinin Cantor normal biçimi, bir ağaç olarak. Kökün her terim için bir çocuğu vardır. $\omega^\beta \cdot c$ teriminin altında, $\beta$ üssünün normal biçimindeki terimler asılıdır. Üssü $0$ olan bir terim yapraktır.
:::

Üslerin $\alpha$'dan küçük olması gerekmez. @prop:oar-exp-laws içindeki madde 6, $\beta_1 \le \omega^{\beta_1} \le \alpha$ verir, ama eşitlik olabilir: $\omega^\varepsilon = \varepsilon$ ise $\varepsilon$'un normal biçimi $\omega^\varepsilon$'dur ve ağacı sonlu değildir. Bir sonraki kısım, bunun $\varepsilon_0$ ordinalinin altında gerçekleşmediğini gösterir.

::: check chk:oar-cantor-normal-form
1. $\omega \cdot 2 + 3 + \omega$ ve $(\omega^2 + 1) \cdot \omega$ ifadelerini Cantor normal biçiminde yazın.
2. $100$ doğal sayısını 3 tabanında normal biçimde yazın.
3. $\omega^\omega$ ordinalini 2 tabanında normal biçimde yazın. ($2^\omega = \omega$ eşitliğini kullanın.)
:::
