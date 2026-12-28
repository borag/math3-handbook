---
title: Limitler ve sıralama
source: content/N1-calculus/02-sequences/05-seq-limits-order.md
source_hash: "10dd2412"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Limitler eşitsizliklerle uyumludur, yalnız bir farkla: terimler arasındaki kesin eşitsizlikler, limitler arasında kesin olmayan eşitsizliklere dönüşür.

::: proposition prop:limit-preserves-le (Limitler kesin olmayan eşitsizlikleri korur)
$a_n \to a$ ve $b_n \to b$ olsun. Ayrıca bir $K$ indisinden itibaren bütün $n$ için $a_n \le b_n$ olsun. O zaman $a \le b$ olur.
:::

::: proof
$a > b$ olduğunu varsayalım ve $\varepsilon = (a - b)/2$ alalım. Yeterince büyük bütün $n$ için hem $\lvert a_n - a \rvert < \varepsilon$ hem de $\lvert b_n - b \rvert < \varepsilon$ olur ve buradan şu çıkar:
$$ a_n > a - \varepsilon = \frac{a + b}{2} = b + \varepsilon > b_n . $$
Böyle bir $n$'yi ayrıca $n \ge K$ olacak biçimde seçelim. O zaman $a_n > b_n$ olur ve bu, varsayımla çelişir. Demek ki $a \le b$.
:::

::: lean prop:limit-preserves-le
:::

Bir tarafta sabit bir dizi olduğunda: yeterince büyük bütün $n$ için $a_n \le c$ ve $a_n \to a$ ise $a \le c$ olur. Aynı biçimde $a_n \ge c$ ise $a \ge c$ olur.

::: pitfall pit:seq-strict-not-preserved
Kesin eşitsizlikler korunmaz. $1/n$ dizisinin her terimi pozitiftir ve limiti 0'dır. $1 - 1/n$ dizisinin her terimi 1'den küçüktür ve limiti 1'dir. Bütün $n$ için $a_n < b_n$ olmasından yalnızca $\lim a_n \le \lim b_n$ sonucunu çıkarabilirsiniz.
:::

## Sıkıştırma teoremi

::: theorem thm:squeeze (Sıkıştırma teoremi)
Bir $K$ indisinden itibaren bütün $n$ için $a_n \le b_n \le c_n$ olsun ve $a_n \to L$, $c_n \to L$ olsun. O zaman $b_n \to L$ olur.
:::

::: proof
$\varepsilon > 0$ olsun. Bütün $n \ge N$ için $L - \varepsilon < a_n$ ve $c_n < L + \varepsilon$ olacak biçimde bir $N \ge K$ seçelim. Bu $n$ değerleri için şu sağlanır:
$$ L - \varepsilon < a_n \le b_n \le c_n < L + \varepsilon , $$
dolayısıyla $\lvert b_n - L \rvert < \varepsilon$ olur.
:::

::: lean thm:squeeze
:::

Teoremin $(b_n)$ dizisinin yakınsadığını da ispatladığına dikkat edin; @prop:limit-preserves-le tek başına bunu bir varsayım olarak isterdi. @fig:seq-squeeze içindeki resim, teoremin $(\sin n)/n$ için nasıl işlediğini gösteriyor.

::: figure fig:seq-squeeze {fig=n1-squeeze width=1}
$b_n = (\sin n)/n$ için sıkıştırma teoremi. $-1 \le \sin n \le 1$ olduğundan her nokta, kesikli eğrilerle çizilen $a_n = -1/n$ ve $c_n = 1/n$ noktaları arasında kalır. Dıştaki iki dizi de 0'a yakınsar ve $b_n$ dizisini kendileriyle birlikte 0'a sıkıştırır.
:::

::: example ex:seq-squeeze-examples (Sıkıştırma)
1. Okuldan bildiğiniz sinüs fonksiyonu için her $x$'te $\lvert \sin x \rvert \le 1$ olduğundan $-1/n \le (\sin n)/n \le 1/n$ olur ve $(\sin n)/n \to 0$ bulunur. @fig:seq-squeeze içindeki resim bunu çiziyor. Bölüm 16 sinüsü tanımlar ve bu sınırı ispatlar.
2. $0 \le n/(n^2 + 1) \le n/n^2 = 1/n$ olduğundan $n/(n^2 + 1) \to 0$ olur.
3. $-\lvert a_n \rvert \le a_n \le \lvert a_n \rvert$ olduğundan $\lvert a_n \rvert \to 0$ ise $a_n \to 0$ olur. Karşıtı da doğrudur, çünkü $\bigl\lvert \lvert a_n \rvert - 0 \bigr\rvert = \lvert a_n - 0 \rvert$.
:::

Üçüncü örnek genelleşir. $a_n \to L$ olduğunu ispatlamak için, yeterince büyük bütün $n$ için $\lvert a_n - L \rvert \le e_n$ olmasını sağlayan ve $e_n \to 0$ olan bir dizi bulmak yeterlidir. $e_n$ dizisi bir hata sınırıdır ve sıkıştırma teoremi bu sınırı limite çevirir. Sonraki kısımdaki ispatların çoğu bu biçimdedir.

::: check chk:seq-limits-order
1. $a_n \to a$ olsun ve her $n$ için $0 \le a_n \le 1/2$ olsun. $a$ hakkında ne söyleyebilirsiniz?
2. Sıkıştırma teoremini kullanarak $\lim (n + (-1)^n)/(n + 1)$ değerini bulun.
3. Her $n$ için $a_n < b_n$ ve $\lim a_n = \lim b_n$ olan diziler bulun.
:::
