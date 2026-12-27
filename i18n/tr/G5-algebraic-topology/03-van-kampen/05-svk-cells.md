---
title: "Hücre yapıştırmak"
source: content/G5-algebraic-topology/03-van-kampen/05-svk-cells.md
source_hash: "2b93e7ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simit, üzerine bir disk yapıştırılmış sekiz şeklidir ve grubu, $a$ ve $b$ üzerindeki serbest grubun tek $a b a^{-1} b^{-1}$ bağıntısı eklenmiş hâlidir. Bu kısım, bir disk yapıştırmanın her zaman diskin sınır kelimesinin bağıntısını eklediğini ve daha yüksek boyutlu hücrelerin hiçbir şeyi değiştirmediğini ispatlar. O zaman her grup, bir uzayın grubudur.

## Bir disk

$X$ yol bağlantılı bir uzay ve $\varphi \colon S^1 \to X$ bir dönüşüm olsun. $\varphi$ boyunca bir disk yapıştırmak şu yapıştırma uzayını verir (@def:spq-adjunction):
$$ Y = X \cup_\varphi D^2 , $$
yani $X \sqcup D^2$'nin, her $z \in S^1$ noktasının $\varphi(z)$'ye yapıştırıldığı bölüm uzayını. G1, $X$'in $Y$'nin bir alt uzayı olduğunu belirtir. $Y$'ye, $\varphi$ boyunca **hücre yapıştırma** (attaching a cell) sonucu deriz; açık diskin görüntüsüne de açık $e$ hücresi deriz. $x_0 = \varphi(1)$ olsun ve $[\varphi] \in \pi_1(X, x_0)$, $s \mapsto \varphi(e^{2 \pi i s})$ ilmeğinin sınıfı olsun. @fig:svk-attach-disc sekiz şekline bir disk yapıştırır.

::: figure fig:svk-attach-disc {fig=g5-svk-attach-disc width=0.9}
Sekiz şekline bir disk yapıştırmak. (a) Diskin sınır çemberi $a$, $b$, $a^{-1}$ ve $b^{-1}$ etiketli dört yaya bölünmüştür. (b) Yapıştırma dönüşümü dört yayı sırayla $a$ ilmeğinin, $b$ ilmeğinin, ters yönde $a$'nın ve ters yönde $b$'nin çevresine bir kez gönderir. (c) Sonuç simittir. Disk $[a][b][a]^{-1}[b]^{-1}$ sınıfını aşikâr yapar.
:::

::: theorem thm:svk-attach-cell (Disk yapıştırmak) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
$X \to Y$ içerme dönüşümü, çekirdeği $[\varphi]$'nin normal kapanışı olan örten bir $\pi_1(X, x_0) \to \pi_1(Y, x_0)$ homomorfizması indükler. Demek ki $\pi_1(Y, x_0) \cong \pi_1(X, x_0) / \langle\langle [\varphi] \rangle\rangle$ olur.
:::

::: proof
$c$, diskin merkezinin görüntüsü olsun ve $U = Y \setminus \{ c \}$, $V = e$ olsun. $X \sqcup D^2$'deki ters görüntüleri $X \sqcup (D^2 \setminus \{ 0 \})$ ve açık disktir, dolayısıyla ikisi de açıktır. $V$ kümesi açık bir disktir, dolayısıyla büzülebilirdir. $D^2 \setminus \{ 0 \}$'ın $(z, t) \mapsto (1 - t) z + t z / |z|$ radyal homotopisi $S^1$'i sabit tutar, bu yüzden $X$ üzerindeki birim dönüşümle birlikte yapıştırmaya uyar. $U$'nun ters görüntüsü açık ve doymuştur, bu yüzden bölüm dönüşümü, @ex:htpy-punctured-torus örneğindeki gibi, $U$ üzerine bir bölüm dönüşümüne kısıtlanır. @cor:htpy-quotient-homotopy gereğince homotopi, $U$'nun $X$ üzerine bir deformasyon retraksiyonunu verir. Demek ki içerme dönüşümüyle $\pi_1(U, x_0) \cong \pi_1(X, x_0)$ olur. $U \cap V$ kesişimi, merkezi çıkarılmış açık bir disktir; yol bağlantılıdır ve grubu, merkezin çevresindeki bir çemberin ürettiği $\mathbb{Z}$'dir (@prop:htpy-punctured-space, @thm:fgrp-circle).

@thm:svk-van-kampen teoreminin taban noktası $U \cap V$'de olmalıdır, bu yüzden $\frac12 \in D^2$'nin görüntüsü olan $y_0$'ı alın. $\lambda$, $\frac12$ yarıçaplı çemberin görüntüsü olan, $y_0$'daki ilmek olsun. $\delta$, $\frac12$'den $1$'e giden doğru parçasının görüntüsü, yani $U$'da $y_0$'dan $x_0$'a bir yol olsun. $\frac12$ yarıçaplı çemberi $1$ yarıçapına kadar dışarı itmek, $U$'da $\lambda$'dan $\varphi$ ilmeğine giden ve taban noktası $\delta$ boyunca hareket eden bir homotopidir. $S^1 \to U$ dönüşümlerinin bu homotopisine uygulanan @thm:fgrp-homotopy-invariance teoreminin 1. maddesi gereğince $\pi_1(U, y_0)$'da $[\lambda] = [\delta \cdot \varphi \cdot \bar{\delta}]$ olur.

Şimdi @thm:svk-van-kampen teoremini $y_0$'da $U$ ve $V$'ye uygulayın. $\pi_1(V)$ aşikâr olduğundan birleştirilmiş çarpım, $\pi_1(U, y_0)$'ın, $\pi_1(U \cap V)$'nin görüntüsünün normal kapanışına göre bölümüdür; bu görüntüyü $[\lambda]$ üretir. Demek ki $\pi_1(Y, y_0) \cong \pi_1(U, y_0) / \langle\langle [\lambda] \rangle\rangle$ olur. $\delta$ boyunca taban noktası değişimi (@thm:fgrp-basepoint), hem $U$ hem $Y$ için bir izomorfizmadır ve $[\lambda]$'yı $[\varphi]$'ye gönderir. Böylece $\pi_1(Y, x_0) \cong \pi_1(U, x_0) / \langle\langle [\varphi] \rangle\rangle$ ve $\pi_1(U, x_0) \cong \pi_1(X, x_0)$ olur.
:::

Teorem aynı anda birçok disk için de geçerlidir. $\beta \in B$ için $\varphi_\beta \colon S^1 \to X$ olsun ve $Y$, her $\varphi_\beta$ boyunca bir disk yapıştırılmış $X$ olsun. $X$'te $x_0$'dan $\varphi_\beta(1)$'e bir $h_\beta$ yolu seçin. O zaman $\pi_1(Y, x_0)$, $\pi_1(X, x_0)$'ın $[h_\beta \cdot \varphi_\beta \cdot \bar{h}_\beta]$ sınıflarının normal kapanışına göre bölümüdür. $h_\beta$'nın başka bir seçimi sınıfı bir eşlemeyle değiştirir, dolayısıyla normal kapanış aynı kalır. İspat için $V_\beta$, $\beta$ diski dışındaki bütün disklerin merkezleri çıkarılmış $Y$ olsun. $V_\beta$ kümeleri açık ve yol bağlantılıdır ve $X$'i içerir. Her birinin, yukarıdaki gibi, $\beta$ diskiyle birlikte $X$ üzerine bir deformasyon retraksiyonu vardır. Bu yüzden grubu teorem gereğince $\pi_1(X) / \langle\langle [h_\beta \cdot \varphi_\beta \cdot \bar{h}_\beta] \rangle\rangle$'dir. Bunların herhangi ikisinin ya da üçünün kesişimi, bütün merkezleri çıkarılmış $Y$'dir ve bunun $X$ üzerine bir deformasyon retraksiyonu vardır. Şimdi @thm:svk-van-kampen, bu bölüm gruplarının serbest çarpımında, $\pi_1(X)$'in her elemanının görüntülerini özdeşleştirir. Sonuç, $\pi_1(X)$'in aynı anda bütün sınıflara göre bölüm grubudur.

## Bir çokgen üzerindeki kelimeler

@fig:svk-attach-disc içindeki disk bir kelime boyunca yapıştırılmıştır. $w = x_1^{\varepsilon_1} \cdots x_k^{\varepsilon_k}$, $\varepsilon_i = \pm 1$ olmak üzere, bir $S$ harfler kümesinde bir kelime olsun ve $\bigvee_S S^1$, her harf için bir çemberi olan buket olsun. $S^1$'i $k$ eşit yaya bölün. *Kelimenin ilmeği*, $i$. yayı $x_i$ çemberinin çevresinde bir kez, $\varepsilon_i = 1$ ise ileri, $\varepsilon_i = -1$ ise geri yönde dolandıran $\varphi_w \colon S^1 \to \bigvee_S S^1$ dönüşümüdür. $\pi_1 = F(S)$'deki sınıfı, $w$'nin indirgenmiş biçimidir (@prop:svk-wedge).

Bir çokgenin $k$ kenarını okuma sırasıyla $w$'nin harfleriyle etiketleyin. Yapıştırmak bir uzay verir: aynı harfi taşıyan kenarlar, okları örtüşecek biçimde yapıştırılır; burada $x^{-1}$ harfi, okuma yönüne ters bakan bir oku belirtir. Bu, G1'in kare için yaptığı yapıştırmadır (@fig:spq-gluing-words).

::: lemma lem:svk-polygon (Bir çokgen, diskli bir bukettir) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
$S$'nin her harfi $w$'de bulunsun ve yapıştırmanın, $P$ çokgeninin bütün köşelerini tek bir sınıfa koyduğunu varsayın. O zaman yapıştırılmış $P/{\sim}$ çokgeni $\bigvee_S S^1 \cup_{\varphi_w} D^2$'ye homeomorftur.
:::

::: proof
$P$'yi, köşeleri $k$ yayın uçlarında olacak biçimde $D^2$ ile özdeşleştirin. $\varphi_w$ dönüşümü iki sınır noktasını ancak ve ancak $\sim$ onları yapıştırıyorsa aynı noktaya gönderir. Bu, hepsi kama noktasına giden köşeler hakkındaki varsayımı kullanır. $\varphi_w$, buketin üzerine, kompakt bir uzaydan Hausdorff bir uzaya giden sürekli bir dönüşümdür; bu yüzden kapalıdır ve dolayısıyla bir bölüm dönüşümüdür (@prop:spq-closed-surjection). Şimdi $P \sqcup \bigvee_S S^1$'i $P/{\sim}$'ye, $P$ üzerinde bölüm dönüşümüyle, buket üzerinde ise $\varphi_w$'nin ve @thm:spq-quotient-universal teoreminin sınırdan verdiği dönüşümle gönderin. Bu, yapıştırma uzayının sınıfları üzerinde sabittir, dolayısıyla $\bigvee_S S^1 \cup_{\varphi_w} D^2$'den $P/{\sim}$'ye sürekli bir dönüşüm verir. Öteki yönde, $P$'den yapıştırma uzayına giden dönüşüm $\sim$'nin sınıfları üzerinde sabittir, dolayısıyla geriye giden sürekli bir dönüşüm verir. İki dönüşüm birbirinin tersidir.
:::

::: example ex:svk-torus-cell (Yine simit)
$a b a^{-1} b^{-1}$ kelimesiyle kare, Bölüm 1'in kontrol ettiği gibi, dört köşenin hepsini tek bir noktaya yapıştırır. @lem:svk-polygon gereğince simit, @fig:svk-attach-disc içindeki gibi, $a b a^{-1} b^{-1}$'in ilmeği boyunca bir disk yapıştırılmış sekiz şeklidir. @thm:svk-attach-cell ve @ex:svk-figure-eight gereğince şu geçerlidir:
$$ \pi_1(T^2) \cong \langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2 , $$
bu, Bölüm 2'nin çarpım formülüyle uyumludur (@prop:fgrp-product, @prop:pres-z2).
:::

## Daha yüksek boyutlu hücreler

::: proposition prop:svk-higher-cells (Boyutu 3 ve daha büyük olan hücreler) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
$n \ge 3$ olsun, $\varphi \colon S^{n-1} \to X$, yol bağlantılı bir uzaya giden bir dönüşüm olsun ve $Y = X \cup_\varphi D^n$, $x_0 = \varphi(1, 0, \dots, 0)$ olsun. O zaman içerme dönüşümü bir $\pi_1(X, x_0) \cong \pi_1(Y, x_0)$ izomorfizması indükler. Aynısı, boyutları en az $3$ olan hücrelerin herhangi bir ailesi için geçerlidir.
:::

::: proof
$U$, $V$, $y_0$ ve $\delta$'yı @thm:svk-attach-cell ispatındaki gibi alın. Şimdi $V$ açık bir yuvardır ve $U \cap V$, merkezi çıkarılmış açık bir yuvardır; homotopi tipi $S^{n-1}$'inkidir. $n \ge 3$ için $S^{n-1}$ küresi basit bağlantılıdır (@prop:fgrp-sphere). Demek ki hem $\pi_1(V)$ hem $\pi_1(U \cap V)$ aşikârdır ve @thm:svk-van-kampen $\pi_1(Y, y_0) \cong \pi_1(U, y_0)$ verir. Taban noktasını $\delta$ boyunca değiştirin ve $U$'nun $X$ üzerine retraksiyonunu kullanın. Bir aile için yukarıdaki gibi $V_\beta$ kümelerini kullanın.
:::

$n = 2$ için kesişimin grubu $\mathbb{Z}$'dir ve bağıntı oradan gelir. Demek ki hücrelerden kurulan bir uzayın grubu yalnızca $0$, $1$ ve $2$ boyutlu hücrelerine bağlıdır. Bölüm 5 böyle uzayları, yani CW komplekslerini kurar ve bu olguyu kullanır.

## Her grup bir temel gruptur

::: theorem thm:svk-every-group (Her grup bir temel gruptur) {lean="none: the proof needs the theorem of Seifert and van Kampen, which Mathlib does not have"}
Her $G$ grubu için, bir çember buketinden diskler yapıştırılarak yapılan ve $\pi_1(X_G) \cong G$ olan bir $X_G$ uzayı vardır. $G$'nin sonlu bir sunumu varsa $X_G$'nin sonlu sayıda çemberi ve diski vardır.
:::

::: proof
@prop:pres-every-group gereğince $G$'nin bir $\langle S \mid R \rangle$ sunumu vardır. $G$'nin sonlu bir sunumu olduğunda $R$'yi sonlu alın ve boş kelimeyi $R$'den atın; böylece her $r \in R$ için kelime olarak $r \neq 1$ olur. $X_G$, her $r \in R$ kelimesinin $\varphi_r$ ilmeği boyunca bir disk yapıştırılmış $\bigvee_S S^1$ buketi olsun. Buketin grubu $F(S)$'dir (@prop:svk-wedge) ve $[\varphi_r]$, $r$'nin indirgenmiş biçimidir. Birçok disk için @thm:svk-attach-cell gereğince, $h_r$ sabit yollarıyla, $\pi_1(X_G) \cong F(S) / \langle\langle R \rangle\rangle = G$ olur.
:::

::: example ex:svk-cyclic (Devirli bir grup)
Çembere, $z \mapsto z^n$ ilmeği boyunca, yani $a^n$ kelimesinin ilmeği boyunca bir disk yapıştırın. Sonucun grubu $\langle a \mid a^n \rangle \cong \mathbb{Z}/n$'dir. $n = 1$ için bu disktir, $n = 2$ için ise G1'deki gibi projektif düzlemdir. @exr:svk-pseudo-projective $n \ge 3$ durumunu inceler.
:::

@thm:svk-every-group ispatı uzayı bir sunumdan yapar. Bir grubun farklı sunumları farklı uzaylar verir. Örneğin $\langle a \mid \varnothing \rangle$ ve $\langle a, b \mid b \rangle$'nin ikisi de $\mathbb{Z}$'nin sunumudur. Bunlar çemberi ve ikinci bir çember üzerinde bir diski olan çemberi verir; bu iki uzayın homotopi tipi aynıdır. Sonlu iki sunumun aynı grubu verip vermediği karar verilemez olabilir; A3 bununla @sec:pres-word-problem kısmında karşılaşır.

::: check chk:svk-cells
1. İki çemberin buketine, $a^2 b^3$'ün ilmeği boyunca bir disk yapıştırılarak yapılan uzayın grubunu ve bu grubun değişmelileştirmesini bulun.
2. Sabit ilmek boyunca bir disk yapıştırılmış bir nokta olarak $S^2$ küresi, @thm:svk-attach-cell teoreminden hangi grubu alır?
3. Bir $\varphi \colon S^2 \to S^1$ dönüşümü için $Y = S^1 \cup_\varphi D^3$ olsun. $\pi_1(Y)$ nedir?
:::
