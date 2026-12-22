---
title: Noktaların grubu
source: content/T4-elliptic-curves/02-group-law/01-glaw-group.md
source_hash: "f3d32d0d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$K$ bir cisim olsun ve şimdilik karakteristiği ne 2 ne de 3 olsun. $4a^3 + 27b^2 \neq 0$ olacak biçimde $a, b \in K$ alın ve $E$, şu kübik olsun:
$$ y^2 = x^3 + ax + b . $$
Bu koşul, $x^3 + ax + b$ polinomunun köklerinin birbirinden farklı olduğunu söyler. @prop:cubc-weierstrass-smooth gereğince bu, kübiği tekil olmayan bir kübik yapar. Projektif düzlemde eğrinin denklemi $y^2z = x^3 + axz^2 + bz^3$ olur ve sonsuzda tek bir noktası vardır: $O = [0 : 1 : 0]$.

Eğri üzerindeki $(x, y) \in K^2$ noktalarının kümesini, $O$ ile birlikte, $E(K)$ ile gösteririz.

## Eğriyi kesen doğrular

Bölüm 1'deki üç olgu bu yapıyı taşır.

1. $K$ üzerinde bir doğru, $E$ eğrisini katlılıkla sayılmış üç noktada keser (@thm:cubc-line-cubic).
2. Üç noktadan ikisi $E(K)$ içindeyse üçüncüsü de oradadır. Düşey olmayan bir doğru için üç $x$ koordinatı, $K$ üzerinde bir kübiğin kökleridir ve bunlardan ikisi $K$ içindedir. Düşey doğruları ve $O$ noktasını @thm:cubc-rational-third kapsar.
3. $O$ noktasından geçen doğrular düşey doğrular ile sonsuzdaki $z = 0$ doğrusudur (@ex:cubc-weierstrass-infinity). $z = 0$ doğrusu $E$ eğrisini $x^3 = 0$ olan yerde keser. Bu yüzden $O$ bir bükümdür ve oradaki teğet $z = 0$ doğrusudur.

$P, Q \in E(K)$ için $P$ ve $Q$ noktalarından geçen doğrunun üçüncü noktası $P * Q$ olsun. $P = Q$ ise doğru, $P$ noktasındaki teğettir. Bu kiriş-teğet kuralı (@def:cubc-chord-tangent) henüz bir grup işlemi değildir (@pit:glaw-star-not-group). $O$ ile atılan bir adım daha onu düzeltir.

::: definition def:glaw-group (Noktaların grubu)
$E$, $K$ üzerinde $O = [0 : 1 : 0]$ noktasıyla birlikte $y^2 = x^3 + ax + b$ tekil olmayan kübiği olsun. $P, Q \in E(K)$ için şunu tanımlayın:
$$ P + Q = O * (P * Q) , $$
bu, $O$ ile $P * Q$ noktalarından geçen doğrunun üçüncü noktasıdır. $E(K)$ üzerindeki bu işleme $E$ eğrisinin **grup işlemi** (group law) denir. Bu işlemle $E(K)$, $E$ eğrisinin $K$-noktalarının grubudur.
:::

$O$ ile $R = (x, y)$ noktalarından geçen doğru, $R$ noktasından geçen düşey doğrudur ve eğriyi yeniden $(x, -y)$ noktasında keser. Yani $O * R$, $R$ noktasının $x$ eksenine göre yansımasıdır. $P$ ile $Q$ noktalarını toplamak için $P * Q$ noktasını bulun ve yansıtın.

$P = (x, y)$ için $-P = (x, -y)$ yazarız ve $-O = O$ alırız. Doğrularla ilgili olgulardan üç kural çıkar (@fig:glaw-inverse).

::: figure fig:glaw-inverse {fig=t4-glaw-inverse width=0.6}
$y^2 = x^3 - 2$ eğrisinde ters nokta. $P = (3, 5)$ noktasından geçen düşey doğru eğriyi yeniden $-P = (3, -5)$ noktasında keser ve üçüncü noktası, resmin üstünde ve altında bulunan $O$ noktasıdır. Yani $P * (-P) = O$ ve $P + (-P) = O * O = O$.
:::

- $O * O = O$. $O$ noktasındaki teğet sonsuzdaki doğrudur ve bu doğru $E$ eğrisini $O$ noktasında üç kez keser.
- $O * P = -P$. $P = O$ için bu, yukarıdaki kuraldır. Afin bir $P$ için bu, $P$ noktasından geçen düşey doğrudan çıkar.
- $P * Q = Q * P$. $P$ ve $Q$ noktalarından geçen doğru, $Q$ ve $P$ noktalarından geçen doğrudur.

::: theorem thm:glaw-group-law (Eliptik bir eğrinin noktaları bir grup oluşturur)
$+$ işlemi $E(K)$ kümesini bir değişmeli grup yapar. Sıfır elemanı $O$'dur ve bir $P$ noktasının tersi $-P$'dir: $(x, y)$ noktasının tersi $(x, -y)$'dir.
:::

::: proof
1. Sıfır. $O + P = O * (O * P) = O * (-P) = P$.
2. Ters. $P$ ve $-P$ noktalarından geçen doğrunun üçüncü noktası $O$'dur, dolayısıyla $P + (-P) = O * O = O$.
3. Değişme. $P + Q = O * (P * Q) = O * (Q * P) = Q + P$.
4. Birleşme. $(P + Q) + R = P + (Q + R)$ eşitliği @sec:glaw-associativity kısmında ispatlanır.
:::

Toplam, olgu 2 gereğince $E(K)$ içinde kalır. Yansıma da öyledir.

::: pitfall pit:glaw-star-not-group (Üçüncü nokta bir grup işlemi değildir)
$*$ işlemi değişmelidir ama birleşmeli değildir. $y^2 = x^3 + 1$ eğrisini $P = (2, 3)$ ve $Q = (0, 1)$ ile alın. $Q$ noktasındaki teğet $y = 1$ doğrusudur ve eğriyi $x^3 = 0$ olan yerde keser, yani $Q * Q = Q$. $P$ ve $Q$ noktalarından geçen doğru $y = x + 1$ doğrusudur ve üçüncü noktası $(-1, 0)$'dır. Böylece $P * (Q * Q) = (-1, 0)$ iken $(P * Q) * Q = P$ olur.
:::

## Mertebesi altı olan bir grup

Üzerinde çalıştığımız $y^2 = x^3 + 1$ eğrisinde $4a^3 + 27b^2 = 27 \neq 0$ olur. Küçük $x$ değerlerini denemek $(-1, 0)$, $(0, \pm 1)$ ve $(2, \pm 3)$ noktalarını verir.

::: example ex:glaw-double-two-three ((2, 3) noktasını ikiye katlamak)
$P = (2, 3)$, $y^2 = x^3 + 1$ eğrisi üzerinde olsun. $2y\,y' = 3x^2$ eşitliğinden $P$ noktasındaki teğetin eğimi 2'dir, yani teğet $y = 2x - 1$ doğrusudur. Bunu denklemde yerine koyun:
$$ (2x - 1)^2 = x^3 + 1 , \qquad x^3 - 4x^2 + 4x = 0 , \qquad x(x - 2)^2 = 0 . $$
Üçüncü kök $x = 0$, $P * P = (0, -1)$ verir. Dolayısıyla $2P = (0, 1)$.
:::

$P$ ve $2P = (0, 1)$ noktalarından geçen doğru $y = x + 1$ doğrusudur ve $(x + 1)^2 = x^3 + 1$ denkleminden $x(x - 2)(x + 1) = 0$ bulunur. Üçüncü nokta $(-1, 0)$ kendi yansımasıdır, dolayısıyla $3P = (-1, 0)$.

::: proposition prop:glaw-e1-z6 (Mertebesi 6 olan devirli bir grup)
$\mathbb{Q}$ üzerinde $y^2 = x^3 + 1$ eğrisinde
$$ O, \quad (2, 3), \quad (0, 1), \quad (-1, 0), \quad (0, -1), \quad (2, -3) $$
altı noktası $E(\mathbb{Q})$ grubunun bir alt grubunu oluşturur. Bu alt grup mertebesi 6 olan devirli bir gruptur ve $P = (2, 3)$ ile üretilir. Elemanları yazılış sırasıyla $O = 6P$, $P$, $2P$, $3P$, $4P$, $5P$'dir.
:::

::: proof
@ex:glaw-double-two-three ve ondan sonraki hesap $2P = (0, 1)$ ve $3P = (-1, 0)$ sonuçlarını verir. $3P$ noktasında $y = 0$ olduğundan nokta kendi tersi $-3P$'ye eşittir, dolayısıyla $6P = 3P + 3P = O$. Sonra $4P = -2P$ ve $5P = -P$. $2P, 3P \neq O$ olduğundan $P$ noktasının mertebesi 6'dır.
:::

Euler bu altı noktanın $E(\mathbb{Q})$ grubunun tamamı olduğunu gösterdi. Toplam $kP + lP = (k + l)P$ biçimindedir ve $k + l$ değeri 6 modülünde alınır (@fig:glaw-e1-table).

::: figure fig:glaw-e1-table {fig=t4-glaw-e1-table width=0.95}
Solda: $y^2 = x^3 + 1$ eğrisinin altı rasyonel noktası, $P = (2, 3)$ noktasının katlarıyla etiketlenmiş. Sağda: grubun toplama tablosu. $kP$ satırı ve $lP$ sütunundaki eleman $(k + l)P$'dir ve $k + l$ değeri 6 modülünde alınır. Grup değişmeli olduğu için tablo köşegenine göre simetriktir.
:::

Örneğin $3P$ ve $P$ noktalarından geçen doğru yine $y = x + 1$ doğrusudur ve üçüncü noktası $2P$'dir. Böylece $3P + P = -2P = 4P$.

::: check chk:glaw-group
1. $y^2 = x^3 + 1$ eğrisinde $(0, 1)$ ve $(0, -1)$ noktalarını resimden yararlanarak toplayın.
2. $y = x + 1$ doğrusunu kullanarak $P = (2, 3)$ için neden $P + 2P + 3P = O$ olduğunu açıklayın.
3. $E(K)$ içindeki bir $(x, 0)$ noktasının mertebesi neden 2'dir?
:::
