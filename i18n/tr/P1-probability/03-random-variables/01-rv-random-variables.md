---
title: Rastgele değişkenler
source: content/P1-probability/03-random-variables/01-rv-random-variables.md
source_hash: "f40f4edd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'deki gibi bir kırmızı ve bir mavi zar atın ve $S$, iki sayının toplamı olsun. $\omega = (2, 5)$ sonucu için $S(\omega) = 7$ elde ederiz. “Toplam en çok 4'tür” olayı, $S(\omega) \le 4$ olan $\omega$'lardan oluşan kümedir. Bu kümenin $(1, 1)$'den $(3, 1)$'e kadar altı üyesi vardır, bu yüzden $\mathbb{P}(S \le 4) = \frac16$.

Örüntü her örnekte aynıdır. Bir $X(\omega)$ sayısı sonuca bağlıdır ve “$X \le 4$” gibi sayıya ilişkin bir ifade bir sonuçlar kümesi seçer. F1'in diliyle bu küme, $(-\infty, 4]$ kümesinin $X$ fonksiyonu altındaki [[preimage|ters görüntüsüdür]]. Bu kümenin olasılığına ihtiyacımız var, bu yüzden bir olay olmalıdır.

## Ölçülebilir fonksiyonlar ve rastgele değişkenler

$X^{-1}(B) = \{\omega \in \Omega : X(\omega) \in B\}$ kümesini $\{X \in B\}$ diye yazarız. $\{X \le x\}$, $\{X = x\}$ ve $\{a < X \le b\}$ kümelerini de aynı biçimde yazarız. Küme bir olay olduğunda, olasılığını süslü parantez olmadan $\mathbb{P}(X \in B)$ diye yazarız.

::: definition def:rv-measurable-function (Ölçülebilir fonksiyon)
$(\Omega, \mathcal{F})$ bir ölçülebilir uzay olsun. Her Borel kümesi $B \in \mathcal{B}(\mathbb{R})$ için $X^{-1}(B) \in \mathcal{F}$ ise $X : \Omega \to \mathbb{R}$ fonksiyonuna **ölçülebilir fonksiyon** (measurable function) denir.
:::

::: lean def:rv-measurable-function
:::

::: definition def:random-variable (Rastgele değişken)
$(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayı olsun. Ölçülebilir bir $X : \Omega \to \mathbb{R}$ fonksiyonuna **rastgele değişken** (random variable) denir. Yani her Borel kümesi $B$ için $\{X \in B\}$ bir olaydır ve $\mathbb{P}(X \in B)$ bir anlam taşır.
:::

::: lean def:random-variable
:::

Tanım bütün Borel kümeleri için bir koşul koyar ve bunlar çok sayıdadır. Sıradaki sonuç, $(-\infty, x]$ yarı doğrularının yeterli olduğunu gösterir. Bu yüzden “her $x$ için $\{X \le x\}$ bir olaydır” koşulu doğru koşuldur. Bu koşul, tam olarak $\mathbb{P}(X \le x)$ sayılarının var olmasını sağlayan koşuldur ve diğer bütün $\{X \in B\}$ olayları ondan çıkar.

::: proposition prop:rv-halflines (Yarı doğrular yeterlidir)
$(\Omega, \mathcal{F})$ bir ölçülebilir uzay ve $X : \Omega \to \mathbb{R}$ bir fonksiyon olsun. O zaman $X$ ancak ve ancak her $x \in \mathbb{R}$ için $\{X \le x\} \in \mathcal{F}$ ise ölçülebilirdir.
:::

::: proof
$X$ ölçülebilir ise $\{X \le x\} = X^{-1}((-\infty, x])$ kümesi $\mathcal{F}$ içindedir, çünkü bir yarı doğru bir Borel kümesidir.

Karşıtı için her $x$ için $\{X \le x\} \in \mathcal{F}$ olduğunu varsayın ve $\mathcal{G}$, $X^{-1}(B) \in \mathcal{F}$ olan $B \subseteq \mathbb{R}$ kümelerinin ailesi olsun. $\mathcal{G}$'nin $\mathbb{R}$ üzerinde bir σ-cebir olduğunu gösteririz. Önce $X^{-1}(\mathbb{R}) = \Omega \in \mathcal{F}$. Sonra ters görüntüler tümleyenlere ve birleşimlere uyar:
$$ X^{-1}(\mathbb{R} \setminus B) = \Omega \setminus X^{-1}(B), \qquad X^{-1}\Big(\bigcup_n B_n\Big) = \bigcup_n X^{-1}(B_n) . $$
Dolayısıyla $B$ ile $B_1, B_2, \ldots$ kümeleri $\mathcal{G}$ içindeyse $\mathbb{R} \setminus B$ ve $\bigcup_n B_n$ de oradadır, çünkü $\mathcal{F}$ bir σ-cebirdir.

Varsayıma göre $\mathcal{G}$ her $(-\infty, x]$ yarı doğrusunu içerir. Her aralığı da içerdiğini gösteririz. $a < b$ için şu eşitlikler geçerlidir:
$$ (a, b] = (-\infty, b] \setminus (-\infty, a], \qquad (a, b) = \bigcup_{n} \big(a, b - \tfrac1n\big], \qquad [a, b] = \bigcap_{n} \big(a - \tfrac1n, b\big] , $$
burada birleşim ve kesişim $\frac1n < b - a$ olan $n$'ler üzerinden alınır. Bir σ-cebir farklar, sayılabilir birleşimler ve sayılabilir kesişimler altında kapalıdır, bu yüzden bu aralıklar $\mathcal{G}$ içindedir. Aynı biçimde $[a, b) = \bigcap_n (a - \frac1n, b)$ olur ve sınırsız aralıklar sınırlı aralıkların sayılabilir birleşimleridir. Böylece $\mathcal{G}$, bütün aralıkları içeren bir σ-cebirdir. @prop:ps-generated gereğince Borel σ-cebiri, bu özelliğe sahip en küçük σ-cebirdir, bu yüzden $\mathcal{B}(\mathbb{R}) \subseteq \mathcal{G}$. Bu, her Borel kümesi $B$ için $X^{-1}(B) \in \mathcal{F}$ olduğunu söyler.
:::

::: lean prop:rv-halflines
:::

Aynı ispat, $\{X \le x\}$ yerine $\{X < x\}$ ya da $\{X > x\}$ ile de işler (@exr:rv-halflines-other).

::: example ex:rv-examples (Rastgele değişkenler)
1. $\mathcal{F} = \mathcal{P}(\Omega)$ olan sonlu ya da sayılabilir bir örnek uzayda her $X : \Omega \to \mathbb{R}$ fonksiyonu bir rastgele değişkendir, çünkü her sonuçlar kümesi bir olaydır. İki zarın toplamı ve üç atışta gelen tura sayısı birer örnektir.
2. $A$ bir olay olsun. $1_A$ gösterge fonksiyonu $A$ üzerinde 1, $A$ dışında 0'dır. $\{1_A \le x\}$ kümesi $x < 0$ için $\varnothing$, $0 \le x < 1$ için $A^c$ ve $x \ge 1$ için $\Omega$'dır. Üçü de olaydır, bu yüzden $1_A$ bir rastgele değişkendir.
3. Bölüm 1'deki gibi $\omega$, $[0, 1]$ üzerinde düzgün olsun ve $X(\omega) = \omega^2$ olsun. $0 \le x \le 1$ için $\{X \le x\} = [0, \sqrt{x}]$ olur; bu bir aralıktır, yani bir olaydır. $x < 0$ için $\varnothing$, $x > 1$ için $[0, 1]$'dir. Demek ki $X$ bir rastgele değişkendir ve $0 \le x \le 1$ için $\mathbb{P}(X \le x) = \sqrt{x}$'tir.
:::

Örnek olmayan bir durum, neyin ters gidebileceğini gösterir. Bir zar atın, yani $\Omega = \{1, \ldots, 6\}$ olsun, ama küçük bir σ-cebir alın: $\mathcal{F} = \{\varnothing, \{1, 3, 5\}, \{2, 4, 6\}, \Omega\}$. Size yalnızca sayının tek mi çift mi olduğunu söyleyen bir arkadaş düşünün. $X(\omega) = \omega$ fonksiyonu $(\Omega, \mathcal{F})$ üzerinde bir rastgele değişken değildir, çünkü $\{X \le 1\} = \{1\}$ kümesi $\mathcal{F}$ içinde değildir. Tek sayılarda $Y = 1$, çift sayılarda $Y = 0$ olan $Y$ fonksiyonu ise bir rastgele değişkendir. Yani ölçülebilirlik, $X$'in değerinin $\mathcal{F}$ içindeki bilgiden bilindiğini söyler. Bölüm 1'deki sonsuz sonuçlu modellerde ölçülebilir olmayan bir fonksiyon kurmak zordur: @sec:ps-vitali kısmındaki Vitali kümesi gibi bir küme gerekir.

## Eski rastgele değişkenlerden yenileri

Rastgele değişkenleri sürekli toplar, çarpar ve karşılaştırırız. Sıradaki sonuç bunun güvenli olduğunu gösterir.

::: proposition prop:rv-sums (Toplamlar, katlar ve maksimumlar)
$X$ ve $Y$, $(\Omega, \mathcal{F}, \mathbb{P})$ üzerinde rastgele değişkenler ve $c \in \mathbb{R}$ olsun. O zaman $cX$, $X + Y$, $\max(X, Y)$ ve $\min(X, Y)$ rastgele değişkenlerdir.
:::

::: proof
$cX$ için: $c > 0$ ise $\{cX \le x\} = \{X \le x / c\}$ bir olaydır. $c = 0$ ise küme $\varnothing$ ya da $\Omega$'dır. $c < 0$ ise $\{cX \le x\} = \{X \ge x / c\}$ olur; bu, $\{X < x / c\}$ kümesinin tümleyenidir. $\{X < y\} = \bigcup_n \{X \le y - \frac1n\}$ olduğundan bu bir olaydır.

Maksimum için, ancak ve ancak $X \le x$ ve $Y \le x$ ise $\max(X, Y) \le x$ olur, bu yüzden $\{\max(X, Y) \le x\} = \{X \le x\} \cap \{Y \le x\}$. Minimum için $\{\min(X, Y) \le x\} = \{X \le x\} \cup \{Y \le x\}$.

Toplam için @exr:rv-halflines-other alıştırmasındaki $<$ koşulunu kullanırız. Şunu iddia ediyoruz:
$$ \{X + Y < x\} = \bigcup_{q \in \mathbb{Q}} \big(\{X < q\} \cap \{Y < x - q\}\big) . $$
$X(\omega) < q$ ve $Y(\omega) < x - q$ ise $X(\omega) + Y(\omega) < x$ olur. Tersine, $X(\omega) + Y(\omega) < x$ ise $X(\omega) < x - Y(\omega)$ olur ve bu iki sayı arasında bir rasyonel sayı $q$ vardır. O zaman $X(\omega) < q$ ve $Y(\omega) < x - q$. Birleşim sayılabilir $\mathbb{Q}$ kümesi üzerinden alındığı için bir olaydır.
:::

::: lean prop:rv-sums
:::

$XY$ ve $X^2$ gibi çarpımlar da rastgele değişkenlerdir (@exr:rv-products). Her sürekli ya da monoton $g$ fonksiyonu için $g(X)$ de öyledir (@sec:rv-transformations). Uygulamada, rastgele değişkenlerin, olağan işlemlerle yazabileceğiniz her fonksiyonu bir rastgele değişkendir.

::: example ex:rv-dice-max (Çözümlü bir örnek: iki zarın büyüğü)
İki zar atın ve $M$ büyük olan sayı olsun, yani $M = \max(X_1, X_2)$; burada $X_1$ ve $X_2$ iki sayıdır. $\{M \le k\}$ olayı $\{X_1 \le k\} \cap \{X_2 \le k\}$ olayıdır; yani iki sayının da en çok $k$ olduğu $k^2$ sonuçlu karedir. Böylece $k = 1, \ldots, 6$ için $\mathbb{P}(M \le k) = \frac{k^2}{36}$. Buradan şu bulunur:
$$ \mathbb{P}(M = k) = \mathbb{P}(M \le k) - \mathbb{P}(M \le k - 1) = \frac{k^2 - (k - 1)^2}{36} = \frac{2k - 1}{36} . $$
$\frac{1}{36}, \frac{3}{36}, \ldots, \frac{11}{36}$ olan bu altı sayının toplamı, olması gerektiği gibi 1'dir. “Önce $\{M \le k\}$, sonra farklar” yöntemi işe yarar, çünkü bir maksimumun olayı bir kesişimdir. Bu yöntemi sürekli değişkenler için @exr:rv-max-uniforms alıştırmasında yeniden kullanırız.
:::

::: pitfall pit:rv-not-random (Rastgele değişken rastgele değildir)
Rastgele değişken, sabit bir fonksiyondur. $\omega \mapsto X(\omega)$ kuralında rastgele hiçbir şey yoktur: şans, $\omega$'nın seçiminde durur. Bu yüzden “$X = 3$” doğru ya da yanlış olan bir ifade değildir. Bir olaydır, yani bir sonuçlar kümesidir ve bir olasılığı vardır. Ayrıca bir fonksiyon olan $X$ ile bir sayı olan $x$'i karıştırmayın: $\mathbb{P}(X \le x)$ ifadesinde $x$ sabit bir sayıdır ve $X$ rastgele değişkendir.
:::

::: check chk:rv-random-variables
1. Bir parayı üç kez atın. $X$ tura sayısı, $Y$ ilk turanın geldiği atışın numarası olsun; tura gelmezse $Y = 0$ olsun. $\{X = 1\}$ ve $\{Y = 2\}$ olaylarının sonuçlarını listeleyin ve $\mathbb{P}(X = Y)$ değerini bulun.
2. $\mathcal{F} = \{\varnothing, \{1, 2\}, \{3, 4\}, \Omega\}$ olan $\Omega = \{1, 2, 3, 4\}$ üzerinde şu fonksiyonlardan hangileri rastgele değişkendir: $X(\omega) = \omega$, $Y(\omega) = \lfloor (\omega + 1) / 2 \rfloor$, $Z(\omega) = 5$?
3. Her rastgele değişken $X$ ve her $x \in \mathbb{R}$ için $\{X = x\}$ kümesinin bir olay olduğunu gösterin.
:::
