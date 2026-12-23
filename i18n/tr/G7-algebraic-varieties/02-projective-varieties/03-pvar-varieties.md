---
title: "Projektif varyeteler"
source: content/G7-algebraic-varieties/02-projective-varieties/03-pvar-varieties.md
source_hash: "aab06d06"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Formlar ve homojen idealler

$S = k[x_0, \dots, x_n]$ olsun. *Derecesi $d$ olan bir form*, bütün tek terimlilerinin derecesi $d$ olan bir polinomdur; $0$'ı her dereceden bir form sayarız. Derecesi $d$ olan formlar bir $S_d$ vektör uzayıdır. Derecesi $d$ olan tek terimlilerin kümesi $S_d$'nin bir tabanıdır, dolayısıyla
$$ \dim S_d = \binom{n + d}{n} . $$ {#eq:pvar-dim-forms}
Her $f$ polinomu, $f_i \in S_i$ olmak üzere, yalnız bir biçimde bir $f_0 + f_1 + \dots + f_d$ toplamıdır ve $f_i$'ler onun *homojen parçalarıdır*. Derecesi $d$ olan bir form şunu sağlar:
$$ F(\lambda a) = \lambda^d F(a) . $$ {#eq:pvar-scaling}
Demek ki bir formun $\mathbb{P}^n$'nin bir $[a]$ noktasında bir değeri yoktur, ama orada $0$ olduğunu söylemek anlamlıdır.

$S$'nin bir $J$ ideali, elemanlarının her birinin homojen parçalarını içeriyorsa ona *homojen* denir. $(x - 1)$ ideali homojen değildir, çünkü $1$'i içermez. @exr:pvar-homogeneous-ideal, bir idealin ancak ve ancak formlar tarafından üretiliyorsa homojen olduğunu ispatlar. Bu testle, homojen ideallerin toplamlarının ve çarpımlarının homojen olduğunu görürüz, çünkü yeni idealin üreteçleri yine formlardır. Homojen ideallerin bir kesişimi, tanım gereğince homojendir. Radikal için bir argüman gerekir.

::: lemma lem:pvar-radical (Radikal homojendir)
$J$, $S$'nin homojen bir ideali ise $\operatorname{rad}(J)$ homojendir.
:::

::: proof
$f \in \operatorname{rad}(J)$ sıfırdan farklı, $f^m \in J$ olsun ve $f_d$ onun en yüksek dereceli homojen parçası olsun. $f^m$'nin derecesi $dm$ olan parçası $f_d^m$'dir, dolayısıyla $f_d^m \in J$ ve $f_d \in \operatorname{rad}(J)$'dir. O zaman $f - f_d$, $\operatorname{rad}(J)$'dedir ve sıfırdan farklı parçalarının sayısı daha azdır. Hiçbir şey kalmayana kadar yineleyin.
:::

::: lean lem:pvar-radical
:::

## Sıfır kümeleri

::: definition def:pvar-variety (Projektif varyete)
$S$'deki formların bir $T$ kümesi için $V(T)$ şu olsun:
$$ V(T) = \{ p \in \mathbb{P}^n : F(p) = 0 \text{, şu formların her biri için: } F \in T \} . $$
Homojen bir $J$ ideali için $V(J)$, $J$'deki bütün formların sıfır kümesi olsun. $\mathbb{P}^n$'de $V(T)$ biçimindeki bir kümeye **projektif varyete** (projective variety) denir. Derecesi en az $1$ olan ve $0$ olmayan tek bir $F$ formuyla yazılan bir $V(F)$ kümesine **projektif hiperyüzey** (projective hypersurface) denir. Bir $X \subseteq \mathbb{P}^n$ kümesi için $I(X)$ şu olsun:
$$ I(X) = \{ f \in S : f(a) = 0 \text{, şu vektörlerin her biri için: } a \ne 0 \text{, } k^{n + 1} \text{ içinde ve } [a] \in X \} . $$
:::

::: lean def:pvar-variety
:::

$J$, $T$'nin ürettiği idealse, A4'teki gibi, $V(T) = V(J)$'dir. Taban teoremi gereğince (A4, @cor:noeth-polynomials) sonlu sayıda form yeter. $n = 2$ ve derecesi $1$, $2$ ya da $3$ olan bir form için $V(F)$ hiperyüzeyi bir doğru, bir *konik* ya da bir *kübik eğridir*. Derecesi $2$ olan bir $V(Q)$ hiperyüzeyi bir *kuadriktir*. Bir varyete, @def:avar-irreducible tanımındaki anlamda, indirgenebilir olabilir ve gerektiğinde “indirgenemez” yazarız.

$I(X)$ kümesi bir idealdir ve homojendir. Bu, $k$'nin sonsuz olmasını kullanır: @exr:pvar-ideal-homogeneous ispatı ve $\mathbb{F}_2$ üzerinde bunun geçerli olmadığı bir örneği verir. Demek ki $I(X)$, $X$ üzerinde sıfır olan formlar tarafından üretilir.

::: example ex:pvar-point-ideal (Bir noktanın ideali)
$\mathbb{P}^2$'de $p = [2 : 4 : 1]$ olsun. $x - 2z$ ve $y - 4z$ doğrusal formları $p$'de sıfır olur ve başka ortak sıfırları yoktur, çünkü $x = 2z$ ve $y = 4z$, $[2z : 4z : z]$ verir. Derecesi $d$ olan bir $F$ formu bu ikisi modülünde $cz^d$'dir ve $F(p) = c$'dir. Demek ki $I(p) = (x - 2z, \, y - 4z)$'dir.
:::

## Afin koni

Homojen bir idealin, biri $\mathbb{P}^n$'de, biri $\mathbb{A}^{n + 1}$'de olmak üzere iki sıfır kümesi vardır. İkincisi için $V_{\mathrm{aff}}(J)$ yazarız. @fig:pvar-cone içindeki gibi, $0$'dan geçen doğruların bir birleşimidir.

::: definition def:pvar-cone (Afin koni)
$X$, $\mathbb{P}^n$'de bir projektif varyete olsun. Şu kümeye $X$ için **projektif varyetenin afin konisi** (affine cone over a projective variety) denir:
$$ C(X) = \{ 0 \} \cup \{ a \in \mathbb{A}^{n + 1} : a \ne 0 \text{ ve } [a] \in X \} . $$
:::

::: lean def:pvar-cone
:::

::: figure fig:pvar-cone {fig=g7-pvar-cone width=0.72}
$z = 1$ düzlemindeki $y^2 = x^3 - x$ eğrisi ve onun noktalarını $0$ ile birleştiren doğrular. Bunlar, eğrinin sonsuzdaki noktası olan $x = z = 0$ doğrusuyla birlikte $y^2z = x^3 - xz^2$ afin konisini oluşturur. Çizim $z = 1$ yüksekliğinde durur ve doğruların bir yarısını gösterir.
:::

Koniler, $\mathbb{P}^n$ hakkındaki bir soruyu $\mathbb{A}^{n + 1}$ hakkındaki bir soruya dönüştürür ve bunu @thm:avar-dictionary cevaplayabilir.

::: proposition prop:pvar-cone (İdealler ve koniler) {lean="none: the cone of V(J) and the ideal of a cone need the homogeneous parts of the elements of a homogeneous ideal, which Mathlib does not connect with zero sets in k^(n + 1)"}
1. $J \ne S$ homojen bir idealse $V_{\mathrm{aff}}(J) = C(V(J))$'dir.
2. $X$ boş olmayan bir projektif varyeteyse $I(X)$, $C(X)$ afin varyetesinin idealidir.
:::

::: proof
1. $J$'de sıfırdan farklı bir sabit $J = S$ verir. Demek ki, $J$ homojen olduğundan, $J$'nin bütün elemanlarının sabit terimi $0$'dır ve $0 \in V_{\mathrm{aff}}(J)$'dir. $a \ne 0$ için $J$'nin bütün elemanları $a$'da ancak ve ancak $J$'deki bütün formlar orada sıfır oluyorsa sıfır olur; bu, $[a] \in V(J)$ demektir.
2. $J$, $X$'i tanımlayan bir formlar kümesinin ideali olsun. $X \ne \emptyset$ olduğundan $J \ne S$'dir ve 1. madde gereğince $C(X)$ bir afin varyetedir. $I(X)$'teki polinomlar, $0$'ı çıkarılmış $C(X)$ üzerinde sıfır olanlardır. Bunların $0$'da da sıfır olduğunu görmeliyiz. $f \in I(X)$ olsun. $I(X)$ homojen olduğundan $f$'nin sabit terimini içerir. $X$'in bir noktasında sıfır olan bir sabit $0$'dır ve $X$'in bir noktası vardır. Demek ki $f(0) = 0$'dır.
:::

## Topoloji

::: definition def:pvar-topology (Projektif uzay üzerinde Zariski topolojisi)
$\mathbb{P}^n$'nin kapalı kümeleri projektif varyetelerdir. Bir projektif varyete, $\mathbb{P}^n$'nin bir alt kümesi olarak topolojisini taşır.
:::

::: lean def:pvar-topology
:::

Bu kümeler kapalı kümelerin kurallarını sağlar. $V(1) = \emptyset$ ve $V(0) = \mathbb{P}^n$'dir. $J_1$'deki ve $J_2$'deki formların bir ortak sıfırı $J_1 + J_2$'nin bir sıfırıdır ve bu, herhangi bir idealler ailesi için geçerlidir. Ayrıca A4, @prop:noeth-variety-operations önermesinin ispatıyla $V(J_1) \cup V(J_2) = V(J_1J_2)$'dir. Kapalı kümelerin azalan bir zinciri, $I(X)$ ideallerinin artan bir zincirini verir ve $X = V(I(X))$'tir, çünkü $T \subseteq I(X)$ olmak üzere $X = V(T)$'dir. Demek ki zincir durur. O hâlde $\mathbb{P}^n$ bir Noether uzayıdır ve her projektif varyete, sonlu sayıda indirgenemez bileşenin birleşimidir (A7, @thm:prsp-components). @exr:pvar-irreducible-cone gereğince boş olmayan bir $X$, ancak ve ancak $C(X)$ indirgenemez ise ve ancak ve ancak $I(X)$ bir asal ideal ise indirgenemezdir.

Şimdi her $U_i$ parçasının iki topolojisi vardır: $\mathbb{P}^n$'nin bir alt kümesi olarak topolojisi ve $\varphi_i$ yoluyla $\mathbb{A}^n$'nin topolojisi. Bunlar aynıdır.

::: proposition prop:pvar-pieces (Parçalar afin uzaydır) {lean="none: Mathlib has no proof that the standard affine pieces of P^n are open in the Zariski topology and homeomorphic to k^n"}
$U_i$ standart afin parçası $\mathbb{P}^n$'de açıktır ve $\varphi_i : U_i \to \mathbb{A}^n$, Zariski topolojileri için bir homeomorfizmadır.
:::

::: proof
$U_i$'nin tümleyeni $V(x_i)$'dir, dolayısıyla $U_i$ açıktır. Gösterimi kısa tutmak için $i = 0$ olsun ve $\mathbb{A}^n$'nin koordinatları için $u = (u_1, \dots, u_n)$ yazın. Derecesi $d$ olan bir $F$ formu için $f(u) = F(1, u_1, \dots, u_n)$ koyun. @eq:pvar-scaling gereğince $a_0 \ne 0$ olduğunda $F(a) = a_0^d f(a_1/a_0, \dots, a_n/a_0)$'dır. Demek ki $p \in U_0$ için ancak ve ancak $f(\varphi_0(p)) = 0$ ise $F(p) = 0$'dır. $U_0$'ın kapalı bir kümesi, bir $T$ formlar kümesi için $V(T) \cap U_0$'dır ve $\varphi_0$ onu, $F \in T$ olmak üzere $F(1, u)$ polinomlarının ortak sıfırlarına taşır. Bu, $\mathbb{A}^n$'de kapalıdır.

Tersine $Y \subseteq \mathbb{A}^n$, $u_1, \dots, u_n$'nin $f$ polinomlarının sıfır kümesi olsun. $f \ne 0$'ın derecesi $d$ ise $F = x_0^d f(x_1/x_0, \dots, x_n/x_0)$, derecesi $d$ olan ve $F(1, u) = f(u)$ eşitliğini sağlayan bir formdur. Birinci kısım gereğince $\varphi_0^{-1}(Y)$, bu $F$ formlarının $U_0$'daki ortak sıfır kümesidir, dolayısıyla $U_0$'da kapalıdır.
:::

Demek ki $\mathbb{P}^n$'nin bir $X$ alt kümesi ancak ve ancak her $X \cap U_i$, $U_i \cong \mathbb{A}^n$'de kapalıysa kapalıdır, çünkü $U_i$'ler bir açık örtüdür. $X$'i bir noktanın yakınında incelemek için o noktayı içeren bir parça seçer ve bir afin varyeteyle çalışırız.

::: check chk:pvar-varieties
1. $k[x, y]$'nin $(x + y^2, \, y^2)$ ve $(x + y^2)$ ideallerinden hangileri homojendir?
2. $\mathbb{P}^1$'de üç noktadan oluşan bir kümenin afin konisini betimleyin.
3. Üç değişkenli, derecesi $3$ olan formların uzayının boyutu nedir?
:::
