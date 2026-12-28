---
title: Tabanı değiştirmek
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/03-logl-change-base.md
source_hash: "f4887ae5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bilimsel hesap makinelerinde genellikle iki logaritma tuşu bulunur: 10 tabanı için $\log$ ve $e$ tabanı için $\ln$. Bazılarında tabanı da girebildiğiniz bir $\log$ tuşu vardır. Bu tuşlarla $\log_2 10$ ya da $\log_3 50$ değerini nasıl hesaplarız? Tabanı değiştiririz.

## Formül

$y = \log_2 10$ olsun. O zaman $2^y = 10$ olur. İki tarafın onluk logaritmasını alın ve solda kuvvet kuralını kullanın: $y \log 2 = \log 10 = 1$. Böylece $y = \frac{1}{\log 2} \approx 3.3219$ bulunur. Aynı adımlar her taban çifti için işe yarar. Bir tabandaki logaritmayı başka bir tabandaki logaritmalarla yazmaya **taban değiştirme** denir.

::: theorem thm:logl-change (Taban değiştirme)
$a$ ve $b$, ikisi de 1'den farklı pozitif sayılar olsun ve $x > 0$ olsun. O zaman şu eşitlik geçerlidir:
$$ \log_b x = \frac{\log_a x}{\log_a b}. $$
:::

::: proof
$y = \log_b x$ olsun, yani $b^y = x$ olur. İki taraf da pozitiftir, bu yüzden $a$ tabanına göre logaritmalarını alabiliriz. Eşit sayıların logaritmaları eşittir ve kuvvet kuralı (@thm:logl-power) şunu verir:
$$ y \log_a b = \log_a x. $$
$b \ne 1$ olduğu için $\log_a b \ne 0$ olur: logaritması 0 olan tek sayı 1'dir. Bu yüzden iki tarafı $\log_a b$'ye bölebiliriz ve $y = \dfrac{\log_a x}{\log_a b}$ bulunur.
:::

$a = 10$ ya da $a = e$ alındığında formül, hesap makinesinin tuşlarıyla her logaritmayı verir:
$$ \log_b x = \frac{\log x}{\log b} = \frac{\ln x}{\ln b}. $$

::: example ex:logl-calculator (Hesap makinesiyle logaritmalar)
$\log_3 50$ ve $\log_{1.05} 2$ değerlerini üç ondalık basamağa kadar hesaplayın.

$\log_3 50 = \frac{\ln 50}{\ln 3} \approx \frac{3.9120}{1.0986} \approx 3.561$. Kontrol edin: $3^{3.561} \approx 50.0$. Sonra, $\log_{1.05} 2 = \frac{\log 2}{\log 1.05} \approx \frac{0.30103}{0.021189} \approx 14.207$. Yani her yıl $\%5$ artan bir miktar, 14 yıl dolduktan kısa bir süre sonra ikiye katlanır; faiz yılda bir kez ekleniyorsa bunu 15. yılın sonunda görürüz. Bölüm 10 bu soruya geri dönüyor.
:::

## Yer değiştiren iki taban

Taban değiştirmede $x = a$ alın. $\log_a a = 1$ olduğu için kısa bir kural elde ederiz.

::: proposition prop:logl-swap (Tabanla sayının yer değiştirmesi)
$a$ ve $b$, ikisi de 1'den farklı pozitif sayılar olsun. O zaman şunlar doğrudur:
$$ \log_b a = \frac{1}{\log_a b}, \qquad \text{yani} \qquad \log_a b \cdot \log_b a = 1. $$
:::

::: proof
@thm:logl-change teoremini $x = a$ ile kullanırsak $\log_b a = \frac{\log_a a}{\log_a b} = \frac{1}{\log_a b}$ olur. İkinci biçim için iki tarafı $\log_a b$ ile çarpın.
:::

Örneğin $\log_8 2 = \frac{1}{\log_2 8} = \frac13$. Bu, $8^{1/3} = 2$ ile uyuşur.

::: example ex:logl-four-nine (Farklı görünen iki logaritma)
$\log_4 9 = \log_2 3$ olduğunu gösterin.

2 tabanına geçin: $\log_4 9 = \frac{\log_2 9}{\log_2 4} = \frac{2 \log_2 3}{2} = \log_2 3$. Burada kuvvet kuralına göre $\log_2 9 = \log_2 3^2 = 2\log_2 3$ olur.
:::

## Bütün logaritma grafikleri tek bir grafiktir

$a$ tabanını sabitleyin. Başka her $b$ tabanı için taban değiştirme kuralı şunu söyler:
$$ \log_b x = c \cdot \log_a x, \qquad \text{burada } c = \frac{1}{\log_a b}. $$
$c$ sayısı $x$'e bağlı değildir. Yani $y = \log_b x$ grafiği, $y = \log_a x$ grafiğinin $c$ çarpanıyla düşey olarak uzatılmış hâlidir. $b$, 0 ile 1 arasındaysa $a > 1$ için $\log_a b < 0$ olur ve $c$ çarpanı negatiftir: uzatmaya $x$ eksenine göre bir yansıma eşlik eder. @fig:logl-bases dört tabanı gösteriyor.

::: figure fig:logl-bases {fig=s18-logl-bases width=0.75}
$y = \log_2 x$, $y = \ln x$, $y = \log x$ ve $y = \log_{1/2} x$ grafikleri. Hepsi $(1, 0)$ noktasından geçer. Her grafikte $y$ değerleri, $\log x$ değerlerinin sabit bir katıdır: çarpanlar yaklaşık $3.32$, $2.30$, 1 ve $-3.32$'dir. Çarpan negatif olunca grafik ayrıca $x$ eksenine göre yansır.
:::

@fig:logl-ratio sabit oranı gösteriyor. Bu nedenle tek bir tabanla çalışan bir bilim insanı, tek bir çarpmayla her zaman başka bir tabana geçebilir. Bilgisayar bilimcileri çoğunlukla 2 tabanını, mühendisler 10 tabanını, matematikçiler $e$ tabanını kullanır.

::: figure fig:logl-ratio {fig=s18-logl-ratio width=0.85}
$x = 0.25, 0.5, 2, 4, 8$ ve $16$ noktalarında $\frac{\log_2 x}{\log x}$ oranı. Yükseklikler değişir ama oran her zaman $\frac{1}{\log 2} \approx 3.32$'dir. $x = 1$ noktasında iki yükseklik de 0'dır.
:::

::: proposition prop:logl-flip (Taban ve çarpmaya göre tersi)
$b > 0$ ve $b \ne 1$ olsun, ayrıca $x > 0$ olsun. O zaman $\log_{1/b} x = -\log_b x$ olur.
:::

::: proof
$b$ tabanına geçerek ve @prop:logl-reciprocal önermesini kullanarak şunu buluruz:
$$ \log_{1/b} x = \frac{\log_b x}{\log_b \frac{1}{b}} = \frac{\log_b x}{-1} = -\log_b x. $$
:::

Yani $y = \log_{1/2} x$ grafiği, @fig:logl-bases içindeki resimde görüldüğü gibi, $y = \log_2 x$ grafiğinin $x$ eksenine göre simetriğidir.

::: check chk:logl-change-base
1. $\log_7 100$ değerini bir hesap makinesiyle üç ondalık basamağa kadar hesaplayın ve cevabı $x^y$ tuşuyla kontrol edin.
2. $\log_{27} 3$ ve $\log_9 27$ değerlerini hesap makinesi kullanmadan hesaplayın.
3. Her $x > 0$ için $\log_{25} x = \frac12 \log_5 x$ olduğunu gösterin.
4. $\log_2 5 \cdot \log_5 8$ ifadesini sadeleştirin.
:::
