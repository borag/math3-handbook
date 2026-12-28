---
title: Entropi oranı
source: content/P5-information-theory/04-equipartition/06-aepr-rate.md
source_hash: "6011e23f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir metnin harfleri bağımsız değildir. İngilizcede “q”dan sonra “u”, bir noktadan sonra boşluk gelir. @ex:entr-switch içindeki lamba aynı özelliği küçük bir biçimde taşır: eşit olasılıkla açık ya da kapalı başlar ve her gün $0.1$ olasılıkla değişir. Her gün hilesiz bir bittir, ama $1000$ günlük kayıtta yalnızca $469.5$ bit vardır, çünkü
$$ H(X^{1000}) = H(X_1) + \sum_{k=2}^{1000} H(X_k \mid X^{k-1}) = 1 + 999 \cdot h(0.1) = 469.5 . $$ {#eq:aepr-lamp}
Demek ki uzun vadede bir gün $0.469$ bit tutar. Belleği olan her kaynak için böyle bir sayı istiyoruz. Bunun için bir koşul gerekir: kaynağın kuralları zamanla değişmemelidir.

::: definition def:aepr-stationary (Durağan kaynak) {lean="none: Mathlib has the condition on the shift as MeasureTheory.MeasurePreserving"}
Sonlu $\mathcal{X}$ alfabeli bir kaynak, $\mathcal{X}$'te değer alan rastgele değişkenlerin bir $X_1, X_2, \ldots$ dizisidir. Her $n \ge 1$ ve her $w \in \mathcal{X}^n$ kelimesi için şu geçerliyse kaynak durağandır:
$$ \mathbb{P}(X_2 X_3 \ldots X_{n+1} = w) = \mathbb{P}(X_1 X_2 \ldots X_n = w) . $$ {#eq:aepr-stationary}
:::

@eq:aepr-stationary eşitliğini tekrar tekrar uygularsak her $X_{m+1} \ldots X_{m+n}$ bloğunun dağılımının $X_1 \ldots X_n$'ninkiyle aynı olduğunu görürüz. Özel olarak bütün harflerin dağılımı $X_1$'inkidir. Aynı dağılımlı bağımsız harfler durağandır. Lamba da öyledir: her $w$ kelimesinin olasılığı $\frac12 \cdot 0.1^j \cdot 0.9^{n - 1 - j}$'dir; burada $j$, $w$'deki değişikliklerin sayısıdır ve bu, kelimenin başladığı güne bağlı değildir. İlk gün kesin olarak açık olan bir lamba durağan değildir.

Durağan bir kaynakta bir harfin maliyetini ölçmenin doğal olan iki yolu, yani iki sayı vardır. Birincisi uzun bir blok üzerinden $\frac1n H(X^n)$ ortalamasıdır. İkincisi $H(X_n \mid X^{n-1})$, yani önceki bütün harfler biliniyorken sonraki harfin belirsizliğidir. Limitleri aynıdır.

::: theorem thm:aepr-rate-exists (Entropi oranı) {lean="none: not in Mathlib"}
$X_1, X_2, \ldots$ sonlu $\mathcal{X}$ alfabeli durağan bir kaynak olsun.

1. $H(X_n \mid X^{n-1})$ sayıları $n$ ile artmaz. Bir $\overline H \ge 0$ limitleri vardır.
2. $\frac1n H(X^n) \to \overline H$. $\overline H$ sayısına kaynağın **entropi oranı** (entropy rate) denir. Bütün $n \ge 1$ için $\frac1n H(X^n) \ge H(X_n \mid X^{n-1}) \ge \overline H$ olur.
3. $\overline H \le H(X_1)$ olur; eşitlik ancak ve ancak $X_1, X_2, \ldots$ harfleri bağımsız ise geçerlidir.

$n = 1$ için $H(X_n \mid X^{n-1})$'i $H(X_1)$ olarak okuruz.
:::

::: proof
*Madde 1.* $h_n = H(X_n \mid X^{n-1})$ yazın. @thm:entr-conditioning gereğince, koşulda $X_1$ olmayınca entropi ancak büyüyebilir. Sonra bir yer kaydırırız:
$$ h_{n+1} = H(X_{n+1} \mid X_1 X_2 \ldots X_n) \le H(X_{n+1} \mid X_2 \ldots X_n) = H(X_n \mid X_1 \ldots X_{n-1}) = h_n . $$ {#eq:aepr-decrease}
Üçüncü adım kaynağın durağan olduğunu kullanır, çünkü bir koşullu entropi yalnızca ortak dağılıma bağlıdır. Artmayan ve $\ge 0$ kalan bir dizinin bir $\overline H \ge 0$ limiti vardır.

*Madde 2.* Zincir kuralı (@thm:entr-chain-rule) gereğince $\frac1n H(X^n)$, $h_1, \ldots, h_n$'nin ortalamasıdır. Bu sayıların her biri en az $h_n$'dir ve $h_n \ge \overline H$'dir. Bu, son iddiadır. Limit için $m \ge 1$ sabit ve $n > m$ olsun. İlk $m$ sayı en çok $h_1$, ötekiler en çok $h_{m+1}$'dir, bu yüzden
$$ \overline H \le \frac1n H(X^n) \le \frac{m h_1 + (n - m) h_{m+1}}n . $$ {#eq:aepr-mean-limit}
$n \to \infty$ iken sağ taraf $h_{m+1}$'e yakınsar. Büyük $m$ için bu, $\overline H$'ye istediğimiz kadar yakındır.

*Madde 3.* Bütün $n$'ler için $\overline H \le h_n \le h_1 = H(X_1)$ olur. Harfler bağımsızsa bütün $n$'ler için $h_n = H(X_n) = H(X_1)$ ve $\overline H = H(X_1)$ olur. Şimdi $\overline H = H(X_1)$ olsun. O zaman bütün $n$'ler için $h_n = H(X_1) = H(X_n)$, yani $H(X_n \mid X^{n-1}) = H(X_n)$ olur. @thm:entr-conditioning gereğince $X_n$ harfi $X^{n-1}$ kelimesinden bağımsızdır. Dolayısıyla $\mathbb{P}(X^n = x^n) = \mathbb{P}(X^{n-1} = x^{n-1}) \, \mathbb{P}(X_n = x_n)$. Tümevarımla her kelimenin olasılığı harfleri üzerinden çarpımdır ve bu, bütün harflerin bağımsız olduğu anlamına gelir.
:::

Ad, “harf başına entropi”nin kısaltılmışıdır. Birim, harf başına bittir ve $\overline H$, $0$ ile $\log \lvert \mathcal{X} \rvert$ arasındadır. Madde 2 gereğince her $n$ için $H(X^n) \ge n \overline H$ olur, bu yüzden sonlu bir bloğun maliyeti hiçbir zaman oranın söylediğinden az değildir.

::: example ex:aepr-two-extremes (Harfleri hilesiz olan iki kaynak)
$X_1, X_2, \ldots$ bağımsız hilesiz bitler olsun. O zaman $\overline H = 1$ olur. Şimdi $B$ bir hilesiz bit ve bütün $i$'ler için $X_i = B$ olsun. Bu kaynak durağandır, çünkü her başlangıç için $00 \ldots 0$ ve $11 \ldots 1$ kelimelerinin her birinin olasılığı $\frac12$'dir. Burada $H(X_1) = 1$ ve $n \ge 2$ için $H(X_n \mid X^{n-1}) = 0$'dır. Dolayısıyla bütün $n$'ler için $H(X^n) = 1$ ve $\overline H = 0$ olur. İkinci kaynağın bir harfi, birincisinin bir harfi kadar belirsizdir. Farkı oran görür.
:::

@fig:aepr-rate, $0$ durumundan $1$'e $0.1$ olasılıkla, $1$'den $0$'a $0.4$ olasılıkla geçen bir makine için @thm:aepr-rate-exists teoreminin iki dizisini de gösteriyor. Koşullu entropi $0.569$ limitine ikinci harfte ulaşır. Ortalama çok daha uzun süre gerektirir: $n = 1$ için $0.722$, $n = 5$ için $0.600$ ve $n = 20$ için $0.577$'dir. Bu sayıları sonraki kısım hesaplar.

::: figure fig:aepr-rate {fig=p5-aepr-rate width=1.0}
İki durumlu durağan bir zincir. Noktalar: $H(X_n \mid X^{n-1})$. Halkalar: $\frac1n H(X^n)$ ortalaması. Kesikli çizgi: $0.569$ entropi oranı. Kaynak bir Markov zinciri olduğundan noktalar limite $n = 2$'de ulaşır. Ortalama hiçbir zaman noktaların altında değildir ve limite yavaş yakınsar. Düşey eksen $0.5$'ten başlar.
:::

$\overline H$'yi verilerden bulmak için uzun bir metinde $n$ uzunluğundaki kelimeler sayılabilir ve $H(X^n) - H(X^{n-1}) = H(X_n \mid X^{n-1})$ hesaplanabilir. Kesin sıklıklarla bu, @eq:aepr-decrease gereğince oranı üstten sınırlar. Kısa bir metinde sayımlar genellikle fazla küçük değerler verir. $27$ işaret için $4$ uzunluğunda daha şimdiden $27^4 = 531\,441$ kelime vardır, bu yüzden metin uzun olmalıdır. @sec:aepr-ergodic, Shannon'ın farklı bir fikirle nasıl daha ileri gittiğini gösterir.

::: check chk:aepr-rate
1. Bir kaynak $011$ bloğunu sonsuza kadar tekrarlar ve blok içindeki başlangıç, üç yerden düzgün dağılımla seçilir. Durağan olduğunu gösterin ve $H(X_1)$, $H(X_2 \mid X_1)$ ve $\overline H$ değerlerini bulun.
2. Durağan bir kaynak için $H(X_1) = 1.5$ ve $H(X_2 \mid X_1) = 1.2$'dir. $\overline H$ ve $H(X^{10})$ hakkında ne biliyorsunuz?
3. $X_1, X_2, \ldots$ durağan olsun. $Y_i = (X_{2i-1}, X_{2i})$ çiftlerinin kaynağının durağan olduğunu ve oranının $2 \overline H$ olduğunu gösterin.
:::
