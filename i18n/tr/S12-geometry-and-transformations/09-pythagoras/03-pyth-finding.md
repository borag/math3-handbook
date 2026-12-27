---
title: Bir kenarı bulmak
source: content/S12-geometry-and-transformations/09-pythagoras/03-pyth-finding.md
source_hash: "601fd443"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pisagor bağıntısı üç uzunluğu birbirine bağlar. Bir dik üçgenin iki kenarını biliyorsanız üçüncüyü bulabilirsiniz. Önce hangi kenarın hipotenüs olduğuna karar verin: hipotenüs, dik açının karşısındaki kenardır.

## Dik kenarlardan hipotenüs

Dik kenarlar $a$ ve $b$ ise $c^2 = a^2 + b^2$ olur. $c$ hipotenüsü pozitiftir, bu yüzden @thm:sqr-one-root gereğince
$$
c = \sqrt{a^2 + b^2} .
$$

::: example ex:pyth-hypotenuse (Döndürülmüş bir üçgen)
@fig:pyth-which (a) içindeki üçgenin hipotenüsünü bulun.

Çözüm. Dik açı sağ üst köşededir. Onu oluşturan iki kenar, 15 ve 8, dik kenarlardır. Dik açının karşısındaki kenar $c$ hipotenüsüdür. Böylece $c^2 = 15^2 + 8^2 = 225 + 64 = 289$ ve $c = \sqrt{289} = 17$ olur.
:::

::: figure fig:pyth-which {fig=s12-pyth-which width=0.85}
Döndürülmüş konumlarda iki dik üçgen. (a) Dik kenarlar 15 ve 8, hipotenüs bilinmiyor. (b) Hipotenüs 10, bir dik kenar 6, öbür dik kenar bilinmiyor.
:::

Cevap çoğu zaman bir doğal sayı olmaz. Dik kenarları 2 ve 3 olan bir dik üçgenin hipotenüsü $\sqrt{4 + 9} = \sqrt{13}$ olur. Bölüm 8, $\sqrt{13}$ sayısının bir kesir olmadığını gösterdi (@thm:irr-whole-root). Bu yüzden tam cevap $\sqrt{13}$'tür ve $3.61$ yalnızca ona yakın bir değerdir. Tam cevabı kökle yazın. Soru bir ölçü istiyorsa yanına ondalık bir değer ekleyin.

## Hipotenüsten bir dik kenar

Hipotenüs $c$ ve dik kenar $a$ biliniyorsa $b^2 = c^2 - a^2$ olur ve
$$
b = \sqrt{c^2 - a^2} .
$$
Hipotenüsün karesinden dik kenarın karesini çıkarın, tersini değil.

::: example ex:pyth-leg (Eksik dik kenar)
@fig:pyth-which (b) içindeki bilinmeyen dik kenarı bulun.

Çözüm. Dik açı sağ köşededir ve onun karşısındaki kenar, 10, hipotenüstür. Dik kenarlar 6 ve bilinmeyen $b$'dir. Böylece $6^2 + b^2 = 10^2$ ve $b^2 = 100 - 36 = 64$ olur. O zaman $b = \sqrt{64} = 8$.
:::

::: example ex:pyth-ladder (Duvara dayalı bir merdiven)
@fig:pyth-ladder içindeki gibi 5 m'lik bir merdiven bir duvara dayanıyor ve ayağı duvardan 1.4 m uzakta. Duvar yere diktir. Merdiven duvarda kaç metre yüksekliğe ulaşır?

Çözüm. Merdiven hipotenüstür: 5 m. Dik kenarlar yerdeki 1.4 m'lik uzaklık ve duvardaki $h$ yüksekliğidir. Böylece $1.4^2 + h^2 = 5^2$ olur ve $h^2 = 25 - 1.96 = 23.04$ bulunur. O zaman $h = \sqrt{23.04} = 4.8$, çünkü $4.8^2 = 23.04$. Merdiven duvarda 4.8 m yüksekliğe ulaşır.
:::

::: figure fig:pyth-ladder {fig=s12-pyth-ladder width=0.32}
Ayağı bir duvardan 1.4 m uzakta olan 5 m'lik bir merdiven. Duvarda $h$ yüksekliğine ulaşır.
:::

## Bir dikdörtgenin köşegeni

Bir köşegen dikdörtgeni iki dik üçgene ayırır. Bu yüzden kenarları $a$ ve $b$ olan bir dikdörtgenin köşegeninin uzunluğu $\sqrt{a^2 + b^2}$ olur. Kenarı $s$ olan bir kare için bu, Bölüm 8'deki gibi $\sqrt{s^2 + s^2} = \sqrt{2s^2} = \sqrt{2} \cdot s$ verir.

::: example ex:pyth-screen (Bir ekran)
Bir televizyon ekranının boyutu, köşegeninin uzunluğudur. Bir ekran 89 cm genişliğinde ve 50 cm yüksekliğindedir. Boyutu nedir?

Çözüm. Köşegen $\sqrt{89^2 + 50^2} = \sqrt{7921 + 2500} = \sqrt{10\,421}$ cm'dir. Şimdi $102^2 = 10\,404$ ve $103^2 = 10\,609$ olduğundan köşegen 102 cm'den biraz fazladır. Onda birler basamağına kadar $102.1$ cm'dir.
:::

## İki hata

::: pitfall pit:pyth-sum (Hipotenüs dik kenarların toplamı değildir)
Bir öğrenci $\sqrt{3^2 + 4^2} = 3 + 4 = 7$ yazar. Bu yanlıştır: $\sqrt{9 + 16} = \sqrt{25} = 5$. Bir toplamın karekökü, köklerin toplamı değildir (@pit:sqr-sum). Resim de bunu gösterir: iki dik kenar boyunca giden yol, hipotenüs boyunca giden yoldan daha uzundur.
:::

Son cümle, Bölüm 3'teki üçgen eşitsizliğidir (@thm:ruc-triangle-inequality): $c < a + b$. Bağıntı daha fazlasını verir. $c^2 = a^2 + b^2$ ve $b^2 > 0$ olduğundan $c^2 > a^2$ elde ederiz, böylece @prop:sqr-root-order gereğince $c > a$ olur. Aynı biçimde $c > b$.

::: proposition prop:pyth-longest (Hipotenüs en uzun kenardır)
Bir dik üçgende hipotenüs her dik kenardan daha uzundur ve iki dik kenarın toplamından daha kısadır.
:::

::: pitfall pit:pyth-no-right-angle (Dik açı yoksa bağıntı da yoktur)
$a^2 + b^2 = c^2$ kuralı yalnızca dik üçgen içindir ve $c$ dik açının karşısındaki kenar olmalıdır. @fig:pyth-not-right içindeki üçgenlerin dik açısı yoktur ve kural onlar için yanlıştır. Kuralı kullanmadan önce dik açıyı bulun. Bir üçgenin dik açısı yoksa kural onun üçüncü kenarını vermez.
:::

::: check chk:pyth-finding
1. Dik kenarları 7 ve 24 olan bir dik üçgenin hipotenüsünü bulun.
2. Hipotenüsü 13 ve bir dik kenarı 12 olan bir dik üçgenin öbür dik kenarını bulun.
3. Dik kenarları 1 ve 3 olan bir dik üçgenin hipotenüsünü tam olarak ve yüzde birler basamağına kadar bir değerle yazın.
4. Bir öğrenci şöyle diyor: “Kenarlar 5, 12 ve 13, bu yüzden $5^2 + 13^2 = 12^2$.” Neresi yanlış?
:::
