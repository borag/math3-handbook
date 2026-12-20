---
title: Yüksek mertebeden türevler ve Taylor formülü
source: content/N2-multivariable-calculus/06-higher-derivatives/index.md
source_hash: "f85cd463"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Zeminin düz olduğu bir noktanın yakınında, bu nokta bir vadinin dibi mi, bir tepenin zirvesi mi, yoksa bir dağ geçidi mi? Gradyan üçünde de sıfırdır, bu yüzden birinci türev bunları birbirinden ayıramaz. Tek değişkende ikinci türev, minimum ile maksimum arasında karar verir. İki değişkende @fig:hder-hessian-shapes ile gösterilen üç biçim vardır ve ikinci türev bir matristir: ikinci kısmi türevlerin Hesse matrisi.

::: figure fig:hder-hessian-shapes {fig=n2-hessian-shapes width=0.95}
Bir kritik noktanın yakınında ikinci dereceden bir fonksiyonun üç biçimi. (a) Bir çanak, $x^2 + y^2$, Hesse matrisi $\operatorname{diag}(2, 2)$. (b) Bir kubbe, $-x^2 - y^2$, Hesse matrisi $\operatorname{diag}(-2, -2)$. (c) Bir eyer, $x^2 - y^2$, Hesse matrisi $\operatorname{diag}(2, -2)$: $x$ ekseni boyunca yükselir, $y$ ekseni boyunca alçalır.
:::

Bu bölüm yüksek mertebeden kısmi türevleri inceler. Schwarz teoremi, iki kısmi türev sürekli olduğunda türev alma sırasının önemli olmadığını gösterir. Bu yüzden Hesse matrisi simetriktir. Peano'nun bir örneği de koşulun gerekli olduğunu gösterir. Sonra N1'deki Taylor formülü, bir doğru parçasına kısıtlama yoluyla çok değişkenli duruma taşınır: önce Hesse matrisiyle ikinci mertebeden, sonra çoklu indislerle her mertebeden. Bölüm, Hesse matrisinin izi olan Laplace operatörüyle ve değerleri komşularının ortalaması olan harmonik fonksiyonlarla sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ikinci kısmi türevleri ve Hesse matrisini hesaplamak, karışık kısmi türevlerin ne zaman eşit olduğunu bilmek;
- çok değişkenli fonksiyonların $C^k$ ve $C^\infty$ sınıflarıyla çalışmak;
- Hesse matrisiyle ikinci mertebeden Taylor formülünü yazmak ve hatasını tahmin etmek;
- çoklu indislerle yüksek mertebeden Taylor formülünü yazmak;
- Laplace operatörlerini hesaplamak, fonksiyonların harmonik olup olmadığını test etmek ve Laplace operatörünü bir ızgara üzerinde yaklaşık olarak hesaplamak.

## Ön koşullar

Bölüm 4'ten kısmi türevleri ve gradyanı (@def:partial-derivative, @def:gradient), Jacobi matrisini (@def:jacobian-matrix) ve $C^1$ sınıfını (@def:class-c1-rn, @thm:c1-implies-differentiable) bilmeniz gerekir. Bölüm 5'ten bir eğri boyunca zincir kuralını (@eq:chain-along-curve) ve @sec:chain-mvt kısmındaki doğru parçası yöntemini bilmeniz gerekir. N1'den Lagrange kalanlı Taylor teoremini (@thm:taylor-lagrange), tek değişkende $C^k$ sınıflarını (@def:class-ck) ve ikinci türev testini (@thm:second-derivative-test) bilmeniz gerekir. A1'den kuadratik formları (@def:quadratic-form) ve simetrik matrisleri (@def:symmetric-matrix) bilmeniz gerekir.
