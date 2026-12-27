---
title: İrrasyonellik ölçüleri
source: content/T8-diophantine-approximation/03-liouville-e-pi/03-dliu-measure.md
source_hash: "62b0f3c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İrrasyonel bir sayı hiçbir kesre eşit değildir. Her kesirden en az ne kadar uzaktır? Açık sabitler içeren bir cevap, sayıyı belli bir paydası olan kesirlerden ayırt etmek için kaç ondalık basamak hesaplamamız gerektiğini söyler.

::: definition def:dliu-irrationality-measure (İrrasyonellik ölçüsü)
$\xi$ irrasyonel olsun. $\xi$'nin $\nu$ üslü bir **irrasyonellik ölçüsü** (measure of irrationality), şu biçimde bir alt sınırdır:
$$ \Bigl\lvert\xi - \frac pq\Bigr\rvert > \frac{c}{q^{\nu}} \qquad\text{bütün tam sayılar için: } p \text{ ve } q \geq 1 , $$ {#eq:dliu-measure}
burada $c > 0$, yalnızca $\xi$ ve $\nu$'ye bağlı bir sabittir.
:::

Ölçü sözcüğünün burada Lebesgue ölçüsüyle bir ilgisi yoktur. Sınır $q$'nun bir fonksiyonudur ve kesirlerin ne kadar iyi yaklaşabildiğini ölçer. Bir ispat $c$'yi hesaplamamıza izin veriyorsa ölçüye etkin deriz. Bütün $q \geq q_0$ için bir sınır yeterlidir: geriye sonlu sayıda $q$ kalır ve bunların her biri için $\lvert\xi - p/q\rvert$ ifadesinin $0$'dan büyük bir en küçük değeri vardır. Bu yüzden daha küçük bir $c$ onları da kapsar.

Bölüm 2, $\mu(\xi)$ irrasyonellik üssünü, $0 < \lvert\xi - p/q\rvert < q^{-\nu}$ eşitsizliğinin en sade biçimde sonsuz çoklukta çözümünün olduğu $\nu$ sayılarının en küçük üst sınırı olarak tanımladı (@def:dcfr-irrationality-exponent). İki kavram birbirine uyar.

::: proposition prop:dliu-measure-exponent (Ölçüler ve üs) {lean="none: Mathlib has LiouvilleWith, but no irrationality exponent"}
$\xi$ irrasyonel olsun.

1. $\xi$'nin $\nu$ üslü bir irrasyonellik ölçüsü varsa $\mu(\xi) \leq \nu$ olur.
2. Her $\nu > \mu(\xi)$ için $\nu$ üslü bir irrasyonellik ölçüsü vardır.
3. $\xi$, ancak ve ancak $\mu(\xi) = \infty$ ise, yani hiçbir irrasyonellik ölçüsü yoksa bir Liouville sayısıdır.
:::

::: proof
(1) $\mu(\xi) > \nu$ olduğunu varsayalım ve $\nu < \nu' < \mu(\xi)$ olacak şekilde bir $\nu'$ seçelim. Sonsuz çoklukta $p/q$ için hata $q^{-\nu'}$ değerinden küçüktür. Her $q$ için böyle $p$'ler sonlu sayıdadır, bu yüzden bunlar arasında $q$ sınırsızdır. Ama $q^{\nu'-\nu} \geq 1/c$ olduğunda $c q^{-\nu} < q^{-\nu'}$ sağlanmaz.

(2) $\nu > \mu(\xi) \geq 2$ olur. En sade biçimdeki kesirlerden yalnızca sonlu sayıda olanının hatası $q^{-\nu}$ değerinden küçüktür. $c_0 > 0$, $1$ sayısının ve bu kesirler için $q^{\nu}\lvert\xi - p/q\rvert$ değerlerinin en küçüğü olsun. O zaman en sade biçimdeki her kesir için $\lvert\xi - p/q\rvert \geq c_0q^{-\nu}$ olur. Genişletilmiş bir $(kp)/(kq)$ kesri için sol taraf aynıdır, sağ taraf ise daha küçüktür. $c = c_0/2$ alalım.

(3) $\mu(\xi) = \infty$ ise her $n$ için sonsuz çoklukta kesrin hatası $q^{-n}$ değerinden küçüktür ve bunlardan birinde $q \geq 2$ olur. Bu yüzden $\xi$ bir Liouville sayısıdır. Tersine, $\xi$ bir Liouville sayısı olsun ve @eq:dliu-measure eşitsizliğinin bir $c$ ve bir $\nu$ ile sağlandığını varsayalım. Her $n > \nu$ için $q \geq 2$ ve $c q^{-\nu} < q^{-n}$ olan bir kesir vardır. Bu yüzden bütün $n > \nu$ için $2^{n-\nu} \leq q^{n-\nu} < 1/c$ olur, bu ise yanlıştır. Demek ki $\xi$'nin hiçbir ölçüsü yoktur ve (2) gereğince $\mu(\xi) = \infty$ olur.
:::

Rasyonel bir $\xi = a/b$ sayısı için $\mu(\xi) = 1$ olur ve bütün $p/q \neq \xi$ için $\lvert\xi - p/q\rvert \geq \frac{1}{bq}$ sağlanır. Ama bu sayının irrasyonellik ölçüsü yoktur, çünkü $p/q = \xi$ için hata $0$'dır.

$e$ için $2$'nin üstündeki her üs mümkündür. Derecesi $d$ olan gerçek bir cebirsel irrasyonel sayı için Liouville teoremi $d$ üssünü ve hesaplanabilen bir sabiti verir.

## Bir kesir dizisinden bir ölçüye

Kısmi bölümlerini bilmediğimiz bir sayı için nasıl bir ölçü bulabiliriz? Sıradaki lemma ana araçtır. Bu lemma iyi kesirlerden oluşan bir dizi ister. Kesirlerin hataları çok büyük olmamalı, çok küçük de olmamalıdır. Lemmada $o(1)$, $0$'a yakınsayan bir dizinin yerine geçer.

::: lemma lem:dliu-sequence (Bir diziden bir ölçü) {lean="none: not in Mathlib"}
$\xi$ gerçek olsun ve $0 < r < 1 < R$ olsun. $n \geq 1$ için $a_n$ ve $b_n \neq 0$ tam sayıları şunları sağlasın:
$$ \lvert b_n\xi - a_n\rvert = r^{n(1+o(1))}, \qquad \lvert b_n\rvert \leq R^{n(1+o(1))} \qquad (n \to \infty) . $$
O zaman $\xi$ irrasyoneldir ve şu sağlanır:
$$ \mu(\xi) \leq 1 + \frac{\log R}{\log(1/r)} . $$
:::

İspatın planı şudur: $p/q$ verildiğinde, $b_n\xi - a_n$ formunun $\frac{1}{2q}$ değerinden küçük olduğu ilk $n$'yi alırız. $a_n/b_n \neq p/q$ ise bu iki kesrin uzaklığı $\xi$'yi $p/q$ kesrinden uzak tutar. Eşitlerse bunu formun alt sınırı yapar.

::: proof
$l_n = b_n\xi - a_n$ yazalım. Önce, $\xi$ irrasyoneldir: $b \geq 1$ ile $\xi = a/b$ ise $bl_n = ab_n - ba_n$ bir tam sayıdır. Bu sayı büyük $n$ için $0$ değildir ama $0$'a yakınsar, bu bir çelişkidir.

$0 < \varepsilon < \frac12$ olsun. Bu seçim önce gelir ve aşağıdaki bütün sabitler $\varepsilon$'a bağlı olabilir. Öyle bir $n_0$ vardır ki bütün $n \geq n_0$ için şunlar sağlanır:
$$ r^{n(1+\varepsilon)} \leq \lvert l_n\rvert \leq r^{n(1-\varepsilon)}, \qquad \lvert b_n\rvert \leq R^{n(1+\varepsilon)} . $$ {#eq:dliu-two-sided}
Özel olarak, $n \geq n_0$ için $l_n \neq 0$ olur.

Şimdi $p/q$, $2q > r^{-n_0(1-\varepsilon)}$ koşulunu sağlayan bir kesir olsun. $n$, $r^{n(1-\varepsilon)} \leq \frac{1}{2q}$ koşulunu sağlayan en küçük tam sayı olsun. O zaman $n > n_0$ ve $\lvert l_n\rvert \leq \frac{1}{2q}$ olur. $n - 1$ koşulu sağlamadığı için şu elde edilir:
$$ r^{(n-1)(1-\varepsilon)} > \frac{1}{2q} . $$ {#eq:dliu-least-n}

Şunu gösterelim:
$$ \lvert b_n\rvert\Bigl\lvert\xi - \frac pq\Bigr\rvert \geq r^{n(1+\varepsilon)} . $$ {#eq:dliu-both-cases}
*Durum 1:* $a_nq \neq b_np$. O zaman $\bigl\lvert b_n\frac pq - a_n\bigr\rvert \geq \frac1q$ olur ve şu elde edilir:
$$ \lvert b_n\rvert\Bigl\lvert\xi - \frac pq\Bigr\rvert = \Bigl\lvert l_n - \Bigl(b_n\frac pq - a_n\Bigr)\Bigr\rvert \geq \frac1q - \frac{1}{2q} = \frac{1}{2q} \geq r^{n(1-\varepsilon)} \geq r^{n(1+\varepsilon)} . $$
*Durum 2:* $a_nq = b_np$. O zaman $\xi - \frac pq = l_n/b_n$ olur ve @eq:dliu-both-cases eşitsizliği $\lvert l_n\rvert$ için alt sınırdır.

$\kappa = \log R/\log(1/r)$ koyalım, böylece $R = r^{-\kappa}$ olur. @eq:dliu-both-cases ve @eq:dliu-two-sided eşitsizliklerinden şu çıkar:
$$ \Bigl\lvert\xi - \frac pq\Bigr\rvert \geq r^{n(1+\varepsilon)}R^{-n(1+\varepsilon)} = r^{n(1+\kappa)(1+\varepsilon)} . $$
@eq:dliu-least-n eşitsizliğinden $r^n > r\,(2q)^{-1/(1-\varepsilon)}$ olur. Buradan
$$ \Bigl\lvert\xi - \frac pq\Bigr\rvert > \frac{c}{q^{\nu}}, \qquad \nu = (1+\kappa)\frac{1+\varepsilon}{1-\varepsilon} , $$
bütün büyük $q$ için elde edilir; burada $c > 0$ sayısı $r$, $R$ ve $\varepsilon$'a bağlıdır. @prop:dliu-measure-exponent gereğince $\mu(\xi) \leq \nu$ olur. Bu, her $\varepsilon \in (0, \frac12)$ için geçerlidir ve $\varepsilon \to 0$ için $\nu \to 1 + \kappa$ olur.
:::

$\lvert l_n\rvert$ için üst ve alt sınırın tabanı aynı $r$ sayısıdır. Alt sınırın tabanı daha küçükse Durum 2 kötüleşir ve üs büyür (@exr:dliu-two-bases).

::: example ex:dliu-root-two (İkinin karekökü)
$l_n = (\sqrt2 - 1)^n$ olsun. $\sqrt2 - 1$ sayısının kuvvetleri, tam sayılarla $b_n\sqrt2 - a_n$ biçimindedir ve $\lvert b_n\rvert \leq (1+\sqrt2)^n$ olur. Burada $r = \sqrt2 - 1$ ve $R = 1 + \sqrt2 = 1/r$ olur. Lemma $\mu(\sqrt2) \leq 2$ verir, bu yüzden $\mu(\sqrt2) = 2$ olur.
:::

Bu en iyi durumdur: paydalar, formların küçüldüğü hızla büyür. @sec:dliu-zeta-two kısmında kesirler için başta $R = 1/r$ olur, ama payları tam sayı değildir. Ortak paydalar $r$ ve $R$'yi $1$'den büyük aynı çarpanla çarpar ve bu kayıp üssü $2$'den $24.7$'ye taşır.

::: pitfall pit:dliu-form-or-fraction
$r$ tabanı $\lvert b_n\xi - a_n\rvert$ formuna aittir, kesrin $\lvert\xi - a_n/b_n\rvert$ hatasına değil. $\sqrt2$ için kesrin hatası yaklaşık $(3 - 2\sqrt2)^n$ kadardır. $r = 3 - 2\sqrt2$ ile lemma $\frac32$ verirdi, bu ise $2$'den küçüktür ve yanlıştır.
:::

::: check chk:dliu-measure
1. @lem:dliu-sequence ispatı, verilen bir $q$ için hangi $n$'yi alır ve orada neden $l_n \neq 0$ olur?
2. $r = \frac1{10}$ ve $R = 1000$ olsun. $\mu(\xi)$ için hangi sınır çıkar?
3. Bütün $p$ ve $q \geq 1$ için $\lvert\sqrt2 - p/q\rvert > c/q^2$ eşitsizliğinin sağlandığı bir $c$ bulun. ($\lvert\sqrt2 + p/q\rvert$ ile çarpın.)
:::
