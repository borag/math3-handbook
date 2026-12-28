---
title: "Yarılanma ve azalma"
source: content/S18-exponentials-and-logarithms/01-doubling/03-dbl-halving.md
source_hash: "8c022892"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kare kâğıdı ikiye kesin, sonra yarılardan birini yine ikiye kesin ve böyle sürdürün. Parçaların alanları karenin $\frac12, \frac14, \frac18, \dots$ kadarıdır. Her kesim alanı $\frac12$ ile çarpar. 0 ile 1 arasındaki bir çarpan bir niceliği küçültür ve @sec:dbl-growth-factor kısmındaki kural yine işler.

## Azalma çarpanı

::: definition def:dbl-decay (Sabit bir çarpanla azalma)
$Q_0 > 0$ olmak üzere $Q_0, Q_1, Q_2, \dots$ değerlerini alan bir nicelik, $0 < b < 1$ olan bir $b$ sayısı ve her $n$ için $Q_{n+1} = b \cdot Q_n$ ise $b$ sabit çarpanıyla azalır. $b$ sayısına **azalma çarpanı** denir. Değerler $Q_n = a \cdot b^n$ biçimindedir. Burada $a = Q_0$ başlangıç değeridir ve niceliğin **üstel azalma** gösterdiğini söyleriz.
:::

$Q_n = a \cdot b^n$ formülünün ispatı, @prop:dbl-formula ispatının kelimesi kelimesine aynısıdır: $b > 1$ olmasını kullanmaz. Aynı biçimde, $0 < p < 100$ için her adımda $\%p$ azalma, $1 - \frac{p}{100}$ azalma çarpanını verir. Bu, bir [[percent-decrease|yüzde azalışın]] değişim çarpanıdır.

@fig:dbl-halving yarılanan kareyi gösterir. Ayrıca @sec:dbl-chessboard kısmındaki toplamı yeni bir biçimde gösterir: $\frac12 + \frac14 + \dots + \frac{1}{2^n} = 1 - \frac{1}{2^n}$. @exr:dbl-half-sum bunun ispatını ister.

::: figure fig:dbl-halving {fig=s18-dbl-halving width=0.6}
Tekrar tekrar ikiye kesilen bir birim kare. Parçaların alanları $\frac12, \frac14, \frac18, \frac{1}{16}, \frac{1}{32}$ ve $\frac{1}{64}$'tür. Altı kesimden sonra kalan parçanın alanı da $\frac{1}{64}$'tür, bu yüzden altı parça karenin $\frac{1}{64}$ dışındaki tamamını doldurur.
:::

::: example ex:dbl-medicine
Bir hasta 200 mg ilaç alıyor. Vücut her saat, içindeki ilacın $\%30$'unu atıyor. 1, 2 ve 5 saat sonra ne kadar ilaç kalır?

Azalma çarpanı $b = 1 - 0.3 = 0.7$'dir, bu yüzden $n$ saat sonra $200 \cdot 0.7^n$ mg kalır. 1 saat sonra bu 140 mg, 2 saat sonra 98 mg, 5 saat sonra $200 \cdot 0.7^5 = 200 \cdot 0.16807 \approx 33.6$ mg olur. @fig:dbl-medicine miktarları gösterir.
:::

::: figure fig:dbl-medicine {fig=s18-dbl-medicine width=0.8}
@ex:dbl-medicine örneğindeki ilaç: $n = 0, 1, \dots, 8$ için $n$ saat sonra $200 \cdot 0.7^n$ mg. Noktalar zaman eksenine gittikçe yaklaşır ama ona hiç ulaşmaz. Kesikli çizgi 20 mg düzeyidir ve miktar 6. saat ile 7. saat arasında bu düzeyin altına iner.
:::

## Hiç sıfır olmaz ama her pozitif düzeyin altına iner

Sabit bir çarpanla azalan bir nicelik hiçbir zaman 0'a ulaşmaz. $a > 0$ ve $b > 0$ ise $a \cdot b^n$ pozitif sayıların çarpımıdır, bu yüzden pozitiftir. Peki yine de bir düzeyin, örneğin başlangıcın $\%1$'inin üstünde kalabilir mi? Yarılanma için cevap hayırdır.

::: proposition prop:dbl-halving-small (Yarılanan nicelik her pozitif düzeyin altına düşer)
Her $n \ge 0$ doğal sayısı için $2^n \ge n + 1$ olur, dolayısıyla $\left(\frac12\right)^n \le \frac{1}{n + 1}$ olur. Verilen her pozitif $\varepsilon$ sayısı için $\left(\frac12\right)^n < \varepsilon$ olan bir $n$ adımı vardır.
:::

::: proof
@prop:dbl-sum önermesine göre $n \ge 1$ için $2^n = 1 + \left(1 + 2 + \dots + 2^{n-1}\right)$ olur. Parantezdeki $n$ terimin her biri en az 1'dir, bu yüzden $2^n \ge 1 + n$ olur. $n = 0$ için iki taraf da 1'dir. Pozitif sayıların çarpmaya göre tersini almak eşitsizliği çevirir, bu yüzden $\left(\frac12\right)^n = \frac{1}{2^n} \le \frac{1}{n + 1}$ olur.

Şimdi $\varepsilon > 0$ olsun. $n + 1 > \frac{1}{\varepsilon}$ olan bir $n$ doğal sayısı seçin. O zaman $\frac{1}{n + 1} < \varepsilon$ olur, dolayısıyla $\left(\frac12\right)^n < \varepsilon$ olur.
:::

$\frac{1}{n + 1}$ sınırı zayıftır ama ispat için yeterlidir. Gerçek değerler çok daha hızlı düşer: $\left(\frac12\right)^{10} = \frac{1}{1024}$ iken sınır yalnızca $\frac{1}{11}$ verir. @sec:dbl-linear aynı sonucu 0 ile 1 arasındaki her azalma çarpanı için ispatlar.

::: pitfall pit:dbl-down-up (%20 düşüş, sonra %20 artış)
100 olan bir fiyat $\%20$ düşüyor, sonra $\%20$ artıyor. Yine 100 mü olur? Hayır. Çarpanlar $0.8$ ve $1.2$'dir, bu yüzden fiyat $100 \cdot 0.8 \cdot 1.2 = 96$ olur. $\%20$'lik artış, daha düşük olan 80 fiyatının $\%20$'sidir. Azalmadan önceki değere dönmek için, $b$ azalma çarpanıyla çarpılmış değeri $\frac{1}{b}$ ile çarpın: burada $\frac{1}{0.8} = 1.25$, yani $\%25$ artış.
:::

::: check chk:dbl-halving
1. Bir araba her yıl değerinin $\%15$'ini kaybediyor. Şimdiki değeri 1 200 000 liradır. $n$ yıl sonraki değerini yazın.
2. 81, 54, 36, 24 dizisi sabit bir çarpanla azalıyor mu? Kuralı yazın.
3. Bir nicelik kaç yarılanmadan sonra başlangıcının $\frac{1}{1000}$'inden küçük olur?
4. Bir fiyat $\%50$ düşüyor. Başlangıç fiyatına dönmesi için yüzde kaç artmalıdır?
:::
