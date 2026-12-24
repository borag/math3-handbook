---
title: Alıştırmalar
source: content/P2-statistics/05-interval-estimation/exercises.md
source_hash: "b1820e8f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cint-t-data {level=1}
@ex:cint-batteries içindeki Ayşe'nin on pilinden B markasının ortalama ömrü için $\%95$'lik $t$ aralığını bulun. Bu aralığı A markasının $t$ aralığıyla karşılaştırın. Böyle iki aralık üst üste biniyorsa, ortalamaların eşit olabileceği sonucu çıkar mı?
:::

::: exercise exr:cint-variance {level=1}
A markasının sekiz pilinden ($s_1^2 = 3.945$), $\chi^2_{7, 0.05} = 14.067$ ve $\chi^2_{7, 0.95} = 2.167$ alarak $\sigma^2$ ve $\sigma$ için $\%90$'lık aralığı bulun.
:::

::: exercise exr:cint-wilson-eight {level=1}
Bir ankette 20 öğrencinin 8'inin okula yürüyerek gittiği görülüyor. Oran için $\%95$'lik Wald ve Wilson aralıklarını bulun ve merkezlerini karşılaştırın.
:::

::: exercise exr:cint-sleep-99 {level=2}
Uyku farkları için, $t_{9, 0.005} = 3.250$ alarak ortalama kazanç için $\%99$'luk eşleştirilmiş aralığı, $t_{9, 0.01} = 2.821$ alarak da $\%99$'luk alt güven sınırını bulun. İkinci ilacın uykuyu artırdığı sonucu bu düzeyde de geçerli kalıyor mu?
:::

::: exercise exr:cint-pooled {level=2}
İki öğretim yöntemi bağımsız öğrenci gruplarında deneniyor. Birinci grupta $m = 12$ öğrenci var; ortalama kazanç 5.2 puan ve $s_1 = 0.8$. İkinci grupta $n = 15$ öğrenci var; ortalama kazanç 4.6 ve $s_2 = 0.9$. Ortak varyanslı normal dağılımlar varsayın.

1. $\mu_1 - \mu_2$ için birleştirilmiş $\%95$'lik aralığı bulun.
2. Welch aralığını bulun ve karşılaştırın.
:::

::: exercise exr:cint-welch-df {level=2}
@prop:cint-welch içindeki Welch $\nu$ değerinin $\min(m, n) - 1 \le \nu \le m + n - 2$ koşulunu sağladığını gösterin. $\nu = m + n - 2$ ne zaman olur?
:::

::: exercise exr:cint-plan {level=2}
1. Bir anket, bir oran için yarı genişliği 2 puan olan $\%95$'lik bir aralık verecek. Kaç kişiye ihtiyaç var? $\%99$ için kaç kişi gerekir?
2. Bir fabrika, torbaların ortalama kütlesini $\%95$ düzeyinde 2 g hata payıyla bilmek istiyor ve geçmiş veriler $\sigma \approx 15$ g veriyor. Kaç torba tartmalıdır?
:::

::: exercise exr:cint-zero {level=2}
Yeni bir süreç 10 parça üretiyor ve hiçbiri bozuk çıkmıyor. Bozulma oranı $p$ için $\%95$'lik Wald, Wilson ve Clopper-Pearson aralıklarını bulun. Hangisini bildirirdiniz?
:::

::: exercise exr:cint-exponential-mean {level=2}
Canan'ın toplamı 6.5 dakika olan beş bekleme süresi için (@ex:cint-exponential-rate), $\chi^2_{10, 0.05} = 18.307$ alarak ortalama bekleme süresi $\frac1\lambda$ için $\%95$'lik aralığı ve $\%95$'lik alt güven sınırını bulun.
:::

::: exercise exr:cint-coverage-curves {level=2 compute=true}
`examples/P2/interval` paketini kullanın.

1. $n = 30$ için, $p = 0.01, 0.02, \ldots, 0.99$ değerlerinde $\%95$'lik Wald, Wilson ve Clopper-Pearson aralıklarının kesin kapsamasını `Coverage` ile hesaplayın ve üç eğriyi çizin.
2. $n = 100$ ve $n = 1000$ için tekrarlayın. Wald eğrisi her yerde 0.95'e yaklaşıyor mu?
3. Agresti ve Coull aralığını yeni bir `Method` olarak ekleyin ve eğrisini Wilson eğrisiyle karşılaştırın.
:::

::: exercise exr:cint-one-sided-exact {level=3}
$X$, parametreleri $n$ ve $p$ olan binom dağılımlı olsun. $x < n$ için $p_U^1(x)$, $P_p(X \le x) = \alpha$ denkleminin çözümü olsun ve $p_U^1(n) = 1$ olsun.

1. Her $p$ için $P_p(p \le p_U^1(X)) \ge 1 - \alpha$ olduğunu ispatlayın.
2. $p_U^1(0) = 1 - \alpha^{1/n}$ olduğunu ve $\alpha = 0.05$ ile büyük $n$ için $p_U^1(0) \approx \frac3n$ olduğunu gösterin. Buna üç kuralı denir.
:::

::: exercise exr:cint-arcsine {level=3}
1. $\hat p$, $n$ denemedeki başarı oranı olsun. $0 < p < 1$ için $\sqrt n\,(\arcsin\sqrt{\hat p} - \arcsin\sqrt p) \to \mathcal N(0, \frac14)$ olduğunu dağılımda yakınsama anlamında ispatlayın.
2. 20 içinde 8 için arksinüs aralığını bulun ve @exr:cint-wilson-eight içindeki aralıklarla karşılaştırın.
:::

::: exercise exr:cint-wald-low {level=3}
Her $n$ için, bir oranın $\%95$'lik Wald aralığının kapsamasının 0.95'in altında kaldığı bir $p \in (0, 1)$ bulunduğunu ispatlayın. İpucu: $X = 0$ olayını düşünün.
:::

::: exercise exr:cint-predict-exponential {level=3}
$X_1, \ldots, X_{n+1}$, hızı $\lambda$ olan b.a.d. üstel rastgele değişkenler olsun.

1. $\frac{X_{n+1}}{\bar X_n}$ oranının $F(2, 2n)$ dağılımına sahip olduğunu, yani bir pivot olduğunu ispatlayın.
2. $X_{n+1}$ için $1 - \alpha$ düzeyinde bir öngörü aralığı türetin.
3. Canan'ın beş süresi için, $\bar x = 1.3$, $F_{2,10,0.025} = 5.456$ ve $F_{2,10,0.975} = 0.0254$ alarak hesaplayın.
:::

::: exercise exr:cint-neyman {level=4 source=neyman1937}
Neyman'ın 1937 tarihli makalesinin güven aralıklarını tanımlayan bölümünü okuyun. Onun tanımını @def:cint-confidence-set içindeki gösterimle yazın ve güven katsayısını nasıl okuduğunun @pit:cint-probability-of-mu ile nasıl örtüştüğünü açıklayın.
:::

::: exercise exr:cint-brown {level=4 source=brown2001}
Brown, Cai ve DasGupta, bir oran için Wald aralığının kapsamasını düzensiz ve kalıcı olarak niteler. @alg:cint-coverage ile $p = 0.2$ için 10'dan 100'e kadar her $n$ değerinde kapsamayı hesaplayın. Kapsamanın en düşük olduğu $n$ değerlerini bulun ve eğrinin neden salındığını açıklayın.
:::

::: exercise exr:cint-wilson-1927 {level=4 source=wilson1927}
Wilson'ın 1927 tarihli notu, $\hat p$ değerini standart hatanın içine koymak yerine $p$ cinsinden bir eşitsizliği çözer. Onun akıl yürütmesini izleyin, @prop:cint-wilson-solves sonucunu onun gösterimiyle türetin ve aralığının merkezinin, notun başlığında adı geçen ardışıklık yasasıyla nasıl ilişkili olduğunu açıklayın.
:::

## Konuşalım

- Bir gazete şöyle yazıyor: “Anketin hata payı 3 puandır, bu yüzden gerçek destek $\%47$ ile $\%53$ arasındadır.” Bu cümlede ne doğru, ne eksik?
- Clopper-Pearson aralığı hiçbir zaman $\%95$'ten az kapsamaz, Wilson aralığı ise bazen az kapsar. Bir tıbbi cihaz için hangisini, bir görüş anketi için hangisini kullanırdınız?
- Bir çalışma $\%95$ düzeyinde 20 aralık bildiriyor ve bunlardan biri sıfırı dışarıda bırakıyor. Bunu nasıl yorumlardınız?
