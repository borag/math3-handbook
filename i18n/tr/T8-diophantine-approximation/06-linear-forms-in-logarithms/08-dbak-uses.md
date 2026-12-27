---
title: Sınırların verdikleri
source: content/T8-diophantine-approximation/06-linear-forms-in-logarithms/08-dbak-uses.md
source_hash: "347fc22b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Başka hangi sorular sonlu hesaplara dönüşür? Bu kısmın her örneğinde bir çözüm, logaritmalarda bir doğrusal formu küçük yapar ve alt sınır çözümün büyüklüğünü sınırlar. Büyük sonuçlar, her birinin kullandığı doğrusal formla birlikte ifade edilmiştir.

## Polinom değerlerinin asal çarpanları

$n = 1, 2, 3, 8$ sayılarının şu özelliği vardır: $n(n + 1)$ sayısının yalnızca $2$ ve $3$ asal çarpanları vardır. Başkaları var mıdır?

::: proposition prop:dbak-smooth (Küçük asal çarpanlı komşular) {lean="none: rests on the stated quantitative theorem"}
@thm:dbak-quantitative teoremini varsayalım. $p_1, \dots, p_s$ asal sayılar olsun. $n(n + 1)$ sayısının bütün asal çarpanları bunların arasında olacak şekilde yalnızca sonlu sayıda $n \geq 1$ vardır ve bunlar hesaplanabilen bir sayıyla sınırlıdır.
:::

::: proof
$n \geq 2$ olsun. $b_i$ tam sayıları ile $\frac{n+1}n = p_1^{b_1}\cdots p_s^{b_s}$ yazılır. $p_i^{\lvert b_i\rvert} \leq n + 1$ olduğundan, $\lvert b_i\rvert \leq B$ elde ederiz; burada $B = 2\log(n + 1)$ ve $B \geq 2$ olur. $\Lambda = b_1\log p_1 + \dots + b_s\log p_s = \log(1 + \frac1n)$ olsun. O zaman $0 < \Lambda < \frac1n$ olur. @eq:dbak-quantitative gereğince $\frac1n > B^{-C}$, dolayısıyla $\log n < C\log(2\log(n + 1))$ olur. Bu, yalnızca $C$'ye bağlı bir sınırın üstündeki bütün $n$ için yanlıştır.
:::

Bu, genel bir olgunun bir durumudur.

::: theorem thm:dbak-largest-prime (Shorey ve Tijdeman, ispatsız) {lean="none: not in the pinned Mathlib"}
$f \in \mathbb{Z}[x]$ polinomunun en az iki farklı karmaşık kökü olsun. Yalnızca $f$'ye bağlı, hesaplanabilir öyle $c > 0$ ve $n_0$ sayıları vardır ki her $n \geq n_0$ tam sayısı için $f(n)$ sayısının en büyük asal çarpanı en az $c\log\log n$ olur.
:::

Bu sonuç [@shoreytijdeman1976] kaynağındandır. $x^2$ gibi bir polinom dışarıda bırakılmalıdır, çünkü $2$'nin bir kuvvetindeki değeri yine $2$'nin bir kuvvetidir.

## Dereceden küçük bir üs

Liouville teoremi (@thm:aclo-liouville), derecesi $d \geq 2$ olan bir $\alpha$ cebirsel sayısı için $\lvert\alpha - \frac pq\rvert > cq^{-d}$ verir ve $c$ hesaplanabilir. Üs, yine hesaplanabilen bir sabitle, daha küçük olabilir mi? Logaritmalarda doğrusal formlar bunu $d \geq 3$ için verir: $\alpha$'ya bağlı, hesaplanabilir öyle $c > 0$ ve $\kappa < d$ sayıları vardır ki bütün kesirler için $\lvert\alpha - \frac pq\rvert > cq^{-\kappa}$ olur. Yol, derecesi $d$ olan bir $F$ formu için $F(x, y) = m$ denkleminden geçer. Formun doğrusal çarpanlarından ikisi karşılaştırılır ve bunların bölümü, sabit bir sayı ile tersinir elemanların kuvvetlerinin bir çarpımının çarpımıdır. Bu çarpımın logaritması doğrusal formdur. Bölüm 10 bunu Kısım 10.2'de yapar. Bölüm 9'un teoremi en iyi üssü verir, ama sabit vermez.

## Sınıf sayısı bir

::: remark rem:dbak-class-number-one (Dokuz cisim)
Sınıf sayısı bir olan tam dokuz sanal kuadratik cisim vardır (@thm:qfld-class-number-one, ispatsız). 1948'de Gelfond ve Linnik, üç logaritmalı bir form için hesaplanabilir bir alt sınırın geriye sonlu sayıda cisim bırakacağını gördü, dolayısıyla Baker'ın 1966 tarihli makalesi bir çözüm verdi. Stark'ın 1967 tarihli ispatı [@stark1967] farklı bir yol kullanır ve ilk ispat Heegner'indir [@heegner1952]. 1971'de Baker yalnızca iki logaritma kullandı [@masser2021]. $\mathbb{Q}(\sqrt{-D})$ cisminin sınıf sayısı bir ise ve $D$ büyükse, analitik bir formül şunu verir:
$$ \Bigl\lvert h_D\log\frac{5 + \sqrt{21}}2 - \frac{32}{21}\pi\sqrt D\Bigr\rvert < e^{-\pi\sqrt D/100} , $$ {#eq:dbak-class-number}
burada $h_D$ tam sayısı $\mathbb{Q}(\sqrt{-21D})$ cisminin sınıf sayısıdır. $\pi = -i\log(-1)$ olduğundan sol taraf, $\frac{5+\sqrt{21}}2$ ve $-1$ sayılarının logaritmalarında cebirsel katsayılı bir doğrusal formdur. Gelfond ve Schneider'in teoremi gereğince $0$ değildir. $D$ büyük olduğunda @eq:dbak-first-bound türünden bir sınır sağ taraftan çok daha büyüktür. Dolayısıyla $D$ sınırlıdır.
:::

## Catalan denklemi

1844'te Catalan, $8$ ve $9$ sayılarının ardışık olan yegâne kuvvetler olduğunu iddia etti [@catalan1844].

::: theorem thm:dbak-tijdeman (Tijdeman, ispatsız) {lean="none: not in the pinned Mathlib"}
Hesaplanabilir öyle bir $C$ sayısı vardır ki $x^p - y^q = 1$ koşulunu sağlayan bütün $x, y, p, q \geq 2$ tam sayıları $C$'den küçüktür.
:::

Bu sonuç [@tijdeman1976] kaynağındandır. Hangi doğrusal form kullanılır? $p \neq q$ asal sayılarını ele almak yeterlidir ve ana durum, her ikisinin de tek sayı olduğu durumdur. Cassels'in bir teoremi gereğince $p$, $y$'yi böler ve $q$, $x$'i böler. $x - 1$ ve $\frac{x^p-1}{x-1}$ sayılarının çarpımı $y^q$, en büyük ortak böleni $p$'dir ve $p^2$ ikincisini bölmez. Dolayısıyla bir $r$ tam sayısı ile $x - 1 = p^{q-1}r^q$ ve aynı şekilde $y + 1 = q^{p-1}s^p$ olur. Şimdi $x^p$ ve $y^q$ neredeyse eşittir, dolayısıyla $(x - 1)^p$ ve $(y + 1)^q$ birbirine yakındır. Buna göre şu form küçüktür:
$$ \Lambda = p(q - 1)\log p - q(p - 1)\log q + pq\log\frac rs $$ {#eq:dbak-catalan}
Bu formda üç logaritma vardır, katsayılar en çok $pq$ olur ve yalnızca son yükseklik küçük değildir. Bu türden formlar için alt sınırlar $p$ ve $q$'yu sınırlar; sabit tutulan $p$ ve $q$ için de Baker'ın başka bir teoremi $x$ ve $y$'yi sınırlar. Mihăilescu, Catalan'ın iddiasını 2004'te siklotomik cisimlerle tam olarak ispatladı [@mihailescu2004]. OpenAI'ın 14 Aralık 2026 tarihli bir ön baskısı, aynı şeyi sıfırdan farklı rasyonel sayılar için de öne sürüyor: artı ya da eksi işaretli, üsleri en az 2 olan ve ikisi birden 2 olmayan tam sayılar olan iki kuvvetin toplamı yalnızca $9 - 8 = 1$ biçiminde 1 olur [@openai2026db]. Bu yazının yazıldığı sırada ön baskı hakem denetiminden geçmemişti ve bu bölüm onu kullanmaz.

::: check chk:dbak-uses
1. $n(n + 1)$ sayısının yalnızca $2$ ve $3$ asal çarpanlarına sahip olduğu bütün $n \leq 100$ sayılarını bulun.
2. @thm:dbak-largest-prime için neden iki farklı kök gerekir?
3. $3^2 - 2^3 = 1$ için asal sayılar $p = 2$ ve $q = 3$'tür. Cassels'in iki bölünebilirliğinden hangileri burada geçerlidir?
:::
