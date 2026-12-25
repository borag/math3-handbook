---
title: "Alt gruplar"
source: content/A10-homological-algebra/06-group-cohomology/06-grco-subgroups.md
source_hash: "a2de1ed8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kısıtlama

$H$, $G$'nin bir alt grubu ve $P \to \mathbb{Z}$, $\mathbb{Z}[G]$ üzerinde bir projektif çözülüm olsun. $\mathbb{Z}[G]$ halkası, her $Hx$ yan kümesinde tek bir taban elemanı olan, serbest bir sol $\mathbb{Z}[H]$-modülüdür. Demek ki $P$, $\mathbb{Z}[H]$ üzerinde de bir projektif çözülümdür. $G$-modüllerinin bir homomorfizması $H$-modüllerinin de bir homomorfizmasıdır, dolayısıyla
$$ \operatorname{Hom}_G(P, A) \subseteq \operatorname{Hom}_H(P, A) . $$ {#eq:grco-restriction}
Bu içermenin kohomoloji üzerindeki $\operatorname{res}\colon H^n(G, A) \to H^n(H, A)$ dönüşümüne **grup kohomolojisinde kısıtlama** (restriction) denir. Bu dönüşüm $0$ derecesinde $A^G \subseteq A^H$ içermesidir. $H$'nin bar çözülümü $G$'ninkinin bir alt kompleksidir ve içerme, $\mathbb{Z}[H]$ üzerinde çözülümlerin bir dönüşümüdür. Demek ki kozincirler üzerinde $\operatorname{res}$, $G^n$ üzerindeki bir fonksiyonu $H^n$'ye kısıtlar. Bağlantı dönüşümleriyle değişmelidir, çünkü @eq:grco-restriction $A$'da doğaldır. $f$, $A$'nın $G$ ile bir $E$ genişlemesinin çarpan kümesiyse kısıtlaması, $E$'nin, $A$'nın $H$ ile bir genişlemesi olan $\pi^{-1}(H)$ alt grubuna aittir.

## Shapiro lemması

Şimdi $B$ bir $H$-modülü olsun. **Koindüklenmiş modül** (coinduced module) şu $G$-modülüdür:
$$ \operatorname{Coind}_H^G B = \operatorname{Hom}_H(\mathbb{Z}[G], B) = \{ \varphi\colon G \to B : \varphi(hx) = h\varphi(x) \text{ şu elemanların her biri için: } h \in H \} , \qquad (g\varphi)(x) = \varphi(xg) . $$ {#eq:grco-coinduced}
Böyle bir $\varphi$, $Hx$ yan kümelerinin temsilcileri üzerindeki değerleriyle verilir, dolayısıyla $\operatorname{Coind}_H^GB$, her yan küme için bir tane olmak üzere $B$'nin kopyalarının bir çarpımıdır. $G$ grubu kopyaların yerlerini değiştirir (@fig:grco-shapiro). $H = 1$ için bu, bütün $G \to B$ fonksiyonlarının modülüdür. Sıradaki teorem **Shapiro lemması** (Shapiro's lemma) olarak bilinir.

::: figure fig:grco-shapiro {fig=a10-grco-shapiro width=0.95}
$G = C_6$ ve $H = \{1, s^3\}$ için, aşikâr bir $B$ $H$-modülüyle koindüklenmiş modül. İçindeki bir fonksiyon $H$'nin her yan kümesi üzerinde sabittir, dolayısıyla üç değerden oluşur. $s$ üreteci değerleri bir çember boyunca ilerletir. $G$'nin sabit bıraktığı bir fonksiyonun bir tek değeri vardır ve bu değer $B$'nin bir elemanıdır.
:::

::: theorem thm:grco-shapiro (Shapiro lemması)
$H$, $G$'nin bir alt grubu ve $B$ bir $H$-modülü olsun. Bütün $n$ için
$$ H^n(G, \operatorname{Coind}_H^G B) \cong H^n(H, B) , \qquad H_n(G, \mathbb{Z}[G] \otimes_H B) \cong H_n(H, B) . $$
Birinci izomorfizma, $H$'ye kısıtlama ve ardından $H$-modüllerinin $\varphi \mapsto \varphi(1)$ homomorfizmasının dönüşümüdür.
:::

::: proof
$P \to \mathbb{Z}$, $\mathbb{Z}[G]$ üzerinde bir projektif çözülüm olsun. $\Phi \in \operatorname{Hom}_G(P_n, \operatorname{Coind}_H^GB)$'ye $\Psi(p) = \Phi(p)(1)$'i karşılık getirin. Bu $H$-doğrusaldır, çünkü $\Phi(hp)(1) = (h\Phi(p))(1) = \Phi(p)(h) = h\Phi(p)(1)$'dir. Tersine, $\Psi$, $H$-doğrusal olsun ve $\Phi(p)(x) = \Psi(xp)$ koyun. O zaman $\Phi(p)(hx) = h\Phi(p)(x)$ ve $\Phi(gp)(x) = \Psi(xgp) = (g\Phi(p))(x)$'tir. İki karşılık getirme birbirinin tersidir, çünkü $\Phi(p)(x) = (x\Phi(p))(1) = \Phi(xp)(1)$'dir. Diferansiyellerle değişmelidirler. Demek ki $\operatorname{Hom}_G(P, \operatorname{Coind}_H^GB)$ ve $\operatorname{Hom}_H(P, B)$ kompleksleri izomorftur ve izomorfizma son iddiadaki izomorfizmadır. Homoloji için $P \otimes_G (\mathbb{Z}[G] \otimes_H B) = P \otimes_H B$'dir.
:::

::: lean thm:grco-shapiro
:::

::: corollary cor:grco-coinduced-acyclic (Koindüklenmiş modüller asikliktir) {lean="none: the proof is long and is left to a later pass"}
Bütün $G \to B$ fonksiyonlarının $\operatorname{Coind}_1^GB$ modülü için $n \geq 1$ iken $H^n = 0$'dır. Her $A$ $G$-modülü, $a \mapsto (x \mapsto xa)$ ile $\operatorname{Coind}_1^GA$'nın bir alt modülüdür.
:::

::: proof
Aşikâr grubun kohomolojisi pozitif derecelerde $0$'dır. Dönüşüm birebirdir, çünkü $x = 1$, $a$'yı verir. $G$-doğrusaldır, çünkü $ga$, $x \mapsto xga$'ya gider.
:::

Demek ki dereceleri kaydırabiliriz: $n \geq 2$ için $H^n(G, A) \cong H^{n-1}(G, \operatorname{Coind}_1^GA/A)$'dır (@prop:drvf-shifting). $[G : H]$ indeksi sonlu olsun. $b \in B$ için, her $h \in H$'de $hb$ ve $H$'nin dışında $0$ olan fonksiyonu alın. Bu fonksiyonlar $B$'nin bir kopyasını oluşturur ve onun ötelenmişleri bir $\mathbb{Z}[G] \otimes_H B \cong \operatorname{Coind}_H^GB$ izomorfizması verir. Özel olarak $\mathbb{Z}[G/H]$ permütasyon modülü için $H^n(G, \mathbb{Z}[G/H]) \cong H^n(H, \mathbb{Z})$'dir.

## Kokısıtlama

$H$'nin indeksi sonluysa öteki yönde bir dönüşüm vardır. $a \in A^H$ için $\sum_{gH \in G/H} ga$ elemanı temsilcilere bağlı değildir ve $G$ onu sabit bırakır. Aynı biçimde $f \in \operatorname{Hom}_H(P_n, A)$ olsun ve şöyle koyun:
$$ (\operatorname{Tr} f)(p) = \sum_{gH \in G/H} g f(g^{-1}p) . $$ {#eq:grco-transfer}
$g$ yerine, $h \in H$ olmak üzere $gh$ konursa $ghf(h^{-1}g^{-1}p) = gf(g^{-1}p)$'dir. Demek ki toplam iyi tanımlıdır. $x \in G$ için, $g' = x^{-1}g$ ile $(\operatorname{Tr}f)(xp) = \sum xg' f(g'^{-1}p)$'dir, dolayısıyla $\operatorname{Tr} f$, $G$-doğrusaldır. $f \mapsto fd$ ile değişmelidir. Kohomoloji üzerindeki dönüşüm, $\operatorname{cor}\colon H^n(H, A) \to H^n(G, A)$ **kokısıtlama**sıdır (corestriction). $A$'da doğaldır ve bağlantı dönüşümleriyle değişmelidir. @fig:grco-transfer içindeki resim $0$ derecesini gösterir.

::: figure fig:grco-transfer {fig=a10-grco-transfer width=0.95}
Bir altıgen üzerindeki fonksiyonlara etki eden $G = C_6$ ve $H = \{1, s^3\}$ için yan kümeler üzerinden toplam. Solda: $H$-simetrisi olan, dolayısıyla karşılıklı köşelerde eşit değerler alan bir fonksiyon. Ortada: onun $1$, $s$, $s^2$ altındaki üç ötelenmişi. Sağda: bunların toplamı; bu sabittir. Fonksiyon baştan sabitse toplam bu fonksiyonun $3$ katıdır.
:::

::: theorem thm:grco-cor-res (Kısıtlama ve kokısıtlama) {lean="none: Mathlib has no corestriction on group cohomology in all degrees"}
$H$, $G$'nin sonlu indeksli bir alt grubu olsun. O zaman $\operatorname{cor} \circ \operatorname{res}\colon H^n(G, A) \to H^n(G, A)$, $[G : H]$ ile çarpmadır.
:::

::: proof
$f \in \operatorname{Hom}_G(P_n, A)$ olsun. O zaman bütün $g$ için $gf(g^{-1}p) = f(p)$'dir, dolayısıyla $\operatorname{Tr}f = [G : H]f$'dir.
:::

Sonlu bir $G$ ve $H = 1$ için bu, yine @cor:grco-annihilate sonucudur, çünkü $n \geq 1$ için $H^n(1, A) = 0$'dır. Bir Sylow alt grubu için daha fazlasını söyler. Bir $M$ değişmeli grubu için $M(p)$, mertebesi $p$'nin bir kuvveti olan elemanların alt grubu olsun.

::: corollary cor:grco-sylow (Sylow alt grupları) {lean="none: the statement uses corestriction on group cohomology in all degrees, which Mathlib does not have"}
$G$ sonlu, $n \geq 1$ ve $P$, $G$'nin bir Sylow $p$-alt grubu olsun. O zaman $H^n(G, A)$, $\lvert G \rvert$'yi bölen $p$ asalları için $H^n(G, A)(p)$ gruplarının direkt toplamıdır. $P$'ye kısıtlama $H^n(G, A)(p)$ üzerinde birebirdir. Demek ki bir sınıf, her $p$ için tek bir Sylow alt grubuna kısıtlaması $0$ olduğunda $0$'dır.
:::

::: proof
$H^n(G, A)$ grubunu $\lvert G \rvert$ sıfırlar, dolayısıyla bu $p$'ler için $p$-parçalarının toplamıdır. $x$, $\operatorname{res}(x) = 0$ olmak üzere $p$-parçasında olsun. O zaman $[G : P]x = 0$'dır. $x$'in mertebesi $p$'nin bir kuvvetidir ve $[G : P]$, $p$ ile bölünmez. Demek ki $x = 0$'dır. Son iddia için $x = \sum x_p$ olsun. $x_q$'nun $P$'ye kısıtlaması, $p$'nin bir kuvvetinin sıfırladığı $H^n(P, A)$'dadır, dolayısıyla $q \neq p$ için $0$'dır. Demek ki $P$ üzerinde $\operatorname{res}(x_p) = \operatorname{res}(x) = 0$'dır ve $x_p = 0$'dır.
:::

::: example ex:grco-sylow-split (Parçalanma bir Sylow alt grubunda görülür)
$E$ sonlu bir grup, $A$ mertebesi $p$'nin bir kuvveti olan değişmeli bir normal alt grup ve $G = E/A$ olsun. $S/A$, $G$'nin bir Sylow $p$-alt grubu olsun. $H^2(G, A)$ grubunu $p$'nin bir kuvveti sıfırlar, dolayısıyla grup kendi $p$-parçasıdır. Demek ki $E$'nin sınıfı ancak ve ancak $S/A$'ya kısıtlaması $0$ ise $0$'dır. @thm:grco-extensions gereğince $A$'nın $E$'de ancak ve ancak $S$'de bir tümleyeni varsa bir tümleyeni vardır ve $S$, $E$'nin bir Sylow $p$-alt grubudur. Bu, Gaschütz'ün bir teoremidir [@gaschutz1952].

Örneğin $A$, mertebesi $24$ olan $\mathrm{SL}_2(\mathbb{F}_3)$ grubunun $\{1, -1\}$ alt grubu olsun. Onun Sylow $2$-alt grubu $Q_8$'dir ve $A$'nın bunun içinde tümleyeni yoktur. Demek ki $\mathrm{SL}_2(\mathbb{F}_3)$, $A$ üzerinde parçalanmaz.
:::

::: check chk:grco-subgroups
1. $C_2$ grubu $\mathbb{Z}^2$'nin iki koordinatının yerlerini değiştirir. @thm:grco-shapiro teoremini kullanarak bütün $n$ için $H^n(C_2, \mathbb{Z}^2)$'yi bulun.
2. Aşikâr modül ve sonlu indeksli bir $H$ alt grubu için $\operatorname{cor}\colon H^0(H, \mathbb{Z}) \to H^0(G, \mathbb{Z})$ nedir?
3. $G = S_3$ ve $A$, $\mathbb{F}_2$ üzerinde bir vektör uzayı olsun. $H^n(S_3, A)$'daki bir sınıfın $0$ olup olmadığını hangi alt grup belirler?
:::
