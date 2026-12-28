---
title: "Tanım kümesini aramak"
source: content/S24-precalculus/02-new-from-old/05-nfo-domain-hunt.md
source_hash: "a1ceac9a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok parçadan oluşan bir formül, yalnızca her parçanın tanımlı olduğu yerde tanımlıdır. S17 bu kümeye [[natural-domain|en geniş tanım kümesi]] demişti. Bu kısım onu bulmak için adım adım bir yöntem verir.

## Üç koşul

On iki temel fonksiyon arasında yalnızca üçü girdiye sınır koyar: $\frac{1}{x}$ fonksiyonu, karekök ve logaritma. Diğer dokuzu her sayıyı kabul eder. Bu yüzden bir formülün her parçası için bir koşul yazarız.

1. $\frac{p}{q}$ kesri için $q \neq 0$ gerekir.
2. $\sqrt{u}$ ya da $\sqrt[4]{u}$ gibi çift dereceli bir kök için $u \ge 0$ gerekir.
3. $\ln u$ logaritması için $u > 0$ gerekir.

Tanım kümesi, bütün koşulları birlikte sağlayan sayıların kümesidir. Her koşul $x$ cinsinden bir denklem ya da eşitsizliktir ve S17'deki işaret tabloları bunları çözer. Cevap, birkaç [[interval-of-numbers|aralığın]] ortak kısmıdır.

::: example ex:nfo-milestone-domain (Doğrusal bir ifadeye bölünen logaritma)
Şu fonksiyonun tanım kümesini bulun:
$$ f(x) = \frac{\ln (4 - x^2)}{x - 1}. $$
Logaritma için $4 - x^2 > 0$ gerekir, yani $x^2 < 4$, ya da $-2 < x < 2$. Kesir için $x - 1 \neq 0$ gerekir, yani $x \neq 1$. İkisi birlikte $x \neq 1$ olmak üzere $-2 < x < 2$ verir: $(-2, 1)$ ve $(1, 2)$ açık aralıkları. @fig:nfo-domain iki koşulu ve ortak kısımlarını sayı doğruları üzerinde çiziyor.
:::

::: figure fig:nfo-domain {fig=s24-nfo-domain width=0.85}
$\frac{\ln (4 - x^2)}{x - 1}$ fonksiyonunun tanım kümesi sayı doğruları üzerinde. Üstte: logaritma için $-2 < x < 2$ gerekir. Ortada: kesir için $x \neq 1$ gerekir. Altta: ikisi birlikte, $-2$ ile 1 arasındaki ve 1 ile 2 arasındaki açık aralıklar. Boş daireler dışarıda kalan sayıları gösterir.
:::

::: example ex:nfo-root-fraction (Bir kesrin kökü)
$g(x) = \sqrt{\frac{x - 1}{x + 2}}$ fonksiyonunun tanım kümesini bulun. Kesir için $x \neq -2$ gerekir, kök için de $\frac{x - 1}{x + 2} \ge 0$ gerekir. $-2$ ve 1 sayılarıyla yapılan bir işaret tablosu şunu verir:
$$ \begin{array}{c|ccc} & x < -2 & -2 < x < 1 & x > 1 \\ \hline x - 1 & - & - & + \\ x + 2 & - & + & + \\ \hline \frac{x - 1}{x + 2} & + & - & + \end{array} $$
Bölüm $x = 1$ için 0 olur ve bir kökün içinde 0 olabilir. O hâlde tanım kümesi $x < -2$ ya da $x \ge 1$ olur.
:::

::: example ex:nfo-more-domains (Başka tanım kümeleri)
1. $\frac{1}{e^x - 1}$ için $e^x \neq 1$ gerekir, yani $x \neq 0$.
2. $\sqrt{\ln x}$ için logaritma yüzünden $x > 0$, kök yüzünden $\ln x \ge 0$ gerekir, yani $x \ge 1$.
3. $\ln (x^2 - 5x + 6)$ için $(x - 2)(x - 3) > 0$ gerekir, yani $x < 2$ ya da $x > 3$.
4. $\frac{\sqrt{x + 3}}{\ln x}$ için kök yüzünden $x \ge -3$, logaritma yüzünden $x > 0$ ve $\ln x \neq 0$, yani $x \neq 1$ gerekir. Birlikte: $x \neq 1$ olmak üzere $x > 0$.
:::

## Önce sadeleştirmeyin

Tanım kümesi, formülün yazıldığı hâlinin bir özelliğidir. Yalnızca bazı $x$ değerleri için geçerli olan bir işlem, tanım kümesini değiştirebilir.

::: pitfall pit:nfo-log-square (Sadeleştirmek tanım kümesini değiştirebilir)
Logaritma kuralları $\ln (x^2) = 2 \ln x$ verir, ama yalnızca $x > 0$ için. Sol taraf her $x \neq 0$ için tanımlıdır, sağ taraf yalnızca $x > 0$ için. Aynı biçimde $\ln (x(x - 1)) = \ln x + \ln (x - 1)$ eşitliği $x > 1$ için geçerlidir, ama sol taraf $x < 0$ için de tanımlıdır. Tanım kümesini formül verildiği hâliyle bulun ve sadeleştirmeyi ancak ondan sonra, bu tanım kümesi üzerinde yapın.
:::

::: example ex:nfo-solve-domain (Tanım kümesi kontrolü bir denklemi kurtarır)
$\ln x + \ln (x - 2) = \ln 3$ denklemini çözün. Tanım kümesi için $x > 0$ ve $x > 2$ gerekir, yani $x > 2$. Bu tanım kümesinde sol taraf $\ln (x(x - 2))$ olur, bu yüzden $x(x - 2) = 3$, yani $x^2 - 2x - 3 = 0$ olur ve kökler 3 ile $-1$'dir. Yalnızca $x = 3$ tanım kümesindedir, bu yüzden tek çözüm odur. $-1$ kökü $\ln (x(x - 2)) = \ln 3$ denklemini sağlar, ama sorulan denklemi sağlamaz.
:::

## Bir grafik nerede bulunabilir

Tanım kümesi bize grafiği nerede arayacağımızı söyler. $f(x) = \frac{\ln (4 - x^2)}{x - 1}$ için grafiğin tamamı $x = -2$ ve $x = 2$ doğrularının arasında kalır. $x = 0$ için değer $\frac{\ln 4}{-1} \approx -1.39$'dur. $\ln (4 - x^2)$ payı, $4 - x^2 = 1$ olan $x = \pm \sqrt{3}$ noktalarında 0 olur ve bunlar $f$'nin sıfırlarıdır. $x = 1$ yakınında pay $\ln 3 \neq 0$ olur ve payda küçüktür, bu yüzden $x = 1$ bir düşey asimptottur. $x = \pm 2$ yakınında pay sınırsız olarak azalır. Böylece tanım kümesini aramak birkaç satırda kabaca bir çizimin büyük kısmını verir ve Bölüm 12 bu tür çizimleri tamamlar.

::: check chk:nfo-domain-hunt
1. $\sqrt{9 - x^2} + \ln x$ fonksiyonunun tanım kümesini bulun.
2. $\frac{1}{\sqrt{x^2 - x - 6}}$ fonksiyonunun tanım kümesini bulun.
3. $0 < x < 4\pi$ aralığında $\ln (\sin x)$ fonksiyonunun tanım kümesini bulun.
4. $\ln \left(\frac{x}{x - 1}\right)$ ve $\ln x - \ln (x - 1)$ aynı fonksiyon mudur? Tanım kümelerini karşılaştırın.
:::
