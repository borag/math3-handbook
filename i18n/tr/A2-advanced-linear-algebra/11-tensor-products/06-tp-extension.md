---
title: Skalerlerin genişletilmesi
source: content/A2-advanced-linear-algebra/11-tensor-products/06-tp-extension.md
source_hash: "ad7ae974"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A = \begin{bmatrix} 0.8 & -0.6 \\ 0.5 & 0.7 \end{bmatrix}$ gerçek matrisinin karakteristik polinomu $t^2 - 1.5t + 0.86$'dır ve gerçek özdeğeri yoktur. A1, $A$'yı $\mathbb{C}^2$ üzerinde etki ettirerek karmaşık özdeğerlerini buldu: $0.75 \pm 0.5454\,i$. Gerçek bir $V$ vektör uzayı üzerindeki bir $T$ operatörü için bunun bir anlamı yoktur, çünkü $V$'nin karmaşık vektörleri yoktur. Tensör çarpımı, $V$'den hiçbir taban seçmeden kurulan ve karmaşık vektörleri olan bir uzay verir.

## Karmaşıklaştırma

$\mathbb{C}$ cismi, $1, i$ tabanıyla 2 boyutlu gerçek bir vektör uzayıdır. Bu yüzden gerçek bir $V$ vektör uzayı için $\mathbb{R}$ üzerinde $\mathbb{C} \otimes_{\mathbb{R}} V$ tensör çarpımı tanımlıdır. Bu, gerçek bir vektör uzayıdır; onu karmaşık bir uzaya çeviriyoruz. $z \in \mathbb{C}$ için $m_z : \mathbb{C} \to \mathbb{C}$, $w \mapsto zw$ gerçek doğrusal dönüşümü olsun ve $z$ ile bir $t$ tensörünün çarpımını şöyle tanımlayın:
$$ z \cdot t = (m_z \otimes \mathrm{id}_V)(t), \qquad \text{yani} \quad z \cdot (w \otimes v) = (zw) \otimes v. $$
@prop:tp-map-product önermesindeki kurallar $z \cdot (z' \cdot t) = (zz') \cdot t$ eşitliğini, $m_{z + z'} = m_z + m_{z'}$ eşitliği de dağılma özelliğini verir. Gerçek $z$ için bu, gerçek skalerlerle bilinen çarpımdır.

::: definition def:tp-complexification (Karmaşıklaştırma)
Gerçek bir $V$ vektör uzayının **karmaşıklaştırma**sı (complexification), yukarıdaki karmaşık skalerlerle çarpımla birlikte $V_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} V$ karmaşık vektör uzayıdır. Gerçek bir $T : V \to W$ doğrusal dönüşümünün karmaşıklaştırması $T_{\mathbb{C}} = \mathrm{id}_{\mathbb{C}} \otimes T : V_{\mathbb{C}} \to W_{\mathbb{C}}$ dönüşümüdür.
:::

::: lean def:tp-complexification
:::

$T_{\mathbb{C}}$ dönüşümü karmaşık doğrusaldır: $T_{\mathbb{C}}$ ile $m_z \otimes \mathrm{id}$ değişmelidir, çünkü @prop:tp-map-product gereğince iki bileşke de $m_z \otimes T$'dir.

::: proposition prop:tp-complex-basis ($V_{\mathbb{C}}$'nin vektörleri ve tabanları) {lean="none: this library has the complexification, but not its basis from a real basis or the matrix of the complexified map"}
$V$ gerçek bir vektör uzayı olsun.

1. $V_{\mathbb{C}}$'nin her elemanı, $x, y \in V$ olmak üzere $1 \otimes x + i \otimes y$ biçiminde tek bir şekilde yazılabilir. Bunu $x + iy$ diye yazarız.
2. $e_1, \dots, e_n$, $V$'nin $\mathbb{R}$ üzerinde bir tabanı ise $1 \otimes e_1, \dots, 1 \otimes e_n$, $V_{\mathbb{C}}$'nin $\mathbb{C}$ üzerinde bir tabanıdır. Yani $\dim_{\mathbb{C}} V_{\mathbb{C}} = \dim_{\mathbb{R}} V$.
3. Gerçek bir $T$ doğrusal dönüşümü için $T_{\mathbb{C}}(x + iy) = Tx + i\,Ty$ olur ve 2. maddedeki tabanlarda $T_{\mathbb{C}}$'nin matrisi, $T$'nin gerçek matrisidir.
:::

::: proof
@thm:tp-basis gereğince, $\mathbb{C}$'nin $1, i$ gerçek tabanıyla $2n$ tane $1 \otimes e_k$ ve $i \otimes e_k$ tensörü $V_{\mathbb{C}}$'nin bir gerçek tabanını oluşturur. Terimleri gruplamak 1. maddeyi verir. $i \otimes e_k = i \cdot (1 \otimes e_k)$ olduğundan $1 \otimes e_k$ tensörleri $\mathbb{C}$ üzerinde gerer ve 1. madde bunların bağımsız olduğunu gösterir; bu da 2. maddedir. Madde 3, $T_{\mathbb{C}}(1 \otimes e_j) = 1 \otimes Te_j$ eşitliğinden çıkar. @exr:tp-complexify-basis alıştırması ayrıntıları istiyor.
:::

Yani $(\mathbb{R}^n)_{\mathbb{C}} = \mathbb{C}^n$ olur, gerçek bir matris $\mathbb{C}^n$ üzerinde aynı formülle etki eder ve gerçek bir $A$ matrisinin karmaşık özdeğerleri, $T_{\mathbb{C}}$ operatörünün özdeğerleridir. Artık bunlar, herhangi bir gerçek uzay üzerindeki bir $T$ operatörü için, taban kullanmadan tanımlıdır. Gerçek bir uzay olarak bakıldığında $V_{\mathbb{C}}$'nin boyutu $2n$'dir. Bu, @def:fld-restriction-of-scalars tanımındaki skalerlerin kısıtlanmasıdır.

$V_{\mathbb{C}}$ uzayında bir eşlenik alma dönüşümü vardır: $\overline{x + iy} = x - iy$. Bu, $\kappa \otimes \mathrm{id}_V$ dönüşümüdür; burada $\kappa(z) = \bar z$, $\mathbb{C}$ üzerinde gerçek doğrusaldır. Bu yüzden eşlenik alma gerçek doğrusaldır ve $\mathbb{C}$ üzerinde eşlenik doğrusaldır: $\overline{z \cdot t} = \bar z \cdot \bar t$. Eşlenik alma $T_{\mathbb{C}}$ ile değişmelidir. Yani $T_{\mathbb{C}} u = \lambda u$ ise $T_{\mathbb{C}} \bar u = \bar\lambda \bar u$ olur: gerçek bir operatörün karmaşık özdeğerleri, A1'in matrisler için gösterdiği gibi (@prop:eig-conjugate), eşlenik çiftler hâlinde gelir.

## Gerçek değişmez düzlemler

$T_{\mathbb{C}}$'nin karmaşık bir özvektörü, $T$'nin kendi içine gönderdiği gerçek bir düzlem verir.

::: proposition prop:tp-real-plane (Karmaşık bir özdeğerin düzlemi) {lean="none: the proof needs the real and imaginary parts of a vector of the complexification, which this library has not stated yet"}
$T$, gerçek bir $V$ vektör uzayı üzerinde bir operatör olsun. $b \ne 0$ olmak üzere $\lambda = a + ib$, $T_{\mathbb{C}}$'nin bir özdeğeri ve $u = x + iy$ bu özdeğere ait bir özvektör olsun. O zaman $x$ ve $y$ doğrusal bağımsızdır ve
$$ Tx = ax - by, \qquad Ty = bx + ay. $$ {#eq:tp-real-plane}
Yani $x$ ve $y$'nin gerdiği $P$ düzlemi $T$ altında değişmezdir ve $T$'nin $P$ üzerindeki matrisi, $x, y$ tabanında $\begin{bmatrix} a & b \\ -b & a \end{bmatrix}$ matrisidir.
:::

::: proof
@prop:tp-complex-basis önermesinin 3. maddesi gereğince $T_{\mathbb{C}} u = Tx + i\,Ty$ ve $\lambda u = (ax - by) + i(bx + ay)$ olur. 1. maddedeki teklik gereğince gerçek kısımlar birbirine, sanal kısımlar da birbirine eşittir; bu da @eq:tp-real-plane eşitliğidir. $x$ ve $y$ bağımlı olsaydı, bir $w \ne 0$ gerçek vektörüyle $u = (s + ir) \cdot (1 \otimes w)$ olurdu, dolayısıyla $1 \otimes Tw = \lambda \cdot (1 \otimes w)$ olurdu; sanal kısım $bw = 0$ verir ve bu yanlıştır.
:::

@prop:inv-real-invariant önermesindeki değişmez düzlemlerin kaynağı budur. $r = |\lambda|$ olmak üzere $\lambda = r(\cos\theta + i \sin\theta)$ yazın. $\begin{bmatrix} a & b \\ -b & a \end{bmatrix}$ matrisi, $-\theta$ açısıyla dönmenin matrisinin $r$ katıdır. Yani $P$ düzleminde, $x, y$ tabanının koordinatlarında, $T$ operatörü her vektörü $-\theta$ açısı kadar döndürür ve uzunluğunu $r$ ile çarpar.

Kısmın başındaki $A$ matrisi için $\lambda = 0.75 + 0.5454\,i$ özdeğerinde $r = \sqrt{0.86} \approx 0.927$ olur. Bu yüzden her $p, Ap, A^2 p, \dots$ yörüngesi spiral çizerek 0'a yaklaşır ve her adımda $\theta \approx 36^\circ$ döner. @fig:tp-spiral içindeki resim bir yörüngeyi ve $x$ ile $y$ vektörlerini gösteriyor.

::: figure fig:tp-spiral {fig=a2-tp-spiral width=0.8}
$p = (1.6, 0.4)$ vektörünün $A = \begin{bmatrix} 0.8 & -0.6 \\ 0.5 & 0.7 \end{bmatrix}$ altındaki yörüngesi: noktalar $k = 0, \dots, 14$ için $A^k p$'dir. Siyah oklar, $A$'nın $\lambda = 0.75 + 0.5454\,i$ için bir özvektörünün gerçek kısmı $x$ ve sanal kısmı $y$'dir. $x, y$ tabanında $A$ matrisi, yaklaşık $-36^\circ$'lik bir dönmenin $0.927$ katıdır. Bu yüzden yörünge her adımda döner ve aynı çarpanla küçülür.
:::

## Başka cisimler

Yapıda $\mathbb{R}$ ve $\mathbb{C}$'ye özgü hiçbir şey yoktur. $F$'yi içeren bir $K$ cismi için, örneğin $\mathbb{Q} \subset \mathbb{R}$ ya da $\mathbb{F}_2 \subset \mathbb{F}_4$ için, $K \otimes_F V$ uzayı $K$ üzerinde bir vektör uzayıdır ve $\dim_K (K \otimes_F V) = \dim_F V$ olur. İspat, $K$'nin $F$ üzerindeki bir tabanıyla @prop:tp-complex-basis ispatının aynısıdır. Bu, skalerlerin $F$'den $K$'ye genişletilmesidir.

::: pitfall pit:tp-base-field (Tensör işaretinin altındaki cisim önemlidir)
$\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ uzayı $\mathbb{C}$ değildir. @thm:tp-basis gereğince $1 \otimes 1$, $1 \otimes i$, $i \otimes 1$, $i \otimes i$ gerçek tabanına sahiptir. Bu yüzden gerçek boyutu 4'tür ve (sol çarpana göre) karmaşık bir uzay olarak boyutu 2'dir. $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ içinde $i$'yi tensör işaretinin öbür yanına taşıyamazsınız: $i \otimes 1 \ne 1 \otimes i$. @exr:tp-c-tensor-c alıştırması $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ uzayının ne olduğunu buluyor.
:::

::: check chk:tp-extension
1. $(2 + i) \cdot \bigl((1 - i) \otimes e_1\bigr)$ ifadesini, $x, y \in \mathbb{R}^2$ olmak üzere $x + iy$ biçiminde yazın.
2. $\begin{bmatrix} 0 & -2 \\ 1 & 0 \end{bmatrix}$ gerçek matrisinin $\lambda = i\sqrt2$ için $u = (i\sqrt2, 1)$ özvektörü vardır. $x$ ve $y$'yi bulun ve @eq:tp-real-plane eşitliğini kontrol edin.
3. $\dim_{\mathbb{R}} \bigl(\mathbb{C}^2 \otimes_{\mathbb{R}} \mathbb{R}^3\bigr)$ kaçtır?
:::
