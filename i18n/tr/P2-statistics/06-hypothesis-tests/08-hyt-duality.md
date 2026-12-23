---
title: Testler, aralıklar ve çok sayıda test
source: content/P2-statistics/06-hypothesis-tests/08-hyt-duality.md
source_hash: "05c47a17"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Uyku verileri, Bölüm 5'te $\%95$'lik $t$ aralığı olarak $[0.70, 2.46]$ değerini ve @sec:hyt-t-tests kısmında $\mu = 0$ için p-değeri olarak 0.0028 değerini verdi. İki sonuç uyuşuyor: 0 aralığın dışındadır ve test 0'ı 0.05 düzeyinde reddeder. Bu bir rastlantı değildir. Bir güven kümesi, bir test ailesinin reddetmediği parametre değerlerinin kümesidir.

## İkilik

::: theorem thm:hyt-duality (Testler ve güven kümeleri)
1. Her $\theta_0 \in \Theta$ için $A(\theta_0)$, $H_0 : \theta = \theta_0$ hipotezinin $\alpha$ düzeyli bir testinin kabul bölgesi olsun. O zaman
$$ C(x) = \{\theta_0 \in \Theta : x \in A(\theta_0)\} $$
kümesi $1 - \alpha$ düzeyli bir güven kümesidir.
2. $C(X)$, $1 - \alpha$ düzeyli bir güven kümesi olsun. Her $\theta_0$ için, $\theta_0 \notin C(X)$ olduğunda $H_0 : \theta = \theta_0$ hipotezini reddeden testin düzeyi $\alpha$'dır.
:::

::: proof
Madde 1 için: ancak ve ancak $x \in A(\theta)$ ise $\theta \in C(x)$ olur. Bu yüzden her $\theta$ için şu olur:
$$ P_\theta\bigl(\theta \in C(X)\bigr) = P_\theta\bigl(X \in A(\theta)\bigr) \ge 1 - \alpha , $$
çünkü $\theta$ için yapılan test, doğru bir $\theta$'yı en çok $\alpha$ olasılıkla reddeder. Bu, @def:cint-confidence-set tanımıdır. Madde 2 için, test doğru bir $\theta_0$'ı $P_{\theta_0}(\theta_0 \notin C(X)) \le \alpha$ olasılığıyla reddeder.
:::

::: lean thm:hyt-duality
:::

İspat iki satırdır ama teorem, bu bölümdeki her testi bir aralığa ve aralığı yeniden teste bağlar. @fig:hyt-duality bunu normal bir örneklemin varyansı için gösteriyor. $(\sigma^2, s^2)$ düzleminde, 9 serbestlik dereceli $\sigma^2 = \sigma_0^2$ testi şu durumda kabul eder:
$$ 0.300\, \sigma_0^2 \le s^2 \le 2.114\, \sigma_0^2 , $$
çünkü $H_0$ altında $\frac{9 s^2}{\sigma_0^2}$ niceliği $\chi^2(9)$ dağılımına sahiptir ve $\chi^2_{9, 0.975} = 2.700$, $\chi^2_{9, 0.025} = 19.023$ olur. Bu bölgeler bir bant oluşturur. Bandı $\sigma_0^2$ noktasında dikey kesen doğru parçası, tek bir testin kabul bölgesidir. Gözlenen $s^2$ değerinde yatay bir kesit ise güven kümesidir. Uyku farkları için $s^2 = 1.513$ ve kesit $[0.716, 5.042]$ olur. Bu, @prop:cint-variance-interval önermesindeki aralıktır.

::: figure fig:hyt-duality {fig=p2-hyt-duality width=1}
9 serbestlik dereceli, 0.05 düzeyinde $\sigma^2 = \sigma_0^2$ testlerinin kabul bandı; $s^2 = 0.300\,\sigma_0^2$ ve $s^2 = 2.114\,\sigma_0^2$ doğrularının arasındadır. $\sigma_0^2 = 2$ noktasındaki dikey doğru parçası, tek bir testin kabul bölgesi olan $[0.600, 4.227]$ aralığıdır. $s^2 = 1.513$ noktasındaki yatay doğru parçası, $\%95$'lik güven aralığı $[0.716, 5.042]$'dir.
:::

Bölüm 5'teki aralıklar testlerden bu yolla çıkar. $t$ aralığı, iki yönlü t testinin kabul ettiği $\mu_0$ değerlerinin kümesidir. Olabilirlik aralığı, @sec:hyt-likelihood-ratio kısmındaki olabilirlik oranı testinin kabul ettiği $\theta_0$ değerlerinin kümesidir. Wilson aralığı skor testini tersine çevirir. Bir aralık bir testten daha fazlasını bildirir: yalnızca bir değeri değil, verilerin reddetmediği her değeri gösterir.

## Çok sayıda test

Her biri $\alpha$ düzeyinde $m$ hipotezi test eden bir çalışmada, en az bir yanlış ret olasılığı daha büyüktür. Doğru sıfır hipotezlerine ait 20 bağımsız testte, 0.05 düzeyinde en az bir ret olasılığı $1 - 0.95^{20} = 0.64$ olur.

::: definition def:hyt-fwer (Aile bazında hata oranı)
$H_1, \ldots, H_m$ gibi $m$ sıfır hipotezinin testlerinde, **aile bazında hata oranı** (family-wise error rate), doğru olan en az bir sıfır hipotezinin reddedilme olasılığıdır. Doğru sıfır hipotezlerinin kümesi ne olursa olsun bu olasılık en çok $\alpha$ ise, bir yöntem aile bazında hata oranını $\alpha$ düzeyinde denetler.
:::

::: lean def:hyt-fwer
:::

S22, Bonferroni düzeltmesiyle tanışmıştı: her hipotezi $\frac{\alpha}{m}$ düzeyinde test edin. Birleşim sınırıyla (@thm:union-bound), aile bazında hata oranı en çok $m_0 \cdot \frac\alpha m \le \alpha$ olur; burada $m_0$ doğru sıfır hipotezlerinin sayısıdır. Bu, @prop:cint-bonferroni önermesinin test biçimidir; bunun dayandığı eşitsizlikleri Carlo Emilio Bonferroni 1936'da ispatladı [@bonferroni1936]. Düzeltme her testi çok daha katı yapar. Sture Holm 1979'da aynı güvenceyi veren ve daha çok reddeden bir yöntem buldu [@holm1979].

::: algorithm alg:hyt-holm (Holm yöntemi)
Girdi: $p_1, \ldots, p_m$ p-değerleri ve bir $\alpha$ düzeyi. Çıktı: reddedilen hipotezlerin kümesi.

1. p-değerlerini sıralayın: $p_{(1)} \le p_{(2)} \le \cdots \le p_{(m)}$; hipotezler $H_{(1)}, \ldots, H_{(m)}$ olsun.
2. $j = 1, 2, \ldots, m$ için: $p_{(j)} \le \frac{\alpha}{m - j + 1}$ ise $H_{(j)}$ hipotezini reddedin; değilse durun.
3. Reddedilen hipotezleri döndürün.
:::

İlk eşik, Bonferroni eşiği olan $\frac\alpha m$ değeridir. Her ret, sayımdan bir hipotezi çıkarır ve bir sonraki eşik $\alpha$'yı kalan hipotez sayısına böler. `examples/P2/hypothesis` içindeki Go fonksiyonu `Holm` bu adımları uygular.

```go file=examples/P2/hypothesis/hypothesis.go region=holm
m := len(p)
idx := make([]int, m)
for i := range idx {
    idx[i] = i
}
sort.Slice(idx, func(a, b int) bool { return p[idx[a]] < p[idx[b]] })
rej := make([]bool, m)
for k, i := range idx {
    if p[i] > alpha/float64(m-k) {
        break // the first acceptance stops the procedure
    }
    rej[i] = true
}
```

::: proposition prop:hyt-holm (Holm yöntemi aile bazında hatayı denetler)
$H_i$ doğru olduğunda her $p_i$, tüm $u \in [0, 1]$ için $P(p_i \le u) \le u$ koşulunu sağlasın. O zaman Holm yöntemi, p-değerleri arasında hangi bağımlılık olursa olsun, aile bazında hata oranını $\alpha$ düzeyinde denetler. Bonferroni düzeltmesinin reddettiği her hipotezi o da reddeder.
:::

::: proof
$I_0$, doğru sıfır hipotezlerinin kümesi olsun ve $m_0 \ge 1$ elemanı bulunsun; $m_0 = 0$ ise yanlış ret yoktur. $E$, tüm $i \in I_0$ için $p_i > \frac{\alpha}{m_0}$ olması olayı olsun. Birleşim sınırından ve varsayımdan şu çıkar:
$$ P(E^c) \le \sum_{i \in I_0} P\Bigl(p_i \le \frac{\alpha}{m_0}\Bigr) \le m_0 \cdot \frac{\alpha}{m_0} = \alpha . $$
$E$ olayında yöntemin hiçbir doğru sıfır hipotezini reddetmediğini gösterelim. $j$, doğru bir sıfır hipotezine ait en küçük p-değerinin sıralı listedeki yeri olsun. Ondan önceki $j - 1$ hipotez yanlış sıfır hipotezleridir, bu yüzden $j - 1 \le m - m_0$ ve $\frac{\alpha}{m - j + 1} \le \frac{\alpha}{m_0}$ olur. $E$ olayında $p_{(j)} > \frac{\alpha}{m_0} \ge \frac{\alpha}{m - j + 1}$ olduğundan yöntem $j$. adımda ya da daha önce durur ve hiçbir doğru sıfır hipotezi reddedilmez. Böylece yanlış ret olasılığı en çok $P(E^c) \le \alpha$ olur.

İkinci iddia için, Bonferroni düzeltmesi $p_i \le \frac\alpha m$ olan hipotezleri reddeder; bunlar sıralı listenin başında gelir. Her $\frac{\alpha}{m - j + 1}$ eşiği en az $\frac{\alpha}{m}$ kadardır, bu yüzden Holm yöntemi hepsini reddetmeden önce durmaz.
:::

::: lean prop:hyt-holm
:::

$p_i$ değerleri üzerindeki varsayım @thm:hyt-p-uniform gereğince sağlanır. Bu, **Holm yöntemi**dir (Holm procedure). İspat bağımsızlık kullanmaz: birleşim sınırı her olay için geçerlidir. Bir Go testi, ikinci iddiayı sabit bir tohumla üretilen 2000 rastgele p-değeri kümesinde kontrol eder.

::: example ex:hyt-ten-p-values (On p-değeri)
Bir çalışma iki grup arasında on ölçüyü karşılaştırıyor ve sıralı p-değerlerini şöyle buluyor:
$$ 0.001, \; 0.004, \; 0.006, \; 0.009, \; 0.020, \; 0.041, \; 0.12, \; 0.27, \; 0.48, \; 0.81 . $$
0.05 düzeyinde bunlardan altısı 0.05'in altındadır. Bonferroni eşiği 0.005'tir ve ikisini reddeder. Holm eşikleri $\frac{0.05}{10} = 0.005$, $\frac{0.05}{9} = 0.00556$, $\frac{0.05}{8} = 0.00625$ ve $\frac{0.05}{7} = 0.00714$'tür. İlk üç p-değeri geçer, 0.009 geçemez; bu yüzden Holm üçünü reddeder (@fig:hyt-multiple).
:::

::: figure fig:hyt-multiple {fig=p2-hyt-multiple width=1}
@ex:hyt-ten-p-values örneğindeki sıralı on p-değeri, logaritmik ölçekte; kesikli çizgi Bonferroni eşiği 0.005'i, basamaklı çizgi Holm'un yükselen eşikleri $\frac{0.05}{10 - j + 1}$'i gösterir. Bonferroni ilk ikisini, Holm ilk üçünü reddeder; dördüncü p-değeri 0.009 basamaklı çizginin üstünde kalır ve yöntemi durdurur.
:::

::: pitfall pit:hyt-significant-not-important (Anlamlı olmak önemli olmak değildir)
$n = 10\,000$ değer ve $\sigma = 1$ için 0.03 ortalaması $z = \sqrt{10000} \cdot 0.03 = 3$ ve 0.0027 p-değerini verir. Etki gerçektir ama önem taşıyamayacak kadar küçük olabilir. S22, Bölüm 11, “anlamlı” sözcüğünü “büyük” diye okumaya karşı uyarmıştı. Kestirimi ve güven aralığını bildirin, burada $0.03 \pm 0.0196$, ve büyüklüğü okuyucunun değerlendirmesine bırakın.
:::

::: check chk:hyt-duality
1. Bir ortalama için $\%95$'lik güven aralığı $[2.1, 3.4]$ olsun. Buna karşılık gelen iki yönlü test, 0.05 düzeyinde hangi $\mu_0$ değerlerini reddeder?
2. 0.010, 0.013, 0.020 ve 0.400 p-değerlerine Holm yöntemini 0.05 düzeyinde uygulayın.
3. @prop:hyt-holm önermesinin ispatı neden p-değerlerinin bağımsız olmasını gerektirmez?
:::
