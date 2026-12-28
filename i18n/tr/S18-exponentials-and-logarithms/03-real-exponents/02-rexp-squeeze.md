---
title: "$2^{\\sqrt{2}}$ sayısını sıkıştırmak"
source: content/S18-exponentials-and-logarithms/03-real-exponents/02-rexp-squeeze.md
source_hash: "11740335"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sqrt{2}$ sayısı rasyonel değildir (S15, @thm:surd-root2). Bu yüzden Bölüm 2, $2^{\sqrt{2}}$ ifadesine bir anlam vermez. Bu kısımda bu sayıyı rasyonel üslü kuvvetlerin arasına sıkıştıracağız ve bu aralıkların tek bir sayıya daraldığını göstereceğiz.

## Üssün ondalık basamakları

$\sqrt{2} = 1.41421356\ldots$ sayısının ondalık basamakları, onun altında ve üstünde rasyonel sayılar verir:
$$1.4 < \sqrt{2} < 1.5, \quad 1.41 < \sqrt{2} < 1.42, \quad 1.414 < \sqrt{2} < 1.415, \quad \ldots$$
Her sınır rasyoneldir, örneğin $1.41 = \frac{141}{100}$. Bu yüzden 2'nin bu kuvvetleri tanımlıdır. $2^{\sqrt{2}}$, @sec:rexp-order kısmındaki sıralama kuralına uyacaksa $2^{1.4}$ ile $2^{1.5}$ arasında, $2^{1.41}$ ile $2^{1.42}$ arasında ve böyle devam ederek hep bu sınırların arasında olmalıdır. Tablo bu sınırları gösterir.

| üsler | küçük üssün kuvveti | büyük üssün kuvveti | genişlik |
|---|---|---|---|
| 1.4 ve 1.5 | 2.639016 | 2.828427 | 0.19 |
| 1.41 ve 1.42 | 2.657372 | 2.675855 | 0.018 |
| 1.414 ve 1.415 | 2.664750 | 2.666597 | 0.0018 |
| 1.4142 ve 1.4143 | 2.665119 | 2.665304 | 0.00018 |
| 1.41421 ve 1.41422 | 2.665138 | 2.665156 | 0.000018 |

Her satır cevabın bir ondalık basamağını daha belirler. Tablo, $2^{\sqrt{2}} = 2.6651\ldots$ olduğunu söyler. @fig:rexp-nested ilk üç satırı aralık olarak, @fig:rexp-zoom ise grafik üzerinde gösterir.

::: figure fig:rexp-nested {fig=s18-rexp-nested width=1}
Sıkıştırma. (a) $\sqrt{2}$ çevresindeki $[1.4, 1.5]$, $[1.41, 1.42]$ ve $[1.414, 1.415]$ üs aralıkları. (b) $\left[2^{1.4}, 2^{1.5}\right]$, $\left[2^{1.41}, 2^{1.42}\right]$ ve $\left[2^{1.414}, 2^{1.415}\right]$ kuvvet aralıkları. Her aralık, üstündeki aralığın içinde kalır.
:::

::: figure fig:rexp-zoom {fig=s18-rexp-zoom width=1}
Grafik üzerinde sıkıştırma. (a) $y = 2^x$ eğrisinin $x = 1.4$ ve $x = 1.5$ noktaları, $\sqrt{2}$ üzerindeki eksik noktanın çevresinde bir kutu oluşturur. (b) Kutuya yakınlaştırma: $1.41$ ve $1.42$ noktaları, onun içinde daha küçük bir kutu oluşturur.
:::

## Sıkıştırma neden tek bir sayı verir?

Sıkıştırma üç özelliğe dayanır. Sıralama kuralına göre alt kuvvetler satırdan satıra büyür, üst kuvvetler küçülür. Aynı kurala göre her alt kuvvet her üst kuvvetin altındadır. Satırların genişliği de 0'a iner. Üçüncü özelliği ispatlamak gerekir ve ispat, kökler için bir eşitsizliğe dayanır.

::: proposition prop:rexp-root-bound (1'den büyük tabanın kökü için bir sınır)
$b > 1$ olsun ve $n \ge 1$ bir doğal sayı olsun. O hâlde $b^{1/n} - 1 \le \frac{b - 1}{n}$ olur.
:::

::: proof
$c = b^{1/n}$ olsun. O zaman @prop:rexp-above-one gereği $c > 1$ ve $c^n = b$ olur. Çarparak açıp şunu kontrol edin:
$$b - 1 = c^n - 1 = (c - 1)\left(c^{n-1} + c^{n-2} + \cdots + c + 1\right).$$
İkinci parantezde $n$ terim vardır ve $c > 1$ olduğu için her terim en az 1'dir. Bu yüzden $b - 1 \ge (c - 1) \cdot n$ olur. $n$'ye bölün.
:::

$b = 2$ için sınır $2^{1/n} - 1 \le \frac{1}{n}$ der. @fig:rexp-root-bound iki tarafı $n = 1$ ile $10$ arasında gösterir.

::: figure fig:rexp-root-bound {fig=s18-rexp-root-bound width=0.75}
$n = 1$ ile $10$ arasında $2^{1/n} - 1$ sayıları (noktalar) ve $\frac{1}{n}$ sınırı (içi boş daireler). Noktalar dairelerin yukarısına hiç çıkmaz, bu yüzden $2^{1/n}$ istediğimiz kadar 1'e yaklaşır.
:::

Şimdi tablonun $k$ ondalık basamaklı bir satırını alın. Üsleri $r$ ve $s = r + \frac{1}{10^k}$ olsun ve $r < 1.5$ olsun. Çarpım kuralına göre satırın genişliği için şu eşitsizlik geçerlidir:
$$2^s - 2^r = 2^r\left(2^{1/10^k} - 1\right) \le 2^{1.5} \cdot \frac{1}{10^k} < \frac{3}{10^k},$$
burada @prop:rexp-root-bound önermesini $n = 10^k$ ile kullandık. Yani $k$ ondalık basamaklı satırın genişliği, $k$. ondalık basamakta $3$ birimden azdır. Yeterince satırdan sonra genişlik, seçeceğiniz her pozitif sayıdan küçük olur.

## Bütün aralıklarda tek bir sayı

Kuvvet aralıkları iç içedir ve genişlikleri 0'a iner. İki farklı sayı hepsinde birden bulunabilir mi? Hayır. $u < v$ olan iki sayı bütün aralıklarda bulunsaydı, her genişlik en az $v - u$ olurdu. Oysa genişlikler $v - u$'dan küçük olur. Bu yüzden bütün aralıklarda en çok bir sayı bulunur.

Bütün aralıklarda en az bir sayının bulunması ise gerçek sayıların bir özelliğidir. Sayı doğrusu üzerinde bu özellik, gerçek sayıların hiç boşluğu olmadığını söyler.

::: remark rem:rexp-complete (Gerçek sayıların tamlığı)
Kapalı aralıklar iç içeyse, yani her aralık bir öncekinin içindeyse ve genişlikleri 0'a iniyorsa, hepsinde birden bulunan tek bir gerçek sayı vardır. Bu kitapta bu özelliği ispatsız kabul ediyoruz. N1 Analiz bu özellikten yola çıkar ve bu bölümün sonuçlarını eksiksiz ispatlar.
:::

$2^{\sqrt{2}}$ ifadesine verdiğimiz anlam şudur: kuvvet aralıklarının hepsinde bulunan tek gerçek sayı. Aynı sıkıştırma, 1'den büyük her taban ve her gerçek üs için çalışır.

::: definition def:rexp-real-power (Gerçek sayı üs)
$b > 1$ olsun ve $x$ bir gerçek sayı olsun. $b^x$ kuvveti, $r \le x \le s$ olan bütün $r$ ve $s$ rasyonel sayıları için $b^r \le c \le b^s$ olan tek $c$ gerçek sayısıdır. Üs yerinde duran $x$ sayısına **gerçek sayı üs** denir.
:::

Böyle tek bir $c$ vardır: sıkıştırmadaki sayıyı alalım. $r \le x$ rasyonel ise $b^r$ hiçbir üst kuvvetten büyük değildir; üst kuvvetler $c$'ye istediğimiz kadar yaklaştığı için $b^r \le c$ olur. Aynı biçimde $c \le b^s$ olur. Rasyonel bir $x$ için tanım eski kuvveti verir: sıralama kuralı gereği eski $b^x$, bütün bu $[b^r, b^s]$ aralıklarındadır ve bu aralıkların hepsinde birden bulunan yalnızca bir sayı vardır. Böylece yeni anlam, Bölüm 2'nin anlam verdiği her yerde Bölüm 2 ile uyumludur.

::: example ex:rexp-three-pi
$\pi$'nin iki ondalık basamağını kullanarak $3^{\pi}$ sayısını sıkıştırın. $3.14 < \pi < 3.15$ olduğundan $3^{3.14} < 3^{\pi} < 3^{3.15}$ elde ederiz, yani $31.489 < 3^{\pi} < 31.837$. Genişlik yaklaşık 0.35'tir. $3.141 < \pi < 3.142$ sınırıyla hesap makinesi $31.52 < 3^{\pi} < 31.56$ verir, bu yüzden $3^{\pi} = 31.5\ldots$ olur.
:::

Her gerçek üse izin verilince $(x, 2^x)$ noktaları boşluksuz bir eğriyi doldurur. @fig:rexp-curve bunu gösterir.

::: figure fig:rexp-curve {fig=s18-rexp-curve width=0.8}
$-3 \le x \le 2$ için $y = 2^x$ grafiği. Grafik, $r$ rasyonel olan her $(r, 2^r)$ noktasından ve $\left(\sqrt{2}, 2^{\sqrt{2}}\right) \approx (1.414, 2.665)$ noktasından geçer.
:::

::: check chk:rexp-squeeze
1. $1.7 < \sqrt{3} < 1.8$ eşitsizliğini kullanarak 2'nin, üsleri rasyonel olan ve $2^{\sqrt{3}}$ sayısını arasına alan iki kuvvetini bulun. Bunları hesap makinesiyle hesaplayın.
2. @prop:rexp-root-bound eşitsizliğini $b = 9$ ve $n = 2$ için kontrol edin.
3. $2^{\sqrt{2}}$ sıkıştırmasının bir satırı 6 ondalık basamak kullanıyor. Genişliği için bir sınır bulun.
4. İki farklı sayı sıkıştırmanın bütün aralıklarında neden bulunamaz?
:::
