---
title: Niceleyicili formüller
source: content/D14-computational-complexity/03-space-complexity/06-spcx-tqbf.md
source_hash: "b3d3e61d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

SAT, bir formülün *en az bir* iyi atamasının olup olmadığını sorar. Bu kısımda niceleyiciler değişebilir: $x$'in her değeri için $y$'nin bir değeri vardır ve bu böyle sürer. Yeni problem, en az $\mathrm{PSPACE}$ içindeki her problem kadar zordur.

::: definition def:spcx-tqbf (Niceleyicili Boole formülü) {lean="none: Mathlib has no such formulas"}
$Q_1 x_1 \, Q_2 x_2 \dots Q_n x_n \; \varphi$ biçimindeki bir ifadeye [[quantified-boolean-formula|**niceleyicili Boole formülü**]] (quantified Boolean formula) denir. Burada $\varphi$, değişkenleri $x_1, \dots, x_n$ arasından olan bir önerme formülüdür ve her $Q_i$ ya $\forall$ ya da $\exists$ olur. Değişkenler $0$ (yanlış) ve $1$ (doğru) değerlerini alır. Buna göre $\psi$ hem $x = 0$ hem de $x = 1$ için doğruysa $\forall x \, \psi$ doğrudur, $\psi$ bunların en az biri için doğruysa $\exists x \, \psi$ doğrudur. $\mathrm{TQBF}$ kümesi, kelime olarak yazılmış doğru niceleyicili Boole formüllerini içerir.
:::

Niceleyicilerin sırası önemlidir. $\forall x \, \exists y \, (x \neq y)$ formülü doğrudur: $y = \neg x$ alın. $\exists y \, \forall x \, (x \neq y)$ formülü yanlıştır, çünkü $y$'nin bir değeri $x$'in her iki değerinden de farklı olamaz. Burada $x \neq y$, $(x \vee y) \wedge (\neg x \vee \neg y)$ formülünün kısaltmasıdır.

SAT, bütün niceleyicilerin $\exists$ olduğu durumdur.

Her $A \in \mathrm{PSPACE}$ için $A \le_p B$ ise $B$ kümesine *PSPACE-zor* denir. Ayrıca $B \in \mathrm{PSPACE}$ ise kümeye *PSPACE-tam* denir. PSPACE-tam bir küme $\mathrm{P}$ içindeyse $\mathrm{P} = \mathrm{PSPACE}$ olur, çünkü polinom zamanlı iki fonksiyonun bileşkesi polinom zamanlıdır.

::: theorem thm:spcx-tqbf (TQBF PSPACE-tamdır) {lean="none: Mathlib has no space classes"}
$\mathrm{TQBF}$ kümesi PSPACE-tamdır.
:::

## TQBF az alan ister

::: proof ($\mathrm{TQBF} \in \mathrm{PSPACE}$ iddiasının ispatı)
Girdi $Q_1 x_1 \dots Q_n x_n \, \varphi$ formülüdür. Bir makine onu soldan sağa bir özyinelemeyle değerlendirir. $Q_1 x_1$ için önce $x_1 = 0$ değerini dener ve geri kalanı değerlendirir, sonra $x_1 = 1$ değerini dener ve geri kalanı yeniden değerlendirir. İki cevabı $\forall$ için “ve” ile, $\exists$ için “veya” ile birleştirir. $n$ değişkenin hepsi değer aldığında $\varphi$'yi değerlendirir.

*Şeritler.* Bir şerit $x_1, \dots, x_n$ değişkenlerinin şimdiki değerlerini, her biri için bir bit olarak tutar. İkinci bir şerit her değişken için $x_i = 0$ durumundaki cevabı, bilinir bilinmez tutar. Üçüncü bir şeritte $\varphi$'nin değerlendirilmesi için yer vardır: değişkenlerin yerinde değerler bulunan bir $\varphi$ kopyası. Makine bu kopyada alt formüllerin yerine onların değerlerini koyar.

*Sayım.* $x_i = 0$ ve $x_i = 1$ için yapılan iki değerlendirme, biri ötekinden sonra olmak üzere aynı hücreleri kullanır. Bu yüzden uzunluğu $N$ olan bir girdi için alan $O(N)$ olur. Makine $2^n$ atamanın üzerinden geçer, dolayısıyla durur.
:::

## Uzun bir hesaplama için kısa bir formül

Öteki yarı için “$M$ makinesi $x$'i kabul eder” diyen bir formüle ihtiyacımız var. Cook-Levin teoreminin ispatında formülün, makinenin her adımı için değişkenleri vardır. Ama polinom alanlı bir makine üstel sayıda adım atabilir. Bu bölümün açılışındaki, yolun ortasında duran odayı kullanırız. Formülde her yarı için yeni bir kopya bulunursa formülün uzunluğu her düzeyde iki katına çıkar. Bu yüzden iki yarı için ortak tek bir kopya kullanırız (@fig:spcx-tqbf).

::: figure fig:spcx-tqbf {fig=d14-spcx-tqbf width=0.95}
$D$'nin $C$'den en çok $2^i$ adımda elde edildiğini söylemenin iki yolu. Solda formül, her yarı için, $2^{i-1}$ adıma ait formülün bir kopyasını içerir, bu yüzden üç düzeyden sonra sekiz kopya vardır. Sağda $(U, W)$ ikilisi iki yarının her biri olabilir ve bir kopya $(U, W)$ hakkında konuşur.
:::

::: proof ($\mathrm{TQBF}$ kümesinin PSPACE-zor olduğunun ispatı)
$M$, $A$'ya $p(n)$ alanında karar veren deterministik bir makine olsun; burada $p$, $p(n) \geq n + 2$ koşulunu sağlayan bir polinomdur. $M$'nin kabul etmeden önce çalışma şeritlerini sildiğini ve bütün kafaları başlangıca geri getirdiğini varsayabiliriz. Böylece yalnız bir kabul eden konfigürasyonu vardır. $x$, uzunluğu $n$ olan bir girdi olsun. Polinom uzunlukta öyle bir formül kurarız ki bu formül ancak ve ancak $M$ $x$'i kabul ediyorsa doğrudur.

*Bit olarak konfigürasyonlar.* $M$'nin kafaları her çalışma şeridinin $O(p(n))$ hücresi üzerinde kalır. Bir konfigürasyonu şu bitlerle veririz. Her durum için “$M$ bu durumdadır” biti vardır. Her $i = 0, \dots, n + 1$ için “girdi kafası $i$ konumundadır” biti vardır. Her hücre ve her sembol için “hücrede bu sembol vardır” biti, her hücre için de “kafa buradadır” biti vardır. Bunlar $m = O(p(n))$ bittir. $m$ değişkenlik bloklar için $C$, $D$, $E, \dots$ yazarız ve $O(m)$ sembollü $\bigwedge_{l} (C_l \leftrightarrow D_l)$ formülü için $C = D$ yazarız.

*Bir adım.* Şu özellikte bir $\operatorname{step}(C, D)$ formülüne ihtiyacımız var: $C$, $M$'nin $x$ üzerindeki çalışmasında bir konfigürasyon ise, $\operatorname{step}(C, D)$ ancak ve ancak $D = C$ ise veya $D$ bir sonraki konfigürasyon ise doğrudur. Durmayan bir $q$ durumu, bir $a_0$ harfi ve her $j$ çalışma şeridi için bir $a_j$ sembolü alın. Böyle seçimlerin sayısı sabittir. $O(m)$ sembollü birinci formül, $C$'nin durumunun $q$ olduğunu ve girdi kafasının $x_i = a_0$ olan $i$ konumlarından birinde bulunduğunu söyler. Ayrıca her $j$ için $j$ şeridinin bir hücresinde kafanın ve $a_j$ sembolünün bulunduğunu söyler. $M$'nin tablosu bu seçim için sonraki durumu, yeni sembolleri ve hareketleri verir. Böylece $O(m)$ sembollü ikinci bir formül, sonucun $D$ olduğunu söyler. Bu formülde her hücre için sabit sayıda koşul vardır: kafa bitleri en çok bir konum kayar, kafanın bulunduğu hücre yeni sembolünü alır ve bütün öteki hücreler kendi sembollerini korur. O hâlde $\operatorname{step}(C, D)$, $C = D$ formülü ile bu iki formülün bütün seçimler üzerinden alınan tümel evetlemelerinin tikel evetlemesidir. $O(m)$ sembolü vardır.

*Birçok adım.* $\operatorname{reach}_0 = \operatorname{step}$ olsun ve $i \geq 1$ için şunu tanımlayalım:
$$ \operatorname{reach}_i(C, D) = \exists E \; \forall U \; \forall W \; \Bigl( \bigl( (U = C \wedge W = E) \vee (U = E \wedge W = D) \bigr) \to \operatorname{reach}_{i-1}(U, W) \Bigr) . $$ {#eq:spcx-reach}
Bir blok için yazılan bir niceleyici, $m$ niceleyicinin yerine geçer. İçteki formülün $(C, E)$ ve $(E, D)$ ikilileri için sağlanması gerekir; bütün öteki $(U, W)$ ikilileri hakkında ise formül hiçbir şey söylemez. Yani formül, bir $E$'nin $C$'den en çok $2^{i-1}$ adımda elde edildiğini ve $D$'nin $E$'den en çok $2^{i-1}$ adımda elde edildiğini söyler. $i$ üzerinden tümevarımla şu çıkar: $C$, $M$'nin $x$ üzerindeki çalışmasında bir konfigürasyon ise, $\operatorname{reach}_i(C, D)$ ancak ve ancak $D$ bu çalışmada en çok $2^i$ adım sonraki bir konfigürasyon ise doğrudur.

*$x$ için formül.* $C_0$, $x$ üzerindeki başlangıç konfigürasyonunun bitleri, $C_{\mathrm{acc}}$ da kabul eden konfigürasyonun bitleri olsun. Bunlar sabittir; onları $\operatorname{reach}_m(C_0, C_{\mathrm{acc}})$ formülüne koyar ve $(1 \leftrightarrow y) \equiv y$ gibi kurallarla kaldırırız. $M$'nin çalışması hiçbir konfigürasyonu tekrarlamaz ve farklı konfigürasyonlar $m$ bitlik farklı kelimelerdir. Bu yüzden çalışmanın adım sayısı $2^m$'den azdır ve formül ancak ve ancak $M$ $x$'i kabul ediyorsa doğrudur.

*Büyüklük.* @eq:spcx-reach gereğince $\operatorname{reach}_i$ formülünde, $\operatorname{reach}_{i-1}$ formülündekinden $O(m)$ fazla sembol vardır. Böylece $\operatorname{reach}_m$ formülünde $O(m) + m \cdot O(m) = O(m^2)$ sembol vardır. Her düzey, $E$, $U$ ve $W$ içindeki değişkenler için kendi adlarını ister. Bu, her biri $O(\log m)$ harfli $3m^2$ ad ve uzunluğu $O(m^2 \log m)$ olan bir kelime verir. Bir makine onu düzey düzey, polinom zamanda yazar.

*Bütün niceleyiciler başa.* Bir niceleyicili Boole formülünde bütün niceleyiciler solda durur. $\operatorname{reach}_i$ formülünde ise $\operatorname{reach}_{i-1}$ formülünün niceleyicileri bir koşullu önermenin sağ tarafında durur. $y$ değişkeni $\alpha$ içinde geçmiyorsa $\alpha \to \exists y \, \beta$ formülü $\exists y \, (\alpha \to \beta)$ formülüne denktir ve aynısı $\forall$ için de geçerlidir. Bütün adlar farklıdır, bu yüzden bütün niceleyicileri durdukları sırayla başa taşıyabiliriz. Uzunluk değişmez.
:::

## Bir normal biçim

İndirgemeler için basit biçimli formüllerin elde bulunması iyidir.

::: corollary cor:spcx-tqbf-cnf (Üç literalli tümceler) {lean="none: Mathlib has no space classes"}
Şu biçimdeki doğru formüllerin kümesi
$$ \exists x_1 \, \forall x_2 \, \exists x_3 \dots \forall x_{n-1} \, \exists x_n \; \varphi , \qquad n \text{ tek} , $$
$\varphi$ bir, iki veya üç literalli tümcelerin tümel evetlemesi olmak üzere, PSPACE-tamdır.
:::

::: proof
Küme, @thm:spcx-tqbf gereğince $\mathrm{PSPACE}$ içindedir. Zorluk için $Q_1 x_1 \dots Q_k x_k \, \varphi$ herhangi bir niceleyicili Boole formülü olsun. Tseitin dönüşümü (@prop:bool-tseitin), en çok üç literalli tümcelerin, yeni $y_1, \dots, y_r$ değişkenlerini içeren bir $T(\varphi)$ tümel evetlemesini verir. $\varphi$'yi sağlayan her atama, $T(\varphi)$'yi sağlayan bir atamaya genişler ve $T(\varphi)$'yi sağlayan her atama $\varphi$'yi sağlar. Bu yüzden $\varphi$, $\exists y_1 \dots \exists y_r \, T(\varphi)$ formülüne denktir ve bu niceleyicileri $Q_k x_k$ niceleyicisinden sonra koyarız.

Niceleyici sırasında iki komşu eşitse aralarına, hiçbir tümcede geçmeyen yeni bir değişkenle öteki türden bir niceleyici koyarız. Aynı yolla ilk ve son niceleyicinin $\exists$ olmasını sağlarız. Bu, değeri değiştirmez ve formül sabit bir çarpan kadar ve adların uzunluğu kadar büyür.
:::

::: check chk:spcx-tqbf
1. $\forall x \, \exists y \, \forall z \, \bigl( (x \vee y) \wedge (\neg y \vee z) \bigr)$ ve $\forall x \, \exists y \, \forall z \, \bigl( (x \vee y \vee z) \wedge (\neg x \vee \neg y \vee z) \bigr)$ formüllerinin değerlerini bulun.
2. @eq:spcx-reach içinde $\forall U \, \forall W$ yerine $\exists U \, \exists W$ koyun. Formül şimdi ne söylüyor?
3. Bir makine, bir konfigürasyon için $m = 100$ bit kullanıyor. İspattaki $\operatorname{reach}_m$ formülünde kaç niceleyici vardır?
:::
