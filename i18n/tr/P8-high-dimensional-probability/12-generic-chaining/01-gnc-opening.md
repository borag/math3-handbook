---
title: Her nokta için ayrı bir ağ
source: content/P8-high-dimensional-probability/12-generic-chaining/01-gnc-opening.md
source_hash: "4724896b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yine $t_k = e_k/\sqrt{1 + \log k}$ noktalarını ve $X_k = \langle g, t_k \rangle$ sürecini ele alalım. @prop:chn-gap gereğince $\sup_k \lvert X_k \rvert$ için beklenen değer en çok $2.1$'dir ve entropi integrali sonsuzdur. Zincirlemenin hangi adımda kaybettiğini arıyoruz. $a_k = \lvert t_k \rvert = 1/\sqrt{1 + \log k}$ olsun.

## Büyüklüğü verilen ağlar

Bölüm 10 bir ağın yarıçapını sabitler ve noktalarını sayar. Şimdi nokta sayısını sabitliyor ve uzaklıkları ölçüyoruz. $m$ düzeyine en çok $2^{2^m}$ noktalı bir $T_m$ kümesi verilir. Uzunluğu $\delta$ olan $2^{2^m}$ halka üzerinden birleşim sınırının maliyeti yaklaşık $\delta \, 2^{m/2}$ olur. Buna göre $t$'ye en yakın noktalardan geçen bir zincirin maliyeti, bir sabit çarpan farkıyla, şudur:
$$ \sum_{m \ge 0} 2^{m/2} d(t, T_m) , \qquad d(t, T_m) = \min_{s \in T_m} d(s, t) . $$ {#eq:gnc-one-point}
@thm:chn-dudley ispatında toplamda her düzeyin en uzun halkası yer alır. Bu yüzden o sınırın büyüklüğü şudur:
$$ \sum_{m \ge 0} \sup_{t} 2^{m/2} d(t, T_m) . $$ {#eq:gnc-sup-inside}
Bu sayı, @eq:gnc-one-point toplamının $t$ üzerinden supremumundan çok daha büyük olabilir mi?

::: example ex:gnc-first-points (İlk $n$ nokta)
$T_0 = \{t_n\}$ olsun. $m \ge 1$ için $T_m$, $t_n$ noktasını ve ilk $2^{2^m} - 1$ noktayı, daha az nokta varsa bütün noktaları içersin.

*Bir nokta.* $2 \le k < n$ olsun. $t_k \notin T_m$ ise $k \ge 2^{2^m}$, dolayısıyla $2^m \le \log_2 k$ olur. $t_k$'nin $T_m$'ye uzaklığı en çok $\lvert t_k - t_n \rvert \le \sqrt2 \, a_k$ kadardır. $2^{m/2}$'nin, $2^m \le \log_2 k$ olan bütün $m$'ler üzerinden toplamı en çok $\frac{\sqrt2}{\sqrt2 - 1} \sqrt{\log_2 k}$ olur. Bu nedenle şu elde edilir:
$$ \sum_{m \ge 0} 2^{m/2} d(t_k, T_m) \le \frac{2}{\sqrt2 - 1} \cdot \sqrt{\frac{\log k}{\log 2 \, (1 + \log k)}} < 5.8 . $$ {#eq:gnc-first-points}
$k = 1$ için yalnızca $m = 0$ terimi kalır ve bu terim en çok $\sqrt2$'dir. $k = n$ için bütün terimler $0$'dır. Demek ki $5.8$ sınırı her nokta ve her $n$ için geçerlidir.

*Bütün noktalar aynı anda.* $V_0, V_1, \ldots$, bu noktalardan oluşan ve $\lvert V_m \rvert \le 2^{2^m}$ koşulunu sağlayan herhangi kümeler olsun. $2^{2^m} < n$ ise bir $k \le 2^{2^m} + 1$ için $t_k \notin V_m$ olur ve bu noktanın diğer her noktaya uzaklığı $a_k$'den büyüktür. Bu yüzden @eq:gnc-sup-inside toplamında $m$ düzeyinin terimi en az $2^{m/2} (1 + \log(2^{2^m} + 1))^{-1/2} \ge 0.69$ olur. Bu düzeylerin sayısı $\log \log n$ mertebesindedir. Dolayısıyla @eq:gnc-sup-inside toplamı, kümelerin her seçimi için, $n$ ile birlikte $\infty$'a ıraksar.
:::

@fig:gnc-opening her iki toplamı gösteriyor. $k \approx 2^{2^M}$ olan bir noktanın maliyetinin büyük kısmı $M$ yakınındaki düzeylerdedir.

$0$ yakınındaki nokta gereklidir. $T_m$ yalnızca ilk $2^{2^m}$ noktayı içerirse bunların her birinin uzunluğu en az yaklaşık $2^{-m/2}$ olur. Bu yüzden $t_k$'den önceki her düzeyin maliyeti en az bir sabit kadardır ve $t_k$ için toplam $\log \log k$ gibi büyür.

## İki adımın sırası

Birleşim sınırı, küçük olasılıklı bir istisna dışında, bütün düzeylerin bütün halkaları için birlikte geçerlidir. İstisnanın dışında bir $t$ noktasının halkalarını toplarız. Ancak ondan sonra $t$ üzerinden supremum alırız. Bu sıraya **jenerik zincirleme** (generic chaining) denir.

Artık her $T$ kümesi için, @eq:gnc-one-point toplamının supremumunu en küçük yapan $T_m$ kümelerini sorabiliriz. Bu değer $\mathbb{E} \sup_t X_t$'yi, bir sabit çarpan farkıyla, üstten sınırlar. Bir Gauss süreci için bu değer her zaman gerçek büyüklük müdür? Talagrand 1987'de öyle olduğunu ispatladı.

::: check chk:gnc-opening
1. @ex:gnc-first-points içinde $n = 100$ için $T_1$'de ve $T_2$'de hangi noktalar vardır?
2. $n = 100$ alarak @eq:gnc-one-point toplamını $t_1$ ve $t_4$ için hesaplayın.
:::
