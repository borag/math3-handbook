---
title: İki doğal sayı arasında
source: content/S12-geometry-and-transformations/07-squares-and-roots/03-sqr-between.md
source_hash: "10f00ca2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çok az sayının karekökü bir doğal sayıdır. Bunlar tam kare sayılardır: $\sqrt{49} = 7$ ama $\sqrt{40}$ ve $\sqrt{50}$ doğal sayı değildir. Böyle bir kök için önce onun arasında bulunduğu iki doğal sayıyı buluruz. Bunun için köklerin sıralanışı hakkında bir kurala ihtiyacımız var.

::: proposition prop:sqr-root-order (Kökler sıralamayı korur)
$0 \le a < b$ olsun. O zaman $\sqrt{a} < \sqrt{b}$ olur.
:::

::: proof
$\sqrt{a}$ ve $\sqrt{b}$ kökleri 0 ya da pozitiftir. $\sqrt{b} \le \sqrt{a}$ olduğunu varsayalım. $\sqrt{b} = \sqrt{a}$ ise kareleri de eşittir, yani $b = a$ olur. $\sqrt{b} < \sqrt{a}$ ise @prop:sqr-order ile $b < a$ olur. İki sonuç da yanlıştır, çünkü $a < b$. O hâlde $\sqrt{a} < \sqrt{b}$ olur.
:::

## 40'ın karekökü

36 ve 49 tam kare sayılardır ve $36 < 40 < 49$ olur. @prop:sqr-root-order ile
$$
\sqrt{36} < \sqrt{40} < \sqrt{49}, \qquad \text{yani} \qquad 6 < \sqrt{40} < 7.
$$
@fig:sqr-between aynı şeyi iki biçimde gösteriyor. (a)'da alanı 40 olan kare, alanı 36 ve 49 olan karelerin arasındadır, bu yüzden kenarı 6 ile 7 arasındadır. (b)'de oklar her alandan onun kenarına gider ve sıralamayı korur.

::: figure fig:sqr-between {fig=s12-sqr-between width=0.85}
(a) Alanı 40 olan kare, alanı 36 olan kareden büyük, alanı 49 olan kareden küçüktür. (b) 36, 40 ve 49 alanları aynı sırayla 6, $\sqrt{40}$ ve 7 kenarlarına gider.
:::

Demek ki bölümün başındaki ikinci bahçenin kenarı 6 m ile 7 m arasındadır. Aynı adımlar her sayı için işe yarar.

::: algorithm alg:sqr-between (Bir kökün iki yanındaki doğal sayıları bulma)
$a \ge 0$ bir sayı olsun.
1. $0, 1, 4, 9, 16$ gibi tam kare sayılar boyunca yukarı çıkın ve $a$'dan büyük olmayan son tam kare sayı $n^2$'de durun.
2. O zaman $n^2 \le a < (n + 1)^2$ olur, yani $n \le \sqrt{a} < n + 1$.
3. $n^2 = a$ ise $\sqrt{a} = n$ bir doğal sayıdır.
:::

::: example ex:sqr-between (Doğal sayılar arasındaki kökler)
$49 < 50 < 64$ olduğu için $\sqrt{50}$ kökü 7 ile 8 arasındadır. $121 < 130 < 144$ olduğu için $11 < \sqrt{130} < 12$ olur. $0 < 0.5 < 1$ olduğu için $\sqrt{0.5}$ kökü 0 ile 1 arasındadır.
:::

Örneğin bir dersi daha var. $0 < a < 1$ için kök $a$'dan büyüktür: $\sqrt{0.5}$ yaklaşık $0.71$'dir. Bu, @sec:sqr-squares içindeki $0 < x < 1$ için $x^2 < x$ bilgisinin tersten okunmasıdır.

## Sıkıştırarak daha çok basamak

$6 < \sqrt{40} < 7$ olduğunu biliyoruz. İlk ondalık basamağı bulmak için $6.1, 6.2, 6.3$ gibi sayıların karesini, kare 40'tan büyük olana kadar alın:
$$
6.3^2 = 39.69 < 40 < 40.96 = 6.4^2, \qquad \text{yani} \qquad 6.3 < \sqrt{40} < 6.4.
$$
Aynı şeyi yüzde birlerle, 6.3 ile 6.4 aralığında yeniden yapın:
$$
6.32^2 = 39.9424 < 40 < 40.0689 = 6.33^2, \qquad \text{yani} \qquad 6.32 < \sqrt{40} < 6.33.
$$
@fig:sqr-squeeze iki adımı gösteriyor. Her adım aralığı 10 eşit parçaya böler ve bir parçayı tutar. $k$ adımdan sonra $\sqrt{40}$ değerini $k$ ondalık basamağa kadar bilirsiniz.

::: figure fig:sqr-squeeze {fig=s12-sqr-squeeze width=0.9}
40'ın karekökü üstteki doğruda 6.3 ile 6.4 arasındadır. Alttaki doğruda bu parçanın uzunluğu on katına çıkar ve kök 6.32 ile 6.33 arasındadır.
:::

$\sqrt{40}$ için sıkıştırma hiç bitmez ve ondalık rakamlar sonsuza kadar sürer. Nedeni, $\sqrt{40}$ sayısının bir kesir olmamasıdır. Böyle bir bilginin nasıl ispatlanacağını Bölüm 8 gösterir. $\sqrt{40} \approx 6.32$ yazarız. Burada $\approx$ işareti “yaklaşık eşittir” anlamına gelir.

## Hesap makinesi

Hesap makinesinde karekök için bir düğme vardır. 40 için $6.32455532$ gösterir. Bu sayı $\sqrt{40}$'ın kendisi değil, 8 ondalık basamağa yuvarlanmış $\sqrt{40}$'tır. Sonucu kontrol edebilirsiniz: $6.32455532^2$, 40'tan biraz azdır, 40'ın kendisi değildir. Hesap makinesini kullanmadan önce kökü doğal sayılarla tahmin edin. O zaman yanlış tuşa bastığınızı hemen görebilirsiniz.

::: example ex:sqr-field (Kare bir tarlanın kenarı)
Kare biçimindeki bir tarlanın alanı $2000\ \text{m}^2$'dir. Bir kenarı kaç metredir? $44^2 = 1936$ ve $45^2 = 2025$ olduğu için kenar 44 m ile 45 m arasındadır. 2000, 2025'e daha yakın olduğu için kenar 45 m'ye daha yakındır. Hesap makinesi $\sqrt{2000} \approx 44.72$ verir, yani kenar yaklaşık $44.7$ m'dir.
:::

::: check chk:sqr-between
1. $\sqrt{90}$ hangi iki doğal sayı arasındadır? $\sqrt{8}$ için de bulun.
2. $\sqrt{196}$ bir doğal sayı mıdır? Kareler tablosunu kullanın.
3. $\sqrt{20}$ kökünü bir ondalık basamaklı iki sayı arasına sıkıştırın.
4. Sıralayın: $\sqrt{30}$, $5.2$, $\sqrt{26}$.
:::
