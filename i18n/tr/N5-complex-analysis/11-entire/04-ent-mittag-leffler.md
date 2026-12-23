---
title: Mittag-Leffler teoremi
source: content/N5-complex-analysis/11-entire/04-ent-mittag-leffler.md
source_hash: "aefb4647"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Weierstrass teoreminde sıfırlar önceden verilir. Aynı soru kutuplar için sorulduğunda, verilen kutupları ve verilen esas kısımları olan bir meromorf fonksiyon aranır. Yanıtın biçimi de aynıdır: esas kısımların bir toplamı; seri yakınsasın diye her biri bir polinomla düzeltilir.

## Verilen esas kısımlar

Bir $b$ noktasındaki [[principal-part]], $\sum_{k=1}^{m} c_k (z - b)^{-k}$ biçiminde sonlu bir toplamdır. Bu, $\frac{1}{z - b}$ cinsinden sabit terimsiz bir polinomdur.

::: theorem thm:ent-mittag-leffler (Mittag-Leffler teoremi) {lean="none: the theorem of Mittag-Leffler for meromorphic functions is not in Mathlib; the proof is long"}
$b_1, b_2, \dots$ birbirinden farklı noktalar olsun ve $|b_n| \to \infty$ olsun. Her $n$ için $h_n(z)$, $b_n$ noktasında bir esas kısım olsun. O zaman öyle $q_n$ polinomları vardır ki
$$ f(z) = \sum_{n=1}^{\infty} \big( h_n(z) - q_n(z) \big) $$ {#eq:ent-mittag-leffler}
serisi, $\mathbb{C}$'den $b_n$ noktaları çıkarılarak elde edilen kümede yerel düzgün yakınsar. $f$ fonksiyonu $\mathbb{C}$ üzerinde meromorftur, kutupları $b_n$ noktalarıdır ve $b_n$ noktasındaki esas kısmı $h_n$ olur. Bu kutuplara ve esas kısımlara sahip $\mathbb{C}$ üzerindeki her meromorf fonksiyon, $\varphi$ tam fonksiyon olmak üzere $f + \varphi$ biçimindedir.
:::

::: proof
Bir $b_n$ sıfırsa onun için $q_n = 0$ alın. $b_n \ne 0$ için $h_n$ fonksiyonu $D(0, |b_n|)$ diskinde holomorftur. Bu yüzden $0$ noktasındaki Taylor serisi, daha küçük $|z| \le |b_n|/2$ diskinde düzgün yakınsar (@thm:cif-analytic). $q_n$, bu serinin şu koşulu sağlayan bir kısmi toplamı olsun:
$$ |h_n(z) - q_n(z)| \le 2^{-n} \qquad \text{şu değerler için: } |z| \le |b_n|/2 . $$
$r > 0$ sabitleyin. Yalnızca sonlu sayıda $n$ için $|b_n| < 2r$ olur. Diğer $n$ değerleri için @eq:ent-mittag-leffler serisinin terimleri $D(0, 2r)$ üzerinde holomorftur ve $|z| \le r$ üzerinde $2^{-n}$ ile sınırlıdır. M-testi gereğince toplamları $|z| \le r$ üzerinde düzgün yakınsar ve @thm:cif-weierstrass gereğince $D(0, r)$ üzerinde holomorftur. $|b_n| < 2r$ olan sonlu sayıdaki terim meromorftur ve $h_n - q_n$ fonksiyonunun $b_n$ noktasındaki esas kısmı $h_n$'dir, başka kutbu yoktur. Böylece $D(0, r)$ üzerinde $f$ fonksiyonu, verilen kutuplara ve esas kısımlara sahip meromorf bir fonksiyondur. $r$ keyfî olduğundan bu, $\mathbb{C}$ üzerinde de doğrudur.

$F$ bu türden ikinci bir fonksiyon ise $F - f$ fonksiyonunun her $b_n$ noktasındaki esas kısmı $0$'dır. Dolayısıyla tekil noktaları kaldırılabilirdir ve fonksiyon bir $\varphi$ tam fonksiyonuna genişletilebilir.
:::

Weierstrass teoreminin toplamsal ikizi **Mittag-Leffler teoremi**dir (Mittag-Leffler theorem). $q_n$ polinomları, temel çarpanlardaki üstellerin rolünü oynar. Her $r$ için $\sum_n \sup_{|z| \le r} |h_n(z)| < \infty$ ise düzeltme gerekmez ve $q_n = 0$ işe yarar.

@fig:ent-mittag-leffler içindeki resim, düzeltmelerin gerektiği en basit durumu gösteriyor: her pozitif tam sayıda rezidüsü $1$ olan basit bir kutup. $\sum_{n \ge 1} \frac{1}{z - n}$ toplamı her $z$ için ıraksar, çünkü terimleri $-\frac{1}{n}$'ye yakındır. $\frac{1}{z - n}$ fonksiyonunun $0$ noktasındaki ilk Taylor terimi $-\frac{1}{n}$ sabitidir ve $q_n = -\frac{1}{n}$ ile terimler şöyle olur:
$$ \frac{1}{z - n} + \frac{1}{n} = \frac{z}{n (z - n)} , $$
ve bunlar $n \ge 2r$ için $|z| \le r$ üzerinde en çok $\frac{2r}{n^2}$'dir.

::: figure fig:ent-mittag-leffler {fig=n5-ent-mittag-leffler width=0.84 panels=2}
(a) $-1 < x < 4.6$ için $f(x) = \sum_{n \ge 1} \big( \frac{1}{x - n} + \frac{1}{n} \big)$ fonksiyonu; kutupları $1$, $2$, $3$ ve $4$ noktalarında (kesikli çizgiler) ve $f(0) = 0$. (b) $x = 0.3$ noktasında $N = 1, \dots, 40$ terim için kısmi toplamlar; $\frac{1}{n}$ terimleri olmadan (boş noktalar) ve onlarla birlikte (noktalar). Birinciler $-\log N$ gibi azalır, ikinciler $f(0.3) = -0.643$ değerine yerleşir.
:::

## İki seri

@eq:ent-cotangent içindeki kotanjant bu biçimdedir: kutupları tüm tam sayılardadır ve esas kısımları $\frac{1}{z - n}$'dir:
$$ \pi \cot \pi z = \frac{1}{z} + \sum_{n \ne 0} \Big( \frac{1}{z - n} + \frac{1}{n} \Big) . $$
$n$ ile $-n$ terimlerini gruplamak düzeltmeleri götürür ve yeniden @eq:ent-cotangent sonucunu verir. Kareler düzeltme gerektirmez.

::: example ex:ent-sine-squares (Sinüsün karesinin tersi)
$z \in \mathbb{C} \setminus \mathbb{Z}$ için şu eşitlik geçerlidir:
$$ \frac{\pi^2}{\sin^2 \pi z} = \sum_{n \in \mathbb{Z}} \frac{1}{(z - n)^2} . $$ {#eq:ent-sine-squares}
@prop:ent-cotangent ispatı bunu Bölüm 6'dan aldı. Burada, bu türden serilerin çoğunun hangi fonksiyona eşit olduğunu bulmaya yarayan yöntemle ikinci bir ispat veriyoruz. $g$, sol taraftan sağ tarafın çıkarılmasıyla elde edilen fonksiyon olsun. Sağ taraf, $\sum 1/n^2$ ile karşılaştırma sayesinde $\mathbb{Z}$ dışında yerel düzgün yakınsar.

Önce, $g$ bir tam fonksiyondur. İki tarafın da periyodu $1$'dir. $0$ noktasında @eq:res-cot-series serisi $\pi \cot \pi z = \frac{1}{z} - \frac{\pi^2}{3} z + \cdots$ verir. $\pi \cot \pi z$ fonksiyonunun türevi $-\pi^2/\sin^2 \pi z$ olduğundan sol taraf $\frac{1}{z^2} + \frac{\pi^2}{3} + \cdots$ olur ve esas kısmı $\frac{1}{z^2}$'dir. Sağ tarafın esas kısmı da aynıdır. Periyot sayesinde aynısı her tam sayıda geçerlidir, dolayısıyla $g$ fonksiyonunun bütün tekil noktaları kaldırılabilirdir.

Sonra, $g$ sınırlıdır. $0 \le x \le 1$ olmak üzere $z = x + iy$ olsun. O zaman $|\sin \pi z|^2 = \sin^2 \pi x + \sinh^2 \pi y$ olur, bu yüzden sol taraf $|y| \to \infty$ iken $0$'a yakınsar. $n \ne 0$ için sağ taraftaki $n$ indisli terim en çok $\frac{1}{(|n| - 1)^2 + y^2}$, $n = 0$ için en çok $\frac{1}{y^2}$'dir. Dolayısıyla sağ taraf da $0$'a yakınsar. Böylece $g$, $0 \le x \le 1$ şeridinde $|y| \ge 1$ için sınırlıdır; $|y| \le 1$ olan kompakt kısımda ise süreklilikten sınırlıdır. Periyot sayesinde $g$, $\mathbb{C}$ üzerinde sınırlıdır.

[[liouville-theorem]] gereğince $g$ sabittir ve $y \to \infty$ iken alınan limit sabitin $0$ olduğunu gösterir.
:::

## Tam fonksiyonların oranları

$\mathbb{C}$ üzerindeki bir meromorf fonksiyonun, $\pi \cot \pi z$ gibi, sonsuz sayıda kutbu olabilir. Yine de iki tam fonksiyonun oranıdır.

::: theorem thm:ent-quotient (Meromorf fonksiyonlar tam fonksiyonların oranıdır) {lean="none: rests on thm:ent-weierstrass"}
$f$, $\mathbb{C}$ üzerinde meromorf olsun. O zaman $g$ ve $h$ tam fonksiyon olmak üzere $f = g/h$ yazılır ve $h$, sıfırları tam da $f$'nin kutupları olacak ve mertebeleri aynı olacak biçimde seçilebilir.
:::

::: proof
$f$ fonksiyonunun kutuplarının $\mathbb{C}$ içinde yığılma noktası yoktur, bu yüzden her diskte sonlu sayıdadır ve onları $|b_n| \to \infty$ olacak biçimde $b_n$ diye sıralayabiliriz. @thm:ent-weierstrass gereğince, sıfırları kutupların mertebeleriyle birlikte $b_n$ noktaları olan bir $h$ tam fonksiyonu vardır. O zaman $g = fh$ fonksiyonu $b_n$ noktaları dışında holomorftur. $b_n$ noktasında $f$ fonksiyonunun $k$ mertebeli kutbu, $h$ fonksiyonunun $k$ mertebeli sıfırıyla karşılaşır, dolayısıyla $g$ fonksiyonunun tekil noktası kaldırılabilirdir. Böylece $g$ bir tam fonksiyondur ve $f = g/h$ olur.
:::

Aynısı, tam fonksiyonlar yerine bölge üzerindeki holomorf fonksiyonlarla, herhangi bir bölgede de geçerlidir (@exr:ent-quotient-region). $f = \pi \cot \pi z$ için $h = \sin \pi z$ ve $g = \pi \cos \pi z$ alabiliriz.

::: check chk:ent-mittag-leffler
1. $\mathbb{C}$ üzerinde, her $n \ge 1$ tam sayısında çift katlı bir kutbu ve $\frac{1}{(z - n)^2}$ esas kısmı olan, başka kutbu olmayan bir meromorf fonksiyon verin.
2. $n \ge 1$ için $\frac{1}{z - n}$ terimleri neden düzeltme ister, ama $\frac{1}{(z - n)^2}$ terimleri istemez?
3. $\tan z$ fonksiyonunu tam fonksiyonların oranı olarak yazın ve kutuplarını listeleyin.
:::
