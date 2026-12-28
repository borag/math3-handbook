---
title: "Devirli ondalık gösterimler"
source: content/S20-sequences-and-series/11-infinite-geometric-series/02-igs-decimals.md
source_hash: "179fff64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S6'da bir uzun bölme, $\frac13 = 0.\overline{3}$ gibi [[repeating-decimal|devirli ondalık gösterimler]] verdi. Sonsuz bir ondalık gösterimin rakamları bir serinin terimleridir:
$$ 0.d_1d_2d_3\ldots = \frac{d_1}{10} + \frac{d_2}{100} + \frac{d_3}{1000} + \dots $$
Ondalık gösterim, bu serinin toplamını ifade eder. Serinin kısmi toplamları, $n$ rakamdan sonra durduğumuzda elde ettiğimiz ondalık gösterimlerdir. Rakamlar tekrarlandığında seri geometrik bir seridir ya da kısa bir toplam ile bir geometrik serinin toplamıdır.

Bölüm 10, kısmi toplamlarla @ex:inf-thirds örneğinde $0.333\ldots = \frac13$ eşitliğini, @pit:inf-reach kutusunda ise $0.999\ldots = 1$ eşitliğini buldu. @thm:igs-sum ikisini tek satırda verir. $0.\overline{3}$ ondalık gösteriminde $a = \frac{3}{10}$ ve $r = \frac{1}{10}$ olduğu için değeri $\frac{3/10}{9/10} = \frac13$ olur. Aynı biçimde $0.\overline{9} = \frac{9/10}{9/10} = 1$ olur.

## $0.\overline{9}$ hakkında biraz daha

Pek çok kişi başlangıçta $0.\overline{9} = 1$ eşitliğine inanmaz. @pit:inf-reach, “ondalık gösterim 1'e hiç ulaşmaz” itirazını cevaplar. İşte iki itiraz daha ve cevapları.

1. “$0.\overline{9}$, 1'den önceki son sayıdır.” 1'den önce son bir sayı yoktur. $x < 1$ ise $\frac{x + 1}{2}$ sayısı $x$ ile 1 arasında yer alır.
2. “Bir sayının iki ondalık gösterimi olamaz.” Olabilir. 0'dan farklı her sonlu ondalık gösterimin dokuzlarla biten ikinci bir biçimi vardır: $0.5 = 0.4\overline{9}$ ve $2.37 = 2.36\overline{9}$.

Bazıları da $0.\overline{9}$ sayısının 1'e “gitgide yaklaştığını” söyler. Kısmi toplamlar hareket eder, ama toplam sabit tek bir sayıdır; tıpkı $\frac13$ gibi sabittir. “Kısmi toplamlar 1'e yaklaşır ve toplam 1'dir” deyin.

## Her devirli ondalık gösterim bir kesirdir

@sec:igs-formula kısmındaki kısa yol, kesri çabucak verir. @fig:igs-shift içindeki resim bunu $x = 0.\overline{12}$ için gösteriyor: iki rakamlık bloğu bir kez kaydırmak için 100 ile çarpın ve çıkarın.

::: figure fig:igs-shift {fig=s20-igs-shift width=0.9}
Üst satırda $100x = 12.121212\ldots$ sayısının, alt satırda $x = 0.121212\ldots$ sayısının rakamları. Noktadan sonra iki satırda aynı yerlerde aynı rakamlar vardır, bu yüzden çıkardığımızda birbirini götürürler. Yalnızca $99x = 12$ kalır.
:::

Demek ki $99x = 12$ ve $x = \frac{12}{99} = \frac{4}{33}$. Seriyle de $0.\overline{12} = \frac{12}{100} + \frac{12}{100^2} + \dots = \frac{12/100}{1 - 1/100} = \frac{12}{99}$, yani aynı kesir. Seri, kısa yolun neden güvenli olduğunu gösterir: toplam vardır.

::: example ex:igs-start (Başlangıcı olan bir ondalık gösterim)
$0.1\overline{6}$ sayısında 1 rakamı tekrarlanmaz. Ondalık gösterimi ayırın: $0.1\overline{6} = \frac{1}{10} + 0.0\overline{6}$. İkinci kısım $\frac{6}{100} + \frac{6}{1000} + \dots = \frac{6/100}{9/10} = \frac{6}{90} = \frac{1}{15}$ olur. Böylece $0.1\overline{6} = \frac{1}{10} + \frac{1}{15} = \frac{3 + 2}{30} = \frac16$.
:::

::: theorem thm:igs-fraction (Devirli ondalık gösterimler kesirdir)
$x = 0.A\overline{B}$ olsun. Burada $A$, bir kez gelen $m \ge 0$ rakamlık bir blok, $B$ ise tekrar eden $k \ge 1$ rakamlık bir bloktur. $A$ ve $B$ bloklarını birer doğal sayı olarak okuyun. O zaman şu eşitlik geçerlidir:
$$ x = \frac{A}{10^m} + \frac{B}{10^m\left(10^k - 1\right)}, $$
yani $x$, iki doğal sayının bölümü olan bir kesirdir.
:::

::: proof
$A$ bloğu $\frac{A}{10^m}$ verir. $B$'nin ilk kopyası noktadan sonraki $m + 1$. basamaktan $m + k$. basamağa kadar olan basamakları doldurur, bu yüzden $\frac{B}{10^{m+k}}$ verir. Sonraki her kopya $k$ basamak daha ileridedir, bu yüzden değeri bir öncekinin $\frac{1}{10^k}$'sıdır. $B$'nin kopyaları, $a = \frac{B}{10^{m+k}}$ ve $r = \frac{1}{10^k}$ olan bir geometrik seri oluşturur ve $|r| < 1$'dir. @thm:igs-sum gereğince bu kopyaların toplamı şudur:
$$ \frac{B/10^{m+k}}{1 - 1/10^k} = \frac{B}{10^{m+k} - 10^m} = \frac{B}{10^m\left(10^k - 1\right)}. $$
Buna $\frac{A}{10^m}$ sayısını ekleyin. İki kısım da doğal sayıların bölümü olan kesirlerdir, bu yüzden $x$ de öyledir.
:::

$0.\overline{12}$ için $m = 0$, $B = 12$ ve $k = 2$ olduğundan $x = \frac{12}{99}$ bulunur. Noktadan hemen sonra tekrarlanmaya başlayan $k$ rakamlık bir blok, $k$ tane dokuzdan oluşan $99\ldots9$ paydasını verir.

S6 diğer yönü ispatladı: bir kesrin uzun bölmesi ya sona erer ya da tekrarlanır (@prop:rep-repeat). İki sonuç birlikte şunu söyler: bir sayı, ancak ve ancak ondalık gösterimi sonlu ya da devirli ise bir kesirdir (rasyonel sayıdır). Demek ki ne sonlu ne de devirli olan bir ondalık gösterim kesir değildir. Bir örnek, birler arasındaki sıfır sayısının her seferinde bir arttığı $0.101001000100001\ldots$ sayısıdır.

::: check chk:igs-decimals
1. $0.\overline{7}$ ve $0.\overline{27}$ sayılarını en sade biçimde kesir olarak yazın.
2. $0.8\overline{3}$ sayısını kesir olarak yazın.
3. $1.2\overline{9}$ sayısını sona eren bir ondalık gösterim olarak yazın.
:::
