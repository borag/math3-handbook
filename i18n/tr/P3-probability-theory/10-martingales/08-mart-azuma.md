---
title: Azuma-Hoeffding eşitsizliği
source: content/P3-probability-theory/10-martingales/08-mart-azuma.md
source_hash: "5b320b54"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hoeffding eşitsizliği (P1, @thm:hoeffding), bağımsız ve sınırlı terimlerin toplamı için Gauss biçiminde bir kuyruk sınırı verir. Aynı sınır, yani **Azuma-Hoeffding eşitsizliği** (Azuma-Hoeffding inequality), artımları sınırlı bir martingal için de geçerlidir. Bu yüzden toplam olmayan, bağımsız değişkenlerin birçok fonksiyonu için de geçerlidir.

## Artımları sınırlı martingaller

::: proposition prop:mart-azuma (Azuma-Hoeffding eşitsizliği)
1. $(M_n)$, her $k \ge 1$ için $\lvert M_k - M_{k-1} \rvert \le c_k$ olacak biçimde $c_k$ sabitleriyle bir martingal olsun. O zaman her $s > 0$ için,
$$ \mathbb{P}(M_n - M_0 \ge s) \le \exp\Big(-\frac{s^2}{2 \sum_{k=1}^n c_k^2}\Big) , $$ {#eq:mart-azuma}
ve aynı sınır $\mathbb{P}(M_n - M_0 \le -s)$ için de geçerlidir.
2. Sınırlı farklar: $\xi_1, \ldots, \xi_n$, değerleri $E_1, \ldots, E_n$ ölçülebilir uzaylarında olan bağımsız rastgele değişkenler olsun. $f \colon E_1 \times \cdots \times E_n \to \mathbb{R}$ ölçülebilir olsun ve $x$ ile $x'$ yalnızca $k$ koordinatında farklı olduğunda $\lvert f(x) - f(x') \rvert \le c_k$ olsun. O zaman $Z = f(\xi_1, \ldots, \xi_n)$, $M_n - M_0$ yerine $Z - \mathbb{E}[Z]$ alınarak @eq:mart-azuma eşitsizliğini sağlar.
:::

::: proof
1. $D_k = M_k - M_{k-1}$ olsun. Önce tek bir adım için bir sınır bulalım. $\lvert x \rvert \le c$ için $x$'i $\frac{c - x}{2c}(-c) + \frac{c + x}{2c} c$ dışbükey bileşimi olarak yazın. $e^{\theta x}$ fonksiyonunun dışbükeyliği şunu verir:
$$ e^{\theta x} \le \frac{c - x}{2c} e^{-\theta c} + \frac{c + x}{2c} e^{\theta c} . $$
$x = D_k$ ve $c = c_k$ koyun ve $\mathbb{E}[\,\cdot \mid \mathcal{F}_{k-1}]$ alın. $\mathbb{E}[D_k \mid \mathcal{F}_{k-1}] = 0$ olduğundan bu, $\mathbb{E}[e^{\theta D_k} \mid \mathcal{F}_{k-1}] \le \cosh(\theta c_k)$ sonucunu verir. Serileri terim terim karşılaştırın: $(2j)! \ge 2^j j!$ olduğundan $\cosh y \le e^{y^2/2}$ olur.

Şimdi $M_n - M_0$, $\sum_k c_k$ ile sınırlıdır, bu yüzden aşağıdaki bütün üstel ifadeler sınırlıdır. Bilinen kısmı dışarı alarak,
$$ \mathbb{E}\big[e^{\theta(M_n - M_0)}\big] = \mathbb{E}\big[e^{\theta(M_{n-1} - M_0)} \, \mathbb{E}[e^{\theta D_n} \mid \mathcal{F}_{n-1}]\big] \le e^{\theta^2 c_n^2 / 2} \, \mathbb{E}\big[e^{\theta(M_{n-1} - M_0)}\big] , $$
elde ederiz ve tümevarımla $v = \sum_k c_k^2$ için $\mathbb{E}[e^{\theta(M_n - M_0)}] \le e^{\theta^2 v / 2}$ bulunur. Markov eşitsizliği her $\theta > 0$ için $\mathbb{P}(M_n - M_0 \ge s) \le e^{-\theta s + \theta^2 v/2}$ verir ve $\theta = s/v$ seçimi @eq:mart-azuma eşitsizliğini verir. Alt kuyruk için bunu $-M$'ye uygulayın.

2. Bir $y$ noktası sabitleyin. $x$'in koordinatlarını teker teker $y$'nin koordinatlarına çevirmek, her $x$ için $\lvert f(x) - f(y) \rvert \le \sum_k c_k$ verir, bu yüzden $Z$ sınırlıdır. $\mathcal{F}_k = \sigma(\xi_1, \ldots, \xi_k)$ ve $M_k = \mathbb{E}[Z \mid \mathcal{F}_k]$ olsun. @prop:mart-examples önermesinin 4. maddesi gereğince bu bir martingaldir ve $M_0 = \mathbb{E}[Z]$, $M_n = Z$ olur. $(\xi_1, \ldots, \xi_n)$ vektörünün ortak dağılımı, $\xi_j$'lerin $\mu_j$ dağılımlarının çarpımıdır (@prop:indep-product-law). Bu yüzden Fubini teoremi (N6, @thm:fub-fubini) gereğince $M_k = g_k(\xi_1, \ldots, \xi_k)$ olur ve
$$ g_k(x_1, \ldots, x_k) = \int f(x_1, \ldots, x_k, y_{k+1}, \ldots, y_n) \, \mu_{k+1}(dy_{k+1}) \cdots \mu_n(dy_n) . $$
Aynı biçimde $M_{k-1} = \int g_k(\xi_1, \ldots, \xi_{k-1}, y) \, \mu_k(dy)$ olur. $g_k$'nin yalnızca $k$ koordinatında farklı iki noktadaki iki değeri en çok $c_k$ kadar farklıdır, bu yüzden $\lvert M_k - M_{k-1} \rvert \le c_k$ olur. 1. madde ispatı tamamlar.
:::

Bağımsız toplamlar için 1. madde, uzunluğu $2c_k$ olan aralıklar için P1, @thm:hoeffding teoremidir. Her $D_k$, uçları $\mathcal{F}_{k-1}$-ölçülebilir ve uzunluğu $c_k$ olan bir aralıkta yer alıyorsa Hoeffding lemması (P1, @lem:lln-hoeffding-lemma) sınırı $\exp(-2s^2 / \sum_k c_k^2)$ değerine iyileştirir (@exr:mart-mcdiarmid).

## Boş kutular

$m$ topu bağımsız olarak $n$ kutuya atın, her top düzgün dağılsın ve $Z$ boş kutuların sayısı olsun. O zaman $\mathbb{E}[Z] = n(1 - \frac1n)^m$ olur. Boş kutular bağımlıdır ama $Z$, topların kutuları olan $\xi_1, \ldots, \xi_m$'nin bir fonksiyonudur ve bir topu başka kutuya taşımak $Z$'yi en çok $1$ değiştirir. $c_k = 1$ ile 2. madde şunu verir:
$$ \mathbb{P}(Z - \mathbb{E}[Z] \ge s) \le e^{-s^2/(2m)} . $$
Go fonksiyonu `EmptyBins`, tohum $6$ ile $100$ topu $100$ kutuya $100\,000$ kez atar. Burada $\mathbb{E}[Z] = 36.6032$, örneklem ortalaması $36.6002$ ve örneklem standart sapması $3.1221$'dir.

| $s$ | $2$ | $4$ | $6$ | $8$ | $10$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{P}(Z - \mathbb{E}[Z] \ge s)$, simülasyon | $0.26987$ | $0.10633$ | $0.02899$ | $0.00560$ | $0.00080$ |
| $e^{-s^2/200}$ | $0.9802$ | $0.9231$ | $0.8353$ | $0.7261$ | $0.6065$ |

Sınır Gauss biçimindedir ama ölçeği yanlıştır: topların çoğu taşındığında $Z$'yi değiştirmez ve standart sapma $10$ değil $3.1$'dir. @fig:mart-azuma içindeki resim, sınırı üstel ölçekte keskin olduğu adil yürüyüşle ve boş kutularla karşılaştırır.

::: figure fig:mart-azuma {fig=p3-mart-azuma width=1.0 panels=2}
Her biri $1$ ile sınırlı $n = 100$ artım için Azuma-Hoeffding sınırı $e^{-s^2/200}$, logaritmik ölçekte. (a) Adil yürüyüşün kesin kuyruğu $\mathbb{P}(S_{100} \ge s)$ (noktalar): sınırın hızıyla düşer. (b) $100$ topun $100$ kutuya atılmasında boş kutu sayısı $Z$'nin kuyruğu; numpy tohumu $12$ ile $20\,000$ atıştan (noktalar). Sınır geçerlidir ama gerçek değerlerden çok uzaktır, çünkü $Z$'nin standart sapması $3.1$'dir.
:::

## Kombinatoryal kullanımlar

::: example ex:mart-chromatic (Rastgele bir çizgenin kromatik sayısı)
$G$, $1, \ldots, n$ köşeleri üzerindeki rastgele çizge $G(n, p)$ olsun ve $\chi(G)$ onun kromatik sayısı olsun. Bu, aynı renkli iki köşe arasında ayrıt olmayan bir renklendirmedeki en az renk sayısıdır. $k = 2, \ldots, n$ için $\xi_k$, $k$ ile $1, \ldots, k - 1$ köşeleri arasındaki ayrıtların vektörü olsun. Bu vektörler bağımsızdır ve $G$'yi belirler. Tek bir $k$ köşesindeki ayrıtları değiştirmek $\chi$'yi en çok $1$ değiştirir: $k$'ye kendine ait yeni bir renk verin. @prop:mart-azuma önermesinin 2. maddesi, $n - 1$ koordinat ve $c_k = 1$ ile şunu verir:
$$ \mathbb{P}\big(\lvert \chi(G) - \mathbb{E}[\chi(G)] \rvert \ge \lambda \sqrt{n - 1}\big) \le 2 e^{-\lambda^2/2} . $$
$\mathbb{E}[\chi(G)]$ değerini kimse kesin olarak bilmez ama $\chi(G)$ yüksek olasılıkla ona $\sqrt{n}$'nin birkaç katı kadar yakındır [@shamirspencer1987]. $p = \frac12$ için ortalama $n / (2 \log_2 n)$ gibi büyür [@alon2016, Bölüm 7].
:::

Aynı biçimde, uzunluğu $n$ olan iki rastgele kelimenin en uzun ortak alt dizisinin uzunluğu $L_n$, yüksek olasılıkla ortalamasına $O(\sqrt n)$ kadar yakındır (@exr:mart-azuma-lcs). $\mathbb{E}[L_n]/n$ ifadesinin limiti vardır [@chvatalsankoff1975] ama değeri bilinmemektedir.

::: check chk:mart-azuma
1. Bir adil yürüyüşte $\lvert S_k - S_{k-1} \rvert = 1$ olur. @eq:mart-azuma eşitsizliği $\mathbb{P}(S_{100} \ge 30)$ için ne verir?
2. Boş kutularda bir topu taşımak neden $Z$'yi en çok $1$ değiştirir?
3. Bir çizgenin bağımsızlık sayısı, aralarında ayrıt olmayan köşe kümelerinin en büyük boyutudur. Bir köşedeki ayrıtlar değiştiğinde bunun da en çok $1$ değiştiğini gösterin.
:::
