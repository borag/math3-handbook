---
title: j bir cebirsel tam sayıdır
source: content/T4-elliptic-curves/10-complex-multiplication/05-cmul-integrality.md
source_hash: "56a62347"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, Kısım 10.4'teki tabloda yer alan 13 değerin neden tam sayı olduğunu ve $h(D) > 1$ olduğunda bunların yerine ne geldiğini açıklar.

::: definition def:cmul-hilbert-polynomial (Hilbert sınıf polinomu)
$D < 0$ ve $D \equiv 0, 1 \pmod 4$ olsun. $D$'nin **Hilbert sınıf polinomu** (Hilbert class polynomial)
$$ H_D(x) = \prod_f \big(x - j(\tau_f)\big) , $$
polinomudur. Çarpım, diskriminantı $D$ olan $h(D)$ tane ilkel indirgenmiş $f$ formu üzerinden alınır.
:::

Yani $H_D$, derecesi $h(D)$ olan monik bir polinomdur ve kökleri $D$ diskriminantlı tekil modüllerdir. Örneğin $H_{-3}(x) = x$, $H_{-4}(x) = x - 1728$ ve $H_{-7}(x) = x + 3375$.

::: theorem thm:cmul-integrality (Tekil modüllerin cebirsel tam sayı olması)
$D \equiv 0, 1 \pmod 4$ olan her $D < 0$ için $H_D(x)$ polinomunun katsayıları tam sayıdır ve polinom $\mathbb{Q}$ üzerinde indirgenemezdir. Dolayısıyla her $j(\tau_f)$ tekil modülü, $h(D)$ dereceden bir cebirsel tam sayıdır.
:::

Teoremi ispatsız veriyoruz. İspat iki adımdan oluşur ve ikisi de [@cox2013, Kısım 11 ve 13] içindedir.

1. Her $m \ge 2$ için *modüler polinom* $\Phi_m(X, Y) \in \mathbb{Z}[X, Y]$, $\Lambda_{\tau'}$ kafesi $\Lambda_\tau$ kafesinin, bölüm grubu devirli olan $m$ indeksli bir alt kafesine homotetik olduğunda her seferinde $(j(\tau'), j(\tau))$ noktasında sıfır olur. $m$ bir kare olmamak üzere, normu $m$ olan uygun bir $\alpha \in \mathcal{O}_D$, böyle bir $\alpha\Lambda_{\tau_f}$ alt kafesini verir. Böylece $j(\tau_f)$, baş katsayısı $\pm1$ olan $\Phi_m(X, X)$ polinomunun bir köküdür ve bir cebirsel tam sayıdır.
2. İkinci adım sınıf cismi teorisidir. $h(D)$ tane indirgenmiş $f$ formuna karşılık gelen $j(\tau_f)$ sayıları, bunlardan birinin $\mathbb{Q}$ üzerindeki eşlenikleridir. Dolayısıyla $H_D$, $j(\tau_f)$'nin $\mathbb{Q}$ üzerindeki minimal polinomudur. Katsayıları hem rasyoneldir hem cebirsel tam sayıdır, yani tam sayıdır.

@prop:cmul-forms-curves ile birlikte teorem, Kısım 10.1'in açılış sorusunu cevaplar. $E$, $\mathbb{Q}$ üzerinde denklemi olan bir CM eğrisi olsun ve $\operatorname{End}(E) \cong \mathcal{O}_D$ olsun. O zaman $j(E)$ rasyoneldir ve indirgenemez $H_D$ polinomunun köküdür, dolayısıyla $h(D) = 1$ olur. Tersine, $h(D) = 1$ ise $j$ rasyoneldir. @thm:cmul-class-one ile birlikte, rasyonel tekil modüller tam da Kısım 10.4'teki tablonun 13 tam sayısıdır.

## Derecesi 2 olan iki sınıf polinomu

$D = -15$ için $3a^2 \le 15$ sınırı $a \le 2$ verir ve $b$ tek sayıdır. İndirgenmiş formlar $[1, 1, 4]$ ve $[2, 1, 2]$'dir, yani $h(-15) = 2$ olur. $[2, -1, 2]$ formu, $a = c$ için işaret koşulunu sağlamaz. Bunların kökleri $(-1 + \sqrt{-15})/2$ ve $(-1 + \sqrt{-15})/4$'tür ve @alg:cmul-j şunu verir:
$$ j\Big(\frac{-1 + \sqrt{-15}}{2}\Big) \approx -191657.8328 , \qquad j\Big(\frac{-1 + \sqrt{-15}}{4}\Big) \approx 632.8328 . $$
Toplamları $-191\,025.0000$, çarpımları $-121\,287\,375.0000$'dır (gösterilen basamaklara kadar). Dolayısıyla
$$ H_{-15}(x) = x^2 + 191025x - 121287375 , $$ {#eq:cmul-h-15}
olur ve $191\,025^2 + 4 \cdot 121\,287\,375 = 5 \cdot 85\,995^2$ olduğundan kökleri $(-191\,025 \pm 85\,995\sqrt5)/2$'dir. Aynı yolla, Kısım 10.3'teki $[1, 0, 5]$ ve $[2, 2, 3]$ formları $j(\sqrt{-5}) \approx 1\,264\,538.9095$ ve $j((-1 + \sqrt{-5})/2) \approx -538.9095$ değerlerini verir ve
$$ H_{-20}(x) = x^2 - 1264000x - 681472000 , $$ {#eq:cmul-h-20}
olur; kökleri $632\,000 \pm 282\,880\sqrt5$'tir. Kökleri irrasyonel olduğu için her iki polinom da indirgenemezdir.

Bu köklerin hepsi gerçektir; bunu @exr:cmul-real-boundary açıklar.

## H_D'nin hesaplanması

::: algorithm alg:cmul-hilbert (Hilbert sınıf polinomu)
Girdi: $D < 0$ ve $D \equiv 0, 1 \pmod 4$ olan bir diskriminant $D$; bit cinsinden bir duyarlık.
1. $P \gets 1$, karmaşık katsayılı bir polinom
2. diskriminantı $D$ olan her ilkel indirgenmiş $f$ formu için:
3. | $P \gets P \cdot (x - j(\tau_f))$, burada $j(\tau_f)$ değeri @alg:cmul-j ile hesaplanır
4. $P$'nin her katsayısını en yakın tam sayıya yuvarlayın
5. bir katsayı bu tam sayıdan $1/4$'ten fazla uzaktaysa: hata döndürün
6. $P$'yi döndürün
:::

@eq:cmul-q-tau gereğince $|j(\tau_f)|$ yaklaşık $e^{\pi\sqrt{|D|}/a}$ kadardır, dolayısıyla $H_D$'nin en büyük katsayısı yaklaşık $(\pi\sqrt{|D|}/\ln 2)\sum_f 1/a$ bit uzunluğundadır. Duyarlık bunu aşmalıdır. $D = -23$ için toplam $1 + 1/2 + 1/2 = 2$'dir ve bu yaklaşık 44 bit verir. `examples/T4/cm` içindeki `Hilbert` fonksiyonu algoritmayı uygular ve yuvarlama başarısız olduğunda bir hata döndürür. Formları, @prop:cmul-h-small içindeki gibi $3a^2 \le |D|$ üzerinde çalışan ve ilkel indirgenmiş olanları tutan `ReducedForms` fonksiyonundan alır. Fonksiyon şunu bulur:
$$ H_{-23}(x) = x^3 + 3491750x^2 - 5151296875x + 12771880859375 . $$

## e^(pi sqrt 163) sayısı

::: proposition prop:cmul-163 (Tam sayıya yakın bir sayı)
@thm:cmul-integrality doğru kabul edilsin ve $\tau = (-1 + \sqrt{-163})/2$ olsun. O zaman $j(\tau)$ bir tam sayıdır ve
$$ e^{\pi\sqrt{163}} = 744 - j(\tau) - \varepsilon , \qquad 0 < \varepsilon < 10^{-12} . $$
:::

::: proof
$h(-163) = 1$ olduğundan $H_{-163}(x) = x - j(\tau)$ polinomunun katsayıları tam sayıdır, dolayısıyla $j(\tau) \in \mathbb{Z}$ olur. $x = e^{-\pi\sqrt{163}}$ alın. O zaman $q = e^{-\pi i}x = -x$ olur ve @eq:cmul-q-expansion şunu verir:
$$ e^{\pi\sqrt{163}} = \frac{1}{x} = 744 - j(\tau) - 196884x + R , \qquad R = \sum_{n \ge 2} c_n(-x)^n . $$
Burada $\pi\sqrt{163} > 40.1$ olduğundan $x < 3.9 \cdot 10^{-18}$ ve $196\,884x < 7.7 \cdot 10^{-13}$ olur. $R$'yi sınırlamak için $q = e^{-2\pi}$ iken $j(i) = 1728$ eşitliğini kullanın. Bu, $\sum_{n \ge 1} c_ne^{-2\pi n} = 1728 - e^{2\pi} - 744 < 449$ sonucunu verir. $x < e^{-2\pi}$ olduğundan $n \ge 2$ için $x^n \le x^2e^{-2\pi(n - 2)}$ olur ve dolayısıyla
$$ |R| \le x^2e^{4\pi}\sum_{n \ge 2} c_ne^{-2\pi n} < 449 \cdot e^{4\pi} \cdot x^2 < 2 \cdot 10^{-27} . $$
Böylece $\varepsilon = 196\,884x - R$ değeri 0 ile $10^{-12}$ arasındadır ve ikisine de eşit değildir.
:::

Önerme tam sayının ne olduğunu söylemez. 35 basamaklı bir hesap ve `J` fonksiyonu (@fig:cmul-q-series) bunu söyler:
$$ e^{\pi\sqrt{163}} = 262537412640768743.99999999999925\ldots , \qquad j(\tau) = -640320^3 . $$

::: figure fig:cmul-q-series {fig=t4-cmul-q-series width=0.85}
@eq:cmul-q-expansion açılımının $\tau = (1 + \sqrt{-163})/2$ noktasındaki $S_n = 1/q + 744 + c_1q + \cdots + c_nq^n$ kısmi toplamları, $S_{-1} = 1/q$ ile. Grafik, $n = -1, 0, 1, \dots, 5$ için $|S_n - j(\tau)|$ hatasını logaritmik ölçekte gösterir. Hata $S_{-1}$ için yaklaşık 744'ten $S_0$ için $7.5 \cdot 10^{-13}$'e düşer, sonra her terimle 15 ya da daha fazla büyüklük mertebesi azalır.
:::

## Kriptografiye dönüş

Bölüm 7, Atkin ve Morain'in eğrilerinin sınıf polinomlarından geldiğini vadetmişti [@atkin1993]. Bir $p$ asalı verildiğinde, $h(D)$ değeri küçük olan bir $D < -4$ diskriminantı için $4p = t^2 + |D|s^2$ yazarlar ($t$ ve $s$ tam sayı). O zaman $H_D$ polinomunun mod $p$ bir $j_0$ kökü vardır ve $\mathbb{F}_p$ üzerinde j-değişmezi $j_0$ olan bir eğrinin $p + 1 - t$ ya da $p + 1 + t$ noktası vardır. Bu, Kısım 10.6'nın iki durumda ispatladığı Deuring teorisine dayanır [@deuring1941].

$p = 11$ ve $D = -7$ için $44 = 4^2 + 7 \cdot 2^2$ olduğundan $t = 4$'tür. $H_{-7}(x) = x + 3375$ sınıf polinomunun $j_0 = -3375 \equiv 2 \pmod{11}$ kökü vardır. $\mathbb{F}_{11}$ üzerindeki $y^2 = x^3 + 9x + 1$ eğrisi için $j = 6912 \cdot 9^3/(4 \cdot 9^3 + 27) \equiv 2$ olur. Eğrinin $8 = 11 + 1 - 4$ noktası vardır; kuadratik burgusunun ise $16 = 11 + 1 + 4$ noktası vardır.

::: check chk:cmul-integrality
1. $H_{-16}(x)$ polinomunu bulun.
2. $H_{-20}$ polinomunun kökleri neden rasyonel değildir?
3. $\mathbb{Q}$ üzerindeki bir eğrinin $\mathcal{O}_D$ ile karmaşık çarpımı var. $h(D)$ kaçtır?
:::
