---
title: Alıştırmalar
source: content/P5-information-theory/02-divergence-information/exercises.md
source_hash: "8af0f42b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mutu-loaded-dice {level=1}
İki zarın dağılımları $p = (\frac14, \frac14, \frac18, \frac18, \frac18, \frac18)$ ve $q = (\frac12, \frac14, \frac18, \frac1{16}, \frac1{32}, \frac1{32})$ olsun.

1. $D(p \,\Vert\, q)$ ve $D(q \,\Vert\, p)$ değerlerini hesap makinesi kullanmadan hesaplayın.
2. $p$ zarı atılıyor ve bir oyuncu altı yüz için $1, 2, 3, 4, 5, 5$ soru soruyor. Ortalama kaç soruya ihtiyacı vardır ve kaç soru yeterlidir?
:::

::: exercise exr:mutu-three-bits-sum {level=1}
$X_1, X_2, X_3$ bağımsız hilesiz bitler ve $S = X_1 + X_2 + X_3$ olsun. $I(X_1; S)$, $I(X_1, X_2; S)$ ve $I(X_1; S \mid X_2)$ değerlerini hesaplayın.
:::

::: exercise exr:mutu-infinite {level=1}
$p = (0.9, 0.1)$ ve $q = (1, 0)$ olsun.

1. Her iki ıraksamayı hesaplayın.
2. $n$ örnek alıyoruz ve $q$ doğruyken hiçbir zaman “$p$” demek istemiyoruz. Hangi $n$ değerleri için $p$ altındaki hata en çok $0.01$ olur?
:::

::: exercise exr:mutu-self {level=1}
$I(X; X) = H(X)$ olduğunu ve her $g$ fonksiyonu için $I(X; g(X)) = H(g(X))$ olduğunu gösterin. Ne zaman $I(X; Y) = H(X)$ olur?
:::

::: exercise exr:mutu-markov-condition {level=2}
$X \to Y \to Z$ bir Markov üçlüsü olsun.

1. $I(X; Y \mid Z) = I(X; Y) - I(X; Z)$ olduğunu gösterin. Demek ki burada koşul bilgiyi artıramaz.
2. @ex:mutu-ten-copies içindeki kopyalar için $I(X_0; X_1 \mid X_2)$ değerini $p = 0.1$ alarak hesaplayın.
:::

::: exercise exr:mutu-entropy-concave {level=2}
@lem:mutu-log-sum ile ve @thm:entr-concave kullanmadan $H(\lambda p + (1 - \lambda) r) \ge \lambda H(p) + (1 - \lambda) H(r)$ olduğunu ispatlayın. $0 < \lambda < 1$ için eşitlik ne zaman geçerlidir?
:::

::: exercise exr:mutu-sufficient {level=2}
Negatif olmayan $g$ ve $k$ fonksiyonları ve bir $T$ istatistiği ile, bütün $x$ ve $u$ için $\mathbb{P}(X = x \mid U = u) = g(T(x), u) \, k(x)$ olduğunu varsayalım.

1. $U$'nun her dağılımı için $I(U; T(X)) = I(U; X)$ olduğunu ispatlayın.
2. Dağılımı bilinmeyen bir $u$ olan bir zar $n$ kez atılıyor. Hangi istatistik hiçbir şey kaybetmez?
:::

::: exercise exr:mutu-binomial {level=2}
$B_{n,a}$, tura olasılığı $a$ olan bir madenî paranın $n$ atışındaki tura sayısının dağılımı olsun.

1. $0 < a, b < 1$ için $D(B_{n,a} \,\Vert\, B_{n,b}) = n \, d(a \,\Vert\, b)$ olduğunu gösterin.
2. Bunu $n = 100$, $a = 0.5$ ve $b = 0.6$ için hesaplayın.
:::

::: exercise exr:mutu-chi-square {level=2}
Bütün $x$ için $q(x) > 0$ ve $\chi^2(p, q) = \sum_x \frac{(p(x) - q(x))^2}{q(x)}$ olsun.

1. $D(p \,\Vert\, q) \le \log(1 + \chi^2(p, q)) \le \frac1{\ln 2} \chi^2(p, q)$ olduğunu gösterin.
2. Bütün $x$ için $q(x) \ge q_0 > 0$ olsun. $D(p \,\Vert\, q) \le \frac2{q_0 \ln 2} d_{TV}(p, q)^2$ olduğunu gösterin.
3. $0.6$ ve $0.5$ madenî paraları için madde 1'deki sınırları $D$ ile ve Pinsker sınırıyla karşılaştırın.
:::

::: exercise exr:mutu-uniform-chain {level=2}
$m$ durumlu bir zincirin geçiş olasılıkları matrisi $W$'dir ve bu matrisin [[stationary-distribution|durağan dağılım]]ı düzgündür. $k$ adımdan sonraki dağılımın $H(p_k)$ entropisinin $k$ arttıkça hiçbir zaman azalmadığını gösterin.
:::

::: exercise exr:mutu-stationary {level=2}
1. $\pi$, $\mathcal{X}$'ten $\mathcal{X}$'e giden $W$ kanalının bir durağan dağılımı olsun. $D(p_k \,\Vert\, \pi)$ değerinin zincir boyunca hiçbir zaman artmadığını gösterin.
2. Satırları $(0.9, 0.1)$ ve $(0.4, 0.6)$ olan iki durum alın ve ikinci durumdan başlayın. $k = 0, 1, 2, 3$ için $D(p_k \,\Vert\, \pi)$ ve $H(p_k)$ değerlerini hesaplayın. Entropi için ne görüyorsunuz?
:::

::: exercise exr:mutu-erasure {level=2}
Silinti olasılığı $\alpha$ olan silinti kanalı, girdisinin yerine $\alpha$ olasılıkla yeni bir $e$ harfi koyar, aksi durumda girdiyi olduğu gibi gönderir. $X$ girdisi sonlu bir kümede değer alır ve $U \to X \to Y$ olur. $I(U; Y) = (1 - \alpha) I(U; X)$ olduğunu gösterin.
:::

::: exercise exr:mutu-small-tilt {level=3}
$p$, $\mathcal{X}$ üzerinde bir dağılım ve $g$, $\sum_x p(x) g(x) = 0$ koşulunu sağlayan bir fonksiyon olsun. Küçük $\varepsilon$ için $q_\varepsilon(x) = p(x)(1 + \varepsilon g(x))$ olsun.

1. $D(p \,\Vert\, q_\varepsilon) = \frac{\varepsilon^2}{2 \ln 2} \sum_x p(x) g(x)^2 + O(\varepsilon^3)$ olduğunu gösterin.
2. Aynısını $D(q_\varepsilon \,\Vert\, p)$ için gösterin. Demek ki ıraksama, birbirine yakın dağılımlar için neredeyse simetriktir.
:::

::: exercise exr:mutu-chernoff {level=3}
$p \ne q$ dağılımları $\mathcal{X}$'in her yerinde pozitif olsun ve $0 \le \lambda \le 1$ için $\varphi(\lambda) = \log \sum_x p(x)^\lambda q(x)^{1 - \lambda}$ olsun. $C = -\min \varphi$ olsun.

1. $\varphi$'nin kesin dışbükey olduğunu ve minimumunu bir $\lambda^* \in (0, 1)$ noktasında aldığını gösterin. $r(x) = p(x)^{\lambda^*} q(x)^{1 - \lambda^*} 2^C$ dağılımı için $D(r \,\Vert\, p) = D(r \,\Vert\, q) = C$ olduğunu gösterin.
2. Her iki hatanın da en çok $2^{-nC}$ olduğu bir test bulun.
3. Öyle bir $c$ sabiti olduğunu gösterin ki her test için büyük olan hata en az $2^{-nC - c \sqrt n - 2}$ olsun. @thm:mutu-stein teoremini $(r, p)$ ve $(r, q)$ ikilileri için kullanın.
:::

::: exercise exr:mutu-best-constant {level=3}
$U$ ve $X$, $\mathbb{P}(X = U) = \frac12 + \delta$ koşulunu sağlayan hilesiz bitler olsun ve $Y$, $X$'in $p$ gürültülü ikili simetrik kanaldan geçtikten sonraki hâli olsun. $\delta \to 0$ limitinde $I(U; Y)/I(U; X)$ oranını bulun. Buradan, @thm:mutu-contraction içindeki $(1 - 2p)^2$ yerine daha küçük bir sayı konamayacağı sonucunu çıkarın.
:::

::: exercise exr:mutu-tree {level=4 source=evansschulman1999}
Bir ağacın her düğümünün $b$ çocuğu vardır. Kökte hilesiz bir $S$ biti bulunur. Diğer her düğümde ebeveyninin biti bulunur, ama bu bit $p$ olasılıkla ters çevrilmiştir ve bütün bu gürültüler bağımsızdır. $L_n$, $n$ derinliğindeki bütün bitlerin kelimesi olsun. $L_n$, $S$ hakkında ne kadar şey söyler?

1. $S'$, kökün bir çocuğunun biti ve $L'$, bu çocuğun altında $n$ derinliğindeki bitlerin kelimesi olsun. $L' \to S' \to S$ olduğunu, $S$'nin $S'$'nün gürültülü bir kopyası olduğunu ve $I(S; L') \le (1 - 2p)^2 I(S'; L')$ olduğunu gösterin.
2. $I(S; L_n) \le (b (1 - 2p)^2)^n$ olduğunu gösterin. @thm:mutu-contraction-many bunu neden vermez?
3. $g$, $S$'yi $L_n$'den tahmin eden herhangi bir fonksiyon olsun. $\mathbb{P}(g(L_n) = S) \le \frac12 + \sqrt{\frac{\ln 2}2 I(S; L_n)}$ olduğunu gösterin. $n \to \infty$ iken, $b(1 - 2p)^2 < 1$ ise ne olur?
:::

::: exercise exr:mutu-four-bits {level=2 compute=true}
$n = 4$ hilesiz bit ve $\{0, 1\}$ kümesine giden $2^{16} = 65\,536$ $f$ fonksiyonunun hepsini alın.

1. $I(f(X^4); Y^4)$ değerini $0.01$, $0.05$, $0.1$, $0.25$ ve $0.4$ gürültüleri için hesaplayın. En büyük değeri hangi fonksiyonlar alır?
2. Her gürültü için ikinci en büyük değeri ve bu değeri alan bir fonksiyon bulun.
:::

::: exercise exr:mutu-lean-log-sum {level=2 lean=true}
İki terim için log-toplam eşitsizliğini Lean'de ispatlayın. Her terimi, $t = (a_1 + a_2)/(b_1 + b_2)$ alarak `Real.log_le_sub_one_of_pos` ile sınırlayın.

```lean
import Mathlib.Analysis.SpecialFunctions.Log.Basic
import Mathlib.Tactic

theorem log_sum_two {a₁ a₂ b₁ b₂ : ℝ} (ha₁ : 0 < a₁) (ha₂ : 0 < a₂)
    (hb₁ : 0 < b₁) (hb₂ : 0 < b₂) :
    (a₁ + a₂) * Real.log ((a₁ + a₂) / (b₁ + b₂)) ≤
      a₁ * Real.log (a₁ / b₁) + a₂ * Real.log (a₂ / b₂) := by
  sorry
```
:::

## Konuşalım

- **Bir sınıf arkadaşınıza öğretin.** $0.737$ ve $0.531$ maliyetlerinin neden farklı olduğunu bahislerle açıklayın. Sonra $X$, $Y$ ve $2$ modunda $X + Y$ bitlerini, üç disk çizen birine açıklayın.
- **Tartışın.** Bir haber beş internet sitesinden geçiyor ve her site kendinden önceki sayfayı yeniden yazıyor. Veri işleme, beşini de okumuş olan altıncı bir sayfa hakkında ne söyler?
- **Proje.** Uzun bir metnin harflerini alın. $k = 1, \ldots, 10$ için bir harf ile ondan $k$ yer sonraki harf arasındaki karşılıklı bilgiyi tahmin edin. Sayıların hangi kısmının yalnızca sonlu örneklemin bir etkisi olduğunu nasıl görürsünüz?
