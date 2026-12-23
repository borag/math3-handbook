---
title: "Bir bileşkenin türetilmiş funktörleri"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/03-grss-theorem.md
source_hash: "16362786"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Teorem

::: theorem thm:grss-grothendieck (Grothendieck spektral dizisi) {lean="none: Mathlib has no the Grothendieck spectral sequence"}
$F\colon \mathcal{A} \to \mathcal{B}$ ve $G\colon \mathcal{B} \to \mathcal{C}$, Abel kategorileri arasında soldan tam funktörler olsun ve $\mathcal{A}$ ile $\mathcal{B}$'de yeterince injektif nesne bulunsun. $F$'nin injektif nesneleri $G$-asiklik nesnelere gönderdiğini varsayın. $\mathcal{A}$'nın her $A$ nesnesi için
$$ E_2^{p,q} = (R^pG)(R^qF(A)) \Rightarrow R^{p+q}(GF)(A) , $$ {#eq:grss-grothendieck}
biçiminde, $2$. sayfadan itibaren $A$'ya göre doğal olan bir birinci bölge spektral dizisi vardır.
:::

::: proof
$A \to I$ bir injektif çözülüm olsun. @thm:grss-hyperderived teoremini $G$ funktörüne ve $\mathcal{B}$'de, $p < 0$ için $C^p = 0$ olan $C = F(I)$ kompleksine uygularız.

*Birinci spektral dizi.* Burada ${}^{I}E_2^{p,q} = H^p(R^qG(F(I)))$'dır. Her $F(I^p)$, $G$-asikliktir, dolayısıyla $q > 0$ için bu $0$'dır. $q = 0$ için $H^p(GF(I)) = R^p(GF)(A)$'dır. Yalnızca bir satır kalır, dolayısıyla $R^nG(F(I)) \cong R^n(GF)(A)$'dır.

*İkinci spektral dizi.* Burada ${}^{II}E_2^{p,q} = (R^pG)(H^q(F(I))) = (R^pG)(R^qF(A))$'dır. Limiti $R^{p+q}G(F(I))$'dır ve bu, birinci adım gereğince $R^{p+q}(GF)(A)$'dır.

Bir $A \to A'$ morfizması, homotopi farkıyla biricik olan bir $I \to I'$ morfizmasına kaldırılır. Demek ki $F(I) \to F(I')$ homotopi farkıyla biriciktir ve doğallık @thm:grss-hyperderived içindekinden çıkar.
:::

Buna **Grothendieck spektral dizisi** (Grothendieck spectral sequence) denir [@grothendieck1957]. @fig:grss-two-pages ispatı gösterir. Bir sayfanın küçük olduğu bilinir, öteki ise istediğimiz sayfadır. İkisinin limiti aynıdır.

::: figure fig:grss-two-pages {fig=a10-grss-two-pages width=0.95}
$F(I)$ kompleksi için iki ikinci sayfa. Sol: $G$ funktörünün $F(I^p)$ üzerinde yüksek türetilmiş funktörü yoktur, dolayısıyla yalnızca $q = 0$ satırı vardır ve o, limittir. Sağ: $(R^pG)(R^qF(A))$ nesneleri bölgeyi doldurur.
:::

Varsayım nasıl kontrol edilir? $F$'nin iki yandan tam bir sol adjointi varsa @prop:resl-adjoint gereğince $F$, injektif nesneleri injektif nesnelere gönderir. Bütün uygulamalarda gerekçemiz bu olacaktır.

$F$ iki yandan tamsa yalnızca $q = 0$ satırı vardır ve $R^n(GF)(A) \cong (R^nG)(F(A))$'dır. $G$ iki yandan tamsa yalnızca $p = 0$ sütunu vardır ve $R^n(GF)(A) \cong G(R^nF(A))$'dır. Bu, yine @prop:drvf-exact-composite önermesidir. Örneğin $\operatorname{Coind}_H^G$ iki yandan tamdır ve sol adjointi olan, $H$'ye kısıtlama da iki yandan tamdır. $(\operatorname{Coind}_H^GB)^G = B^H$ olduğundan Shapiro lemmasını elde ederiz.

## Kenarlar ve beş terim

::: proposition prop:grss-edges (Alt köşe) {lean="none: the statement uses the Grothendieck spectral sequence, which Mathlib does not have"}
@thm:grss-grothendieck durumunda $F$ injektif nesneleri injektif nesnelere göndersin.

1. $R^n(GF)(A) \to G(R^nF(A))$ kenar morfizması, bir $z \in G(Z^n(F(I)))$ koçevriminin sınıfını onun $Z^n(F(I)) \to H^n(F(I))$ altındaki görüntüsüne gönderen $H^n(GF(I)) \to G(H^n(F(I)))$ dönüşümüdür.
2. $F(A) \to J$ bir injektif çözülüm olsun ve $\varphi\colon J \to F(I)$, $F(A)$'nın birim morfizmasını genişleten bir kompleks morfizması olsun. $(R^nG)(FA) \to R^n(GF)(A)$ kenar morfizması $H^n(G(\varphi))$'dir.
3. Şu dizi tamdır:
$$ 0 \to (R^1G)(FA) \to R^1(GF)(A) \to G(R^1F(A)) \xrightarrow{\ d_2\ } (R^2G)(FA) \to R^2(GF)(A) $$ {#eq:grss-five-term}
Burada $d_2$, $B^1$ ve $Z^1$, $F(I)$'nın kosınırları ve koçevrimleri olmak üzere, $0 \to B^1 \to Z^1 \to R^1F(A) \to 0$ ve $0 \to FA \to F(I^0) \to B^1 \to 0$ tam dizilerinin iki bağlantı morfizmasının bileşkesidir.
:::

::: proof
$K$, $J_B$, $J_Z$ ve $J_H$ parçalarıyla, $F(I)$'nın bir Cartan-Eilenberg çözülümü olsun. $\mathcal{C}$'nin nesneleri için elemanlar yazarız. $G(K^{p',q'})$'nün bir elemanı ikinci filtrasyonun $q'$ katmanına aittir.

*Madde 1.* $G(K^{n,0})$'ın $\eta(z)$ elemanı $z$'nin $H^n(\operatorname{Tot}(G(K)))$'daki sınıfını temsil eder. $0$ katmanındadır. Onun ${}^{II}E_2^{0,n}$'deki sınıfı $G(J_H^{n,0})$'daki görüntüsüdür. $\eta$'nın tanımı gereğince bu, $z$'nin $G(H^n(F(I)))$'daki görüntüsüdür.

*Madde 2.* $B^0(F(I)) = 0$ olduğundan $J = J_H^{0,\bullet}$ kompleksi, $K^{0,\bullet}$ sütununun içinde $F(A)$'nın bir injektif çözülümüdür. Onun üzerinde $d_I = 0$'dır, dolayısıyla $J \to \operatorname{Tot}(K)$ içermesi bir kompleks morfizmasıdır. $G$ funktörü kenar morfizmasını ondan yapar. $\varphi$ ile $\eta\colon F(I) \to \operatorname{Tot}(K)$'nın bileşkesi başka bir $J \to \operatorname{Tot}(K)$ morfizmasıdır. İkisi $F(A)$ üzerinde uyuşur, dolayısıyla @prop:resl-qis-hom gereğince homotopturlar.

*Madde 3.* Dizi @eq:spsq-five-term dizisidir. $x \in G(R^1F(A))$, $G(J_H^{1,0})$'ın $d_{II}x = 0$ olan bir elemanı olarak görülsün. $x$'in üzerinde bir $z \in G(J_Z^{1,0})$ alın. O zaman $d_{II}z \in G(J_B^{1,1})$'dir ve birinci bağlantı morfizmasını $x$'te temsil eder. $d_Iw = d_{II}z$ olan bir $w \in G(K^{0,1})$ alın. O zaman $d_{II}w \in G(J_Z^{0,2})$'dir ve ikinci bağlantı morfizmasını temsil eder. Toplam komplekste
$$ D(z + w) = d_Iz - d_{II}z + d_Iw + d_{II}w = d_{II}w . $$
$z + w$ elemanı, sınıfı $x$ olmak üzere $0$ katmanındadır ve diferansiyeli $2$ katmanındadır. Demek ki $d_2x$, $d_{II}w$'nun sınıfıdır.
:::

1\. ve 3\. maddelerin ispatları yalnızca $F$'nin injektif nesneleri $G$-asiklik nesnelere gönderdiğini kullanır. 2\. maddede $\varphi$'nin varlığı için daha güçlü varsayım gereklidir.

## Sol türetilmiş funktörler

Sağdan tam funktörler için karşıt kategorilere geçeriz. $F$ ve $G$ sağdan tam olsun, $\mathcal{A}$ ve $\mathcal{B}$'de yeterince projektif nesne bulunsun ve $F$, projektif nesneleri $G$-asiklik nesnelere göndersin. O zaman
$$ E^2_{p,q} = (L_pG)(L_qF(A)) \Rightarrow L_{p+q}(GF)(A) , \qquad d^r\colon E^r_{p,q} \to E^r_{p-r,\,q+r-1} , $$ {#eq:grss-left}
ve düşük dereceli beş terim şu tam dizidir:
$$ L_2(GF)(A) \to (L_2G)(FA) \xrightarrow{\ d^2\ } G(L_1F(A)) \to L_1(GF)(A) \to (L_1G)(FA) \to 0 . $$ {#eq:grss-left-five}

::: check chk:grss-theorem
1. $q \geq 2$ için $R^qF(A) = 0$ olsun. Hangi uzun tam diziyi elde edersiniz?
2. $A$, $F$-asiklik olsun. $R^n(GF)(A) \cong (R^nG)(FA)$ olduğunu gösterin.
3. $\mathcal{B}$, bir cisim üzerindeki vektör uzaylarının kategorisi olsun. Spektral dizi, $\mathcal{B}$ üzerindeki bir $G$ funktörü için neden işe yaramaz?
:::
