---
title: Alıştırmalar
source: content/D11-olympiad-combinatorics/02-invariants/exercises.md
source_hash: "53cd9328"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ivt-board-thirty {level=1}
Bir tahtada $1, 2, \dots, 30$ sayıları duruyor. Bir hamlede iki sayı $a$ ve $b$ silinir ve yerine $\lvert a - b \rvert$ yazılır. Son kalan sayının tek sayı olduğunu gösterin.
:::

::: exercise exr:ivt-cups {level=1}
Yedi bardak ters duruyor. Bir hamle tam dört bardağı çeviriyorsa bardakların hiçbir zaman hepsinin dik duramayacağını gösterin. Sonra bir hamle tam beş bardağı çeviriyorsa, yedi bardağın hepsini dik duruma getiren üç hamle bulun.
:::

::: exercise exr:ivt-inversions-count {level=1}
$5\,1\,4\,2\,3$ ve $2\,3\,4\,5\,1$ permütasyonlarının inversiyonlarını sayın. Her biri çift mi, tek mi?
:::

::: exercise exr:ivt-sum-board {level=1}
Bir tahtada $1, 2, \dots, 20$ sayıları duruyor. Bir hamlede iki sayı $a$ ve $b$ silinir ve yerine $a + b - 1$ yazılır. Değişmeyen bir nicelik bulun ve son sayıyı bulmak için kullanın.
:::

::: exercise exr:ivt-difference-final {level=2}
Kısım 1'deki $a, b \mapsto \lvert a - b \rvert$ hamleleriyle $1, 2, \dots, 10$ tahtasında son sayının $1, 3, 5, 7, 9$ değerlerinin her biri olabileceğini ve başka bir değer olamayacağını gösterin.
:::

::: exercise exr:ivt-chameleons {level=2}
Bir adada 14 gri, 15 kahverengi ve 17 koyu kırmızı bukalemun var ve Kısım 3'teki kural geçerli. Hepsinin kahverengi olabileceğini gösterin ve karşılaşmaları yazın.
:::

::: exercise exr:ivt-product-board {level=2}
Bir tahtada $1, 2, \dots, n$ sayıları duruyor ve bir hamlede $a$ ve $b$ silinip yerine $a + b + ab$ yazılıyor. Son sayıyı bulun.
:::

::: exercise exr:ivt-harmonic {level=2}
Bir tahtada $1, 2, 3, 4, 5, 6$ sayıları duruyor ve bir hamlede $a$ ve $b$ silinip yerine $\frac{ab}{a + b}$ yazılıyor. Son sayıyı bulun.
:::

::: exercise exr:ivt-cycle-parity {level=2}
$n$ elemanlı bir $p$ permütasyonunun sabit noktalar dahil $c$ devri var. $\operatorname{inv}(p) \equiv n - c \pmod 2$ olduğunu gösterin. Bunu, uzunluğu çift olan bir devrin tek permütasyon olduğunu göstermek için kullanın.
:::

::: exercise exr:ivt-shifted-fifteen {level=2}
Bir on beş bulmacasında boşluk sol üst köşede ve ardından $1, 2, \dots, 15$ taşları satır satır sırayla duruyor. Bu bulmaca çözülebilir mi?
:::

::: exercise exr:ivt-knights {level=2}
Eski bir bulmaca, üçe üçlük bir tahtanın üst köşelerine iki beyaz at, alt köşelerine iki siyah at koyar. Bir hamlede bir at, satrançtaki gibi, boş bir kareye gider. Atların hiçbir zaman beyaz atlar iki karşıt köşede, siyah atlar da diğer iki köşede olacak biçimde duramayacağını gösterin. (Merkez dışındaki sekiz kare için at hamlelerinin çizgesini çizin.)
:::

::: exercise exr:ivt-bfs-code {level=2 compute=true}
Kısım 6'daki programı, 1'den 5'e kadar taşlı, çözümü $1\,2\,3$ üzerinde $4\,5$ ve boşluk olan ikiye üçlük bir tahta için değiştirin. Kaç konum çözülmüş konuma ulaşabilir? En uzaktaki konum kaç hamle ister ve bu konumlar hangileridir? @thm:ivt-fifteen içindeki parite testinin bu tahta için değiştirilmiş hâlinin tam olduğunu kontrol edin.
:::

::: exercise exr:ivt-lean {level=2 lean=true}
Mathlib'li Lean 4'te MIU bulmacasının dizgilerini M, I ve U olmak üzere üç harfli bir tip üzerinde listeler olarak, dört kuralı da bir bağıntı olarak tanımlayın. Türetilebilir bir dizgideki I harflerinin sayısının 3'e bölünmediğini ispatlayın ve @prop:ivt-miu sonucunu çıkarın. Sonra @thm:ivt-swap-parity sonucunu `Equiv.Perm.sign` ve `Equiv.swap` ile yazın.
:::

::: exercise exr:ivt-pentagon-win {level=3}
@ex:ivt-pentagon ile verilen beşgen oyununu bitirin: oyunun $k \equiv W \pmod 5$ olan $k$ köşesinde kazanılabileceğini gösterin. (Bir $v$ köşesinin yanındaki iki köşeye 1, $v$'ye $-2$ ekleyen bir hamle birleşimi ve bir köşeden komşusuna 5 aktaran bir birleşim bulun.)
:::

::: exercise exr:ivt-miu-complete {level=3}
MIU bulmacasında $3 \nmid k$ olan her $\mathrm{M}\mathrm{I}^k$ dizgisinin türetilebileceğini gösterin. Burada $\mathrm{I}^k$, $k$ tane I harfinden oluşan dizgidir.
:::

::: exercise exr:ivt-lamps-circle {level=3}
Şimdi bir çemberde $n \ge 4$ lamba duruyor, hepsi sönük ve bir hamle yan yana üç lambanın durumunu değiştiriyor. $3 \nmid n$ ise her duruma ulaşılabileceğini, $3 \mid n$ ise tam olarak $2^{n-2}$ duruma ulaşılabileceğini gösterin.
:::

::: exercise exr:ivt-chameleon-rule {level=3}
Bir adada $g$ gri, $b$ kahverengi ve $c$ koyu kırmızı bukalemun var ve Kısım 3'teki kural geçerli. Hepsinin ancak ve ancak $g \equiv b \pmod 3$ ise koyu kırmızı olabileceğini gösterin; yalnızca bir istisna vardır: bütün bukalemunlar gridir ya da hepsi kahverengidir ve sayıları 3'ün katıdır.
:::

::: exercise exr:ivt-fifteen-solvable {level=4 source=johnson1879}
$\operatorname{inv} + d$ değeri çift olan her on beş bulmacası konumunun çözülebileceğini ispatlayın.
:::

## Konuşalım

- Bir değişmez bir şeyin olamayacağını ispatlar, bir yapı ise bir şeyin olabileceğini ispatlar. Bu bölümden bir problem seçin ve iki yarıdan hangisinin neden daha zor olduğunu bir arkadaşınızla konuşun.
- Kısım 4, bir sayı tahtasının değişmezinin simetrik olması gerektiğini söylüyor. Sayılar bir sırada duruyorsa ve bir hamle yalnızca komşuları birleştirebiliyorsa neyin değiştiğini konuşun.
- On beş bulmacasını ispatı görmemiş birine öğretin. Önce ona 1880 konumunu verin ve denemesine izin verin. Sonra @fig:ivt-inversions içindeki ip resmiyle onu inversiyonlara yönlendirin.
- Küçük proje: $n$ sayısının 3'ten 12'ye kadar olan her değeri için, bir sırada duran lambaların durum çizgesini bulan ve bileşenlerini sayan bir program yazın. Sayıyı @prop:ivt-lamps içindeki değişmezin dört değeriyle karşılaştırın.
