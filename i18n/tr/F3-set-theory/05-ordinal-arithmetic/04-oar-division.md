---
title: Çıkarma ve bölme
source: content/F3-set-theory/05-ordinal-arithmetic/04-oar-division.md
source_hash: "dbbd884e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Toplama ve çarpma değişmeli olmadığı için çıkarma ve bölmenin iki yanı vardır. Solda bunlar doğal sayılardaki gibi işler. Sağda bozulurlar. Bu kısım, bir sonraki kısmın normal biçimi için gereken sol biçimleri ispatlar.

## Sol çıkarma ve bölme

::: theorem thm:oar-division (Çıkarma ve bölme)
$\alpha$ ve $\gamma$ ordinaller olsun.

1. $\alpha \le \gamma$ ise $\alpha + \beta = \gamma$ eşitliğini sağlayan tek bir $\beta$ ordinali vardır.
2. $\beta > 0$ ise şu koşulları sağlayan tek bir $q$ ordinali ve tek bir $r$ ordinali vardır:

$$
\alpha = \beta \cdot q + r \quad \text{ve} \quad r < \beta .
$$ {#eq:oar-division}
:::

::: proof
1. $D = \{\xi : \alpha \le \xi < \gamma\}$ kümesini $\gamma$'nın sıralamasıyla alalım ve $\beta = \operatorname{type}(D)$ olsun. $\gamma$ kümesi, $\alpha$ ve onu izleyen $D$'den oluşur, bu yüzden $\alpha \oplus D$ ile izomorftur ve @prop:oar-add-type gereğince $\gamma = \alpha + \beta$ olur. Ayrıca $\alpha + \beta' = \gamma$ ise, soldan sadeleştirme (@prop:oar-add-laws içindeki madde 4) ile $\beta' = \beta$ olur.
2. $S = \{\xi : \beta \cdot \xi \le \alpha\}$ olsun. $S$, $0$'ı içerir. $\beta \ge 1$ olduğu için @prop:oar-mul-laws içindeki madde 6, $\xi = 1 \cdot \xi \le \beta \cdot \xi$ verir. Bu yüzden $S$'nin her elemanı en çok $\alpha$'dır ve $S$ bir kümedir. $q = \sup S$ olsun. @prop:oar-mul-laws içindeki madde 8 ile $\beta \cdot q = \sup \{\beta \cdot \xi : \xi \in S\} \le \alpha$ olur. Böylece $q \in S$ ve $q$, $S$'nin en büyük elemanıdır. Madde 1 gereğince $\beta \cdot q + r = \alpha$ eşitliğini sağlayan bir $r$ vardır. $r \ge \beta$ olsaydı $\alpha \ge \beta \cdot q + \beta = \beta \cdot (q + 1)$ olurdu ve $q + 1 \in S$ çıkardı, bu yanlıştır. Demek ki $r < \beta$.

Teklik için $r, r' < \beta$ olmak üzere $\beta \cdot q + r = \beta \cdot q' + r'$ olsun ve $q < q'$ olduğunu varsayalım. O zaman $q + 1 \le q'$ olur ve şu eşitsizlik elde edilir:

$$
\beta \cdot q' + r' \ge \beta \cdot (q + 1) = \beta \cdot q + \beta > \beta \cdot q + r ,
$$

Burada @prop:oar-mul-laws içindeki madde 3 ve 4 ile @prop:oar-add-laws içindeki madde 3 ve 6 kullanılmıştır. Bu bir çelişkidir. Demek ki $q = q'$ olur ve soldan sadeleştirme ile $r = r'$ bulunur.
:::

::: lean thm:oar-division
:::

Madde 1'deki $\beta$ için $\gamma - \alpha$ yazarız. $q$ ve $r$'ye de $\alpha$'nın $\beta$'ya bölümü ve kalanı deriz. Mathlib bunları $\alpha / \beta$ ve $\alpha \mathbin{\%} \beta$ diye yazar.

::: example ex:oar-division (Bölme)
1. $\alpha = \omega^2 + \omega \cdot 3 + 5$ ordinalini $\omega$'ya bölün. Soldan dağılma özelliğiyle $\omega \cdot (\omega + 3) = \omega^2 + \omega \cdot 3$ olur, bu yüzden $\alpha = \omega \cdot (\omega + 3) + 5$ yazılır. Bölüm $\omega + 3$, kalan $5 < \omega$'dır.
2. $\omega^2 + 5$ ordinalini $\omega \cdot 2$'ye bölün. Burada $\omega \cdot 2 \cdot \omega = \omega \cdot (2 \cdot \omega) = \omega^2$ olduğu için bölüm $\omega$, kalan $5$'tir.
3. Soldan çıkarın: $\omega \cdot 2 - \omega = \omega$ ve $3 + (\omega + 5) = \omega + 5$ olduğu için $(\omega + 5) - 3 = \omega + 5$.
:::

## Sağ taraf bozulur

Sağ çıkarma, $\xi + \alpha = \gamma$ eşitliğini sağlayan $\xi$'yi arar. $\alpha = 1$ ve $\gamma = \omega$ için çözümü yoktur: $\xi + 1$ ordinali bir ardıldır ve $\omega$ bir limittir. Sağ bölme, $\xi \cdot \beta = \alpha$ eşitliğini sağlayan $\xi$'yi arar. $\beta = 2$ ve $\alpha = \omega$ için böyle bir $\xi$ yoktur: $\xi$ bir doğal sayıysa $\xi \cdot 2 = \xi + \xi$ bir doğal sayıdır, $\xi \ge \omega$ ise en az $\omega \cdot 2$ olur. Örnekteki madde 3, doğal sayılardan bir fark daha gösterir: $(\omega + 5) - 3$, $\omega + 5$'ten küçük değildir.

::: check chk:oar-division
1. $\omega \cdot 7 + 4$ ordinalinin $\omega \cdot 2$'ye, $\omega^3$ ordinalinin $\omega + 1$'e bölümünü ve kalanını bulun.
2. $\omega^2 - \omega$ ve $(\omega^2 + \omega) - \omega^2$ değerlerini hesaplayın.
3. $\xi + \omega = \omega^2$ eşitliğini sağlayan bir $\xi$ ordinali var mı? $\xi + 1 = \omega^2$ eşitliğini sağlayan bir ordinal var mı?
:::
