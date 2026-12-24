---
title: Kesirlerle saymak
source: content/S5-fractions/02-number-line/02-counting-on-the-line.md
source_hash: "5c4b55c0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sayı doğrusunda adım adım sayarız. S1'de her adım 1 idi. Şimdi bir adım bir kesir olabilir. @fig:line-count-steps içindeki resme bakın. Birim aralık 5 eşit adıma bölünmüş. Her adım $\frac{1}{5}$ uzunluğundadır. Bir kurbağa 0'dan başlar ve 3 adım atar.

::: figure fig:line-count-steps {fig=s5-line-count-steps width=0.95}
0'dan 1'e kadar beşte birlerle bölünmüş sayı doğrusu. $\frac{1}{5}$ uzunluğundaki üç adım, 0'dan $\frac{3}{5}$ noktasına götürür.
:::

Adımları sayarız: beşte bir, beşte iki, beşte üç. Kurbağa $\frac{3}{5}$ noktasına iner. Payda olan 5, her adımın büyüklüğünü söyler. Pay olan 3, kurbağanın kaç adım attığını söyler.

::: proposition prop:line-steps (Kesir bir noktadır)
Her adım $\frac{1}{n}$ uzunluğunda olduğunda, $\frac{k}{n}$ kesri sayı doğrusunda 0'ın $k$ adım sağındaki noktadır. Örneğin $\frac{3}{5}$, 0'dan $\frac{1}{5}$ uzunluğunda 3 adım uzaktadır.
:::

::: proof (Neden işe yarar)
Birim aralığı $n$ eşit adıma bölün. Her adım, bütünün $n$ eşit parçasından biridir, bu yüzden $\frac{1}{n}$ uzunluğundadır. Şimdi @fig:line-count-steps içinde kurbağanın yaptığı gibi, 0'dan başlayarak bu adımlardan $k$ tanesini atın. $\frac{1}{n}$ büyüklüğünde $k$ parçayı kaplarsınız. Bu da Bölüm 1'deki $\frac{k}{n}$ kesridir. Demek ki durduğunuz nokta $\frac{k}{n}$ noktasıdır.
:::

::: pitfall pit:line-ticks-not-steps (İşaretleri değil, adımları sayın)
@fig:line-count-steps içinde, 0'daki işareti de sayarsanız $\frac{3}{5}$ noktası dördüncü işaretteymiş gibi görünür. Bazı okurlar işaretleri sayar ve $\frac{3}{5}$ noktasını bir işaret fazla ileriye koyar. Adımları 0'dan başlayarak sayın. Her adım, kurbağanın bir sıçramasıdır.
:::

## 1'i geçmek

Kurbağanın 1'de durması gerekmez. @fig:line-quarters-past-one içindeki resme bakın. Doğru 0'dan 2'ye gidiyor. Her adım $\frac{1}{4}$ uzunluğundadır ve her işaretin altında kendi kesri yazılıdır.

::: figure fig:line-quarters-past-one {fig=s5-line-quarters-past-one width=0.95}
0'dan 2'ye kadar dörtte birlerle bölünmüş sayı doğrusu. $\frac{1}{4}$ uzunluğundaki altı adım, 0'dan 1'i geçerek $\frac{6}{4}$ noktasına götürür.
:::

Kurbağayla birlikte sayın: dörtte bir, dörtte iki, dörtte üç, dörtte dört. Dörtte dört, 1'dedir. Sonra kurbağa devam eder: dörtte beş, dörtte altı. Yani $\frac{5}{4}$ ve $\frac{6}{4}$, 1'in sağındaki noktalardır. Bunlar bir bütünden fazladır.

Bir kesrin payı paydasından büyük olabilir. O zaman kesir 1'den büyüktür. Bir pizzanın dörtte birlerini düşünün: 6 tane dörtte birle bir bütün pizzanız ve 2 tane dörtte biriniz daha olur.

::: example ex:line-count-thirds (Üçte birlerle sayın)
0'dan başlayarak üçte bir adımlarla sayın ve 2'de durun. Adımlar $\frac{1}{3}$, $\frac{2}{3}$, $\frac{3}{3}$, $\frac{4}{3}$, $\frac{5}{3}$, $\frac{6}{3}$ olur. 3 adımdan sonra 1'desiniz. 6 adımdan sonra 2'desiniz. Yani 0'dan 2'ye gitmek için üçte bir uzunluğunda 6 adım gerekir.
:::

::: example ex:line-which-first (Hangisi önce gelir?)
Sayı doğrusunda 0'dan başlayınca hangi nokta önce gelir: $\frac{7}{8}$ mi, $\frac{5}{8}$ mi? İki nokta da $\frac{1}{8}$ adımlarını kullanır. $\frac{5}{8}$ noktası 0'dan 5 adım uzaktadır, $\frac{7}{8}$ ise 0'dan 7 adım uzaktadır. Adım sayısı az olan nokta 0'a daha yakındır, bu yüzden $\frac{5}{8}$ önce gelir. O daha küçük sayıdır. Bölüm 4'te kesirleri bu yolla karşılaştıracaksınız.
:::

::: check chk:line-counting
1. Her adım $\frac{1}{6}$. $\frac{5}{6}$ noktası 0'dan kaç adım uzaktadır?
2. $\frac{3}{4}$'ten başlayarak dörtte birlerle sayın. Sonraki üç kesri yazın.
3. $\frac{7}{4}$, sayı doğrusunda 1'in solunda mıdır, sağında mıdır?
:::
