---
title: Normal akımlar
source: content/N20-geometric-measure-theory/08-currents/05-curr-normal.md
source_hash: "da198d82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu kütleli bir akım, tek bir noktadaki tek bir vektör kadar kaba olabilir. Sınırın da kütlesi sonluysa bu kabalığın büyük bölümü dışlanır.

::: definition def:curr-normal (Normal akım)
$T \in \mathcal{D}_m(U)$ akımı $\mathbf{M}(T) + \mathbf{M}(\partial T) < \infty$ koşulunu sağlıyorsa bu akıma **normal akım** (normal current) denir. $U$ içinde kompakt kapanışı olan her açık $V$ için $\mathbf{M}_V(T) + \mathbf{M}_V(\partial T) < \infty$ ise akıma *yerel normal* denir.
:::

Bazı kitaplar kompakt destek de ister. Sınırı olan, kompakt ve yönlendirilmiş bir yüzey bir normal akım verir. Yayılmış bir kütle de öyle.

::: example ex:curr-spread (Bir kareden geçen akış)
$\mathbb{R}^2$ üzerinde $\omega = \omega_1 \, dx + \omega_2 \, dy$ için $T(\omega) = \int_{[0, 1]^2} \omega_1 \, dx \, dy$ olsun. O zaman $\vec{T} = e_1$ olur, $\lVert T \rVert$ ölçüsü kare üzerindeki Lebesgue ölçüsüdür ve $\mathbf{M}(T) = 1$ olur. Sınır şudur:
$$ \partial T(f) = \int_{[0, 1]^2} \frac{\partial f}{\partial x} \, dx \, dy = \int_0^1 f(1, y) \, dy - \int_0^1 f(0, y) \, dy , $$
dolayısıyla $\mathbf{M}(\partial T) = 2$ olur. Bu akım, yatay $[\![(0, y), (1, y)]\!]$ doğru parçalarının ortalamasıdır. Hiçbir eğri onu taşımaz.
:::

## En yüksek boyut

::: theorem thm:curr-top-dimension (En yüksek boyutlu normal akımlar) {lean="none: Mathlib has no currents and no functions of bounded variation of several variables"}
$T \in \mathcal{D}_n(U)$ yerel normal olsun. O zaman $T = [\![U]\!] \llcorner u$ olacak şekilde yalnız bir $u \in L^1_{\mathrm{loc}}(U)$ vardır. Bu fonksiyon yerel sınırlı değişimlidir, $\lVert T \rVert$ ölçüsü $|u|$ ile Lebesgue ölçüsünün çarpımıdır ve $\lVert \partial T \rVert = |Du|$ olur. Akım ancak ve ancak $u \in BV(U)$ ise normaldir.
:::

::: proof
*Bir ölçü.* $\Lambda_n \mathbb{R}^n$ uzayı bir doğrudur. @prop:curr-finite-mass gereğince $T(\varphi \, dx^1 \wedge \dots \wedge dx^n) = \int \varphi \, d\mu$ olacak şekilde işaretli bir $\mu$ Radon ölçüsü vardır ve $|\mu| = \lVert T \rVert$ olur. @eq:curr-field-form gereğince $\partial T(\omega_X) = \int \operatorname{div} X \, d\mu$ ve $\sup \lVert \omega_X \rVert = \sup |X|$ olur. Her $(n-1)$-form bir $\omega_X$'tir, dolayısıyla açık $V$ için şu geçerlidir:
$$ \mathbf{M}_V(\partial T) = \sup \Big\{ \int \operatorname{div} X \, d\mu : X \in C_c^\infty(V; \mathbb{R}^n), \ |X| \le 1 \Big\} . $$ {#eq:curr-boundary-variation}

*Ölçü bir fonksiyondur.* $W$ açık ve $V$ içinde kompakt kapanışlı olsun, $V$'nin de $U$ içinde kompakt kapanışı olsun. Küçük $\varepsilon$ için, çift bir $\rho_\varepsilon$ yumuşatıcısıyla, $W$ üzerinde $u_\varepsilon(x) = \int \rho_\varepsilon(x - y) \, d\mu(y)$ olsun. Bu fonksiyon pürüzsüzdür ve $\int_W |u_\varepsilon| \, dx \le |\mu|(V)$ olur. $|X| \le 1$ koşulunu sağlayan $X \in C_c^\infty(W; \mathbb{R}^n)$ için $X * \rho_\varepsilon$ alanının desteği $V$ içindedir ve uzunluğu en çok $1$'dir, dolayısıyla şu geçerlidir:
$$ \int_W u_\varepsilon \operatorname{div} X \, dx = \int \operatorname{div} (X * \rho_\varepsilon) \, d\mu \le \mathbf{M}_V(\partial T) . $$
Demek ki $u_\varepsilon$ fonksiyonları $L^1(W)$ içinde sınırlıdır ve $|Du_\varepsilon|(W)$ değişimleri de sınırlıdır. @thm:fper-compactness gereğince bir $\varepsilon_j \to 0$ dizisi için $L^1_{\mathrm{loc}}(W)$ içinde $u_{\varepsilon_j} \to u$ olur. $\varphi \in C_c^\infty(W)$ için $\int u_\varepsilon \varphi \, dx = \int \varphi * \rho_\varepsilon \, d\mu \to \int \varphi \, d\mu$ olur. Dolayısıyla $\mu$'nün $W$ üzerindeki yoğunluğu $u$'dur. İki $W$ kümesi üzerindeki yoğunluklar ortak kısımda hemen her yerde aynıdır, böylece bir $u \in L^1_{\mathrm{loc}}(U)$ fonksiyonu elde ederiz.

*Sınır.* Şimdi @eq:curr-boundary-variation eşitliğindeki supremumun içinde $\int_V u \operatorname{div} X \, dx$ vardır. Bu, $|Du|(V)$'nin tanımıdır. $\lVert \partial T \rVert$ ve $|Du|$ Radon ölçüleri açık kümelerde aynı değeri alır, dolayısıyla eşittir. Son iddia $\mathbf{M}(T) = \int_U |u| \, dx$ ve $\mathbf{M}(\partial T) = |Du|(U)$ demektir.
:::

Demek ki $\partial([\![U]\!] \llcorner u)$, $u$'nun formlar dilindeki türevidir. $u = \mathbf{1}_E$ için bunun $V$ içindeki kütlesi, $E$'nin $V$ içindeki çevresidir. Sınır $0$ ise fonksiyonun türevi $0$'dır.

::: corollary cor:curr-constancy (Sabitlik teoremi) {lean="none: Mathlib has no currents"}
$U$ bağlantılı olsun ve $T \in \mathcal{D}_n(U)$ için $\partial T = 0$ olsun. O zaman bir $c$ gerçek sayısı için $T = c \, [\![U]\!]$ olur. Kütlenin sonlu olduğu varsayılmaz.
:::

Bu sonuca **sabitlik teoremi** (constancy theorem) denir.

::: proof
$\varphi \in C_c^\infty(U)$ için $\Phi(\varphi) = T(\varphi \, dx^1 \wedge \dots \wedge dx^n)$ olsun. $X = \varphi e_i$ için @eq:curr-field-form şunu verir: $\Phi(\partial_i \varphi) = \partial T(\omega_X) = 0$. Önce $\Phi$'nin, kenarları eksenlere paralel olan açık bir $Q \subset U$ küpü üzerinde sabit olduğunu gösterelim.

$\varphi \in C_c^\infty(Q)$ fonksiyonunun integrali $0$ olsun. $X_i \in C_c^\infty(Q)$ olmak üzere $\varphi = \sum_i \partial_i X_i$ olduğunu, dolayısıyla $\Phi(\varphi) = 0$ olduğunu iddia ediyoruz. $n = 1$ için $X_1(x) = \int_{-\infty}^x \varphi$ alın. $n > 1$ için $\varphi_1(x_2, \dots, x_n) = \int \varphi \, dx_1$ olsun ve $\eta$, $x_1$'in integrali $1$ olan ve desteği $Q$'nun kenarı içinde kalan pürüzsüz bir fonksiyonu olsun. Sabit tutulan $x_2, \dots, x_n$ için $\varphi - \eta \varphi_1$ fonksiyonunun $x_1$'e göre integrali $0$'dır, dolayısıyla bu fonksiyon önceki gibi $\partial_1 X_1$ biçimindedir. $\varphi_1$ fonksiyonunun $n - 1$ değişkene göre integrali $0$'dır; ona tümevarım uygular ve $\eta$ ile çarparız.

İntegrali $1$ olan bir $\psi \in C_c^\infty(Q)$ fonksiyonunu sabit tutalım. Her $\varphi \in C_c^\infty(Q)$ için $\varphi - (\int \varphi) \psi$ fonksiyonunun integrali $0$'dır, dolayısıyla $\Phi(\varphi) = \Phi(\psi) \int \varphi \, dx$ olur. Demek ki desteği $Q$ içinde olan formlar üzerinde $T = c_Q [\![Q]\!]$ olur. Kesişen iki küp için sabitler eşittir. Her $c$ sayısı için $c_Q = c$ olan küplerin birleşimi açıktır ve $U$ bu kümelerin ayrık birleşimidir. $U$ bağlantılı olduğundan yalnız bir $c$ vardır. Birimin ayrışımı, bütün formlar üzerinde $T = c [\![U]\!]$ eşitliğini verir.
:::

Teorem, sınırı olmayan bir tabakanın deliği olamayacağını ve yoğunluğunu değiştiremeyeceğini söyler. $U$ bağlantılı değilse her bileşenin kendi sabiti vardır. Çember için @exr:curr-circle-constancy alıştırmasına bakın.

## Küçük kümeler

::: theorem thm:curr-absolute (Normal akımlar küçük kümeleri görmez) {lean="none: Mathlib has no currents"}
$m \ge 1$ olmak üzere $T \in \mathcal{D}_m(U)$ yerel normal olsun ve $A \subset U$ için $\mathcal{H}^m(A) = 0$ olsun. O zaman $\lVert T \rVert(A) = 0$ olur. Bir $A$ Borel kümesi için, $p_I(x) = (x_{i_1}, \dots, x_{i_m})$ koordinat izdüşümlerinin her biri için $p_I(A)$'nın $\mathbb{R}^m$ içinde sıfır ölçülü küme olması yeterlidir.
:::

::: proof
*Borel kümeleri.* Her $I$ için $T_I = \langle dx^I, \vec{T} \rangle \, \lVert T \rVert$ olsun; bu, işaretli bir Radon ölçüsüdür. $I$'yı ve $\varphi \in C_c^\infty(U)$ fonksiyonunu sabit tutalım. @eq:curr-product-rule gereğince $T \llcorner \varphi$ akımı normaldir ve desteği kompakttır. Dolayısıyla $S = p_{I\#}(T \llcorner \varphi)$, $\mathbb{R}^m$ üzerinde $m$ boyutlu bir normal akımdır. @thm:curr-top-dimension gereğince öyle bir $u \in L^1(\mathbb{R}^m)$ vardır ki
$$ \int_{\mathbb{R}^m} \psi u \, dy = S(\psi \, dy^1 \wedge \dots \wedge dy^m) = T(\varphi \cdot (\psi \circ p_I) \, dx^I) = \int_U (\psi \circ p_I) \, \varphi \, dT_I $$
eşitliği $\psi \in C_c^\infty(\mathbb{R}^m)$ için geçerlidir. Demek ki $\varphi \, T_I$ ölçüsünün $p_I$ altındaki görüntüsünün bir yoğunluğu vardır. $N \supset p_I(A)$ sıfır ölçülü bir Borel kümesi olsun. O zaman $\int_{p_I^{-1}(N)} \varphi \, dT_I = 0$ olur. Bu her $\varphi$ için geçerlidir, dolayısıyla $T_I$ ölçüsü $p_I^{-1}(N)$'nin bütün Borel alt kümelerinde $0$'dır ve her $A' \subset A$ Borel kümesi için $T_I(A') = 0$ olur. Bu her $I$ için doğrudur. Demek ki $\vec{T} \, \lVert T \rVert$ vektör ölçüsü $A$ üzerinde $0$'dır ve hemen her yerde $\vec{T} \ne 0$ olduğundan $\lVert T \rVert(A) = 0$ olur.

*$\mathcal{H}^m(A) = 0$ olan bütün kümeler.* $\mathcal{H}^m$ ölçüsü Borel düzenlidir, dolayısıyla $A$, $\mathcal{H}^m(A') = 0$ olan bir $A' \subset U$ Borel kümesinin içindedir. $p_I$ izdüşümlerinin Lipschitz sabiti $1$'dir, dolayısıyla $p_I(A')$ sıfır ölçülü bir kümedir.
:::

Demek ki düzlemde $T(\omega) = \omega_1(0)$ normal değildir.

::: check chk:curr-normal
1. $\mathbb{R}$ üzerinde $u = \mathbf{1}_{(0, 1)} + 2 \cdot \mathbf{1}_{(1, 3)}$ olsun. $\partial([\![\mathbb{R}]\!] \llcorner u)$ akımını ve kütlesini hesaplayın.
2. Bir $T \in \mathcal{D}_2(\mathbb{R}^2)$ akımı için $\partial T = 0$ olsun ve akımın desteği kompakt olsun. $T$ nedir?
3. @thm:curr-absolute içindeki $\mathcal{H}^m(A) = 0$ sınırı keskin midir? Bir çember için $[\![S]\!]$ ile $A = S$'yi karşılaştırın.
:::
