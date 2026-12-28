---
title: "Üstel eşitsizlikler"
source: content/S18-exponentials-and-logarithms/09-exponential-equations/05-xeq-inequalities.md
source_hash: "1f1de98d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pek çok soru “ne zaman eşit” diye değil, “ne zaman daha fazla” ya da “ne zaman daha az” diye sorar. İlacın $\%1$'inden azı kaldığında, ilaç vücuttan neredeyse tamamen atılmış sayılır. Yatırılan para, bir malın fiyatına ulaştığında ya da onu geçtiğinde yeterlidir. Cevaplar eşitsizliklerdir ve bunların çözüm kümeleri çoğu zaman aralıklardır.

## Yön tabana bağlıdır

Tabanı $b > 1$ olan bir üstel fonksiyon artandır, tabanı $0 < b < 1$ olan bir üstel fonksiyon ise azalandır (@thm:expf-shape). Eşitsizliğin yönünü bu belirler.

::: proposition prop:xeq-compare-ineq (Kuvvetleri karşılaştırmak)
$b > 0$ ve $b \ne 1$ olsun, $s$ ve $t$ de gerçek sayılar olsun.

1. $b > 1$ ise $b^s < b^t \iff s < t$.
2. $0 < b < 1$ ise $b^s < b^t \iff s > t$.
:::

::: proof
$b > 1$ için $x \mapsto b^x$ fonksiyonu artandır, bu yüzden $s < t$ ise $b^s < b^t$ olur. Tersine, $s \ge t$ ise $b^s \ge b^t$ olur, bu yüzden $b^s < b^t$ ise $s < t$ olur. $0 < b < 1$ için fonksiyon azalandır ve aynı akıl yürütme ters yönü verir.
:::

Aynısı logaritmalar için de geçerlidir, çünkü [[log-function|logaritma fonksiyonu]] $\log_b$, $b > 1$ için artan, $0 < b < 1$ için azalandır. Bölüm 7'deki grafiği bunu gösterir (@thm:logd-inverse). Tabanı $10 > 1$ olan onluk logaritma ile, pozitif sayılar arasındaki bir eşitsizliğin logaritmasını almak eşitsizliğin yönünü korur.

::: example ex:xeq-ineq-up
$2^{x - 1} > 8$ eşitsizliğini çözün.

$8 = 2^3$ ve taban $2 > 1$ olduğundan eşitsizlik $x - 1 > 3$ eşitsizliğine denktir, yani $x > 4$ olur.
:::

::: example ex:xeq-ineq-down
$\left(\frac{1}{3}\right)^x \ge 9$ eşitsizliğini çözün.

$9 = \left(\frac{1}{3}\right)^{-2}$ ve taban $\frac{1}{3} < 1$ olduğundan eşitsizlik $x \le -2$ eşitsizliğine denktir. Yön döner. @fig:xeq-ineq-bases iki durumu karşılaştırıyor.
:::

::: figure fig:xeq-ineq-bases {fig=s18-xeq-ineq-bases width=0.95}
(a) $y = 2^{x - 1}$ eğrisi, $x > 4$ için $y = 8$ doğrusunun yukarısındadır. (b) $y = \left(\frac{1}{3}\right)^x$ eğrisi, $x \le -2$ için $y = 9$ doğrusunun yukarısındadır ya da onunla kesişir. Çözüm kümeleri $x$ ekseni üzerindedir.
:::

## Eşitsizlikte logaritma almak

Sağ tarafı tabanın bir kuvveti olarak kolayca yazamıyorsak, @sec:xeq-take-logs kısmında yaptığımız gibi logaritma alırız. Onluk logaritma yönü korur. Ama sonra çoğu zaman $\log b$'ye bölmemiz gerekir ve $0 < b < 1$ iken $\log b < 0$ olur. Negatif bir sayıya bölmek, birinci dereceden eşitsizliklerde olduğu gibi yönü çevirir.

::: example ex:xeq-medicine
Her saatin sonunda kandaki ilacın $\%80$'i kalıyor. Kaç tam saat sonra ilacın $\%1$'inden azı kalır?

$n$ saat sonra $0.8^n$ kadarı kalır. $0.8^n < 0.01$ olmalıdır. Onluk logaritma alın; yön kalır:
$$ n \log 0.8 < \log 0.01 = -2. $$
Şimdi $\log 0.8 \approx -0.09691$ negatiftir, bu yüzden bölme yönü çevirir:
$$ n > \frac{-2}{\log 0.8} \approx 20.64. $$
Bunu sağlayan ilk doğal sayı $n = 21$'dir. Kontrol edin: $0.8^{20} \approx 0.0115$ ve $0.8^{21} \approx 0.0092$. @fig:xeq-medicine adımları gösteriyor.
:::

::: figure fig:xeq-medicine {fig=s18-xeq-medicine width=0.85}
$n$ saat sonra kalan $0.8^n$ kadarı, $n = 14$ ile $n = 24$ arasında. Değerler $0.01$ doğrusunun altına ilk kez $n = 21$ iken iner.
:::

::: pitfall pit:xeq-negative-log ($\log 0.8 < 0$ olduğunu unutmak)
Lin, @ex:xeq-medicine için $n < 20.64$ buluyor. Bu, ilacın başlangıçta neredeyse bittiğini söyler ve yanlıştır: $0.8^0 = 1$. Hata, eşitsizliğin yönünü çevirmeden $\log 0.8$'e bölmektir. $n = 0$ gibi tek bir sayıyla yapılan kontrol bu hatayı bulur.
:::

::: example ex:xeq-deposit
Bankaya yatırılan 1000 lira yılda $\%5$ büyüyor. Kaç tam yıl sonra 2000 liradan fazla olur?

$1000 \cdot 1.05^t > 2000$ olmalıdır, yani $1.05^t > 2$. Burada $\log 1.05 > 0$ olduğundan $t > \frac{\log 2}{\log 1.05} \approx 14.21$ olur. 15 yıl sonra para 2000 liradan fazladır.
:::

## Logaritmik ve ikinci dereceden eşitsizlikler

Logaritmik bir eşitsizlikte de ilk adım yine tanım kümesidir.

::: example ex:xeq-log-ineq
$\log_2 (x - 1) < 3$ eşitsizliğini çözün.

Tanım kümesi: $x > 1$. Tanım kümesinde $2 > 1$ tabanı yönü korur: $x - 1 < 2^3 = 8$, yani $x < 9$. Tanım kümesiyle birlikte çözüm kümesi $1 < x < 9$ olur. @fig:xeq-log-line iki koşulu gösteriyor.
:::

::: figure fig:xeq-log-line {fig=s18-xeq-log-line width=0.7}
Tanım kümesi $x > 1$ ve $x < 9$ koşulu aynı sayı doğrusu üzerinde. Çözüm kümesi ikisinin birlikte sağlandığı aralıktır: $1 < x < 9$.
:::

Tanım kümesini unutursak $x < 9$ buluruz. Bu, $\log_2 (-1)$ ifadesinin tanımsız olduğu $x = 0$ değerini de içerir.

::: example ex:xeq-quadratic-ineq
$4^x - 3 \cdot 2^x - 4 < 0$ eşitsizliğini çözün.

$u = 2^x > 0$ alırsak: $u^2 - 3u - 4 = (u - 4)(u + 1) < 0$. $u + 1 > 0$ olduğundan bu, $u - 4 < 0$ ile denktir; yani $2^x < 4$ ve $x < 2$.
:::

## Bir yöntem seçmek

Artık denklemler için dört yöntemimiz var ve her biri eşitsizlikler için de işe yarar. @fig:xeq-methods hangi denklem biçiminin hangi yönteme götürdüğünü gösteriyor. Başlamadan önce yalnızca sayılara değil, biçime de bakın.

::: figure fig:xeq-methods {fig=s18-xeq-methods width=0.85}
Dört denklem biçimi ve her biri için yöntem, yöntemin açıklandığı kısımla birlikte.
:::

::: check chk:xeq-inequalities
1. $3^{2x} \le 27$ eşitsizliğini çözün.
2. $0.5^x > 0.1$ eşitsizliğini çözün. Sınırın tam değerini ve ondalık bir yaklaşımını verin.
3. Her yıl değerinin $\%15$'ini kaybeden bir arabanın değeri, kaç tam yıl sonra ilk değerinin yarısından az olur?
4. $\log_{0.5} x > -2$ eşitsizliğini çözün.
:::
