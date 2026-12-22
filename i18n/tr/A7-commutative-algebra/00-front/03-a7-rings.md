---
title: "Bu kitabın halkaları"
source: content/A7-commutative-algebra/00-front/03-a7-rings.md
source_hash: "63beee4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu sayfanın halkaları kitap boyunca geri gelir. Her bölüm bir teorem ifade etmeden önce bunlarla karşılaşır ve her teorem bunlar üzerinde kontrol edilir. Bu sayfa her halkayı, spektrumunun bir resmiyle, boyutuyla ve onu kullanan bölümlerle birlikte verir. Bir halkanın az sayıda tersinir, nilpotent ya da idempotent elemanı varsa sayfa bunları listeler. @fig:a7-spectra sayı halkalarının spektrumlarını, @fig:a7-curves ise eğri ve yüzey halkalarının gerçek noktalarını çizer. `examples/A7/rings` Go paketi bu sayfanın sayılarını kontrol eder: $\mathbb{Z}/n$'nin tersinir, nilpotent ve idempotent elemanları, kuadratik halkaların lifleri, Hilbert fonksiyonları, uzunluklar ve $p$-adik kökler.

::: figure fig:a7-spectra {fig=a7-front-spectra width=0.95}
Sayı halkalarının spektrumları. Her nokta bir maksimal idealdir ve $(0)$ etiketi bir tamlık bölgesinin jenerik noktasını işaretler. Üst sıra: $\operatorname{Spec} \mathbb{Z}$, sonra iki noktasıyla $\operatorname{Spec} \mathbb{Z}/12$ ve 2, 3 ve 5 üzerindeki lifleriyle $\operatorname{Spec} \mathbb{Z}[i] \to \operatorname{Spec} \mathbb{Z}$ dönüşümü. Bir noktanın çevresindeki halka çizgi, iki kez sayılan bir noktayı işaretler: $\mathbb{Z}/12$'nin $(2)$'deki yerel halkası $\mathbb{Z}/4$'tür ve $\mathbb{Z}[i]$ içinde $(2) = (1 + i)^2$'dir. Alt sıra: Mumford'un çizdiği biçimiyle $\operatorname{Spec} \mathbb{Z}[x]$; 2, 3, 5 ve 7 üzerindeki lifler, $(0)$ üzerindeki kesikli jenerik lif ve $V(x)$ doğrusu görülür. En sonda, her birinin bir kapalı noktası ve bir jenerik noktası olan $\mathbb{Z}_{(p)}$, $\mathbb{Z}_p$ ve $k[[x]]$'in spektrumları gelir.
:::

::: figure fig:a7-curves {fig=a7-front-curves width=0.95}
Altı eğri ve yüzey halkasının gerçek noktaları. (a) Orijinde kendisini kesen $y^2 = x^3 + x^2$ düğümü. (b) $y^2 = x^3$ sivri noktası. (c) $xy = 0$ ile verilen iki eksen. (d) $(x^2, xy)$ ideali: sıfırları $y$-eksenidir ve halka çizgi orijindeki gömülü noktayı işaretler. (e) $xz = y^2$ konisi, tepe noktası orijinde olan bir çift koni. (f) Uzayda $(t, t^2, t^3)$ burulmuş kübiği ve $z = 0$ düzleminde kesikli çizilmiş gölgesi, $y = x^2$ parabolü.
:::

## $\mathbb{Z}$ tam sayıları

$\mathbb{Z}$'nin asalları $(0)$ ve $p$ bir asal sayı olmak üzere $(p)$ idealleridir. $(p)$ idealleri kapalı noktalardır, $(0)$ ise jenerik noktadır: kapanışı bütün spektrumdur. En uzun asal zincirleri $(0) \subset (p)$ zincirleridir, dolayısıyla $\dim \mathbb{Z} = 1$'dir. Tersinir elemanlar $\pm 1$'dir, biricik nilpotent eleman 0'dır ve idempotentler yalnızca 0 ve 1'dir. $\mathbb{Z}$'yi her bölüm kullanır.

## $\mathbb{Z}/n$ ve $\mathbb{Z}/12$ halkaları

$\mathbb{Z}/n$'nin asalları, $p$, $n$'yi bölen bir asal olmak üzere $(p)$ idealleridir ve bunların her biri maksimaldir, dolayısıyla $\dim \mathbb{Z}/n = 0$'dır. $n$'nin $r$ farklı asal çarpanı varsa $\mathbb{Z}/n$'nin $2^r$ idempotenti vardır. Nilpotent elemanlar bu asalların çarpımının katlarıdır, dolayısıyla sayıları $n/\operatorname{rad}(n)$'dir. Burada $\operatorname{rad}(n)$, $n$'yi bölen farklı asalların çarpımıdır.

$\mathbb{Z}/12$, 0'dan farklı nilpotentleri ve 0 ile 1'den farklı idempotentleri olan ilk halkadır. Altı ideali $d = 1, 2, 3, 4, 6, 12$ için $(d)$'dir, iki asalı $(2)$ ve $(3)$'tür. Tersinir elemanlar 1, 5, 7 ve 11, nilpotentler 0 ve 6, idempotentler 0, 1, 4 ve 9'dur. 9 idempotenti 4 modülünde 1, 3 modülünde 0'dır ve $\mathbb{Z}/12 \cong \mathbb{Z}/4 \times \mathbb{Z}/3$ ayrışımını verir. $(2)$ noktası iki kez sayılır, çünkü onun $\mathbb{Z}/4$ yerel halkasında 2 nilpotenti vardır. Bölüm 1-4 bu halkaları kullanır ve Bölüm 3 her Artin halkasını aynı biçimde ayırır.

## $\mathbb{Z}[x]$ polinom halkası

$\mathbb{Z}[x]$'in boyutu 2'dir ve $(0) \subset (p) \subset (p, x)$ zinciri vardır. Asalları üç türdür. Birincisi $(0)$'dır. İkincisi bir esas idealdir: $p$ asal olmak üzere $(p)$ ya da $f$ derecesi pozitif olan indirgenemez bir polinom olmak üzere $(f)$. Üçüncüsü, $f$ monik ve $p$ modülünde indirgenemez olmak üzere bir $(p, f)$ maksimal idealidir. $p$'yi içeren asallar $p$ üzerindeki lifi oluşturur; bu, $\operatorname{Spec} \mathbb{F}_p[x]$'in bir kopyasıdır. $\mathbb{Z}$ ile yalnızca 0'da kesişen asallar jenerik lifi oluşturur; bu, $\operatorname{Spec} \mathbb{Q}[x]$'in bir kopyasıdır. Tersinir elemanlar $\pm 1$'dir. Bölüm 1, 6 ve 7 $\mathbb{Z}[x]$'i kullanır.

## $k[x, y]$ düzlemi, düğüm, sivri nokta ve iki eksen

$k$, karakteristiği 0 olan cebirsel kapalı bir cisim olsun. $k[x, y]$'nin boyutu 2'dir ve tersinir elemanları sıfırdan farklı sabitlerdir. Maksimal idealleri, düzlemin her noktası için bir tane olmak üzere $(x - a, y - b)$ idealleridir. Öteki asalları $(0)$ ve $f$ indirgenemez olmak üzere $(f)$ idealleridir.

Düğüm $A = k[x, y]/(y^2 - x^3 - x^2)$'dir. Boyutu 1 olan bir tamlık bölgesidir. Orijinde denklemin en düşük dereceli terimleri $y^2 - x^2 = (y - x)(y + x)$'tir, dolayısıyla eğrinin orada iki teğet doğrusu vardır. Sivri nokta $A = k[x, y]/(y^2 - x^3)$'tür; boyutu 1 olan bir tamlık bölgesidir. $x \mapsto t^2$, $y \mapsto t^3$ dönüşümü onu $k[t^2, t^3]$ halkası yapar ve tam kapanışı $k[t]$'dir. Düğüm için de sivri nokta için de, $\mathfrak{m} = (x, y)$ olmak üzere, $A/\mathfrak{m}^n$'nin uzunluğu $2n - 1$'dir. Bölüm 9 bundan, orijindeki katlılığın 2 olduğunu okur. İki eksen $A = k[x, y]/(xy)$'dir; boyutu 1 olan ve tamlık bölgesi olmayan bir halkadır. Minimal asalları $(x)$ ve $(y)$'dir ve iki bileşeni orijinde kesişir. $A/\mathfrak{m}^n$'nin uzunluğu yine $2n - 1$'dir.

Düğüm Bölüm 9, 11 ve 13'te, sivri nokta Bölüm 5, 6, 9, 11 ve 13'te kullanılır. İki eksen Bölüm 1, 2, 4, 9 ve 12'de kullanılır.

## $xz = y^2$ konisi

Koni $A = k[x, y, z]/(xz - y^2)$'dir; boyutu 2 olan bir tamlık bölgesidir. $x \mapsto s^2$, $y \mapsto st$, $z \mapsto t^2$ dönüşümü onu $k[s^2, st, t^2]$ halkası yapar. $A$'da derecesi $n$ olan formların tabanı $s^{2n}, s^{2n - 1}t, \dots, t^{2n}$'dir, dolayısıyla Hilbert fonksiyonu $2n + 1$'dir. $(x, y)$ asalı, koni üzerindeki bir doğrunun idealidir. Yüksekliği 1'dir ve esas ideal değildir. Tepe noktasında $\mathfrak{m}/\mathfrak{m}^2$'nin boyutu 3'tür; bu, koninin 2 olan boyutundan büyüktür, dolayısıyla tepe noktası tekildir. $xz - y^2$'nin $(z, -2y, x)$ gradyanı yalnızca tepe noktasında sıfır olur, dolayısıyla öteki her nokta pürüzsüzdür. Bölüm 4, 9 ve 11 koniyi kullanır.

## Burulmuş kübik

Burulmuş kübik, uzaydaki $(t, t^2, t^3)$ eğrisidir. $k[x, y, z]$ içindeki ideali $(y - x^2, z - x^3)$'tür ve halkası, boyutu 1 olan $k[t]$'dir. Projektif uzaydaki kapanışı $(w : x : y : z) = (s^3 : s^2t : st^2 : t^3)$ noktalarının kümesidir ve uzaydaki eğri, bunun $w = 1$ olan parçasıdır. Bu kapanışın $k[w, x, y, z]$ içindeki homojen ideali, şu matrisin $2 \times 2$ minörleriyle üretilir:
$$\begin{pmatrix} w & x & y \\ x & y & z \end{pmatrix},$$
bunlar $wy - x^2$, $wz - xy$ ve $xz - y^2$'dir. Bölüm halkası $k[s^3, s^2t, st^2, t^3]$'tür ve onun derecesi $n$ olan formları, $s$ ve $t$'nin derecesi $3n$ olan formlarıdır. Dolayısıyla Hilbert fonksiyonu $3n + 1$'dir. Homojen idealin yüksekliği 2'dir ve Bölüm 7, onun hiçbir iki elemanının onu üretmediğini gösterir. Bölüm 7, 9, 11 ve 13 burulmuş kübiği kullanır.

## $k[x, y]/(x^2, xy)$ halkası

$A = k[x, y]/(x^2, xy)$ olsun. Nilradikali $(x)$'tir ve $x^2 = xy = 0$ olduğundan burada $(x)$, $kx$ doğrusudur. Dolayısıyla $\operatorname{Spec} A$, $y$-eksenidir ve $\dim A = 1$'dir. İdealin primer ayrışımı $(x^2, xy) = (x) \cap (x^2, y)$'dir. $(x)$ asalı minimaldir, $(x, y)$ ise gömülüdür; dolayısıyla orijin, $y$-ekseni üzerinde bir gömülü noktadır. Tersinir elemanlar $c \neq 0$ olmak üzere $c + \lambda x$, nilpotentler $\lambda x$, idempotentler ise 0 ve 1'dir. Hilbert fonksiyonu $1, 2, 1, 1, 1, \dots$'dir: derece 1'de $x$ ve $y$ formları, daha yüksek her derecede ise yalnızca $y^n$ vardır. Bölüm 1, 2, 3, 4 ve 9 bu halkayı kullanır.

## $\mathbb{Z}[i]$ Gauss tam sayıları

$\mathbb{Z}[i]$, boyutu 1 olan bir esas ideal bölgesidir ve tersinir elemanları $\pm 1$ ve $\pm i$'dir. $\operatorname{Spec} \mathbb{Z}[i] \to \operatorname{Spec} \mathbb{Z}$'nin $p$ üzerindeki lifi, $x^2 + 1$'in $p$ modülündeki köklerinden gelir. 2'nin üstünde yalnız bir nokta, $(1 + i)$ vardır ve $(2) = (1 + i)^2$'dir. Bir $p \equiv 3 \pmod 4$ asalının üstünde yalnız bir nokta, $(p)$ vardır. Bir $p \equiv 1 \pmod 4$ asalının üstünde iki nokta vardır; örneğin 5'in üstünde $(2 + i)$ ve $(2 - i)$. Bölüm 2, 5 ve 10 $\mathbb{Z}[i]$'yi kullanır.

## $\mathbb{Z}[\sqrt{-5}]$ halkası

$\mathbb{Z}[\sqrt{-5}]$, boyutu 1 olan bir Dedekind bölgesidir ve tersinir elemanları $\pm 1$'dir. $a^2 + 5b^2$ normu 2 ve 3 değerlerini almaz, dolayısıyla $2$, $3$ ve $1 \pm \sqrt{-5}$ indirgenemezdir ve $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ sayısının çarpanlara iki ayrılışı vardır. İdealler yalnız bir biçimde ayrılır: $(2) = (2, 1 + \sqrt{-5})^2$ ve $(3) = (3, 1 + \sqrt{-5})(3, 1 - \sqrt{-5})$. 5'in üstünde yalnız bir nokta, $(\sqrt{-5})$, 7'nin üstünde ise iki nokta vardır. $(2, 1 + \sqrt{-5})$ ideali esas ideal değildir ve sınıf grubu $\mathbb{Z}/2$'dir. Bölüm 2, 5 ve 10 bu halkayı kullanır.

## $\mathbb{Z}[(1 + \sqrt{-3})/2]$ halkası

$\omega = (1 + \sqrt{-3})/2$ olsun; bu, $x^2 - x + 1$'in bir köküdür. $\mathbb{Z}[\omega]$ halkası, $\mathbb{Z}$'nin $\mathbb{Q}(\sqrt{-3})$ içindeki tam kapanışıdır ve $\mathbb{Z}[\sqrt{-3}]$'ten büyüktür. Boyutu 1 olan bir esas ideal bölgesidir. Tersinir elemanları $\omega$'nın altı kuvveti, yani altıncı birim köklerdir. 2 asalı asal kalır, $(3) = (\sqrt{-3})^2$'dir ve $7 = (2 + \omega)(3 - \omega)$ iki noktaya parçalanır. Bölüm 5 bu halkayla açılır.

## $\mathbb{Z}_{(p)}$, $\mathbb{Z}_p$ ve $k[[x]]$ yerel halkaları

$\mathbb{Z}_{(p)}$, $p \nmid b$ olan $a/b$ kesirlerinin halkasıdır. Boyutu 1 olan bir ayrık değerleme halkasıdır ve $(0)$ ve $(p)$ olmak üzere iki asalı vardır. Tersinir elemanları $p \nmid a$ ve $p \nmid b$ olan $a/b$ kesirleridir. Bölüm 2, 10 ve 11 onu kullanır.

$p$-adik tam sayıların $\mathbb{Z}_p$ halkası $\mathbb{Z}_{(p)}$'nin tamlamasıdır. O da $(0)$ ve $(p)$ olmak üzere iki asalı olan bir ayrık değerleme halkasıdır ve tersinir elemanları $p$ ile bölünmeyen $p$-adik tam sayılardır. $5$, $5^2$, $5^3$, $5^4$, $5^5$ ve $5^6$ modüllerinde $x^2 = -1$ denkleminin 2, 7, 57, 182, 2057 ve 14557 çözümleri vardır ve bunların her biri bir öncekini kaldırır. Kısım 8.8'deki Hensel yöntemi zinciri sürdürür, dolayısıyla $-1$, $\mathbb{Z}_5$ içinde bir karedir. Bölüm 8 $\mathbb{Z}_p$'yi kullanır.

Bir cisim üzerindeki kuvvet serilerinin $k[[x]]$ halkası, $(0)$ ve $(x)$ olmak üzere iki asalı olan bir ayrık değerleme halkasıdır. Bir seri ancak ve ancak sabit terimi 0 değilse tersinirdir. Örneğin $1/(1 - x - x^2) = 1 + x + 2x^2 + 3x^3 + 5x^4 + 8x^5 + \cdots$ serisinin katsayıları Fibonacci sayılarıdır. Bölüm 8, 10 ve 11 $k[[x]]$'i kullanır.
