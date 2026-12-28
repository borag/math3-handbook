---
title: "Pozitif terimler ve karşılaştırma"
source: content/S20-sequences-and-series/10-infinite-sums/05-inf-compare.md
source_hash: "3227ce4a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir serinin bütün terimleri pozitif olduğunda kısmi toplamlar yalnızca artar. O zaman iki durum vardır: kısmi toplamlar ya her sayıyı aşacak kadar büyür ya da bir sınırın altında kalır. Bu kısım, ikinci durumda serinin bir toplamı olduğunu gösterir. Sonra serileri birbiriyle karşılaştırır.

## Sınırlı kısmi toplamlar

Her $k$ için $a_k \ge 0$ ise $S_{n+1} = S_n + a_{n+1} \ge S_n$ olur. Yani kısmi toplamlar hiçbir zaman azalmaz: azalmayan bir dizi oluştururlar. Bu, @def:npt-monotone tanımındaki anlamıyla artan bir diziden daha zayıf bir özelliktir, çünkü $a_{n+1} = 0$ olan bir terim $S_{n+1} = S_n$ verir. Kısmi toplamlar @sec:inf-no-sum kısmındaki gibi sıçrayamaz.

::: theorem thm:inf-bounded (Sınırlı kısmi toplamlar)
Her $k$ için $a_k \ge 0$ olsun. $S_n \le M$ eşitsizliğini her $n$ için sağlayan bir $M$ sayısı varsa $a_1 + a_2 + \dots$ serisinin bir $S$ toplamı vardır ve $S \le M$ olur.
:::

::: proof
$[L_0, R_0]$, $[L_1, R_1]$, $\dots$ kapalı aralıklarını kurarız. Her aralık bir öncekinin içindedir ve onun yarısı kadar geniştir. Her aralığın iki özelliği vardır: en az bir kısmi toplam aralığın sol ucundan küçük değildir ve hiçbir kısmi toplam aralığın sağ ucundan büyük değildir. İlk aralık $[S_1, M]$'dir. $[L, R]$ kurulmuşsa $c = \frac{L + R}{2}$ onun orta noktası olsun. En az bir kısmi toplam $c$'den küçük değilse sonraki aralık $[c, R]$ olur. Değilse $[L, c]$ olur. Her iki durumda da iki özellik yine geçerlidir.

Genişlikler $\frac{M - S_1}{2^j}$'dir ve 0'a kadar küçülür. @rem:rexp-complete gereğince bütün aralıklarda bulunan tek bir $S$ gerçek sayısı vardır. Bu sayı $[S_1, M]$ içindedir, yani $S \le M$ olur.

Şimdi $\varepsilon > 0$ olsun. $j$ sayısını, $[L_j, R_j]$ aralığının genişliği $\varepsilon$'dan küçük olacak biçimde seçin. $L_j$'den küçük olmayan bir $S_N$ kısmi toplamı vardır. Kısmi toplamlar hiç azalmadığı için her $n \ge N$ için $S_n \ge L_j$ olur. Ayrıca $S_n \le R_j$ olur. Böylece $S_n$ ve $S$ ikisi de $[L_j, R_j]$ içindedir ve her $n \ge N$ için $|S_n - S| < \varepsilon$ olur.
:::

İspat, S18'in ispatsız kabul ettiği @rem:rexp-complete açıklamasına dayanır. Bu açıklama olmadan teorem geçerli olmaz: yalnızca kesirlerden oluşan bir dünyada, kısmi toplamları sınırlı olan bir kesirler serisinin kesir olan bir toplamı olmayabilir. $\sqrt2$'nin ondalık gösterimi bir örnek verir: $1 + 0.4 + 0.01 + 0.004 + \dots$

## Paydada kareler

::: example ex:inf-squares (Kareler için bir sınır)
$1 + \frac14 + \frac19 + \frac1{16} + \dots = \sum_{k=1}^{\infty} \frac1{k^2}$ serisini alın. $k \ge 2$ için $k^2 > k(k - 1)$ olduğundan
$$ \frac1{k^2} < \frac1{k(k - 1)} = \frac1{k - 1} - \frac1k. $$
Sağ taraf ardışık iki sayının farkıdır, bu yüzden toplamda @thm:sig-telescope gereğince ara terimler birbirini götürür. @fig:inf-squares içindeki resim iki tür terimi karşılaştırıyor. $n \ge 2$ için şu eşitsizlik geçerlidir:
$$ S_n = 1 + \sum_{k=2}^{n} \frac1{k^2} < 1 + \sum_{k=2}^{n} \left(\frac1{k - 1} - \frac1k\right) = 1 + 1 - \frac1n = 2 - \frac1n < 2. $$
Terimler pozitiftir, bu yüzden @thm:inf-bounded gereğince serinin bir toplamı vardır ve bu toplam en çok 2'dir.
:::

::: figure fig:inf-squares {fig=s20-inf-squares width=0.7}
$k = 2, \dots, 10$ için koyu çizilen $\frac1{k^2}$ sütunları, açık renkli $\frac1{k(k - 1)}$ sütunlarının içinde. Açık renkli sütunların toplamı 1'den küçüktür, koyu sütunların toplamı da öyle.
:::

İspat bir sınır verir ama toplamı vermez. Toplamı bulmak ünlü bir problemdi. Bugün bu probleme Basel problemi denir. Jacob, Johann ve Daniel Bernoulli problemi çözmeyi denedi ama başaramadı. Leonhard Euler problemi 1735'te çözdü [@oconnor1998e]:
$$ 1 + \frac14 + \frac19 + \frac1{16} + \dots = \frac{\pi^2}{6} \approx 1.6449. $$

| $n$ | 1 | 2 | 5 | 10 | 100 | 1000 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| $S_n$ | $1$ | $1.25$ | $1.4636$ | $1.5498$ | $1.6350$ | $1.6439$ |
| $2 - \frac1n$ | $1$ | $1.5$ | $1.8$ | $1.9$ | $1.99$ | $1.999$ |

@fig:inf-basel içindeki resim, $n$'nin ilk 20 değeri için kısmi toplamları ve sınırları gösteriyor.

::: figure fig:inf-basel {fig=s20-inf-basel width=0.65}
$n = 1, \dots, 20$ için $\sum \frac1{k^2}$ serisinin kısmi toplamları (içi dolu noktalar) ve $2 - \frac1n$ sınırları (içi boş noktalar). İçi dolu noktalar $\frac{\pi^2}{6} \approx 1.645$ değerindeki kesikli çizgiye doğru yükselir, sınırlar ise 2'ye doğru yükselir.
:::

## e sayısının serisi

S18'de pozitif terimli başka bir seriyle karşılaşılmıştı. $s_j = 1 + 1 + \frac1{2!} + \dots + \frac1{j!}$ olsun. @thm:enum-series gereğince $s_j < e \le s_j + \frac{1}{j! \cdot j}$ olur. Böylece $|s_j - e| \le \frac1{j! \cdot j} \le \frac1j$ olur ve kısmi toplamlar $e$'ye yakınsar:
$$ 1 + 1 + \frac1{2!} + \frac1{3!} + \frac1{4!} + \dots = e. $$
Kısmi toplamlar hızla yakınsar. $\frac1{10!}$'e kadar on bir terim, $e$'yi yedi ondalık basamakla verir: $2.7182818$.

## Karşılaştırma testi

Karelerin sınırı bir seriyi başka bir seriyle terim terim karşılaştırdı. Aynı fikir genel olarak da işe yarar.

::: theorem thm:inf-compare (Karşılaştırma testi)
Her $k$ için $0 \le a_k \le b_k$ olsun.

1. $\sum b_k$ serisinin bir toplamı varsa $\sum a_k$ serisinin de bir toplamı vardır.
2. $\sum a_k$ serisi ıraksaksa $\sum b_k$ serisi de ıraksaktır.
:::

::: proof
$S_n$ ve $T_n$, sırasıyla $\sum a_k$ ve $\sum b_k$ serilerinin kısmi toplamları olsun. O zaman her $n$ için $S_n \le T_n$ olur.

1. $B$, $\sum b_k$ serisinin toplamı olsun. Önce her $m$ için $T_m \le B$ olduğunu gösterelim. Bir $m$ için $T_m > B$ olsaydı, $T_n$ hiç azalmadığı için $n \ge m$ olan her $n$ için $T_n \ge T_m$ olurdu. O zaman $T_m - B$ hata payı için hiçbir $N$ işe yaramazdı ve bu imkânsızdır. Yani her $n$ için $S_n \le T_n \le B$ olur ve @thm:inf-bounded, $\sum a_k$ için bir toplam verir.
2. $\sum b_k$ serisinin bir toplamı olsaydı, 1. madde $\sum a_k$ için bir toplam verirdi.
:::

::: example ex:inf-compare (İki karşılaştırma)
Her $k \ge 1$ için $\sqrt{k} \le k$ olduğundan $\frac1{\sqrt k} \ge \frac1k$ olur. Harmonik seri ıraksaktır, bu yüzden 2. madde gereğince $\sum \frac1{\sqrt k}$ serisi de ıraksaktır. Onun $S_{100}$ kısmi toplamı yaklaşık $18.59$'dur.

Her $k \ge 1$ için $\frac1{2^k + 1} < \frac1{2^k}$ olur. Zenon'un serisinin bir toplamı vardır, bu yüzden 1. madde gereğince $\sum \frac1{2^k + 1}$ serisinin de bir toplamı vardır ve bu toplam 1'den küçüktür.
:::

::: pitfall pit:inf-wrong-way (Yanlış yönde bir karşılaştırma)
Minh şöyle diyor: “$\frac1{k^2} \le \frac1k$ ve harmonik seri ıraksak, o hâlde $\sum \frac1{k^2}$ de ıraksak.” Karşılaştırma testi burada hiçbir şey söylemez. @ex:inf-squares örneğinde görüldüğü gibi, ıraksak bir serinin altındaki bir serinin toplamı olabilir. Iraksaklığı ispatlamak için ıraksak seriyi alta koyun. Bir toplam olduğunu ispatlamak için toplamı olan seriyi üste koyun.
:::

::: check chk:inf-compare
1. $\sum_{k=1}^{\infty} \frac1{k^3}$ serisinin kısmi toplamlarının 2'den küçük olduğunu gösterin. Serinin bir toplamı var mıdır?
2. $\sum_{k=1}^{\infty} \frac{1}{10^k + k}$ serisinin bir toplamı var mıdır? Onu toplamını bildiğiniz bir seriyle karşılaştırın.
3. $\sum_{k=1}^{\infty} \frac{2}{k}$ serisinin bir toplamı var mıdır? Bir gerekçe verin.
4. $s_4 = 1 + 1 + \frac1{2!} + \frac1{3!} + \frac1{4!}$ değerini kesir olarak hesaplayın ve @thm:enum-series ile $e$ için aralığı verin.
:::
