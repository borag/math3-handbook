---
title: Ryll-Nardzewski teoremi
source: content/F8-model-theory/08-omitting-types/06-omty-ryll-nardzewski.md
source_hash: "68ab8253"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cantor, izomorfizma farkıyla $(\mathbb{Q}, <)$'nun tek sayılabilir uç noktasız yoğun sıralama olduğunu ispatladı. Bunun nedenini **Ryll-Nardzewski teoremi** (Ryll-Nardzewski theorem) tiplerde bulur: sayılabilir bir dilde tam bir teorinin, ancak ve ancak her değişken sayısı için sonlu sayıda tipi varsa tek bir sayılabilir modeli vardır. Sonra bazı teorilerin tiplerini bir programla sayarız.

## Teorem

İzomorfizma farkıyla tam olarak bir sayılabilir sonsuz modeli olan bir teori $\aleph_0$-kategoriktir ($\aleph_0$ büyüklüğünde bir [[categorical-theory|kategorik teori]]). Bir $\mathfrak{M}$ yapısı için $\operatorname{Aut}(\mathfrak{M})$, $M^n$ üzerinde etki eder ve $a$'nın *yörüngesi*, $\sigma \in \operatorname{Aut}(\mathfrak{M})$ olan $\sigma(a)$ sıralılarının kümesidir.

::: theorem thm:omty-ryll-nardzewski (Ryll-Nardzewski)
$\mathcal{L}$ sayılabilir bir dil ve $T$, sonsuz modelleri olan tam bir $\mathcal{L}$-teorisi olsun. Şu ifadeler denktir.

1. $T$ $\aleph_0$-kategoriktir.
2. Her $n \geq 1$ için $S_n(T)$ sonludur.
3. Her $S_n(T)$'deki her tip yalıtılmıştır.
4. Her $n \geq 1$ için, $T$ modülünde denklik farkıyla, $x_1, \dots, x_n$ değişkenlerinde sonlu sayıda $\mathcal{L}$-formülü vardır.
5. $T$'nin, her $n \geq 1$ için $\operatorname{Aut}(\mathfrak{M})$'nin $M^n$ üzerinde sonlu sayıda yörüngesi olan sayılabilir bir $\mathfrak{M}$ modeli vardır.
:::

::: proof
$T$ tam olduğundan ve sonsuz bir modeli olduğundan $T$'nin bütün modelleri sonsuzdur.

*1'den 3'e.* $p \in S_n(T)$ olsun. $T$'nin bir modeli $p$'yi bir $a$ sıralısıyla gerçekler ve @thm:mstr-downward gereğince bu modelin $a$'yı içeren sayılabilir bir elemanter alt yapısı vardır. $p$ yalıtılmış olmasaydı @thm:omty-omitting-types gereğince en az bir sayılabilir model $p$'yi atlardı. Bu iki sayılabilir model izomorf değildir.

*3'ten 2'ye.* $S_n(T)$'nin sonsuz olduğunu varsayalım ve her $p \in S_n(T)$ için $\theta_p$, $p$'yi yalıtsın. $\Sigma = \{\neg \theta_p : p \in S_n(T)\}$ olsun. $\Sigma$'nın sonlu bir parçası sonlu sayıda $p$ tipinden söz eder ve başka bir $q$ tipinin bir gerçeklenişi onu sağlar, çünkü $\theta_p$'nin bir çözümü $p$'yi gerçekler. Demek ki $\Sigma$, $T$'nin bir kısmi tipidir ve kompaktlık gereğince bir modelin bir $a$ sıralısı onu gerçekler. O zaman $a$, $\theta_{\operatorname{tp}(a)}$'yı sağlamaz, ama $\theta_{\operatorname{tp}(a)} \in \operatorname{tp}(a)$'dır; bu bir çelişkidir.

*2'den 4'e.* $[\varphi] = [\psi]$ ise $T \models \forall x \, (\varphi \leftrightarrow \psi)$ olur. Aksi hâlde bir sıralı bunlardan birini sağlar, öbürünü sağlamaz ve tipi kümelerden birinin içindedir, öbürünün içinde değildir. Sonlu bir kümenin sonlu sayıda alt kümesi vardır.

*4'ten 3'e.* $p \in S_n(T)$ olsun, $\varphi_1, \dots, \varphi_k \in p$, formüllerin $p$ ile kesişen her sınıfından bir formül içersin ve $\theta = \varphi_1 \wedge \dots \wedge \varphi_k$ olsun. O zaman $\theta \in p$ olur, dolayısıyla $T \cup \{\exists x \, \theta\}$'nın bir modeli vardır. Her $\psi \in p$, $T$ modülünde bir $\varphi_i$'ye denktir, dolayısıyla $T \models \forall x \, (\theta \to \psi)$ olur. Demek ki $\theta$, $p$'yi yalıtır.

*3'ten 1 ve 5'e.* İfade 3 gereğince $T$'nin her modeli atomiktir. O zaman iki sayılabilir model @thm:omty-prime-atomic teoreminin 3. maddesi gereğince izomorftur, dolayısıyla $T$ $\aleph_0$-kategoriktir. $\mathfrak{M}$ sayılabilir bir model olsun ve $a, b \in M^n$'nin tipi aynı olsun. $a \mapsto b$ dönüşümü kısmi elemanterdir ve aynı madde gereğince $\mathfrak{M}$'nin bir otomorfizmasına genişler. Demek ki $M^n$ üzerindeki yörüngeler tiplerin gerçeklenişlerinin kümeleridir ve bunların sayısı en çok $\lvert S_n(T) \rvert$'dir. İfade 2'yi 3'ten zaten ispatladık, dolayısıyla bu sayı sonludur.

*5'ten 2'ye.* $O_1, \dots, O_k$, $M^n$ üzerindeki yörüngeler olsun. Bir otomorfizma bütün formülleri korur, dolayısıyla her yörünge tek bir tipin gerçeklenişlerinin içindedir. $p \in S_n(T)$ olsun ve $\mathfrak{M}$'nin $p$'yi atladığını varsayalım. $\mathfrak{M} \models \neg \theta_i(a_i)$ olan $a_i \in O_i$ ve $\theta_i \in p$ seçin. O zaman $\neg \theta_i$, $O_i$'nin tamamında doğrudur. $\theta = \theta_1 \wedge \dots \wedge \theta_k \in p$ ile $\mathfrak{M} \models \neg \exists x \, \theta$ elde ederiz. Ama $p$ bir modelde gerçeklendiğinden ve $T$ tam olduğundan $\exists x \, \theta \in T$ olur. Demek ki $\mathfrak{M}$ her tipi gerçekler ve $\lvert S_n(T) \rvert \leq k$ olur.
:::

İspat daha fazlasını verir. $T$ $\aleph_0$-kategorikse sayılabilir $\mathfrak{M}$ modeli asal ve doygundur ve $\lvert S_n(T) \rvert$, $\operatorname{Aut}(\mathfrak{M})$'nin $M^n$ üzerindeki yörüngelerinin sayısıdır. Küçük bir teori için Kısım 8.5 her sayılabilir modeli asal model ile doygun modelin arasına yerleştirdi. Bu iki model, ancak ve ancak $T$ $\aleph_0$-kategorikse izomorftur. Gerçekten de izomorf olduklarını varsayalım. Doygun model her $S_n(T)$'deki her tipi gerçekler, asal model ise atomiktir. Demek ki her tip yalıtılmıştır ve teorem gereğince $T$ $\aleph_0$-kategoriktir.

::: example ex:omty-not-categorical ($\aleph_0$-kategorik olmayan teoriler)
$(\mathbb{Z}, S)$'nin teorisinin sonsuz sayıda $2$-tipi vardır: $k \in \mathbb{Z}$ için $y = S^k(x)$ formülleri farklı tiplerin içindedir. Demek ki $\aleph_0$-kategorik değildir ve gerçekten de $\mathbb{Z}$ ile $\mathbb{Z} + \mathbb{Z}$ iki sayılabilir modelidir. $\operatorname{ACF}_0$ teorisinin sonsuz sayıda $1$-tipi vardır: $\mathbb{Q}$ üzerinde, bir çarpan farkıyla, her indirgenemez polinom için bir tane ve jenerik tip. Doğru aritmetiğin $0, 1, 2, \dots$ sayılarının tipleri vardır.
:::

## Tipleri saymak

Birçok $\aleph_0$-kategorik teoride tipleri saymak mümkündür. $a = (a_1, \dots, a_n)$ bir modelde bir sıralı olsun. *Örüntüsü*, $\{1, \dots, n\}$'nin $a_i = a_j$ bağıntısının sınıflarına bölüntüsüdür. Örüntünün $k$ sınıfı varsa $b \in M^k$, $a$'nın farklı elemanlarını $a$'daki ilk yerlerinin sırasıyla listelesin. Örüntü ile $\operatorname{tp}(b)$, $\operatorname{tp}(a)$'yı belirler, çünkü $a$ hakkında bir formül, bazı değişkenleri eşitlenmiş olarak, $b$ hakkında bir formüldür. Tersine $\operatorname{tp}(a)$, örüntüyü ve $\operatorname{tp}(b)$'yi belirler. $\{1, \dots, n\}$'nin $k$ sınıfa bölüntülerinin sayısı, $S(n, k)$ ikinci tür Stirling sayısıdır. Demek ki şu geçerlidir:
$$ \lvert S_n(T) \rvert = \sum_{k=1}^{n} S(n, k) \cdot P(k) , $$
burada $P(k)$, $k$ farklı elemanın tiplerinin sayısıdır. Bu tiplere *parçalar* deriz.

::: algorithm alg:omty-count-types (Tipleri sayma)
Girdi: $n \geq 1$ ve parçaların $P(1), \dots, P(n)$ sayıları. Çıktı: $\lvert S_n(T) \rvert$.

1. $k \leq n$ için $S(n, k)$'yi $S(0, 0) = 1$, $m \geq 1$ için $S(m, 0) = 0$ ve $S(m, j) = j \, S(m-1, j) + S(m-1, j-1)$ ile hesaplayın.
2. $k = 1, \dots, n$ için $S(n, k) \, P(k)$ çarpımlarının toplamını döndürün.
:::

Özyineleme geçerlidir, çünkü $m$ noktası ya kendi başına bir sınıf oluşturur ya da öbür $m - 1$ noktanın bir bölüntüsünün $j$ sınıfından birine katılır. `types` paketi toplamı kesin tam sayılarla hesaplar.

```go file=examples/F8/types/omty_count.go region=count
total := new(big.Int)
for k := 1; k <= n; k++ {
    term := new(big.Int).Mul(Stirling(n, k), pieces(k))
    total.Add(total, term)
}
return total
```

İki şey geçerliyse sayım doğrudur: parça tipi belirler; bu, niceleyici elemeden çıkar; ve her parça en az bir modelde ortaya çıkar. İkisini de dört teori için kontrol ederiz.

1. *Yoğun sıralamalar.* @thm:dfn-dlo-qe gereğince $k$ farklı elemanın bir tipini elemanların sırası belirler ve $k!$ sıranın her biri $\mathbb{Q}$ içinde ortaya çıkar. $n = 1, \dots, 6$ için sayılar $1, 3, 13, 75, 541, 4683$'tür. @fig:omty-counts $n = 3$ için $13$ tipi gösterir.
2. *Sonsuz kümeler.* @thm:qelm-examples gereğince her $k$ için bir parça vardır. Sayılar bölüntülerin sayılarıdır: $1, 2, 5, 15, 52$.
3. *Rastgele çizge.* Bölüm 9, onda niceleyici eleme olduğunu ve her sonlu çizgenin onun içinde ortaya çıktığını ispatlar. Demek ki parçalar $\{1, \dots, k\}$ üzerindeki $2^{k(k-1)/2}$ çizgedir ve sayılar $1, 3, 15, 127, 1895$'tir.
4. *$\mathbb{F}_q$ üzerinde vektör uzayları.* $T$, Bölüm 4'ün $\mathcal{L}_{\mathbb{F}_q}$ dilinde, $\mathbb{F}_q$ üzerindeki sonsuz vektör uzaylarının teorisi olsun. Burada dilin fonksiyon sembolleri vardır ve örüntü yetmez. @thm:qelm-examples gereğince $a$'nın tipini, $W_a = \{\lambda \in \mathbb{F}_q^n : \lambda_1 a_1 + \dots + \lambda_n a_n = 0\}$ bağıntılar uzayı belirler. $\mathbb{F}_q^n$'nin her $W$ alt uzayı ortaya çıkar: birim vektörlerin, sonsuz bir uzayın içindeki $\mathbb{F}_q^n / W$'deki görüntülerini alın. Demek ki $\lvert S_n(T) \rvert$, $\mathbb{F}_q^n$'nin alt uzaylarının sayısıdır. Bu, $q = 2$ için $2, 5, 16, 67, 374$ ve $q = 3$ için $2, 6, 28, 212, 2664$ verir. Program aynı sayıları iki yolla bulur: parçaları, $\mathbb{F}_q^k$'nin hiçbir $e_i - e_j$ içermeyen alt uzayları olan yukarıdaki toplamla ve Gauss binom katsayılarının toplamıyla.

::: figure fig:omty-counts {fig=f8-omty-counts width=0.9}
Yoğun bir sıralamada üç elemanın $13$ tipi. Bir düzeydeki noktalar eşittir ve daha yüksek düzeyler daha büyüktür. Altı tipin üç farklı elemanı, altı tipin iki farklı elemanı, bir tipin ise tek elemanı vardır. Bu, $S(3, 1) \cdot 1 + S(3, 2) \cdot 2 + S(3, 3) \cdot 6 = 1 + 6 + 6$ toplamıdır.
:::

::: check chk:omty-ryll-nardzewski

1. İkisi de sonsuz olan iki sınıflı bir denklik bağıntısının teorisinin $\aleph_0$-kategorik olduğunu teoremle gösterin. Kaç $2$-tipi vardır?
2. Her tam sayı için bir sabitle $(\mathbb{Q}, <)$'nun teorisi neden $\aleph_0$-kategorik değildir? $1$-tiplerini sayın.
3. Yoğun sıralamalar için $\lvert S_4(T) \rvert$'yi $S(4, k) = 1, 7, 6, 1$'den hesaplayın.
:::
