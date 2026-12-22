---
title: "İki ıslık"
source: content/C6-signal-processing/06-time-frequency/01-tfrq-opening.md
source_hash: "93fd55b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$ gerçek bir sinyal, $r(t) = f(-t)$ de aynı sinyalin tersten hâli olsun. Bir değişken değişikliği şunu verir:
$$ \hat r(\xi) = \int_{\mathbb{R}} f(-t) \, e^{-2\pi i t \xi} \, dt = \hat f(-\xi) = \overline{\hat f(\xi)} , $$ {#eq:tfrq-reversal}
burada son adım $f$ gerçek olduğu için geçerlidir. Demek ki $|\hat r| = |\hat f|$'dir. Gerçek bir sinyalin ve tersinin her frekansta enerjisi aynıdır ve yalnızca fazlar farklıdır.

Gerçek sayılardan oluşan bir $x[0], \dots, x[N-1]$ kaydı için de aynısı geçerlidir. Ters çevrilmiş $y[n] = x[N - 1 - n]$ kaydının ayrık dönüşümü, $n \to N - 1 - n$ değişken değişikliği gereğince $Y[k] = e^{2\pi i k/N} \, \overline{X[k]}$'dir. $(3, 5, 4, 8, 13, 11, 7, 5)$ blok sinyalinin ve tersi olan $(5, 7, 11, 13, 8, 4, 5, 3)$'ün sekiz modülü aynıdır.

Dönüşüm hiçbir şey yitirmez: bir tersi vardır. Ama notaların zamanlarını bütün değerlerinin fazlarında birlikte saklar ve orada onları okuyamayız. Zamanları görmek için keseriz.

::: example ex:tfrq-pieces (Islığı kesmek)
@fig:tfrq-whistles içindeki yükselen $\cos\big(2\pi (500 t + 500 t^2)\big)$ ıslığını saniyede $8000$ kez örnekleyin. $256$ örneklik, yani $32$ ms'lik parçalar alın. Bir parçanın dönüşümünün, $\frac{8000}{256} = 31.25$ Hz'in her katı için bir değeri vardır. Her parçada Hann penceresiyle (@def:fftp-window) en büyük modül şu frekanslardadır:

| Parçanın ortası | Yükselen ıslık | Alçalan ıslık |
| --- | --- | --- |
| $0.266$ s | $781.25$ Hz | $1218.75$ Hz |
| $0.516$ s | $1031.25$ Hz | $968.75$ Hz |
| $0.766$ s | $1281.25$ Hz | $718.75$ Hz |

Yükselen ıslığın fazının türevi $2\pi (500 + 1000 t)$'dir, dolayısıyla $0.266$ s anındaki frekansı $766$ Hz'dir. Tablo, en çok bir $31.25$ Hz'lik adım kadar hatayla doğrudur.
:::

Bir parça ne kadar uzun olmalıdır? $L$ saniyelik bir parçada bu ıslığın frekansı $1000 L$ Hz kayar, dolayısıyla uzun bir parça birçok notayı karıştırır. Ama $L$ saniyelik bir parça, aralarındaki fark $\frac1L$ Hz'den çok daha küçük olan frekansları birbirinden ayıramaz, dolayısıyla kısa bir parça her notayı bulanıklaştırır. İki etki $1000 L = \frac1L$ için, yani $L = 0.0316$ s ya da $253$ örnek için dengelenir. Sonraki kısım bu kestirimin yerine kesin bir önerme koyar.

::: check chk:tfrq-opening
1. Karmaşık bir $f$ sinyali için $r(t) = f(-t)$ olsun. $|\hat r| = |\hat f|$ hâlâ doğru mudur?
2. Bir kayıt $u$ ve $v$ yarılarından oluşuyor. İkisi de $N$ uzunluğunda olan $(u, v)$ ve $(v, u)$'nun dönüşümleri nasıl farklıdır?
3. Bir ıslık bir saniyede $4000$ Hz yükseliyor. Parçaların hangi uzunluğu iki etkiyi dengeler?
:::
