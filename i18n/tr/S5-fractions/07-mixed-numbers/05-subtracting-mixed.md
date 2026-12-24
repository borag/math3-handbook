---
title: Tam sayılı kesirlerde çıkarma
source: content/S5-fractions/07-mixed-numbers/05-subtracting-mixed.md
source_hash: "cb89bdbc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim'in $2\frac{3}{5}$ m kurdelesi var. Bir hediye için $1\frac{1}{5}$ m kullanıyor. Ne kadar kurdele kaldı? Tam kısımları çıkarın, kesirleri de çıkarın:

$$2\frac{3}{5} - 1\frac{1}{5} = (2 - 1) + \left(\frac{3}{5} - \frac{1}{5}\right) = 1\frac{2}{5}$$

Kim'in $1\frac{2}{5}$ m kurdelesi kaldı.

## Bir bütünü bozun

Şimdi $3\frac{1}{4} - 1\frac{3}{4}$ işlemini yapalım. Tam kısımlar kolay: $3 - 1 = 2$. Ama $\frac{1}{4}$'den $\frac{3}{4}$ çıkaramayız: elimizde yalnızca 1 tane dörtte bir var, bize 3 tane lazım. Ne yapabiliriz?

3 bütünden birini 4 tane dörtte bire bozarız. @fig:mixed-regroup içindeki resme bakın. Bu durumda $3\frac{1}{4}$, 2 bütün ve $4 + 1 = 5$ tane dörtte bir olur:

$$3\frac{1}{4} = 2 + \frac{4}{4} + \frac{1}{4} = 2\frac{5}{4}$$

::: figure fig:mixed-regroup {fig=s5-mixed-regroup width=0.95}
Üstte: $3\frac{1}{4}$, yani üç bütün ve bir dörtte bir. Ortada: üçüncü bütün 4 tane dörtte bire bölünmüş, yani 2 bütün ve 5 tane dörtte bir. Altta: 1 bütün ve 3 tane dörtte bir çıkarılıyor (taralı), geriye 1 bütün ve 2 tane dörtte bir kalıyor.
:::

Artık yeterince dörtte bir var. 1 bütün ve 3 tane dörtte bir çıkarın:

$$3\frac{1}{4} - 1\frac{3}{4} = 2\frac{5}{4} - 1\frac{3}{4} = 1\frac{2}{4}$$

Miktar, bozmadan önceki ile aynıdır. Yalnızca yazış biçimini değiştirdik. S2'de çıkarma yapmak için bir onluğu 10 birliğe bozarken de aynı şeyi yapmıştınız. Ayrıca $1\frac{2}{4}$, $1\frac{1}{2}$ ile aynıdır.

::: example ex:mixed-from-whole (Bir doğal sayıdan çıkarın)
$4 - 1\frac{2}{3}$ işlemini yapın. 4'te üçte bir yok. Bir bütünü 3 tane üçte bire bozun: $4 = 3\frac{3}{3}$. Sonra $3\frac{3}{3} - 1\frac{2}{3} = 2\frac{1}{3}$ olur.
:::

## Başka bir yol: ileriye doğru sayın

Farkı sayı doğrusu üzerinde de bulabiliriz. @fig:mixed-count-up içindeki gibi küçük sayıdan başlayın ve büyük sayıya kadar ileriye doğru sayın. $1\frac{3}{4}$'ten $\frac{1}{4}$ uzunluğunda bir sıçrama bizi 2'ye götürür. 1 uzunluğunda bir sıçrama bizi 3'e götürür. $\frac{1}{4}$ uzunluğunda bir sıçrama bizi $3\frac{1}{4}$'e götürür. Sıçramaların toplamı $\frac{1}{4} + 1 + \frac{1}{4} = 1\frac{2}{4}$ eder. Cevap aynıdır.

::: figure fig:mixed-count-up {fig=s5-mixed-count-up width=0.95}
$1\frac{3}{4}$'ten $3\frac{1}{4}$'e ileriye doğru sayın: 2'ye $\frac{1}{4}$'lik bir sıçrama, 3'e 1'lik bir sıçrama ve bir de $\frac{1}{4}$'lik sıçrama.
:::

::: pitfall pit:mixed-turn-around (Kesirleri ters çevirmeyin)
$3\frac{1}{4} - 1\frac{3}{4}$ işleminde bazı okurlar daha kolay göründüğü için $\frac{3}{4}$'ten $\frac{1}{4}$ çıkarır ve $2\frac{2}{4}$ yazar. Ama $\frac{3}{4}$ çıkardığımız miktardır, elimizdeki miktar değil. Toplamayla kontrol edin: $1\frac{3}{4} + 2\frac{2}{4} = 4\frac{1}{4}$, $3\frac{1}{4}$ değil.
:::

## Oyun: Beşe yarış

2 oyunculu bir oyun. 0'dan 5'e kadar her dörtte birde bir çentik bulunan bir sayı doğrusuna, her oyuncu için bir pula ve kartlara ihtiyacınız var. $\frac{3}{4}$, $\frac{5}{4}$, $\frac{6}{4}$, $\frac{7}{4}$ ve $\frac{9}{4}$ kartlarının her birinden 4 tane yapın. @fig:mixed-game tahtayı ve kartları gösteriyor.

::: figure fig:mixed-game {fig=s5-mixed-game width=0.95}
Beşe yarış oyununun tahtası: dörtte birlerle 0'dan 5'e giden bir sayı doğrusu; bir pul $1\frac{3}{4}$'te, bir pul 3'te. Altında beş çeşit kart var.
:::

1. İki pulu da 0'a koyun. Kartları karıştırın ve desteyi ters çevirerek koyun.
2. Sıranız geldiğinde en üstteki kartı alın. Kartı tam sayılı kesir olarak söyleyin. Örneğin $\frac{7}{4}$, “bir tam dörtte üç” olur.
3. Pulunuzu o miktar kadar ileri götürün ve nereye geldiğini tam sayılı kesir olarak söyleyin. Diğer oyuncu kontrol eder.
4. Yanlış bir ad söylediyseniz pulunuzu eski yerine geri götürün.
5. 5'e ilk ulaşan ya da 5'i ilk geçen oyuncu kazanır.

Çıkarmayla oynamak için iki pulu da 5'e koyun ve geriye doğru ilerleyin. 0'a ilk ulaşan oyuncu kazanır.

::: check chk:subtracting-mixed
1. $5\frac{4}{5} - 2\frac{1}{5}$ işlemini yapın.
2. $4\frac{1}{3} - 1\frac{2}{3}$ işlemini yapın.
3. Oyunda Canan $3\frac{1}{4}$'de. Hangi kart onu tam olarak 5'e götürür?
:::
