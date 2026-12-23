---
title: "Kök uzayı ayrışımı"
source: content/A9-lie-algebras/06-root-space-decomposition/05-rtsp-decomposition.md
source_hash: "26f967da"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Buradan bölümün sonuna kadar $H$, yarı basit $L$ cebirinin sabit tutulan maksimal bir toral alt cebiridir. Bütün kökler bu $H$'ye göre köklerdir.

## Kökler

::: definition def:rtsp-root (Kökler)
Adjoint modülün $H$'ye göre sıfırdan farklı bir ağırlığına $L$ **Lie cebirinin kökü** (root of a Lie algebra) denir; kök, $H$'ye göredir. Demek ki $\alpha \in H^*$ ancak ve ancak $\alpha \neq 0$ ve $L_\alpha \neq 0$ ise bir köktür. Bütün köklerin kümesi $\Phi$'dir.
:::

::: lean def:rtsp-root
:::

::: definition def:rtsp-root-space (Kök uzayları)
$\alpha \in \Phi$ için $L_\alpha = \{x \in L : [h, x] = \alpha(h)x \text{ şunların her biri için: } h \in H\}$ ağırlık uzayına $\alpha$'nın **kök uzayı** (root space) denir. Sıfırdan farklı elemanları $\alpha$ için kök vektörleridir.
:::

::: lean def:rtsp-root-space
:::

$0$ fonksiyonu adjoint modülün bir ağırlığıdır, ama bir kök değildir. Ağırlık uzayının rolü başkadır: bu uzay $H$'dir.

::: proposition prop:rtsp-decomposition (Ayrışım)
$H$, $\mathbb{C}$ üzerinde yarı basit $L$ Lie cebirinin maksimal bir toral alt cebiri ve $\Phi$ köklerin kümesi olsun. O zaman $\Phi$ sonludur ve
$$ L = H \oplus \bigoplus_{\alpha \in \Phi} L_\alpha . $$ {#eq:rtsp-decomposition}
Buna $L$'nin **kök uzayı ayrışımı** (root space decomposition) denir. Toplam terimleri şunları sağlar:

1. $[H, H] = 0$'dır ve $h \in H$ ile $x \in L_\alpha$ için $[h, x] = \alpha(h)x$'tir;
2. $\alpha, \beta \in \Phi$ için $[L_\alpha, L_\beta] \subseteq L_{\alpha + \beta}$'dır. Demek ki bu parantez $\beta = -\alpha$ olduğunda $H$'nin içindedir ve $\alpha + \beta$ ne bir kök ne de $0$ olduğunda $0$'dır;
3. $\kappa(H, L_\alpha) = 0$'dır ve $\alpha + \beta \neq 0$ olduğunda $\kappa(L_\alpha, L_\beta) = 0$'dır.
:::

::: proof
@prop:rtsp-weight-decomposition gereğince $L$, adjoint modülün sonlu sayıda ağırlık uzayının direkt toplamıdır. Sıfırdan farklı ağırlıklar köklerdir ve @thm:rtsp-centralizer gereğince $L_0 = C_L(H) = H$'dir. 1. madde, @prop:rtsp-toral-abelian ile $L_\alpha$'nın tanımıdır. 2. madde, $L_0 = H$ ile @prop:rtsp-additive önermesidir; burada $\alpha + \beta$ bir ağırlık olmadığında $L_{\alpha + \beta} = 0$'dır. 3. madde @prop:rtsp-orthogonality önermesidir.
:::

::: lean prop:rtsp-decomposition
:::

::: example ex:rtsp-sln-roots ($\mathfrak{sl}_n$'nin kökleri)
$n \geq 2$ olsun ve $H$, $\mathfrak{sl}_n$'deki izi $0$ olan köşegen matrislerin uzayı olsun. $H$ toraldır, çünkü @eq:lalg-matrix-units eşitliğinden her $\operatorname{ad} h$, $i \neq j$ olan $E_{ij}$'lerden ve $H$'nin bir tabanından oluşan tabanda köşegendir. Bütün $H$ ile değişmeli bir matris köşegendir, dolayısıyla $H$ maksimaldir. Kökler şunlardır:
$$ \Phi = \{\varepsilon_i - \varepsilon_j : 1 \leq i, j \leq n,\ i \neq j\}, \qquad L_{\varepsilon_i - \varepsilon_j} = \mathbb{C}E_{ij} . $$
Bu fonksiyonlar $H$ üzerinde birbirinden farklıdır. $n = 2$ için iki tanedir. $n \geq 3$ için $h$'nin elemanlarını, $h_1 + \dots + h_n = 0$ olmak üzere, bütün $h_i - h_j$ farkları birbirinden farklı olacak biçimde seçebiliriz. Sayım $n^2 - 1 = (n - 1) + n(n - 1)$'dir.
:::

## Bloklar hâlinde Killing formu

$L$'nin bir tabanını, $H$'nin bir tabanından ve kök uzaylarının tabanlarından, $\alpha$ ile $-\alpha$ yan yana olacak biçimde seçin. Önermenin 3. maddesine göre $\kappa$'nın matrisinin köşegen boyunca blokları vardır: $H$ için tek bir blok ve her $\pm\alpha$ çifti için tek bir blok. Çiftin bloğunda $L_\alpha$'nın kendisiyle olan elemanları $0$'dır. @fig:rtsp-orthogonality içindeki resim, $\kappa(x, y) = 6\operatorname{tr}(xy)$ olan $\mathfrak{sl}_3$'ü gösterir. $H$'nin $E_{11} - E_{22}$, $E_{22} - E_{33}$ tabanı üzerinde blok şudur:
$$ \begin{bmatrix} 12 & -6 \\ -6 & 12 \end{bmatrix} . $$ {#eq:rtsp-sl3-gram}

::: figure fig:rtsp-orthogonality {fig=a9-rtsp-orthogonality width=0.65}
$\mathfrak{sl}_3$ üzerinde $\kappa = 6\operatorname{tr}(xy)$'nin, iki köşegen matristen ve karşıt çiftler hâlinde sıralanmış altı $E_{ij}$'den oluşan tabandaki matrisi. Büyüklüğü $2$ olan dört bloğun dışındaki bütün elemanlar $0$'dır.
:::

$H$ üzerinde Killing formunu doğrudan kökler verir.

::: proposition prop:rtsp-form-sum ($H$ üzerindeki Killing formu)
$h, h' \in H$ için
$$ \kappa(h, h') = \sum_{\alpha \in \Phi} \dim(L_\alpha)\,\alpha(h)\alpha(h') . $$ {#eq:rtsp-form-sum}
:::

::: proof
$\operatorname{ad} h \operatorname{ad} h'$ operatörü $H$ üzerinde $0$'dır ve $L_\alpha$'yı $\alpha(h)\alpha(h')$ ile çarpar. İzi sağdaki toplamdır.
:::

::: lean prop:rtsp-form-sum
:::

::: example ex:rtsp-form-sum ($\mathfrak{sl}_3$'te bir kontrol)
$h = E_{11} - E_{22} = \operatorname{diag}(1, -1, 0)$ olsun. Altı kökün $h$'deki değerleri $\pm2$, $\pm1$, $\pm1$'dir. Karelerin toplamı $8 + 2 + 2 = 12$'dir; bu, @eq:rtsp-sl3-gram matrisinin ilk elemanıdır. $h' = \operatorname{diag}(0, 1, -1)$ için $\varepsilon_1 - \varepsilon_2$, $\varepsilon_2 - \varepsilon_3$, $\varepsilon_1 - \varepsilon_3$ köklerinin değerleri $-1, 2, 1$'dir. Demek ki $\kappa(h, h') = 2(2 \cdot (-1) + (-1) \cdot 2 + 1 \cdot 1) = -6$'dır.
:::

## Ayrışımın henüz söylemedikleri

$\mathfrak{sl}_3$'te her kök uzayı bir doğrudur ve $L_{\alpha + \beta}$ bir kök uzayı olduğunda $[L_\alpha, L_\beta]$ onun tamamıdır. Önerme bu iki olgunun hiçbirini vermez. $\alpha$ ile birlikte $2\alpha$'nın da bir kök olmasını dışlamaz. Bu olgular için bir araç daha gerekir: her kök için $\mathfrak{sl}_2$'nin bir kopyası.

::: check chk:rtsp-decomposition
1. $\alpha$ bir kök ve $x \in L_\alpha$ olsun. $\kappa(x, x)$ nedir? $\kappa$, bütün $L_\alpha \oplus L_{-\alpha}$ üzerinde $0$ olabilir mi?
2. $\mathfrak{sl}_3$'te $x = E_{12} + 2E_{21} + \operatorname{diag}(1, 1, -2)$'yi kök uzayı ayrışımı boyunca bir toplam olarak yazın ve $\kappa(x, x)$'i bundan hesaplayın.
3. $L$'nin boyutu $14$, $H$'nin boyutu $2$'dir. Kök uzaylarının boyutlarının toplamı nedir? Köklerin sayısı neden çift sayı olmak zorundadır?
:::
