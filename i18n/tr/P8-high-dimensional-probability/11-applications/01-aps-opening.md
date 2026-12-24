---
title: Az veri üzerine iki soru
source: content/P8-high-dimensional-probability/11-applications/01-aps-opening.md
source_hash: "d295b3a7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X$, $\mathbb{R}^n$ içinde $\mathbb{E} \lvert X \rvert^2 < \infty$ koşulunu sağlayan bir rastgele vektör olsun ve $\Sigma = \mathbb{E} XX^{\mathsf T}$, @sec:rvd-isotropic kısmındaki gibi, onun ikinci momentlerinin matrisi olsun. $X$'in beklenen değeri $0$ ise bu, kovaryans matrisidir. $\Sigma$'yı bilmiyoruz ama elimizde $X$'in bağımsız $X_1, \ldots, X_N$ kopyaları var. Doğal kestirim, örneklem üzerinden alınan ortalamadır:
$$ \Sigma_N = \frac1N \sum_{i=1}^N X_i X_i^{\mathsf T} , \qquad \mathbb{E} \Sigma_N = \Sigma . $$ {#eq:aps-sample}

Hatayı $\lVert \Sigma_N - \Sigma \rVert$ ile ölçeriz. Her $x$ birim vektörü için $\langle \Sigma x, x \rangle$ sayısı, $\langle X, x \rangle$ izdüşümünün ikinci momentidir ve şu eşitlik geçerlidir:
$$ \lVert \Sigma_N - \Sigma \rVert = \max_{\lvert x \rvert = 1} \Big\lvert \frac1N \sum_{i=1}^N \langle X_i, x \rangle^2 - \mathbb{E} \langle X, x \rangle^2 \Big\rvert . $$ {#eq:aps-error}
Demek ki norm, bütün yönler üzerindeki en büyük hatadır. Hatanın, $\lVert \Sigma \rVert$ değerinin en çok $\%10$'u olması için $N$ ne kadar büyük olmalıdır? Bu hata özdeğerleri de (@cor:man-weyl) ve bir boşluk varsa özvektörleri de denetler.

::: example ex:aps-frobenius (Elemanların hatalarının küçük olması yetmez)
$X$, $\mathbb{R}^n$ içinde bir standart Gauss vektörü olsun. $\Sigma_N - I$ matrisinin bir elemanının karesinin ortalaması köşegenin dışında $\frac1N$, köşegenin üzerinde $\frac2N$ olur. $N = 1000$ için her eleman küçüktür. Ama $n^2$ karenin toplamının ortalaması $n(n + 1)/N$ olur ve en büyük tekil değerin karesi, bu toplamın en az $\frac1n$ kadarıdır. Böylece $\mathbb{E} \lVert \Sigma_N - I \rVert^2 \ge (n + 1)/N$ olur ve bu, $N$ sayısı $n$'den çok daha büyük olmadıkça küçük olmaz.
:::

En az $n$ örnek gerekmesinin ikinci bir nedeni vardır. $\Sigma_N$ matrisinin rankı en çok $N$'dir. $N < n$ ise $\Sigma_N x = 0$ olan bir $x$ birim vektörü vardır ve hata en az $\langle \Sigma x, x \rangle$ kadardır. Bu da en az $\Sigma$'nın en küçük özdeğeri kadardır.

Şimdi ikinci soruya geçelim. $A$, $m < n$ olan bir $m \times n$ matris olsun. $b = Ax$ vektörünü görüyoruz ve $x$'i istiyoruz. Örneğin $x \in \mathbb{R}^{1000}$ vektörünün sıfırdan farklı on koordinatı vardır ve $m = 200$'dür. $Az = b$ denkleminin çözümleri $x + \ker A$ kümesinin noktalarıdır ve doğrusal cebir bunlar arasında seçim yapamaz. $x$'in $s$-seyrek olduğunu ve $s$'nin $n$'den çok daha küçük olduğunu varsayalım. En seyrek çözümü arayabilirdik ama doğrudan arama, büyüklüğü $s$ olan bütün destekleri dolaşır. Şu dışbükey programı hesaplamak ise kolaydır:
$$ \text{minimize edin: } \lVert z \rVert_1 \quad \text{koşul:} \quad Az = b $$ {#eq:aps-program}
Bir $x$ vektörü, $b = Ax$ için @eq:aps-program programının biricik çözümü ise bu programla $x$ için **tam geri kazanım** (exact recovery) vardır denir. C6 bu programa taban takibi adını verir ve verilen bir $A$ matrisi üzerindeki koşulları inceler. Burada $A$ rastgeledir ve gereken satırların sayısını buluruz.

::: example ex:aps-two-measurements (Düzlemde bir ölçüm)
$n = 2$, $m = 1$ ve $x = (1, 0)$ olsun. $A = (3, 1)$ için $Az = 3$ denkleminin çözümleri $(1 - \tau, 3\tau)$ noktalarıdır. Burada $\lVert z \rVert_1 = \lvert 1 - \tau \rvert + 3 \lvert \tau \rvert > 1$ eşitsizliği $\tau \ne 0$ için geçerlidir, bu yüzden $x$ geri kazanılır. $A = (1, 3)$ için çözümler $(1 - 3\tau, \tau)$ noktalarıdır ve $z = (0, \frac13)$ çözümünün normu daha küçüktür: $\frac13$. $(\alpha, \beta)$ satırı $x$'i ancak ve ancak $\lvert \beta \rvert < \lvert \alpha \rvert$ ise geri kazanır. Bir Gauss satırı için bunun olasılığı $\frac12$'dir.
:::

İki sorunun biçimi aynıdır. Rastgele bir matrisin $A_1, \ldots, A_m$ satırları bağımsızdır ve $\frac1m \lvert Ax \rvert^2 = \frac1m \sum_i \langle A_i, x \rangle^2$ için, bir kümenin bütün $x$ elemanlarında aynı anda geçerli olan sınırlar isteriz. Kovaryans için bu küme küredir ve her iki sınıra da ihtiyacımız vardır. Geri kazanım için küme, $\lVert \cdot \rVert_1$ normunun $x$ noktasında artmadığı yönleri içerir ve yalnızca bu $h$ yönleri için $Ah \ne 0$ olmasına ihtiyacımız vardır.

::: check chk:aps-opening
1. Her biri $\frac12$ olasılıkla $X = 0$ ya da $X = 2e_1$ olsun. $\Sigma$ ve $X$'in kovaryans matrisi nedir?
2. $X$'in yalnızca $k$ değer aldığını varsayalım. $\Sigma$'nın rankı en çok kaç olabilir?
3. Neden hiçbir $1 \times 2$ $A$ matrisi, @eq:aps-program ile $(1, 0)$ ve $(0, 1)$ vektörlerinin ikisini birden geri kazanamaz?
:::
