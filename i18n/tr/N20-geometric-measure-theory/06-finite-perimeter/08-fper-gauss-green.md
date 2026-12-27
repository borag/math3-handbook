---
title: Federer teoremi ve Gauss-Green formülü
source: content/N20-geometric-measure-theory/06-finite-perimeter/08-fper-gauss-green.md
source_hash: "d53bd5b9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İndirgenmiş sınır, $D1_E$ ölçüsüyle tanımlanır. Onu $E$ kümesinden, türev kullanmadan bulabilir miyiz? Bize yalnızca $E$'nin her noktadaki yoğunluğu gerekir.

::: definition def:fper-essential ($t$ yoğunluklu noktalar, esas sınır)
$E \subset \mathbb{R}^n$ ölçülebilir olsun. $0 \le t \le 1$ için şunu tanımlayalım:
$$ E^{(t)} = \Big\{ x \in \mathbb{R}^n : \lim_{r \to 0} \frac{|E \cap B(x, r)|}{|B(x, r)|} = t \Big\} . $$ {#eq:fper-density-set}
$E$'nin **esas sınır**ı (essential boundary) $\partial^eE = \mathbb{R}^n \setminus (E^{(0)} \cup E^{(1)})$ kümesidir.
:::

$E^{(1)}$ kümesi ölçü anlamında bir iç, $E^{(0)}$ ise bir dıştır. $E$'yi sıfır ölçülü bir küme üzerinde değiştirirsek bu kümeler değişmez. @thm:ldiff-density gereğince $E$'nin hemen her noktası $E^{(1)}$ içindedir ve diğer noktaların hemen hepsi $E^{(0)}$ içindedir. Dolayısıyla $|\partial^eE| = 0$ olur. Oran $x$'e ve $r$'ye göre süreklidir, bu yüzden bütün bu kümeler Borel kümesidir.

::: theorem thm:fper-federer (Federer)
$E \subset \mathbb{R}^n$ ölçülebilir olsun ve $U$ açık kümesinde yerel sonlu çevreye sahip olsun. O zaman şunlar geçerlidir:
$$ \partial^*E \subset U \cap E^{(1/2)} \subset U \cap \partial^eE \qquad \text{ve} \qquad \mathcal{H}^{n-1} \big( (U \cap \partial^eE) \setminus \partial^*E \big) = 0 . $$ {#eq:fper-federer}
:::

::: proof
$n = 1$ için üç kümenin hepsi @prop:fper-line içindeki uç noktalardan oluşur. $n \ge 2$ olsun. $x \in \partial^*E$ için @thm:fper-degiorgi teoreminin 1 numaralı maddesi $|E_{x,r} \cap B(0, 1)| \to |H_\nu \cap B(0, 1)| = \frac{\omega_n}{2}$ verir. Dolayısıyla $x \in E^{(1/2)}$ olur. İkinci kapsama, $\partial^eE$'nin tanımıdır.

*Sıfır ölçülü küme.* $V \Subset U$ olsun. $V \cap \partial^*E$ Borel kümesinin $\mathcal{H}^{n-1}$ için ölçüsü sonludur ve $P(E; V)$'ye eşittir. @cor:hcov-density-bounds gereğince bu kümenin $n - 1$ boyutlu yoğunluğu, $\mathcal{H}^{n-1}$'e göre hemen her $x \in V \setminus \partial^*E$ noktasında $0$'dır. @thm:fper-degiorgi gereğince bu, $r^{1-n} P(E; B(x, r)) \to 0$ demektir. $x$ böyle bir nokta ve $g(r) = \frac{|E \cap B(x, r)|}{|B(x, r)|}$ olsun. Göreli izoperimetrik eşitsizlik (@thm:fper-relative) şunu verir:
$$ \min \big( g(r), 1 - g(r) \big)^{(n-1)/n} \le C(n) \, \frac{P(E; B(x, r))}{(\omega_n r^n)^{(n-1)/n}} \to 0 . $$ {#eq:fper-dichotomy}
Dolayısıyla bütün küçük $r$'ler için ya $g(r) < \frac14$ ya da $g(r) > \frac34$ olur. $g$ fonksiyonu süreklidir, bu yüzden bir aralıktan öbürüne sıçrayamaz. Bütün küçük $r$'ler için bunlardan birinde kalır ve $0$'a ya da $1$'e yakınsar. Buradan $x \notin \partial^eE$ çıkar. Sayılabilir sayıda $V$ kümesi $U$'yu örter.
:::

Demek ki $\mathcal{H}^{n-1}$ ölçüsü için üç sınır aynıdır. Küme olarak farklı olabilirler. Kare için $\partial^*Q$ ve $Q^{(1/2)}$ açık kenarlardır. Bir köşenin yoğunluğu $\frac14$'tür, bu yüzden köşe $\partial^eQ$ içindedir ve öbür ikisinin hiçbirinde değildir. @ex:fper-corner içindeki sivri uçlu kümenin $0$ noktasının yoğunluğu $0$'dır, bu yüzden bu nokta üçünün hiçbirinde değildir.

::: corollary cor:fper-gauss-green (Gauss-Green formülü)
$E$, $U$ içinde yerel sonlu çevreye sahip olsun. O zaman
$$ \int_E \operatorname{div} X \, dx = \int_{\partial^*E} X \cdot \nu_E \, d\mathcal{H}^{n-1} $$ {#eq:fper-gauss-green}
eşitliği, $U$ üzerinde kompakt destekli olan ve $C^1$ sınıfından ya da Lipschitz olan her $X$ alanı için geçerlidir. $E$ sınırlıysa ve $P(E) < \infty$ ise eşitlik her $X \in C^1(\mathbb{R}^n; \mathbb{R}^n)$ için geçerlidir. $\partial^*E$ üzerindeki integral, $U \cap E^{(1/2)}$ ya da $U \cap \partial^eE$ üzerinde de alınabilir.
:::

::: proof
@eq:fper-structure eşitliğini, Lipschitz alanlar için de geçerli olan @eq:fper-normal eşitliğinde yerine koyun. Sınırlı bir $E$ için $X$'i, $E$'nin kapanışının yakınında $1$ olan bir kesme fonksiyonuyla çarpın. Son cümle @thm:fper-federer teoremidir.
:::

Bu, sonlu çevreli bütün kümeler için **Gauss-Green formülü**dür (Gauss-Green formula). $X(x) = x$ alanı, sınırlı bir $E$ kümesi için $n |E| = \int_{\partial^*E} x \cdot \nu_E \, d\mathcal{H}^{n-1}$ verir.

Bunun bir karşıtı vardır ve onu ispatsız ifade ediyoruz: her kompakt $K \subset U$ için $\mathcal{H}^{n-1}(K \cap \partial^eE) < \infty$ ise $E$, $U$ içinde yerel sonlu çevreye sahiptir. Demek ki bir kümenin çevresinin sonlu olup olmadığını kümenin yoğunluğu belirler. Federer bunu $\mathbb{R}^n$ içindeki kümeler için ispatladı [@federer1969]. $U$ içindeki biçim bundan çıkar: kapanışı $U$ içinde olan bir $B$ yuvarı için onu $E \cap B$ kümesine uygulayın, çünkü $\partial^e(E \cap B) \subset (\overline{B} \cap \partial^eE) \cup \partial B$ olur.

## Birleşim ve kesişim

@fig:fper-union, iki kümeyi sınırlarının parçalarıyla birlikte gösteriyor. $\partial^*E$'nin $F$'nin içinde kalan bir parçası $E \cap F$'nin sınırına aittir, $F$'nin dışında kalan bir parçası ise $E \cup F$'nin sınırına aittir. Normalleri zıt olan ortak bir parça bunların hiçbirine ait değildir.

::: figure fig:fper-union {fig=n20-fper-union width=0.95}
(a) Bir $E$ karesi ve bir $F$ diski. Dıştaki çizgi $E \cup F$'nin sınırı, içteki çizgi $E \cap F$'nin sınırıdır. İkisinin toplam uzunluğu $P(E) + P(F)$'dir. (b) Bir kenarı ortak olan iki kare. Birleşimde bu kenar yoktur ve $E \cap F$ sıfır ölçülü bir kümedir.
:::

::: proposition prop:fper-union (Birleşim ve kesişim)
Ölçülebilir $E$ ve $F$ kümeleri ve her $U$ açık kümesi için şu geçerlidir:
$$ P(E \cup F; U) + P(E \cap F; U) \le P(E; U) + P(F; U) . $$ {#eq:fper-union}
:::

::: proof
Sağ tarafın sonlu olduğunu varsayabiliriz. $u_h$ ve $v_h$, $U$ içinde $1_E$ ve $1_F$ fonksiyonlarına @thm:fper-approximation teoremindeki gibi yaklaşsın. $M_h = \max(u_h, v_h)$ ve $m_h = \min(u_h, v_h)$ olsun. Bu fonksiyonlar $U$'nun kompakt alt kümeleri üzerinde Lipschitz'dir. $\{u_h > v_h\}$ ve $\{u_h < v_h\}$ açık kümeleri üzerinde $M_h$ ve $m_h$'nin gradyanları, şu ya da bu sırayla, $u_h$ ve $v_h$'nin gradyanlarıdır. $\{u_h = v_h\}$ kümesinin hemen her noktasında $\nabla u_h = \nabla v_h$ olur, çünkü bu kümenin $\nabla(u_h - v_h) \ne 0$ olan noktaları $C^\infty$ sınıfından bir yüzey oluşturur ve bu yüzey sıfır ölçülü bir kümedir. Dolayısıyla şu geçerlidir:
$$ |\nabla M_h| + |\nabla m_h| = |\nabla u_h| + |\nabla v_h| \qquad \text{hemen her yerde, küme: } U . $$ {#eq:fper-max-min}
Ayrıca $L^1_{\mathrm{loc}}(U)$ içinde $M_h \to \max(1_E, 1_F) = 1_{E \cup F}$ ve $m_h \to 1_{E \cap F}$ olur, çünkü $|\max(a, b) - \max(a', b')| \le |a - a'| + |b - b'|$ ve aynısı minimum için de geçerlidir. @prop:fper-semicontinuous ile şunu buluruz:
$$ P(E \cup F; U) + P(E \cap F; U) \le \liminf_{h \to \infty} \int_U \big( |\nabla M_h| + |\nabla m_h| \big) \, dx = P(E; U) + P(F; U) . $$
:::

Tümleyenler kullanılınca aynı sınır $E \setminus F = E \cap (\mathbb{R}^n \setminus F)$ için de geçerlidir. Tümevarımla $P(E_1 \cup \dots \cup E_k) \le P(E_1) + \dots + P(E_k)$ elde edilir.

::: example ex:fper-dense (Çevresi küçük, yoğun bir küme)
$q_1, q_2, \dots$, $\mathbb{R}^2$'nin rasyonel koordinatlı noktaları olsun ve şu kümeyi alalım:
$$ E = \bigcup_{j \ge 1} B(q_j, 2^{-j}) . $$ {#eq:fper-dense}
$E_m = \bigcup_{j \le m} B(q_j, 2^{-j})$ sonlu birleşimleri için $P(E_m) \le \sum_{j \le m} 2\pi 2^{-j} < 2\pi$ olur. Geri kalan kısım $|E \setminus E_m| \le \sum_{j > m} \pi 4^{-j} \to 0$ koşulunu sağlar. Dolayısıyla $E_m \to E$ olur ve @prop:fper-semicontinuous gereğince şunlar geçerlidir:
$$ P(E) \le \liminf_{m \to \infty} P(E_m) \le 2\pi , \qquad |E| \le \sum_{j \ge 1} \pi 4^{-j} = \tfrac\pi3 . $$
Ama $E$ açık ve yoğundur. Bu yüzden topolojik sınırı $\mathbb{R}^2 \setminus E$'dir ve bu, alanı sonsuz olan bir kümedir. İndirgenmiş sınırın uzunluğu en çok $2\pi$'dir ve Gauss-Green formülünün gördüğü uzunluk budur. @fig:fper-dense, bir kare içinde böyle bir kümenin ilk disklerini gösteriyor.
:::

::: figure fig:fper-dense {fig=n20-fper-dense width=0.85}
Bir karede, yoğun bir kümenin noktaları çevresinde $2^{-j}$, $j \ge 3$ yarıçaplı diskler. İlk onu çizilmiştir ve açık renkli noktalar sonraki disklerin merkezleridir. Sonraki bütün disklerin toplam alanı $10^{-7}$'den küçüktür. Bütün disklerin birleşiminin kapanışı karenin tamamını içerir.
:::

::: check chk:fper-gauss-green
1. Üç sınırdan hangisi bir üçgenin köşesini içerir?
2. $E$ ve $F$, $\mathbb{R}^n$ içinde birbirinin tümleyeni olsun. @eq:fper-union eşitsizliğinin iki tarafı nedir?
3. @ex:fper-dense içindeki $E$ kümesinin topolojik sınırının $E^{(0)}$ içinde bulunan bir noktasını verin. Böyle birçok nokta var mı?
:::
