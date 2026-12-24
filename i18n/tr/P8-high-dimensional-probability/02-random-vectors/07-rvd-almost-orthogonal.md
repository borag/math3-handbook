---
title: Neredeyse ortogonal birçok vektör
source: content/P8-high-dimensional-probability/02-random-vectors/07-rvd-almost-orthogonal.md
source_hash: "804031e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içinde sıfırdan farklı en çok $n$ vektör ikişer ikişer ortogonaldir, çünkü bu vektörler doğrusal bağımsızdır. Mutlak değeri sabit ve küçük bir $\varepsilon$'un altında olan her kosinüsü kabul ettiğimizi varsayalım, örneğin $\varepsilon = 0.1$ için $84.3$ ile $95.7$ derece arasındaki açıları. Kaç vektör sığar? Cevap $n$'ye göre üsteldir.

::: proposition prop:rvd-almost-orthogonal (Üstel sayıda yön) {lean="none: a random construction, and no file is planned"}
$0 < \varepsilon < 1$ olsun ve $N \ge 1$, $N \le e^{n \varepsilon^2 / 4}$ koşulunu sağlayan bir tam sayı olsun. $\mathbb{R}^n$ içinde öyle $x_1, \ldots, x_N$ birim vektörleri vardır ki bütün $i \ne j$ için $\lvert \langle x_i, x_j \rangle \rvert < \varepsilon$ olur.
:::

Küpün rastgele köşelerini seçeriz ve seçimin pozitif bir olasılıkla başarılı olduğunu gösteririz.

::: proof
$x_1, \ldots, x_N$ vektörlerinin koordinatları, $\sqrt n$ ile bölünmüş bağımsız rastgele işaretler olsun. Bunlar birim vektörlerdir. $i \ne j$ için $n \langle x_i, x_j \rangle$, $n$ bağımsız değişkenin toplamıdır: iki bağımsız işaretin çarpımları yine bağımsız işaretlerdir. @thm:hoeffding gereğince, değerler $[-1, 1]$ içinde olduğundan, şu elde edilir:
$$ \mathbb{P}\big( \lvert \langle x_i, x_j \rangle \rvert \ge \varepsilon \big) \le 2 e^{-n \varepsilon^2/2} . $$
$\frac{N(N-1)}{2}$ çift vardır. Birleşim sınırı (@thm:union-bound) gereğince, en az bir çiftin $\lvert \langle x_i, x_j \rangle \rvert \ge \varepsilon$ koşulunu sağlaması olasılığı en çok $N(N-1) \, e^{-n \varepsilon^2/2}$ olur. Bu, $N^2 e^{-n \varepsilon^2/2} \le 1$ değerinden küçüktür. Demek ki pozitif bir olasılıkla hiçbir çift bu koşulu sağlamaz ve böyle vektörler vardır.
:::

$n = 10\,000$ ve $\varepsilon = 0.1$ için sınır $e^{25}$, yani $7 \cdot 10^{10}$ sayısından fazla vektördür.

$n = 50$ ve $\varepsilon = 0.3$ için önerme $N = 3$ verir, ama açgözlü bir arama $200$'den fazla vektör bulur (@exr:rvd-greedy). Büyük $n$ için önemli olan büyüklük mertebesidir: $N$ vektör için $\varepsilon^{-2} \log N$ mertebesinde bir boyut yeterlidir. Bölüm 3, rastgele bir izdüşüm altında $N$ keyfî noktanın uzaklıkları için aynı koşulu bulur.

@fig:rvd-angles içinde, $n$ büyüdükçe rastgele çiftler arasındaki açılar $90$ derecenin çevresinde toplanır.

::: figure fig:rvd-angles {fig=p8-rvd-angles width=0.9}
$n = 3$, $30$ ve $300$ boyutlarında iki bağımsız rastgele yön arasındaki açının yoğunluğu. Bu yoğunluk $\sin^{n-2} \alpha$ ile orantılıdır. Kesikli doğrular $80$ ve $100$ derecededir. Açının bunların arasında olması olasılığı $n = 3$ için $0.17$, $n = 30$ için $0.65$ ve $n = 300$ için $0.997$ olur.
:::

Şekildeki yoğunluk @prop:rvd-coordinates önermesinden çıkar. Dönme altında değişmezlik gereğince yönlerden birini $e_1$ olarak sabitleyebiliriz. Açının kosinüsü $y$'nin yoğunluğu $(1 - y^2)^{(n-3)/2}$ ile orantılıdır ve $y = \cos \alpha$ eşitliği $\lvert dy \rvert = \sin \alpha \, d\alpha$ verir, dolayısıyla açının yoğunluğu $\sin^{n-2} \alpha$ ile orantılıdır.

$1/\sqrt n$'den çok daha küçük kosinüsler, ortonormal bir tabana göre neredeyse hiçbir kazanç sağlamaz.

::: example ex:rvd-rank (Çok küçük kosinüsler işe yaramaz)
$x_1, \ldots, x_N$, $\mathbb{R}^n$ içinde $i \ne j$ için $\lvert \langle x_i, x_j \rangle \rvert \le \varepsilon$ koşulunu sağlayan birim vektörler olsun ve $G$ bunların iç çarpımlarının matrisi olsun. Bu matrisin $0$ olmayan en çok $n$ özdeğeri vardır ve bunların toplamı $\operatorname{tr} G = N$ olur. Cauchy ve Schwarz eşitsizliği gereğince $N^2 \le n \operatorname{tr}(G^2)$ ve ayrıca $\operatorname{tr}(G^2) = \sum \langle x_i, x_j \rangle^2 \le N + N^2 \varepsilon^2$ olur. Buradan şu çıkar:
$$ N \, (1 - n \varepsilon^2) \le n . $$
$\varepsilon = \frac{1}{2 \sqrt n}$ için bu, $N \le \frac43 n$ verir.
:::

::: check chk:rvd-almost-orthogonal
1. Önerme, $\varepsilon = 0.1$ ile bir milyon vektörü hangi boyut için verir?
2. Farklı çiftlerin çarpımları bağımsız olmadığı hâlde ispat neden bütün çiftlerin çarpımlarını kullanır?
3. $\mathbb{R}^n$ içinde, bütün $i \ne j$ için $\langle x_i, x_j \rangle \le 0$ olan $2n$ birim vektör bulun. Bunlar, bu kısımda tam ortogonal vektörler için verilen sınırla neden çelişmez?
:::
