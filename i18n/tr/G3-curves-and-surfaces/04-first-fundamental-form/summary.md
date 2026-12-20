---
title: Özet
source: content/G3-curves-and-surfaces/04-first-fundamental-form/summary.md
source_hash: "6e8c400a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Regüler bir yüzeyin birinci temel formu, $\mathbb{R}^3$ iç çarpımının her teğet düzleme kısıtlanmasıdır (@def:ffm-first-fundamental-form). Bir haritada katsayıları $E = \langle \mathbf{x}_u, \mathbf{x}_u \rangle$, $F = \langle \mathbf{x}_u, \mathbf{x}_v \rangle$, $G = \langle \mathbf{x}_v, \mathbf{x}_v \rangle$ olur. Matrisi $J^{\mathsf T}J$, determinantı $EG - F^2 = \lVert \mathbf{x}_u \times \mathbf{x}_v \rVert^2$ biçimindedir (@eq:ffm-gram). Harita değiştirilince matris $D\boldsymbol{\phi}^{\mathsf T} M\,D\boldsymbol{\phi}$ olur (@eq:ffm-change).
- Profili birim hızlı olan bir dönel yüzeyde $E = f^2$, $F = 0$, $G = 1$ olur (@prop:ffm-revolution). Enlem ve boylamla verilen kürede $E = \cos^2\varphi$, $F = 0$, $G = 1$ olur (@eq:ffm-sphere).
- Bir yüzey üzerindeki eğrilerin uzunlukları ve eğriler arasındaki açılar $E$, $F$, $G$ ile bulunur (@def:ffm-length, @eq:ffm-angle). Koordinat eğrileri $F = 0$ olan yerlerde ortogonaldir. Kürenin bir loksodromu bütün meridyenleri aynı açıyla keser ve her kutbun etrafında sonsuz kez döner (@prop:ffm-loxodrome).
- Bir bölgenin alanı $\sqrt{EG - F^2}$ ifadesinin integralidir (@def:ffm-area) ve haritaya bağlı değildir (@thm:ffm-area-invariant). Simidin alanı $4\pi^2AR$, birim kürenin $h$ yüksekliğindeki bir kalotunun alanı $2\pi h$ olur.
- Bir izometri birinci temel formu korur. İki yüzey ancak ve ancak aynı $E$, $F$, $G$ katsayılarına sahip haritaları varsa yerel izometriktir (@thm:ffm-isometry-criterion). Düzlem silindire ve koniye yerel izometriktir. Helikoit de katenoide, katsayıları aynı olan bir yüzey ailesi aracılığıyla yerel izometriktir (@prop:ffm-helicoid-catenoid).
- Bir konform dönüşüm birinci temel formu $\lambda^2$ ile çarpar (@def:ffm-conformal, @thm:ffm-conformal-criterion). Stereografik izdüşüm ve Mercator izdüşümü konformdur ve Mercator haritasında loksodromlar doğrudur (@prop:ffm-stereographic-conformal, @prop:ffm-mercator). Arşimet'in silindire izdüşümü alan koruyandır (@thm:ffm-archimedes). Hem konform hem alan koruyan bir dönüşüm yerel izometridir (@thm:ffm-conformal-equiareal).
- Bir dönüşümün bir noktadaki bozulması, diferansiyelinin tekil değerlerinden oluşan ikilidir ve Tissot göstergesi olarak çizilir (@prop:ffm-tissot). Her yüzeyin $E = G$ ve $F = 0$ olan izotermal koordinatları vardır (@thm:ffm-isothermal-existence, burada yalnızca belirtilmiştir). Bu yüzden herhangi iki yüzey birbirine yerel olarak konformdur.

- Bilgisayarla, merkezi farklar $E$, $F$, $G$ katsayılarını, bir yüzey üzerindeki bir eğrinin uzunluğunu ve orta nokta kuralıyla alanı verir. Kürede bu kuralın hatası $\pi^3/(6n^2)$ değerine yakındır (@alg:ffm-coefficients).
