---
title: "Evrensel katsayı teoremi"
source: content/G5-algebraic-topology/09-cohomology/05-coh-uct.md
source_hash: "fa8344f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, serbest Abel gruplarından oluşan bir zincir kompleksi için, tam sayı katsayılı homolojinin, $\operatorname{Hom}$ ve $\operatorname{Ext}$ aracılığıyla kohomolojiyi, $\otimes$ ve $\operatorname{Tor}$ aracılığıyla da katsayılı homolojiyi belirlediğini ispatlar.

## Teoremin ifadesi

$C$ bir zincir kompleksi ve $G$ değişmeli bir grup olsun. Bir $\varphi \in \operatorname{Hom}(C_n, G)$ koçevrimi ve bir $z \in C_n$ çevrimi için $\varphi(z)$ değeri, Kısım 9.1'deki hesap gereğince, yalnızca $\varphi$ ve $z$'nin sınıflarına bağlıdır. Demek ki şu homomorfizma vardır:
$$ \operatorname{ev} \colon H^n(C; G) \to \operatorname{Hom}(H_n(C), G) , \qquad \operatorname{ev}[\varphi]([z]) = \varphi(z) . $$ {#eq:coh-evaluation}
Bu doğaldır: bir $f \colon C \to C'$ zincir dönüşümü ve $C'$'nün bir $\varphi$ koçevrimi için $\operatorname{ev}(f^* [\varphi]) = \operatorname{ev}[\varphi] \circ f_*$'dır.

::: theorem thm:coh-uct (Kohomoloji için evrensel katsayı teoremi) {lean="none: Mathlib has no universal coefficient theorem"}
$C$ serbest Abel gruplarından oluşan bir zincir kompleksi ve $G$ değişmeli bir grup olsun. Her $n$ için şu kısa tam dizi vardır:
$$ 0 \to \operatorname{Ext}(H_{n-1}(C), G) \to H^n(C; G) \xrightarrow{\operatorname{ev}} \operatorname{Hom}(H_n(C), G) \to 0 . $$ {#eq:coh-uct}
Bu dizi, serbest zincir komplekslerinin $C \to C'$ zincir dönüşümlerinde doğaldır. Dizi parçalanır, dolayısıyla şu geçerlidir:
$$ H^n(C; G) \cong \operatorname{Hom}(H_n(C), G) \oplus \operatorname{Ext}(H_{n-1}(C), G) , $$
ama parçalanış doğal değildir.
:::

Buna **evrensel katsayı teoremi** (universal coefficient theorem) denir (@fig:coh-uct-diagram). Teorem, serbest olan tekil, simpleksel ve hücresel zincirlere uygulanır. Bir $X$ uzayı için şöyle okunur:
$$ H^n(X; G) \cong \operatorname{Hom}(H_n(X), G) \oplus \operatorname{Ext}(H_{n-1}(X), G) . $$ {#eq:coh-uct-space}

::: figure fig:coh-uct-diagram {fig=g5-coh-uct-diagram width=0.9}
Üç grubun kısa bir tam dizisi olarak evrensel katsayı teoremi. Soldaki grup $H_{n-1}$'in burulmasından, sağdaki grup $H_n$'den gelir. Geri dönen kesikli ok bir parçalanıştır. Parçalanış vardır, ama bir seçime bağlıdır.
:::

## İspat

::: proof
$C$'nin $n$ derecesindeki çevrimleri ve sınırları için $Z_n$ ve $B_n$, içerme dönüşümü için $i_n \colon B_n \to Z_n$ yazın.

1. *Parçalanan bir dizi.* $Z_n$ ve $B_{n-1}$ grupları, $C_n$ ve $C_{n-1}$ serbest gruplarının alt gruplarıdır, dolayısıyla serbesttir (@prop:coh-subgroup-free).
$$ 0 \to Z_n \to C_n \xrightarrow{\partial} B_{n-1} \to 0 $$ {#eq:coh-uct-split}
dizisi tamdır ve $B_{n-1}$ serbest olduğundan parçalanır (@prop:modh-free-splits). $Z$ ve $B$'yi, sınır dönüşümleri sıfır olan zincir kompleksleri olarak görün. O zaman, $\partial \partial = 0$ olduğundan, @eq:coh-uct-split, $B'_n = B_{n-1}$ olmak üzere, zincir komplekslerinin kısa bir $0 \to Z \to C \to B' \to 0$ tam dizisidir.
2. *Dual dizi.* @lem:coh-dual lemmasının 2. maddesi gereğince $0 \to \operatorname{Hom}(B', G) \to \operatorname{Hom}(C, G) \to \operatorname{Hom}(Z, G) \to 0$ dual dizisi tamdır. Dıştaki iki kozincir kompleksinin kosınırları sıfırdır, dolayısıyla kendi kohomolojileridir. @eq:coh-long-exact uzun tam dizisi şöyle okunur:
$$ \cdots \to \operatorname{Hom}(Z_{n-1}, G) \xrightarrow{\delta} \operatorname{Hom}(B_{n-1}, G) \to H^n(C; G) \to \operatorname{Hom}(Z_n, G) \xrightarrow{\delta} \operatorname{Hom}(B_n, G) \to \cdots . $$
3. *Bağlantı dönüşümü.* $\delta$'nın, $i_n^* \varphi = \varphi \circ i_n$ olan $i_n^*$ kısıtlaması olduğunu gösteriyoruz. $\varphi \colon Z_n \to G$ olsun. Onu parçalanışla $\tilde{\varphi} \colon C_n \to G$'ye genişletin. O zaman $\delta \tilde{\varphi} = \tilde{\varphi} \circ \partial_{n+1}$'dir ve $\partial_{n+1}$ değerlerini $B_n \subseteq Z_n$'de alır. Demek ki $\delta \tilde{\varphi}$, $\varphi \circ i_n$'nin $\partial \colon C_{n+1} \to B_n$ boyunca geri çekmesidir. Bağlantı dönüşümünün tanımı gereğince $\delta \varphi = \varphi \circ i_n$'dir.
4. *Çekirdekler ve koçekirdekler.* Uzun tam dizi şu kısa tam diziyi verir:
$$ 0 \to \operatorname{coker} i_{n-1}^* \to H^n(C; G) \to \ker i_n^* \to 0 . $$
$B_n$'yi $0$'a gönderen bir $Z_n \to G$ dönüşümü bir $H_n(C) \to G$ dönüşümüdür, dolayısıyla $\ker i_n^* = \operatorname{Hom}(H_n(C), G)$'dir. $H^n(C; G) \to \ker i_n^*$ dönüşümü bir koçevrimi çevrimlere kısıtlar, dolayısıyla $\operatorname{ev}$'dir. $0 \to B_{n-1} \xrightarrow{i_{n-1}} Z_{n-1} \to H_{n-1}(C) \to 0$ dizisi $H_{n-1}(C)$'nin bir serbest çözülümüdür. Demek ki @def:coh-ext gereğince $\operatorname{coker} i_{n-1}^* = \operatorname{Ext}(H_{n-1}(C), G)$'dir. Bu @eq:coh-uct dizisini verir.
5. *Doğallık ve parçalanış.* Bir $f$ zincir dönüşümü çevrimleri çevrimlere, sınırları sınırlara gönderir. Demek ki 1. ve 4. adımların dizilerini $C'$'nünkilere gönderir ve @eq:coh-long-exact dizisinin doğallığı @eq:coh-uct dizisinin doğallığını verir. $\operatorname{Ext}$ terimi üzerinde $f$, bir serbest çözülümü ötekine gönderir ve @thm:coh-ext-well-defined, dönüşümün $f_*$'ın indüklediği dönüşüm olduğunu gösterir. Parçalanış için $\psi \in \operatorname{Hom}(H_n(C), G)$ olsun, $\psi$'yi $B_n$'yi $0$'a gönderen bir $Z_n \to G$ dönüşümü olarak görün ve onu 1. adımın parçalanışıyla $\tilde{\psi} \colon C_n \to G$'ye genişletin. O zaman, $\partial$ değerlerini $B_n$'de aldığından, $\delta \tilde{\psi} = \tilde{\psi} \circ \partial = \psi \circ \partial = 0$'dır. Demek ki $\tilde{\psi}$ bir koçevrimdir ve $\operatorname{ev}[\tilde{\psi}] = \psi$'dir. $\psi \mapsto [\tilde{\psi}]$ dönüşümü $\operatorname{ev}$'in bir sağ tersidir ve @thm:modh-split gereğince dizi parçalanır.
:::

Adım 5'teki parçalanış, adım 1'deki parçalanışa bağlıdır. Sıradaki örnek, hiçbir parçalanış seçiminin bunları doğal yapamayacağını gösterir. $q \colon \mathbb{R}P^2 \to S^2$, @prop:cw-projective önermesindeki CW yapısının $\mathbb{R}P^1$ $1$-iskeletini bir noktaya çökertsin. $G = \mathbb{Z}/2$ alın.

* $S^2$'de $H_1(S^2) = 0$'dır, dolayısıyla $H^2(S^2; \mathbb{Z}/2) \cong \operatorname{Hom}(H_2(S^2), \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir ve $\operatorname{Ext}$ parçası yoktur.
* $\mathbb{R}P^2$'de $H_2(\mathbb{R}P^2) = 0$'dır, dolayısıyla $H^2(\mathbb{R}P^2; \mathbb{Z}/2) \cong \operatorname{Ext}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir ve $\operatorname{Hom}$ parçası yoktur.
* $H^2(\cdot; \mathbb{Z}/2)$ üzerindeki $q^*$ dönüşümü bir izomorfizmadır. Serbest komplekslerin $q_\sharp \colon C_\bullet(\mathbb{R}P^2, \mathbb{R}P^1) \to C_\bullet(S^2, \mathrm{pt})$ zincir dönüşümü homoloji üzerinde bir izomorfizmadır (@prop:exc-good-pair-quotient), dolayısıyla aşağıdaki @cor:coh-quasi-iso gereğince $H^2(\cdot; \mathbb{Z}/2)$ üzerinde de bir izomorfizmadır. Çiftlerin dizileri gereğince $H^2(S^2, \mathrm{pt}; \mathbb{Z}/2) \to H^2(S^2; \mathbb{Z}/2)$ bir izomorfizmadır ve $H^2(\mathbb{R}P^1; \mathbb{Z}/2) = 0$ olduğundan $H^2(\mathbb{R}P^2, \mathbb{R}P^1; \mathbb{Z}/2) \to H^2(\mathbb{R}P^2; \mathbb{Z}/2)$ örtendir. Mertebesi $2$ olan gruplar arasındaki örten bir dönüşüm bir izomorfizmadır.

Doğal bir parçalanış, $q^*$'ın $H^2(S^2; \mathbb{Z}/2)$'nin $\operatorname{Hom}$ parçasını $H^2(\mathbb{R}P^2; \mathbb{Z}/2)$'nin, $0$ olan $\operatorname{Hom}$ parçasının içine göndermesini gerektirirdi. O zaman $q^* = 0$ olurdu; bu bir çelişkidir. @eq:coh-uct dizisi doğaldır, yalnızca direkt toplam doğal değildir.

Bütün $H_n(C)$'ler serbest ise $\operatorname{Ext}$ terimleri $0$ olur ve $H^n(C; G) \cong \operatorname{Hom}(H_n(C), G)$'dir. $G$, $\mathbb{Q}$ ya da $\mathbb{R}$ gibi karakteristiği $0$ olan bir cisim ise, $G = n G$ olduğundan, sonlu üreteçli $A$ için $\operatorname{Ext}(A, G) = 0$'dır ve $H^n(C; G)$, $H_n(C; G)$'nin dual vektör uzayıdır. $T_n$ sonlu olmak üzere sonlu üreteçli $H_n(C) \cong \mathbb{Z}^{b_n} \oplus T_n$ grupları ve $G = \mathbb{Z}$ için
$$ H^n(C) \cong \mathbb{Z}^{b_n} \oplus T_{n-1} . $$ {#eq:coh-uct-z}
Serbest parça $n$ derecesinde kalır, burulma ise $n - 1$ derecesinden $n$ derecesine çıkar. $\mathbb{R}P^2$ için bu $\mathbb{Z}$, $0$, $\mathbb{Z}/2$, yani Kısım 9.4'ün sonucunu verir.

## Katsayılı homoloji

$\operatorname{Hom}(\cdot, G)$ yerine $\cdot \otimes G$ ile aynı ispat katsayılı homolojiyi verir.

::: theorem thm:coh-uct-homology (Homoloji için evrensel katsayı teoremi) {lean="none: Mathlib has no universal coefficient theorem"}
$C$ serbest Abel gruplarından oluşan bir zincir kompleksi ve $G$ değişmeli bir grup olsun. Her $n$ için şu doğal kısa tam dizi vardır:
$$ 0 \to H_n(C) \otimes G \to H_n(C; G) \to \operatorname{Tor}(H_{n-1}(C), G) \to 0 . $$ {#eq:coh-uct-homology}
Dizi parçalanır, ama parçalanış doğal değildir.
:::

::: proof
Parçalanan @eq:coh-uct-split dizisinin $G$ ile tensör çarpımını alın. @lem:coh-right-exact gereğince elde edilen $0 \to Z \otimes G \to C \otimes G \to B' \otimes G \to 0$ dizisi tamdır. Dıştaki komplekslerin sınırları sıfırdır ve homolojinin uzun tam dizisi (@thm:exc-long-exact) şöyle okunur:
$$ \cdots \to B_n \otimes G \xrightarrow{i_n \otimes 1} Z_n \otimes G \to H_n(C; G) \to B_{n-1} \otimes G \xrightarrow{i_{n-1} \otimes 1} Z_{n-1} \otimes G \to \cdots . $$
@thm:coh-uct ispatının 3. adımındaki gibi, bağlantı dönüşümü $i \otimes 1$'dir. Demek ki kısa bir $0 \to \operatorname{coker}(i_n \otimes 1) \to H_n(C; G) \to \ker(i_{n-1} \otimes 1) \to 0$ tam dizisi elde ederiz. $B_n \to Z_n \to H_n(C) \to 0$'a uygulanan @lem:coh-right-exact gereğince koçekirdek $H_n(C) \otimes G$'dir. Çekirdek @def:coh-tor gereğince $\operatorname{Tor}(H_{n-1}(C), G)$'dir. Doğallık önceki gibi çıkar. 1. adımdaki parçalanışın $C_n \to Z_n$ izdüşümünün $G$ ile tensör çarpımı, diziyi parçalayan bir $H_n(C; G) \to H_n(C) \otimes G$ dönüşümü verir.
:::

$\mathbb{R}P^2$ ve $G = \mathbb{Z}/2$ için teorem, @prop:coh-rp2 önermesindeki gibi $H_2(\mathbb{R}P^2; \mathbb{Z}/2) \cong 0 \oplus \operatorname{Tor}(\mathbb{Z}/2, \mathbb{Z}/2) \cong \mathbb{Z}/2$ verir. Orada bulunan $\sigma + \tau$ sınıfı $\operatorname{Tor}$ parçasıdır.

::: corollary cor:coh-quasi-iso (Homoloji üzerinde izomorfizma olan zincir dönüşümleri) {lean="none: the proof needs the universal coefficient theorem, which Mathlib does not have"}
$f \colon C \to C'$, serbest Abel gruplarından oluşan zincir komplekslerinin, her $n$ için $f_* \colon H_n(C) \to H_n(C')$ bir izomorfizma olacak biçimde bir zincir dönüşümü olsun. O zaman her $G$ değişmeli grubu ve her $n$ için $f^* \colon H^n(C'; G) \to H^n(C; G)$ ve $f_* \colon H_n(C; G) \to H_n(C'; G)$ dönüşümleri izomorfizmadır.
:::

::: proof
Doğallık gereğince $f$, $C'$ için olan @eq:coh-uct dizisini $C$ için olana gönderir. Dıştaki terimler üzerindeki dönüşümler, $H_n$ ve $H_{n-1}$ üzerindeki $f_*$ izomorfizmalarınca indüklenir, dolayısıyla izomorfizmadır. Uçlarda sıfırlarla uygulanan beş lemması (@prop:exc-five-lemma) gereğince ortadaki $f^*$ dönüşümü bir izomorfizmadır. Aynı argüman @eq:coh-uct-homology için de işler.
:::

@thm:shom-simplicial-singular teoremindeki zincir dönüşümüyle, katsayılı simpleksel ve tekil homoloji ve kohomoloji aynıdır ve @prop:coh-cellular önermesinin 1. maddesinin ispatı tamamlanır. Bölüm 8, hücresel ve tekil zincirler arasında bir zincir dönüşümü vermez. Demek ki katsayılı hücresel homoloji için parçalanan diziler, @prop:coh-cellular önermesinin 2. maddesindeki gibi, tekil gruplarla yalnızca soyut bir izomorfizma verir.

## İki algoritma

::: algorithm alg:coh-coboundary (Kosınır matrislerinden kohomoloji)
1. girdi: sonlu ve serbest bir zincir kompleksinin $\partial_n$ sınır matrisleri; $c_n$, $n$-hücrelerin sayısıdır
2. her $n$ için $\delta^n$, $\partial_{n+1}$'in devriği, yani $c_{n+1}$ satırlı ve $c_n$ sütunlu bir matris olsun
3. her $\delta^n$'nin Smith normal biçimini, $r_n$ rankıyla ve $d_1, \dots, d_{r_n}$ değişmez çarpanlarıyla hesaplayın
4. $d_i$'ler $\delta^{n-1}$'inkiler olmak üzere $H^n = \mathbb{Z}^{c_n - r_n - r_{n-1}} \oplus \bigoplus_{d_i > 1} \mathbb{Z}/d_i$'yi döndürün
:::

$\ker \delta^n$ koçevrimlerinin rankı $c_n - r_n$'dir ve $\operatorname{im} \delta^{n-1}$ kosınırlarının rankı $r_{n-1}$'dir. $\delta^{n-1}$'in Smith biçimi, @thm:shom-snf-homology teoremindeki gibi, bölüm grubunun burulmasının $\mathbb{Z}/d_i$'ler olduğunu gösterir. $\mathbb{Z}/p$ üzerinde aynı adımlar $\mathbb{Z}/p$ cismi üzerindeki ranklarla işler.

::: algorithm alg:coh-uct (Homolojiden kohomoloji)
1. girdi: serbest bir zincir kompleksinin $H_n = \mathbb{Z}^{b_n} \oplus \bigoplus_i \mathbb{Z}/t_{n,i}$ homoloji grupları ve $\mathbb{Z}$ ya da $\mathbb{Z}/m$ olan bir $G$ grubu
2. her $n$ için $\operatorname{Hom}(H_n, G)$'yi, $G^{b_n}$ ile her $i$ için $\operatorname{Hom}(\mathbb{Z}/t_{n,i}, G)$'nin toplamı olarak, @prop:modh-hom-cyclic ile hesaplayın
3. $\operatorname{Ext}(H_{n-1}, G)$'yi, $\operatorname{Ext}(\mathbb{Z}/t_{n-1,i}, G)$'lerin toplamı olarak, @prop:coh-ext-cyclic ile hesaplayın
4. @thm:coh-uct gereğince $H^n(G) = \operatorname{Hom}(H_n, G) \oplus \operatorname{Ext}(H_{n-1}, G)$'yi döndürün
:::

`examples/G5/cohomology` paketi, `Cohomology` metodu ve `UCT` fonksiyonuyla iki algoritmayı da izler. Bölüm 6'nın geri gelen uzayları için $\mathbb{Z}$, $\mathbb{Z}/2$, $\mathbb{Z}/3$ ve $\mathbb{Z}/5$ katsayılarıyla aynı sonucu verirler:

| Uzay | $H_0, H_1, H_2$ | $H^0, H^1, H^2$ | $\mathbb{Z}/2$ ile $H^0, H^1, H^2$ |
| --- | --- | --- | --- |
| simit | $\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$ | $\mathbb{Z}, \mathbb{Z}^2, \mathbb{Z}$ | $\mathbb{Z}/2, (\mathbb{Z}/2)^2, \mathbb{Z}/2$ |
| $\mathbb{R}P^2$ | $\mathbb{Z}, \mathbb{Z}/2, 0$ | $\mathbb{Z}, 0, \mathbb{Z}/2$ | $\mathbb{Z}/2, \mathbb{Z}/2, \mathbb{Z}/2$ |
| Klein şişesi | $\mathbb{Z}, \mathbb{Z} \oplus \mathbb{Z}/2, 0$ | $\mathbb{Z}, \mathbb{Z}, \mathbb{Z}/2$ | $\mathbb{Z}/2, (\mathbb{Z}/2)^2, \mathbb{Z}/2$ |
| $S^1 \vee S^1$ | $\mathbb{Z}, \mathbb{Z}^2, 0$ | $\mathbb{Z}, \mathbb{Z}^2, 0$ | $\mathbb{Z}/2, (\mathbb{Z}/2)^2, 0$ |

Program $\delta \delta = 0$ olduğunu da bu komplekslerde, simidin $7$ köşeli ve $\mathbb{R}P^2$'nin $6$ köşeli üçgenlemelerinde ve Kısım 9.6'daki projektif uzaylarda ve mercek uzaylarında kontrol eder.

::: check chk:coh-uct
1. Bir uzay için $H_0 = \mathbb{Z}$, $H_1 = \mathbb{Z}^2 \oplus \mathbb{Z}/3$, $H_2 = \mathbb{Z}/4$ ve $n \ge 3$ için $H_n = 0$'dır. Bütün $n$'ler için $H^n$'yi bulun.
2. Aynı uzay için $H^n(\cdot; \mathbb{Z}/2)$ ve $H_n(\cdot; \mathbb{Z}/2)$'yi bulun.
3. Teorem neden $C_n$ gruplarının serbest olmasını gerektirir? İspatın 1. adımına bakın.
:::
