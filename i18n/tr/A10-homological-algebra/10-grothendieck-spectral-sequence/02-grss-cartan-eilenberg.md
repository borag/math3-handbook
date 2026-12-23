---
title: "Bir kompleksi iki kez çözmek"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/02-grss-cartan-eilenberg.md
source_hash: "b5825612"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$F$ ve $G$ birbiri ardına uyguladığımız iki funktör olsun. $F$'nin $A$'daki türetilmiş funktörleri bir $F(I)$ kompleksinin kohomolojisidir. O zaman ikinci funktör tek bir nesneye değil, bir komplekse uygulanmalıdır. Demek ki önce türetilmiş funktörleri komplekslere genişletiriz. Bu kısımda $\mathcal{A}$ ve $\mathcal{B}$ Abel kategorileridir, $\mathcal{A}$'da yeterince injektif nesne vardır, $F\colon \mathcal{A} \to \mathcal{B}$ toplamsaldır ve kompleksler alttan sınırlıdır.

## Bir kompleksin türetilmiş funktörleri

@thm:resl-complex-injective gereğince, injektif nesnelerden oluşan alttan sınırlı bir komplekse bir $u\colon C \to I$ kuazi izomorfizması vardır.

::: definition def:grss-hyperderived (Hipertüretilmiş funktör) {lean="none: Mathlib has no hyperderived functors"}
$F$'nin $n$ dereceli **hipertüretilmiş funktör**ü (hyperderived functor), $C \to I$, injektif nesnelerden oluşan alttan sınırlı bir $I$ kompleksine bir kuazi izomorfizma olmak üzere, bir $C$ kompleksinde $R^nF(C) = H^n(F(I))$'dır.
:::

$u'\colon C' \to I'$ böyle ikinci bir kuazi izomorfizma olsun ve $f\colon C \to C'$ bir morfizma olsun. @prop:resl-qis-hom gereğince $\varphi u \simeq u'f$ olan bir $\varphi\colon I \to I'$ morfizması vardır ve bu, homotopi farkıyla biriciktir. Demek ki $R^nF(f) = H^n(F(\varphi))$ iyi tanımlıdır ve $R^nF$ bir funktördür. $f = 1$ için bir izomorfizmadır, dolayısıyla $R^nF(C)$, $I$'ya bağlı değildir. $f$ bir kuazi izomorfizma ise $\varphi$ de öyledir. O zaman @thm:resl-injective-qis gereğince $\varphi$ bir homotopi denkliğidir ve $R^nF(f)$ bir izomorfizmadır. $C$, $0$ derecesinde bir $A$ nesnesi ise $R^nF(C) = R^nF(A)$'dır. Bölüm 13'te $F(I)$ kompleksinin kendisi türetilmiş funktör olacaktır.

## Bütün parçaların bir çözülümü

$R^nF(C)$'yi hesaplamak için $C$'nin kohomolojisinin çözülümlerini de içeren bir $I$ çözülümü istiyoruz. $C$'nin kosınırları, koçevrimleri ve kohomolojisi için $B^p$, $Z^p$ ve $H^p$ yazarız.

::: definition def:grss-cartan-eilenberg (Cartan-Eilenberg çözülümü) {lean="none: Mathlib has no Cartan Eilenberg resolutions"}
$C$'nin bir **Cartan-Eilenberg çözülümü** (Cartan-Eilenberg resolution), $d_{II}\eta = 0$ olan bir $\eta\colon C \to I^{\bullet,0}$ kompleks morfizmasıyla birlikte, injektif nesnelerden oluşan ve $q < 0$ ya da $C^p = 0$ ise $I^{p,q} = 0$ olan bir $I$ çift kompleksidir. Her $p$ için $I$'nın satırlarının $p$ konumundaki kosınırları, koçevrimleri ve kohomolojisi $q$ yönünde kompleksler oluşturur. Bu üç kompleksin ve $I^{p,\bullet}$ sütununun, $\eta$'nın indüklediği dönüşümlerle, $B^p$, $Z^p$, $H^p$ ve $C^p$'nin injektif çözülümleri olmasını isteriz.
:::

::: theorem thm:grss-cartan-eilenberg (Cartan-Eilenberg çözülümleri vardır) {lean="none: the statement uses Cartan Eilenberg resolutions, which Mathlib does not have"}
1. Alttan sınırlı her $C$ kompleksinin bir $I$ Cartan-Eilenberg çözülümü vardır.
2. $\eta\colon C \to \operatorname{Tot}(I)$ dönüşümü bir kuazi izomorfizmadır. Demek ki $R^nF(C) \cong H^n(\operatorname{Tot}(F(I)))$'dır.
3. $I'$, $C'$'nün bir Cartan-Eilenberg çözülümü olsun. Her $C \to C'$ morfizması bir $I \to I'$ çift kompleks morfizmasına genişler.
:::

::: proof
*Madde 1.* $B^p$'nin $J_B^p$ ve $H^p$'nin $J_H^p$ injektif çözülümlerini seçin ve $0$ nesnesi için $0$ alın. @thm:resl-horseshoe gereğince
$$ 0 \to B^p \to Z^p \to H^p \to 0 , \qquad 0 \to Z^p \to C^p \to B^{p+1} \to 0 $$ {#eq:grss-pieces}
tam dizilerinin $0 \to J_B^p \to J_Z^p \to J_H^p \to 0$ ve $0 \to J_Z^p \to I^{p,\bullet} \to J_B^{p+1} \to 0$ injektif çözülümleri vardır. $d_I$ şu bileşke olsun:
$$ I^{p,\bullet} \to J_B^{p+1} \to J_Z^{p+1} \to I^{p+1,\bullet} . $$ {#eq:grss-horizontal}
Bu dönüşümlerin hepsi kompleks morfizmasıdır, dolayısıyla $d_I$, $d_{II}$ ile değişmelidir. $J_Z^{p+1} \to I^{p+1,\bullet} \to J_B^{p+2}$ bileşkesi $0$'dır, dolayısıyla $d_I^2 = 0$'dır. @eq:grss-horizontal içindeki birinci dönüşüm epi, ötekiler monodur. Demek ki bir satırın koçevrimleri $J_Z^{p,q}$, $p + 1$'deki kosınırları $J_B^{p+1,q}$ ve kohomolojisi $J_H^{p,q}$'dur. $\eta$ genişletme dönüşümleri birleşip bir $C \to I^{\bullet,0}$ morfizması verir.

*Madde 2.* $C$'yi $q = 0$ satırında bir çift kompleks olarak görün. $\eta$ morfizması her sütunda bir kuazi izomorfizmadır. @cor:chcx-rows-qis gereğince $C \to \operatorname{Tot}(I)$ bir kuazi izomorfizmadır. $\operatorname{Tot}(I)$'nın nesneleri injektif nesnelerin sonlu toplamlarıdır, dolayısıyla ona @def:grss-hyperderived uygulanır. Toplamsal bir funktör sonlu toplamlarla değişmelidir, dolayısıyla $F(\operatorname{Tot}(I)) = \operatorname{Tot}(F(I))$'dır.

*Madde 3.* Önce $f$, bir $0 \to A' \to A \to A'' \to 0$ tam dizisinden ikinci bir $0 \to D' \to D \to D'' \to 0$ tam dizisine bir morfizma olsun. $0 \to J' \to J \to J'' \to 0$ ve $0 \to K' \to K \to K'' \to 0$, bunların injektif çözülümlerinden tam diziler olsun ve $\varphi'\colon J' \to K'$, $f'$'nün bir kaldırması olsun. $\varphi'$'nün, $f$'nin bir $\varphi\colon J \to K$ kaldırmasına genişlediğini ileri sürüyoruz. $J$'nin içindeki $A + J'$ toplamı bir alt komplekstir ve $A \cap J' = A'$'dür. Demek ki $f$ ve $\varphi'$ bir $g\colon A + J' \to K$ morfizması tanımlar. $J/(A + J') = J''/A''$ bölüm kompleksi asikliktir, dolayısıyla $A + J' \to J$ bir kuazi izomorfizmadır. @prop:resl-qis-hom gereğince, $A + J'$'ne kısıtlaması bir $s$ için $g + ds + sd$ olan bir $\varphi_0\colon J \to K$ vardır. $K$ injektif nesnelerden oluştuğundan $s$, $J$'ye genişler ve $\varphi = \varphi_0 - ds - sd$ istediğimiz morfizmadır.

Şimdi @eq:grss-pieces dizilerini soldan sağa dolaşın ve iki kompleksin de $0$ olduğu yerde başlayın. $J_B^p$ üzerindeki bir kaldırma $J_Z^p$'ye, sonra $I^{p,\bullet}$'ya genişler ve bu, $J_B^{p+1}$ üzerinde bir kaldırma indükler. Kaldırmalar, kuruluş gereği @eq:grss-horizontal ile değişmelidir.
:::

@fig:grss-resolution parçaları gösterir. İnjektif nesnelerin bir tam dizisi parçalanır. Demek ki $I^{p,q}$, $J_B^{p,q}$, $J_H^{p,q}$ ve $J_B^{p+1,q}$ injektif nesnelerinin toplamıdır ve $d_I$, son parçadan sıradaki nesnenin ilk parçasına birim dönüşümdür.

::: figure fig:grss-resolution {fig=a10-grss-resolution width=0.95}
Bir Cartan-Eilenberg çözülümünün bir satırı. Her kutu, üç parçasıyla bir $I^{p,q}$ nesnesidir. $d_I$ diferansiyeli bir kutunun üst parçasını sıradakinin alt parçasına taşır. Ortadaki parçalar satırın kohomolojisidir.
:::

## İki spektral dizi

::: theorem thm:grss-hyperderived (Bir kompleksin iki spektral dizisi) {lean="none: the statement uses hyperderived functors, which Mathlib does not have"}
$F$ toplamsal ve $C$ alttan sınırlı olsun. Yakınsak iki spektral dizi vardır:
$$ {}^{I}E_2^{p,q} = H^p(R^qF(C)) \Rightarrow R^{p+q}F(C) , \qquad {}^{II}E_2^{p,q} = (R^pF)(H^q(C)) \Rightarrow R^{p+q}F(C) . $$ {#eq:grss-two}
Burada soldaki $R^qF(C)$, $R^qF(C^p)$ nesnelerinin kompleksidir. $2$. sayfadan itibaren ikisi de $C$'nin funktörüdür.
:::

::: proof
$I$, $C$'nin bir Cartan-Eilenberg çözülümü olsun. İki spektral dizi, @thm:dbcx-double içindeki, $F(I)$ çift kompleksinin dizileridir. $C$ alttan sınırlı olduğundan ikisi de $H^{p+q}(\operatorname{Tot}(F(I))) = R^{p+q}F(C)$'ye yakınsar.

Birincisi için önce sütunların kohomolojisini alırız. $I^{p,\bullet}$ sütunu $C^p$'nin bir injektif çözülümüdür, dolayısıyla bu $R^qF(C^p)$ verir. $p$ yönündeki kohomoloji $H^p(R^qF(C))$'dir.

İkincisi için önce satırların kohomolojisini alırız. $0 \to J_Z \to I \to J_B \to 0$ ve $0 \to J_B \to J_Z \to J_H \to 0$ dizileri her konumda parçalanır, dolayısıyla $F$ onların tamlığını korur. Demek ki $F(I^{\bullet,q'})$ satırının $p'$ konumundaki kohomolojisi $F(J_H^{p',q'})$'dür. $J_H^{p',\bullet}$ kompleksi $H^{p'}(C)$'nin bir injektif çözülümüdür. Demek ki onun $q'$ yönündeki kohomolojisi $(R^{q'}F)(H^{p'}(C))$'dir. İkinci spektral dizide $q'$ yönünü $p$, $p'$ yönünü $q$ sayar.

Bir $C \to C'$ morfizması @thm:grss-cartan-eilenberg gereğince çift komplekslerin bir morfizmasını, dolayısıyla iki spektral dizinin ve limitlerin morfizmalarını verir. $2$. sayfada ve limitte bunlar, @eq:grss-two içindeki funktörlerin indüklediği morfizmalardır. Demek ki seçime bağlı değildirler, sonraki sayfalar da değildir.
:::

::: example ex:grss-two-terms (İki terimli bir kompleks)
$C$, $0$ ve $1$ derecelerinde $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ kompleksi ve bir $M$ değişmeli grubu için $F = \operatorname{Hom}(M, -)$ olsun. $C$'nin kohomolojisi $1$ derecesinde $\mathbb{Z}/2$'dir. Demek ki ${}^{II}E_2$'nin tek bir satırı, $q = 1$, vardır ve $R^nF(C) \cong \operatorname{Ext}^{n-1}(M, \mathbb{Z}/2)$'dir. Birinci spektral dizinin $0$ ve $1$ sütunları ile $0$ ve $1$ satırları vardır. $\operatorname{Ext}^q(M, \mathbb{Z})$ için $\operatorname{Ext}^q$ yazarsak bu spektral dizi, @prop:spsq-two-columns gereğince
$$ 0 \to \operatorname{Ext}^{q}/2\operatorname{Ext}^{q} \to \operatorname{Ext}^q(M, \mathbb{Z}/2) \to {}_2\operatorname{Ext}^{q+1} \to 0 $$
dizisinin tam olduğunu söyler; burada ${}_2\operatorname{Ext}^{q+1}$, $2$ ile çarpmanın çekirdeğidir. Bu, $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$'ın uzun tam dizisinin bir parçasıdır.
:::

::: check chk:grss-cartan-eilenberg
1. $C$'nin bütün diferansiyelleri $0$ olsun. $C$'nin bir Cartan-Eilenberg çözülümünü ve $R^nF(C)$'yi betimleyin.
2. $C$ asiklik olsun. İki spektral diziden hangisi her $n$ için $R^nF(C) = 0$ olduğunu hemen gösterir?
3. $F$ soldan tam olmak üzere her $C^p$, $F$-asiklik olsun. ${}^{I}E_2$, $R^nF(C)$ hakkında ne söyler?
:::
