---
title: Tuzaklar ve onlardan kaçınmak
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/04-logl-pitfalls.md
source_hash: "2dcdb519"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Logaritmanın özellikleri kısadır ve diğer işlemlerin kurallarına benzer. Bu yüzden yanlış kurallar uydurmak kolaydır. Aşağıdaki her yanlış kuralın bir karşı örneği vardır. Karşı örneklerin çoğunda onluk logaritma kullanılır, çünkü onun 1, 10 ve 100 için değerleri 0, 1 ve 2'dir.

## Bir toplamın logaritması

::: pitfall pit:logl-sum
“$\log(a + b) = \log a + \log b$.” Bu yanlıştır. $a = b = 10$ için sol taraf $\log 20 \approx 1.301$, sağ taraf $1 + 1 = 2$'dir. Çarpım kuralı $\log(ab)$ hakkındadır, $\log(a + b)$ hakkında değil.
:::

Logaritma çarpımları toplamlara dönüştürür. Toplamlar için hiçbir kuralı yoktur. $\log(a + b)$ sayısı, $\log a$ ve $\log b$ cinsinden basit bir ifade değildir. Ama bir toplam çarpıma dönüştürülebilir: $a > 0$ ve $b > 0$ için $a + b = a\left(1 + \frac{b}{a}\right)$ olduğundan $\log(a + b) = \log a + \log\left(1 + \frac{b}{a}\right)$ olur.

Yanlış kural ile doğru kural aynı sayıyı yalnızca $a + b = ab$ olduğunda verir. @fig:logl-sum, $\log(x + 2)$ ile $\log x + \log 2 = \log(2x)$ ifadelerini karşılaştırır. İki grafik tek bir noktada, $x = 2$ noktasında kesişir. Orada $2 + 2 = 2 \cdot 2$ olur.

::: figure fig:logl-sum {fig=s18-logl-sum width=0.75}
$y = \log(x + 2)$ ve $y = \log x + \log 2$ grafikleri. Yalnızca $x = 2$ noktasında kesişirler. Bu noktanın solunda yanlış kural gerçek değerden küçük, sağında gerçek değerden büyük bir sonuç verir.
:::

Bununla ilgili bir hata da $\log(ab) = \log a \cdot \log b$ yazmaktır. $a = b = 10$ için sol taraf 2, sağ taraf 1'dir. Bir çarpımın logaritması, logaritmaların toplamıdır; genel olarak logaritmaların çarpımına eşit değildir.

## Bir logaritmanın karesi

$(\log x)^2$ ve $\log(x^2)$ ifadeleri farklıdır. Birincisi logaritmanın karesini alır. İkincisi bir karenin logaritmasını alır ve kuvvet kuralı $x > 0$ için $\log(x^2) = 2 \log x$ verir. Birçok kitap $(\log x)^2$ yerine $\log^2 x$ yazar. Biz bu gösterimi kullanmayız, çünkü yanlış okunması kolaydır.

::: pitfall pit:logl-square
“$(\log x)^2 = 2 \log x$.” Bu genel olarak yanlıştır. $x = 1000$ için $(\log x)^2 = 9$ ve $2 \log x = 6$'dır.
:::

İki ifade, $t = \log x$ için $t^2 = 2t$ olduğunda, yani $t = 0$ ya da $t = 2$ olduğunda eşittir. Bu, $x = 1$ ya da $x = 100$ demektir. Bu iki sayının arasında $(\log x)^2 < 2\log x$ olur. $0 < x < 1$ ve $x > 100$ için $(\log x)^2 > 2\log x$ olur. @fig:logl-square iki grafiği gösterir.

::: figure fig:logl-square {fig=s18-logl-square width=0.85}
$y = (\log x)^2$ ve $y = \log(x^2) = 2 \log x$ grafikleri: $x = 1$ yakınında (solda) ve $x = 400$'e kadar (sağda). $x = 1$ ve $x = 100$ noktalarında kesişirler. Bir logaritmanın karesi hiçbir zaman negatif değildir, ama $0 < x < 1$ için $2\log x < 0$ olur.
:::

## İki logaritmanın bölümü

::: pitfall pit:logl-quotient
“$\frac{\log a}{\log b} = \log \frac{a}{b}$” ve “$\frac{\log a}{\log b} = \log a - \log b$.” İkisi de yanlıştır. $a = 100$ ve $b = 10$ için $\frac{\log a}{\log b} = \frac21 = 2$, ama $\log \frac{a}{b} = \log 10 = 1$'dir.
:::

$a > 0$, $b > 0$ ve $b \ne 1$ için $\frac{\log a}{\log b}$ bölümünün de bir anlamı vardır, ama bu başka bir anlamdır: taban değiştirme kuralına göre bu bölüm $\log_b a$'ya eşittir. Yani $\frac{\log 100}{\log 10} = \log_{10} 100 = 2$ ve $\frac{\log 8}{\log 2} = \log_2 8 = 3$'tür. Payda ve paydadaki “log” da sadeleştirilemez: $\frac{\log 8}{\log 2} = 3$'tür, $\frac82 = 4$ değildir.

Tabloda $a > 0$ ve $b > 0$'dır; dördüncü satırda ayrıca $b \ne 1$'dir.

| İfade | Eşittir | Neden |
|:--|:--|:--|
| $\log(ab)$ | $\log a + \log b$ | çarpım kuralı |
| $\log \frac{a}{b}$ | $\log a - \log b$ | bölüm kuralı |
| $\log a^r$ | $r \log a$ | kuvvet kuralı |
| $\frac{\log a}{\log b}$ | $\log_b a$ | taban değiştirme |
| $\log(a + b)$, $(\log a)^2$ | basit bir biçimi yok | yok |

## İşaretler ve tanım kümeleri

Kurallar pozitif sayılar için geçerlidir. Bu koşulu unutursak yanlış ifadeler yazabiliriz. $\log(x^2)$ ifadesi her $x \ne 0$ için tanımlıdır, ama $2 \log x$ yalnızca $x > 0$ için tanımlıdır.

::: proposition prop:logl-abs (Bir karenin logaritması)
$b > 0$, $b \ne 1$ ve $x \ne 0$ bir gerçek sayı olsun. O zaman $\log_b(x^2) = 2 \log_b |x|$ olur.
:::

::: proof
$x^2 = |x|^2$ ve $|x| > 0$ olduğu için kuvvet kuralı $\log_b(x^2) = \log_b |x|^2 = 2 \log_b |x|$ verir.
:::

@fig:logl-abs farkı gösterir. $y = \log(x^2)$ grafiğinin $y$ ekseninin her iki yanında birer tane olmak üzere iki kolu vardır ve $y$ eksenine göre yansıma onu kendisine dönüştürür. $y = 2 \log x$ grafiği ise yalnızca sağ koldur.

::: figure fig:logl-abs {fig=s18-logl-abs width=0.75}
$y = \log(x^2)$ grafiğinin $x < 0$ ve $x > 0$ için iki kolu vardır. $y = 2\log x$ grafiği (kalın) yalnızca sağ koldur. İki fonksiyon $x > 0$ için eşittir, başka hiçbir yerde değil.
:::

Logaritmaları birleştirirken de aynı özen gerekir. $x > 3$ için $\log x + \log(x - 3) = \log\left(x(x - 3)\right)$ olur. Sağ taraf $x < 0$ için de tanımlıdır, sol taraf ise tanımlı değildir. Bu yüzden $\log x + \log(x - 3) = 1$ denklemi ile $\log\left(x(x-3)\right) = 1$ denkleminin çözümleri aynı değildir. İkinci denklem $x^2 - 3x - 10 = 0$ verir, yani $x = 5$ ya da $x = -2$ olur. Birinci denklemi yalnızca $x = 5$ sağlar. Bölüm 9 bu gibi denklemleri çözer ve sonunda tanım kümesini her zaman kontrol eder.

::: check chk:logl-pitfalls
1. $\log 2 + \log 3 = \log 5$ midir? Sağ tarafın doğru biçimini yazın.
2. $(\log 0.01)^2$ ve $\log(0.01^2)$ değerlerini hesaplayın.
3. $\frac{\log 81}{\log 3}$ ve $\log \frac{81}{3}$ değerlerini üç ondalık basamağa kadar hesaplayın. Hangisi doğal sayıdır ve neden?
4. Hangi $x$ değerleri için $\log(x^2) = 2 \log x$ doğrudur?
:::
