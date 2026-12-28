---
title: Üstel olarak küçük hatalar
source: content/P5-information-theory/09-channel-coding/05-ccth-exponent.md
source_hash: "85536e58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi bir $R < C$ oranını sabitleyin ve $n$'yi büyütün. Şimdiye kadarki sınırlar hatanın 0'a yakınsadığını söylüyor. Robert Gallager, hatanın 0'a üstel hızla yakınsadığının kısa bir ispatını buldu. İspat, bir birleşimin olasılığını birleşim sınırından daha esnek bir yolla sınırlar.

Olayların olasılıkları $a_1, a_2, \ldots$ ise birleşimlerinin olasılığı en çok $\min(1, \sum_i a_i)$'dir. $0 < \rho \le 1$ için bütün $a \ge 0$ sayılarında $\min(1, a) \le a^\rho$ olur. Demek ki olasılık en çok $(\sum_i a_i)^\rho$'dur. $\rho = 1$ ile bu, birleşim sınırıdır. Toplam 1'den büyükse daha küçük bir $\rho$ daha iyidir.

$\mathcal{X}$ üzerinde bir $p$ dağılımı ve $0 \le \rho \le 1$ için şöyle olsun:
$$ E_0(\rho, p) = - \log \sum_{y \in \mathcal{Y}} \Big( \sum_{x \in \mathcal{X}} p(x) \, W(y \mid x)^{\frac1{1 + \rho}} \Big)^{1 + \rho} . $$ {#eq:ccth-e0}
Burada $u > 0$ için $0^u = 0$'dır. Bir $y$ için iç toplam 0 ise $y$ harfi için $q(y) = 0$'dır ve bu harf 0 katar.

::: theorem thm:ccth-gallager (Gallager sınırı) {lean="none: not in Mathlib"}
$W$ ayrık belleksiz bir kanal, $p$, $\mathcal{X}$ üzerinde bir dağılım ve $n \ge 1$, $M \ge 2$ olsun. $0 \le \rho \le 1$ olan her $\rho$ için, ortalama hatası en çok aşağıdaki sayı olan bir $(n, M)$ kodu vardır:
$$ (M - 1)^\rho \, 2^{-n E_0(\rho, p)} . $$ {#eq:ccth-gallager}
:::

::: proof
$\rho = 0$ için @eq:ccth-e0 içindeki toplam $\sum_y q(y) = 1$'dir. Demek ki sınır 1'dir ve her kod onu sağlar. $0 < \rho \le 1$ ve $s = \frac1{1 + \rho}$ olsun.

*Bir kod.* $x^n(1), \ldots, x^n(M)$ kelimeleri verilmiş olsun. Çözücü, $W^n(y^n \mid x^n(m))$ değeri en büyük olan bir mesajı, birden çok varsa en küçüğünü alır. $m$ mesajı gönderilsin ve $y^n$, $W^n(y^n \mid x^n(m)) > 0$ olan bir çıktı olsun. Çözücü yanılıyorsa bir $m' \ne m$ için $W^n(y^n \mid x^n(m')) \ge W^n(y^n \mid x^n(m))$ olur. O zaman
$$ \sum_{m' \ne m} \Big( \frac{W^n(y^n \mid x^n(m'))}{W^n(y^n \mid x^n(m))} \Big)^s \ge 1 , $$
ve toplamın $\rho$'nuncu kuvveti de en az 1'dir. $W^n(y^n \mid x^n(m))$ ile çarpar ve çıktılar üzerinden toplarız. $1 - s \rho = s$ olduğundan bu şunu verir:
$$ \lambda_m \le \sum_{y^n} W^n(y^n \mid x^n(m))^s \, \Big( \sum_{m' \ne m} W^n(y^n \mid x^n(m'))^s \Big)^\rho . $$ {#eq:ccth-lambda-rho}
$W^n(y^n \mid x^n(m)) = 0$ olan çıktılar sağ tarafa 0 katar.

*Kodlar üzerindeki ortalama.* Bütün kelimelerin bütün harflerini bağımsız olarak $p$ dağılımıyla çekin. $y^n$'yi ve $x^n(m)$ kelimesini sabitleyin. $u \mapsto u^\rho$ fonksiyonu $[0, \infty)$ üzerinde konkavdır, bu yüzden @prop:jensen-finite gereğince $\rho$'nuncu kuvvetin ortalaması en çok ortalamanın $\rho$'nuncu kuvvetidir. $M - 1$ terimin her birinin ortalaması $B(y^n) = \sum_{x^n} p(x^n) W^n(y^n \mid x^n)^s$'dir. Sonra $x^n(m)$ üzerinden ortalama alırız ve bu bir $B(y^n)$ çarpanı daha verir. Demek ki $\lambda_m$'nin ortalaması en çok şudur:
$$ (M - 1)^\rho \sum_{y^n} B(y^n)^{1 + \rho} . $$ {#eq:ccth-gallager-block}
Bir kelimenin her çarpanı bir harfe aittir, bu yüzden $B(y^n) = \prod_i \sum_x p(x) W(y_i \mid x)^s$'dir. Çarpımın $y^n$ üzerinden toplamı, bir harf üzerinden alınan $n$ eşit toplamın çarpımıdır. Bunların her biri $2^{-E_0(\rho, p)}$'dir. Bu, her $m$ için $\lambda_m$'nin ortalamasını sınırlar, dolayısıyla ortalama hatanın ortalamasını da sınırlar. En az bir kod ortalamadan daha kötü değildir.
:::

$M = \lceil 2^{nR} \rceil$ ile $M - 1 \le 2^{nR}$ olur ve sınır $2^{-n (E_0(\rho, p) - \rho R)}$ hâline gelir. $\rho$'yu ve $p$'yi seçebiliriz. Şu
$$ E_r(R) = \max_{0 \le \rho \le 1} \, \max_p \, \big( E_0(\rho, p) - \rho R \big) $$ {#eq:ccth-er}
fonksiyonuna **rastgele kodlama üssü** (random coding exponent) denir. Maksimum vardır, çünkü $E_0$, $(\rho, p)$ çiftlerinin kapalı ve sınırlı bir kümesi üzerinde süreklidir. Demek ki her $R > 0$ oranı ve her $n$ için $\lceil 2^{nR} \rceil$ mesajı olan ve ortalama hatası en çok $2^{-n E_r(R)}$ olan bir kod vardır.

::: proposition prop:ccth-exponent-positive (Kapasitenin altında pozitif) {lean="none: not in Mathlib"}
Her $p$ dağılımı için $E_0(0, p) = 0$'dır ve $\rho \mapsto E_0(\rho, p)$ fonksiyonunun $\rho = 0$'daki sağdan türevi $I(p, W)$'dir. Demek ki her $R < C$ için $E_r(R) > 0$ olur.
:::

::: proof
$A_y(\rho) = \sum_x p(x) W(y \mid x)^{1/(1 + \rho)}$ olsun; burada yalnızca $p(x) W(y \mid x) > 0$ olan terimleri ve yalnızca $q(y) > 0$ olan $y$ harflerini tutarız. O zaman $A_y(0) = q(y)$ ve $A_y'(0) = - \sum_x p(x) W(y \mid x) \ln W(y \mid x)$ olur. $F(\rho) = \sum_y A_y(\rho)^{1 + \rho}$ olsun. Demek ki $F(0) = 1$ ve
$$ F'(0) = \sum_y q(y) \Big( \ln q(y) + \frac{A_y'(0)}{q(y)} \Big) = - \sum_{x, y} p(x) W(y \mid x) \ln \frac{W(y \mid x)}{q(y)} = - I(p, W) \ln 2 . $$
$E_0 = - \log F$ olduğundan 0'daki türevi $- \frac{F'(0)}{F(0) \ln 2} = I(p, W)$'dir. $R < C$ için en iyi bir $p$ dağılımı alın. O zaman $E_0(\rho, p) - \rho R$, $\rho = 0$'da 0'dır ve oradaki türevi $C - R > 0$'dır. Demek ki küçük $\rho > 0$ için pozitiftir.
:::

Bu, kodlama teoreminin üçüncü ispatıdır ve bir yakınsama hızı verir. Uzunluğu iki katı olan bir kodun sınırı, sınırın karesidir.

## Simetrik kanal

$0 < p < \frac12$ olan $p$ gürültüsü ve hilesiz girdi bitleri için @eq:ccth-e0 şu hâle gelir:
$$ E_0(\rho) = \rho - (1 + \rho) \log \big( p^{\frac1{1 + \rho}} + (1 - p)^{\frac1{1 + \rho}} \big) . $$ {#eq:ccth-e0-bsc}
Her $\rho$ için en iyi dağılım hilesiz bittir. $s = \frac1{1 + \rho}$ olsun. Her girdi dağılımı için @eq:ccth-e0 içindeki iki iç toplam $A_0$ ve $A_1$'in toplamı $p^s + (1 - p)^s$'dir. $u \mapsto u^{1 + \rho}$ fonksiyonu konvekstir, bu yüzden $A_0^{1 + \rho} + A_1^{1 + \rho}$, $A_0 = A_1$ için en küçüktür ve hilesiz bit bunu verir. Demek ki sonraki önermedeki $E(R)$, $E_r(R)$'dir.

::: proposition prop:ccth-bsc-exponent (Üssün anlamı) {lean="none: not in Mathlib"}
@eq:ccth-e0-bsc ile $E(R) = \max_{0 \le \rho \le 1} (E_0(\rho) - \rho R)$ olsun ve $\delta_1 = \frac{\sqrt p}{\sqrt p + \sqrt{1 - p}}$ ile $R_1 = 1 - h(\delta_1)$ olsun.

1. $R_1 \le R \le 1 - h(p)$ ise $E(R) = d(\delta \,\Vert\, p)$'dir; burada $p \le \delta \le \delta_1$ ve $h(\delta) = 1 - R$'dir.
2. $0 \le R \le R_1$ ise $E(R) = E_0(1) - R$'dir.
:::

::: proof
$s = \frac1{1 + \rho}$, $a = p^s + (1 - p)^s$ ve $\delta(\rho) = \frac{p^s}a$ olsun. $\rho$, 0'dan 1'e giderken $(\frac{p}{1 - p})^s$ oranı artar, bu yüzden $\delta(\rho)$, $p$'den $\delta_1 < \frac12$'ye artar. @eq:ccth-e0-bsc eşitliğinin türevini alın. $s$'nin türevi $-s^2$'dir, bu yüzden
$$ E_0'(\rho) = 1 - \log a + s \big( \delta \log p + (1 - \delta) \log (1 - p) \big) = 1 - h(\delta) . $$
Son adım $\log \delta = s \log p - \log a$ ve $\log (1 - \delta) = s \log (1 - p) - \log a$ eşitliklerini kullanır. Demek ki $E_0'$, $1 - h(p)$'den $R_1$'e azalır.

$R$ bu değerlerin arasındaysa maksimum $1 - h(\delta) = R$ olan noktadadır. Orada $\log a = h(\delta) + s \, (\delta \log p + (1 - \delta) \log (1 - p))$ olur. $(1 + \rho) s = 1$ ile şunu elde ederiz:
$$ E_0(\rho) - \rho R = \rho \, h(\delta) - (1 + \rho) \log a = - h(\delta) - \delta \log p - (1 - \delta) \log (1 - p) = d(\delta \,\Vert\, p) . $$
$R \le R_1$ ise $E_0(\rho) - \rho R$, $[0, 1]$ üzerinde azalmaz ve maksimum $\rho = 1$'dedir.
:::

Madde 1'in bir resmi vardır. Bir kod kelimesinin çevresindeki $\delta n$ yarıçaplı bir bulutta yaklaşık $2^{n h(\delta)}$ kelime vardır ve $h(\delta) = 1 - R$ olduğunda böyle $2^{nR}$ bulut uzayı doldurur. Bölüm 4'teki tip sayımı gereğince $d(\delta \,\Vert\, p)$, gürültünün $\delta n$ biti ters çevirmesi olasılığının üssüdür. Demek ki bu oranlar için rastgele bir kod yaklaşık olarak gürültünün buluttan çıktığı sıklıkta başarısız olur ve hiçbir kod bundan çok daha fazlasını umamaz.

@eq:ccth-er içindeki maksimumun $\rho = 1$'den ayrılmaya başladığı orana *kritik oran* denir. Burada bu $R_1$'dir. Onun altında üs bir doğrudur. Orada rastgele bir kod, kelimelerinden ikisi kötü şans eseri birbirine çok yakın olduğu için başarısız olur.

::: example ex:ccth-exponent (0.1 gürültüsü)
Burada $C = 0.531$, $\delta_1 = \frac14$ ve $R_1 = 1 - h(\frac14) = 0.189$'dur. 0 oranındaki üs $E_0(1) = 0.322$'dir.

| oran $R$ | 0.1 | 0.25 | 0.4 | 0.5 |
| --- | --- | --- | --- | --- |
| en iyi $\rho$ | 1 | 0.693 | 0.245 | 0.051 |
| $E_r(R)$ | 0.222 | 0.0820 | 0.0151 | 0.00078 |

$R = 0.4$ ve $n = 1000$'de $2^{-n E_r}$ sınırı 0.000028, @eq:ccth-bsc-sum toplamı ise 0.000018'dir. $R = 0.5$'te sınırlar 0.58 ve 0.156'dır. Kapasitenin yakınında üs o kadar küçüktür ki bu sınır az şey söyler ve $\sqrt n$ içeren formül daha iyi bir kılavuzdur.
:::

@fig:ccth-exponent eğriyi gösteriyor.

::: figure fig:ccth-exponent {fig=p5-ccth-exponent width=1.0}
0.1 gürültüsü için rastgele kodlama üssü. Eğimi $-1$ olan doğru, 0.189 kritik oranında biter. Oradan sonra eğri bükülür ve 0.531 kapasitesinde eksene değer.
:::

## En iyi üs bu mudur?

$E(R)$ şimdi olası en iyi üs olsun, yani varsa, bütün $(n, \lceil 2^{nR} \rceil)$ kodlarının en küçük ortalama hatasının $- \frac1n \log$'unun limiti. Bilinenleri ifade ediyoruz.

- *Küre paketleme sınırı*, $E(R)$'nin en çok, $E_0(\rho, p) - \rho R$'nin bütün $\rho \ge 0$ ve bütün $p$ üzerindeki supremumu olduğunu söyler. Kritik oran ile kapasite arasında en iyi $\rho$ en çok 1'dir, bu yüzden orada $E_r$ gerçek üstür [@polyanskiywu2025].
- 0 oranında rastgele bir kod en iyisi değildir. İkili simetrik kanal için $R \to 0$ iken en iyi üs $- \frac14 \log (4 p (1 - p))$'dir; bu, Shannon, Gallager ve Berlekamp'ın bir sonucudur [@shannongallagerberlekamp1967]. $p = 0.1$ için bu 0.368'dir, $E_r(0) = 0.322$ ise daha küçüktür.
- $0.046 \le p < \frac12$ olan ikili simetrik kanal için Alexander Barg ve Andrew McGregor 2005'te, $E_r$'nin kritik oranın hemen altındaki bir aralıkta da gerçek üs olduğunu ispatladı [@bargmcgregor2005].

Bu kanalın 0 ile bu aralık arasındaki oranlar için en iyi üssü 27 Aralık 2026'da bilinmiyordu. Daha küçük bir $p$ için bu, 0 ile kritik oran arasındaki oranlar için geçerlidir. Yury Polyanskiy ve Yihong Wu, her oran için en iyi değeri “belki de bütün kanal kodlamanın en ünlü açık sorusu” olarak adlandırır [@polyanskiywu2025].

::: check chk:ccth-exponent
1. $\alpha = \frac12$ olan silinti kanalı ve hilesiz girdi bitleri için $E_0(1)$'i hesaplayın.
2. @thm:ccth-gallager ispatının hangi adımı $\rho \le 1$ gerektirir?
3. 0.1 gürültüsü ve 0.25 oranı için bir kodun hatası en çok $10^{-6}$ olmalıdır. Gallager sınırına göre hangi $n$ uzunluğu yeterlidir?
4. Sınır, $C = 0$ olan bir kanal için ne söyler?
:::
