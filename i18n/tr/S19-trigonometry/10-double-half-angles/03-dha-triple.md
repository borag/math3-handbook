---
title: Üç kat açılar ve 36 derecelik açı
source: content/S19-trigonometry/10-double-half-angles/03-dha-triple.md
source_hash: "c338ff2c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2, $\cos 36^\circ$ değerini altın üçgenden buldu. Bu kısımda aynı değeri bir üç kat açı formülüyle ve hiçbir şekil çizmeden yeniden buluyoruz. Aynı formül, $\cos 20^\circ$ değerinin neden farklı olduğunu da gösterir.

## Üç kat açı formülleri

::: proposition prop:dha-triple (Üç kat açı formülleri)
Her $a$ açısı için şu eşitlikler geçerlidir:
$$ \sin 3a = 3\sin a - 4\sin^3 a , \qquad \cos 3a = 4\cos^3 a - 3\cos a . $$ {#eq:dha-triple}
:::

::: proof
$3a = 2a + a$ yazın ve toplam formülünü, sonra da @eq:dha-double bağıntısını kullanın:
$$ \sin 3a = \sin 2a \cos a + \cos 2a \sin a = 2\sin a \cos^2 a + \left(1 - 2\sin^2 a\right)\sin a . $$
$\cos^2 a$ yerine $1 - \sin^2 a$ yazın. Bu, $2\sin a - 2\sin^3 a + \sin a - 2\sin^3 a = 3\sin a - 4\sin^3 a$ verir. $\cos 3a$ formülü de aynı biçimde $\cos 3a = \cos 2a \cos a - \sin 2a \sin a$ eşitliğinden, $\cos 2a = 2\cos^2 a - 1$ ve $\sin^2 a = 1 - \cos^2 a$ yazılarak elde edilir.
:::

Bunlara **üç kat açı formülleri** diyoruz. Formülleri $a = 30^\circ$ ile deneyin. O zaman $\sin 90^\circ = 3 \cdot \frac12 - 4 \cdot \frac18 = 1$ ve $\cos 90^\circ = 4 \cdot \frac{3\sqrt3}{8} - 3 \cdot \frac{\sqrt3}{2} = 0$ olur. İkisi de doğrudur.

## 36 derecelik açı

::: theorem thm:dha-cos36 ($36^\circ$ açısının kosinüsü)
$$ \cos 36^\circ = \frac{1 + \sqrt5}{4} , \qquad \sin 18^\circ = \frac{\sqrt5 - 1}{4} . $$ {#eq:dha-cos36}
:::

::: proof
$a = 36^\circ$ olsun ve $s = \sin a$, $c = \cos a$ yazalım. O zaman $3a = 180^\circ - 2a$ olur. Toplamı $180^\circ$ olan iki açının sinüsleri eşittir (@thm:uci-symmetry), bu yüzden $\sin 3a = \sin 2a$ olur. Üç kat ve iki kat açı formüllerine göre şu eşitlik geçerlidir:
$$ 3s - 4s^3 = 2sc . $$
$s$ sıfır olmadığı için iki tarafı $s$'ye bölün ve $s^2$ yerine $1 - c^2$ yazın. Bu, $3 - 4\left(1 - c^2\right) = 2c$ verir, yani $4c^2 - 2c - 1 = 0$ olur. Kökler $c = \frac{2 \pm \sqrt{4 + 16}}{8} = \frac{1 \pm \sqrt5}{4}$ değerleridir. $36^\circ$ dar açı olduğu için $c > 0$ olur ve $c = \frac{1 + \sqrt5}{4}$ bulunur. Son olarak $\sin 18^\circ = \cos 72^\circ = 2c^2 - 1$ olur ve şunu buluruz:
$$ 2c^2 - 1 = \frac{2\left(6 + 2\sqrt5\right)}{16} - 1 = \frac{6 + 2\sqrt5 - 8}{8} = \frac{\sqrt5 - 1}{4} . $$
:::

Bunlar @cor:spa-golden-values içindeki değerlerdir. İki ispatı karşılaştırın. Bölüm 2'de altın üçgene, bir açıortaya ve benzer üçgenlere ihtiyaç vardı. Burada ise $3 \cdot 36^\circ + 2 \cdot 36^\circ = 180^\circ$ eşitliğine ve ikinci dereceden bir denkleme ihtiyacımız oldu. $\frac{1 + \sqrt5}{2}$ altın oranı $2\cos 36^\circ$ sayısına eşittir ve $4c^2 - 2c - 1 = 0$ denkleminin kökünden gelir.

Aynı fikir, bir katı bilinen bir açı olan diğer $a$ açıları için de işe yarar. @exr:dha-golden-again yalnızca iki kat açı formülünü kullanır.

## Kosinüsü kareköklerle yazılamayan bir açı

::: example ex:dha-cubic ($\cos 20^\circ$ için bir denklem)
$\cos 3a$ formülünde $a = 20^\circ$ yazın. $\cos 60^\circ = \frac12$ olduğu için $c = \cos 20^\circ$ sayısı $4c^3 - 3c = \frac12$ eşitliğini, yani şu denklemi sağlar:
$$ 8c^3 - 6c - 1 = 0 . $$
Bu, üçüncü dereceden bir denklemdir. Kökleri doğal sayılarla, aritmetiğin dört işlemiyle ve karekökle yazılamaz. Bu yüzden $\cos 20^\circ$ için, $\cos 15^\circ$ ve $\cos 36^\circ$ için sahip olduğumuz türden bir formül yoktur. Notlar bu konuda daha fazlasını söyler.
:::

Aynı nedenle yarım açı formülleri ve toplam formülleriyle, Bölüm 2'de söylendiği gibi, $3^\circ$'ye, onun katlarına ve yarılarına ($1.5^\circ$, $0.75^\circ$, ...) ulaşılır, ama $1^\circ$'ye ya da $20^\circ$'ye hiçbir zaman ulaşılmaz.

::: check chk:dha-triple
1. $\sin a = \frac13$ olsun. $\sin 3a$ değerini bulun.
2. Kosinüs için üç kat açı formülünü $a = 45^\circ$ ile kullanın ve sonucu kontrol edin.
3. @eq:dha-cos36 ve $\sin 54^\circ = \cos 36^\circ$ eşitliğini kullanarak $\sin 54^\circ - \sin 18^\circ = \frac12$ olduğunu gösterin.
:::
