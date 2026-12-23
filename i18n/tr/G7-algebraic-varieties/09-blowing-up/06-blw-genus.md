---
title: "Tekil bir eğrinin cinsi"
source: content/G7-algebraic-varieties/09-blowing-up/06-blw-genus.md
source_hash: "632c91c6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir formülün düzeltmeleri

Derecesi $d$ olan pürüzsüz bir düzlem eğrisinin cinsi $(d - 1)(d - 2)/2$'dir (@thm:cdiv-plane-genus).

::: definition def:blw-genus (Geometrik cins) {lean="none: Mathlib has no smooth projective model of a plane curve with its genus, so the geometric genus has no statement there"}
İndirgenemez bir **düzlem eğrisinin geometrik cinsi** (geometric genus of a plane curve), pürüzsüz projektif modelinin cinsidir.
:::

Her tekil nokta cinsi, sonsuz yakın noktaların belirlediği bir miktar kadar azaltır.

::: theorem thm:blw-genus (Tekil bir düzlem eğrisinin cinsi) {lean="none: Mathlib has no geometric genus of a plane curve and no infinitely near points, so this genus formula has no statement there"}
$\operatorname{char} k = 0$ olsun ve $F$, $\mathbb{P}^2$ içinde derecesi $d$ olan indirgenemez bir eğri olsun. Geometrik cinsi
$$ g = \frac{(d - 1)(d - 2)}{2} - \sum_q \frac{m_q(m_q - 1)}{2} , $$ {#eq:blw-genus}
sayısıdır; burada $q$, $F$'nin tekil noktalarını ve bunlara sonsuz yakın noktaları dolaşır ve $m_q = m_q(F)$'dir.
:::

@thm:blw-resolution gereğince toplam, $p$ tekil noktaları üzerinden $\sum_p\delta(p)$'dir.

::: proof
$d = 1$ için eğri bir doğrudur ve $g = 0$'dır. $d \ge 2$ olsun ve $\nu : C' \to V(F)$ çözülme olsun. Koordinatları, $z = 0$ doğrusunun üzerinde hiçbir tekil nokta bulunmayacak biçimde seçeriz. $f = F(x, y, 1)$ olsun. $F$ indirgenemez, derecesi en az $2$ ve $\operatorname{char} k = 0$ olduğundan, $f_x$ türevi de $f_y$ türevi de eğri üzerinde özdeş olarak $0$ değildir. Demek ki
$$ \omega = \frac{dx}{f_y} = -\frac{dy}{f_x} $$
$C'$ üzerinde sıfırdan farklı bir rasyonel diferansiyeldir. Böleninin derecesini hesaplıyoruz.

*Pürüzsüz noktalar.* @prop:cdiv-plane-differentials önermesinin ispatı yalnızca söz konusu noktanın $F$ üzerinde pürüzsüz olmasını kullanır. Demek ki $\omega$'nın afin düzlemdeki pürüzsüz noktalardaki mertebesi $0$'dır. $z = 0$ olan bir $P$ noktasında mertebesi $(d - 3)i_P(F, z)$'dir. Bézout teoremi gereğince bu mertebelerin toplamı $(d - 3)d$'dir.

*İki kural.* $h$, eğrinin, koordinatları $x, y$ olan bir düzlemdeki indirgenemez bir denklemi olsun ve $\omega_h = dx/h_y = -dy/h_x$ yazın. Koordinatların afin bir değişikliği $\omega_h$'yi bir sabitle çarpar: $D$ determinantıyla $x = \alpha x' + \beta y'$ ve $y = \gamma x' + \varepsilon y'$ ise
$$ D\,dx' = \varepsilon\,dx - \beta\,dy = (\varepsilon h_y + \beta h_x)\,\omega_h = h_{y'}\,\omega_h . $$
Şimdi orijinin katlılığı $m$ olsun ve $h(x, xy_1) = x^mh_1(x, y_1)$ olsun. $y_1$'e göre türev $xh_y = x^m(h_1)_{y_1}$ verir, dolayısıyla
$$ \omega_h = \frac{dx}{h_y} = x^{-(m - 1)}\,\frac{dx}{(h_1)_{y_1}} = x^{-(m - 1)}\,\omega_{h_1} . $$ {#eq:blw-omega}

*Tekil noktalar.* $p$ bir tekil nokta olsun. Eğri pürüzsüz oluncaya kadar $p$'yi ve sonra onun üzerindeki $q$ tekil noktalarını patlatırız. Her $q$'da koordinatları, $x_q = 0$ bir teğet doğru olmayacak biçimde seçeriz. $C'$'nin $p$'nin üzerindeki bir $P$ noktasında son diferansiyelin mertebesi $0$'dır. Demek ki @eq:blw-omega gereğince
$$ \operatorname{ord}_P\omega = -\sum_q (m_q - 1)\operatorname{ord}_Px_q , $$
olur; burada $q$, $P$'nin altındaki zincirin patlatılmış noktalarını dolaşır. Şimdi $p$'nin üzerindeki bütün $P$'ler üzerinden toplamı alın. @lem:blw-ring lemmasının $q$ ve sonraki bütün noktalar için kullanılan 4. maddesi gereğince $\sum_P\operatorname{ord}_Px_q$, $\mathcal{O}_q/x_q\mathcal{O}_q$'nun boyutudur. $x_q = 0$, $q$'da bir teğet doğru olmadığından bu boyut $m_q$'dur. Demek ki $p$'nin üzerindeki noktaların katkısı $-\sum_q m_q(m_q - 1)$'dir.

*Derece.* Karakteristik $0$'da $\omega$'nın böleni bir kanonik bölendir (@prop:cdiv-canonical) ve derecesi $2g - 2$'dir (@cor:cdiv-canonical-degree). O hâlde
$$ 2g - 2 = d(d - 3) - \sum_q m_q(m_q - 1) , $$
olur ve $d(d - 3) + 2 = (d - 1)(d - 2)$ formülü verir.
:::

Karakteristik $0$, türevler için ve son adım için kullanılır. Cinsi $0$ olan bir eğri $\mathbb{P}^1$'e izomorftur (@prop:cdiv-low-genus). Demek ki $F$ ancak ve ancak @eq:blw-genus içindeki toplam $(d - 1)(d - 2)/2$ ise rasyoneldir.

::: example ex:blw-genus (Üç eğri)
$\operatorname{char} k = 0$ olsun. $x^5$ ve $x^5 - 1$, $k(x)$'te kare olmadığından ilk iki eğri indirgenemezdir.

1. $y^2z^3 = x^5$. $[0 : 0 : 1]$'de denklem $y^2 = x^5$'tir ve katlılıklar $2, 2$ ve sonra $1$'dir. $[0 : 1 : 0]$'da $z^3 = x^5$'tir. Bu, @ex:blw-e8 örneğindeki üç katlı noktadır ve katlılıklar $3, 2$ ve sonra $1$'dir (@fig:blw-near). Demek ki $g = 6 - (1 + 1 + 3 + 1) = 0$'dır. Gerçekten de $t \mapsto [t^2 : t^5 : 1]$ eğriyi betimler.
2. $y^2z^3 = x^5 - z^5$. $y^2 = x^5 - 1$ afin eğrisi pürüzsüzdür. $[0 : 1 : 0]$'da $z^3 = x^5 - z^5$'tir. Teğet doğru $z = 0$'dır ve $z = xz_1$, $z_1^3 = x^2 - x^2z_1^5$ verir; bu, en düşük dereceli kısmı $-x^2$ olan çift katlı bir noktadır. Sonraki adım pürüzsüz bir nokta verir. Demek ki $g = 6 - (3 + 1) = 2$'dir.
3. $x^2y^2 + y^2z^2 + z^2x^2 = 0$. $z$'nin bir polinomu olarak bu $(x^2 + y^2)z^2 + x^2y^2$'dir. $-(x^2 + y^2)$, $k(x, y)$'de bir kare olmadığından indirgenemezdir. $[0 : 0 : 1]$ noktasının en düşük dereceli kısmı $x^2 + y^2$'dir, dolayısıyla bu nokta bir düğümdür ve simetri gereğince öteki iki koordinat noktası da düğümdür. Demek ki $g \le 3 - 3 = 0$'dır ve başka tekil nokta yoktur.
:::

::: figure fig:blw-near {fig=g7-blw-near width=0.85}
$y^2z^3 = x^5$ eğrisinin tekil olan noktaları ve bunlara sonsuz yakın noktalar. Her çemberin içindeki sayı $m$ katlılığı, üstündeki sayı $m(m - 1)/2$'dir. Toplam $6 = (5 - 1)(5 - 2)/2$'dir.
:::

## Hesap

@fig:blw-near içindeki ağaç hesaplanabilir. $f_m(1, y_1)$'in basit bir kökü pürüzsüz bir nokta verir (@prop:blw-strict), dolayısıyla yalnızca katlı kökler önemlidir.

::: algorithm alg:blw-resolve (Sonsuz yakın noktaların katlılıkları)
*Girdi:* katlı çarpanı olmayan, $f(0, 0) = 0$ olan $f \in k[x, y]$. *Çıktı:* orijinin $m$ katlılığı ve tekil olabilecek her sonsuz yakın nokta için aynı veriler.

1. $m$ katlılığını ve en düşük dereceli $f_m$ kısmını bulun. $m = 1$ ise durun.
2. $f_m(1, y_1)$'in her $c$ katlı kökü için $f(x, x(c + v))$'yi $x^m$'ye bölün ve algoritmayı sonuca, $x$ ve $v$'nin bir polinomuna uygulayın.
3. $x^2$, $f_m$'yi bölüyorsa $f(x_1y, y)$'yi $y^m$'ye bölün ve algoritmayı sonuca uygulayın.
:::

```go file=examples/G7/blowup/blowup.go region=resolve
m, low := f.Lowest()
node := &Node{Mult: m}
if m <= 1 {
    return node, nil
}
roots, err := low.MultipleRoots() // directions y = cx
if err != nil {
    return nil, err
}
for _, c := range roots {
    next, err := Resolve(f.Chart(c, m))
    if err != nil {
        return nil, err
    }
    node.Near = append(node.Near, next)
}
if low.VerticalOrder() >= 2 { // the direction x = 0
    next, err := Resolve(f.Swap().Chart(new(big.Rat), m))
    if err != nil {
        return nil, err
    }
    node.Near = append(node.Near, next)
}
return node, nil
```

Süreç @thm:blw-resolution gereğince durur. Program rasyonel sayılarla çalışır ve katlı bir kök rasyonel değilse bir hatayla durur.

::: algorithm alg:blw-genus (İndirgenemez bir düzlem eğrisinin cinsi)
*Girdi:* karakteristiği $0$ olan bir cisim üzerinde derecesi $d$ olan indirgenemez bir $F$ formu ve tekil noktalarının listesi. *Çıktı:* geometrik cins.

1. $g = (d - 1)(d - 2)/2$ ile başlayın.
2. Her tekil noktayı bir afin düzlemin orijinine taşıyın ve @alg:blw-resolve algoritmasını uygulayın.
3. Sonuçtaki her $m$ katlılığı için $g$'den $m(m - 1)/2$ çıkarın.
:::

::: check chk:blw-genus
1. Üç sorunun hepsinde $\operatorname{char} k = 0$ olsun. İndirgenemez bir kuartiğin $A_3$ tipinde bir noktası vardır ve başka tekil noktası yoktur. Geometrik cinsi nedir?
2. İndirgenemez bir kuartiğin neden hem üç katlı hem de çift katlı bir noktası olamaz? İki neden verin.
3. $y^2z = x^3$'ün geometrik cinsini @eq:blw-genus ile bulun.
:::
