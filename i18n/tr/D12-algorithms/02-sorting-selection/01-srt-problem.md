---
title: Sıralama problemi
source: content/D12-algorithms/02-sorting-selection/01-srt-problem.md
source_hash: "fa633aaa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Notlarına göre sıralanmış bir öğrenci listesi, tarihlerine göre sıralanmış bir dosya listesi, alfabetik sırada dizilmiş bir sözlüğün kelimeleri: her biri bir anahtara göre sıralanmış kayıtlardan oluşan bir listedir. Bu kısım problem için kullanılacak sözcükleri belirler ve D1'deki iki sıralama yöntemini hatırlatır.

## Anahtarlar, kayıtlar ve karşılaştırmalar

Girdi, bir dizide tutulan $n$ kayıttan oluşan $a_0, a_1, \dots, a_{n-1}$ dizisidir. Her kaydın bir [anahtar]{.idx} değeri vardır ve anahtarlar, tam sayılar ya da alfabetik sıradaki kelimeler gibi, tam sıralı bir kümeden gelir. Kayıt başka veriler de taşıyabilir ve bu veriler anahtarıyla birlikte yer değiştirir. Diziyi sıralamak, kayıtları anahtarlar azalmayan sırada olacak biçimde permüte etmek demektir. İki kaydın anahtarları eşit olabilir ve bu durumda iki sıra da doğrudur.

[Karşılaştırmalı sıralama]{.idx} anahtarlar hakkında yalnızca ikisini karşılaştırarak bilgi edinir: $a_i \le a_j$ olup olmadığını sorar ve evet ya da hayır cevabını alır. D1'deki eklemeli sıralama ve birleştirmeli sıralama karşılaştırmalı sıralamalardır. Karşılaştırmalı sıralamanın maliyeti karşılaştırmalarla sayılır. Kelime RAM'in (@def:amz-word-ram) diğer adımları, bu bölümdeki her yöntem için en çok karşılaştırma sayısının sabit katı kadardır. @sec:srt-linear bu modelden çıkar: anahtarları tam sayı olarak, bir dizinin indisleri olarak kullanır.

Adım sayısının yanı sıra bir sıralama yönteminin iki özelliği uygulamada önem taşır.

::: definition def:srt-stable (Kararlı ve yerinde sıralamalar)
Eşit anahtarlı kayıtlar çıktıda girdideki sırayla görünüyorsa sıralama yöntemine **kararlı sıralama** (stable sort) denir. Girdi dizisi dışında yalnızca $O(1)$ ek bellek kelimesi ya da özyinelemeli çağrıların yığıtı için $O(\log n)$ kelime kullanan bir algoritmaya **yerinde algoritma** (in-place algorithm) denir.
:::

::: lean def:srt-stable
:::

Kararlılık, kayıtlar iki kez sıralandığında önemlidir. Bir sınıf listesini önce ada göre, sonra kararlı bir sıralamayla nota göre sıralayın. O zaman notları eşit olan öğrenciler alfabetik sırada kalır. @sec:srt-linear içindeki taban sıralaması bu fikri anahtarların her basamağı için kullanır. Bellek ise veriler makinenin belleğine zor sığdığında önemlidir. $n$ kayıtlık ikinci bir dizi isteyen bir yöntem o zaman işe yaramaz, yerinde bir yöntem ise çalışmayı sürdürür.

::: example ex:srt-stable-sorts
Eklemeli sıralama (@alg:insertion-sort) kararlıdır ve yerindedir. Bir $x$ kaydını yalnızca daha büyük anahtarların önünden sola kaydırır, çünkü döngü $a_{j-1} \le x$ olan bir anahtarda durur. Bu yüzden bir kaydı eşit bir anahtarın önünden hiç geçirmez. İki ek kelime kullanır: $x$ ve $j$. Birleştirmeli sıralama (@alg:merge-sort), iki anahtar eşit olduğunda birleştirme sol yarıdaki kaydı alıyorsa kararlıdır. @lem:asy-merge de böyle yapar. Yerinde değildir: birleştirme, $n$ kayıtlık ikinci bir diziye yazar. @sec:srt-heapsort ve @sec:srt-quicksort içindeki yığın sıralaması ve hızlı sıralama yerindedir ama kararlı değildir.
:::

Her sıralama, bir bedel ödenerek kararlı yapılabilir. Her $k_i$ anahtarını $(k_i, i)$ ikilisiyle değiştirin ve ikilileri sözlük sırasıyla karşılaştırın. O zaman hiçbir iki anahtar eşit olmaz ve eşit anahtarların çıktı sırası girdi sırası olur. Bu, indisler için $n$ ek kelime ister, bu yüzden sıralama artık yerinde olmaz.

## İnversiyonlar

Bir dizi sıralı olmaktan ne kadar uzaktır? Bir ölçü, yanlış sıradaki çiftleri sayar.

::: definition def:srt-inversion (İnversiyon)
$a_0, \dots, a_{n-1}$ bir anahtar dizisi olsun. $i < j$ ve $a_i > a_j$ olan bir $(i, j)$ indis çiftine **dizinin inversiyonu** (inversion of a sequence) denir. $a$ dizisinin inversiyon sayısı $\operatorname{inv}(a)$ ile yazılır.
:::

::: lean def:srt-inversion
:::

$5, 2, 4, 6, 1, 3$ dizisinin 9 inversiyonu vardır. Anahtarlarıyla yazılırsa bunlar $(5, 2)$, $(5, 4)$, $(5, 1)$, $(5, 3)$, $(2, 1)$, $(4, 1)$, $(4, 3)$, $(6, 1)$ ve $(6, 3)$'tür. Sıralı bir dizinin inversiyonu yoktur. Azalan sırada $n$ farklı anahtardan oluşan bir dizide ise $\binom{n}{2} = n(n-1)/2$ çiftin hepsi inversiyondur. $\{1, \dots, n\}$ kümesinin bir permütasyonu için bu, D2'nin işareti tanımlamak için kullandığı permütasyonun inversiyonudur.

$a_k > a_{k+1}$ olan iki komşu $a_k$ ve $a_{k+1}$'in yer değiştirmesi tek bir inversiyonu, yani $(k, k+1)$ çiftini ortadan kaldırır. Diğer çiftler sıralarını korur. İkisinin de solunda ya da ikisinin de sağında olan üçüncü bir anahtar öyle kalır ve bu anahtarın o iki anahtarla oluşturduğu çiftler sıralarını korur. Eklemeli sıralama bir $x$ kaydını solundaki her büyük anahtarın önünden kaydırır ve her kaydırma böyle bir yer değiştirmedir.

::: proposition prop:srt-insertion-inversions (İnversiyonlar ve yerel yer değiştirmeler)
1. Kayıtların sırasını yalnızca komşu yer değiştirmeleriyle değiştiren bir sıralama yöntemi, $a$ girdisinde en az $\operatorname{inv}(a)$ yer değiştirme yapar. Eklemeli sıralama tam $\operatorname{inv}(a)$ kaydırma ve en çok $n - 1 + \operatorname{inv}(a)$ karşılaştırma yapar.
2. $a$, $n$ farklı anahtarın düzgün rastgele bir permütasyonuysa $\mathbb{E}[\operatorname{inv}(a)] = n(n-1)/4$ olur.
:::

::: proof
1. Yukarıda gösterildiği gibi, komşuların her yer değiştirmesi inversiyon sayısını tam 1 değiştirir, artırır ya da azaltır. Çıktının inversiyonu yoktur, bu yüzden en az $\operatorname{inv}(a)$ yer değiştirme gerekir. Eklemeli sıralamayla ilgili ifade @prop:asy-insertion-cost önermesidir.
2. $i < j$ için $X_{ij}$, $a_i > a_j$ olayının gösterge değişkeni (@def:indicator-variable) olsun. O zaman $\operatorname{inv}(a) = \sum_{i < j} X_{ij}$ olur. $i$ ve $j$ konumlarındaki anahtarların yerini değiştirin. Bu, permütasyonlar üzerinde bir birebir eşlemedir ve $a_i > a_j$ olanları $a_i < a_j$ olanlara götürür. Böylece $\mathbb{P}(a_i > a_j) = \frac12$ ve $\mathbb{E}[X_{ij}] = \frac12$ olur. Beklenen değerin doğrusallığına (@thm:linearity-expectation-finite) göre,
$$
\mathbb{E}[\operatorname{inv}(a)] = \sum_{i < j} \mathbb{E}[X_{ij}] = \binom{n}{2} \cdot \frac12 = \frac{n(n-1)}{4} .
$$
:::

::: lean prop:srt-insertion-inversions
:::

Yani eklemeli sıralama ortalamada $n(n-1)/4$ ile $n(n-1)/4 + n - 1$ arasında karşılaştırma yapar. Ortalama maliyeti $\Theta(n^2)$'dir, yani en kötü durumuyla aynı mertebededir. Birinci madde daha fazlasını söyler: kayıtları yalnızca komşu yer değiştirmeleriyle hareket ettiren her yöntemin, örneğin [kabarcık sıralaması]{.idx} yönteminin, ortalama maliyeti $\Omega(n^2)$'dir. Hızlı bir sıralama kayıtları uzun mesafelere taşımalıdır. Birleştirmeli sıralama onları ikinci bir diziye taşır, yığın sıralaması bir ağacın kökü ile yaprakları arasında taşır, hızlı sıralama ise bir pivotun öte yanına taşır.

Eklemeli sıralama, $\operatorname{inv}(a)$ küçük olduğunda hızlıdır. Yalnızca $k$ kaydı yerinde olmayan, bunun dışında sıralı bir listede $O(nk)$ karşılaştırma yapar. Bu nedenle uygulamada hızlı sıralamalar, dizinin kısa parçalarını sık sık eklemeli sıralamayla bitirir. Örneğin Go kütüphanesinin sıralaması, en çok 12 kayıtlık parçalar için onu kullanır.

::: pitfall pit:srt-random-input (Rastgele girdiler verilmiş değildir)
@prop:srt-insertion-inversions içindeki ortalama maliyet, rastgele girdiler üzerinden alınmış bir ortalamadır. Gerçek girdiler çoğu zaman rastgeleden çok uzaktır: sıklıkla neredeyse sıralıdır ya da ters sıralıdır. Ortalamada hızlı olan bir yöntem, o zaman karşılaşılan her girdide yavaş olabilir. @sec:srt-quicksort rastgeleliği bunun yerine algoritmanın içine koyar, böylece sınırı her girdi için geçerli olur.
:::

::: check chk:srt-problem
1. $3, 1, 4, 1, 5, 9, 2, 6$ dizisinin inversiyonlarını sayın.
2. $(2, a), (1, b), (2, c), (1, d)$ kayıtlarını sayılarına göre kararlı bir sıralamayla sıralayın. Kararlı olmayan bir sıralama için hangi çıktılar doğrudur?
3. $\{1, \dots, n\}$ kümesinin bir permütasyonunun ve onun tersten yazılışının toplam kaç inversiyonu vardır?
:::
