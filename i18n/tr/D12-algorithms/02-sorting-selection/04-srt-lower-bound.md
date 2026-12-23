---
title: Karşılaştırmalı sıralamalar için alt sınırlar
source: content/D12-algorithms/02-sorting-selection/04-srt-lower-bound.md
source_hash: "c8e1926f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birleştirmeli sıralama ve yığın sıralaması en kötü durumda $O(n \log n)$ karşılaştırma yapar, hızlı sıralama ise beklenen değerde $O(n \log n)$ karşılaştırma yapar. D1, hiçbir karşılaştırmalı sıralamanın en kötü durumda bundan iyisini yapamayacağını ispatladı. Bu kısım, hiçbirinin ortalamada da daha iyisini yapamayacağını ispatlar. Ayrıca daha basit olan birleştirme işi için daha keskin bir sınır ispatlar.

## En kötü durum, kısa bir hatırlatma

$n$ farklı anahtar üzerinde bir karşılaştırmalı sıralama çalıştırın. İlk karşılaştırmayı algoritma belirler, sonraki her karşılaştırma o ana kadarki cevaplara bağlıdır. Yani algoritma bir [[decision-tree|karar ağacı]] (@def:asy-decision-tree) olur: her iç düğüm “$a_i \le a_j$ mi?” diye sorar, her yaprak çıktının sırasını verir. Bir girdideki karşılaştırma sayısı, girdinin ulaştığı yaprağın derinliğidir.

Anahtarların iki farklı sırası farklı yapraklara ulaşır. Gerçekten de aynı yaprağa ulaşan iki girdide algoritma aynı hamleleri yapar, bu yüzden onları aynı biçimde yeniden düzenler ve aynı yeniden düzenleme iki farklı sırayı sıralayamaz. Bu yüzden ağacın girdilerin ulaştığı en az $n!$ yaprağı vardır. Yüksekliği $h$ olan bir ikili ağacın en çok $2^h$ yaprağı olur ve bu, @thm:comparison-lower-bound sonucunu verir: en az bir girdi en az $\lceil \log_2 n! \rceil$ karşılaştırma ister. @prop:amz-log-factorial sonucuna göre $\log_2 n! = n \log_2 n - n \log_2 e + O(\log n)$ olur, burada $\log_2 e \approx 1.443$.

## Ortalama durum

$n!$ sıra üzerinden ortalama karşılaştırma sayısı, bu sıraların ulaştığı $n!$ yaprağın ortalama derinliğidir. Az yapraklı bir ağaçta bir derin yaprak ve çok sayıda sığ yaprak olabilir. Ama çok yapraklı bir ağaç hepsini sığ tutamaz.

::: theorem thm:srt-average-lower-bound (Sıralama için ortalama durum alt sınırı)
$T$, $N \ge 1$ yapraklı bir ikili ağaç olsun ve $D(T)$ yapraklarının derinliklerinin toplamı olsun. O zaman $D(T) \ge N \log_2 N$ olur. Dolayısıyla her karşılaştırmalı sıralama, $n$ farklı anahtarın düzgün rastgele bir sırasında ortalama en az $\log_2 n!$ karşılaştırma yapar.
:::

::: proof
$D(T) \ge N \log_2 N$ eşitsizliğini düğüm sayısı üzerinden güçlü tümevarımla ispatlarız. Tek düğümlü bir ağaçta $N = 1$ ve $D(T) = 0 = 1 \cdot \log_2 1$ olur. Aksi hâlde kökün bir ya da iki alt ağacı vardır. Tek bir $T_1$ alt ağacı varsa, $T_1$'in yaprakları aynı $N$ yapraktır ve her biri bir düzey yukarıdadır, yani $D(T) = D(T_1) + N \ge N \log_2 N$ olur. $N_1 + N_2 = N$ olmak üzere $N_1$ ve $N_2$ yapraklı iki alt ağacı varsa, her yaprak $T$ içinde kendi alt ağacındakinden bir düzey daha derindedir, bu yüzden
$$
D(T) = D(T_1) + D(T_2) + N \ge N_1 \log_2 N_1 + N_2 \log_2 N_2 + N .
$$
$f(x) = x \log_2 x$ fonksiyonu $x > 0$ için dışbükeydir, çünkü $f''(x) = 1/(x \ln 2) > 0$. Bu yüzden $f(N_1) + f(N_2) \ge 2 f(N/2) = N \log_2 N - N$ ve $D(T) \ge N \log_2 N$ olur.

İkinci ifade için karar ağacından, hiçbir girdinin ulaşmadığı her yaprağı, sonra altında yaprak kalmayan her iç düğümü silin. Diğer yaprakların derinlikleri değişmez. Yeni ağacın tam $N = n!$ yaprağı vardır, anahtarların her sırası için bir tane. Ortalama karşılaştırma sayısı $D(T)/N \ge \log_2 N = \log_2 n!$ olur.
:::

::: lean thm:srt-average-lower-bound
:::

@fig:srt-decision-average, üç anahtar üzerinde eklemeli sıralamanın ağacını gösteriyor. Altı yaprağının ortalama derinliği $16/6 \approx 2.67$ ve $\log_2 6 \approx 2.58$ olur. $N \log_2 N$ sınırına yalnızca $N$ 2'nin bir kuvveti olduğunda ve bütün yapraklar aynı derinlikte olduğunda ulaşılır.

::: figure fig:srt-decision-average {fig=d12-srt-decision-average width=0.85}
Üç anahtar $a, b, c$ üzerinde eklemeli sıralamanın karar ağacı; her yaprağın altında derinliği yazılı. İki sıra 2 karşılaştırma, dört sıra 3 karşılaştırma ister. Altı sıra üzerinden ortalama $16/6$'dır ve bu, @thm:srt-average-lower-bound içindeki $\log_2 6$ sınırının üstündedir.
:::

Yani birleştirmeli sıralama, yığın sıralaması ve hızlı sıralamanın hepsi ortalamada en iyinin sabit bir çarpanı içindedir ve birleştirmeli sıralama en iyi sabite yakındır. @fig:srt-opening içinde $n = 2000$ için yaklaşık $n \log_2 n - 1.26 n$ karşılaştırma yapar, oysa $\log_2 2000! \approx n \log_2 n - 1.44 n$ olur. Hızlı sıralama, önceki kısmın gösterdiği gibi, büyük $n$ için optimumun yaklaşık $1.39$ katı karşılaştırma yapar. Alt sınır, karşılaştırmayla karar veren her yöntem için geçerlidir, bu yüzden hiçbir akıllı program ondan kaçamaz. Ama anahtarları sayı olarak kullanan bir yöntem, karşılaştırmalardan oluşan bir karar ağacı değildir ve @sec:srt-linear bu yolla daha hızlı sıralar. D1 bu konuda @pit:asy-lower-bound-model içinde uyarmıştı.

## Kesin karşılaştırma sayıları

Küçük $n$ için en kötü durum sınırı $\lceil \log_2 n! \rceil$, en iyi yöntemle karşılaştırılabilir. $n = 1, \dots, 12$ için değerleri şunlardır:
$$
0, 1, 3, 5, 7, 10, 13, 16, 19, 22, 26, 29 .
$$
Her yeni anahtarın yerini ikili aramayla bulan (@alg:binary-search) ikili ekleme, en kötü durumda $\sum_{k=2}^{n} \lceil \log_2 k \rceil$ karşılaştırma yapar ve bu sayı $n = 5$ için 8'dir. Ford ve Johnson'ın [@ford1959] [birleştirmeli ekleme]{.idx} yöntemi daha iyisini yapar. Beş anahtarı 7 karşılaştırmayla sıralar ve $n \le 11$ olan her $n$ için $\lceil \log_2 n! \rceil$ sayısına ulaşır. $n = 12$ için sınır 29'dur, ama her yöntem en kötü durumda 30 karşılaştırma ister [@knuth1998, Kısım 5.3.1]. Yani sayma sınırı her zaman kesin değildir.

## Birleştirme

Her biri $n$ anahtarlı iki sıralı listeyi birleştirmek, sıralamaktan kolaydır. D1'in birleştirmesi (@lem:asy-merge) en çok $2n - 1$ karşılaştırma yapar, çünkü her karşılaştırma bir anahtar çıkarır ve son anahtar için karşılaştırma gerekmez. Sayma argümanı burada daha zayıf bir alt sınır verir. Çıktıyı, birinci listenin çıktıda aldığı konumların kümesi belirler, yani $\binom{2n}{n}$ olası çıktı vardır. $\binom{2n}{n} \le 4^n$ olduğundan karar ağacının yalnızca $\log_2 \binom{2n}{n} \le 2n$ yüksekliğe ihtiyacı vardır. $\log_2 \binom{2n}{n}$ sınırı $2n - O(\log n)$ olup $2n - 1$'den biraz azdır. Bir rakip argümanı bu aralığı kapatır. Algoritma sorularını sorar, rakip de girdiyi önceden belirlemeden bu soruları en kötü girdinin yanıtlayacağı gibi yanıtlar.

::: proposition prop:srt-merge-lower-bound (Birleştirme 2n − 1 karşılaştırma ister) {lean="none: the proof is an adversary argument on the comparisons of a merging algorithm, and this library has no model of such algorithms yet"}
Farklı anahtarlardan oluşan $a_1 < \dots < a_n$ ve $b_1 < \dots < b_n$ sıralı listelerini birleştiren her karşılaştırmalı yöntem, en az bir girdide en az $2n - 1$ karşılaştırma yapar.
:::

::: proof
Rakip her soruyu, birleştirilmiş sırası şu olan girdideki gibi yanıtlar:
$$
a_1 < b_1 < a_2 < b_2 < \dots < a_n < b_n .
$$
Yöntemin bu sıradaki $2n - 1$ komşu çiftin her birini sormak zorunda olduğunu gösteririz: $1 \le k \le n$ için $(a_k, b_k)$ ve $1 \le k < n$ için $(b_k, a_{k+1})$. Yöntemin bir $u, v$ komşu çiftini hiç karşılaştırmadığını varsayın. Biri birinci listede, öbürü ikinci listededir. $u$ ile $v$'nin değerlerini birbiriyle değiştirin. Aralarında başka anahtar olmadığından iki liste de sıralı kalır. $u$ ya da $v$'nin üçüncü bir $w$ anahtarıyla her karşılaştırması öncekiyle aynı cevabı verir, çünkü $w$ ikisinden de küçüktür ya da ikisinden de büyüktür. Yani yöntem yeni girdide aynı soruları sorar, aynı cevapları alır ve aynı çıktıyı verir. Ama iki girdinin doğru çıktıları $u$ ile $v$'nin sırasında farklıdır. Bu yüzden yöntem bu girdilerden birinde yanlıştır. Dolayısıyla $2n - 1$ çiftin hepsini karşılaştırır.
:::

Yani D1'in birleştirmesi eşit uzunluktaki listeler için optimaldir. Bir anahtar ile $n$ anahtar gibi eşit olmayan uzunluktaki listeler için, $\lceil \log_2 (n + 1) \rceil$ karşılaştırmalı ikili arama, birleştirmeden çok daha iyidir. $m$ ve $n$ anahtarlı listeler için en iyi yöntemler bu iki durumun arasındadır [@knuth1998, Kısım 5.3.2].

::: check chk:srt-lower-bound
1. $\lceil \log_2 6! \rceil$ ve $\lceil \log_2 7! \rceil$ değerlerini hesaplayın.
2. Bir ikili ağacın 5 yaprağı var. Yaprak derinliklerinin mümkün olan en küçük toplamı kaçtır? Bunu $5 \log_2 5$ ile karşılaştırın.
3. $n = 2$ olduğunda rakibin zorladığı üç komşu çifti yazın.
:::
