---
title: "Önce satırlar mı, önce sütunlar mı?"
source: content/A10-homological-algebra/09-double-filtered/01-dbcx-opening.md
source_hash: "0cdb7096"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ızgara, iki çalışma sırası

$k$ bir cisim olsun. @fig:dbcx-opening içindeki $C$ çift kompleksinin, $0 \leq p, q \leq 2$ olan dokuz $(p, q)$ konumunda $12$ taban elemanı vardır:

| | $p = 0$ | $p = 1$ | $p = 2$ |
| --- | --- | --- | --- |
| $q = 2$ | $a$ | $v, h$ | $g$ |
| $q = 1$ | $x$ | $u, b, s$ | $t$ |
| $q = 0$ | $e$ | $y$ | $w$ |

$0$ olmayan diferansiyeller şunlardır:
$$ \begin{aligned} d_I &\colon \ x \mapsto u, \quad y \mapsto w, \quad a \mapsto v, \quad s \mapsto t, \quad h \mapsto g , \\ d_{II} &\colon \ y \mapsto u, \quad b \mapsto v, \quad s \mapsto h, \quad t \mapsto g . \end{aligned} $$ {#eq:dbcx-nine}
$\operatorname{Tot}(C)$'nin kohomolojisini istiyoruz. $D = d_I + (-1)^pd_{II}$ diferansiyelinin iki parçası vardır. Önce bir parçayı yaparız, sonra sonucu onarırız; bunun iki yolu vardır.

*Önce sütunlar.* $d_{II}$'nin kohomolojisini alın. $y, u$ ile $b, v$ ile $s, h$ ile $t, g$ çiftleri gider. Geriye dört sınıf kalır, bunlar şunların sınıflarıdır:
$$ e \ \text{ konumu: } (0, 0), \qquad x \ \text{ konumu: } (0, 1), \qquad a \ \text{ konumu: } (0, 2), \qquad w \ \text{ konumu: } (2, 0) . $$
Bunların üzerinde $d_I$, $0$'dır, çünkü $d_Ix = u$ ve $d_Ia = v$'nin artık sınıfı yoktur.

*Önce satırlar.* $d_I$'in kohomolojisini alın. Şimdi $x, u$ ile $y, w$ ile $a, v$ ile $s, t$ ile $h, g$ çiftleri gider. Geriye iki sınıf kalır, $(0, 0)$'daki $e$'nin ve $(1, 1)$'deki $b$'nin sınıfları. Bunların üzerinde $d_{II}$, $0$'dır.

Demek ki iki çalışma sırası farklı cevaplar verir; boyutları $4$ ve $2$'dir. İkisi de spektral dizilerin ikinci sayfalarıdır ve bir ikinci sayfanın hâlâ diferansiyelleri olabilir.

## Toplam kompleksin söylediği

Birinci çalışma sırası bir şeyi unutmuştur. $x$ elemanı $D$'nin bir koçevrimi değildir, çünkü $Dx = d_Ix + d_{II}x = u$'dur. Onu $y$ ile düzeltiriz:
$$ D(x + y) = u + (w - u) = w . $$ {#eq:dbcx-correct}
Demek ki $w$ bir kosınırdır ve $x$ bir koçevrimin başlangıcı değildir. $x$ ve $w$'nun sınıfları birlikte gider. Bu, $(0, 1)$'den $(2, 0)$'a bir $d_2$ diferansiyelidir. Izgarada bir merdivendir: $x$'ten sağa $u$'ya, aşağı $y$'ye ve sağa $w$'ya.

Şimdi iki sayı da $2$'dir, ama konumlar farklıdır: bir sayımda $(0, 0)$ ve $(0, 2)$, ötekinde $(0, 0)$ ve $(1, 1)$. Bunların arkasındaki koçevrim aynıdır:
$$ D(a + b) = v - v = 0 . $$
Bunun $0$ sütunundaki bileşeni $a$, $1$ sütunundaki bileşeni $b$'dir. Sütun sütun okurken onun soldan ilk bileşenini, $a$'yı, görürüz. Satır satır okurken aşağıdan ilk bileşenini, $b$'yi, görürüz. İkisinin de toplam derecesi $2$'dir.

::: example ex:dbcx-opening (Toplam kompleksin kohomolojisi)
$\operatorname{Tot}(C)$'nin $0, \dots, 4$ derecelerinin boyutları $1, 2, 5, 3, 1$'dir. $D$'nin rankları $0, 2, 2, 1$'dir. Demek ki kohomolojinin boyutları $1, 0, 1, 0, 0$'dır. $e$ ve $a + b$'nin sınıfları bir tabandır.
:::

Demek ki bir kompleksin, limiti ortak olan iki spektral dizisi vardır. Çoğu zaman bunlardan biri limiti hemen verir ve o zaman öteki, kendi sayfaları hakkında bir ifadedir.

::: check chk:dbcx-opening
1. @eq:dbcx-nine içinde $s$'de ve $y$'de başlayan karelerin değişmeli olduğunu kontrol edin.
2. İki çalışma sırası da aynı konumlarda aynı sınıfları versin diye $C$'den hangi taban elemanlarını çıkarırdınız?
3. $d_Iy = w$'nun yerine $d_Iy = 0$ koyun. İki sayı nedir ve toplam kohomoloji şimdi nedir?
:::
