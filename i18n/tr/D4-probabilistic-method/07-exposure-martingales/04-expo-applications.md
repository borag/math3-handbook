---
title: "Toplar, kutular ve küp"
source: content/D4-probabilistic-method/07-exposure-martingales/04-expo-applications.md
source_hash: "3d511d96"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sınırlı farklar eşitsizliği, bağımsız koordinatlar ve bir koordinat değiştiğinde az değişen bir fonksiyon ister. Bu kısım onu böyle üç fonksiyona uygular.

## Boş kutular

$m$ topu, her biri düzgün dağılımla ve ötekilerden bağımsız olarak, $n$ kutuya atın ve $Z$ boş kutuların sayısı olsun. P3, bir topu başka kutuya taşımanın $Z$'yi en çok 1 değiştirdiğini gösterdi. Demek ki @thm:expo-bounded-differences, koordinatlar olarak topların düştüğü $m$ kutu ve $c_k = 1$ ile $\mathbb{P}(Z - \mathbb{E}Z \ge s) \le e^{-2s^2/m}$ verir. $m = n = 100$ için $\mathbb{E}Z = 36.6032$'dir ve $s = 10$ için sınır $e^{-2} \approx 0.135$'tir, P3'te ise $e^{-1/2} \approx 0.607$ idi. P3'ün örnekleri yaklaşık $0.0008$ verir. Sınırın ölçeği hâlâ yanlıştır, çünkü $Z$'nin standart sapması 10 değil, yaklaşık 3.1'dir.

## Bağımsızlık sayısı

Bağımsızlık sayısı $\alpha(G)$, $G$'nin bir bağımsız kümesinin en büyük büyüklüğüdür (D1, @def:col-clique-independent).

::: proposition prop:expo-independence (Bağımsızlık sayısı beklenen değerine yakındır) {lean="none: rests on cor:expo-graph-lipschitz"}
$n \ge 2$ ve $0 \le p \le 1$ ile $G = G(n, p)$ olsun. Her $\lambda > 0$ için
$$ \mathbb{P}\big( |\alpha(G) - \mathbb{E}\alpha(G)| \ge \lambda \sqrt{n - 1} \big) \le 2 e^{-2\lambda^2} . $$
:::

::: proof
$\alpha$ fonksiyonu köşe Lipschitz'dir. $H$ ile $H'$, $v$'yi içermeyen her ikilide aynı olsun ve $I$, $H$'nin $\alpha(H)$ büyüklüğünde bir bağımsız kümesi olsun. O zaman $I \setminus \{v\}$, $H'$'de bağımsızdır, dolayısıyla $\alpha(H') \ge \alpha(H) - 1$ ve simetri gereğince $|\alpha(H) - \alpha(H')| \le 1$ olur. @cor:expo-graph-lipschitz sonucunun 2. maddesi her kuyruğu $e^{-2\lambda^2}$ ile sınırlar ve iki kuyruk toplanır.
:::

@fig:expo-independence, önermenin $p = 1/2$ için ne kadar zayıf olduğunu gösteriyor. $G(n, 1/2)$'nin tümleyeni yine $G(n, 1/2)$'dir, dolayısıyla $\alpha(G)$'nin dağılımı klik sayısının dağılımıdır. Bölüm 3'ün @thm:smm-clique-two-point teoremi gereğince, bütün büyük $n$ için yüksek olasılıkla iki değerden birini alır. Önerme, büyüklüğü $2\log_2 n$ olan bir nicelik için $\sqrt{n}$ büyüklüğünde bir pencere verir. Değeri, her $p$ için geçerli olmasındadır.

::: figure fig:expo-independence {fig=d4-expo-independence width=1}
$G(100, 1/2)$'nin bağımsızlık sayısı $\alpha$'nın 400 örnekten elde edilen dağılımı (tohum 9): 2, 306, 89 ve 3 çizgede sırasıyla $\alpha = 8, 9, 10, 11$'dir ve örneklem ortalaması $\bar{\alpha} = 9.2325$'tir. Ayracın yarı genişliği $\lambda = 1.2239$ için $\lambda \sqrt{99} = 12.18$'dir ve merkezi örneklem ortalamasıdır. $\mathbb{E}\alpha$ etrafındaki aynı pencerenin dışı için önerme en çok 0.1 olasılığa izin verir.
:::

## Küpteki büyük kümeler

Yöntem, olasılık uzaylarının her sonlu çarpımına uygulanır. $\Omega_k$ sonlu kümeleriyle $\Omega = \Omega_1 \times \cdots \times \Omega_N$ olsun ve $\xi = (\xi_1, \dots, \xi_N)$'nin koordinatları bağımsız olsun. Onun dağılımı, $\xi_k$'lerin dağılımlarının [[product-measure|çarpım ölçüsüdür]] (N6, @def:fub-product-measure). Hamming uzaklığı $d_H(x, y)$, $x$ ile $y$'nin farklı olduğu koordinatların sayısıdır (N3, @def:ms-hamming-distance). Boş olmayan bir $A \subseteq \Omega$ kümesi için $d_H(x, A) = \min_{y \in A} d_H(x, y)$ olsun.

::: theorem thm:expo-cube (Noktaların çoğu büyük bir kümeye yakındır) {lean="none: rests on thm:expo-bounded-differences"}
$\Omega$ ve $\xi$ yukarıdaki gibi, $0 < \varepsilon < 1$ ve $A \subseteq \Omega$, $\mathbb{P}(\xi \in A) \ge \varepsilon$ olacak biçimde olsun. O zaman
$$ \mathbb{P}\Big( d_H(\xi, A) \ge \sqrt{2 N \ln(1/\varepsilon)} \Big) \le \varepsilon . $$
Özel olarak, $A \subseteq \{0, 1\}^n$'nin en az $\varepsilon 2^n$ noktası varsa küpün en az $(1 - \varepsilon) 2^n$ tane $x$ noktası $d_H(x, A) < \sqrt{2 n \ln(1/\varepsilon)}$ eşitsizliğini sağlar.
:::

::: proof
$Z = d_H(\xi, A)$ olsun. $x$'in bir koordinatının değişmesi, her $y$ için $d_H(x, y)$'yi en çok 1 değiştirir, dolayısıyla $d_H(x, A)$'yı da en çok 1 değiştirir. $e^{-2\lambda^2} = \varepsilon$ olacak biçimde $\lambda = \sqrt{\ln(1/\varepsilon)/2}$ ve $w = \lambda \sqrt{N}$ olsun; $\varepsilon < 1$ olduğundan $w$ pozitiftir. $\mathbb{E}Z > w$ olduğunu varsayın. O zaman @thm:expo-bounded-differences teoreminin alt kuyruğu $c_k = 1$ ile
$$ \mathbb{P}(\xi \in A) = \mathbb{P}(Z = 0) \le \mathbb{P}(Z - \mathbb{E}Z \le -\mathbb{E}Z) \le e^{-2 (\mathbb{E}Z)^2/N} < e^{-2w^2/N} = \varepsilon , $$
verir ve bu $A$'nın seçimiyle çelişir. Demek ki $\mathbb{E}Z \le w$. O zaman
$$ \mathbb{P}(Z \ge 2w) \le \mathbb{P}(Z - \mathbb{E}Z \ge w) \le \varepsilon , $$
ve $2w = \sqrt{2 N \ln(1/\varepsilon)}$ olur. Küp için, $\mathbb{P}(\xi \in A) = |A|/2^n$ olacak biçimde düzgün dağılımla $\Omega_k = \{0, 1\}$ alın.
:::

Ölçüsü en az $\varepsilon$ olan bir küme için teorem, küpün çapı $n$ olduğu hâlde, küpün büyük bölümünü o kümeden en çok $O(\sqrt{n})$ uzaklığa yerleştirir. @fig:expo-cube bir Hamming yuvarını, yani komşuluğu küçük olan bir kümeyi gösteriyor; teoremin 60.70 yarıçapı, bu kümenin gerektirdiği 46 yarıçapıyla karşılaştırılır. Bu, küp üzerinde bir izoperimetrik eşitsizliktir. @exr:expo-cube-half, teoremi bir yarım küp için Hoeffding eşitsizliğiyle karşılaştırır.

::: figure fig:expo-cube {fig=d4-expo-cube width=1}
$\{0, 1\}^{400}$ küpünün bir noktasının ağırlığının dağılımı. Ağırlığı en çok 177 olan noktaların $A$ kümesinin ölçüsü $0.01216 \ge 0.01$'dir. Ağırlığı $w > 177$ olan bir noktanın $A$'ya uzaklığı $w - 177$'dir, dolayısıyla $t$ yarıçaplı komşuluk, ağırlığı en çok $177 + t$ olan noktaların kümesidir. $\varepsilon = 0.01$ için @thm:expo-cube $20 \sqrt{2 \ln 100} = 60.70$ yarıçapını verir. 60 yarıçaplı komşuluğun ölçüsü $1 - 8.5 \cdot 10^{-5}$'tir ve ölçü 0.99'a ilk kez 46 yarıçapında ulaşır.
:::

::: check chk:expo-applications
1. $n = 100$ ve 0.05 düzeyi için @prop:expo-independence hangi pencereyi verir?
2. @thm:expo-cube teoreminin ispatı neden $\varepsilon < 1$ gerektirir?
3. $\{0, 1\}^{400}$ küpünde $A$, ağırlığı en çok 177 olan noktaların kümesi olsun. @thm:expo-cube, ağırlığı en az 238 olan noktalar hakkında ne söyler?
:::
