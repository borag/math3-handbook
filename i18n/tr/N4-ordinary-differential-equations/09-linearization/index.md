---
title: "Denge noktaları ve doğrusallaştırma"
source: content/N4-ordinary-differential-equations/09-linearization/index.md
source_hash: "7f5cced9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürtünmeli bir sarkacın iki tür denge konumu vardır: dümdüz aşağı sarkmak ve dümdüz yukarıda dengede durmak. Birincisinin yakınında her hareket gitgide azalan genlikle salınır ve durur. İkincisinin yakınında hemen hemen her hareket oradan uzaklaşır; yalnızca ince bir hareketler kümesi tam tepeye tırmanır. @fig:lzn-opening iki durumu faz düzleminde, alanın türevinin her denge konumunda verdiği Bölüm 2'nin doğrusal sistemleriyle yan yana gösteriyor. Her denge konumunun yakınında iki resim birbiriyle uyuşur. Bu bölüm bu uyuşmayı kesin hâle getirir ve nerede bozulduğunu bulur.

::: figure fig:lzn-opening {fig=n4-lzn-opening width=1.0}
Sönümlü sarkaç $x_1' = x_2$, $x_2' = -\sin x_1 - x_2/2$. Solda: $|x_1| \le 4.4$, $|x_2| \le 2.6$ penceresindeki yörüngeler. $(0, 0)$ ve $(\pm 2\pi, 0)$ denge noktaları, yakınındaki yörüngeleri çeker. $(\pm\pi, 0)$ eyer noktalarından (içi boş daireler) geçen eğriler, eyere yakınsayan noktaların (vurgu renginde) ve eyerden gelen noktaların (kesikli, vurgu renginde) eğrileridir. Ortada: $(0, 0)$ noktasındaki doğrusal sistem, kararlı bir odak. Sağda: $(\pi, 0)$ noktasındaki doğrusal sistem, iki özvektör doğrusuyla bir eyer.
:::

Bölüm 2'nin doğrusal sistemleri $e^{tA}$ üstelleriyle çözülür ve faz portreleri birkaç türe ayrılır. Doğrusal olmayan bir $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ sistemi nadiren çözülebilir. Ama bir $\mathbf{p}$ denge noktasında $A = D\mathbf{f}(\mathbf{p})$ Jacobi matrisi bir doğrusal sistem verir: doğrusallaştırma. Akışın $\mathbf{p}$ noktasındaki türevi $e^{tA}$'dır. $A$'nın bütün özdeğerlerinin gerçek kısmı negatifse $\mathbf{p}$, yakınındaki her çözümü üstel bir hızla çeker. Bunu $A$'ya uyarlanmış bir normla ispatlarız. Hiçbir özdeğer sanal eksen üzerinde değilse denge noktası hiperbolik olur. O zaman Hartman ve Grobman teoremi, $\mathbf{p}$ yakınında akışın, sürekli bir koordinat değişimiyle görülen doğrusal akış olduğunu söyler. Kararlı manifold teoremi, bir eyere yakınsayan noktaların, kararlı özvektörlere teğet pürüzsüz bir eğri ya da yüzey oluşturduğunu söyler. Bunu düzlemde bir eyer için bir büzülme dönüşümüyle ispatlarız ve bir program onu hesaplar. Bir özdeğer sanal eksen üzerindeyse doğrusallaştırma karar vermez: doğrusal bir merkez iki yönden birinde bir spirale dönüşebilir. Bir parametre değişirken bir denge noktası hiperbolikliğini yitirdiğinde portre değişebilir. Bu tür iki değişim eyer-düğüm çatallanması ve bir periyodik yörüngenin doğduğu Hopf çatallanmasıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- düzlemsel bir sistemin denge noktalarını bulmak, her birinde Jacobi matrisini hesaplamak ve doğrusallaştırmayı sınıflandırmak;
- akışın bir denge noktasındaki türevinin $e^{tA}$ olduğunu göstermek;
- bütün özdeğerlerinin gerçek kısmı negatif olan bir denge noktasının, uyarlanmış bir iç çarpımla, yakınındaki çözümleri üstel olarak çektiğini ispatlamak;
- Hartman ve Grobman teoremini ifade etmek, bir boyutta ispatlamak ve bir topolojik eşlenikliğin neyi koruyup neyi yitirdiğini söylemek;
- kararlı manifold teoremini ifade etmek, düzlemde bir eyer için fonksiyonlar üzerinde bir büzülme dönüşümüyle ispatlamak ve kararlı ve kararsız manifoldları sayısal olarak hesaplamak;
- doğrusallaştırmanın davranışa karar vermediği örnekler vermek;
- düzlemsel sistemlerden oluşan bir ailede eyer-düğüm ve Hopf çatallanmasını tanımak.

## Ön koşullar

Bölüm 1'den denge noktalarını ve türev testini (@def:foe-equilibrium, @prop:foe-sign-test) ve çatallanmaları (@def:foe-bifurcation, @prop:foe-saddle-node) bilmeniz gerekir. Bölüm 2'den bir doğrusal sistemin $e^{tA}$ çözümünü (@thm:lsys-exp-solution) ve düzlemsel sistemlerin sınıflandırmasını (@thm:lsys-classification) bilmeniz gerekir. Bölüm 3'ten akışı (@def:exu-flow) ve bir kompakt kümede kalan çözümün her zaman için var olduğunu (@thm:exu-blowup) bilmeniz gerekir. Bölüm 4'ten varyasyonel denklemi (@def:dep-variational) ve akışın türevini (@thm:dep-differentiable) bilmeniz gerekir. N2'den Jacobi matrisini (@def:jacobian-matrix, @thm:jacobian-represents-derivative), N3'ten Banach sabit nokta teoremini (@thm:cmap-banach) bilmeniz gerekir. A2'den Schur teoremini (@thm:spec-schur) ve spektral yarıçap yakınındaki normu (@lem:man-norm-near-rho) bilmeniz gerekir.
