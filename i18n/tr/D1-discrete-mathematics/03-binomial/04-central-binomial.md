---
title: Merkezî binom katsayısı
source: content/D1-discrete-mathematics/03-binomial/04-central-binomial.md
source_hash: "ce5a3c6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Pascal üçgeninin $2n$. satırında tek sayıda, yani $2n + 1$ tane eleman vardır, bu yüzden ortada bir eleman bulunur. Bu eleman satırın en büyük elemanıdır ve birçok sayımda karşımıza çıkar. $(0,0)$ noktasından $(n,n)$ noktasına giden kafes yollarının sayısını verir, bir paranın $2n$ kez atılışında tam $n$ tura gelmesinin yollarını sayar ve $n$. satırın elemanlarının karelerinin toplamıdır. Bu kısım onun ne kadar büyük olduğunu gösterir.

::: definition def:central-binomial (Merkezî binom katsayısı)
$n \ge 0$ için **merkezî binom katsayısı** (central binomial coefficient) $\binom{2n}{n}$ sayısıdır.
:::

::: lean def:central-binomial
:::

$n = 0, 1, \dots, 8$ için ilk değerler şunlardır:
$$ 1, \ 2, \ 6, \ 20, \ 70, \ 252, \ 924, \ 3432, \ 12870 . $$
Her biri kendinden öncekinin kabaca 4 katıdır, tam 4 katından biraz azdır. Kısmın geri kalanı bunu kesinleştirir.

## Bir satırın biçimi

::: proposition prop:bin-unimodal (Elemanlar önce artar, sonra azalır)
$n \ge 1$ olsun. $0 \le k < n$ için
$$ \frac{\binom{n}{k+1}}{\binom{n}{k}} = \frac{n - k}{k + 1} . $$
Buna göre $k < (n-1)/2$ iken $\binom{n}{k} < \binom{n}{k+1}$ olur, $k = (n-1)/2$ iken ikisi eşittir, $k > (n-1)/2$ iken $\binom{n}{k} > \binom{n}{k+1}$ olur.
:::

::: proof
@eq:bin-factorial-formula ile
$$ \frac{\binom{n}{k+1}}{\binom{n}{k}} = \frac{n!}{(k+1)!\,(n-k-1)!} \cdot \frac{k!\,(n-k)!}{n!} = \frac{n-k}{k+1} . $$
Oran ancak ve ancak $n - k > k + 1$, yani $k < (n-1)/2$ ise 1'den büyüktür ve ancak ve ancak $k = (n-1)/2$ ise 1'e eşittir.
:::

::: lean prop:bin-unimodal
:::

Demek ki @fig:binomial-rows içindeki resimde olduğu gibi her satır ortasına kadar yükselir, sonra alçalır. Çift numaralı $2n$. satırda yükseliş $k = n$ noktasında biter ve $\binom{2n}{n}$, satırın bütün öbür elemanlarından büyüktür. Numarası tek sayı olan bir satırda ortadaki iki eleman eşit ve en büyüktür. Önce artıp sonra azalan bir diziye tek tepeli (unimodal) dizi denir.

## 4'ün kuvvetleriyle sınırlar

::: proposition prop:central-binomial-bounds (Merkezî binom katsayısı için sınırlar)
Her $n \ge 0$ için
$$ \frac{4^n}{2n + 1} \le \binom{2n}{n} \le 4^n . $$
:::

::: proof
$2n$. satırda $2n + 1$ eleman vardır ve @cor:bin-row-sum ile bunların toplamı $2^{2n} = 4^n$ eder. Bütün elemanlar pozitiftir, bu yüzden bu elemanlardan biri olan $\binom{2n}{n}$ en çok $4^n$ toplamı kadardır. @prop:bin-unimodal gereğince $\binom{2n}{n}$, $2n + 1$ elemanın en büyüğüdür, dolayısıyla onların ortalaması olan $4^n / (2n + 1)$ değerinden küçük değildir.
:::

::: lean prop:central-binomial-bounds
:::

İspat yalnızca iki olguyu kullanır: satırın toplamını ve tepe noktasının yerini. @fig:central-binomial içindeki resim bunları 20. satırda gösterir: çubukların toplamı $2^{20}$ eder, ortalama yükseklikleri $2^{20}/21$ olur ve ortadaki çubuk ortalamanın üstünde durur.

::: figure fig:central-binomial {fig=d1-central-binomial width=0.9}
Pascal üçgeninin 20. satırı bir çubuk grafiği olarak. $k$ noktasındaki çubuğun yüksekliği $\binom{20}{k}$ değeridir ve en yüksek çubuk $\binom{20}{10} = 184\,756$ değerindedir. Kesikli doğru, ortalama yükseklik olan $2^{20}/21 \approx 49\,932$ değerini gösterir. Bu, @prop:central-binomial-bounds içindeki alt sınırın $n = 10$ için değeridir. $4^{10} = 1\,048\,576$ olan üst sınır, grafiğin tepesinin çok üstündedir.
:::

İki sınır arasında $2n + 1$ kat fark vardır. Gerçek büyüklüğü bulmak için merkezî katsayıyı bir çarpım olarak yazın. $(2n)! = (2 \cdot 4 \cdots 2n) \cdot (1 \cdot 3 \cdots (2n-1)) = 2^n n! \cdot (1 \cdot 3 \cdots (2n-1))$ olduğundan
$$ \binom{2n}{n} = \frac{(2n)!}{n!\,n!} = \frac{2^n \cdot 1 \cdot 3 \cdots (2n-1)}{n!} = 4^n \prod_{k=1}^{n} \frac{2k-1}{2k} . $$ {#eq:bin-central-product}
$n = 3$ için: $64 \cdot \frac12 \cdot \frac34 \cdot \frac56 = 20$. @exr:bin-central-sharp alıştırması @eq:bin-central-product eşitliğini kullanarak şunu ispatlar:
$$ \frac{4^n}{2\sqrt{n}} \le \binom{2n}{n} \le \frac{4^n}{\sqrt{2n+1}} \qquad (n \ge 1) . $$
N1 Bölüm 12'deki Stirling formülü limiti verir: $\binom{2n}{n} \sqrt{\pi n} / 4^n \to 1$. Demek ki gerçek büyüklük yaklaşık $4^n / \sqrt{\pi n}$ kadardır ve bu, @prop:central-binomial-bounds içindeki iki sınırın geometrik ortalamasına yakındır.

::: example ex:bin-coin-tosses (Tam yarısı tura)
Hilesiz bir parayı $2n$ kez atın. Tura ve yazılardan oluşan $4^n$ dizinin hepsi eş olasılıklıdır ve bunların $\binom{2n}{n}$ tanesinde tam $n$ tura vardır. Yani tam $n$ tura gelme olasılığı $\binom{2n}{n}/4^n$ değeridir. 100 atış için, yani $n = 50$ için, yukarıdaki sınırlar $1/(2\sqrt{50}) \approx 0.071$ ile $1/\sqrt{101} \approx 0.0995$ arasında bir olasılık verir. Gerçek değer $0.0796$'dır ve $1/\sqrt{50\pi} \approx 0.0798$ olur. En olası sonuç, on iki denemenin birinden daha seyrek gerçekleşir.
:::

## Ortadaki asallar

Merkezî katsayı asallar hakkında da bilgi taşır. $n < p \le 2n$ olan her $p$ asalı $\binom{2n}{n}$ sayısını böler. Gerçekten de $p$, $(2n)!$ payının çarpanlarından biri olduğu için payı böler. Ama $p$, $n!\,n!$ sayısını bölmez, çünkü $n!$ sayısının bütün çarpanları $p$'den küçüktür ve bir çarpımı bölen asal, çarpanlardan birini böler (F1 Bölüm 9). $\binom{2n}{n}\,n!\,n! = (2n)!$ olduğundan $p$ asalı $\binom{2n}{n}$ sayısını böler.

::: example ex:bin-primes-middle (10 ile 20 arasındaki asallar)
$10 < p \le 20$ olan asallar 11, 13, 17 ve 19'dur ve çarpımları $46\,189$ eder. Ayrıca $\binom{20}{10} = 184\,756 = 4 \cdot 46\,189$.
:::

Birkaç farklı asal bir sayıyı bölüyorsa çarpımları da onu böler (F1 Bölüm 9). Bu yüzden $(n, 2n]$ aralığındaki asalların çarpımı $\binom{2n}{n}$ sayısını böler ve $4^n$'den büyük değildir. $n$'den büyük çok sayıda asalın çarpımı bu kadar küçük olamaz, dolayısıyla $n$ ile $2n$ arasında çok fazla asal bulunamaz. @exr:bin-primes-product alıştırması bu düşünceyi izleyerek $m$'ye kadar bütün asalların çarpımı için bir sınıra ulaşır. P. Erdős aynı katsayıyı, $n$ ile $2n$ arasında her zaman bir asal bulunduğunu ispatlamak için kullandı (notlara bakın).

::: check chk:bin-central
1. @prop:central-binomial-bounds önermesini $n = 4$ için kontrol edin.
2. 9\. satırın hangi elemanları en büyüktür? @prop:bin-unimodal ile bulun.
3. $\binom{8}{4}$ sayısını @eq:bin-central-product ile hesaplayın.
:::
