---
title: Kestiricileri karşılaştırmak
source: content/P2-statistics/03-point-estimation/08-pest-comparison.md
source_hash: "fb86adf1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün açılışında, hata eğrileri kesişen, bir madenî paranın $p$ değeri için üç kestirici gösterilmişti. Bu bir rastlantı değil, olağan durumdur. İşte ikinci bir örnek. $\bar X$, $\operatorname{Var} \bar X = 1$ olan normal bir örneklemin ortalaması olsun, yani $\bar X \sim \mathcal{N}(\theta, 1)$, ve $0 < c < 1$ olsun. Küçültülmüş $c\bar X$ kestiricisi ortalamayı 0'a doğru çeker. Yanlılığı $(c - 1)\theta$, varyansı $c^2$ olduğundan hata kareler ortalaması şudur:
$$ \operatorname{MSE}_{c\bar X}(\theta) = c^2 + (1 - c)^2 \theta^2 . $$
$\theta = 0$ için bu değer $c^2 < 1$ olur ve $\bar X$'ten daha iyidir. Büyük $|\theta|$ için sınırsız büyür. Eğri, 1 değerindeki yatay doğruyu $(1 - c)^2\theta^2 = 1 - c^2$ olduğu yerde keser, yani $|\theta| = \sqrt{\frac{1 + c}{1 - c}}$ noktasında: $c = 0.8$ için $|\theta| = 3$, $c = 0.5$ için $|\theta| = \sqrt3 \approx 1.73$. @fig:pest-mse-crossing içindeki resim üç eğriyi gösterir.

::: figure fig:pest-mse-crossing {fig=p2-pest-mse-crossing width=0.75}
$\operatorname{Var} \bar X = 1$ iken, normal ortalama $\theta$ için kestirici olarak $\bar X$, $0.8 \bar X$ ve $0.5 \bar X$ kestiricilerinin hata kareler ortalaması. Küçültülmüş her kestirici $\theta = 0$ yakınında $\bar X$'i yener, büyük $|\theta|$ için kaybeder. $0.8\bar X$ eğrisi doğruyla $\theta = \pm 3$ noktalarında kesişir.
:::

## Her yerde en iyi olan kestirici yoktur

Bir $T^*$ kestiricisi her $\theta$ için aynı anda en küçük hata kareler ortalamasına sahip olabilir mi? $T^*$, hatası $\theta_0$ noktasında 0 olan $\theta_0$ sabitini yenmek zorundadır. Bu yüzden $P_{\theta_0}$ altında 1 olasılıkla $T^* = \theta_0$ olur. Normal modelde bütün $P_\theta$ aynı sıfır kümelerine sahiptir. Dolayısıyla her $P_\theta$ altında $T^* = \theta_0$ olur ve aynı nedenle başka her $\theta_1$ için $T^* = \theta_1$ olur. Yani bu modelde her $\theta$ için en iyi olan bir kestirici yoktur.

Üç çıkış yolu vardır ve her biri istatistiğin bir koluna çıkar.

1. Kestirici sınıfını kısıtlayın. @thm:pest-lehmann-scheffe içinde gösterildiği gibi, yansız kestiriciler arasında çoğu zaman en iyi olan bir kestirici bulunur. $\theta_0$ sabiti yanlı olduğu için dışarıda kalır.
2. En kötü durumları karşılaştırın. Bir kestiricinin $\Theta$ üzerindeki en büyük hata kareler ortalaması olabilecek en küçük değerse, kestirici minimaks olur. Açılıştaki üçüncü kestirici $\frac{X + \sqrt n / 2}{n + \sqrt n}$ için hata sabittir: $n = 10$ iken $\frac{1}{4(\sqrt n + 1)^2} \approx 0.0144$, bu değer $\frac Xn$ kestiricisinin en büyük hatası olan $\frac{1}{4n} = 0.025$ değerinden küçüktür. Bu kestirici gerçekten minimakstır ve ispat için gerekli araçları P7 verir.
3. Ortalamaları karşılaştırın. Her $\theta$'ya bir ağırlık verin ve $\operatorname{MSE}(\theta)$ değerinin ağırlıklı ortalamasını en küçük yapın. Bu, Bölüm 7'de eşlenik önsellerle karşılaşacağımız ve P7'nin genel olarak işlediği Bayes kestiricilerine götürür.

Bir seçim gerektirmeyen daha zayıf bir karşılaştırma da vardır. Başka bir $T'$ kestiricisi için her $\theta$'da $\operatorname{MSE}_{T'}(\theta) \le \operatorname{MSE}_T(\theta)$ ise ve bazı $\theta$ için eşitsizlik kesinse, $T$ kestiricisi kabul edilemezdir. Kabul edilemez bir kestiriciyi kullanmak için bir neden yoktur. @prop:pest-s2-mse gereğince, normal bir varyans için $S_n^2$ hata kareler ortalaması bakımından kabul edilemezdir, çünkü $\hat\sigma_n^2$ her $\sigma^2$ için daha iyidir.

## Göreli etkinlik

İki tutarlı kestiricinin ikisinin de hataları $\frac{1}{\sqrt n}$ mertebesindeyse, büyük $n$ için varyanslarını karşılaştırırız. Yanlılıkların küçük olduğunu varsayalım ve $\operatorname{Var}_\theta T_{1,n} \approx \frac{v_1(\theta)}{n}$, $\operatorname{Var}_\theta T_{2,n} \approx \frac{v_2(\theta)}{n}$ olsun. $T_2$'nin $T_1$'e göre göreli etkinliği şudur:
$$ e(T_2, T_1) = \frac{v_1(\theta)}{v_2(\theta)} . $$
Bunun doğrudan bir anlamı vardır. $n$ gözlemli $T_1$, yaklaşık olarak $\frac{v_2}{v_1} n$ gözlemli $T_2$ ile aynı varyansa sahiptir. $e = 0.5$ ise, aynı doğruluk için $T_2$'nin $T_1$'in iki katı veriye ihtiyacı vardır.

Klasik örnek, $\theta$ etrafında simetrik bir dağılım için ortalama ile ortancanın karşılaştırılmasıdır. İkisi de $\theta$ merkezini kestirir. Ortalamanın varyansı $\frac{\sigma^2}{n}$'dir. [[median|Ortanca]] için ise bir limit teoremi gerekir. P1'deki dağılımda yakınsamayı kullanırız (@def:convergence-in-distribution).

::: proposition prop:pest-median-efficiency (Ortanca ile ortalama) {lean="none: rests on prop:sdist-quantile-asymptotic"}
$X_1, X_2, \dots$ dağılım fonksiyonu $F(x - \theta)$ olan bağımsız rastgele değişkenler olsun. Burada $F$'nin 0 noktasında sürekli ve pozitif bir $f$ yoğunluğu vardır ve $F(0) = \frac12$'dir. Tek sayı olan $n$'ler için $\operatorname{Med}_n$ örneklem ortancası olsun. O zaman
$$ \sqrt n (\operatorname{Med}_n - \theta) \to \mathcal{N}\Big( 0, \frac{1}{4 f(0)^2} \Big) \quad \text{dağılımda.} $$
Dağılımın ayrıca $\sigma^2$ varyansı varsa, ortancanın ortalamaya göre göreli etkinliği $4 f(0)^2 \sigma^2$'dir. Bu değer normal dağılım için $\frac2\pi \approx 0.64$, yoğunluğu $\frac{1}{2b} e^{-|x|/b}$ olan Laplace dağılımı için 2'dir.
:::

::: proof
$\theta = 0$ alabiliriz. $n = 2m + 1$ olsun ve $x$'i sabitleyin. Ortanca, ancak ve ancak en az $m + 1$ gözlem $\frac{x}{\sqrt n}$ değerinden küçük ya da ona eşitse $\frac{x}{\sqrt n}$ değerinden küçük ya da ona eşittir. Bu tür gözlemlerin sayısı olan $B_n$, $p_n = F(\frac{x}{\sqrt n})$ olmak üzere $\operatorname{Bin}(n, p_n)$ dağılımına sahiptir, dolayısıyla
$$ P\big( \sqrt n \operatorname{Med}_n \le x \big) = P(B_n \ge m + 1) = 1 - P(B_n \le m) . $$
$f$, 0 noktasında sürekli olduğundan $p_n = \frac12 + \frac{x}{\sqrt n}\big( f(0) + \varepsilon_n \big)$ yazılır ve $\varepsilon_n \to 0$'dır. $B_n$'i ortalaması $np_n$ ve standart sapması $s_n = \sqrt{n p_n (1 - p_n)}$ ile standartlaştırın ve şunu alın:
$$ z_n = \frac{m - np_n}{s_n} = \frac{-\frac12 - x\sqrt n \, (f(0) + \varepsilon_n)}{s_n} , $$
Böylece $P(B_n \le m)$, standartlaştırılmış toplamın $z_n$'den küçük ya da ona eşit olma olasılığıdır.

$\frac{s_n}{\sqrt n} \to \frac12$ olduğundan $z_n \to -2 f(0) x$ elde ederiz. Berry-Esseen sınırı (@prop:berry-esseen), her $n$ için $B_n$'in $n$ Bernoulli teriminin toplamına uygulanır. Bu terimlerin oranı $\frac{\rho}{\sigma^3} = \frac{p_n^2 + (1 - p_n)^2}{\sqrt{p_n(1 - p_n)}}$, $p_n \to \frac12$ olduğu için büyük $n$ değerlerinde 3'ün altında kalır. Böylece
$$ \big| P(B_n \le m) - \Phi(z_n) \big| \le \frac{0.4748 \cdot 3}{\sqrt n} \to 0 . $$
Dolayısıyla $P(\sqrt n \operatorname{Med}_n \le x) \to 1 - \Phi(-2f(0)x) = \Phi(2 f(0) x)$ olur. Bu, $\mathcal{N}(0, \frac{1}{4f(0)^2})$ dağılımının $x$ noktasındaki dağılım fonksiyonudur.

$\frac{\sigma^2}{n}$ ve $\frac{1}{4 f(0)^2 n}$ varyanslarının oranı $4 f(0)^2 \sigma^2$'dir. $\mathcal{N}(0, \sigma^2)$ için $f(0) = \frac{1}{\sqrt{2\pi}\sigma}$ ve etkinlik $\frac{4\sigma^2}{2\pi\sigma^2} = \frac2\pi$ olur. Laplace dağılımı için $f(0) = \frac{1}{2b}$ ve $\sigma^2 = 2b^2$ olduğundan etkinlik $4 \cdot \frac{1}{4b^2} \cdot 2b^2 = 2$ olur.
:::

Normal dağılımda ortanca, ortalamanın yaklaşık $\frac{\pi}{2} \approx 1.57$ katı gözleme ihtiyaç duyar. Kuyrukları daha ağır olan Laplace dağılımında ise yalnızca yarısı kadar gözlem yeter. @fig:pest-mean-median içindeki resim, Bölüm 2'de tanımlanan $\nu$ serbestlik dereceli Student $t$ dağılımları için etkinliği gösterir. $\nu = 3$ için ortanca daha iyidir ve etkinlik yaklaşık 1.62'dir. $\nu = 1$ olan $t$ dağılımı yani Cauchy dağılımında ortalamanın varyansı hiç yoktur: $\bar X_n$, tek bir gözlemle aynı Cauchy dağılımına sahiptir ve tutarlı değildir, ortanca ise tutarlıdır.

::: figure fig:pest-mean-median {fig=p2-pest-mean-median width=0.75}
$\nu = 3, \dots, 30$ serbestlik dereceli Student $t$ dağılımları için ortancanın ortalamaya göre göreli etkinliği $4 f(0)^2 \sigma^2$. 1'deki doğrunun üstünde ortanca daha iyidir. Noktalar $\nu = 3$ için yaklaşık 1.62 değerinden normal değer $\frac2\pi \approx 0.64$ değerine (kesikli çizgi) doğru düşer.
:::

## Etkin mi, dirençli mi

Ortalama, normal bir merkez için en iyi yansız kestiricidir (@ex:pest-umvu-cases). Ortanca ise normal dağılımda bilginin yaklaşık üçte birini kaybeder ama dirençlidir. Tek bir aykırı değer ortalamayı istediği kadar uzağa götürebilir, ortancayı ise en çok komşu bir gözleme kadar kaydırır. Kuyruklar ağırsa ya da birkaç değer yanlış olabilirse ortanca kazanır. Bölüm 1'deki [[trimmed-mean|kırpılmış ortalama]] (@def:desc-trimmed-mean) ikisinin arasında yer alır.

Seçim, veri hakkında ne düşündüğümüze bağlıdır. Bu, yine model sorusudur (@pit:pest-model-assumption). P7, bütün bir model aralığında etkin kalan kestiricileri inceler.

::: pitfall pit:pest-efficiency-asymptotic (Göreli etkinlik büyük örneklem ölçüsüdür)
$\frac2\pi$ etkinliği, $n \to \infty$ iken bir limittir. Küçük örneklemlerde varyansların kesin oranı farklıdır. Büyüklüğü 3 olan normal örneklemlerde ortancanın varyansı $0.449\,\sigma^2$, ortalamanın varyansı $0.333\,\sigma^2$'dir, dolayısıyla oran $0.64$ değil $0.74$'tür. Büyüklük 11 için oran $0.66$'dır. Küçük örneklemlerde `MonteCarlo` ile ve Go paketinin `Median` kestiricisiyle simülasyon yapın.
:::

::: check chk:pest-comparison
1. $\bar X \sim \mathcal{N}(\theta, 1)$ için, $0.9\bar X$ hangi $\theta$ değerlerinde $\bar X$'ten daha küçük hata kareler ortalamasına sahiptir?
2. 101 normal gözlemli bir örneklemin ortancası, kaç gözlemin ortalaması ile yaklaşık aynı varyansa sahiptir?
3. $F(x) = \frac{1}{1 + e^{-x}}$ olan ve varyansı $\frac{\pi^2}{3}$ olan lojistik dağılım için ortancanın ortalamaya göre göreli etkinliğini bulun.
:::
