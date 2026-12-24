---
title: Mayer-Vietoris dizisi
source: content/G4-manifolds/10-de-rham/03-drc-mayer-vietoris.md
source_hash: "0768ef3e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çember, $U$ ve $V$ adlı iki açık yayın birleşimidir. Her yay bir aralığa difeomorftur, bu yüzden $1$ derecesinde kohomolojisi yoktur. Kesişim $U \cap V$ iki bileşenden oluşur. $S^1$ üzerindeki kapalı bir form $U$ üzerinde de $V$ üzerinde de tamdır ve iki ilkel, $U \cap V$'nin her bileşeninde bir sabit kadar farklıdır. İki sabit farklıysa ilkeller yapışmaz. Formun sınıfı bu farktır. Bu kısım, bu argümanı bir tam diziye çevirir. Bu dizi, bir birleşimin de Rham gruplarını parçalarının gruplarından hesaplar.

## Formların bir kısa tam dizisi

$U$ ve $V$ açık olmak üzere $M = U \cup V$ olsun. Kısıtlama şu doğrusal dönüşümleri verir:
$$ 0 \to \Omega^k(M) \xrightarrow{\ \alpha\ } \Omega^k(U) \oplus \Omega^k(V) \xrightarrow{\ \beta\ } \Omega^k(U \cap V) \to 0 , $$ {#eq:drc-short-exact}
$$ \alpha(\omega) = (\omega|_U, \ \omega|_V), \qquad \beta(\mu, \nu) = \nu|_{U \cap V} - \mu|_{U \cap V} . $$

::: lemma lem:drc-short-exact (Tamlık) {lean="none: the statement uses the exterior derivative on a manifold, which this library has not defined yet"}
@eq:drc-short-exact dizisi tamdır ve $\alpha$ ile $\beta$, $d$ ile değişmelidir.
:::

::: proof
$d$ yerel olduğu için kısıtlama $d$ ile değişmelidir. $\alpha(\omega) = 0$ ise $\omega$, $U$ üzerinde ve $V$ üzerinde $0$'dır, yani $\omega = 0$. Sonra $\beta \circ \alpha = 0$ olur. $\beta(\mu, \nu) = 0$ ise $\mu$ ve $\nu$, $U \cap V$ üzerinde aynıdır ve $M$ üzerinde $\alpha(\omega) = (\mu, \nu)$ olan bir $\omega$ formuna yapışır. Demek ki dizi ortada tamdır. Son yer için $\operatorname{supp} \rho_U \subseteq U$ ve $\operatorname{supp} \rho_V \subseteq V$ olacak şekilde $\{\rho_U, \rho_V\}$ bir birimin ayrışımı olsun (@thm:pou-partition-exists). $\sigma \in \Omega^k(U \cap V)$ olsun. $\rho_V \sigma$ formu, $U \setminus V$'nin her noktasının yakınında $0$'dır, bu yüzden $0$ ile genişletilmesi $U$ üzerinde pürüzsüz bir formdur. Aynı biçimde $\rho_U \sigma$, $0$ ile $V$'ye genişler. O zaman şu eşitlik geçerlidir:
$$ \beta(-\rho_V \sigma, \ \rho_U \sigma) = \rho_U \sigma + \rho_V \sigma = \sigma , $$
ve $\beta$ örtendir.
:::

Çapraz indislere dikkat edin: desteği $V$ içinde olan $\rho_V$ fonksiyonu, $\sigma$ ile çarpılarak $U$ üzerinde bir form verir.

## Bağlantı dönüşümü

$\sigma$, $U \cap V$ üzerinde kapalı bir $k$-form olsun. Onu ispattaki gibi kaldırın: $\beta(-\rho_V\sigma, \rho_U\sigma) = \sigma$. $d$ uygulayın. $\big( -d(\rho_V\sigma), \ d(\rho_U\sigma) \big)$ ikilisinin $\beta$ altındaki görüntüsü $d\sigma = 0$'dır. Bu yüzden tamlık gereğince $M$ üzerinde tek bir $\omega$ formundan gelir. $\rho_U + \rho_V = 1$ olduğundan $U \cap V$ üzerinde $d\rho_V = -d\rho_U$ olur, dolayısıyla şu eşitlik geçerlidir:
$$ \omega = \begin{cases} d\rho_U \wedge \sigma & \text{şu kümede: } U \cap V , \\ 0 & \text{şu kümenin dışında: } U \cap V . \end{cases} $$ {#eq:drc-connecting}
Gerçekten $d(\rho_U\sigma) = d\rho_U \wedge \sigma$ ve $d\rho_U$, $\operatorname{supp}\rho_U \cap \operatorname{supp}\rho_V \subseteq U \cap V$ dışında $0$'dır. $\alpha(d\omega) = 0$ olduğundan $\omega$ kapalıdır.

::: definition def:drc-connecting-map (Bağlantı dönüşümü) {lean="none: the definition uses de Rham cohomology, which Mathlib does not have"}
$\{U, V\}$ örtüsünün bağlantı dönüşümü, $\omega$, @eq:drc-connecting ile verilen form olmak üzere $\delta[\sigma] = [\omega]$ ile verilen $\delta \colon H^k(U \cap V) \to H^{k+1}(M)$ doğrusal dönüşümüdür.
:::

Bu, homolojik cebirdeki bağlantı homomorfizmasının bir durumudur (@thm:exsq-long-exact). $[\omega]$ sınıfı seçimlere bağlı değildir. $\sigma$'nın her kaldırması, $M$ üzerinde bir $\tau$ formu için $(-\rho_V\sigma, \rho_U\sigma)$'dan $\alpha(\tau)$ kadar farklıdır ve bu, $\omega$'yı $d\tau$ tam formu kadar değiştirir. $\sigma = d\lambda$ tam ise $d(-\rho_V\lambda, \rho_U\lambda)$ ikilisi, $\sigma$'nın $d$'si $0$ olan bir kaldırmasıdır. O zaman $\omega$ tamdır ve $\delta[\sigma] = 0$.

## Uzun tam dizi

::: theorem thm:drc-mayer-vietoris (Mayer-Vietoris dizisi) {lean="none: the statement uses de Rham cohomology, which Mathlib does not have"}
$U$ ve $V$ açık olmak üzere $M = U \cup V$ olsun. Şu dizi tamdır:
$$ \cdots \to H^k(M) \xrightarrow{\ \alpha^*\ } H^k(U) \oplus H^k(V) \xrightarrow{\ \beta^*\ } H^k(U \cap V) \xrightarrow{\ \delta\ } H^{k+1}(M) \xrightarrow{\ \alpha^*\ } \cdots $$ {#eq:drc-mayer-vietoris}
Dizi $0 \to H^0(M)$ ile başlar ve $\alpha^*$, $\beta^*$, $\alpha$ ile $\beta$'nın indüklediği dönüşümlerdir.
:::

Bu dizi **Mayer-Vietoris dizisi**dir (Mayer-Vietoris sequence). Tam diziler @def:quo-exact-sequence tanımındakilerdir: her dönüşümün görüntüsü, bir sonrakinin çekirdeğidir. @fig:drc-staircase içindeki resim diziyi, her derece için bir basamağı olan bir merdiven olarak çiziyor.

::: proof
1. $H^k(U) \oplus H^k(V)$ yerinde. $\beta \circ \alpha = 0$ olduğundan $\alpha^*$'ın görüntüsü $\beta^*$'ın çekirdeğindedir. $(\mu, \nu)$ kapalı olsun ve $U \cap V$ üzerinde $\beta(\mu, \nu) = d\lambda$ olsun. @lem:drc-short-exact gereğince $\lambda = \beta(\lambda_U, \lambda_V)$ yazın. O zaman $(\mu - d\lambda_U, \nu - d\lambda_V)$ kapalıdır ve $\beta$ altındaki görüntüsü $0$'dır. Bu yüzden bu ikili, $M$ üzerindeki kapalı bir $\omega$ formu için $\alpha(\omega)$ biçimindedir ve $\alpha^*[\omega] = [(\mu, \nu)]$ olur.
2. $H^k(U \cap V)$ yerinde. $\mu, \nu$ kapalı olmak üzere $\sigma = \beta(\mu, \nu)$ ise bu kaldırmayı seçin. Onun $d$'si $0$'dır, yani $\omega = 0$ ve $\delta[\sigma] = 0$. Tersine, $\delta[\sigma] = 0$ olsun; yani @eq:drc-connecting ile verilen $\omega$ formu $d\tau$ biçiminde olsun. O zaman $(-\rho_V\sigma, \rho_U\sigma) - \alpha(\tau)$ ikilisi kapalıdır ve $\beta$ altındaki görüntüsü $\sigma$'dır.
3. $H^{k+1}(M)$ yerinde. @eq:drc-connecting içindeki gibi bir $\omega$ için $\alpha(\omega) = d(-\rho_V\sigma, \rho_U\sigma)$ tamdır, yani $\alpha^* \circ \delta = 0$. Tersine, $\omega$ kapalı olsun ve $\alpha(\omega) = d(\mu, \nu)$ olsun. O zaman $\sigma = \beta(\mu, \nu)$ için $d\sigma = \beta(\alpha(\omega)) = 0$ olur. $\sigma$'nın $(\mu, \nu)$ kaldırmasıyla bağlantı dönüşümü $\omega$'yı geri verir, yani $\delta[\sigma] = [\omega]$.
4. $H^0(M)$ yerinde. $U$ üzerinde ve $V$ üzerinde $0$ olan, $M$ üzerindeki bir fonksiyon $0$'dır.
:::

::: figure fig:drc-staircase {fig=g4-drc-staircase width=1.0}
$S^2 = U \cup V$ için Mayer-Vietoris dizisi; burada $U$ ve $V$, küreden kuzey ve güney kutbunun çıkarılmasıyla elde edilir. Her satır bir derecedir ve $H^k(S^2)$, $H^k(U) \oplus H^k(V)$ ile $H^k(U \cap V)$ içerir. $\delta$ bağlantı dönüşümü bir sonraki satıra iner. Boyutlar kutuların içine yazılmıştır. $H^1(U \cap V) \cong \mathbb{R}$ grubundan $H^2(S^2)$ grubuna inen adım bir izomorfizmadır.
:::

## Yine çember

$U$ ve $V$, sırasıyla $(0, -1)$ noktası ve $(0, 1)$ noktası çıkarılmış çember olsun. O zaman @fig:drc-mayer-vietoris içindeki gibi $U \cap V = A \sqcup B$ olur; burada $A$ açık sağ yarı, $B$ açık sol yarıdır. $U$ ve $V$'nin her biri $\mathbb{R}$'ye difeomorf bir yaydır, bu yüzden kohomolojisi $0$ derecesinde $\mathbb{R}$, $1$ derecesinde $0$'dır. Dizi şöyle okunur:
$$ 0 \to H^0(S^1) \to \mathbb{R}^2 \xrightarrow{\ \beta^*\ } \mathbb{R}^2 \xrightarrow{\ \delta\ } H^1(S^1) \to 0 . $$
$\beta^*$ dönüşümü $(a, b)$ sabit ikilisini $A$ üzerinde ve $B$ üzerinde $b - a$ fonksiyonuna gönderir, yani görüntüsü boyutu $1$ olan köşegendir. Tamlık gereğince $\delta$ örtendir ve çekirdeğinin boyutu $1$'dir. Böylece $H^1(S^1) \cong \mathbb{R}^2 / \text{köşegen} \cong \mathbb{R}$. Bu, @prop:drc-circle ile uyumludur.

::: figure fig:drc-mayer-vietoris {fig=g4-drc-mayer-vietoris width=1.0}
Çemberin bağlantı dönüşümü. (a) $U$ ve $V$ yayları ve kesişimleri; iki bileşenden $A$ sağda, $B$ soldadır. (b) Bir birimin ayrışımının $\rho_U$ fonksiyonu, açıya göre. Alt noktanın yakınında $0$'dır, $A$ içinde $1$'e yükselir ve $B$ içinde yeniden $0$'a düşer. (c) $A$ üzerinde $1$, $B$ üzerinde $0$ olan $\sigma$ fonksiyonu için $\omega = d\rho_U \wedge \sigma$ formu. $A$ içinde integrali $1$ olan bir tümsektir.
:::

Bağlantı dönüşümü hesaplanabilir. $\sigma$, $A$ üzerinde $1$, $B$ üzerinde $0$ olsun; bu, $U \cap V$ üzerinde kapalı bir $0$-formdur. @eq:drc-connecting gereğince $\delta[\sigma]$, $A$ üzerindeki $d\rho_U$ $1$-formunun $0$ ile genişletilmesinin sınıfıdır. $\rho_U$ fonksiyonu, $U$'nun içermediği alt noktanın yakınında sıfırdır. $\rho_U = 1 - \rho_V$ olduğundan, $V$'nin içermediği üst noktanın yakınında $1$'e eşittir. $A$ boyunca saat yönünün tersine giderken $\rho_U$, alt noktanın yakınındaki $0$'dan üst noktanın yakınındaki $1$'e yükselir. Böylece
$$ \int_{S^1} \delta[\sigma] = \int_A d\rho_U = 1 - 0 = 1 , $$
ve @prop:drc-circle gereğince $\delta[\sigma] = \frac{1}{2\pi}[d\theta]$ olur. İntegrali $1$ olan bir tümsek form, $d\theta$ gibi $H^1(S^1)$'i üretir.

::: check chk:drc-mayer-vietoris
1. Çember örneğinde, $H^0(U \cap V) \cong \mathbb{R}^2$ içinde $\delta$'nın çekirdeğini doğrudan bulun.
2. $M = U \sqcup V$ ayrık bir birleşim olsun. Mayer-Vietoris dizisi ne söyler?
3. @lem:drc-short-exact ispatı, $U$ üzerinde bir form elde etmek için $\sigma$'yı neden $\rho_U$ ile değil de $\rho_V$ ile çarpıyor?
:::
