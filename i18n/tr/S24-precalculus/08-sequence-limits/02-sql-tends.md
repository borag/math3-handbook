---
title: "Bir sayıya yakınsamak ne demektir"
source: content/S24-precalculus/08-sequence-limits/02-sql-tends.md
source_hash: "66088e51"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

“Terimler 1'e yaklaşıyor” bir anlatımdır, tanım değildir. Bir dizinin geçtiği ya da kaldığı bir teste ihtiyacımız var. Bu test, resme ve tabloya dayanmaz. S20'de @def:inf-sum tanımındaki serinin toplamı için kullanılan testtir. Belli bir yerden sonra her terim, tolerans ne kadar küçük olursa olsun, limitten o toleransın içinde olmalıdır.

## Tanım

::: definition def:sql-limit (Bir dizinin limiti)
Her $\varepsilon > 0$ toleransı için şu koşulu sağlayan bir $N$ doğal sayısı varsa $L$ sayısına $a_1, a_2, a_3, \dots$ dizisinin **limit**i denir:
$$ |a_n - L| < \varepsilon \quad \text{şu değerlerin her biri için: } n \ge N. $$
O zaman dizinin $L$'ye *yaklaştığını* ya da $L$'ye *yakınsadığını* söyler ve şöyle yazarız:
$$ \lim_{n \to \infty} a_n = L \qquad \text{ya da} \qquad a_n \to L. $$
Limiti olan diziye *yakınsak*, limiti olmayan diziye *ıraksak* denir.
:::

$\varepsilon$ sembolü, Yunan alfabesindeki epsilon harfidir. @sec:ieq-absolute uyarınca $|a_n - L| < \varepsilon$ eşitsizliği, $a_n$'nin $L - \varepsilon$ ile $L + \varepsilon$ arasındaki açık aralıkta olduğunu söyler. Noktalardan oluşan bir resimde bu aralık, $L$ yüksekliği çevresinde yatay bir banttır. Tanım şunu söyler: $L$ çevresindeki her bant için, bant ne kadar ince olursa olsun, belli bir indisten sonraki bütün noktalar bandın içinde kalır. $N$ sayısı $\varepsilon$'a bağlı olabilir ve daha ince bir bant çoğunlukla daha büyük bir $N$ ister. $\lim_{n \to \infty}$ içindeki $\infty$ işareti bir sayı değildir. “$n$ sonsuza dek büyürken” ifadesinin bir parçasıdır.

Tanımı iki oyunculu bir oyun olarak düşünmek yardımcı olur. Bir oyuncu istediği kadar küçük bir $\varepsilon$ toleransı seçer. Öteki oyuncu, işe yarayan bir $N$ ile cevap vermelidir. İkinci oyuncu her zaman cevap verebiliyorsa limit $L$'dir.

::: example ex:sql-one-over-n (1/n dizisi)
$\frac{1}{n} \to 0$ olduğunu ispatlayalım. $\varepsilon > 0$ olsun. $N > \frac{1}{\varepsilon}$ olacak biçimde bir doğal sayı seçin. Her $n \ge N$ için
$$ \left|\frac1n - 0\right| = \frac1n \le \frac1N < \varepsilon. $$
$\varepsilon = 0.001$ için $N = 1001$ cevabı işe yarar, $\varepsilon = 10^{-6}$ için de $N = 1\,000\,001$ cevabı işe yarar.
:::

Aynı biçimde $\frac{1}{\sqrt n} \to 0$ olur: $N > \frac{1}{\varepsilon^2}$ seçin, böylece $n \ge N$ için $\sqrt{n} \ge \sqrt N > \frac{1}{\varepsilon}$ olur. $a_n = c$ sabit dizisi de $c$'ye yakınsar, her $\varepsilon$ için $N = 1$ alınır.

::: example ex:sql-rational (2'ye yakınsayan bir bölüm)
$a_n = \frac{2n + 1}{n + 3}$ olsun. İlk terimler $0.75$, $1$, $1.17$, $1.29$'dur ve büyük $n$ için pay, paydanın yaklaşık iki katıdır. $a_n \to 2$ olduğunu ispatlayalım. Önce 2'ye olan uzaklığı hesaplayın:
$$ a_n - 2 = \frac{2n + 1 - 2(n + 3)}{n + 3} = -\frac{5}{n + 3}, \qquad \text{yani} \qquad |a_n - 2| = \frac{5}{n + 3}. $$
$\varepsilon > 0$ olsun. O zaman $\frac{5}{n + 3} < \varepsilon$ eşitsizliği ancak ve ancak $n + 3 > \frac{5}{\varepsilon}$ ise sağlanır. Bu yüzden $N > \frac{5}{\varepsilon} - 3$ olan her doğal sayı işe yarar. $\varepsilon = 0.1$ için $n > 47$ gerekir, yani $N = 48$ olur. @fig:sql-band bunu gösteriyor.
:::

::: figure fig:sql-band {fig=s24-sql-band width=0.9}
$a_n = \frac{2n + 1}{n + 3}$ terimleri ve $1.9$ ile $2.1$ arasındaki bant. $a_{47} = 1.9$ terimi bandın kenarındadır ve $N = 48$'den sonraki her terim bandın içinde kalır.
:::

Örnekteki yöntem birçok dizi için işe yarar. $|a_n - L|$ ifadesini kısa bir biçimde yazın, onu küçültmesi kolay bir ifadeyle üstten sınırlayın ve $n$ için çözün. $N$'nin işe yarayan en küçük sayı olması gerekmez. İşe yarayan her $N$ doğru bir cevaptır ve daha büyük olanı çoğunlukla bulmak daha kolaydır.

::: pitfall pit:sql-closer (Yaklaşmak yetmez)
$\frac1n$ dizisinin terimleri her adımda $-1$'e yaklaşır, çünkü $\frac1n + 1$ azalır. Ama $-1$ limit değildir: $-1$'e olan uzaklık hiçbir zaman 1'in altına düşmez. Tanım, uzaklığın her toleransın altına düşmesini ister, yalnızca küçülmesini değil. Ayrıca limite adım adım yaklaşılması gerekmez. $\frac{1 + (-1)^n}{n}$ dizisi $0, 1, 0, \frac12, 0, \frac13, \dots$ biçimindedir ve her çift adımda 0'dan uzaklaşıp her tek adımda 0'a ulaşmasına rağmen 0'a yakınsar.
:::

## Limit tektir

Bir dizi aynı anda iki sayıya yaklaşabilir mi? Resim hayır diyor: iki farklı yüksekliğin bantları kesişmez ve noktalar ikisinin de içinde olamaz. Üçgen eşitsizliği bunu bir ispata dönüştürür.

::: proposition prop:sql-unique (Bir dizinin en fazla bir limiti vardır)
$a_n \to L$ ve $a_n \to M$ ise $L = M$ olur.
:::

::: proof
$L \ne M$ olduğunu varsayalım ve $\varepsilon = \frac{|L - M|}{2} > 0$ alalım. $n \ge N_1$ için $|a_n - L| < \varepsilon$ olacak biçimde bir $N_1$ vardır ve $n \ge N_2$ için $|a_n - M| < \varepsilon$ olacak biçimde bir $N_2$ vardır. İkisinden de büyük bir $n$ alın. @thm:ieq-triangle uyarınca şunu buluruz:
$$ |L - M| = |(L - a_n) + (a_n - M)| \le |a_n - L| + |a_n - M| < 2\varepsilon = |L - M|, $$
bu imkânsızdır. Demek ki $L = M$.
:::

Bu yüzden *bir* limitten değil, dizinin *tek* limitinden söz edebiliriz. Aynı akıl yürütme, bazı dizilerin hiç limiti olmadığını da gösterir.

::: example ex:sql-alternating ((-1) üssü n dizisinin limiti yoktur)
$(-1)^n \to L$ olduğunu varsayalım. $\varepsilon = 1$ alın. Belli bir $N$'den sonra her terim $L$'ye 1'den daha yakındır. Bu terimlerin arasında 1 ve $-1$ vardır, yani $|1 - L| < 1$ ve $|-1 - L| < 1$ olur. O zaman @thm:ieq-triangle uyarınca şu çıkar:
$$ 2 = |(1 - L) + (L + 1)| \le |1 - L| + |L + 1| < 2, $$
bu imkânsızdır. Demek ki $(-1)^n$ ıraksaktır.
:::

## Yakınsak dizi sınırlıdır

$|a_n| \le B$ eşitsizliğini her $n$ için sağlayan bir $B$ sayısı varsa dizi *sınırlıdır*. Böylece bütün noktaları eksen çevresindeki tek bir bandın içinde kalır.

::: proposition prop:sql-bounded (Yakınsak diziler sınırlıdır)
Her yakınsak dizi sınırlıdır.
:::

::: proof
$a_n \to L$ olsun. $\varepsilon = 1$ alın: $n \ge N$ için $|a_n - L| < 1$ olacak biçimde bir $N$ vardır. Bu $n$ değerleri için @thm:ieq-triangle uyarınca $|a_n| \le |a_n - L| + |L| < 1 + |L|$ olur. Geriye yalnızca sonlu sayıda terim kalır: $a_1, \dots, a_{N-1}$. $B$, $|a_1|, \dots, |a_{N-1}|$ ve $1 + |L|$ sayılarının en büyüğü olsun. O zaman her $n$ için $|a_n| \le B$ olur.
:::

Bunun karşıtı yanlıştır: $(-1)^n$ dizisi 1 ile sınırlıdır ve limiti yoktur. Ama önerme, ıraksaklık için hızlı bir test verir. $\sqrt{n}$ dizisi sınırlı değildir, bu yüzden limiti yoktur.

::: check chk:sql-tends
1. $a_n = \frac{3}{n}$ için, her $n \ge N$ olduğunda $|a_n| < 0.01$ olacak biçimde bir $N$ bulun.
2. $\frac{n}{n + 1} \to 1$ olduğunu ispatlayın. $\varepsilon = 0.05$ için işe yarayan en küçük $N$ kaçtır?
3. $1, 0, 1, 0, \dots$ dizisinin limiti var mıdır? @ex:sql-alternating örneğindeki akıl yürütmeyi kullanın.
4. Limiti olmayan sınırlı bir dizi ve sınırsız bir dizi verin.
:::
