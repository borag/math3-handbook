---
title: Bir ispat nasıl okunur
source: content/F1-proofs/12-lean-proofs/01-reading-proofs.md
source_hash: "2564dcc6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İspat, bir hikâye gibi okunmaz. Bir hikâye, ilk satırdan son satıra kadar konuşma hızında bir kez okunabilir. Bir ispat ise kalemle, birden çok kez ve çoğu zaman basıldığı sırayla değil okunur. Bu kısım dört adımlı bir yöntem verir: hedefi bulun, planı bulun, her adımı kontrol edin ve adımları bir örnekte test edin. Yöntemi, sonsuz sayıda asal sayı olduğunu gösteren ispata uygularız. Bölüm 9 bunu kâğıt üzerinde, asalların bir çarpımıyla ispatlamıştı. @exr:pc-lean-euclid ise çarpımın yerine $n! + 1$ kullanan bir Lean ispatı vermişti. Burada, bu Lean ispatının izlediği kâğıt üzerindeki ispatı okuyoruz.

İşte ispat, bir kitabın basacağı biçimde. $\mathbb{N}$ içindeki tek bölenleri 1 ve $p$ olan bir $p \geq 2$ doğal sayısına asal dendiğini ve $n! = 1 \cdot 2 \cdots n$ olduğunu hatırlayın.

::: example ex:lp-euclid (Okunacak bir ispat)
*İddia.* Her $n$ doğal sayısı için $p > n$ olacak şekilde bir $p$ asalı vardır.

*İspat.* $n \in \mathbb{N}$ olsun ve $m = n! + 1$ olsun. O zaman $m \geq 2$ olur, bu yüzden $m$'nin bir $p$ asal böleni vardır. $p \leq n$ olduğunu varsayalım. O zaman $p$, $n!$ sayısının çarpanlarından biridir, yani $p \mid n!$ olur. Ayrıca $p \mid m$ olduğundan $p \mid m - n! = 1$ elde ederiz. Bu, bir asal için imkânsızdır. Dolayısıyla $p > n$ olur.
:::

İddia, sonsuz sayıda asal olduğunu söyler ve @thm:infinitely-many-primes bunu Öklid'in bir teoremi olarak ispatlar. İspat beş cümleden oluşur ve her cümle biraz iş gizler. Onu dört adımla okuyun.

## Adım 1: hedefi bulun

İspatı okumadan önce önermeyi Bölüm 2'nin diliyle yazın. Hangi nesneler verilmiş, ne varsayılmış ve ne gösterilmeli? Burada önerme şudur:
$$ \forall n \in \mathbb{N} \; \exists p \; (p \text{ asal} \wedge p > n) . $$
Demek ki ispat keyfî bir $n$ ile başlamalı ve $n$'ye bağlı, iki özelliği olan bir $p$ üretmelidir. Hedef bir varlık önermesidir, bu yüzden ispat bir şey kurmalı veya bulmalıdır. $p$'nin seçildiği yeri arayın ve $p$'nin kontrol edilecek iki özelliğini arayın.

Önermenin ne söylemediğine de dikkat edin. $n! + 1$ sayısının asal olduğunu söylemez ve $p$'nin ne kadar büyük olduğunu da söylemez. Önermenin söylediğinden fazlasını bekleyen bir okuyucu, onu ispatta boşuna arar.

## Adım 2: planı bulun

Plan, ispatın biçimidir: Bölüm 3'ün hangi yöntemini kullandığı ve hangi nesnenin veya fikrin işi yaptığı. Birçok ispat planı ilk sözcüklerinde duyurur. “$n \in \mathbb{N}$ olsun” ifadesi, tüm $n$ için bir önermenin doğrudan ispatını duyurur. “$p \leq n$ olduğunu varsayalım” ifadesi, daha büyük ispatın içinde $p > n$ iddiasının çelişkiyle ispatını duyurur. Fikir, $m = n! + 1$ sayısıdır: 2'den $n$'ye kadar hiçbir sayı onu bölmeyecek biçimde seçilmiştir.

Planı, @fig:proof-outline içindeki gibi bir hedefler ağacı olarak çizmek yardımcı olur. Kök, önermedir. İspatın her adımı bir hedefi daha küçük hedeflerle değiştirir, ta ki her yaprak bildiğiniz bir olgu olana kadar. Ağaç, ispatın hangi parçasının hangi iddiayı ispatladığını ve ispatın daha önceki hangi olguları kullandığını gösterir.

::: figure fig:proof-outline {fig=f1-proof-outline width=1.0}
@ex:lp-euclid ispatının bir hedefler ağacı olarak gösterimi. Kök, önermedir. Her ok ispatın bir adımıdır ve iki ok, adımı yapan ispat sözcüklerini taşır. Boyalı yapraklar, ispatın kullandığı olgulardır ve çarpı işaretli kutu çelişkidir.
:::

## Adım 3: her adımı kontrol edin

Şimdi her cümleyi okuyun ve her biri için şunu sorun: bu neden doğru? Cevap bir tanım, daha önceki bir sonuç veya aynı ispatın daha önceki bir satırıdır. Nedeni kenara yazın. Yukarıdaki ispat için:

1. “$m \geq 2$”: $n! \geq 1$ olduğundan, $n$ üzerinden tümevarımla.
2. “$m$'nin bir $p$ asal böleni vardır”: bu, $m \geq 2$ olan tüm sayılar hakkında bir sonuçtur. Güçlü tümevarımla ispatlanır (@thm:strong-induction): ya $m$ asaldır ya da $2 \leq a < m$ olmak üzere $m = ab$ olur ve $a$'nın bir asal böleni vardır, bu bölen de $m$'yi böler.
3. “$p$, $n!$ sayısının çarpanlarından biridir”: çünkü $2 \leq p \leq n$.
4. “$p \mid m - n!$”: $p \mid a$ ve $p \mid b$ ise $p \mid a - b$ olur, çünkü $a = pk$ ve $b = pl$ için $a - b = p(k - l)$ olur.
5. “bir asal için imkânsızdır”: 1'in böleni 1'dir ve bir asal en az 2'dir.

Dikkatli bir okuyucunun durduğu adım 2'dir. İspat bunu bilinen bir sonuç olarak kullanır ve bunu bilmeyen bir okuyucu onu aramalı veya ispatlamalıdır. Bir ders kitabında böyle bir adım kaynağını göstermelidir, burada bu kaynak Bölüm 9 ve oradaki @def:prime tanımıdır. Kendi ispatlarınızda, bir sınıf arkadaşınızın duracağı her adımın bir nedeni olmalıdır.

## Adım 4: bir örnekte test edin

İspatı küçük sayılarla çalıştırın. $n = 3$ için: $m = 3! + 1 = 7$ asaldır, bu yüzden $p = 7 > 3$ olur. $n = 4$ için: $m = 25$ olur ve tek asal böleni $p = 5 > 4$ sayısıdır. $n = 5$ için: $m = 121 = 11^2$ olur ve $p = 11 > 5$ olur.

$n = 4$ örneği, ispatın neden $m$'nin kendisini değil, $m$'nin bir asal bölenini aldığını gösterir: $n! + 1$ asal olmak zorunda değildir. Bu testi atlayan bir okuyucu ispatı “$n! + 1$ yeni bir asaldır” diye hatırlayabilir ve bu yanlıştır. Bir ispatı test etmek, onda bir hata bulmanın da en iyi yoludur. Bir adım bir örnekte başarısız olursa, iddia doğru olsa bile o adım yanlıştır.

::: check chk:lp-read
1. @prop:comp-surjective önermesinin hedefini, adım 1'deki gibi niceleyicilerle yazın.
2. @ex:lp-euclid ispatında çelişkiyle ispatı hangi cümle başlatır ve hangi cümle bitirir?
3. İspatı $n = 6$ için çalıştırın. Hangi $p$ asalını verir?
:::
