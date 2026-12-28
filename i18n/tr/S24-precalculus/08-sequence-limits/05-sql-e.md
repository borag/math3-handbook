---
title: "e ve pi sayıları birer limit olarak"
source: content/S24-precalculus/08-sequence-limits/05-sql-e.md
source_hash: "2c425758"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S18'de $e$ sayısıyla, $a_n = \left(1 + \frac1n\right)^n$ ile $b_n = \left(1 + \frac1n\right)^{n+1}$ arasındaki bütün aralıkların içinde bulunan tek sayı olarak tanıştık. S19'da $\pi$ ile birim çemberin uzunluğunun yarısı olarak tanıştık. Şimdi bu iki bilgiyi limit diliyle söyleyebiliriz, dizilerin limitlerine ne kadar hızlı yaklaştığını ölçebiliriz ve $e$ sayısının bir kesir olmadığını ispatlayabiliriz.

## e sayısını tanımlayan limit

::: proposition prop:sql-e-limit (Bileşik faiz e'ye yakınsar)
$$ \lim_{n \to \infty} \left(1 + \frac1n\right)^n = e \qquad \text{ve} \qquad \lim_{n \to \infty} \left(1 + \frac1n\right)^{n+1} = e. $$
:::

::: proof
@def:enum-e gereğince her $n$ için $a_n \le e \le b_n$ olur. Ayrıca $b_n - a_n = a_n\left(1 + \frac1n - 1\right) = \frac{a_n}{n}$ ve @prop:enum-between gereğince $a_n < 3$ olur. Böylece şunu buluruz:
$$ 0 \le e - a_n \le b_n - a_n < \frac{3}{n}, \qquad 0 \le b_n - e \le b_n - a_n < \frac3n. $$
İki sınır da 0'a yakınsar ve sıkıştırma teoremi (@thm:sql-squeeze) iki limiti de verir.
:::

Aynı aralıklar, eksi işaretli bir limit de verir. $n \ge 2$ için $m = n - 1$ alın. O zaman şu eşitlik geçerlidir:
$$ \left(1 - \frac1n\right)^n = \left(\frac{n - 1}{n}\right)^n = \frac{1}{\left(\frac{m + 1}{m}\right)^{m+1}} = \frac{1}{b_m}. $$
$n$ büyüdükçe $m$ de büyür ve $b_m \to e$ olur. Bölüm kuralına göre $\left(1 - \frac1n\right)^n \to \frac1e = 0.367\,879\ldots$ olur. Değerinin $\frac1n$ kadarını $n$ kez kaybeden bir borç, $n$ büyükken değerinin yaklaşık $\%37$'sini korur.

::: pitfall pit:sql-one-power (Bir üzeri sonsuz)
“$1 + \frac1n$ tabanı 1'e yakınsar ve 1'in her kuvveti 1'dir, bu yüzden $\left(1 + \frac1n\right)^n \to 1$.” Bu yanlıştır, çünkü taban 1'e doğru küçülürken üs aynı anda büyür. @thm:sql-rules teoremindeki kurallar, çarpan sayısı sabit olan bir çarpımı ele alır. Burada ise çarpan sayısı $n$ ile birlikte büyür. Bir hesap makinesi de aynı hatayı yapabilir. $n = 10^{16}$ için $1 + 10^{-16}$ sayısını 1 olarak saklar ve $\left(1 + \frac1n\right)^n = 1$ gösterir.
:::

## Ne kadar hızlı

$e - a_n < \frac3n$ sınırı hızı doğru gösterir: $a_n$ dizisinin hatası $\frac1n$ gibi küçülür, ondan daha hızlı küçülmez.

| $n$ | 1 | 10 | 100 | 1000 |
|---|---|---|---|---|
| $a_n$ | 2 | 2.593\,742 | 2.704\,814 | 2.716\,924 |
| $e - a_n$ | 0.718 | 0.124\,5 | 0.013\,47 | 0.001\,358 |
| $n(e - a_n)$ | 0.718 | 1.245 | 1.347 | 1.358 |

Son satır $1.359 = \frac{e}{2}$ değerine yaklaşıyor gibi görünür, yani $e - a_n$ yaklaşık $\frac{e}{2n}$'dir. Her yeni doğru basamak, on kat fazla faiz ekleme dönemi ister. S18'deki toplamlar çok daha iyidir. $s_n = 1 + 1 + \frac{1}{2!} + \dots + \frac{1}{n!}$ olsun. @thm:enum-series gereğince şu eşitsizlik geçerlidir:
$$ 0 < e - s_n \le \frac{1}{n! \cdot n}, $$
yani sıkıştırma teoremiyle $s_n \to e$ olur ve @prop:sql-ladder gereğince hata, her $b > 1$ için $b^{-n}$'den daha hızlı küçülür. $s_{10} = 2.718\,281\,801$ değeri şimdiden yedi doğru ondalık basamak içerir. @fig:sql-e-speed iki hatayı karşılaştırıyor.

::: figure fig:sql-e-speed {fig=s24-sql-e-speed width=0.9}
$e - \left(1 + \frac1n\right)^n$ ve $e - s_n$ hataları, logaritmik ölçekte. Birincisi $\frac{e}{2n}$ gibi yavaş azalır. İkincisi her geometrik diziden daha hızlı azalır ve $n = 12$ için $10^{-9}$'un altındadır.
:::

## e sayısı irrasyoneldir

Hızlı seri yalnızca $e$ sayısını hesaplamakla kalmaz. Hatası öyle küçüktür ki $e$ bir kesir olamaz.

::: theorem thm:sql-e-irrational (e irrasyoneldir)
$e$ sayısı, iki doğal sayının $\frac{p}{q}$ bölümü olarak yazılamaz.
:::

::: proof
$e = \frac{p}{q}$ olduğunu varsayalım; burada $p$ ve $q \ge 1$ doğal sayılardır. $2 < e < 3$ olduğu için $e$ bir doğal sayı değildir, dolayısıyla $q \ge 2$ olur. @thm:enum-series teoreminde $j = q$ alınca şu elde edilir:
$$ s_q < e \le s_q + \frac{1}{q! \cdot q}. $$
$q!$ ile çarpın. $M = q!\,s_q = q! + q! + \frac{q!}{2!} + \dots + \frac{q!}{q!}$ sayısı bir doğal sayıdır, çünkü $k \le q$ olmak üzere her $\frac{q!}{k!}$ bir doğal sayıdır. $q!\,e = (q - 1)!\,p$ sayısı da bir doğal sayıdır. Ama şu eşitsizlikler geçerlidir:
$$ M < q!\,e \le M + \frac{1}{q} \le M + \frac12, $$
oysa $M$'den büyük olup $M + \frac12$'yi aşmayan hiçbir doğal sayı yoktur. Demek ki $e$ bir kesir değildir.
:::

İspat, seri hızlı yakınsadığı için işler. Yavaş $a_n$ dizisi için aynı fikir başarısız olur: hatası olan $\frac{e}{2n}$, bir doğal sayıyı kıstırmak için fazla büyüktür.

## Çokgenlerin limiti olarak pi

Arşimet, bir çemberin içine ve dışına çizilen düzgün çokgenlerden $\pi$'yi hesapladı. Birim çemberin içindeki $n$ kenarlı düzgün bir çokgenin $n$ eşit kenarı vardır ve her kenar merkezde $\frac{2\pi}{n}$ açısını görür. Böyle bir kenarın yarısı $\sin\frac{\pi}{n}$ olduğu için çevre uzunluğunun yarısı şudur:
$$ p_n = n\sin\frac{\pi}{n}. $$
Altıgen $p_6 = 6 \cdot \frac12 = 3$ verir, 12 kenarlı çokgen $p_{12} = 3.105\,8\ldots$ verir (@fig:sql-polygon).

::: figure fig:sql-polygon {fig=s24-sql-polygon width=0.8}
Birim çemberin içindeki 6 ve 12 kenarlı düzgün çokgenler. Çevre uzunluğunun yarısı $p_n = n\sin\frac{\pi}{n}$'dir ve çokgenler daireyi gittikçe daha yakından doldurur.
:::

::: proposition prop:sql-pi (Çokgenler çembere yakınsar)
$n \ge 3$ olan her doğal sayı için şunlar doğrudur:
$$ \pi - \frac{\pi^3}{2n^2} \le n\sin\frac{\pi}{n} < \pi, \qquad \text{yani} \qquad \lim_{n \to \infty} n\sin\frac{\pi}{n} = \pi. $$
:::

::: proof
$x = \frac{\pi}{n}$ olsun; böylece $0 < x < \frac{\pi}{2}$ olur. @thm:nfo-sinc gereğince $\cos x < \frac{\sin x}{x} < 1$ olur. $\pi = nx$ ile çarpın: $\pi\cos x < n\sin x < \pi$. İki kat açı formülü ve $|\sin u| \le |u|$ ile şu bulunur:
$$ 1 - \cos x = 2\sin^2\frac{x}{2} \le 2 \cdot \frac{x^2}{4} = \frac{x^2}{2}. $$
Böylece $\pi\cos x \ge \pi - \frac{\pi x^2}{2} = \pi - \frac{\pi^3}{2n^2}$ olur. İki sınır da $\pi$'ye yakınsar ve sıkıştırma teoremi limiti verir.
:::

Arşimet kenar sayısını ikiye katlayarak 6'dan 12'ye, 24'e, 48'e ve 96'ya çıkardı. 96 kenarlı iç çokgen $p_{96} = 3.141\,03\ldots$ verir ve çemberin dışındaki çokgen ona üst sınırı verdi. $\pi$'nin $3\frac{10}{71}$ ile $3\frac17$ arasında olduğunu buldu. Önermedeki sınır, katlamanın neden işe yaradığını gösterir: kenar sayısını her ikiye katlayış hata sınırını 4'e böler.

::: check chk:sql-e
1. $\lim_{n \to \infty} \left(1 + \frac{1}{2n}\right)^{2n}$ ve $\lim_{n \to \infty} \left(1 + \frac1n\right)^{n+5}$ limitlerini bulun.
2. $\left(1 + \frac1n\right)^n$ ifadesinin $e$ sayısını dört ondalık basamağa kadar vermesi için $n$ en az ne kadar büyük olmalıdır? Tabloyu kullanarak tahmin edin.
3. $\frac{1}{n! \cdot n}$ hata sınırının $10^{-6}$'nın altına inmesi için serinin kaç $s_n$ terimi yeter?
4. $p_4 = 4\sin\frac{\pi}{4}$ ve $p_8$ değerlerini hesaplayın ve @prop:sql-pi önermesindeki sınırla kontrol edin.
:::
