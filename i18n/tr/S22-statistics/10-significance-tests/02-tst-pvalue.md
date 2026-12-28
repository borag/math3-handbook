---
title: "p-değeri"
source: content/S22-statistics/10-significance-tests/02-tst-pvalue.md
source_hash: "aa8a9092"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tadımcı 4 fincanın hepsini buldu. Rastgele seçen bir kişi bunu $\frac{1}{70}$ olasılıkla yapar. Bu olasılık, her testin kullandığı kanıt ölçüsüdür. Bunun bir adı var.

## Tanım

::: definition def:tst-pvalue (p-değeri)
$H_0$'ın doğru olduğunu varsayın. Verinin **p-değeri**, $H_0$ altında hesaplanan ve test istatistiğinin gözlediğimiz değer kadar ya da ondan daha uç bir değer alma olasılığıdır. “Uç”, $H_0$'ın öngördüğünden $H_a$ yönünde uzak demektir.
:::

Küçük bir p-değeri, $H_0$ doğru olsaydı verinin nadir görüleceği anlamına gelir. Bu yüzden veri, $H_0$'a karşı kanıttır. Büyük bir p-değeri, bizimkine benzer sonuçların $H_0$ altında sık görüldüğü anlamına gelir. Bu durumda veri, ondan kuşku duymak için bir neden vermez.

İşte bir p-değerinin doğru okunuşu, tek cümlede.

> p-değeri, sıfır hipotezi doğruysa bizimki kadar ya da ondan daha uç bir sonuç elde etme olasılığıdır.

Devam etmeden önce bu cümleyi kendi sözlerinizle bir sınıf arkadaşınıza söyleyin. Sonra sizin cümlenizde iki parçanın hâlâ bulunduğunu kontrol edin: “bizimki kadar ya da ondan daha uç” ve “sıfır hipotezi doğruysa”. Yanlış okunuşların çoğu ikinci parçayı kaybeder.

::: example ex:tst-tea-three (Dört fincandan üçü)
Tadımcının önce sütün konduğu 4 fincandan yalnızca 3'ünü bulduğunu varsayın. 3 kadar ya da ondan daha uç sonuçlar 3 ve 4'tür. @prop:tst-tea önermesine göre p-değeri şudur:
$$ \frac{16}{70} + \frac{1}{70} = \frac{17}{70} \approx 0.243 . $$
Rastgele seçen bir kişi yaklaşık dört denemede bir bu kadar iyi bir sonuç alır. Demek ki 4 fincandan 3'ü, yeteneğin zayıf bir kanıtıdır. 4 fincanın hepsi bulunduğunda p-değeri $\frac{1}{70} \approx 0.014$ olur ve bu çok daha güçlü bir kanıttır.
:::

## Anlamlılık düzeyi

p-değeri ne kadar küçük olmalı? Burada bir doğa yasası yoktur. Yaygın bir tercih, çizgiyi önceden belirlemektir.

::: definition def:tst-level (Anlamlılık düzeyi)
Bir testin **anlamlılık düzeyi** $\alpha$, veriyi görmeden önce belirlenen, 0.05 ya da 0.01 gibi bir sayıdır. Bir sonucun p-değeri $\alpha$'dan küçükse sonuç, $\alpha$ düzeyinde **istatistiksel olarak anlamlı**dır. O zaman $H_0$'ı reddederiz. Aksi hâlde $H_0$'ı reddetmeyiz.
:::

$\alpha = 0.05$ ile, 4 fincanın hepsinin bulunduğu çay testi anlamlıdır, çünkü $0.014 < 0.05$ olur. 3 fincan bulunduğunda anlamlı değildir, çünkü $0.243 > 0.05$ olur. 8 fincanla %5 düzeyinde anlamlı başka bir sonuç yoktur: 4'ten sonraki en küçük p-değeri 0.243'tür.

0.05 düzeyi, 20'de 1'i uygun bir sınır olarak adlandıran Ronald Fisher'dan gelir (Notlar'a bakın). Bu bir alışkanlıktır, bir teorem değildir. Daha güçlü kanıt isteyen bir çalışma, 0.01 gibi daha küçük bir düzey kullanır.

::: example ex:tst-arbuthnot (Londra'da erkek ve kız çocuklar)
1710'da John Arbuthnot, Londra'da 1629'dan 1710'a kadar 82 yıl boyunca kayda geçen doğumlara baktı. 82 yılın her birinde kızlardan fazla erkek çocuk doğmuştu. $H_0$ olarak, her yıl erkek çocukların ve kız çocukların fazla olmasının eşit olasılıklı, yani $\frac12$ olduğunu ve yılların bağımsız olduğunu alın. $H_0$ altında, erkek çocukların 82 yılın hepsinde fazla olma olasılığı şudur:
$$ \left(\frac12\right)^{82} \approx 2.07 \times 10^{-25} . $$
Bu, p-değeridir, çünkü “her yıl erkek çocuklar” sonucundan daha uç bir sonuç yoktur. Bu, yaklaşık $4.8 \times 10^{24}$'te 1'dir. Arbuthnot, bir çocuğun cinsiyetini şansın belirlemediği sonucuna vardı. Bugünkü sözlerle: $H_0$ her olağan düzeyde reddedilir ve bir erkek çocuk olasılığı $\frac12$ değildir.
:::

## p-değeri ne değildir

::: pitfall
0.03'lük bir p-değeri, $H_0$'ın doğru olma olasılığının %3 olduğu anlamına gelmez. p-değeri, $H_0$'ın doğru olduğu varsayımıyla hesaplanır, bu yüzden $H_0$'ın doğru olma olasılığı olamaz. Bu, $H_0$ verilmişken verinin olasılığıdır; veri verilmişken $H_0$'ın olasılığı değildir. S21'de bunlar $P(A \mid B)$ ve $P(B \mid A)$'dır ve birbirinden çok farklı olabilirler. Bölüm 11 bunu bir tıbbi testle gösterir.
:::

::: pitfall
Büyük bir p-değeri $H_0$'ı ispatlamaz. Yalnızca verinin ona karşı kanıt vermediğini söyler. 4 fincandan 3'ünü bulan bir tadımcının gerçek bir yeteneği olabilir; 8 fincan bunu göstermek için çok azdır. “Anlamlı değil”, “gösterilmedi” demektir, “yanlış olduğu gösterildi” demek değildir.
:::

::: check chk:tst-pvalue
1. Bir çalışma $p = 0.002$ bildiriyor. Bu sayının ne anlama geldiğini tek cümleyle söyleyin.
2. $\alpha = 0.01$ düzeyinde, 4 fincanın hepsinin bulunduğu çay testi anlamlı mıdır?
3. Bir öğrenci şöyle diyor: “p-değeri 0.04, yani $H_a$'nın doğru olma olasılığı %96.” Burada ne yanlış?
:::
