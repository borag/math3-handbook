---
title: "Leibniz ve bir sınıf sayısı"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/01-dzet-opening.md
source_hash: "6337040b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Leibniz serisi şudur:
$$ 1 - \frac13 + \frac15 - \frac17 + \frac19 - \cdots = \frac{\pi}{4} . $$ {#eq:dzet-leibniz}
Bu kısımda $\mathbb{Z}[i]$'nin ideallerini iki yolla sayıyoruz. Sayımlardan biri bir disk görür, öteki asalları görür ve birlikte @eq:dzet-leibniz eşitliğini ispatlarlar.

## Birinci sayım: bir disk

$I(X)$, $\mathbb{Z}[i]$'nin normu en çok $X$ olan sıfırdan farklı ideallerinin sayısı olsun. Her ideal esastır ve $(\alpha)$'nın dört üreteci vardır: $\alpha, i\alpha, -\alpha, -i\alpha$. $(x + yi)$'nin normu $x^2 + y^2$'dir. Demek ki $4I(X)$, $\mathbb{Z}^2$'nin yarıçapı $\sqrt X$ olan diskteki, $0$'dan farklı noktalarının sayısıdır. Bu diskin alanı $\pi X$'tir, dolayısıyla $I(X)$'in yaklaşık $\frac{\pi}{4}X$ olmasını bekleriz. $X = 100$ için sayı $79$'dur ve $\frac{\pi}{4} \cdot 100 = 78.5\ldots$'tir. Hata en çok bir sabit çarpı $\sqrt X$'tir, çünkü sayımı yalnızca çemberin üzerindeki birim kareler bozar. @thm:dzet-lattice-count bunu kesinleştirir.

## İkinci sayım: asallar

$a_m$, $\mathbb{Z}[i]$'de normu $m$ olan ideallerin sayısı olsun. Asal ideallere tek türlü çarpanlama, aralarında asal $m$ ve $m'$ için $a_{mm'} = a_ma_{m'}$ verir. Bir $p \equiv 1 \pmod 4$ asalının normu $p$ olan iki asal ideali vardır, dolayısıyla $a_{p^k} = k + 1$ olur. Bir $p \equiv 3 \pmod 4$ asalının normu $p^2$ olan tek bir asal ideali vardır, dolayısıyla $a_{p^k}$, çift $k$ için $1$, tek sayı olan $k$ için $0$'dır. $p = 2$ için $a_{2^k} = 1$'dir. $\chi_{-4}$, $4$ modülündeki $1$, $2$, $3$, $4$ sınıflarında $1$, $0$, $-1$, $0$ olsun. O zaman üç durum tek bir formüldür:
$$ a_m = \sum_{b \mid m} \chi_{-4}(b) . $$ {#eq:dzet-gauss-coefficients}
İki taraf da çarpımsaldır ve $m = p^k$ için toplam $1 + \chi_{-4}(p) + \dots + \chi_{-4}(p)^k$'dir.

Şimdi bütün $m \leq X$ üzerinden topluyoruz. $b$ sayısı $m \leq X$ sayılarından $\lfloor X/b \rfloor$ tanesini böler, dolayısıyla $I(X) = \sum_{b \leq X} \chi_{-4}(b)\lfloor X/b \rfloor$ olur. Toplamı $\sqrt X$'te ikiye ayırıyoruz.

- $b \leq \sqrt X$ için $\lfloor X/b \rfloor$ yerine $X/b$ koyuyoruz. Bu, toplamı en çok $\sqrt X$ kadar değiştirir.
- $b > \sqrt X$ için $be \leq X$ olan $(b, e)$ çiftlerini sayıyor ve önce $e$'yi sabit tutuyoruz. Burada $e < \sqrt X$'tir. $\chi_{-4}(b)$'nin bir aralık üzerinden toplamının mutlak değeri en çok $1$'dir. Demek ki bu parçanın mutlak değeri en çok $\sqrt X$'tir.

Dolayısıyla $\lvert E \rvert \leq 2\sqrt X$ ile $I(X) = X\sum_{b \leq \sqrt X} \chi_{-4}(b)/b + E$ olur. $X$'e bölüyor ve $X$'i büyütüyoruz. Birinci sayım $\pi/4$ limitini, ikinci sayım $1 - \frac13 + \frac15 - \cdots$ limitini verir. Bu, @eq:dzet-leibniz eşitliğini ispatlar.

## Formül ne içerir

$\pi/4$ sayısı, bir diskin alanının birimlerin sayısına bölünmüş hâlidir. Diskriminantı $d$ olan başka bir $K$ sanal kuadratik cisminde üç olgu daha işin içine girer. $\mathcal{O}_K$ kafesinin bir hücresinin alanı $1$ değil, $\sqrt{\lvert d \rvert}/2$'dir. Birim köklerin sayısı $4$ değil, $w$'dir. Ayrıca her birinin kendi kafesi olan $h$ ideal sınıfı vardır. Bu şunu düşündürür:
$$ \sum_{m=1}^{\infty} \frac{\chi_d(m)}{m} = \frac{2\pi h}{w\sqrt{\lvert d \rvert}} . $$ {#eq:dzet-imaginary}
$d = -4$ için $h = 1$ ve $w = 4$'tür ve sağ taraf $\pi/4$'tür. $\chi_d$ fonksiyonu Bölüm 8'in karakteridir (@def:qfld-character) ve yalnızca asalların parçalanışını gerektirir. Ama sağ taraf sınıf sayısını içerir.

::: example ex:dzet-two-series (İki seri daha)
$d = -3$ için $h = 1$ ve $w = 6$'dır, dolayısıyla formül şunu söyler:
$$ 1 - \frac12 + \frac14 - \frac15 + \frac17 - \frac18 + \cdots = \frac{\pi}{3\sqrt3} = 0.604\ldots . $$
$d = -23$ için ilk $1000$ $\chi_{-23}(m)/m$ teriminin toplamı $1.96\ldots$'dır. Sağ taraf $h \cdot \pi/\sqrt{23} = 0.655\ldots \cdot h$'dir. Uyan $h$ tam sayısı $3$'tür. Demek ki asallar ve onların parçalanışı üzerinden bir toplam, @ex:fcls-minus-23 örneğindeki sınıf sayısını bulur.
:::

Bu bölümde her sayı cismi için bu türden bir formülü dört adımda ispatlıyoruz.

1. Bir Dirichlet serisinin katsayılarının toplamları onun kutbunu belirler (@sec:dzet-series).
2. Büyük bir cisim, yaklaşık olarak hacminin eş hacme oranı kadar kafes noktası içerir (@sec:dzet-counting).
3. Tek bir sınıfın idealleri, bir kafesin bir konideki noktalarıdır (@sec:dzet-ideals).
4. Bunlar birlikte cismin zeta fonksiyonunun kutbunu verir (@sec:dzet-formula).

::: check chk:dzet-opening
1. $\mathbb{Z}[i]$ için $I(10)$'u $\mathbb{Z}^2$'nin noktalarından ve bir kez de @eq:dzet-gauss-coefficients eşitliğinden bulun.
2. @eq:dzet-imaginary eşitliği $h = 1$ ve $w = 2$ ile $d = -8$ için hangi değeri öngörür? Serinin $0$ olmayan ilk altı terimini yazın.
3. $\chi_{-4}(d)$'nin tam sayılardan oluşan herhangi bir aralık üzerinden toplamı neden $-1$, $0$ ya da $1$'e eşittir?
:::
