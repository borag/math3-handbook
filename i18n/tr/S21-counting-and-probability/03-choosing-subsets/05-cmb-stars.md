---
title: "Eş nesneleri paylaştırmak"
source: content/S21-counting-and-probability/03-choosing-subsets/05-cmb-stars.md
source_hash: "cb0b712f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir anne 7 eş elmayı 3 çocuğu arasında paylaştırıyor. Bir çocuğa hiç elma düşmeyebilir. Anne elmaları kaç farklı biçimde paylaştırabilir?

Elmalar eş olduğu için bir paylaşım, çocukların aldığı elma sayılarıyla belirlenir. Örneğin birinci çocuğa 2, ikinciye 4, üçüncüye 1 elma vermek bir paylaşımdır. Bunu $(2, 4, 1)$ diye yazarız. Sayıların sırası önemlidir, çünkü çocuklar farklı kişilerdir. Ama bu, farklı nesnelerden oluşan bir liste değildir ve bir alt küme de değildir. Yeni bir eşleştirmeye ihtiyacımız var.

## Yıldızlar ve çubuklar

7 elmayı bir sıra hâlinde 7 yıldız olarak çizin. Sırayı 3 parçaya ayırmak için yıldızların arasına 2 çubuk koyun. Birinci çubuktan önceki yıldızlar birinci çocuğa, iki çubuğun arasındaki yıldızlar ikinci çocuğa, ikinci çubuktan sonraki yıldızlar üçüncü çocuğa gider. Örneğin:
$$ \star\star \mid \star\star\star\star \mid \star \quad \text{şunu verir:} \quad (2, 4, 1), \qquad \star\star\star\star\star\star\star \mid \mid \quad \text{şunu verir:} \quad (7, 0, 0). $$
Yan yana iki çubuk, bir çocuğa hiç elma düşmediği anlamına gelir. Her paylaşım, 7 yıldızdan ve 2 çubuktan oluşan tek bir sıra verir ve böyle her sıra tek bir paylaşım verir. Bu sayma yöntemine **yıldızlar ve çubuklar** denir. @fig:cmb-stars böyle üç sırayı gösteriyor.

::: figure fig:cmb-stars {fig=s21-cmb-stars width=0.75}
7 eş elmanın 3 çocuk arasında üç paylaşımı; her biri 7 yıldız ve 2 çubuktan oluşan bir sıra olarak gösterilmiştir. Sağdaki sayılar üç çocuğun payıdır.
:::

7 yıldız ve 2 çubuktan oluşan bir sırada 9 yer vardır ve sıra, 2 çubuğun yerleri bilinince belirlenir. Bu yüzden $\binom{9}{2} = 36$ paylaşım vardır.

::: theorem thm:cmb-stars (Eş nesneleri paylaştırmak)
$n \ge 0$ ve $k \ge 1$ olsun. $n$ eş nesneyi $k$ farklı kişi arasında, bir kişiye hiç nesne düşmeyebilecek biçimde paylaştırmanın yollarının sayısı şudur:
$$ \binom{n + k - 1}{k - 1}. $$
Bu sayı aynı zamanda $x_1 + x_2 + \dots + x_k = n$ denkleminin $x_1, \dots, x_k \ge 0$ doğal sayılarıyla çözümlerinin sayısıdır. Aynı çeşitten birden fazla nesne alınabilen bu seçimlere tekrarlı kombinasyon da denir.
:::

::: proof
Bir paylaşım, toplamı $n$ olan $x_j \ge 0$ doğal sayılarının $(x_1, \dots, x_k)$ listesidir. Burada $x_j$, $j$ numaralı kişinin nesne sayısıdır. Yani teoremdeki iki sayım aynı sayımdır. Her paylaşımı, $x_1$ yıldız, bir çubuk, $x_2$ yıldız, bir çubuk, diye devam eden ve sonda $x_k$ yıldız bulunan sırayla eşleştirin. Sırada $n$ yıldız ve $k - 1$ çubuk vardır. Tersine, $n$ yıldız ve $k - 1$ çubuktan oluşan her sıra bir paylaşım verir: birinci çubuktan önceki, çubukların arasındaki ve son çubuktan sonraki yıldızları sayın. Demek ki eşleştirme birebirdir. Bir sırada $n + k - 1$ yer vardır ve sıra, $k - 1$ çubuğun yerleriyle belirlenir. @thm:cmb-formula gereğince $\binom{n + k - 1}{k - 1}$ sıra vardır.
:::

## Herkes en az bir tane alır

::: corollary cor:cmb-stars-positive (Herkese en az bir nesne)
$1 \le k \le n$ olsun. $n$ eş nesneyi $k$ farklı kişi arasında, her kişi en az bir nesne alacak biçimde paylaştırmanın yollarının sayısı $\binom{n - 1}{k - 1}$ olur.
:::

::: proof
Önce her kişiye bir nesne verin. Sonra kalan $n - k$ nesneyi serbestçe paylaştırın. Birinci türden her paylaşım, $n - k$ nesnenin tek bir paylaşımından gelir. @thm:cmb-stars gereğince $\binom{(n - k) + k - 1}{k - 1} = \binom{n - 1}{k - 1}$ paylaşım vardır.
:::

Elmalar için, her çocuğun en az bir elma aldığı $\binom{6}{2} = 15$ paylaşım vardır.

::: example ex:cmb-equation (Bir denklemin çözümleri)
$x + y + z = 10$ denkleminin $x, y, z \ge 0$ doğal sayılarıyla kaç çözümü vardır? $n = 10$ ve $k = 3$ ile @thm:cmb-stars gereğince $\binom{12}{2} = 66$ çözüm vardır. $x, y, z \ge 1$ ise @cor:cmb-stars-positive gereğince $\binom{9}{2} = 36$ çözüm vardır.
:::

::: example ex:cmb-ice-cream (Tekrarlı dondurma seçimi)
Bir dükkânda 4 çeşit dondurma var. 6 kâse alıyorsunuz ve iki kâse aynı çeşitten olabilir. Kâseleri kaç farklı biçimde seçebilirsiniz?

Aynı çeşitteki kâseler eştir ve kâselerin sırası önemli değildir. Bu yüzden bir seçim, her çeşitten kaç kâse alındığıyla belirlenir. Bu sayılar, toplamı 6 olan doğal sayılardır. 6 kâseyi 4 çeşit arasında paylaştırın: $\binom{6 + 3}{3} = \binom{9}{3} = 84$ yol vardır.
:::

::: pitfall pit:cmb-stars-different (Yıldızlar eş nesnelerdir)
Bir büyükanne 7 farklı kitabı 3 torununa veriyor. Yıldızlar ve çubuklar bu armağanları saymaz, çünkü eş yıldızlardan oluşan bir sırada iki kitap yer değiştiremez. Burada her kitap 3 torundan birini seçer, bu yüzden @thm:mpr-strings gereğince $3^7 = 2187$ yol vardır. Yıldızlar ve çubukları yalnızca paylaştırdığınız nesneler eş ise kullanın.
:::

::: check chk:cmb-stars
1. 5 eş madenî para 3 farklı kutuya kaç farklı biçimde konabilir?
2. Her kutuya en az bir madenî para düşerse kaç biçimde konabilir?
3. $a + b + c + d = 8$ denkleminin $a, b, c, d \ge 0$ doğal sayılarıyla kaç çözümü vardır?
4. Bir fırında 3 çeşit ekmek var. 10 ekmeği kaç farklı biçimde alabilirsiniz?
:::
