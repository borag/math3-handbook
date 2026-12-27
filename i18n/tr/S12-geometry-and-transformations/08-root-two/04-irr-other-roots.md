---
title: Diğer kökler
source: content/S12-geometry-and-transformations/08-root-two/04-irr-other-roots.md
source_hash: "9373b171"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sqrt{3}$ bir kesir midir? $\sqrt{2}$ için yapılan ispat çift sayıları, yani 2'nin katlarını kullanıyordu. $\sqrt{3}$ için 3'ün katlarına ihtiyacımız var ve asal çarpanlar, her kök için aynı anda işleyen bir ispat verir.

Şunu hatırlayın: $n > 1$ olan her doğal sayının bir asal çarpanlara ayrılışı vardır ve $n$'nin her çarpan ağacı aynı asal sayıları aynı üslerle verir. Bir $m^2$ tam karesinin ayrılışı, $m$'nin ayrılışının iki kez yazılmasıdır. Bu yüzden bir tam karenin ayrılışında her üs çifttir ve yalnızca bütün üsleri çift olan bir sayı tam karedir. @fig:irr-pairs bunu asal çarpanlar için kartlarla gösteriyor.

::: figure fig:irr-pairs {fig=s12-irr-pairs width=0.8}
(a) $36 = 2 \cdot 2 \cdot 3 \cdot 3$ sayısının asal çarpanları ikişer ikişer eşleşir, bu yüzden 36, $2 \cdot 3 = 6$ sayısının karesidir. (b) $40 = 2 \cdot 2 \cdot 2 \cdot 5$ sayısının asal çarpanlarından bir 2 ve bir 5 eşsiz kalır, bu yüzden 40 tam kare değildir.
:::

::: theorem thm:irr-whole-root (Bir doğal sayının kökü)
$n$ bir doğal sayı olsun. $n$ bir tam kare sayı ise $\sqrt{n}$ bir doğal sayıdır. $n$ bir tam kare sayı değilse $\sqrt{n}$ irrasyoneldir.
:::

::: proof
Bir $m$ doğal sayısı için $n = m^2$ ise $\sqrt{n} = m$ olur. Şimdi $n$, tam kare olmayan bir doğal sayı olsun, yani $n > 1$. $\sqrt{n}$ sayısının rasyonel olduğunu varsayın. Bu sayı pozitiftir, bu yüzden $p$ ve $q \ge 1$ doğal sayıları için $\sqrt{n} = \frac{p}{q}$ olur. O zaman $p^2 = n q^2$ olur. Bir $r$ asal sayısı alın ve her iki tarafta kaç kez çarpan olarak geçtiğini sayın. $p^2$ içinde ve $q^2$ içinde $r$ çarpanlarının sayısı çifttir. Sağ tarafta $r$ çarpanlarının sayısı, $n$ içindeki sayı ile $q^2$ içindeki çift sayının toplamıdır. İki taraf aynı sayıdır ve aynı ayrılışa sahiptir, bu yüzden $n$ içindeki $r$ çarpanlarının sayısı da çifttir. Bu her $r$ asal sayısı için doğrudur, bu yüzden $n$ tam karedir. Bu, $n$'nin seçimiyle çelişir. Demek ki $\sqrt{n}$ bir kesir değildir ve irrasyoneldir.
:::

::: example ex:irr-roots (Rasyonel mi, irrasyonel mi?)
1. $\sqrt{40}$ irrasyoneldir, çünkü $40 = 2^3 \cdot 5$ sayısında tek sayı olan üsler vardır. @sec:sqr-between içinde ondalık basamaklarının hiç bitmemesinin nedeni budur.
2. $\sqrt{9} = 3$ ve $\sqrt{144} = 12$ rasyoneldir.
3. $\sqrt{72}$ irrasyoneldir, çünkü $72 = 2^3 \cdot 3^2$ sayısında tek sayı olan 3 üssü vardır.
4. $\sqrt{0.25} = 0.5 = \frac{1}{2}$ rasyoneldir, çünkü $0.25 = \frac{1}{4}$ ve $\left(\frac{1}{2}\right)^2 = \frac{1}{4}$.
:::

Böylece $\sqrt{1}, \sqrt{2}, \ldots, \sqrt{20}$ kökleri arasında yalnızca $\sqrt{1}$, $\sqrt{4}$, $\sqrt{9}$ ve $\sqrt{16}$ rasyoneldir. Diğer on altısı irrasyoneldir.

## Toplamlar ve çarpımlar

Tek bir irrasyonel sayıdan yola çıkarak başka birçok irrasyonel sayı yapabiliriz.

::: proposition prop:irr-sum (Rasyonel artı irrasyonel)
$r$ bir rasyonel sayı ve $x$ bir irrasyonel sayı olsun. O zaman $r + x$ irrasyoneldir ve $r \ne 0$ için $r \cdot x$ irrasyoneldir.
:::

::: proof
$r + x = s$ sayısının rasyonel olduğunu varsayın. O zaman $x = s - r$ olur ve iki rasyonel sayının farkı rasyoneldir. Bu, $x$'in irrasyonel olmasıyla çelişir. Çarpım için $r \cdot x = s$ sayısının rasyonel olduğunu varsayın. O zaman $x = s \div r$ olur ve bu da rasyoneldir, ki bu imkânsızdır.
:::

Böylece $1 + \sqrt{2}$, $3\sqrt{2}$ ve $\frac{\sqrt{2}}{2}$ irrasyoneldir. Ama iki irrasyonel sayı rasyonel bir sonuç verebilir.

::: pitfall pit:irr-product (İrrasyonel çarpı irrasyonel)
İki irrasyonel sayının çarpımının her zaman irrasyonel olduğu yanlıştır. $\sqrt{2}$ sayısı irrasyoneldir ama $\sqrt{2} \cdot \sqrt{2} = 2$ olur. Ayrıca $\sqrt{2} \cdot \sqrt{8} = \sqrt{16} = 4$ olur. Aynı biçimde $\sqrt{2} + \left(-\sqrt{2}\right) = 0$, iki irrasyonel sayının toplamıdır.
:::

## Pi sayısı

[[pi-ratio|Pi sayısı]], $\pi$, bir çemberin çevre uzunluğunun çapına bölümüdür. Bu sayıyı $\pi \approx 3.14$ değeriyle tanımıştınız. O da irrasyoneldir: hiçbir kesir $\pi$'ye eşit değildir. $\frac{22}{7} \approx 3.1429$ kesri yakındır ama eşit değildir. Bu temel bilginin ispatı bu kitabın sunduğundan çok daha fazlasını gerektirir, bu yüzden onu ispatsız veriyoruz.

::: pitfall pit:irr-calculator (Ekranda uzun bir ondalık gösterim)
Bir hesap makinesi $\frac{1}{7} = 0.142857143$ ve $\sqrt{2} = 1.414213562$ gösterir. İkisi de örüntüsü olmayan uzun ondalık gösterimler gibi görünür. Ama $\frac{1}{7}$ rasyoneldir: rakamları 142857 devriyle tekrar eder ve ekran bunu göstermek için çok kısadır. Bir sayının rasyonel olup olmadığını ekrandan anlayamazsınız. Bir ispata ihtiyacınız vardır.
:::

::: check chk:irr-other-roots
1. Şu sayılardan hangileri rasyoneldir: $\sqrt{49}$, $\sqrt{50}$, $\sqrt{121}$, $\sqrt{200}$?
2. $5 + \sqrt{3}$ rasyonel midir? Bir gerekçe verin.
3. Çarpımı 3 olan iki irrasyonel sayı bulun.
:::
