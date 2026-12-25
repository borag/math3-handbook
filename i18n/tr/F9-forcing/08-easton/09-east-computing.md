---
title: Hesaplama
source: content/F9-forcing/08-easton/09-east-computing.md
source_hash: "3f27d8e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Programa bir $E$ planı ile $\alpha$ ve $\beta$ indislerini verin. Program, @thm:east-easton içindeki $M[G]$ modelinde $\aleph_\alpha^{\aleph_\beta}$ kardinalinin indisiyle cevap verir. Plan bir yasayı bozuyorsa program onu reddeder ve hatayı adıyla söyler. Bunun için yalnızca $2^\lambda$ için değil, bütün $\kappa^\lambda$ kuvvetleri için bir kurala ihtiyacımız var. SCH böyle bir kural verir ve bu kural yalnızca $2^\lambda$ değerlerini gerektirir.

::: proposition prop:east-powers (SCH altında bütün kuvvetler)
SCH doğru olsun, $\kappa$ ve $\lambda$ da sonsuz kardinaller olsun.

1. $\kappa \le 2^\lambda$ ise $\kappa^\lambda = 2^\lambda$ olur.
2. $2^\lambda < \kappa$ ve $\lambda < \operatorname{cf}(\kappa)$ ise $\kappa^\lambda = \kappa$ olur.
3. $2^\lambda < \kappa$ ve $\operatorname{cf}(\kappa) \le \lambda$ ise $\kappa^\lambda = \kappa^+$ olur.
4. $\kappa$ tekil ve $\rho = 2^{<\kappa}$ olsun. En az bir $\mu < \kappa$ için $2^\mu = \rho$ ise $2^\kappa = \rho$ olur. Değilse $2^\kappa = \rho^+$ olur.
:::

::: proof
*Madde 1.* $2^\lambda \le \kappa^\lambda \le (2^\lambda)^\lambda = 2^\lambda$.

*Madde 2 ve 3.* $\lambda$'yı sabit tutalım ve $\kappa > 2^\lambda$ üzerinde tümevarım kullanalım. Önce $\kappa = \nu^+$ olsun. O zaman $\nu \ge 2^\lambda$ olur ve madde 1 ya da tümevarım gereğince $\nu^\lambda \le \nu^+ = \kappa$ olur. Hausdorff formülü (@thm:cof-hausdorff) $\kappa^\lambda = \kappa \cdot \nu^\lambda = \kappa$ verir. $\kappa$ düzenli ve $\lambda < \kappa$ olduğundan bu, madde 2'dir.

Şimdi $\kappa$ bir limit kardinal olsun. Her $\nu < \kappa$ kardinali için, madde 1 ya da tümevarım gereğince $\nu^\lambda < \kappa$ olur. $\lambda < \operatorname{cf}(\kappa)$ ise $\lambda$'dan $\kappa$'ya her fonksiyon sınırlıdır. Bu yüzden $\kappa^\lambda$, bütün $\alpha < \kappa$ üzerinden $|\alpha|^\lambda$ toplamından büyük değildir ve bu toplam en çok $\kappa \cdot \kappa = \kappa$ olur.

$\theta = \operatorname{cf}(\kappa) \le \lambda$ olsun. O zaman $\kappa$ tekildir. $\kappa$, $i < \theta$ için $\kappa_i < \kappa$ sonsuz kardinallerinin supremumu olsun. König teoremi (@thm:cof-konig) gereğince $\kappa = \sum_{i < \theta} \kappa_i < \prod_{i < \theta} \kappa_i^+$ olur. $\nu_i = \kappa_i^+$ kardinalleri $\kappa$'nın altındadır, $\nu_i^\lambda$ kuvvetleri de öyledir. Bu yüzden şu elde edilir:
$$ \kappa^\lambda \le \Bigl( \prod_{i < \theta} \nu_i \Bigr)^\lambda = \prod_{i < \theta} \nu_i^\lambda \le \kappa^\theta \le \kappa^\lambda . $$
Dolayısıyla $\kappa^\lambda = \kappa^\theta$ olur. $2^\theta \le 2^\lambda < \kappa$ sağlanır ve SCH $\kappa^\theta = \kappa^+$ verir.

*Madde 4.* $\theta = \operatorname{cf}(\kappa)$ olsun. @eq:east-singular-power gereğince $2^\kappa = \rho^\theta$ olur. Birinci durumda $\mu \ge \theta$ ve $2^\mu = \rho$ olan bir $\mu < \kappa$ alın. O zaman $\rho^\theta = 2^{\mu \cdot \theta} = \rho$ olur. İkinci durumda $\operatorname{cf}(\rho) = \theta$ ve $2^\theta < \rho$ olur. $\rho$ için madde 3, $\rho^\theta = \rho^+$ verir.
:::

Demek ki SCH altında, düzenli kardinaller üzerindeki $\kappa \mapsto 2^\kappa$ fonksiyonu bütün kuvvetleri belirler. Madde 4, @prop:east-singular ile uyuşur ve oradaki kuralın yalnızca SCH'yi gerektirdiğini gösterir.

## Hesap makinesi

Program kardinallerle değil, indislerle çalışır. Şu biçimdeki $\alpha < \omega_\omega$ ordinallerini alır:
$$ \alpha = \omega_k \cdot c_{k + 1} + \dots + \omega_1 \cdot c_2 + \omega \cdot c_1 + c_0 $$ {#eq:east-index}
Burada $c_i$ sayıları doğal sayılardır. Program $(c_0, c_1, \dots, c_{k + 1})$ listesini tutar. Böyle iki ordinal, listelerin farklı olduğu son yerde karşılaştırılır. $c_0 > 0$ ise $\aleph_\alpha$ bir ardıl kardinaldir ve düzenlidir. $c_0 = 0$ ve $\alpha > 0$ ise kofinaliteyi son terim belirler: $c_{j + 1} > 0$ olan en küçük $j$ için $\operatorname{cf}(\alpha) = \omega_j$ olur. Örneğin $\operatorname{cf}(\aleph_{\omega_2 + \omega_1}) = \aleph_1$ olur.

$E$ için bir tablo, başlangıçları artan kuralların bir listesidir. İki tür kural vardır.

- “$2^{\aleph_\alpha} = \aleph_\gamma$” tek bir değer verir.
- “$\aleph_\delta$'dan başlayarak $2^{\aleph_\alpha} = \aleph_{\alpha + k}$, burada $k \ge 1$” sonraki kuralın başlangıcına kadar bütün düzenli kardinallerdeki değerleri verir.

::: algorithm alg:east-calculator (Alef kuvvetleri için bir hesap makinesi)
Girdi: $E$ için bir tablo ve @eq:east-index biçiminde $\alpha$ ve $\beta$ indisleri. Çıktı: $M[G]$ içinde $\aleph_\alpha^{\aleph_\beta} = \aleph_\gamma$ olan $\gamma$ indisi ya da tablonun bir yasayı bozan bir kuralı.

1. Her kuralın ilk değerini test edin. Bu değer daha önceki bir değerden küçükse ya da kofinalitesi, bulunduğu kardinalden büyük değilse tabloyu reddedin ve kuralı adıyla söyleyin.
2. $2^{\aleph_\beta} = \aleph_\pi$ olan $\pi$'yi bulun.
   1. $\aleph_\beta$ düzenliyse $\aleph_\pi$, tablodaki değerdir ya da @thm:east-easton içindeki madde 3'ün izin verdiği en küçük kardinaldir.
   2. $\aleph_\beta$ tekilse, $\aleph_\sigma$ kardinali $\delta < \beta$ olan $2^{\aleph_\delta}$ kardinallerinin supremumu olacak şekilde $\sigma$'yı bulun. $\operatorname{cf}(\aleph_\sigma) > \aleph_\beta$ ise $\pi = \sigma$ olur. Değilse $\pi = \sigma + 1$ olur.
3. $\alpha \le \pi$ ise $\pi$ cevabını verin.
4. $\aleph_\beta < \operatorname{cf}(\aleph_\alpha)$ ise $\alpha$ cevabını verin. Değilse $\alpha + 1$ cevabını verin.
:::

Adım 1, tanım kümesinin bütün kardinalleri için yeterlidir. İkinci türden bir kuralda ilk değer bir ardıl kardinaldir, sonrakiler de öyledir; bu yüzden kofinalite yasası onlar için de geçerlidir. Adım 2, düzenli $\aleph_\beta$ için @thm:east-easton, tekil olanlar için @prop:east-singular sonucudur. Adım 3 ve 4, @prop:east-powers içindeki ilk üç maddedir. Bunları kullanabiliriz, çünkü @prop:east-sch-models gereğince SCH, $M[G]$ içinde doğrudur. @fig:east-calculator bütün kararları gösterir.

::: figure fig:east-calculator {fig=f9-east-calculator width=0.95}
Hesap makinesinin $\aleph_\alpha^{\aleph_\beta}$ için kararları. Üstteki sorular $2^{\aleph_\beta} = \aleph_\pi$ olan $\pi$'yi bulur. Alttaki sorular $\aleph_\alpha$'yı onunla karşılaştırır. İşaretli yol, $\aleph_\omega^{\aleph_1}$ kuvvetinin $2^{\aleph_0} = \aleph_3$ ve $2^{\aleph_1} = \aleph_5$ olan modeldeki hesabıdır.
:::

$E(\aleph_0) = \aleph_\omega$ planı için program “rule 0: cf(aleph_w) is not greater than aleph_0” cevabını verir. Adım 2 aşağıdadır; $\beta$'nın yerinde $a$ vardır. `below` fonksiyonu supremumu bulur.

```go file=examples/F9/easton/calculator.go region=two
if a.Regular() {
    return t.regular(a)
}
s := t.below(a) // aleph_s is the supremum of 2^aleph_b for b < a
if a.Less(s.Cof()) {
    return s
}
return s.Plus(1)
```

Adım 3 ve 4 bir `switch` ile yazılır.

```go file=examples/F9/easton/calculator.go region=power
p := t.Two(b)
switch {
case a.Cmp(p) <= 0: // aleph_a <= 2^aleph_b
    return p
case b.Less(a.Cof()): // aleph_b < cf(aleph_a)
    return a
default:
    return a.Plus(1)
}
```

::: example ex:east-table (Beş modelde kuvvetler)
Satırlar, GCH'nin bir modeli üzerindeki Easton fonksiyonlarıdır; sütunlar ise $\kappa$ kardinalleridir. Program $2^\kappa$'yı bulur.

| Easton fonksiyonu | $\aleph_0$ | $\aleph_1$ | $\aleph_3$ | $\aleph_\omega$ | $\aleph_{\omega + 1}$ |
|---|---|---|---|---|---|
| yok (GCH) | $\aleph_1$ | $\aleph_2$ | $\aleph_4$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| $\aleph_0 \mapsto \aleph_3$, $\aleph_1 \mapsto \aleph_5$ | $\aleph_3$ | $\aleph_5$ | $\aleph_5$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| $\aleph_\alpha \mapsto \aleph_{\alpha + 2}$ | $\aleph_2$ | $\aleph_3$ | $\aleph_5$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 3}$ |
| $\aleph_n \mapsto \aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 1}$ | $\aleph_{\omega + 2}$ |
| $\aleph_0 \mapsto \aleph_{\omega_1}$ | $\aleph_{\omega_1}$ | $\aleph_{\omega_1 + 1}$ | $\aleph_{\omega_1 + 1}$ | $\aleph_{\omega_1 + 1}$ | $\aleph_{\omega_1 + 1}$ |

Dördüncü satır için $\aleph_0$'da bir kural yeterlidir, çünkü @thm:east-easton içindeki madde 3 öteki $\aleph_n$ kardinallerinde aynı değeri verir.

İkinci satırın modelinde program, başka tabanlarla şu kuvvetleri de bulur:
$$ \aleph_2^{\aleph_0} = \aleph_3, \quad \aleph_4^{\aleph_0} = \aleph_4, \quad \aleph_4^{\aleph_1} = \aleph_5, \quad \aleph_\omega^{\aleph_0} = \aleph_\omega^{\aleph_1} = \aleph_{\omega + 1}, \quad \aleph_{\omega_1}^{\aleph_0} = \aleph_{\omega_1}, \quad \aleph_{\omega_1}^{\aleph_1} = \aleph_{\omega_1 + 1} . $$
İlk üç değer @ex:east-powers ile uyuşur.
:::

Programın testleri bu değerlerden fazlasını kontrol eder. On bir tablo ve birçok indis ikilisi için iki yasayı, $\kappa^{\operatorname{cf}(\kappa)} > \kappa$ eşitsizliğini ve Hausdorff formülünü kontrol ederler.

Program, Easton'ın modelleri için cevap verir. Belirli büyük kardinaller tutarlıysa ZFC'nin, SCH'nin sağlanmadığı modelleri vardır ve program onlar için cevap veremez. Böyle bir modelde düzenli kardinallerdeki değerler $\aleph_\omega$'nın kuvvetini belirlemez ve bu türden hiçbir tablo yeterli olmaz.

::: check chk:east-computing
1. $\aleph_n \mapsto \aleph_{\omega + 1}$ olan modelde $\aleph_3^{\aleph_\omega}$ için adımları izleyin.
2. $\aleph_{\omega_1 \cdot 2 + \omega}$ ve $\aleph_{\omega_3}$ kardinallerinin kofinalitesini bulun.
3. Tabloda şu kurallar var: $\aleph_0$'dan başlayarak $2^{\aleph_\alpha} = \aleph_{\alpha + 3}$ ve $2^{\aleph_4} = \aleph_5$. Tablo hangi yasayı bozar?
4. GCH altında hangi $\alpha \le \omega$ için $\aleph_\alpha^{\aleph_0} \ne \aleph_\alpha$ olur?
:::
