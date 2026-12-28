---
title: Tam sayılarla cevap veren bir program
source: content/C7-combinatorial-optimization/07-total-unimodularity/01-tuni-opening.md
source_hash: "f8b83afc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:tuni-opening resmine bir daha bakın. Planın en ucuz planlardan biri olduğunu görebiliyor musunuz? Vardiyaların adları A'dan F'ye kadardır. Plan 2, 1, 1, 0, 2, 2 kişi tutar ve $2 \cdot 9 + 8 + 9 + 2 \cdot 4 + 2 \cdot 7 = 57$ öder. Okumayı sürdürmeden önce bir avro tasarruf etmeyi deneyin.

## Saatlerin fiyatları

Tek tek iş saatleri satan bir rakip düşünün. 1. saat için 3, 3. saat için 4, 4. saat için 2, 5. saat için 2 ve 7. saat için 7 ister, öbür saatler için ise hiçbir şey istemez. Dükkânın sahibi bir vardiya mı tutar, yoksa onun saatlerini birer birer satın mı alır? A'nın saatleri $3 + 0 + 4 + 2 = 9$ tutar ve bu, A'nın ücretidir. B'nin saatleri $4 + 2 + 2 + 0 = 8$, C'ninkiler $2 + 0 + 7 + 0 = 9$, D'ninkiler 3, E'ninkiler 4, F'ninkiler 7 tutar. Demek ki hiçbir vardiyanın maliyeti, saatlerinin fiyatından az değildir.

Şimdi herhangi bir plan alın. Ücreti, bütün saatlerinin fiyatından az değildir. Her saatte en az gereken kadar kişi vardır, dolayısıyla bu fiyat en az şudur:
$$ 2 \cdot 3 + 3 \cdot 4 + 5 \cdot 2 + 4 \cdot 2 + 3 \cdot 7 = 57 . $$
Demek ki hiçbir planın maliyeti 57'den az değildir. Fiyatlar, herkesin kontrol edebileceği bir ispattır. Dual programın çözümüdürler.

## Vardiyaların matrisi

$x_j$, $j$ vardiyasındaki kişi sayısı olsun. $M$, her saat için bir satırı ve her vardiya için bir sütunu olan ve vardiyanın saati örttüğü yerde 1 bulunan matris olsun:
$$ M = \begin{pmatrix} 1 & 0 & 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 1 & 0 & 0 \\ 1 & 1 & 0 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 & 1 & 0 \\ 0 & 1 & 1 & 0 & 1 & 0 \\ 0 & 1 & 1 & 0 & 0 & 1 \\ 0 & 0 & 1 & 0 & 0 & 1 \\ 0 & 0 & 1 & 0 & 0 & 1 \end{pmatrix} . $$ {#eq:tuni-shifts}
$d = (2, 2, 3, 5, 4, 3, 3, 2)$ gereksinimleri ve $c = (9, 8, 9, 5, 4, 7)$ ücretleriyle doğrusal program şudur:
$$ \min cx \quad \text{kısıtlar:} \quad Mx \ge d, \quad x \ge 0 . $$ {#eq:tuni-staff}
$M$'nin her sütununda birler yan yana durur, çünkü bir vardiyanın arası yoktur. Böyle bir matrise *aralık matrisi* deriz.

Yukarıdaki planı simpleks yöntemi buldu. Bu şans mıydı? Programa, elemanları 0'dan 9'a kadar olan 300 rastgele gereksinim vektörü verdik. Her seferinde planın ve fiyatların yalnızca tam sayı elemanları vardı. Kısım 7.4, bunun her aralık matrisi için böyle olmak zorunda olduğunu ispatlar. Tam sayılı gereksinimler, her $c \ge 0$ ücreti için tam sayılı bir plan verir; tam sayılı ücretler de tam sayılı fiyatlar verir.

::: example ex:tuni-by-hand (Elle bir köşe)
Yalnızca 3, 4, 5 numaralı saatleri ve A, B, E vardiyalarını alın. Üç satırda eşitlikle şunu elde ederiz:
$$ x_A + x_B = 3, \qquad x_A + x_B + x_E = 5, \qquad x_B + x_E = 4 . $$
Birinci denklemi ikinciden çıkarın: $x_E = 2$. O zaman $x_B = 2$ ve $x_A = 1$ olur. Yalnızca topladık ve çıkardık, hiç bölmedik. Bir yarımın ortaya çıkabileceği yer, 2'ye bir bölme olurdu. Üç denklemin determinantı $-1$'dir ve Cramer kuralı ona böler.
:::

## Gece yarısı dolaylarında

Ya dükkân hiç kapanmazsa? Günü üç bloğa bölün ve her vardiya iki blok örtsün. Vardiyalardan biri gece yarısını aşar: son bloğu ve birinci bloğu örter. Her bloğa bir kişi gerekir. Matris ve determinantı şudur:
$$ \det \begin{pmatrix} 1 & 0 & 1 \\ 1 & 1 & 0 \\ 0 & 1 & 1 \end{pmatrix} = 2 . $$
Her vardiyada yarım kişi her şeyi örter ve doğrusal program 1.5 kişiye ödeme yapar. Tam sayıda kişiyle iki vardiya gerekir. Son sütundaki birler yan yana durmaz ve köşenin tam sayılı olma özelliğini yitirmek için bu yeter.

## Bu şansı olmayan bir program

::: example ex:tuni-plane (Masalar ve raflar)
Bir atölye bir haftada $x$ masa ve $y$ raf yapar. Bir masa 5, bir raf 8 getirir. Her parça bir makinenin bir gününü gerektirir ve 6 gün vardır. Bir masaya 5 tahta, bir rafa 9 tahta gerekir ve 45 tahta vardır. Demek ki şunu arıyoruz:
$$ \max 5x + 8y \quad \text{kısıtlar:} \quad x + y \le 6, \quad 5x + 9y \le 45, \quad x, y \ge 0 . $$ {#eq:tuni-plane}
İki doğru $(\frac94, \frac{15}{4})$'te kesişir. Orada değer $\frac{45}{4} + 30 = 41.25$'tir ve bu, doğrusal programın en iyi değeridir. Ama kimse bir masanın dörtte birini satın almaz.
:::

Köşeyi yuvarlayabilir miyiz? En yakın tam sayı noktası $(2, 4)$'tür ve $10 + 36 = 46$ tahta gerektirir. Bu bir tane fazladır. Aşağı yuvarlamak, değeri 34 olan $(2, 3)$'ü verir. Çokgenin 25 tam sayı noktası, hepsini birer birer denemeye yetecek kadar azdır. En iyisi, değeri 40 olan $(0, 5)$'tir. Hiç masa yapmaz ve köşeden uzaktır.

Demek ki iki doğrusal program farklı biçimlerde davranır. Birincide bütün köşeler tam sayılıdır. İkincide en iyi köşe tam sayılı değildir, üstelik nereye bakmamız gerektiğini bile söylemez. İki satırının determinantı $1 \cdot 9 - 1 \cdot 5 = 4$'tür ve köşenin kesirleri dörtte birlerdir.

::: pitfall pit:tuni-rounding (Bir çözümü yuvarlamak)
Yuvarlanmış bir köşe bir koşulu bozabilir ve en iyiden uzak da olabilir. Çok sayıda bilinmeyenle haberler daha da kötüdür. $n$ elemanı tam sayı olmayan bir noktanın, her elemanı yukarı ya da aşağı yuvarladığımızda $2^n$ tam sayılı komşusu vardır. Başka yerlerde tam sayılı çözümler bulunduğu hâlde bunların hiçbiri olurlu olmayabilir.
:::

::: check chk:tuni-opening
1. Dükkânın sahibine 4. saatte 5 yerine 6 kişi gerekiyor. Saatlerin fiyatlarını kullanarak ücret için bir alt sınır bulun. Bu sınıra ulaşılır mı?
2. @eq:tuni-shifts matrisinin hangi satırları ve sütunları eşittir? Bu, ilk iki saatteki gereksinim hakkında ne söyler?
3. Atölyenin programında bir masa 7, bir raf 8 getirsin. Doğrusal programın $(\frac94, \frac{15}{4})$ köşesindeki değeri nedir? $(3, 3)$ neden en iyi bir tam sayı noktasıdır?
4. Hiç kapanmayan dükkânda her bloğa $k$ kişi gerekiyor. Doğrusal programın ve tam sayılı bir planın en iyi değerleri nedir?
:::
