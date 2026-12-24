---
title: Büyük kümeler uzayı doldurur
source: content/P8-high-dimensional-probability/03-concentration/02-cms-function.md
source_hash: "d19a5e8d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^{1000}$ içindeki kürenin $\{ \xi_1 \le 0 \}$ yarısının ölçüsü $\frac12$'dir. @prop:cms-cap gereğince $\xi_1 \le \frac1{10}$ koşulunu sağlayan noktaların ölçüsü $0.99$'dan fazladır. Demek ki bu yarı ve ona yakın noktalar neredeyse her şeydir. Ölçünün yarısını taşıyan bütün kümelerin bu özelliği var mıdır?

::: definition def:cms-concentration-function (Yoğunlaşma fonksiyonu) {lean="none: a new definition of the handbook, not in Mathlib"}
$(T, d)$ bir metrik uzay, $\mu$ de onun Borel kümeleri üzerinde bir olasılık ölçüsü olsun. Boş olmayan bir $A \subseteq T$ kümesinin açık $t$-komşuluğu $A_t = \{ x \in T : d(x, A) < t \}$ kümesidir. $(T, d, \mu)$ için **yoğunlaşma fonksiyonu** (concentration function) şudur:
$$ \alpha(t) = \sup \big\{ 1 - \mu(A_t) : A \subseteq T \text{ bir Borel kümesi ve } \mu(A) \ge \tfrac12 \big\} \qquad (t > 0) . $$ {#eq:cms-alpha}
:::

Demek ki ölçünün en az yarısını taşıyan bir kümenin $t$-komşuluğunun dışında en çok $\alpha(t)$ kadar ölçü vardır. $\alpha$ fonksiyonu artmaz ve en çok $\frac12$'dir. @fig:cms-function, Gauss ölçüsüyle donatılmış düzlemde bir kümeyi ve iki komşuluğunu gösteriyor.

::: figure fig:cms-function {fig=p8-cms-function width=0.62}
Düzlemde $\gamma^2(A) = 0.50$ olan bir $A$ kümesi (koyu) ve $A_{1/2}$ ile $A_1$ komşulukları. Komşulukların ölçüleri $0.83$ ve $0.95$'tir. Dağılımı $\gamma^2$ olan $400$ nokta çizdik; resmin dışında kalanlar gösterilmemiştir.
:::

Bu bölümün uzayları aileler hâlinde gelir: her $n$ boyutu için bir uzay vardır. $\alpha(t)$, iki tipik nokta arasındaki uzaklığın yanında küçük kalan bir $t$ için bile $0$'a yakınsa **ölçü yoğunlaşması**ndan (concentration of measure) söz ederiz. Kürede iki tipik nokta arasındaki uzaklık $\sqrt2$'ye yakındır ve $\alpha(t) \le 2e^{-cnt^2}$ olduğunu bulacağız. Gauss uzayında tipik uzaklık $\sqrt{2n}$'ye yakındır ve $n$'ye bağlı olmayan bir $c$ ile $\alpha(t) \le 2e^{-ct^2}$ olduğunu bulacağız.

## Kümelerden fonksiyonlara ve geriye

Yoğunlaşmanın kullanışlı biçimi fonksiyonlar hakkındadır. $f$'nin $\mu$ altındaki bir [[median|ortanca]]sı için $Mf$ yazarız; yani $\mu(f \le Mf) \ge \frac12$ ve $\mu(f \ge Mf) \ge \frac12$ olur.

::: proposition prop:cms-equivalence (Kümeler ve Lipschitz fonksiyonları) {lean="none: a new tie, planned for this chapter"}
$\alpha$, $(T, d, \mu)$ uzayının yoğunlaşma fonksiyonu olsun ve $t > 0$ olsun.

1. Her $1$-Lipschitz $f : T \to \mathbb{R}$ fonksiyonu ve $f$'nin her $Mf$ ortancası için şunlar geçerlidir:
$$ \mu(f \ge Mf + t) \le \alpha(t) , \qquad \mu(f \le Mf - t) \le \alpha(t) , \qquad \mu(\lvert f - Mf \rvert \ge t) \le 2\alpha(t) . $$ {#eq:cms-median-tail}
2. $\beta \ge 0$ sayısı, her $1$-Lipschitz $f$ ve $f$'nin her $Mf$ ortancası için $\mu(f \ge Mf + t) \le \beta$ koşulunu sağlayan bir sayı olsun. O zaman $\alpha(t) \le \beta$ olur.
:::

Bir $f$ fonksiyonu için $\{ f \le Mf \}$ kümesini, bir $A$ kümesi için de $A$'ya uzaklığı kullanırız.

::: proof
1. $A = \{ f \le Mf \}$ kümesinin ölçüsü en az $\frac12$'dir. $x \in A_t$ ise $d(x, y) < t$ olan bir $y \in A$ vardır, bu yüzden $f(x) \le f(y) + d(x, y) < Mf + t$ olur. Demek ki $\{ f \ge Mf + t \}$ ve $A_t$ ayrıktır. $-f$ fonksiyonunun bir ortancası $-Mf$'dir ve bu, alt kuyruğu verir. İki yanlı küme bu ikisinin birleşimidir. @exr:cms-sets-functions ayrıntıları ve bir $L$-Lipschitz fonksiyon için olan durumu sorar.

2. $\mu(A) \ge \frac12$ olsun. $f(x) = d(x, A)$ fonksiyonu $1$-Lipschitz'dir, çünkü her $a \in A$ için $d(x, a) \le d(x, y) + d(y, a)$ olur. Bu fonksiyon $A$ üzerinde $0$'dır ve hiçbir yerde negatif değildir, bu yüzden $0$ bir ortancadır. $\{ f \ge t \}$ kümesi $A_t$'nin tümleyenidir. Demek ki $1 - \mu(A_t) = \mu(f \ge 0 + t) \le \beta$ olur. $A$ üzerinden supremum alın.
:::

Demek ki $\alpha(t)$, $\mu(f \ge Mf + t)$ değerlerinin $1$-Lipschitz $f$ fonksiyonları ve onların ortancaları üzerinden supremumudur.

## Ortancanın yerine ortalama

Ortanca kümelere uygundur, ama üstel momentlerle yapılan ispatlar ortalamayı verir. İkisini birbirinin yerine koyabiliriz ve üstte yalnızca sabit bir çarpan kaybederiz.

::: lemma lem:cms-median-mean (Ortanca ve ortalama) {lean="none: a new tie, planned for this chapter"}
$Y$ bir rastgele değişken ve $K > 0$ olsun.

1. Bir $m \in \mathbb{R}$ ve bütün $t \ge 0$ değerleri için $\mathbb{P}(\lvert Y - m \rvert \ge t) \le 2e^{-t^2/K^2}$ olduğunu varsayalım. O zaman $Y$ integrallenebilirdir, $\lvert \mathbb{E} Y - m \rvert \le \sqrt\pi \, K$ olur ve bütün $t \ge 0$ değerleri için $\mathbb{P}(\lvert Y - \mathbb{E} Y \rvert \ge t) \le 2e^{-t^2/(12K^2)}$ olur.
2. $Y$'nin integrallenebilir olduğunu ve bütün $t \ge 0$ değerleri için $\mathbb{P}(\lvert Y - \mathbb{E} Y \rvert \ge t) \le 2e^{-t^2/K^2}$ olduğunu varsayalım. O zaman $Y$'nin her $m$ ortancası için $\lvert m - \mathbb{E} Y \rvert \le K \sqrt{\log 4}$ olur ve bütün $t \ge 0$ değerleri için $\mathbb{P}(\lvert Y - m \rvert \ge t) \le 2e^{-t^2/(10K^2)}$ olur.
:::

Varsayımlar bir $\psi_2$ normunu sınırlar ve üçgen eşitsizliği merkezi kaydırır. Adımlar @exr:cms-median-mean alıştırmasındadır.

::: check chk:cms-function
1. Aralarındaki uzaklık $1$ olan iki noktadan oluşan ve her noktanın ölçüsü $\frac12$ olan uzay için $\alpha(t)$'yi hesaplayın.
2. $f$, $L > 0$ olmak üzere $L$-Lipschitz olsun. $\mu(f \ge Mf + t)$ için hangi sınırı elde edersiniz?
3. Önermenin 1. maddesi sabit bir fonksiyon için ne söyler?
:::
