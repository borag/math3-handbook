---
title: Gauss integrali
source: content/N1-calculus/12-techniques/06-tech-gaussian.md
source_hash: "5a4a44b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y = e^{-x^2}$ çan eğrisi, olasılığın normal dağılımının biçimidir. Bu eğrinin ters türevlerinin formülü yoktur, bunu @sec:tech-table söylemişti. Yine de altındaki bütün alanın kapalı bir biçimi vardır: $\sqrt \pi$. @fig:tech-gaussian bu alanı gösterir. Olağan ispat integralin karesini alır ve düzlemde kutupsal koordinatlara geçer. Bunun için iki değişkenli integraller gerekir. Biz tek değişkenli bir ispat veririz. Bu ispat, bir $t$ parametresine bağlı bir integral kullanır ve onun $t$'ye göre türevini alır.

::: figure fig:tech-gaussian {fig=n1-gaussian width=0.9}
$[-3, 3]$ üzerinde $y = e^{-x^2}$ çan eğrisi ve altındaki boyalı bölge. Bütün alan $\sqrt \pi \approx 1.77245$'tir. $[-3, 3]$ üzerindeki kısım yaklaşık $1.77241$'dir, yani $\pm 3$'ün ötesindeki iki kuyruk $10^{-4}$'ten az ekler. Kesikli $e^{-x}$ eğrisi $x \ge 1$ için çan eğrisinin üstünde kalır ve sağ kuyruğu sınırlar.
:::

İntegral yakınsar. $[0, 1]$ üzerinde fonksiyon süreklidir, $[1, \infty)$ üzerinde ise en çok $e^{-x}$'tir, tıpkı @ex:tech-comparisons örneğinin 1. maddesindeki gibi. Böylece $\int_0^\infty e^{-x^2} \, dx$ yakınsar. $e^{-x^2}$ çift olduğu için $\int_{-\infty}^{0}$ de aynı değerle yakınsar.

## İntegral işareti altında türev alma

$h(t, x)$ iki gerçek değişkenli bir fonksiyon olsun. Sabit bir $x$ için, $t \mapsto h(t, x)$ fonksiyonunun birinci ve ikinci türevini $\dot h(t, x)$ ve $\ddot h(t, x)$ ile gösterelim. Aşağıdaki lemma, $\int_a^b h(t, x) \, dx$ ifadesinin $t$'ye göre türevini integralin içinde almamızı sağlar. $\ddot h$ üzerindeki varsayımı güçlüdür ama uygulamamızda kolayca kontrol edilir.

::: lemma lem:tech-differentiate-under (İntegral işareti altında türev alma)
$J$ açık bir aralık olsun ve $h : J \times [a, b] \to \mathbb{R}$ olsun. Şunları varsayalım:

1. her $x \in [a, b]$ için $t \mapsto h(t, x)$ fonksiyonu $J$ üzerinde iki kez türevlenebilir;
2. her $t \in J$ için $x \mapsto h(t, x)$ ve $x \mapsto \dot h(t, x)$ fonksiyonları $[a, b]$ üzerinde süreklidir;
3. her $t \in J$ ve $x \in [a, b]$ için $\lvert \ddot h(t, x) \rvert \le M$ olacak şekilde bir $M$ sabiti vardır.

O zaman $H(t) = \int_a^b h(t, x) \, dx$ fonksiyonu $J$ üzerinde türevlenebilirdir ve $H'(t) = \int_a^b \dot h(t, x) \, dx$ olur.
:::

::: proof
$t \in J$ ve $x \in [a, b]$ sabit olsun ve $t + s \in J$ olacak şekilde $s \ne 0$ alalım. $g(\tau) = h(\tau, x)$ olsun. Ortalama değer teoremine (@thm:mean-value) göre $t$ ile $t + s$ arasında $g(t + s) - g(t) = s \, g'(\tau)$ olacak şekilde bir $\tau$ vardır. $g'$ türevinin türevi $g''$'dür ve $\lvert g'' \rvert \le M$ olduğundan @prop:mvt-lipschitz ile $\lvert g'(\tau) - g'(t) \rvert \le M \lvert \tau - t \rvert \le M \lvert s \rvert$ olur. Böylece şunu elde ederiz:
$$ \big\lvert h(t + s, x) - h(t, x) - s \, \dot h(t, x) \big\rvert = \lvert s \rvert \, \lvert g'(\tau) - g'(t) \rvert \le M s^2 . $$
Bu, her $x \in [a, b]$ için geçerlidir. $x$'in üç fonksiyonu süreklidir, bu yüzden integrallenebilirdir ve @thm:integral-properties teoremindeki sıralama özelliği şunu verir:
$$ \Big\lvert H(t + s) - H(t) - s \int_a^b \dot h(t, x) \, dx \Big\rvert \le M s^2 (b - a) . $$
$\lvert s \rvert$'ye böleriz. $\frac{H(t + s) - H(t)}{s}$ fark bölümü, $\int_a^b \dot h(t, x) \, dx$ değerinden en çok $M \lvert s \rvert (b - a)$ kadar farklıdır ve bu değer $s \to 0$ iken 0'a yakınsar.
:::

::: lean lem:tech-differentiate-under
:::

## İntegralin değeri

::: theorem thm:gaussian-integral (Gauss integrali)
$$ \int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt \pi . $$ {#eq:tech-gaussian}
:::

::: proof
Gerçek bir $t$ için şu fonksiyonları tanımlayalım:
$$ G(t) = \Big( \int_0^t e^{-x^2} \, dx \Big)^2 , \qquad H(t) = \int_0^1 \frac{e^{-t^2 (1 + x^2)}}{1 + x^2} \, dx . $$
$G + H$ toplamının sabit olduğunu gösteririz, sonra $t \to \infty$ alırız.

Temel teoremin birinci biçimine (@thm:ftc-first) ve zincir kuralına göre $G'(t) = 2 e^{-t^2} \int_0^t e^{-x^2} \, dx$ olur.

$H$ için $h(t, x) = e^{-t^2 (1 + x^2)}/(1 + x^2)$ olsun. @thm:exp-derivative ve zincir kuralıyla şunlar bulunur:
$$ \dot h(t, x) = -2t \, e^{-t^2 (1 + x^2)} , \qquad \ddot h(t, x) = \big( 4t^2 (1 + x^2) - 2 \big) e^{-t^2 (1 + x^2)} . $$
$J = (-T, T)$ üzerinde ve $x \in [0, 1]$ için $\lvert \ddot h \rvert \le 8T^2 + 2$ olur, çünkü üstel çarpan en çok 1'dir. @lem:tech-differentiate-under lemmasının öbür varsayımları da sağlanır, çünkü $h$ ve $\dot h$ sürekli fonksiyonlardan kurulmuştur. $T$ keyfi olduğundan lemma her gerçek $t$ için şunu verir:
$$ H'(t) = -2t \int_0^1 e^{-t^2} e^{-t^2 x^2} \, dx = -2 e^{-t^2} \int_0^1 t \, e^{-(tx)^2} \, dx = -2 e^{-t^2} \int_0^t e^{-u^2} \, du . $$
Son adım, $t \ne 0$ için $u = tx$ değişken değiştirmesidir (@cor:ftc-linear-substitution). $t = 0$ için iki taraf da 0'dır. Böylece her $t$ için $G'(t) + H'(t) = 0$ olur ve @prop:zero-derivative-constant ile $G + H$ sabittir. $t = 0$ alınca şunu elde ederiz:
$$ G(t) + H(t) = G(0) + H(0) = 0 + \int_0^1 \frac{dx}{1 + x^2} = \arctan 1 = \frac\pi4 , $$
burada $\arctan 1 = \pi/4$ eşitliği Bölüm 16'dan gelir.

Şimdi $t \to \infty$ alalım. $e^{-t^2 (1 + x^2)} \le e^{-t^2}$ olduğundan $0 \le H(t) \le e^{-t^2} \cdot \frac\pi4$ olur ve bu ifade 0'a yakınsar. Yani $G(t) \to \frac\pi4$. $t > 0$ için $\int_0^t e^{-x^2} \, dx$ integrali pozitiftir ve $\sqrt{G(t)}$'ye eşittir. Karekökün sürekliliği gereğince bu ifade $\frac{\sqrt \pi}{2}$'ye yakınsar. Böylece $\int_0^\infty e^{-x^2} \, dx = \frac{\sqrt \pi}{2}$ olur. Simetri gereğince $(-\infty, 0]$ üzerindeki integral de aynı değerdedir ve toplam $\sqrt \pi$'dir.
:::

İspatın püf noktası $H$ fonksiyonudur. $t = 0$ için bilinen bir integraldir, $t \to \infty$ iken sıfıra gider. Arada $G + H$ toplamı değişmez. Çok değişkenli analiz cildi, $\big( \int e^{-x^2} \, dx \big)^2$ ifadesinin bütün düzlem üzerinde $e^{-(x^2 + y^2)}$ integraline dönüştüğü kutupsal koordinatlı ispatı verir.

::: example ex:tech-normal-density (Normal yoğunluk)
Standart normal dağılımın yoğunluğu $\varphi(x) = \frac{1}{\sqrt{2\pi}} e^{-x^2/2}$'dir. $b > 0$ için $x = \sqrt 2 \, u$ değişken değiştirmesi (@cor:ftc-linear-substitution) $\int_0^b e^{-x^2/2} \, dx = \sqrt 2 \int_0^{b/\sqrt 2} e^{-u^2} \, du$ verir. $b \to \infty$ iken bu ifade $\sqrt 2 \cdot \frac{\sqrt \pi}{2}$'ye yakınsar. Böylece $\int_{-\infty}^{\infty} e^{-x^2/2} \, dx = \sqrt{2\pi}$ ve $\int_{-\infty}^{\infty} \varphi = 1$ olur. Toplam olasılık 1'dir, olması gerektiği gibi. Olasılık cildi bunun üzerine kurulur.
:::

::: example ex:tech-gaussian-numbers (Kuyruk ne kadar büyük?)
3'ün ötesindeki kuyruk küçüktür. $x \ge 3$ için $x^2 \ge 3x$ olduğundan @prop:improper-comparison ile şunu elde ederiz:
$$ \int_3^\infty e^{-x^2} \, dx \le \int_3^\infty e^{-3x} \, dx = \frac{e^{-9}}{3} \approx 4.1 \times 10^{-5} . $$
Dolayısıyla $\int_{-3}^{3} e^{-x^2} \, dx$ değeri $\sqrt \pi$'den $8.3 \times 10^{-5}$'ten daha az farklıdır. Gerçek fark yaklaşık $3.9 \times 10^{-5}$'tir.
:::

::: check chk:tech-gaussian
1. $\int_{-\infty}^{\infty} e^{-4x^2} \, dx$ integralini hesaplayın.
2. $\int_0^\infty x e^{-x^2} \, dx$ integralini bir ters türevle hesaplayın. Bu integral neden @eq:tech-gaussian integralinden daha kolaydır?
3. @thm:gaussian-integral teoreminin ispatında $t$'nin negatif olabileceğini nerede kullanıyoruz ve ispat bundan kaçınabilir miydi?
:::
