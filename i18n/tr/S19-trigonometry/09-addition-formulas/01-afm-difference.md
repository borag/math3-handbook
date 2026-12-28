---
title: İki açının farkının kosinüsü
source: content/S19-trigonometry/09-addition-formulas/01-afm-difference.md
source_hash: "2e177b27"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$a = 90^\circ$ ve $b = 30^\circ$ açılarını alın. O zaman $\cos(a - b) = \cos 60^\circ = \frac12$ olur. Ama $\cos 90^\circ - \cos 30^\circ = 0 - \frac{\sqrt3}{2}$ negatiftir. Demek ki bir farkın kosinüsü, kosinüslerin farkı değildir. Bu kısımda gerçek kuralı bulacağız.

## Aynı uzunlukta iki kiriş

$a$ ve $b$ herhangi iki açı olsun. Birim çember üzerinde $a$ açısının noktası $P = (\cos a, \sin a)$, $b$ açısının noktası $Q = (\cos b, \sin b)$'dir. $PQ$ kirişi bu iki noktayı birleştirir. Kirişin uzunluğu yalnızca $OP$ ve $OQ$ ışınları arasındaki $a - b$ açısına bağlıdır, iki noktanın çember üzerinde nerede olduğuna bağlı değildir. @fig:afm-chords içindeki resim bu fikri gösterir.

::: figure fig:afm-chords {fig=s19-afm-chords width=1}
(a) $a$ açısının $P$ noktası ve $b$ açısının $Q$ noktası, bir de $PQ$ kirişi. (b) $O$ etrafında $-b$ kadar dönme, $Q$'yu $A = (1, 0)$ noktasına, $P$'yi de $a - b$ açısının $P'$ noktasına götürür. İki kirişin uzunluğu aynıdır.
:::

Bütün şekli $O$ orijini etrafında $-b$ açısı kadar döndürün. Bölüm 5'e göre bu dönme, $b$ açısının noktasını $b - b = 0$ açısının noktasına, yani $A = (1, 0)$ noktasına götürür. $a$ açısının noktasını da $a - b$ açısının noktasına, yani $P' = \left(\cos(a - b), \sin(a - b)\right)$ noktasına götürür. Dönme bir izometridir, bu yüzden uzaklıkları korur (@def:mov-rigid). Böylece $PQ$ kirişi ile $P'A$ kirişi aynı uzunluktadır.

::: theorem thm:afm-cos-difference (Farkın kosinüsü)
Bütün $a$ ve $b$ açıları için şu eşitlik geçerlidir:
$$ \cos(a - b) = \cos a \cos b + \sin a \sin b . $$ {#eq:afm-cos-difference}
:::

::: proof
$PQ^2$ ve $P'A^2$ değerlerini @eq:pyt-distance uzaklık formülüyle hesaplarız. Önce şunu buluruz:
$$ PQ^2 = (\cos a - \cos b)^2 + (\sin a - \sin b)^2 . $$
İki kareyi açın:
$$ PQ^2 = \cos^2 a + \sin^2 a + \cos^2 b + \sin^2 b - 2\cos a \cos b - 2\sin a \sin b . $$
Bölüm 8'e göre $\cos^2 a + \sin^2 a = 1$ ve $\cos^2 b + \sin^2 b = 1$'dir. Böylece şunu elde ederiz:
$$ PQ^2 = 2 - 2(\cos a \cos b + \sin a \sin b) . $$
Aynı biçimde, $c = a - b$ için şunu buluruz:
$$ P'A^2 = (\cos c - 1)^2 + (\sin c - 0)^2 = \cos^2 c + \sin^2 c - 2\cos c + 1 = 2 - 2\cos c . $$
İki kirişin uzunluğu aynıdır, bu yüzden $PQ^2 = P'A^2$ olur. Buradan $2 - 2(\cos a \cos b + \sin a \sin b) = 2 - 2\cos(a - b)$ bulunur. İki taraftan 2 çıkarın ve $-2$'ye bölün.
:::

İspat, $a$ ve $b$ açılarının hangi bölgede olduğuna bakmaz ve $a > b$ olmasını gerektirmez. Dönme ve uzaklık formülü açıların büyüklüğüne bakmadığı için formül, derece ya da radyan cinsinden her açı için geçerlidir. $P = Q$ ise iki kirişin uzunluğu da 0'dır ve formül $\cos 0 = \cos^2 a + \sin^2 a = 1$ eşitliğini verir. Bu doğrudur.

## İlk kullanımlar

::: example ex:afm-cos-15 ($15^\circ$'nin kosinüsü)
$15^\circ = 45^\circ - 30^\circ$ olduğu için @thm:afm-cos-difference şunu verir:
$$ \cos 15^\circ = \cos 45^\circ \cos 30^\circ + \sin 45^\circ \sin 30^\circ = \frac{\sqrt2}{2} \cdot \frac{\sqrt3}{2} + \frac{\sqrt2}{2} \cdot \frac12 = \frac{\sqrt6 + \sqrt2}{4} . $$
Derece kipindeki bir hesap makinesi $\cos 15^\circ \approx 0.9659$ verir ve $\frac{\sqrt6 + \sqrt2}{4} \approx \frac{2.4495 + 1.4142}{4} \approx 0.9659$ olur.
:::

Formül, Bölüm 5'teki simetrileri de geri verir. $(1, 0)$ ve $(0, 1)$ noktalarından gelen $\cos 0 = 1$, $\sin 0 = 0$, $\cos\frac{\pi}{2} = 0$ ve $\sin\frac{\pi}{2} = 1$ değerlerini kullanırız.

::: proposition prop:afm-even-complement (Formülden iki simetri)
Her $x$ açısı için:

(a) $\cos(-x) = \cos x$;

(b) $\cos\left(\frac{\pi}{2} - x\right) = \sin x$ ve $\sin\left(\frac{\pi}{2} - x\right) = \cos x$.
:::

::: proof
(a) @eq:afm-cos-difference içinde $a = 0$ ve $b = x$ alın: $\cos(0 - x) = \cos 0 \cos x + \sin 0 \sin x = \cos x$.

(b) $a = \frac{\pi}{2}$ ve $b = x$ alın: $\cos\left(\frac{\pi}{2} - x\right) = 0 \cdot \cos x + 1 \cdot \sin x = \sin x$. Bu her $x$ için geçerlidir, bu yüzden $x$ yerine $\frac{\pi}{2} - x$ için de geçerlidir: $\cos\left(\frac{\pi}{2} - \left(\frac{\pi}{2} - x\right)\right) = \sin\left(\frac{\pi}{2} - x\right)$. Sol taraf $\cos x$'tir.
:::

Dar açılar için (b) maddesi Bölüm 1'deki kuraldır: bir açının sinüsü, tümlerinin kosinüsüdür. Artık bu kural her açı için geçerlidir.

::: pitfall pit:afm-open-bracket (Sinüs bir parantez değildir)
$\sin(a + b) = \sin a + \sin b$ ya da $\cos(a - b) = \cos a - \cos b$ yazmak yanlıştır. Sinüs ve kosinüs birer fonksiyondur, bir parantezle çarpılan sayılar değildir. Bu türden her kuralı, değerlerini bildiğiniz iki açıyla deneyin. $a = b = 45^\circ$ için $\sin(a + b) = \sin 90^\circ = 1$ olur, ama $\sin a + \sin b = \sqrt2 \approx 1.41$'dir.
:::

::: check chk:afm-difference
1. $\cos 15^\circ$ değerini bu kez $15^\circ = 60^\circ - 45^\circ$ ile yeniden bulun.
2. @eq:afm-cos-difference ile her $x$ için $\cos(x - \pi) = -\cos x$ olduğunu gösterin.
3. $a = 100^\circ$ ve $b = 40^\circ$ olsun. @eq:afm-cos-difference formülünü bir hesap makinesiyle kontrol edin.
:::
