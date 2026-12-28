---
title: Alterne grup
source: content/A3-groups/06-symmetric-alternating/05-alt-alternating.md
source_hash: "9fea4094"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alterne grup $A_n$'nin $S_n$ içindeki indeksi 2'dir. Bu kısım, onun üreteçlerini ve eşlenik sınıflarını bulur. İkisi de sonraki kısımdaki basitlik ispatının araçlarıdır.

## 3-devirler üretir

3-devir, @prop:alt-sign-hom gereğince çifttir. İki transpozisyonun çarpımı, 3-devirdir ya da 3-devirlerin çarpımıdır. İki transpozisyon bir noktayı paylaşıyorsa
$$ (a\ b)(a\ c) = (a\ c\ b) , $$
ve ayrıksa
$$ (a\ b)(c\ d) = (a\ b\ c)(b\ c\ d) . $$
İkinci kuralı kontrol etmek için noktaları sağdan sola izleyin: $a \mapsto a \mapsto b$, $b \mapsto c \mapsto a$, $c \mapsto d \mapsto d$ ve $d \mapsto b \mapsto c$.

::: proposition prop:alt-three-cycles-generate (3-devirler üretir)
$n \geq 3$ için 3-devirler $A_n$'yi üretir.
:::

::: proof
3-devirler $A_n$ içindedir. Tersine, $\sigma \in A_n$ olsun. @prop:alt-transpositions-generate ve @prop:alt-sign-hom gereğince $\sigma$, çift sayıda transpozisyonun çarpımıdır. Bunları soldan başlayarak ikişerli gruplayın. Çarpanları eşit olan bir çift $e$'dir, tek bir ortak noktası olan bir çift 3-devirdir ve ayrık transpozisyonlardan oluşan bir çift, yukarıdaki iki kurala göre iki 3-devrin çarpımıdır. Böylece $\sigma$, 3-devirlerin çarpımıdır.
:::

::: lean prop:alt-three-cycles-generate
:::

@exr:alt-three-cycles-proof daha az sayıda 3-devrin yettiğini gösterir: $k = 3, \dots, n$ için $(1\ 2\ k)$ biçimindeki $n - 2$ devir $A_n$'yi üretir.

## Alterne grubun sınıfları

$A_n$, $S_n$ içinde normal olduğundan, bir çift permütasyonun eşleniği de çifttir. Bu yüzden $S_n$'nin her sınıfı ya $A_n$ içindedir ya da dışındadır. Ama $S_n$ içinde eşlenik olan iki çift permütasyon $A_n$ içinde eşlenik olmayabilir, çünkü birini ötekine eşleyen permütasyonların hepsi tek permütasyon olabilir. $A_4$ içinde $(1\ 2\ 3)$ ve $(1\ 3\ 2)$ 3-devirleri bir örnektir. Şimdi bunu gösteriyoruz.

::: proposition prop:alt-class-split (Ayrılan sınıflar)
$n \geq 2$ ve $\sigma \in A_n$ olsun, $K$ da $\sigma$'nın $S_n$ içindeki sınıfı olsun.

1. $C_{S_n}(\sigma)$ merkezleyeni tek (yani çift olmayan) bir permütasyon içeriyorsa $K$, $A_n$'nin tek bir sınıfıdır.
2. $C_{S_n}(\sigma) \subseteq A_n$ ise $K$, $A_n$'nin her biri $|K|/2$ elemanlı iki sınıfının birleşimidir.
:::

::: proof
$C = C_{S_n}(\sigma)$ olsun. $\sigma$'nın $A_n$ içindeki merkezleyeni $C \cap A_n$'dir, bu yüzden @prop:act-class-size gereğince $\sigma$'nın $A_n$ içindeki sınıfı $[A_n : C \cap A_n]$ elemanlıdır.

1. $C$ tek (yani çift olmayan) bir permütasyon içeriyorsa işaret, $C$'yi çekirdeği $C \cap A_n$ olacak şekilde $\{1, -1\}$ üzerine gönderir, yani $|C \cap A_n| = |C|/2$. O zaman $\sigma$'nın $A_n$ içindeki sınıfı $(n!/2)/(|C|/2) = n!/|C| = |K|$ elemanlıdır. Bu sınıf $K$ içindedir, yani $K$'ye eşittir.
2. $C \subseteq A_n$ ise $\sigma$'nın $A_n$ içindeki sınıfı $(n!/2)/|C| = |K|/2$ elemanlıdır. $t = (1\ 2)$ olsun. $S_n$'nin her elemanı $a \in A_n$ için $a$ ya da $at$ biçimindedir, bu yüzden $K$'nin her elemanı $a\sigma a^{-1}$ ya da $a(t\sigma t^{-1})a^{-1}$ biçimindedir. Böylece $K$, $\sigma$'nın ve $t\sigma t^{-1}$'in $A_n$ içindeki sınıflarının birleşimidir. İkisi de $|K|/2$ elemanlıdır, çünkü $t$ ile eşleme, bir sınıfı ötekine götüren bir $A_n$ otomorfizmasıdır. $\sigma$'nın sınıfı $K$'nin tamamı olmadığından bu iki sınıf farklıdır.
:::

::: lean prop:alt-class-split
:::

Merkezleyen, devir tipiyle kolayca test edilir. $\sigma$'nın çift uzunlukta bir devri varsa bu devir $\sigma$ ile değişmelidir ve tek permütasyondur. $\sigma$'nın, sabit noktalar dâhil, uzunluğu aynı $k$ tek sayısı olan iki devri varsa, bunların noktalarının yerini karşılıklı değiştiren $k$ transpozisyonun çarpımı $\sigma$ ile değişmelidir ve tek permütasyondur. İki durumda da sınıf ayrılmaz. Devir uzunlukları tek sayı ve birbirinden farklıysa @prop:alt-class-size formülü $|C_{S_n}(\sigma)| = \prod k$ verir, yani uzunlukların çarpımını. $\sigma$'nın devirlerinin kuvvetleri merkezleyenin bu kadar elemanını verir ve hepsi çifttir. Böylece sınıf ancak ve ancak $\sigma$'nın devir uzunlukları tek sayı ve birbirinden farklıysa ayrılır.

::: example ex:alt-classes-a4 ($A_4$'ün sınıfları)
$S_4$'ün çift sınıflarının tipleri $1+1+1+1$, $2+2$ ve $3+1$'dir ve eleman sayıları $1$, $3$ ve $8$'dir. $2 + 2$ tipinin devirleri çift uzunluktadır, bu yüzden sınıfı bütün kalır. $3 + 1$ tipinin uzunlukları tek sayı ve birbirinden farklıdır, bu yüzden sınıfı 4'er elemanlı iki sınıfa ayrılır:
$$ \{ (1\ 2\ 3), (1\ 4\ 2), (1\ 3\ 4), (2\ 4\ 3) \} \quad\text{ve}\quad \{ (1\ 3\ 2), (1\ 2\ 4), (1\ 4\ 3), (2\ 3\ 4) \} . $$
Böylece $A_4$'ün sınıf denklemi $12 = 1 + 3 + 4 + 4$'tür. Özel olarak $(1\ 2\ 3)$ ve $(1\ 3\ 2)$, $A_4$ içinde eşlenik değildir. İlk iki sınıfın birleşimi $V = \{ e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3) \}$ grubudur, bu yüzden $V$, $A_4$ içinde normaldir.
:::

::: example ex:alt-classes-a5 ($A_5$'in sınıfları)
$S_5$'in çift sınıflarının tipleri $1+1+1+1+1$, $2+2+1$, $3+1+1$ ve $5$'tir (@fig:alt-classes-s5). $2 + 2 + 1$ tipinin devirleri çift uzunluktadır ve $3 + 1 + 1$ tipinin iki sabit noktası vardır, bu yüzden bu sınıflar bütün kalır ve 15 ve 20 elemanlıdır. $5$ tipinde uzunluğu tek sayı olan yalnızca bir devir vardır, bu yüzden 24 tane 5-devir 12'şer elemanlı iki sınıfa ayrılır. Örneğin $(1\ 2\ 3\ 4\ 5)$ ve $(1\ 3\ 5\ 2\ 4) = (1\ 2\ 3\ 4\ 5)^2$, $A_5$'in farklı sınıflarındadır (@exr:alt-inverse-conjugate). Böylece $A_5$'in sınıf denklemi şudur:
$$ 60 = 1 + 15 + 20 + 12 + 12 . $$ {#eq:alt-a5-classes}
:::

::: check chk:alt-alternating
1. $(1\ 2)(3\ 4)(1\ 5)(2\ 3)$ permütasyonunu 3-devirlerin çarpımı olarak yazın.
2. $(1\ 2\ 3)(4\ 5\ 6)$ permütasyonunun $S_6$ içindeki sınıfı $A_6$ içinde ayrılır mı?
3. $(1\ 2\ 3\ 4\ 5\ 6\ 7)$ permütasyonunun $S_7$ içindeki sınıfı $A_7$ içinde ayrılır mı? Parçalar ne kadar büyüktür?
:::
