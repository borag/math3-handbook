---
title: Bilgisayarla duvar kâğıdı grupları
source: content/G2-classical-geometry/04-wallpaper-groups/07-wpg-compute.md
source_hash: "29ddb135"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir program, birkaç üreteçten bir duvar kâğıdı grubu kurabilir, desenlerini çizebilir ve ona ad verebilir. `examples/G2/wallpaper` paketi bir grubu, kafesinin bir `U`, `V` tabanı ve nokta grubunun her matrisi için tek bir $(A, \mathbf{b}_A)$ elemanı içeren bir `Reps` listesi olarak saklar. Bu, @thm:wpg-seventeen teoreminin ispatındaki gibidir. `New` fonksiyonu listeyi üreteçler altında kapatır ve her öteleme kısmını kafes modülünde indirger. Aynı matrise sahip iki eleman kafesin dışında kalan bir vektörle farklıysa hata bildirir. Böylece @thm:wpg-seventeen içindeki satırların grup olduğunu da kontrol eder. Sayılar kayan noktalıdır ve her eşitlik testi $10^{-9}$ kadar hataya izin verir.

İlk algoritma, @prop:wpg-reduced-basis önermesinin ispatıdır. Kökü, Lagrange ve Gauss'un ikili kuadratik formları indirgemesine uzanır [@gauss1801].

::: algorithm alg:wpg-lattice-reduce (Bir düzlem kafesinin tabanını indirgemek)
Girdi: bir düzlem kafesinin $\mathbf{u}, \mathbf{v}$ tabanı. Çıktı: aynı kafesin indirgenmiş bir tabanı.

1. $\lVert \mathbf{v} \rVert < \lVert \mathbf{u} \rVert$ ise $\mathbf{u}$ ile $\mathbf{v}$'nin yerini değiştirin.
2. $k$, $\mathbf{u} \cdot \mathbf{v} / \lVert \mathbf{u} \rVert^2$ sayısına en yakın bir tam sayı olsun ve $\mathbf{v}$ yerine $\mathbf{v} - k\mathbf{u}$ yazın.
3. $\lVert \mathbf{v} \rVert \ge \lVert \mathbf{u} \rVert$ ise $\mathbf{u}, \mathbf{v}$ ikilisini döndürün. Değilse $\mathbf{u}$ ile $\mathbf{v}$'nin yerini değiştirin ve 2. adıma gidin.
:::

```go file=examples/G2/wallpaper/wallpaper.go region=lattice-reduce
// Reduce returns a reduced basis of the lattice with the basis u, v: a basis
// with |u| <= |v| and |<u, v>| <= |u|^2/2. Each step subtracts from v the
// multiple of u that makes v shortest, and swaps u and v if v is now shorter.
func Reduce(u, v Vec) (Vec, Vec) {
    if Norm2(v) < Norm2(u) {
        u, v = v, u
    }
    for {
        k := math.Round(Dot(u, v) / Norm2(u))
        v = Sub(v, Scale(k, u))
        if Norm2(v) >= Norm2(u)*(1-eps) {
            return u, v
        }
        u, v = v, u
    }
}
```

Adım 3'teki her yer değiştirme $\lVert \mathbf{u} \rVert$ değerini küçültür. Kafesin ilk $\mathbf{u}$ vektöründen daha kısa yalnızca sonlu sayıda vektörü vardır, bu yüzden algoritma durur. Test dosyası algoritmayı $(101, 37)$, $(30, 11)$ gibi tabanlarda çalıştırır ve sonucun indirgenmiş olduğunu ve aynı kafesi gerdiğini kontrol eder. `LatticeType` fonksiyonu sonra tipi @thm:wpg-five-lattices teoremindeki tablodan okur.

İkinci algoritma, @fig:wpg-flowchart içindeki şemadır.

::: algorithm alg:wpg-identify (Bir duvar kâğıdı grubunu adlandırmak)
Girdi: kafesinin bir tabanı ve nokta grubunun her matrisi için bir eleman ile verilen bir duvar kâğıdı grubu. Çıktı: grubun adı.

1. $G_0$ içindeki bir dönme matrisinin en büyük mertebesi $n$'yi ve $G_0$'ın bir yansıma matrisi içerip içermediğini bulun.
2. Her $S$ yansıma matrisi için, $S$ matrisli bir elemanın yansıma olup olmadığına karar verin. Bu matrisleri sayın: bunlar aynaların doğrultularıdır.
3. $(S, \mathbf{b}_S + \boldsymbol{\lambda})$ elemanlarından birinin, ekseni ayna olmayan bir kayan yansıma olup olmadığına karar verin.
4. $n \ge 2$ için, mertebesi $n$ olan bir dönmenin her $(I - R)^{-1}(\mathbf{b}_R + \boldsymbol{\lambda})$ merkezinin bir ayna üzerinde olup olmadığına karar verin.
5. Bu cevaplarla şemayı izleyin.
:::

```go file=examples/G2/wallpaper/wallpaper.go region=identify
// Identify returns the name of a wallpaper group in the international
// notation. It asks the questions of the recognition chart: the largest order
// of a rotation, whether the point group has reflections, the directions of
// the mirrors, the glide axes that are not mirrors, and whether the centres of
// the largest rotations lie on mirrors.
func Identify(g *Group) string {
    refl := len(g.reflections()) > 0
    switch g.Order() {
    case 1:
        switch {
        case !refl:
            return "p1"
        case g.MirrorDirections() == 0:
            return "pg"
        case g.GlideOffMirror():
            return "cm"
        }
        return "pm"
    case 2:
        switch {
        case !refl:
            return "p2"
        case g.MirrorDirections() == 0:
            return "pgg"
        case g.MirrorDirections() == 1:
            return "pmg"
        case g.CentresOnMirrors(2):
            return "pmm"
        }
        return "cmm"
    case 3:
        switch {
        case !refl:
            return "p3"
        case g.CentresOnMirrors(3):
            return "p3m1"
        }
        return "p31m"
    case 4:
        switch {
        case !refl:
            return "p4"
        case g.CentresOnMirrors(4):
            return "p4m"
        }
        return "p4g"
    }
    if !refl {
        return "p6"
    }
    return "p6m"
}
```

2'den 4'e kadar olan adımlar yalnızca sonlu sayıda $\boldsymbol{\lambda}$ ister. $\boldsymbol{\lambda}$ yerine $\boldsymbol{\lambda} + 2\boldsymbol{\mu}$ yazarsak ($\boldsymbol{\mu} \in \Lambda$), $(S, \mathbf{b}_S + \boldsymbol{\lambda})$ elemanının ekseni, grubun aynaları aynalara götüren $\tau_{\boldsymbol{\mu}}$ ötelemesiyle kayar. Bu yüzden $\boldsymbol{\lambda}$ değerini $\{0, \mathbf{u}, \mathbf{v}, \mathbf{u} + \mathbf{v}\}$ kümesinde denemek ve her eksen için $S$ matrisli $G$ elemanlarından birinin onun her noktasını sabit tutup tutmadığını test etmek yeterlidir. Adım 4'te merkezler $\Lambda$ modülünde en çok $\lvert\det(I - R)\rvert \le 4$ sınıf oluşturur ve $0 \le i, j \le 3$ için $\boldsymbol{\lambda} = i\mathbf{u} + j\mathbf{v}$ hepsine rastlar.

Test dosyası kataloğun her grubunu kurar: @thm:wpg-seventeen içindeki on yedi satır. Her gruba, $37^\circ$'lik bir dönme, bir ölçekleme ve bir kaydırmadan oluşan bir benzerlik dönüşümüyle eşleme uygular. Kafesin tabanını da değiştirir ve `Identify` fonksiyonunun hâlâ aynı adı verdiğini kontrol eder. Ayrıca `New` fonksiyonunun, @thm:wpg-crystallographic teoreminin dediği gibi $5$, $7$, $8$, $10$ ve $12$ mertebeli dönmeleri reddettiğini ve @sec:wpg-recognize içindeki her imzanın bedelinin $2$ olduğunu kontrol eder.

::: check chk:wpg-compute
1. @alg:wpg-lattice-reduce algoritmasını $\mathbf{u} = (1, 0)$, $\mathbf{v} = (7, 1)$ için elle çalıştırın.
2. `New` fonksiyonu, $R_{\pi/2}$ üreteçleri ve $\Lambda_6$ kafesi için neden hata verir?
:::
