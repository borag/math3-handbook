---
title: Alt Gauss artışlı süreçler
source: content/P8-high-dimensional-probability/10-chaining/02-chn-increments.md
source_hash: "064232c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:chn-dyadic içinde Gauss dağılımı yalnızca artışların kuyrukları için kullanıldı. Bu yüzden yalnızca bu kuyrukları isteriz, başka hiçbir şey istemeyiz.

::: definition def:chn-process (Alt Gauss artışlı süreç) {lean="none: Mathlib has no Orlicz norm"}
$T$, üzerinde bir $d$ uzaklığı olan boş olmayan bir küme ve $K > 0$ olsun. Rastgele değişkenlerden oluşan bir $(X_t)_{t \in T}$ ailesine, aşağıdaki koşul sağlanıyorsa, $d$ için $K$ sabitiyle **alt Gauss artışlı süreç** (process with sub-Gaussian increments) denir:
$$ \lVert X_s - X_t \rVert_{\psi_2} \le K \, d(s, t) \qquad (s, t \in T) . $$ {#eq:chn-increments}
Her $X_t$ integrallenebilirse ve $\mathbb{E} X_t = 0$ ise süreç *merkezlenmiş*tir.
:::

$d(s, t) = 0$ ise hemen hemen kesin olarak $X_s = X_t$ olur.

Süreç merkezlenmiş olsun ve uzaklıkları en çok $r$ olan $M$ tane $(s_i, t_i)$ ikilisini ele alalım. Bunlara uzunluğu en çok $r$ olan *bağlantılar* deriz. @thm:sgv-equivalence gereğince bütün $\lambda$ için $\mathbb{E} e^{\lambda(X_{s_i} - X_{t_i})} \le e^{K^2 r^2 \lambda^2}$ olur ve $\sigma = \sqrt2 \, K r$ ile @prop:sgv-maximum şunu verir:
$$ \mathbb{E} \max_{i \le M} ( X_{s_i} - X_{t_i} ) \le 2 K r \sqrt{\log M} . $$ {#eq:chn-links}
Birçok süreç, bir Gauss değişkeni için en iyi sabiti taşıyan daha keskin bir sınırı sağlar:
$$ \mathbb{E} e^{\lambda (X_s - X_t)} \le e^{\lambda^2 d(s, t)^2/2} \qquad (\lambda \in \mathbb{R}) . $$ {#eq:chn-exponential}
O zaman @eq:chn-increments, $K = \sqrt{8/3}$ ile geçerlidir ($K$ yerine $d/\sqrt2$ alınarak @thm:sgv-equivalence) ve @eq:chn-links eşitsizliğinin sağ tarafı $\sqrt2 \, r \sqrt{\log M}$ olur. Demek ki aşağıda @eq:chn-links eşitsizliğinden gelen her sınırda $2K$ çarpanının yerine $\sqrt2$ konabilir.

## Dört örnek

::: example ex:chn-processes (Böyle süreçler nereden gelir)
*Gauss süreçleri.* Merkezlenmiş bir Gauss süreci ve onun kanonik metriği $d$ için $X_s - X_t$ değişkeni, varyansı $d(s, t)^2$ olan bir Gauss değişkenidir ve @eq:chn-exponential bir eşitliktir. $[0, 1]$ üzerindeki Brown hareketi için $d(s, t) = \sqrt{\lvert s - t \rvert}$ olur.

*İşaret toplamları.* $T \subset \mathbb{R}^n$ ve bağımsız rastgele işaretlerle $X_t = \sum_{i=1}^n \varepsilon_i t_i$ olsun. $\cosh u \le e^{u^2/2}$ olduğundan şu elde edilir:
$$ \mathbb{E} e^{\lambda(X_s - X_t)} = \prod_{i=1}^n \cosh(\lambda (s_i - t_i)) \le e^{\lambda^2 \lvert s - t \rvert^2/2} . $$
Demek ki @eq:chn-exponential, $\langle g, t \rangle$ süreci için olduğu gibi, Öklid uzaklığıyla geçerlidir.

*Ampirik süreçler.* $\mathcal{F}$, sınırlı ölçülebilir fonksiyonların bir sınıfı olsun ve $P_N$, dağılımı $P$ olan bir $\xi_1, \ldots, \xi_N$ örnekleminin ampirik ölçüsü olsun. $X_f = \sqrt N ( P_N f - Pf )$ diyelim. $f(\xi_i) - h(\xi_i)$ değişkeni, değerlerini uzunluğu $2 \lVert f - h \rVert_\infty$ olan bir aralıkta alır. Hoeffding lemması (@lem:lln-hoeffding-lemma) gereğince şu geçerlidir:
$$ \mathbb{E} e^{\lambda(X_f - X_h)} \le \exp\Big( N \cdot \frac{\lambda^2}{N} \cdot \frac{4 \lVert f - h \rVert_\infty^2}{8} \Big) = e^{\lambda^2 \lVert f - h \rVert_\infty^2/2} . $$
Demek ki @eq:chn-exponential, $d(f, h) = \lVert f - h \rVert_\infty$ ile geçerlidir.

*Rastgele matrisler.* $A$, elemanları bağımsız, ortalamaları $0$ ve $\lVert A_{ij} \rVert_{\psi_2} \le K$ olan bir $m \times n$ matris olsun. $x \in S^{n-1}$ ve $y \in S^{m-1}$ için $X_{x,y} = \langle Ax, y \rangle = \sum_{i,j} A_{ij} y_i x_j$ diyelim. Bu sürecin supremumu $\lVert A \rVert$ operatör normudur. @prop:sgv-sum gereğince şu geçerlidir:
$$ \lVert X_{x,y} - X_{x',y'} \rVert_{\psi_2} \le \frac{4K}{\sqrt3} \Big( \sum_{i,j} (y_i x_j - y_i' x_j')^2 \Big)^{1/2} \le \frac{4K}{\sqrt3} \big( \lvert x - x' \rvert + \lvert y - y' \rvert \big) , $$
çünkü $y_i x_j - y_i' x_j' = y_i (x_j - x_j') + (y_i - y_i') x_j'$ olur ve vektörlerin uzunluğu $1$'dir.
:::

## Sayılamaz çoklukta değişkenin supremumu

Sonsuz bir $T$ için Kısım 8.1'deki kuralı kullanırız: merkezlenmiş bir süreç için
$$ \mathbb{E} \sup_{t \in T} X_t = \sup \big\{ \mathbb{E} \max_{t \in F} X_t : F \subseteq T \text{ sonlu ve boş değil} \big\} \in [0, \infty] . $$ {#eq:chn-sup-finite}
Bu, yolların supremumunun beklenen değeri midir? Her zaman değil.

::: example ex:chn-bad-version (Rastgele bir anda sıçrayan bir süreç)
$U$, $[0, 1]$ üzerinde düzgün dağılımlı olsun. $t \in [0, 1]$ için $X_t = 0$ olsun; $U = t$ ise $Y_t = 1$, değilse $Y_t = 0$ olsun. Her sabit $t$ için hemen hemen kesin olarak $Y_t = X_t$ olur. Bu yüzden her iki süreç de @eq:chn-increments koşulunu her $K$ ile sağlar ve @eq:chn-sup-finite ile verilen sayı her ikisi için de $0$'dır. Ama her $\omega$ için $\sup_t Y_t = 1$ olur.
:::

$(X_t)$'nin bir *versiyonu*, aynı olasılık uzayı üzerinde, her $t$ için hemen hemen kesin olarak $\tilde X_t = X_t$ olan bir $(\tilde X_t)$ sürecidir. Yolları sayılabilir çoklukta nokta tarafından belirlenen bir versiyona ihtiyacımız var. $D$, $T$'nin sayılabilir yoğun bir alt kümesi olsun. Her $\omega$ ve her $t \in T$ için $s_k \to t$ ve $\tilde X_{s_k}(\omega) \to \tilde X_t(\omega)$ olacak şekilde $s_k \in D$ noktaları varsa, $(\tilde X_t)$ sürecine ayırıcı kümesi $D$ olan bir **ayrılabilir süreç** (separable process) denir. O zaman her $\omega$ için şu geçerlidir:
$$ \sup_{t \in T} \tilde X_t = \sup_{t \in D} \tilde X_t , $$ {#eq:chn-separable-sup}
ve sağ taraf bir rastgele değişkendir. Örnekteki $(Y_t)$ süreci ayrılabilir değildir, çünkü $U \notin D$ olan bütün $\omega$ için $D$ üzerinde $Y_t = 0$ olur.

::: proposition prop:chn-separable (Ayrılabilir versiyonlar) {lean="none: Mathlib has no separable version of a process"}
$T$'nin sayılabilir yoğun bir $D$ alt kümesi olsun ve $(X_t)_{t \in T}$ olasılıkta sürekli olsun: $s_k \to t$ ise olasılıkta $X_{s_k} \to X_t$. O zaman değerleri $[-\infty, \infty]$ içinde olan ve $D$ ayırıcı kümesiyle ayrılabilir olan bir $(\tilde X_t)$ versiyonu vardır. Süreç merkezlenmiş ve alt Gauss artışlı ise $\mathbb{E} \sup_{t \in T} \tilde X_t$, @eq:chn-sup-finite içindeki sayıdır.
:::

Alt Gauss artışlı bir süreç olasılıkta süreklidir, çünkü $\mathbb{P}(\lvert X_s - X_t \rvert \ge u) \le 2 e^{-u^2/(K d(s,t))^2}$ olur. İspatın fikri şudur: hemen hemen kesin olarak $X_t$, $s_k \in D$ olan $X_{s_k}$ değerlerinin bir limitidir. Böyle olmadığı yerde $X_t$'nin yerine böyle bir limit koyarız; bu limit sonsuz olabilir (@exr:chn-separable).

Bundan sonra $\sup_{t \in T} X_t$, ayrılabilir bir versiyonun supremumu ya da $D$ üzerindeki supremum demektir; bu ikisi aynıdır. $\langle g, t \rangle$ için ve $T \subset \mathbb{R}^n$ olan işaret toplamları için bu, alışılmış supremumdur, çünkü bu yollar süreklidir.

::: check chk:chn-increments
1. Standart bir Gauss değişkeni $g$ olmak üzere, $t \in \mathbb{R}$ için $X_t = t g$ olsun. @eq:chn-exponential, $\mathbb{R}$ üzerindeki hangi uzaklık için bir eşitliktir?
2. $\mathcal{F}$ sınıfı $f$ ve $f + 1$ fonksiyonlarını içeriyor. Ampirik süreç için $X_{f+1} - X_f$ nedir? Bu, $\lVert f - h \rVert_\infty$ uzaklığı hakkında ne söyler?
3. @ex:chn-bad-version içinde, sayılabilir yoğun bir $D$ kümesi için $\mathbb{E} \sup_{t \in D} Y_t$ değerini bulun.
:::
