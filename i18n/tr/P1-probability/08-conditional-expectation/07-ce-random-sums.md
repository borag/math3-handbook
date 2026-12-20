---
title: Rastgele toplamlar ve Wald özdeşliği
source: content/P1-probability/08-conditional-expectation/07-ce-random-sums.md
source_hash: "7d75b498"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sigorta şirketi bir yıl içinde $N$ hasar bildirimi alıyor ve hasarların büyüklükleri avro cinsinden $X_1, X_2, \dots$ değerleridir. Şirketin ödediği toplam şudur:
$$ S = X_1 + X_2 + \cdots + X_N , $$
Bu, terim sayısı da terimleri de rastgele olan bir toplamdır ve $N = 0$ iken $S = 0$ olur. Açılıştaki zar ve madenî paralar da bu türden bir toplamdır: $H$, tura gelme göstergelerinin $N$ tanesinin toplamıdır. @fig:ce-random-sum altı oyunu ve $H$'nin dağılımını gösteriyor.

::: figure fig:ce-random-sum {fig=p1-random-sum width=1}
Terim sayısı rastgele olan bir toplam. (a) Zar ve madenî paralarla oynanan altı oyun: her satırda $N$ atış, her tura için dolu bir kare ve sağda toplam $H$ vardır. (b) $H$'nin dağılımı, $\mathbb{P}(H = h) = \frac16 \sum_{n=1}^{6} \binom{n}{h} 2^{-n}$, ve üçgenle işaretlenmiş ortalaması $\frac74$.
:::

$N$ sabit bir $n$ sayısı olsaydı ortalama $n\mu$ olurdu. Burada $\mu$, bir terimin ortalamasıdır. $N$ rastgele ama terimlerden bağımsızsa $N$'ye göre koşullandırın. $N = n$ verildiğinde toplam $X_1 + \cdots + X_n$ olur, bu yüzden koşullu ortalaması $n\mu$'dür. O zaman kule kuralı $\mathbb{E}[S] = \mathbb{E}[N\mu] = \mathbb{E}[N] \, \mu$ sonucunu verir: ortalama terim sayısı çarpı bir terimin ortalaması. Abraham Wald bu kuralı 1944'te, aşağıda ele aldığımız daha güçlü bir biçimde ispatladı [@wald1944].

## Wald özdeşliği

::: theorem thm:wald-identity (Wald özdeşliği)
$X_1, X_2, \dots$ ortak bir dağılıma ve $\mu$ ortalamasına sahip bağımsız rastgele değişkenler olsun. $N$, değerlerini $\{0, 1, 2, \dots\}$ kümesinden alan, $\mathbb{E}[N] < \infty$ olan ve $X_1, X_2, \dots$ dizisinden bağımsız bir rastgele değişken olsun. $S = X_1 + \cdots + X_N$ olsun. O zaman şu eşitlik geçerlidir:
$$ \mathbb{E}[S] = \mathbb{E}[N] \, \mu . $$
Ayrıca $\operatorname{Var}(X_1) = \sigma^2 < \infty$ ve $\mathbb{E}[N^2] < \infty$ ise şu eşitlik de geçerlidir:
$$ \operatorname{Var}(S) = \mathbb{E}[N] \, \sigma^2 + \mu^2 \operatorname{Var}(N) . $$
:::

::: proof
İspatı $X_i$ değişkenleri kesikli olduğunda veriyoruz. O zaman $S$ kesiklidir ve Kısım 1 ile 4'ün araçları $(N, S)$ ikilisine uygulanır. Genel durum, kesikli bir $N$ ve integrallenebilir herhangi bir $S$ için kule kuralını gerektirir. Bu kural da N6'daki genel integralden aynı biçimde çıkar.

$\mathbb{P}(N = n) > 0$ olan bir $n$ seçin. $\{N = n\}$ olayı $(X_1, \dots, X_n)$'den bağımsızdır, bu yüzden şu bulunur:
$$ \mathbb{P}(S = s \mid N = n) = \frac{\mathbb{P}(N = n, \, X_1 + \cdots + X_n = s)}{\mathbb{P}(N = n)} = \mathbb{P}(X_1 + \cdots + X_n = s) . $$
$N = n$ verildiğinde $S$ toplamı, $S_n = X_1 + \cdots + X_n$ toplamının dağılımına sahiptir. Dolayısıyla @thm:linearity-expectation gereğince $\mathbb{E}[S \mid N = n] = n\mu$ olur ve aynı biçimde $\mathbb{E}\big[\sum_{i \le N} |X_i| \bigm| N = n\big] = n \, \mathbb{E}[|X_1|]$ elde edilir.

Kule kuralı $\mathbb{E}[|S|] < \infty$ koşulunu ister. Negatif olmayan $T = \sum_{i \le N} |X_i|$ değişkeni için @thm:tower-rule ispatı hiçbir koşul olmadan çalışır, çünkü negatif olmayan terimli bir çift katlı seri herhangi bir sırayla toplanabilir. Böylece $\mathbb{E}[T] = \sum_n n \, \mathbb{E}[|X_1|] \, \mathbb{P}(N = n) = \mathbb{E}[N] \, \mathbb{E}[|X_1|] < \infty$ olur. $|S| \le T$ olduğundan $S$ değişkeninin bir beklenen değeri vardır ve kule kuralı $\mathbb{E}[S] = \mathbb{E}[\mathbb{E}[S \mid N]] = \mathbb{E}[N\mu] = \mathbb{E}[N] \, \mu$ sonucunu verir.

Varyansa gelince, $N = n$ verildiğinde toplamın varyansı $n\sigma^2$'dir, çünkü bağımsız değişkenlerin varyansları toplanır (@thm:variance-of-sum). Böylece $\mathbb{E}[S^2 \mid N = n] = n\sigma^2 + n^2\mu^2$ olur ve negatif olmayan terimlerle aynı akıl yürütme $\mathbb{E}[S^2] = \mathbb{E}[N] \sigma^2 + \mu^2 \mathbb{E}[N^2] < \infty$ sonucunu verir. Şimdi $\mathbb{E}[S \mid N] = N\mu$ ve $\operatorname{Var}(S \mid N) = N\sigma^2$ ile @thm:total-variance şunu verir:
$$ \operatorname{Var}(S) = \mathbb{E}[N\sigma^2] + \operatorname{Var}(N\mu) = \mathbb{E}[N] \, \sigma^2 + \mu^2 \operatorname{Var}(N) . $$
:::

::: lean thm:wald-identity
:::

Varyans yine iki parçadan oluşur. Birincisi olan $\mathbb{E}[N] \sigma^2$, terimlerin gürültüsüdür. İkincisi olan $\mu^2 \operatorname{Var}(N)$, terim sayısının belirsizliğinden gelir. Zar ve madenî paralar için $\mu = \frac12$, $\sigma^2 = \frac14$, $\mathbb{E}[N] = \frac72$ ve $\operatorname{Var}(N) = \frac{35}{12}$ olduğundan, Kısım 4'teki gibi $\operatorname{Var}(H) = \frac78 + \frac{35}{48} = \frac{77}{48}$ bulunur.

::: example ex:ce-wald-examples (Rastgele toplamlar)
1. Bir sigortacı $\mathbb{E}[N] = 200$ hasar bekliyor ve varyans $\operatorname{Var}(N) = 200$, tıpkı bir Poisson sayımında olduğu gibi (@def:poisson). Hasarların ortalaması 1000 avro, standart sapması 1500 avrodur. O zaman $\mathbb{E}[S] = 200\,000$ avro ve $\operatorname{Var}(S) = 200 \cdot 1500^2 + 1000^2 \cdot 200 = 6.5 \cdot 10^8$ olur; standart sapma yaklaşık $25\,500$ avrodur.
2. Bir tavuk $N$ yumurta bırakıyor ve her yumurta bağımsız olarak $p$ olasılıkla çıkıyor. Çıkan civcivler $K = \mathbf{1}_1 + \cdots + \mathbf{1}_N$ olmak üzere $\mathbb{E}[K] = p \, \mathbb{E}[N]$ ve $\operatorname{Var}(K) = p(1 - p) \, \mathbb{E}[N] + p^2 \operatorname{Var}(N)$ elde ederiz. Ortalaması $\lambda$ olan bir Poisson $N$ için ikisi de $p\lambda$'ya eşittir. @exr:ce-poisson-split, o zaman $K$'nin ortalaması $p\lambda$ olan bir Poisson olduğunu gösterir.
:::

## Sayı terimlere baktığında

Birçok kullanımda $N$ terimlerden bağımsız değildir. Bir kumarbaz, bir kural dur diyene kadar oynar ve kural o ana kadarki sonuçlara bakar. Wald'ın kendi teoremi bu durumu da kapsar. Her $n$ için $\{N = n\}$ olayı $X_1, \dots, X_n$ ile belirleniyorsa $N$'ye bir durma zamanı diyelim: geleceğe bakmadan ne zaman duracağınızı bilirsiniz. Wald, $\mathbb{E}[N] < \infty$ olan bir durma zamanı $N$ için de $\mathbb{E}[S] = \mathbb{E}[N] \, \mu$ eşitliğinin geçerli kaldığını gösterdi [@wald1944]. Fikir, $S = \sum_{i \ge 1} X_i \mathbf{1}_{\{N \ge i\}}$ yazmaktır. $\{N \ge i\}$ olayı $\{N \le i - 1\}$ olayının tümleyenidir, bu yüzden $X_1, \dots, X_{i-1}$ ile belirlenir ve $X_i$'den bağımsızdır. Dolayısıyla her terimin ortalaması $\mu \, \mathbb{P}(N \ge i)$ olur ve kuyruk formülü (@prop:tail-formula) bunları $\mu \, \mathbb{E}[N]$ olarak toplar. @exr:ce-wald-proof, $N$ sınırlı olduğunda ispatı tamamlamanızı ister.

::: example ex:ce-wald-stopping (İlk altıya kadar zar atmak)
Hilesiz bir zarı ilk 6 gelene kadar atın ve $S$, 6 dahil bütün atışların toplamı olsun. Atış sayısı $N$, $\mathbb{E}[N] = 6$ olan bir durma zamanıdır, bu yüzden $\mathbb{E}[S] = 6 \cdot 3.5 = 21$ olur. Kontrol: 6'dan önceki $N - 1$ atış $\{1, \dots, 5\}$ üzerinde düzgündür ve ortalaması 3'tür, bu yüzden $\mathbb{E}[S] = 3 \cdot 5 + 6 = 21$.
:::

Bir sonuç adil oyunlarla ilgilidir. Bir oyunun her turunun ortalama kazancı $\mu = 0$ ise, $\mathbb{E}[N] < \infty$ olan hiçbir durma kuralı pozitif bir ortalama kazanç vermez: $\mathbb{E}[S] = \mathbb{E}[N] \cdot 0 = 0$. “Öndeyken dur” kuralı başarısız olur, çünkü öne geçene kadar geçen sürenin ortalaması sonsuzdur.

İşte bir karşı örnek. $X_1, X_2, \dots$, $\mathbb{P}(X_i = 1) = \mathbb{P}(X_i = 0) = \frac12$ olan bağımsız adil bitler olsun. $X_2 = 1$ ise $N = 2$, değilse $N = 1$ olsun. Bu $N$ ileriye bakar: ilk bitten sonra durup durmayacağına karar vermek için ikinci biti okur. O zaman her iki durumda da $S = X_1 + X_2$ olur, bu yüzden $\mathbb{E}[S] = 1$ çıkar. Ama $\mathbb{E}[N] \, \mu = \frac32 \cdot \frac12 = \frac34$. Özdeşlik tutmaz.

::: pitfall pit:ce-wald-independence (N'nin terimlere nasıl bağlı olduğunu kontrol edin)
Wald özdeşliği, $N$'nin terimlerden bağımsız olmasını ya da bir durma zamanı olmasını ve $\mathbb{E}[N] < \infty$ koşulunu ister. Karşı örnekteki gibi gelecekteki terimlere bakan bir sayı için $\mathbb{E}[S] = \mathbb{E}[N] \mu$ eşitliğini kullanmayın. Varyans formülü de $N$'nin terimlerden bağımsız olmasını ister: durma zamanı için tutmayabilir (@exr:ce-random-sum-variance).
:::

::: check chk:ce-random-sums
1. Bir otobüs $N$ yolcu taşıyor, $\mathbb{E}[N] = 30$ ve $\operatorname{Var}(N) = 25$, ve her yolcu 2 avro ödüyor. Hasılatın ortalamasını ve varyansını bulun. Her yolcu, diğerlerinden bağımsız olarak $\frac12$'şer olasılıkla 2 ya da 3 avro öderse ne olur?
2. Adil bir madenî parayı ilk tura gelene kadar atın ve $S$, yazı sayısı olsun. $X_i$, $i$'inci atışta yazının göstergesi olmak üzere Wald özdeşliğini kullanın.
3. $N$, ilk turadan önceki atış olsun. $N$ neden bir durma zamanı değildir?
:::
