---
title: "Her noktada aynı"
source: content/G8-riemannian-geometry/10-space-forms/01-scc-opening.md
source_hash: "140a3dec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:jac-local-isometry gereğince sabit eğriliği $1$, $0$ ya da $-1$ olan bir manifold her noktanın yakınında $S^n$, $\mathbb{R}^n$ ya da $\mathbb{H}^n$ gibi görünür. Cetveli olan küçük bir yaratık nerede olduğunu bulamaz. Büyük ölçekte manifoldlar farklıdır. $S^2$ ve $\mathbb{R}P^2$ için $K = 1$'dir. Düzlem, silindir, düz simit ve Klein şişesi için $K = 0$'dır.

Onikiyüzlü, $3$ boyutta örnekler verir. Bir yüze önden bakarsanız, arkasındaki karşıt yüz $36°$ döndürülmüştür. Demek ki karşıt yüzlerin bir yapıştırması, $36°$'nin tek sayı olan bir katıyla, yani tam turun $\frac{1}{10}$'u, $\frac{3}{10}$'u ya da $\frac{5}{10}$'u ile, sola ya da sağa bir dönme gerektirir. O zaman $30$ ayrıt sınıflara ayrılır: bir yapıştırmalar zinciri birini öbürüne götürüyorsa iki ayrıt aynı sınıftadır. Bir manifold için bir sınıfın açılarının toplamı $360°$ olmalıdır. `examples/G8/spaceforms` içindeki `Dodecahedron` fonksiyonu sınıfları sayar.

| Dönme | Ayrıt sınıfları | Köşe sınıfları | Gereken açı | Geometri |
| --- | --- | --- | --- | --- |
| $\frac{1}{10}$ | her biri $3$ ayrıtlı $10$ sınıf | $5$ | $120°$ | $S^3$ |
| $\frac{3}{10}$ | her biri $5$ ayrıtlı $6$ sınıf | $1$ | $72°$ | $\mathbb{H}^3$ |
| $\frac{5}{10}$ | her biri $2$ ayrıtlı $15$ sınıf | $10$ | $180°$ | $S^3$ |

$\mathbb{R}^3$'teki bir onikiyüzlünün açısı her büyüklükte $116.565°$'dir. Küre üzerinde açı büyüklükle birlikte artar, hiperbolik uzayda ise azalır. Demek ki üç satırın hepsi kurulabilir. Son satırda yüzler aynı büyük kürenin içindedir, onikiyüzlü $S^3$'ün bir yarısıdır ve manifold $\mathbb{R}P^3$'tür. Birinci satır Poincaré küresidir (Kısım 10.5), ikincisi ise Seifert ve Weber uzayıdır (Kısım 10.8).

Hiçbir satır $\mathbb{R}^3$'e ait değildir. Ama karşıt yüzleri ötelemelerle yapıştırılmış bir küp düz bir simittir, çünkü açılar $90°$'dir ve her sınıfta dört ayrıt vardır.

::: check chk:scc-opening
1. Bir karenin köşelerindeki açılar $90°$'dir. Karşılıklı kenarlarını ötelemelerle yapıştırın. Kaç köşe sınıfı vardır ve açıların toplamı nedir?
2. Onikiyüzlü için neden $\frac{2}{10}$'luk bir dönme kullanılamaz?
3. $2$ yarıçaplı bir küre ile $1$ yarıçaplı bir kürenin izometrik açık kümeleri olabilir mi?
:::
