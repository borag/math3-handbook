---
title: Bir özdeğerin koşulu
source: content/C1-numerical-analysis/09-eigenvalue-computation/01-evc-conditioning.md
source_hash: "7fdc55af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümdeki her yöntem, yakındaki bir $A + E$ matrisinin özdeğerlerini hesaplar; burada $\lVert E \rVert$, $u \lVert A \rVert$ değerinin makul bir katıdır. Bu yüzden ilk soru şudur: $A + E$ matrisinin özdeğerleri, $A$ matrisinin özdeğerlerinden en çok ne kadar uzak olabilir? A2 bir cevap verdi. Bauer ve Fike teoremine (@prop:man-bauer-fike) göre, $A = V \Lambda V^{-1}$ ise $A + E$ matrisinin her özdeğeri, $A$ matrisinin bir özdeğerine en çok $\kappa_2(V) \lVert E \rVert_2$ uzaklıktadır. Bu sınır bütün özdeğerleri aynı biçimde ele alır ve tam bir özvektör kümesi gerektirir. Şimdi özdeğerlere tek tek bakacağız.

## Koşul sayısı

$A$ matrisinin $\lambda$ özdeğeri için bir [sol özvektör]{.idx}, $y^{*} A = \lambda y^{*}$ koşulunu sağlayan sıfırdan farklı bir $y$ vektörüdür; yani $A^{*}$ matrisinin $\bar\lambda$ için bir özvektörüdür. Bir özdeğer, karakteristik polinomun basit bir kökü ise [basit]{.idx} özdeğerdir.

::: definition def:evc-eigenvalue-condition (Bir özdeğerin koşul sayısı)
$\lambda$, $A$ matrisinin basit bir özdeğeri olsun; sağ özvektörü $x$, sol özvektörü $y$ olsun. Bu durumda $\lambda$ için **özdeğerin koşul sayısı** (condition number of an eigenvalue) şu sayıdır:
$$ \kappa(\lambda) = \frac{\lVert y \rVert_2 \, \lVert x \rVert_2}{\lvert y^{*} x \rvert} . $$ {#eq:evc-condition}
:::

::: lean def:evc-eigenvalue-condition
:::

$x$ ya da $y$ ölçeklendirildiğinde bu sayı değişmez ve Cauchy-Schwarz eşitsizliğine göre $\kappa(\lambda) \ge 1$ olur. Payda sıfır olamaz. $\lambda$ basit olduğundan $\mathbb{C}^{n}$, $x$ vektörünün doğrusu ile $A - \lambda I$ matrisinin görüntü kümesinin direkt toplamıdır. $y^{*}(A - \lambda I) = 0$ olduğundan $y^{*}$ satırı bu görüntü kümesinde sıfırdır. Bir de $y^{*} x = 0$ olsaydı $y^{*}$, $\mathbb{C}^{n}$ uzayının tamamında sıfır olurdu ve $y = 0$ çıkardı.

Örnek: $A = \begin{pmatrix} 1 & a \\ 0 & 2 \end{pmatrix}$ ve $\lambda = 1$ için $x = (1, 0)$ ve $y = (1, -a)$ olur. Böylece $y^{*} x = 1$ ve $\kappa(1) = \sqrt{1 + a^{2}}$ bulunur. $a = 50$ için 1 özdeğerinin duyarlılığı, elemanlarınkinin yaklaşık 50 katıdır.

::: proposition prop:evc-condition-first-order (Bir özdeğerin birinci mertebeden değişimi) {lean="none: the proof needs the implicit function theorem for a simple root of the characteristic polynomial, and it is long"}
$\lambda$, $A$ matrisinin basit bir özdeğeri olsun; sağ ve sol özvektörleri $x$ ve $y$ olsun. $E$ de bir matris olsun. Küçük $\lvert t \rvert$ için $A + tE$ matrisinin, $t$'ye pürüzsüz biçimde bağlı bir $\lambda(t)$ özdeğeri vardır ve $\lambda(0) = \lambda$ olmak üzere
$$ \lambda'(0) = \frac{y^{*} E x}{y^{*} x} , \qquad \lvert \lambda(t) - \lambda \rvert \le \kappa(\lambda) \, \lVert E \rVert_2 \, \lvert t \rvert + O(t^{2}) . $$ {#eq:evc-first-order}
:::

::: proof
$p(t, z) = \det(A + tE - zI)$ karakteristik polinomu $t$ ve $z$ değişkenlerinin bir polinomudur. $\lambda$ basit bir kök olduğundan $(0, \lambda)$ noktasında $\partial p / \partial z \ne 0$ olur. Kapalı fonksiyon teoremine göre $p(t, \lambda(t)) = 0$ ve $\lambda(0) = \lambda$ koşullarını sağlayan pürüzsüz bir $\lambda(t)$ vardır. $A + tE - \lambda(t) I$ matrisinin rankı $t = 0$ yakınında $n - 1$'dir. Bu yüzden ek matrisinin bir sütunu, ölçeklendirmeden sonra $x(0) = x$ olan pürüzsüz bir $x(t)$ özvektörüdür. $(A + tE) x(t) = \lambda(t) x(t)$ eşitliğinin $t = 0$ noktasında türevini alalım:
$$ E x + A x'(0) = \lambda'(0) x + \lambda x'(0) . $$
Soldan $y^{*}$ ile çarpalım. $y^{*} A x'(0)$ ve $\lambda y^{*} x'(0)$ terimleri eşittir, bu yüzden $y^{*} E x = \lambda'(0) \, y^{*} x$ olur. Son olarak $\lvert y^{*} E x \rvert \le \lVert y \rVert_2 \lVert E \rVert_2 \lVert x \rVert_2$ olur ve Taylor formülü sınırı verir.
:::

Sınıra birinci mertebede ulaşılır: $E = y x^{*} / (\lVert y \rVert_2 \lVert x \rVert_2)$ için $\lVert E \rVert_2 = 1$ ve $\lvert y^{*} E x \rvert = \lVert y \rVert_2 \lVert x \rVert_2$ buluruz. Kayan noktada $\lVert E \rVert_2 \approx u \lVert A \rVert_2$ olur. Bu yüzden geriye doğru kararlı bir yöntem $\lambda$ değerini yaklaşık $\kappa(\lambda) \, u \lVert A \rVert_2$ hatayla hesaplar. @fig:evc-opening içindeki üçgen matris için koşul sayıları $2 \cdot 10^{6}$ ile $2.7 \cdot 10^{7}$ arasındadır ve gözlenen kaymalar sınırın yaklaşık $0.6$ katıdır.

## Normal matrisler

[[normal-operator|Normal]] bir matris için özvektörler ortonormal seçilebilir. O zaman $\lambda$ özdeğerinin sol özvektörü sağ özvektörüyle aynıdır: $A^{*} x = \bar\lambda x$. Böylece $y = x$ olur ve her basit özdeğer için $\kappa(\lambda) = 1$ bulunur. $V$ üniter olduğundan bu, Bauer ve Fike teoremiyle uyumludur. Hermitsel matrisler için yalnızca birinci mertebeden değil, kesin bir sonuç vardır: Weyl sonucuna göre (@cor:man-weyl) her $k$ için $\lvert \lambda_k(A + E) - \lambda_k(A) \rvert \le \lVert E \rVert_2$ olur ve katlı özdeğerler de daha kötü değildir. Simetrik matrislerin özdeğerleri her zaman iyi koşulludur ve bölümün büyük kısmı bunu kullanır.

## Jordan blokları

Tam bir özvektör kümesi olmayan katlı bir özdeğer çok daha kötü davranır. A2, $J_n(0)$ [[jordan-block|Jordan bloğunun]] $(n, 1)$ köşesine konan $\varepsilon$ değerinin özdeğeri $\varepsilon^{1/n} e^{2\pi i k/n}$ biçimindeki $n$ noktaya kaydırdığını gösterdi (@prop:jor-perturbation). $n = 6$ ve $\varepsilon = 10^{-6}$ için bu, $0.1$ büyüklüğünde bir kaymadır. Sonraki önerme, hiçbir küçük değişimin bundan daha kötüsünü yapamayacağını gösterir.

::: proposition prop:evc-jordan-perturbation (Herhangi bir küçük değişim altında bir Jordan bloğu) {lean="none: the proof needs a bound of the determinant of a perturbed Jordan block, and it is long"}
$J = J_n(\lambda)$ bir Jordan bloğu olsun ve $\lVert E \rVert_2 = \varepsilon \le 1/n$ olsun. O zaman $J + E$ matrisinin her $\mu$ özdeğeri $\lvert \mu - \lambda \rvert \le (n \varepsilon)^{1/n}$ koşulunu sağlar.
:::

::: proof
$J = \lambda I + N$ yazalım. Burada $N$, köşegenin üstünde birler bulunan kaydırma matrisidir; yani $N^{n} = 0$ ve $k < n$ için $\lVert N^{k} \rVert_2 = 1$ olur. $\delta = \lvert \mu - \lambda \rvert > 0$ olsun. O zaman $J - \mu I = -(\mu - \lambda)(I - N/(\mu - \lambda))$ olur ve sonlu geometrik seri şunu verir:
$$ (J - \mu I)^{-1} = -\sum_{k = 0}^{n - 1} \frac{N^{k}}{(\mu - \lambda)^{k + 1}} , \qquad \lVert (J - \mu I)^{-1} \rVert_2 \le \sum_{k = 1}^{n} \delta^{-k} . $$
$J + E - \mu I = (J - \mu I)(I + (J - \mu I)^{-1} E)$ matrisi tekil olduğundan $\lVert (J - \mu I)^{-1} E \rVert_2 \ge 1$ olur. $\delta > 1$ ise toplam en çok $n/\delta$ olur, bu yüzden $1 \le n\varepsilon/\delta < n \varepsilon \le 1$ çıkar ve bu bir çelişkidir. Demek ki $\delta \le 1$ olur, toplam en çok $n \delta^{-n}$ olur ve $1 \le n \delta^{-n} \varepsilon$ elde edilir.
:::

@fig:evc-jordan içindeki resim, köşedeki değişimi aynı büyüklükteki rastgele değişimlerle karşılaştırır. Rastgele değişimler köşeye daha az ağırlık verir ve özdeğerleri biraz daha az kaydırır, ama $\varepsilon^{1/n}$ büyüklüğü aynıdır.

::: figure fig:evc-jordan {fig=c1-evc-jordan width=0.5}
$\lVert E \rVert_2 = 10^{-6}$ olmak üzere $J_6(0) + E$ matrisinin özdeğerleri. Vurgulu: $E = 10^{-6} e_6 e_1^{\mathsf T}$, yarıçapı $\varepsilon^{1/6} = 0.1$ olan çember üzerindeki altı nokta. Gri: 30 rastgele $E$.
:::

@fig:evc-opening içindeki üçgen matris gibi, bir Jordan bloğuna yakın olan bir matrisin özdeğerleri basittir ama koşul sayıları çok büyüktür. O zaman birinci mertebeden sınır yalnızca çok küçük değişimler için geçerlidir ve bunların ötesinde @prop:evc-jordan-perturbation önermesindeki davranış baskın çıkar.

::: pitfall pit:evc-small-residual
Küçük bir artık, özdeğerin doğru hesaplandığı anlamına gelmez. $\lVert x \rVert_2 = 1$ olmak üzere $\lVert A x - \mu x \rVert_2 = r$ ise $\mu$, $A - r_{\mathrm{vec}} x^{*}$ matrisinin kesin bir özdeğeridir. Burada $r_{\mathrm{vec}} = A x - \mu x$ olup bu, normu $r$ olan bir değişimdir. $\mu$ değerindeki hata yine de $\kappa(\lambda) r$ olabilir. Artık, yalnızca normal matrislerde hata için bir sınırdır.
:::

::: check chk:evc-conditioning
1. $\begin{pmatrix} 1 & 10 \\ 0 & 1.1 \end{pmatrix}$ matrisinin iki özdeğeri için $\kappa(\lambda)$ değerini bulun.
2. Gerçek bir simetrik matrisin her basit özdeğeri için neden $\kappa(\lambda) = 1$ olur?
3. $J_4(0)$ matrisine $10^{-12}$ büyüklüğünde bir değişim uygulanıyor. Özdeğeri en çok ne kadar kayabilir?
:::
