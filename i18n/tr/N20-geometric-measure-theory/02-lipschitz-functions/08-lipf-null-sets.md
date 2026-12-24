---
title: İstisnai sıfır ölçülü kümeler
source: content/N20-geometric-measure-theory/02-lipschitz-functions/08-lipf-null-sets.md
source_hash: "fc4aca3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rademacher teoremi sıfır ölçülü bir küme verir ve bu küme hakkında hiçbir şey söylemez. Her sıfır ölçülü küme böyle bir kümenin içinde mi yatar? Doğru üzerinde evet. Daha yüksek boyutlarda bu, dönüşümün koordinat sayısına bağlıdır.

## Doğru

Sıfır ölçülü bir kümenin her noktasında bir köşe olması mümkün değildir: doğru üzerindeki bir fonksiyonun en çok sayılabilir sayıda köşesi vardır. İşin püf noktası, eğimlerin her noktanın çevresinde gittikçe küçülen ölçeklerde $1$ ile $-1$ arasında salınmasını sağlamaktır. @fig:lipf-null Cantor kümesi için ilk üç ölçeği gösteriyor.

::: proposition prop:lipf-null-line (Doğrunun her sıfır ölçülü kümesi)
$\mathcal{N} \subset \mathbb{R}$, ölçüsü $0$ olan herhangi bir küme olsun. Sabiti $1$ olan ve $\mathcal{N}$'nin hiçbir noktasında türevlenebilir olmayan bir $f \colon \mathbb{R} \to \mathbb{R}$ fonksiyonu vardır.
:::

::: proof
*Bir açık kümeler zinciri.* $\mathcal{N}$'yi içeren, $|G_1| \le 2$ koşulunu ve her $k$ için aşağıdaki özelliği sağlayan $G_1 \supseteq G_2 \supseteq \dots$ açık kümeleri vardır. $I$, $G_k$'nin bir bileşeni, yani bir açık aralık ise
$$ |G_{k+1} \cap I| \le \tfrac14 |I| . $$ {#eq:lipf-null-chain}
$G_1$'i bulabiliriz, çünkü $\mathcal{N}$'nin dış ölçüsü $0$'dır. $G_k$ verilmiş olsun. Sayılabilir sayıdaki bileşenlerinin her biri, yani her $I$ için $\mathcal{N} \cap I \subseteq G_I \subseteq I$ ve $|G_I| \le \frac14 |I|$ olacak şekilde bir $G_I$ açık kümesi seçin. $G_{k+1}$, $G_I$ kümelerinin birleşimi olsun. O zaman $|G_k| \le 2 \cdot 4^{1-k}$ olur, dolayısıyla $\bigcap_k G_k$ sıfır ölçülü bir kümedir.

*Fonksiyon.* Her $k \ge 1$ için $G_k \setminus G_{k+1}$ üzerinde $h = (-1)^k$, diğer bütün noktalarda $h = 0$ olsun. O zaman $h$, $|h| \le 1$ koşulunu sağlayan bir Borel fonksiyonudur. $f(x) = \int_0^x h(s) \, ds$ fonksiyonunun sabiti $1$'dir.

*Eğimler.* $x \in \mathcal{N}$ olsun. Her $k$ için $I_k = (a_k, b_k)$, $G_k$'nin $x$'i içeren bileşeni olsun. $I_k \setminus G_{k+1}$ üzerinde $h = (-1)^k$, $I_k \cap G_{k+1}$ üzerinde ise $|h - (-1)^k| \le 2$ olur. Böylece @eq:lipf-null-chain şunu verir:
$$ \Big| \frac{f(b_k) - f(a_k)}{b_k - a_k} - (-1)^k \Big| \le \frac{2 \, |I_k \cap G_{k+1}|}{|I_k|} \le \frac12 . $$ {#eq:lipf-null-slopes}
$f$'nin $I_k$ üzerindeki eğimi çift $k$ için en az $\frac12$, tek $k$ için en çok $-\frac12$'dir. Uzunluklar $|I_k| \le |G_k| \le 2 \cdot 4^{1-k}$ eşitsizliğini sağlar, bu yüzden $0$'a yakınsar.

*Türev yoktur.* $f$'nin $x$'te türevlenebilir olduğunu varsayalım. $a_k < x < b_k$ olduğundan, $I_k$ üzerindeki eğim $x$'teki iki bölümün bir ortalamasıdır:
$$ \frac{f(b_k) - f(a_k)}{b_k - a_k} = \frac{b_k - x}{b_k - a_k} \cdot \frac{f(b_k) - f(x)}{b_k - x} + \frac{x - a_k}{b_k - a_k} \cdot \frac{f(x) - f(a_k)}{x - a_k} . $$
$k \to \infty$ için her iki bölüm de $f'(x)$'e yakınsar, dolayısıyla $I_k$ üzerindeki eğimler $f'(x)$'e yakınsar. Ama @eq:lipf-null-slopes gereğince bu eğimler yakınsak değildir.
:::

::: figure fig:lipf-null {fig=n20-lipf-null width=0.95}
Cantor kümesi için inşa. (a) Kümenin çevresindeki $G_1 \supset G_2 \supset G_3$ açık kümeleri. $G_1$ tek bir aralıktır, $G_2$'nin $16$, $G_3$'ün $256$ aralığı vardır; $G_k$'nin her aralığında bir sonraki küme, uzunluğun dörtte birinden azını kaplar. (b) İlk üç kümeden elde edilen $f$ fonksiyonu. $G_1 \setminus G_2$ üzerinde $-1$ eğimiyle azalır, $G_2 \setminus G_3$ üzerinde $1$ eğimiyle artar. Çerçeve bir adımı büyütülmüş olarak gösterir.
:::

Bunun ölçüler için bir sonucu vardır. $\mu$, doğru üzerinde kompakt kümelerde sonlu olan bir Borel ölçüsü olsun ve her $f \colon \mathbb{R} \to \mathbb{R}$ Lipschitz fonksiyonunun $\mu$-hemen her noktada türevlenebilir olduğunu varsayalım. O zaman sıfır ölçülü her $\mathcal{N}$ Borel kümesi için $\mu(\mathcal{N}) = 0$ olur, çünkü aksi hâlde önermedeki fonksiyon bir karşı örnektir. Dolayısıyla $\mu$'nün Lebesgue ölçüsüne göre bir yoğunluğu vardır.

## Daha yüksek boyutlar

Bu kısmın geri kalanı sonuçları ispatsız olarak ifade eder ve sonraki hiçbir ispat onları kullanmaz.

$n \ge 2$ boyutunda resmin ilk yarısı değişir. $\mathbb{R}^n$'de, her $f \colon \mathbb{R}^n \to \mathbb{R}$ Lipschitz fonksiyonunun bir türevlenebilirlik noktasını içeren, ölçüsü $0$ olan bir küme vardır. Bu, Preiss'in bir sonucudur [@preiss1990]. Açık kümelerin sayılabilir bir kesişimi olan ve rasyonel koordinatlı iki farklı noktadan geçen her doğruyu içeren her sıfır ölçülü küme bu özelliğe sahiptir [@preisspeight2015]. Dolayısıyla önerme, iki değişkenli gerçek fonksiyonlar için yanlıştır.

Preiss ve Speight, her $n > 1$ için $\mathbb{R}^n$'de, her $f \colon \mathbb{R}^n \to \mathbb{R}^{n-1}$ Lipschitz dönüşümünün bir türevlenebilirlik noktasını içeren sıfır ölçülü bir küme olduğunu gösterir [@preisspeight2015]. Dolayısıyla $n - 1$ koordinat yetmez. $n$ ve daha fazla koordinat için, ters yönde giden duyurulmuş sonuçlara atıf yaparlar: bu durumda $\mathbb{R}^n$'nin her sıfır ölçülü kümesi, bir Lipschitz dönüşümünün kötü kümesinin içindedir.

Ölçüler hakkındaki ifade her boyutta geçerliliğini korur. De Philippis ve Rindler şunu ispatlar [@dephilippisrindler2016, Teorem 1.14]. $\mu$, $\mathbb{R}^n$ üzerinde, her $f \colon \mathbb{R}^n \to \mathbb{R}$ Lipschitz fonksiyonu $\mu$-hemen her noktada türevlenebilir olacak şekilde pozitif bir Radon ölçüsü olsun. O zaman $\mu$, Lebesgue ölçüsüne göre mutlak süreklidir.

Örneğin $\mu$, $\mathbb{R}^2$'deki $\{x_2 = 0\}$ ekseni üzerindeki uzunluk olsun. $|x_2|$ fonksiyonunun sabiti $1$'dir ve bu fonksiyon eksenin hiçbir noktasında türevlenebilir değildir. Bölüm 4'te yalnızca bir kümenin teğeti boyunca bakan bir türev kullanırız.

::: check chk:lipf-null-sets
1. İspat @eq:lipf-null-chain içinde neden $\frac14$ kullanır? $\frac12$ yeterli olur muydu?
2. $\mathcal{N}$ boşsa ve $G_1$ boşsa inşadaki $f$ nedir?
3. $\mathcal{N} = \mathbb{Q} \cap [0, 1]$ olsun. @ex:lipf-sum içindeki fonksiyonla karşılaştırın: her bir durumda fark bölümleri $\mathcal{N}$'nin bir noktasında nasıl davranır?
:::
