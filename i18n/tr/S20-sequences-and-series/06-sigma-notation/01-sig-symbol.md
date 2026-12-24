---
title: "Toplam işareti"
source: content/S20-sequences-and-series/06-sigma-notation/01-sig-symbol.md
source_hash: "c5bb81e5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Büyük Yunan harfi $\Sigma$, sigma, Yunanca S'dir. S, İngilizcede “sum” (toplam) sözcüğünün baş harfidir. Bu kısımda işaretin nasıl çalıştığı ve sesli nasıl okunduğu anlatılıyor.

## İşaretin parçaları

::: definition def:sig-sigma (Toplam sembolü)
$a_1, a_2, a_3, \dots$ bir dizi olsun ve $m \le n$ birer doğal sayı olsun. Şöyle yazarız:
$$ \sum_{k=m}^{n} a_k = a_m + a_{m+1} + a_{m+2} + \dots + a_n. $$
Bir toplamı bu biçimde yazmaya **toplam sembolü** ile gösterim denir. $k$ harfine **toplam indisi** denir. İşaretin altındaki $m$ sayısı alt sınır, işaretin üstündeki $n$ sayısı üst sınırdır.
:::

$\sum_{k=1}^{20} k^2$ ifadesini “$k$, 1'den 20'ye kadar giderken $k^2$'lerin toplamı” diye okuyun. @fig:sig-parts parçaları adlandırıyor. Toplamı hesaplamak için $k$'nin $m, m + 1, m + 2, \dots, n$ değerlerini sırayla almasına izin verin. Her değer için terimi hesaplayın. Sonra bütün terimleri toplayın.

::: figure fig:sig-parts {fig=s20-sig-parts width=0.65}
$\sum_{k=1}^{6} (2k - 1)$ ifadesinin parçaları. $k$ indisi alt sınır 1'den başlar ve üst sınır 6'da durur. $2k - 1$ kuralı her $k$ için terimi verir.
:::

::: example ex:sig-read (Yazın ve toplayın)
(a) $\displaystyle\sum_{k=1}^{6} (2k - 1)$. $k = 1, 2, \dots, 6$ için terimler $1, 3, 5, 7, 9, 11$'dir. Toplam 36'dır.

(b) $\displaystyle\sum_{k=3}^{7} k^2 = 9 + 16 + 25 + 36 + 49 = 135$. Burada $k$, 1'den değil 3'ten başlar.

(c) $\displaystyle\sum_{j=0}^{4} 3^j = 1 + 3 + 9 + 27 + 81 = 121$. İndis $j$'dir ve 0'dan başlar. $3^0 = 1$ olduğunu hatırlayın.

(d) $\displaystyle\sum_{k=1}^{4} \frac{1}{k} = 1 + \frac12 + \frac13 + \frac14 = \frac{25}{12}$.
:::

@fig:sig-unfold içindeki resim, (b) şıkkındaki işlemi bir makine olarak gösteriyor. İndis, üst satırda değerlerini sırayla alır. Terimin kuralı her değeri alt satırdaki bir terime dönüştürür. İşaret alt satırı toplar. Kural, Bölüm 1'deki [[nth-term|genel terim]] formülüdür; yalnızca $n$ yerine $k$ harfi kullanılır.

::: figure fig:sig-unfold {fig=s20-sig-unfold width=0.7}
$\sum_{k=3}^{7} k^2$ nasıl hesaplanır. İndis 3'ten 7'ye kadar değerler alır, $k^2$ kuralı her değeri bir terime dönüştürür ve işaret beş terimi toplayıp 135 bulur.
:::

## İndis yalnızca bir yer tutucudur

İndisin harfi önemli değildir. $\sum_{k=1}^{4} k^2$ ve $\sum_{j=1}^{4} j^2$ toplamlarının ikisi de $1 + 4 + 9 + 16$ demektir. Toplamda başka bir anlamı olmayan herhangi bir harfi kullanabiliriz. Genellikle $i$, $j$, $k$ ve $m$ harfleri kullanılır. Aynı biçimde S17'deki bir [[function-machine|fonksiyon]]un değişkeninin adı da önemli değildir: $f(x) = x^2$ ve $f(t) = t^2$ aynı fonksiyonu verir.

Yani indis yalnızca toplamın içinde yaşar. Toplam hesaplandıktan sonra indis ortadan kalkar. $\sum_{k=1}^{n} k$ toplamının değeri $n$'ye bağlıdır, $k$'ye bağlı değildir. “$k = 3$ iken toplamın değeri”ni sormanın anlamı olmaz.

Sınırlar da harf olabilir. $\sum_{k=1}^{n} a_k$ ifadesinde üst sınır $n$'dir, bu yüzden toplam, Bölüm 3'teki [[sum-of-first-terms|ilk n terimin toplamı]] olan $S_n$'dir:
$$ S_n = \sum_{k=1}^{n} a_k. $$
@prop:gau-first-n önermesinin sonucu, yeni gösterimle $\sum_{k=1}^{n} k = \frac{n(n + 1)}{2}$ biçiminde okunur.

::: pitfall pit:sig-letters (İndis ve sınır farklı harflerdir)
Canan, $\sum_{k=1}^{n} n = 1 + 2 + \dots + n$ yazıyor. Bu yanlıştır. $n$ terimi $k$ indisini içermez, bu yüzden $n$ terimin hepsi $n$'ye eşittir ve toplam $n \cdot n = n^2$ olur. $1 + 2 + \dots + n$ toplamı $\sum_{k=1}^{n} k$'dir. Terime bakın: terimden terime değişen harf indis olmalıdır.
:::

## Üç noktadan işarete

Bir toplamı işaretle yazmak için, her terimi konumundan veren bir kural bulun. Sonra ilk ve son konumu bulun.

::: example ex:sig-write (Kuralı bulun)
(a) $2 + 4 + 6 + \dots + 100$. Terimler $2k$'dir. İlk terimde $k = 1$'dir, son terim olan $100 = 2 \cdot 50$ için $k = 50$'dir. Demek ki toplam $\sum_{k=1}^{50} 2k$'dir.

(b) $5 + 8 + 11 + \dots + 62$. Bu, [[common-difference|ortak fark]]ı 3 olan bir [[arithmetic-sequence|aritmetik dizi]]dir, bu yüzden terimleri $3k + 2$'dir. İlk terimde $k = 1$'dir ve $3k + 2 = 62$ denkleminden $k = 20$ bulunur. Demek ki toplam $\sum_{k=1}^{20} (3k + 2)$'dir.

(c) $\frac12 + \frac23 + \frac34 + \dots + \frac{9}{10}$. Terimler $k = 1$'den 9'a kadar $\frac{k}{k + 1}$'dir, bu yüzden toplam $\sum_{k=1}^{9} \frac{k}{k + 1}$'dir.

(d) $1 - 2 + 3 - 4 + \dots - 10$. Büyüklükler $k$'dir ve işaretler değişir. $(-1)^{k+1}$ çarpanı tek $k$ için $+1$, çift $k$ için $-1$'dir. Demek ki toplam $\sum_{k=1}^{10} (-1)^{k+1} k$'dir ve değeri $-5$'tir.
:::

Birden fazla doğru cevap vardır. (b) şıkkı, indisi 0'dan 19'a giden $\sum_{k=0}^{19} (3k + 5)$ olarak da yazılabilir. @sec:sig-counting bir biçimden diğerine nasıl geçileceğini gösteriyor.

$\sum$ işareti toplamak için yeni bir yöntem vermez. Hangi sayıların toplanacağını söylemenin kısa ve kesin bir yoludur. Üç nokta okuyucudan kuralı tahmin etmesini ister; işaret ise kuralı açıkça söyler.

::: check chk:sig-symbol
1. $\sum_{k=2}^{6} (10 - k)$ toplamının terimlerini tek tek yazın ve toplamı hesaplayın.
2. $1 + 8 + 27 + \dots + 1000$ toplamını $\sum$ işaretiyle yazın.
3. $\frac13 + \frac19 + \frac{1}{27} + \dots + \frac{1}{729}$ toplamını $\sum$ işaretiyle yazın.
4. $\sum_{k=1}^{5} k^3$ ifadesi $\sum_{m=1}^{5} m^3$ ifadesine eşit midir? Neden?
:::
