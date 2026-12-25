---
title: Gelfond'un yardımcı fonksiyonu
source: content/T8-diophantine-approximation/05-gelfond-schneider/05-dgsc-gelfond.md
source_hash: "b6bad721"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $\alpha$ ve $\beta$ karmaşık sayılar olsun. Gerçek sıfırları saymak artık mümkün değildir, bu yüzden bir şeyin sıfır olmaması için başka bir nedene ihtiyacımız var. Gelfond böyle bir nedeni üstel fonksiyonun türevlerinde buldu.

Bu kısımda ve sonraki kısımda şu verileri sabit tutuyoruz. $\lambda \neq 0$, $\alpha = e^\lambda$ cebirsel olacak şekilde bir karmaşık sayı olsun ve $\beta$ cebirsel ve irrasyonel olsun. $\gamma = e^{\beta\lambda}$ sayısının da cebirsel olduğunu varsayalım. @prop:dgsc-logarithms gereğince teorem bunun imkânsız olduğunu söyler. $K = \mathbb{Q}(\alpha, \beta, \gamma)$ ve $d = [K : \mathbb{Q}]$ olsun. İspat dört adımdan oluşur.

1. Siegel lemması, $1, \dots, m$ noktalarında yüksek mertebeden sıfırları olan bir $R$ fonksiyonu, yani üstel fonksiyonların bir toplamını verir.
2. Fonksiyon her yerde sıfır değildir. Bu yüzden bir $R^{(r)}(l_0)$ türevi sıfır değildir ve böyle $r$'lerin en küçüğünü alırız.
3. Cauchy integral formülü bu türevin küçük olduğunu gösterir.
4. Bu türev, $\lambda$'nın bir kuvveti farkıyla, $K$'nin bir elemanıdır. Bu yüzden Liouville eşitsizliği onun o kadar da küçük olmadığını gösterir.

## Fonksiyon ve türevleri

Bir $q \geq 1$ tam sayısı ve $\eta_{ab} \in \mathcal{O}_K$, $1 \leq a, b \leq q$ sayıları için şu tam fonksiyonu ele alırız:
$$ R(z) = \sum_{a=1}^q\sum_{b=1}^q\eta_{ab}e^{(a + b\beta)\lambda z} . $$ {#eq:dgsc-auxiliary}
Bu, $\alpha^z = e^{\lambda z}$ ve $\alpha^{\beta z} = e^{\beta\lambda z}$ fonksiyonlarının ikisine göre bir polinomdur. Her türev bir $(a + b\beta)\lambda$ çarpanı getirir. Bir $l$ tam sayısında şunu elde ederiz:
$$ R^{(r)}(l) = \lambda^r\rho_r(l), \qquad \rho_r(l) = \sum_{a,b}\eta_{ab}(a + b\beta)^r\alpha^{al}\gamma^{bl} . $$ {#eq:dgsc-derivatives}
@cor:dlwt-functions gereğince $\lambda$ sayısı aşkındır, bu yüzden $R^{(r)}(l)$ türevi genel olarak $K$'de değildir. Ama $\lambda \neq 0$'dır ve $\lambda^r$ ile böleriz. $\rho_r(l)$ sayısı $K$'dedir ve ancak ve ancak $R^{(r)}(l)$ sıfır ise sıfırdır.

$c \geq 1$ tam sayısı, $c\alpha$, $c\beta$ ve $c\gamma$ sayıları cebirsel tam sayı olacak şekilde seçilmiş olsun. $H \geq 1$ sayısı $\operatorname{house}(\alpha)$, $\operatorname{house}(\gamma)$ ve $1 + \operatorname{house}(\beta)$ sayılarının her birinden büyük ya da ona eşit olsun. İspatın geri kalanında $c$ ve $H$ sayılarını aynı tutuyoruz.

## Parametrelerin seçimi

Şöyle olsun:
$$ m = 2d + 2, \qquad q = 2mk, \qquad n = 2mk^2 \qquad (k = 1, 2, 3, \dots) . $$ {#eq:dgsc-parameters}
O hâlde $q^2 = 4m^2k^2 = 2mn$ ve $q \leq n$ olur. $m$ sayısı sabittir ve $k$ sonsuza gidecektir. $1, \dots, m$ noktalarında, yani $m$ noktada, mertebesi en az $n$ olan sıfırlar istiyoruz. Bunlar $0 \leq r < n$ ve $1 \leq l \leq m$ için $mn$ tane $\rho_r(l) = 0$ denklemidir. $q^2 = 2mn$ tane $\eta_{ab}$ bilinmeyeni vardır, yani iki katı kadar. Bu yüzden Siegel lemmasındaki üs $1$'dir. @fig:dgsc-parameters bu dengeyi gösterir.

::: figure fig:dgsc-parameters {fig=t8-dgsc-parameters width=0.8}
$d = 1$, $k = 1$ durumu; burada $m = 4$ ve $q = n = 8$ olur. Sol: her $\eta_{ab}$ bilinmeyeni için bir hücre. Sağ: her denklem için, $r$ mertebesi ve $l$ noktasıyla birlikte, bir hücre. $64$ bilinmeyen ve $32$ denklem vardır.
:::

::: proposition prop:dgsc-auxiliary (Gelfond'un yardımcı fonksiyonu) {lean="none: a step of the proof on paper"}
$\alpha$, $\beta$, $\gamma$ sayılarına ve $K$'nin bir tam tabanına bağlı olan ama $k$'ye bağlı olmayan, şu özelliğe sahip bir $C_2 \geq 1$ sabiti vardır. Her $k$ için, hepsi birden sıfır olmayan ve $\operatorname{house}(\eta_{ab}) \leq C_2^nn^{n/2}$ koşulunu sağlayan öyle $\eta_{ab} \in \mathcal{O}_K$ sayıları vardır ki @eq:dgsc-auxiliary ile verilen $R$ fonksiyonunun $1, \dots, m$ noktalarının her birinde mertebesi en az $n$ olan bir sıfırı vardır.
:::

::: proof
$\rho_r(l) = 0$ denklemini $c^{n + 2mq}$ ile çarpın. O zaman $\eta_{ab}$'nin katsayısı $c^{n + 2mq}(a + b\beta)^r\alpha^{al}\gamma^{bl}$ olur. Bu bir cebirsel tam sayıdır, çünkü $\alpha$, $\beta$, $\gamma$ sayılarına göre derece $r + al + bl \leq n + 2mq$ olur. $\operatorname{house}(a + b\beta) \leq qH$ eşitsizliği vardır. Bu yüzden katsayının evi en çok şudur:
$$ c^{n+2mq}(qH)^nH^{2mq} \leq (cH)^{(1+2m)n}q^n = (cH)^{(1+2m)n}(2m)^{n/2}n^{n/2} . $$
Burada $q \leq n$ ve $q^2 = 2mn$ olduğunu kullandık. Sağ tarafa $C_1^nn^{n/2}$ deyin; burada $C_1 = (cH)^{1+2m}(2m)^{1/2}$.

Şimdi @cor:dgsc-siegel-number-field içindeki 2 numaralı maddeyi $mn$ denklem ve $2mn$ bilinmeyenle uygulayın. Üs $1$'dir. Sıfır olmayan ve şunu sağlayan bir çözüm vardır:
$$ \operatorname{house}(\eta_{ab}) \leq c_K \cdot c_K \cdot 2mn \cdot C_1^nn^{n/2} \leq C_2^nn^{n/2}, \qquad C_2 = 4mc_K^2C_1 , $$
çünkü $n \leq 2^n$.
:::

$n^{n/2}$ çarpanı $(a + b\beta)^r$ kuvvetlerinden gelir. $q \approx \sqrt n$ büyüklüğünün nedeni budur. Daha az üsle yeterince bilinmeyen olmazdı.

## Fonksiyon sıfır değildir

::: lemma lem:dgsc-first-order (Bir türev sıfır değildir) {lean="none: a step of the proof on paper"}
$\eta_{ab}$, hepsi birden sıfır olmayan sayılar ve $l$ bir tam sayı olsun. O zaman $0 \leq r < q^2$ ve $\rho_r(l) \neq 0$ olacak şekilde bir $r$ mertebesi vardır.
:::

::: proof
$q^2$ tane $a + b\beta$ sayısı birbirinden farklıdır, çünkü $\beta$ irrasyoneldir: $a + b\beta = a' + b'\beta$ ve $b \neq b'$ olsaydı $\beta = (a' - a)/(b - b')$ elde ederdik. Bu sayılara $w_1, \dots, w_{q^2}$ adını verin ve $c_1, \dots, c_{q^2}$, aynı sırayla $\eta_{ab}\alpha^{al}\gamma^{bl}$ sayıları olsun. $\alpha$ ve $\gamma$ sıfırdan farklı olduğu için en az bir $c_i$ sıfır değildir.

Bütün $r < q^2$ için $\sum_ic_iw_i^r = 0$ olduğunu varsayalım. O zaman derecesi $q^2$'den küçük olan her $P$ polinomu için $\sum_ic_iP(w_i) = 0$ olur. $j$'yi sabit tutun ve $P(x) = \prod_{i \neq j}(x - w_i)$ alın. $c_jP(w_j) = 0$ elde ederiz ve $P(w_j) \neq 0$'dır. Bu yüzden her $j$ için $c_j = 0$ olur, bu bir çelişkidir.
:::

@prop:dgsc-auxiliary ile verilen fonksiyon için $r$, en az bir $l \in \{1, \dots, m\}$ için $\rho_r(l) \neq 0$ olacak şekildeki en küçük tam sayı olsun. Lemma gereğince bu sayı vardır ve şu sağlanır:
$$ n \leq r < q^2 = 2mn . $$ {#eq:dgsc-order}
Bundan sonra birinci eşitsizliğe ve $r$'nin sonlu olmasına ihtiyacımız var. $1, \dots, m$ arasından $\rho_r(l_0) \neq 0$ olan bir $l_0$ noktası seçer ve $\rho = \rho_r(l_0)$ yazarız.

::: example ex:dgsc-parameters (İkinin karekökü için parametreler)
$\alpha = 2$ ve $\beta = \sqrt2$ olsun ve $\gamma = 2^{\sqrt2}$ sayısının $\mathbb{Q}(\sqrt2)$ üzerinde ikinci dereceden olduğunu varsayalım. O zaman $d = 4$ ve $m = 10$ olur ve @eq:dgsc-parameters bağıntıları $q = 20k$ ve $n = 20k^2$ verir. Daha $k = 1$ için bile $\mathcal{O}_K$ içinde $400$ bilinmeyen ve $200$ denklem vardır. $\mathbb{Z}$ üzerinde bunlar $1600$ bilinmeyen ve $800$ denklemdir. $R$ fonksiyonunun $400$ tane $\eta_{ab}2^{(a + b\sqrt2)z}$ terimi ve $1, \dots, 10$ noktalarında mertebesi en az $20$ olan sıfırları vardır. @eq:dgsc-order gereğince, sıfırdan farklı bir değer veren ilk $r$ mertebesi $20 \leq r < 400$ koşulunu sağlar.
:::

::: check chk:dgsc-gelfond
1. $d = 2$ ve $k = 3$ olsun. $m$, $q$, $n$ sayılarını, denklem sayısını ve bilinmeyen sayısını hesaplayın.
2. Siegel lemmasını kullanmadan önce neden $\lambda^r$ ile böleriz?
3. $\beta = \frac12$ olduğunu varsayalım. @eq:dgsc-auxiliary toplamının $1 \leq a, b \leq 3$ olan terimlerinden hangi ikililerin üsleri aynıdır?
:::
