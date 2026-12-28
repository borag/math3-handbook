---
title: "İki boyut ve kürelere dönüşümler"
source: content/N11-elliptic-equations/12-elliptic-systems/08-esy-plane.md
source_hash: "0701ed9d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Düzlemde tekil küme yoktur

::: corollary cor:esy-plane (Düzlemde sistemler)
$n = 2$ ve $U \subset \mathbb{R}^2$ açık olsun.

1. $A$, $U$ üzerinde ölçülebilir olsun ve $a_0$, $a_1$ sabitleriyle Legendre koşulunu sağlasın ve $u \in H^1(U; \mathbb{R}^N)$, $\operatorname{div}(A \nabla u) = 0$'ın bir zayıf çözümü olsun. O zaman $u$, $U$'nun kompakt alt kümeleri üzerinde $1 - \frac2p$ üssüyle Hölder süreklidir; burada $p > 2$, @lem:esy-meyers lemmasındaki sayıdır. Bu sayı yalnızca $N$, $a_0$ ve $a_1$'e bağlıdır.
2. @thm:esy-partial teoreminde $n = 2$ için tekil küme boştur.
:::

::: proof
*Madde 1.* $B_R(x_0) \subset U$ ise @lem:esy-meyers gereğince $B_{R/2}(x_0)$ yuvarı üzerinde $\nabla u \in L^p$'dir. Şimdi $p > n = 2$ için @thm:esm-embedding teoremini kullanın.

*Madde 2.* $n = 2$ için $E(x, r) = \int_{B_r(x)} |\nabla u|^2 \, dy$'dir ve bu, her noktada $r \to 0$ iken $0$'a yakınsar.
:::

Demek ki düzlemde denklemlerin bağlaşımının zararı yoktur. 1\. maddede katsayılar herhangi bir şey olabilir, dolayısıyla yalnızca sınırlı olan bir $A(x, z)$ fonksiyonuyla $A(x, u(x))$ de olabilirler. Daha yüksek boyutlarda @lem:ecz-gehring lemmasından gelen kazanç $p > n$'ye ulaşmak için fazla küçüktür.

## Bir küreye dönüşümler

Kirpinin ikinci bir yaşamı vardır. Bir sıvı kristalde ince moleküller, bir cismin her $x$ noktasında bir $u(x)$ yönünü gösterir. En basit modelde enerji, harmonik fonksiyonlar için olduğu gibi $\int_U |\nabla u|^2 \, dx$'tir. Ama değerler birim küreye bağlıdır: $|u(x)| = 1$.

Denklemi bulmak için $\varphi \in C_c^\infty(U; \mathbb{R}^N)$ alın ve $u$'yu $u_t = \frac{u + t\varphi}{|u + t\varphi|}$ ile karşılaştırın. Enerjinin $t = 0$'daki türevi bütün $\varphi$'ler için $0$ ise $u$'ya küreye bir *zayıf harmonik dönüşüm* denir ve
$$ \int_U \nabla u : \nabla \varphi \, dx = \int_U |\nabla u|^2 \, u \cdot \varphi \, dx , \qquad \text{kısaca} \quad -\Delta u = |\nabla u|^2 \, u , \quad |u| = 1 . $$ {#eq:esy-harmonic-map}
@exr:esy-harmonic-map bu denklemi türetir ve $\frac{x}{|x|}$'in $\mathbb{R}^3$'ün yuvarı üzerinde onu çözdüğünü gösterir.

Sağ taraf $\nabla u$'ya göre ikinci derecedendir ve $u \in H^1$ için yalnızca $L^1$'dedir. Demek ki @thm:esy-partial burada hiçbir şey söylemez. Aslında bütün zayıf çözümler için böyle bir teorem yoktur: Rivière, $\mathbb{R}^3$'ün yuvarından küreye, her noktada süreksiz olan zayıf harmonik dönüşümler buldu [@riviere1995]. Bir teorem için denklemden fazlası gerekir. Sıradaki teorem enerjisi en küçük olan dönüşümler içindir.

::: remark rem:esy-schoen-uhlenbeck (Schoen ve Uhlenbeck teoremi)
$|u| = 1$ olan $u \in H^1(U; \mathbb{R}^N)$ enerjiyi en küçük yapsın: $|v| = 1$ ve $U$'nun kompakt bir alt kümesinin dışında $v = u$ olan bütün $v \in H^1(U; \mathbb{R}^N)$'ler için $\int_U |\nabla u|^2 \, dx \le \int_U |\nabla v|^2 \, dx$ olsun. O zaman $u$, [[hausdorff-dimension|Hausdorff boyutu]] en çok $n - 3$ olan kapalı bir $S$ kümesinin dışında pürüzsüzdür. $n = 3$ için $S$'nin noktaları yalıtıktır, $n = 2$ için küme boştur. Schoen ve Uhlenbeck bunu 1982'de bütün kompakt hedef manifoldlar için ispatladı [@schoenuhlenbeck1982].
:::

Birinci adım @lem:esy-small-energy lemmasındaki gibidir: küçük ölçeklenmiş enerji düzenliliği gerektirir. Bir boyutluk kazanç, en küçük yapan dönüşümler için olan bir formülden gelir. @eq:esy-scaled-energy içindeki $E(x, r)$ ile $r \mapsto E(x, r)$ fonksiyonu *artandır*. Demek ki yoğunluğun her noktada bir limiti vardır ve $u$'yu tekil bir noktanın yakınında büyütürsek ışınlar boyunca sabit olan bir dönüşüm elde ederiz. Böyle dönüşümler bir boyut aşağıda incelenebilir ve $3$ sayısına giden yol budur.

Bu sayı olabilecek en iyi sayıdır. Brezis, Coron ve Lieb, sınır değerleri $x$ olan, $\mathbb{R}^3$'ün yuvarından birim küreye bütün dönüşümler arasında enerjisi en küçük olanın $\frac{x}{|x|}$ olduğunu ispatladı [@breziscoronlieb1986]. Lin kısa bir ispat buldu [@lin1987]. Duvarda dışa doğru yönelmek zorunda olan bir kristal tekil noktadan kaçınamaz ve en ucuz durumu kirpidir. $n > 3$ için $\frac{(x_1, x_2, x_3)}{|(x_1, x_2, x_3)|}$ dönüşümü, boyutu $n - 3$ olan bir küme üzerinde tekildir. @fig:esy-dimensions iki teoremi karşılaştırıyor.

::: figure fig:esy-dimensions {fig=n11-esy-dimensions width=0.8}
$n = 2, \dots, 7$ için tekil kümenin boyutu için sınırlar. İçi boş noktalar $n - 2$'dedir: @thm:esy-partial teoremindeki gibi sistemler için $\mathcal{H}^{n-2}(S)$ ölçüsü $0$'dır. Dolu noktalar $n - 3$'tedir: bir küreye, enerjiyi en küçük yapan dönüşümler için boyut en çok $n - 3$'tür ve örnekler ona ulaşır. $n = 2$ için iki durumda da tekil nokta yoktur.
:::

::: check chk:esy-plane
1. De Giorgi'nin sisteminin $n = 2$ için üssü nedir? @cor:esy-plane sonucunun 1. maddesiyle karşılaştırın.
2. Gerçek değerli bir $v$ fonksiyonuyla $u = (\cos v, \sin v)$ olsun. $u$ için @eq:esy-harmonic-map denkleminin $\Delta v = 0$ demek olduğunu gösterin.
3. De Giorgi'nin alanı için $E(0, r)$ artan mıdır? Bu, harmonik dönüşümler için olan formülle bir çelişki midir?
:::
