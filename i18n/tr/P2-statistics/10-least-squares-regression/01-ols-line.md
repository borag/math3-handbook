---
title: Bir doğru uydurmak
source: content/P2-statistics/10-least-squares-regression/01-ols-line.md
source_hash: "665cc843"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bilimdeki birçok soru, bir niceliğin başka bir nicelikle nasıl değiştiğini sorar. Daha ağır bir yük altında bir yay ne kadar uzar? Bir tarlanın verimi gübre miktarıyla ne kadar değişir? En basit cevap bir doğrudur. Bu kısım doğruyu uydurur, doğrunun neden nokta bulutundan daha yatay olduğunu açıklar ve bölümün geri kalanında incelenen modeli yazar.

## En küçük kareler doğrusu

$n$ tane $(x_1, y_1), \dots, (x_n, y_n)$ çiftini gözlüyoruz ve hepsinin yakınından geçen bir $y = a + bx$ doğrusu istiyoruz. Her nokta için $y_i - a - bx_i$ dikey uzaklığı, doğrunun o noktadaki hatasıdır. En küçük kareler yöntemi, hataların karelerinin toplamını olabildiğince küçük yapan $a$ ve $b$ değerlerini seçer:
$$ S(a, b) = \sum_{i=1}^n (y_i - a - bx_i)^2 . $$
A1 bu problemi çözdü (@def:regression-line). $\bar x$ ve $\bar y$ ortalamaları göstersin; ayrıca şunları yazalım:
$$ S_{xx} = \sum_{i=1}^n (x_i - \bar x)^2 , \qquad S_{xy} = \sum_{i=1}^n (x_i - \bar x)(y_i - \bar y) . $$
$x_i$ değerlerinin hepsi eşit değilse $S$'nin tek bir minimumu vardır ve bu minimum şu noktadadır:
$$ \hat b = \frac{S_{xy}}{S_{xx}} , \qquad \hat a = \bar y - \hat b \bar x , $$ {#eq:ols-line}
Bu, @prop:regression-line önermesinden çıkar. Doğru, ortalamalar noktası $(\bar x, \bar y)$'den geçer ve minimumdaki hataların toplamı 0'dır.

::: example ex:ols-spring (Yay)
Canan bir yaya 1 ile 5 kg arasında yükler asar ve yayın ne kadar uzadığını santimetre cinsinden ölçer:

| yük $x$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| uzama $y$ | 2 | 3 | 5 | 4 | 6 |

Burada $\bar x = 3$, $\bar y = 4$, $S_{xx} = 4 + 1 + 0 + 1 + 4 = 10$ ve $S_{xy} = (-2)(-2) + (-1)(-1) + 0 + 0 + 2 \cdot 2 = 9$ olur. Böylece $\hat b = 0.9$ ve $\hat a = 4 - 0.9 \cdot 3 = 1.3$ bulunur. Doğru $y = 1.3 + 0.9x$ doğrusudur: her kilogram yayı yaklaşık 0.9 cm uzatır. Doğrunun beş noktadaki hataları $-0.2, -0.1, 1.0, -0.9, 0.2$'dir ve karelerinin toplamı $1.9$'dur.
:::

@fig:ols-residuals her hata karesini bir karenin alanı olarak çiziyor. $y = 1 + x$ doğrusu beş noktanın üçünden geçer ama karelerinin toplam alanı 2'dir ve bu, $1.9$'dan büyüktür. Birçok noktaya tam isabet eden bir doğru, en küçük kareler anlamında yine de daha kötü olabilir.

::: figure fig:ols-residuals {fig=p2-ols-residuals width=0.8}
Yayın beş noktası ve iki doğru. Her dikey doğru parçası doğrunun o noktadaki hatasıdır ve üzerindeki karenin alanı hatanın karesine eşittir. (a) Toplam alanı $1.9$ olan en küçük kareler doğrusu. (b) Toplam alanı 2 olan $y = 1 + x$ doğrusu.
:::

## Korelasyon ve regresyon etkisi

$s_x$ ve $s_y$, $x$ ve $y$ değerlerinin standart sapmaları, $r$ de aralarındaki korelasyon olsun. O zaman $S_{xy} = r\sqrt{S_{xx}S_{yy}}$ olur, bu yüzden @eq:ols-line içindeki eğim şudur:
$$ \hat b = r \, \frac{s_y}{s_x} . $$
Doğruyu standart birimlerle yazın: $u = \frac{x - \bar x}{s_x}$ ve $v = \frac{y - \bar y}{s_y}$. Doğru $v = ru$ biçimine gelir. $x$'te ortalamanın bir standart sapma üstünde olan bir noktanın öngörülen $y$ değeri, $y$'de ortalamanın yalnızca $r$ standart sapma üstündedir. $|r| \le 1$ olduğundan öngörü, standart birimlerle, ortalamaya her zaman, başladığımız değerden daha yakındır. Bu, regresyon etkisidir ve yönteme adını veren şeydir.

Eğimi $\frac{s_y}{s_x}$ olan standart sapma doğrusu (SS doğrusu) $v = u$, iki standart sapma eşit olduğunda bulutun uzun eksenini izler. @fig:ols-opening içindeki kesikli çizgi budur. Resmin sağındaki uzun boylu babalar için oğulların çoğu SS doğrusunun altında kalır, çünkü onların ortalama boyu daha kısadır. En küçük kareler doğrusu bu ortalamalardan geçer. Galton'un verilerinde çocukların ortalamadan sapması, ortalama olarak, anne babalarının sapmasının üçte ikisiydi [@galton1886].

::: pitfall pit:ols-regression-fallacy (Regresyon etkisi bir neden değildir)
Tom 200 öğrenciye bir sınav yapar ve puanı en düşük 20 öğrenciye özel ders verir. İkinci sınavda bu öğrencilerin ortalama puanı yükselir. Bu, özel dersin işe yaradığını ispatlamaz. Bir puan kısmen beceri, kısmen şanstır. İlk sınavın en düşük puanları arasında şansı kötü giden birçok öğrenci vardır ve bu öğrenciler hiçbir yardım almadan da ikinci sınavda daha iyi yapacaktır. Adil bir çalışma için, özel ders verilmeyen ve rastgele seçilmiş bir düşük puanlılar grubu gerekir.
:::

## Model

Şimdiye kadar doğru, verilerin bir özetidir. Uydurulan eğimin gerçek değerden ne kadar uzak olabileceğini sormak için verilere bir model gerekir. Basit doğrusal regresyon modeli şunu söyler:
$$ Y_i = \beta_0 + \beta_1 x_i + \varepsilon_i , \qquad i = 1, \dots, n , $$
Burada $\beta_0$ ve $\beta_1$ bilinmeyen sayılardır, $x_i$ değerleri bilinen sayılardır ve $\varepsilon_i$ hataları rastgeledir: ortalamaları 0'dır, varyansları aynı $\sigma^2$'dir ve aralarında korelasyon yoktur. $y = \beta_0 + \beta_1 x$ doğrusu gerçek doğrudur ve her $x$ için $Y$'nin ortalamasını verir. @eq:ols-line içindeki uydurulan $\hat\beta_0 + \hat\beta_1 x$ doğrusu onun bir kestirimidir.

Model $x_i$ değerlerini sabit sayar. Canan'ın deneyinde yükleri o seçti, bu yüzden bu doğaldır. $x_i$ değerleri babaların boyları gibi rastgele olduğunda modeli, gözlenen $x_i$ verildiğinde $Y$'nin dağılımı için kullanırız. Bu bölümün bütün sonuçları o zaman $x_1, \dots, x_n$ verildiğinde geçerlidir.

Hatalar üzerindeki üç koşulun ağırlığı farklıdır. Ortalamanın 0 olması, gerçek ilişkinin bir doğru olduğunu söyler. Eşit varyanslar ve korelasyonsuzluk, en küçük kareler kestiricisini iyi bir seçim yapar ve @sec:ols-moments içindeki basit formülleri verir. @sec:ols-inference dördüncü bir koşul olarak normal hataları ekler ve kesin aralıklar elde eder.

::: example ex:ols-spring-model (Model yay hakkında ne söylüyor)
Yay için model, $x$ kg yük altındaki ortalama uzamanın $\beta_0 + \beta_1 x$ olduğunu ve okumaların bu ortalama etrafında her yükte aynı yayılımla dağıldığını söyler. Hooke yasası $\beta_0 = 0$ öngörür. Uydurulan $\hat\beta_0 = 1.3$, 0 değildir. Beş okumayla bu gerçek bir fark mı, yoksa rastlantı mı? @ex:ols-spring-interval bunu bir aralıkla cevaplar.
:::

::: check chk:ols-line
1. $(0, 1)$, $(1, 3)$ ve $(2, 2)$ noktaları veriliyor. En küçük kareler doğrusunu bulun.
2. Babaların ve oğulların boylarında $r = 0.5$ ve standart sapmalar eşittir. Bir baba, babaların ortalamasından 14 cm uzundur. Oğlunun öngörülen boyu, oğulların ortalamasına göre nedir?
3. $y$'nin $x$ üzerine en küçük kareler doğrusu neden $(\bar x, \bar y)$'den geçer?
:::
