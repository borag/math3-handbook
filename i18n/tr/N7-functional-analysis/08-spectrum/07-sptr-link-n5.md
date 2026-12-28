---
title: "Bağlantı: Hardy uzayı üzerinde kaydırma"
source: content/N7-functional-analysis/08-spectrum/07-sptr-link-n5.md
source_hash: "87291ace"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım N5'i iki kez kullanır. Liouville teoremi, spektrumun boş olmadığına kısa bir ispat verir ve N5'in Blaschke çarpımları kaydırmanın değişmez alt uzaylarını betimler. Sonraki bölümler bu kısma bağlı değildir.

## Liouville teoremi ve rezolvent {#sec:sptr-liouville link=N5}

Kısım 8.4, rezolventin, rezolvent kümesinin her $w$ noktasında $- R(w)^2$ karmaşık türevi olduğunu gösterdi. Demek ki $x \in X$ ve $f \in X^*$ için $g(z) = f(R(z) x)$ fonksiyonu rezolvent kümesi üzerinde holomorftur ve türevi $- f(R(z)^2 x)$'tir.

@thm:sptr-nonempty teoreminin ikinci ispatı şöyledir. $\sigma(T)$'nin boş olduğunu varsayın. O zaman $g$ bir tam fonksiyondur. $|z| \ge 2 \lVert T \rVert$ için @eq:sptr-neumann, $|g(z)| \le 2 \lVert f \rVert \lVert x \rVert / |z|$ verir ve bu $0$'a yakınsar. Kompakt $|z| \le 2 \lVert T \rVert$ diski üzerinde sürekli $g$ fonksiyonu sınırlıdır. Liouville teoremi (@thm:cif-liouville) gereğince $g$ sabittir ve sonsuzdaki limiti $g = 0$ olduğunu gösterir. Demek ki her $f$ ve $x$ için $f(T^{-1} x) = - g(0) = 0$ olur ve birinci ispatın sonu bir çelişki verir.

N5, Liouville teoremini kontur integralleriyle ispatlar ve Kısım 8.4 bunların yerine Green teoremini koyar. Mathlib, değerleri bir Banach uzayında olan fonksiyonlar için Liouville teoremiyle, bu kısmın yolunu izler.

## Hardy uzayı {#sec:sptr-hardy link=N5}

$x \in \ell^2$ için şöyle tanımlayın:
$$ F_x(z) = \sum_{k=1}^{\infty} x_k z^{k-1} , \qquad z \in \mathbb{D} . $$
Cauchy-Schwarz eşitsizliği gereğince $|F_x(z)| \le \lVert x \rVert (1 - |z|^2)^{-1/2}$ olur, dolayısıyla kuvvet serisi $\mathbb{D}$ üzerinde yakınsar. Bir kuvvet serisi katsayılarını belirler. Demek ki $F_x$ fonksiyonları, $\langle F_x, F_y \rangle = \langle x, y \rangle$ iç çarpımıyla bir $H^2$ Hilbert uzayı, diskin Hardy uzayını oluşturur. $x \mapsto F_x$ dönüşümü $\ell^2$'den $H^2$ üzerine üniterdir.

$H^2$ üzerinde iki kaydırma, fonksiyonlar üzerindeki işlemlerdir. $S x = (0, x_1, x_2, \ldots)$ olduğundan $S$, $z$ ile çarpmadır:
$$ (S F)(z) = z F(z) , \qquad (S^* F)(z) = \frac{F(z) - F(0)}{z} . $$
Sola kaydırma sabit terimi kaldırır ve $z$ ile böler. $w \in \mathbb{D}$ için @prop:sptr-left-shift önermesindeki $(1, w, w^2, \ldots)$ vektörü $1/(1 - w z)$ fonksiyonu olur ve gerçekten de şu geçerlidir:
$$ S^* \frac{1}{1 - w z} = \frac{1}{z} \Big( \frac{1}{1 - w z} - 1 \Big) = \frac{w}{1 - w z} . $$
@fig:sptr-hardy içindeki resim bu özvektörün modülünü $w = \frac12$ için gösteriyor. Kapalı diskin dışındaki $1/w$ noktasında bir kutbu vardır.

::: figure fig:sptr-hardy {fig=n7-sptr-hardy width=0.6}
Sola kaydırmanın $w = \frac12$ için $1/(1 - w z)$ özvektörünün kapalı birim disk üzerindeki modülü ve $0.8$, $1$, $1.25$, $1.5$ ve $1.75$ değerleri için düzey eğrileri. Çarpı işareti $1/w = 2$ kutbunu gösterir.
:::

Aynı vektör fonksiyonların değerlerini verir. $k_w = (1, \overline{w}, \overline{w}^2, \ldots)$ olsun. O zaman $\langle k_w, x \rangle = \sum_k w^{k-1} x_k = F_x(w)$ olur. Demek ki $F \mapsto F(w)$ dönüşümü $H^2$ üzerinde sınırlı bir fonksiyoneldir ve çekirdeği olan $E_w = \{ F \in H^2 : F(w) = 0 \}$ kapalı bir alt uzaydır. $(z F)(w) = w F(w)$ olduğundan $S$ kaydırması $E_w$'yi kendi içine gönderir.

$S(E) \subseteq E$ olan kapalı bir $E$ alt uzayına $S$ altında değişmez denir. Beurling bunların hepsini betimledi [@beurling1949]. Teoremini ispatsız veriyoruz. $\mathbb{D}$ üzerinde sınırlı bir holomorf $u$ fonksiyonuna, $|u| \le 1$ ise ve $u$'nun radyal limitlerinin modülü çemberin hemen her noktasında $1$ ise iç fonksiyon denir.

::: theorem thm:sptr-beurling (Beurling teoremi) {lean="none: Mathlib has no Hardy space and no inner functions, and the book states the theorem without a proof"}
$E \ne \{0\}$, $H^2$'nin $S(E) \subseteq E$ olan kapalı bir alt uzayı olsun. O zaman bir $u$ iç fonksiyonu için $E = u H^2 = \{ u F : F \in H^2 \}$ olur ve $u$, modülü $1$ olan bir çarpan farkıyla tektir.
:::

$E = E_w$ için $u$ fonksiyonu, @def:ent-blaschke tanımının $\frac{z - w}{1 - \overline{w} z}$ çarpanıdır. Genel olarak $u = u \cdot 1$, $E$ içindedir ve her $u F$, $u$'nun sıfır olduğu yerde sıfırdır. Demek ki $u$'nun sıfırları $E$'deki fonksiyonların ortak sıfırlarıdır. Sıradaki sonuç $u$'yu, sıfırları bunlar olan bir Blaschke çarpımına ve sıfırı olmayan bir çarpana ayırır.

## Sınırlı fonksiyonlar ve Blaschke çarpımları

N5, $\mathbb{D}$ üzerinde sınırlı bir holomorf $h$ fonksiyonunun $a_n$ sıfırlarının $\sum_n (1 - |a_n|) < \infty$ koşulunu sağladığının ve sıfırları bunlar olan Blaschke çarpımının yakınsadığının ispatını ana hatlarıyla verdi (@thm:ent-blaschke-condition). Bu çarpıma bölmek $h$'yi sınırlı bırakır.

::: proposition prop:sptr-blaschke-factorization (Blaschke çarpanlara ayırması) {lean="none: Mathlib has no infinite Blaschke products and no Hardy space"}
$h$, $\mathbb{D}$ üzerinde holomorf ve sınırlı olsun, her yerde $0$ olmasın ve $c = \sup_{\mathbb{D}} |h|$ olsun. $B$, sıfırları $h$'nin mertebeleri kadar tekrarlanan sıfırları olan @eq:ent-blaschke-infinite Blaschke çarpımı olsun. O zaman $h = B u$ olur; burada $u$, $\mathbb{D}$ üzerinde holomorftur, sıfırı yoktur ve $\sup_{\mathbb{D}} |u| = c$'dir.
:::

::: proof
$m$, $h$'nin $0$'daki mertebesi ve $a_1, a_2, \dots$ öteki sıfırlar olsun. @thm:ent-blaschke-condition gereğince $B$, $\mathbb{D}$ üzerinde yerel düzgün yakınsar ve sıfırları, aynı mertebelerle, $h$'nin sıfırlarıdır. $B_N$, $z^m$ ile ilk $N$ çarpanın çarpımı olsun.

@prop:cif-factor gereğince $h/B_N$ oranının, $B_N$'nin sıfırlarında kaldırılabilir tekil noktaları vardır. Sonlu $B_N$ çarpımı $\overline{\mathbb{D}}$ üzerinde süreklidir ve çember üzerinde modülü $1$'dir. Demek ki $r \to 1$ iken $\delta_r = \min_{|z| = r} |B_N(z)| \to 1$ olur. $1$'e yakın $r$ için, $|z| = r$ çemberi üzerinde $|h/B_N| \le c/\delta_r$ olur ve maksimum modül ilkesi (@cor:cif-maximum-boundary) gereğince aynı sınır $|z| \le r$ diski üzerinde geçerlidir. $r \to 1$ alın. O zaman $\mathbb{D}$ üzerinde $|h/B_N| \le c$ olur.

$N \to \infty$ alın. $B$'nin sıfırları dışında $h/B_N \to h/B$ olur, dolayısıyla orada $|h/B| \le c$'dir. Mertebesi $k$ olan bir $a$ sıfırının yakınında @prop:cif-factor, $h_1(a) \ne 0$ ve $B_1(a) \ne 0$ ile $h = (z - a)^k h_1$ ve $B = (z - a)^k B_1$ yazar. Demek ki $u = h/B$, $\mathbb{D}$ üzerinde sıfırı olmayan holomorf bir fonksiyona genişler ve süreklilik gereğince $|u| \le c$ olur. Son olarak, $\mathbb{D}$ üzerinde $|B| \le 1$ olduğundan $|h| = |B| |u| \le |u|$ olur; $h$'nin sıfırı yoksa $B = 1$'dir. Demek ki $\sup |u| \ge c$'dir.
:::

Böylece N5, Kısım 11.8'de verilen söz yerine gelir: $h$'nin sıfırlarını Blaschke çarpımı taşır; $u$ çarpanının ise sıfırı yoktur ve sınırı aynıdır. @thm:sptr-beurling teoremindeki bir $u$ iç fonksiyonu için $u/B$ çarpanı sınırlıdır ve sıfırı yoktur.

::: check chk:sptr-link-n5
1. $x = (0, 1, \frac12, \frac14, \ldots)$ için $F_x$ fonksiyonunu bulun ve $S^* F_x$'i iki yoldan hesaplayın.
2. $E$, $F(0) = F'(0) = 0$ olan $F \in H^2$ fonksiyonlarının kümesi olsun. $S(E) \subseteq E$ olduğunu gösterin ve $E = u H^2$ olan bir $u$ iç fonksiyonu bulun.
3. @prop:sptr-blaschke-factorization önermesini $h(z) = z (z - \frac12)$'ye uygulayın ve $B$, $u$ ve $c$'yi bulun.
:::
