---
title: "Notlar"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/notes.md
source_hash: "f288b7e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Yüzeyler için teoremin arkasındaki geometri Hadamard'dan eskidir. Makalesi bir dipnotta, Jacobi'nin, $K < 0$ olan bir yüzey üzerinde birbirine yakın jeodeziklerin iki kez buluşmadığını ifade ettiğini söyler. Basit bağlantılı bir yüzey üzerinde buluşan iki jeodeziğin bir daha buluşmadığının, Thomson ve Tait'i izleyen bir ispatını veren von Mangoldt'un [@vonmangoldt1881] adını anar. Hadamard [@hadamard1898], $K < 0$ olan ve basit bağlantılı olmak zorunda olmayan yüzeyleri inceledi. İki nokta arasındaki eğrilerin her homotopi sınıfının tam olarak bir jeodezik içerdiğini ispatladı. Kapalı jeodezikleri ve asimptotik jeodezikleri de inceledi. Her boyut durumu Cartan'ın kitabındadır [@cartan1928].

[@bridson1999] derlemesi, kompakt bir grubun sabit noktasını Cartan'ın bulduğunu ve en küçük yuvarınkinden başka bir merkez kullandığını bildirir. En küçük yuvarı sonradan Bruhat ve Tits kullandı. Preissmann [@preissmann1943], $K < 0$ olan kapalı manifoldların gruplarını inceledi ve @thm:chad-preissmann teoremini ispatladı. @exr:chad-byers içindeki çözülebilir gruplara genişletme Byers'ındır [@byers1970], @exr:chad-milnor içindeki üstel büyüme ise Milnor'ındır [@milnor1968].

$K \le 0$ için kompakt bir manifoldun grubu $\mathbb{Z}^k$'yi içerebilir. Gromoll ve Wolf [@gromollwolf1971] ile Lawson ve Yau [@lawsonyau1972], o zaman manifoldun, tamamen jeodezik bir görüntü olarak, $k$ boyutlu bir düz simit içerdiğini gösterdi.

## Buradan nereye

Bölüm 9, üçgenleri, eşitsizliklerin öbür yönde olduğu $K \ge k$ için karşılaştırır ve ışınları kullanır. Bölüm 10, $K = -1$ olan manifoldları $\mathbb{H}^n$'nin bölüm uzayları olarak kurar. Bölüm 11, determinantı $1$ olan pozitif tanımlı matrislerin bir Hadamard manifoldu oluşturduğunu gösterir. $\mathrm{SL}(n, \mathbb{R})$'nin maksimal kompakt alt gruplarını bulmak için @thm:chad-cartan-fixed-point teoremini kullanır ve uzaklıkların karelerinin ortalamasının en küçük olduğu noktayı hesaplar.

## Başka kitaplar

[@docarmo1992, Bölüm 7] Cartan ve Hadamard teoremini ispatlar ve o kitabın Bölüm 12'si $K < 0$ olan manifoldların gruplarını ele alır. [@petersen2016, Bölüm 6] ve [@lee2018, Bölüm 12] iki konuyu da kapsar. [@bridsonhaefliger1999, Kesim II] baştan metrik uzaylarla çalışır: Bölüm II.2'de sınırlı bir kümenin merkezi, II.6'da eksenler, II.7'de düz simit teoremi ve II.8'de sonsuzdaki noktalar vardır.

Mathlib'de `IsCoveringMap` olarak örtü dönüşümleri ve paralelkenar yasası vardır; bu yasa, @eq:chad-cat0 eşitsizliğinin $t = \frac{1}{2}$ ile $\mathbb{R}^n$ durumudur. Henüz kesit eğriliği ya da Cartan ve Hadamard teoremi yoktur [@mathlib2026].
