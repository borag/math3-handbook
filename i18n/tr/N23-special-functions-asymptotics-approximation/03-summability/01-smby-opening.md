---
title: "1 - 1 + 1 - 1 + ... nedir?"
source: content/N23-special-functions-asymptotics-approximation/03-summability/01-smby-opening.md
source_hash: "103a4386"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yarıma giden üç yol

$n \ge 0$ için $a_n = (-1)^n$ ve $s_n = a_0 + a_1 + \dots + a_n$ yazın. Bütün bölümde bir seri $a_0$ terimiyle başlar ve $s_n$, serinin ilk $n + 1$ teriminin toplamıdır. Bir seri $n = 1$'de başlıyorsa $a_0 = 0$ alırız.

Bir kuralın $1 - 1 + 1 - 1 + \cdots$ serisine $S$ toplamını verdiğini varsayın. İlk terimi ayırabiliyor ve $-1$ çarpanını dışarı alabiliyorsak şu elde edilir:
$$ S = 1 - (1 - 1 + 1 - \cdots) = 1 - S , \qquad \text{yani } S = \frac12 . $$
Bu hesap bir toplamın var olduğunu ispatlamaz. Bu iki özelliği olan bir kuralın başka seçeneği olmadığını söyler.

[[cesaro-mean|Cesàro ortalamaları]] $\sigma_n = \frac{s_0 + \dots + s_n}{n + 1}$ gerçekten bu sayıyı verir. $s_0, \dots, s_n$ arasında $\lfloor \frac n2 \rfloor + 1$ tane bir vardır, dolayısıyla
$$ \sigma_n = \frac{n + 2}{2(n + 1)} \text{ şunlar için: çift sayı } n , \qquad \sigma_n = \frac12 \text{ şunlar için: tek sayı } n . $$
[[abel-mean|Abel ortalamaları]] da bu sayıyı verir, çünkü $x \to 1-$ iken $\sum_{n \ge 0} (-1)^n x^n = \frac{1}{1 + x} \to \frac12$ olur. @fig:smby-grandi ikisini de gösterir.

::: example ex:smby-alternating (1 - 2 + 3 - 4 + ... serisi)
Burada $a_n = (-1)^n (n + 1)$'dir ve kısmi toplamlar $1, -1, 2, -2, 3, -3, \dots$'tür. Bunlardan komşu olan ikisinin toplamı, birincinin indisi çift sayıysa 0'dır. Dolayısıyla
$$ \sigma_n = \frac{n/2 + 1}{n + 1} \text{ şunlar için: çift sayı } n , \qquad \sigma_n = 0 \text{ şunlar için: tek sayı } n . $$
Ortalamaların $\frac12$ ve $0$ olmak üzere iki yığılma noktası vardır, yani yakınsamazlar. Geometrik serinin türevini alınca Abel ortalamaları $\sum_{n \ge 0} (-1)^n (n + 1) x^n = \frac{1}{(1 + x)^2}$ olarak bulunur ve limitleri $\frac14$'tür.

Kurallarla yapılan bir hesap da $\frac14$ verir. Toplam $S$ olsun. İlk terimi atılınca seri $-2 + 3 - 4 + \cdots$ olur ve toplamı $S - 1$'dir. İki seriyi terim terim toplarız:
$$ (1 - 2) + (-2 + 3) + (3 - 4) + \cdots = -1 + 1 - 1 + \cdots . $$
Demek ki $S + (S - 1) = -\frac12$ ve $S = \frac14$'tür.
:::

## Bir kural neleri sağlamalıdır

İki hesap, bir kuraldan üç şey istedi.

- *Düzenlilik.* Yakınsak bir seri toplamını korur.
- *Doğrusallık.* $\sum a_n$'nin toplamı $s$, $\sum b_n$'nin toplamı $t$ ise bütün $\alpha, \beta \in \mathbb{C}$ için $\sum (\alpha a_n + \beta b_n)$'nin toplamı $\alpha s + \beta t$'dir.
- *Kararlılık.* $a_0 + a_1 + a_2 + \cdots$ serisinin toplamı ancak ve ancak $a_1 + a_2 + \cdots$ serisinin toplamı $s - a_0$ ise $s$'dir.

Bu istekler birçok serinin toplamını belirler. Ama zararsız görünen her değişikliğe izin vermezler.

::: pitfall pit:smby-zeros (Iraksak bir serideki sıfırlar önemlidir)
$1 - 1 + 1 - 1 + \cdots$ serisinin içine sıfırlar koyun ve şunu yazın:
$$ 1 + 0 - 1 + 1 + 0 - 1 + 1 + 0 - 1 + \cdots . $$
Yakınsak bir seride bu hiçbir şeyi değiştirmez. Burada toplamı değiştirir. Kısmi toplamlar şimdi $1, 1, 0, 1, 1, 0, \dots$'dır ve ortalamaları $\frac23$'e yakınsar. Yukarıdaki istekler de aynı sayıyı verir. Toplam $S$ olsun. İlk terimi atılmış serinin toplamı $S - 1$'dir, ilk iki terimi atılmış serinin toplamı da $S - 1$'dir. Üç seri terim terim toplanınca $0 + 0 + 0 + \cdots$ eder, dolayısıyla $S + (S - 1) + (S - 1) = 0$'dır.

Demek ki “$1 - 1 + 1 - 1 + \cdots$ serisinin toplamı”, yalnızca 0 olmayan terimlere değil, terimlerin yerlerine de bağlıdır. Hangi yerleri kastettiğimizi bir kuvvet serisi söyler ve $1 - x^2 + x^3 - x^5 + \cdots$, $1 - x + x^2 - \cdots$ değildir.
:::

Bölüm boyunca bize üç soru yol gösterir. Hangi kurallar düzenlidir? @sec:smby-matrix bunu, matris kullanan bütün kurallar için cevaplar. Hangi kural bir başkasından daha çok seriyi toplar? @sec:smby-cesaro-order ile @sec:smby-kernel arasındaki kısımlar klasik kuralları karşılaştırır. İki düzenli kural bir seriye iki farklı toplam verebilir mi? Bunu @sec:smby-norlund kısmında cevaplarız ve cevabın iki parçası vardır.

Böyle toplamlar bizi neden ilgilendirsin? Yakınsak bir yöntem ara adımda ıraksak bir seri üretebilir; örneğin bir kuvvet serisinde $x = 1$ koyduğumuzda ya da iki limitin sırasını değiştirdiğimizde böyle olur. Sürekli fonksiyonların Fourier serileri yakınsamayabilir, ama ortalamaları yakınsar (@thm:fejr-fejer). Bu gibi durumlarda düzenli bir yöntemin verdiği toplam, hesabın gerektirdiği sayıdır. Karşıt soru, yani toplanabilir bir serinin ne zaman yakınsadığı, Bölüm 4'ün konusudur.

::: check chk:smby-opening
1. $1 - 2 + 4 - 8 + \cdots$ serisinin toplamını “doğrusallık” ve “kararlılık” isteklerinden bulun.
2. Doğrusal ve kararlı hiçbir kuralın $1 + 1 + 1 + \cdots$ serisine bir toplam vermediğini gösterin.
3. $1 - 1 + 0 + 1 - 1 + 0 + \cdots$ serisinin Cesàro ortalamalarının limitini hesaplayın ve $\frac12$ ile, $\frac23$ ile karşılaştırın.
:::
