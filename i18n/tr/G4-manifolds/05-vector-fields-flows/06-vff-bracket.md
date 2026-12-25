---
title: Lie parantezi
source: content/G4-manifolds/05-vector-fields-flows/06-vff-bracket.md
source_hash: "316b8c04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@prop:vff-derivation gereğince, pürüzsüz bir alan $C^\infty(M)$'nin bir türetmesidir. $X$ ve $Y$ alanlarının operatör olarak bileşkesi alınabilir, $f \mapsto X(Yf)$, ama bileşke bir alan değildir: ikinci türevleri alır. $\mathbb{R}^2$ üzerinde $X = \partial/\partial x$ ve $Y = x \, \partial/\partial y$ olsun. O zaman
$$ X(Yf) = \frac{\partial}{\partial x}\Big( x \frac{\partial f}{\partial y} \Big) = \frac{\partial f}{\partial y} + x \frac{\partial^2 f}{\partial x \, \partial y} , \qquad Y(Xf) = x \frac{\partial^2 f}{\partial y \, \partial x} . $$
İkinci türevler farkta birbirini götürür ve $X(Yf) - Y(Xf) = \partial f/\partial y$ olur. Bu yine bir alandır.

::: definition def:vff-lie-bracket (Lie parantezi)
$X$ ve $Y$, $M$ üzerinde pürüzsüz vektör alanları olsun. $C^\infty(M)$ üzerinde şöyle verilen $[X, Y]$ operatörüne bunların **Lie parantezi** (Lie bracket) denir:
$$ [X, Y] f = X(Yf) - Y(Xf) . $$ {#eq:vff-bracket}
:::

::: lean def:vff-lie-bracket
:::

$[X, Y]$ operatörü doğrusaldır ve çarpım kuralına uyar: $X(Y(fg)) - Y(X(fg))$ açıldığında, her çarpanda bir türev bulunan terimler ikişer ikişer birbirini götürür; @exr:vff-bracket-derivation alıştırması bunu kontrol etmenizi ister. Böylece @prop:vff-derivation gereğince $[X, Y]$ pürüzsüz bir vektör alanıdır, bu alana $X$ ve $Y$ **vektör alanlarının Lie parantezi** denir. Bir noktada $[X, Y]_p f = X_p(Yf) - Y_p(Xf)$ olur.

::: proposition prop:vff-bracket-coordinates (Koordinatlarda parantez) {lean="none: this library has not stated it yet"}
Bir $(x^i)$ haritasında $X = \sum_j X^j \, \partial/\partial x^j$ ve $Y = \sum_j Y^j \, \partial/\partial x^j$ olsun. O zaman şu eşitlik geçerlidir:
$$ [X, Y] = \sum_{i=1}^n \sum_{j=1}^n \Big( X^j \frac{\partial Y^i}{\partial x^j} - Y^j \frac{\partial X^i}{\partial x^j} \Big) \frac{\partial}{\partial x^i} . $$ {#eq:vff-bracket-coordinates}
$\mathbb{R}^n$ içindeki bir açık küme üzerinde, $\mathbb{R}^n$'ye dönüşümler olarak yazılan alanlar için bu, $[X, Y] = DY \, X - DX \, Y$ olur.
:::

::: proof
@eq:tgt-components gereğince $[X, Y]$'nin $i$ bileşeni $[X, Y] x^i = X(Y^i) - Y(X^i)$ olur ve $X(Y^i) = \sum_j X^j \, \partial Y^i/\partial x^j$ olur.
:::

$X = \partial/\partial x$ ve $Y = x \, \partial/\partial y$ için yalnızca $X^1 \, \partial Y^2/\partial x = 1$ terimi kalır, dolayısıyla yukarıda bulduğumuz gibi $[X, Y] = \partial/\partial y$ olur. Koordinat alanlarının parantezi $0$'dır: $[\partial/\partial x^i, \partial/\partial x^j] f = \partial_i \partial_j \hat{f} - \partial_j \partial_i \hat{f} = 0$.

## Parantezin kuralları

::: theorem thm:vff-bracket-jacobi (Parantezin özellikleri)
$M$ üzerinde pürüzsüz $X$, $Y$, $Z$ vektör alanları ve $f, g \in C^\infty(M)$ için:

1. Parantez $\mathbb{R}$ üzerinde çift doğrusaldır ve $[Y, X] = -[X, Y]$ olur.
2. **Jacobi özdeşliği** (Jacobi identity) geçerlidir:
$$ [X, [Y, Z]] + [Y, [Z, X]] + [Z, [X, Y]] = 0 . $$ {#eq:vff-jacobi}
3. $[fX, gY] = fg \, [X, Y] + f \, (Xg) \, Y - g \, (Yf) \, X$.
4. $F \colon M \to N$ pürüzsüz olsun. $X_1$ ve $X_2$, $Y_1$ ve $Y_2$ ile $F$-ilişkili ise $[X_1, X_2]$, $[Y_1, Y_2]$ ile $F$-ilişkilidir.
:::

::: proof
1. İkisi de @eq:vff-bracket ifadesinden hemen çıkar.
2. Üç parantezi bir $h$ fonksiyonu üzerinde açın. İlki $XYZh - XZYh - YZXh + ZYXh$ olur; burada $XYZh$, $X(Y(Zh))$ demektir. Diğer ikisi $X \to Y \to Z \to X$ devirli değişimiyle elde edilir:
$$ YZXh - YXZh - ZXYh + XZYh , \qquad ZXYh - ZYXh - XYZh + YXZh . $$
$X$, $Y$, $Z$'nin altı sıralamasının her biri iki kez, her işaretle bir kez görünür. Bu yüzden toplam $0$'dır.
3. $[fX, gY]$ ifadesini $h$ üzerine uygulayın. Çarpım kuralı gereğince $fX(gYh) = fg \, XYh + f \, (Xg) \, Yh$ ve $gY(fXh) = gf \, YXh + g \, (Yf) \, Xh$ olur. Farkı alın.
4. @lem:vff-related-functions iki kez uygulanırsa $X_1 X_2 (f \circ F) = X_1 \big( (Y_2 f) \circ F \big) = (Y_1 Y_2 f) \circ F$ olur. $1$ ile $2$'nin yerleri değiştirilmiş aynı ifadeyi çıkarın ve @lem:vff-related-functions lemmasını bir kez daha uygulayın.
:::

::: lean thm:vff-bracket-jacobi
:::

Madde 4, bir difeomorfizma için $F_*[X, Y] = [F_*X, F_*Y]$ olduğunu söyler. Demek ki @eq:vff-bracket-coordinates bir harita kullansa da parantez haritadan bağımsızdır. 3. madde, parantezin $C^\infty(M)$ üzerinde doğrusal olmadığını gösterir: $f$ ve $g$'nin türevleri işe karışır. Çarpık simetrik olan ve @eq:vff-jacobi eşitliğine uyan çift doğrusal bir çarpımı olan bir vektör uzayına Lie cebiri denir. Böylece $\mathfrak{X}(M)$ parantezle bir Lie cebiridir ve $\dim M \ge 1$ olduğunda sonsuz boyutludur.

## Kürenin dönme alanları

$\mathbf{a} \in \mathbb{R}^3$ için $V_{\mathbf{a}}(\mathbf{x}) = \mathbf{a} \times \mathbf{x}$ olsun; bu, A1'deki [[cross-product|vektörel çarpım]]dır. $\mathbf{a}$ ekseni etrafındaki dönmenin hız alanıdır ve $\mathbf{x} \cdot (\mathbf{a} \times \mathbf{x}) = 0$ olduğundan $S^2$'ye teğettir. @ex:vff-sphere-rotation içindeki alanlar $L_x = V_{\mathbf{e}_1} = (0, -z, y)$, $L_y = V_{\mathbf{e}_2} = (z, 0, -x)$ ve $L_z = V_{\mathbf{e}_3} = (-y, x, 0)$ alanlarıdır.

::: proposition prop:vff-rotation-brackets (Dönme alanlarının parantezleri) {lean="none: this library has not stated it yet"}
$\mathbf{a}, \mathbf{b} \in \mathbb{R}^3$ için $\mathbb{R}^3$ ve $S^2$ üzerinde $[V_{\mathbf{a}}, V_{\mathbf{b}}] = -V_{\mathbf{a} \times \mathbf{b}}$ olur. Özel olarak
$$ [L_x, L_y] = -L_z , \qquad [L_y, L_z] = -L_x , \qquad [L_z, L_x] = -L_y . $$ {#eq:vff-rotation-brackets}
:::

::: proof
$V_{\mathbf{b}}$ doğrusaldır, dolayısıyla $DV_{\mathbf{b}} \, \mathbf{v} = \mathbf{b} \times \mathbf{v}$ olur. @prop:vff-bracket-coordinates gereğince
$$ [V_{\mathbf{a}}, V_{\mathbf{b}}](\mathbf{x}) = \mathbf{b} \times (\mathbf{a} \times \mathbf{x}) - \mathbf{a} \times (\mathbf{b} \times \mathbf{x}) . $$
Vektörel çarpımın kendi Jacobi özdeşliği vardır: $\mathbf{a} \times (\mathbf{b} \times \mathbf{x}) + \mathbf{b} \times (\mathbf{x} \times \mathbf{a}) + \mathbf{x} \times (\mathbf{a} \times \mathbf{b}) = \mathbf{0}$. Bu özdeşlik $\mathbf{a} \times (\mathbf{b} \times \mathbf{c}) = (\mathbf{a} \cdot \mathbf{c})\mathbf{b} - (\mathbf{a} \cdot \mathbf{b})\mathbf{c}$ eşitliğinden çıkar. $\mathbf{x} \times \mathbf{a} = -\mathbf{a} \times \mathbf{x}$ ile birlikte $\mathbf{b} \times (\mathbf{a} \times \mathbf{x}) - \mathbf{a} \times (\mathbf{b} \times \mathbf{x}) = \mathbf{x} \times (\mathbf{a} \times \mathbf{b}) = -V_{\mathbf{a} \times \mathbf{b}}(\mathbf{x})$ verir. $S^2$ üzerinde alanlar, $\mathbb{R}^3$ alanlarıyla $\iota$-ilişkilidir. Bu yüzden @thm:vff-bracket-jacobi teoremindeki 4. madde sonucu $S^2$'ye taşır.
:::

Demek ki dönme alanlarının parantezi, işaret farkıyla eksenlerinin vektörel çarpımıdır. $L_x$, $L_y$, $L_z$ alanları $\mathfrak{X}(S^2)$ içinde $3$ boyutlu bir Lie cebiri gerer; bu, $SO(3)$ dönme grubunun Lie cebiridir. Bölüm 12 ona yeniden rastlar ve işareti açıklar.

## Parantez akışların farkını ölçer

$X$ boyunca $t$ süresi yürüyün, sonra $Y$ boyunca, sonra $X$ boyunca geri, sonra $Y$ boyunca geri. Akışlar değişmeli olsaydı başlangıca dönerdiniz. $X = \partial/\partial x$ ve $Y = x \, \partial/\partial y$ için dönmezsiniz. $(x_0, y_0)$ noktasından başlayan yolun dört parçası şu noktalara götürür:
$$ (x_0 + t, \, y_0) , \quad (x_0 + t, \, y_0 + t(x_0 + t)) , \quad (x_0, \, y_0 + t(x_0 + t)) , \quad (x_0, \, y_0 + t(x_0 + t) - tx_0) , $$
ve son nokta $(x_0, y_0 + t^2)$ olur. Fark $t^2 \, \partial/\partial y = t^2 [X, Y]$ olur; @fig:vff-bracket-gap içindeki resmin (a) paneli bunu gösterir.

::: proposition prop:vff-bracket-gap (Dört akışın farkı) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
$X$ ve $Y$, $M$ üzerinde sırasıyla $\theta$ ve $\psi$ akışlı pürüzsüz alanlar olsun ve $p \in M$ olsun. Küçük $|t|$ için
$$ c(t) = \psi_{-t} \circ \theta_{-t} \circ \psi_t \circ \theta_t(p) $$
noktası tanımlıdır ve $p$'deki bir haritada şu eşitlik geçerlidir:
$$ \hat{c}(t) = \hat{p} + t^2 \, [X, Y]^\wedge(\hat{p}) + O(t^3) , $$ {#eq:vff-gap}
burada $\hat{p}$ ve $[X, Y]^\wedge$, noktanın ve parantezin haritadaki bileşenleridir.
:::

::: proof
$K$, $p$'nin kompakt bir komşuluğu olsun. Her iki alan için @lem:vff-uniform-time ve akışların sürekliliği gereğince, aşağıdaki dört nokta küçük $|t|$ için tanımlıdır ve $K$ içinde kalır. Haritada çalışın ve alanları $\mathbb{R}^n$'ye giden dönüşümler olarak alıp $\mathbf{a} = X(\hat{p})$, $\mathbf{b} = Y(\hat{p})$, $A = DX(\hat{p})$ ve $B = DY(\hat{p})$ yazın. $\theta$ pürüzsüz olduğundan $t$ değişkeninde Taylor teoremi şunu verir:
$$ \theta_t(\mathbf{x}) = \mathbf{x} + t \, X(\mathbf{x}) + \tfrac{t^2}{2} \, DX(\mathbf{x}) X(\mathbf{x}) + O(t^3) , $$
bu yaklaşım $\hat{p}$ yakınındaki $\mathbf{x}$ için düzgündür, çünkü $\frac{d^2}{dt^2} \theta_t(\mathbf{x}) = DX(\theta_t(\mathbf{x})) \, X(\theta_t(\mathbf{x}))$. Aynısı $\psi$ ve $Y$ için de geçerlidir. Aşağıdaki dört noktanın her biri $\hat{p} + O(t)$ olduğundan, oradaki $X$ ve $Y$, $\mathbf{a}$ ve $\mathbf{b}$ artı $A$ ve $B$'nin yer değiştirmeye uygulanışı artı $O(t^2)$ olur. $t^2$'ye kadar olan terimleri tutun:
$$ \begin{aligned} \mathbf{x}_1 = \theta_t(\hat{p}) &= \hat{p} + t\mathbf{a} + \tfrac{t^2}{2} A\mathbf{a} , \\ \mathbf{x}_2 = \psi_t(\mathbf{x}_1) &= \mathbf{x}_1 + t(\mathbf{b} + tB\mathbf{a}) + \tfrac{t^2}{2} B\mathbf{b} = \hat{p} + t(\mathbf{a} + \mathbf{b}) + t^2 \big( \tfrac12 A\mathbf{a} + B\mathbf{a} + \tfrac12 B\mathbf{b} \big) , \\ \mathbf{x}_3 = \theta_{-t}(\mathbf{x}_2) &= \mathbf{x}_2 - t\big( \mathbf{a} + tA(\mathbf{a} + \mathbf{b}) \big) + \tfrac{t^2}{2} A\mathbf{a} = \hat{p} + t\mathbf{b} + t^2 \big( B\mathbf{a} - A\mathbf{b} + \tfrac12 B\mathbf{b} \big) , \\ \mathbf{x}_4 = \psi_{-t}(\mathbf{x}_3) &= \mathbf{x}_3 - t(\mathbf{b} + tB\mathbf{b}) + \tfrac{t^2}{2} B\mathbf{b} = \hat{p} + t^2 (B\mathbf{a} - A\mathbf{b}) , \end{aligned} $$
her biri $O(t^3)$ hatasıyla. @prop:vff-bracket-coordinates gereğince $B\mathbf{a} - A\mathbf{b} = DY \, X - DX \, Y = [X, Y]^\wedge(\hat{p})$ olur.
:::

Böylece parantez, akışların ikinci mertebeden kusurudur. $t\mathbf{a}$ ve $t\mathbf{b}$ birinci mertebe terimleri herhangi iki alan için birbirini götürür ve geriye parantez kalır. $\partial/\partial x$ ve $x \, \partial/\partial y$ alanları için $O(t^3)$ hata terimi sıfırdır. $L_x$ ve $L_y$ dönme alanları için sıfır değildir ve fark yalnızca ikinci mertebeye kadar $t^2 [L_x, L_y] = -t^2 L_z$ olur. @fig:vff-bracket-gap içindeki resmin (b) paneli bunu ölçer.

::: figure fig:vff-bracket-gap {fig=g4-vff-bracket-gap width=1.0}
(a) $p = (0.3, 0.2)$ noktasından $X = \partial/\partial x$, $Y = x \, \partial/\partial y$, $-X$ ve $-Y$ boyunca yolun dört parçası, her biri $t = 0.8$ süresince. Yol $p$'yi $(0, t^2) = (0, 0.64)$ kadar ıskalar. (b) $(0.3, -0.5, 0.7)$ noktasında $L_x$ ve $L_y$ için, $t = 0.2/2^k$, $k = 0, \dots, 5$ değerlerinde farkın uzunluğu $t$'ye karşı, logaritmik ölçeklerde. Noktalar eğimi $2$ olan bir doğru üzerinde durur.
:::

Fark, parantezi ikinci bir açıdan gösterir. $\theta_{-t}$ akışı, $\theta_t(p)$ noktasındaki $Y$ vektörünü $p$ noktasına geri taşır. Sonucun türevi parantezdir.

::: proposition prop:vff-lie-derivative (Bir akış boyunca türev olarak parantez) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
$X$ ve $Y$, $M$ üzerinde pürüzsüz alanlar olsun, $\theta$, $X$'in akışı olsun ve $p \in M$ olsun. O zaman şu eşitlik geçerlidir:
$$ [X, Y]_p = \frac{d}{dt}\Big|_{t = 0} \, d(\theta_{-t})_{\theta_t(p)} \big( Y_{\theta_t(p)} \big) . $$ {#eq:vff-lie-derivative}
:::

::: proof
Sağdaki vektörler $T_pM$ içindedir ve bir haritada $t$ bakımından pürüzsüzdür. Son ispattaki gösterimle $D\theta_{-t}(\mathbf{x}) = I - t \, DX(\mathbf{x}) + O(t^2)$ olur, çünkü $\frac{\partial}{\partial t} D\theta_t(\mathbf{x}) = DX(\theta_t(\mathbf{x})) \, D\theta_t(\mathbf{x})$. $\mathbf{x} = \theta_t(\hat{p}) = \hat{p} + t\mathbf{a} + O(t^2)$ noktasında $Y(\mathbf{x}) = \mathbf{b} + tB\mathbf{a} + O(t^2)$ olur. Böylece vektör $(I - tA)(\mathbf{b} + tB\mathbf{a}) + O(t^2) = \mathbf{b} + t(B\mathbf{a} - A\mathbf{b}) + O(t^2)$ olur ve $t = 0$'daki türevi $B\mathbf{a} - A\mathbf{b}$'dir.
:::

## Değişmeli akışlar

Parantez, iki akışın değişmeli olup olmadığını belirler. Bunu tam alanlar için ifade ederiz; @exr:vff-commuting-local bu varsayımı bir noktanın yakınında kaldırır.

::: theorem thm:vff-commuting-flows (Değişmeli akışlar) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
$X$ ve $Y$, $M$ üzerinde sırasıyla $\theta$ ve $\psi$ akışlı tam pürüzsüz alanlar olsun. Aşağıdakiler denktir.

1. $[X, Y] = 0$.
2. Her $\theta_t$, $Y$'yi kendisine taşır: tüm $t$ için $(\theta_t)_* Y = Y$.
3. Akışlar değişmelidir: tüm $s, t$ için $\theta_t \circ \psi_s = \psi_s \circ \theta_t$.
:::

::: proof
Madde 1'den madde 2'ye. $p$ sabit olsun ve $V(t) = d(\theta_{-t})_{\theta_t(p)}\big( Y_{\theta_t(p)} \big) \in T_pM$ alın. $q = \theta_t(p)$ olsun. Grup yasası ve zincir kuralı gereğince $V(t + h) = d(\theta_{-t})_q \Big( d(\theta_{-h})_{\theta_h(q)}\big( Y_{\theta_h(q)} \big) \Big)$ olur. $d(\theta_{-t})_q$ doğrusal dönüşümü $h$'ye bağlı değildir. Bu yüzden $q$'daki @eq:vff-lie-derivative gereğince $V'(t) = d(\theta_{-t})_q \big( [X, Y]_q \big) = 0$ olur. Böylece $V(t) = V(0) = Y_p$ olur. @eq:vff-pushforward gereğince $V(t)$, $(\theta_{-t})_* Y$ alanının $p$'deki değeridir, dolayısıyla her $t$ için $(\theta_{-t})_* Y = Y$ olur.

Madde 2'den madde 1'e. Madde 2 ve @eq:vff-pushforward gereğince @eq:vff-lie-derivative içindeki vektör her $t$ için $\big( (\theta_{-t})_* Y \big)_p = Y_p$ olur, bu yüzden bu vektörün türevi olan $[X, Y]_p$ sıfırdır.

Madde 2'den madde 3'e. Madde 2 gereğince $Y$, kendisiyle $\theta_t$-ilişkilidir. @prop:vff-related-flows gereğince $\theta_t$, $Y$'nin akışını kendisine taşır: $\theta_t \circ \psi_s = \psi_s \circ \theta_t$.

Madde 3'ten madde 2'ye. $\theta_t(\psi_s(p)) = \psi_s(\theta_t(p))$ eşitliğinin $s$'ye göre $s = 0$'daki türevini alın. Zincir kuralı $d(\theta_t)_p(Y_p) = Y_{\theta_t(p)}$ verir.
:::

$\partial/\partial x$ ve $\partial/\partial y$ için akışlar ötelemelerdir ve değişmelidir. $\partial/\partial x$ ve $x \, \partial/\partial y$ için değişmeli değildir; $\mathbb{R}^3$'ün iki ekseni etrafındaki dönmeler için de değildir. Bir kitabı önce bir eksen, sonra başka bir eksen etrafında çeyrek tur çevirmek, diğer sıraya göre farklı bir konum verir.

## Bir parantezi hesaplamak

Parantez, @eq:vff-bracket-coordinates ifadesinden sayısal türevlerle hesaplanabilir ve @prop:vff-bracket-gap önermesindeki farkla kontrol edilebilir.

::: algorithm alg:vff-bracket (Bir parantez ve akışların farkı)
Girdi: $\mathbb{R}^n$ içindeki bir açık küme üzerinde pürüzsüz $X$ ve $Y$ alanları, bir $\mathbf{x}$ noktası, bir $h$ adımı ve bir $t$ süresi.

1. $DY(\mathbf{x}) X(\mathbf{x})$ ve $DX(\mathbf{x}) Y(\mathbf{x})$ değerlerini $h$ adımlı merkezî farklarla hesaplayın ve farklarını $[X, Y](\mathbf{x})$ olarak döndürün.
2. $\mathbf{x}$'ten başlayarak $X$, $Y$, $-X$ ve $-Y$ alanlarını her biri $t$ süresince @alg:vff-flow ile izleyin ve son noktadan $\mathbf{x}$'i çıkararak fark olarak döndürün.

Çıktı: $h^2$ mertebesinde hatayla $[X, Y](\mathbf{x})$ ve $t^2 [X, Y](\mathbf{x}) + O(t^3)$ olan fark.
:::

```go file=examples/G4/flow/flow.go region=bracket
// Bracket returns the Lie bracket [X, Y](x) = DY(x) X(x) - DX(x) Y(x) in coordinates, with the derivatives of the
// fields along X(x) and Y(x) by central differences with the step h.
func Bracket(X, Y Field, x []float64, h float64) []float64 {
    dyx := directional(Y, x, X(x), h)
    dxy := directional(X, x, Y(x), h)
    out := make([]float64, len(x))
    for i := range x {
        out[i] = dyx[i] - dxy[i]
    }
    return out
}

// directional returns DF(x) v = (F(x + hv) - F(x - hv))/(2h) for a field F.
func directional(F Field, x, v []float64, h float64) []float64 {
    p, m := F(axpy(x, h, v)), F(axpy(x, -h, v))
    out := make([]float64, len(x))
    for i := range x {
        out[i] = (p[i] - m[i]) / (2 * h)
    }
    return out
}

// Gap returns the point reached from x by following X, Y, -X and -Y for the time t each, minus x: the gap
// theta^Y_{-t} theta^X_{-t} theta^Y_t theta^X_t (x) - x, which is t^2 [X, Y](x) + O(t^3). Each flow takes n steps.
func Gap(X, Y Field, x []float64, t float64, n int) []float64 {
    y := Flow(X, x, t, n)
    y = Flow(Y, y, t, n)
    y = Flow(X, y, -t, n)
    y = Flow(Y, y, -t, n)
    return axpy(y, -1, x)
}
```

Testler, $(0.4, -1.2)$ noktasında $[\partial/\partial x, x \, \partial/\partial y] = \partial/\partial y$ olduğunu ve $(0.3, -0.5, 0.7)$ noktasında $[L_x, L_y] = -L_z$ olduğunu, ikisini de $10^{-9}$ hassasiyetle kontrol eder. $\partial/\partial x$ ve $x \, \partial/\partial y$ alanlarının orijindeki farkı $t = 0.3$ için, yukarıda hesaplandığı gibi, $10^{-12}$ hassasiyetle $(0, 0.09)$ olur. $(0.3, -0.5, 0.7)$ noktasında $L_x$ ve $L_y$ için, her akışta $50$ adımla, $\lvert \mathrm{fark}/t^2 - [L_x, L_y] \rvert$ hatası şöyledir:

| $t$ | $0.2$ | $0.1$ | $0.05$ | $0.025$ |
| --- | --- | --- | --- | --- |
| hata | $0.090874$ | $0.047944$ | $0.024611$ | $0.012465$ |

Hata, @eq:vff-gap içindeki $O(t^3)$ teriminin öngördüğü gibi $t$ ile birlikte yarıya iner.

::: check chk:vff-bracket
1. $\mathbb{R}^2$ üzerinde $[x \, \partial/\partial y, \ y \, \partial/\partial x]$ ifadesini hesaplayın.
2. $[\partial/\partial x, \ e^x \, \partial/\partial y]$ ifadesini ve orijinden başlayan dört akışın farkını hesaplayın.
3. @eq:vff-rotation-brackets kullanarak $[L_x, [L_x, L_y]]$ ifadesini bulun ve $L_x$, $L_y$, $L_z$ için Jacobi özdeşliğini kontrol edin.
:::
