---
title: Çözümler
source: content/A5-galois-theory/06-galois-fundamental-theorem/solutions.md
source_hash: "2f72e41b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ftgt-group
1. Parçalanma cismi $\mathbb{Q}(i)$'dir ve $\operatorname{Gal}_{\mathbb{Q}}(x^2 + 1) = \{1, \kappa\} \cong \mathbb{Z}/2$'dir. Burada karmaşık eşlenik alma $\kappa$, $i$ ile $-i$'nin yerini değiştirir. $\mathbb{R}$ üzerinde parçalanma cismi $\mathbb{C}$'dir ve grup yine mertebesi 2 olan $\{1, \kappa\}$'dir.
2. Karmaşık eşlenik alma $\zeta$'yı $\bar\zeta = \zeta^{-1} = \zeta^6$'ya gönderir, yani bu dönüşüm $\sigma_6$'dır. $6^2 = 36 \equiv 1 \pmod 7$ olduğu için mertebesi 2'dir.
3. $V_4$ grubunun dört kök üzerinde $\{\pm\sqrt 2\}$ ve $\{\pm\sqrt 3\}$ olmak üzere iki yörüngesi vardır. Grup geçişli değildir, bu yüzden madde 2'ye göre polinom indirgenebilirdir.
:::

::: answer chk:ftgt-fixed
1. $\sqrt 6 = \sqrt 2\sqrt 3$ olduğu için $\sigma\tau(a) = c_0 - c_1\sqrt 2 - c_2\sqrt 3 + c_3\sqrt 6$ olur. Bu, ancak ve ancak $c_1 = c_2 = 0$ ise $a$'ya eşittir. Demek ki sabit cisim $\mathbb{Q}(\sqrt 6)$'dır.
2. $\zeta + \sigma_6(\zeta) = \zeta + \zeta^{-1} = 2\cos(2\pi/7)$. @thm:ftgt-artin gereğince $[L : L^H] = 2$, dolayısıyla $[L^H : \mathbb{Q}] = 6/2 = 3$.
3. $k = 0$ ve $k = 1$ için bağıntı $c_1 + c_2 = 0$ ve $2c_1 + 3c_2 = 0$ verir. Determinant $3 - 2 = 1 \neq 0$ olduğu için $c_1 = c_2 = 0$.
:::

::: answer chk:ftgt-galois
1. Evet. Dört kökü $\pm\sqrt 2$, $\pm i$ birbirinden farklı olan $(x^2 - 2)(x^2 + 1)$ polinomunun parçalanma cismidir.
2. $a = \sqrt 2 + \sqrt 3 + \sqrt 6$ olsun. O zaman $\sigma(a) = -\sqrt 2 + \sqrt 3 - \sqrt 6$ ve $a - \sigma(a) = 2\sqrt 2 + 2\sqrt 6 \neq 0$. Bir rasyonel sayı her otomorfizma tarafından sabit kalır, bu yüzden $a \notin \mathbb{Q} = L^G$.
3. $\omega\theta$'nın $S_3$ altındaki yörüngesi $\{\theta, \omega\theta, \omega^2\theta\}$'dır, yani $x^3 - 2$'nin üç köküdür. Bu yüzden minimal polinomu $(x - \theta)(x - \omega\theta)(x - \omega^2\theta) = x^3 - 2$'dir.
:::

::: answer chk:ftgt-fundamental
1. $S_3$'ün altı alt grubu vardır, dolayısıyla $K$ ve $L$ dahil altı ara cisim vardır. Normal alt gruplar $\{1\}$, $A_3$ ve $S_3$'tür, bu yüzden cisimlerden üçü $K$ üzerinde Galois'dır: $L$, $A_3$ tarafından sabit bırakılan kuadratik cisim ve $K$.
2. $\lvert\operatorname{Gal}(L/E)\rvert = [L : E] = 12/3 = 4$.
3. $\mathbb{Q}(\sqrt 2) = L^{\langle\tau\rangle}$ ve $\mathbb{Q}(\sqrt 6) = L^{\langle\sigma\tau\rangle}$. $\tau$ ve $\sigma\tau$ tarafından üretilen alt grup $V_4$'ün tamamıdır, bu yüzden $\mathbb{Q}(\sqrt 2) \cap \mathbb{Q}(\sqrt 6) = L^{V_4} = \mathbb{Q}$. $\langle\tau\rangle \cap \langle\sigma\tau\rangle$ kesişimi $\{1\}$'dir, bu yüzden bileşik cisim $L$'dir.
:::

::: answer chk:ftgt-worked
1. Yörünge $\{\sqrt 2 + \sqrt 3, -\sqrt 2 + \sqrt 3\}$'tür ve toplamı $2\sqrt 3$'tür. Bu toplam $\mathbb{Q}(\sqrt 3) = L^{\langle\sigma\rangle}$'yı üretir.
2. $\theta + \omega\theta = (1 + \omega)\theta = -\omega^2\theta$ ve $(-\omega^2\theta)^3 = -\omega^6\theta^3 = -2$. Yani $x^3 + 2$'nin bir köküdür.
3. $\sqrt{-7} = 2\eta + 1$ ve $\eta = \zeta + \zeta^2 + \zeta^4$ olduğu için $\{1, \sigma_2, \sigma_4\}$ tarafından sabit kalır. $\cos(2\pi/7) = (\zeta + \zeta^6)/2$ sayısı $\{1, \sigma_6\}$ tarafından sabit kalır.
:::

::: answer chk:ftgt-x4-minus-2
1. $\sigma^3\tau$, $\delta \mapsto \sigma^3(\delta) = -i\delta$ ve $i \mapsto -i$ olarak gönderir. Yani $\sigma^3\tau((1 - i)\delta) = (1 + i)(-i\delta) = (1 - i)\delta$. $((1 - i)\delta)^4 = (-2i)^2 \cdot 2 = -8$ olduğu için minimal polinomu $x^4 + 8$'dir.
2. $\mathbb{Q}(\sqrt 2)$, $\langle\sigma^2, \tau\rangle$'ya karşılık gelir. Mertebesi 2 olan alt grupları $\langle\sigma^2\rangle$, $\langle\tau\rangle$ ve $\langle\sigma^2\tau\rangle$'dur ve cisimleri sırasıyla $\mathbb{Q}(\sqrt 2, i)$, $\mathbb{Q}(\delta)$ ve $\mathbb{Q}(i\delta)$'dir.
3. $\langle\sigma^2\tau\rangle$ alt grubu normal değildir. Somut olarak $\sigma(i\delta) = i \cdot i\delta = -\delta$, yani $\sigma$, $\mathbb{Q}(i\delta)$'yı $i\delta$'yı içermeyen gerçek cisim $\mathbb{Q}(\delta)$'ya gönderir.
:::

::: answer chk:ftgt-consequences
1. $[L^P : \mathbb{R}] = [G : P] = 2^km/2^k = m$ ve $m$ tek sayıdır.
2. Hayır. $c = 2\cos(2\pi/7)$ sayısının minimal polinomu $x^3 + x^2 - 2x - 1$'dir (@exr:ftgt-zeta7-real). Parçalanma cismi $\mathbb{Q}(c)$'dir ve bu cisim, değişmeli $\operatorname{Gal}(\mathbb{Q}(\zeta_7)/\mathbb{Q})$ grubunun bir normal alt grubunun sabit cismidir. Derecesi 3'tür, 2'nin kuvveti değildir.
3. $L = \mathbb{Q}(\sqrt 2)$ ve $F = \mathbb{Q}(i)$ alın. O zaman $L \cap F \subseteq \mathbb{R} \cap \mathbb{Q}(i) = \mathbb{Q}$, dolayısıyla $[\mathbb{Q}(\sqrt 2, i) : \mathbb{Q}(i)] = [L : \mathbb{Q}] = 2$.
:::

## Alıştırmalar

::: solution exr:ftgt-x2-minus-3
$\mathbb{Q}$ üzerinde parçalanma cismi 2 dereceli $\mathbb{Q}(\sqrt 3)$'tür ve grup, iki kökün yerini değiştiren $\sqrt 3 \mapsto -\sqrt 3$ ile üretilen $\mathbb{Z}/2$'dir. $\mathbb{Q}(\sqrt 3)$ üzerinde polinom parçalanır, bu yüzden grup aşikârdır ve iki kökü de sabit bırakır. $\mathbb{Q}(\sqrt 2)$ üzerinde polinom indirgenemezdir, çünkü @prop:ftgt-v4 gereğince $\sqrt 3 \notin \mathbb{Q}(\sqrt 2)$. Bu yüzden grup, $\mathbb{Q}$ üzerindeki gibi köklerin yerini değiştiren $\mathbb{Z}/2$'dir.
:::

::: solution exr:ftgt-galois-or-not
- @prop:ftgt-v4 gereğince $\mathbb{Q}(\sqrt 2 + \sqrt 3) = \mathbb{Q}(\sqrt 2, \sqrt 3)$ ve bu, $(x^2 - 2)(x^2 - 3)$'ün parçalanma cismidir. Galois.
- $\mathbb{Q}(\sqrt[3]{5})$ cismi $\mathbb{R}$ içindedir ve $x^3 - 5$'in diğer iki kökü gerçek değildir. Normal değildir, dolayısıyla Galois değildir.
- $E = \mathbb{Q}(i, \sqrt[3]{2})$ cisminin derecesi 6'dır, çünkü $\mathbb{Q}(\sqrt[3]{2})$ gerçek ve 3 dereceli, $i$ ise gerçek değildir. $E$, $\omega\sqrt[3]{2}$'yi içerseydi $\omega$'yı ve $2\omega + 1 = i\sqrt 3$'ü, dolayısıyla $\sqrt 3$'ü de içerirdi. O zaman $E \supseteq \mathbb{Q}(\sqrt[3]{2}, \omega, i)$ olurdu ve bunun derecesi 12'dir, çünkü @prop:ftgt-s3 önermesindeki listeye göre $i \notin \mathbb{Q}(\sqrt[3]{2}, \omega)$. Yani $E$ normal değildir, Galois değildir.
- $\mathbb{Q}(e^{2\pi i/5})$, kökleri farklı olan $x^5 - 1$'in parçalanma cismidir. Galois.
- $\mathbb{F}_9$, $\mathbb{F}_3$ üzerinde kökleri farklı olan $x^9 - x$'in parçalanma cismidir. Galois'dır ve grubu Frobenius dönüşümüyle üretilen $\mathbb{Z}/2$'dir.
:::

::: solution exr:ftgt-fourth-root-2
Bir otomorfizma $\delta$'yı $x^4 - 2$'nin gerçek cisim $\mathbb{Q}(\delta)$ içindeki bir köküne, yani $\pm\delta$'ya gönderir. Her iki seçim de otomorfizma verir, bu yüzden $\operatorname{Aut}(\mathbb{Q}(\delta)/\mathbb{Q}) = \{1, \varepsilon\}$ ve $\varepsilon(\delta) = -\delta$. Sabit cisim $\delta^2 = \sqrt 2$'yi içerir. @thm:ftgt-artin gereğince $\mathbb{Q}(\delta)$ içindeki indeksi 2'dir, yani $\mathbb{Q}$ üzerinde derecesi 2'dir ve bu cisim $\mathbb{Q}(\sqrt 2)$'dir.

Dört koşulun hiçbiri sağlanmaz. (a) ve (b): $i\delta$ eksik olduğu için genişleme normal değildir, dolayısıyla hiçbir polinomun parçalanma cismi değildir. (c): grubun mertebesi $2 \neq 4$'tür. (d): sabit cisim $\mathbb{Q}(\sqrt 2) \neq \mathbb{Q}$'dur.
:::

::: solution exr:ftgt-orbit-v4
$\sigma$ ve $\tau$ ikisi de $\sqrt 6$'nın işaretini değiştirdiği için dört otomorfizma $\sqrt 2 + \sqrt 6$'yı sırasıyla $\sqrt 2 + \sqrt 6$, $-\sqrt 2 - \sqrt 6$, $\sqrt 2 - \sqrt 6$ ve $-\sqrt 2 + \sqrt 6$'ya gönderir. Bunlar dört farklı sayıdır. @prop:ftgt-orbit-minpoly gereğince minimal polinom
$$ \bigl(x^2 - (\sqrt 2 + \sqrt 6)^2\bigr)\bigl(x^2 - (\sqrt 2 - \sqrt 6)^2\bigr) = (x^2 - 8 - 4\sqrt 3)(x^2 - 8 + 4\sqrt 3) = (x^2 - 8)^2 - 48 = x^4 - 16x^2 + 16 . $$
Derecesi 4'tür, bu yüzden $\sqrt 2 + \sqrt 6$, $L$'yi üretir. $\sqrt 2\sqrt 3 = \sqrt 6$ elemanı $1$ ve $\sigma\tau$ tarafından sabit kalır, $\sigma$ ve $\tau$ tarafından yerinden oynatılır.
:::

::: solution exr:ftgt-zeta7-real
Karmaşık eşlenik alma $\zeta$'yı $\bar\zeta = \zeta^{-1} = \zeta^6$'ya gönderir, yani $\sigma_6$'dır ve $c = \zeta + \zeta^6$'yı sabit bırakır. $\sigma_a$ altında $c \mapsto \zeta^a + \zeta^{-a} = 2\cos(2\pi a/7)$. $a = 1, \dots, 6$ için bu, üç farklı değer $c_k = \zeta^k + \zeta^{-k}$, $k = 1, 2, 3$ verir; bu, alıştırmadaki yörüngedir. @prop:ftgt-orbit-minpoly gereğince $c$'nin derecesi 3'tür ve bu, $\langle\sigma_6\rangle$'nın indeksidir. Demek ki $\mathbb{Q}(c) = L^{\langle\sigma_6\rangle}$.

Yörüngenin toplamı $\zeta + \dots + \zeta^6 = -1$'dir. İkili çarpımlar
$$ c_1c_2 = \zeta + \zeta^3 + \zeta^4 + \zeta^6, \quad c_1c_3 = \zeta^2 + \zeta^3 + \zeta^4 + \zeta^5, \quad c_2c_3 = \zeta + \zeta^2 + \zeta^5 + \zeta^6 , $$
ve toplamları $2(\zeta + \dots + \zeta^6) = -2$'dir. Çarpım $c_1c_2c_3 = (\zeta + \zeta^3 + \zeta^4 + \zeta^6)(\zeta^3 + \zeta^4) = 2 + (\zeta + \dots + \zeta^6) = 1$'dir. Böylece minimal polinom şudur:
$$ x^3 + x^2 - 2x - 1 . $$
:::

::: solution exr:ftgt-three-quadratics
@ex:ftgt-compositum gereğince $L = \mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5)$ cisminin derecesi 8'dir ve $G = \operatorname{Gal}(L/\mathbb{Q})$ grubunun mertebesi 8'dir. Bir otomorfizma $\sqrt 2$, $\sqrt 3$, $\sqrt 5$'in her birini kendisine ya da eksilisine gönderir ve bu üç işaret otomorfizmayı belirler. Yani $G$, 8 işaret değişiminin grubudur ve $G \cong (\mathbb{Z}/2)^3$.

$G$'yi $\mathbb{F}_2^3$ vektör uzayı olarak yazın. İndeksi 2 olan bir alt grup, örten bir $G \to \mathbb{Z}/2$ homomorfizmasının çekirdeğidir ve bunlar $\mathbb{F}_2^3$ üzerindeki 7 sıfırdan farklı doğrusal formdur. Demek ki indeksi 2 olan 7 alt grup vardır ve $L$'nin 7 kuadratik alt cismi vardır. $d = 2, 3, 5, 6, 10, 15, 30$ için $\sqrt d$ sayıları $\sqrt 2$, $\sqrt 3$, $\sqrt 5$'in çarpımlarıdır, bu yüzden $L$ içindedir. Bu $d$ sayılarından hiçbir ikisinin oranı bir kare değildir, dolayısıyla yedi $\mathbb{Q}(\sqrt d)$ cismi birbirinden farklıdır ve kuadratik alt cisimlerin hepsi bunlardır.

`TestExerciseThreeQuadratics` testi `Correspondence` fonksiyonuna $\pm\sqrt 2, \pm\sqrt 3, \pm\sqrt 5$ köklerini ve üç işaret değişimini verir. 16 alt grup bulur: mertebesi 1 olan 1, mertebesi 2 olan 7, mertebesi 4 olan 7 ve mertebesi 8 olan 1. Mertebesi 4 olan 7 alt grup için minimal polinomları $x^2 + bx + c$ olan üreteçler bulur. $b^2 - 4c$ sayılarının kareden arınmış kısımları tam olarak 2, 3, 5, 6, 10, 15 ve 30'dur.
:::

::: solution exr:ftgt-zeta8
$\zeta$, $\mathbb{Q}$ üzerinde indirgenemez olan $x^4 + 1$'in bir köküdür, bu yüzden $[\mathbb{Q}(\zeta) : \mathbb{Q}] = 4$. @ex:ftgt-zeta7 örneğindeki gibi otomorfizmalar $a = 1, 3, 5, 7$ için $\sigma_a \colon \zeta \mapsto \zeta^a$'dır ve $\sigma_a \mapsto a$, $(\mathbb{Z}/8)^\times$ grubuna bir izomorfizmadır. Tek sayı olan $a$ için $a^2 \equiv 1 \pmod 8$ olduğundan her elemanın mertebesi en çok 2'dir ve grup bir Klein dörtlü grubudur. Mertebesi 2 olan alt grupları $\langle\sigma_3\rangle$, $\langle\sigma_5\rangle$ ve $\langle\sigma_7\rangle$'dir.

- $\sigma_7$ karmaşık eşlenik almadır. $\zeta$'nın yörünge toplamı $\zeta + \zeta^7 = 2\cos(\pi/4) = \sqrt 2$'dir. Sabit cisim $\mathbb{Q}(\sqrt 2)$.
- $\sigma_3$: $\zeta$'nın yörünge toplamı $\zeta + \zeta^3 = e^{i\pi/4} + e^{3i\pi/4} = i\sqrt 2$'dir. Sabit cisim $\mathbb{Q}(\sqrt{-2})$.
- $\sigma_5$, $\zeta$'yı $\zeta^5 = -\zeta$'ya gönderir, bu yüzden $\zeta$'nın yörünge toplamı 0'dır ve hiçbir şey üretmez. Bir sonraki kuvvet işe yarar: $\sigma_5(\zeta^2) = \zeta^{10} = \zeta^2 = i$, yani $\zeta^2$'nin yörüngesi $\{i\}$'dir ve yörünge toplamı $i$'dir. Sabit cisim $\mathbb{Q}(i)$.

Her üretecin iki eşleniği vardır, kendisi ve eksilisi, bu yüzden her cismin derecesi 2'dir; bu da alt grubunun indeksidir.
:::

::: solution exr:ftgt-x4-minus-5-over-i
$\beta = \sqrt[4]{5}$ gerçek olsun ve $L = \mathbb{Q}(\beta, i)$, $x^4 - 5$'in parçalanma cismi olsun. @sec:ftgt-x4-minus-2 kısmındaki $x^4 - 2$ için olduğu gibi, 5'te Eisenstein ölçütüyle $[\mathbb{Q}(\beta) : \mathbb{Q}] = 4$'tür ve $i \notin \mathbb{Q}(\beta) \subset \mathbb{R}$, bu yüzden $[L : \mathbb{Q}] = 8$ ve $[L : \mathbb{Q}(i)] = 4$. $\beta \mapsto i^k\beta$, $i \mapsto \pm i$ biçimindeki sekiz seçimin hepsi otomorfizma verir. $\mathbb{Q}(i)$ üzerindekiler $i$'yi sabit bırakır, yani mertebesi 4 olan $\sigma \colon \beta \mapsto i\beta$, $i \mapsto i$ dönüşümünün kuvvetleridir. Demek ki $\operatorname{Gal}(L/\mathbb{Q}(i)) = \langle\sigma\rangle \cong \mathbb{Z}/4$.

Mertebesi 4 olan bir devirli grubun mertebesi 2 olan tek bir alt grubu vardır; burada bu $\langle\sigma^2\rangle$'dir ve $\sigma^2(\beta) = -\beta$. Bu alt grup $\beta^2 = \sqrt 5$'i sabit bırakır ve $\sqrt 5 \notin \mathbb{Q}(i)$, bu yüzden sabit cismi $\mathbb{Q}(i, \sqrt 5)$'tir. $\mathbb{Q}(i)$ ile $L$ arasındaki cisimler $\mathbb{Q}(i)$, $\mathbb{Q}(i, \sqrt 5)$ ve $L$'dir.
:::

::: solution exr:ftgt-cyclic-four
$\mathbb{Z}/4$ devirli grubunun tam olarak üç alt grubu vardır: $\{0\}$, $\{0, 2\}$ ve kendisi. @thm:ftgt-fundamental gereğince $K$ ile $L$ arasında, ikisinden de farklı tek bir cisim vardır; bu, $\{0, 2\}$'nin sabit cismidir. Grup değişmeli olduğu için bu alt grup normaldir ve cisim $K$ üzerinde Galois'dır.

$\zeta = e^{2\pi i/5}$ için grup $(\mathbb{Z}/5)^\times$'tir; üreteci 2 olan, mertebesi 4 olan bir devirli gruptur: 2'nin kuvvetleri $2, 4, 3, 1$'dir. Mertebesi 2 olan alt grup, karmaşık eşlenik almayla üretilen $\{1, 4\}$'tür. Yörünge toplamı $\eta = \zeta + \zeta^4$ ve $\eta' = \zeta^2 + \zeta^3$ için $\eta + \eta' = -1$ ve $\eta\eta' = \zeta^3 + \zeta^4 + \zeta + \zeta^2 = -1$'dir. Yani bunlar $x^2 + x - 1$'in kökleridir, $\eta = (-1 + \sqrt 5)/2$ ve cisim $\mathbb{Q}(\sqrt 5)$'tir.
:::

::: solution exr:ftgt-a4-fields
$A_4$'ün alt grupları şunlardır. $\{1\}$ ve $A_4$ vardır; $(1\,2)(3\,4)$, $(1\,3)(2\,4)$ ve $(1\,4)(2\,3)$ ile üretilen mertebesi 2 olan üç alt grup vardır. 3-devirlerle üretilen mertebesi 3 olan dört alt grup vardır. 1 ve üç çift transpozisyondan oluşan, mertebesi 4 olan Klein grubu $V$ vardır. Mertebesi 4 olan bir alt grubun mertebesi 3 olan elemanı yoktur, bu yüzden o $V$'dir. Mertebesi 6 olan alt grup yoktur. Böyle bir grubun indeksi 2 olurdu, dolayısıyla her elemanın karesini içerirdi. Her 3-devir bir karedir, $(a\,b\,c) = (a\,c\,b)^2$, yani grup sekiz 3-devirin hepsini içerirdi; bu çok fazladır.

@thm:ftgt-fundamental gereğince $[L^H : K] = [A_4 : H]$. Böylece şunlar vardır: derecesi 12 olan $L$; derecesi 6 olan üç cisim; derecesi 4 olan dört cisim; $V$ ile sabit kalan derecesi 3 olan bir cisim; ve $K$. Bu on cisim eder ve indeksi 2 olan alt grup olmadığı için derecesi 2 olan cisim yoktur.

Normal alt gruplar $\{1\}$, $V$ ve $A_4$'tür. $(1\,2\,3)$ ile eşleme üç çift transpozisyonu birbirine dönüştürür, bu yüzden mertebesi 2 olan alt gruplar normal değildir. Mertebesi 3 olan alt gruplar, ikinci Sylow teoremiyle (A3, @thm:syl-second) birbirine eşlenik olan dört Sylow 3-alt grubudur, bu yüzden normal değildir. Dolayısıyla $K$ üzerinde Galois olan cisimler $L$, $L^V$ ve $K$'dır. $L^V$ cisminin grubu $A_4/V \cong \mathbb{Z}/3$'tür.
:::

::: solution exr:ftgt-sylow-subfield
$G = \operatorname{Gal}(L/K)$ olsun ve mertebesi $2^km$ olsun. @thm:syl-first gereğince mertebesi $2^k$ olan bir $P$ alt grubu vardır. Sabit cismi $E = L^P$ için @thm:ftgt-fundamental gereğince $[E : K] = [G : P] = m$.

Mertebesi $24 = 2^3 \cdot 3$ olan $S_4$ için $E$'nin derecesi 3'tür ve mertebesi 8 olan bir dihedral grup tarafından sabit bırakılır; örneğin $P = \langle(1\,2\,3\,4), (1\,3)\rangle$. Elemanları $1$, $(1\,2\,3\,4)$, $(1\,3)(2\,4)$, $(1\,4\,3\,2)$, $(1\,3)$, $(2\,4)$, $(1\,2)(3\,4)$ ve $(1\,4)(2\,3)$'tür. $(1\,2)$ ile eşleme $(1\,3)$'ü $P$ içinde olmayan $(2\,3)$'e gönderir. Yani $P$ normal değildir ve $E$, $K$ üzerinde Galois değildir.
:::

::: solution exr:ftgt-lean-card-aut
```lean
example (K L : Type*) [Field K] [Field L] [Algebra K L] [FiniteDimensional K L]
    [IsGalois K L] (h : Module.finrank K L = 6) :
    Nat.card (L ≃ₐ[K] L) = 6 := by
  rw [IsGalois.card_aut_eq_finrank, h]
```
`IsGalois.card_aut_eq_finrank`, bir Galois genişlemesinin otomorfizma sayısının derecesine eşit olduğunu söyler; bu, @thm:ftgt-galois-equiv teoremindeki (c) koşuludur. Yeniden yazımdan sonra hedef `Module.finrank K L = 6` olur ve bu `h` varsayımıdır.
:::

::: solution exr:ftgt-dedekind-embeddings
1. Her $\sigma_i$, çarpımsal olduğu ve sıfırdan farklı elemanları sıfırdan farklı elemanlara gönderdiği için bir $L^\times \to M^\times$ karakterine kısıtlanır. Hepsi 0'ı 0'a gönderdiğinden, farklı homomorfizmalar bir $a \neq 0$ noktasında ayrılır, yani karakterler farklıdır. Her $a \in L$ için $\sum c_i\sigma_i(a) = 0$ ise, $G = L^\times$ ile @thm:ftgt-dedekind $c_i = 0$ verir.
2. $m = [L : K]$ olsun ve taban $w_1, \dots, w_m$ olsun; $n > m$ olduğunu varsayın. $n$ bilinmeyenli $\sum_{i=1}^n \sigma_i(w_j)x_i = 0$ biçimindeki $m$ denklemin $x \neq 0$ olan bir $x \in M^n$ çözümü vardır. $\tau$, $\sigma_i$'lerin $K$'ya ortak kısıtlaması olsun. $b_j \in K$ olmak üzere $a = \sum_j b_jw_j$ için
$$ \sum_i x_i\sigma_i(a) = \sum_j \tau(b_j)\sum_i x_i\sigma_i(w_j) = 0 . $$
Bu aşikâr olmayan bir bağıntıdır ve madde 1 bunu dışlar. Demek ki $n \leq m$.
:::

::: solution exr:ftgt-rational-functions
$t \mapsto 1 - t$ ve $t \mapsto 1/t$ dönüşümleri $H$'yi üretir, bu yüzden ikisinin de $j$'yi sabit bırakması yeter. $t \mapsto 1 - t$ altında $t^2 - t + 1 \mapsto (1 - t)^2 - (1 - t) + 1 = t^2 - t + 1$ ve $t^2(t - 1)^2 \mapsto (1 - t)^2t^2$. Yani $j$ sabit kalır. $t \mapsto 1/t$ altında pay $(t^2 - t + 1)^3/t^6$ olur ve payda $(1 - t)^2/t^4$ olur. Bölümleri yine $j$'dir.

Demek ki $k(j) \subseteq L^H$. @thm:ftgt-artin gereğince $[L : L^H] = 6$, bu yüzden $[L : k(j)] \geq 6$. Öte yandan $t$, şu polinomun bir köküdür:
$$ P(X) = (X^2 - X + 1)^3 - jX^2(X - 1)^2 \in k(j)[X] . $$
Birinci terimin derecesi 6, ikincinin derecesi 4'tür, bu yüzden $P$ 6. dereceden moniktir. $L = k(j)(t)$ olduğundan $[L : k(j)] \leq 6$. Dolayısıyla $[L : k(j)] = 6 = [L : L^H]$ ve kule yasası $L^H = k(j)$ verir.
:::

::: solution exr:ftgt-normal-closure-core
$M$, $L$'nin üreteçlerinin ayrılabilir olan farklı minimal polinomlarının çarpımının $K$ üzerindeki parçalanma cismidir. Yani $M/K$ Galois'dır.

1. $N$, $\sigma \in G$ için $\sigma(L)$ cisimlerinin bileşik cismi olsun. O zaman $L \subseteq N \subseteq M$. $\tau \in G$ için $\tau$, her $\sigma(L)$'yi diğer cisimlerden biri olan $\tau\sigma(L)$'ye gönderir, bu yüzden $\tau(N) = N$. @prop:ftgt-conjugate-fields gereğince $\tau\operatorname{Gal}(M/N)\tau^{-1} = \operatorname{Gal}(M/\tau(N)) = \operatorname{Gal}(M/N)$. Yani $\operatorname{Gal}(M/N)$ normaldir ve @thm:ftgt-fundamental teoreminin 3. maddesine göre $N/K$ Galois'dır. Özellikle $N/K$ normaldir. Normal kapanışın tanımına (@def:sepn-normal-closure) göre $L$ ile $M$ arasında kalıp ikisinden de farklı olan hiçbir cisim $K$ üzerinde normal değildir. Dolayısıyla $N = M$.
2. @prop:ftgt-conjugate-fields gereğince $\operatorname{Gal}(M/\sigma(L)) = \sigma H\sigma^{-1}$. Bir otomorfizma bileşik cisim $N$'yi ancak ve ancak her $\sigma(L)$'yi sabit bırakıyorsa sabit bırakır. Yani $\bigcap_\sigma \sigma H\sigma^{-1} = \operatorname{Gal}(M/N) = \operatorname{Gal}(M/M) = \{1\}$.
3. $\theta = \sqrt[3]{2}$ olmak üzere $M = \mathbb{Q}(\theta, \omega)$'dır ve $\sigma(L)$ cisimleri $\mathbb{Q}(\theta)$, $\mathbb{Q}(\omega\theta)$ ve $\mathbb{Q}(\omega^2\theta)$'dır. Bileşik cisimleri $\theta$'yı ve $\omega = \omega\theta/\theta$'yı içerir, yani $M$'dir. $H = \langle\kappa\rangle$ alt grubunun eşlenikleri $\langle\kappa\rangle$, $\langle\rho\kappa\rangle$ ve $\langle\rho^2\kappa\rangle$'dur ve kesişimleri $\{1\}$'dir.
:::

::: solution exr:ftgt-finitely-many-fields
1. $M$, $L/K$ genişlemesinin bir normal kapanışı olsun. @exr:ftgt-normal-closure-core alıştırmasındaki gibi $M/K$ Galois'dır. $L/K$'nın her ara cismi $M/K$'nın de bir ara cismidir. @thm:ftgt-fundamental gereğince bunlar sonlu $\operatorname{Gal}(M/K)$ grubunun alt gruplarına karşılık gelir, dolayısıyla sonlu sayıdadır.
2. $V = V_1 \cup \dots \cup V_r$ olsun; $V_i$'ler has alt uzaylar ve $r$ olabildiğince küçük olsun. O zaman $r \geq 2$'dir ve $r$'nin minimalliği gereğince $V_1$ içinde olup diğer hiçbir $V_i$ içinde olmayan bir $u$ vardır. $v \notin V_1$ alın. Cisimden alınan $c$ için $v + cu$ vektörleri sonsuz sayıdadır ve hiçbiri $V_1$ içinde değildir, çünkü aksi hâlde $v \in V_1$ olurdu. Bu yüzden bunlardan ikisi, $c \neq c'$ olmak üzere $v + cu$ ve $v + c'u$, $i \geq 2$ olan aynı $V_i$ içindedir. Farkları $(c - c')u$, $V_i$ içindedir, yani $u \in V_i$ ve bu bir çelişkidir.
3. $E \neq L$ olan ara cisimler $L$'nin has $K$-alt uzaylarıdır ve madde 1'e göre sonlu sayıdadır. Madde 2'ye göre bunların hiçbirinde olmayan bir $\alpha \in L$ vardır. O zaman $K(\alpha)$ bunlardan biri olmayan bir ara cisimdir, yani $K(\alpha) = L$.
:::

::: solution exr:ftgt-galois1846
1. $\sigma \in \operatorname{Gal}(f)$ ve $\pi = \pi_\sigma$ olsun. $P(\alpha_1, \dots, \alpha_n) = 0$ ise $\sigma$'yı uygulayın. $\sigma$, $P$'nin katsayılarını sabit bırakır, bu yüzden $0 = \sigma(P(\alpha_1, \dots, \alpha_n)) = P(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)})$. Yani $\pi$ kabul edilebilirdir.

Tersine, $\pi$ kabul edilebilir olsun. $\alpha_i$'ler cebirsel olduğundan, $L = K(\alpha_1, \dots, \alpha_n)$ cisminin her elemanı $K$ üzerinde bir $Q$ polinomu için $Q(\alpha_1, \dots, \alpha_n)$ biçimindedir. $\sigma(Q(\alpha_1, \dots, \alpha_n)) = Q(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)})$ tanımlayın. $Q(\alpha) = Q'(\alpha)$ ise $P = Q - Q'$ bir bağıntıdır, bu yüzden $Q(\alpha_\pi) = Q'(\alpha_\pi)$ olur ve $\sigma$ iyi tanımlıdır. Toplamları ve çarpımları korur ve $K$'yı sabit bırakır, yani $K$ üzerinde bir $L \to L$ cisim homomorfizmasıdır. Birebirdir ve $L$, $K$ üzerinde sonlu boyutludur, bu yüzden örtendir. Demek ki $\sigma \in \operatorname{Gal}(f)$ ve $\sigma(\alpha_i) = \alpha_{\pi(i)}$, yani $\pi = \pi_\sigma$.
2. $a = Q(\alpha_1, \dots, \alpha_n)$ olsun ve her kabul edilebilir $\pi$ için $Q(\alpha_{\pi(1)}, \dots, \alpha_{\pi(n)}) = a$ olduğunu varsayın. Madde 1'e göre her $\sigma \in G = \operatorname{Gal}(f)$ için $\sigma(a) = a$'dır. $L$, ayrılabilir $f$'nin parçalanma cismi olduğundan @thm:ftgt-galois-equiv teoreminin (d) koşulu $L^G = K$ verir, yani $a \in K$.
:::

::: solution exr:ftgt-artin1944
Her $h' \in H$, $h$ ile birlikte $h'h$ de $H$'yi taradığı için $x - h(\gamma)$ çarpanlarını birbirine dönüştürür. Yani $h'$, $g_H$'nin katsayılarını sabit bırakır ve bunların $K$ üzerinde ürettiği $F$ cismi $L^H$ içindedir. $\gamma$ elemanı, $F[x]$ içindeki derecesi $\lvert H\rvert$ olan $g_H$'nin bir köküdür ve $L = F(\gamma)$. Dolayısıyla @thm:ftgt-artin gereğince $[L : F] \leq \lvert H\rvert = [L : L^H]$. $F \subseteq L^H$ olduğundan kule yasası $F = L^H$ verir.

Her ara cisim $E$, @thm:ftgt-fundamental gereğince $H = \operatorname{Gal}(L/E)$ için $L^H$'dir, yani $g_H$'nin katsayılarıyla üretilir. $\gamma$, $L$'yi ürettiği için $\sigma \in G$ olmak üzere $\sigma(\gamma)$'lar farklıdır. @prop:ftgt-orbit-minpoly gereğince $m_\gamma = \prod_{\sigma \in G}(x - \sigma(\gamma))$ ve $g_H$, bu $n = [L : K]$ doğrusal çarpanın bir kısmının çarpımıdır. Böyle $2^n$ çarpım vardır ve farklı cisimler farklı $g_H$ ister. Demek ki en çok $2^n$ ara cisim vardır.
:::
