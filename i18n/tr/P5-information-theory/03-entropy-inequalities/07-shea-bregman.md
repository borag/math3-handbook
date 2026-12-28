---
title: Mükemmel eşlemeler
source: content/P5-information-theory/03-entropy-inequalities/07-shea-bregman.md
source_hash: "fda918b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Beş kişi yan yana oturuyor ve her biri en çok bir koltuk kayıyor ya da yerinde kalıyor. Her koltukta bir kişi olmak üzere, kaç biçimde yeniden oturabilirler? Uçlardaki kişilerin 2, ötekilerin 3 seçeneği vardır. $2 \cdot 3 \cdot 3 \cdot 3 \cdot 2 = 108$ çarpımı bütün seçimleri sayar, ama bunların çoğu iki kişiyi aynı koltuğa oturtur. Bir program 8 yol bulur.

Bu, iki parçalı bir çizge hakkında bir sorudur. Bir tarafta *satırlar* dediğimiz kişiler, öteki tarafta *sütunlar* dediğimiz koltuklar vardır. $i$ satırı, kullanabileceği $r_i$ sütuna birleştirilir. Çözümler çizgenin mükemmel eşlemeleridir (@def:perfect-matching). Böyle bir eşleme, $i$ satırı ile $\sigma(i)$ sütunu her zaman komşu olacak biçimde, satırlardan sütunlara birebir örten bir $\sigma$ fonksiyonudur.

::: theorem thm:shea-bregman (Brègman teoremi) {lean="none: not in Mathlib, which has the permanent as Matrix.permanent"}
$G$, $n$ satırı ve $n$ sütunu olan iki parçalı bir çizge olsun ve $r_1, \ldots, r_n \ge 1$ satırların dereceleri olsun. O zaman $G$'nin en çok
$$ \prod_{i=1}^n (r_i!)^{1/r_i} $$
mükemmel eşlemesi vardır.
:::

Buna **Brègman teoremi** (Brègman's theorem) denir. Örnekte sınır $2^{1/2} \cdot 6^{1/3} \cdot 6^{1/3} \cdot 6^{1/3} \cdot 2^{1/2} = 12$'dir ve 108'in çok altındadır. Bir satırın derecesi 0 ise mükemmel eşleme yoktur ve formülün anlamı yoktur.

Mükemmel eşlemelerin sayısı aynı zamanda, $i$ satırı ile $j$ sütunu komşuysa $a_{ij} = 1$, değilse $a_{ij} = 0$ olan matrisin $\sum_\sigma \prod_i a_{i \sigma(i)}$ *permanent*ıdır. Bu, determinantın işaretleri olmayan formülüdür.

## Satırların rastgele bir sıralaması

$\sigma$, düzgün dağılımlı rastgele bir mükemmel eşleme olsun. Bunların sayısı $M$ ise $\log M = H(\sigma)$ olur. Doğal sırayla zincir kuralı $H(\sigma) \le \sum_i \log r_i$ verir ve bu yalnızca seçeneklerin çarpımıdır. $i$ satırının sırası geldiğinde sütunlarından bazılarının çoktan alınmış olduğunu kullanmamız gerekir. Kaç tanesinin alınmış olduğu, satırların sıralamasına bağlıdır. Radhakrishnan'ın fikri, sıralamayı rastgele seçmektir [@radhakrishnan1997].

$\tau$ satırların bir sıralaması olsun; $i$ satırının sırası $\tau(i) \in \{1, \ldots, n\}$'dir. Bir sütun, $\tau(k) < \tau(i)$ olan bir $k$ satırı için $\sigma(k)$ değilse, bu sütuna $i$ satırının sırası geldiğinde *serbest* deriz. $N_i(\sigma, \tau)$, $i$ satırına komşu olan serbest sütunların sayısı olsun. $\sigma(i)$ sütunu her zaman bunlardan biridir, bu yüzden $1 \le N_i(\sigma, \tau) \le r_i$ olur. @fig:shea-bregman bir örnek gösteriyor.

::: figure fig:shea-bregman {fig=p5-shea-bregman width=1.0 panels=2}
Solda: beş kişi, beş koltuk ve bir mükemmel eşleme (kalın çizgiler). Sağda: bu eşlemede 3. satırın bir koltuğuna sahip olan üç satırın, mümkün $3! = 6$ sıralamadaki sıraları. 3. satırın serbest koltuklarının sayısı, 3. satır ilk gelirse 3, ikinci gelirse 2, son gelirse 1'dir.
:::

::: proof
Mükemmel eşleme yoksa iddia geçerlidir, çünkü çarpım pozitiftir. $M \ge 1$ olsun.

*Sabit bir sıralama.* $\tau$'yu sabit tutun. $\sigma$ eşlemesi, $\sigma(1), \ldots, \sigma(n)$ değişkenlerinin listesidir. $H(\sigma)$'yı zincir kuralıyla $\tau$ sıralamasına göre açarız. $i$ satırının terimi, $\sigma(i)$'nin $W_i$ koşulu altındaki entropisidir; burada $W_i$, $\tau(k) < \tau(i)$ olan $k$ satırlarının $\sigma(k)$ sütunlarının listesidir. $W_i$'nin bir değeri serbest sütunları belirler, bu yüzden $N_i$, $W_i$'nin bir fonksiyonudur. Bu değer altında $\sigma(i)$, $i$ satırının $N_i$ serbest sütunundan biridir ve entropisi en çok $\log N_i$'dir. Koşullu entropi, $W_i$'nin değerleri üzerinden ortalamadır. Dolayısıyla
$$ \log M = H(\sigma) \le \sum_{i=1}^n \mathbb{E}_\sigma \log N_i(\sigma, \tau) . $$ {#eq:shea-fixed-order}

*Sıralamalar üzerinden ortalama.* @eq:shea-fixed-order eşitsizliğinin sol tarafı $\tau$'ya bağlı değildir. $n!$ sıralamanın hepsi üzerinden ortalamayı alın. Bütün toplamlar sonludur, bu yüzden yerlerini değiştirebiliriz:
$$ \log M \le \sum_{i=1}^n \frac1M \sum_\sigma \left( \frac1{n!} \sum_\tau \log N_i(\sigma, \tau) \right) . $$ {#eq:shea-mean-order}

*Bir eşleme ve bir satır.* Şimdi $\sigma$ ve $i$'yi sabit tutun ve paranteze bakın. $i$ satırına komşu olan $r_i$ sütunun her biri, $\sigma$ eşlemesinde bir satıra aittir. $R$ bu $r_i$ satırın kümesi olsun. $R$, $i$'yi içerir. $i$ satırının bir sütunu, $i$'nin sırası geldiğinde ancak ve ancak o sütunun $R$'deki satırı $i$'den önce gelmiyorsa serbesttir. Demek ki $N_i(\sigma, \tau)$, $R$'deki satırlardan, $i$ de sayılmak üzere, $i$'den önce gelmeyenlerin sayısıdır. Rastgele bir $\tau$ sıralamasında $i$ satırı, her biri $\frac1{r_i}$ olasılıkla, $R$'nin birincisi, $R$'nin ikincisi ve böylece sonuncusuna kadar herhangi biridir. Buradan $N_i(\sigma, \tau)$, $r_i, r_i - 1, \ldots, 1$ değerlerinin her birini $\frac1{r_i}$ olasılıkla alır. Parantez şudur:
$$ \frac1{r_i} \sum_{k=1}^{r_i} \log k = \frac{\log(r_i!)}{r_i} . $$
Bu sayı $\sigma$'ya bağlı değildir. Bu yüzden @eq:shea-mean-order içindeki $\sigma$ üzerinden ortalama hiçbir şeyi değiştirmez ve $\log M \le \sum_i \frac1{r_i} \log(r_i!)$ olur.
:::

Adımların sırası önemlidir. Sabit bir $\tau$ sıralaması ve rastgele bir $\sigma$ için $N_i$'nin dağılımını bilmeyiz. Bu dağılım çizgeye bağlıdır. Sabit bir $\sigma$ ve rastgele bir sıralama için ise yalnızca $r_i$'ye bağlıdır.

::: example ex:shea-blocks (Bloklar)
$G$, $K_{3,3}$'ün iki ayrık kopyası olsun; o zaman $n = 6$ ve bütün $r_i = 3$ olur. Her bloğun $3! = 6$ mükemmel eşlemesi vardır ve $G$'nin 36 tane vardır. Sınır $6^{6/3} = 36$'dır. Genel olarak $K_{r,r}$'nin ayrık kopyaları eşitlik verir. 6-döngünün 2 mükemmel eşlemesi vardır ve orada sınır $2^{3/2} = 2.83$'tür.

Bütün dereceler $r$ ise sınır $M \le (r!)^{n/r}$ der. Stirling formülü gereğince büyük $r$ için $(r!)^{1/r}$ yaklaşık $\frac re$'dir. Demek ki her satırın ortalama olarak $r$ yerine $\frac re$ seçeneği vardır. Bu, öteki satırlar sütunları aldığı için kaybettiğimiz çarpandır.
:::

Beş kişi, sabit bir sıralamanın neler yapabileceğini gösterir. Doğal sıralamada $i$ satırından önceki satırlar, ilk $i$ koltuğun biri dışında hepsini almıştır. Bu yüzden $i \le 4$ olan her satırın her zaman iki serbest koltuğu vardır: ilk $i$ koltuktan biri ve $i + 1$ numaralı koltuk. 5. satırın ise bir serbest koltuğu vardır. O zaman @eq:shea-fixed-order bize $M \le 2^4 = 16$ verir. Program 120 sıralamanın hepsini dener ve en iyisi 10.09 verir. Rastgele sıralama bu çizge için ve aynı derecelere sahip her çizge için 12 verir.

::: check chk:shea-bregman
1. $n = 3$ olan ve 1. satırın bütün sütunlara, 2. satırın 1 ve 2 numaralı sütunlara, 3. satırın 3 numaralı sütuna komşu olduğu çizge için sınırı hesaplayın. Kaç mükemmel eşleme vardır?
2. $N_i(\sigma, \tau)$ neden hiçbir zaman 0 değildir?
3. $\tau$'yu sabit tutsaydık ve $N_i$'nin $\{1, \ldots, r_i\}$ üzerinde düzgün dağıldığını iddia etseydik ispat nerede bozulurdu?
:::
