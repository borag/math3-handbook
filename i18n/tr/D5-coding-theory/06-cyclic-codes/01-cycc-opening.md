---
title: "Döndürme altında kapalı kodlar"
source: content/D5-coding-theory/06-cyclic-codes/01-cycc-opening.md
source_hash: "8292196f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

A1'deki Hamming kodunun denetim matrisinin sütunları, iki tabanında yazılmış 1'den 7'ye kadar olan sayılardır (@eq:hamming-matrix). Bu sırada $1110000$ bir kod kelimesidir, çünkü eldesiz toplamada $1 + 2 = 3$'tür. Kaydırılmış $0111000$ kelimesi ise kod kelimesi değildir. Sütunların daha iyi bir sırası bir cisimden gelir.

::: example ex:cycc-seven (Kuvvetlerin sırasıyla Hamming kodu)
$\alpha \in \mathbb{F}_8$ ve $\alpha^3 = \alpha + 1$ olsun. $a + b\alpha + c\alpha^2$ elemanını $(a, b, c)$ sütunu olarak yazın. $\alpha^0, \dots, \alpha^6$ kuvvetleri sıfırdan farklı yedi sütundur ve sayı olarak $1, 2, 4, 3, 6, 7, 5$'tir. Demek ki sütunların bu sırası denk bir kod verir (@def:lcod-equivalent); denetim matrisi şudur:
$$ H = \begin{bmatrix} 1 & 0 & 0 & 1 & 0 & 1 & 1 \\ 0 & 1 & 0 & 1 & 1 & 1 & 0 \\ 0 & 0 & 1 & 0 & 1 & 1 & 1 \end{bmatrix} . $$ {#eq:cycc-seven-h}
Bir $(c_0, \dots, c_6)$ kelimesi ancak ve ancak $c_0 + c_1 \alpha + \dots + c_6 \alpha^6 = 0$ ise bir kod kelimesidir. Bu eşitliği $\alpha$ ile çarpın ve $\alpha^7 = 1$ eşitliğini kullanın. $c_6 + c_0 \alpha + \dots + c_5 \alpha^6 = 0$ elde ederiz. Demek ki döndürülmüş $(c_6, c_0, \dots, c_5)$ kelimesi de bir kod kelimesidir.
:::

Bu bölümde konumların numaraları $0, 1, \dots, n - 1$'dir ve onları $n$ modülünde okuruz.

::: definition def:cycc-cyclic (Devirli kod)
$C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan doğrusal bir kod olsun. Her $(c_0, c_1, \dots, c_{n-1})$ kod kelimesi için kaydırılmış $(c_{n-1}, c_0, \dots, c_{n-2})$ kelimesi de bir kod kelimesi olduğunda $C$'ye **devirli kod** (cyclic code) denir.
:::

::: lean def:cycc-cyclic
:::

::: example ex:cycc-first (Devirli olan ve olmayan kodlar)
1. $\{0\}$ ve $\mathbb{F}_q^n$ kodları devirlidir. Tekrar kodu ve $c_0 + \dots + c_{n-1} = 0$ olan bütün kelimelerin kodu da devirlidir. $q = 2$ için bu sonuncusu çift ağırlık kodudur.
2. @ex:cycc-seven örneğindeki kod devirlidir, ama A1'deki sırayla Hamming kodu devirli değildir. Demek ki bu özellik konumların sırasına bağlıdır.
3. $n = 1$ için kaydırma hiçbir şeyi değiştirmez, dolayısıyla uzunluğu 1 olan iki doğrusal kodun ikisi de devirlidir.
4. $\{000, 110\}$ kodu doğrusaldır ve devirli değildir.
:::

## Polinom olarak kelimeler

$c = (c_0, \dots, c_{n-1})$ kelimesini $\mathbb{F}_q[x]$'te $c(x) = c_0 + c_1 x + \dots + c_{n-1} x^{n-1}$ polinomu olarak yazarız. Bir harfin konumu artık bir üsttür. $x^n$ 1 sayılırsa, $x \, c(x) = c_0 x + \dots + c_{n-2} x^{n-1} + c_{n-1} x^n$ çarpımı kaydırılmış kelimedir. Bu yüzden $R_n = \mathbb{F}_q[x]/(x^n - 1)$ bölüm halkasında hesap yaparız.

@thm:pring-division gereğince $R_n$'deki her sınıf, 0 olan ya da derecesi $n$'den küçük olan tek bir polinom içerir. Demek ki $R_n$'nin elemanları uzunluğu $n$ olan kelimelerdir ve bir $c$ kelimesi, onun $c(x)$ polinomu ve bu polinomun $R_n$'deki sınıfı arasında ayrım yapmayız. Çarpım, @prop:ffc-convolution önermesindeki evrişimdir.

$R_n$'de $x \, c(x)$ kelimesi $c$'nin kaydırılmışıdır, çünkü
$$ x \, c(x) - c_{n-1} (x^n - 1) = c_{n-1} + c_0 x + \dots + c_{n-2} x^{n-1} . $$ {#eq:cycc-shift}

::: example ex:cycc-product (Halkada bir çarpım)
$q = 2$ ve $n = 7$ olsun. $1101000$ kelimesi $c(x) = 1 + x + x^3$'tür. O zaman $x^4 c(x) = x^4 + x^5 + x^7 = 1 + x^4 + x^5$'tir ve bu, $1000110$ kelimesidir.
:::

::: check chk:cycc-opening
1. İkili $\{0000, 1010, 0101, 1111\}$ kodu devirli midir? $\{0000, 1100, 0011, 1111\}$ kodu devirli midir?
2. $q = 3$ ve $n = 4$ olsun. $x^3 (1 + 2x)$, $R_4$'te hangi kelimedir?
3. Uzunluğu $n$ olan devirli bir kod, ağırlığı 1 olan bir kelime içeriyor. Bu hangi koddur?
:::
