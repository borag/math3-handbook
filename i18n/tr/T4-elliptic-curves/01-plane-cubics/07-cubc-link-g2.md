---
title: "Bağlantı: geometride projektif düzlem"
source: content/T4-elliptic-curves/01-plane-cubics/07-cubc-link-g2.md
source_hash: "819877c8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G2, projektif düzlemi geometriden kurar. Bu, bir ressamın düzlemidir ve paralel doğrular bu düzlemde kesişir. Bu kısım onu bu bölümün düzlemiyle eşleştirir. Sonraki bölümler bu kısmı kullanmaz.

## Sonsuzdaki noktalar, haritalar ve konikler {#sec:cubc-link-projective link=G2}

G2, Bölüm 8, perspektif çizimle başlar. Paralel doğruların her sınıfına bir yeni nokta verilir: bir [[point-at-infinity|sonsuzdaki nokta]] (@def:rpp-point-at-infinity). Yeni noktalar tek bir yeni doğru oluşturur. Sonra G2, herhangi bir $F$ cismi üzerindeki bir $V$ vektör uzayının [[projective-space|projektif uzayını]] $\mathbf{P}(V)$ olarak tanımlar. Bu, $V$'nin boyutu 1 olan alt uzaylarının kümesidir (@def:rpp-projective-space). $V = F^3$ için bu, @def:cubc-projective-plane içindeki $\mathbb{P}^2(K)$ düzlemidir ve $F = K$ alınır. G2 bunu $\mathbf{P}^2(F)$ diye yazar. G2'nin [[affine-chart|afin haritası]] (@def:rpp-affine-chart), @sec:cubc-projective içindeki $z \neq 0$ haritasıdır.

G2'nin [[fano-plane|Fano düzlemi]] (@prop:rpp-fano), yedi noktası ve yedi doğrusuyla @prop:cubc-fp-plane içindeki $\mathbb{P}^2(\mathbb{F}_2)$ düzlemidir. G2'nin düzlem aksiyomları noktalar ve doğrular bakımından simetriktir. G2 bunu [[projective-duality|projektif dualite]] ilkesine dönüştürür (@thm:rpp-duality). Koordinatlarda bu ilke $[a : b : c]$ noktasını $aX + bY + cZ = 0$ doğrusuna gönderir. Tekil olmayan bir koniğin teğetleri dual düzlemde bir konik oluşturur. $\mathbb{C}$ üzerinde tekil olmayan bir kübiğin teğetleri ise 6. dereceden bir eğri oluşturur.

G2, Bölüm 9, [[projective-conic|projektif koniği]] inceler: $S$ simetrik ve tersinir olmak üzere $x^{\mathsf T}Sx = 0$ (@def:pmap-projective-conic). Bu, 2. dereceden bir projektif düzlem eğrisidir (@def:cubc-projective-curve) ve $xz = y^2$ eğrisinin bir projektif dönüşüm altındaki görüntüsüdür (@thm:pmap-conic-normal-form). G2, $xz = y^2$ eğrisini $[s : t] \mapsto [s^2 : st : t^2]$ ile parametrelendirir (@prop:pmap-conic-parametrization). $d$ dereceli bir $H = 0$ eğrisi, $2d$ dereceli $H(s^2, st, t^2)$ ikili formuna dönüşür. Bu, @prop:cubc-bezout-conic için ikinci bir ispat verir. @ex:cubc-parabola-e2 aynı dönüşümü kullandı.

Bir konik, doğrunun bir kopyasıdır ve $\mathbb{F}_q$ üzerinde $q + 1$ noktası vardır. Tekil olmayan bir kübik böyle değildir (@thm:cubc-not-rational) ve nokta sayısı değişir: $y^2 = x^3 + 1$ kübiğinin $\mathbb{F}_5$ üzerinde $6 = 5 + 1$ noktası vardır, ama $\mathbb{F}_7$ üzerinde 12 noktası vardır.

::: check chk:cubc-link-g2
1. $\mathbb{P}^2(\mathbb{F}_2)$ düzleminde $X + Y + Z = 0$ doğrusunun üç noktasını yazın ve üçüncünün ilk ikisinin toplamı olduğunu kontrol edin.
2. $xz = y^2$ koniği $y^3 = xz^2$ kübiğini keser. $[s^2 : st : t^2]$ noktasını denklemde yerine koyun ve 6. dereceden ikili formu ve köklerini bulun.
:::
