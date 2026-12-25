---
title: Yılan lemması
source: content/A6-modules/02-exact-sequences/03-exsq-snake.md
source_hash: "3e1bd946"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## İfade

@eq:exsq-ses-map içindeki gibi, satırları tam olan bir dönüşüm alın. $a$, $b$ ve $c$ dönüşümlerinin çekirdekleri ve koçekirdekleri vardır ve satırların dönüşümleri bunlar arasında dönüşümler doğurur. $a(x) = 0$ ise $b(f(x)) = f'(a(x)) = 0$ olur, yani $f$, $\ker a$ modülünü $\ker b$ içine gönderir. Aynı şekilde $g$, $\ker b$ modülünü $\ker c$ içine gönderir. Koçekirdeklerde $f'$, $\operatorname{im} a$ modülünü $\operatorname{im} b$ içine gönderir, bu yüzden $\bar f': \operatorname{coker} a \to \operatorname{coker} b$ dönüşümünü doğurur. $g'$ de $\bar g': \operatorname{coker} b \to \operatorname{coker} c$ dönüşümünü doğurur. **Yılan lemması** (snake lemma), üçlü iki satırı bir dönüşüm daha ile birleştirir.

::: theorem thm:exsq-snake (Yılan lemması)
Satırları tam olan, sol $R$-modüllerin şu değişmeli diyagramı verilsin:
$$ \begin{array}{ccccccccc} & & A & \xrightarrow{f} & B & \xrightarrow{g} & C & \to & 0 \\ & & \downarrow a & & \downarrow b & & \downarrow c & & \\ 0 & \to & A' & \xrightarrow{f'} & B' & \xrightarrow{g'} & C' & & \end{array} $$
Öyle bir $\delta: \ker c \to \operatorname{coker} a$ homomorfizması vardır ki şu dizi tamdır:
$$ \ker a \xrightarrow{\ f\ } \ker b \xrightarrow{\ g\ } \ker c \xrightarrow{\ \delta\ } \operatorname{coker} a \xrightarrow{\ \bar f'\ } \operatorname{coker} b \xrightarrow{\ \bar g'\ } \operatorname{coker} c $$ {#eq:exsq-snake}
$f$ birebir ise $\ker a \to \ker b$ de birebirdir. $g'$ örten ise $\operatorname{coker} b \to \operatorname{coker} c$ de örtendir.
:::

::: lean thm:exsq-snake
:::

Kısa tam satırlarda her iki ek koşul da sağlanır ve @eq:exsq-snake, her iki ucunda $0$ bulunan altı terimli bir tam dizi olur. @fig:exsq-opening içindeki resim diziyi bir yılan olarak çizer: yılan çekirdekler boyunca ilerler, diyagramdan aşağı döner ve koçekirdekler boyunca ilerler.

## Bağlantı homomorfizması

$\delta$ dönüşümü, @fig:exsq-snake-chase içindeki resimde çizilen dört adımda kurulur. $z \in \ker c$ olsun.

1. $g$ örten olduğundan $g(y) = z$ olacak şekilde bir $y \in B$ seçin.
2. O zaman $g'(b(y)) = c(g(y)) = c(z) = 0$ olur.
3. Alt satırın tamlığından, $b(y) = f'(x)$ olacak şekilde bir $x \in A'$ vardır. $f'$ birebir olduğu için bu $x$ tektir.
4. $\delta(z) = x + \operatorname{im} a$ olsun; bu, $x$'in $\operatorname{coker} a$ içindeki sınıfıdır.

$\delta$ dönüşümüne diyagramın **bağlantı homomorfizması** (connecting homomorphism) denir.

::: figure fig:exsq-snake-chase {fig=a6-exsq-snake-chase width=0.9}
Bağlantı dönüşümü dört adımda. 1: $\ker c$ içinden $z$ alın. 2: onu $B$ içinde $g(y) = z$ olan bir $y$ elemanına kaldırın. 3: $b(y)$, $C'$ içinde $g'(b(y)) = 0$ değerine gider, bu yüzden $A'$ içindeki bir $x$ için $b(y) = f'(x)$ olur. 4: $\delta(z)$, $x$'in $\operatorname{coker} a$ içindeki sınıfıdır.
:::

Adım 1'deki seçim sınıfı değiştirmez. Başka bir kaldırma, bir $u \in A$ için $y_1 = y + f(u)$ biçimindedir, çünkü $y_1 - y \in \ker g = \operatorname{im} f$ olur. O zaman $b(y_1) = f'(x) + b(f(u)) = f'(x + a(u))$ olur, yani $y_1$, $x + a(u)$ değerini verir ve bu, $x$ ile aynı sınıftadır. $\delta$ bir homomorfizmadır: $y_1$ ve $y_2$, $z_1$ ve $z_2$'yi kaldırıyorsa $y_1 + y_2$, $z_1 + z_2$'yi, $ry_1$ de $rz_1$'i kaldırır ve adım 3 doğrusaldır.

::: proof
$\delta$'nın girdiği iki yerde, $\ker c$ ve $\operatorname{coker} a$ üzerinde tamlığı ispatlarız. Diğer yerler @exr:exsq-snake-ends alıştırmasındadır.

$\ker c$ üzerinde. $z = g(y)$ ve $y \in \ker b$ ise adım 1'de bu $y$'yi kullanın: o zaman $b(y) = 0$ olur, yani $x = 0$ ve $\delta(z) = 0$ olur. Tersine, $\delta(z) = 0$ olsun. O zaman adım 3'teki $x$, bir $u \in A$ için $a(u)$'dur. $y - f(u)$ elemanı da $z$'yi kaldırır ve $b(y - f(u)) = f'(x) - f'(a(u)) = 0$ olur. Demek ki $z$, $y - f(u) \in \ker b$ elemanının görüntüsüdür.

$\operatorname{coker} a$ üzerinde. $\delta(z)$, $x$'in sınıfı ise $f'(x) = b(y)$ elemanı $\operatorname{im} b$ içindedir, bu yüzden $\bar f'$, $x$'in sınıfını $0$'a gönderir. Tersine, $\bar f'$ dönüşümü bir $x \in A'$ elemanının sınıfını $0$'a göndersin, yani bir $y \in B$ için $f'(x) = b(y)$ olsun. O zaman $c(g(y)) = g'(b(y)) = g'(f'(x)) = 0$ olur, yani $z = g(y)$ elemanı $\ker c$ içindedir ve bu $y$ ile adım 1'den adım 4'e kadar yapılan işlemler, $x$'in sınıfını $\delta(z)$ olarak verir.
:::

## Tam sayılar üzerinde bir örnek

$m, n \geq 1$ olsun ve $d = \gcd(m, n)$ alalım. $0 \to \mathbb{Z} \xrightarrow{m} \mathbb{Z} \to \mathbb{Z}/m \to 0$ dizisi üzerinde $n$ ile çarpma, kısa tam diziler arasında bir dönüşümdür (@ex:exsq-multiplication). $\mathbb{Z}$ üzerinde çekirdeği $0$, koçekirdeği $\mathbb{Z}/n$'dir. $\mathbb{Z}/m$ üzerinde çekirdeği, $m \mid nx$ olan $x$ elemanlarının kümesidir ve bunun $d$ elemanı vardır. Görüntüsü $(n\mathbb{Z} + m\mathbb{Z})/m\mathbb{Z} = d\mathbb{Z}/m\mathbb{Z}$ ise $m/d$ elemanlıdır, dolayısıyla koçekirdeği $\mathbb{Z}/d$'dir. Yılan dizisi şudur:
$$ 0 \to 0 \to 0 \to \mathbb{Z}/d \xrightarrow{\ \delta\ } \mathbb{Z}/n \xrightarrow{\ m\ } \mathbb{Z}/n \to \mathbb{Z}/d \to 0 . $$
Ortadaki dönüşüm $m$ ile çarpmadır, çünkü $\bar f'$ satırın ilk dönüşümünden doğar. Yani yılan lemması, $\delta$'nın birebir olduğunu ve görüntüsünün $\mathbb{Z}/n$ üzerinde $m$ ile çarpmanın çekirdeği olduğunu söyler. @fig:exsq-snake-example, $m = 4$, $n = 2$ durumunu çizer.

::: figure fig:exsq-snake-example {fig=a6-exsq-snake-example width=0.95}
$0 \to \mathbb{Z} \xrightarrow{4} \mathbb{Z} \to \mathbb{Z}/4 \to 0$ üzerinde $2$ ile çarpma için yılan lemması. Çekirdekler $0$, $0$ ve $\{0, 2\}$'dir ve üç koçekirdeğin mertebesi $2$'dir. Bağlantı dönüşümü $2$'yi $1$'e gönderir, ilk iki koçekirdek arasındaki dönüşüm $0$'dır ve son dönüşüm bir izomorfizmadır. Böylece altı terim $0 \to 0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ olur.
:::

Resimde $z = 2$, $y = 2$ elemanına kaldırılır, sonra $b(y) = 4 = f'(1)$ olur ve $\delta(2)$, $\mathbb{Z}/2$ içinde $1$'in sınıfıdır.

## Yılanı hesaplamak

Sonlu değişmeli gruplarda her adım arama ile yapılabilir ve sonuç kontrol edilebilir.

::: algorithm alg:exsq-snake (Sonlu değişmeli grupların yılanı)
Girdi: devirli grupların toplamı olarak yazılmış $A, B, C, A', B', C'$ sonlu değişmeli grupları ve kısa tam diziler arasındaki bir dönüşümün homomorfizmaları; her biri üreteçlerin görüntüleriyle verilir. Çıktı: @eq:exsq-snake dizisinin altı terimi ve $\delta$ dönüşümü.

1. Satırların kısa tam olduğunu ve karelerin değişmeli olduğunu kontrol edin.
2. $a$, $b$, $c$ dönüşümlerinin çekirdeklerini her elemanı deneyerek listeleyin. Koçekirdekleri, görüntünün her yan kümesinin en küçük elemanıyla listeleyin.
3. Her $z \in \ker c$ için $B$ içinde $g(y) = z$ olan bir $y$ arayın ve $A'$ içinde $f'(x) = b(y)$ olan bir $x$ arayın. $\delta(z)$, $x + \operatorname{im} a$ kümesinin en küçük elemanı olsun.
4. Altı terimin her birinde tamlığı kontrol edin.
:::

::: lean alg:exsq-snake
:::

Adım 3'ün döngüsü `examples/A6/exact` içinde şöyledir:

```go file=examples/A6/exact/exact.go region=snake
imA := a.Image()
for _, z := range s.KerC {
    var y int // 1. lift z to y in B, with g(y) = z
    for y = 0; g.Apply(y) != z; y++ {
    }
    w := b.Apply(y) // 2. g2(b(y)) = c(z) = 0, so w lies in f2(A')
    var x int       // 3. find x in A' with f2(x) = w
    for x = 0; f2.Apply(x) != w; x++ {
    }
    s.Delta[z] = rep(a.To, imA, x) // 4. delta(z) is the class of x
}
```

Testler, düşey dönüşümleri $2$ ile çarpma olan üç diyagramı kontrol eder. $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ üzerinde altı terimin mertebesi $2$'dir ve $\delta(1) = 1$ olur. $0 \to \mathbb{Z}/3 \to \mathbb{Z}/9 \to \mathbb{Z}/3 \to 0$ üzerinde dönüşüm bir izomorfizmadır ve altı terim sıfırdır. Üçüncü diyagram, orta terimi $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ olan parçalanan dizi üzerinde $2$ ile çarpmadır; mertebeler $2, 4, 2, 2, 4, 2$ ve $\delta = 0$ olur. Her durumda mertebeler $|\ker a| \, |\ker c| \, |\operatorname{coker} b| = |\ker b| \, |\operatorname{coker} a| \, |\operatorname{coker} c|$ eşitliğini sağlar. @sec:exsq-index bunu sonlu grupların her tam dizisi için ispatlar.

::: check chk:exsq-snake
1. Adım 3'te $x$ neden tektir?
2. $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ parçalanan dizisi ve $2$ ile çarpma için $\delta$ neden $0$'dır?
3. $m = 6$, $n = 4$ örneğini kullanarak $d$ değerini ve altı terimi bulun.
:::
