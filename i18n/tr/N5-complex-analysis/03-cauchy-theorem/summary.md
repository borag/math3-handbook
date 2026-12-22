---
title: Özet
source: content/N5-complex-analysis/03-cauchy-theorem/summary.md
source_hash: "e216ddf5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Düzlemde bir eğri, uzunluğu $\int |z'(t)| \, dt$ olan (@eq:cint-length) parçalı pürüzsüz bir $z(t)$ dönüşümüdür.
- Kontur integrali $\int_\gamma f(z) \, dz = \int f(z(t)) z'(t) \, dt$ (@def:cint-contour-integral), N2'deki eğrisel integrallerden oluşan bir çifttir.
- Bir çember üzerinde $\oint (z - c)^n \, dz$ integrali $n = -1$ için $2\pi i$, diğer bütün $n$ tam sayıları için $0$'dır (@prop:cint-circle-powers).
- Uzunluk kestirimi $|\int_\gamma f| \le M L(\gamma)$ (@thm:cint-estimate), düzgün limitlerin ve serilerin integralin içinden geçmesini sağlar (@prop:cint-uniform-limit). Bir kuvvet serisinin katsayıları da çemberler üzerindeki integrallerdir (@eq:cint-coefficients).
- Bir çember üzerindeki yamuk kuralının (@alg:cint-trapezoid) hatası, nokta sayısıyla birlikte geometrik olarak azalır (@eq:cint-trapezoid-error).
- Bir ilkel, $\int_\gamma f = F(\text{son}) - F(\text{baş})$ eşitliğini verir (@thm:cint-primitive-integral). Bir bölgede sürekli olan bir fonksiyonun, ancak ve ancak kapalı eğriler boyunca integralleri sıfırsa ilkeli vardır (@thm:cint-primitive-exists).
- Goursat teoremi (@thm:cint-goursat): holomorf bir fonksiyonun bir üçgenin sınırı boyunca integrali $0$'dır. $f$'nin yalnızca sürekli olduğu bir noktaya izin verilir.
- Yıldız biçimli bir bölgede Cauchy teoremi (@thm:cint-cauchy-disc): holomorf bir fonksiyonun ilkeli vardır ve her kapalı eğri boyunca integrali $0$'dır.
- $n(\gamma, a) = \frac{1}{2\pi i} \oint \frac{dz}{z - a}$ (@def:cint-index) indisi, N2'deki dolanım sayısıdır. Bir tam sayıdır, $\mathbb{C} \setminus \gamma^*$ kümesinin bileşenlerinde sabittir ve sınırsız bileşende $0$'dır (@thm:cint-index-integer).
- Holomorf bir fonksiyonun homotopik kapalı eğriler boyunca integralleri eşittir (@thm:cint-homotopy).
- Basit bağlantılı bir bölgede (@def:cint-simply-connected) her holomorf fonksiyonun ilkeli vardır (@thm:cint-simply-connected). Sıfırı olmayan her holomorf fonksiyonun da bir logaritması ve kökleri vardır (@cor:cint-log-simply-connected). Yıldız biçimli bölgeler basit bağlantılıdır, dairesel halka değildir.
- Genel biçim (@thm:cint-general): bir çevrimin bölgenin dışındaki her noktaya göre indisi $0$ ise, holomorf bir fonksiyonun bu çevrim boyunca integrali $0$'dır. Bir dairesel halkada, merkez etrafındaki iki çember boyunca integraller birbirine eşittir (@eq:cint-annulus).
