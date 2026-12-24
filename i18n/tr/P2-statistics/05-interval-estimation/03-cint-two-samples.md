---
title: İki örneklem
source: content/P2-statistics/05-interval-estimation/03-cint-two-samples.md
source_hash: "8bc849d5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok çalışma iki grubu karşılaştırır: yeni bir işlem ile eski bir işlem, iki makine, iki marka. İlgilenilen parametre, ortalamaların farkı $\mu_1 - \mu_2$ ya da varyansların oranıdır. Tasarım önemlidir. Bağımsız iki örneklem için bir aralık, eşleştirilmiş veriler için başka bir aralık gerekir.

::: example ex:cint-batteries (İki marka pil)
Ayşe, iki markanın şarj edilebilir pillerini aynı fotoğraf makinesinde bitene kadar çalıştırır ve saatleri kaydeder. Değerler, sabit bir tohumla normal dağılımlardan simüle edilmiştir. A markası, $m = 8$ pil:
$$ 18.4, \; 20.5, \; 16.2, \; 22.8, \; 21.3, \; 19.4, \; 19.4, \; 20.6 . $$
B markası, $n = 10$ pil:
$$ 16.7, \; 16.8, \; 19.7, \; 19.0, \; 17.3, \; 17.2, \; 18.0, \; 15.7, \; 16.3, \; 19.1 . $$
Ortalamalar $\bar x = 19.825$ ve $\bar y = 17.580$, örneklem varyansları $s_1^2 = 3.945$ ve $s_2^2 = 1.753$'tür. @fig:cint-two-sample iki örneklemi çiziyor.
:::

::: figure fig:cint-two-sample {fig=p2-cint-two-sample width=1}
Ayşe'nin pil saatleri nokta grafikleri olarak: üstte A markası, altta B markası; iki ortalama kısa dikey çubuklarla gösterilmiştir. Bunların altında, $\mu_1 - \mu_2$ için $\%95$'lik birleştirilmiş aralık $[0.59, 3.90]$ ve Welch aralığı $[0.46, 4.03]$, 2.245 kestirimiyle birlikte verilmiştir.
:::

## Eşit varyanslar

$X_1, \ldots, X_m$, $\mathcal N(\mu_1, \sigma^2)$ dağılımından bir örneklem, $Y_1, \ldots, Y_n$ ise aynı $\sigma$ ile $\mathcal N(\mu_2, \sigma^2)$ dağılımından bağımsız bir örneklem olsun. Her örneklem varyansı $\sigma^2$'yi kestirir. Bunları, ağırlıkları serbestlik derecelerine eşit alarak birleştiren niceliğe **birleştirilmiş varyans** (pooled variance) denir:
$$ S_p^2 = \frac{(m - 1) S_1^2 + (n - 1) S_2^2}{m + n - 2} . $$

::: theorem thm:cint-two-sample-t (İki örneklem $t$ aralığı)
Bu varsayımlar altında, $m, n \ge 2$ için şu aralık, $\mu_1 - \mu_2$ için kesin düzeyi $1 - \alpha$ olan bir güven aralığıdır:
$$ \bar X - \bar Y \pm t_{m+n-2, \alpha/2} \, S_p \sqrt{\frac1m + \frac1n} $$
:::

::: proof
İki örneklem bağımsızdır, bu yüzden $\bar X - \bar Y$ normaldir; ortalaması $\mu_1 - \mu_2$, varyansı $\sigma^2 (\frac1m + \frac1n)$'dir. $Z$ onun standartlaştırılmış hâli olsun. @thm:sdist-normal-sample gereğince $\frac{(m-1)S_1^2}{\sigma^2} \sim \chi^2(m-1)$ değişkeni $\bar X$'ten, $\frac{(n-1)S_2^2}{\sigma^2} \sim \chi^2(n-1)$ değişkeni de $\bar Y$'den bağımsızdır. İki örneklem bağımsız olduğu için $\bar X, S_1^2, \bar Y, S_2^2$ dört değişkeni bağımsızdır. @prop:sdist-chi-squared-additive gereğince $V = \frac{(m+n-2)S_p^2}{\sigma^2} \sim \chi^2(m + n - 2)$ olur ve $V$, $Z$'den bağımsızdır. @def:sdist-t gereğince, parametrelerin her değeri için şu geçerlidir:
$$ \frac{Z}{\sqrt{V/(m+n-2)}} = \frac{\bar X - \bar Y - (\mu_1 - \mu_2)}{S_p \sqrt{\frac1m + \frac1n}} \sim t(m + n - 2) , $$
Bu, $\mu_1 - \mu_2$'ye göre azalan bir pivottur ve aralığı @thm:cint-pivot-interval verir.
:::

::: lean thm:cint-two-sample-t
:::

Ayşe'nin verileri için $s_p^2 = \frac{7 \cdot 3.945 + 9 \cdot 1.753}{16} = 2.712$ olur. Buradan $s_p = 1.647$ ve standart hata $1.647 \sqrt{\frac18 + \frac1{10}} = 0.781$ bulunur. $t_{16, 0.025} = 2.120$ ile aralık $2.245 \pm 1.656 = [0.59, 3.90]$ saattir. A markası daha uzun dayanıyor; fark yarım saat ile dört saat arasında bir yerde.

## Eşit olmayan varyanslar

$\sigma_1 \ne \sigma_2$ ise birleştirilmiş varyans iki farklı şeyi karıştırır ve kesin pivot kaybolur. Bu, Behrens-Fisher problemidir ve basit bir kesin aralık yoktur. Standart yaklaşık yanıt Welch'indir.

::: proposition prop:cint-welch (Welch aralığı) {lean="none: the statement says that a law is close to a t law and gives no bound of the error, so it has no exact form"}
İki örneklem normal olsun ve varyansları $\sigma_1^2$ ile $\sigma_2^2$ olsun. $W^2 = \frac{S_1^2}{m} + \frac{S_2^2}{n}$ ve şu sayı tanımlansın:
$$ \nu = \frac{W^4}{\frac{(S_1^2/m)^2}{m - 1} + \frac{(S_2^2/n)^2}{n - 1}} . $$
$\frac{\bar X - \bar Y - (\mu_1 - \mu_2)}{W}$ değişkeninin dağılımı $t(\nu)$'ye yakındır ve $\bar X - \bar Y \pm t_{\nu, \alpha/2} W$ aralığının düzeyi $1 - \alpha$'ya yakındır.
:::

Bunu ispatsız veriyoruz. Fikir, $W^2$'nin ortalamasını ve varyansını bir $\chi^2(\nu)$ değişkeninin bir katının ortalaması ve varyansına eşitlemektir. Kaynaklar notlarda verilmiştir. $\nu$ sayısının tam sayı olması gerekmez ve $\min(m, n) - 1$ ile $m + n - 2$ arasında yer alır. Bu aralığa **Welch aralığı** (Welch interval) denir. Ayşe'nin verileri için $w = 0.818$ ve $\nu = 11.7$ olur. Böylece $t_{\nu, 0.025} = 2.185$ ve aralık $[0.46, 4.03]$ bulunur. Birleştirilmiş aralıktan biraz daha geniştir, çünkü A markasının varyansı daha büyük, örneklemi daha küçüktür. Birçok program Welch aralığını varsayılan olarak kullanır. Varyanslar eşitken az şey kaybettirir, eşit değilken daha güvenlidir.

## İki varyansın oranı

Yayılımları karşılaştırmak için $\frac{S_1^2 / \sigma_1^2}{S_2^2 / \sigma_2^2}$ pivotu kullanılır; @def:sdist-f gereğince bu pivotun dağılımı $F(m - 1, n - 1)$'dir. Bu pivot, $\frac{\sigma_1^2}{\sigma_2^2}$ için şu aralığı verir:
$$ \Bigl[ \frac{S_1^2}{S_2^2} \frac{1}{F_{m-1, n-1, \alpha/2}}, \; \frac{S_1^2}{S_2^2} F_{n-1, m-1, \alpha/2} \Bigr] $$
Sağ uçta $\frac{1}{F_{m-1,n-1,1-\alpha/2}} = F_{n-1,m-1,\alpha/2}$ eşitliği kullanılmıştır (@prop:sdist-t-squared-f). Ayşe'nin verilerinde oran $\frac{3.945}{1.753} = 2.25$, $F_{7,9,0.025} = 4.197$ ve $F_{9,7,0.025} = 4.823$ değerleri $[0.54, 10.85]$ aralığını verir. Aralık 1'i içerir, bu yüzden bu küçük örneklemler yayılımların farklı olup olmadığını ayırt edemez. $\sigma^2$ için olan aralık gibi bu aralık da normalliğe güçlü biçimde bağlıdır.

## Eşleştirilmiş veriler

Uyku çalışmasında her hasta iki ilacı da almıştı. Bir hastanın iki sayısı bağımsız değildir: korelasyonları 0.795'tir (@ex:desc-sleep-pairs). Doğru model, $D_i = Y_i - X_i$ farklarını tek bir örneklem olarak alır.

::: proposition prop:cint-paired (Eşleştirilmiş aralık)
$(X_1, Y_1), \ldots, (X_n, Y_n)$, $D_i = Y_i - X_i$ farkları $\mathcal N(\delta, \sigma_D^2)$ dağılımına sahip olacak biçimde b.a.d. çiftler olsun. O zaman $\bar D \pm t_{n-1,\alpha/2} \frac{S_D}{\sqrt n}$ aralığı, $\delta = \mathbb{E}(Y_1 - X_1)$ için kesin düzeyi $1 - \alpha$ olan bir güven aralığıdır; burada $S_D$, farkların örneklem standart sapmasıdır.
:::

::: proof
$D_i$ değişkenleri b.a.d. bir normal örneklemdir ve onlara @thm:cint-t-interval uygulanır.
:::

::: lean prop:cint-paired
:::

Uyku verileri için $\bar d = 1.58$, $s_D = 1.230$ ve standart hata 0.389'dur. $\%95$'lik aralık $1.58 \pm 2.262 \cdot 0.389 = [0.70, 2.46]$ saattir; bu, girişteki aralıktır. @fig:cint-paired eşleştirmenin neden işe yaradığını gösteriyor.

::: figure fig:cint-paired {fig=p2-cint-paired width=1}
Student'in uyku verileri: on hastanın her biri için, birinci ilaçla (solda) elde edilen ek uykudan ikinci ilaçla (sağda) elde edilene bir doğru parçası. Dokuz parça yükselir, biri yataydır. Düzeyler hastalar arasında çok değişir ama değişimler benzerdir.
:::

::: pitfall pit:cint-paired-as-independent (İki örneklem gibi çözümlenen eşleştirilmiş veriler)
Eşleştirmeyi unutup uyku verilerinin iki sütununa @thm:cint-two-sample-t uygularsak $s_p^2 = \frac{3.201 + 4.009}{2} = 3.605$ olur, standart hata $\sqrt{3.605 \cdot \frac{2}{10}} = 0.849$ bulunur ve $t_{18, 0.025} = 2.101$ ile aralık $[-0.20, 3.36]$ çıkar. Bu aralık 0'ı içerir ve eşleştirilmiş aralığın iki katı genişliktedir. Birleştirilmiş aralık, hastalar arasındaki büyük farkları gürültü sayar. Eşleştirme onları ortadan kaldırır, çünkü bir farkın varyansı $3.201 + 4.009 - 2 \cdot 2.848 = 1.513$'tür. @thm:cint-two-sample-t içindeki bağımsızlık varsayımı burada yanlıştır, bu yüzden düzeyi de yanlıştır.
:::

::: check chk:cint-two-samples
1. Büyüklükleri 5 ve 7 olan iki bağımsız normal örneklemin varyansları 4 ve 6'dır. $s_p^2$ değerini ve birleştirilmiş aralığın serbestlik derecesini bulun.
2. Aynı varyanslar için Welch'in $\nu$ değerini hesaplayın.
3. Eşleştirilmiş aralık $2n - 2$ yerine yalnızca $n - 1$ serbestlik derecesi kullandığı hâlde, neden iki örneklem aralığından daha kısa olabilir?
:::
