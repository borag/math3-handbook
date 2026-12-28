---
title: Cetvel ve bir doğrunun iki tarafı
source: content/S16-euclidean-geometry/01-what-is-a-proof/03-prf-ruler.md
source_hash: "3a3c6b01"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir cetvel bir doğru üzerine sayılar koyar ve iki işaret arasındaki uzaklık, sayılarının farkıdır. İkinci aksiyomumuz bunu geometrinin bir kuralı yapar. Geometriyi gerçek sayılara bağlar, böylece önceki kitapların bütün cebrini kullanabiliriz.

::: definition def:prf-axiom-ruler (Aksiyom 2: cetvel)
(a) Herhangi iki $A$ ve $B$ noktasına, $A$'dan $B$'ye uzaklık olan bir $AB \ge 0$ sayısı karşılık gelir. Bu sayı için $AB = BA$ olur ve $AB = 0$ yalnızca $A = B$ iken olur.

(b) Her doğrunun noktaları gerçek sayılarla eşlenebilir: her nokta tek bir sayıyla, her sayı tek bir noktayla eşleşir. Eşleme şöyledir: doğrunun, sayıları $p$ ve $q$ olan herhangi iki $P$ ve $Q$ noktası için şu eşitlik sağlanır:
$$ PQ = |p - q|. $$

(c) Bir doğrunun farklı iki $A$ ve $B$ noktası için eşleme öyle seçilebilir ki $A$ noktasının sayısı 0, $B$ noktasının sayısı pozitif olur.
:::

(b)'deki gibi bir eşleme, doğru üzerinde bir cetveldir ve bir noktanın sayısı, bu cetveldeki koordinatıdır. (c) maddesi, cetvelin sıfırını istediğimiz noktaya koyabileceğimizi ve cetveli istediğimiz yöne çevirebileceğimizi söyler. @fig:prf-ruler üç noktalı bir cetveli gösteriyor.

::: figure fig:prf-ruler {fig=s16-prf-ruler width=1.0}
Bir doğru üzerinde cetvel. $A$, $B$ ve $C$ noktalarının sayıları $-1$, $1.5$ ve $4$'tür, bu yüzden $AB = 2.5$, $BC = 2.5$ ve $AC = 5$.
:::

## Arasında

::: definition def:prf-between (Arasında)
$A$, $B$ ve $C$ farklı üç doğrusal nokta olsun. Bu noktalar için şu eşitlik sağlanıyorsa $B$ noktası $A$ ile $C$ **arasında**dır:
$$ AB + BC = AC. $$
:::

@fig:prf-ruler içinde $AB + BC = 2.5 + 2.5 = 5 = AC$ olduğundan $B$, $A$ ile $C$ arasındadır. Tanım yalnızca uzaklıkları kullanır, ama bir cetvelle sayılar hakkında bir ifadeye dönüşür.

::: proposition prop:prf-between-numbers (Cetvel üzerinde arasında)
$A$, $B$ ve $C$ bir doğrunun farklı noktaları olsun ve bir cetvel üzerindeki sayıları $a$, $b$ ve $c$ olsun. O zaman $B$ noktası, ancak ve ancak $b$ sayısı $a$ ile $c$ arasındaysa, yani $a < b < c$ ya da $c < b < a$ ise, $A$ ile $C$ arasındadır.
:::

::: proof
Aksiyom 2'ye göre $AB + BC = |a - b| + |b - c|$ ve $AC = |a - c|$ olur. $a < b < c$ ise $|a - b| + |b - c| = (b - a) + (c - b) = c - a = |a - c|$ olur. $c < b < a$ durumu işaretler değiştirilerek aynı biçimde gösterilir. $b$, $a$ ile $c$ arasında değilse, örneğin $b > a$ ve $b > c$ ise $|a - b| + |b - c| = (b - a) + (b - c)$ olur. Bu sayı, $c - a$ ya da $a - c$ olan $|a - c|$ değerinden büyüktür, çünkü $b > c$ ve $b > a$'dır. $b < a$ ve $b < c$ durumu da aynıdır.
:::

Farklı üç sayıdan yalnızca biri öbür ikisinin arasındadır. Bu yüzden önerme hemen şunu verir:

::: corollary cor:prf-one-between (Arasında olan tek nokta)
Farklı üç doğrusal noktadan yalnızca biri öbür ikisinin arasındadır.
:::

Şimdi bir doğrunun noktalarından oluşan şekilleri tanımlayabiliriz.

::: definition def:prf-segment-ray (Doğru parçaları ve ışınlar)
$A$ ve $B$ farklı noktalar olsun. $AB$ doğru parçası, $A$ noktasından, $B$ noktasından ve $A$ ile $B$ arasındaki bütün noktalardan oluşur. Uzunluğu, $AB$ uzaklığıdır. $AB$ ışını, $AB$ doğru parçasının noktalarından ve $B$ noktasının $A$ ile $C$ arasında olduğu bütün $C$ noktalarından oluşur. $A$ noktası ışının başlangıcıdır. $O$ noktası $A$ ile $B$ arasındaysa $OA$ ve $OB$ ışınlarına **zıt ışınlar** denir.
:::

$A$ noktası 0'da, $B$ noktası pozitif bir sayıda olacak biçimde bir cetvel koyun. O zaman $AB$ doğru parçası, sayıları 0'dan $B$'nin sayısına kadar olan noktaların kümesidir ve $AB$ ışını, sayıları $\ge 0$ olan noktaların kümesidir. $O$ noktasından çıkan iki zıt ışın birlikte bütün doğruyu oluşturur.

::: proposition prop:prf-midpoint (Her doğru parçasının tek bir orta noktası vardır)
Herhangi bir $AB$ doğru parçası için, $A$ ile $B$ arasında olan ve $AM = MB$ eşitliğini sağlayan tek bir $M$ noktası vardır. Bu nokta, $AB$ doğru parçasının orta noktasıdır.
:::

::: proof
Aksiyom 2 (c) ile $AB$ doğrusu üzerine, $A$ noktası 0'da ve $B$ noktası $b > 0$ sayısında olacak biçimde bir cetvel koyun. @prop:prf-between-numbers uyarınca, sayısı $m$ olan bir $M$ noktası, ancak ve ancak $0 < m < b$ ise $A$ ile $B$ arasındadır. Böyle bir $m$ için $AM = m$ ve $MB = b - m$ olur. Bu yüzden $AM = MB$, $m = b - m$ demektir, yani $m = \frac{b}{2}$ bulunur. Bu sayı 0 ile $b$ arasındadır, dolayısıyla orta nokta vardır. Başka hiçbir sayı bu eşitliği sağlamaz, dolayısıyla orta nokta tektir.
:::

İspat bu kısmın yöntemini gösterir: doğru üzerine bir cetvel koyun ve soruyu sayılar hakkında bir soruya çevirin.

## Bir doğrunun iki tarafı

Bir doğru düzlemi iki parçaya ayırır. Bir parçadan öbürüne geçmek için doğrunun üzerinden geçmeniz gerekir. Üçüncü aksiyom budur.

::: definition def:prf-axiom-plane (Aksiyom 3: bir doğrunun iki tarafı)
Bir $\ell$ doğrusu üzerinde olmayan noktalar, $\ell$ doğrusunun iki tarafı olan iki küme oluşturur ve şunlar sağlanır:

(a) $P$ ve $Q$ noktaları $\ell$ doğrusunun aynı tarafındaysa $PQ$ doğru parçası $\ell$ doğrusunu kesmez;

(b) $P$ ve $Q$ noktaları $\ell$ doğrusunun farklı taraflarındaysa $PQ$ doğru parçası $\ell$ doğrusunu keser.
:::

S14'te bir doğrunun bir tarafı, $y > 2x + 1$ gibi bir eşitsizlikle verilen bir yarı düzlemdi. Burada taraflar, koordinat kullanmadan bir aksiyomdan gelir. @fig:prf-sides içinde görüldüğü gibi, $\ell$ üzerinde olmayan her nokta iki taraftan yalnızca birindedir.

::: figure fig:prf-sides {fig=s16-prf-sides width=0.49}
$\ell$ doğrusu ve iki tarafı. $P$ ve $Q$ 1. taraftadır ve $PQ$, $\ell$ doğrusunu kesmez. $R$ 2. taraftadır ve $PR$, $\ell$ doğrusunu $X$ noktasında keser.
:::

::: example ex:prf-sides-chain (İki geçiş sizi geri getirir)
$A$ ve $B$ noktaları bir $\ell$ doğrusunun farklı taraflarında, $B$ ve $C$ noktaları da $\ell$ doğrusunun farklı taraflarında olsun. $A$ ve $C$ noktalarının aynı tarafta olduğunu ispatlayalım.

Yalnızca iki taraf vardır. $A$ noktası $B$'nin tarafında değildir, bu yüzden öbür taraftadır. $C$ noktası da $B$'nin tarafında değildir, bu yüzden o da aynı öbür taraftadır. Böylece $A$ ve $C$ noktaları $\ell$ doğrusunun aynı tarafındadır ve Aksiyom 3 (a) uyarınca $AC$ doğru parçası $\ell$ doğrusunu kesmez.
:::

::: check chk:prf-ruler
1. Bir cetvel üzerinde $P$ noktasının sayısı $-3$, $Q$ noktasının sayısı $5$'tir. $PQ$ uzaklığını ve $PQ$ doğru parçasının orta noktasının sayısını bulun.
2. $A$, $B$ ve $C$ doğrusal noktalardır; $AB = 4$, $BC = 7$ ve $AC = 3$'tür. Hangi nokta öbür ikisinin arasındadır?
3. $A$ noktası $AB$ ışınının bir noktası mıdır? $B$ noktası $BA$ ışınının bir noktası mıdır?
4. $P$ ve $Q$ noktaları $\ell$ doğrusunun aynı tarafında, $Q$ ve $R$ noktaları farklı taraflarındadır. $PR$ doğru parçası $\ell$ doğrusunu keser mi?
:::
