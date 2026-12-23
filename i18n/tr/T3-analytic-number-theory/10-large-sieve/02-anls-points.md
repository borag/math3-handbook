---
title: "İyi aralıklı noktalar"
source: content/T3-analytic-number-theory/10-large-sieve/02-anls-points.md
source_hash: "a1b842bd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\delta > 0$ olsun. Aşağıdaki koşul sağlanıyorsa $\alpha_1, \dots, \alpha_R$ gerçek sayılarına uzaklığı $\delta$ olan **iyi aralıklı noktalar** (well-spaced points) denir:
$$ \lVert \alpha_r - \alpha_s \rVert \ge \delta \quad\text{şunun için: } r \ne s . $$ {#eq:anls-spaced}
Bu, çember üzerinde bir uzaklıktır. $0.05$ ve $0.95$ noktalarının uzaklığı $0.9$ değil, $0.1$'dir. $R \ge 2$ ise komşular arasındaki $R$ yayın toplam uzunluğu 1'dir, dolayısıyla $R\delta \le 1$ ve $\delta \le \frac12$'dir. $R = 1$ için hiçbir koşul yoktur ve o zaman $0 < \delta \le 1$ olan her $\delta$'ya izin veririz.

Ana örnek, $1 \le a \le q \le Q$ ve $\gcd(a, q) = 1$ olan bütün $\frac aq$ kesirlerinin kümesidir (@fig:anls-farey). 0'ın ve $\frac12$'nin yakınında geniş boşluklar vardır, çünkü paydası küçük bir kesir öbürlerini uzak tutar.

::: figure fig:anls-farey {fig=t3-anls-farey width=0.62}
Uzunluğu 1 olan bir çember üzerinde, paydaları en çok 10 olan 32 kesir. Daha büyük bir noktanın paydası daha küçüktür. En küçük uzaklık $\frac19 - \frac1{10} = \frac1{90}$'dır.
:::

## Bir değer ve bir ortalama

Bir noktadaki bir değer, bir aralık üzerindeki bir ortalamayla nasıl sınırlanabilir? Bunun bedeli, @fig:anls-gallagher içinde görüldüğü gibi, türevin bir ortalamasıdır.

::: lemma lem:anls-gallagher (Gallagher eşitsizliği)
$\delta > 0$ ve $I = [u - \frac\delta2, u + \frac\delta2]$ olsun. $f \colon I \to \mathbb C$'nin sürekli bir türevi varsa
$$ |f(u)| \le \frac1\delta \int_I |f(x)| \, dx + \frac12 \int_I |f'(x)| \, dx . $$ {#eq:anls-gallagher}
:::

::: proof
$x \in I$ için $f(u) = f(x) + \int_x^u f'(t) \, dt$ olur. $x \in I$ üzerinden ortalamayı alın. İlk terim en çok $\frac1\delta \int_I |f|$ verir. İkinci terimde bir $t < u$ noktası yalnız $x \in [u - \frac\delta2, t]$ için, bir $t > u$ noktası ise yalnız $x \in [t, u + \frac\delta2]$ için sayılır. Bu $x$'lerin toplam uzunluğu en çok $\frac\delta2$'dir. $\delta$'ya bölündükten sonra $|f'(t)|$'nin ağırlığı en çok $\frac12$'dir.
:::

::: figure fig:anls-gallagher {fig=t3-anls-gallagher width=0.9}
Bir tepenin yakınında $f(x) = |S(x)|^2$ için Gallagher eşitsizliği. Nokta, $f(u)$ değeridir. Kesikli çizgi, $f$'nin $\delta$ uzunluğundaki $I$ aralığı üzerindeki ortalamasıdır; ok ise türevin ödemesi gereken kısımdır.
:::

Uzun bir aralık ilk terimi küçük, ikincisini büyük yapar. Bu lemmayla büyük elek eşitsizliği birkaç satır tutar [@gallagher1967].

::: proposition prop:anls-weak (İlk bir büyük elek eşitsizliği)
$\alpha_1, \dots, \alpha_R$, uzaklığı $\delta$ olan iyi aralıklı noktalar olsun. O zaman
$$ \sum_{r = 1}^R |S(\alpha_r)|^2 \le \Big(\pi N + \frac1\delta\Big) \sum_{n = M + 1}^{M + N} |a_n|^2 . $$
:::

::: proof
Önce frekansları ortalarız. $k = M + \lceil \frac N2 \rceil$ ve $T(\alpha) = e(-k\alpha) S(\alpha)$ olsun. O zaman $|T(\alpha)| = |S(\alpha)|$'dır ve $T$, $|n - k| \le \frac N2$ olan $a_n e((n - k)\alpha)$ terimlerinin bir toplamıdır.

@lem:anls-gallagher lemmasını, her $\alpha_r$ noktasında, $\alpha_r$ çevresindeki $\delta$ uzunluğundaki $I_r$ aralığıyla $f = T^2$'ye uygulayın:
$$ |S(\alpha_r)|^2 \le \frac1\delta \int_{I_r} |T|^2 \, d\alpha + \int_{I_r} |T \, T'| \, d\alpha . $$
@eq:anls-spaced gereğince bu aralıklardan herhangi ikisinin 1 modülünde ortak noktaları en çok uç noktalardır. $R = 1$ için aralık yalnız bir tanedir ve uzunluğu en çok 1'dir. $T$'nin periyodu 1 olduğundan $r$ üzerinden toplam en çok şudur:
$$ \frac1\delta \int_0^1 |T|^2 \, d\alpha + \int_0^1 |T \, T'| \, d\alpha . $$
@eq:anls-parseval gereğince ilk integral $\sum |a_n|^2$'dir. $T'$ türevinin katsayıları $2\pi i (n - k) a_n$'dir, dolayısıyla $\int_0^1 |T'|^2 \, d\alpha \le (\pi N)^2 \sum |a_n|^2$ olur. Cauchy-Schwarz eşitsizliği, toplamların bir limiti olarak, sürekli fonksiyonların integralleri için de geçerlidir. İkinci integrali $\pi N \sum |a_n|^2$ ile sınırlar.
:::

$k$ kadar kaydırma olmasaydı sınır $M$'ye bağlı olurdu. 32 kesir ve $N = 100$ için, 3200 yerine $100\pi + 90 = 404.2$ elde ederiz. Sonraki kısım $\pi$ çarpanını kaldırır.

## Bir matris ve devriği

$c_{rn} = e(n\alpha_r)$ yazın. @eq:anls-ls eşitsizliğinin sol tarafı, $(c_{rn})$ matrisinin satırları üzerinden bir toplamdır. Satırlarla sütunların yerlerini değiştirebiliriz.

::: lemma lem:anls-duality (Dualite)
$(c_{rn})$, $R$ satırlı ve $N$ sütunlu karmaşık bir matris ve $\Delta \ge 0$ olsun. Aşağıdaki iki ifade denktir.

1. Bütün $a_1, \dots, a_N$ karmaşık sayıları için $\sum_r \big| \sum_n c_{rn} a_n \big|^2 \le \Delta \sum_n |a_n|^2$ olur.
2. Bütün $b_1, \dots, b_R$ karmaşık sayıları için $\sum_n \big| \sum_r c_{rn} b_r \big|^2 \le \Delta \sum_r |b_r|^2$ olur.
:::

::: proof
1\. ifadeyi varsayın ve $b_1, \dots, b_R$ verilmiş olsun. $a_n = \overline{\sum_r c_{rn} b_r}$ koyun ve $E = \sum_n |a_n|^2$, 2. ifadenin sol tarafı olsun. O zaman Cauchy-Schwarz eşitsizliği gereğince şu olur:
$$ E = \sum_n a_n \sum_r c_{rn} b_r = \sum_r b_r \sum_n c_{rn} a_n \le \Big(\sum_r |b_r|^2\Big)^{1/2} \Big(\sum_r \Big|\sum_n c_{rn} a_n\Big|^2\Big)^{1/2} $$
Burada 1. ifadeye göre son çarpan en çok $(\Delta E)^{1/2}$'dir. Demek ki $E^2 \le \Delta E \sum_r |b_r|^2$'dir ve $E > 0$ ise $E$'ye bölünce 2. ifade elde edilir. $E = 0$ için 2. ifade geçerlidir. Öbür yön, devrik matris için aynı ifadedir.
:::

Dual biçimde keyfî sayılar $\alpha_r$ noktalarına aittir ve $n$ üzerinden toplamın katsayıları yoktur. Bu bir geometrik seridir ve onu hesaplayabiliriz.

::: check chk:anls-points
1. $0.1, 0.35, 0.9$ noktaları için en iyi $\delta$ hangisidir?
2. @prop:anls-weak ispatında, $T$'nin periyodunun 1 olmasını nerede kullanırız?
:::
