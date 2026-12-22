---
title: Rasyonel noktası olan kübikler
source: content/T4-elliptic-curves/02-group-law/06-glaw-nagell.md
source_hash: "1485664c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Diofantos ve Euler'in $u^3 + v^3 = k$ kübiklerinde görünürde $y^2$ terimi yoktur. Bu kısım, rasyonel bükümü olan tekil olmayan bir kübiğin, kılık değiştirmiş bir Weierstrass denklemi olduğunu gösterir.

## Bükümü sonsuza taşımak

$K$ üzerinde bir *projektif koordinat değişimi*, $x$, $y$, $z$ yerine bunların katsayıları $K$ içinde olan ve matrisi tersinir olan üç doğrusal formunu koyar. Bu değişim doğruları doğrulara, tekil olmayan kübikleri tekil olmayan kübiklere, bükümleri bükümlere ve $K$-noktalarını $K$-noktalarına götürür.

::: theorem thm:glaw-cubic-to-weierstrass (Rasyonel bükümü olan bir kübik için Nagell indirgemesi)
$C$, $K$ üzerinde tekil olmayan bir düzlem kübiği olsun ve $P \in C(K)$ bir büküm olsun. O zaman $K$ üzerinde bir projektif koordinat değişimi $C$'yi bir Weierstrass denklemine, $P$'yi de $O = [0 : 1 : 0]$ noktasına götürür.
:::

::: proof
$T$, $P$'deki teğet doğru olsun. Katsayıları kübiğin $P$'deki kısmi türevleridir, bu yüzden $T$ doğrusu $K$ üzerinde tanımlıdır.

Adım 1: koordinatları seçin. Yeni $z$ formu $T$ doğrusunu tanımlasın. Yeni $x$, $P$'de sıfır olsun ve $z$'den bağımsız olsun. Ayrıca $y(P) \neq 0$ olsun. O zaman $P = [0 : 1 : 0]$ olur ve $T$ doğrusu $z = 0$ olur.

Adım 2: biçimi okuyun. $T$, $C$'yi yalnızca $P$'de kestiği için $C$'nin $F$ kübik formu, $c \neq 0$ olmak üzere $F(x, y, 0) = cx^3$ koşulunu sağlar. Yani şu yazılabilir:
$$ F = cx^3 + dy^2z + exyz + fyz^2 + gx^2z + hxz^2 + mz^3 . $$ {#eq:glaw-nagell-form}
$P$'de sıfırdan farklı olabilen tek kısmi türev $F_z = d$'dir, dolayısıyla $d \neq 0$ olur.

Adım 3: ölçekleyin. $z = 1$ haritasında $x = -\tfrac{d}{c}X$ ve $y = \tfrac{d}{c}Y$ koyun. O zaman $cx^3 = -\tfrac{d^3}{c^2}X^3$ ve $dy^2 = \tfrac{d^3}{c^2}Y^2$ olur. $F$'yi $d^3/c^2$'ye bölmek şunu verir:
$$ Y^2 + a_1XY + a_3Y = X^3 + a_2X^2 + a_4X + a_6 , $$
burada katsayılar şunlardır:
$$ a_1 = -\frac{e}{d} , \quad a_2 = -\frac{g}{d} , \quad a_3 = \frac{cf}{d^2} , \quad a_4 = \frac{ch}{d^2} , \quad a_6 = -\frac{c^2m}{d^3} . $$
Bu bir Weierstrass denklemidir ve $y$ ekseni yönündeki sonsuzdaki $P$ noktası, onun $O$ noktasıdır.
:::

Büküm önemlidir, çünkü $O$ bir bükümdür ve doğrusal bir değişim bükümleri bükümlere götürür. Büküm olmayan bir rasyonel noktası olan kübiğin de bir Weierstrass modeli vardır, ama değişim artık doğrusal değildir. Nagell bu durum için de bir yöntem verdi [@nagell1928] ve @exr:glaw-nagell onu izler.

Değişim doğruları doğrulara ve $P$'yi $O$'ya götürdüğü için, sıfırı $P$ olan $C(K)$ kiriş-teğet grubunu @def:glaw-group grubuna taşır.

## Fermat kübiği

$k \in \mathbb{Q}$, $k \neq 0$ olmak üzere $u^3 + v^3 = kw^3$ denklemini alın. $k = 1$ için bu Fermat kübiğidir (@fig:glaw-fermat-cubic). $[1 : -1 : 0]$ noktasındaki gradyan $(3, 3, 0)$'dır, dolayısıyla teğet $u + v = 0$ doğrusudur. Bu doğru kübiği $-kw^3 = 0$ olduğu yerde, yani $[1 : -1 : 0]$ noktasında üç kez keser. Demek ki bu nokta rasyonel bir bükümdür.

@thm:glaw-cubic-to-weierstrass teoreminin ispatı koordinatları verir. Teğeti kesen $z = u + v$, bükümde sıfır olan $x = w$ ve $y = u - v$ alın. O zaman $u = (y + z)/2$ ve $v = (z - y)/2$ olur ve
$$ u^3 + v^3 = (u + v)\big( (u + v)^2 - 3uv \big) = z \cdot \frac{z^2 + 3y^2}{4} . $$
Kübik, $-4kx^3 + 3y^2z + z^3 = 0$ olur. Bu denklem $c = -4k$, $d = 3$ ve $m = 1$ ile @eq:glaw-nagell-form biçimindedir. Adım 3 ve $\lambda = \tfrac13$ ile bir ölçekleme, doğrudan da kontrol edilebilen şu önermeyi verir.

::: proposition prop:glaw-fermat-cubic (Weierstrass denklemi olarak Fermat kübiği)
$k \in \mathbb{Q}$, $k \neq 0$ olsun. Şu dönüşümleri ele alalım:
$$ (u, v) \mapsto (X, Y) = \left( \frac{12k}{u + v}, \frac{36k(u - v)}{u + v} \right) , \qquad (X, Y) \mapsto (u, v) = \left( \frac{36k + Y}{6X}, \frac{36k - Y}{6X} \right) $$
Bunlar, $u^3 + v^3 = k$ eğrisinin rasyonel noktaları ile şu eğrinin $O$ dışındaki rasyonel noktaları arasında birbirinin tersi olan birebir örten dönüşümlerdir:
$$ Y^2 = X^3 - 432k^2 $$ {#eq:glaw-fermat-model}
Kübiğin sonsuzdaki $[1 : -1 : 0]$ noktası $O$'ya karşılık gelir.
:::

::: proof
Afin kübiğin bir rasyonel noktasında $u + v \neq 0$ olur, çünkü $u + v = 0$ olsaydı $u^3 + v^3 = 0 \neq k$ çıkardı. @eq:glaw-fermat-model eğrisinin bir rasyonel noktasında $X \neq 0$ olur, çünkü $X = 0$ olsaydı $Y^2 = -432k^2 < 0$ çıkardı. Demek ki iki dönüşüm de tanımlıdır.

$(X, Y)$, @eq:glaw-fermat-model üzerinde olsun ve $(u, v)$ onun görüntüsü olsun. O zaman $u + v = 12k/X$ ve $uv = (1728k^2 - X^3)/(36X^2)$ olur. Dolayısıyla $(u + v)^2 - 3uv = X/12$ ve $u^3 + v^3 = k$ bulunur.

$u - v = Y/(3X)$ olduğundan birinci dönüşüm $(u, v)$'yi tekrar $(X, Y)$'ye gönderir. Ters sırada, $(36k + Y)/(6X) = 72ku/(72k) = u$ olur ve aynı biçimde ikinci koordinat $v$ çıkar. Birinci dönüşümün görüntüsü @eq:glaw-fermat-model üzerindedir, çünkü dönüşümler yukarıdaki koordinat değişiminden gelir ve bu değişim $[1 : -1 : 0]$ noktasını $O$'ya götürür.
:::

$k = 1$ için model $Y^2 = X^3 - 432$ olur ve $j = 0$'dır. $(1, 0)$ ve $(0, 1)$ noktaları $(12, 36)$ ve $(12, -36)$ noktalarına gider. Euler, $u^3 + v^3 = w^3$ denkleminin sıfırdan farklı tam sayılarda çözümü olmadığını ispatladı [@weil1984]. Bu bölümün diliyle Euler'in teoremi, $Y^2 = X^3 - 432$ eğrisinin tam olarak üç rasyonel noktası olduğunu söyler: $O$ ve $(12, \pm 36)$. $(12, 36)$ noktasındaki eğimi 6 olan teğet eğriyi yalnızca orada keser, bu yüzden $2(12, 36) = (12, -36)$ olur ve grup mertebesi 3 olan devirli bir gruptur.

## İki rasyonel küpün toplamları

Hangi rasyonel sayılar iki rasyonel küpün toplamıdır? Modelde $u$ ile $v$'nin yer değiştirmesi, $P \mapsto -P$ dönüşümüdür.

::: example ex:glaw-sum-cubes-nine (9 sayısı)
$u^3 + v^3 = 9$ eğrisinin $(1, 2)$ noktası, $Y^2 = X^3 - 34992$ üzerinde $P = (36, -108)$ noktasına gider. O zaman $2P = (252, 3996)$ noktası $(20/7, -17/7)$ noktasına geri döner ve şu eşitlik sağlanır:
$$ \left( \frac{20}{7} \right)^3 + \left( -\frac{17}{7} \right)^3 = \frac{8000 - 4913}{343} = \frac{3087}{343} = 9 . $$
Sonra $3P = (73, -595)$ noktası $u = -271/438$ ve $v = 919/438$ üçüncü çözümünü verir.
:::

::: example ex:glaw-sum-cubes-seven (7 sayısı)
$u^3 + v^3 = 7$ kübiğinin $(2, -1)$ noktası vardır. Bu nokta $Y^2 = X^3 - 21168$ üzerinde $P = (84, 756)$ noktasına gider. O zaman $2P = (28, 28)$ noktası $(5/3, 4/3)$ noktasına geri döner ve gerçekten $125 + 64 = 7 \cdot 27$ olur. Sonra $3P = (57, -405)$ noktası $(-17/38, 73/38)$ verir.
:::

7 sayısı iki pozitif tam sayı küpünün toplamı değildir, ama grup işlemi iki adımda iki pozitif rasyonel küp bulur. Tek bir çözüm, burulma noktası değilse sonsuz sayıda çözüm üretir.

::: figure fig:glaw-fermat-cubic {fig=t4-glaw-fermat-cubic width=0.95}
Solda: gerçek Fermat kübiği $u^3 + v^3 = 1$ ve asimptotu $u + v = 0$. Bu doğru, sonsuzdaki $[1 : -1 : 0]$ bükümündeki teğettir. Sağda: Weierstrass modeli $Y^2 = X^3 - 432$. Soldaki $(1, 0)$ ve $(0, 1)$ noktaları sağdaki $(12, 36)$ ve $(12, -36)$ noktalarına, sonsuzdaki büküm de $O$'ya karşılık gelir.
:::

::: check chk:glaw-nagell
1. @eq:glaw-nagell-form içinde $d \neq 0$ neden doğrudur?
2. $Y^2 = X^3 - 432 \cdot 81$ eğrisinin hangi noktası, $u^3 + v^3 = 9$ denkleminin $(2, 1)$ çözümüne karşılık gelir?
3. $(u, v) \mapsto (v, u)$ dönüşümü modelde ne yapar?
:::
